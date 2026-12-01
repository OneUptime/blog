# Separate Collector Enqueue Failures from Retry Exhaustion

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, Collector, Troubleshooting, Reliability

Description: Diagnose Collector queue rejection, recovered retries, and terminal export failures with tested counters, error labels, and a local OTLP failure lab.

An exporter can reject data before it enters a queue, or accept it and fail later while delivering it. These failures need different fixes. Extending the retry budget does not rescue a request that never reached the retry loop. Increasing queue capacity does not fix an invalid payload or expired credential.

This guide uses **Collector 0.166.0**, the `otlp_http` exporter, and log records. The main example has an in-memory queue with `wait_for_result: false` and no batch processor. That makes the acknowledgment and failure boundaries easy to observe.

## Locate the failed operation

For this configuration, the counters answer different questions:

| Counter suffix | Meaning | What it does not establish |
| --- | --- | --- |
| `enqueue_failed_log_records` | Records whose queue offer returned an error | Number of export retries |
| `send_failed_log_records` | Records in an export operation that ultimately returned an error | Number of individual failed HTTP attempts |
| `sent_log_records` | Records in an export operation that returned success | Every record is queryable at the backend |

All three have the `otelcol_exporter_` prefix. The corresponding signal suffixes are `spans` and `metric_points`.

In the pinned implementation, export instrumentation wraps the retry sender. It records the result **after the retry loop returns**. Two HTTP 503 responses followed by success therefore do not increment `send_failed_log_records`. [Sender ordering](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/base_exporter.go), [result instrumentation](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/obs_report_sender.go).

```mermaid
flowchart TD
    R[Incoming request] --> Q{Queue accepts request?}
    Q -->|No| E[Enqueue failure returned upstream]
    Q -->|Yes| I[Admitted request]
    I --> A[Report admission success upstream]
    I --> X[Export attempt]
    X -->|Retryable error and budget remains| W[Wait before retry]
    W --> X
    X -->|Success| S[Count sent records]
    X -->|Permanent error or retries exhausted| F[Count failed records and discard this queued work]
```

A full queue is one admission failure. Oversized requests and persistent-storage errors can also prevent admission; inspect the actual error instead of treating every enqueue failure as saturation. The exporter retry loop handles work after admission. [Queue and retry options](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/README.md).

## Reproduce the distinction locally

Save this configuration as `collector.yaml`. The short retry budget and single request slot are for the lab:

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
      enabled: true
      initial_interval: 100ms
      max_interval: 100ms
      randomization_factor: 0
      multiplier: 1
      max_elapsed_time: 500ms
    sending_queue:
      enabled: true
      sizer: requests
      queue_size: 1
      num_consumers: 1
      wait_for_result: false
      block_on_overflow: false
service:
  telemetry:
    logs:
      encoding: json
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

Save this backend as `backend.py`. Its argument specifies responses; the last response repeats. The special value `partial` returns HTTP 200 with one rejected record:

```python
import json
import sys
from http.server import BaseHTTPRequestHandler, HTTPServer

responses = sys.argv[1].split(",")

class Backend(BaseHTTPRequestHandler):
    attempts = 0

    def do_POST(self):
        self.rfile.read(int(self.headers["Content-Length"]))
        result = responses[min(Backend.attempts, len(responses) - 1)]
        Backend.attempts += 1
        status = 200 if result == "partial" else int(result)
        if result == "partial":
            payload = {"partialSuccess": {
                "rejectedLogRecords": "1", "errorMessage": "lab rejection"}}
        else:
            payload = {} if status == 200 else {
                "code": 3 if status == 400 else 14, "message": "lab error"}
        body = json.dumps(payload).encode()
        print("attempt", Backend.attempts, "response", result, flush=True)
        self.send_response(status)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

HTTPServer(("127.0.0.1", 24318), Backend).serve_forever()
```

Start the backend in one terminal:

```bash
python3 backend.py 503,503,200
```

Validate and run the Collector in another:

```bash
otelcol --version
otelcol validate --config collector.yaml
otelcol --config collector.yaml
```

Save the sender as `send.py`. It accepts a record count:

```python
import json
import sys
import urllib.error
import urllib.request

records = [{"body": {"stringValue": f"lab-{i}"}}
           for i in range(int(sys.argv[1]))]
payload = {"resourceLogs": [{"scopeLogs": [{"logRecords": records}]}]}
request = urllib.request.Request(
    "http://127.0.0.1:14318/v1/logs", data=json.dumps(payload).encode(),
    headers={"Content-Type": "application/json"})
try:
    with urllib.request.urlopen(request, timeout=5) as response:
        print(response.status, response.read().decode())
except urllib.error.HTTPError as error:
    print(error.code, error.read().decode())
```

Send three records, wait for the queue to drain, and inspect the counters:

```bash
python3 send.py 3
curl --silent http://127.0.0.1:18888/metrics |
  rg '^otelcol_exporter_(enqueue_failed|send_failed|sent_log_records|queue_size)'
```

Restart both processes between scenarios to reset counters and the backend's attempt sequence. These outcomes were verified locally on 0.166.0; zero-valued failure series may be absent:

| Backend argument | Export attempts | Enqueue failed | Send failed | Sent |
| --- | --- | ---: | ---: | ---: |
| `503,503,200` | Two failures, then success | 0 | 0 | 3 |
| `503` | Repeated failures until budget ends | 0 | 3 | 0 |
| `400` | One permanent rejection | 0 | 3 | 0 |
| `partial` | One partial-success response | 0 | 0 | 3 |

Every sender received HTTP 200 because this configuration reports admission success independently of the eventual export outcome. Export processing can begin before the client receives that acknowledgment. In a separate overflow test, a second request containing two records arrived while the first occupied the only slot. That second request received HTTP 503 and incremented both `enqueue_failed_log_records` and `receiver_refused_log_records` by two; it never reached the backend.

## Identify why delivery stopped

For exhausted retries, the queued export logs a terminal failure containing `no more retries left` and a `dropped_items` count. Intermediate retry messages describe attempts that may still recover. The retry budget begins with export processing, not the original queue-admission timestamp, and the loop can stop when the next backoff would exceed that budget. [Retry implementation](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/retry_sender.go), [terminal queue logging](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queue_sender.go).

Our exhausted-503 series had `error_permanent="false"` and `error_type="Unavailable"`. The HTTP 400 case had `error_permanent="true"` and `error_type="InvalidArgument"`. A false permanent flag describes the error classification; it does **not** mean retries remain active.

```promql
sum by (instance, exporter, error_type, error_permanent) (
  rate(otelcol_exporter_send_failed_log_records[5m])
)
```

Preserve the exporter identity and examine its terminal logs. Fix authentication, payload, endpoint, or backend problems according to the actual response. A persistent queue does not turn a finite retry budget into unlimited retention.

Partial success needs separate attention. The pinned OTLP HTTP exporter logs the rejected count but returns success to its helper, explaining the last table row. The OTLP specification prohibits retrying a populated partial-success response. Inspect those warnings and backend rejection evidence rather than interpreting `sent` as a per-record storage receipt. [Exporter response handling](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/otlp.go), [OTLP partial success](https://opentelemetry.io/docs/specs/otlp/#partial-success-1).

## Avoid counting the same failure several times

With `wait_for_result: true`, queue offers wait for downstream completion. In 0.166.0, the enqueue instrumentation records any error returned by that offer, including a downstream error after successful admission. Our three-record HTTP 400 test incremented both exporter failure counters by three and returned HTTP 400 upstream. [Queue-offer instrumentation](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queue/obs_queue.go).

```mermaid
flowchart LR
    B[Backend rejects three records] --> S[Send failed increases by three]
    S --> O[Waiting queue offer returns error]
    O --> E[Enqueue failed increases by three]
    E --> R[Receiver refused increases by three]
```

These are observations of the same records, not nine missing records. Upstream retries, fan-out, and repeated submissions add further opportunities for duplication. Earlier asynchronous processors can also acknowledge work before these failures reach the receiver.

Keep admission pressure, retry activity, and final processing errors separate on dashboards. Confirm actual loss with identifiable test records at the destination: even a terminal transport error can occur after the backend accepted data but its response was lost.
