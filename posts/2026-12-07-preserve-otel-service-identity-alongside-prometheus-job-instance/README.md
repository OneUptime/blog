# Preserve OTel Service Identity Alongside Prometheus job and instance

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Prometheus, PromQL, OpenTelemetry Collector, Observability

Description: Keep service.name, service.namespace, and service.instance.id alongside Prometheus job and instance across OTLP ingest, remote write, and scraping.

You instrument your services with OpenTelemetry, carefully setting `service.namespace`, `service.name`, and `service.instance.id` so traces, logs, and metrics share the same identity. Then you open Prometheus to build a service dashboard, type `http_server_requests_total{service_name="checkout"}`, and get zero series back. You check `target_info`, and `service_name`, `service_namespace`, and `service_instance_id` are missing there too.

Instead, your identity attributes have been folded into Prometheus's `job` and `instance` labels. If you scrape metrics through an OpenTelemetry Collector with default settings, even `job` and `instance` get overwritten with the Collector's own target address while your service labels get renamed to `exported_job` and `exported_instance`. Worse, if any service name contains a slash (such as `card/checkout`), combining `service.namespace` and `service.name` into `job` is irreversible: two completely different services collapse onto the exact same `job` value.

This guide walks through why that happens under the hood across Prometheus 3.x (`v3.16.0`) and OpenTelemetry Collector Contrib (`v0.166.0`), how to diagnose which path is dropping or overwriting your labels, and the exact configurations to preserve `service.name`, `service.namespace`, and `service.instance.id` alongside `job` and `instance` across every ingestion path.

---

## Why Original OTel Service Identity Disappears in Prometheus

Prometheus does not have a first-class Resource object like OpenTelemetry. Every metric sample in Prometheus is a flat set of key-value labels, and Prometheus relies on `job` and `instance` to identify targets and power joins against `target_info`.

To bridge the two models, the [OpenTelemetry Prometheus and OpenMetrics Compatibility specification](https://opentelemetry.io/docs/specs/otel/compatibility/prometheus_and_openmetrics/) defines a mandatory mapping for the three identifying service attributes from [OpenTelemetry Service Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/resource/#service):

- **`service.namespace` + `service.name` -> `job`**: Combined as `<service.namespace>/<service.name>` when `service.namespace` is set, or `<service.name>` when `service.namespace` is empty.
- **`service.instance.id` -> `instance`**: Copied directly to the `instance` label when present.
- **All other Resource attributes -> `target_info`**: Emitted as labels on a synthetic gauge metric `target_info` with constant value `1`, sharing `job` and `instance` as join keys.

Because `service.name`, `service.namespace`, and `service.instance.id` are already mapped to `job` and `instance`, both [Prometheus `v3.16.0`'s native OTLP translator](https://github.com/prometheus/prometheus/blob/v3.16.0/storage/remote/otlptranslator/prometheusremotewrite/helper.go) and OpenTelemetry Collector Contrib `v0.166.0`'s Prometheus exporters strip those three attributes from `target_info` by default and do not attach them to metric time series.

```mermaid
flowchart LR
    R["OTel Resource: service.namespace, service.name, service.instance.id"]

    R --> P1["Path 1: Prometheus 3.x Native OTLP"]
    R --> P2["Path 2: Collector prometheus_remote_write"]
    R --> P3["Path 3: Collector prometheus Scrape Exporter"]
    R --> P4["Path 4: Direct OTLP to OneUptime"]

    P1 --> O1["Default: job and instance only; service.* stripped from series and target_info"]
    P2 --> O2["Default: job and instance only; service.* stripped from series unless resource_constant_labels set"]
    P3 --> O3["Default scrape (honor_labels: false): job/instance overwritten to Collector target; app labels become exported_job/exported_instance"]
    P4 --> O4["Native Resource: service.name, service.namespace, service.instance.id preserved untouched"]
```

### Three Failure Modes Caused by Relying Only on `job` and `instance`

Relying exclusively on `job` and `instance` breaks down quickly in real production environments for three concrete reasons:

1. **Slash concatenation into `job` is lossy.** Consider two distinct services in your cluster:
   - Service A: `service.namespace="payments"`, `service.name="card/checkout"`
   - Service B: `service.namespace="payments/card"`, `service.name="checkout"`
   - Or Service C (`service.namespace` unset, `service.name="payments/checkout"`) vs Service D (`service.namespace="payments"`, `service.name="checkout"`).

   Service A and Service B both produce the exact same label: `job="payments/card/checkout"`. Once `service.name` and `service.namespace` are discarded, no `label_replace` regex in PromQL can reliably reconstruct which part was the namespace and which part was the service name.

2. **`target_info` joins fail with `many-to-many matching not allowed`.** Even if you enable keeping `service.*` on `target_info`, a raw PromQL join (`* on (job, instance) group_left(...) target_info`) requires `(job, instance)` to be strictly unique on the right-hand side. That invariant breaks in two common situations:
   - **Missing `service.instance.id` or rolling-deploy metadata churn**: If two pods omit `service.instance.id`, or if a pod's resource attributes (like `service.version`) change without staleness markers during the 5-minute lookback window, two distinct `target_info` series share the same `(job, instance)`.
   - **Collector scrape overwrite (`honor_labels: false`)**: Every service scraped from the same Collector endpoint gets stamped with the Collector's `job` and `instance` (for example `job="otel-collector", instance="10.244.2.15:8889"`), so multiple services collide on `(job, instance)` inside `target_info`.

3. **Subtle `target_info` omission edge cases.** In Prometheus `v3.16.0` (`storage/remote/otlptranslator/prometheusremotewrite/helper.go`), `addResourceTargetInfo` checks whether a resource contains at least one *non-identifying* attribute before checking `keep_identifying_resource_attributes`. If a resource sends *only* `service.namespace`, `service.name`, and `service.instance.id` (for example, a minimal worker with no `service.version` or `k8s.*` attributes), Prometheus skips generating `target_info` completely. Meanwhile, in Collector Contrib `v0.166.0`'s `prometheus` scrape exporter (`utils.go`), `resourceSignature` requires *both* `service.name` and `service.instance.id` to be non-empty; omitting `service.instance.id` suppresses `target_info` entirely (for deeper debugging of missing `target_info` series, see our guide on [diagnosing missing Prometheus `target_info` series from OTel resource identity](https://oneuptime.com/blog/post/2026-11-24-how-to-diagnose-missing-prometheus-target-info-series-from-opentelemetry-resource-identity/view)).

```mermaid
flowchart TD
    A1["Resource A: service.namespace='payments', service.name='card/checkout'"] --> J["Both collapse to job='payments/card/checkout'"]
    A2["Resource B: service.namespace='payments/card', service.name='checkout'"] --> J
    J --> L["Lossy job string: PromQL label_replace cannot recover original boundary"]

    C1["Pod 1: job='payments/checkout', instance='', service_version='2.4.1'"] --> TI["Two target_info rows share (job, instance)"]
    C2["Pod 2: job='payments/checkout', instance='', service_version='2.4.2'"] --> TI
    TI --> ERR["PromQL join error: many-to-many matching not allowed"]
```

---

## Comparison Across All 4 Ingestion Paths

The mechanism to keep original OTel identity labels depends on how metrics enter Prometheus (or whether you also send native OTLP to a backend like OneUptime).

| Ingestion Path | Default `job` / `instance` Behavior | Default `target_info` Contains `service.*`? | Canonical Config to Preserve `service.*` on Metric Series | Scrape Overwrite Risk |
| --- | --- | --- | --- | --- |
| **1. Prometheus 3.x Native OTLP** (`/api/v1/otlp/v1/metrics`) | `job` from `service.namespace`/`service.name`; `instance` from `service.instance.id` | No (enable `otlp.keep_identifying_resource_attributes: true`) | `otlp.promote_resource_attributes` in `prometheus.yml` | None (push directly to TSDB) |
| **2. Collector `prometheus_remote_write`** (`v0.166.0`) | `job` and `instance` set by PRW translator before push | No (alpha gate `pkg.prometheus.KeepIdentifyingResourceAttributes`) | `resource_constant_labels.included` on exporter (or `transform` processor) | None (push directly to remote write) |
| **3. Collector `prometheus` Scrape Exporter** (`v0.166.0`) | Exporter emits `job`/`instance`; Prometheus scrape (`honor_labels: false`) rewrites them to `exported_job`/`exported_instance` | No (alpha gate `pkg.prometheus.KeepIdentifyingResourceAttributes`; requires both `service.name` and `service.instance.id`) | `resource_constant_labels.included` on exporter (legacy `resource_to_telemetry_conversion` is rejected by default in `v0.166.0`) | High for `job`/`instance`; none for promoted `service_*` labels |
| **4. Direct OTLP to OneUptime** (`https://oneuptime.com/otlp`) | Not remapped; no `job`/`instance` synthesis needed | Not needed (first-class Resource model) | Preserved natively by default across metrics, traces, and logs | None |

---

## Diagnostic Workflow: Confirm What Prometheus Actually Stores

Before changing configs, verify which labels currently exist in Prometheus so you know whether you are hitting default stripping, missing `service.instance.id`, or a Collector scrape rewrite.

### Step 1: Inspect Raw Labels on a Metric and on `target_info`

Run these instant queries in the Prometheus UI or via `curl`:

```bash
#!/usr/bin/env bash
set -euo pipefail

PROM_URL="${PROM_URL:-http://localhost:9090}"

echo "=== Sample metric series ==="
curl -sG "${PROM_URL}/api/v1/query" \
  --data-urlencode 'query=topk(5, http_server_requests_total)' | jq '.data.result[].metric'

echo "=== Sample target_info series ==="
curl -sG "${PROM_URL}/api/v1/query" \
  --data-urlencode 'query=topk(5, target_info)' | jq '.data.result[].metric'
```

Look closely at the returned JSON label maps:

- **Default OTLP ingest or remote write (no promotion):** You see `job="payments/card/checkout"` and `instance="checkout-7f9c-a1b2"`, with **no** `service_name`, `service_namespace`, or `service_instance_id` on either the metric or `target_info`.
- **Collector scrape overwrite (`honor_labels: false`):** You see `job="otel-collector"`, `instance="10.244.2.15:8889"`, `exported_job="payments/checkout"`, and `exported_instance="checkout-7f9c-a1b2"`.
- **Missing `service.instance.id`:** Your metric series has `job="payments/checkout"` with no `instance` label (or under `honor_labels: true`, `instance` holds the Collector's `host:port` instead of a pod/instance ID), and `target_info` is either missing or has multiple rows sharing the same `job`.

### Step 2: Check for `target_info` Key Collisions

Run this PromQL query to detect duplicate `(job, instance)` pairs in `target_info` before relying on joins:

```promql
count by (job, instance) (target_info) > 1
```

If that query returns any series, any raw `* on (job, instance) group_left(...) target_info` join will fail with:

```text
found duplicate series for the match group {instance="10.244.2.15:8889", job="otel-collector"} on the right hand-side of the operation: ...; many-to-many matching not allowed: matching labels must be unique on one side
```

### Troubleshooting Matrix

| Symptom | Root Cause | Quick Verification | Fix |
| --- | --- | --- | --- |
| `service_name`, `service_namespace`, `service_instance_id` absent on both metrics and `target_info` | Default Prometheus OTLP / Collector translation maps them to `job`/`instance` and drops originals | Query `http_server_requests_total` and `target_info` | Configure `otlp.promote_resource_attributes` (Prometheus) or `resource_constant_labels` (Collector) |
| `job="otel-collector"` and `exported_job="payments/checkout"` appear on scraped metrics | Prometheus scraped Collector `/metrics` with default `honor_labels: false` | Check `scrape_configs` and query `count by (job, exported_job) (http_server_requests_total)` | Promote `service.*` via `resource_constant_labels` on Collector; optionally evaluate `honor_labels: true` only if all apps set unique `service.instance.id` |
| `many-to-many matching not allowed` on `target_info` join | Multiple services share Collector `(job, instance)`, or pods omit `service.instance.id`, or rolling deploy creates two `target_info` rows inside 5m lookback | Run `count by (job, instance) (target_info) > 1` | Promote `service.name`, `service.namespace`, `service.instance.id` directly onto metrics; use PromQL `info()` when `(job, instance)` identifies each target, or join on `(exported_job, exported_instance)` under `honor_labels: false` |
| Minimal service has metrics but zero `target_info` even with `keep_identifying_resource_attributes: true` | In Prometheus `v3.16.0`, resources with zero non-identifying attributes skip `target_info`; in `prometheusexporter`, missing `service.instance.id` skips `target_info` | Check if resource sends attributes beyond `service.*` | Use `promote_resource_attributes` / `resource_constant_labels` (attaches directly to metrics even when `target_info` is absent) |
| Collector `v0.166.0` fails to start with `resource_to_telemetry_conversion is disabled` | Beta gate `exporter.prometheus.DisableResourceToTelemetryConversion` is enabled by default in `prometheusexporter` | Inspect Collector startup logs | Replace `resource_to_telemetry_conversion` with `resource_constant_labels.included` |

---

## Path 1: Native Prometheus 3.x OTLP Receiver

When sending OTLP HTTP metrics directly to Prometheus (`--web.enable-otlp-receiver` serving `/api/v1/otlp/v1/metrics`), Prometheus `v3.16.0` exposes dedicated knobs under the top-level `otlp:` block in [`config/config.go`](https://github.com/prometheus/prometheus/blob/v3.16.0/config/config.go) and the [official Prometheus OpenTelemetry guide](https://prometheus.io/docs/guides/opentelemetry/).

### Recommended `prometheus.yml` (Classic Underscore Labels)

Promote `service.name`, `service.namespace`, and `service.instance.id` explicitly using `promote_resource_attributes`, and enable `keep_identifying_resource_attributes: true` so `target_info` carries them as well:

```yaml
global:
  scrape_interval: 15s

storage:
  tsdb:
    # Recommended when Collectors batch or run multiple replicas sending OTLP
    out_of_order_time_window: 30m

otlp:
  # Default strategy: dots become underscores, unit and _total suffixes are appended
  translation_strategy: UnderscoreEscapingWithSuffixes
  # Also retain service.name, service.namespace, and service.instance.id on target_info
  keep_identifying_resource_attributes: true
  # Attach original OTel service identity directly to every ingested metric series
  promote_resource_attributes:
    - service.name
    - service.namespace
    - service.instance.id
```

Start Prometheus with the OTLP receiver enabled (and optionally experimental PromQL functions if you want `info()` for unpromoted resource attributes):

```bash
prometheus \
  --config.file=/etc/prometheus/prometheus.yml \
  --web.enable-otlp-receiver \
  --enable-feature=promql-experimental-functions
```

With this configuration, Prometheus `v3.16.0` keeps `job` and `instance` **and** attaches the original OTel identity labels on every metric series - even for minimal resources like `ledger` that have no extra attributes for `target_info`:

```text
http_server_requests_total{http_request_method="POST", instance="checkout-7f9c-a1b2", job="payments/card/checkout", service_instance_id="checkout-7f9c-a1b2", service_name="card/checkout", service_namespace="payments"} 42
http_server_requests_total{http_request_method="POST", instance="checkout-9b1e-c3d4", job="payments/card/checkout", service_instance_id="checkout-9b1e-c3d4", service_name="checkout", service_namespace="payments/card"} 17
http_server_requests_total{http_request_method="POST", instance="ledger-01", job="payments/ledger", service_instance_id="ledger-01", service_name="ledger", service_namespace="payments"} 9
target_info{instance="checkout-7f9c-a1b2", job="payments/card/checkout", k8s_pod_name="checkout-7f9c-a1b2", service_instance_id="checkout-7f9c-a1b2", service_name="card/checkout", service_namespace="payments", service_version="2.4.1"} 1
```

Notice how `card/checkout` (in namespace `payments`) and `checkout` (in namespace `payments/card`) still share `job="payments/card/checkout"` for backwards compatibility with existing Prometheus dashboards, while `service_namespace` and `service_name` preserve their exact original boundary:

```promql
sum by (service_namespace, service_name) (
  rate(http_server_requests_total[5m])
)
```

### Keeping Native Dotted Names with Prometheus 3.x UTF-8 Support

If your downstream dashboards and alert rules are already on Prometheus 3.x UTF-8 syntax, set `translation_strategy: NoUTF8EscapingWithSuffixes` instead:

```yaml
otlp:
  translation_strategy: NoUTF8EscapingWithSuffixes
  keep_identifying_resource_attributes: true
  promote_resource_attributes:
    - service.name
    - service.namespace
    - service.instance.id
```

Prometheus then preserves the exact dotted OpenTelemetry attribute names alongside `job` and `instance`:

```text
{"http.server.requests_total", "http.request.method"="POST", instance="checkout-7f9c-a1b2", job="payments/card/checkout", "service.instance.id"="checkout-7f9c-a1b2", "service.name"="card/checkout", "service.namespace"="payments"} 42
```

In PromQL, quote UTF-8 metric and label names:

```promql
sum by ("service.namespace", "service.name") (
  rate({"http.server.requests_total"}[5m])
)
```

> Avoid `translation_strategy: NoTranslation` unless you have audited every instrument name; dropping unit and `_total` suffixes can create metric name collisions when two instruments share a base name with different units or types.

### Why You Should Prefer `promote_resource_attributes` Over `promote_all_resource_attributes`

Prometheus `v3.16.0` also supports `promote_all_resource_attributes: true` paired with `ignore_resource_attributes` (note that `config/config.go` enforces mutual exclusivity: configuring `promote_all_resource_attributes: true` alongside `promote_resource_attributes` fails config loading with `'promote_all_resource_attributes' and 'promote_resource_attributes' cannot be configured simultaneously`).

In production, resist setting `promote_all_resource_attributes: true`. OpenTelemetry SDK resource detectors often emit volatile or verbose attributes such as `process.pid`, `process.command_line`, `container.id`, or `telemetry.sdk.version`. Copying every resource attribute onto every metric series bloats TSDB index memory and causes series churn whenever any unrelated resource attribute changes.

### Handling Unpromoted Resource Attributes Without Churn Failures

Keep high-churn or rarely-queried metadata (such as `service.version`, `telemetry.sdk.version`, or `host.arch`) on `target_info`, and join them only when needed. Prefer Prometheus 3.x's experimental `info()` function over a raw `group_left` join:

```promql
# Preferred (requires --enable-feature=promql-experimental-functions):
# Automatically resolves the latest target_info series during rolling-deploy churn
sum by (service_namespace, service_name, service_version) (
  info(
    rate(http_server_requests_total[5m]),
    {service_version=~".+"}
  )
)
```

If you cannot enable experimental functions yet, the equivalent raw join works as long as `(job, instance)` is unique in `target_info`:

```promql
sum by (service_namespace, service_name, service_version) (
  rate(http_server_requests_total[5m])
  * on (job, instance) group_left (service_version)
  target_info
)
```

| Strategy | Extra Time Series Cardinality | Query Ergonomics | Safe During Rolling-Deploy Churn? | Best Used For |
| --- | --- | --- | --- | --- |
| **Selective promotion (`service.*`)** | Zero new series (values are already 1:1 with `(job, instance)` when unique; only adds 3 label pointers per series) | Simple direct selectors (`{service_name="..."}`), no join | Yes | Core service identity (`service.name`, `service.namespace`, `service.instance.id`) |
| **Experimental `info()` function** | None on metric series | Clean single wrapper, needs `--enable-feature=promql-experimental-functions` | Yes (selects latest `target_info` sample) | Secondary metadata (`service.version`, `cloud.region`, `k8s.cluster.name`) |
| **Raw `target_info` `group_left` join** | None on metric series | Verbose PromQL; breaks if `job`/`instance` are overwritten or duplicated | No (fails with `many-to-many` during 5m overlap) | Legacy Prometheus 2.x clusters without `info()` |
| **Promote all resource attributes** | High risk of churn and TSDB index bloat | Simple selectors, noisy label sets | No (any changing resource attr splits every series) | Small ephemeral dev clusters only (with `ignore_resource_attributes`) |

---

## Path 2: OpenTelemetry Collector `prometheus_remote_write` Exporter

If your fleet ships OTLP metrics through the OpenTelemetry Collector to Prometheus Remote Write (or Mimir, Cortex, or Thanos), use the canonical exporter type `prometheus_remote_write` (the legacy name `prometheusremotewrite` is a deprecated alias in [`v0.166.0`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/prometheusremotewriteexporter/README.md)).

Two important `v0.166.0` updates apply here:

1. **Use `resource_constant_labels` instead of `resource_to_telemetry_conversion`.** Per [`pkg/resourcetotelemetry`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/resourcetotelemetry/README.md), `resource_to_telemetry_conversion` (`enabled` and `exclude_service_attributes`) is deprecated in favor of `resource_constant_labels` with `included` and `excluded` wildcard lists.
2. **Nest HTTP settings under `http:`.** Top-level `endpoint` and `tls` settings were deprecated in `v0.158.0`; configure `http.endpoint` and `http.tls` instead.

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:
    timeout: 5s
    send_batch_size: 2048

exporters:
  prometheus_remote_write:
    http:
      # Requires --web.enable-remote-write-receiver when targeting Prometheus directly
      endpoint: "http://prometheus:9090/api/v1/write"
      tls:
        insecure: true
    # Copy only OTel service identity onto exported Prometheus series
    # while still emitting standard job and instance labels
    resource_constant_labels:
      included:
        - service.name
        - service.namespace
        - service.instance.id

service:
  pipelines:
    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [prometheus_remote_write]
```

What does `prometheus_remote_write` emit with `resource_constant_labels` enabled? Both `job`/`instance` **and** `service_name`/`service_namespace`/`service_instance_id` on every remote-written series:

```text
http_server_requests_total{http_request_method="POST", instance="checkout-7f9c-a1b2", job="payments/card/checkout", otel_scope_name="checkout.http", otel_scope_version="1.0.0", service_instance_id="checkout-7f9c-a1b2", service_name="card/checkout", service_namespace="payments"}
```

If you also want `service_name`, `service_namespace`, and `service_instance_id` preserved on the `target_info` series generated by the Collector, pass the alpha feature gate introduced in `v0.165.0`:

```bash
otelcol-contrib \
  --config=/etc/otelcol/config.yaml \
  --feature-gates=pkg.prometheus.KeepIdentifyingResourceAttributes
```

### Alternative: Using the `transform` Processor for Custom Conditions or Label Names

Use the `transform` processor instead of (or alongside) `resource_constant_labels` if you need conditional logic, fallback values when `service.namespace` is unset, or custom target attribute names. Always guard against overwriting an existing datapoint attribute:

```yaml
processors:
  transform/service_identity:
    error_mode: ignore
    metric_statements:
      - context: datapoint
        statements:
          - set(datapoint.attributes["service.name"], resource.attributes["service.name"]) where resource.attributes["service.name"] != nil and datapoint.attributes["service.name"] == nil
          - set(datapoint.attributes["service.namespace"], resource.attributes["service.namespace"]) where resource.attributes["service.namespace"] != nil and datapoint.attributes["service.namespace"] == nil
          - set(datapoint.attributes["service.instance.id"], resource.attributes["service.instance.id"]) where resource.attributes["service.instance.id"] != nil and datapoint.attributes["service.instance.id"] == nil
```

---

## Path 3: OpenTelemetry Collector `prometheus` Scrape Exporter (and the Scrape Overwrite Trap)

Pull-based scraping of the Collector's [`prometheus` exporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/prometheusexporter/README.md) (`:8889/metrics`) is the #1 place teams silently lose service identity. For broader context on bridging OTLP metrics through a pull endpoint, see our walkthrough on [bridging OTLP to OpenMetrics with the OpenTelemetry Collector](https://oneuptime.com/blog/post/2026-09-21-bridge-otlp-metrics-openmetrics-collector-endpoint/view).

### Understanding the Scrape Overwrite Trap

When the Collector serves `/metrics`, it attaches `job="payments/checkout"` and `instance="checkout-7f9c-a1b2"` to each series. When Prometheus scrapes that Collector endpoint, `mutateSampleLabels` in Prometheus's scrape loop checks `honor_labels`:

- **`honor_labels: false` (default):** Prometheus replaces `job` and `instance` with the Collector's scrape target (`job="otel-collector"`, `instance="10.244.2.15:8889"`) and renames the exposed labels to `exported_job` and `exported_instance`. Every service flowing through that Collector now shares the same `(job, instance)`, breaking standard `target_info` joins with `many-to-many matching not allowed`.
- **`honor_labels: true`:** Prometheus keeps the Collector's `job` and `instance` when present - **but** if any single application omits `service.instance.id`, the Collector emits no `instance` label, so Prometheus silently fills `instance="10.244.2.15:8889"` (the Collector's IP and port). Every pod of that service behind that Collector replica collides onto the same `instance` label!

```mermaid
sequenceDiagram
    participant App as App (OTLP SDK)
    participant Col as OTel Collector (:8889/metrics)
    participant Prom as Prometheus Scraper

    App->>Col: OTLP metric (service.namespace='payments', service.name='card/checkout', service.instance.id='checkout-7f9c-a1b2')
    Note over Col: resource_constant_labels copies service.* onto metric labels alongside job and instance
    Prom->>Col: GET /metrics
    Col-->>Prom: http_server_requests_total{job='payments/card/checkout', instance='checkout-7f9c-a1b2', service_namespace='payments', service_name='card/checkout', service_instance_id='checkout-7f9c-a1b2'}
    Note over Prom: With honor_labels: false, Prometheus rewrites job/instance to Collector target (exported_job/exported_instance)
    Note over Prom: Promoted service_namespace, service_name, and service_instance_id do NOT conflict and survive intact
```

### The Fix for `prometheusexporter` in Collector Contrib `v0.166.0`

**Watch out for a `v0.166.0` breaking default:** In `prometheusexporter`, the feature gate `exporter.prometheus.DisableResourceToTelemetryConversion` graduated to **`beta`** (enabled by default). If you upgrade an older config containing `resource_to_telemetry_conversion`, Collector startup fails immediately with:

```text
resource_to_telemetry_conversion is disabled by the exporter.prometheus.DisableResourceToTelemetryConversion feature gate; use resource_constant_labels instead
```

Use `resource_constant_labels` instead:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

exporters:
  prometheus:
    endpoint: "0.0.0.0:8889"
    # Required in v0.166.0+ (replaces deprecated resource_to_telemetry_conversion)
    resource_constant_labels:
      included:
        - service.name
        - service.namespace
        - service.instance.id

service:
  pipelines:
    metrics:
      receivers: [otlp]
      exporters: [prometheus]
```

Pair it with your Prometheus scrape config:

```yaml
scrape_configs:
  - job_name: otel-collector
    # Keep false (safest default) when mixed services behind the Collector may omit
    # service.instance.id: Collector target health stays clean in job/instance while
    # service_name, service_namespace, and service_instance_id remain intact on every metric.
    # Switch to true ONLY if every producer guarantees a unique service.instance.id.
    honor_labels: false
    static_configs:
      - targets: ["10.244.2.15:8889"]
```

Because Prometheus only prefixes labels that collide with scrape target labels (`job` and `instance`), `service_name`, `service_namespace`, and `service_instance_id` pass through the scrape untouched - even for a worker that omitted `service.instance.id` (which gets no `target_info` series from `prometheusexporter`, yet still retains `service_name` and `service_namespace` on its metrics!).

Because `service_name`, `service_namespace`, and `service_instance_id` are already attached to every metric series, you do not need `target_info` to filter or aggregate by service identity. If you do need to enrich metrics with an **unpromoted** resource attribute (such as `service_version`) from `target_info` after scraping with `honor_labels: false`, join explicitly on `(exported_job, exported_instance)` rather than `(job, instance)`. Note that Prometheus 3.x's experimental `info()` function matches on `(job, instance)` and fails with `found duplicate series for info metric` when multiple services share a Collector target under `honor_labels: false`, and you should never list already-promoted labels like `service_namespace` or `service_name` inside `group_left(...)` when `target_info` omits them (PromQL would overwrite them with empty values):

```promql
sum by (service_namespace, service_name, service_version) (
  rate(http_server_requests_total[5m])
  * on (exported_job, exported_instance) group_left (service_version)
  target_info
)
```

---

## Path 4: Keeping Native OTel Service Identity via Direct OTLP (Dual-Export to OneUptime)

Every workaround above - `promote_resource_attributes`, `keep_identifying_resource_attributes`, `resource_constant_labels`, `honor_labels`, and `target_info` joins - exists solely because Prometheus flattens OpenTelemetry's structured Resource model into `job` and `instance` labels.

When you export OTLP metrics, traces, and logs directly to a native OpenTelemetry backend such as [OneUptime](https://oneuptime.com/docs/telemetry/open-telemetry) (`https://oneuptime.com/otlp` authenticated with `x-oneuptime-token`), `service.name`, `service.namespace`, and `service.instance.id` remain first-class Resource attributes on every signal. There is no lossy `/`-concatenation into `job`, no `exported_job` rewrite, no `target_info` join failure, and your metrics correlate directly with traces and logs using the exact same service identity keys.

If your organization still runs Prometheus for existing PromQL alert rules and dashboards while adopting unified OpenTelemetry observability in OneUptime, run a single Collector with a clean dual-export configuration:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:
    timeout: 5s
    send_batch_size: 2048

exporters:
  # Path A: Prometheus receives job/instance PLUS preserved service_* labels
  prometheus_remote_write:
    http:
      # Requires --web.enable-remote-write-receiver when targeting Prometheus directly
      endpoint: "http://prometheus:9090/api/v1/write"
      tls:
        insecure: true
    resource_constant_labels:
      included:
        - service.name
        - service.namespace
        - service.instance.id

  # Path B: OneUptime receives untouched native OTLP metrics, traces, and logs
  otlp_http/oneuptime:
    endpoint: "https://oneuptime.com/otlp"
    headers:
      x-oneuptime-token: "${env:ONEUPTIME_INGESTION_TOKEN}"

service:
  pipelines:
    metrics/prometheus:
      receivers: [otlp]
      processors: [batch]
      exporters: [prometheus_remote_write]
    metrics/oneuptime:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp_http/oneuptime]
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp_http/oneuptime]
    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp_http/oneuptime]
```

Using separate `metrics/prometheus` and `metrics/oneuptime` pipelines (and even if shared, `resourcetotelemetry` declares `MutatesData: true` so the Collector isolates mutations) guarantees OneUptime receives clean native OTLP Resource attributes without duplicating `service.*` onto every datapoint, while Prometheus gets explicit `service_name`, `service_namespace`, and `service_instance_id` labels alongside `job` and `instance`.

---

## Decision Guide: Which Approach Should You Pick?

```mermaid
flowchart TD
    Q1{"How do OTel metrics reach Prometheus?"}
    Q1 -- "Native Prometheus 3.x OTLP (/api/v1/otlp)" --> A1["Set otlp.promote_resource_attributes for service.name, service.namespace, service.instance.id + keep_identifying_resource_attributes: true"]
    Q1 -- "Collector prometheus_remote_write" --> A2["Set resource_constant_labels.included for service.* on prometheus_remote_write exporter"]
    Q1 -- "Collector prometheus scrape exporter" --> Q2{"Does every app guarantee a unique service.instance.id?"}
    Q2 -- "No or mixed fleet" --> A3["Set resource_constant_labels.included on prometheus exporter; keep honor_labels: false"]
    Q2 -- "Yes, enforced everywhere" --> A4["Set resource_constant_labels.included on prometheus exporter; optionally set honor_labels: true"]
    Q1 -- "Need full OTLP metrics + traces + logs without translation" --> A5["Export native OTLP via otlp_http to OneUptime (alone or dual-exported alongside Prometheus)"]

    A1 --> Q3{"Need unpromoted resource attributes in PromQL?"}
    A2 --> Q3
    A4 --> Q3
    A3 --> B3["For unpromoted metadata under honor_labels: false: join target_info on (exported_job, exported_instance) or promote the label via resource_constant_labels"]
    Q3 -- "Prometheus 3.x" --> B1["Use experimental info() function to avoid rolling-deploy churn errors"]
    Q3 -- "Prometheus 2.x" --> B2["Use raw target_info group_left join and monitor count by (job, instance) (target_info) > 1"]
```

---

## End-to-End Verification

After applying your Prometheus or Collector changes, verify all three invariants: valid configuration syntax, coexistence of both label sets, and clean disambiguation of slash-containing service names.

### 1. Validate Config Syntax Before Reloading

```bash
#!/usr/bin/env bash
set -euo pipefail

# Validate Prometheus 3.x configuration
promtool check config /etc/prometheus/prometheus.yml

# Validate OpenTelemetry Collector v0.166.0 configuration
otelcol-contrib validate --config=/etc/otelcol/config.yaml
```

### 2. Send a Synthetic Slash-Collision Probe to Prometheus OTLP Ingest

Send two OTLP metrics that collide on `job="payments/card/checkout"` and confirm Prometheus keeps both `job`/`instance` and distinct `service_namespace`/`service_name` labels:

```bash
#!/usr/bin/env bash
set -euo pipefail

PROM_URL="${PROM_URL:-http://localhost:9090}"
NOW_NS="$(date +%s)000000000"

curl -fsS -X POST "${PROM_URL}/api/v1/otlp/v1/metrics" \
  -H "Content-Type: application/json" \
  -d "{
    \"resourceMetrics\": [
      {
        \"resource\": {
          \"attributes\": [
            {\"key\": \"service.namespace\", \"value\": {\"stringValue\": \"payments\"}},
            {\"key\": \"service.name\", \"value\": {\"stringValue\": \"card/checkout\"}},
            {\"key\": \"service.instance.id\", \"value\": {\"stringValue\": \"checkout-7f9c-a1b2\"}}
          ]
        },
        \"scopeMetrics\": [{
          \"metrics\": [{
            \"name\": \"http.server.requests\",
            \"unit\": \"{request}\",
            \"sum\": {
              \"isMonotonic\": true,
              \"aggregationTemporality\": 2,
              \"dataPoints\": [{
                \"timeUnixNano\": \"${NOW_NS}\",
                \"asDouble\": 42,
                \"attributes\": [{\"key\": \"http.request.method\", \"value\": {\"stringValue\": \"POST\"}}]
              }]
            }
          }]
        }]
      },
      {
        \"resource\": {
          \"attributes\": [
            {\"key\": \"service.namespace\", \"value\": {\"stringValue\": \"payments/card\"}},
            {\"key\": \"service.name\", \"value\": {\"stringValue\": \"checkout\"}},
            {\"key\": \"service.instance.id\", \"value\": {\"stringValue\": \"checkout-9b1e-c3d4\"}}
          ]
        },
        \"scopeMetrics\": [{
          \"metrics\": [{
            \"name\": \"http.server.requests\",
            \"unit\": \"{request}\",
            \"sum\": {
              \"isMonotonic\": true,
              \"aggregationTemporality\": 2,
              \"dataPoints\": [{
                \"timeUnixNano\": \"${NOW_NS}\",
                \"asDouble\": 17,
                \"attributes\": [{\"key\": \"http.request.method\", \"value\": {\"stringValue\": \"POST\"}}]
              }]
            }
          }]
        }]
      }
    ]
  }"

echo "Verifying distinct service_namespace and service_name under identical job:"
curl -sG "${PROM_URL}/api/v1/query" \
  --data-urlencode 'query=http_server_requests_total{job="payments/card/checkout"}' \
  | jq -r '.data.result[] | "\(.metric.job) | ns=\(.metric.service_namespace) | svc=\(.metric.service_name) | inst=\(.metric.service_instance_id) => \(.value[1])"'
```

Expected output confirms both Prometheus target labels and original OTel service identity coexist without loss:

```text
payments/card/checkout | ns=payments | svc=card/checkout | inst=checkout-7f9c-a1b2 => 42
payments/card/checkout | ns=payments/card | svc=checkout | inst=checkout-9b1e-c3d4 => 17
```

If you are also running declarative OpenTelemetry SDK configuration and want to make sure `OTEL_RESOURCE_ATTRIBUTES` actually populates `service.namespace` and `service.instance.id` before metrics ever leave your app, see [how to carry `OTEL_RESOURCE_ATTRIBUTES` into OTel Declarative Config](https://oneuptime.com/blog/post/2026-12-07-carry-otel-resource-attributes-into-declarative-config/view).

---

## Summary

- **Never try to reverse-parse `job` into `service.namespace` and `service.name`.** Concatenating `<service.namespace>/<service.name>` is lossy whenever a service name or namespace contains `/`, or when `service.namespace` is unset.
- **Promote `service.name`, `service.namespace`, and `service.instance.id` explicitly instead of promoting all resource attributes.** Use `otlp.promote_resource_attributes` (plus `keep_identifying_resource_attributes: true`) in Prometheus 3.x, or `resource_constant_labels.included` in OpenTelemetry Collector Contrib `v0.166.0` (`prometheus_remote_write` and `prometheus` exporters).
- **Migrate off `resource_to_telemetry_conversion` in Collector `v0.166.0`.** It is deprecated on `prometheus_remote_write` and disabled by default on `prometheus` via the beta gate `exporter.prometheus.DisableResourceToTelemetryConversion`.
- **Protect scrape pipelines from `honor_labels` traps.** Promoting `service.*` via `resource_constant_labels` keeps original service identity intact even under `honor_labels: false`, while avoiding silent Collector IP collisions when an application forgets `service.instance.id`.
- **Use Prometheus `info()` for unpromoted metadata and direct OTLP when you want zero translation.** When exporting to [OneUptime](https://oneuptime.com/docs/telemetry/open-telemetry) (`https://oneuptime.com/otlp`), OTel service identity stays native across metrics, traces, and logs with no `job`/`instance` remapping required.
