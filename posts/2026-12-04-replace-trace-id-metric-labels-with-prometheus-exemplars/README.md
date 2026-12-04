# How to Replace Trace ID Metric Labels with Real Prometheus Exemplars

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Exemplars, OpenTelemetry, Observability, Cardinality

Description: Migrate high-cardinality trace_id metric labels to OpenMetrics exemplars across Python, OpenTelemetry, Prometheus v3.16, and Mimir without losing trace links.

When a latency alert fires, the first question is always the same: which exact distributed trace caused the spike? Too many teams answer that question by adding `trace_id` and `span_id` as regular Prometheus metric labels. The `/metrics` endpoint immediately fills up with lines like this (an exact pattern reported in [Grafana Community #147674](https://community.grafana.com/t/exemplars-not-working/147674)):

```text
bad_http_requests_total{method="POST",route="/checkout",span_id="ef1dbd13a17e64b7",status="500",trace_id="7956641aa18aabbd9bf7146fab0d271b"} 1.0
bad_http_requests_total{method="POST",route="/checkout",span_id="63c1d917d3699094",status="200",trace_id="8c7bf475fd0f9d544f182cd9976becfc"} 1.0
bad_http_requests_total{method="POST",route="/checkout",span_id="3c9c36da651ae779",status="200",trace_id="ccf5234d59efb28ffcc62df092545332"} 1.0
```

Three things break at once when you put `trace_id` inside `{...}`:

1. **Unbounded TSDB cardinality:** Every single HTTP request creates brand-new time series in Prometheus memory (and for histograms, multiplies by every `le` bucket, `_count`, `_sum`, and `_created` series).
2. **Broken `rate()` and `increase()` math:** Because each `trace_id` counter starts at `1` and never increments again, `rate(bad_http_requests_total[1m])` evaluates to `0`.
3. **No exemplar dots in dashboards:** Neither Prometheus `/api/v1/query_exemplars` nor Grafana or Mimir treats regular metric labels as exemplars.

OpenMetrics **exemplars** solve the original requirement cleanly. Instead of creating a new time series per request, the metric keeps a tiny, bounded label set while attaching a sampled `# {trace_id="...",span_id="..."} <value> <timestamp>` reference alongside the counter or histogram bucket in a fixed-size circular buffer.

## Why `trace_id` Labels Explode TSDB Memory vs Bounded Exemplars

Prometheus indexes every unique combination of metric name plus label key-value pairs as a separate time series in its TSDB head block. Putting a 32-character hex `trace_id` into a label turns a metric with 13 series into tens of millions of dead series that sit in RAM until head compaction and kill query performance.

Real exemplars live outside the time-series index. In Prometheus `v3.16.0` (`tsdb/exemplar.go`), `CircularExemplarStorage` stores exemplars in a fixed-size in-memory ring buffer (`storage.exemplars.max_exemplars`, default `100000`, roughly 100 bytes per exemplar). New exemplars overwrite the oldest slots once the ring is full, so TSDB series count stays `O(1)` regardless of request volume.

```mermaid
flowchart LR
    subgraph Bad["Anti-Pattern: trace_id as Metric Label"]
        direction TB
        R1["200 HTTP Requests"] --> L1["Unique trace_id per request in label set"]
        L1 --> S1["2,200 TSDB Head Series (O(N) growth)"]
        S1 --> O1["rate() returns 0 and Prometheus OOMs"]
    end

    subgraph Good["Real OpenMetrics Exemplars"]
        direction TB
        R2["200 HTTP Requests"] --> L2["Bounded labels: method, route, status"]
        L2 --> S2["13 TSDB Head Series (O(1) fixed)"]
        L2 --> E2["CircularExemplarStorage (max_exemplars: 100000)"]
        S2 --> O2["Accurate rate() + clickable trace_id links"]
        E2 --> O2
    end
```

### Cardinality Math: `trace_id` Label vs OpenMetrics Exemplars

Assume a single endpoint (`POST /checkout`) with 2 status codes (`200`, `500`), 1 counter, and 1 histogram with 5 finite `le` buckets (`0.05`, `0.1`, `0.25`, `0.5`, `1.0` plus `+Inf`, `_count`, `_sum`, and OpenMetrics `_created` timestamps emitted by `prometheus_client` `v0.26.0`):

| Metric Dimension | `trace_id` as Regular Label | Real OpenMetrics Exemplars |
| --- | --- | --- |
| Series after 200 requests (live-verified) | **2,200 series** (11 per request) | **13 series** (fixed) |
| Series after 100,000 requests | **1,100,000 series** | **13 series** (fixed) |
| Series after 1,000,000 requests | **11,000,000 series** (OOM) | **13 series** (fixed) |
| `sum(rate(requests_total[1m]))` | **`0`** (every counter stays at `1`) | **Exact RPS** |
| Exemplar buffer memory (default 100k slots) | N/A (not stored as exemplars) | **~10 MB** bounded ring buffer |
| Trace jump via `/api/v1/query_exemplars` | Returns `[]` (empty) | Returns `trace_id`, `span_id`, value, timestamp |

If your Prometheus server is already showing runaway head series growth and you need to identify which label is driving it, see [How to Find Labels Behind Prometheus Cardinality Spikes Before OOM](https://oneuptime.com/blog/post/2026-09-29-prometheus-cardinality-explosion-label-investigation/view).

## Step 1: Migrate Python `prometheus_client` Instrumentation

Verified against `prometheus/client_python` `v0.26.0` (`prometheus_client/metrics.py`, `prometheus_client/validation.py`, and `prometheus_client/openmetrics/exposition.py`).

### Before: `trace_id` and `span_id` Inside Metric Labels

```python
from prometheus_client import Counter, Histogram

# ANTI-PATTERN: never put trace_id or span_id in labelnames
BAD_REQUESTS = Counter(
    "bad_http_requests_total",
    "HTTP requests with trace_id as a regular label",
    ["method", "route", "status", "trace_id", "span_id"],
)
BAD_LATENCY = Histogram(
    "bad_http_request_duration_seconds",
    "Request latency with trace_id as a regular label",
    ["route", "trace_id"],
    buckets=(0.05, 0.1, 0.25, 0.5, 1.0),
)

def record_bad(route: str, status: str, duration: float, trace_id: str, span_id: str) -> None:
    BAD_REQUESTS.labels("POST", route, status, trace_id, span_id).inc()
    BAD_LATENCY.labels(route, trace_id).observe(duration)
```

### After: Bounded Labels Plus `exemplar={...}` and OpenMetrics Exposition

Only **Counters** (`Counter.inc(amount, exemplar=...)`) and **Histograms** (`Histogram.observe(amount, exemplar=...)`) accept exemplars in `prometheus_client`. Gauges and Summaries do not support exemplars under the OpenMetrics 1.0 specification.

```python
from flask import Flask, Response, request
from prometheus_client import Counter, Histogram, REGISTRY
from prometheus_client.exposition import choose_encoder

app = Flask(__name__)

HTTP_REQUESTS = Counter(
    "http_requests_total",
    "Total HTTP requests",
    ["method", "route", "status"],
)
HTTP_LATENCY = Histogram(
    "http_request_duration_seconds",
    "HTTP request latency in seconds",
    ["route"],
    buckets=(0.05, 0.1, 0.25, 0.5, 1.0),
)


def record_request(route: str, status: str, duration: float, trace_id: str, span_id: str) -> None:
    # Keep exemplar labels short: combined key + value runes must be <= 128
    exemplar = {"trace_id": trace_id, "span_id": span_id}
    HTTP_REQUESTS.labels("POST", route, status).inc(1, exemplar=exemplar)
    HTTP_LATENCY.labels(route).observe(duration, exemplar=exemplar)


@app.route("/metrics")
def metrics() -> Response:
    # Negotiates OpenMetrics 1.0 when Prometheus sends Accept: application/openmetrics-text
    encoder, content_type = choose_encoder(request.headers.get("Accept", ""))
    return Response(encoder(REGISTRY), content_type=content_type)
```

Two internal details in `prometheus_client/metrics.py` (`v0.26.0`) explain what appears on `/metrics`:

- **`Counter.inc(amount, exemplar=...)`** sets the exemplar value to `amount` (for example `1.0`), not the cumulative counter total. The time series sample carries the cumulative total (`20.0`), while the exemplar carries the increment that produced it (`1.0`).
- **`Histogram.observe(amount, exemplar=...)`** walks `self._upper_bounds` and attaches the exemplar to the **first matching `le` bucket** (`amount <= bound`). That means every latency band (fast, median, tail) automatically retains a fresh representative `trace_id`.

### Gotcha 1: Why Calling `prometheus_client.generate_latest` Strips Every Exemplar

The #1 bug in Python Flask and FastAPI apps is importing `generate_latest` from the root `prometheus_client` module instead of `prometheus_client.openmetrics.exposition` (or `choose_encoder`):

```python
# BROKEN: emits text/plain; version=1.0.0 -- NEVER renders exemplars
from prometheus_client import CONTENT_TYPE_LATEST, generate_latest

# FIXED (always OpenMetrics): emits application/openmetrics-text; version=1.0.0; charset=utf-8
from prometheus_client.openmetrics.exposition import CONTENT_TYPE_LATEST, generate_latest
```

Standard Prometheus text format (`text/plain; version=0.0.4` and `text/plain; version=1.0.0`) has no syntax for exemplars. When you use `choose_encoder(accept_header)` (or `start_http_server`, `make_wsgi_app`, `make_asgi_app`), Prometheus gets OpenMetrics automatically because Prometheus negotiates `application/openmetrics-text;version=1.0.0` by default.

However, a plain `curl http://localhost:8000/metrics` sends `Accept: */*`, so `choose_encoder` falls back to `text/plain; version=0.0.4` and hides the `# {...}` lines! Always test with an explicit OpenMetrics `Accept` header:

```bash
curl -sS -H 'Accept: application/openmetrics-text;version=1.0.0' http://127.0.0.1:8000/metrics
```

### Gotcha 2: The 128-UTF-8-Rune Exemplar Label Limit

The OpenMetrics 1.0 specification mandates that the combined UTF-8 rune length of all exemplar label **names and values** must not exceed **128 characters** (quotes, `=`, and commas do not count). Both `prometheus_client` and Prometheus enforce this strictly:

- In `prometheus/prometheus` `v3.16.0`: `model/exemplar/exemplar.go` defines `ExemplarMaxLabelSetLength = 128`, and `tsdb/exemplar.go` (`ValidateExemplar`) rejects any exemplar exceeding 128 runes via `utf8.RuneCountInString` with `storage.ErrExemplarLabelLength`.
- In `prometheus/client_python` `v0.26.0`: `prometheus_client/validation.py` (`_validate_exemplar`) checks the length **synchronously inside `inc()` and `observe()`** and raises a `ValueError` right inside your request handler!

Count your runes before adding extra keys:

- `trace_id` (8) + 32-hex W3C trace ID (32) = **40 runes**
- `span_id` (7) + 16-hex W3C span ID (16) = **23 runes**
- Combined `trace_id` + `span_id` = **63 runes** (safely under 128)
- Adding an 84-char `http_url` attribute pushes the total to 155 runes and raises (literal `%d`: `v0.26.0` leaves the placeholder unformatted in `validation.py`):

```text
ValueError: Exemplar labels have %d UTF-8 characters, exceeding the limit of 128
```

Keep exemplar labels strictly to trace correlation keys (`trace_id`, `span_id`) and drop bulky request URLs or error messages.

## Step 2: Migrate OpenTelemetry SDKs and the OpenTelemetry Collector

If you instrument with OpenTelemetry, migrating is even simpler because OpenTelemetry handles exemplars automatically inside the SDK.

### Before vs After in OpenTelemetry Python SDK (`v1.45.3`)

In `open-telemetry/opentelemetry-python` `v1.45.3` (`opentelemetry/sdk/metrics/_internal/__init__.py`), `MeterProvider` defaults to `TraceBasedExemplarFilter()` (controlled by `OTEL_METRICS_EXEMPLAR_FILTER`, which defaults to `"trace_based"`). Whenever you record a Counter or Histogram measurement inside an active, sampled span, the SDK attaches `trace_id` and `span_id` as an exemplar automatically.

```python
from opentelemetry import metrics, trace
from opentelemetry.exporter.otlp.proto.grpc.metric_exporter import OTLPMetricExporter
from opentelemetry.sdk.metrics import MeterProvider, TraceBasedExemplarFilter
from opentelemetry.sdk.metrics.export import PeriodicExportingMetricReader

reader = PeriodicExportingMetricReader(OTLPMetricExporter(endpoint="http://otel-collector:4317", insecure=True))
meter_provider = MeterProvider(
    metric_readers=[reader],
    exemplar_filter=TraceBasedExemplarFilter(),  # Default in OTel Python SDK v1.45.3
)
metrics.set_meter_provider(meter_provider)

tracer = trace.get_tracer("checkout-service")
meter = metrics.get_meter("checkout-service")
request_counter = meter.create_counter("http.server.requests", unit="1")
request_duration = meter.create_histogram("http.server.request.duration", unit="s")


def handle_checkout(duration_seconds: float, status_code: int) -> None:
    with tracer.start_as_current_span("POST /checkout"):
        # BEFORE (anti-pattern): DO NOT extract trace_id/span_id into metric attributes
        # request_counter.add(1, {"http.route": "/checkout", "trace_id": trace_id_hex})

        # AFTER: pass only bounded attributes; TraceBasedExemplarFilter attaches trace_id + span_id
        attrs = {"http.request.method": "POST", "http.route": "/checkout", "http.response.status_code": status_code}
        request_counter.add(1, attrs)
        request_duration.record(duration_seconds, attrs)
```

Note that `TraceBasedExemplarFilter` only records exemplars when the active span has the W3C `SAMPLED` flag set (`trace_flags.sampled == True`). That prevents dead exemplar links pointing to traces that your sampler dropped.

### OpenTelemetry Collector Gotcha: `enable_open_metrics: true`

When routing OTLP metrics through the OpenTelemetry Collector to Prometheus, watch the exporter configuration carefully:

- **`prometheusexporter` (pull):** In `opentelemetry-collector-contrib` `v0.166.0` (`exporter/prometheusexporter/factory.go`), `enable_open_metrics` defaults to **`false`**. Unless you explicitly set `enable_open_metrics: true`, the Collector's `/metrics` endpoint renders plain Prometheus text format and silently drops every exemplar!
- **`prometheusremotewrite` (push):** Automatically maps OTLP exemplars onto matching histogram buckets and monotonic sum series in Remote Write payloads.

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317

exporters:
  prometheus:
    endpoint: "0.0.0.0:9464"
    enable_open_metrics: true   # REQUIRED: defaults to false and strips all exemplars

  prometheusremotewrite:
    endpoint: "http://mimir:9009/api/v1/push"

service:
  pipelines:
    metrics:
      receivers: [otlp]
      exporters: [prometheus, prometheusremotewrite]
```

If you need to filter or edit exemplar attributes inside the Collector without losing native trace IDs, see [Inspect and Transform Metric Exemplars with OTTL](https://oneuptime.com/blog/post/2026-12-01-inspect-transform-metric-exemplars-ottl/view). If exemplars disappear somewhere between the Collector and Prometheus, walk the boundary checks in [How to Find Where Prometheus Exemplars Disappear After a Collector](https://oneuptime.com/blog/post/2026-11-15-how-to-find-where-prometheus-exemplars-disappear-after-a-collector/view).

## Step 3: Configure Prometheus `v3.16.0` and Grafana Mimir

Getting exemplars from `/metrics` all the way to clickable dashboard links requires every hop in the pipeline to opt in.

```mermaid
sequenceDiagram
    participant App as App or OTel Collector
    participant Prom as Prometheus v3.16.0
    participant Mimir as Grafana Mimir
    participant UI as Dashboard or Query Client
    participant Traces as Trace Backend

    Prom->>App: GET /metrics (Accept OpenMetrics 1.0.0)
    App-->>Prom: 200 OK (application/openmetrics-text 1.0.0 + trace_id exemplars)
    Prom->>Prom: Store series in TSDB Head + Exemplar in CircularExemplarStorage
    Prom->>Mimir: Remote Write (send_exemplars true)
    Mimir->>Mimir: Store if max_global_exemplars_per_user is greater than 0
    UI->>Prom: GET /api/v1/query_exemplars
    Prom-->>UI: JSON seriesLabels + exemplars (trace_id, span_id, value, timestamp)
    UI->>Traces: Jump to trace_id
```

### Prometheus `v3.16.0` Flags and `prometheus.yml`

Verified directly against `quay.io/prometheus/prometheus:v3.16.0` (`--help`, `config/config.go`, and `docs/feature_flags.md`):

1. **Feature flag is still required:** Start Prometheus with `--enable-feature=exemplar-storage`. Without it, `CircularExemplarStorage` stays length 0 and returns `storage.ErrExemplarsDisabled`.
2. **Buffer size lives in YAML, not a CLI flag:** There is no `--storage.exemplars.max-exemplars` command-line flag in Prometheus `v3.16.0`. Configure `storage.exemplars.max_exemplars` inside `prometheus.yml` (default `100000`; resizable live on reload).
3. **`scrape_protocols` defaults:** When `scrape_native_histograms` is `false` (default), Prometheus `v3.16.0` negotiates `[OpenMetricsText1.0.0, OpenMetricsText0.0.1, PrometheusText1.0.0, PrometheusText0.0.4]`. When `scrape_native_histograms` is `true`, `PrometheusProto` moves to first priority.
4. **Remote Write defaults to `false`:** Set `send_exemplars: true` under `remote_write`. Note that Prometheus `v3.16.0` documentation explicitly states that `--enable-feature=exemplar-storage` must also be enabled for Prometheus to scrape exemplars in the first place.

```bash
prometheus \
  --config.file=/etc/prometheus/prometheus.yml \
  --enable-feature=exemplar-storage
```

```yaml
global:
  scrape_interval: 15s
  scrape_protocols:
    - OpenMetricsText1.0.0
    - OpenMetricsText0.0.1
    - PrometheusText1.0.0
    - PrometheusText0.0.4

storage:
  exemplars:
    max_exemplars: 100000

scrape_configs:
  - job_name: "checkout-api"
    metrics_path: "/metrics"
    static_configs:
      - targets: ["checkout-api:8000"]

remote_write:
  - url: "http://mimir:9009/api/v1/push"
    send_exemplars: true   # Defaults to false
```

If you need exemplars to survive Prometheus restarts cleanly, see [How to Verify Exemplar Recovery After a Prometheus Restart with Memory Snapshots](https://oneuptime.com/blog/post/2026-11-26-how-to-verify-exemplar-recovery-after-a-prometheus-restart-with-memory-snapshots/view).

### Grafana Mimir Configuration (`max_global_exemplars_per_user`)

As outlined in [Grafana Mimir Before You Begin Using Exemplars](https://grafana.com/docs/mimir/latest/manage/use-exemplars/before-you-begin/) and [Store Exemplars in Grafana Mimir](https://grafana.com/docs/mimir/latest/manage/use-exemplars/store-exemplars/), and verified in `grafana/mimir` (`pkg/util/validation/limits.go`), **`max_global_exemplars_per_user` (CLI flag `-ingester.max-global-exemplars-per-user`) defaults to `0`**, which completely disables exemplar ingestion! This was the second half of the failure in Grafana Community #147674.

Enable it in Mimir's `limits` block (or per-tenant runtime overrides):

```yaml
limits:
  max_global_exemplars_per_user: 100000
```

### End-to-End Exemplar Configuration Checklist

| Pipeline Stage | Component | Required Setting | Default | Failure Symptom If Misconfigured | Verification Signal |
| --- | --- | --- | --- | --- | --- |
| App Instrumentation | `prometheus_client` `v0.26.0` | Pass `exemplar={"trace_id": ...}` to `Counter.inc()` / `Histogram.observe()`, keep `<= 128` runes | `None` | No exemplars or `ValueError` at runtime | `curl -H "Accept: application/openmetrics-text;version=1.0.0"` shows `# {trace_id="..."}` |
| App Exposition | Python HTTP handler | `choose_encoder(accept)` or `prometheus_client.openmetrics.exposition.generate_latest` | Root `generate_latest` emits `text/plain` | `/metrics` returns `text/plain` without `# {...}` | Response `Content-Type` starts with `application/openmetrics-text` |
| App SDK | OTel Python `v1.45.3` | Remove `trace_id` from metric attributes; keep `TraceBasedExemplarFilter` | `"trace_based"` | Cardinality explosion if in attributes; no exemplars if span unsampled | OTLP metric payload contains `exemplars` field |
| Collector | OTel `prometheusexporter` | `enable_open_metrics: true` | `false` | Collector `/metrics` strips all exemplars | `curl -H "Accept: application/openmetrics-text;version=1.0.0"` on `:9464/metrics` |
| Scraper & Storage | Prometheus `v3.16.0` | `--enable-feature=exemplar-storage` and `storage.exemplars.max_exemplars` | Feature disabled (`0` slots) | `/api/v1/query_exemplars` returns `[]` | `prometheus_tsdb_exemplar_exemplars_in_storage > 0` |
| Forwarding | Prometheus `remote_write` | `send_exemplars: true` | `false` | Local exemplars exist, remote backend has none | `prometheus_remote_storage_exemplars_total > 0` |
| Long-Term Store | Grafana Mimir | `limits.max_global_exemplars_per_user: 100000` | `0` (disabled) | Remote write succeeds for samples, exemplars rejected/dropped | Mimir `/prometheus/api/v1/query_exemplars` returns results |

## Live Verification: `prometheus-client` `v0.26.0` + Prometheus `v3.16.0`

To verify every claim end to end, we ran a Python 3.13 exporter (`prometheus-client==0.26.0`) simulating 200 requests to `POST /checkout` (180 with `status="200"`, 20 with `status="500"`, latencies from `0.02s` to `0.84s`) and scraped it live with `quay.io/prometheus/prometheus:v3.16.0` started with `--enable-feature=exemplar-storage`.

### 1. Exposition Format Proof (`0.0.4` Plain Text vs OpenMetrics `1.0.0`)

Without an `Accept` header (or when calling root `prometheus_client.generate_latest`), no exemplars appear:

```bash
curl -sS -i http://127.0.0.1:18000/metrics | head -n 14
```

```text
HTTP/1.0 200 OK
Content-Type: text/plain; version=0.0.4; charset=utf-8

# HELP http_requests_total HTTP requests using OpenMetrics exemplars
# TYPE http_requests_total counter
http_requests_total{method="POST",route="/checkout",status="500"} 20.0
http_requests_total{method="POST",route="/checkout",status="200"} 180.0
```

With the OpenMetrics `Accept` header that Prometheus `v3.16.0` sends by default, every counter and populated histogram bucket emits its exemplar inline:

```bash
curl -sS -i -H 'Accept: application/openmetrics-text;version=1.0.0' http://127.0.0.1:18000/metrics
```

```text
HTTP/1.0 200 OK
Content-Type: application/openmetrics-text; version=1.0.0; charset=utf-8; escaping=underscores

# HELP http_requests HTTP requests using OpenMetrics exemplars
# TYPE http_requests counter
http_requests_total{method="POST",route="/checkout",status="500"} 20.0 # {span_id="19d7fe6859607f96",trace_id="e2bf1bfd7e3bc939341b3fcc00d28200"} 1.0 1796382374.2934122
http_requests_created{method="POST",route="/checkout",status="500"} 1.7963823742892034e+09
http_requests_total{method="POST",route="/checkout",status="200"} 180.0 # {span_id="693d52724b05e600",trace_id="34860c1edfd726450f8c16e7dd0db122"} 1.0 1796382374.2935858
http_requests_created{method="POST",route="/checkout",status="200"} 1.7963823742892656e+09
# HELP http_request_duration_seconds Request latency using OpenMetrics exemplars
# TYPE http_request_duration_seconds histogram
http_request_duration_seconds_bucket{le="0.05",route="/checkout"} 58.0 # {span_id="5f56141bd965486f",trace_id="d03e4ba3fbb9c82a6649a1a62d4cd36b"} 0.04 1796382374.29355
http_request_duration_seconds_bucket{le="0.1",route="/checkout"} 87.0 # {span_id="1cb505df98db9d86",trace_id="6ce9fdc4bc56793eacd92f29a042d853"} 0.08 1796382374.2935688
http_request_duration_seconds_bucket{le="0.25",route="/checkout"} 116.0 # {span_id="693d52724b05e600",trace_id="34860c1edfd726450f8c16e7dd0db122"} 0.15 1796382374.2935882
http_request_duration_seconds_bucket{le="0.5",route="/checkout"} 144.0 # {span_id="16ae3e85ef538494",trace_id="06fd8f937e2cdbb49f4f6b0df3b577d2"} 0.35 1796382374.2934783
http_request_duration_seconds_bucket{le="1.0",route="/checkout"} 200.0 # {span_id="bfeb17ea971c424d",trace_id="56f4bab95638f3a9a95db271b7679209"} 0.84 1796382374.2935166
http_request_duration_seconds_bucket{le="+Inf",route="/checkout"} 200.0
http_request_duration_seconds_count{route="/checkout"} 200.0
http_request_duration_seconds_sum{route="/checkout"} 61.89000000000001
http_request_duration_seconds_created{route="/checkout"} 1.7963823742892194e+09
# EOF
```

### 2. Live TSDB Series Count and Internal Exemplar Metrics

Querying Prometheus `v3.16.0` after scraping all targets simultaneously:

```bash
# Compare active series per scrape job
curl -sS -G http://127.0.0.1:19090/api/v1/query \
  --data-urlencode 'query=count by (job) ({job=~"app-.*", __name__!~"up|scrape_.*"})'
```

Observed results from live Prometheus `v3.16.0`:

- `job="app-bad"` (`trace_id` label): **2,200 series** (and `sum(rate(bad_http_requests_total{job="app-bad"}[1m]))` returned **`0`**!)
- `job="app-exemplars"` (OpenMetrics exemplars): **13 series** (a **169x reduction** on just 200 requests)
- `job="app-text-only"` (root `generate_latest`): **13 series**, **0 exemplars**

Prometheus's own `/metrics` endpoint confirmed the circular buffer state:

```text
prometheus_tsdb_exemplar_exemplars_appended_total 7
prometheus_tsdb_exemplar_exemplars_in_storage 7
prometheus_tsdb_exemplar_max_exemplars 100000
prometheus_tsdb_exemplar_out_of_order_exemplars_total 0
prometheus_tsdb_exemplar_series_with_exemplars_in_storage 7
prometheus_tsdb_head_series 2259
```

### 3. Live `/api/v1/query_exemplars` Verification

Query the error counter and tail latency bucket directly via Prometheus's HTTP API:

```bash
START=$(date -u -d '5 minutes ago' +%s)
END=$(date -u +%s)

curl -sS -G http://127.0.0.1:19090/api/v1/query_exemplars \
  --data-urlencode 'query=http_request_duration_seconds_bucket{job="app-exemplars",route="/checkout",le="1.0"}' \
  --data-urlencode "start=$START" \
  --data-urlencode "end=$END"
```

```json
{
    "status": "success",
    "data": [
        {
            "seriesLabels": {
                "__name__": "http_request_duration_seconds_bucket",
                "instance": "exemplar-app:8000",
                "job": "app-exemplars",
                "le": "1.0",
                "route": "/checkout"
            },
            "exemplars": [
                {
                    "labels": {
                        "span_id": "bfeb17ea971c424d",
                        "trace_id": "56f4bab95638f3a9a95db271b7679209"
                    },
                    "value": "0.84",
                    "timestamp": 1796382374.293
                }
            ]
        }
    ]
}
```

Meanwhile, running the exact same `/api/v1/query_exemplars` request against `job="app-text-only"` returned `{"status": "success", "data": []}`.

## Step 4: Emergency Cardinality Firewall (`labeldrop` Warning)

What if a legacy service is actively melting your Prometheus server with `trace_id` labels right now and the code fix will take an hour to deploy? Many runbooks suggest adding `action: labeldrop` in `metric_relabel_configs`:

```yaml
scrape_configs:
  - job_name: "legacy-checkout"
    static_configs:
      - targets: ["legacy-checkout:8000"]
    metric_relabel_configs:
      # EMERGENCY ONLY: stops OOM, but silently corrupts counter/histogram values!
      - action: labeldrop
        regex: "trace_id|span_id"
```

Know what `labeldrop` actually does inside Prometheus before you rely on it. **Prometheus does not sum or re-aggregate samples that collide after relabeling.**

In our live Prometheus `v3.16.0` test (`job="app-bad-labeldrop"`), dropping `trace_id|span_id` cut active series from **2,200 down to 13** immediately, stopping the RAM explosion. However, because all 180 `status="200"` samples and 20 `status="500"` samples shared the exact same scrape timestamp once `trace_id` was stripped, the first sample won while subsequent colliding samples were either silently deduplicated (when `(timestamp, value)` matched, as with every `1.0` counter sample) or rejected as `ErrDuplicateSampleForTimestamp` (when values differed, as with histogram buckets) in `tsdb/head_append.go`. Look at what Prometheus stored:

```text
# Real count (job="app-exemplars"):
http_requests_total{method="POST",route="/checkout",status="200"}  180
http_requests_total{method="POST",route="/checkout",status="500"}   20

# After labeldrop (job="app-bad-labeldrop") -- SILENT 99.4% DATA LOSS:
bad_http_requests_total{method="POST",route="/checkout",status="200"}  1
bad_http_requests_total{method="POST",route="/checkout",status="500"}  1
```

Even worse, `up` stayed `1` and `scrape_samples_post_metric_relabeling` still reported `2200`, giving zero alert that your request totals were silently flattened to `1`. Compare your containment choices before applying a hotfix:

| Containment Action | Stops TSDB OOM? | Preserves Accurate Counts? | Best Used When |
| --- | --- | --- | --- |
| `metric_relabel_configs` `action: labeldrop` | Yes | **No** (colliding samples at same timestamp are dropped) | Emergency stopgap only when dashboards/alerts on that metric are paused |
| `metric_relabel_configs` `action: drop` on `__name__` | Yes | No (metric disappears cleanly instead of reporting fake `1`s) | Preferred emergency circuit breaker so SLO alerts do not read bogus numbers |
| Strip attribute and re-aggregate in OTel Collector | Yes | Yes (via `transform` processor's `aggregate_on_attributes("sum", [...])` or `metricstransform` processor's `aggregate_labels`) | Services already pushing OTLP through a Collector |
| Remove `trace_id` label in app + emit OpenMetrics exemplars | Yes | Yes (plus native metric-to-trace links) | Permanent fix |

If you choose the safer circuit breaker until the code fix deploys, drop the exploding metric family explicitly instead of serving silently corrupted numbers:

```yaml
metric_relabel_configs:
  - source_labels: [__name__]
    regex: "bad_http_requests_.*|bad_http_request_duration_seconds_.*"
    action: drop
```

## Troubleshooting: Why Are My Exemplars Still Not Showing Up?

Walk this decision tree from the application outward. Never debug Grafana panels before proving the `/metrics` endpoint and `/api/v1/query_exemplars` both return data.

```mermaid
flowchart TD
    A["Exemplars missing in dashboard"] --> B["Curl /metrics with Accept OpenMetrics 1.0.0 header"]
    B --> C{"Response includes exemplar lines?"}
    C -- "No" --> D{"Using OTel Collector or Python client?"}
    D -- "Python client" --> E["Switch from root generate_latest to choose_encoder or openmetrics.exposition.generate_latest"]
    D -- "OTel Collector" --> F["Set enable_open_metrics true on prometheusexporter and verify traces are sampled"]
    C -- "Yes" --> G["Check Prometheus metric prometheus_tsdb_exemplar_exemplars_in_storage"]
    G --> H{"Value greater than 0?"}
    H -- "No" --> I["Add --enable-feature=exemplar-storage and keep exemplar labels at most 128 UTF-8 runes"]
    H -- "Yes" --> J{"Using Remote Write and Mimir?"}
    J -- "Yes" --> K["Verify remote_write.send_exemplars true and Mimir max_global_exemplars_per_user greater than 0"]
    J -- "No" --> L["Query /api/v1/query_exemplars directly, then enable Exemplars on Time Series panel"]
```

## Unified Metric-to-Trace Correlation with OneUptime

Once you strip `trace_id` out of your metric labels and adopt OpenTelemetry's default `TraceBasedExemplarFilter`, your services emit clean, low-cardinality metrics alongside distributed traces over standard OTLP. Sending both signals into [OneUptime's OpenTelemetry ingestion endpoint](https://oneuptime.com/docs/en/telemetry/open-telemetry) (or compatible Prometheus and OTLP receivers documented in [OneUptime Compatible Endpoints](https://oneuptime.com/docs/en/telemetry/compatible-endpoints)) lets you keep alert queries fast and cardinality predictable while jumping straight from a p99 latency spike or 5xx burn-rate alert to the exact failing trace.

## Key Takeaways

- Never place `trace_id` or `span_id` inside Prometheus `{...}` metric labels; even 200 requests turned a 13-series metric into 2,200 series and broke `rate()` down to `0` in our live Prometheus `v3.16.0` test.
- In Python `prometheus_client`, pass `exemplar={"trace_id": ..., "span_id": ...}` to `Counter.inc()` and `Histogram.observe()`, keep combined exemplar key+value length within **128 UTF-8 runes**, and serve OpenMetrics via `choose_encoder` or `prometheus_client.openmetrics.exposition.generate_latest`.
- In OpenTelemetry, simply remove `trace_id` from metric attributes; `TraceBasedExemplarFilter` attaches trace context automatically for sampled spans. Remember to set `enable_open_metrics: true` on the Collector's `prometheusexporter`.
- On the storage side, Prometheus `v3.16.0` requires `--enable-feature=exemplar-storage` (with `storage.exemplars.max_exemplars` in YAML), `remote_write.send_exemplars: true`, and Grafana Mimir requires `limits.max_global_exemplars_per_user > 0`.
- Treat `metric_relabel_configs` `labeldrop` strictly as an emergency RAM brake, never a migration: dropping `trace_id` collapses colliding scrape samples silently and flattens counters to `1`.
