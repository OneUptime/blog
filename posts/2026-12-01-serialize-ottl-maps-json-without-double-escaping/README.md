# Serialize OTTL Maps as JSON Without Double-Escaping Nested Values

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, OTTL, JSON, Log Processing

Description: Serialize structured log bodies with OTTL String(), distinguish valid JSON escaping from nested JSON strings, and verify the decoded values locally.

When a downstream consumer requires JSON text, serialize the complete map with `String(log.body)`. Keep nested objects as maps until that final step. If the consumer already accepts structured OTLP bodies, leave the body structured instead.

This guide uses **OpenTelemetry Collector Contrib 0.166.0**. Its [String documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#string) explicitly supports maps as JSON object strings and slices as JSON array strings. `String()` is not a universal JSON encoder for arbitrary values: an existing string is returned unchanged, and a missing value returns nil.

As of December 1, 2026, [issue 49715](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49715) remains an enhancement request. Its proposed [ToJSON implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/49724) was closed without merging. The 0.166.0 binary rejects `ToJSON()` as an undefined function; a proposal's examples are not a released API.

## Identify Which Layer Contains the String

These two JSON documents have different schemas:

```json
{"payload":{"ok":true}}
```

```json
{"payload":"{\"ok\":true}"}
```

After parsing the first document, `payload` is an object. After parsing the second, it is a string containing another JSON document. A serializer must escape the second value's quotes because they are string contents. Calling `String()` again on an existing string leaves it unchanged; the extra layer here comes from serializing a child separately before placing it in the outer map.

There is another legitimate layer: an OTLP JSON envelope can carry the entire body as a string:

```json
{"body":{"stringValue":"{\"payload\":{\"ok\":true}}"}}
```

Decode the envelope, then decode `body.stringValue`: `payload` is already an object. The visible escapes were necessary for transporting JSON text inside another JSON document. The [logs data model](https://opentelemetry.io/docs/specs/otel/logs/data-model/#field-body) permits structured and string bodies, while [OTLP JSON encoding](https://opentelemetry.io/docs/specs/otlp/#json-protobuf-encoding) defines the surrounding transport representation.

```mermaid
flowchart LR
    A[Native body map] -->|String| B[JSON body text]
    B --> C[OTLP JSON envelope]
    C -->|Decode envelope| D[Body text recovered]
    D -->|Parse body JSON| E[Native nested objects]
```

Do not remove backslashes with a replacement rule. That can damage quotes, Windows paths, newlines, and genuine backslashes without fixing the underlying field type.

## Capture Both Representations Locally

Create a fresh scratch directory and save this as `collector.yaml`. The two pipelines capture the same records before and after serialization.

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:24318

processors:
  transform/json_text:
    error_mode: propagate
    log_statements:
      - context: log
        statements:
          - set(log.body, String(log.body)) where IsMap(log.body)

exporters:
  file/structured:
    path: ./structured.jsonl
    flush_interval: 100ms
  file/text:
    path: ./text.jsonl
    flush_interval: 100ms

service:
  telemetry:
    metrics:
      level: none
  pipelines:
    logs/structured:
      receivers: [otlp]
      exporters: [file/structured]
    logs/text:
      receivers: [otlp]
      processors: [transform/json_text]
      exporters: [file/text]
```

The guard converts map bodies only. Plain text remains plain text; this rule does not promise that every output body contains JSON. The [pinned implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/expression.go) serializes a map's native contents rather than independently converting each child to a string.

Validate and start the pinned executable from that directory:

```bash
otelcol-contrib --version
otelcol-contrib validate --config collector.yaml
otelcol-contrib --config collector.yaml
```

Once it reports readiness, save and run `send.py` in another terminal. This constructs actual OTLP map bodies, including one deliberately pre-encoded nested field.

```python
import json
from pathlib import Path
from urllib.request import Request, ProxyHandler, build_opener

event = {
    "message": 'invoice "paid"\nready',
    "path": r"C:\invoices\paid.json",
    "payload": {
        "items": [{"sku": "A-17", "qty": 2}],
        "ok": True, "error": None, "ratio": 1.25,
        "empty": {}, "tags": [],
    },
}

def any_value(value):
    if value is None:
        return {}
    if isinstance(value, bool):
        return {"boolValue": value}
    if isinstance(value, int):
        return {"intValue": str(value)}
    if isinstance(value, float):
        return {"doubleValue": value}
    if isinstance(value, str):
        return {"stringValue": value}
    if isinstance(value, list):
        return {"arrayValue": {"values": [any_value(v) for v in value]}}
    return {"kvlistValue": {"values": [
        {"key": k, "value": any_value(v)} for k, v in value.items()
    ]}}

variants = {
    "native": event,
    "preencoded": dict(event, payload=json.dumps(event["payload"])),
    "plain": "ordinary text",
}
records = [{"body": any_value(body), "attributes": [
    {"key": "case", "value": {"stringValue": name}}
]} for name, body in variants.items()]
request = Request(
    "http://127.0.0.1:24318/v1/logs",
    data=json.dumps({"resourceLogs": [{"scopeLogs": [
        {"logRecords": records}
    ]}]}).encode(),
    headers={"Content-Type": "application/json"},
)
with build_opener(ProxyHandler({})).open(request, timeout=3) as response:
    print(response.status)
Path("expected.json").write_text(json.dumps(event))
```

The sender uses dummy data and ignores inherited HTTP proxies. Its HTTP status is only an initial check; inspect the emitted records too. Wait for all three records in both files, then stop this disposable Collector with Ctrl-C.

## Assert Types After Decoding

Save this as `verify.py` and run `python3 verify.py`. The file exporter writes OTLP envelopes, so the verifier decodes that envelope before parsing the JSON body.

```python
import json
import sys
from pathlib import Path

def bodies(filename):
    result = {}
    for line in Path(filename).read_text().splitlines():
        for resource in json.loads(line).get("resourceLogs", []):
            for scope in resource.get("scopeLogs", []):
                for record in scope.get("logRecords", []):
                    attrs = {a["key"]: a["value"]["stringValue"]
                             for a in record["attributes"]}
                    assert attrs["case"] not in result
                    result[attrs["case"]] = record["body"]
    assert set(result) == {"native", "preencoded", "plain"}
    return result

before, after = bodies("structured.jsonl"), bodies("text.jsonl")
expected = json.loads(Path("expected.json").read_text())
assert "kvlistValue" in before["native"]
native = json.loads(after["native"]["stringValue"])
assert native == expected
assert isinstance(native["payload"], dict)
assert native["payload"]["ok"] is True
assert native["payload"]["error"] is None
assert type(native["payload"]["items"][0]["qty"]) is int
assert type(native["payload"]["ratio"]) is float
other = json.loads(after["preencoded"]["stringValue"])
if "--repaired" in sys.argv:
    assert other == expected and isinstance(other["payload"], dict)
else:
    assert isinstance(other["payload"], str)
    assert json.loads(other["payload"]) == expected["payload"]
assert after["plain"] == before["plain"] == {"stringValue": "ordinary text"}
print("Body types and decoded values match the expected contract")
```

| Case | Body after the envelope is decoded | Nested `payload` after one body parse |
|---|---|---|
| Native map | JSON string | Object |
| Map with pre-encoded payload | JSON string | String requiring another parse |
| Plain text | Original string | Not a JSON document |

All three controls passed on 0.166.0. Quotes, backslashes, newlines, arrays, empty containers, null, booleans, and the fixture's small numeric values survived the native-map conversion.

## Repair Only Fields That Are Contractually JSON

If `payload` is defined by your producer's schema as a JSON object, parse that specific string before serializing the outer map. Replace the processor's statement list with:

```yaml
statements:
  - set(log.cache["payload"], ParseJSON(log.body["payload"])) where IsMap(log.body) and IsString(log.body["payload"])
  - set(log.body["payload"], log.cache["payload"]) where IsMap(log.body) and IsMap(log.cache["payload"])
  - set(log.body, String(log.body)) where IsMap(log.body)
```

```mermaid
flowchart TD
    A[Inspect payload type] --> B{Native object?}
    B -->|Yes| C[Keep the object]
    B -->|No| D{Schema defines JSON object text?}
    D -->|Yes| E[Parse and check object type]
    D -->|No| F[Keep the original value]
    C --> G[Serialize the complete body once]
    E --> G
    F --> G
```

Repeat the run in a fresh directory, then use `python3 verify.py --repaired`. The local repaired run made both payloads objects. The cache guard promotes only parsed maps. Malformed JSON errors propagate with this configuration; `IsString` alone does not establish valid JSON.

The pinned [ParseJSON implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_parse_json.go) accepts top-level objects or arrays, not arbitrary scalar JSON, and converts JSON numbers through `float64`. Large integers can lose precision during this parsing step. Keep identifiers as strings when exact digits matter; do not parse and reserialize an already structured map unnecessarily.

Avoid recursively guessing which strings contain JSON. A quoted customer message may intentionally look like an object. Likewise, [ToKeyValueString](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#tokeyvaluestring) produces key-value text, not a replacement JSON document. Choose the representation your consumer expects and verify decoded values at that boundary.
