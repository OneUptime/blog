# How to Detect Dropped Span Links When Batch Size Exceeds the SDK Link Limit

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Distributed Tracing, Span Links, Tracing, Observability

Description: Detect silent OpenTelemetry span link truncation above the 128-link SDK limit using dropped_links_count, OTTL, Collector metrics, and safe chunking.

Your Kafka or SQS consumer pulls a 200-message batch, links every message's producer `SpanContext` onto the batch processing span, and finishes with zero errors. Later, an incident hits message #14 in that batch. You open the consumer trace to jump back to the upstream order trace, and the link is simply gone. No exception fired, no warning appeared in application logs, and the span exported cleanly with 128 links.

By default, every OpenTelemetry SDK enforces a `LinkCountLimit` of **128 links per span** ([OpenTelemetry Trace SDK Specification v1.63.0](https://github.com/open-telemetry/opentelemetry-specification/blob/v1.63.0/specification/trace/sdk.md#span-limits)). The moment a batch consumer polls 129 or more messages onto a single span - a routine configuration for Kafka (`max.poll.records=500`), Pulsar, or Kinesis workers - the SDK silently truncates the links list to 128 and increments a single scalar counter on the OTLP protobuf message: `dropped_links_count`.

Most trace backends ingest `dropped_links_count` without surfacing it in trace search filters or dashboards, and several SDKs emit no log warning at all when links are dropped. This guide shows how link truncation actually behaves across five major OpenTelemetry SDKs (including a surprise eviction-order mismatch between them), how to turn `dropped_links_count` into searchable span attributes and alertable metrics in the OpenTelemetry Collector, and how to fix oversized link batches without triggering 4 MiB OTLP/gRPC payload rejections.

## Why Dropped Span Links Stay Invisible

When an OpenTelemetry SDK enforces `LinkCountLimit` (configured via `OTEL_SPAN_LINK_COUNT_LIMIT`, default `128`), it records the overflow in the OTLP wire format defined in [`opentelemetry/proto/trace/v1/trace.proto` (v1.12.0)](https://github.com/open-telemetry/opentelemetry-proto/blob/v1.12.0/opentelemetry/proto/trace/v1/trace.proto):

```protobuf
message Span {
  // ...
  // Field 13: surviving links (capped at LinkCountLimit, default 128)
  repeated Link links = 13;

  // Field 14: number of links discarded after enforcing the limit
  uint32 dropped_links_count = 14;

  message Link {
    bytes trace_id = 1;
    bytes span_id = 2;
    string trace_state = 3;
    repeated opentelemetry.proto.common.v1.KeyValue attributes = 4;
    // Field 5: attributes dropped on THIS link above AttributePerLinkCountLimit
    uint32 dropped_attributes_count = 5;
    fixed32 flags = 6;
  }
}
```

Three gaps combine to make link loss silent in production:

1. **SDK drop logs are inconsistent or absent.** Even though the Trace SDK specification states that an SDK *SHOULD* log once per span when discarding a link, the Python (`v1.46.0`), Java (`v1.68.0`), and .NET (`core-1.21.0`) implementations emit no log line when links overflow. Node.js (`v3.1.2`) logs at `diag.debug` only on `span.addLink()`, and logs nothing when links are truncated inside the span constructor.
2. **`dropped_links_count` is a protobuf scalar, not a span attribute.** Most tracing UIs index `span.attributes` for search and filtering, not top-level protobuf metadata fields. Unless you copy `dropped_links_count` into a span attribute or convert it into a metric in your Collector, you cannot query `otel.links.truncated = true` during an incident.
3. **Batch size drifts independently of telemetry config.** An engineer tunes Kafka `max.poll.records` from `100` to `250` for throughput during a traffic spike, unknowingly crossing the `128` threshold. Every batch continues processing normally while 122 producer links disappear from every consumer span.

```mermaid
flowchart TD
    A["Batch Consumer Polls 200 Messages"] --> B["Create CONSUMER Span with 200 Links"]
    B --> C{"SDK LinkCountLimit (Default: 128)"}
    C -->|"128 Links Kept"| D["Span.links (len = 128)"]
    C -->|"72 Links Discarded"| E["Span.dropped_links_count = 72"]
    D --> F["OTLP Export (trace.proto fields 13 & 14)"]
    E --> F
    F --> G["OpenTelemetry Collector v0.166.0"]
    G --> H["transform Processor: Tag otel.links.truncated=true & dropped_count=72"]
    G --> I["count Connector: Increment otel.span.dropped_links.spans"]
    G --> J["signal_to_metrics Connector: Sum otel.span.dropped_links (+72)"]
    H --> K["OneUptime Trace Explorer (Filterable Attribute)"]
    I --> L["delta_to_cumulative Processor"]
    J --> L
    L --> M["OneUptime Metrics Monitor / Prometheus Alert"]
```

## OTLP Protobuf and OTTL Field Reference

Before writing Collector rules, confirm the exact field numbers in `opentelemetry-proto` (`v1.12.0`) and their corresponding OpenTelemetry Transformation Language (OTTL) paths in `opentelemetry-collector-contrib` (`v0.166.0`, [`pkg/ottl/contexts/ottlspan/README.md`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/ottlspan/README.md)):

| Concept | OTLP `trace.proto` (v1.12.0) | OTTL Expression (v0.166.0) | OTTL Type | Default SDK Limit |
| :--- | :--- | :--- | :--- | :--- |
| Surviving span links | `Span.links` (field `13`) | `span.links` | `ptrace.SpanLinkSlice` | `128` (`OTEL_SPAN_LINK_COUNT_LIMIT`) |
| Count of surviving links | `len(Span.links)` | `Len(span.links)` | `int64` | `<= 128` by default |
| Dropped span links | `Span.dropped_links_count` (field `14`) | `span.dropped_links_count` | `int64` (read/write) | `0` when below limit |
| Total attempted links | `len(links) + dropped_links_count` | `Len(span.links) + span.dropped_links_count` | `int64` | Unbounded input |
| Dropped attributes on a link | `Span.Link.dropped_attributes_count` (field `5`) | Not exposed in `transform` / `count` / `signal_to_metrics` (inspect in SDK) | `uint32` (proto) | `128` (`OTEL_LINK_ATTRIBUTE_COUNT_LIMIT`) |
| Dropped span events (distinct) | `Span.dropped_events_count` (field `12`) | `span.dropped_events_count` | `int64` | `128` (`OTEL_SPAN_EVENT_COUNT_LIMIT`) |

Notice two easy traps in the table above:

- Field `12` in `trace.proto` is `dropped_events_count`, while `dropped_links_count` is field `14`.
- OTTL in `v0.166.0` exposes `span.dropped_links_count` and supports `Len(span.links)` on `ptrace.SpanLinkSlice` (`pkg/ottl/ottlfuncs/func_len.go`), so `Len(span.links) + span.dropped_links_count` reconstructs the exact original batch link count directly inside the Collector. However, although `v0.166.0` introduces an experimental `xspanlink` (`ottlspanlink`) module, `transform` (`trace_statements` support `resource`, `scope`, `span`, and `spanevent`), `count`, and `signal_to_metrics` do not yet wire a `spanlink` context for inspecting `Link.dropped_attributes_count` per link - we cover how to catch link-attribute truncation in-process later in this post.

## How Each OpenTelemetry SDK Drops Links (Pinned Source Comparison)

The OpenTelemetry specification defines the default limit (`128`), but **leaves eviction order unspecified**. Inspecting the pinned upstream source code of the five most widely deployed SDKs reveals major behavioral differences in which messages disappear from a truncated batch, where truncation runs, and whether environment variables are even honored.

| SDK (Pinned Release) | Enforcement Point | Eviction Policy (200 Links, Limit 128) | Env Var Support | SDK Drop Log | In-Process Inspection API |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Python** (`opentelemetry-python v1.46.0`) | `BoundedList` (`deque(maxlen=128)`) at span start and `add_link()` | **Drops oldest** (drops indices `0..71`, keeps `72..199`) | Reads `OTEL_SPAN_LINK_COUNT_LIMIT` and `OTEL_LINK_ATTRIBUTE_COUNT_LIMIT` | None | `span.dropped_links` on `ReadableSpan` |
| **Node.js / JS** (`opentelemetry-js v3.1.2`) | `SpanImpl` constructor slice and `addLink()` / `addLinks()` (`shift()`) | **Drops oldest** (drops indices `0..71`, keeps `72..199`) | `@opentelemetry/sdk-node` reads both env vars; bare `@opentelemetry/sdk-trace` `TracerProvider` defaults to `128` unless passed `spanLimits` | `diag.debug("Dropping extra links.")` once in `addLink()`; none in constructor | `span.droppedLinksCount` on `ReadableSpan` |
| **Go** (`opentelemetry-go v1.48.0`) | `evictedQueue[Link]` at `Start(..., WithLinks(...))` and `AddLink()` | **Drops oldest** (drops indices `0..71`, keeps `72..199`) | `NewTracerProvider()` calls `NewSpanLimits()` which reads both env vars automatically | `global.Warn("limit reached: dropping trace trace.Link")` once per span | `span.DroppedLinks()` on `sdktrace.ReadOnlySpan` |
| **Java** (`opentelemetry-java v1.68.0`) | `SdkSpanBuilder.addLink()` and `SdkSpan.addLink()` stop appending at cap | **Drops newest** (keeps indices `0..127`, drops `128..199`) | Autoconfigure reads `OTEL_SPAN_LINK_COUNT_LIMIT` (`otel.span.link.count.limit`); `otel.link.attribute.count.limit` is not parsed separately in `TracerProviderConfiguration` | None | `spanData.getTotalRecordedLinks() - spanData.getLinks().size()` |
| **.NET** (`opentelemetry-dotnet core-1.21.0`) | **At OTLP serialization time** in `ProtobufOtlpTraceSerializer.WriteSpanLinks` (`Activity` itself has no cap) | **Drops newest** at export (keeps indices `0..127`, drops `128..199`) | `SdkLimitOptions` reads `OTEL_SPAN_LINK_COUNT_LIMIT` and `OTEL_LINK_ATTRIBUTE_COUNT_LIMIT` via `IConfiguration` / env | None | `activity.EnumerateLinks()` holds all 200 links in memory prior to export |

Three implementation quirks in that matrix catch teams off guard during production debugging:

1. **Opposite eviction order across languages.** In Python, Node.js, and Go, a 200-message batch drops the *first 72 messages* (oldest offsets) and preserves the tail (`72..199`). In Java and .NET, the exact same 200-message batch preserves the head (`0..127`) and drops the *last 72 messages*. If a polyglot pipeline hands batches between a Java consumer and a Python consumer, the missing trace links come from opposite ends of the Kafka offset range.
2. **Bare `@opentelemetry/sdk-trace` in JS v3.x ignores env vars.** In `opentelemetry-js v3.1.2`, `TracerProvider` sets `linkCountLimit: options.spanLimits?.linkCountLimit ?? 128` without reading `process.env`. Only `@opentelemetry/sdk-node` (`createSpanLimitsFromEnv()`) parses `OTEL_SPAN_LINK_COUNT_LIMIT`. Setting the environment variable on a container that constructs `TracerProvider` directly has no effect unless you pass `spanLimits` explicitly.
3. **.NET buffers unbounded links until OTLP export.** `System.Diagnostics.Activity` does not enforce `128`. A 10,000-message batch stays fully allocated in managed memory until `ProtobufOtlpTraceSerializer.WriteSpanLinks` serializes the first 128 links and writes `9872` into `Span_Dropped_Links_Count` (field `14`). If you write a custom `BaseProcessor<Activity>` expecting `Activity.Links` to already be truncated, you will see all 10,000 links in `OnEnd` - which also means you can count them directly before export.

## Live Reproduction: Watching 72 Links Disappear Silently

Before deploying Collector detection rules, reproduce the exact failure locally with a 200-message batch consumer span.

### Python (`opentelemetry-sdk==1.46.0`)

```python
import json
from opentelemetry.trace import Link, SpanContext, SpanKind, TraceFlags
from opentelemetry.sdk.resources import Resource
from opentelemetry.sdk.trace import SpanProcessor, TracerProvider
from opentelemetry.sdk.trace.export import SimpleSpanProcessor
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter


class InspectProcessor(SpanProcessor):
    def on_end(self, span):
        first_idx = span.links[0].attributes.get("messaging.message.index") if span.links else None
        last_idx = span.links[-1].attributes.get("messaging.message.index") if span.links else None
        print(json.dumps({
            "name": span.name,
            "recorded_links": len(span.links),
            "dropped_links": span.dropped_links,
            "first_surviving_index": first_idx,
            "last_surviving_index": last_idx,
        }))


provider = TracerProvider(
    resource=Resource.create({
        "service.name": "order-batch-consumer",
        "deployment.environment.name": "staging",
    })
)
provider.add_span_processor(InspectProcessor())
provider.add_span_processor(
    SimpleSpanProcessor(OTLPSpanExporter(endpoint="http://127.0.0.1:4318/v1/traces"))
)
tracer = provider.get_tracer("order-consumer", "1.0.0")

links_200 = [
    Link(
        SpanContext(
            trace_id=0x10000000000000000000000000000000 + i + 1,
            span_id=0x2000000000000000 + i + 1,
            is_remote=True,
            trace_flags=TraceFlags(TraceFlags.SAMPLED),
        ),
        {"messaging.message.index": i},
    )
    for i in range(200)
]

with tracer.start_as_current_span(
    "orders.process",
    kind=SpanKind.CONSUMER,
    links=links_200,
    attributes={
        "messaging.system": "kafka",
        "messaging.destination.name": "orders.created",
        "messaging.operation.name": "process",
        "messaging.batch.message_count": 200,
    },
):
    pass

provider.shutdown()
```

Running this script against `opentelemetry-sdk==1.46.0` prints **no SDK warning at all** and outputs:

```text
{"name": "orders.process", "recorded_links": 128, "dropped_links": 72, "first_surviving_index": 72, "last_surviving_index": 199}
```

Messages `0` through `71` are gone before the span ever reaches the wire.

### Node.js (`@opentelemetry/sdk-trace@3.1.2`)

In OpenTelemetry JS `v3.1.2`, both passing `links` to `startSpan()` and calling `span.addLink()` inside a consumer loop enforce the same 128-link cap and drop the oldest entries:

```javascript
import { SpanKind, TraceFlags } from '@opentelemetry/api';
import { TracerProvider, SimpleSpanProcessor } from '@opentelemetry/sdk-trace';
import { resourceFromAttributes } from '@opentelemetry/resources';
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-http';

const exporter = new OTLPTraceExporter({
  url: 'http://127.0.0.1:4318/v1/traces',
});

const inspectProcessor = {
  onStart() {},
  onEnd(span) {
    console.log(JSON.stringify({
      name: span.name,
      recordedLinks: span.links.length,
      droppedLinksCount: span.droppedLinksCount,
      firstSurvivingIndex: span.links[0]?.attributes?.['messaging.message.index'],
      lastSurvivingIndex: span.links[span.links.length - 1]?.attributes?.['messaging.message.index'],
    }));
  },
  shutdown: async () => {},
  forceFlush: async () => {},
};

const provider = new TracerProvider({
  resource: resourceFromAttributes({
    'service.name': 'payment-batch-worker',
    'deployment.environment.name': 'staging',
  }),
  spanProcessors: [inspectProcessor, new SimpleSpanProcessor({ exporter })],
});

const tracer = provider.getTracer('payment-worker', '1.0.0');
const links200 = Array.from({ length: 200 }, (_, i) => ({
  context: {
    traceId: (i + 1).toString(16).padStart(32, 'a'),
    spanId: (i + 1).toString(16).padStart(16, 'b'),
    traceFlags: TraceFlags.SAMPLED,
    isRemote: true,
  },
  attributes: { 'messaging.message.index': i },
}));

const span = tracer.startSpan('payments.process', {
  kind: SpanKind.CONSUMER,
  links: links200,
  attributes: {
    'messaging.system': 'kafka',
    'messaging.destination.name': 'payments.events',
    'messaging.operation.name': 'process',
    'messaging.batch.message_count': 200,
  },
});
span.end();

await provider.shutdown();
```

Output verified on `@opentelemetry/sdk-trace@3.1.2`:

```text
{"name":"payments.process","recordedLinks":128,"droppedLinksCount":72,"firstSurvivingIndex":72,"lastSurvivingIndex":199}
```

## Collector Detection Pipeline: Tag Traces and Emit Alertable Metrics

You do not need to redeploy every microservice to detect link truncation across your fleet. Every compliant SDK populates `Span.dropped_links_count` on OTLP export, so a single OpenTelemetry Collector tier catches link drops for Python, Node.js, Go, Java, and .NET simultaneously.

The detection pipeline below (validated and live-tested against `otel/opentelemetry-collector-contrib:0.166.0`) performs three jobs:

1. **`transform/tag_dropped_links` ([Transform Processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md))**: Whenever `span.dropped_links_count > 0`, promotes the scalar into four searchable span attributes (`otel.links.truncated`, `otel.links.dropped_count`, `otel.links.recorded_count`, and `otel.links.attempted_count`). Untruncated spans are left untouched so you pay zero attribute overhead on healthy traffic.
2. **`count` connector ([Count Connector](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/countconnector/README.md))**: Increments `otel.span.dropped_links.spans` by `1` for every span with `span.dropped_links_count > 0`, sliced by low-cardinality messaging attributes (`messaging.system`, `messaging.destination.name`, `messaging.operation.name`).
3. **`signal_to_metrics` connector ([Signal to Metrics Connector](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/signaltometricsconnector/README.md))**: Sums the actual `span.dropped_links_count` value into `otel.span.dropped_links`, telling you *how many* links are being lost per span (dropping 2 links occasionally is very different from dropping 372 links on every batch).

```mermaid
sequenceDiagram
    participant SDK as Batch Consumer SDK (200 links)
    participant T as Collector: transform/tag_dropped_links
    participant C as Collector: count & signal_to_metrics
    participant D as Collector: delta_to_cumulative
    participant OU as OneUptime OTLP (/otlp) & Prometheus

    SDK->>T: OTLP Span (len(links)=128, dropped_links_count=72)
    T->>T: Where span.dropped_links_count > 0, stamp otel.links.* attrs
    T->>OU: Export tagged Span via otlp_http/oneuptime
    T->>C: Fan-out Span to count & signal_to_metrics
    C->>D: Delta Sums: dropped_links.spans (+1), dropped_links (+72)
    D->>OU: Cumulative Counters via otlp_http/oneuptime & /metrics
    OU->>OU: Metrics Monitor alerts on rate > 0, engineer filters otel.links.truncated=true
```

### Complete Collector Configuration (`otelcol-contrib v0.166.0`)

Note two `v0.166.0` configuration details that break older configs if copied blindly:

- The canonical exporter name for OTLP/HTTP is `otlp_http`, and the canonical connector name for Signal to Metrics is `signal_to_metrics` (`signaltometrics` is deprecated).
- Both `count` and `signal_to_metrics` emit **delta temporality** monotonic sums. Inserting `delta_to_cumulative` in the derived metrics pipeline converts them into cumulative counters so Prometheus scraping and PromQL `increase()`/`rate()` queries work cleanly alongside OTLP export.
- On the `prometheus` exporter in `v0.166.0`, `resource_to_telemetry_conversion` is disabled by default via feature gate; use `resource_constant_labels` instead to promote `service.name` and `deployment.environment.name` into Prometheus labels, and set `without_scope_info: true` to omit empty `otel_scope_*` labels.

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 512

  transform/tag_dropped_links:
    error_mode: ignore
    trace_statements:
      - set(span.attributes["otel.links.truncated"], true) where span.dropped_links_count > 0
      - set(span.attributes["otel.links.dropped_count"], span.dropped_links_count) where span.dropped_links_count > 0
      - set(span.attributes["otel.links.recorded_count"], Len(span.links)) where span.dropped_links_count > 0
      - set(span.attributes["otel.links.attempted_count"], Len(span.links) + span.dropped_links_count) where span.dropped_links_count > 0

  delta_to_cumulative:
    max_stale: 5m

  batch:
    send_batch_size: 512
    timeout: 5s

connectors:
  count:
    spans:
      otel.span.dropped_links.spans:
        description: "Number of spans that dropped one or more span links due to SDK link limits"
        conditions:
          - 'span.dropped_links_count > 0'
        attributes:
          - key: messaging.system
            default_value: "unknown"
          - key: messaging.destination.name
            default_value: "unknown"
          - key: messaging.operation.name
            default_value: "unknown"

  signal_to_metrics:
    spans:
      - name: otel.span.dropped_links
        description: "Total number of span links dropped due to SDK link limits"
        conditions:
          - 'span.dropped_links_count > 0'
        attributes:
          - key: messaging.system
            default_value: "unknown"
          - key: messaging.destination.name
            default_value: "unknown"
          - key: messaging.operation.name
            default_value: "unknown"
        sum:
          value: span.dropped_links_count
          monotonic: true

exporters:
  otlp_http/oneuptime:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: ${env:ONEUPTIME_TOKEN}
    compression: gzip

  prometheus:
    endpoint: 0.0.0.0:8889
    without_scope_info: true
    resource_constant_labels:
      included:
        - "service.name"
        - "deployment.environment.name"

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, transform/tag_dropped_links, batch]
      exporters: [otlp_http/oneuptime, count, signal_to_metrics]
    metrics/dropped_links:
      receivers: [count, signal_to_metrics]
      processors: [memory_limiter, delta_to_cumulative, batch]
      exporters: [otlp_http/oneuptime, prometheus]
```

Validate the configuration before rolling it out:

```bash
ONEUPTIME_TOKEN=dummy docker run --rm \
  -e ONEUPTIME_TOKEN=dummy \
  -v "$PWD/collector-config.yaml:/etc/otelcol/config.yaml:ro" \
  otel/opentelemetry-collector-contrib:0.166.0 \
  validate --config=/etc/otelcol/config.yaml
```

### Verified Collector Output

Sending the Python (`order-batch-consumer`) and Node.js (`payment-batch-worker`) 200-link spans into this exact Collector pipeline produces the following tagged span in the `debug` exporter:

```text
    Name           : orders.process
    Kind           : Consumer
    DroppedAttributesCount: 0
    DroppedEventsCount: 0
    DroppedLinksCount: 72
Attributes:
     -> messaging.system: Str(kafka)
     -> messaging.destination.name: Str(orders.created)
     -> messaging.operation.name: Str(process)
     -> messaging.batch.message_count: Int(200)
     -> otel.links.truncated: Bool(true)
     -> otel.links.dropped_count: Int(72)
     -> otel.links.recorded_count: Int(128)
     -> otel.links.attempted_count: Int(200)
```

And scraping the Collector's `/metrics` endpoint shows both cumulative counters populated accurately (`2` truncated spans and `144` dropped links from the two 200-link spans in `payment-batch-worker`):

```text
# HELP otel_span_dropped_links_spans_total Number of spans that dropped one or more span links due to SDK link limits
# TYPE otel_span_dropped_links_spans_total counter
otel_span_dropped_links_spans_total{deployment_environment_name="staging",job="payment-batch-worker",messaging_destination_name="payments.events",messaging_operation_name="process",messaging_system="kafka",service_name="payment-batch-worker"} 2
# HELP otel_span_dropped_links_total Total number of span links dropped due to SDK link limits
# TYPE otel_span_dropped_links_total counter
otel_span_dropped_links_total{deployment_environment_name="staging",job="payment-batch-worker",messaging_destination_name="payments.events",messaging_operation_name="process",messaging_system="kafka",service_name="payment-batch-worker"} 144
```

> **Scaling note for multi-replica Collectors:** Both `count` and `delta_to_cumulative` hold in-memory state per Collector instance. If you run a horizontally scaled Collector Deployment behind a round-robin Service and export cumulative metrics to Prometheus, scrape every Collector pod separately and aggregate with `sum by (service_name, messaging_destination_name)` in PromQL. If you export directly via `otlp_http` to [OneUptime](https://oneuptime.com/docs/telemetry/open-telemetry), preserve each Collector's unique `service.instance.id` (note `signal_to_metrics` automatically stamps `signal_to_metrics.service.instance.id`) so streams obey the OpenTelemetry single-writer principle.

## Alerting in Prometheus and OneUptime

Once `otel.span.dropped_links.spans` and `otel.span.dropped_links` flow into Prometheus or OneUptime, configure two alert tiers: an early warning on any truncation and a high-severity alert when average dropped links per truncated span exceed a threshold.

The following ruleset was validated with `promtool check rules` on `quay.io/prometheus/prometheus:v3.16.0`:

```yaml
groups:
  - name: otel-dropped-span-links
    interval: 30s
    rules:
      - alert: OTelSpanLinksDropped
        expr: |
          sum by (service_name, messaging_system, messaging_destination_name) (
            increase(otel_span_dropped_links_total[5m])
          ) > 0
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "Span links truncated by SDK link limit in {{ $labels.service_name }}"
          description: "{{ $labels.service_name }} dropped {{ printf \"%.0f\" $value }} span links over the last 5m on {{ $labels.messaging_system }} destination {{ $labels.messaging_destination_name }}."

      - alert: OTelSpanLinkTruncationHighSeverity
        expr: |
          (
            sum by (service_name, messaging_destination_name) (
              rate(otel_span_dropped_links_total[5m])
            )
            /
            clamp_min(
              sum by (service_name, messaging_destination_name) (
                rate(otel_span_dropped_links_spans_total[5m])
              ),
              1e-9
            )
          ) > 50
          and
          sum by (service_name, messaging_destination_name) (
            increase(otel_span_dropped_links_spans_total[5m])
          ) >= 5
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Heavy span link truncation in {{ $labels.service_name }} (>50 dropped links/span)"
          description: "{{ $labels.service_name }} is dropping an average of {{ printf \"%.1f\" $value }} links per truncated span on {{ $labels.messaging_destination_name }}. Batch size likely exceeds OTEL_SPAN_LINK_COUNT_LIMIT (default 128)."
```

In **[OneUptime](https://oneuptime.com/docs/monitor/metrics-monitor)**, create a **Metrics Monitor** on the `otel.span.dropped_links` metric exported by `otlp_http/oneuptime`, grouped by `service.name` and `messaging.destination.name`, with an incident threshold of `> 0` over a 5-minute window. When the monitor fires, pivot directly into OneUptime's Trace Explorer and filter on `otel.links.truncated = true` to inspect `otel.links.attempted_count` vs `otel.links.recorded_count` on the exact offending consumer spans.

## Catching the Sneaky Companion: Dropped Attributes Inside Links

Even when `span.dropped_links_count == 0`, a span link can silently lose metadata if a single link carries more than `128` attributes (`OTEL_LINK_ATTRIBUTE_COUNT_LIMIT`, default `128`). On the wire, that overflow lands in `Span.Link.dropped_attributes_count` (field `5` of `message Link`), NOT in `Span.dropped_links_count`.

When our Python test attached 140 attributes to a single link, the Collector `debug` exporter showed:

```text
    Name           : orders.process.heavy_link
    DroppedAttributesCount: 0
    DroppedEventsCount: 0
    DroppedLinksCount: 0
Links:
SpanLink #0
     -> DroppedAttributesCount: 12
```

Because `transform`, `count`, and `signal_to_metrics` in `v0.166.0` do not yet wire OTTL's experimental `xspanlink` (`ottlspanlink`) context, catch link-attribute truncation (and add an in-process early warning for .NET before OTLP export) with a lightweight `SpanProcessor`:

### Python In-Process Guard (Links and Link Attributes)

```python
import logging
from opentelemetry.sdk.trace import ReadableSpan, SpanProcessor

logger = logging.getLogger("otel.link_audit")


class DroppedLinksAuditProcessor(SpanProcessor):
    def on_end(self, span: ReadableSpan) -> None:
        dropped_link_attrs = sum(link.dropped_attributes for link in span.links)
        if span.dropped_links > 0 or dropped_link_attrs > 0:
            logger.warning(
                "Span link truncation detected",
                extra={
                    "span_name": span.name,
                    "recorded_links": len(span.links),
                    "dropped_links": span.dropped_links,
                    "dropped_link_attributes": dropped_link_attrs,
                },
            )
```

### .NET In-Process Guard (Before OTLP Serialization Caps `Activity.Links`)

Remember that in `opentelemetry-dotnet core-1.21.0`, `Activity` keeps every link in memory until `ProtobufOtlpTraceSerializer` truncates it at export. Inspect `Activity.EnumerateLinks()` inside a `BaseProcessor<Activity>`:

```csharp
using System;
using System.Diagnostics;
using OpenTelemetry;

public sealed class DroppedLinksAuditProcessor : BaseProcessor<Activity>
{
    private readonly int _linkLimit;

    public DroppedLinksAuditProcessor(int? linkLimit = null)
    {
        var envVal = Environment.GetEnvironmentVariable("OTEL_SPAN_LINK_COUNT_LIMIT");
        _linkLimit = linkLimit ?? (int.TryParse(envVal, out var parsed) && parsed >= 0 ? parsed : 128);
    }

    public override void OnEnd(Activity activity)
    {
        int count = 0;
        foreach (ref readonly var _ in activity.EnumerateLinks())
        {
            count++;
        }

        if (count > _linkLimit)
        {
            activity.SetTag("otel.links.truncated", true);
            activity.SetTag("otel.links.attempted_count", count);
            activity.SetTag("otel.links.dropped_count", count - _linkLimit);
        }
    }
}
```

Register `DroppedLinksAuditProcessor` *before* `.AddOtlpExporter()` on your `TracerProviderBuilder` so `OnEnd` runs synchronously before the OTLP exporter queues and serializes the `Activity` into protobuf. That lets the processor attach `otel.links.*` tags directly on the `Activity` (while keeping in mind that `Activity` still holds all links in memory until export, unlike Python, Go, or Java).

## Why Raising `OTEL_SPAN_LINK_COUNT_LIMIT` Blindly Backfires

Once your alert fires, the instinctive fix is setting `OTEL_SPAN_LINK_COUNT_LIMIT=5000` across every consumer deployment. Before doing that, look at the wire-size math and trace-visualization impact.

### Measured OTLP Protobuf Wire Bytes per Link

We serialized real spans with `opentelemetry-exporter-otlp-proto-common==1.46.0` for two link shapes: bare links (`0` attributes) and typical Kafka links carrying 3 attributes (`messaging.kafka.offset`, `messaging.destination.partition.id`, and `messaging.message.id`):

| Links per Span | 0 Attrs/Link (Raw) | 0 Attrs/Link (Gzip) | 3 Kafka Attrs/Link (Raw) | 3 Kafka Attrs/Link (Gzip) | Max 3-Attr Spans per 4 MiB gRPC Message |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `1` | `501 B` (`35 B/link`) | `389 B` | `624 B` (`158 B/link`) | `451 B` | `6,721` |
| `100` | `3.9 KiB` | `0.8 KiB` | `15.9 KiB` | `1.5 KiB` | `257` |
| `128` (default) | `4.8 KiB` | `0.9 KiB` | `20.2 KiB` | `1.8 KiB` | `202` |
| `500` | `17.5 KiB` | `2.8 KiB` | `77.6 KiB` | `5.5 KiB` | `52` |
| `1,000` | `34.6 KiB` | `5.2 KiB` | `154.8 KiB` | `10.4 KiB` | `26` |
| `5,000` | `171.4 KiB` | `25.9 KiB` | `771.9 KiB` | `49.6 KiB` | `5` |
| `10,000` | `342.3 KiB` | `51.6 KiB` | `1,543.4 KiB` (`1.51 MiB`) | `98.6 KiB` | `2` |

Look closely at the rightmost column. **`grpc-go` enforces its default 4 MiB `MaxRecvMsgSize` limit on the decompressed protobuf payload**, not the gzipped wire size. With default `BatchSpanProcessor` batching (`OTEL_BSP_MAX_EXPORT_BATCH_SIZE=512`), even **27 spans** carrying 1,000 Kafka links (`154.8 KiB` each) exceed 4 MiB decompressed and trigger permanent OTLP/gRPC `RESOURCE_EXHAUSTED` drops! (If you have seen that failure mode, see our guide on [distinguishing OTLP ResourceExhausted throttling from oversized batch rejections](https://oneuptime.com/blog/post/2026-12-04-distinguish-otlp-resourceexhausted-throttling-vs-oversized-batch/view).)

Second, huge link counts break trace visualization even when they survive ingestion. As raised in [OpenTelemetry Specification Discussion #4130](https://github.com/open-telemetry/opentelemetry-specification/discussions/4130), spans with hundreds or thousands of links overwhelm trace graph renderers and cause inlining context explosion in backends that expand linked traces.

## Remediation Patterns That Preserve Every Link Safely

```mermaid
flowchart LR
    subgraph Bad["Anti-Pattern: Blind Limit Raise (OTEL_SPAN_LINK_COUNT_LIMIT=1000)"]
        B1["500-Message Batch"] --> B2["Single Span (500 Links, 77.6 KiB raw)"]
        B2 --> B3["53 Spans in Export Batch > 4 MiB gRPC Limit"]
        B3 --> B4["RESOURCE_EXHAUSTED Drops & Noisy Trace UI"]
    end

    subgraph Good["Recommended: Sub-Batch Chunking (<= 100 Links per Child Span)"]
        G1["500-Message Batch"] --> G2["Parent Span: orders.batch (0 Links, batch_size=500)"]
        G2 --> G3["Child Span chunk-0 (Links 0..99, 15.9 KiB)"]
        G2 --> G4["Child Spans chunk-1..3 (Links 100..399, 15.9 KiB each)"]
        G2 --> G5["Child Span chunk-4 (Links 400..499, 15.9 KiB)"]
        G3 --> G6["0 Dropped Links, Bounded Payloads, Scoped Failure Isolation"]
        G4 --> G6
        G5 --> G6
    end
```

### Strategy Comparison Matrix

| Remediation Strategy | When to Use It | Dropped Links | Wire / Memory Risk | Trace UX Impact |
| :--- | :--- | :--- | :--- | :--- |
| **Sub-batch chunking under a parent span** | Batches routinely exceed `128` (e.g., Kafka `max.poll.records=500`, bulk DB writers) | `0` | Low (`<= 100` links/span, `~15.9 KiB` raw) | Best: clean hierarchy, isolates which chunk failed, keeps link lists scannable |
| **Raise `OTEL_SPAN_LINK_COUNT_LIMIT` moderately (`256` to `512`)** | Hard cap is slightly above `128` (e.g., fixed 200-item batches) and you cannot split processing | `0` | Medium: lower `OTEL_BSP_MAX_EXPORT_BATCH_SIZE` accordingly and keep link attributes minimal | Acceptable up to ~256-512 links |
| **Reduce consumer poll batch size to `<= 128`** | Broker consumer batch size was over-provisioned and `<= 128` meets throughput SLAs | `0` | Lowest | Clean 1:1 batch-to-span mapping with zero extra code |
| **Link only sampled or erroring messages** | High-fan-in aggregators (10,000+ events per window) where linking every item is infeasible | Intentionally selective | Very low | Keeps trace graph readable (avoids the trace-graph explosion noted in OTel Discussion #4130) |

### Pattern 1: Sub-Batch Chunking Under a Parent Span (Recommended)

Split large message batches into chunks of `<= 100` messages (leaving headroom below the default `128` limit). Record the overall batch on a parent `orders.batch` span with `messaging.batch.message_count`, and attach each chunk's links to a child `orders.process.chunk` span (aligned with the [OpenTelemetry Messaging Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/messaging/messaging-spans/)).

```python
from itertools import islice
from opentelemetry.trace import Link, SpanKind

MAX_LINKS_PER_CHUNK = 100


def batched(iterable, size):
    it = iter(iterable)
    while chunk := list(islice(it, size)):
        yield chunk


def process_kafka_batch(tracer, messages):
    with tracer.start_as_current_span(
        "orders.batch",
        kind=SpanKind.CONSUMER,
        attributes={
            "messaging.system": "kafka",
            "messaging.destination.name": "orders.created",
            "messaging.operation.name": "process",
            "messaging.batch.message_count": len(messages),
        },
    ):
        for chunk_idx, chunk in enumerate(batched(messages, MAX_LINKS_PER_CHUNK)):
            chunk_links = [
                Link(
                    msg.extracted_span_context,
                    {
                        "messaging.kafka.offset": msg.offset,
                        "messaging.destination.partition.id": str(msg.partition),
                    },
                )
                for msg in chunk
                if msg.extracted_span_context.is_valid
            ]
            with tracer.start_as_current_span(
                "orders.process.chunk",
                kind=SpanKind.CONSUMER,
                links=chunk_links,
                attributes={
                    "messaging.system": "kafka",
                    "messaging.destination.name": "orders.created",
                    "messaging.operation.name": "process",
                    "messaging.batch.message_count": len(chunk),
                    "batch.chunk.index": chunk_idx,
                },
            ):
                handle_chunk(chunk)
```

Live verification of this exact pattern on `opentelemetry-sdk==1.46.0` with 200 messages produced two child spans (`chunk 0`: indices `0..99`, `chunk 1`: indices `100..199`), **zero dropped links** across every span, and zero alert firing in the Collector.

### Pattern 2: Scoped Limit Increase (When Batch Size Is Strictly Bounded)

If a workload processes fixed batches of 200-256 records and cannot be sub-chunked, raise `OTEL_SPAN_LINK_COUNT_LIMIT` **only on that consumer deployment**, pair it with a tighter `OTEL_BSP_MAX_EXPORT_BATCH_SIZE` so export batches stay safely under 4 MiB, and keep link attributes lean (1-2 fields instead of full message headers):

```yaml
env:
  - name: OTEL_SPAN_LINK_COUNT_LIMIT
    value: "256"
  - name: OTEL_LINK_ATTRIBUTE_COUNT_LIMIT
    value: "16"
  - name: OTEL_BSP_MAX_EXPORT_BATCH_SIZE
    value: "64"
```

Remember the SDK caveats from our matrix above:

- On **Node.js** without `@opentelemetry/sdk-node`, pass `spanLimits: { linkCountLimit: 256, attributePerLinkCountLimit: 16 }` directly to `new TracerProvider(...)`.
- On **Java** with autoconfigure, `OTEL_SPAN_LINK_COUNT_LIMIT` works out of the box, while per-link attribute caps must be configured programmatically via `SpanLimits.builder().setMaxNumberOfAttributesPerLink(16)` or globally via `OTEL_ATTRIBUTE_COUNT_LIMIT`.

For a full walkthrough of configuring span limits per language, see [How to Configure Max Events Per Span and Max Links Per Span](https://oneuptime.com/blog/post/2026-02-06-configure-max-events-links-per-span/view).

## Production Triage Flow

When `OTelSpanLinksDropped` or your OneUptime Metrics Monitor fires, walk this decision tree to resolve the root cause without introducing payload-size regressions:

```mermaid
flowchart TD
    A["Alert: increase(otel_span_dropped_links_total[5m]) > 0"] --> B["Filter Traces in OneUptime: otel.links.truncated = true"]
    B --> C["Read otel.links.attempted_count & messaging.destination.name"]
    C --> D{"Is attempted_count <= 256 and strictly bounded?"}
    D -->|"Yes"| E{"Can consumer poll batch size drop to <= 128?"}
    E -->|"Yes"| F["Lower max.poll.records / batch size to <= 128"]
    E -->|"No"| G["Raise OTEL_SPAN_LINK_COUNT_LIMIT to 256 & lower OTEL_BSP_MAX_EXPORT_BATCH_SIZE"]
    D -->|"No (500 to 10,000+)"| H{"Do you need every message linked to debug batch failures?"}
    H -->|"Yes"| I["Refactor to Parent Batch Span + <= 100-Link Child Chunk Spans"]
    H -->|"No (High Fan-In Aggregator)"| J["Link only sampled / failed items; store batch_id attribute for correlation"]
    F --> K["Verify increase(otel_span_dropped_links_total[5m]) returns to 0"]
    G --> K
    I --> K
    J --> K
```

## Further Reading

- [OpenTelemetry Trace SDK Specification: Span Limits (v1.63.0)](https://opentelemetry.io/docs/specs/otel/trace/sdk/#span-limits)
- [OpenTelemetry SDK Environment Variables: Span Limits](https://opentelemetry.io/docs/specs/otel/configuration/sdk-environment-variables/#span-limits)
- [How to Use OpenTelemetry Span Links to Debug Batch Processing Failures](https://oneuptime.com/blog/post/2026-02-06-span-links-debug-batch-processing-failures/view)
- [How to Debug Span Links Not Appearing in Trace Views](https://oneuptime.com/blog/post/2026-02-06-debug-span-links-not-appearing-in-trace-views/view)
- [Distinguish OTLP ResourceExhausted Throttling from Oversized Batch Rejections](https://oneuptime.com/blog/post/2026-12-04-distinguish-otlp-resourceexhausted-throttling-vs-oversized-batch/view)
- [Send OpenTelemetry Data to OneUptime](https://oneuptime.com/docs/telemetry/open-telemetry)
