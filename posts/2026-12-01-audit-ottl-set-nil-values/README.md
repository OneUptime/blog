# Audit OTTL set Statements After Nil Values Stop Being Ignored

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, OTTL, Log Processing, Troubleshooting

Description: Audit OTTL nil assignments by target type, preserve existing values when sources are missing, and test empty values, deletion, and scalar errors.

An optional attribute copy can change behavior after a Collector upgrade. When the source key is absent, an unguarded `set` can replace an existing destination attribute with an empty value. If the intention is to copy only when a value exists, make that condition explicit:

```text
set(log.attributes["copied"], log.attributes["source"]) where log.attributes["source"] != nil
```

This guide uses **OpenTelemetry Collector Contrib 0.166.0**. It focuses on the difference between preserving a value, clearing it, and removing its key.

## Identify the Compatibility Boundary

Passing nil to the target became the default in **0.161.0**, when `ottl.set.allowNil` entered beta. The gate became stable in **0.162.0** and was removed in **0.164.0**, according to the [pinned changelog](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/CHANGELOG.md). The [OTTL v1 announcement](https://opentelemetry.io/blog/2026/ottl-v1/) also calls out the gate removal.

Remove obsolete `ottl.set.allowNil` arguments from startup configuration. The tested 0.166.0 binary rejected `--feature-gates=-ottl.set.allowNil` with `no such feature gate`. Keeping that flag is not a way to recover the old behavior.

Find candidate statements in the actual configuration files you deploy:

```bash
rg -n -F 'set(' --glob '*.yaml' --glob '*.yml' .
rg -n -F 'ottl.set.allowNil' .
```

Include rendered templates and merged configuration in the review. For each setter, identify whether the source can be absent and what the destination path represents. A successful configuration validation does not exercise those runtime cases.

## Follow the Target Setter, Not the Current Value's Appearance

The [current `set` implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_set.go) obtains the source value and passes it to the target setter, including nil. If reading the source itself fails, that error is returned before assignment.

The target then determines the outcome:

| Target | Result of assigning nil in the tested release |
|---|---|
| `log.attributes["destination"]` | Empty AnyValue; the key remains, or is created if absent |
| `log.body` | Empty AnyValue, even if its previous contents were a map or list |
| `log.attributes` | Empty map: all log attribute entries are removed |
| `log.severity_text` or `log.time` | Execution error; these scalar/non-container struct fields do not accept nil |

The [value setter](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/internal/ctxutil/value.go), [map setter](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/internal/ctxutil/map.go), and [type checks](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/internal/ctxutil/typecheck.go) explain those distinctions. Container-slice setters also support clearing their lists; see the [slice helpers](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/internal/ctxutil/slice.go). An attribute currently containing a list is still an AnyValue target, so clearing that attribute is different from clearing a typed container-slice path.

```mermaid
flowchart TD
    A[Source lookup returns nil] --> B[set calls target setter]
    B --> C{Target path type}
    C -->|AnyValue| D[Replace contents with empty value]
    C -->|Map or container slice| E[Clear the container]
    C -->|Scalar or non-container struct| F[Return execution error]
```

`error_mode: ignore` cannot preserve a destination when nil assignment succeeds: there is no error to ignore. Likewise, clearing `resource.attributes` affects the shared resource metadata, not just the log record that happened to trigger the statement.

## Use Explicit Deletion When the Key Must Disappear

These operations are observably different:

```text
set(log.attributes["destination"], nil)
delete_key(log.attributes, "destination")
```

The first produced `{"key":"destination","value":{}}` in the local OTLP JSON output. The second removed the entry entirely. A missing key and a present key with an empty AnyValue can both read as nil through the attribute accessor, so checking only `destination == nil` cannot prove that deletion happened. Inspect the key set too.

The [original issue](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/48714) discussed several possible designs. Use the released setters and their observed output when auditing current behavior rather than treating the proposal's wording as the final contract.

## Preserve Missing Sources Without Rejecting Zero or False

A nil check is a presence policy. Empty strings, integer zero, and false are real values and should pass it. For a destination that requires a string, add a string type check instead. That still permits an empty string; add a separate nonempty condition only when your data contract requires one.

```mermaid
flowchart LR
    A[Read optional source] --> B{Source is nil?}
    B -->|Yes| C[Skip assignment and preserve destination]
    B -->|No| D{Destination requires a specific type?}
    D -->|No| E[Copy value with its type]
    D -->|Yes| F{Type matches?}
    F -->|Yes| E
    F -->|No| C
```

Nested lookups need additional care. In a parsed object such as `{"nested":{"value":null}}`, the null leaf reads as nil. A missing leaf also reads as nil. But indexing through `{"nested":false}` raises a traversal error; a `!= nil` condition on that deep path does not validate its parent. Guard parent types before indexing, as shown in the [nested-value guard guide](https://oneuptime.com/blog/post/2026-09-10-guard-ottl-converters-nil-types-log-bodies/view).

[`Coalesce`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#coalesce) is useful for a deliberate fallback, but it selects the first non-nil value, not the first nonempty or correctly typed value. If every candidate is nil, its result is still nil. The [Coalesce guide](https://oneuptime.com/blog/post/2026-09-10-coalesce-old-new-semconv-keys-ottl/view) covers that separate precedence decision.

## Run a Regression Fixture Against the New Binary

Create a fresh scratch directory and save this as `collector.yaml`. The first statement permits any non-nil attribute value. The second accepts only strings for `severity_text`. The third intentionally deletes one obsolete key.

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:24918

processors:
  transform/guarded:
    error_mode: propagate
    log_statements:
      - context: log
        statements:
          - set(log.attributes["copied"], log.attributes["source"]) where log.attributes["source"] != nil
          - set(log.severity_text, log.attributes["source"]) where IsString(log.attributes["source"])
          - delete_key(log.attributes, "obsolete")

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
      processors: [transform/guarded]
      exporters: [file]
```

`propagate` makes an unexpected execution error fail the payload in this test; it is not a fallback or quarantine mechanism. The guarded fixture should produce no execution errors. Choose your production [error policy](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md#general-config) deliberately.

Validate and start the Collector:

```bash
otelcol-contrib validate --config=collector.yaml
otelcol-contrib --config=collector.yaml
```

Save this as `send.py`. An empty AnyValue is represented by `{}` inside an OTLP `value`, while maps use `kvlistValue`. Those forms matter to this test.

```python
import json
from pathlib import Path
from urllib.request import Request, ProxyHandler, build_opener

cases = {
    "missing": None,
    "empty_value": {},
    "empty_string": {"stringValue": ""},
    "zero": {"intValue": "0"},
    "false": {"boolValue": False},
    "text": {"stringValue": "WARN"},
    "map": {"kvlistValue": {"values": [{"key": "nested", "value": {"intValue": "7"}}]}},
    "list": {"arrayValue": {"values": [{"boolValue": False}, {"stringValue": "x"}]}},
    "missing_destination": None,
}
records = []
for number, (case, source) in enumerate(cases.items(), 1):
    attrs = [
        {"key": "case", "value": {"stringValue": case}},
        {"key": "obsolete", "value": {"stringValue": "remove-me"}},
    ]
    if case != "missing_destination":
        attrs.append({"key": "copied", "value": {"stringValue": "keep-me"}})
    if source is not None:
        attrs.append({"key": "source", "value": source})
    records.append({
        "body": {"stringValue": "Audit fixture"},
        "attributes": attrs,
        "severityText": "INFO",
        "timeUnixNano": str(1796126400000000000 + number),
        "traceId": "11111111111111111111111111111111",
        "spanId": format(number, "016x"),
    })
Path("inputs.json").write_text(json.dumps({"cases": cases, "records": records}))
payload = {"resourceLogs": [{"scopeLogs": [{"logRecords": records}]}]}
request = Request("http://127.0.0.1:24918/v1/logs", json.dumps(payload).encode(),
                  {"Content-Type": "application/json"})
with build_opener(ProxyHandler({})).open(request, timeout=10) as response:
    print(response.status, response.read().decode())
```

```bash
python3 send.py
```

After the response, stop this disposable Collector gracefully with Ctrl-C and wait for exit so the file exporter flushes. Save this as `verify.py`, then run it in the same directory:

```python
import copy
import json
from pathlib import Path

def index(records):
    rows = {}
    for record in records:
        row = copy.deepcopy(record)
        keys = [a["key"] for a in row["attributes"]]
        assert len(keys) == len(set(keys)), ("duplicate attribute", keys)
        row["attributes"] = {a["key"]: a["value"] for a in row["attributes"]}
        # ProtoJSON may omit a scalar string's empty default value.
        row.setdefault("severityText", "")
        case = row["attributes"]["case"]["stringValue"]
        assert case not in rows, ("duplicate record", case)
        rows[case] = row
    return rows

inputs = json.loads(Path("inputs.json").read_text())
expected = index(inputs["records"])
for case, source in inputs["cases"].items():
    row = expected[case]
    row["attributes"].pop("obsolete")
    if source is not None and source != {}:
        row["attributes"]["copied"] = source
    if source is not None and "stringValue" in source:
        row["severityText"] = source["stringValue"]
records = [record for line in Path("out.jsonl").read_text().splitlines()
           for resource in json.loads(line)["resourceLogs"]
           for scope in resource["scopeLogs"] for record in scope["logRecords"]]
actual = index(records)
assert actual == expected, (actual, expected)
assert len(actual) == 9
assert "copied" not in actual["missing_destination"]["attributes"]
print("PASS: nine records preserve missing-source destinations and copy valid values with their types")
```

```bash
python3 verify.py
```

The nine-record fixture passed on 0.166.0 with no runtime errors. It checks that missing sources preserve existing destinations, absent destinations stay absent, empty strings/zero/false remain valid values, and maps/lists retain their OTLP types. It also checks deletion, duplicate keys, body preservation, timestamps, and trace/span IDs.

Eleven separate local controls verified the target effects in the table and the nested-null distinction. Nil assignments to `severity_text` and `time`, plus traversal through a boolean parent, produced the three expected execution errors under `ignore`. These were Collector/file-export tests, not assertions about how a particular backend displays empty attributes.

Keep the source-presence policy and destination-type policy visible in the configuration. That makes an upgrade review a check of intended data changes, rather than a search for a flag that no longer exists.
