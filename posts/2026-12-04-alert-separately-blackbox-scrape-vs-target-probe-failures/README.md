# Alert Separately on Blackbox Scrape Failures and Target Probe Failures

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Blackbox Exporter, Alerting, Alertmanager, Observability

Description: Separate Blackbox Exporter scrape failures from real target probe outages using dedicated self-scraping, PromQL guards, Alertmanager inhibition, and promtool tests.

---

When a single Blackbox Exporter pod OOMKills in production, teams usually experience one of two opposite failures:

- **A 50-alert storm:** A broad `up == 0` alert fires once per probed URL, paging application teams for 50 "Endpoint Down" incidents when every external service is healthy and only the exporter died.
- **Complete silence:** Alerting relies only on `probe_success == 0`. When Blackbox Exporter crashes or rejects `/probe` requests with HTTP 400, Prometheus never writes `probe_success 0` - it marks `probe_success` stale instead. External monitoring goes dark without firing a single alert.

Both failures stem from conflating two independent hops in Prometheus's [multi-target exporter pattern](https://prometheus.io/docs/guides/multi-target-exporter/): the scrape between Prometheus and Blackbox Exporter (`up`), and the synthetic probe between Blackbox Exporter and the remote endpoint (`probe_success`).

Everything below was verified live against **Blackbox Exporter v0.29.1**, **Prometheus v3.16.0**, **Alertmanager v0.35.1**, and **Prometheus Operator v0.95.2** configuration schemas.

## Why `up` and `probe_success` Fail in Completely Different Ways

Blackbox Exporter sits in the middle of two HTTP hops. Prometheus controls the first hop (scraping `/metrics` or `/probe` on the exporter). Blackbox Exporter controls the second hop (probing the remote target over HTTP, TCP, DNS, ICMP, or gRPC).

```mermaid
flowchart LR
    P["Prometheus Server"] -->|"GET /metrics"| M["Blackbox Exporter (/metrics)"]
    P -->|"GET /probe?module=http_2xx&target=URL"| H["Blackbox Exporter (/probe)"]
    H -->|"HTTP / TCP / TLS / DNS probe"| T["Remote Target Endpoint"]

    M -.->|"Sets up{job=blackbox-exporter}"| S1["Exporter process health"]
    H -.->|"Sets up{job=blackbox-http}"| S2["Scrape hop health"]
    T -.->|"Sets probe_success (only if /probe returns HTTP 200)"| S3["Remote target health"]
```

Inspecting the upstream source explains the exact mechanics:

1. **Target probe fails, scrape succeeds (`up == 1`, `probe_success == 0`):** In [Blackbox Exporter v0.29.1 `prober/handler.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/prober/handler.go), once a valid `module` and `target` are parsed, the handler runs the probe inside a fresh registry, leaves `probe_success` at `0` when the prober returns `false`, and serves that registry via `promhttp.HandlerFor(...)` with **HTTP `200 OK`**. Even if DNS fails, TCP refuses the connection, TLS expires, or the remote endpoint returns HTTP 503, Blackbox still replies `200 OK` to Prometheus. Prometheus therefore writes `up == 1` and `probe_success == 0`.
2. **Exporter scrape fails (`up == 0`, `probe_success` becomes stale/absent):** If Blackbox Exporter crashes, is unreachable, times out before replying to Prometheus, or rejects the request with HTTP `400` (`Unknown module`, `Target parameter is missing`, `Unknown prober`, or conflicting `Host`/`hostname`) or HTTP `500` (malformed timeout header), the scrape itself fails. In [Prometheus v3.16.0 `scrape/scrape.go`](https://github.com/prometheus/prometheus/blob/v3.16.0/scrape/scrape.go), a failed scrape is treated like an empty scrape: Prometheus appends `StaleNaN` markers for every previously exported series (including `probe_success`) and records `up == 0`.

That produces a five-state truth table you can alert on cleanly:

| `/metrics` `up` | `/probe` `up` | `probe_success` | HTTP from `/probe` | Root Cause | Alert to Fire | Team Paged |
|---|---|---|---|---|---|---|
| `1` | `1` | `1` | `200 OK` | Exporter and target healthy | None | None |
| `1` | `1` | `0` | `200 OK` | Target failed probe (5xx, TLS, DNS, refused, timeout within budget) | `BlackboxTargetProbeFailed` | Application on-call |
| `1` | `0` | Stale / absent | `400`, `500`, or timeout | Single `/probe` scrape failed (bad `module=`, missing `target`, scrape timeout) | `BlackboxProbeScrapeFailed` | Platform / Observability |
| `0` | `0` (all targets) | Stale / absent | Connection refused / DNS error | Blackbox Exporter instance or prober pool is down | `BlackboxExporterDown` | Platform / Observability |
| Absent | `0` or `1` | Varies | Varies | Self-scrape job or `ServiceMonitor` stopped discovering the exporter | `BlackboxExporterTargetMissing` | Platform / Observability |

You can map every monitoring symptom through a single decision flow:

```mermaid
flowchart TD
    A["Check self-scrape: up{job='blackbox-exporter'}"] -->|"Series absent"| B["Fire BlackboxExporterTargetMissing (critical)"]
    A -->|"max by (prober) == 0"| C["Fire BlackboxExporterDown (critical) + Suppress /probe scrape alerts for this prober"]
    A -->|"max by (prober) == 1"| D["Check /probe scrape: up{job='blackbox-http'}"]
    D -->|"up == 0"| E["Fire BlackboxProbeScrapeFailed (warning) - check HTTP 400/500 or scrape_timeout"]
    D -->|"up == 1"| F["Check probe_success{job='blackbox-http'}"]
    F -->|"probe_success == 0"| G["Fire BlackboxTargetProbeFailed (critical) - real target outage"]
    F -->|"probe_success == 1"| H["Healthy - no alert"]
```

## Reproduce Both Failure Modes Locally

You can confirm how `/probe` and Prometheus behave in less than a minute with Blackbox Exporter v0.29.1 and Prometheus v3.16.0.

First, query a running `quay.io/prometheus/blackbox-exporter:v0.29.1` container across four requests: a healthy endpoint, an unreachable port, an unknown module, and the exporter's own `/metrics` endpoint:

```bash
docker network create bb-net
docker run -d --name bb-demo --network bb-net -p 19115:9115 \
  quay.io/prometheus/blackbox-exporter:v0.29.1

# 1. Healthy target -> HTTP 200, probe_success 1
curl -sS -i "http://127.0.0.1:19115/probe?module=http_2xx&target=http://127.0.0.1:9115/-/healthy" \
  | grep -E '^HTTP/|^probe_success|^probe_http_status_code'

# 2. Failing target -> HTTP 200, probe_success 0 (scrape STILL succeeded!)
curl -sS -i "http://127.0.0.1:19115/probe?module=http_2xx&target=http://127.0.0.1:1/unreachable" \
  | grep -E '^HTTP/|^probe_success|^probe_http_status_code'

# 3. Unknown module -> HTTP 400, no metrics emitted
curl -sS -i "http://127.0.0.1:19115/probe?module=http_typo&target=http://127.0.0.1:9115/-/healthy"

# 4. Exporter self-metrics -> tracks reload state and unknown modules
curl -sS "http://127.0.0.1:19115/metrics" \
  | grep -E '^(blackbox_exporter_config_last_reload_successful|blackbox_module_unknown_total)'
```

Observed output from Blackbox Exporter v0.29.1:

```text
# Request 1 (healthy target):
HTTP/1.1 200 OK
probe_http_status_code 200
probe_success 1

# Request 2 (unreachable target):
HTTP/1.1 200 OK
probe_http_status_code 0
probe_success 0

# Request 3 (unknown module):
HTTP/1.1 400 Bad Request
Unknown module "http_typo"

# Request 4 (/metrics):
blackbox_exporter_config_last_reload_successful 1
blackbox_module_unknown_total 1
```

Now notice what happens inside Prometheus v3.16.0 when it scrapes both `/metrics` and `/probe` (using the same `relabel_configs` pattern from the next section pointed at `bb-demo:9115` on `bb-net`) before and after `docker stop bb-demo`:

```text
=== STATE A: Blackbox Exporter RUNNING ===
--- up ---
blackbox-exporter  | bb-demo:9115                             | module=-         | prober=blackbox-us-east => up=1
blackbox-http      | http://127.0.0.1:1/unreachable           | module=http_2xx  | prober=blackbox-us-east => up=1
blackbox-http      | http://bb-demo:9115/-/healthy            | module=http_2xx  | prober=blackbox-us-east => up=1
blackbox-http      | http://bb-demo:9115/-/healthy#bad-module | module=http_typo | prober=blackbox-us-east => up=0

--- probe_success ---
blackbox-http      | http://127.0.0.1:1/unreachable           | module=http_2xx  | prober=blackbox-us-east => probe_success=0
blackbox-http      | http://bb-demo:9115/-/healthy            | module=http_2xx  | prober=blackbox-us-east => probe_success=1

--- /api/v1/targets lastError ---
blackbox-http      | http://bb-demo:9115/-/healthy#bad-module | health=down | lastError='server returned HTTP status 400 Bad Request'

=== STATE B: Blackbox Exporter STOPPED (crash / OOMKill) ===
--- up ---
blackbox-exporter  | bb-demo:9115                             | module=-         | prober=blackbox-us-east => up=0
blackbox-http      | http://127.0.0.1:1/unreachable           | module=http_2xx  | prober=blackbox-us-east => up=0
blackbox-http      | http://bb-demo:9115/-/healthy            | module=http_2xx  | prober=blackbox-us-east => up=0
blackbox-http      | http://bb-demo:9115/-/healthy#bad-module | module=http_typo | prober=blackbox-us-east => up=0

--- probe_success ---
(empty vector)
```

Look closely at State B: `probe_success` returned an **empty vector**. Any alert written solely as `probe_success == 0` stays silent while Blackbox Exporter is dead. And in State A, the unreachable target produced `up=1, probe_success=0`, while the typo module produced `up=0` with no `probe_success` sample at all.

## Separate the Self-Scrape Job from the Probe Job

Clean alerting starts in your scrape configuration. Follow three rules:

1. **Scrape Blackbox Exporter's own `/metrics` endpoint in a dedicated job** (`job="blackbox-exporter"`). That gives you `up{job="blackbox-exporter"}`, `blackbox_exporter_config_last_reload_successful` (from [`config/config.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/config/config.go)), and `blackbox_module_unknown_total` (from [`main.go`](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/main.go)).
2. **Attach a shared `prober` label to both jobs** (for example, `prober: blackbox-us-east` or `prober: blackbox-eu-west`). This shared join key lets PromQL and Alertmanager correlate a specific prober pool's `/metrics` health with its `/probe` scrapes without suppressing healthy probers in other regions.
3. **Preserve `instance`, `prober`, and `module` in `relabel_configs` (target relabeling), never in `metric_relabel_configs`.** According to the [Prometheus configuration docs](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#metric_relabel_configs), metric relabeling does not apply to automatically generated series such as `up`. Setting `instance` or `prober` in `metric_relabel_configs` breaks joins between `probe_success` and `up` because the two metrics end up with different label sets.

### Standard `prometheus.yml` Configuration

Save this as `prometheus.yml` and validate its syntax with `promtool check config --syntax-only prometheus.yml` (or run `promtool check config prometheus.yml` once `blackbox-alerts.yml` is in place at `/etc/prometheus/rules/blackbox-alerts.yml`):

```yaml
global:
  scrape_interval: 30s
  scrape_timeout: 10s
  evaluation_interval: 30s

rule_files:
  - /etc/prometheus/rules/blackbox-alerts.yml

scrape_configs:
  # 1. Self-scrape Blackbox Exporter's own /metrics endpoint
  - job_name: blackbox-exporter
    metrics_path: /metrics
    static_configs:
      - targets:
          - blackbox-us-east.internal:9115
        labels:
          prober: blackbox-us-east
      - targets:
          - blackbox-eu-west.internal:9115
        labels:
          prober: blackbox-eu-west

  # 2. Multi-target HTTP probes via /probe
  - job_name: blackbox-http
    metrics_path: /probe
    scrape_interval: 30s
    scrape_timeout: 10s
    params:
      module: [http_2xx]
    static_configs:
      - targets:
          - https://api.example.test/health
          - https://checkout.example.test/health
        labels:
          prober: blackbox-us-east
          __blackbox_address__: blackbox-us-east.internal:9115
      - targets:
          - https://api.example.test/health
          - https://checkout.example.test/health
        labels:
          prober: blackbox-eu-west
          __blackbox_address__: blackbox-eu-west.internal:9115
    relabel_configs:
      # Optional: allow per-target module label override if defined
      - source_labels: [module]
        regex: (.+)
        target_label: __param_module
      # Preserve the effective module name on both up and probe_success
      - source_labels: [__param_module]
        target_label: module
      # Pass target URL as ?target=<url> and keep it as the public instance label
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      # Route the scrape request to the matching regional Blackbox Exporter
      - source_labels: [__blackbox_address__]
        target_label: __address__
```

Keep your Blackbox module `timeout` lower than Prometheus's `scrape_timeout` (accounting for the default `0.5s` `--timeout-offset`), otherwise slow remote targets cause the HTTP request from Prometheus to time out and appear as a scrape failure (`up == 0`) instead of a target probe failure (`up == 1, probe_success == 0`). For the exact timeout budget calculation, see [Align Blackbox Probe Deadlines with Prometheus Scrape Timeouts](https://oneuptime.com/blog/post/2026-12-02-align-blackbox-probe-deadlines/view).

### Kubernetes Configuration with Prometheus Operator (`ServiceMonitor` + `Probe`)

On Kubernetes with kube-prometheus-stack or Prometheus Operator (verified against [v0.95.2 `pkg/prometheus/promcfg.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/promcfg.go)), watch out for two real-world traps in the official [prometheus-blackbox-exporter Helm chart](https://github.com/prometheus-community/helm-charts/blob/main/charts/prometheus-blackbox-exporter/values.yaml):

1. **`serviceMonitor.selfMonitor.enabled` defaults to `false`.** Teams routinely deploy the chart, configure probe targets, and never scrape `/metrics` at all.
2. **The chart's probe `ServiceMonitor` template sets `instance` in `metricRelabelings`** (see [`templates/servicemonitor.yaml`](https://github.com/prometheus-community/helm-charts/blob/main/charts/prometheus-blackbox-exporter/templates/servicemonitor.yaml)), which leaves `up` with the Blackbox pod IP while rewriting `probe_success` to the target URL.

The cleanest Kubernetes pattern is a dedicated `ServiceMonitor` for `/metrics` paired with Prometheus Operator's `Probe` CRD for `/probe`. The Operator's `Probe` generator automatically places `__param_target` and `instance` into `relabel_configs` so both `up` and `probe_success` share identical labels:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: blackbox-exporter-us-east-self
  namespace: monitoring
  labels:
    release: kube-prometheus-stack
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: prometheus-blackbox-exporter
      prober: blackbox-us-east
  endpoints:
    - port: http
      path: /metrics
      interval: 30s
      scrapeTimeout: 10s
      relabelings:
        - targetLabel: job
          replacement: blackbox-exporter
        - targetLabel: prober
          replacement: blackbox-us-east
---
apiVersion: monitoring.coreos.com/v1
kind: Probe
metadata:
  name: external-http-us-east
  namespace: monitoring
  labels:
    release: kube-prometheus-stack
spec:
  jobName: blackbox-http
  interval: 30s
  scrapeTimeout: 10s
  module: http_2xx
  prober:
    url: blackbox-exporter-us-east.monitoring.svc:9115
    path: /probe
  targets:
    staticConfig:
      static:
        - https://api.example.test/health
        - https://checkout.example.test/health
      labels:
        prober: blackbox-us-east
      relabelingConfigs:
        - sourceLabels: [__param_module]
          targetLabel: module
```

Note the CRD schema difference verified in Prometheus Operator v0.95.2: `ServiceMonitor` uses `spec.endpoints[].relabelings`, whereas `Probe` uses `spec.targets.staticConfig.relabelingConfigs`. If you must use a `ServiceMonitor` instead of a `Probe` CRD for fixed URLs, review [Restore Blackbox Target Parameters in a ServiceMonitor](https://oneuptime.com/blog/post/2026-12-02-restore-blackbox-servicemonitor-target/view) to make sure target parameters are not overwritten.

## Write Three-Tier Alerting Rules

Split your alerting rules into three explicit tiers:

1. **Tier 1 - Exporter health (`/metrics`):** Detects full prober pool outages (`max by (prober) (up) == 0`), partial replica loss in multi-replica Kubernetes Deployments (`up == 0` while `max by (prober) (up) == 1`), disappeared scrape targets (`absent(up{job="blackbox-exporter"})`), broken config reloads, and HTTP 400 unknown-module bursts.
2. **Tier 2 - Probe scrape health (`/probe` `up == 0`):** Catches per-target scrape failures (bad `module=`, missing `target`, scrape timeout exceeding budget, proxy error) while suppressing noise during a full prober pool outage using `unless on (prober) (max by (prober) (up{job="blackbox-exporter"}) == 0)`.
3. **Tier 3 - Remote target health (`probe_success == 0`):** Proves the `/probe` scrape itself returned HTTP 200 (`and on (job, instance, prober, module) (up{job="blackbox-http"} == 1)`) and the remote target failed.

Save this as `blackbox-alerts.yml` (on Kubernetes with Prometheus Operator, place the same `groups:` block directly under `spec:` of a `monitoring.coreos.com/v1` `PrometheusRule` resource):

```yaml
groups:
  - name: blackbox-exporter-health
    interval: 30s
    rules:
      - alert: BlackboxExporterDown
        expr: max by (prober) (up{job="blackbox-exporter"}) == 0
        for: 1m
        labels:
          severity: critical
          component: blackbox-exporter
        annotations:
          summary: "Blackbox Exporter prober {{ $labels.prober }} is down"
          description: "Prometheus cannot scrape /metrics for any Blackbox Exporter endpoint in prober pool {{ $labels.prober }}. Downstream /probe scrape alerts for this prober are suppressed."

      - alert: BlackboxExporterReplicaDown
        expr: |
          (up{job="blackbox-exporter"} == 0)
          and on (prober)
          (max by (prober) (up{job="blackbox-exporter"}) == 1)
        for: 2m
        labels:
          severity: warning
          component: blackbox-exporter
        annotations:
          summary: "Blackbox Exporter replica {{ $labels.instance }} is down ({{ $labels.prober }})"
          description: "One replica ({{ $labels.instance }}) in prober pool {{ $labels.prober }} failed its /metrics scrape, but at least one healthy replica is still serving probes."

      - alert: BlackboxExporterTargetMissing
        expr: absent(up{job="blackbox-exporter"})
        for: 2m
        labels:
          severity: critical
          component: blackbox-exporter
        annotations:
          summary: "No Blackbox Exporter /metrics targets discovered"
          description: "Prometheus has zero active scrape targets for job=blackbox-exporter. External synthetic monitoring may be completely dark."

      - alert: BlackboxExporterConfigReloadFailed
        expr: blackbox_exporter_config_last_reload_successful{job="blackbox-exporter"} == 0
        for: 2m
        labels:
          severity: warning
          component: blackbox-exporter
        annotations:
          summary: "Blackbox Exporter config reload failed on {{ $labels.instance }}"
          description: "Configuration validation failed during reload on {{ $labels.instance }} (prober {{ $labels.prober }}). The exporter continues serving its last valid blackbox.yml."

      - alert: BlackboxExporterUnknownModule
        expr: increase(blackbox_module_unknown_total{job="blackbox-exporter"}[5m]) > 0
        for: 1m
        labels:
          severity: warning
          component: blackbox-exporter
        annotations:
          summary: "Blackbox Exporter {{ $labels.instance }} rejected an unknown module"
          description: "Requests to /probe on {{ $labels.instance }} (prober {{ $labels.prober }}) referenced a module missing from blackbox.yml and returned HTTP 400."

  - name: blackbox-probe-health
    interval: 30s
    rules:
      - alert: BlackboxProbeScrapeFailed
        expr: |
          (up{job="blackbox-http"} == 0)
          unless on (prober)
          (max by (prober) (up{job="blackbox-exporter"}) == 0)
        for: 2m
        labels:
          severity: warning
          component: blackbox-scrape
        annotations:
          summary: "Blackbox /probe scrape failed for {{ $labels.instance }} via {{ $labels.prober }}"
          description: "Prometheus failed to scrape /probe for {{ $labels.instance }} (module={{ $labels.module }}, prober={{ $labels.prober }}) while Blackbox Exporter itself is up. Inspect target lastError for HTTP 400/500 or scrape timeout."

      - alert: BlackboxTargetProbeFailed
        expr: |
          (probe_success{job="blackbox-http"} == 0)
          and on (job, instance, prober, module)
          (up{job="blackbox-http"} == 1)
        for: 2m
        labels:
          severity: critical
          component: target-probe
        annotations:
          summary: "Endpoint probe failed: {{ $labels.instance }}"
          description: "Blackbox prober {{ $labels.prober }} completed module {{ $labels.module }} against {{ $labels.instance }} (HTTP 200 scrape) and observed probe_success=0."
```

### Why These Expressions Avoid Subtle Production Bugs

- **`max by (prober) (up{job="blackbox-exporter"}) == 0` handles both single-instance and multi-replica deployments:** On a single VM or 1-replica pod, `max` equals `up`. Behind a 2-replica Kubernetes Service, losing 1 pod fires only `BlackboxExporterReplicaDown` (warning) while keeping probe alerting active; losing both pods fires `BlackboxExporterDown` (critical).
- **`unless` fails open when `/metrics` disappears:** Compare `unless on (prober) (max by (prober) (up{job="blackbox-exporter"}) == 0)` against `and on (prober) (max by (prober) (up{job="blackbox-exporter"}) == 1)`. If someone breaks the `/metrics` ServiceMonitor or scales one regional prober pool to zero so `up{job="blackbox-exporter"}` vanishes for that pool, `and ... == 1` silently mutes `BlackboxProbeScrapeFailed`, whereas `unless ... == 0` continues alerting on failing `/probe` scrapes. In multi-region clusters where global `absent(up{job="blackbox-exporter"})` will not fire if another region stays up, you can also add a per-region `absent(up{job="blackbox-exporter", prober="blackbox-us-east"})` rule for each critical prober pool.
- **Shorter `for:` on `BlackboxExporterDown` (`1m`) than `BlackboxProbeScrapeFailed` (`2m`):** Because Prometheus staggers scrapes across targets, a `/probe` scrape can observe a crashed exporter 15 seconds before `/metrics` does. Giving `BlackboxExporterDown` a shorter `for:` window guarantees the exporter-down alert always wins the race.
- **Enriching `BlackboxTargetProbeFailed` with HTTP status codes:** Once your scrape vs. probe boundary is separated, you can swap the left side of `BlackboxTargetProbeFailed` to carry `probe_http_status_code` into `$value` using the pattern in [How to Include HTTP Status Codes in Blackbox Probe Alerts](https://oneuptime.com/blog/post/2026-11-15-how-to-include-http-status-codes-in-blackbox-probe-alerts/view). The same collection-boundary discipline also applies to host monitoring ([Host Down or Exporter Down?](https://oneuptime.com/blog/post/2026-07-31-host-down-vs-node-exporter-down/view)) and federated Prometheus topologies ([Alert on Broken Federation Links Separately from Prometheus Targets](https://oneuptime.com/blog/post/2026-11-30-how-to-alert-on-a-broken-federation-link-separately-from-downstream-prometheus-targets/view)).

## Add Alertmanager Inhibition and Routing

Even with PromQL `unless` guards in place, pair your rules with Alertmanager [`inhibit_rules`](https://prometheus.io/docs/alerting/latest/configuration/#inhibit_rule) and component-based routing. Inhibition protects you when:

- `BlackboxExporterTargetMissing` fires while `/probe` targets simultaneously fail,
- exporter health and probe rules evaluate in different Prometheus instances or ruler groups, or
- a flapping Blackbox pod briefly sends `BlackboxProbeScrapeFailed`, `BlackboxExporterReplicaDown`, or `BlackboxExporterUnknownModule` while `BlackboxExporterDown` is already active.

```mermaid
sequenceDiagram
    participant Prom as Prometheus
    participant AM as Alertmanager
    participant Plat as Platform On-Call
    participant App as App On-Call

    Note over Prom: blackbox-us-east crashes while checkout fails in EU-West
    Prom->>AM: Firing: BlackboxExporterDown (prober=blackbox-us-east)
    Prom->>AM: Firing: BlackboxProbeScrapeFailed x50 (prober=blackbox-us-east)
    Prom->>AM: Firing: BlackboxTargetProbeFailed (prober=blackbox-eu-west, checkout)

    AM->>AM: inhibit_rule matches equal=[prober]: mutes US-East BlackboxProbeScrapeFailed x50
    AM->>AM: EU-West alert has different prober + alertname: NOT inhibited
    AM->>Plat: 1 alert: BlackboxExporterDown (blackbox-us-east)
    AM->>App: 1 alert: BlackboxTargetProbeFailed (checkout via blackbox-eu-west)
```

Save this as `alertmanager.yml` using modern `source_matchers` / `target_matchers` syntax (compatible with Alertmanager v0.35.1 UTF-8 matcher parsing; legacy `source_match` / `target_match` keys are deprecated):

```yaml
global:
  resolve_timeout: 5m

route:
  receiver: platform-observability
  group_by: [alertname, prober]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  routes:
    - matchers:
        - component="target-probe"
      receiver: app-oncall
      group_by: [alertname, instance]
    - matchers:
        - component=~"blackbox-exporter|blackbox-scrape"
      receiver: platform-observability
      group_by: [alertname, prober]

inhibit_rules:
  # Mute per-target /probe scrape errors and degraded-replica warnings
  # ONLY for the specific prober pool that is completely down.
  - name: suppress-probe-scrapes-when-prober-down
    source_matchers:
      - alertname="BlackboxExporterDown"
    target_matchers:
      - alertname=~"BlackboxProbeScrapeFailed|BlackboxExporterReplicaDown|BlackboxExporterUnknownModule"
    equal:
      - prober

  # If zero /metrics targets are discovered globally, mute noisy scrape errors
  # until service discovery is repaired.
  - name: suppress-probe-scrapes-when-all-exporters-missing
    source_matchers:
      - alertname="BlackboxExporterTargetMissing"
    target_matchers:
      - alertname="BlackboxProbeScrapeFailed"

receivers:
  - name: app-oncall
    webhook_configs:
      - url: "https://oneuptime.com/api/incoming-request/app-oncall-token"
        send_resolved: true
  - name: platform-observability
    webhook_configs:
      - url: "https://oneuptime.com/api/incoming-request/platform-observability-token"
        send_resolved: true
```

Watch one Alertmanager trap documented in the [Alertmanager configuration reference](https://prometheus.io/docs/alerting/latest/configuration/#inhibit_rule): **a missing label and an empty label are treated as equal**. If you forget to attach `prober` to both jobs, `equal: [prober]` will match `"" == ""` and allow a single downed exporter to suppress alerts from unrelated probers. Always verify `prober` exists on every `up` and `probe_success` series before rolling out inhibition.

Validate `alertmanager.yml` with `amtool` and test inhibition live against Alertmanager v0.35.1:

```bash
docker run --rm -v "$PWD:/work:ro" --entrypoint amtool \
  quay.io/prometheus/alertmanager:v0.35.1 check-config /work/alertmanager.yml
```

Posting four test alerts to `/api/v2/alerts` on Alertmanager v0.35.1 confirms regional isolation:

```text
BlackboxProbeScrapeFailed    | prober=blackbox-eu-west | state=active     | inhibitedBy=[]
BlackboxTargetProbeFailed    | prober=blackbox-eu-west | state=active     | inhibitedBy=[]
BlackboxExporterDown         | prober=blackbox-us-east | state=active     | inhibitedBy=[]
BlackboxProbeScrapeFailed    | prober=blackbox-us-east | state=suppressed | inhibitedBy=['67b6aad4770f3e21']
```

Only `BlackboxProbeScrapeFailed` on `blackbox-us-east` is suppressed; both `blackbox-eu-west` alerts remain active.

## Unit-Test All Failure Modes with `promtool test rules`

Never wait for a real Blackbox outage to discover a label mismatch in a PromQL join. Put a `promtool test rules` suite in CI that exercises every failure state, including stale `probe_success` markers after an exporter crash.

Save this as `blackbox-alerts-test.yml` alongside `blackbox-alerts.yml`:

```yaml
rule_files:
  - blackbox-alerts.yml

evaluation_interval: 30s

tests:
  # 1. Healthy prober + healthy target -> 0 alerts
  - name: healthy-prober-and-healthy-target
    interval: 30s
    input_series:
      - series: 'up{job="blackbox-exporter",instance="bb-us:9115",prober="blackbox-us-east"}'
        values: '1+0x10'
      - series: 'blackbox_exporter_config_last_reload_successful{job="blackbox-exporter",instance="bb-us:9115",prober="blackbox-us-east"}'
        values: '1+0x10'
      - series: 'blackbox_module_unknown_total{job="blackbox-exporter",instance="bb-us:9115",prober="blackbox-us-east"}'
        values: '0+0x10'
      - series: 'up{job="blackbox-http",instance="https://api.example.test/health",prober="blackbox-us-east",module="http_2xx"}'
        values: '1+0x10'
      - series: 'probe_success{job="blackbox-http",instance="https://api.example.test/health",prober="blackbox-us-east",module="http_2xx"}'
        values: '1+0x10'
    alert_rule_test:
      - eval_time: 5m
        alertname: BlackboxExporterDown
        exp_alerts: []
      - eval_time: 5m
        alertname: BlackboxProbeScrapeFailed
        exp_alerts: []
      - eval_time: 5m
        alertname: BlackboxTargetProbeFailed
        exp_alerts: []

  # 2. Healthy prober + genuinely failing target -> ONLY BlackboxTargetProbeFailed
  - name: healthy-prober-failing-target
    interval: 30s
    input_series:
      - series: 'up{job="blackbox-exporter",instance="bb-us:9115",prober="blackbox-us-east"}'
        values: '1+0x10'
      - series: 'up{job="blackbox-http",instance="https://api.example.test/health",prober="blackbox-us-east",module="http_2xx"}'
        values: '1+0x10'
      - series: 'probe_success{job="blackbox-http",instance="https://api.example.test/health",prober="blackbox-us-east",module="http_2xx"}'
        values: '0+0x10'
    alert_rule_test:
      - eval_time: 5m
        alertname: BlackboxExporterDown
        exp_alerts: []
      - eval_time: 5m
        alertname: BlackboxProbeScrapeFailed
        exp_alerts: []
      - eval_time: 5m
        alertname: BlackboxTargetProbeFailed
        exp_alerts:
          - exp_labels:
              severity: critical
              component: target-probe
              job: blackbox-http
              instance: https://api.example.test/health
              prober: blackbox-us-east
              module: http_2xx
            exp_annotations:
              summary: "Endpoint probe failed: https://api.example.test/health"
              description: "Blackbox prober blackbox-us-east completed module http_2xx against https://api.example.test/health (HTTP 200 scrape) and observed probe_success=0."

  # 3. Healthy prober + single /probe HTTP 400 (unknown module) -> BlackboxProbeScrapeFailed + UnknownModule
  - name: healthy-prober-single-probe-scrape-failed
    interval: 30s
    input_series:
      - series: 'up{job="blackbox-exporter",instance="bb-us:9115",prober="blackbox-us-east"}'
        values: '1+0x10'
      - series: 'blackbox_module_unknown_total{job="blackbox-exporter",instance="bb-us:9115",prober="blackbox-us-east"}'
        values: '0 1 2 3 4 5 6 7 8 9 10'
      - series: 'up{job="blackbox-http",instance="https://api.example.test/health",prober="blackbox-us-east",module="http_2xx"}'
        values: '1+0x10'
      - series: 'probe_success{job="blackbox-http",instance="https://api.example.test/health",prober="blackbox-us-east",module="http_2xx"}'
        values: '1+0x10'
      - series: 'up{job="blackbox-http",instance="https://checkout.example.test/health",prober="blackbox-us-east",module="http_typo"}'
        values: '0+0x10'
    alert_rule_test:
      - eval_time: 5m
        alertname: BlackboxExporterDown
        exp_alerts: []
      - eval_time: 5m
        alertname: BlackboxTargetProbeFailed
        exp_alerts: []
      - eval_time: 5m
        alertname: BlackboxProbeScrapeFailed
        exp_alerts:
          - exp_labels:
              severity: warning
              component: blackbox-scrape
              job: blackbox-http
              instance: https://checkout.example.test/health
              prober: blackbox-us-east
              module: http_typo
            exp_annotations:
              summary: "Blackbox /probe scrape failed for https://checkout.example.test/health via blackbox-us-east"
              description: "Prometheus failed to scrape /probe for https://checkout.example.test/health (module=http_typo, prober=blackbox-us-east) while Blackbox Exporter itself is up. Inspect target lastError for HTTP 400/500 or scrape timeout."
      - eval_time: 5m
        alertname: BlackboxExporterUnknownModule
        exp_alerts:
          - exp_labels:
              severity: warning
              component: blackbox-exporter
              job: blackbox-exporter
              instance: bb-us:9115
              prober: blackbox-us-east
            exp_annotations:
              summary: "Blackbox Exporter bb-us:9115 rejected an unknown module"
              description: "Requests to /probe on bb-us:9115 (prober blackbox-us-east) referenced a module missing from blackbox.yml and returned HTTP 400."

  # 4. Crashed US-East prober + healthy EU-West prober detecting real outage
  - name: crashed-prober-does-not-flood-or-suppress-other-region
    interval: 30s
    input_series:
      - series: 'up{job="blackbox-exporter",instance="bb-us:9115",prober="blackbox-us-east"}'
        values: '1 0+0x10'
      - series: 'up{job="blackbox-http",instance="https://api.example.test/health",prober="blackbox-us-east",module="http_2xx"}'
        values: '1 0+0x10'
      - series: 'up{job="blackbox-http",instance="https://checkout.example.test/health",prober="blackbox-us-east",module="http_2xx"}'
        values: '1 0+0x10'
      - series: 'probe_success{job="blackbox-http",instance="https://api.example.test/health",prober="blackbox-us-east",module="http_2xx"}'
        values: '1 stale _ _ _ _ _ _ _ _ _'
      - series: 'probe_success{job="blackbox-http",instance="https://checkout.example.test/health",prober="blackbox-us-east",module="http_2xx"}'
        values: '1 stale _ _ _ _ _ _ _ _ _'
      - series: 'up{job="blackbox-exporter",instance="bb-eu:9115",prober="blackbox-eu-west"}'
        values: '1+0x11'
      - series: 'up{job="blackbox-http",instance="https://api.example.test/health",prober="blackbox-eu-west",module="http_2xx"}'
        values: '1+0x11'
      - series: 'probe_success{job="blackbox-http",instance="https://api.example.test/health",prober="blackbox-eu-west",module="http_2xx"}'
        values: '1+0x11'
      - series: 'up{job="blackbox-http",instance="https://checkout.example.test/health",prober="blackbox-eu-west",module="http_2xx"}'
        values: '1+0x11'
      - series: 'probe_success{job="blackbox-http",instance="https://checkout.example.test/health",prober="blackbox-eu-west",module="http_2xx"}'
        values: '0+0x11'
    alert_rule_test:
      - eval_time: 5m
        alertname: BlackboxExporterDown
        exp_alerts:
          - exp_labels:
              severity: critical
              component: blackbox-exporter
              prober: blackbox-us-east
            exp_annotations:
              summary: "Blackbox Exporter prober blackbox-us-east is down"
              description: "Prometheus cannot scrape /metrics for any Blackbox Exporter endpoint in prober pool blackbox-us-east. Downstream /probe scrape alerts for this prober are suppressed."
      - eval_time: 5m
        alertname: BlackboxProbeScrapeFailed
        exp_alerts: []
      - eval_time: 5m
        alertname: BlackboxTargetProbeFailed
        exp_alerts:
          - exp_labels:
              severity: critical
              component: target-probe
              job: blackbox-http
              instance: https://checkout.example.test/health
              prober: blackbox-eu-west
              module: http_2xx
            exp_annotations:
              summary: "Endpoint probe failed: https://checkout.example.test/health"
              description: "Blackbox prober blackbox-eu-west completed module http_2xx against https://checkout.example.test/health (HTTP 200 scrape) and observed probe_success=0."

  # 5. Multi-replica pool with 1 of 2 pods down -> ReplicaDown warning only
  - name: multi-replica-one-pod-down
    interval: 30s
    input_series:
      - series: 'up{job="blackbox-exporter",instance="10.244.1.10:9115",prober="blackbox-us-east"}'
        values: '1+0x10'
      - series: 'up{job="blackbox-exporter",instance="10.244.1.11:9115",prober="blackbox-us-east"}'
        values: '0+0x10'
      - series: 'up{job="blackbox-http",instance="https://api.example.test/health",prober="blackbox-us-east",module="http_2xx"}'
        values: '1+0x10'
      - series: 'probe_success{job="blackbox-http",instance="https://api.example.test/health",prober="blackbox-us-east",module="http_2xx"}'
        values: '1+0x10'
    alert_rule_test:
      - eval_time: 5m
        alertname: BlackboxExporterDown
        exp_alerts: []
      - eval_time: 5m
        alertname: BlackboxExporterReplicaDown
        exp_alerts:
          - exp_labels:
              severity: warning
              component: blackbox-exporter
              job: blackbox-exporter
              instance: 10.244.1.11:9115
              prober: blackbox-us-east
            exp_annotations:
              summary: "Blackbox Exporter replica 10.244.1.11:9115 is down (blackbox-us-east)"
              description: "One replica (10.244.1.11:9115) in prober pool blackbox-us-east failed its /metrics scrape, but at least one healthy replica is still serving probes."

  # 6. Config reload failure + missing /metrics target discovery
  - name: config-reload-failed-and-missing-target
    interval: 30s
    input_series:
      - series: 'blackbox_exporter_config_last_reload_successful{job="blackbox-exporter",instance="bb-us:9115",prober="blackbox-us-east"}'
        values: '0+0x10'
    alert_rule_test:
      - eval_time: 5m
        alertname: BlackboxExporterConfigReloadFailed
        exp_alerts:
          - exp_labels:
              severity: warning
              component: blackbox-exporter
              job: blackbox-exporter
              instance: bb-us:9115
              prober: blackbox-us-east
            exp_annotations:
              summary: "Blackbox Exporter config reload failed on bb-us:9115"
              description: "Configuration validation failed during reload on bb-us:9115 (prober blackbox-us-east). The exporter continues serving its last valid blackbox.yml."
      - eval_time: 5m
        alertname: BlackboxExporterTargetMissing
        exp_alerts:
          - exp_labels:
              severity: critical
              component: blackbox-exporter
              job: blackbox-exporter
            exp_annotations:
              summary: "No Blackbox Exporter /metrics targets discovered"
              description: "Prometheus has zero active scrape targets for job=blackbox-exporter. External synthetic monitoring may be completely dark."
```

Run both rule lint and unit tests using Prometheus v3.16.0:

```bash
docker run --rm -v "$PWD:/work:ro" --entrypoint promtool \
  quay.io/prometheus/prometheus:v3.16.0 check rules /work/blackbox-alerts.yml

docker run --rm -v "$PWD:/work:ro" --entrypoint promtool \
  quay.io/prometheus/prometheus:v3.16.0 test rules /work/blackbox-alerts-test.yml
```

Expected output:

```text
Checking /work/blackbox-alerts.yml
  SUCCESS: 7 rules found

Processing test file: /work/blackbox-alerts-test.yml
  SUCCESS
```

## Troubleshooting Common Pitfalls

| Symptom | Likely Cause | Fix |
|---|---|---|
| `BlackboxTargetProbeFailed` never fires even when `probe_success == 0` | `instance` or `prober` was set in `metric_relabel_configs` (`metricRelabelings`), so `up` still carries the exporter pod IP and the `and on (...)` join returns empty | Move label rewrites into `relabel_configs` (`relabelings` on `ServiceMonitor`, or `Probe` CRD `relabelingConfigs`) |
| `BlackboxExporterDown` never fires on Kubernetes | Helm chart installed with default `serviceMonitor.selfMonitor.enabled: false`, so `/metrics` is never scraped | Enable self-monitoring or deploy a dedicated `/metrics` `ServiceMonitor` with `prober` label |
| Crashing `blackbox-us-east` suppresses `blackbox-eu-west` alerts | `prober` label is missing from both alerts, causing Alertmanager `equal: [prober]` to treat empty labels as equal | Verify `prober` is present on every `up{job="blackbox-exporter"}` and `up{job="blackbox-http"}` series |
| Slow remote endpoint triggers `BlackboxProbeScrapeFailed` instead of `BlackboxTargetProbeFailed` | Prometheus `scrape_timeout` expired before Blackbox finished the probe and sent HTTP 200 | Set Blackbox module `timeout` below `scrape_timeout - timeout-offset` |
| 50 `BlackboxProbeScrapeFailed` alerts briefly fire before `BlackboxExporterDown` | Both rules share the same `for:` duration and `/probe` scraped before `/metrics` | Keep `BlackboxExporterDown` `for:` shorter (`1m`) than `BlackboxProbeScrapeFailed` (`2m`) and keep the `unless on (prober)` guard |

## Routing to OneUptime or Offloading the Two-Hop Prober Chain

If you already run Prometheus and Blackbox Exporter in-cluster, connect the `app-oncall` and `platform-observability` receivers in `alertmanager.yml` directly to [OneUptime's Prometheus Alertmanager integration](https://oneuptime.com/docs/en/integrations/prometheus-alertmanager). Separating `component="target-probe"` from `component=~"blackbox-exporter|blackbox-scrape"` ensures real endpoint incidents open customer-facing incidents and update status pages, while exporter crashes route quietly to platform on-call without polluting service uptime SLAs.

If maintaining multi-region Blackbox Exporter deployments, relabeling rules, and inhibition graphs just to monitor external endpoints feels like extra operational overhead, you can also run checks directly with [OneUptime Website Monitors](https://oneuptime.com/docs/en/monitor/website-monitor) and [Synthetic Monitors](https://oneuptime.com/docs/en/monitor/synthetic-monitor) across managed global probes - or deploy lightweight [Custom Probes](https://oneuptime.com/docs/en/probe/custom-probe) inside private VPCs or air-gapped networks with built-in probe heartbeat tracking so a disconnected probe never masquerades as a downed website.

## Summary

Separating exporter failures from target failures takes four concrete steps:

1. Scrape Blackbox Exporter's `/metrics` endpoint in its own `blackbox-exporter` job rather than relying only on `/probe`.
2. Attach a matching `prober` label (plus `instance` and `module`) in `relabel_configs` so `up` and `probe_success` share identical join keys.
3. Alert in three tiers: exporter pool health (`max by (prober) (up{job="blackbox-exporter"}) == 0` and `absent(...)`), isolated `/probe` scrape failures (`up{job="blackbox-http"} == 0 unless on (prober) ...`), and verified target failures (`probe_success == 0 and on (...) up == 1`).
4. Back your rules with `prober`-scoped Alertmanager `inhibit_rules` and a `promtool test rules` suite in CI covering healthy probes, failing targets, HTTP 400 scrape errors, and full prober crashes.
