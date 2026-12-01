# Fix Map and String Type Errors in OTTL ExtractPatterns

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, OTTL, Log Processing, Troubleshooting

Description: Fix OTTL ExtractPatterns type errors by selecting named captures, guarding empty results, and preserving existing log fields with verified Collector examples.

`ExtractPatterns` returns a map, even when your regex has only one named capture. To write a native string field, select the capture from that map first.

For a matching input such as `level=warn`, this expression returns the string `WARN`:

```ottl
ToUpperCase(ExtractPatterns(log.body, "^level=(?P<level>[a-z]+)$")["level"])
```

The brackets belong after the `ExtractPatterns(...)` call and before the enclosing converter's closing parenthesis. [OTTL's converter grammar](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/LANGUAGE.md#converters) supports indexing a converter's returned map.

Mixed log streams need additional guards. This guide uses **Collector Contrib 0.166.0** and tests matches, nonmatches, optional captures, and nonstring bodies.

## Follow the Value's Type

A statement that assigns the entire result to `log.severity_text` fails because that field requires a string. Passing the map directly to `ToUpperCase` also fails. The local tests produced these errors:

```text
expects string but got pcommon.Map
expected string but got pcommon.Map
```

A log attribute can hold a map, so storing the extraction result in `log.attributes["parsed"]` has a different contract. The [log context reference](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/ottllog/README.md) lists native field types and attribute paths.

```mermaid
flowchart LR
    A[Log body string] --> B[ExtractPatterns]
    B --> C[Map of named captures]
    C --> D[Select level]
    D --> E[String warn]
    E --> F[ToUpperCase]
    F --> G[Native severity text WARN]
```

`String(ExtractPatterns(...))` is not capture selection. In this release, [`String`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#string) serializes maps as JSON. The result might be `{"level":"warn"}`, which fits a string field but is the wrong severity text.

## Handle Missing and Empty Captures Separately

The [ExtractPatterns implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_extract_patterns.go) returns string values for named captures. It uses the first regex match; the anchors in this example require the entire body to match.

| Input condition | Extraction result | Safe action here |
|---|---|---|
| Named group matches text | Map containing that string | Write the selected value |
| Regex does not match | Empty map | Preserve existing fields |
| Optional group does not participate | Named key containing `""` | Preserve existing field |
| Group matches an empty string | Named key containing `""` | Preserve existing field |
| Body is a map or integer | String conversion error if called | Skip extraction with `IsString` |

`IsString` alone accepts an empty capture. Add a nonempty check when an empty value should not replace existing data.

Direct converter-result indexing also needs care: in 0.166.0, indexing a missing key in `ExtractPatterns(...)["level"]` produced `key not found in map`. The configuration below instead stores the map in the record's cache and checks the cached path before using it.

```mermaid
flowchart TD
    A[Current log record] --> B{Body is a string?}
    B -->|No| G[Preserve existing fields]
    B -->|Yes| C[Extract into record cache]
    C --> D{Selected capture is a nonempty string?}
    D -->|No| G
    D -->|Yes| E[Update that destination field]
    E --> F[Export original body and IDs with selected edits]
    G --> F
```

## Extract Once and Update Only Selected Fields

Create a fresh scratch directory and save this as `collector.yaml`. This example treats a nonempty captured request ID as authoritative; absent or empty captures preserve an existing ID. It leaves the original body intact.

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:25718

processors:
  transform/captures:
    error_mode: propagate
    log_statements:
      - context: log
        shared_cache: false
        statements:
          - >-
            set(log.cache["fields"], ExtractPatterns(log.body, "^level=(?P<level>[A-Za-z]+)(?: request_id=(?P<request_id>[a-z0-9-]*))? message=(?P<message>.*)$")) where IsString(log.body)
          - set(log.severity_text, ToUpperCase(log.cache["fields"]["level"])) where IsMap(log.cache["fields"]) and IsString(log.cache["fields"]["level"]) and log.cache["fields"]["level"] != ""
          - set(log.attributes["app.request_id"], log.cache["fields"]["request_id"]) where IsMap(log.cache["fields"]) and IsString(log.cache["fields"]["request_id"]) and log.cache["fields"]["request_id"] != ""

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
      processors: [transform/captures]
      exporters: [file]
```

The extraction and both consumers stay in one log-context statement group. `shared_cache: false` keeps the ordinary cache scoped to the current record; a structured body following a matched record must not reuse that earlier record's captures. See the [transform processor's cache configuration](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md).

The folded YAML scalar (`>-`) keeps the first statement a string despite the regex's colon followed by a space. YAML parsing, OTTL parsing, and runtime value types are separate checks.

This changes **severity text only**. It does not map `severity_number` automatically. The fixture leaves numeric severity unset; an application that supplies it needs a separate, consistent severity mapping policy.

`error_mode: propagate` makes unexpected processing errors visible. The guards handle the expected nonmatch and nonstring cases without relying on ignored errors.

## Verify the Exported Records

Use the Contrib 0.166.0 executable in your path. In the scratch directory, validate the configuration and start the Collector:

```bash
otelcol-contrib --version
otelcol-contrib validate --config=collector.yaml
otelcol-contrib --config=collector.yaml
```

Wait for the Collector's ready message. Save this as `send.py` and run it from another terminal in the same directory:

```python
import json
from pathlib import Path
from urllib.request import Request, ProxyHandler, build_opener

cases = [
    ("match", {"stringValue": "level=warn request_id=req-42 message=Slow upstream"}, "old-id"),
    ("no_match", {"stringValue": "unstructured message"}, "keep-no-match"),
    ("optional_absent", {"stringValue": "level=error message=Connection refused"}, "keep-optional"),
    ("optional_empty", {"stringValue": "level=info request_id= message=No identifier"}, None),
    ("second_match", {"stringValue": "level=info request_id=0042 message=Accepted"}, None),
    ("structured", {"kvlistValue": {"values": [
        {"key": "message", "value": {"stringValue": "level=error message=Structured"}}]}}, "keep-map"),
    ("integer", {"intValue": "42"}, None),
]
records = []
for n, (name, body, existing_id) in enumerate(cases, 1):
    attributes = [{"key": "case", "value": {"stringValue": name}}]
    if existing_id is not None:
        attributes.append({"key": "app.request_id", "value": {"stringValue": existing_id}})
    records.append({"timeUnixNano": "1796126460000000000", "traceId": f"{n:032x}",
        "spanId": f"{n:016x}", "severityText": "EXISTING", "body": body, "attributes": attributes})
payload = {"resourceLogs": [{"resource": {"attributes": [
    {"key": "service.name", "value": {"stringValue": "checkout"}}]},
    "scopeLogs": [{"scope": {"name": "demo.captures"}, "logRecords": records}]}]}
Path("inputs.json").write_text(json.dumps(payload))
request = Request("http://127.0.0.1:25718/v1/logs", json.dumps(payload).encode(),
                  {"Content-Type": "application/json"})
with build_opener(ProxyHandler({})).open(request, timeout=10) as response:
    assert response.status == 200
    response.read()
print("Sent matches, nonmatch, optional captures, and nonstring bodies")
```

```bash
python3 send.py
```

After the sender finishes, stop this local Collector with Ctrl-C and wait for shutdown so the file exporter is closed. Save the following as `verify.py`. It compares the whole exported payload with the input, allowing only the intended field changes. Attribute order is ignored; OTLP value types, bodies, IDs, timestamps, and record count are checked.

```python
import copy
import json
from pathlib import Path

def attrs(record):
    pairs = record.get("attributes", [])
    assert len({a["key"] for a in pairs}) == len(pairs), "Duplicate attribute keys"
    return {a["key"]: a["value"] for a in pairs}

source = json.loads(Path("inputs.json").read_text())
expected = copy.deepcopy(source)
changes = {"match": ("WARN", "req-42"), "optional_absent": ("ERROR", None),
           "optional_empty": ("INFO", None), "second_match": ("INFO", "0042")}
for record in expected["resourceLogs"][0]["scopeLogs"][0]["logRecords"]:
    case = attrs(record)["case"]["stringValue"]
    if case in changes:
        severity, request_id = changes[case]
        record["severityText"] = severity
        if request_id is not None:
            values = attrs(record) | {"app.request_id": {"stringValue": request_id}}
            record["attributes"] = [{"key": k, "value": v} for k, v in values.items()]

def normalize(value):
    if isinstance(value, list): return [normalize(v) for v in value]
    if not isinstance(value, dict): return value
    result = {k: normalize(v) for k, v in value.items()}
    if "attributes" in result:
        pairs = result["attributes"]
        assert len({a["key"] for a in pairs}) == len(pairs)
        pairs.sort(key=lambda a: a["key"])
    return result

outputs = [json.loads(line) for line in Path("out.jsonl").read_text().splitlines()]
assert normalize(outputs) == normalize([expected]), "Unexpected value, type, missing record, or metadata change"
print("PASS: selected strings written; absent/empty captures preserve existing values; bodies and IDs unchanged")
```

```bash
python3 verify.py
```

The request ID `0042` must remain a `stringValue`, including its leading zeros. Both optional-capture cases must preserve the prior state. The structured body must remain a map even though its contents resemble the text format. Use a new directory for each run so an earlier `out.jsonl` cannot contaminate the comparison.

## Distinguish Configuration Errors from Runtime Errors

A malformed literal regex failed `validate` in the tested release. A syntactically valid regex containing only unnamed groups passed validation, then failed when records reached it with `at least 1 named capture group must be supplied in the given regex`. Although the [function reference](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#extractpatterns) describes the latter as a startup error, the pinned implementation performs that check during execution.

With this local pipeline and `error_mode: propagate`, the wrong-type, missing converter-result key, and unnamed-group controls returned HTTP 503 and exported none of those rejected records. A successful configuration check therefore does not replace a representative telemetry test.

Historical [issue 29435](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/29435) concerned Collector 0.89.0 syntax and escaping; its author resolved a missing parenthesis. It does not establish a current map-to-string defect.

The checks here used a local file exporter, not a production backend. They also deliberately altered a severity value, an optional capture's destination, and a later record to confirm that the verifier rejects incorrect output. When adapting the pattern, keep those negative cases alongside the normal match.
