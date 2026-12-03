# Detect Duplicate Logs During OpenTelemetry Load-Balancing Exporter Retries

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Logging, Load Balancing, Collector, Observability

Description: Learn why OpenTelemetry load_balancing exporter retries duplicate logs on healthy backends, how to detect amplification via Collector metrics and UIDs, and how to fix it.

When one downstream OpenTelemetry Collector backend starts returning HTTP `503` or gRPC `Unavailable`, you expect the gateway `load_balancing` exporter to retry or drop only traffic mapped to that degraded backend. Instead, if top-level `retry_on_failure` is enabled on `load_balancing`, every healthy backend suddenly ingests 3x to 4x its normal log volume.

Standard Collector failure alerts often miss it. When the degraded backend recovers on attempt three, `otelcol_exporter_send_failed_log_records` stays at `0`, `otelcol_exporter_sent_log_records` matches the original batch size, and healthy backends quietly store three identical copies of every log record. If your collectors forward logs to a per-GB platform such as [OneUptime](https://oneuptime.com/docs/telemetry/open-telemetry), retry amplification inflates both ingestion spend and error-based exception counts.

This guide uses **OpenTelemetry Collector Contrib `v0.166.0`** (the latest release at the time of writing). Upstream issue [#47600](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/47600) reported this duplicate-log behavior on `v0.145.0` and was closed automatically as inactive in August 2026; related issues ([#45015](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/45015), [#44191](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/44191), [#49058](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49058)) remain open, and partial-retry PRs ([#45027](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/45027), [#47743](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/47743)) were closed without merging. As verified in the pinned `v0.166.0` source and local lab below, full-batch retry duplication still occurs today.

## Why One Failing Backend Duplicates Logs on Healthy Backends

The `load_balancing` exporter (renamed from deprecated `loadbalancing`; see the [v0.166.0 Load Balancing Exporter README](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/README.md)) wraps two independent resilience tiers:

- **Tier 1 (exporter level):** The outer `load_balancing` exporter is wrapped by `exporterhelper` in [`factory.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/factory.go#L41-L90). In `v0.166.0`, Tier 1 `sending_queue` is enabled by default, while Tier 1 `retry_on_failure` defaults to `enabled: false`.
- **Tier 2 (per-endpoint sub-exporter level):** Each resolved hostname gets an internal `otlp_grpc` sub-exporter (formerly `otlp`, configured under `protocol.otlp`). It inherits `otlpexporter` defaults (`sending_queue` enabled with `queue_size: 1000`, `retry_on_failure` enabled with `5s` initial interval, `30s` max interval, and `5m` max elapsed time).

Crucially, [`buildExporterSettings`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/factory.go#L63-L76) assigns `metricnoop.NewMeterProvider()` to every sub-exporter. Per-endpoint sub-exporters emit zero `otelcol_exporter_*` queue or send metrics.

```mermaid
flowchart TD
    In["Incoming OTLP log batch (36 records)"] --> T1Q["Tier 1 QueueSender (sending_queue)"]
    T1Q --> T1Obs["Tier 1 ObsReportSender (all-or-nothing metrics)"]
    T1Obs --> T1Ret["Tier 1 RetrySender (retry_on_failure)"]
    T1Ret --> T1To["Tier 1 TimeoutSender (default 5s)"]
    T1To --> Split["logExporterImp.ConsumeLogs (split by routing_key)"]

    Split -->|"9 records"| Sub1["Tier 2 OTLP Sub-Exporter (backend-1, noop metrics)"]
    Split -->|"12 records"| Sub2["Tier 2 OTLP Sub-Exporter (backend-2, noop metrics)"]
    Split -->|"15 records"| Sub3["Tier 2 OTLP Sub-Exporter (backend-3, noop metrics)"]

    Sub1 -->|"OK"| B1["Healthy Backend 1"]
    Sub2 -->|"OK"| B2["Healthy Backend 2"]
    Sub3 -->|"503 / Unavailable or queue full"| Err["multierr returned to Tier 1 RetrySender"]
    Err -.->|"Replays entire 36-record batch"| T1Ret
```

The bug lives in [`logExporterImp.ConsumeLogs`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/log_exporter.go#L142-L160):

```go
	var errs error
	for exp, lds := range logsByExporter {
		start := time.Now()
		err := exp.ConsumeLogs(ctx, lds)
		duration := time.Since(start)

		exp.consumeWG.Done()
		errs = multierr.Append(errs, err)
		e.telemetry.LoadbalancerBackendLatency.Record(ctx, duration.Milliseconds(), metric.WithAttributeSet(exp.endpointAttr))
		if err == nil {
			e.telemetry.LoadbalancerBackendOutcome.Add(ctx, 1, metric.WithAttributeSet(exp.successAttr))
		} else {
			e.telemetry.LoadbalancerBackendOutcome.Add(ctx, 1, metric.WithAttributeSet(exp.failureAttr))
			e.logger.Debug("failed to export logs", zap.Error(err))
		}
	}

	return errs
```

When `backend-1` and `backend-2` succeed while `backend-3` fails:

1. `backend-1` and `backend-2` commit their sub-batches and return `nil`.
2. `backend-3` returns an error, so `multierr.Append(errs, err)` returns a non-nil `errs`.
3. Core `exporterhelper` already supports partial retries: [`retry_sender.go`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/retry_sender.go#L102-L104) calls `req.OnError(err)`, and [`queuebatch/logs.go`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queuebatch/logs.go#L81-L87) retries only the failed subset when `err` wraps `consumererror.Logs`.
4. Because `ConsumeLogs` returns a plain `multierr` instead of `consumererror.NewLogs(errs, failedSubset)`, `OnError` returns the **entire original batch**.
5. Every Tier 1 retry re-splits and re-delivers the full batch, duplicating records on every healthy backend.

```mermaid
sequenceDiagram
    participant Q as Tier 1 RetrySender
    participant LB as load_balancing ConsumeLogs
    participant B1 as Healthy Backend 1
    participant B2 as Healthy Backend 2
    participant B3 as Failing Backend 3

    Q->>LB: Attempt 1 (36 logs: 9 + 12 + 15)
    LB->>B1: 9 logs
    B1-->>LB: OK (9 stored)
    LB->>B2: 12 logs
    B2-->>LB: OK (12 stored)
    LB->>B3: 15 logs
    B3-->>LB: HTTP 503 (gRPC Unavailable)
    LB-->>Q: multierr (not consumererror.Logs)

    Note over Q: Backoff 500ms, replay full 36-log batch

    Q->>LB: Attempt 2 (same 36 logs)
    LB->>B1: 9 logs (duplicate)
    B1-->>LB: OK (18 stored)
    LB->>B2: 12 logs (duplicate)
    B2-->>LB: OK (24 stored)
    LB->>B3: 15 logs
    B3-->>LB: HTTP 503 (gRPC Unavailable)
    LB-->>Q: multierr

    Note over Q: Backoff 750ms, replay full 36-log batch

    Q->>LB: Attempt 3 (same 36 logs)
    LB->>B1: 9 logs (duplicate)
    B1-->>LB: OK (27 stored, 18 dups)
    LB->>B2: 12 logs (duplicate)
    B2-->>LB: OK (36 stored, 24 dups)
    LB->>B3: 15 logs
    B3-->>LB: OK (15 stored, 0 dups)
    LB-->>Q: nil (ObsReportSender: 36 sent, 0 failed)
```

### Immediate vs Delayed Amplification

The duplication appears in two distinct patterns:

- **`protocol.otlp.sending_queue.enabled: false` (immediate):** Failures return synchronously to Tier 1 on the first batch, duplicating traffic on healthy backends right away.
- **`protocol.otlp.sending_queue.enabled: true` (delayed, default):** While the unhealthy backend's async queue has room, `exp.ConsumeLogs` enqueues and returns `nil`, even incrementing `otelcol_loadbalancer_backend_outcome{endpoint="backend-3",success="true"}`. Once that queue fills, `exp.ConsumeLogs` returns `sending queue is full`, triggering Tier 1 retries and flooding healthy backends.

With `routing_key: traceID`, [`splitLogsByTraceID`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/log_exporter.go#L234-L236) assigns a fresh `randomTraceID()` to traceless records on each call, scattering duplicate traceless logs across different healthy backends on every retry.

## Reproducing Duplicate Amplification Locally on v0.166.0

Run a gateway Collector (`otelcol-contrib v0.166.0`) fanning out to two healthy `otelcol-contrib v0.166.0` backends (writing JSONL via the `file` exporter) and one mock HTTP/2 backend returning `503 Service Unavailable` (gRPC `Unavailable`). Stamp `log.record.uid` with `transform` **before** `load_balancing` so every retry carries the same UUID:

```yaml
# gateway-config.yaml (otelcol-contrib v0.166.0)
receivers:
  otlp:
    protocols:
      http:
        endpoint: 0.0.0.0:4318

processors:
  transform/stamp_uid:
    error_mode: ignore
    log_statements:
      - context: log
        statements:
          - set(log.attributes["log.record.uid"], UUID()) where log.attributes["log.record.uid"] == nil

exporters:
  load_balancing:
    routing_key: service
    timeout: 5s
    retry_on_failure:
      enabled: true
      initial_interval: 500ms
      randomization_factor: 0
      multiplier: 1.5
      max_interval: 1s
      max_elapsed_time: 8s
    sending_queue:
      enabled: true
      num_consumers: 2
      queue_size: 100
      batch:
        flush_timeout: 100ms
        min_size: 1000
    protocol:
      otlp:
        timeout: 2s
        tls:
          insecure: true
        sending_queue:
          enabled: false
        retry_on_failure:
          enabled: false
    resolver:
      static:
        hostnames:
          - backend-1:4317
          - backend-2:4317
          - backend-3:4317

service:
  telemetry:
    metrics:
      level: detailed
      readers:
        - pull:
            exporter:
              prometheus:
                host: 0.0.0.0
                port: 8888
  pipelines:
    logs:
      receivers: [otlp]
      processors: [transform/stamp_uid]
      exporters: [load_balancing]
```

Send one OTLP/HTTP batch of 36 unique logs across 12 services (`svc-01`..`svc-12`, 3 records each). Consistent hashing maps 9 records to `backend-1`, 12 to `backend-2`, and 15 to `backend-3`.

### Captured Lab Results

**Scenario 1 (sustained 503, `max_elapsed_time: 2s`, 3 attempts):** Healthy backends ingest 3 copies of every record (63 deliveries total), yet the gateway reports 0 sent and 36 failed:

```text
=== backend-1 ===
total=27 unique=9 duplicates=18 copies_per_uid=3..3
=== backend-2 ===
total=36 unique=12 duplicates=24 copies_per_uid=3..3

=== gateway metrics ===
otelcol_receiver_accepted_log_records{receiver="otlp",transport="http"} 36
otelcol_exporter_sent_log_records{exporter="load_balancing"} 0
otelcol_exporter_send_failed_log_records{error_permanent="false",error_type="Unavailable",exporter="load_balancing"} 36
otelcol_loadbalancer_backend_outcome{endpoint="backend-1:4317",success="true"} 3
otelcol_loadbalancer_backend_outcome{endpoint="backend-2:4317",success="true"} 3
otelcol_loadbalancer_backend_outcome{endpoint="backend-3:4317",success="false"} 3
```

**Scenario 2 (transient 503 recovering on attempt 3):** `otelcol_exporter_send_failed_log_records` never increments because [`obs_report_sender.go`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/obs_report_sender.go#L111-L142) wraps `RetrySender` and records all-or-nothing totals after retries finish:

```text
=== backend-1 ===
total=27 unique=9 duplicates=18 copies_per_uid=3..3
=== backend-2 ===
total=36 unique=12 duplicates=24 copies_per_uid=3..3

=== gateway metrics ===
otelcol_receiver_accepted_log_records{receiver="otlp",transport="http"} 36
otelcol_exporter_sent_log_records{exporter="load_balancing"} 36
otelcol_loadbalancer_backend_outcome{endpoint="backend-1:4317",success="true"} 3
otelcol_loadbalancer_backend_outcome{endpoint="backend-2:4317",success="true"} 3
otelcol_loadbalancer_backend_outcome{endpoint="backend-3:4317",success="false"} 2
otelcol_loadbalancer_backend_outcome{endpoint="backend-3:4317",success="true"} 1
```

**Scenario 3 (Tier 2 `queue_size: 2`, Tier 1 `queue_size: 2`, `max_elapsed_time: 3s`, 7 batches at 150ms spacing):** Batches 1 through 4 are coalesced by Tier 1 `sending_queue.batch` into 2 batched exports that silently fill `backend-3`'s 2-slot queue (`1.0x` on healthy backends, `144` reported sent, `backend-3` `success="true": 2`, zero errors). Batches 5 and 6 then fail with `sending queue is full` (`error_type="_OTHER"`), triggering 4 Tier 1 attempts each (`4.0x` copies on healthy backends, adding 8 outcomes for a total of 10 on each healthy sibling), while batch 7 overflows Tier 1's queue (`otelcol_exporter_enqueue_failed_log_records = 36`):

```text
=== backend-1 per-batch deliveries ===
  batch 1..4: total=9  unique=9 copies=1.0x (each batch)
  batch 5..6: total=36 unique=9 copies=4.0x (each batch)

=== gateway metrics ===
otelcol_receiver_accepted_log_records{receiver="otlp",transport="http"} 216
otelcol_exporter_sent_log_records{exporter="load_balancing"} 144
otelcol_exporter_send_failed_log_records{error_permanent="false",error_type="_OTHER",exporter="load_balancing"} 72
otelcol_exporter_enqueue_failed_log_records{exporter="load_balancing"} 36
otelcol_loadbalancer_backend_outcome{endpoint="backend-1:4317",success="true"} 10
otelcol_loadbalancer_backend_outcome{endpoint="backend-2:4317",success="true"} 10
otelcol_loadbalancer_backend_outcome{endpoint="backend-3:4317",success="true"} 2
otelcol_loadbalancer_backend_outcome{endpoint="backend-3:4317",success="false"} 8
```

| Scenario | Gateway Received | Sent / Send Failed / Enqueue Failed | Backend-1 (Total / Unique) | Backend-2 (Total / Unique) | Healthy Amplification |
| --- | --- | --- | --- | --- | --- |
| 1. Tier 1 retries, Tier 2 queue off, sustained 503 | 36 | 0 / 36 (`Unavailable`) / 0 | 27 / 9 (18 dups) | 36 / 12 (24 dups) | 3.0x |
| 2. Tier 1 retries, Tier 2 queue off, recovers on attempt 3 | 36 | 36 / 0 / 0 | 27 / 9 (18 dups) | 36 / 12 (24 dups) | 3.0x (silent) |
| 3. Tier 1 retries, Tier 2 `queue_size: 2`, 7 batches | 216 (batch 7 refused) | 144 / 72 (`_OTHER`) / 36 | 108 / 54 (54 dups) | 144 / 72 (72 dups) | 1.0x then 4.0x |
| 4. Tier 1 retries OFF, Tier 2 queue + retries ON, recovers on attempt 3 | 36 | 36 / 0 / 0 | 9 / 9 (0 dups) | 12 / 12 (0 dups) | 1.0x (0 dups, 0 loss) |

## How to Detect Duplicate Logs on Healthy Backends

Because top-level `otelcol_exporter_*` counters mask partial failures and sub-exporter metrics are no-oped, combine four detection signals.

### 1. Monitor `otelcol_loadbalancer_backend_outcome` Replay Spikes

Every Tier 1 replay increments `success="true"` on healthy siblings alongside `success="false"` on the degraded endpoint. Compare each healthy endpoint against its own prior baseline (`offset 15m`) while any endpoint on the same gateway instance is failing:

```promql
(
  (
    sum by (instance, endpoint) (rate(otelcol_loadbalancer_backend_outcome{success="true"}[5m]))
    > 1.2 * sum by (instance, endpoint) (rate(otelcol_loadbalancer_backend_outcome{success="true"}[5m] offset 15m))
  )
  and
  (
    sum by (instance, endpoint) (rate(otelcol_loadbalancer_backend_outcome{success="true"}[5m] offset 15m)) > 0
  )
)
and on (instance)
(
  sum by (instance) (rate(otelcol_loadbalancer_backend_outcome{success="false"}[5m])) > 0
)
```

Comparing each endpoint to its own baseline avoids two pitfalls of cross-endpoint `max(...) > 1.2 * min(...)` comparisons: small service pools have natural consistent-hash skew across backends even under healthy traffic, and a failing backend's own `success="true"` rate drops toward zero even when Tier 1 retries are disabled (causing false positives, or false negatives if the failing endpoint has no `success="true"` series at all).

Three caveats still apply: a real traffic surge coinciding with a backend failure can lift healthy endpoints above their 15-minute baseline (Signal 2 rules that out), `otelcol_loadbalancer_backend_outcome` declares `success` in [`metadata.yaml`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/metadata.yaml#L43-L51) and attaches `endpoint` in [`wrapped_exporter.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/wrapped_exporter.go#L31-L37) with no `exporter` label, and async Tier 2 queues report `success="true"` until full. When `error_type="_OTHER"` and `otelcol_exporter_enqueue_failed_log_records` climb together, see [Separate Collector Enqueue Failures from Retry Exhaustion](https://oneuptime.com/blog/post/2026-12-01-separate-collector-enqueue-failures-retry-exhaustion/view) to separate queue rejection from retry exhaustion.

### 2. Reconcile Backend Ingest Against Gateway Ingest

Comparing accepted log rates across tiers catches both exhausted retries (Scenario 1: `63 / 36 = 1.75`) and silent recovered retries (Scenario 2: `78 / 36 = 2.17`):

```promql
sum(rate(otelcol_receiver_accepted_log_records{job="otel-backend-collectors"}[5m]))
/
clamp_min(sum(rate(otelcol_receiver_accepted_log_records{job="otel-gateway-collectors"}[5m])), 1)
```

Sustained ratios above `1.05` confirm retry amplification even when `otelcol_exporter_send_failed_log_records` is zero.

### 3. Count Duplicate `log.record.uid` Values on Healthy Backends

With `transform/stamp_uid` running before `load_balancing`, verify exact duplicates on a backend file capture or in your log store (the SQL example below uses ClickHouse syntax; adjust table and column names to match your schema):

```bash
jq -r '
  .resourceLogs[].scopeLogs[].logRecords[]
  | (.attributes[] | select(.key == "log.record.uid") | .value.stringValue)
' backend-1.jsonl | sort | uniq -c | awk '$1 > 1' | head -n 5
```

```sql
SELECT
  count() AS total_records,
  uniqExact(LogAttributes['log.record.uid']) AS unique_records,
  round(count() / nullIf(uniqExact(LogAttributes['log.record.uid']), 0), 2) AS amplification_factor
FROM otel_logs
WHERE Timestamp >= now() - INTERVAL 15 MINUTE
  AND mapContains(LogAttributes, 'log.record.uid');
```

### 4. Alert on Gateway Log Signatures

Tier 2 errors include `"endpoint"`, while Tier 1 retries omit `"endpoint"` and report the full batch in `"dropped_items"`:

```text
error internal/base_exporter.go:143  Exporting failed. Rejecting data. {"otelcol.component.id": "load_balancing", "endpoint": "backend-3:4317", "error": "sending queue is full", "rejected_items": 15}
info  internal/retry_sender.go:138   Exporting failed. Will retry the request after interval. {"otelcol.component.id": "load_balancing", "error": "sending queue is full", "interval": "500ms"}
error internal/queue_sender.go:57    Exporting failed. Dropping data. {"otelcol.component.id": "load_balancing", "error": "no more retries left: sending queue is full", "dropped_items": 36}
```

| Detection Signal | Catches Exhausted Retries | Catches Silent Recovered Retries | Catches Delayed Queue-Full Burst | Main Limitation |
| --- | --- | --- | --- | --- |
| `otelcol_exporter_send_failed_log_records` | Yes (over-counts full batch) | No (stays 0) | Only after Tier 2 queue fills | Reports 100% failure when 2/3 of backends succeeded |
| `otelcol_loadbalancer_backend_outcome` | Yes | Yes | Only after Tier 2 queue fills | No `exporter` label; counts batches, not records |
| Backend vs Gateway `accepted_log_records` ratio | Yes | Yes | Immediately on replay | Requires scraping both Collector tiers |
| `log.record.uid` duplicate count | Yes (exact) | Yes (exact) | Yes (exact) | Adds one UUID attribute per log record |

## Concrete Mitigations and Trade-offs

Until upstream `loadbalancingexporter` returns `consumererror.NewLogs` for failed sub-batches, prevent or contain duplication at the right layer.

### Mitigation 1: Keep Retries Strictly at Tier 2 (`protocol.otlp`)

Set Tier 1 `retry_on_failure.enabled: false` and isolate queues and retries per endpoint under `protocol.otlp`:

```yaml
exporters:
  load_balancing:
    routing_key: service
    retry_on_failure:
      enabled: false
    sending_queue:
      enabled: true
      num_consumers: 4
      queue_size: 1000
    protocol:
      otlp:
        timeout: 5s
        sending_queue:
          enabled: true
          queue_size: 1000
          num_consumers: 4
        retry_on_failure:
          enabled: true
          initial_interval: 1s
          max_interval: 30s
          max_elapsed_time: 120s
    resolver:
      k8s:
        service: otel-backend.observability
```

In Scenario 4 (`v0.166.0`, `backend-3` failing twice before recovering), `backend-1` (`9/9`) and `backend-2` (`12/12`) saw **0 duplicates**, while `backend-3`'s sub-exporter retried only its 15 records and delivered them on attempt 3.

Trade-offs to account for:

- **Dynamic pod termination (`k8s` / `dns`):** Records buffered in a terminated pod's Tier 2 queue will not re-hash onto surviving pods. The `v0.166.0` `k8s` resolver excludes `EndpointSlice` entries with `conditions.ready: false` (unless `publishNotReadyAddresses: true`), so pair this with graceful pod termination.
- **Persistent queues:** `protocol.otlp.sending_queue.storage` is unsupported because sub-exporters share one template config. Keep `file_storage` on Tier 1 only for backpressure (with Tier 1 `retry_on_failure.enabled: false`), or buffer with Kafka between tiers.

### Mitigation 2: Backend `log_dedup` and Storage-Layer Idempotency

If you must keep Tier 1 retries enabled to re-route around disappearing pods, stamp `log.record.uid` before `load_balancing` and enable `log_dedup` (`logdedupprocessor`, `[alpha]` in `v0.166.0`) on each backend:

```yaml
processors:
  log_dedup:
    interval: 15s
    log_count_attribute: retry_delivery_count
    timestamp_mode: preserved
```

Because each original event has a distinct `log.record.uid`, `log_dedup` collapses only retry duplicates and flags them with `retry_delivery_count > 1`. Note a real boundary limitation we observed in our `v0.166.0` test (`interval: 4s`):

```text
line 0: svc=svc-05 uid=a9f8c267-7627-420b-bcd8-0676a5a34d67 retry_delivery_count=1 first=13:48:21Z last=13:48:21Z
line 1: svc=svc-05 uid=a9f8c267-7627-420b-bcd8-0676a5a34d67 retry_delivery_count=2 first=13:48:22Z last=13:48:23Z
```

Because `log_dedup` uses a **tumbling** window, retries straddling a window boundary still emit two records (`count=1` and `count=2`), and `routing_key: traceID` can spread traceless retries across different backends. Use `log_dedup` as a cushion and detector, and deduplicate by `log.record.uid` in your final store when strict once-only ingestion is required.

### Forwarding Clean Logs to OneUptime

When your backend pool runs stateful processing before exporting to [OneUptime](https://oneuptime.com/docs/telemetry/open-telemetry), isolating retries at Tier 2 prevents one failing shard from multiplying the OTLP volume billed and indexed in OneUptime:

```mermaid
flowchart LR
    Apps["Applications (OTLP)"] --> GW["Gateway Collector (transform/stamp_uid + load_balancing)"]
    GW -->|"Tier 2 queue + retry (Tier 1 retry off)"| B1["Backend Collector 1 (stateful processing)"]
    GW -->|"Tier 2 queue + retry"| B2["Backend Collector 2 (stateful processing)"]
    GW -->|"Tier 2 queue + retry"| B3["Backend Collector 3 (isolated on 503)"]
    B1 -->|"OTLP/HTTP + x-oneuptime-token"| OU["OneUptime Ingest (https://oneuptime.com/otlp)"]
    B2 -->|"OTLP/HTTP + x-oneuptime-token"| OU
    B3 -.->|"Resumes on recovery without duplicating B1/B2"| OU
```

Configure the `otlp_http` exporter (the canonical `v0.166.0` name; `otlphttp` remains a deprecated alias shown in older docs) on each backend Collector:

```yaml
exporters:
  otlp_http/oneuptime:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: ${env:ONEUPTIME_INGESTION_KEY}
```

| Mitigation | Stops Healthy-Backend Duplicates | Re-routes Around Dead Pods | Persistent Queue | Primary Trade-off |
| --- | --- | --- | --- | --- |
| Tier 1 `retry_on_failure: false` + Tier 2 queue & retry | Yes (verified 1.0x) | No | Tier 1 only | Best default for static/stable pools and transient 503s |
| Tier 1 retries ON + backend `log_dedup` + `log.record.uid` | Partial (tumbling window leaks) | Yes | Yes (Tier 1) | Adds `interval` latency; `log_dedup` is `[alpha]` |
| Tier 1 retries ON + downstream store dedup by `log.record.uid` | Yes (at storage/query layer) | Yes | Yes (Tier 1) | Extra ingest traffic during outages |
| Stateless L4/L7 gRPC LB (when affinity is unnecessary) | Yes | Yes | N/A | Loses consistent-hash routing affinity |

## Verification Checklist

1. Inject HTTP `503` / gRPC `Unavailable` on one backend for two retry intervals and verify `sum(backend accepted) / gateway accepted` stays at `1.0`.
2. Audit `log.record.uid` on healthy backends during both transient recovery and sustained outages to confirm `copies_per_uid == 1`.
3. Confirm gateway retry logs carry an `"endpoint"` attribute (Tier 2 sub-exporter retry) instead of unattributed Tier 1 `load_balancing` retries.
4. Alert on Tier 1 `otelcol_exporter_enqueue_failed_log_records` and per-backend `otelcol_receiver_accepted_log_records` drops so a silently failing Tier 2 backend never fills its queue unnoticed.
