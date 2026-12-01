# Migrate Collector Batching into Exporter Sending Queues

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, Collector, Collector Configuration, Performance

Description: Move OpenTelemetry Collector batching into exporter queues while preserving size and timeout settings, checking queue capacity, and testing actual flush behavior.

Moving batching into an exporter is more than renaming three settings. Data enters the queue at a different point, so queue capacity, acknowledgments, and grouping can change even when batch thresholds stay the same.

The goal is to preserve the configured send trigger, maximum batch size, and batching wait budget, then test the resulting behavior. Identical request boundaries or delivery timestamps are not guaranteed under different scheduling, concurrency, or backend load.

This walkthrough uses the official **Collector 0.166.0** binary and its `otlp_http` exporter. Check your distribution before migrating: exporter-level batching applies to exporters that support the shared sending-queue implementation. [Release artifacts](https://github.com/open-telemetry/opentelemetry-collector-releases/releases/tag/v0.166.0), [official migration guidance](https://opentelemetry.io/blog/2026/collector-batching-migration/).

## Understand where buffering moves

Before migration, a common arrangement is:

```mermaid
flowchart LR
    R[Receiver] --> P[Filtering and enrichment]
    P --> B[Batch processor]
    B --> Q[Exporter sending queue]
    Q --> E[Retry and export]
```

After migration, the queue receives the smaller requests that previously entered the batch processor:

```mermaid
flowchart LR
    R[Receiver] --> P[Filtering and enrichment]
    P --> Q[Exporter sending queue]
    Q --> B[Combine or split queued data]
    B --> E[Retry and export]
```

Keep memory limiting, filtering, sampling, and enrichment in their required order. Remove the old batch processor from this pipeline and enable batching in each destination exporter. Leaving both batchers active can introduce another buffering stage.

A shared exporter can receive multiple pipelines of the same signal type, while processors have separate instances per pipeline. Moving batching can therefore combine traffic that previously had separate batchers. Review shared exporter IDs and fan-out destinations before assuming grouping stays unchanged. [Collector component sharing](https://opentelemetry.io/docs/collector/architecture/).

This example does not partition by client metadata. If your existing batch processor uses `metadata_keys`, review `sending_queue.batch.partition.metadata_keys` before removing it and test that those groups remain separate. The old `metadata_cardinality_limit` is a limit over the process lifetime; the new `partition.cache_size` limits active batchers and evicts the least recently used partition by flushing it. These limits are not interchangeable. [Processor metadata behavior](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/processor/batchprocessor/README.md#batching-and-client-metadata), [exporter partition settings](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/README.md#sending-queue-batch-settings).

## Translate the batch settings explicitly

For ordinary item-count batching:

| Old `processors.batch` setting | New `exporters.<id>.sending_queue.batch` setting | Meaning |
| --- | --- | --- |
| `send_batch_size` | `min_size` | Size that triggers sending without waiting for the timer |
| `send_batch_max_size` | `max_size` | Splitting limit; zero means no configured maximum |
| `timeout` | `flush_timeout` | Batching timer; see the zero-timeout exception below |
| Implicit item counting | `sizer: items` | Spans, metric data points, or log records |

A trigger is not a maximum. Preserve both values if the backend requires bounded item counts. Item counts also do not bound serialized bytes: one large log body can exceed a backend's payload limit. [Batch processor settings](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/processor/batchprocessor/README.md).

Set `batch.sizer` explicitly. In this release, an explicitly configured queue sizer can be inherited by the batcher. A queue using `requests` without an explicit batch sizer fails validation because batching supports only `items` or `bytes`. [Sizing and validation implementation](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queuebatch/config.go).

Both `batch: {}` and `batch: {enabled: true}` enable default batching in 0.166.0; both were validated against the binary. The nested `enabled` option comes from the optional-configuration wrapper. Explicit settings below avoid relying on the default thresholds. [Optional configuration implementation](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/config/configoptional/optional.go).

The zero-timeout case needs special treatment. An old `timeout: 0s` sends immediately, but `flush_timeout: 0s` is invalid. For immediate forwarding with optional splitting, use `min_size: 0`, retain `max_size`, and provide a positive `flush_timeout`. Validate this separately from timed batching. [Configuration constraints](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queuebatch/generated_config.go).

## Use a small configuration to make flushing visible

Suppose the old processor used:

```yaml
processors:
  batch:
    send_batch_size: 4
    send_batch_max_size: 6
    timeout: 500ms
```

Save this replacement as `collector.yaml`. The tiny thresholds and loopback endpoints are for the exercise, not production sizing:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:14318

exporters:
  otlp_http/drill:
    endpoint: http://127.0.0.1:24318
    encoding: json
    compression: none
    sending_queue:
      enabled: true
      sizer: items
      queue_size: 100
      num_consumers: 1
      wait_for_result: false
      block_on_overflow: false
      batch:
        sizer: items
        min_size: 4
        max_size: 6
        flush_timeout: 500ms

service:
  pipelines:
    traces:
      receivers: [otlp]
      exporters: [otlp_http/drill]
```

Check the actual executable:

```bash
otelcol --version
otelcol components
otelcol validate --config collector.yaml
```

In a separate terminal, run this minimal Python receiver. It prints each exported request's span count and acknowledges it successfully:

```python
import json
import time
from http.server import BaseHTTPRequestHandler, HTTPServer

class Sink(BaseHTTPRequestHandler):
    def do_POST(self):
        data = json.loads(self.rfile.read(int(self.headers["Content-Length"])))
        count = sum(
            len(scope.get("spans", []))
            for resource in data.get("resourceSpans", [])
            for scope in resource.get("scopeSpans", [])
        )
        print(f"{time.time():.3f}: {count} spans", flush=True)
        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.end_headers()
        self.wfile.write(b"{}")

HTTPServer(("127.0.0.1", 24318), Sink).serve_forever()
```

Start the Collector with `otelcol --config collector.yaml`. Then run this sender, changing `n` to `1`, `4`, and `13` in separate runs. Wait at least a second between runs so one case does not join the next:

```python
import json
import time
import urllib.request

n = 1
now = str(time.time_ns())
spans = [
    {"traceId": f"{i + 1:032x}", "spanId": f"{i + 1:016x}",
     "name": f"drill-{i}", "startTimeUnixNano": now, "endTimeUnixNano": now}
    for i in range(n)
]
body = {"resourceSpans": [{"scopeSpans": [{"spans": spans}]}]}
request = urllib.request.Request(
    "http://127.0.0.1:14318/v1/traces",
    data=json.dumps(body).encode(),
    headers={"Content-Type": "application/json"},
)
print(f"{time.time():.3f}: sending {n} spans", flush=True)
with urllib.request.urlopen(request, timeout=5) as response:
    print(response.status, response.read().decode())
```

The HTTP response acknowledges queue admission in this configuration. Watch the receiver's output to measure export, rather than treating that response as proof of backend delivery.

## Compare behavior before changing production

The following outcomes were observed locally on 0.166.0 with a successful loopback backend and one consumer, for both the old processor and exporter batching. Equivalent tests also passed for metric data points and log records:

| Input in one request | Observed exported item counts | Timing observed |
| --- | --- | --- |
| 1 item | `1` | Approximately 500 ms later |
| 4 items | `4` | Promptly, without waiting for the batch timer |
| 13 items | `6`, `6`, `1` | Two immediate exports, then the remainder around 500 ms |

These are functional checks, not throughput benchmarks. The separate zero-wait test also forwarded a single item promptly and split 13 items into `6`, `6`, `1` without the batching delay.

For your comparison, restore the old processor definition, list it under `service.pipelines.traces.processors`, and remove `sending_queue.batch`. Keep the backend, queue settings, and consumer count fixed. Restart between configurations and repeat the probes.

Queue capacity needs its own review. A request-sized queue previously admitted completed processor batches; after migration it admits incoming requests. Reusing `queue_size: 1000` can therefore represent much less telemetry. Choosing `items` makes capacity explicit in record counts, but still requires a memory and outage budget. When queue and batch units match, `queue_size` must be at least `min_size`.

Keep acknowledgment and overflow choices deliberate. `wait_for_result: false` returns after admission; `true` waits for downstream processing and changes caller latency. `block_on_overflow` controls waiting for queue space. In 0.166.0, `wait_for_result: true` cannot be combined with persistent `storage`. Preserve existing storage configuration and test restart recovery separately; this lab uses memory only. [Exporter queue behavior](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/README.md).

Finally, compare normal traffic, bursts, and a slow or failing backend. Record actual export sizes, receiver-to-backend latency, queue occupancy, enqueue failures, retry failures, and memory. A flush timeout controls batching wait; it cannot cap queue delay, retry duration, or backend response time.
