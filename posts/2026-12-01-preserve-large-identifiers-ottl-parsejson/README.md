# Preserve Large Identifiers When Using OTTL ParseJSON

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, OTTL, JSON, Log Processing

Description: Preserve large JSON identifiers in OTTL by emitting strings at source, retaining raw log bodies, and verifying nested values and exact OTLP types.

If an order or event identifier must survive exactly, emit it as a JSON string before it reaches `ParseJSON`:

```json
{
  "record_id": "9007199254740993",
  "child": {"id": "9007199254740995"},
  "related": ["9007199254740993", "9007199254740994"],
  "attempt": 2
}
```

This is a producer schema change. Converting a number to a string after it has already rounded cannot restore the original digits. Keep the identifier exact in the application too: converting an already-rounded JavaScript `Number` to a string is too late. Obtain the original string or convert an exact integer representation before serialization.

This guide tests **Collector Contrib 0.166.0**, including nested JSON, conversion attempts, and raw-body retention.

## Find the Precision Boundary

The pinned [ParseJSON reference](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#parsejson) maps JSON numbers to `float64`. That applies recursively to numbers inside objects and arrays, even when the source token contains only integer digits. The [implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_parse_json.go) exposes only the target argument; there is no numeric-mode option in this release.

Binary64 can represent every integer whose absolute value is at most `2^53`, but adjacent integers stop being distinguishable beyond that boundary. [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259#section-6) identifies `[-(2^53-1), 2^53-1]` as the interoperable exact-integer range.

These values were checked against the running Collector:

| JSON number token | Parsed numeric value | Exact? |
|---|---|---|
| `9007199254740991` | `9007199254740991` | Yes |
| `9007199254740992` | `9007199254740992` | Yes |
| `9007199254740993` | `9007199254740992` | No |
| `9007199254740994` | `9007199254740994` | Yes |
| `-9007199254740993` | `-9007199254740992` | No |

Some larger integers remain exactly representable; the problem is losing the guarantee for consecutive identifiers. Two different IDs can become the same value without a parsing error.

```mermaid
flowchart LR
    A[Numeric token 9007199254740993] --> B[ParseJSON produces rounded double]
    B --> C[Int or String preserves the rounded value]
    D[Quoted identifier with exact digits] --> E[ParseJSON produces string]
    E --> F[Exact identifier survives]
```

`Int()` changes the parsed value's type, and `String()` changes its representation. Neither recovers information from the rounded value alone. If you still have the original JSON text, its original digits can be recovered with a parser that preserves those integer tokens.

## Retain the Raw Body and Promote Only String IDs

Create a fresh scratch directory and save this as `collector.yaml`. It has two local paths: `logs/preserved` is the defensive extraction pattern; `logs/diagnostic` deliberately exposes the parsed values and failed conversion attempts for comparison.

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:25618

processors:
  transform/preserve:
    error_mode: propagate
    log_statements:
      - context: log
        statements:
          - delete_key(log.attributes, "parsed.record_id")
          - set(log.attributes["parsed.id_is_string"], false)
          - set(log.cache["document"], ParseJSON(log.body)) where IsString(log.body)
          - set(log.attributes["parsed.record_id"], log.cache["document"]["record_id"]) where IsMap(log.cache["document"]) and IsString(log.cache["document"]["record_id"])
          - set(log.attributes["parsed.id_is_string"], true) where IsMap(log.cache["document"]) and IsString(log.cache["document"]["record_id"])
  transform/diagnostic:
    error_mode: propagate
    log_statements:
      - context: log
        statements:
          - set(log.body, ParseJSON(log.body)) where IsString(log.body)
          - set(log.attributes["probe.int_after_parse"], Int(log.body["record_id"])) where IsMap(log.body) and IsDouble(log.body["record_id"])
          - set(log.attributes["probe.string_after_parse"], String(log.body["record_id"])) where IsMap(log.body) and IsDouble(log.body["record_id"])

exporters:
  file/preserved:
    path: ./preserved.jsonl
    flush_interval: 100ms
  file/diagnostic:
    path: ./diagnostic.jsonl
    flush_interval: 100ms

service:
  telemetry:
    metrics:
      level: none
  pipelines:
    logs/preserved:
      receivers: [otlp]
      processors: [transform/preserve]
      exporters: [file/preserved]
    logs/diagnostic:
      receivers: [otlp]
      processors: [transform/diagnostic]
      exporters: [file/diagnostic]
```

Use the preservation pattern for a stream whose string bodies are valid JSON objects. It parses into temporary cache, leaves `log.body` unchanged, and promotes `record_id` only when it is already a string. Reserve `parsed.record_id` and `parsed.id_is_string` for this transform. Clearing the output ID first prevents a missing or numeric source from leaving an older, misleading attribute in place.

```mermaid
flowchart TD
    A[Original JSON body retained] --> B[Parse a temporary document]
    B --> C{record_id is a string?}
    C -->|Yes| D[Copy exact string to reserved attribute]
    C -->|No| E[Leave output ID absent and mark false]
    D --> F[Export original body and explicit type result]
    E --> F
```

The marker checks type only. An empty string still passes; business rules for length, character set, and identifier existence are separate. Malformed JSON and top-level scalar JSON produce errors with `error_mode: propagate`. This configuration does not silently repair them.

The diagnostic path is only for this controlled experiment. Its `Int()` probe uses values within signed 64-bit range; it is not an overflow-safe conversion recipe. Remove that path when adapting the preservation pattern for production.

## Exercise Numeric, String, and Nested Inputs

Save this as `send.py`. Python constructs the integer tokens exactly, then places the JSON document inside an OTLP string body. This avoids losing digits in the test sender before the Collector receives them.

```python
import json
from pathlib import Path
from urllib.request import Request, ProxyHandler, build_opener

large = 9007199254740993
numeric = {"record_id": large, "child": {"id": large + 2},
           "related": [large, large + 1], "attempt": 2}
quoted = {"record_id": str(large), "child": {"id": str(large + 2)},
          "related": [str(large), str(large + 1)], "attempt": 2}
documents = {
    "numeric": numeric,
    "quoted": quoted,
    "unsigned_string": {"record_id": "18446744073709551615"},
    "leading_zero": {"record_id": "0009007199254740993"},
    "missing": {"message": "no identifier"},
}
records = [{"timeUnixNano": "1796126460000000000", "traceId": f"{n:032x}", "spanId": f"{n:016x}",
            "body": {"stringValue": json.dumps(document, separators=(",", ":"))},
            "attributes": [{"key": "case", "value": {"stringValue": name}}]}
           for n, (name, document) in enumerate(documents.items(), 1)]
payload = {"resourceLogs": [{"resource": {"attributes": [
    {"key": "service.name", "value": {"stringValue": "checkout"}}]},
    "scopeLogs": [{"scope": {"name": "demo.identifiers"}, "logRecords": records}]}]}
Path("inputs.json").write_text(json.dumps(payload))
request = Request("http://127.0.0.1:25618/v1/logs", json.dumps(payload).encode(),
                  {"Content-Type": "application/json"})
with build_opener(ProxyHandler({})).open(request, timeout=10) as response:
    assert response.status == 200
    response.read()
print("Sent numeric, quoted, unsigned-string, leading-zero, and missing-ID cases")
```

Run the pinned Contrib binary in that directory:

```bash
otelcol-contrib --version
otelcol-contrib validate --config=collector.yaml
otelcol-contrib --config=collector.yaml
```

After it reports readiness, send the fixture from a second terminal in the same directory:

```bash
python3 send.py
```

Stop this Collector with Ctrl-C and wait for shutdown so both file exporters close their output. Save the following as `verify.py`:

```python
import copy
import json
from decimal import Decimal
from pathlib import Path

source = json.loads(Path("inputs.json").read_text())
original = source["resourceLogs"][0]["scopeLogs"][0]["logRecords"]
def attrs(record):
    pairs = record.get("attributes", [])
    keys = [a["key"] for a in pairs]
    assert len(keys) == len(set(keys)), "Duplicate attribute keys"
    return {a["key"]: a["value"] for a in pairs}

def records(filename):
    docs = [json.loads(line) for line in Path(filename).read_text().splitlines()]
    assert len(docs) == 1
    assert len(docs[0]["resourceLogs"]) == 1
    resource = docs[0]["resourceLogs"][0]
    assert resource["resource"] == source["resourceLogs"][0]["resource"]
    assert len(resource["scopeLogs"]) == 1
    scope = resource["scopeLogs"][0]
    assert scope["scope"] == source["resourceLogs"][0]["scopeLogs"][0]["scope"]
    result = {attrs(r)["case"]["stringValue"]: r for r in scope["logRecords"]}
    assert len(result) == len(scope["logRecords"]) == len(original)
    return result

def parsed_value(value):
    if isinstance(value, dict):
        return {"kvlistValue": {"values": [{"key": k, "value": parsed_value(v)} for k, v in value.items()]}}
    if isinstance(value, list):
        return {"arrayValue": {"values": [parsed_value(v) for v in value]}}
    if isinstance(value, str):
        return {"stringValue": value}
    return {"doubleValue": float(value)}

def normalize(value):
    if isinstance(value, list): return [normalize(v) for v in value]
    if not isinstance(value, dict): return value
    out = {k: normalize(v) for k, v in value.items()}
    if "kvlistValue" in out:
        pairs = out["kvlistValue"]["values"]
        assert len({a["key"] for a in pairs}) == len(pairs)
        pairs.sort(key=lambda a: a["key"])
    return out

preserved, diagnostic = records("preserved.jsonl"), records("diagnostic.jsonl")
for before in original:
    case = attrs(before)["case"]["stringValue"]
    document = json.loads(before["body"]["stringValue"])
    is_string = isinstance(document.get("record_id"), str)
    expected_attrs = attrs(before) | {"parsed.id_is_string": {"boolValue": is_string}}
    if is_string: expected_attrs["parsed.record_id"] = {"stringValue": document["record_id"]}
    assert attrs(preserved[case]) == expected_attrs
    assert {k: v for k, v in preserved[case].items() if k != "attributes"} == {k: v for k, v in before.items() if k != "attributes"}
    expected = copy.deepcopy(before)
    expected_document = document if case != "numeric" else {
        "record_id": 9007199254740992, "child": {"id": 9007199254740996},
        "related": [9007199254740992, 9007199254740994], "attempt": 2}
    expected["body"] = parsed_value(expected_document)
    if case == "numeric":
        expected["attributes"] += [
            {"key": "probe.int_after_parse", "value": {"intValue": "9007199254740992"}},
            {"key": "probe.string_after_parse", "value": attrs(diagnostic[case])["probe.string_after_parse"]}]
        text = attrs(diagnostic[case])["probe.string_after_parse"]
        assert set(text) == {"stringValue"}
        assert Decimal(text["stringValue"]) == Decimal("9007199254740992")
    assert attrs(diagnostic[case]) == attrs(expected)
    assert normalize({k: v for k, v in diagnostic[case].items() if k != "attributes"}) == normalize({k: v for k, v in expected.items() if k != "attributes"})
print("PASS: raw bodies and string IDs exact; numeric IDs rounded recursively; conversions did not restore digits")
```

```bash
python3 verify.py
```

The verifier checks the OTLP types, not just displayed digits. A preserved identifier must be `stringValue`; a number parsed by `ParseJSON` becomes `doubleValue`. The fixture also checks the raw body, native log trace/span IDs, timestamps, nested objects, and arrays. The verifier ignores map ordering and rejects duplicate keys in OTLP maps and attribute lists.

On 0.166.0, numeric `9007199254740993` became `9007199254740992`, and nested `9007199254740995` became `9007199254740996`. Both conversion probes retained the already-rounded value. Quoted identifiers, the unsigned-64-bit-sized string, and leading zeros survived exactly. Separate negative controls that rounded a preserved string, changed its OTLP type, or modified the raw body all failed verification. Use a fresh directory for each repeat.

## Keep Typed OTLP Integers Separate from JSON Number Parsing

A native OTLP `intValue` is a signed 64-bit integer. Its decimal string spelling in [OTLP JSON encoding](https://opentelemetry.io/docs/specs/otlp/#json-protobuf-encoding) does not turn it into an ordinary string attribute, nor does it pass through `ParseJSON` automatically. A separate local control preserved native `intValue` `9223372036854775807` exactly when the already-structured body bypassed parsing.

That is a different path from a numeric token inside a JSON log string. Retain typed data when your producer and consumers support it; use strings for identifiers whose digits, leading zeros, or range must remain portable across JSON consumers. Do not stringify a rounded number and label it as repaired, or use regular expressions to rewrite arbitrary JSON numeric fields. Fix the schema while the original value is still available, and check exact types and digits at the receiving boundary.
