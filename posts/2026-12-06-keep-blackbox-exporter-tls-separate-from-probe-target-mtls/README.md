# How to Keep Blackbox Exporter TLS Settings Separate from Probe Target mTLS

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Blackbox Exporter, TLS, mTLS, Kubernetes, Prometheus Operator

Description: Separate Prometheus scrape TLS in Probe CRD and web-config.yml from target mTLS modules in blackbox.yml so Blackbox scrapes and target probes stay independent.

You add a new internal HTTPS or mutual TLS (mTLS) endpoint to your Prometheus Operator `Probe` manifest, drop the target's private CA and client certificate into `Probe.spec.tlsConfig`, and apply the change. Moments later, Prometheus stops reporting probe metrics altogether: `up` drops to `0` with `http: server gave HTTP response to HTTPS client` or `x509: certificate signed by unknown authority`. When you strip `tlsConfig` back out to fix the scrape, `up` recovers to `1`, but `probe_success` stays pinned at `0` with `tls: failed to verify certificate` or `remote error: tls: certificate required`.

This happens because Blackbox probing is a **two-hop TLS architecture**, and those two hops never share configuration:

- **Hop 1 (Prometheus to Blackbox Exporter `/probe`)** is controlled by Prometheus `scrape_config.tls_config` (or `Probe.spec.tlsConfig` in Prometheus Operator) on the client side, and Blackbox Exporter's `--web.config.file` (`web-config.yml`) on the server side.
- **Hop 2 (Blackbox Exporter to the probed target)** is controlled exclusively by `modules.<module>.<prober>.tls_config` inside `blackbox.yml`, reading certificates mounted into the Blackbox Exporter pod.

Putting target mTLS material into `Probe.spec.tlsConfig` applies the target's CA and client certificate to the wrong hop. Prometheus tries to verify Blackbox Exporter with the target's CA, breaks the scrape itself, and never sends those certificates to Blackbox Exporter.

---

## Why Blackbox Probing Has Two Separate TLS Boundaries

Blackbox Exporter acts as an active probing proxy. Prometheus does not open a network connection to your application endpoint at all. Instead, Prometheus sends a scrape request like `GET /probe?module=http_2xx_payments_mtls&target=https://payments.internal:8443/healthz` to Blackbox Exporter, waits for Blackbox Exporter to execute a fresh outbound connection to the target, and ingests the resulting Prometheus metrics (`probe_success`, `probe_http_status_code`, `probe_ssl_earliest_cert_expiry`, and friends).

```mermaid
flowchart LR
    subgraph Hop1["Hop 1: Scrape Trust Domain (Monitoring PKI)"]
        Prom["Prometheus Server (Probe.spec.tlsConfig / scrape_config.tls_config)"]
        ScrapeSec["Secret: blackbox-scrape-client-tls (Scrape CA + Prometheus client cert)"]
        BBWeb["Blackbox HTTP Server :9115 (--web.config.file tls_server_config)"]
        BBWebSec["Secret: blackbox-web-server-tls (Blackbox server cert + Scrape CA)"]
    end

    subgraph Hop2["Hop 2: Target Trust Domain (Service mTLS PKI)"]
        BBMod["Blackbox Prober Engine (blackbox.yml module tls_config)"]
        TargetSec["Secret: payments-probe-mtls (Target CA + Probe client cert)"]
        Target["Probed Target :8443 (payments.internal/healthz, mTLS)"]
    end

    ScrapeSec -. "read by Prometheus" .-> Prom
    BBWebSec -. "mounted in Blackbox" .-> BBWeb
    Prom -- "HTTPS / mTLS GET /probe?module=...&target=..." --> BBWeb
    BBWeb -- "dispatches module + target" --> BBMod
    TargetSec -. "mounted in Blackbox" .-> BBMod
    BBMod -- "mTLS GET /healthz" --> Target
```

### What Happens Under the Hood in Upstream Code

Checking the pinned upstream source code makes the boundary unmistakable:

1. **Prometheus Operator compiles `Probe.spec.tlsConfig` strictly into Hop 1.** In [prometheus-operator `v0.95.2` `pkg/apis/monitoring/v1/probe_types.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/apis/monitoring/v1/probe_types.go), `ProbeSpec` embeds `HTTPConfig` (which defines `tlsConfig` as `SafeTLSConfig`). Inside [`pkg/prometheus/promcfg.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/promcfg.go), `generateProbeConfig()` compiles `m.Spec.HTTPConfig` into the generated Prometheus `scrape_config.tls_config`, sets `scheme` from `m.Spec.ProberSpec.Scheme`, and rewrites `__address__` to `m.Spec.ProberSpec.URL`. Nothing from `Probe.spec.tlsConfig` is ever encoded into `/probe` query parameters or forwarded to Blackbox Exporter.
2. **Blackbox Exporter uses `exporter-toolkit` exclusively for Hop 1.** When you pass `--web.config.file=web-config.yml`, Blackbox Exporter hands the listener to [`prometheus/exporter-toolkit` `v0.21.0` `web/tls_config.go`](https://github.com/prometheus/exporter-toolkit/blob/v0.21.0/web/tls_config.go), which terminates TLS/mTLS for incoming scrapes on `/probe` and `/metrics`.
3. **Blackbox Exporter constructs Hop 2 TLS exclusively from `blackbox.yml`.** On every incoming `/probe` request, [`blackbox_exporter` `v0.30.0` `prober/http.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.30.0/prober/http.go) calls `pconfig.NewClientFromConfig(httpClientConfig, "http_probe", pconfig.WithKeepAlivesDisabled())`, while [`prober/tcp.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.30.0/prober/tcp.go), [`prober/grpc.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.30.0/prober/grpc.go), and [`prober/dns.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.30.0/prober/dns.go) call `pconfig.NewTLSConfig(...)` using only the selected module's `tls_config`.

### Hop 1 vs Hop 2 Ownership Matrix

| Dimension | Hop 1: Prometheus to Blackbox Exporter | Hop 2: Blackbox Exporter to Probed Target |
| :--- | :--- | :--- |
| **Client-side TLS config** | `scrape_config.tls_config` (`prometheus.yml`) or `Probe.spec.tlsConfig` (`monitoring.coreos.com/v1`) | `modules.<name>.http.tls_config` (or `tcp`, `grpc`, `dns`, `unix`) in `blackbox.yml` |
| **Server-side TLS config** | `--web.config.file` (`web-config.yml` `tls_server_config`) on Blackbox Exporter | Target service, Ingress controller, API gateway, or service mesh TLS/mTLS listener |
| **Scheme toggle** | `scrape_config.scheme: https` or `Probe.spec.prober.scheme: https` | Target URL (`https://...`) for HTTP, `tls: true` for TCP/gRPC/Unix, `dns_over_tls: true` + `transport_protocol: tcp` for DNS |
| **PKI / Trust domain** | Monitoring / Scrape CA (Prometheus client cert + Blackbox server cert) | Target service CA (Target server cert + per-module Blackbox client cert) |
| **Kubernetes Secret owner** | Prometheus reads Scrape CA + client cert; Blackbox mounts Blackbox server cert + Scrape CA | Mounted ONLY into Blackbox Exporter pod (never referenced by Prometheus `Probe`) |
| **Failure metric** | `up == 0` (no `probe_*` metrics emitted for that scrape) | `up == 1` and `probe_success == 0` (`probe_http_ssl == 0` on TLS handshake error) |
| **Typical error string** | `http: server gave HTTP response to HTTPS client` or `x509: certificate signed by unknown authority` in Prometheus `/targets` | `tls: failed to verify certificate` or `remote error: tls: certificate required` in `/probe?debug=true` |

### Visualizing Both Handshakes and Where Misconfigurations Break

```mermaid
sequenceDiagram
    autonumber
    participant Prom as Prometheus Scraper
    participant BB as Blackbox Exporter (:9115)
    participant Target as mTLS Target (:8443)

    Note over Prom,BB: Failure Case 1: Target CA/cert mistakenly placed in Probe.spec.tlsConfig
    Prom->>BB: TLS ClientHello (expects Target CA, sends Target client cert)
    BB--xProm: Presents Scrape cert (or plain HTTP) -> Hop 1 fails (up = 0)

    Note over Prom,Target: Failure Case 2: Hop 1 fixed, but Hop 2 uses default http_2xx module
    Prom->>BB: Hop 1 TLS/mTLS succeeds (Scrape PKI) -> GET /probe?module=http_2xx&target=...
    BB->>Target: TLS ClientHello (system roots only, no client cert)
    Target--xBB: Untrusted Target CA or tls: certificate required
    BB-->>Prom: HTTP 200 OK -> up = 1, probe_success = 0, probe_http_ssl = 0

    Note over Prom,Target: Fixed Architecture: Separate Scrape PKI (Hop 1) and Target mTLS PKI (Hop 2)
    Prom->>BB: Hop 1 mTLS succeeds (Scrape PKI) -> GET /probe?module=http_2xx_payments_mtls&target=...
    BB->>Target: Hop 2 mTLS succeeds (Target CA + Probe client cert) -> GET /healthz
    Target-->>BB: HTTP 200 OK
    BB-->>Prom: HTTP 200 OK -> up = 1, probe_success = 1, probe_http_ssl = 1
```

---

## Diagnostic Workflow: Isolating Hop 1 vs Hop 2 TLS Errors

Before touching any YAML, check two metrics: `up` and `probe_success`. They cleanly bisect the two hops.

```mermaid
flowchart TD
    Start["Target probe alert firing or missing metrics"] --> CheckUp{"What is up for job=probe/... ?"}
    CheckUp -- "up == 0" --> Hop1["Hop 1 Broken: Prometheus cannot scrape Blackbox"]
    CheckUp -- "up == 1" --> CheckProbe{"What is probe_success ?"}

    Hop1 --> ErrH1{"Check Prometheus /targets scrape error"}
    ErrH1 -- "server gave HTTP response to HTTPS client" --> FixH1A["Mismatch: Probe sets scheme: https but Blackbox has no --web.config.file TLS"]
    ErrH1 -- "x509: unknown authority or bad SAN" --> FixH1B["Wrong CA or serverName in Probe.spec.tlsConfig (often target CA pasted by mistake)"]
    ErrH1 -- "remote error: tls: certificate required" --> FixH1C["Blackbox web-config.yml requires mTLS; add Scrape client cert/key to Probe.spec.tlsConfig"]

    CheckProbe -- "probe_success == 1" --> Healthy["Both hops healthy: verify probe_ssl_last_chain_expiry_timestamp_seconds"]
    CheckProbe -- "probe_success == 0" --> Hop2["Hop 2 Broken: Run /probe?debug=true&module=...&target=..."]

    Hop2 --> ErrH2{"Check http.go / tcp.go / grpc.go error in debug log"}
    ErrH2 -- "failed to verify certificate / unknown authority" --> FixH2A["Mount Target CA into Blackbox pod and set ca_file in blackbox.yml module"]
    ErrH2 -- "remote error: tls: certificate required or bad certificate" --> FixH2B["Mount Target client cert/key into Blackbox pod and set cert_file + key_file in module"]
    ErrH2 -- "certificate is valid for X, not Y" --> FixH2C["Set server_name in module tls_config (or probe the DNS name instead of raw IP)"]
```

### Real Failure Outputs Reproduced Against `blackbox_exporter v0.30.0`

Running `blackbox_exporter v0.30.0` locally with two completely separate PKIs - a Monitoring Scrape CA for Hop 1 (`web-config.yml` requiring client certs) and a Payments Target CA for Hop 2 (an mTLS `/healthz` service requiring client certs) - reproduces every failure mode verbatim.

#### Hop 1 Failure Outputs (Recorded by Prometheus as `up == 0`)

1. **`Probe.spec.prober.scheme: https` pointed at a plain HTTP Blackbox Exporter:**

```text
Get "https://blackbox-exporter.monitoring.svc:9115/probe?module=http_2xx&target=https://payments.internal:8443/healthz":
http: server gave HTTP response to HTTPS client
```

2. **Target CA and Target client cert pasted into `Probe.spec.tlsConfig` against a TLS-enabled Blackbox Exporter:**

```text
Get "https://blackbox-exporter.monitoring.svc:9115/probe?module=http_2xx&target=https://payments.internal:8443/healthz":
tls: failed to verify certificate: x509: certificate signed by unknown authority
```

3. **Correct Scrape CA in `Probe.spec.tlsConfig`, but missing Prometheus client cert against an mTLS Blackbox Exporter:**

```text
Get "https://blackbox-exporter.monitoring.svc:9115/probe?module=http_2xx&target=https://payments.internal:8443/healthz":
remote error: tls: certificate required
```

#### Hop 2 Failure Outputs (Blackbox Returns HTTP 200, `up == 1`, `probe_success == 0`)

4. **Hop 1 succeeds, but Hop 2 uses a default module with no Target `ca_file` (`/probe?debug=true`):**

```text
time=2026-12-06T21:35:52.212Z level=ERROR source=http.go:602 msg="Error for HTTP request" module=http_2xx_plain target=https://127.0.0.1:18443/healthz err="Get \"https://127.0.0.1:18443/healthz\": tls: failed to verify certificate: x509: certificate signed by unknown authority"
time=2026-12-06T21:35:52.212Z level=ERROR source=handler.go:145 msg="Probe failed" module=http_2xx_plain target=https://127.0.0.1:18443/healthz duration_seconds=0.026234375
probe_http_ssl 0
probe_http_status_code 0
probe_success 0
```

*(Note: On Linux containers Go reports `x509: certificate signed by unknown authority`; when reproducing locally on macOS, Go's Security.framework verifier reports `x509: "<host>" certificate is not trusted`.)*

5. **Hop 1 succeeds and Hop 2 sets Target `ca_file`, but omits `cert_file` and `key_file` against an mTLS target:**

```text
time=2026-12-06T21:35:52.224Z level=ERROR source=http.go:602 msg="Error for HTTP request" module=http_2xx_ca_only target=https://127.0.0.1:18443/healthz err="Get \"https://127.0.0.1:18443/healthz\": remote error: tls: certificate required"
time=2026-12-06T21:35:52.224Z level=ERROR source=handler.go:145 msg="Probe failed" module=http_2xx_ca_only target=https://127.0.0.1:18443/healthz duration_seconds=0.001788667
probe_http_ssl 0
probe_http_status_code 0
probe_success 0
```

### Symptom-to-Fix Quick Reference

| Symptom | Broken Hop | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| `up == 0`, `server gave HTTP response to HTTPS client` | Hop 1 | `Probe.spec.prober.scheme: https` set, but Blackbox Exporter is serving plain HTTP | Either remove `scheme: https` / `Probe.spec.tlsConfig` or configure `--web.config.file` TLS on Blackbox Exporter |
| `up == 0`, `x509: certificate signed by unknown authority` | Hop 1 | `Probe.spec.tlsConfig.ca` references Target CA instead of Scrape CA | Point `Probe.spec.tlsConfig.ca` to the Scrape CA that signed Blackbox Exporter's server certificate |
| `up == 0`, `remote error: tls: certificate required` | Hop 1 | Blackbox `web-config.yml` sets `client_auth_type: RequireAndVerifyClientCert`, but Prometheus sent no client cert | Add Scrape client `cert` and `keySecret` to `Probe.spec.tlsConfig` |
| `up == 1`, `probe_success == 0`, `x509: certificate signed by unknown authority` | Hop 2 | `blackbox.yml` module does not trust the target's private CA | Mount the Target CA into the Blackbox pod and set `ca_file` under `modules.<name>.<prober>.tls_config` |
| `up == 1`, `probe_success == 0`, `remote error: tls: certificate required` | Hop 2 | Target requires mTLS, but `blackbox.yml` module only configures `ca_file` (or no `tls_config`) | Mount a dedicated Target client cert/key Secret into Blackbox and configure `cert_file` + `key_file` in the module |
| `up == 1`, `probe_success == 0`, `certificate is valid for payments.internal, not 10.24.3.18` | Hop 2 | Probing a raw IP or alternate service hostname without matching SAN | Set `server_name: payments.internal` in the module's `tls_config`, or probe the DNS name matching the certificate SAN |

### Why `insecure_skip_verify: true` Is a Trap on Hop 2

It is tempting to silence Hop 2 CA errors with `insecure_skip_verify: true`. In [`blackbox_exporter` `v0.30.0` `prober/tls.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.30.0/prober/tls.go), there is a critical difference between the two SSL expiry metrics:

- `probe_ssl_earliest_cert_expiry` iterates `state.PeerCertificates` (raw unverified certificates received on the wire), so it still reports a timestamp even when verification is skipped.
- `probe_ssl_last_chain_expiry_timestamp_seconds` iterates `state.VerifiedChains`. When `insecure_skip_verify: true`, Go's `crypto/tls` leaves `state.VerifiedChains` empty, so `getLastChainExpiry()` returns Go's zero `time.Time` (`-6.21355968e+10`).

Worse, `probe_success` will still return `1` when a target serves an expired certificate, a certificate signed by the wrong CA, or a mismatched SAN. Always configure `ca_file` explicitly instead of skipping verification.

---

## Step 1: Configure Hop 1 (Prometheus to Blackbox Exporter)

Decide first whether Hop 1 needs TLS/mTLS at all. In many clusters, Blackbox Exporter runs inside the monitoring namespace behind strict `NetworkPolicy` rules (or a service mesh sidecar) so Hop 1 uses plain HTTP while Hop 2 handles target mTLS. When compliance or zero-trust policy requires native TLS/mTLS between Prometheus and Blackbox Exporter, keep it strictly bound to a **Monitoring Scrape PKI**.

### Blackbox Exporter Server Config (`web-config.yml`)

Blackbox Exporter reads Hop 1 TLS settings via `--web.config.file=/etc/blackbox/web-config/web-config.yml` (documented in [exporter-toolkit `v0.21.0` `web-configuration.md`](https://github.com/prometheus/exporter-toolkit/blob/v0.21.0/docs/web-configuration.md)):

```yaml
# /etc/blackbox/web-config/web-config.yml
# Governs ONLY Hop 1 (incoming Prometheus scrapes to Blackbox Exporter :9115)
tls_server_config:
  cert_file: /etc/blackbox/web-tls/tls.crt
  key_file: /etc/blackbox/web-tls/tls.key
  client_auth_type: RequireAndVerifyClientCert
  client_ca_file: /etc/blackbox/web-tls/ca.crt
  # Optional defense-in-depth: pin the exact Prometheus scraper SAN
  client_allowed_sans:
    - prometheus.monitoring.svc
  min_version: TLS12
  max_version: TLS13
```

Never put target service CAs into `client_ca_file`, and never reuse a target workload's client certificate here. Only Prometheus (and any authorized diagnostics tool) should hold a client certificate signed by the Monitoring Scrape CA.

### Prometheus Operator `Probe` CRD (`monitoring.coreos.com/v1`)

In the `Probe` resource, `spec.prober.scheme` and `spec.tlsConfig` configure Hop 1, while `spec.module` selects the Hop 2 mTLS profile defined inside `blackbox.yml`:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: Probe
metadata:
  name: payments-mtls-health
  namespace: monitoring
  labels:
    release: kube-prometheus-stack
spec:
  # Omit jobName to keep the default job="probe/<namespace>/<name>" label
  interval: 30s
  scrapeTimeout: 10s
  # Selects the Hop 2 mTLS module inside blackbox.yml
  module: http_2xx_payments_mtls
  prober:
    url: blackbox-exporter.monitoring.svc:9115
    scheme: https
    path: /probe
  # Hop 1 ONLY: authenticates Prometheus -> Blackbox Exporter using Scrape PKI
  tlsConfig:
    serverName: blackbox-exporter.monitoring.svc
    minVersion: TLS12
    ca:
      secret:
        name: blackbox-scrape-client-tls
        key: ca.crt
    cert:
      secret:
        name: blackbox-scrape-client-tls
        key: tls.crt
    keySecret:
      name: blackbox-scrape-client-tls
      key: tls.key
  targets:
    staticConfig:
      static:
        - https://payments.internal:8443/healthz
      labels:
        service: payments
        tier: critical
```

Note that `Probe.spec.tlsConfig` uses `SafeTLSConfig` in Prometheus Operator (`ca`, `cert`, and `keySecret` referencing Kubernetes Secrets or ConfigMaps in the `Probe`'s namespace, rather than raw `caFile`/`certFile`/`keyFile` paths on the Prometheus filesystem).

### Equivalent Plain `prometheus.yml` `scrape_config`

If you run standalone Prometheus without Prometheus Operator, the same Hop 1 boundary lives in `scrape_configs` (see [Prometheus configuration docs](https://prometheus.io/docs/prometheus/latest/configuration/configuration/)):

```yaml
scrape_configs:
  - job_name: probe/monitoring/payments-mtls
    metrics_path: /probe
    scheme: https
    scrape_interval: 30s
    scrape_timeout: 10s
    params:
      # Selects the Hop 2 mTLS module inside blackbox.yml
      module: [http_2xx_payments_mtls]
    # Hop 1 ONLY: Prometheus -> Blackbox Exporter
    tls_config:
      ca_file: /etc/prometheus/scrape-tls/ca.crt
      cert_file: /etc/prometheus/scrape-tls/tls.crt
      key_file: /etc/prometheus/scrape-tls/tls.key
      server_name: blackbox-exporter.monitoring.svc
      min_version: TLS12
    static_configs:
      - targets:
          - https://payments.internal:8443/healthz
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: blackbox-exporter.monitoring.svc:9115
```

If Hop 1 runs over plain HTTP instead of HTTPS, simply set `scheme: http` and omit `tlsConfig` / `tls_config` on Prometheus completely while keeping all target mTLS settings on Hop 2.

---

## Step 2: Configure Hop 2 (Per-Target mTLS Modules in `blackbox.yml`)

Each trust domain or service that requires its own CA or client identity should get its own module in `blackbox.yml`. Avoid reusing one broad client certificate across unrelated services: if a service enforces client SAN or CN authorization (for example allowing only `CN=blackbox-payments-prober` to hit `/healthz`), separate modules give you least-privilege access, isolated blast radius, and independent certificate rotation.

```yaml
# /etc/blackbox/config/blackbox.yml
# Governs ONLY Hop 2 (Blackbox Exporter -> Probed Targets)
modules:
  # Public HTTPS targets using container system root CAs
  http_2xx_public:
    prober: http
    timeout: 8s
    http:
      valid_status_codes: [200]
      preferred_ip_protocol: ip4

  # Internal HTTPS target with private CA (server-auth TLS only, no client cert)
  http_2xx_internal_ca:
    prober: http
    timeout: 8s
    http:
      valid_status_codes: [200]
      preferred_ip_protocol: ip4
      tls_config:
        ca_file: /etc/blackbox/target-tls/internal-ca/ca.crt
        min_version: TLS12

  # Payments API requiring full mTLS with its own dedicated Target PKI
  http_2xx_payments_mtls:
    prober: http
    timeout: 8s
    http:
      valid_status_codes: [200]
      preferred_ip_protocol: ip4
      follow_redirects: false
      tls_config:
        ca_file: /etc/blackbox/target-tls/payments/ca.crt
        cert_file: /etc/blackbox/target-tls/payments/tls.crt
        key_file: /etc/blackbox/target-tls/payments/tls.key
        server_name: payments.internal
        min_version: TLS12

  # Raw TCP + TLS/mTLS target (for databases, queues, or TLS ingress listeners)
  tcp_tls_ledger_mtls:
    prober: tcp
    timeout: 8s
    tcp:
      preferred_ip_protocol: ip4
      tls: true
      tls_config:
        ca_file: /etc/blackbox/target-tls/ledger/ca.crt
        cert_file: /etc/blackbox/target-tls/ledger/tls.crt
        key_file: /etc/blackbox/target-tls/ledger/tls.key
        server_name: ledger.internal
        min_version: TLS12

  # gRPC health endpoint protected by mTLS
  grpc_mtls_health:
    prober: grpc
    timeout: 8s
    grpc:
      service: grpc.health.v1.Health
      preferred_ip_protocol: ip4
      tls: true
      tls_config:
        ca_file: /etc/blackbox/target-tls/ledger/ca.crt
        cert_file: /etc/blackbox/target-tls/ledger/tls.crt
        key_file: /etc/blackbox/target-tls/ledger/tls.key
        server_name: ledger.internal
        min_version: TLS12

  # Internal DNS-over-TLS resolver with custom CA
  dns_dot_internal:
    prober: dns
    timeout: 5s
    dns:
      query_name: payments.internal
      query_type: A
      transport_protocol: tcp
      dns_over_tls: true
      tls_config:
        ca_file: /etc/blackbox/target-tls/internal-ca/ca.crt
        server_name: dns.internal
```

### `blackbox.yml` TLS Fields Across Probers

All TLS-capable probers in [`blackbox_exporter` `v0.30.0` `CONFIGURATION.md`](https://github.com/prometheus/blackbox_exporter/blob/v0.30.0/CONFIGURATION.md) share the same `<tls_config>` block (`ca_file`, `cert_file`, `key_file`, `server_name`, `min_version`, `max_version`, `insecure_skip_verify`), but their activation toggles and SNI defaults differ subtly:

| Prober | Activation Toggle | `tls_config` Path | Default `server_name` (SNI) Behavior | Key Gotcha |
| :--- | :--- | :--- | :--- | :--- |
| `http` | `https://` target URL scheme | `http.tls_config` | Target URL hostname, or `Host` header if configured in `http.headers` (`prober/http.go`) | If `follow_redirects: true` redirects to a different host, Blackbox switches to a transport without the original `server_name` |
| `tcp` | `tcp.tls: true` (or `starttls: true` in `query_response`) | `tcp.tls_config` | Original pre-resolved target hostname (`prober/tcp.go`) | Setting `tcp.tls_config` without `tcp.tls: true` (or `starttls: true`) dials plaintext TCP and ignores `tls_config` |
| `grpc` | `grpc.tls: true` | `grpc.tls_config` | Target hostname (`prober/grpc.go`) | Setting `grpc.tls_config` without `grpc.tls: true` connects insecurely |
| `dns` | `dns.transport_protocol: tcp` AND `dns.dns_over_tls: true` | `dns.tls_config` | Target resolver hostname (`prober/dns.go`) | `dns_over_tls: true` fails immediately if `transport_protocol` is left at default `udp` |
| `unix` | `unix.tls: true` (or `starttls: true`) | `unix.tls_config` | Must set `server_name` explicitly when verifying hostname over a Unix socket | Socket path has no DNS hostname for x509 SAN matching |

Because Blackbox pre-resolves DNS to an IP address before dialing (to track DNS duration separately and avoid double resolution), it explicitly sets `TLSConfig.ServerName` to the original target hostname whenever `server_name` is omitted. If your target list contains raw IP addresses or an internal load balancer hostname that differs from the certificate's SAN, set `server_name` explicitly in that module's `tls_config`.

Also avoid inline `ca`, `cert`, and `key` strings inside `blackbox.yml`. Keeping `blackbox.yml` free of private keys allows you to store it in a regular ConfigMap (or GitOps repo) while mounting private keys strictly as read-only Kubernetes `Secret` volumes.

---

## Step 3: Isolate Kubernetes Secrets and Handle Live Certificate Rotation

Keep Hop 1 and Hop 2 credentials in distinct Kubernetes Secrets mounted at separate directory paths. That way, an RBAC policy or Secret rotation affecting one target service never touches Prometheus scraping or another service's probes.

```mermaid
flowchart TD
    subgraph PromNS["Prometheus Pod (monitoring namespace)"]
        PromProc["Prometheus"]
        S1["Secret: blackbox-scrape-client-tls (Probe.spec.tlsConfig)"]
        S1 --> PromProc
    end

    subgraph BBNS["Blackbox Exporter Pod (monitoring namespace)"]
        BBProc["blackbox_exporter"]
        S2["Secret: blackbox-web-server-tls (/etc/blackbox/web-tls)"]
        S3["Secret: blackbox-web-config (/etc/blackbox/web-config)"]
        CM["ConfigMap: blackbox-modules-config (/etc/blackbox/config)"]
        S4["Secret: payments-probe-mtls (/etc/blackbox/target-tls/payments)"]
        S5["Secret: ledger-probe-mtls (/etc/blackbox/target-tls/ledger)"]
        S2 --> BBProc
        S3 --> BBProc
        CM --> BBProc
        S4 --> BBProc
        S5 --> BBProc
    end

    PromProc -- "Hop 1 mTLS (Scrape PKI)" --> BBProc
```

### Helm Values for `prometheus-blackbox-exporter`

If you deploy Blackbox Exporter with the official `prometheus-community/prometheus-blackbox-exporter` chart (v12.1.0+, shipping `blackbox_exporter v0.30.0`), use `webConfiguration` for Hop 1, `config` for Hop 2 modules, `extraSecretMounts` for cleanly separated certificate volumes, `podSecurityContext.fsGroup: 1000` so the non-root container (`1000:1000`) can read `0440` (`288`) private-key mounts, and `configAutoReload.enabled: true` so config updates do not depend on an unauthenticated sidecar hitting `/-/reload`:

```yaml
# values-blackbox-mtls.yaml
# Used with: helm upgrade --install blackbox-exporter prometheus-community/prometheus-blackbox-exporter -n monitoring -f values-blackbox-mtls.yaml

# Keep the Service name at blackbox-exporter.monitoring.svc:9115
fullnameOverride: blackbox-exporter

# Grant group 1000 ownership on mounted Secret volumes so container user 1000:1000
# can read 0440 (288) key files while keeping them unreadable to other users.
podSecurityContext:
  fsGroup: 1000

# Automatically reloads blackbox.yml on file changes (--config.enable-auto-reload).
# Required when webConfiguration enforces mTLS, because a configReloader sidecar
# cannot POST to /-/reload without a Hop 1 Scrape client certificate.
configAutoReload:
  enabled: true
  interval: 30

# Hop 1 ONLY: passed via --web.config.file
webConfiguration:
  config:
    tls_server_config:
      cert_file: /etc/blackbox/web-tls/tls.crt
      key_file: /etc/blackbox/web-tls/tls.key
      client_auth_type: RequireAndVerifyClientCert
      client_ca_file: /etc/blackbox/web-tls/ca.crt
      client_allowed_sans:
        - prometheus.monitoring.svc
      min_version: TLS12

# Separate Secret mounts for Hop 1 server TLS vs each Hop 2 target mTLS domain
extraSecretMounts:
  - name: blackbox-web-server-tls
    mountPath: /etc/blackbox/web-tls
    secretName: blackbox-web-server-tls
    readOnly: true
    defaultMode: 288 # 0440
  - name: payments-probe-mtls
    mountPath: /etc/blackbox/target-tls/payments
    secretName: payments-probe-mtls
    readOnly: true
    defaultMode: 288 # 0440
  - name: ledger-probe-mtls
    mountPath: /etc/blackbox/target-tls/ledger
    secretName: ledger-probe-mtls
    readOnly: true
    defaultMode: 288 # 0440

# Hop 2 ONLY: rendered into blackbox.yml
config:
  modules:
    http_2xx_payments_mtls:
      prober: http
      timeout: 8s
      http:
        valid_status_codes: [200]
        preferred_ip_protocol: ip4
        follow_redirects: false
        tls_config:
          ca_file: /etc/blackbox/target-tls/payments/ca.crt
          cert_file: /etc/blackbox/target-tls/payments/tls.crt
          key_file: /etc/blackbox/target-tls/payments/tls.key
          server_name: payments.internal
          min_version: TLS12
    tcp_tls_ledger_mtls:
      prober: tcp
      timeout: 8s
      tcp:
        preferred_ip_protocol: ip4
        tls: true
        tls_config:
          ca_file: /etc/blackbox/target-tls/ledger/ca.crt
          cert_file: /etc/blackbox/target-tls/ledger/tls.crt
          key_file: /etc/blackbox/target-tls/ledger/tls.key
          server_name: ledger.internal
          min_version: TLS12
```

Notice an operational nuance built directly into the upstream chart: when `webConfiguration.config` enables server-side TLS without client auth, the chart switches `httpGet` liveness and readiness probes to `scheme: HTTPS`; when `webConfiguration.config` requires client certificates (`RequireAndVerifyClientCert`, `RequireAnyClientCert`, or `RequireClientCert`), enables `basic_auth_users`, or uses `webConfiguration.existingSecret`, the chart replaces `httpGet` probes with `tcpSocket` probes (because kubelet does not send Hop 1 client certificates) and rejects `configReloader.enabled: true` in favor of `configAutoReload.enabled: true`.

### How Live Certificate Rotation Works on Each Hop

Understanding exact reload behavior prevents unnecessary pod restarts (and surprise outages when cert-manager renews a leaf certificate):

- **Hop 1 Server (Blackbox Exporter `web-config.yml`):** In [`exporter-toolkit` `v0.21.0` `web/tls_config.go`](https://github.com/prometheus/exporter-toolkit/blob/v0.21.0/web/tls_config.go), `configureServer()` registers `server.TLSConfig.GetConfigForClient`, which reloads `web-config.yml` along with `cert_file`, `key_file`, and `client_ca_file` on every new TLS handshake. Rotating `blackbox-web-server-tls` takes effect automatically once kubelet refreshes the Secret mount.
- **Hop 1 Client (Prometheus):** In [`prometheus/common` `v0.74.0` `config/http_config.go`](https://github.com/prometheus/common/blob/v0.74.0/config/http_config.go), `NewRoundTripperFromConfig` wraps file-backed TLS configs in `tlsRoundTripper` (which hashes `ca_file`, `cert_file`, and `key_file` and rebuilds the transport when contents change) and sets `GetClientCertificate` to re-read client credentials on handshakes. Under Prometheus Operator, updating the Secret referenced by `Probe.spec.tlsConfig` triggers the operator to sync the Prometheus assets secret and reload Prometheus automatically.
- **Hop 2 Client (Blackbox Exporter `blackbox.yml`):** Because `ProbeHTTP` (with `WithKeepAlivesDisabled()`), `ProbeTCP`, `ProbeGRPC`, and `ProbeDNS` call `NewClientFromConfig` or `NewTLSConfig` on **every probe request**, Blackbox Exporter re-reads `ca_file`, `cert_file`, and `key_file` from disk on every single probe. In our local `blackbox_exporter v0.30.0` test, replacing `probe-client.crt` and `probe-client.key` on disk switched the client certificate observed by the target from `blackbox-payments-prober-v1` to `blackbox-payments-prober-v2` on the very next `/probe` request with **zero `SIGHUP`, zero `/-/reload`, and zero restart**.

You only need `SIGHUP`, `POST /-/reload`, or `--config.enable-auto-reload` when `blackbox.yml` itself changes (such as adding a new mTLS module or updating a file path). Avoid mounting individual Secret keys with `subPath`, because Kubernetes does not automatically update `subPath` volume mounts when a Secret rotates.

---

## Step 4: End-to-End Verification and Split Alerting

### 1. Validate `blackbox.yml` Syntax Before Rollout

Always check the module file before deploying or reloading:

```bash
blackbox_exporter --config.check --config.file=/etc/blackbox/config/blackbox.yml
```

Expected output:

```text
msg="Config file is ok exiting..."
```

### 2. Probe Both Hops End-to-End with `curl` and `debug=true`

From a pod or bastion holding the **Hop 1 Scrape PKI** client certificate, invoke `/probe?debug=true` against Blackbox Exporter. Notice that `curl`'s `--cacert`, `--cert`, and `--key` flags authenticate **Hop 1 only**; Blackbox Exporter authenticates **Hop 2** internally using the `http_2xx_payments_mtls` module:

```bash
curl -sS \
  --cacert /etc/prometheus/scrape-tls/ca.crt \
  --cert /etc/prometheus/scrape-tls/tls.crt \
  --key /etc/prometheus/scrape-tls/tls.key \
  "https://blackbox-exporter.monitoring.svc:9115/probe?debug=true&module=http_2xx_payments_mtls&target=https://payments.internal:8443/healthz" \
  | grep -E 'msg="Probe|probe_success|probe_http_ssl|probe_http_status_code|probe_tls_version_info|probe_ssl_earliest_cert_expiry|probe_ssl_last_chain_'
```

Verified healthy output from `blackbox_exporter v0.30.0`:

```text
time=2026-12-06T21:43:13.888Z level=DEBUG source=handler.go:143 msg="Probe succeeded" module=http_2xx_payments_mtls target=https://127.0.0.1:54314/healthz duration_seconds=0.002184208
probe_http_ssl 1
probe_http_status_code 200
probe_ssl_earliest_cert_expiry 1.799185393e+09
probe_ssl_last_chain_expiry_timestamp_seconds 1.799185393e+09
probe_ssl_last_chain_info{fingerprint_sha256="2669e7a464619b26a0d776a15a088a736b10d3a3d3f3628b8e233c626e3b906f",issuer="CN=payments-target-ca",serialnumber="1e",subject="CN=payments.internal",subjectalternative="payments.internal,localhost"} 1
probe_success 1
probe_tls_version_info{version="TLS 1.3"} 1
```

Confirm three details in that output:

1. `curl` returned HTTP `200` using the **Scrape CA** and **Prometheus client cert** (proving Hop 1 works).
2. `probe_success 1`, `probe_http_ssl 1`, and `probe_http_status_code 200` all report healthy (proving Hop 2 mTLS succeeded).
3. `probe_ssl_last_chain_info` reports `issuer="CN=payments-target-ca"` and `subject="CN=payments.internal"` (confirming the leaf certificate came from the probed target, not Blackbox Exporter), and `probe_ssl_last_chain_expiry_timestamp_seconds` is a positive Unix timestamp (confirming Go verified the certificate chain rather than skipping verification).

### 3. Alert Separately on Hop 1 Scrape Failures vs Hop 2 Target Failures

Never fold Hop 1 and Hop 2 into a single alert rule. A broken Hop 1 Scrape certificate is an observability platform issue; a broken Hop 2 mTLS probe or expiring target certificate belongs to the service team (see also [Alert Separately on Blackbox Scrape Failures and Target Probe Failures](https://oneuptime.com/blog/post/2026-12-04-alert-separately-blackbox-scrape-vs-target-probe-failures/view)):

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: blackbox-two-hop-tls-alerts
  namespace: monitoring
spec:
  groups:
    - name: blackbox-hop-separation
      rules:
        # Hop 1 alert: Prometheus cannot scrape Blackbox Exporter itself
        - alert: BlackboxExporterScrapeFailed
          expr: up{job=~"probe/.*"} == 0
          for: 2m
          labels:
            severity: critical
            owner: observability-platform
            tls_hop: hop1-scrape
          annotations:
            summary: "Prometheus cannot scrape Blackbox Exporter for {{ $labels.job }}"
            description: "Hop 1 scrape failed (up == 0). Check Probe.spec.tlsConfig, Probe.spec.prober.scheme, and Blackbox web-config.yml."

        # Hop 2 alert: Blackbox scraped fine, but the target probe or target mTLS handshake failed
        - alert: BlackboxTargetProbeFailed
          expr: up{job=~"probe/.*"} == 1 and probe_success == 0
          for: 2m
          labels:
            severity: critical
            owner: service-team
            tls_hop: hop2-target
          annotations:
            summary: "Blackbox target probe failed for {{ $labels.instance }}"
            description: "Hop 1 succeeded (up == 1) for {{ $labels.job }} but Hop 2 probe_success == 0. Run /probe?debug=true against Blackbox Exporter to inspect target TLS/mTLS errors."

        # Hop 2 verified certificate chain expiry alert (catches leaf and intermediate expiry)
        - alert: BlackboxTargetCertExpiringSoon
          expr: |
            (probe_ssl_last_chain_expiry_timestamp_seconds - time()) < 14 * 86400
            and probe_ssl_last_chain_expiry_timestamp_seconds > 0
          for: 15m
          labels:
            severity: warning
            owner: service-team
            tls_hop: hop2-target
          annotations:
            summary: "Verified TLS chain for {{ $labels.instance }} expires in under 14 days"
            description: "Certificate chain for {{ $labels.instance }} expires in {{ $value | humanizeDuration }}."
```

Keeping `(probe_ssl_last_chain_expiry_timestamp_seconds - time())` on the left-hand side of `and` ensures `$value` holds the remaining seconds until expiry for `humanizeDuration`, while `probe_ssl_last_chain_expiry_timestamp_seconds > 0` filters out negative zero-time values if a module ever uses `insecure_skip_verify: true`. Note that in `blackbox_exporter v0.30.0`, `probe_ssl_last_chain_expiry_timestamp_seconds` is emitted by `http`, `tcp`, and `unix` probes, whereas `grpc` probes emit `probe_ssl_earliest_cert_expiry` instead. For deeper certificate expiry patterns, see [How to Alert on probe_ssl_earliest_cert_expiry with Prometheus Blackbox Exporter](https://oneuptime.com/blog/post/2026-08-26-alert-probe-ssl-earliest-cert-expiry-prometheus-blackbox-exporter/view), and if you also pass application bearer tokens or Basic Auth to targets, see [Fix Blackbox Target 401s Caused by Misplaced Credentials](https://oneuptime.com/blog/post/2026-12-02-fix-blackbox-target-authentication/view).

### Routing Split Hop 1 and Hop 2 Alerts to OneUptime

Once your Prometheus rules tag alerts with `tls_hop: hop1-scrape` and `tls_hop: hop2-target`, you can forward Prometheus Alertmanager webhooks directly into OneUptime using the [OneUptime Prometheus Alertmanager integration](https://oneuptime.com/docs/integrations/prometheus-alertmanager). That lets you route Hop 1 scrape/PKI incidents to your platform on-call schedule while routing Hop 2 mTLS endpoint outages and certificate renewal warnings to the owning application team and their customer-facing status pages, with automatic incident resolution when the probe recovers.

---

## Summary

- **Never put probed target CAs or target mTLS client certificates in `Probe.spec.tlsConfig` or Prometheus `scrape_config.tls_config`.** Those fields only control Hop 1 between Prometheus and Blackbox Exporter.
- **Keep two independent PKIs and Secret sets:** bind `web-config.yml` and `Probe.spec.tlsConfig` strictly to a Monitoring Scrape PKI, and bind each `blackbox.yml` module's `tls_config` to its target service's PKI mounted only into the Blackbox Exporter pod.
- **Define dedicated `blackbox.yml` modules per target mTLS domain** (`http_2xx_payments_mtls`, `tcp_tls_ledger_mtls`, `grpc_mtls_health`) and select them from `Probe.spec.module` instead of sharing one broad client identity.
- **Skip `insecure_skip_verify: true` in production.** Mount the Target CA via `ca_file` so `probe_success` catches invalid chains and `probe_ssl_last_chain_expiry_timestamp_seconds` tracks real verified-chain expiry.
- **Rely on directory-level Kubernetes Secret mounts (not `subPath`) for zero-downtime certificate rotation.** Blackbox Exporter reloads Hop 1 server certs on new handshakes via `exporter-toolkit` and re-reads Hop 2 `ca_file`/`cert_file`/`key_file` from disk on every `/probe` request.
- **Alert on `up == 0` and `up == 1 and probe_success == 0` separately** so every page immediately tells responders which TLS hop broke.
