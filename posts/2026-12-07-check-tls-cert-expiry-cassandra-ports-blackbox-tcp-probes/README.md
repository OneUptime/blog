# How to Check TLS Certificate Expiry on Cassandra Ports with Blackbox TCP Probes

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Blackbox Exporter, Cassandra, TLS, Synthetic Monitoring, SRE

Description: Monitor Apache Cassandra CQL and internode TLS certificate expiry with Blackbox Exporter TCP probes, mTLS client certs, and PromQL alerts.

An expired TLS certificate on an Apache Cassandra node rarely gives you a gentle warning. When the keystore behind `client_encryption_options` expires, every application driver immediately fails CQL handshakes on port `9042`. Worse, when the separate keystore behind `server_encryption_options` expires on port `7000` or `7001`, client queries may continue briefly while gossip, hints, repairs, and streaming silently break across the ring.

Because Cassandra speaks binary protocols (CQL native protocol and internode messaging) rather than HTTP, standard Blackbox HTTP probes do not work. The right tool is the Prometheus Blackbox Exporter `tcp` prober with `tls: true`, which performs a real TLS or mTLS handshake against each Cassandra port and exposes exact chain expiry timestamps.

Still, teams regularly hit three subtle failure modes with Blackbox TCP probes on Cassandra:

1. **Monitoring only CQL (`9042`)** while internode TLS (`7000`/`7001`) uses a different keystore and rotation schedule.
2. **Alerting only on `probe_ssl_earliest_cert_expiry`** without noticing that Blackbox omits every `probe_ssl_*` metric the moment a handshake fails (expired certificate, unknown private CA, SAN mismatch, or TLS 1.2 mTLS rejection).
3. **Falling back to `insecure_skip_verify: true`** when hitting hostname SAN mismatches on IP targets, which disables chain verification, emits a bogus negative timestamp (`-62135596800`) on `probe_ssl_last_chain_expiry_timestamp_seconds`, and marks already-expired certificates as `probe_success 1`.

This guide walks through Cassandra's TLS port architecture, traces the exact `prometheus/blackbox_exporter v0.30.0` Go code paths, verifies eight test scenarios (covering healthy chains, expiring intermediates, mTLS, and failure modes) live against the real exporter binary, and gives you validated Blackbox, Prometheus, PromQL unit test, Alertmanager, and OneUptime configurations.

## Mapping Cassandra TLS Ports Before Writing Probes

Before editing `blackbox.yml`, inspect `cassandra.yaml` on your cluster nodes. Apache Cassandra 4.1 and 5.0 maintain two completely independent TLS configurations in [`conf/cassandra.yaml`](https://github.com/apache/cassandra/blob/cassandra-5.0.9/conf/cassandra.yaml) and the [Apache Cassandra 5.0 Security documentation](https://cassandra.apache.org/doc/5.0/cassandra/managing/operating/security.html) (as well as the [Cassandra 4.1 Security documentation](https://cassandra.apache.org/doc/4.1/cassandra/operating/security.html)):

- **`client_encryption_options`** secures client-to-node CQL traffic. When `enabled: true` and `native_transport_port_ssl` is unset, Cassandra serves TLS directly on `native_transport_port` (`9042`). Setting `optional: true` allows both plaintext and TLS connections on `9042` during rolling migrations (Cassandra inspects the initial bytes to detect a TLS ClientHello, so a Blackbox `tls: true` probe works even during transitional `optional: true` rollouts). A separate `native_transport_port_ssl` (commonly `9142`) keeps `9042` plaintext while serving TLS on `9142`, though Cassandra 5.0 marks `native_transport_port_ssl` deprecated.
- **`server_encryption_options`** secures node-to-node internode traffic (`internode_encryption: all`, `dc`, or `rack`). Since Cassandra 4.0, encrypted and unencrypted internode connections share `storage_port` (`7000`) when `legacy_ssl_storage_port_enabled: false` (named `enable_legacy_ssl_storage_port` in Cassandra 4.0, renamed to `legacy_ssl_storage_port_enabled` in 4.1 and 5.0). Only clusters upgrading from 3.x or explicitly enabling that legacy flag open `ssl_storage_port` (`7001`).

Because `client_encryption_options` and `server_encryption_options` frequently reference different JKS, PKCS12, or PEM keystores (for example, an application-facing CA on `9042` and an internal cluster PKI on `7000`/`7001`), you must probe **both** port roles.

> **Cassandra 5.0 `outbound_keystore` caveat:** Under `server_encryption_options`, Cassandra 5.0 allows specifying a separate `outbound_keystore` for outbound internode mTLS client certificates in addition to `keystore` for inbound server connections. A Blackbox TCP probe connects inbound to Cassandra, so it validates the server certificate chain in `keystore` and exercises Cassandra's `truststore` via Blackbox's client certificate, but it cannot inspect a separate `outbound_keystore` file directly. If you configure distinct inbound and outbound keystores, monitor `outbound_keystore` expiry via host-level file inspection or rotate both keystores together.

| Cassandra Traffic Path | Default Port | `cassandra.yaml` Section | Key Settings to Check | Recommended Blackbox Module |
| :--- | :--- | :--- | :--- | :--- |
| Client-to-node CQL (unified 4.0+/5.0) | `9042` | `client_encryption_options` | `enabled: true`, `optional`, `require_client_auth`, `keystore` | `cassandra_cql_tls` (or `cassandra_cql_mtls` if `require_client_auth: true`) |
| Client-to-node CQL (split / legacy, deprecated in 5.0) | `9142` | `client_encryption_options` + `native_transport_port_ssl` | `enabled: true`, `optional: false`, `native_transport_port_ssl: 9142` | `cassandra_cql_tls` (or `cassandra_cql_mtls`) |
| Node-to-node internode (unified 4.0+/5.0) | `7000` | `server_encryption_options` | `internode_encryption: all\|dc\|rack`, `legacy_ssl_storage_port_enabled: false`, `require_client_auth` | `cassandra_internode_mtls` (or server-TLS module if `require_client_auth: false`) |
| Node-to-node internode (legacy 3.x / upgrade) | `7001` | `server_encryption_options` + `ssl_storage_port` | `legacy_ssl_storage_port_enabled: true` (4.0: `enable_legacy_ssl_storage_port: true`) | `cassandra_internode_mtls` |

```mermaid
flowchart LR
  P["Prometheus Scraper"] -->|"GET /probe?module=cassandra_cql_tls"| BB["Blackbox Exporter v0.30.0"]
  P -->|"GET /probe?module=cassandra_internode_mtls"| BB

  subgraph C1["Cassandra Node (cass-01.db.internal)"]
    CQL["Port 9042 / 9142 (CQL TLS)"]
    KS1["client_encryption_options keystore"]
    NODE["Port 7000 / 7001 (Internode mTLS)"]
    KS2["server_encryption_options keystore + truststore"]
    CQL --- KS1
    NODE --- KS2
  end

  BB -->|"TCP + TLS + ca_file"| CQL
  BB -->|"TCP + mTLS + ca_file + client cert/key"| NODE
```

## How Blackbox Exporter TCP TLS Probes Actually Work

Understanding the exact execution path inside `prometheus/blackbox_exporter v0.30.0` explains every surprising metric behavior you will see in production.

### Step-by-Step Code Path in `v0.30.0`

When Prometheus calls `/probe?target=cass-01.db.internal:9042&module=cassandra_cql_tls`, Blackbox runs through four files:

1. **Per-target `hostname` override ([`prober/handler.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.30.0/prober/handler.go)):** Before calling `ProbeTCP`, `Handler` checks the URL query parameter `hostname`. If `module.Prober == "tcp"`, `hostname != ""`, and `module.TCP.TLSConfig.ServerName == ""`, Blackbox sets `module.TCP.TLSConfig.ServerName = hostname`. This lets you dial a Cassandra node by IP address (for example `target=10.24.1.11:9042`) while still verifying the certificate against its FQDN SAN (`hostname=cass-01.db.internal`).
2. **Target parsing and DNS resolution ([`prober/tcp.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.30.0/prober/tcp.go)):** `dialTCP` splits `target` using `net.SplitHostPort(target)`. Omitting the port (`target=cass-01.db.internal`) immediately fails with `missing port in address`, and IPv6 addresses require brackets (`[fd00::1]:9042`). Next, `chooseProtocol` resolves the address (preferring `ip6` with `ip_protocol_fallback: true` by default per [`CONFIGURATION.md`](https://github.com/prometheus/blackbox_exporter/blob/v0.30.0/CONFIGURATION.md)) and registers `probe_dns_lookup_time_seconds`, `probe_ip_protocol`, and `probe_ip_addr_hash`.
3. **Default SNI and TLS dial (`prober/tcp.go`):** Because `chooseProtocol` passes the resolved IP to `tls.DialWithDialer`, Blackbox sets `tlsConfig.ServerName = targetAddress` whenever `tls_config.server_name` and `?hostname=` are both empty. Then `tls.DialWithDialer` performs the TCP connect and full TLS handshake.
4. **Early exit on handshake failure (`prober/tcp.go` -> [`prober/query_response.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.30.0/prober/query_response.go)):** Look closely at `ProbeTCP`:

```go
func ProbeTCP(ctx context.Context, target string, module config.Module, registry *prometheus.Registry, logger *slog.Logger) bool {
	conn, err := dialTCP(ctx, target, module, registry, logger)
	if err != nil {
		logger.Error("Error dialing TCP", "err", err)
		return false
	}
	defer conn.Close()
	logger.Debug("Successfully dialed")

	return probeQueryResponses(ctx, target, conn, module, "tcp", registry, logger)
}
```

Every `probe_ssl_*` and `probe_tls_*` metric is registered **inside `probeQueryResponses`**, not inside `dialTCP`. If `tls.DialWithDialer` fails for any reason (already-expired certificate, unknown CA, wrong SAN, or TLS 1.2 mTLS rejection), `ProbeTCP` returns `false` on line 93 and **`probe_ssl_earliest_cert_expiry` is never emitted at all**.

```mermaid
flowchart TD
  A["/probe?target={host:port}&module={mod}"] --> B["Handler: apply ?hostname= to ServerName if empty"]
  B --> C["dialTCP: net.SplitHostPort(target)"]
  C -->|"Missing port"| F1["Return false: probe_success 0 (no SSL metrics)"]
  C -->|"Valid host + port"| D["chooseProtocol: DNS lookup + register IP/DNS gauges"]
  D -->|"DNS error"| F1
  D -->|"Resolved IP"| E["tls.DialWithDialer: TCP + TLS handshake"]
  E -->|"Expired cert / unknown CA / SAN mismatch / TLS 1.2 mTLS fail"| F2["Log Error dialing TCP and return false: probe_success 0 (ALL probe_ssl_* ABSENT)"]
  E -->|"TLS handshake succeeded"| G["probeQueryResponses: register probe_ssl_* and probe_tls_*"]
  G --> H{"query_response configured?"}
  H -->|"Empty (recommended for Cassandra)"| I["defer conn.Close() sends TLS close_notify; returns probe_success 1"]
  H -->|"send / expect set"| J["bufio.Scanner reads newline-delimited lines (risks hanging on binary CQL)"]
```

### Why `query_response` Should Stay Empty for Cassandra

In `prober/query_response.go`, `expect` reads from `bufio.NewScanner(conn)` (which splits strictly on `\n`), and `send` always appends a trailing newline via `fmt.Fprintf(conn, "%s\n", send)`. Although `v0.30.0` also supports `expect_bytes` for raw byte matching, Cassandra's CQL v4/v5 native protocol is a binary framed protocol that sends no banner on connect, and appending `\n` to a binary CQL `OPTIONS` frame injects an extra `0x0a` byte into the stream.

Leaving `query_response` omitted with `tls: true` is the cleanest design for Cassandra certificate checks: Blackbox completes the TLS handshake, extracts the peer certificate chain and negotiated TLS parameters, and closes the socket via `tls.Conn.Close()` (sending a clean TLS `close_notify`).

### Verified Chain vs. Unverified Peer Chain (`prober/tls.go`)

In [`prober/tls.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.30.0/prober/tls.go), Blackbox computes two distinct expiry gauges:

- **`probe_ssl_earliest_cert_expiry`** (`getEarliestCertExpiry`) loops over `state.PeerCertificates` - the leaf certificate plus any intermediate CA certificates sent by Cassandra on the wire - and returns the earliest `NotAfter`. If your leaf certificate is valid for 90 days but its issuing intermediate CA expires in 10 days, this metric reports the 10-day intermediate expiry.
- **`probe_ssl_last_chain_expiry_timestamp_seconds`** (`getLastChainExpiry`) evaluates every chain in `state.VerifiedChains` (populated by Go's `crypto/x509` during certificate verification and including the trusted root CA from `ca_file`), finds the earliest `NotAfter` in each verified chain, and returns the latest expiry across verified chains. For a single trust path, this equals the minimum `NotAfter` across the leaf, intermediate(s), and root CA.

```mermaid
flowchart LR
  subgraph WIRE["PeerCertificates (Sent by Cassandra Keystore)"]
    L["Leaf Cert: cass-02.db.internal (NotAfter: +90 days)"]
    I["Intermediate CA: Legacy Issuing CA (NotAfter: +10 days)"]
    L -->|"signed by"| I
  end

  subgraph TRUST["VerifiedChains (Local ca_file Trust Anchor)"]
    R["Root CA: Internal Root CA (NotAfter: +3650 days)"]
    I -->|"verified against"| R
  end

  I -.->|"Minimum across PeerCertificates"| M1["probe_ssl_earliest_cert_expiry = +10 days"]
  R -.->|"VerifiedChains expiry (empty when insecure_skip_verify: true)"| M2["probe_ssl_last_chain_expiry_timestamp_seconds = +10 days (or -62135596800 if unverified)"]
```

When you set `insecure_skip_verify: true`, Go skips certificate verification and leaves `state.VerifiedChains` empty. `getLastChainExpiry` then returns Go's zero `time.Time{}` (`0001-01-01T00:00:00Z`), whose Unix timestamp is **`-62135596800`**. Any alert evaluating `probe_ssl_last_chain_expiry_timestamp_seconds - time() < ...` without a `> 0` guard will permanently fire as critical. Worse, `insecure_skip_verify: true` reports `probe_success 1` even on an expired or untrusted certificate. Always configure `ca_file` with `insecure_skip_verify: false` instead.

### The TLS 1.2 vs. TLS 1.3 mTLS Handshake Subtlety

Testing against `blackbox_exporter v0.30.0` revealed a subtle protocol difference on Cassandra ports with `require_client_auth: true`:

- **Under TLS 1.2**, the server verifies the client certificate *before* sending its final `Finished` message. Probing an mTLS port without `cert_file`/`key_file` causes `tls.DialWithDialer` to fail immediately with `remote error: tls: handshake failure`, setting `probe_success 0` and omitting `probe_ssl_earliest_cert_expiry`.
- **Under TLS 1.3 (RFC 8446)**, the client transmits its empty `Certificate` and `Finished` flight and `tls.DialWithDialer` returns `nil` immediately *before* reading the server's post-handshake `certificate_required` alert. Because `query_response` is empty, Blackbox never calls `conn.Read()`, reports `probe_success 1`, and closes the socket while Cassandra logs an `SSLHandshakeException` (empty client certificate chain) on every scrape.

The takeaway is straightforward: **always provision a dedicated probe client certificate (`cert_file` + `key_file`, including any intermediate CA certificates in `cert_file`) for any Cassandra port with `require_client_auth: true`**. Under TLS 1.2 it is mandatory for the probe to pass; under TLS 1.3 it validates Cassandra's `truststore` cleanly and eliminates constant `SSLHandshakeException` noise in `system.log`.

### Exact `ProbeTCP` TLS Metrics in `blackbox_exporter v0.30.0`

| Metric Name | Source in `v0.30.0` | Emitted on TLS Handshake Failure? | Behavior with `insecure_skip_verify: true` | Operational Purpose |
| :--- | :--- | :--- | :--- | :--- |
| `probe_success` | `prober/handler.go` | Yes (`0`) | `1` even on expired/untrusted certs | Must be paired with expiry alerts to catch broken or already-expired handshakes |
| `probe_ssl_earliest_cert_expiry` | `prober/tls.go` (`PeerCertificates`) | **No (absent)** | Populated from unverified server wire chain | Primary countdown metric for leaf + sent intermediate CA expiry |
| `probe_ssl_last_chain_expiry_timestamp_seconds` | `prober/tls.go` (`VerifiedChains`) | **No (absent)** | **`-62135596800`** (Go zero time) | Catches expiry across the full verified trust chain including `ca_file` root CA |
| `probe_ssl_last_chain_info` | `prober/query_response.go` | **No (absent)** | Populated (labels: `fingerprint_sha256`, `subject`, `issuer`, `subjectalternative`, `serialnumber`) | Confirm certificate rotation (`serialnumber` / `fingerprint_sha256` change) after `nodetool reloadssl` |
| `probe_tls_version_info` | `prober/tls.go` | **No (absent)** | Populated (`TLS 1.2`, `TLS 1.3`, etc.) | Detect protocol downgrades or legacy TLS 1.0/1.1 listeners |
| `probe_tls_cipher_info` | `prober/tls.go` | **No (absent)** | Populated (negotiated cipher suite) | Audit cipher suite policy compliance |
| `probe_tls_key_exchange_info` | `prober/tls.go` | **No (absent)** | Populated (e.g., `X25519`, `X25519MLKEM768`) | Verify modern ECDHE / post-quantum hybrid key exchange |
| `probe_duration_seconds` | `prober/handler.go` | Yes | Populated | Track TCP + TLS handshake latency |

## Live Verification Against Blackbox Exporter v0.30.0

To verify every metric and error message against real code rather than assumptions, we built a local Go TLS/mTLS listener harness simulating Cassandra's CQL and internode ports (`127.0.0.1:19042` through `19045` and `17001`) backed by an internal ECDSA PKI, and probed each listener using the official **`blackbox_exporter v0.30.0`** binary (`darwin/arm64`). (Because this harness uses Go's `crypto/tls` rather than a full JVM Cassandra cluster, server-side Netty log formatting differs from JVM `SSLHandshakeException` lines, while all wire TLS behaviors and Blackbox metrics are exact.)

### Reproduction Matrix

| Test Scenario | Target & Module | `probe_success` | `probe_ssl_earliest_cert_expiry` | `probe_ssl_last_chain_expiry_timestamp_seconds` | Observed Result / Debug Error |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1. Healthy CQL TLS (60d leaf, 365d inter) | `127.0.0.1:19042`, `cassandra_cql_tls` | `1` | `1.801814823e+09` (+60d) | `1.801814823e+09` (+60d) | Clean `TLS 1.3` handshake (`2.1ms`) |
| 2. Expiring Intermediate CA (90d leaf, 10d inter) | `127.0.0.1:19043`, `cassandra_cql_tls` | `1` | `1.797494823e+09` (**+10d**) | `1.797494823e+09` (**+10d**) | Catches 10-day intermediate despite 90-day leaf |
| 3a. Internode mTLS without client cert (TLS 1.2) | `127.0.0.1:17001`, `cassandra_tls12_no_client` | `0` | **Absent** | **Absent** | `err="remote error: tls: handshake failure"` |
| 3b. Internode mTLS without client cert (TLS 1.3) | `127.0.0.1:17001`, `cassandra_cql_tls` | `1` (misleading) | `1.800518823e+09` (+45d) | `1.800518823e+09` (+45d) | Server logs `tls: client didn't provide a certificate`; client returned before reading post-handshake alert |
| 4. Internode mTLS with client cert + chain | `127.0.0.1:17001`, `cassandra_internode_mtls` | `1` | `1.800518823e+09` (+45d) | `1.800518823e+09` (+45d) | Zero server errors; full verified chain metrics |
| 5. Already-expired CQL cert (-2d) with `ca_file` | `127.0.0.1:19044`, `cassandra_cql_tls` | `0` | **Absent** | **Absent** | `x509: certificate has expired or is not yet valid` |
| 6a. `insecure_skip_verify: true` on healthy cert | `127.0.0.1:19042`, `cassandra_cql_tls_insecure` | `1` | `1.801814823e+09` (+60d) | **`-6.21355968e+10`** | Zero-time sentinel breaks verified-chain alerts |
| 6b. `insecure_skip_verify: true` on expired cert | `127.0.0.1:19044`, `cassandra_cql_tls_insecure` | **`1` (false positive)** | `1.796458023e+09` (-2d) | **`-6.21355968e+10`** | Masks active TLS outage as healthy |
| 7a. FQDN-only SAN probed by IP (no `hostname`) | `127.0.0.1:19045`, `cassandra_cql_tls` | `0` | **Absent** | **Absent** | `x509: cannot validate certificate for 127.0.0.1 because it doesn't contain any IP SANs` |
| 7b. FQDN-only SAN probed by IP + `?hostname=cass-01.db.internal` | `127.0.0.1:19045`, `cassandra_cql_tls` | `1` | `1.801814823e+09` (+60d) | `1.801814823e+09` (+60d) | Verified cleanly without `insecure_skip_verify` |
| 8. Omitted port (`target=127.0.0.1`) | `127.0.0.1`, `cassandra_cql_tls` | `0` | **Absent** | **Absent** | `address 127.0.0.1: missing port in address` |

### Key Verbatim Outputs from `/probe?debug=true`

**Already-expired certificate (Scenario 5)** - notice `probe_success 0` and the complete absence of `probe_ssl_earliest_cert_expiry`:

```text
time=2026-12-07T08:07:43.757Z level=DEBUG source=tcp.go:85 msg="Dialing TCP with TLS" module=cassandra_cql_tls target=127.0.0.1:19044
time=2026-12-07T08:07:43.758Z level=ERROR source=tcp.go:92 msg="Error dialing TCP" module=cassandra_cql_tls target=127.0.0.1:19044 err="tls: failed to verify certificate: x509: certificate has expired or is not yet valid: current time 2026-12-07T08:07:43Z is after 2026-12-05T08:07:03Z"
time=2026-12-07T08:07:43.758Z level=ERROR source=handler.go:145 msg="Probe failed" module=cassandra_cql_tls target=127.0.0.1:19044 duration_seconds=0.000938333

Metrics that would have been returned:
probe_dns_lookup_time_seconds 5.792e-06
probe_duration_seconds 0.000938333
probe_ip_addr_hash 3.668918509e+09
probe_ip_protocol 4
probe_success 0
probe_timeout_seconds 5
```

**FQDN-only SAN probed by IP with `?hostname=cass-01.db.internal` (Scenario 7B)** - cleanly verified without weakening TLS:

```text
probe_ssl_earliest_cert_expiry 1.801814823e+09
probe_ssl_last_chain_expiry_timestamp_seconds 1.801814823e+09
probe_ssl_last_chain_info{fingerprint_sha256="693705d9c9062fd649c5919f7dfee7a5cfbe77d6c5ba5dd852d78937e568e3ce",issuer="CN=Cassandra Issuing CA 2026,O=Example Corp",serialnumber="69",subject="CN=cass-01.db.internal",subjectalternative="cass-01.db.internal"} 1
probe_success 1
probe_tls_cipher_info{cipher="TLS_AES_128_GCM_SHA256"} 1
probe_tls_key_exchange_info{key_exchange="X25519MLKEM768"} 1
probe_tls_version_info{version="TLS 1.3"} 1
```

**`insecure_skip_verify: true` on a healthy port (Scenario 6A)** - notice the `-6.21355968e+10` sentinel timestamp:

```text
probe_ssl_earliest_cert_expiry 1.801814823e+09
probe_ssl_last_chain_expiry_timestamp_seconds -6.21355968e+10
probe_success 1
```

## Configuring Blackbox Exporter and Prometheus for Cassandra TLS

### 1. Blackbox Exporter Modules (`blackbox.yml`)

Create distinct TCP modules for CQL server-TLS, CQL mTLS, and internode mTLS so each port role trusts only its expected CA and presents the right client identity. Keep these probe target `tls_config` certificates strictly separate from Blackbox Exporter's own `--web.config.file` listener TLS (see [How to Keep Blackbox Exporter TLS Settings Separate from Probe Target mTLS](https://oneuptime.com/blog/post/2026-12-06-keep-blackbox-exporter-tls-separate-from-probe-target-mtls/view)).

If your cluster uses an internal enterprise PKI, mount the CA bundle via `ca_file` as covered in [Fix Blackbox Exporter x509: Certificate Signed by Unknown Authority](https://oneuptime.com/blog/post/2026-08-26-blackbox-exporter-x509-unknown-authority-private-ca/view). For mTLS client key rotation patterns, see [How to Monitor mTLS Endpoints with a Client Certificate and Private Key](https://oneuptime.com/blog/post/2026-08-26-monitor-mtls-endpoints-client-certificate-private-key/view).

```yaml
# /etc/blackbox_exporter/blackbox.yml
modules:
  # Client-to-node CQL TLS (port 9042 or legacy native_transport_port_ssl 9142)
  # Use when client_encryption_options.enabled: true and require_client_auth: false
  cassandra_cql_tls:
    prober: tcp
    timeout: 5s
    tcp:
      preferred_ip_protocol: ip4
      ip_protocol_fallback: true
      tls: true
      tls_config:
        ca_file: /etc/blackbox_exporter/certs/cassandra-cql-ca.crt
        insecure_skip_verify: false
        min_version: TLS12

  # Client-to-node CQL mTLS (port 9042/9142 when client_encryption_options.require_client_auth: true)
  cassandra_cql_mtls:
    prober: tcp
    timeout: 5s
    tcp:
      preferred_ip_protocol: ip4
      ip_protocol_fallback: true
      tls: true
      tls_config:
        ca_file: /etc/blackbox_exporter/certs/cassandra-cql-ca.crt
        cert_file: /etc/blackbox_exporter/certs/blackbox-cql-client.crt
        key_file: /etc/blackbox_exporter/certs/blackbox-cql-client.key
        insecure_skip_verify: false
        min_version: TLS12

  # Node-to-node internode TLS/mTLS (port 7000 on Cassandra 4.0+/5.0, or legacy ssl_storage_port 7001)
  # Keep separate from CQL because server_encryption_options often uses its own CA and truststore
  cassandra_internode_mtls:
    prober: tcp
    timeout: 5s
    tcp:
      preferred_ip_protocol: ip4
      ip_protocol_fallback: true
      tls: true
      tls_config:
        ca_file: /etc/blackbox_exporter/certs/cassandra-internode-ca.crt
        cert_file: /etc/blackbox_exporter/certs/blackbox-internode-client.crt
        key_file: /etc/blackbox_exporter/certs/blackbox-internode-client.key
        insecure_skip_verify: false
        min_version: TLS12
```

Notice that `server_name` is intentionally omitted in all three modules. That allows `prober/tcp.go` to default `ServerName` to each node's FQDN from `target`, or to accept per-target `?hostname=` overrides when dialing by IP.

Validate the file before reloading Blackbox Exporter:

```bash
blackbox_exporter --config.file=/etc/blackbox_exporter/blackbox.yml --config.check
```

### 2. Prometheus Scrape Configuration (`prometheus.yml`)

Use separate scrape jobs for CQL and internode ports, attach cluster/datacenter/port-role labels for clean alert routing, and use `__param_hostname` if your service discovery yields raw IP addresses against FQDN-only certificates:

```yaml
# /etc/prometheus/prometheus.yml
global:
  scrape_interval: 60s
  evaluation_interval: 60s

rule_files:
  - /etc/prometheus/rules/cassandra-tls-alerts.yml

scrape_configs:
  # 1. Cassandra client-to-node CQL TLS (port 9042 or legacy 9142)
  - job_name: blackbox-cassandra-cql
    scrape_interval: 60s
    scrape_timeout: 15s
    metrics_path: /probe
    params:
      module: [cassandra_cql_tls]
    static_configs:
      - targets:
          - cass-01.db.internal:9042
          - cass-02.db.internal:9042
          - cass-03.db.internal:9042
        labels:
          cassandra_cluster: prod-orders
          cassandra_dc: us-east-1
          cassandra_port_role: cql
          module: cassandra_cql_tls
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: blackbox-exporter.monitoring.svc:9115

  # 2. Cassandra node-to-node internode TLS/mTLS (port 7000 on 4.0+/5.0, or legacy 7001)
  - job_name: blackbox-cassandra-internode
    scrape_interval: 60s
    scrape_timeout: 15s
    metrics_path: /probe
    params:
      module: [cassandra_internode_mtls]
    static_configs:
      - targets:
          - cass-01.db.internal:7000
          - cass-02.db.internal:7000
          - cass-03.db.internal:7000
        labels:
          cassandra_cluster: prod-orders
          cassandra_dc: us-east-1
          cassandra_port_role: internode
          module: cassandra_internode_mtls
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: blackbox-exporter.monitoring.svc:9115

  # 3. IP-based discovery where node certs only contain FQDN SANs (passes ?hostname=<fqdn>)
  - job_name: blackbox-cassandra-cql-by-ip
    scrape_interval: 60s
    scrape_timeout: 15s
    metrics_path: /probe
    params:
      module: [cassandra_cql_tls]
    static_configs:
      - targets:
          - 10.24.1.11:9042
        labels:
          tls_server_name: cass-01.db.internal
          cassandra_cluster: prod-orders
          cassandra_dc: us-east-1
          cassandra_port_role: cql
          module: cassandra_cql_tls
      - targets:
          - 10.24.1.12:9042
        labels:
          tls_server_name: cass-02.db.internal
          cassandra_cluster: prod-orders
          cassandra_dc: us-east-1
          cassandra_port_role: cql
          module: cassandra_cql_tls
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [tls_server_name]
        target_label: __param_hostname
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: blackbox-exporter.monitoring.svc:9115
```

> **Firewall and network policy note:** Ensure your Blackbox Exporter host or Pod has egress TCP access to `9042`/`9142` and `7000`/`7001` on every Cassandra node. In Kubernetes (for example with K8ssandra / cass-operator), also check any `NetworkPolicy` restricting `storage_port` (`7000`) to peer Cassandra Pods only.

## Writing PromQL Alerts and Unit Tests for Cassandra TLS

A complete Cassandra TLS alerting policy needs five rules working together:

1. **Warning (< 30 days)** and **Critical (< 7 days)** on `probe_ssl_earliest_cert_expiry - time()` (see [How to Alert on probe_ssl_earliest_cert_expiry with Prometheus Blackbox Exporter](https://oneuptime.com/blog/post/2026-08-26-alert-probe-ssl-earliest-cert-expiry-prometheus-blackbox-exporter/view) for deeper PromQL countdown patterns).
2. **Verified trust anchor expiry (< 14 days)** on `probe_ssl_last_chain_expiry_timestamp_seconds - time()` guarded by both `probe_ssl_last_chain_expiry_timestamp_seconds > 0` (so a misconfigured `insecure_skip_verify: true` module never triggers a bogus `-62135596800` alert) and `probe_ssl_last_chain_expiry_timestamp_seconds < probe_ssl_earliest_cert_expiry`. Because `VerifiedChains` includes the leaf and intermediates as well as the local root CA in `ca_file`, requiring `< probe_ssl_earliest_cert_expiry` scopes this rule specifically to expiring trust anchors that `PeerCertificates` cannot see - preventing a 10-day leaf certificate from prematurely paging as `critical` at 14 days or firing duplicate critical pages under 7 days. Notice also that `(expiry - time()) < 14 * 86400` sits on the **left** side of `and` so `$value` holds the remaining duration in seconds (not the raw Unix epoch timestamp) when formatted by `humanizeDuration`.
3. **Handshake failure (`probe_success == 0 and up == 1`)** so you still get paged immediately if a certificate has already expired, a CA rotated unexpectedly, a SAN broke, or mTLS failed - precisely when `probe_ssl_earliest_cert_expiry` disappears from the scrape output. Using full-label matching (`and up == 1`) matches all target labels (`job`, `instance`, `module`, `cassandra_port_role`) without risking `many-to-many` collisions if multiple probe modules ever share a job.
4. **Blackbox Exporter scrape failure (`up == 0`)** kept distinct from target handshake failures (see [Alert Separately on Blackbox Scrape Failures and Target Probe Failures](https://oneuptime.com/blog/post/2026-12-04-alert-separately-blackbox-scrape-vs-target-probe-failures/view)).

```yaml
# /etc/prometheus/rules/cassandra-tls-alerts.yml
groups:
  - name: cassandra-tls-expiry
    interval: 1m
    rules:
      - alert: CassandraTLSCertExpiringWarning
        expr: |
          (probe_ssl_earliest_cert_expiry{job=~"blackbox-cassandra-.*"} - time()) < 30 * 86400
          and (probe_ssl_earliest_cert_expiry{job=~"blackbox-cassandra-.*"} - time()) >= 7 * 86400
          and probe_success{job=~"blackbox-cassandra-.*"} == 1
        for: 15m
        labels:
          severity: warning
          component: cassandra-tls
        annotations:
          summary: "Cassandra TLS certificate expires in < 30 days on {{ $labels.instance }} ({{ $labels.cassandra_port_role }})"
          description: "The earliest expiring certificate in the TLS chain served by {{ $labels.instance }} (cluster={{ $labels.cassandra_cluster }}, dc={{ $labels.cassandra_dc }}, role={{ $labels.cassandra_port_role }}) expires in {{ $value | humanizeDuration }}. Rotate the keystore and run nodetool reloadssl."

      - alert: CassandraTLSCertExpiringCritical
        expr: |
          (probe_ssl_earliest_cert_expiry{job=~"blackbox-cassandra-.*"} - time()) < 7 * 86400
          and probe_success{job=~"blackbox-cassandra-.*"} == 1
        for: 5m
        labels:
          severity: critical
          component: cassandra-tls
        annotations:
          summary: "CRITICAL: Cassandra TLS certificate expires in < 7 days on {{ $labels.instance }} ({{ $labels.cassandra_port_role }})"
          description: "Certificate chain on {{ $labels.instance }} (cluster={{ $labels.cassandra_cluster }}, dc={{ $labels.cassandra_dc }}, role={{ $labels.cassandra_port_role }}) has {{ $value | humanizeDuration }} remaining. Immediate certificate rotation required to avoid CQL or internode gossip outage."

      - alert: CassandraTLSVerifiedChainExpiring
        expr: |
          (probe_ssl_last_chain_expiry_timestamp_seconds{job=~"blackbox-cassandra-.*"} - time()) < 14 * 86400
          and probe_ssl_last_chain_expiry_timestamp_seconds{job=~"blackbox-cassandra-.*"} > 0
          and probe_ssl_last_chain_expiry_timestamp_seconds{job=~"blackbox-cassandra-.*"} < probe_ssl_earliest_cert_expiry{job=~"blackbox-cassandra-.*"}
          and probe_success{job=~"blackbox-cassandra-.*"} == 1
        for: 15m
        labels:
          severity: critical
          component: cassandra-tls
        annotations:
          summary: "Verified TLS trust anchor expires in < 14 days on {{ $labels.instance }} ({{ $labels.cassandra_port_role }})"
          description: "A truststore root or trust-anchor certificate in the verified chain for {{ $labels.instance }} ({{ $labels.cassandra_port_role }}) expires in {{ $value | humanizeDuration }}, sooner than the wire chain served by Cassandra."

      - alert: CassandraTLSProbeHandshakeFailed
        expr: |
          probe_success{job=~"blackbox-cassandra-.*"} == 0
          and up{job=~"blackbox-cassandra-.*"} == 1
        for: 5m
        labels:
          severity: critical
          component: cassandra-tls
        annotations:
          summary: "Cassandra TLS handshake failed on {{ $labels.instance }} ({{ $labels.cassandra_port_role }})"
          description: "Blackbox TCP TLS probe failed against {{ $labels.instance }} (cluster={{ $labels.cassandra_cluster }}, role={{ $labels.cassandra_port_role }}). Because Blackbox omits probe_ssl_earliest_cert_expiry when tls.DialWithDialer fails, inspect /probe?target={{ $labels.instance }}&module={{ $labels.module }}&debug=true for expired certs, untrusted CA, SAN mismatch, or mTLS rejection."

      - alert: CassandraTLSBlackboxScrapeFailed
        expr: up{job=~"blackbox-cassandra-.*"} == 0
        for: 3m
        labels:
          severity: warning
          component: monitoring
        annotations:
          summary: "Prometheus cannot scrape Blackbox Exporter for {{ $labels.instance }}"
          description: "The scrape of Blackbox Exporter itself failed (up == 0) for Cassandra target {{ $labels.instance }}. Check Blackbox Exporter health before assuming Cassandra TLS is broken."
```

### Unit-Testing Your Alert Rules with `promtool`

Never push expiry PromQL rules straight to production without testing edge cases like missing expiry metrics on expired handshakes, expiring trust-anchor root CAs, the `-62135596800` `insecure_skip_verify` sentinel, and multi-port differentiation (`9042` healthy while `7000` is critical on the same node):

```yaml
# cassandra-tls-alerts-test.yml
rule_files:
  - cassandra-tls-alerts.yml

evaluation_interval: 1m

tests:
  - interval: 1m
    input_series:
      # 1. Healthy CQL port 9042 (60d remaining at t=20m -> 5184000 + 1200)
      - series: 'up{job="blackbox-cassandra-cql",instance="cass-01.db.internal:9042",cassandra_cluster="prod-orders",cassandra_dc="us-east-1",cassandra_port_role="cql",module="cassandra_cql_tls"}'
        values: '1+0x25'
      - series: 'probe_success{job="blackbox-cassandra-cql",instance="cass-01.db.internal:9042",cassandra_cluster="prod-orders",cassandra_dc="us-east-1",cassandra_port_role="cql",module="cassandra_cql_tls"}'
        values: '1+0x25'
      - series: 'probe_ssl_earliest_cert_expiry{job="blackbox-cassandra-cql",instance="cass-01.db.internal:9042",cassandra_cluster="prod-orders",cassandra_dc="us-east-1",cassandra_port_role="cql",module="cassandra_cql_tls"}'
        values: '5185200+0x25'
      - series: 'probe_ssl_last_chain_expiry_timestamp_seconds{job="blackbox-cassandra-cql",instance="cass-01.db.internal:9042",cassandra_cluster="prod-orders",cassandra_dc="us-east-1",cassandra_port_role="cql",module="cassandra_cql_tls"}'
        values: '5185200+0x25'

      # 2. Warning CQL port 9042 (10d remaining at t=20m -> 864000 + 1200; must fire ONLY Warning, not VerifiedChainExpiring)
      - series: 'up{job="blackbox-cassandra-cql",instance="cass-02.db.internal:9042",cassandra_cluster="prod-orders",cassandra_dc="us-east-1",cassandra_port_role="cql",module="cassandra_cql_tls"}'
        values: '1+0x25'
      - series: 'probe_success{job="blackbox-cassandra-cql",instance="cass-02.db.internal:9042",cassandra_cluster="prod-orders",cassandra_dc="us-east-1",cassandra_port_role="cql",module="cassandra_cql_tls"}'
        values: '1+0x25'
      - series: 'probe_ssl_earliest_cert_expiry{job="blackbox-cassandra-cql",instance="cass-02.db.internal:9042",cassandra_cluster="prod-orders",cassandra_dc="us-east-1",cassandra_port_role="cql",module="cassandra_cql_tls"}'
        values: '865200+0x25'
      - series: 'probe_ssl_last_chain_expiry_timestamp_seconds{job="blackbox-cassandra-cql",instance="cass-02.db.internal:9042",cassandra_cluster="prod-orders",cassandra_dc="us-east-1",cassandra_port_role="cql",module="cassandra_cql_tls"}'
        values: '865200+0x25'

      # 3. Critical internode port 7000 on cass-01 (5d remaining while CQL 9042 is healthy; fires ONLY Critical)
      - series: 'up{job="blackbox-cassandra-internode",instance="cass-01.db.internal:7000",cassandra_cluster="prod-orders",cassandra_dc="us-east-1",cassandra_port_role="internode",module="cassandra_internode_mtls"}'
        values: '1+0x25'
      - series: 'probe_success{job="blackbox-cassandra-internode",instance="cass-01.db.internal:7000",cassandra_cluster="prod-orders",cassandra_dc="us-east-1",cassandra_port_role="internode",module="cassandra_internode_mtls"}'
        values: '1+0x25'
      - series: 'probe_ssl_earliest_cert_expiry{job="blackbox-cassandra-internode",instance="cass-01.db.internal:7000",cassandra_cluster="prod-orders",cassandra_dc="us-east-1",cassandra_port_role="internode",module="cassandra_internode_mtls"}'
        values: '433200+0x25'
      - series: 'probe_ssl_last_chain_expiry_timestamp_seconds{job="blackbox-cassandra-internode",instance="cass-01.db.internal:7000",cassandra_cluster="prod-orders",cassandra_dc="us-east-1",cassandra_port_role="internode",module="cassandra_internode_mtls"}'
        values: '433200+0x25'

      # 4. Expiring local truststore root CA (60d wire cert, 10d root CA in ca_file -> fires ONLY VerifiedChainExpiring)
      - series: 'up{job="blackbox-cassandra-cql",instance="cass-05.db.internal:9042",cassandra_cluster="prod-orders",cassandra_dc="us-east-1",cassandra_port_role="cql",module="cassandra_cql_tls"}'
        values: '1+0x25'
      - series: 'probe_success{job="blackbox-cassandra-cql",instance="cass-05.db.internal:9042",cassandra_cluster="prod-orders",cassandra_dc="us-east-1",cassandra_port_role="cql",module="cassandra_cql_tls"}'
        values: '1+0x25'
      - series: 'probe_ssl_earliest_cert_expiry{job="blackbox-cassandra-cql",instance="cass-05.db.internal:9042",cassandra_cluster="prod-orders",cassandra_dc="us-east-1",cassandra_port_role="cql",module="cassandra_cql_tls"}'
        values: '5185200+0x25'
      - series: 'probe_ssl_last_chain_expiry_timestamp_seconds{job="blackbox-cassandra-cql",instance="cass-05.db.internal:9042",cassandra_cluster="prod-orders",cassandra_dc="us-east-1",cassandra_port_role="cql",module="cassandra_cql_tls"}'
        values: '865200+0x25'

      # 5. Misconfigured insecure_skip_verify: true emits -62135596800 (must NOT fire VerifiedChainExpiring thanks to > 0 guard)
      - series: 'up{job="blackbox-cassandra-cql",instance="cass-06.db.internal:9042",cassandra_cluster="prod-orders",cassandra_dc="us-east-1",cassandra_port_role="cql",module="cassandra_cql_tls"}'
        values: '1+0x25'
      - series: 'probe_success{job="blackbox-cassandra-cql",instance="cass-06.db.internal:9042",cassandra_cluster="prod-orders",cassandra_dc="us-east-1",cassandra_port_role="cql",module="cassandra_cql_tls"}'
        values: '1+0x25'
      - series: 'probe_ssl_earliest_cert_expiry{job="blackbox-cassandra-cql",instance="cass-06.db.internal:9042",cassandra_cluster="prod-orders",cassandra_dc="us-east-1",cassandra_port_role="cql",module="cassandra_cql_tls"}'
        values: '5185200+0x25'
      - series: 'probe_ssl_last_chain_expiry_timestamp_seconds{job="blackbox-cassandra-cql",instance="cass-06.db.internal:9042",cassandra_cluster="prod-orders",cassandra_dc="us-east-1",cassandra_port_role="cql",module="cassandra_cql_tls"}'
        values: '-62135596800+0x25'

      # 6. Expired cert or TLS 1.2 mTLS rejection on port 7001: probe_success=0 and NO expiry metric
      - series: 'up{job="blackbox-cassandra-internode",instance="cass-03.db.internal:7001",cassandra_cluster="prod-orders",cassandra_dc="us-east-1",cassandra_port_role="internode",module="cassandra_internode_mtls"}'
        values: '1+0x25'
      - series: 'probe_success{job="blackbox-cassandra-internode",instance="cass-03.db.internal:7001",cassandra_cluster="prod-orders",cassandra_dc="us-east-1",cassandra_port_role="internode",module="cassandra_internode_mtls"}'
        values: '0+0x25'

      # 7. Blackbox Exporter scrape itself failed (up=0)
      - series: 'up{job="blackbox-cassandra-cql",instance="cass-04.db.internal:9042",cassandra_cluster="prod-orders",cassandra_dc="us-east-1",cassandra_port_role="cql",module="cassandra_cql_tls"}'
        values: '0+0x25'

    alert_rule_test:
      - eval_time: 20m
        alertname: CassandraTLSCertExpiringWarning
        exp_alerts:
          - exp_labels:
              severity: warning
              component: cassandra-tls
              job: blackbox-cassandra-cql
              instance: cass-02.db.internal:9042
              cassandra_cluster: prod-orders
              cassandra_dc: us-east-1
              cassandra_port_role: cql
              module: cassandra_cql_tls
            exp_annotations:
              summary: "Cassandra TLS certificate expires in < 30 days on cass-02.db.internal:9042 (cql)"
              description: "The earliest expiring certificate in the TLS chain served by cass-02.db.internal:9042 (cluster=prod-orders, dc=us-east-1, role=cql) expires in 10d 0h 0m 0s. Rotate the keystore and run nodetool reloadssl."

      - eval_time: 20m
        alertname: CassandraTLSCertExpiringCritical
        exp_alerts:
          - exp_labels:
              severity: critical
              component: cassandra-tls
              job: blackbox-cassandra-internode
              instance: cass-01.db.internal:7000
              cassandra_cluster: prod-orders
              cassandra_dc: us-east-1
              cassandra_port_role: internode
              module: cassandra_internode_mtls
            exp_annotations:
              summary: "CRITICAL: Cassandra TLS certificate expires in < 7 days on cass-01.db.internal:7000 (internode)"
              description: "Certificate chain on cass-01.db.internal:7000 (cluster=prod-orders, dc=us-east-1, role=internode) has 5d 0h 0m 0s remaining. Immediate certificate rotation required to avoid CQL or internode gossip outage."

      - eval_time: 20m
        alertname: CassandraTLSVerifiedChainExpiring
        exp_alerts:
          - exp_labels:
              severity: critical
              component: cassandra-tls
              job: blackbox-cassandra-cql
              instance: cass-05.db.internal:9042
              cassandra_cluster: prod-orders
              cassandra_dc: us-east-1
              cassandra_port_role: cql
              module: cassandra_cql_tls
            exp_annotations:
              summary: "Verified TLS trust anchor expires in < 14 days on cass-05.db.internal:9042 (cql)"
              description: "A truststore root or trust-anchor certificate in the verified chain for cass-05.db.internal:9042 (cql) expires in 10d 0h 0m 0s, sooner than the wire chain served by Cassandra."

      - eval_time: 20m
        alertname: CassandraTLSProbeHandshakeFailed
        exp_alerts:
          - exp_labels:
              severity: critical
              component: cassandra-tls
              job: blackbox-cassandra-internode
              instance: cass-03.db.internal:7001
              cassandra_cluster: prod-orders
              cassandra_dc: us-east-1
              cassandra_port_role: internode
              module: cassandra_internode_mtls
            exp_annotations:
              summary: "Cassandra TLS handshake failed on cass-03.db.internal:7001 (internode)"
              description: "Blackbox TCP TLS probe failed against cass-03.db.internal:7001 (cluster=prod-orders, role=internode). Because Blackbox omits probe_ssl_earliest_cert_expiry when tls.DialWithDialer fails, inspect /probe?target=cass-03.db.internal:7001&module=cassandra_internode_mtls&debug=true for expired certs, untrusted CA, SAN mismatch, or mTLS rejection."

      - eval_time: 20m
        alertname: CassandraTLSBlackboxScrapeFailed
        exp_alerts:
          - exp_labels:
              severity: warning
              component: monitoring
              job: blackbox-cassandra-cql
              instance: cass-04.db.internal:9042
              cassandra_cluster: prod-orders
              cassandra_dc: us-east-1
              cassandra_port_role: cql
              module: cassandra_cql_tls
            exp_annotations:
              summary: "Prometheus cannot scrape Blackbox Exporter for cass-04.db.internal:9042"
              description: "The scrape of Blackbox Exporter itself failed (up == 0) for Cassandra target cass-04.db.internal:9042. Check Blackbox Exporter health before assuming Cassandra TLS is broken."
```

Run `promtool` (verified with `promtool v3.16.0`) to check syntax and execute all five alert rules against all seven test scenarios:

```bash
promtool check config /etc/prometheus/prometheus.yml
promtool check rules /etc/prometheus/rules/cassandra-tls-alerts.yml
promtool test rules cassandra-tls-alerts-test.yml
```

### Alert Severity and Operator Runbook

| Alert Name | Trigger Condition | Severity | Operator Action |
| :--- | :--- | :--- | :--- |
| `CassandraTLSCertExpiringWarning` | `7d <= expiry < 30d` and `probe_success == 1` | `warning` | Check whether leaf or intermediate is expiring; schedule certificate renewal and update the JKS/PKCS12/PEM keystore |
| `CassandraTLSVerifiedChainExpiring` | Verified trust anchor `< 14d` (earlier than wire chain, with `> 0` guard) | `critical` | Inspect truststore root CA expiry; distribute updated CA bundle to clients, peers, and Blackbox `ca_file` |
| `CassandraTLSCertExpiringCritical` | `expiry < 7d` and `probe_success == 1` | `critical` | Rotate keystore immediately on affected nodes, run `nodetool reloadssl` (Cassandra 4.0+/5.0), confirm `serialnumber` updates |
| `CassandraTLSProbeHandshakeFailed` | `probe_success == 0` while `up == 1` | `critical` | Hit `/probe?debug=true` immediately to classify expired cert, CA mismatch, SAN mismatch, mTLS rejection, or stopped Cassandra process |
| `CassandraTLSBlackboxScrapeFailed` | `up == 0` | `warning` | Check Blackbox Exporter pod/service health and network reachability before escalating to the Cassandra DBA team |

## Routing Alerts and Adding Out-of-Band Verification with OneUptime

Once Prometheus evaluates your Cassandra TLS rules, route Alertmanager notifications into [OneUptime](https://oneuptime.com/docs/en/integrations/prometheus-alertmanager) using an [Incoming Request Monitor](https://oneuptime.com/docs/en/monitor/incoming-request-monitor). Alertmanager POSTs alert payloads directly to the monitor's webhook URL (`https://oneuptime.com/heartbeat/{secret-key}`); configuring the monitor's grouping key to `requestBody.alerts[*].fingerprint` ensures each firing Cassandra node and port opens its own incident and automatically resolves once the rotated certificate passes Blackbox verification (`send_resolved: true`).

```mermaid
flowchart LR
  C["Cassandra Ring (9042/9142 + 7000/7001)"] -->|"TLS cert chain + handshake"| BB["Blackbox Exporter v0.30.0"]
  BB -->|"probe_ssl_* and probe_success"| PR["Prometheus Rules (30d / 14d / 7d / Handshake Failed)"]
  PR -->|"Firing + Resolved Alerts"| AM["Alertmanager"]
  AM -->|"Warning webhook"| OUW["OneUptime Incoming Request Monitor (Warning)"]
  AM -->|"Critical webhook (send_resolved: true)"| OUC["OneUptime Incoming Request Monitor (Critical / Pager)"]
  OUC -->|"Page + Auto-Resolve"| OC["On-Call SRE Team"]
```

Here is a minimal `alertmanager.yml` verified with `amtool v0.35.1 check-config`:

```yaml
# /etc/alertmanager/alertmanager.yml
global:
  resolve_timeout: 5m

route:
  # Default receiver also handles CassandraTLSBlackboxScrapeFailed (component="monitoring")
  receiver: oneuptime-cassandra-tls
  group_by: [alertname, cassandra_cluster, cassandra_port_role]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  routes:
    - matchers:
        - component="cassandra-tls"
        - severity="critical"
      receiver: oneuptime-cassandra-tls-critical
      repeat_interval: 1h
    - matchers:
        - component="cassandra-tls"
        - severity="warning"
      receiver: oneuptime-cassandra-tls
      repeat_interval: 12h

inhibit_rules:
  # Suppress warning alerts only when a critical TLS alert is firing for the exact
  # same host:port and role - never let port 7000/7001 mask port 9042 on the same node.
  - source_matchers:
      - component="cassandra-tls"
      - severity="critical"
    target_matchers:
      - component="cassandra-tls"
      - severity="warning"
    equal: [cassandra_cluster, instance, cassandra_port_role]

receivers:
  - name: oneuptime-cassandra-tls
    webhook_configs:
      - url: "https://oneuptime.com/heartbeat/REPLACE_WITH_WARNING_SECRET_KEY"
        send_resolved: true
  - name: oneuptime-cassandra-tls-critical
    webhook_configs:
      - url: "https://oneuptime.com/heartbeat/REPLACE_WITH_CRITICAL_SECRET_KEY"
        send_resolved: true
```

Validate before reloading Alertmanager:

```bash
amtool check-config /etc/alertmanager/alertmanager.yml
```

For defense in depth - especially if your Prometheus and Blackbox stack runs in the same region or VPC as Cassandra - you can also run a self-hosted [OneUptime Custom Probe](https://oneuptime.com/docs/en/probe/custom-probe) with OneUptime's [Port Monitor](https://oneuptime.com/docs/en/monitor/port-monitor) (for raw TCP reachability on `9042`/`7000`/`7001`) and [SSL Certificate Monitor](https://oneuptime.com/docs/en/monitor/ssl-certificate-monitor) (targeting `https://cass-01.db.internal:9042` for non-mTLS CQL TLS endpoints; note that for private-CA certificates you should build criteria on `Is Expired Certificate` and `Expires In Days` rather than browser-CA `Is Valid Certificate`, and set `PROBE_CERTIFICATE_REVOCATION_CHECK_ENABLED=false` on air-gapped custom probes).

## Verifying and Troubleshooting Cassandra TLS Probes

### 1. Cross-Check Blackbox Output Against `openssl s_client`

Save this Bash helper (tested on Bash 3.2+, `shellcheck -s bash`, OpenSSL 3/4, and macOS LibreSSL) to run a Blackbox debug probe and an `openssl s_client` certificate inspection side by side:

```bash
#!/usr/bin/env bash
set -euo pipefail

BLACKBOX_URL="${BLACKBOX_URL:-http://127.0.0.1:9115}"
TARGET="${1:?Usage: $0 <host:port> <module> [ca_file] [servername]}"
MODULE="${2:?Usage: $0 <host:port> <module> [ca_file] [servername]}"
CA_FILE="${3:-}"

DEFAULT_HOST="${TARGET%:*}"
DEFAULT_HOST="${DEFAULT_HOST#[}"
DEFAULT_HOST="${DEFAULT_HOST%]}"
SERVERNAME="${4:-${DEFAULT_HOST}}"

echo "=== 1. Blackbox Exporter debug probe (${TARGET}, module=${MODULE}) ==="
CURL_ARGS=(
  -sS --fail -G
  --data-urlencode "target=${TARGET}"
  --data-urlencode "module=${MODULE}"
  --data-urlencode "debug=true"
)
if [ -n "${4:-}" ]; then
  CURL_ARGS+=(--data-urlencode "hostname=${SERVERNAME}")
fi
curl "${CURL_ARGS[@]}" "${BLACKBOX_URL}/probe"

echo ""
echo "=== 2. OpenSSL s_client direct certificate cross-check ==="
OPENSSL_ARGS=(-connect "${TARGET}" -servername "${SERVERNAME}")
if [ -n "${CA_FILE}" ]; then
  OPENSSL_ARGS+=(-CAfile "${CA_FILE}")
fi

CERT_PEM="$(openssl s_client "${OPENSSL_ARGS[@]}" </dev/null 2>/dev/null || true)"
if ! printf '%s\n' "${CERT_PEM}" | grep -q "BEGIN CERTIFICATE"; then
  echo "No leaf certificate returned by ${TARGET} (TCP refused, TLS 1.2 mTLS required, or handshake rejected)." >&2
  exit 1
fi

printf '%s\n' "${CERT_PEM}" | openssl x509 -noout -subject -issuer -dates
printf '%s\n' "${CERT_PEM}" | openssl x509 -noout -text \
  | awk '/X509v3 Subject Alternative Name/{print; getline; print}'
```

Run it against a CQL port or an IP target with a hostname override:

```bash
./verify-cassandra-tls.sh cass-01.db.internal:9042 cassandra_cql_tls /etc/blackbox_exporter/certs/cassandra-cql-ca.crt
./verify-cassandra-tls.sh 10.24.1.11:9042 cassandra_cql_tls /etc/blackbox_exporter/certs/cassandra-cql-ca.crt cass-01.db.internal
```

For internode mTLS ports (`7000`/`7001`), verify directly with OpenSSL 1.1.1+ / 3.x `openssl s_client` using your probe client certificate. Note that if your client certificate is signed by an intermediate CA, pass the intermediate certificate file via `-cert_chain` in OpenSSL (Go's `tls.LoadX509KeyPair` inside Blackbox automatically sends all certificates present in `cert_file`, whereas `openssl s_client -cert` sends only the leaf certificate and requires `-cert_chain` for the issuing intermediate; passing a leaf+intermediate bundle to both `-cert` and `-cert_chain` duplicates the leaf on the wire, and macOS's built-in LibreSSL does not support `-cert_chain`):

```bash
openssl s_client \
  -connect cass-01.db.internal:7000 \
  -servername cass-01.db.internal \
  -CAfile /etc/blackbox_exporter/certs/cassandra-internode-ca.crt \
  -cert /etc/blackbox_exporter/certs/blackbox-internode-client-leaf.crt \
  -cert_chain /etc/blackbox_exporter/certs/cassandra-internode-intermediate.crt \
  -key /etc/blackbox_exporter/certs/blackbox-internode-client.key \
  </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates
```

### 2. Confirm Zero-Downtime Certificate Rotation with `nodetool reloadssl`

Starting with Cassandra 4.0, Cassandra automatically polls file-based keystores and truststores every 10 minutes and hot-reloads updated certificates (provided the keystore password in `cassandra.yaml` has not changed). To apply a rotated certificate immediately without waiting 10 minutes or restarting the JVM:

```bash
nodetool reloadssl
```

Then immediately re-run the Blackbox debug probe and verify two fields in `probe_ssl_last_chain_info` and `probe_ssl_earliest_cert_expiry`:

1. `serialnumber` and `fingerprint_sha256` match the newly issued certificate.
2. `probe_ssl_earliest_cert_expiry` advances to the new `NotAfter` Unix timestamp and your OneUptime incident auto-resolves on the next Alertmanager evaluation cycle.

## Summary

- **Probe both Cassandra encryption surfaces:** Monitor client CQL ports (`9042` or legacy `9142`) and internode ports (`7000` on 4.0+/5.0 or legacy `7001`) with separate Blackbox TCP modules so an expiring internode keystore never blindsides your ring.
- **Keep `query_response` empty and `insecure_skip_verify: false`:** An empty `query_response` avoids hanging on binary CQL frames, while `ca_file` enables real chain verification and populates `probe_ssl_last_chain_expiry_timestamp_seconds` cleanly instead of emitting `-62135596800`.
- **Use `?hostname=` for IP-based targets:** When service discovery yields Cassandra node IPs whose certificates only list FQDN SANs, map the FQDN into `__param_hostname` rather than weakening TLS verification.
- **Provision client certs for mTLS ports:** Supply `cert_file` and `key_file` on any `require_client_auth: true` port so TLS 1.2 handshakes succeed and TLS 1.3 probes do not flood Cassandra logs with `SSLHandshakeException`.
- **Pair expiry countdown alerts with `probe_success == 0`:** Because `ProbeTCP` returns early when `tls.DialWithDialer` fails and omits all `probe_ssl_*` metrics, pairing countdown alerts with a handshake-failure rule guarantees you never go blind when a certificate actually expires.
