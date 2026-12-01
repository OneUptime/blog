# Parse Custom-Delimited Key-Value Log Fields with OTTL

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, OTTL, Log Processing, Troubleshooting

Description: Parse custom key-value log separators with OTTL, preserve existing attributes, and test quoting, duplicate keys, malformed pairs, and empty inputs.

Suppose a gateway emits this log body:

```text
service:=checkout||status:=200||message:="cache||hit"
```

You want searchable attributes, but splitting blindly on `||` would break the quoted message. OpenTelemetry Collector Contrib **0.166.0** provides `ParseKeyValue` with separate settings for the key/value delimiter and the delimiter between pairs.

The original [function request](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/30998) is closed. Use the released name `ParseKeyValue`, not the proposal's `ParseKeyValuePairs`. The examples below were validated and exercised with the 0.166.0 binary.

## Give Each Separator One Job

The [documented signature](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#parsekeyvalue) is `ParseKeyValue(target, delimiter, pair_delimiter)`, with both delimiter arguments optional.

| Argument | Default | This example |
|---|---|---|
| `target` | Required string | `log.body` |
| `delimiter` | `=` | `:=` |
| `pair_delimiter` | One space | `||` |

The separators are literal strings, including multi-character strings. `||` is not a regular expression. Empty separators and equal key/value and pair separators fail configuration validation.

The parser first separates pairs while respecting quoted regions, then splits each pair at its first key/value delimiter. It trims surrounding whitespace from keys and values. Parsed values are strings: `status:=200` does not become an integer, and `cached:=true` does not become a boolean. These steps are visible in the pinned [parser implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/internal/coreinternal/parseutils/parser.go).

```mermaid
flowchart LR
    A[Original string] --> B[Split pairs outside quotes]
    B --> C[Split each pair at first key delimiter]
    C --> D[Trim keys and values]
    D --> E[Map containing string values]
```

Default space splitting is not arbitrary whitespace splitting. In a local control, `a=1` followed by a tab and `b=2` became one `a` value containing the tab and `b=2`. Configure a literal tab separator when that is the actual format. Spaces next to newlines can make an input appear to support generic whitespace because splitting and trimming happen separately.

## Parse into Cache Before Merging Attributes

Create a fresh scratch directory and save this as `collector.yaml`. It receives only localhost traffic and writes the transformed records to a local file.

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:24318

processors:
  transform/key_values:
    error_mode: ignore
    log_statements:
      - context: log
        statements:
          - set(log.attributes["kv.parsed"], false)
          - set(log.cache["fields"], ParseKeyValue(log.body, ":=", "||")) where IsString(log.body)
          - merge_maps(log.attributes, log.cache["fields"], "insert") where IsMap(log.cache["fields"])
          - set(log.attributes["kv.parsed"], true) where IsMap(log.cache["fields"]) and Len(log.cache["fields"]) > 0

exporters:
  file:
    path: ./out.jsonl
    flush_interval: 100ms

service:
  telemetry:
    metrics:
      level: none
  pipelines:
    logs:
      receivers: [otlp]
      processors: [transform/key_values]
      exporters: [file]
```

The original body remains available. `insert` preserves existing attributes, so an established `service=gateway` attribute wins over `service:=checkout` in the body. Use `upsert` only when the parsed body should overwrite existing values; `update` changes existing keys without adding new ones. These are separate [merge policies](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#merge_maps).

With `error_mode: ignore`, a runtime parsing error is logged and processing continues. Cache receives no parsed map, so the merge is skipped and `kv.parsed` stays false. Non-string bodies skip the parsing statement. The [transform processor's error modes](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md#general-config) control runtime failures, not invalid configuration syntax.

```mermaid
flowchart TD
    A[Set parsed flag false] --> B{String body?}
    B -->|No| K[Keep original body]
    B -->|Yes| C[Parse into temporary cache]
    C -->|Error| D[Log error and skip merge]
    D --> K
    C -->|Map returned| E[Insert fields without overwriting attributes]
    E --> F{Map has entries?}
    F -->|Yes| G[Set parsed flag true]
    F -->|No| K
    G --> K
```

The flag means that a nonempty map was parsed, not that the record satisfies your application's schema. Required fields, allowed keys, and numeric ranges need their own checks.

## Exercise the Format's Boundaries

Validate and start the pinned binary from the scratch directory:

```bash
otelcol-contrib --version
otelcol-contrib validate --config collector.yaml
otelcol-contrib --config collector.yaml
```

After it reports readiness, save and run `send.py` in another terminal:

```python
import json
from pathlib import Path
from urllib.request import Request, ProxyHandler, build_opener

cases = {
    "valid": 'service:=checkout||status:=200||cached:=true||message:="cache||hit"||query:="a:=b"',
    "duplicate": "status:=200||status:=503",
    "empty_value": "user:=",
    "malformed": "status:=200||broken",
    "unclosed": 'message:="unterminated',
    "empty": "",
    "only_separators": "||||",
    "trim": 'note:="  spaced  "',
    "escaped_quotes": r'message:="say \"hi\""',
    "empty_key": ":=value",
}
records = [{"body": {"stringValue": body}, "attributes": [
    {"key": "case", "value": {"stringValue": name}},
    {"key": "service", "value": {"stringValue": "gateway"}},
]} for name, body in cases.items()]
request = Request(
    "http://127.0.0.1:24318/v1/logs",
    data=json.dumps({"resourceLogs": [{"scopeLogs": [
        {"logRecords": records}
    ]}]}).encode(),
    headers={"Content-Type": "application/json"},
)
with build_opener(ProxyHandler({})).open(request, timeout=3) as response:
    print(response.status)
Path("inputs.json").write_text(json.dumps(cases))
```

The sender bypasses inherited HTTP proxies. Wait for all ten records in `out.jsonl`, then stop this disposable Collector with Ctrl-C. An HTTP 200 alone cannot establish parsing success: this configuration intentionally retains malformed records.

These are the observed outcomes on 0.166.0:

| Input detail | Outcome |
|---|---|
| Quoted `cache||hit` | One value containing `||`; surrounding quotes removed |
| Value `a:=b` | Embedded key/value delimiter retained |
| Duplicate `status` | Last occurrence wins: string `503` |
| `user:=` | Empty string value accepted |
| `status:=200||broken` | Parsing error; no partial `status` attribute merged |
| Unclosed quote or empty input | Parsing error; original body retained |
| Only pair separators | Empty map returned; the flag stays false |
| Quoted leading/trailing spaces | Trimmed; result is `spaced` |
| Backslash-escaped quote | Backslash remains in the resulting value |
| Empty key | Accepted by the parser; schema validation must reject it if inappropriate |

Duplicate handling happens inside the parsed map, before `merge_maps`. Choosing `insert` does not make the parser keep the first duplicate from the body.

## Verify Exported Values, Not Just Log Messages

Save this as `verify.py` and run `python3 verify.py`. It checks the original bodies, attribute types, collision policy, and negative cases.

```python
import json
from pathlib import Path

inputs = json.loads(Path("inputs.json").read_text())
expected = {
    "valid": (True, {"status": "200", "cached": "true",
                     "message": "cache||hit", "query": "a:=b"}),
    "duplicate": (True, {"status": "503"}),
    "empty_value": (True, {"user": ""}),
    "malformed": (False, {}), "unclosed": (False, {}),
    "empty": (False, {}), "only_separators": (False, {}),
    "trim": (True, {"note": "spaced"}),
    "escaped_quotes": (True, {"message": r'say \"hi\"'}),
    "empty_key": (True, {"": "value"}),
}
seen = set()
for line in Path("out.jsonl").read_text().splitlines():
    for resource in json.loads(line).get("resourceLogs", []):
        for scope in resource.get("scopeLogs", []):
            for record in scope.get("logRecords", []):
                attrs = {}
                for attribute in record["attributes"]:
                    key = attribute.get("key", "")
                    assert key not in attrs, f"Duplicate attribute: {key!r}"
                    field = "boolValue" if key == "kv.parsed" else "stringValue"
                    value = attribute["value"]
                    assert set(value) == {field}, (key, value)
                    expected_type = bool if field == "boolValue" else str
                    assert type(value[field]) is expected_type, (key, value)
                    attrs[key] = value[field]
                name = attrs["case"]
                assert name not in seen
                seen.add(name)
                parsed, fields = expected[name]
                assert attrs == {"case": name, "service": "gateway",
                                 "kv.parsed": parsed, **fields}
                assert record["body"] == {"stringValue": inputs[name]}
assert seen == set(expected)
print("All ten records preserved their bodies and expected attributes")
```

OTLP JSON can omit an empty key's default value, which is why the verifier reads a missing `key` as `""`. Production rules should normally allow known field names rather than accepting an empty key just because parsing succeeded.

Finally, quoting support does not make this a general CSV or logfmt compatibility guarantee. The [upstream tests](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_parse_key_value_test.go) cover specific quoting behavior. Escapes are not generally decoded, and a backslash before an unquoted pair separator does not protect it from splitting. Test the producer's actual format, preserve its raw body during migration, and convert selected string values to numeric types only after validating their meaning.
