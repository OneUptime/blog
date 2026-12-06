# Handle a Single Oversized Span Exceeding OTLP Limits After Batch Reduction

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OTLP, Distributed Tracing, OpenTelemetry Collector, Observability, Troubleshooting

Description: Learn why shrinking OTLP batch counts fails for one multi-MB span, and fix poison-pill trace drops with SDK SpanLimits, OTTL truncation, and Collector byte-sized batching.

You see `HTTP 413 Content Too Large` or gRPC `RESOURCE_EXHAUSTED: Received message larger than max (5879280 vs. 4194304)` in your OpenTelemetry exporter logs. You follow the standard playbook: drop `OTEL_BSP_MAX_EXPORT_BATCH_SIZE` from `512` to `128`, then `32`, then `8`, and finally `1`. The errors keep firing, and healthy traces from the same service keep disappearing.

At `OTEL_BSP_MAX_EXPORT_BATCH_SIZE=1`, batch count is no longer your problem. You have a **single oversized span** whose serialized OTLP Protobuf representation already exceeds a receiver, reverse proxy, or backend size limit on its own. Worse, whenever batch size is above `1`, that single poison-pill span blows up every batch it lands in and takes hundreds of tiny, healthy sibling spans down with it.

This guide explains why count-based batch reduction hits a hard wall, why enabling `gzip` does not bypass OTLP receiver limits, what OpenTelemetry SDKs and Collector `v0.166.0` actually do on the wire, and how to fix oversized spans across three defense-in-depth layers without losing visibility into your services.

## Why Shrinking Batch Count Stops Working

OpenTelemetry SDKs batch spans by **item count**, not by serialized bytes. Under the [OpenTelemetry Trace SDK specification](https://opentelemetry.io/docs/specs/otel/trace/sdk/), `BatchSpanProcessor` defaults to `maxExportBatchSize = 512` spans (`OTEL_BSP_MAX_EXPORT_BATCH_SIZE`) and `maxQueueSize = 2048`. When every span is 500 bytes, a 512-span batch is ~256 KiB and sails through every hop.

Now introduce one worker span carrying a 2.95 MiB bulk `INSERT` statement in `db.query.text`, a 1.85 MiB raw JSON payload attribute, and 80 exception events with 10 KiB stack traces. That single span serializes to **5.61 MiB** uncompressed. Reducing the batch count shrinks the sibling overhead by only a few kilobytes while the poison-pill span stays above the 4 MiB gRPC and backend ceiling.

```mermaid
flowchart TD
    A["BatchSpanProcessor Queue: 511 healthy spans (150 KiB) + 1 poison span (5.61 MiB)"] --> B{"Reduce OTEL_BSP_MAX_EXPORT_BATCH_SIZE"}
    B -->|"512 spans/batch"| C["Batch payload = 5.76 MiB (> 4 MiB limit)"]
    B -->|"16 spans/batch"| D["Batch payload = 5.61 MiB (> 4 MiB limit)"]
    B -->|"1 span/batch"| E["Single-span payload = 5.61 MiB (> 4 MiB limit)"]
    C --> F["Rejected: HTTP 413 or gRPC RESOURCE_EXHAUSTED"]
    D --> F
    E --> F
    F --> G["Rejected batch is dropped (poison span always drops; at >1 span/batch, healthy siblings die with it)"]
```

### What the OpenTelemetry Specification Says (Issues #5022, #5068, and Proto #782)

This exact failure mode drove a long specification discussion in [open-telemetry/opentelemetry-specification#5022](https://github.com/open-telemetry/opentelemetry-specification/issues/5022) after [open-telemetry/opentelemetry-proto#782](https://github.com/open-telemetry/opentelemetry-proto/pull/782) formalized explicit request size limits in the [OTLP specification](https://opentelemetry.io/docs/specs/otlp/):

- **Server-side enforcement (including after decompression):** OTLP/gRPC servers MUST enforce an incoming message size limit (typically **4 MiB** by default in gRPC libraries, though the spec recommends **64 MiB**) and reject larger requests with a non-retryable `RESOURCE_EXHAUSTED`. OTLP/HTTP servers MUST enforce a body size limit including after decompression and reject larger requests with `HTTP 413 Content Too Large`.
- **Client-side pre-send limit:** OTLP clients SHOULD enforce a pre-compression request size limit (recommended **64 MiB**) and discard requests that exceed it rather than sending them.
- **No automatic reactive split-and-retry in SDKs:** Issue `#5022` debated whether SDK exporters should reactively halve and retry a batch after `413` or `RESOURCE_EXHAUSTED`. Maintainers closed `#5022` in September 2026 in favor of proactive byte-sized batching in [open-telemetry/opentelemetry-specification#5068](https://github.com/open-telemetry/opentelemetry-specification/issues/5068).
- **The single-item wall remains:** Both `#5022` and `#5068` agree on one hard boundary: if a **single span** exceeds the size limit on its own, no amount of batch splitting can make it fit. The exporter has no choice but to drop it unless the span itself is bounded earlier.

## Where Multi-Megabyte Spans Come From

Why can a single span grow past 4 MiB in the first place? Because the [OpenTelemetry SDK Environment Variables specification](https://opentelemetry.io/docs/specs/otel/configuration/sdk-environment-variables/) bounds the **count** of span attributes, events, and links at `128` by default, **but leaves attribute value length completely unlimited (`no limit`)**.

One string attribute or 128 events each carrying a large stack trace can inflate a single span to tens of megabytes.

| Culprit Field | Typical Source | Unbounded Size | Why It Breaks OTLP | Recommended Remediation |
| :--- | :--- | :--- | :--- | :--- |
| `db.query.text` / `db.statement` | ORM bulk `INSERT`, dynamic `IN (...)` lists, generated GraphQL/SQL plans | 1 MiB - 20 MiB | Single string attribute has no default length cap | Bound via `OTEL_ATTRIBUTE_VALUE_LENGTH_LIMIT` and parameterize or fingerprint queries |
| `gen_ai.*` prompt/completion attrs | LLM instrumentation attaching full RAG context, PDFs, or tool JSON | 500 KiB - 50 MiB | Base64 or high-entropy text compresses poorly and blows past decompressed limits | Offload raw bodies to object storage; attach URI, SHA-256 hash, and byte/token count |
| `http.request.body` / `http.response.body` | Custom middleware logging full REST or GraphQL payloads on errors | 1 MiB - 10 MiB | Captures entire response arrays or file uploads on one span | Never put raw bodies on spans; log metadata (`content-length`, digest) instead |
| `exception.stacktrace` on span events | Retry loops calling `span.record_exception()` up to 128 times per span | 500 KiB - 5 MiB | 128 events x 10-40 KiB stack trace adds up to multi-MiB per span | Lower `OTEL_SPAN_EVENT_COUNT_LIMIT` and set global `OTEL_ATTRIBUTE_VALUE_LENGTH_LIMIT` |
| Deeply nested maps / string arrays | Serialized workflow state or feature-flag dumps | 500 KiB - 8 MiB | Attribute count limit only counts top-level keys, not nested map entries | Drop debug state attributes before span end or cap with OTTL `delete_matching_keys` |

## What Happens on the Wire (and Why Gzip Does Not Save You)

Two runtime behaviors frequently surprise engineers debugging oversized spans: **decompression enforcement** and **divergent retry behavior across SDKs**.

### 1. Compression Shrinks Wire Bytes, Not Decompressed Limits

Enabling `OTEL_EXPORTER_OTLP_COMPRESSION=gzip` (configured per the [OTLP Exporter Specification](https://opentelemetry.io/docs/specs/otel/protocol/exporter/)) reduces network bandwidth, which may get a 5.61 MiB span past an NGINX proxy enforcing `client_max_body_size` on the compressed HTTP body. It will **still fail** at the OpenTelemetry Collector or backend.

In OpenTelemetry Collector `v0.166.0`, [`config/confighttp/server.go`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/config/confighttp/server.go) enforces `max_request_body_size` (default `20 MiB`) **twice**: once on the compressed request body and a second time inside `httpContentDecompressor` on the decompressed payload. Likewise, gRPC servers enforce `max_recv_msg_size_mib` (default `4 MiB` via `grpc.MaxRecvMsgSize`) on the **decompressed** protobuf message.

### 2. HTTP 413 vs. gRPC `RESOURCE_EXHAUSTED` Retry Traps

Not all OTLP exporters react identically when a single oversized span hits a limit. Verified against upstream source code:

| Component / Exporter | HTTP `413 Content Too Large` | gRPC `RESOURCE_EXHAUSTED` (no `RetryInfo`) | Impact on Healthy Sibling Spans in Same Batch |
| :--- | :--- | :--- | :--- |
| **OTel Collector `v0.166.0` `otlp_http`** | Wraps in `consumererror.NewPermanent`; drops immediately | N/A | Entire batch dropped unless `sending_queue.batch` (`sizer: bytes`) isolated the span first |
| **OTel Collector `v0.166.0` `otlp_grpc`** | N/A | `shouldRetry` checks `retryInfo != nil`; returns `consumererror.NewPermanent` and drops immediately | Entire batch dropped unless isolated before export |
| **Go SDK (`otlptracehttp` / `otlptracegrpc`)** | Non-retryable; returns error and drops batch | Checks `errdetails.RetryInfo`; non-retryable when absent | Entire batch dropped |
| **Python SDK (`opentelemetry-exporter-otlp-proto-http` / `grpc`)** | HTTP `413` is non-retryable; drops batch | `_RETRYABLE_ERROR_CODES` includes `StatusCode.RESOURCE_EXHAUSTED` unconditionally (up to `_MAX_RETRYS = 6` total attempts: 1 initial + 5 retries, bounded by export timeout) | **Poison-pill retry storm:** re-sends the same >4 MiB span up to 5 additional times with backoff, blocking the export worker while the SDK queue overflows, then drops the entire batch |
| **Proxy / Gateway returning `502`/`503` or `RESOURCE_EXHAUSTED` + `RetryInfo`** | Retried if gateway converts size overflow to `502`/`503` | Retried when `RetryInfo` is present | Repeatedly stalls export workers and fills queues until `max_elapsed_time` expires |

If you are unsure whether `RESOURCE_EXHAUSTED` means rate-limiting backpressure or an oversized payload, see our companion guide on [distinguishing OTLP ResourceExhausted throttling from oversized batch rejections](https://oneuptime.com/blog/post/2026-12-04-distinguish-otlp-resourceexhausted-throttling-vs-oversized-batch/view).

```mermaid
sequenceDiagram
    participant App as App SDK (BatchSpanProcessor)
    participant Col as OTel Collector v0.166.0
    participant OU as OneUptime OTLP (4 MB limit)

    Note over App,OU: Failure Path: Unbounded 5.61 MiB Span Over OTLP/gRPC (Python SDK)
    App->>Col: Export(15 healthy + 1 poison span = 5.61 MiB raw / 1.72 MiB gzip)
    Col-->>App: gRPC RESOURCE_EXHAUSTED (Decompressed message larger than max)
    loop Up to 5 retries (6 total attempts) in Python OTLP/gRPC exporter
        App->>Col: Re-send identical 5.61 MiB payload after backoff
        Col-->>App: gRPC RESOURCE_EXHAUSTED
    end
    Note over App: Drops entire 16-span batch (15 healthy spans lost)

    Note over App,OU: Fixed Path: SDK SpanLimits + Collector OTTL + Byte-Sized Batching
    App->>Col: Export(16 spans bounded by SpanLimits = 79.1 KiB raw / 5.5 KiB gzip)
    Col->>Col: transform/bound_spans (OTTL safety net)
    Col->>Col: sending_queue.batch (sizer: bytes, max_size: 3 MiB)
    Col->>OU: POST /otlp/v1/traces (gzip Protobuf, 5.5 KiB)
    OU-->>Col: HTTP 200 OK (all 16 spans ingested)
```

## Live Reproduction: Proving the Numbers Locally

To avoid guesswork, we built a local reproduction using `opentelemetry-sdk` and `opentelemetry-exporter-otlp-proto-grpc` against a real local `grpc.server` enforcing gRPC's default 4 MiB (`4,194,304` bytes) receive limit.

The workload emits **16 spans** per batch:
- **15 normal spans** (`GET /api/v1/orders/{i}` with standard HTTP and parameterized PostgreSQL attributes)
- **1 poison-pill span** (`POST /api/v1/orders/bulk-reconcile`) with a 28,000-row unparameterized SQL `INSERT`, a 15,000-item JSON attribute, and 80 `exception` events carrying 85-frame stack traces

Here are the exact measured OTLP Protobuf sizes from `encode_spans(...).SerializeToString()`:

| Scenario | Spans | Uncompressed Protobuf | Gzip Wire Bytes | Result Against Default 4 MiB gRPC Server |
| :--- | :---: | :---: | :---: | :--- |
| Unbounded full batch (`15 healthy + 1 poison`) | 16 | 5,883,580 B (5.61 MiB) | 1,806,177 B (1.72 MiB) | `RESOURCE_EXHAUSTED` (batch dropped) |
| Unbounded single poison span (`batch_size=1`, uncompressed) | 1 | 5,879,280 B (5.61 MiB) | 1,805,049 B (1.72 MiB) | `RESOURCE_EXHAUSTED: SERVER: Received message larger than max (5879280 vs. 4194304)` |
| Unbounded single poison span (`batch_size=1`, **gzip enabled**) | 1 | 5,879,280 B (5.61 MiB) | 1,805,049 B (1.72 MiB) | `RESOURCE_EXHAUSTED: Decompressed message larger than max` |
| 15 healthy sibling spans alone | 15 | 4,588 B (4.48 KiB) | 1,137 B (1.11 KiB) | `OK` (all 15 spans accepted) |
| **Bounded `SpanLimits` (`max_attribute_length=4096, max_events=16`)** | **16** | **80,957 B (79.06 KiB)** | **5,680 B (5.55 KiB)** | **`OK` (all 16 spans accepted; 98.6% smaller)** |

Notice how the single poison span accounted for **99.93%** of the batch (`5,879,280 B` out of `5,883,580 B`), and gzip compression shrank the wire payload to `1.72 MiB` yet **still failed** after decompression with `Decompressed message larger than max`.

## Diagnostic Workflow: Isolate the Offending Span Before Changing Limits

Blindly bumping `max_recv_msg_size_mib` from `4` to `64` in your Collector only moves the poison pill one hop further, where your telemetry backend or API gateway rejects it with `HTTP 413`. Instead, isolate the exact offending span and attribute first.

```mermaid
flowchart TD
    S["Export fails with HTTP 413 or gRPC RESOURCE_EXHAUSTED"] --> Q1{"Does error include Retry-After header or gRPC RetryInfo?"}
    Q1 -->|"Yes"| R1["Backend throttling / RPM limit (not payload size)"]
    Q1 -->|"No"| Q2{"Does error disappear when batch size = 1?"}
    Q2 -->|"Yes"| R2["Oversized multi-span batch: enable Collector sizer: bytes batching or align proxy limits"]
    Q2 -->|"No"| Q3["Single oversized span confirmed"]
    Q3 --> Q4["Check Collector metrics: otelcol_exporter_send_failed_spans and otelcol_exporter_queue_batch_send_size_bytes"]
    Q4 --> Q5["Inspect span byte breakdown in SDK SizeGuard wrapper or Collector debug exporter"]
    Q5 --> Q6{"Primary byte contributor?"}
    Q6 -->|"Large string attr (SQL / JSON / LLM)"| F1["Set OTEL_ATTRIBUTE_VALUE_LENGTH_LIMIT + offload large payloads to object storage"]
    Q6 -->|"Many or huge span events"| F2["Set OTEL_SPAN_EVENT_COUNT_LIMIT + global OTEL_ATTRIBUTE_VALUE_LENGTH_LIMIT"]
    Q6 -->|"Uncontrolled third-party SDKs"| F3["Add Collector OTTL transform truncation + sizer: bytes max_size safety net"]
```

### Step 1: Check Collector v0.166.0 Self-Observability Metrics

Enable `detailed` internal telemetry on your Collector (`service.telemetry.metrics.level: detailed`) so `exporterhelper` emits byte-size histograms and `error.type` / `error.permanent` attributes on failed exports. Note that Collector `v0.166.0`'s default internal Prometheus reader enables `without_type_suffix: true` and `without_units: true` (`otelconf` `NoTranslation`), so counter names do **not** have a `_total` suffix by default, while histogram buckets still end in `_bucket`:

```promql
# 1. Permanent span export failures (HTTP 413, gRPC RESOURCE_EXHAUSTED without RetryInfo)
# In Prometheus 3.x UTF-8 scrape mode under default NoTranslation, quote dot labels ("error.type", "error.permanent").
# In Prometheus 2.x or when underscore escaping / without_type_suffix: false is configured, use error_type, error_permanent, and *_total.
sum by (exporter, error_type, error_permanent) (
  rate(otelcol_exporter_send_failed_spans[5m])
)

# 2. Enqueue failures (full queues, incoming requests exceeding queue_size, or batch.max_size drops when wait_for_result: true)
sum by (exporter) (
  rate(otelcol_exporter_enqueue_failed_spans[5m])
)

# 3. 99th-percentile serialized batch bytes leaving the sending queue (detailed level)
histogram_quantile(
  0.99,
  sum by (le, exporter) (
    rate(otelcol_exporter_queue_batch_send_size_bytes_bucket[5m])
  )
)

# 4. Post-decode receiver refusals (e.g. memory_limiter, downstream pipeline errors, or invalid UTF-8)
sum by (receiver, transport) (
  rate(otelcol_receiver_refused_spans[5m])
)
```

> **Two subtle Collector `v0.166.0` metric caveats:**
> - **Pre-decode receiver size rejections do not increment `otelcol_receiver_refused_spans`:** When an SDK payload exceeds `otlpreceiver`'s gRPC `max_recv_msg_size_mib` or HTTP `max_request_body_size`, gRPC / `confighttp` middleware rejects the request before decoding the protobuf, so the Collector never knows the span count. Catch pre-decode size rejections via HTTP/gRPC server status metrics, reverse-proxy `413` counters, or SDK/Collector logs.
> - **Async `batch.max_size` single-span drops are logged rather than counted as enqueue failures:** In the default asynchronous queue mode (`wait_for_result: false`), requests enter the queue before `sending_queue.batch` splits them. When `traces_batch.go` drops one oversized span during splitting, watch Collector logs for `Failed to split request.` with error `single span exceeds the max size limit, dropping items: 1` (it only surfaces in `otelcol_exporter_enqueue_failed_spans` if `wait_for_result: true` is enabled).
> - **Prometheus suffix compatibility:** If your Collector explicitly sets `without_type_suffix: false` in `service.telemetry.metrics.readers`, append `_total` to the counter names above (`otelcol_exporter_send_failed_spans_total`, `otelcol_exporter_enqueue_failed_spans_total`, `otelcol_receiver_refused_spans_total`).

If you want to separate queue/batch drops from downstream export retry exhaustion cleanly, check our guide on [separating Collector enqueue failures from retry exhaustion](https://oneuptime.com/blog/post/2026-12-01-separate-collector-enqueue-failures-retry-exhaustion/view).

### Step 2: Pinpoint the Exact Span and Top Attributes in the SDK

When a single span fails before reaching the Collector (for example, hitting `otlpreceiver`'s 4 MiB gRPC limit), wrap your SDK exporter with a lightweight size-auditing guard during investigation (or keep it permanently as a circuit breaker so one bad span never kills sibling spans):

```python
import logging
from typing import Sequence

from opentelemetry.exporter.otlp.proto.common.trace_encoder import encode_spans
from opentelemetry.sdk.trace import ReadableSpan
from opentelemetry.sdk.trace.export import SpanExporter, SpanExportResult

logger = logging.getLogger("otel.span_size_guard")


class SizeGuardingSpanExporter(SpanExporter):
    """Logs and isolates individual spans exceeding max_span_bytes before export."""

    def __init__(self, delegate: SpanExporter, max_span_bytes: int = 512 * 1024):
        self._delegate = delegate
        self._max_span_bytes = max_span_bytes

    def export(self, spans: Sequence[ReadableSpan]) -> SpanExportResult:
        safe_spans: list[ReadableSpan] = []

        for span in spans:
            encoded_size = len(encode_spans([span]).SerializeToString())
            if encoded_size > self._max_span_bytes:
                contributors = self._top_byte_contributors(span)
                logger.error(
                    "Dropping oversized span name=%s trace_id=%032x size_bytes=%d "
                    "limit_bytes=%d events=%d top_contributors=%s",
                    span.name,
                    span.context.trace_id,
                    encoded_size,
                    self._max_span_bytes,
                    len(span.events),
                    contributors,
                )
                continue
            safe_spans.append(span)

        if not safe_spans:
            return SpanExportResult.SUCCESS
        return self._delegate.export(safe_spans)

    @staticmethod
    def _top_byte_contributors(span: ReadableSpan) -> list[tuple[str, int]]:
        sizes: list[tuple[str, int]] = [
            (f"attr:{k}", len(str(v).encode("utf-8")))
            for k, v in (span.attributes or {}).items()
        ]
        event_bytes = sum(
            len(str(v).encode("utf-8"))
            for ev in span.events
            for v in (ev.attributes or {}).values()
        )
        if event_bytes > 0:
            sizes.append((f"events({len(span.events)})", event_bytes))
        sizes.sort(key=lambda item: item[1], reverse=True)
        return sizes[:5]

    def shutdown(self) -> None:
        self._delegate.shutdown()

    def force_flush(self, timeout_millis: int = 30000) -> bool:
        return self._delegate.force_flush(timeout_millis)
```

In our local verification, wrapping a 6-span batch containing 5 healthy spans and 1 single 4.5 MiB span turned a total batch failure (`accepted=0`) into `SpanExportResult.SUCCESS` (`accepted=5`) while logging the exact culprit: `POST /bulk-import`, `size_bytes=4500346`, `top_contributors=[('attr:db.query.text', 4500000)]`.

> **Performance note:** Calling `encode_spans([span]).SerializeToString()` on every span adds protobuf serialization overhead. In high-throughput services, only run exact encoding when a cheap heuristic check trips (for example, `sum(len(str(v)) for v in span.attributes.values()) > 64_000` or `len(span.events) > 16`), or use it alongside `SpanLimits` so spans never grow large enough to trigger it.

## Defense-in-Depth Architecture: Fixing Oversized Spans Across 3 Layers

Relying on a single layer leaves blind spots: SDK limits protect services you own, Collector OTTL protects against third-party binaries or misconfigured teams, and byte-sized Collector batching guarantees one rogue span can never take down a batch heading to your backend.

```mermaid
flowchart LR
    subgraph L1["Layer 1: Application SDK (Primary Fix)"]
        A1["SpanLimits env vars (OTEL_ATTRIBUTE_VALUE_LENGTH_LIMIT=4096)"]
        A2["Offload multi-MB SQL/LLM/HTTP blobs to object storage (store URI + SHA-256)"]
    end

    subgraph L2["Layer 2: OpenTelemetry Collector v0.166.0 (Safety Net)"]
        B1["filter processor: drop debug/raw payload span events"]
        B2["transform processor: OTTL delete_matching_keys + truncate_all + limit"]
        B3["sending_queue.batch (sizer: bytes, max_size: 3 MiB) isolates any residual poison span"]
    end

    subgraph L3["Layer 3: Transport & Backend (Aligned Ceilings)"]
        C1["otlp_http exporter with gzip compression"]
        C2["OneUptime OTLP endpoint (https://oneuptime.com/otlp, 4 MB request limit)"]
    end

    A1 --> A2 --> B1 --> B2 --> B3 --> C1 --> C2
```

## Layer 1: Bound Spans at the Source with SDK `SpanLimits` and Payload Offloading

Fixing the span inside the SDK is always the highest-leverage move: it saves application heap memory, CPU during serialization, network egress, and Collector RAM all at once.

### Official OpenTelemetry `SpanLimits` and `AttributeLimits` Reference

Verified against the [OpenTelemetry SDK Environment Variables specification](https://opentelemetry.io/docs/specs/otel/configuration/sdk-environment-variables/):

| Environment Variable | Spec Default | Recommended Production Value | What It Bounds |
| :--- | :---: | :---: | :--- |
| `OTEL_ATTRIBUTE_VALUE_LENGTH_LIMIT` | `no limit` | `4096` | Global fallback for string/byte attribute values across spans, **events**, and links |
| `OTEL_SPAN_ATTRIBUTE_VALUE_LENGTH_LIMIT` | `no limit` | `4096` | Span attribute values specifically (overrides global limit) |
| `OTEL_SPAN_ATTRIBUTE_COUNT_LIMIT` | `128` | `64` | Maximum top-level attributes per span |
| `OTEL_SPAN_EVENT_COUNT_LIMIT` | `128` | `16` - `32` | Maximum events recorded on one span |
| `OTEL_EVENT_ATTRIBUTE_COUNT_LIMIT` | `128` | `16` | Maximum attributes on each span event |
| `OTEL_SPAN_LINK_COUNT_LIMIT` | `128` | `32` | Maximum span links per span |
| `OTEL_LINK_ATTRIBUTE_COUNT_LIMIT` | `128` | `16` | Maximum attributes on each span link |
| `OTEL_ATTRIBUTE_COUNT_LIMIT` | `128` | `64` | Global fallback for attribute counts |

> **Critical Python SDK Gotcha (Verified Live):** In `opentelemetry-sdk` for Python, setting **only** `OTEL_SPAN_ATTRIBUTE_VALUE_LENGTH_LIMIT=4096` (`max_span_attribute_length=4096`) truncates top-level span attributes like `db.query.text`, **but leaves span event attributes like `exception.stacktrace` completely unbounded!** In our local test, a 20,000-byte `exception.stacktrace` stayed 20,000 bytes until we set `OTEL_ATTRIBUTE_VALUE_LENGTH_LIMIT=4096` (`max_attribute_length=4096`), which truncated both span and event attributes to 4,096 bytes. Always set **both** variables (or set `OTEL_ATTRIBUTE_VALUE_LENGTH_LIMIT` globally).

### Deployment Environment Variables (Zero Code Changes)

Add these defaults to your Kubernetes Deployment, Helm values, or container base image:

```bash
# Bound attribute value lengths globally (covers span attributes AND span event attributes)
export OTEL_ATTRIBUTE_VALUE_LENGTH_LIMIT=4096
export OTEL_SPAN_ATTRIBUTE_VALUE_LENGTH_LIMIT=4096

# Cap cardinality per span so worst-case span size stays well under 1 MiB
export OTEL_SPAN_ATTRIBUTE_COUNT_LIMIT=64
export OTEL_SPAN_EVENT_COUNT_LIMIT=16
export OTEL_EVENT_ATTRIBUTE_COUNT_LIMIT=16
export OTEL_SPAN_LINK_COUNT_LIMIT=32
export OTEL_LINK_ATTRIBUTE_COUNT_LIMIT=16

# Enable gzip compression on OTLP exports
export OTEL_EXPORTER_OTLP_COMPRESSION=gzip
```

Do the worst-case byte math with these limits: `64 span attrs x 4 KiB` (256 KiB) + `16 events x 16 attrs x 4 KiB` (1 MiB theoretical max, typically < 80 KiB in practice). Even a pathological error span stays comfortably below a 4 MiB transport cap.

### Programmatic `SpanLimits` in Python, Go, and Node.js

When teams initialize `TracerProvider` in code, enforce explicit `SpanLimits` as your service baseline:

#### Python (`opentelemetry-sdk`)

```python
from opentelemetry import trace
from opentelemetry.sdk.resources import Resource
from opentelemetry.sdk.trace import SpanLimits, TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter

span_limits = SpanLimits(
    max_attribute_length=4096,       # Applies to span events and links as well
    max_span_attribute_length=4096,  # Applies to span attributes
    max_span_attributes=64,
    max_events=16,
    max_event_attributes=16,
    max_links=32,
    max_link_attributes=16,
)

provider = TracerProvider(
    resource=Resource.create({"service.name": "checkout-worker"}),
    span_limits=span_limits,
)
provider.add_span_processor(BatchSpanProcessor(OTLPSpanExporter()))
trace.set_tracer_provider(provider)
```

#### Go (`go.opentelemetry.io/otel/sdk/trace`)

```go
package telemetry

import (
	"context"

	"go.opentelemetry.io/otel"
	"go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracehttp"
	"go.opentelemetry.io/otel/sdk/resource"
	sdktrace "go.opentelemetry.io/otel/sdk/trace"
	semconv "go.opentelemetry.io/otel/semconv/v1.30.0"
)

func InitTracerProvider(ctx context.Context) (*sdktrace.TracerProvider, error) {
	exporter, err := otlptracehttp.New(ctx, otlptracehttp.WithCompression(otlptracehttp.GzipCompression))
	if err != nil {
		return nil, err
	}

	limits := sdktrace.NewSpanLimits()
	limits.AttributeValueLengthLimit = 4096
	limits.AttributeCountLimit = 64
	limits.EventCountLimit = 16
	limits.AttributePerEventCountLimit = 16
	limits.LinkCountLimit = 32
	limits.AttributePerLinkCountLimit = 16

	res, err := resource.New(ctx,
		resource.WithAttributes(semconv.ServiceName("checkout-worker")),
	)
	if err != nil {
		return nil, err
	}

	tp := sdktrace.NewTracerProvider(
		sdktrace.WithResource(res),
		sdktrace.WithRawSpanLimits(limits),
		sdktrace.WithBatcher(exporter),
	)
	otel.SetTracerProvider(tp)
	return tp, nil
}
```

#### Node.js / TypeScript (`@opentelemetry/sdk-trace-node`)

```typescript
import { NodeTracerProvider } from '@opentelemetry/sdk-trace-node';
import { BatchSpanProcessor } from '@opentelemetry/sdk-trace-base';
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-http';
import { CompressionAlgorithm } from '@opentelemetry/otlp-exporter-base';
import { resourceFromAttributes } from '@opentelemetry/resources';
import { ATTR_SERVICE_NAME } from '@opentelemetry/semantic-conventions';

const exporter = new OTLPTraceExporter({
  compression: CompressionAlgorithm.GZIP,
});

const provider = new NodeTracerProvider({
  resource: resourceFromAttributes({
    [ATTR_SERVICE_NAME]: 'checkout-worker',
  }),
  spanLimits: {
    attributeValueLengthLimit: 4096,
    attributeCountLimit: 64,
    eventCountLimit: 16,
    attributePerEventCountLimit: 16,
    linkCountLimit: 32,
    attributePerLinkCountLimit: 16,
  },
  spanProcessors: [new BatchSpanProcessor(exporter)],
});

provider.register();
```

### Move Multi-Megabyte Payloads Out of Span Attributes (Claim-Check Pattern)

Sometimes you genuinely need the full 6 MiB LLM prompt or raw reconciliation payload for debugging. Putting it inside a span attribute is the wrong storage tier. Use the **claim-check pattern**: write the large blob to object storage (S3, GCS, R2, or MinIO) with a short retention lifecycle, and attach compact metadata pointers to the span:

```python
import hashlib
from opentelemetry import trace

INLINE_LIMIT_BYTES = 2048


def attach_bounded_payload(span: trace.Span, key: str, raw_payload: str, upload_fn) -> None:
    encoded = raw_payload.encode("utf-8")
    digest = hashlib.sha256(encoded).hexdigest()
    span.set_attribute(f"{key}.size_bytes", len(encoded))
    span.set_attribute(f"{key}.sha256", digest)

    if len(encoded) <= INLINE_LIMIT_BYTES:
        span.set_attribute(key, raw_payload)
        return

    # Offload full payload to object storage and keep only a small preview + URI on the span
    uri = upload_fn(f"trace-payloads/{digest}.json", encoded)
    span.set_attribute(f"{key}.storage_uri", uri)
    span.set_attribute(f"{key}.preview", raw_payload[:512] + " ...[offloaded]")
```

Your trace remains fast, searchable, and under 2 KiB, while engineers investigating an incident can click or fetch the exact `storage_uri` by SHA-256 digest.

## Layer 2: Truncate, Clean, and Isolate Poison Spans in OpenTelemetry Collector `v0.166.0`

You will not always control every SDK binary in your fleet (vendor appliances, legacy services, or a newly deployed microservice that forgot `OTEL_ATTRIBUTE_VALUE_LENGTH_LIMIT`). Put a defensive pipeline in your OpenTelemetry Collector (`v0.166.0`) with three complementary safeguards:

1. **`transform` processor (OTTL):**
   - `delete_matching_keys(span.attributes, "^(http\\.(request|response)\\.body|app\\..*\\.raw_payload)$")` strips known raw-body attributes outright.
   - `truncate_all(span.attributes, 4096, true, " ...[truncated]")` (verified in [`func_truncate_all.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_truncate_all.go)) truncates every string span attribute to at most 4,096 bytes on a valid UTF-8 boundary, including the marker inside the budget.
   - `truncate_all(spanevent.attributes, 4096, true, " ...[truncated]")` bounds huge `exception.stacktrace` or event payload strings.
   - `limit(span.attributes, 64, [...])` caps total attribute count while preserving essential debugging keys.
   - `set(span.events, nil) where Len(span.events) > 64` (verified via `SetPSliceValue` in `v0.166.0`) clears pathological event storms after recording the original event count in `span.attributes["telemetry.events_cleared_count"]`.
2. **`filter` processor:** Drops verbose debug span events (such as `debug.payload`) while leaving the parent span and its trace timing intact.
3. **Exporter `sending_queue.batch` with `sizer: bytes` and `max_size`:**
   - This is the hidden superpower of OpenTelemetry Collector `v0.166.0`. Look at [`exporter/exporterhelper/internal/queuebatch/traces_batch.go`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queuebatch/traces_batch.go) and `partition_batcher.go`:
   - When `sending_queue.batch` uses `sizer: bytes` with `max_size: 3145728` (3 MiB, safely under a 4 MiB backend limit), `extractScopeSpans` measures **each individual span** against `maxSpanSize`.
   - If one single span still exceeds 3 MiB even after OTTL truncation, Collector `v0.166.0` **drops only that single span** (logging `"Failed to split request."` with error `"single span exceeds the max size limit, dropping items: 1"`) and **still exports every healthy sibling span** in the queue!

> **Important `v0.166.0` Pipeline Note:** Do **not** add the standalone `batch` processor to the same pipeline where `sending_queue.batch` is enabled. Collector `v0.166.0` explicitly warns at startup against running both in the same pipeline, and the `batch` processor only splits by span count (`send_batch_max_size`), not by bytes. Also note that in `v0.166.0`, the canonical exporter component types are `otlp_http` (replacing deprecated `otlphttp`) and `otlp_grpc` (replacing deprecated `otlp`).

### Complete Collector `v0.166.0` Configuration (Sending Clean Traces to OneUptime)

[OneUptime's OTLP endpoint](https://oneuptime.com/docs/en/telemetry/open-telemetry) (`https://oneuptime.com/otlp`) accepts up to **4 MB per request** over OTLP/HTTP (and 4 MB per message over OTLP/gRPC) and returns a permanent `HTTP 413` if a request exceeds that ceiling. Setting Collector `sending_queue.batch.max_size` to `3145728` (3 MiB uncompressed protobuf) leaves comfortable headroom for headers and serialization overhead so batches never hit `413`.

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
        # Accept slightly larger spans into the Collector ONLY so OTTL can truncate
        # them cleanly before exporting downstream to a 4 MB backend.
        max_recv_msg_size_mib: 16
      http:
        endpoint: 0.0.0.0:4318
        # Enforced on both compressed and decompressed request bodies (default 20 MiB).
        max_request_body_size: 16777216

processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 1536
    spike_limit_mib: 384

  # Drop noisy debug span events while keeping the parent span intact.
  filter/drop_noisy_events:
    error_mode: ignore
    trace_conditions:
      - spanevent.name == "debug.payload"

  # Layer 2 safety net: shrink oversized span & event attributes before batching.
  transform/bound_spans:
    error_mode: ignore
    trace_statements:
      - context: span
        statements:
          # Remove raw HTTP/application body blobs that never belong on spans
          - delete_matching_keys(span.attributes, "^(http\\.(request|response)\\.body|app\\..*\\.raw_payload)$")
          # Truncate every string span attribute to 4 KiB (UTF-8 safe, marker included in limit)
          - truncate_all(span.attributes, 4096, true, " ...[truncated]")
          # Cap total span attributes while preserving core routing and error keys
          - limit(span.attributes, 64, ["http.request.method", "http.route", "http.response.status_code", "url.path", "db.system.name", "error.type"])
          # Clear runaway span event floods while preserving a breadcrumb count
          - set(span.attributes["telemetry.events_cleared_count"], Len(span.events)) where Len(span.events) > 64
          - set(span.events, nil) where Len(span.events) > 64

      - context: spanevent
        statements:
          # Truncate oversized stack traces and event payload strings
          - truncate_all(spanevent.attributes, 4096, true, " ...[truncated]")
          - limit(spanevent.attributes, 16, ["exception.type", "exception.message", "exception.stacktrace"])

exporters:
  # Canonical v0.166.0 exporter type is otlp_http (deprecated alias: otlphttp)
  otlp_http/oneuptime:
    endpoint: "https://oneuptime.com/otlp"
    compression: gzip
    headers:
      x-oneuptime-token: "${env:ONEUPTIME_INGESTION_TOKEN}"
    retry_on_failure:
      enabled: true
      initial_interval: 5s
      max_interval: 30s
      max_elapsed_time: 300s
    sending_queue:
      enabled: true
      num_consumers: 10
      sizer: bytes
      # 64 MiB in-memory queue capacity (must be >= batch.min_size when sizers match)
      queue_size: 67108864
      batch:
        flush_timeout: 200ms
        sizer: bytes
        # Target ~512 KiB batches; hard cap at 3 MiB uncompressed (< OneUptime 4 MB limit).
        # Any single span > 3 MiB is isolated and dropped without harming sibling spans.
        min_size: 524288
        max_size: 3145728

service:
  telemetry:
    metrics:
      level: detailed
  pipelines:
    traces:
      receivers: [otlp]
      # Do NOT add the standalone batch processor when sending_queue.batch is enabled
      processors: [memory_limiter, filter/drop_noisy_events, transform/bound_spans]
      exporters: [otlp_http/oneuptime]
```

## Layer 3: Align Receiver, Proxy, and Backend Limits Without Moving the Problem

When tuning transport limits across hops, remember the **funnel rule**:

- **Collector receiver limits MAY be slightly higher than downstream backend limits ONLY when your Collector actively shrinks spans** (via `transform/bound_spans` and `sending_queue.batch` with `sizer: bytes`). That lets a 6 MiB accidental span enter the Collector, get truncated down to 40 KiB, and arrive safely at OneUptime instead of failing in an SDK retry loop.
- **Reverse proxies in front of your Collector** (NGINX `client_max_body_size`, Envoy `per_connection_buffer_limit_bytes`, AWS ALB) must match or exceed the compressed size of batches you expect the Collector to accept. For end-to-end proxy alignment, see our post on [fixing OTLP/HTTP 413 errors across SDK batches, reverse proxies, and backend limits](https://oneuptime.com/blog/post/2026-11-19-otlp-http-hits-413-payload-too-large-align-sdk-batches-reverse-proxies-and-backend-limits/view).
- **Never raise Collector receiver limits to 64 MiB without a `memory_limiter` and OTTL truncation**, or one burst of giant spans will OOM-kill your Collector pods instead of failing fast.
- **Distinguish one giant span from a giant trace:** If your individual spans are tiny (1-2 KiB) but a single trace has 30,000 spans that crashes UI rendering, read our guide on [splitting mega traces into linked bounded traces](https://oneuptime.com/blog/post/2026-09-28-split-mega-traces-into-linked-bounded-traces/view).

## End-to-End Verification Checklist

Before closing the incident, verify all four behaviors in staging or production:

1. **Confirm SDK `SpanLimits` are active at startup:** Inspect an exported span from a deliberately large synthetic test (for example, a 50 KiB string attribute and a 50 KiB `exception.stacktrace` event). Verify **both** are truncated to `4096` bytes.
2. **Verify Collector OTTL truncation on an unbounded client:** Send a 6 MiB test span with `SpanLimits` disabled to your Collector's `otlp` receiver. Confirm the span arrives in [OneUptime Traces](https://oneuptime.com/docs/en/telemetry/open-telemetry) with `...[truncated]` on the large attributes and zero `HTTP 413` logs.
3. **Verify poison-pill isolation:** Send a batch containing 10 normal spans plus 1 un-truncatable span exceeding `sending_queue.batch.max_size` (for example, an oversized span name or resource if testing the last-resort circuit breaker). Confirm the Collector logs `Failed to split request.` with error `single span exceeds the max size limit, dropping items: 1` while **all 10 healthy sibling spans** arrive cleanly in OneUptime.
4. **Watch Collector metrics return to baseline:** Confirm `otelcol_exporter_send_failed_spans` and `otelcol_receiver_refused_spans` drop to `0` (with `_total` appended only if `without_type_suffix: false`), and `otelcol_exporter_queue_batch_send_size_bytes_bucket` p99 stays well below `3 MiB`.

## Summary

Once a single span exceeds your OTLP receiver, proxy, or backend size cap, reducing `OTEL_BSP_MAX_EXPORT_BATCH_SIZE` all the way to `1` cannot fix the rejection, and `gzip` compression will not bypass post-decompression checks.

Treat span size as an explicit byte budget across three layers:
- **Layer 1 (SDK):** Set `OTEL_ATTRIBUTE_VALUE_LENGTH_LIMIT` (not just `OTEL_SPAN_ATTRIBUTE_VALUE_LENGTH_LIMIT`!) and `OTEL_SPAN_EVENT_COUNT_LIMIT` across every service, and offload multi-megabyte SQL, LLM, or HTTP payloads to object storage with a URI and SHA-256 reference.
- **Layer 2 (Collector `v0.166.0`):** Use `transform` OTTL `truncate_all`, `limit`, and `delete_matching_keys` to shrink rogue spans, paired with `sending_queue.batch` (`sizer: bytes`, `max_size: 3145728`) so any residual poison-pill span is isolated and dropped without killing healthy sibling spans.
- **Layer 3 (Transport & Backend):** Keep your Collector exporter's byte cap safely under your backend's ingest limit (such as OneUptime's 4 MB `/otlp` ceiling) and monitor `otelcol_exporter_send_failed_spans` and `otelcol_exporter_queue_batch_send_size_bytes` so regressions surface immediately.
