# Diagnose Missing service.name Retry Loops in OTel Metric Routing

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, Load Balancing, Observability, Debugging

Description: Diagnose and stop loadbalancing metric retry loops caused by missing service.name in OpenTelemetry Collector v0.86.0 to v0.135.0, plus filter, transform, and upgrade fixes.

Your OpenTelemetry Collector gateway routes metrics across stateful downstream collectors with the `loadbalancing` exporter. Suddenly, metrics from healthy application services like `checkout-api` stop arriving downstream, and OTLP clients start receiving `HTTP 503 {"code":14, "message":"sending queue is full"}` or `HTTP 503 {"code":14, "message":"unable to get service name"}`.

The frustrating part is that standard gateway dashboards make everything look fine:

- **`otelcol_loadbalancer_backend_outcome_total{success="false"}` is `0`**, and every downstream collector shows low CPU and clean logs.
- **`otelcol_exporter_send_failed_metric_points_total` stays at `0`** while the retry loop is wedged.
- **Error-level log alerts never fire**, because `exporterhelper`'s retry loop logs its storm at **`info`** level rather than `error` level.

The trigger is a single metric resource missing the `service.name` resource attribute (commonly emitted by `hostmetrics`, `kubeletstats`, `prometheus`, or a custom exporter with a typo). On **OpenTelemetry Collector Contrib `v0.86.0` through `v0.135.0`**, that one nameless resource poisons its entire batch and triggers retry loops in either the gateway exporter (reported in [opentelemetry-collector-contrib#41550](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/41550)) or every upstream OTLP sender.

Two upstream releases changed this behavior:

1. **`v0.136.0` through `v0.165.0`** (PR [#41838](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/41838), merged September 2025): drops only resources lacking `service.name`, logs the offending resource attributes at `error` level, routes valid co-batched services normally, and returns `consumererror.NewPermanent` if no valid resources remain.
2. **`v0.166.0+`** (PR [#52505](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/52505), merged November 2026): routes metrics with missing or empty `service.name` by hashing all resource attributes (`identity.OfResource`), eliminating both retry loops and metric drops. (Earlier, in `v0.153.0` via PR [#48533](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/48533), the exporter type was renamed to `load_balancing`, keeping `loadbalancing` as a deprecated alias.)

Every source reference below is pinned to upstream release tags (`v0.124.0`, `v0.135.0`, `v0.136.0`, `v0.165.0`, and `v0.166.0`), and every failure mode, Prometheus metric snapshot, HTTP response, and mitigation config was verified locally in Docker against real `otel/opentelemetry-collector-contrib` `0.135.0`, `0.165.0`, and `0.166.0` containers.

## Why One Nameless Metric Resource Deadlocks Older Gateways

Unlike traces (which default to `routing_key: traceID`), the `loadbalancing` exporter defaults metrics to `routing_key: service` whenever `routing_key` is omitted or empty ([`v0.135.0/exporter/loadbalancingexporter/metrics_exporter.go#L65-L78`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.135.0/exporter/loadbalancingexporter/metrics_exporter.go#L65-L78)). Three interacting mechanics turn a missing `service.name` attribute into a cluster-wide outage on `v0.86.0` through `v0.135.0`.

### 1. All-or-nothing batch abort with a non-permanent error

In [`v0.135.0/exporter/loadbalancingexporter/metrics_exporter.go#L96-L105`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.135.0/exporter/loadbalancingexporter/metrics_exporter.go#L96-L105) and [`#L155-L180`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.135.0/exporter/loadbalancingexporter/metrics_exporter.go#L155-L180), `ConsumeMetrics` splits incoming metrics by `service.name` before touching any backend exporter:

```go
func (e *metricExporterImp) ConsumeMetrics(ctx context.Context, md pmetric.Metrics) error {
	var batches map[string]pmetric.Metrics

	switch e.routingKey {
	case svcRouting:
		var err error
		batches, err = splitMetricsByResourceServiceName(md)
		if err != nil {
			return err
		}
// ...
}

func splitMetricsByResourceServiceName(md pmetric.Metrics) (map[string]pmetric.Metrics, error) {
	results := map[string]pmetric.Metrics{}

	for i := 0; i < md.ResourceMetrics().Len(); i++ {
		rm := md.ResourceMetrics().At(i)

		svc, ok := rm.Resource().Attributes().Get(string(conventions.ServiceNameKey))
		if !ok {
			return nil, errors.New("unable to get service name")
		}
		// ...
	}
	return results, nil
}
```

Two details here create massive blast radius:

- **Mixed-batch collateral damage:** If an upstream `batch` processor merges metrics from 20 healthy services with a single `ResourceMetrics` entry lacking `service.name`, `splitMetricsByResourceServiceName` aborts on the first nameless resource and discards the routing map for the entire batch. None of the 20 healthy services reach a backend.
- **Retryable error classification:** Returning plain `errors.New("unable to get service name")` instead of `consumererror.NewPermanent(...)` signals a transient failure. Every retry layer treats the error as temporary and replays the exact same immutable payload.

### 2. The zero-valued BackOffConfig infinite `0s` loop (`v0.115.0` to `v0.135.0`)

Top-level `sending_queue`, `retry_on_failure`, and `timeout` support was added to `loadbalancing` in `v0.115.0` (PR [#36094](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/36094)). However, [`createDefaultConfig()`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.135.0/exporter/loadbalancingexporter/factory.go#L36-L48) leaves `BackOffConfig` at Go's zero value rather than calling `configretry.NewDefaultBackOffConfig()`:

```go
func createDefaultConfig() component.Config {
	otlpFactory := otlpexporter.NewFactory()
	otlpDefaultCfg := otlpFactory.CreateDefaultConfig().(*otlpexporter.Config)
	otlpDefaultCfg.ClientConfig.Endpoint = "placeholder:4317"

	return &Config{
		// By default we disable resilience options on loadbalancing exporter level
		// to maintain compatibility with workflow in previous versions
		Protocol: Protocol{
			OTLP: *otlpDefaultCfg,
		},
	}
}
```

When an operator enables retries with just `retry_on_failure: { enabled: true }` (as in issue `#41550`), every duration field remains `0`:

- `InitialInterval: 0s`
- `MaxInterval: 0s`
- `MaxElapsedTime: 0s` (documented in [`configretry/backoff.go#L40-L42`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.124.0/config/configretry/backoff.go#L40-L42) as: *"If set to 0, the retries are never stopped."*)

`BackOffConfig.Validate()` ([`backoff.go#L45-L73`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.124.0/config/configretry/backoff.go#L45-L73)) accepts `0` as valid. Inside [`retry_sender.go#L74-L148`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.124.0/exporter/exporterhelper/internal/retry_sender.go#L74-L148), `expBackoff.NextBackOff()` returns `0s` on every pass, and `maxElapsedTime.IsZero()` stays `true`. Because `TimeoutSender` is nested **inside** `RetrySender` ([`base_exporter.go#L66-L104`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.124.0/exporter/exporterhelper/internal/base_exporter.go#L66-L104)), the configured `timeout: 10s` only bounds each microsecond-long `ConsumeMetrics` call, never the outer retry loop.

The result is a permanent deadlock:

1. Each poison-pill batch pins one `sending_queue` consumer goroutine in a hot `interval: "0s"` loop forever.
2. Once `num_consumers` (commonly configured as `10`, since `v0.115.0` through `v0.141.0` `loadbalancing` leaves `QueueSettings` zero-valued and requires explicit positive values when enabling `sending_queue`) poison-pill batches arrive, zero workers remain to drain the queue.
3. `sending_queue` fills to `queue_size` (commonly `1000`, matching `exporterhelper`'s standard default later adopted by `loadbalancing` in `v0.142.0` via PR [#44320](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/44320)) and rejects all subsequent traffic - including healthy services - with `sending queue is full`.
4. Even if explicit backoff bounds (`initial_interval: 5s`, `max_interval: 30s`, `max_elapsed_time: 5m`) are configured, a trickle of 2 nameless batches per minute across 10 workers still saturates every worker for 5 minutes at a time and drops co-batched healthy metrics when retries expire.

### 3. Upstream retry storms even when gateway retries are off (`v0.86.0` to `v0.135.0`)

Disabling top-level `retry_on_failure` and `sending_queue` on the gateway does not prevent retry loops. When `ConsumeMetrics` returns the plain non-permanent error synchronously to `otlpreceiver`, [`otlpreceiver/internal/errors/errors.go#L15-L38`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.124.0/receiver/otlpreceiver/internal/errors/errors.go#L15-L38) translates it into a retryable transport status:

- **OTLP/gRPC:** `codes.Unavailable` (code `14`)
- **OTLP/HTTP:** `503 Service Unavailable`

Every upstream edge or agent Collector (`otlp` exporter enables `retry_on_failure` by default with `5s` to `30s` exponential backoff over `5m`) and every OTLP SDK retries the exact same payload repeatedly until its queue backs up or drops data.

```mermaid
sequenceDiagram
    participant Client as Upstream Agent / OTLP Client
    participant Rx as Gateway OTLP Receiver
    participant Q as Tier 1 Queue + ObsReportSender
    participant Ret as Tier 1 RetrySender
    participant LB as loadbalancing ConsumeMetrics
    participant BE as Downstream Collector Backends

    Note over Client,BE: Path A: Gateway retry_on_failure enabled (default zero BackOffConfig on v0.115.0 to v0.135.0)
    Client->>Rx: POST /v1/metrics (missing service.name)
    Rx->>Q: Enqueue batch (returns HTTP 200 immediately)
    Q->>Ret: Worker dequeues batch (ObsReportSender waiting)
    loop Forever at interval 0s (max_elapsed_time == 0)
        Ret->>LB: ConsumeMetrics(batch)
        LB-->>Ret: errors.New("unable to get service name")
        Note over Ret: IsPermanent == false -> info log flood, worker wedged
        Note over BE: Never called (backend_outcome failures == 0)
    end
    Client->>Rx: POST /v1/metrics (valid checkout-api)
    Rx->>Q: Enqueue fails (all workers wedged, queue full)
    Q-->>Rx: sending queue is full
    Rx-->>Client: HTTP 503 (gRPC code 14 Unavailable)

    Note over Client,BE: Path B: Gateway retry_on_failure disabled (default on v0.86.0 to v0.135.0)
    Client->>Rx: POST /v1/metrics (mixed valid + nameless resource)
    Rx->>LB: ConsumeMetrics(mixed batch)
    LB-->>Rx: errors.New("unable to get service name")
    Rx-->>Client: HTTP 503 (gRPC code 14 Unavailable)
    Note over Client: Agent otlp exporter enters 5m backoff retry loop
```

## Behavior Across OpenTelemetry Collector Releases

Upgrading does not produce identical behavior across every release after `v0.135.0`. The table below summarizes the exact progression verified in pinned upstream Go source and live container runs.

| Collector Contrib Version | Missing `service.name` (`routing_key: service`) | Empty `service.name: ""` | Mixed Batch (Valid + Nameless) | Sync OTLP/HTTP Status (No Queue) | Retry Loop Risk | Log Signature |
| --- | --- | --- | --- | --- | --- | --- |
| `v0.86.0` - `v0.114.0` | Aborts batch with plain error | Routes all to key `""` (hotspot) | Entire batch aborted; valid services dropped | `503` (`code: 14`, retryable) | Upstream clients/agents loop | Upstream retry logs |
| `v0.115.0` - `v0.135.0` | Aborts batch with plain error | Routes all to key `""` (hotspot) | Entire batch aborted; valid services stalled/dropped | `503` (`code: 14`, retryable) | Gateway worker deadlock (`0s` loop if bounds omitted) or upstream loop | `info`: `Exporting failed. Will retry...` (`unable to get service name`) |
| `v0.136.0` - `v0.165.0` (PR `#41838`) | Drops nameless resource; returns `consumererror.NewPermanent` if batch has 0 valid resources | Routes all to key `""` (hotspot) | Valid services routed; nameless resource dropped | `500` (`code: 13`, permanent) on pure nameless (`200` on enqueue with default queue on `v0.163.0+`); `200` on mixed | None (permanent error stops retries) | `error`: `failed to export metric` with full resource attributes map |
| `v0.166.0+` (PR `#52505`) | Routes by `identity.OfResource` hash (same as `routing_key: resource`) | Routes by `identity.OfResource` hash | All resources routed deterministically across backends | `200` on all batches | None | None (no error or drop) |

Two cross-signal notes help avoid confusion when auditing shared gateways:

- **Logs and traces behave differently:** On `v0.135.0`, `loadbalancing` only routed logs by `traceID` (generating a random key for traceless logs); later releases added `service` log routing, `v0.165.0` added resource-hash fallback for logs missing `service.name` (PR [#52483](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/52483)), and `v0.166.0` brought the same fallback to metrics (PR `#52505`). Traces default to `traceID`, and under `routing_key: service` they composite `service.name` via the attribute router rather than returning `"unable to get service name"`.
- **Separate top-level retry hazard:** Even on `v0.166.0`, enabling top-level `retry_on_failure` on `load_balancing` causes duplicate delivery to healthy backends whenever one downstream collector returns `503` (see our deep dive on [detecting duplicate logs during load-balancing exporter retries](https://oneuptime.com/blog/post/2026-12-03-detect-duplicate-logs-load-balancing-exporter/view)).

## Diagnosing the Retry Loop in Production

Understanding the `exporterhelper` wrapper order in [`base_exporter.go#L66-L104`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.124.0/exporter/exporterhelper/internal/base_exporter.go#L66-L104) explains why the failure hides from conventional alerting:

`QueueSender` -> `ObsReportSender` -> `RetrySender` -> `TimeoutSender` -> `loadbalancing.ConsumeMetrics`

Because `ObsReportSender` wraps **outside** `RetrySender`, `otelcol_exporter_send_failed_metric_points_total` only increments when `RetrySender.Send()` returns an error. During an unbounded `max_elapsed_time: 0s` retry loop, `RetrySender.Send()` never returns.

Here is the real `/metrics` snapshot captured from `otel/opentelemetry-collector-contrib:0.135.0` with `num_consumers: 2` and `queue_size: 10` after 1 valid point followed by 14 nameless points and 1 more valid point:

```text
otelcol_exporter_queue_capacity{data_type="metrics",exporter="loadbalancing"} 10
otelcol_exporter_queue_size{data_type="metrics",exporter="loadbalancing"} 10
otelcol_exporter_queue_size{data_type="metrics",exporter="otlp/loadbalancing_lb-b1:5317"} 0
otelcol_exporter_queue_size{data_type="metrics",exporter="otlp/loadbalancing_lb-b2:5317"} 0
otelcol_exporter_sent_metric_points_total{exporter="loadbalancing"} 1
otelcol_exporter_send_failed_metric_points_total{exporter="loadbalancing"} 0
otelcol_exporter_enqueue_failed_metric_points_total{exporter="loadbalancing"} 5
otelcol_loadbalancer_backend_outcome_total{endpoint="lb-b1:5317",success="true"} 1
otelcol_receiver_accepted_metric_points_total{receiver="otlp",transport="http"} 11
otelcol_receiver_refused_metric_points_total{receiver="otlp",transport="http"} 5
```

Look at the smoking-gun contrast in that snapshot:

1. The top-level `loadbalancing` queue is **100% full** (`10 / 10`), while every child `otlp/loadbalancing_<endpoint>` sub-exporter queue is completely **empty** (`0`). (Note: PR [#43721](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/43721) in `v0.139.0` removed the per-endpoint ID suffix, and PR [#43960](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/43960) in `v0.140.0` disabled child sub-exporter metrics with `metricnoop`, so on `v0.135.0` and earlier you will see both top-level and child queues directly.)
2. `otelcol_exporter_send_failed_metric_points_total` is **`0`**, and `otelcol_loadbalancer_backend_outcome_total` has **no `success="false"` series**.
3. `otelcol_exporter_sent_metric_points_total` is frozen at `1`, while `otelcol_exporter_enqueue_failed_metric_points_total` and `otelcol_receiver_refused_metric_points_total` rise with every incoming request.
4. In the same ~3-second window, gateway container logs accumulated **109,331** `info`-level retry lines:

```text
2026-12-04T08:22:54.456Z	info	internal/retry_sender.go:133	Exporting failed. Will retry the request after interval.	{"otelcol.component.id": "loadbalancing", "otelcol.component.kind": "exporter", "otelcol.signal": "metrics", "error": "unable to get service name", "interval": "0s"}
```

### Triage decision tree

```mermaid
flowchart TD
    Sym["Symptom: Downstream metrics missing or OTLP HTTP 503 / gRPC Unavailable"] --> QCheck{"Is gateway otelcol_exporter_queue_size pegged near capacity?"}

    QCheck -->|"Yes"| BCheck{"Is loadbalancer_backend_outcome success=false rising?"}
    BCheck -->|"Yes"| Down["Downstream backend outage or network failure (not missing service.name)"]
    BCheck -->|"No (0 failures, sent rate == 0)"| LogCheck{"Check gateway INFO logs for unable to get service name"}

    LogCheck -->|"Found with interval 0s"| Trap1["Confirmed: v0.115.0-v0.135.0 infinite retry deadlock (zero BackOffConfig)"]
    LogCheck -->|"Found with backoff interval > 0s"| Trap2["Confirmed: v0.115.0-v0.135.0 worker starvation + mixed-batch poisoning"]
    LogCheck -->|"Not found"| Other["Inspect timeout, DNS/K8s resolver, or CPU throttling"]

    QCheck -->|"No (queue disabled or 0)"| SyncCheck{"Check upstream agent logs for HTTP 503 unable to get service name"}
    SyncCheck -->|"Found"| Trap3["Confirmed: v0.86.0-v0.135.0 synchronous 503 triggering upstream retry loop"]
    SyncCheck -->|"HTTP 500 Permanent error or gateway ERROR log"| Era2["Collector is v0.136.0-v0.165.0: inspect gateway ERROR log for offending resource attributes"]
```

### PromQL queries that catch the silent deadlock

Standard alerts on `otelcol_exporter_send_failed_metric_points_total` will miss an unbounded `0s` deadlock. Alert on queue saturation combined with stalled sends and enqueue rejections instead:

```promql
# 1. Queue saturation with stalled export throughput (catches deadlocked consumer workers)
# ignoring (data_type) is required because queue_size/queue_capacity carry data_type="metrics" while sent_metric_points does not
(
  otelcol_exporter_queue_size{data_type="metrics", exporter=~"loadbalancing.*|load_balancing.*"}
  /
  otelcol_exporter_queue_capacity{data_type="metrics", exporter=~"loadbalancing.*|load_balancing.*"}
) > 0.8
and ignoring (data_type)
rate(otelcol_exporter_sent_metric_points_total{exporter=~"loadbalancing.*|load_balancing.*"}[5m]) == 0

# 2. Enqueue failures when the queue overflows (blocking valid application metrics)
sum by (pod, exporter) (
  rate(otelcol_exporter_enqueue_failed_metric_points_total{exporter=~"loadbalancing.*|load_balancing.*"}[5m])
) > 0

# 3. Queue non-empty while backend outcomes are silent or absent (proves failure occurs BEFORE backend dispatch)
(
  otelcol_exporter_queue_size{data_type="metrics", exporter=~"loadbalancing.*|load_balancing.*"} > 0
)
unless on (pod)
(
  sum by (pod) (rate(otelcol_loadbalancer_backend_outcome_total[5m])) > 0
)
```

> **Prometheus suffix note across Collector versions:** The `_total` counter names above match `v0.135.0` (and earlier Collectors using default Prometheus unit/counter suffixes). Newer Collector releases (verified on `v0.161.0` through `v0.166.0`) omit counter suffixes by default on the built-in Prometheus reader, exporting `otelcol_exporter_sent_metric_points`, `otelcol_exporter_enqueue_failed_metric_points`, and `otelcol_loadbalancer_backend_outcome` instead.

### Confirming the log signature and finding the offending producer

First, inspect `info`-level logs on your gateway pods (do not filter to `error` on `v0.135.0` or earlier):

```bash
# Confirm the retry loop and count repetitions over the last 2 minutes
kubectl -n observability logs -l app=otel-gateway --since=2m \
  | grep "unable to get service name" \
  | head -n 5

# Check whether retry_on_failure is spinning at interval 0s
kubectl -n observability logs -l app=otel-gateway --since=1m \
  | grep -c '"interval": "0s"'
```

On **`v0.136.0` through `v0.165.0`**, the exporter prints the offending resource attributes right in the `error` log, telling you immediately which host, pod, or scraper lacked `service.name`:

```text
2026-12-04T08:24:20.426Z	error	loadbalancingexporter@v0.165.0/metrics_exporter.go:112	failed to export metric	{"otelcol.component.id": "loadbalancing", "error": "unable to get service name from resource metric with attributes: map[host.name:worker-node-03]"}
```

On **`v0.135.0` and earlier**, the error message is only `"unable to get service name"` with no attributes attached. To pinpoint which upstream producer is sending nameless resources without taking the pipeline down:

1. **Tap a short sample with a filtered debug branch** (add a `metrics/audit` pipeline sharing the `otlp` receiver, attach a `filter` processor that drops resources **with** `service.name`, and export the remaining nameless resources to `debug: { verbosity: detailed }` for 30 seconds).
2. **Or inspect captured OTLP/JSON payloads locally with `jq`** to list every `resourceMetrics` block missing a non-empty `service.name`:

```bash
jq '
  .resourceMetrics[]
  | select(
      ([.resource.attributes[]? | select(.key == "service.name" and (.value.stringValue // "") != "")] | length) == 0
    )
  | {
      resource_attributes: (.resource.attributes // []),
      scopes: [.scopeMetrics[]?.scope.name],
      metrics: [.scopeMetrics[]?.metrics[]?.name]
    }
' sample-otlp-metrics.json
```

Once you identify the emitter, check whether it is an infrastructure receiver (`hostmetrics`, `kubeletstats`, `prometheus`, `k8scluster`) or an application SDK with missing or overridden `OTEL_SERVICE_NAME` / `OTEL_RESOURCE_ATTRIBUTES` settings (see [how to resolve conflicting OpenTelemetry service name settings](https://oneuptime.com/blog/post/2026-11-15-how-to-resolve-conflicting-opentelemetry-service-name-settings/view)).

## Local Reproduction Matrix (`v0.135.0` vs `v0.165.0` vs `v0.166.0`)

You can verify how your Collector release behaves with a single mixed OTLP/JSON payload containing one valid service (`checkout-api`) and one nameless host resource (`worker-node-03`):

```json
{
  "resourceMetrics": [
    {
      "resource": {
        "attributes": [
          {"key": "service.name", "value": {"stringValue": "checkout-api"}}
        ]
      },
      "scopeMetrics": [{
        "scope": {"name": "checkout"},
        "metrics": [{
          "name": "http.server.request.count",
          "sum": {
            "aggregationTemporality": 2,
            "isMonotonic": true,
            "dataPoints": [{"asInt": "1", "timeUnixNano": "1764836000000000000"}]
          }
        }]
      }]
    },
    {
      "resource": {
        "attributes": [
          {"key": "host.name", "value": {"stringValue": "worker-node-03"}}
        ]
      },
      "scopeMetrics": [{
        "scope": {"name": "hostmetrics"},
        "metrics": [{
          "name": "system.cpu.utilization",
          "gauge": {
            "dataPoints": [{"asDouble": 0.42, "timeUnixNano": "1764836000000000000"}]
          }
        }]
      }]
    }
  ]
}
```

Sending that payload and a pure-nameless payload to our local two-backend Docker test harness (`curl -i -H "Content-Type: application/json" -d @mixed.json http://127.0.0.1:14318/v1/metrics`) produced these exact outcomes:

| Collector Image & Config | Pure Nameless Payload (`missing.json`) | Mixed Payload (`mixed.json`) | Valid `checkout-api` Delivered Downstream? | Gateway Retry Loop? |
| --- | --- | --- | --- | --- |
| `0.135.0` + `retry_on_failure: { enabled: true }` + `sending_queue` (`queue_size: 10`, `num_consumers: 2`) | First 10 return `200`, req 11+ return `503 sending queue is full` | Blocked once queue fills (`503`) | **No** (0 after poison) | **Yes** (`109,331` `0s` retry logs in ~3s) |
| `0.135.0` default (no top-level queue or retry) | `503 {"code":14, "message":"unable to get service name"}` | `503 {"code":14, "message":"unable to get service name"}` | **No** (`b1=0, b2=0`) | Upstream agent loops on HTTP `503` |
| `0.135.0` + `filter` guard | `200 {"partialSuccess":{}}` | `200 {"partialSuccess":{}}` | **Yes** (`b1=1`), nameless dropped (filter counter increments) | **No** (`0` retries) |
| `0.135.0` + `transform` fallback | `200 {"partialSuccess":{}}` | `200 {"partialSuccess":{}}` | **Yes** (all delivered with `unknown_host:worker-node-03`) | **No** (`0` retries) |
| `0.165.0` (PR `#41838`, `sending_queue.enabled: false`, `retry_on_failure.enabled: true`) | `500 {"code":13, "message":"not retryable error: Permanent error: ..."}` (`200` on enqueue with default queue, dropped in worker) | `200 {"partialSuccess":{}}` | **Yes** (nameless dropped + logged at `error`) | **No** (`0` retries) |
| `0.166.0` (PR `#52505`) | `200 {"partialSuccess":{}}` | `200 {"partialSuccess":{}}` | **Yes** (all resources spread across `b1` and `b2`) | **No** (`0` retries) |

## Mitigating on Older Collectors and Upgrading Permanently

Choose the mitigation that matches whether nameless metrics are legitimate infrastructure telemetry (keep them) or uninstrumented garbage (drop and alert), and whether you can upgrade immediately.

```mermaid
flowchart LR
    In["Incoming OTLP Metrics (mixed valid + nameless resources)"] --> Choice{"Can you upgrade to v0.166.0+ now?"}

    Choice -->|"Yes"| Upg["Upgrade to v0.166.0+ load_balancing (native resource-hash fallback, zero drops)"]
    Choice -->|"No (pinned <= v0.135.0)"| Keep{"Must you keep metrics missing service.name?"}

    Keep -->|"Yes (hostmetrics / kubeletstats)"| Opt1["Option 1: transform processor derives spreadable service.name before batch"]
    Keep -->|"Yes (no service affinity needed)"| Opt3["Option 3: Switch routing_key to resource, metric, or streamID"]
    Keep -->|"No (strict governance)"| Opt2["Option 2: filter processor drops nameless metrics + alert on filtered counter"]

    Opt1 --> Safe["Hardened loadbalancing (explicit retry bounds or top-level retry disabled)"]
    Opt2 --> Safe
    Opt3 --> Safe
    Upg --> Backends["Downstream Collector Pool -> OneUptime"]
    Safe --> Backends
```

### Option 1: Synthesize a spreadable fallback `service.name` with `transform` (keep all metrics)

If `hostmetrics`, `kubeletstats`, or Prometheus scrapers legitimately emit metrics without `service.name`, use the `transform` processor **before** `batch` and `loadbalancing` to populate a deterministic fallback.

Avoid setting every nameless resource to a single static string like `"unknown_service"`: consistent hashing would route 100% of your nameless infrastructure metrics to a single backend collector and hotspot it. Instead, derive a spreadable name from `k8s.deployment.name`, `k8s.node.name`, or `host.name`, and only fall back to `"unknown_service"` as a last resort:

```yaml
# Validated live on otelcol-contrib v0.135.0 (compatible with v0.120.0+)
processors:
  transform/default_service_name:
    error_mode: ignore
    metric_statements:
      - set(resource.attributes["service.name"], Concat(["unknown_k8s:", resource.attributes["k8s.deployment.name"]], "")) where (resource.attributes["service.name"] == nil or resource.attributes["service.name"] == "") and resource.attributes["k8s.deployment.name"] != nil
      - set(resource.attributes["service.name"], Concat(["unknown_host:", resource.attributes["host.name"]], "")) where (resource.attributes["service.name"] == nil or resource.attributes["service.name"] == "") and resource.attributes["host.name"] != nil
      - set(resource.attributes["service.name"], "unknown_service") where resource.attributes["service.name"] == nil or resource.attributes["service.name"] == ""

  batch:
    send_batch_size: 8192
    timeout: 5s

service:
  pipelines:
    metrics:
      receivers: [otlp]
      processors: [transform/default_service_name, batch]
      exporters: [loadbalancing]
```

Two version notes for older fleets:

- **Collector `v0.119.x` and earlier:** Use the nested `context: resource` block format (`metric_statements: [{ context: resource, statements: ['set(attributes["service.name"], ...)'] }]`), where paths omit the `resource.` prefix (see the [v0.119.x transformprocessor README](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/release/0.119.x/processor/transformprocessor/README.md)).
- **`resource` processor alternative:** If you only need a constant fallback and do not have empty-string `service.name: ""` values, `resource: { attributes: [{ key: service.name, value: unknown_service, action: insert }] }` inserts `service.name` only when absent, though it cannot spread across backends by host attribute or overwrite empty strings.

### Option 2: Drop nameless metrics cleanly with `filter` and alert on drops

If your platform enforces `service.name` as a required contract and you want to protect the gateway without fabricating service names, drop metrics lacking `service.name` with the `filter` processor.

In [`v0.124.0/processor/filterprocessor/metrics.go#L123-L186`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.124.0/processor/filterprocessor/metrics.go#L123-L186), dropping all metrics under a `ResourceMetrics` automatically prunes empty `ScopeMetrics` and empty `ResourceMetrics` slices (and returns `processorhelper.ErrSkipProcessingData` if the whole batch becomes empty). Therefore `loadbalancing` never sees a nameless `ResourceMetrics` entry.

Always set `error_mode: ignore` explicitly on Collectors older than `v0.153.0` (the default remained `propagate`, which aborts the pipeline on any OTTL evaluation error, until the `processor.filter.defaultErrorModeIgnore` feature gate moved to beta in `v0.153.0` and stabilized in `v0.157.0`):

```yaml
# Validated live on otelcol-contrib v0.135.0 (compatible with v0.86.0 through v0.145.x, and still accepted in v0.166.0)
processors:
  filter/require_service_name:
    error_mode: ignore
    metrics:
      metric:
        - resource.attributes["service.name"] == nil or resource.attributes["service.name"] == ""

  batch:
    send_batch_size: 8192
    timeout: 5s

service:
  pipelines:
    metrics:
      receivers: [otlp]
      processors: [filter/require_service_name, batch]
      exporters: [loadbalancing]
```

If you later migrate to `v0.146.0+` and still want strict drops, you can switch to the newer flat `metric_conditions:` syntax documented in the [v0.166.0 filterprocessor README](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/filterprocessor/README.md):

```yaml
# Collector v0.146.0+ flat syntax (optional; legacy metrics.metric remains supported)
processors:
  filter/require_service_name:
    error_mode: ignore
    metric_conditions:
      - resource.attributes["service.name"] == nil or resource.attributes["service.name"] == ""
```

In our live `0.135.0` run, every dropped datapoint incremented the processor's built-in counter (`otelcol_processor_filter_datapoints.filtered`, exported by Prometheus as `otelcol_processor_filter_datapoints_filtered_ratio_total` on `0.135.0` because its metadata unit is `"1"`, and as `otelcol_processor_filter_datapoints_filtered` on `0.161.0` through `0.166.0` when counter/unit suffixes are omitted by default). Alert on it so missing instrumentation stays visible:

```promql
# Alert when producers emit metrics missing service.name (dropped by filter/require_service_name)
# On v0.161.0+, use otelcol_processor_filter_datapoints_filtered without the _ratio_total suffix
sum by (pod, filter) (
  rate(otelcol_processor_filter_datapoints_filtered_ratio_total{filter="filter/require_service_name"}[5m])
) > 0
```

### Option 3: Switch `routing_key` (`resource`, `metric`, or `streamID`)

If downstream stateful processors do not require all metrics of a service to land on the same collector, switching `routing_key` avoids `splitMetricsByResourceServiceName` completely on every Collector version:

| `routing_key` | Supported Versions | Hash Input | Behavior When `service.name` Missing | Stateful Metric Aggregation Compatibility | Overhead & Cardinality Notes |
| --- | --- | --- | --- | --- | --- |
| `service` (default) | `v0.86.0+` | `resource.attributes["service.name"]` | Loops (`<= v0.135.0`), drops (`v0.136.0` - `v0.165.0`), or hashes resource (`v0.166.0+`) | Keeps entire service on one collector | Lowest CPU; large services can hotspot a single backend |
| `resource` | `v0.86.0+` | Hash of all resource attributes (`identity.OfResource`) | Works cleanly on all versions; spreads across backends | Preserves per-pod/host stream affinity (`cumulativetodelta` safe) | Low CPU; ideal drop-in replacement for `service` on older Collectors |
| `metric` | `v0.86.0+` | Metric name (`m.Name()`) | Works cleanly on all versions | Preserves per-metric-name affinity | Moderate CPU; high-volume metrics (like `http.server.duration`) can hotspot one backend |
| `streamID` | `v0.105.0+` (PR `#34086`) | Hash of resource + scope + metric + datapoint attributes | Works cleanly on all versions | Preserves exact time-series affinity (best spread for stateful processors) | Highest CPU and memory (splits per datapoint; optimized in `v0.160.0+` via PR `#49726`) |
| `attributes` | `v0.147.0+` (PR `#45708`) | Ordered composite of `routing_attributes` (`name=value\|`) | Encodes missing attribute as `name=\|` (no error) | Preserves affinity for chosen tenant/cluster keys | Flexible, but unavailable on `<= v0.135.0` |

If you need `routing_key: service` for application metrics and `routing_key: resource` for infrastructure metrics, split them upstream with a signal-scoped `routing/metrics` connector (see [how to share OTel routing across signals without crossing pipeline types](https://oneuptime.com/blog/post/2026-12-03-share-otel-routing-connector-across-signals/view)).

### Option 4: Always harden `retry_on_failure` on `loadbalancing` (even on `v0.166.0`)

Checking [`v0.166.0/exporter/loadbalancingexporter/factory.go#L41-L54`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/factory.go#L41-L54) reveals an important surprise: **`createDefaultConfig()` still leaves `BackOffConfig` at Go's zero value in `v0.166.0`**. Enabling top-level `retry_on_failure: { enabled: true }` without explicit durations still sets `initial_interval: 0s` and `max_elapsed_time: 0s` for any retryable error (such as backend timeouts or DNS resolution failures).

Follow two rules on every Collector version:

1. **Prefer Tier 2 retries over Tier 1 retries:** Leave top-level `retry_on_failure.enabled: false` on `loadbalancing` / `load_balancing`, and rely on per-endpoint `protocol.otlp.retry_on_failure` (which inherits `otlpexporter`'s safe defaults: `5s` initial, `30s` max, `5m` max elapsed). This isolates failures to the single affected backend and avoids replaying full batches to healthy backends.
2. **If you must enable top-level `retry_on_failure`, set every bound explicitly:**

```yaml
exporters:
  loadbalancing: # rename to load_balancing on v0.153.0+
    timeout: 10s
    sending_queue:
      enabled: true
      num_consumers: 10
      queue_size: 1000
    retry_on_failure:
      enabled: true
      initial_interval: 5s
      randomization_factor: 0.5
      multiplier: 1.5
      max_interval: 30s
      max_elapsed_time: 5m
    protocol:
      otlp:
        tls:
          insecure: false
        sending_queue:
          enabled: true
          queue_size: 1000
        retry_on_failure:
          enabled: true
          initial_interval: 5s
          max_interval: 30s
          max_elapsed_time: 5m
    resolver:
      k8s:
        service: otel-downstream-headless.observability
```

### Option 5: Upgrade to `v0.136.0+` or `v0.166.0+`

Upgrading eliminates the `service.name` retry loop permanently, with one behavioral difference to plan for:

- **Upgrading to `v0.136.0` through `v0.165.0`:** Stops retry loops via `consumererror.NewPermanent` and protects co-batched healthy services, while **dropping** nameless resources and logging their exact resource attributes at `error` level.
- **Upgrading to `v0.166.0+`:** Stops both retry loops and metric drops by routing missing or empty `service.name` resources via resource-attribute hash (`identity.OfResource`). Rename `loadbalancing:` to `load_balancing:` when upgrading from pre-`v0.153.0`, and anticipate a possible downstream metric-volume bump if nameless infrastructure metrics were previously being dropped or rejected.

## Monitoring Gateway Pipelines Sending Metrics to OneUptime

Once your gateway tier cleanly load-balances metrics across stateful collectors and exports them over OTLP to an observability backend like [OneUptime](https://oneuptime.com/docs/en/telemetry/open-telemetry), pair the pipeline fix with internal Collector telemetry scraped into the same platform:

1. **Alert on gateway queue fill + stalled send rate**, not just `otelcol_exporter_send_failed_metric_points_total`, so any future retry deadlock surfaces in minutes rather than after dashboards go blank.
2. **Graph `otelcol_processor_filter_datapoints_filtered_ratio_total`** (`otelcol_processor_filter_datapoints_filtered` on `v0.161.0+`), or alert on `unknown_host:` / `unknown_service` series cardinality if you used `transform`, so teams fix missing `service.name` attributes at the SDK or receiver source.
3. **Track `otelcol_receiver_refused_metric_points_total`** on your gateway tier alongside metric freshness monitors in OneUptime to catch silent backpressure before upstream agent queues overflow.

## Quick Verification Checklist

- **Check your Collector version:** If your gateway runs `otelcol-contrib` `v0.86.0` through `v0.135.0` with `loadbalancing` on metrics and default `routing_key: service`, you are exposed to `#41550`.
- **Inspect `info` logs, not just `error` logs:** Search gateway pods for `"unable to get service name"` and `"interval": "0s"`, and compare top-level `otelcol_exporter_queue_size` against `otelcol_loadbalancer_backend_outcome_total`.
- **Place guards before `batch`:** Run `transform/default_service_name` (to keep and spread infrastructure metrics) or `filter/require_service_name` (with `error_mode: ignore` to drop and count them) ahead of `batch` so nameless resources never poison healthy service batches.
- **Never enable top-level `retry_on_failure` without explicit timers:** Either keep top-level `retry_on_failure.enabled: false` and rely on `protocol.otlp` per-endpoint retries, or set explicit `initial_interval`, `max_interval`, and non-zero `max_elapsed_time`.
- **Plan your upgrade target:** Move to `v0.166.0+` (`load_balancing`) for zero-drop resource-hash fallback, or `v0.136.0+` if you prefer strict drops with attribute-rich error logs.
