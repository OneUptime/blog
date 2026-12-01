# Choose OTLP Acknowledgment Timing with wait_for_result

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, Collector, OTLP, Reliability

Description: Choose between Collector queue admission and downstream completion, then test how buffering, retries, cancellation, and partial success affect OTLP acknowledgments.

An OTLP sender receives HTTP 200 from a Collector while the backend is unavailable. That can be the configured behavior: the Collector accepted the request into a queue and returned without waiting for delivery to finish.

The exporter's `sending_queue.wait_for_result` controls whether that queue returns after admission or waits for downstream processing. To decide what the original sender will observe, follow the entire pipeline and identify every component that can return before its downstream work finishes.

This guide uses **Collector 0.166.0** and its `otlp_http` exporter. The examples test OTLP/HTTP logs over loopback; verify the equivalent behavior for your deployed components and protocol. [Pinned exporterhelper settings](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/README.md).

## Choose the result you want the queue to report

With `wait_for_result: false`, successful admission releases the caller. Later export failures cannot change that completed response. With `true`, the caller waits for the processing result, including exporter retries when configured.

```mermaid
flowchart LR
    R[Incoming OTLP request] --> Q[Attempt queue admission]
    Q -->|Admission fails| E[Return admission error]
    Q -->|Admitted| W[Queue worker processes request]
    Q -->|wait_for_result false| A[Return admission success]
    W --> B[Backend attempt and configured retries]
    B -->|wait_for_result true| F[Return processing result]
```

Use admission acknowledgment when producers should hand off work quickly and you will monitor later export outcomes. An in-memory queue can lose admitted data if the process stops.

Use result acknowledgment when upstream callers need downstream failures to affect their export requests and can tolerate the additional latency. This remains an outcome from the configured pipeline, not proof of exactly-once storage or immediate query visibility in the backend.

Persistence is a separate decision. In 0.166.0, combining `storage` with `wait_for_result: true` fails validation. A persistent queue uses admission acknowledgment and replays retained work after restart. [Queue validation](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queuebatch/config.go).

## Keep overflow waiting separate

`block_on_overflow` answers whether a caller waits for queue capacity. It does not select the acknowledgment point after admission:

| `wait_for_result` | `block_on_overflow` | Behavior |
| --- | --- | --- |
| `false` | `false` | Return after admission; reject when full |
| `false` | `true` | Wait for capacity if necessary, then return after admission |
| `true` | `false` | Reject when full; otherwise wait for processing |
| `true` | `true` | Wait for capacity, then wait for processing |

These waits remain subject to cancellation and component behavior. A request larger than the queue's entire capacity cannot be admitted merely by waiting. [Memory queue implementation](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queue/memory_queue.go).

## Test a direct pipeline first

Save this as `collector.yaml`. It contains no earlier buffering processor, and exporter retries are disabled to make one backend attempt easy to observe:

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
    compression: none
    timeout: 2s
    retry_on_failure:
      enabled: false
    sending_queue:
      enabled: true
      sizer: requests
      queue_size: 10
      num_consumers: 1
      wait_for_result: true
      block_on_overflow: false

service:
  pipelines:
    logs:
      receivers: [otlp]
      exporters: [otlp_http/probe]
```

Run this Python test backend in another terminal. Change `status` to `503` or `400` for failure cases. For partial success, use `status = 200` and `partial = True`. Restart it for each case:

```python
import json
import time
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

class Backend(BaseHTTPRequestHandler):
    delay = 0.4
    status = 200
    partial = False

    def do_POST(self):
        self.rfile.read(int(self.headers["Content-Length"]))
        time.sleep(self.delay)
        if self.partial:
            payload = {"partialSuccess": {
                "rejectedLogRecords": "1", "errorMessage": "test rejection"}}
        elif self.status == 200:
            payload = {}
        else:
            payload = {"code": 3 if self.status == 400 else 14,
                       "message": "test failure"}
        body = json.dumps(payload).encode()
        self.send_response(self.status)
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

Send an actual record and retain both the response body and elapsed time:

```bash
curl --silent --show-error --max-time 5 \
  --write-out '\nHTTP %{http_code}; seconds %{time_total}\n' \
  --header 'Content-Type: application/json' \
  --data '{"resourceLogs":[{"scopeLogs":[{"logRecords":[{"body":{"stringValue":"ack-probe-1"}}]}]}]}' \
  http://127.0.0.1:14318/v1/logs
```

Restart the Collector after changing `wait_for_result`, and let each case finish before starting another. The local 0.166.0 tests produced:

| Backend behavior | Wait for result | Upstream observation |
| --- | --- | --- |
| HTTP 200 after 400 ms | `false` | HTTP 200 promptly, before backend completion |
| HTTP 200 after 400 ms | `true` | HTTP 200 after approximately 400 ms |
| HTTP 503 after 400 ms, retries disabled | `false` | HTTP 200 promptly; export failed later |
| HTTP 503 after 400 ms, retries disabled | `true` | HTTP 503 after approximately 400 ms |
| HTTP 400, retries disabled | `true` | HTTP 400 |
| HTTP 200 with one rejected log record | `true` | HTTP 200 with no upstream rejection count |

These observations apply to this direct pipeline. They do not imply that arbitrary backend response bodies pass unchanged through the Collector.

## Find earlier acknowledgment points

Add a `batch` processor with `timeout: 200ms` and `send_batch_size: 100`, then reference it in `service.pipelines.logs.processors`. The original request can now finish when that processor accepts the record. The exporter's waiting happens later, inside the processor's background work.

```mermaid
flowchart LR
    U[OTLP sender] --> R[Receiver]
    R --> P[Batch processor accepts record]
    P --> A[Original request can return success]
    P -->|Later flush| Q[Exporter queue with wait_for_result true]
    Q --> B[Backend]
    B --> Q
```

In the local test, this arrangement returned HTTP 200 promptly despite the 400 ms backend delay. Earlier queues, asynchronous processors, and connectors need the same inspection. Enabling the flag at the final exporter cannot undo an earlier successful acknowledgment.

## Treat retries, cancellation, and rejection as separate outcomes

When retries are enabled, waiting includes retry attempts and backoff. A transient HTTP 503 followed by success returned HTTP 200 after the retry in the local test. Persistent failure returned an error when the configured retry budget was exhausted. Permanent errors such as the tested HTTP 400 are not retried.

Budget caller deadlines for queue delay, any batching delay, and export attempts. Exporter `timeout` bounds an individual attempt; `retry_on_failure.max_elapsed_time` governs retry scheduling. Neither is a complete receiver-to-backend deadline. [Retry implementation](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/retry_sender.go).

Cancellation is also conditional. With waiting enabled, a request still in the memory queue can be abandoned when its caller cancels. Once a consumer has taken it, the queue waits internally for the processing outcome. Cancellation cannot retract data already received by the backend. With waiting disabled, the queued context is detached from the original caller's cancellation. The local tests confirmed both queued abandonment and backend completion after an in-flight caller timed out. [Cancellation handling](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queue/memory_queue.go).

Finally, a valid partial-success response follows its own rules. The pinned OTLP HTTP exporter logs reported rejection counts and completes the export without returning those counts as an upstream error. `wait_for_result: true` therefore does not expose every backend rejection to the sender. Monitor the exporter's partial-success warnings and backend acceptance; the [OTLP specification](https://opentelemetry.io/docs/specs/otlp/#partial-success-1) prohibits retrying populated partial-success responses. [Pinned response handling](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/otlp.go).

Choose the acknowledgment point deliberately, then repeat the test through the real pipeline with realistic queue pressure and deadlines. Record admission, upstream response, backend outcome, and any retry duplicates separately.
