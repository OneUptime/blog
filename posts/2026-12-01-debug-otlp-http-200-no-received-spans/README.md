# Debug OTLP HTTP 200 Responses with No Received Spans

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OTLP, Troubleshooting, Tracing

Description: Compare valid, empty, and wrongly wrapped OTLP requests against receiver counters and captured spans to explain successful HTTP responses with no telemetry.

Your OTLP endpoint returns HTTP 200, but the Collector exports no spans. Before investigating sampling or backend indexing, check whether the request decoded into any spans at all.

The same symptom appeared in [upstream discussion 12913](https://github.com/open-telemetry/opentelemetry-collector/discussions/12913), which reported Collector 0.123.1. That report does not establish a single cause. The controlled checks below use **Collector Contrib 0.166.0** and separate an empty decoded request from data lost farther along the pipeline.

## Read the response without assuming a span count

The [OTLP specification](https://opentelemetry.io/docs/specs/otlp/#full-success-1) recommends a successful response for an empty request. A successful export response has no field reporting how many spans were received.

In the tested Collector release, both a valid one-span request and an empty request returned:

```json
{"partialSuccess":{}}
```

The specification says full success leaves `partial_success` unset; the [trace response schema](https://github.com/open-telemetry/opentelemetry-proto/blob/v1.11.1/opentelemetry/proto/collector/trace/v1/trace_service.proto) explicitly treats an empty partial-success message as equivalent to full success. Here there is neither a rejection count nor a warning message. The field's name alone does not indicate dropped records.

A nonzero `rejectedSpans` or nonempty `errorMessage` needs separate handling. See the [partial-success guide](https://oneuptime.com/blog/post/2026-11-19-otlp-partial-success-responses-surface-rejected-spans-metrics-and-logs-before-they-vanish/view) for rejection and retry rules.

## Follow the decoding boundary

For the ordinary requests tested here, the receiver follows this path:

```mermaid
flowchart TD
    B[HTTP POST body] --> D[OTLP JSON decoder]
    D -->|Malformed JSON| E[HTTP 400]
    D -->|Decoded request| C{Span count}
    C -->|Zero| Z[HTTP 200 without a pipeline call]
    C -->|One or more| P[Call the traces pipeline]
    P --> R[Record the receiver outcome]
    R --> H[Return the HTTP outcome]
```

OTLP JSON receivers must ignore unknown message fields. If `resourceSpans` becomes `resourceSpan`, the decoder can ignore the entire misspelled member. Wrapping a correct request inside `{"data": ...}` has the same problem: `data` is not the trace export envelope. These are syntactically valid JSON documents that decode to empty OTLP requests. [Encoding rules](https://opentelemetry.io/docs/specs/otlp/#json-protobuf-encoding), [pinned request decoder](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/pdata/internal/generated_proto_exporttraceservicerequest.go).

In 0.166.0, the [trace receiver](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/receiver/otlpreceiver/internal/trace/otlp.go) returns early for these zero-span requests, before calling the pipeline or recording its accepted/refused outcome. Increasing internal log verbosity cannot make the debug exporter print spans that never reach it.

## Start an isolated receiver with visible output

Use a fresh directory and unused local ports. This fixture writes only synthetic data; its file exporter truncates the output file on startup by default.

```bash
probe_dir=$(mktemp -d /tmp/otel-empty-traces.XXXXXX)
cd "$probe_dir"
pwd
```

Save this as `collector.yaml` in that directory:

```yaml
receivers:
  otlp/probe:
    protocols:
      http:
        endpoint: 127.0.0.1:14318
exporters:
  file/probe:
    path: ./received.jsonl
    format: json
    flush_interval: 100ms
service:
  telemetry:
    metrics:
      readers:
        - pull:
            exporter:
              prometheus:
                host: 127.0.0.1
                port: 18888
  pipelines:
    traces:
      receivers: [otlp/probe]
      exporters: [file/probe]
    metrics:
      receivers: [otlp/probe]
      exporters: [file/probe]
```

The metrics pipeline deliberately enables `/v1/metrics` for the wrong-signal test. There are no processors that could filter the probe. The [file exporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/README.md) captures decoded telemetry as newline-delimited JSON; its format is version-dependent. The separate Prometheus listener exposes [Collector internal metrics](https://opentelemetry.io/docs/collector/internal-telemetry/#configure-internal-metrics).

```bash
otelcol-contrib --version
otelcol-contrib validate --config=collector.yaml
otelcol-contrib --config=collector.yaml
```

Wait for startup. In another terminal, change to the printed directory. Save the following as `probe.py` and run it once with `python3 probe.py`. It retains each request, response, and metrics snapshot. The HTTP helper bypasses inherited proxies and bounds each request to three seconds.

```python
import json
import secrets
import time
from pathlib import Path
from urllib.error import HTTPError
from urllib.request import ProxyHandler, Request, build_opener

http = build_opener(ProxyHandler({}))
start = time.time_ns()
trace_id, span_id = secrets.token_hex(16), secrets.token_hex(8)
span = {
    'traceId': trace_id, 'spanId': span_id, 'name': 'http-200-probe',
    'kind': 1, 'startTimeUnixNano': str(start),
    'endTimeUnixNano': str(start + 1_000_000),
}
valid = {'resourceSpans': [{
    'resource': {'attributes': [{
        'key': 'service.name', 'value': {'stringValue': 'otlp-empty-test'}
    }]},
    'scopeSpans': [{'scope': {'name': 'empty-request-probe'}, 'spans': [span]}],
}]}
Path('expected.json').write_text(json.dumps({'traceId': trace_id, 'spanId': span_id}))
cases = [
    ('valid', '/v1/traces', valid),
    ('empty-object', '/v1/traces', {}),
    ('empty-array', '/v1/traces', {'resourceSpans': []}),
    ('typo-envelope', '/v1/traces', {'resourceSpan': valid['resourceSpans']}),
    ('wrapped-envelope', '/v1/traces', {'data': valid}),
    ('wrong-signal-path', '/v1/metrics', valid),
    ('malformed-json', '/v1/traces', b'{'),
    ('missing-path', '/v1/trace', valid),
]


def metrics(label):
    with http.open('http://127.0.0.1:18888/metrics', timeout=3) as response:
        text = response.read().decode()
    Path(f'{label}.metrics').write_text(text)
    print(label, [line for line in text.splitlines()
                  if line.startswith(('otelcol_receiver_accepted_spans{',
                                      'otelcol_receiver_refused_spans{'))])


metrics('before')
for label, path, payload in cases:
    body = payload if isinstance(payload, bytes) else json.dumps(payload).encode()
    Path(f'{label}.request.json').write_bytes(body)
    request = Request('http://127.0.0.1:14318' + path, data=body,
                      headers={'Content-Type': 'application/json'})
    try:
        response = http.open(request, timeout=3)
    except HTTPError as error:
        response = error
    with response:
        body = response.read().decode()
        Path(f'{label}.response.txt').write_text(body)
        print(label, response.status, response.headers.get('Content-Type'), body)
    metrics(label)
```

## Compare responses with receiver counters

These were the observed results with the configuration above:

| Probe | HTTP result | Additional accepted spans | Additional refused spans |
| --- | --- | --- | --- |
| Valid one-span envelope | 200, empty `partialSuccess` | 1 | 0 |
| Empty object or empty `resourceSpans` array | 200, empty `partialSuccess` | 0 | 0 |
| Misspelled `resourceSpan` | 200, empty `partialSuccess` | 0 | 0 |
| Correct envelope under `data` | 200, empty `partialSuccess` | 0 | 0 |
| Trace envelope sent to enabled `/v1/metrics` | 200, empty `partialSuccess` | 0 | 0 |
| Malformed JSON (`{`) | 400, JSON error with code 3 | 0 | 0 |
| Unconfigured `/v1/trace` path | 404, plain-text response | 0 | 0 |

The wrong-signal request becomes an empty metrics request because `resourceSpans` is not a metrics envelope. Its HTTP 200 depends on the metrics route being enabled; an unavailable route is a different test.

The baseline created these series:

```text
otelcol_receiver_accepted_spans{receiver="otlp/probe",transport="http"} 1
otelcol_receiver_refused_spans{receiver="otlp/probe",transport="http"} 0
```

They remained unchanged for every subsequent probe. Before the baseline, neither series appeared. Missing series are not a reliable zero, and a failed scrape is not evidence of an empty receiver.

Malformed JSON also left `refused_spans` unchanged because the [HTTP handler](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/receiver/otlpreceiver/otlphttp.go) rejected decoding before invoking the trace receiver. Therefore, zero refused spans does not prove the submitted JSON was valid. Retain the status and response body as separate evidence.

## Verify the span itself

Stop the local Collector with Ctrl+C to flush the capture, then run this in the fixture directory:

```python
import json
from pathlib import Path

expected = json.loads(Path('expected.json').read_text())
documents = [json.loads(line) for line in Path('received.jsonl').read_text().splitlines()]
spans = [span for document in documents
         for resource in document.get('resourceSpans', [])
         for scope in resource.get('scopeSpans', [])
         for span in scope.get('spans', [])]
assert len(spans) == 1, f'Expected one captured span, got {len(spans)}'
assert all(spans[0][key] == value for key, value in expected.items())
print('Captured exactly one span with the expected trace and span IDs')
```

This passed in the local 0.166.0 test. It proves that the baseline decoded and reached this file exporter. It does not establish storage or search behavior at a remote backend.

## Move outward only after the baseline works

```mermaid
flowchart TD
    S[Send an identifiable valid span] --> A{Accepted counter increases?}
    A -->|No| I[Inspect envelope, encoding, route and Collector instance]
    A -->|Yes| F{Expected IDs at pipeline output?}
    F -->|No| P[Inspect processors, queues and export failures]
    F -->|Yes| B[Check backend ingestion, tenant, timestamps and indexing]
```

For a real deployment, compare fresh scrapes from the same Collector instance, receiver, and transport. Unrelated traffic can increase a counter without accepting your probe; use known IDs and a controlled diagnostic receiver when possible. Processor filtering can return success, so receiver acceptance is not an exported-span count.

Then repeat a new valid probe through the gateway and normal processing chain. Check the actual path, `Content-Type`, and request bytes at each boundary. An HTML 200 from a proxy is not an OTLP response, and JSON must be sent as `application/json`, not labeled as binary protobuf.

Once receiver acceptance is established, investigate asynchronous acknowledgment separately with the [queue acknowledgment guide](https://oneuptime.com/blog/post/2026-12-01-choose-otlp-acknowledgment-wait-for-result/view). Keep the valid baseline as a regression test: the expected span must survive, even when the HTTP response alone looks identical to an empty request.
