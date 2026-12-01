# How to Separate OTTL Evaluation Errors from Unmatched Records in the Alpha OpenTelemetry Routing Connector

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Collector, OTTL, Routing

Description: Test false routing conditions separately from OTTL runtime failures, verify later-route behavior, and understand propagation with mixed log payloads.

---

A record in a fallback destination does not prove that every routing condition evaluated successfully. A condition can return false, or it can fail while reading or converting a value. Those outcomes can produce the same destination but mean different things operationally.

This guide uses **otelcol-contrib v0.166.0**. The routing connector is alpha, and its implementation matters: behavior described for the transform processor does not automatically apply to routing.

## Build a fixture with three outcomes

Use a condition that selects JSON objects:

```text
IsMap(ParseJSON(log.body))
```

An object body such as `{"message":"valid"}` matches. A JSON array, `[]`, parses successfully but does not match. The string `{broken` produces a parsing error. Checking `IsString(log.body)` would protect against a non-string input, but would not make malformed JSON valid. The [ParseJSON implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_parse_json.go) reports conversion failures.

Save this disposable configuration as `collector.yaml`. Use fresh output files for each run so previous results cannot inflate counts:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:14318
connectors:
  routing:
    error_mode: ignore
    default_pipelines: [logs/default]
    table:
      - context: log
        condition: IsMap(ParseJSON(log.body))
        action: move
        pipelines: [logs/objects]
      - context: log
        condition: 'true'
        action: move
        pipelines: [logs/later]
exporters:
  file/objects:
    path: ./objects.jsonl
  file/later:
    path: ./later.jsonl
  file/default:
    path: ./default.jsonl
service:
  telemetry:
    metrics:
      level: none
  pipelines:
    logs/in:
      receivers: [otlp]
      exporters: [routing]
    logs/objects:
      receivers: [routing]
      exporters: [file/objects]
    logs/later:
      receivers: [routing]
      exporters: [file/later]
    logs/default:
      receivers: [routing]
      exporters: [file/default]
```

Internal metrics are disabled only to keep this local experiment self-contained. Production monitoring should remain enabled.

Validate and start the pinned Collector:

```bash
otelcol-contrib validate --config collector.yaml
otelcol-contrib --config collector.yaml
```

Send all three records in one request from another terminal:

```python
import json
import urllib.error
import urllib.request

cases = [
    ("object", '{"message":"valid"}'),
    ("array", "[]"),
    ("malformed", "{broken"),
]
records = [{
    "body": {"stringValue": body},
    "attributes": [{"key": "test.id", "value": {"stringValue": name}}],
} for name, body in cases]
payload = {"resourceLogs": [{"scopeLogs": [{"logRecords": records}]}]}
request = urllib.request.Request(
    "http://127.0.0.1:14318/v1/logs",
    data=json.dumps(payload).encode(),
    headers={"Content-Type": "application/json"},
)
try:
    with urllib.request.urlopen(request, timeout=10) as response:
        print(response.status, response.read().decode())
except urllib.error.HTTPError as error:
    print(error.code, error.read().decode())
```

## Compare the modes using the same payload

Stop the Collector gracefully before inspecting the file output. Count nested log records, not JSON lines: one exported envelope can contain several records.

These are the measured results with v0.166.0 and the configuration above:

| `error_mode` | Objects | Later rule | Default | HTTP response |
|---|---:|---:|---:|---|
| `ignore` | 1 | 2 | 0 | 200 |
| `silent` | 1 | 2 | 0 | 200 |
| `propagate` | 0 | 0 | 0 | 503 with parsing error |

Both the valid array and malformed body reach the later catch-all in the tolerant modes. Removing that catch-all sends those two records to default instead. The default file therefore mixes ordinary nonmatches with evaluation failures; it is not a dedicated error queue.

The [routing documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/README.md) describes tolerant errors in terms of default routing. The pinned [logs implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/logs.go) continues evaluating subsequent routes before handling the remainder. Test that distinction when a later rule could send malformed data somewhere unexpected.

## Do not infer error visibility from the mode name

At the default log level, this fixture emitted no evaluation warning under either `ignore` or `silent`. In this release, the logs connector accumulates evaluation errors without an explicit warning call in that path. A transform-processor table saying that `ignore` logs errors is insufficient evidence for this connector.

When distinguishing bad data matters, normalize it before routing and add an explicit, tested validity attribute, or instrument the producer's parsing failures. Route that attribute to a review destination. Merely naming a fallback pipeline `logs/errors` does not classify its contents.

With `propagate`, the mixed request failed before destination delivery. Even the valid matching object did not reach its file. The exact upstream response depends on the receiver and surrounding processors; the 503 above is the observed direct OTLP/HTTP case, not a universal promise about retries or durability.

Configuration syntax errors are a separate category. A misspelled function can prevent startup regardless of `error_mode`. Validate configuration, then send malformed runtime inputs. Both checks are necessary to know what the router actually does.
