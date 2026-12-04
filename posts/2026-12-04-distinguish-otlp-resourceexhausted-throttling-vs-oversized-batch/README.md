# Distinguish OTLP ResourceExhausted Throttling from Oversized Batch Rejections

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OTLP, gRPC, OpenTelemetry Collector, Observability

Description: Tell OTLP/gRPC ResourceExhausted rate-limit throttling apart from permanently rejected oversized batches using RetryInfo, Collector logs, metrics, and byte-bounded batching.

Your OpenTelemetry Collector starts logging `rpc error: code = ResourceExhausted`, `otelcol_exporter_send_failed_spans` climbs, and spans vanish from your tracing backend.

On OTLP/gRPC, status code `8` (`RESOURCE_EXHAUSTED`) is overloaded for two completely different failures:

1. **Transient throttling / backpressure**: the downstream backend or gateway is temporarily rate-limiting your tenant or ingestion pipeline.
2. **A permanently rejected oversized batch**: the serialized gRPC request exceeded a receive or send message-size limit (default 4 MiB in `grpc-go`), either on the wire or after decompression.

If you treat an oversized batch like throttling and raise `retry_on_failure` limits, nothing recovers because the exporter drops the batch permanently on attempt 1. If you treat a misconfigured rate limiter like an oversized batch and shrink batch sizes, you send more RPCs per second and trigger even more throttling.

This guide shows how the OTLP/gRPC specification and OpenTelemetry Collector `v0.166.0` actually handle `RESOURCE_EXHAUSTED`, how to distinguish all four real-world failure modes using logs, metrics, and `grpc-status-details-bin`, and how to fix oversized batches cleanly with byte-bounded sending queues.

## Why OTLP/gRPC Overloads `RESOURCE_EXHAUSTED` (and Why `RetryInfo` Decides Everything)

OTLP/HTTP separates throttling from oversized payloads at the status-code layer:

- `429 Too Many Requests` (optionally paired with `Retry-After`) means throttle and retry.
- `413 Content Too Large` means the payload exceeds a size cap and MUST NOT be retried (see [Fix OTLP/HTTP 413 Errors: Align SDK Batches, Proxy Limits, and Backend Limits](https://oneuptime.com/blog/post/2026-11-19-otlp-http-hits-413-payload-too-large-align-sdk-batches-reverse-proxies-and-backend-limits/view)).

OTLP/gRPC does not have a separate "payload too large" status code. Both `grpc-go`'s built-in message-size check and many gRPC rate limiters return gRPC code `8` (`RESOURCE_EXHAUSTED`).

To break that ambiguity, the [OTLP/gRPC specification](https://opentelemetry.io/docs/specs/otlp/) defines a strict conditional retry rule:

- A client SHOULD treat `RESOURCE_EXHAUSTED` as **retryable if and only if** the server attaches a `google.rpc.RetryInfo` detail (carrying `retry_delay`) in the gRPC status details (`grpc-status-details-bin` trailer).
- If `RESOURCE_EXHAUSTED` arrives **without** `google.rpc.RetryInfo`, the client SHOULD treat it as **non-retryable** and drop the batch.
- Per the request size limit rules added in [`opentelemetry-proto#782`](https://github.com/open-telemetry/opentelemetry-proto/pull/782), a gRPC server MUST enforce a message size limit (including after decompression) and report `RESOURCE_EXHAUSTED` as a non-retryable error (no `RetryInfo`) when exceeded.

Why does the exporter drop the batch instead of automatically splitting it on `RESOURCE_EXHAUSTED`? That exact question was debated in [`opentelemetry-specification#5022`](https://github.com/open-telemetry/opentelemetry-specification/issues/5022). In September 2026, the spec maintainers closed `#5022` in favor of proactive byte-sized batching ([`opentelemetry-specification#5068`](https://github.com/open-telemetry/opentelemetry-specification/issues/5068)), which the OpenTelemetry Collector already implements in `exporterhelper`'s `sending_queue.batch`.

| Failure Signal | OTLP/gRPC (`otlp_grpc`) | OTLP/HTTP (`otlp_http`) | Delay Hint | Collector Exporter Retry Behavior |
|---|---|---|---|---|
| Transient throttling (spec-compliant) | `RESOURCE_EXHAUSTED` (8) with `google.rpc.RetryInfo` (or `UNAVAILABLE` (14)) | `429 Too Many Requests` (or `503 Service Unavailable`) | `RetryInfo.retry_delay` / `Retry-After` | Retryable (`NewThrottleRetry`), clamped by `max_interval` |
| Oversized request (wire or post-decompression) | `RESOURCE_EXHAUSTED` (8) without `RetryInfo` | `413 Content Too Large` | None | Permanent drop (`consumererror.NewPermanent`), 0 retries |
| Misconfigured rate limiter omitting delay metadata | `RESOURCE_EXHAUSTED` (8) without `RetryInfo` | `429 Too Many Requests` without `Retry-After` | None | gRPC: **Permanent drop (0 retries)**. HTTP: Retries with exponential backoff |
| Partial record rejection inside valid batch | `OK` (0) with `PartialSuccess` | `200 OK` with `PartialSuccess` | None | Logged warning, not retried (see [OTLP Partial-Success Responses](https://oneuptime.com/blog/post/2026-11-19-otlp-partial-success-responses-surface-rejected-spans-metrics-and-logs-before-they-vanish/view)) |

Notice the third row: on OTLP/HTTP (`exporter/otlphttpexporter/otlp.go` in Collector `v0.166.0`), `429 Too Many Requests` is unconditionally retryable even when `Retry-After` is absent. On OTLP/gRPC, a rate limiter that returns `RESOURCE_EXHAUSTED` without `RetryInfo` causes immediate, silent data loss.

## Inside `otlpexporter` (`v0.166.0`): Exact Branching on `codes.ResourceExhausted`

In OpenTelemetry Collector `v0.166.0` (where the canonical gRPC exporter component name is `otlp_grpc`, with `otlp` retained as a deprecated alias), `exporter/otlpexporter/otlp.go` lines 199-248 enforce the spec rule directly:

```go
// open-telemetry/opentelemetry-collector v0.166.0
// exporter/otlpexporter/otlp.go
func processError(err error) error {
	if err == nil {
		return nil
	}

	st := status.Convert(err)
	if st.Code() == codes.OK {
		return nil
	}

	retryInfo := statusutil.GetRetryInfo(st)

	if !shouldRetry(st.Code(), retryInfo) {
		return consumererror.NewPermanent(err)
	}

	throttleDuration := retryInfo.GetRetryDelay().AsDuration()
	if throttleDuration != 0 {
		return exporterhelper.NewThrottleRetry(err, throttleDuration)
	}

	return err
}

func shouldRetry(code codes.Code, retryInfo *errdetails.RetryInfo) bool {
	switch code {
	case codes.Canceled,
		codes.DeadlineExceeded,
		codes.Aborted,
		codes.OutOfRange,
		codes.Unavailable,
		codes.DataLoss:
		return true
	case codes.ResourceExhausted:
		return retryInfo != nil
	}
	return false
}
```

Three downstream details in `exporter/exporterhelper/internal/retry_sender.go` and `obs_report_sender.go` (`v0.166.0`) matter when you debug this in production:

1. **Permanent errors bypass retry completely**: `retrySender.Send()` checks `consumererror.IsPermanent(err)` immediately on attempt 1 and returns `not retryable error: %w`. `queue_sender.go` logs `Exporting failed. Dropping data.` and discards the batch.
2. **Throttle delays are bounded by `max_interval`**: when `NewThrottleRetry` is returned, `retry_sender.go` computes `backoffDelay = max(backoffDelay, min(throttleErr.delay, rs.cfg.MaxInterval))`. If a server asks for `retry_delay = 120s` while `retry_on_failure.max_interval` is `30s` (the default), the Collector caps the sleep at `30s`. And as exponential backoff grows across consecutive failures, `backoffDelay` eventually overtakes a smaller `retry_delay`.
3. **Failure metrics expose `error_permanent` (at `detailed` telemetry level)**: `obs_report_sender.go` attaches both `error.type` (exported to Prometheus as `error_type="ResourceExhausted"`) and `error.permanent` (`error_permanent="true"` or `"false"`) to `otelcol_exporter_send_failed_*`. However, Collector `v0.166.0` defaults to `service.telemetry.metrics.level: normal`, where `service/internal/metricviews/views.go` strips `error.type` and `error.permanent` from `otelcol_exporter_send_failed_*` and drops `otelcol_exporter_queue_batch_send_size_bytes`. You must set `service.telemetry.metrics.level: detailed` to expose these diagnostic labels and histograms.

```mermaid
flowchart TD
    A["gRPC Export() returns error"] --> B["status.Convert(err)"]
    B --> C{"st.Code() == ResourceExhausted?"}
    C -- "No" --> D["Evaluate standard gRPC retry table"]
    C -- "Yes (code 8)" --> E["statusutil.GetRetryInfo(st)"]
    E --> F{"RetryInfo present in grpc-status-details-bin?"}
    F -- "No (nil)" --> G["consumererror.NewPermanent(err)"]
    G --> H["retrySender drops on attempt 1"]
    H --> I["Log: Exporting failed. Dropping data. (not retryable error)"]
    I --> J["Metric (detailed): error_type=ResourceExhausted, error_permanent=true"]
    F -- "Yes (non-nil)" --> K{"retry_delay != 0?"}
    K -- "Yes" --> L["exporterhelper.NewThrottleRetry(err, retry_delay)"]
    K -- "No (0s)" --> M["Return retryable err (standard backoff)"]
    L --> N["Sleep max(expBackoff, min(retry_delay, max_interval))"]
    M --> N2["Sleep expBackoff"]
    N --> O["Log: Exporting failed. Will retry the request after interval."]
    N2 --> O
    O --> P{"Retry succeeds before max_elapsed_time?"}
    P -- "Yes" --> Q["Metric: otelcol_exporter_sent_spans increments"]
    P -- "No" --> R["Log: Exporting failed. Dropping data. (no more retries left)"]
    R --> S["Metric (detailed): error_type=ResourceExhausted, error_permanent=false"]
```

## The Four Faces of `ResourceExhausted` (Reproduced Live on Collector `0.166.0`)

To verify exact log strings, metric labels, and wire behavior without guessing, we reproduced every scenario live in Docker using `otel/opentelemetry-collector-contrib:0.166.0` across two setups:

- An exporter Collector sending a 200-span (~5.26 MiB protobuf) trace batch via `otlp_grpc` to a second Collector with default gRPC receiver settings (`max_recv_msg_size_mib` unset -> `grpc-go` default 4 MiB = `4194304` bytes).
- An exporter Collector sending a 25-span batch to a Go OTLP/gRPC test server toggling `google.rpc.RetryInfo` on `codes.ResourceExhausted`.

```mermaid
sequenceDiagram
    participant Exp as Exporter Collector (otlp_grpc)
    participant Back as Throttling Backend (RetryInfo=2s)
    participant Recv as Receiver Collector (4 MiB limit)

    Note over Exp,Back: Scenario A: Compliant Rate Limiting
    Exp->>Back: Export(25 spans, 8.8 KiB)
    Back-->>Exp: RESOURCE_EXHAUSTED + RetryInfo(retry_delay=2s)
    Note over Exp: retry_sender logs Will retry (Throttle 2s)
    Exp->>Back: Retry after 2s: Export(25 spans)
    Back-->>Exp: RESOURCE_EXHAUSTED + RetryInfo(retry_delay=2s)
    Exp->>Back: Retry after 2s: Export(25 spans)
    Back-->>Exp: OK (ExportTraceServiceResponse)

    Note over Exp,Recv: Scenario B: Oversized Batch (gzip or uncompressed)
    Exp->>Recv: Export(200 spans, 5.26 MiB protobuf)
    Note over Recv: grpc-go rejects before otlpreceiver handler runs
    Recv-->>Exp: RESOURCE_EXHAUSTED (no RetryInfo)
    Note over Exp: consumererror.NewPermanent -> 0 retries, immediate drop
```

In production, `RESOURCE_EXHAUSTED` falls into four distinct patterns:

| Mode | Root Cause | `RetryInfo` Present? | Collector `Will retry` Logs | Final Metric Labels on Drop |
|---|---|---|---|---|
| 1. Oversized batch (wire or post-decompression) | Batch > receiver `max_recv_msg_size_mib` (4 MiB default) or client send limit | No | 0 | `error_type="ResourceExhausted"`, `error_permanent="true"` |
| 2. Compliant throttling | Downstream quota/rate limiter with proper OTLP backpressure | Yes | Yes (`Throttle (...)`) | None if recovered; `error_permanent="false"` if `max_elapsed_time` expires |
| 3. Misconfigured rate limiter | Backend or proxy returns code `8` without `RetryInfo` | No | 0 | `error_type="ResourceExhausted"`, `error_permanent="true"` |
| 4. Misconfigured size-limit responder | Backend rejects oversized batch with code `8` **and** attaches `RetryInfo` | Yes | Yes (futile loop) | `error_type="ResourceExhausted"`, `error_permanent="false"` |

### Mode 1A and 1B: Oversized Batch (and the `gzip`/`zstd` Compression Trap)

When the exporter sends a 5.26 MiB uncompressed trace batch (`compression: none`) to a default 4 MiB Collector receiver, Collector `0.166.0` drops all 200 spans on attempt 1:

```text
2026-12-04T13:22:50.577Z	error	internal/queue_sender.go:57	Exporting failed. Dropping data.	{"resource": {"service.name": "otelcol-contrib", "service.version": "0.166.0"}, "otelcol.component.id": "otlp_grpc", "otelcol.component.kind": "exporter", "otelcol.signal": "traces", "error": "not retryable error: Permanent error: rpc error: code = ResourceExhausted desc = grpc: received message larger than max (5263148 vs. 4194304)", "dropped_items": 200}
```

Many engineers assume enabling `compression: gzip` (the `otlp_grpc` default) or `compression: zstd` fixes this because the compressed wire payload shrinks well below 4 MiB. It does **not**.

We sent the exact same highly compressible 5.26 MiB batch with `compression: gzip`. On the wire it compressed to a few kilobytes, yet the receiver **still rejected it permanently on attempt 1** with a subtly different `desc`:

```text
2026-12-04T13:22:56.401Z	error	internal/queue_sender.go:57	Exporting failed. Dropping data.	{"resource": {"service.name": "otelcol-contrib", "service.version": "0.166.0"}, "otelcol.component.id": "otlp_grpc", "otelcol.component.kind": "exporter", "otelcol.signal": "traces", "error": "not retryable error: Permanent error: rpc error: code = ResourceExhausted desc = grpc: received message after decompression larger than max 4194304", "dropped_items": 200}
```

Why did the actual payload byte count disappear from the error message? In `grpc-go/rpc_util.go`, `decompress()` wraps the decompressor in `io.LimitReader(dcReader, int64(maxReceiveMessageSize)+1)` to block zip-bomb OOMs, stops reading at byte `4194305`, and returns `grpc: received message after decompression larger than max 4194304`.

Two more details we confirmed live during Mode 1:

- **Exporter metrics**: `otelcol_exporter_send_failed_spans{error_permanent="true",error_type="ResourceExhausted",exporter="otlp_grpc",server_address="otel-receiver",server_port="4317"} 200`.
- **Receiver metrics stayed empty**: `otelcol_receiver_refused_spans` and `otelcol_receiver_failed_spans` recorded **nothing** because `grpc-go` aborted the RPC at the transport layer before `otlpreceiver`'s `Export()` handler ever ran. Looking only at downstream receiver refusal dashboards hides oversized gRPC drops completely.
- **Client-side send limit variant**: Collector's `configgrpc.ClientConfig` leaves `grpc-go`'s default client send limit (`math.MaxInt32`, ~2 GiB) alone, so Collector-to-Collector hops usually hit the receiver limit. If an application SDK sets a lower `MaxCallSendMsgSize`, `grpc-go/stream.go` emits `code = ResourceExhausted desc = trying to send message larger than max (<bytes> vs. <limit>)` locally without sending a packet.

### Mode 2: Compliant Throttling (`RESOURCE_EXHAUSTED` with `RetryInfo`)

When our test backend returned `codes.ResourceExhausted` with `google.rpc.RetryInfo{RetryDelay: 2s}` on attempts 1 and 2 and `codes.OK` on attempt 3, Collector `0.166.0` respected the throttle delay and delivered every span:

```text
2026-12-04T13:24:53.014Z	info	internal/retry_sender.go:138	Exporting failed. Will retry the request after interval.	{"otelcol.component.id": "otlp_grpc", "otelcol.component.kind": "exporter", "otelcol.signal": "traces", "error": "Throttle (2s), error: rpc error: code = ResourceExhausted desc = tenant ingest rate limit exceeded", "interval": "2s"}
2026-12-04T13:24:55.015Z	info	internal/retry_sender.go:138	Exporting failed. Will retry the request after interval.	{"otelcol.component.id": "otlp_grpc", "otelcol.component.kind": "exporter", "otelcol.signal": "traces", "error": "Throttle (2s), error: rpc error: code = ResourceExhausted desc = tenant ingest rate limit exceeded", "interval": "2s"}
```

After attempt 3 succeeded at `13:24:57`, Prometheus reported:

```text
otelcol_exporter_sent_spans{exporter="otlp_grpc",server_address="mock-server",server_port="4317"} 25
```

Zero dropped spans, zero `send_failed` increments.

### Mode 3: Misconfigured Rate Limiter (`RESOURCE_EXHAUSTED` without `RetryInfo`)

When the exact same backend returned `status.Error(codes.ResourceExhausted, "tenant ingest rate limit exceeded")` without attaching `RetryInfo`, Collector `0.166.0` dropped all 25 spans immediately on attempt 1:

```text
2026-12-04T13:25:03.838Z	error	internal/queue_sender.go:57	Exporting failed. Dropping data.	{"otelcol.component.id": "otlp_grpc", "otelcol.component.kind": "exporter", "otelcol.signal": "traces", "error": "not retryable error: Permanent error: rpc error: code = ResourceExhausted desc = tenant ingest rate limit exceeded", "dropped_items": 25}
```

```text
otelcol_exporter_send_failed_spans{error_permanent="true",error_type="ResourceExhausted",exporter="otlp_grpc",server_address="mock-server",server_port="4317"} 25
otelcol_exporter_sent_spans{exporter="otlp_grpc",server_address="mock-server",server_port="4317"} 0
```

Notice the trap: the Prometheus metric series (`error_permanent="true", error_type="ResourceExhausted"`) is **identical** to Mode 1's oversized-batch drop. Without reading `desc` and checking batch byte sizes, you cannot tell Mode 1 and Mode 3 apart from the metric alone.

### Mode 4: Futile Retry Loop (Oversized Batch with `RetryInfo` Attached)

The opposite backend bug also happens: a gateway enforces a per-request byte quota, returns `RESOURCE_EXHAUSTED`, and blindly attaches `RetryInfo(2s)` from shared rate-limit middleware. Because `otlpexporter` never mutates or splits the batch during retries, the Collector re-sends the exact same doomed payload until `max_elapsed_time` expires (default `300s`, set to `7s` in our repro):

```text
2026-12-04T13:25:09.099Z	info	internal/retry_sender.go:138	Exporting failed. Will retry the request after interval.	{"error": "Throttle (2s), error: rpc error: code = ResourceExhausted desc = batch exceeds backend 1 MiB quota", "interval": "2s"}
2026-12-04T13:25:11.101Z	info	internal/retry_sender.go:138	Exporting failed. Will retry the request after interval.	{"error": "Throttle (2s), error: rpc error: code = ResourceExhausted desc = batch exceeds backend 1 MiB quota", "interval": "2s"}
2026-12-04T13:25:13.103Z	info	internal/retry_sender.go:138	Exporting failed. Will retry the request after interval.	{"error": "Throttle (2s), error: rpc error: code = ResourceExhausted desc = batch exceeds backend 1 MiB quota", "interval": "2.230968022s"}
2026-12-04T13:25:15.336Z	error	internal/queue_sender.go:57	Exporting failed. Dropping data.	{"error": "no more retries left: Throttle (2s), error: rpc error: code = ResourceExhausted desc = batch exceeds backend 1 MiB quota", "dropped_items": 25}
```

```text
otelcol_exporter_send_failed_spans{error_permanent="false",error_type="ResourceExhausted",exporter="otlp_grpc",server_address="mock-server",server_port="4317"} 25
```

Under default `retry_on_failure.max_elapsed_time: 300s`, each poisoned batch holds one of your `num_consumers` (default `10`) exporter workers hostage for five minutes, causing `otelcol_exporter_queue_size` to spike and eventually triggering `otelcol_exporter_enqueue_failed_*` drops for healthy batches too.

## Step-by-Step Diagnostic Playbook

When `ResourceExhausted` fires, run these three checks in order before changing any config.

### 1. Fingerprint the Collector Exporter Logs

Search the exporting Collector logs for the three distinguishing phrases emitted by `exporterhelper`:

```bash
# Separate immediate permanent drops from throttled retries and exhausted retries
kubectl logs -l app=otel-collector --since=15m | grep -E "ResourceExhausted|Throttle \(|not retryable error|no more retries left"
```

Read the log line left to right:

- `not retryable error: Permanent error: ... grpc: received message [after decompression ]larger than max ...` -> **Mode 1 (Oversized batch hitting gRPC limit)**.
- `not retryable error: Permanent error: ...` with a quota/rate-limit `desc` (no `grpc: received message` prefix) -> **Mode 3 (Rate limiter missing `RetryInfo`)**.
- `Exporting failed. Will retry the request after interval.` with `Throttle (Xs)` -> **Mode 2 (Compliant throttling)** or **Mode 4 (Futile retry on size quota)**; check `desc` and batch byte histogram next.

### 2. Correlate Collector Self-Telemetry Metrics

Scrape or query the Collector's internal telemetry (`:8888/metrics`) using PromQL to separate permanent drops from retry-exhausted drops and inspect actual outgoing batch sizes. Note that in Collector `v0.166.0`, the `error_type` and `error_permanent` attributes on `otelcol_exporter_send_failed_*` as well as the `otelcol_exporter_queue_batch_send_size_bytes` histogram are stripped at the default `normal` level, so set `service.telemetry.metrics.level: detailed` (shown in Fix A below) before relying on these queries:

```promql
# 1. Permanent vs retry-exhausted ResourceExhausted drops
# (Requires service.telemetry.metrics.level: detailed; append _total if your Prometheus reader adds counter suffixes)
sum by (exporter, error_permanent) (
  rate(otelcol_exporter_send_failed_spans{error_type="ResourceExhausted"}[5m])
)

# 2. Queue saturation (rises sharply during Mode 2 throttling or Mode 4 futile retries; stays flat in Mode 1)
otelcol_exporter_queue_size / otelcol_exporter_queue_capacity

# 3. Actual uncompressed protobuf batch sizes (requires sending_queue.batch + detailed telemetry level)
histogram_quantile(0.99,
  sum by (le, exporter) (rate(otelcol_exporter_queue_batch_send_size_bytes_bucket[5m]))
)

# 4. Downstream receiver refusals (stays 0 when grpc-go rejects an oversized frame before otlpreceiver runs)
sum by (receiver, transport) (rate(otelcol_receiver_refused_spans[5m]))
```

If `otelcol_exporter_send_failed_spans` with `error_permanent="true"` spikes while `otelcol_exporter_queue_size` stays near zero and the downstream Collector shows zero `otelcol_receiver_refused_spans`, you are almost certainly hitting gRPC `MaxRecvMsgSize` (or a proxy enforcing a hard message cap). If you also see HTTP/2 stream resets or `GOAWAY` frames in proxy logs, check [Debug OTLP/gRPC GOAWAY and FRAME_SIZE_ERROR Via Proxies and Load Balancers](https://oneuptime.com/blog/post/2026-11-19-debugging-otlp-grpc-goaway-and-frame-size-error-through-proxies-and-load-balancers/view).

### 3. Inspect `grpc-status-details-bin` on the Wire

When a backend team claims "we are returning `RetryInfo`" yet your Collector still marks `ResourceExhausted` permanent, an intermediate proxy (Envoy, NGINX, API gateway) may be rewriting the status or dropping trailers.

Capture the `grpc-status-details-bin` response trailer from proxy access logs (for example Envoy `%TRAILER(GRPC-STATUS-DETAILS-BIN)%`, plus `%RESP(GRPC-STATUS-DETAILS-BIN)%` for Trailers-Only gRPC error responses) or a verbose gRPC probe (`grpcurl -v`). You can decode the raw base64 protobuf `google.rpc.Status` message on any machine with standard-library `python3` (no `protoc` or `grpcio` packages needed):

```python
import base64
import sys

def read_varint(buf, i):
    val = shift = 0
    while i < len(buf):
        b = buf[i]
        i += 1
        val |= (b & 0x7F) << shift
        if not (b & 0x80):
            return val, i
        shift += 7
    raise ValueError("truncated varint in protobuf payload")

def parse_fields(buf):
    i, out = 0, []
    while i < len(buf):
        tag, i = read_varint(buf, i)
        fnum, wtype = tag >> 3, tag & 7
        if wtype == 0:
            v, i = read_varint(buf, i)
        elif wtype == 1:
            if i + 8 > len(buf):
                raise ValueError("truncated 64-bit field")
            v, i = buf[i:i + 8], i + 8
        elif wtype == 2:
            n, i = read_varint(buf, i)
            if i + n > len(buf):
                raise ValueError("truncated length-delimited field")
            v, i = buf[i:i + n], i + n
        elif wtype == 5:
            if i + 4 > len(buf):
                raise ValueError("truncated 32-bit field")
            v, i = buf[i:i + 4], i + 4
        else:
            raise ValueError(f"unsupported wire type {wtype}")
        out.append((fnum, wtype, v))
    return out

if len(sys.argv) != 2 or not sys.argv[1].strip():
    sys.exit("usage: python3 decode_grpc_status.py <base64-grpc-status-details-bin>")

raw = sys.argv[1].strip()
data = base64.b64decode(raw + "=" * (-len(raw) % 4), validate=True)

for fnum, _, val in parse_fields(data):
    if fnum == 1:
        print(f"code: {val} (RESOURCE_EXHAUSTED=8)")
    elif fnum == 2:
        print(f"message: {val.decode('utf-8', errors='replace')}")
    elif fnum == 3:
        any_fields = dict((k, v) for k, _, v in parse_fields(val))
        type_url = any_fields.get(1, b"").decode("utf-8", errors="replace")
        print(f"detail.type_url: {type_url}")
        if type_url.rsplit("/", 1)[-1] == "google.rpc.RetryInfo":
            ri = dict((k, v) for k, _, v in parse_fields(any_fields.get(2, b"")))
            dur = dict((k, v) for k, _, v in parse_fields(ri.get(1, b"")))
            print(f"detail.retry_delay: {dur.get(1, 0)}s {dur.get(2, 0)}ns")
```

Running that script against the exact `grpc-status-details-bin` header captured in our Mode 2 reproduction confirms `RetryInfo` is intact:

```bash
python3 decode_grpc_status.py CAgSIXRlbmFudCBpbmdlc3QgcmF0ZSBsaW1pdCBleGNlZWRlZBowCih0eXBlLmdvb2dsZWFwaXMuY29tL2dvb2dsZS5ycGMuUmV0cnlJbmZvEgQKAggC
```

```text
code: 8 (RESOURCE_EXHAUSTED=8)
message: tenant ingest rate limit exceeded
detail.type_url: type.googleapis.com/google.rpc.RetryInfo
detail.retry_delay: 2s 0ns
```

If `grpc-status-details-bin` is absent, or `detail.type_url` does not contain `google.rpc.RetryInfo`, `otlpexporter` will always treat code `8` as permanent.

## Remediation: Fixing Oversized Batches and Throttling Cleanly

### Fix A: Prevent Oversized Batches with Byte-Bounded `sending_queue.batch`

Counting items (`send_batch_size: 8192`) cannot protect a 4 MiB gRPC message limit when a few spans carry large SQL plans, stack traces, or LLM prompt attributes. In our reproduction, just 200 spans with 26 KiB attributes produced a 5.26 MiB protobuf message.

In OpenTelemetry Collector `v0.166.0`, the right fix is byte-bounded batching directly inside `sending_queue.batch` using `sizer: bytes` and an explicit `max_size` safely below the tightest downstream `max_recv_msg_size_mib`. Because `sending_queue.batch` sizes requests by serialized protobuf bytes (uncompressed), setting `max_size: 2097152` (2 MiB) guarantees every outgoing gRPC message fits comfortably inside a default 4 MiB receiver, even after decompression.

```mermaid
flowchart LR
    A["Incoming burst (200 spans, 5.26 MiB)"] --> B["sending_queue (sizer: bytes, queue_size: 32 MiB)"]
    B --> C["sending_queue.batch (sizer: bytes, min: 1 MiB, max: 2 MiB)"]
    C --> D["Batch 1 (<= 2 MiB) + zstd"]
    C --> E["Batch 2 (<= 2 MiB) + zstd"]
    C --> F["Batch 3 (<= 2 MiB) + zstd"]
    C -. "Single span > 2 MiB" .-> G["Isolated drop + warn log (healthy spans survive)"]
    D --> H["Downstream gRPC Receiver (4 MiB limit) -> OK"]
    E --> H
    F --> H
```

Here is a complete Collector `v0.166.0` configuration (verified with `otelcol-contrib validate` and live end-to-end export):

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
        # Raise receiver limit if upstream SDKs send large bursts before this Collector can split them.
        # Default when omitted is 4 MiB (grpc-go). OTLP spec recommends up to 64 MiB if memory allows.
        max_recv_msg_size_mib: 16
      http:
        endpoint: 0.0.0.0:4318
        max_request_body_size: 33554432

exporters:
  otlp_grpc:
    endpoint: downstream-collector:4317
    # zstd cuts wire bandwidth and CPU vs gzip, though receiver max_recv_msg_size_mib still applies post-decompression
    compression: zstd
    sending_queue:
      enabled: true
      sizer: bytes
      queue_size: 33554432        # 32 MiB in-memory buffer
      num_consumers: 10
      batch:
        flush_timeout: 200ms
        sizer: bytes
        min_size: 1048576         # 1 MiB target batch
        max_size: 2097152         # 2 MiB hard ceiling (safe for default 4 MiB gRPC receivers)
    retry_on_failure:
      enabled: true
      initial_interval: 5s
      max_interval: 30s
      max_elapsed_time: 300s

service:
  telemetry:
    metrics:
      # Required in v0.166.0 to expose error_type, error_permanent, and otelcol_exporter_queue_batch_send_size_bytes
      level: detailed
  pipelines:
    traces:
      receivers: [otlp]
      # Do NOT also place the legacy batch processor in this pipeline when sending_queue.batch is enabled
      exporters: [otlp_grpc]
```

If you are migrating from the legacy `batch` processor to exporter queue batching, see [Migrate Collector Batching into Exporter Sending Queues](https://oneuptime.com/blog/post/2026-12-01-migrate-collector-batching-exporter-sending-queues/view) for queue capacity and telemetry caveats.

When we sent the exact same 5.26 MiB / 200-span batch through this config to an untouched default 4 MiB receiver in Docker, zero errors occurred and `sending_queue.batch` automatically split the payload into 3 compliant RPCs:

```text
otelcol_exporter_queue_batch_send_size_bytes_sum{exporter="otlp_grpc",server_address="otel-receiver",server_port="4317"} 5.263258e+06
otelcol_exporter_queue_batch_send_size_bytes_count{exporter="otlp_grpc",server_address="otel-receiver",server_port="4317"} 3
otelcol_exporter_sent_spans{exporter="otlp_grpc",server_address="otel-receiver",server_port="4317"} 200
otelcol_receiver_accepted_spans{receiver="otlp",transport="grpc"} 200
```

#### Handling the Single Oversized Span Edge Case

What if a single span (for example, a 3 MiB unclipped query dump) exceeds `max_size: 2097152` on its own?

We tested sending a batch with 10 normal 1 KiB spans plus 1 single 3 MiB span on the same running Collector. Instead of letting the poison span take down the entire batch with a downstream `ResourceExhausted`, `queuebatch/traces_batch.go` isolated and dropped only that 1 span while exporting all 10 healthy spans cleanly (raising the cumulative counters from 200 to 210):

```text
2026-12-04T13:23:04.479Z	warn	queuebatch/partition_batcher.go:85	Failed to split request.	{"otelcol.component.id": "otlp_grpc", "otelcol.component.kind": "exporter", "otelcol.signal": "traces", "error": "single span exceeds the max size limit, dropping items: 1"}
```

```text
otelcol_exporter_sent_spans{exporter="otlp_grpc",server_address="otel-receiver",server_port="4317"} 210
otelcol_receiver_accepted_spans{receiver="otlp",transport="grpc"} 210
```

If you need to preserve oversized spans rather than drop them, add a `transform` processor upstream to truncate huge string attributes (such as `db.statement` or `exception.stacktrace`), or raise `max_recv_msg_size_mib` consistently on every downstream hop you control (remembering that `max_recv_msg_size_mib` must be raised on the receiver, proxy, and backend together).

### Fix B: Handle Real Throttling and Fix Misconfigured Servers

If your diagnosis points to Mode 2, Mode 3, or Mode 4:

1. **On your own OTLP/gRPC gateway or proxy (Mode 3 and Mode 4)**:
   - For transient rate limiting, return `codes.Unavailable` or `codes.ResourceExhausted` **with** `google.rpc.RetryInfo`:
     ```go
     st, err := status.New(codes.ResourceExhausted, "tenant ingest rate limit exceeded").
         WithDetails(&errdetails.RetryInfo{
             RetryDelay: durationpb.New(5 * time.Second),
         })
     if err != nil {
         return nil, status.Error(codes.Unavailable, "rate limit exceeded")
     }
     return nil, st.Err()
     ```
   - For size-limit rejections, return `codes.ResourceExhausted` **without** `RetryInfo` so clients drop immediately instead of entering a Mode 4 retry loop.
   - Verify intermediate proxies (Envoy, Istio, NGINX gRPC) pass the `grpc-status-details-bin` trailer verbatim instead of synthesizing bare HTTP-to-gRPC status codes.
2. **On the exporting Collector (Mode 2)**:
   - Keep `retry_on_failure.max_interval` high enough to honor reasonable backend `retry_delay` values (since `retry_sender.go` clamps `RetryInfo` to `max_interval`) and always keep a non-zero `max_elapsed_time >= max_interval` (Collector `v0.166.0` rejects configs where a non-zero `max_elapsed_time` is less than `max_interval` or `initial_interval`).
   - Increase `sending_queue.queue_size` or attach a `file_storage` persistent queue extension so telemetry survives throttle pauses without tripping `otelcol_exporter_enqueue_failed_*`.
   - If a third-party vendor's gRPC endpoint returns `RESOURCE_EXHAUSTED` without `RetryInfo` during rate limiting (Mode 3) and you cannot fix the server, switching that exporter to `otlp_http` is a practical workaround because `otlphttpexporter` treats `429 Too Many Requests` as retryable even without a `Retry-After` header.

### Quick Remediation Matrix

| Diagnosed Mode | Immediate Action | Long-Term Guardrail |
|---|---|---|
| 1. Oversized batch (`grpc: received message [after decompression ]larger than max`) | Enable `sending_queue.batch` with `sizer: bytes` and `max_size` <= 50% of downstream `max_recv_msg_size_mib` | Align `max_recv_msg_size_mib` across Collector hops; truncate huge attributes with `transform` processor |
| 2. Compliant throttling (`Throttle (Xs)` logs, `RetryInfo` present) | Verify `sending_queue` headroom and `file_storage` persistence; reduce noisy telemetry cardinality or adjust backend quota | Alert on `otelcol_exporter_queue_size / otelcol_exporter_queue_capacity > 0.7` before retries time out |
| 3. Misconfigured throttler (rate-limit `desc`, no `RetryInfo`, `error_permanent="true"`) | Attach `google.rpc.RetryInfo` on the server/proxy, or switch to `otlp_http` if using an unfixable third-party endpoint | Add synthetic integration test decoding `grpc-status-details-bin` on throttled responses |
| 4. Futile retry loop (size-quota `desc` with `RetryInfo`, `error_permanent="false"`) | Lower `sending_queue.batch.max_size` below the backend's byte quota immediately to unstick consumer workers | Strip `RetryInfo` from server-side payload-size rejections so they fail fast |

## Monitoring OTLP Export Health in OneUptime

When exporting traces, metrics, and logs to [OneUptime's OpenTelemetry ingest](https://oneuptime.com/docs/en/telemetry/open-telemetry) or running Collectors in front of any OTLP backend, enable `service.telemetry.metrics.level: detailed` on your Collectors and do not aggregate all `otelcol_exporter_send_failed_*` errors into a single generic alert. Split your alerts along the exact boundary `otlpexporter` uses:

- **Alert 1 (Immediate data loss - payload size or missing `RetryInfo`)**: fire as soon as `rate(otelcol_exporter_send_failed_spans{error_type="ResourceExhausted",error_permanent="true"}[5m]) > 0`. Every increment here means telemetry was dropped on attempt 1 with zero retries.
- **Alert 2 (Sustained backpressure or futile retries)**: fire when `otelcol_exporter_queue_size / otelcol_exporter_queue_capacity > 0.7` for 5 minutes or `rate(otelcol_exporter_send_failed_spans{error_type="ResourceExhausted",error_permanent="false"}[5m]) > 0`.
- **Alert 3 (Single oversized items isolated by byte batching)**: alert on Collector warning logs matching `single span exceeds the max size limit` so instrumentation teams fix bloated attributes before important traces disappear.

Splitting `ResourceExhausted` alerts by `error_permanent` and pairing them with `otelcol_exporter_queue_batch_send_size_bytes` turns a vague gRPC status code into an immediate pointer to the exact layer that needs fixing.
