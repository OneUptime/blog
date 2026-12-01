# Diagnose Collector Export Errors After the Backend Receives Data

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OTLP, Troubleshooting, Reliability

Description: Explain Collector export errors after backend receipt, reproduce malformed acknowledgments, and distinguish retry attempts, failure counters, and confirmed delivery.

The Collector reports an export failure, but you can find the same telemetry at the destination. Both observations can be correct: the backend received the request, while the exporter failed to read or decode its response.

Investigate the request and acknowledgment separately. A failure counter describes the exporter's outcome; it does not prove that every affected record is missing. Likewise, a backend access log proves much less than finding the expected record in the correct tenant's stored data.

## Identify which part failed

This is the response-parsing failure reproduced below:

```mermaid
sequenceDiagram
    participant C as Collector exporter
    participant B as Local test backend
    C->>B: OTLP request with two record IDs
    B->>B: Record both IDs in capture file
    B-->>C: HTTP 200 with malformed JSON body
    C->>C: Response decoding fails
    C->>C: Count two failed records and do not retry
```

The distinction matters because OTLP acknowledgments apply to one client/server hop. They do not define an end-to-end durability or indexing guarantee. A valid HTTP 200 can also carry partial rejection details, so losing its body leaves those details unknown. [OTLP delivery scope and responses](https://opentelemetry.io/docs/specs/otlp/).

This guide tests **Collector Contrib 0.166.0**. In that release, the OTLP HTTP exporter wraps successful-response body reading or parsing errors as permanent errors. The retry helper therefore stops. [Pinned exporter implementation](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/otlp.go), [retry handling](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/retry_sender.go).

[Issue 16389](https://github.com/open-telemetry/opentelemetry-collector/issues/16389) reports this problem with HTTP/2 GOAWAY on 0.160.0. As of December 1, 2026, the issue and proposed [warning-and-success change](https://github.com/open-telemetry/opentelemetry-collector/pull/16397) remain open. The following local fixture reproduces the malformed-body branch, not that specific HTTP/2 connection sequence.

## Reproduce receipt followed by an unusable acknowledgment

Create a fresh directory for each scenario. Use unused loopback ports and run all three programs from the same directory:

```bash
probe_dir=$(mktemp -d /tmp/otel-response-error.XXXXXX)
cd "$probe_dir"
pwd
```

Save this as `collector.yaml`. The queue acknowledges admission independently of the final export result. The short retry settings are for this bounded test.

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
    timeout: 1s
    retry_on_failure:
      enabled: true
      initial_interval: 100ms
      max_interval: 100ms
      randomization_factor: 0
      multiplier: 1
      max_elapsed_time: 1s
    sending_queue:
      enabled: true
      num_consumers: 1
      queue_size: 10
      wait_for_result: false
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

Save this as `backend.py`. It records each delivery before responding. `bad-json` returns a complete HTTP response containing invalid JSON; `drop-once` closes the first connection before sending response headers, then responds normally on the next attempt.

```python
import json
import socket
import sys
from http.server import BaseHTTPRequestHandler, HTTPServer

mode = sys.argv[1]
assert mode in {'good', 'bad-json', 'drop-once'}

class Backend(BaseHTTPRequestHandler):
    attempts = 0

    def do_POST(self):
        payload = json.loads(self.rfile.read(int(self.headers['Content-Length'])))
        ids = [record['body']['stringValue']
               for resource in payload['resourceLogs']
               for scope in resource['scopeLogs']
               for record in scope['logRecords']]
        Backend.attempts += 1
        event = {'attempt': Backend.attempts, 'ids': ids}
        with open('backend-received.jsonl', 'a') as capture:
            capture.write(json.dumps(event) + '\n')
        print(event, flush=True)
        if mode == 'drop-once' and Backend.attempts == 1:
            self.close_connection = True
            self.connection.shutdown(socket.SHUT_RDWR)
            self.connection.close()
            return
        body = b'{' if mode == 'bad-json' else b'{}'
        self.send_response(200)
        self.send_header('Content-Type', 'application/json')
        self.send_header('Content-Length', str(len(body)))
        self.end_headers()
        self.wfile.write(body)

HTTPServer(('127.0.0.1', 24318), Backend).serve_forever()
```

Start the backend in one terminal:

```bash
python3 backend.py bad-json
```

In a second terminal, validate and start the Collector:

```bash
otelcol-contrib --version
otelcol-contrib validate --config=collector.yaml
otelcol-contrib --config=collector.yaml
```

After startup, save and run `send.py` in a third terminal. It submits two identifiable synthetic log records once, without a caller retry loop. It bypasses inherited proxies.

```python
import json
import secrets
from pathlib import Path
from urllib.error import HTTPError
from urllib.request import ProxyHandler, Request, build_opener

ids = [f'ack-probe-{secrets.token_hex(8)}-{i}' for i in range(2)]
Path('expected.json').write_text(json.dumps(ids))
payload = {'resourceLogs': [{'scopeLogs': [{'logRecords': [
    {'body': {'stringValue': record_id}} for record_id in ids
]}]}]}
request = Request('http://127.0.0.1:14318/v1/logs',
                  data=json.dumps(payload).encode(),
                  headers={'Content-Type': 'application/json'})
http = build_opener(ProxyHandler({}))
try:
    response = http.open(request, timeout=5)
except HTTPError as error:
    response = error
with response:
    print('sender HTTP', response.status, response.read().decode())
print('expected IDs', ids)
```

```bash
python3 send.py
```

For the queued cases, wait for the export outcome and queue drain before interpreting the final scrape. Then collect the metrics:

```bash
curl --noproxy '*' --fail --silent --show-error --max-time 3 \
  http://127.0.0.1:18888/metrics > metrics.txt
rg '^otelcol_(exporter_(sent_log_records|send_failed_log_records|queue_size)|receiver_(accepted|refused)_log_records)' metrics.txt
```

Save the Collector error alongside the metrics. The malformed-body error contains `Permanent error: error parsing json response`.

## Compare counters with actual deliveries

Stop both processes with Ctrl+C between scenarios. Copy the three source files into a new temporary directory, change the backend argument, and restart. For the direct case, replace the exporter's `sending_queue` block with `enabled: false`; keep the pipeline free of asynchronous processors.

The local runs produced these results for two submitted records:

| Backend behavior | Queue | Backend requests | Sender HTTP | Sent records | Failed records |
| --- | --- | ---: | ---: | ---: | ---: |
| `good` | Enabled | 1 | 200 | 2 | 0 |
| `bad-json` | Enabled | 1 | 200 | 0 | 2 |
| `drop-once` | Enabled | 2 | 200 | 2 | 0 |
| `bad-json` | Disabled | 1 | 500 | 0 | 2 |

The counters are `otelcol_exporter_sent_log_records` and `otelcol_exporter_send_failed_log_records`. Zero-valued failure series can be absent. The malformed-body failure series had `error_permanent="true"` and `error_type="_OTHER"` on this binary.

Here, permanent describes the exporter's retry decision. The request itself decoded successfully at the sink; only its acknowledgment was malformed. The earlier [response-handling change](https://github.com/open-telemetry/opentelemetry-collector/pull/15389) deliberately prevented retries in this branch to avoid duplicate deliveries.

Verify identities separately with this snippet:

```python
import json
from pathlib import Path

expected = set(json.loads(Path('expected.json').read_text()))
events = [json.loads(line) for line in Path('backend-received.jsonl').read_text().splitlines()]
deliveries = [record_id for event in events for record_id in event['ids']]
assert set(deliveries) == expected
print('requests:', len(events), 'deliveries:', len(deliveries),
      'unique IDs:', len(set(deliveries)))
```

Both IDs appeared once in the malformed-body capture despite the failure counter. In `drop-once`, both appeared twice. The latter follows OTLP's retry guidance for disconnection without a response; it demonstrates the protocol's [duplicate-delivery possibility](https://opentelemetry.io/docs/specs/otlp/#duplicate-data).

In 0.166.0, exporter instrumentation wraps the retry operation. A failed attempt followed by success increments `sent` for two records, not `send_failed` for the first attempt. These counters count the final operation outcome, not unique backend records or HTTP attempts. [Sender ordering](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/base_exporter.go), [outcome instrumentation](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/obs_report_sender.go).

With the queue disabled, the malformed response produced upstream HTTP 500 with code 13 and increased `receiver_refused_log_records` by two. Those are the same records counted by the exporter, not two additional losses. HTTP 500 is not retryable under the [OTLP HTTP status rules](https://opentelemetry.io/docs/specs/otlp/#retryable-response-codes). A manual replay or a caller that retries anyway can duplicate already received data.

## Repair the acknowledgment path and verify the outcome

```mermaid
flowchart TD
    F[Exporter reports failure] --> H{Received successful HTTP headers?}
    H -->|No| T[Investigate transport and retry evidence]
    H -->|Yes| R[Inspect response body, encoding and completion]
    T --> I[Compare expected identities at the destination]
    R --> I
    I --> P[Present: investigate acknowledgment or duplicate delivery]
    I --> U[Unconfirmed: investigate ingestion and missing records]
```

Check the exact exporter version, content type, response bytes, and proxy/backend connection logs. The [pinned response reader](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/otlp.go) reads at most 64 KiB of response data. Its empty-body and unexpected-EOF handling have exceptions, and unknown response content types bypass its partial-success decoder. Consequently, “every truncated response fails” is inaccurate. Reproduce the specific response shape with your release.

Repair malformed responses or interrupted response delivery at the responsible component. Return the correct signal's OTLP export response with a matching encoding and preserve partial-success diagnostics. Check release notes and the linked fix before selecting an upgrade; an open pull request is not a released remedy.

Finally, query the backend using the expected identities, tenant, and time range, accounting for its documented ingestion delay. Our capture file proves local receipt, not a production backend's durable storage contract. Keep exporter failures and independently confirmed missing records as separate evidence, then repeat a fresh identifiable probe through the repaired route.
