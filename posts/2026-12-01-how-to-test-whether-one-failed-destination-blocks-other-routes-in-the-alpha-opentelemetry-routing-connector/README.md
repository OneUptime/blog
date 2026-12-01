# How to Test Whether One Failed Destination Blocks Other Routes in the Alpha OpenTelemetry Routing Connector

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Collector, OTTL, Routing

Description: Reproduce destination failures and delays in a local Collector, separate routing from delivery, and test how exporter queues change upstream responses.

---

A destination returning an error and a destination that has not returned yet are different failure modes. In **otelcol-contrib v0.166.0**, the logs routing connector continues delivering to other destination groups after a returned error. Its delivery calls are sequential, however, so a blocking call can delay a group visited later.

The routing connector is alpha. Test the deployed version and pipeline, especially when queues, batching, and retries change when a downstream call returns.

## Create a controlled failure

Run this Python server in a disposable local workspace. It consumes the request and responds with HTTP 503. Changing `delay` lets the same endpoint simulate a slow failure:

```python
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
import time

class Failure(BaseHTTPRequestHandler):
    delay = 0

    def do_POST(self):
        self.rfile.read(int(self.headers.get("Content-Length", "0")))
        time.sleep(self.delay)
        self.send_response(503)
        self.send_header("Content-Length", "0")
        self.end_headers()

    def log_message(self, *args):
        pass

ThreadingHTTPServer(("127.0.0.1", 14319), Failure).serve_forever()
```

Use this Collector configuration. Error records are copied toward the failing endpoint and then moved to a healthy file destination:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:14318
connectors:
  routing:
    error_mode: ignore
    table:
      - context: log
        condition: log.severity_number >= SEVERITY_NUMBER_ERROR
        action: copy
        pipelines: [logs/fault]
      - context: log
        condition: 'true'
        action: move
        pipelines: [logs/healthy]
exporters:
  otlp_http/fault:
    endpoint: http://127.0.0.1:14319
    timeout: 5s
    retry_on_failure:
      enabled: false
    sending_queue:
      enabled: false
  file/healthy:
    path: ./healthy.jsonl
service:
  telemetry:
    metrics:
      level: none
  pipelines:
    logs/in:
      receivers: [otlp]
      exporters: [routing]
    logs/fault:
      receivers: [routing]
      exporters: [otlp_http/fault]
    logs/healthy:
      receivers: [routing]
      exporters: [file/healthy]
```

Retries, sending queues, and internal metrics are disabled here to isolate synchronous behavior. These are experiment settings, not a production resilience recommendation. The [OTLP HTTP exporter](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/README.md) uses the `otlp_http` component name and appends `/v1/logs` to its base endpoint.

Validate and start the Collector in another terminal:

```bash
otelcol-contrib validate --config collector.yaml
otelcol-contrib --config collector.yaml
```

Send a recognizable error record from a third terminal:

```bash
curl -sS -w '\nHTTP %{http_code}; seconds %{time_total}\n' \
  -H 'Content-Type: application/json' \
  --data '{"resourceLogs":[{"scopeLogs":[{"logRecords":[{"severityNumber":17,"body":{"stringValue":"destination-test-1"}}]}]}]}' \
  http://127.0.0.1:14318/v1/logs
```

Stop the Collector gracefully before inspecting `healthy.jsonl`, so file buffering cannot hide a delivered record. Use a fresh output file for each test.

## Separate delivery results from the upstream response

The pinned runtime produced these results for a request containing one error record:

| Fault endpoint | Exporter timeout | Upstream result | Healthy file |
|---|---|---|---|
| Immediate 503 | 5 seconds | HTTP 503, promptly | 1 record |
| Wait 2 seconds, then 503 | 5 seconds | HTTP 503 after about 2 seconds | 1 record |
| Wait 2 seconds, then 503 | 200 milliseconds | HTTP 503 after about 200 milliseconds | 1 record |

Thus an upstream failure does not mean that every destination failed. Repeating the immediate-failure request with the same body produced another copy in the healthy file. A sender retry can duplicate already delivered records.

The [logs delivery implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/logs.go) groups records before delivery, iterates those groups, collects destination errors, and continues. Group visitation uses a Go map, so route-table order does not guarantee destination-call order. The timing test establishes request delay; it does not establish which destination received its call first.

A synchronous destination that waits indefinitely can prevent later calls from being reached. Use bounded exporter timeouts and test the actual destination processors as well as the exporter. `error_mode: ignore` controls OTTL evaluation errors; it does not suppress destination failures.

## Repeat with the production queue policy

For the next experiment, enable the fault exporter's sending queue:

```yaml
sending_queue:
  enabled: true
  wait_for_result: false
```

With the delayed endpoint, the local request returned HTTP 200 promptly and the healthy file still received one record. The fault exporter accepted work into its queue before the backend responded. That successful response did not prove backend delivery; retries remained disabled in this experiment.

The [exporter helper settings](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/README.md) also include queue capacity, overflow behavior, and `wait_for_result`. Repeat tests with those exact settings, retries, and persistent storage where applicable. A full or blocked queue can change the behavior again.

For production, follow the [Collector resiliency guidance](https://opentelemetry.io/docs/collector/resiliency/) and monitor queue pressure, enqueue failures, export failures, and destination acknowledgments. Record separately whether a request was accepted, each destination received its records, and an upstream retry created duplicates. Those observations are more useful than a single claim that routing is either blocked or working.
