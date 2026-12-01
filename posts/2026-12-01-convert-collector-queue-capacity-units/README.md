# Convert Collector Queue Capacity Between Requests, Items, and Bytes

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, Collector, Collector Configuration, Performance

Description: Convert Collector queue limits using measured request sizes, distinguish serialized bytes from memory and wire traffic, and test admission and in-flight accounting.

Changing `sending_queue.sizer` changes what `queue_size` measures. Keeping the same number can turn a queue holding thousands of requests into one holding only thousands of log records, or a few kilobytes of serialized telemetry.

There is no universal conversion factor. Requests contain different numbers of items, and those items have different sizes. Use a representative workload to estimate a replacement limit, then test its admission behavior.

This walkthrough targets **Collector 0.166.0** and its `otlp_http` exporter. It uses an in-memory queue and a local backend so the accounting is visible.

## Identify the unit at the queue entrance

| `sending_queue.sizer` | One unit represents | Important consequence |
| --- | --- | --- |
| `requests` | One incoming exporter request | One large request costs the same as one small request |
| `items` | One span, metric data point, or log record | Attributes and body sizes do not affect the count |
| `bytes` | The request's serialized telemetry size | Larger records consume more capacity |

For the pinned logs implementation, byte sizing uses the protobuf marshaler's size calculation. It is different from the JSON request-body length, gzip-compressed traffic, process memory, and persistent database allocation. [Sizer implementation](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/request/sizer.go), [log request byte sizing](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queuebatch/logs.go).

Measure requests where they enter this queue. A preceding batch processor changes that request stream. Exporter queue batching happens afterward, so its eventual outbound batch size is not the incoming request size used for admission.

```mermaid
flowchart LR
    P[Processed incoming request] --> S[Measure using queue sizer]
    S --> A{Fits available capacity?}
    A -->|Yes| Q[Admit request]
    A -->|No| F[Reject or wait for space]
    Q --> B[Optional exporter batching]
    B --> E[Export and retries]
```

When changing queue units while retaining batching, explicitly set `sending_queue.batch.sizer` to the intended batch unit. Otherwise, the queue sizer can be inherited and change the meaning of existing batch thresholds. [Pinned queue configuration](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/README.md).

## Convert from measured requests

For a representative sample containing `N` requests:

```text
mean_items_per_request = total_items / N
mean_bytes_per_request = total_serialized_bytes / N

estimated_item_capacity = old_request_capacity × mean_items_per_request
estimated_byte_capacity = old_request_capacity × mean_bytes_per_request
```

For example, if measured requests average 800 items and 400,000 serialized bytes, a 1,000-request limit corresponds to approximately 800,000 items or 400,000,000 bytes, about 381 MiB.

Those are workload-dependent estimates. They do not preserve every admission decision. A burst of large stack traces can fill a byte-sized queue while a request-sized queue still has space. Conversely, many tiny requests can exhaust a request limit while consuming relatively few bytes.

Compare size distributions and bursts over realistic outage windows. Include large individual requests, tenant mixtures, and changes in resource attributes. For a complete export stall, a first estimate is existing occupancy plus the arrival rate in the chosen unit multiplied by the stall duration. This assumes that arrival rate remains representative; add measured burst allowance and operating headroom.

Provision memory and disk separately. Decoded objects, request context, runtime overhead, database metadata, and unused database pages are outside a simple serialized-payload estimate.

## Make queue accounting observable

Save this lab configuration as `collector.yaml`. It exposes detailed metrics and pauses successful delivery through the backend introduced below:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:14318
exporters:
  otlp_http/probe:
    endpoint: http://127.0.0.1:24318
    encoding: json
    compression: gzip
    timeout: 2s
    retry_on_failure:
      initial_interval: 100ms
      max_interval: 1s
      max_elapsed_time: 0s
    sending_queue:
      enabled: true
      sizer: items
      queue_size: 5
      num_consumers: 1
      wait_for_result: false
      block_on_overflow: false
service:
  telemetry:
    metrics:
      level: detailed
      readers:
        - pull:
            exporter:
              prometheus:
                host: 127.0.0.1
                port: 18888
                without_type_suffix: true
                without_units: true
  pipelines:
    logs:
      receivers: [otlp]
      exporters: [otlp_http/probe]
```

The retry policy is deliberately unlimited for this tiny controlled test. Queue capacity remains finite. Run this backend in another terminal; it returns retryable failures until you request `/release`:

```python
import json
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

class Backend(BaseHTTPRequestHandler):
    healthy = False

    def do_GET(self):
        if self.path not in ("/release", "/pause"):
            self.send_error(404)
            return
        Backend.healthy = self.path == "/release"
        self.send_response(200)
        self.end_headers()

    def do_POST(self):
        self.rfile.read(int(self.headers["Content-Length"]))
        status = 200 if Backend.healthy else 503
        body = json.dumps({} if status == 200 else {
            "code": 14, "message": "lab backend paused"}).encode()
        self.send_response(status)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

ThreadingHTTPServer(("127.0.0.1", 24318), Backend).serve_forever()
```

Validate and start the Collector:

```bash
otelcol --version
otelcol validate --config collector.yaml
otelcol --config collector.yaml
```

Send two requests containing two and three records, followed by one extra record:

```python
import json
import urllib.error
import urllib.request

for count, text in [(2, "A" * 10), (3, "B" * 100), (1, "C")]:
    records = [{"body": {"stringValue": text}} for _ in range(count)]
    body = {"resourceLogs": [{"scopeLogs": [{"logRecords": records}]}]}
    request = urllib.request.Request(
        "http://127.0.0.1:14318/v1/logs",
        data=json.dumps(body).encode(),
        headers={"Content-Type": "application/json"},
    )
    try:
        with urllib.request.urlopen(request, timeout=5) as response:
            print(count, response.status, response.read().decode())
    except urllib.error.HTTPError as error:
        print(count, error.code, error.read().decode())
```

Inspect occupancy, capacity, and enqueue failures:

```bash
curl --silent http://127.0.0.1:18888/metrics |
  rg '^otelcol_exporter_(queue_size|queue_capacity|enqueue_failed_log_records)'
```

The first two requests fill five item units. The third is rejected with HTTP 503 in this direct pipeline. Release the backend and confirm occupancy returns to zero:

```bash
curl --fail --silent http://127.0.0.1:24318/release
```

Drain and restart the Collector between variants, and pause the backend again before sending. The same fixture produced these observations on 0.166.0:

| Sizer and capacity | First request, still processing | Both accepted requests | Extra record |
| --- | ---: | ---: | --- |
| `requests`, `2` | 1 | 2 | Rejected |
| `items`, `5` | 2 | 5 | Rejected |
| `bytes`, `388` | 48 | 388 | Rejected |

The two exported gzip JSON bodies occupied 103 and 104 bytes on the wire in that test, while their queue byte costs were 48 and 340. Changing wire encoding or compression is not a conversion between queue units.

## Include work that has already left the waiting list

In the pinned memory queue, capacity is charged on admission and released when processing completes. A request being exported or retried still occupies capacity. Increasing `num_consumers` changes concurrency; it does not create extra queue allowance. [Capacity accounting](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queue/memory_queue.go).

```mermaid
flowchart LR
    subgraph C[Five item units occupied]
        A[Two records exporting or retrying]
        B[Three records waiting]
    end
    N[One new record] --> F[Admission rejected]
    A --> D[Completion frees two units]
```

A request larger than the entire queue is another failure case. With item capacity five, a six-record request was rejected before reaching the backend, even with exporter batching configured as `min_size: 1` and `max_size: 2`. Splitting occurs after admission. `block_on_overflow: true` cannot make that oversized request fit.

## Use production measurements carefully

For a healthy sampling window, detailed `otelcol_exporter_enqueue_size` and `otelcol_exporter_enqueue_size_bytes` histograms expose incoming item counts and serialized byte sizes. Divide each histogram's sum rate by its count rate to estimate the corresponding mean per request. Measure one exporter and signal in isolation; do not mix unlike traffic populations.

These histograms record attempts **before** admission. In the full-queue test, the rejected third request still contributed to the item histogram: six attempted items across three requests, although only five entered. Reconcile them with enqueue-failure metrics when interpreting loss or admitted throughput. [Enqueue instrumentation](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queue/obs_queue.go).

Update dashboard units when changing the sizer. Queue size divided by capacity remains useful for utilization, but comparing raw queue sizes across requests, items, and bytes is meaningless. Validate the new limit with representative bursts, stalled exports, and oversized requests before applying it broadly.
