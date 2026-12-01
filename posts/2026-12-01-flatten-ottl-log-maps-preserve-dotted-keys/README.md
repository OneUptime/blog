# Flatten OTTL Log Maps While Preserving Original Dotted Keys

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, OTTL, Log Processing, Troubleshooting

Description: Flatten a copied log map, test dotted-key and numeric-suffix collisions, and preserve the original structured body when resolveConflicts is insufficient.

Keep the original structured log body when flattening data that can contain dotted keys. In **OpenTelemetry Collector Contrib 0.166.0**, `resolveConflicts=true` handles simple collisions, but its generated suffixes can still overwrite existing keys. Flattening a copy preserves the original evidence while you evaluate the derived representation.

The relevant syntax is:

```text
flatten(log.cache["candidate"], resolveConflicts=true)
```

This operates on a map. It is separate from the transform processor's [`flatten.log` setting](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/config.go), which gives each log record its own resource and scope, and from unrolling an array into multiple log records.

## See Where the Collision Happens

Consider this structured body:

```json
{"http.status": "literal", "http": {"status": 200}}
```

Both source fields produce the flat key `http.status`. Without conflict resolution, the later value encountered during traversal overwrites the earlier one. Reversing the incoming map order reversed the surviving value in the local test; neither original key form has special priority.

With `resolveConflicts=true`, this simple case produces `http.status` and `http.status.0`. Both typed values survive, but which value receives the unsuffixed name depends on traversal. The [upstream tests](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_flatten_test.go) explicitly treat some conflict mappings as nondeterministic.

There is another boundary: the [released conflict handler](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_flatten.go) checks whether the base key exists, then writes a generated suffix. It does not recursively check whether that generated name already exists.

```mermaid
flowchart LR
    A["Existing a.b.0 = original"] --> C["Flat output key a.b.0"]
    B["Another value collides at a.b"] --> D["Generate suffix a.b.0"]
    D --> C
    C --> E["Existing suffix value can be overwritten"]
```

For ordered input containing `a.b.0`, `a.b.1`, `a.b`, and a nested `a.b` array, the test lost the original `.0` and `.1` values from the flattened copy. A separate case also overwrote an existing `.0.0` key. The original bodies remained intact in the recipe below.

Do not use a before/after map-length check as proof of preservation. Expanding other fields can increase the output count while a colliding value disappears. A common prefix also leaves internal path collisions intact.

## Treat Array Names and Depth as Part of the Schema

The [function reference](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#flatten) documents different array handling when conflict resolution is enabled. These results were verified on the pinned binary:

| Input or option | Observed behavior |
|---|---|
| `items: ["red", "blue"]`, default mode | `items.0` and `items.1` |
| Same array, `resolveConflicts=true` | `items` and `items.0` |
| Array containing a map | Map fields can include array-index path segments |
| Traversed empty map or array | Contributes no flattened entries |
| `prefix="view"` | Adds a prefix to generated paths |
| Positive `depth` | Stops expansion at that depth, leaving deeper containers intact |
| `depth=0` or negative depth | Configuration validation fails in 0.166.0 |

The reference currently describes zero depth as a no-op, but the pinned implementation and its depth-validation tests reject it. Use the behavior of your tested release. A top-level string or array is also not a map target; the complete example skips those bodies explicitly.

For complete flat output, define a schema whose generated paths cannot collide, including literal dots, empty path segments, numeric suffixes, and array paths. Preserve empty containers separately if they matter. Even when all scalar values survive, generated names do not reliably encode whether a component originally came from a dotted key, nested object, or array. Keep the structured source when that distinction matters.

## Keep the Body and Add a Guarded Derived View

The following pipeline copies a map body into the ordinary per-record cache, flattens the copy, and adds it as `app.flattened`. It leaves `log.body` unchanged.

The destination guard uses [`Keys` and `ContainsValue`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#keys) to check actual key presence. An existing destination is preserved even if its value is an empty AnyValue. A simple nil comparison would not distinguish that case from an absent key.

```mermaid
flowchart TD
    A[Original structured body] --> B[Keep original body unchanged]
    A --> C{Map body and destination absent?}
    C -->|Yes| D[Copy into record cache]
    D --> E[Flatten the copy]
    E --> F[Add app.flattened view]
    C -->|No| G[Keep existing fields]
    B --> H[Export original and available view]
    F --> H
    G --> H
```

Create a fresh scratch directory and save this as `collector.yaml`:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:25218

processors:
  transform/flat_view:
    error_mode: propagate
    log_statements:
      - context: log
        statements:
          - set(log.cache["candidate"], log.body) where IsMap(log.body) and not ContainsValue(Keys(log.attributes), "app.flattened")
          - flatten(log.cache["candidate"], resolveConflicts=true) where IsMap(log.cache["candidate"])
          - set(log.attributes["app.flattened"], log.cache["candidate"]) where IsMap(log.cache["candidate"])
          - delete_key(log.cache, "candidate")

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
      processors: [transform/flat_view]
      exporters: [file]
```

Keep these statements in one log-context group without `shared_cache`. The final statement removes the temporary candidate. `propagate` exposes unexpected execution errors; it cannot detect an overwrite that the flatten function considers successful. The original body is the safeguard against the demonstrated collision loss.

The additional view duplicates data and can create many fields. Enable it only where the consumer needs it, and check the backend's handling of literal dotted keys. Collector-side flattening alone does not establish a compatible indexing schema.

## Verify Original Structure and the Actual Derived Keys

Validate and start the 0.166.0 Contrib binary:

```bash
otelcol-contrib validate --config=collector.yaml
otelcol-contrib --config=collector.yaml
```

After the ready message, save this as `send.py` and run it from a second terminal in the same directory. The expected views deliberately include the demonstrated loss in suffix-collision cases; those cases must still retain their complete original bodies.

```python
import json
from pathlib import Path
from urllib.request import Request, ProxyHandler, build_opener

def typed(value):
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
        return {"arrayValue": {"values": [typed(item) for item in value]}}
    return {"kvlistValue": {"values": [{"key": key, "value": typed(item)}
                                      for key, item in value.items()]}}

# Dictionary insertion order determines the ordered OTLP map in this fixture.
cases = {
    "dotted_first": {"http.status": "literal", "http": {"status": 200}},
    "nested_first": {"http": {"status": 200}, "http.status": "literal"},
    "suffixes": {"a.b.0": "original-zero", "a.b.1": "original-one",
                 "a.b": "base", "a": {"b": [111, 222]}},
    "suffix_chain": {"a.b.0.0": "original-deep", "a.b.0": "base",
                     "a": {"b": {"0": "nested"}}},
    "array": {"items": ["red", "blue"]},
    "mixed_array": {"items": [{"id": 7}, "tail"]},
    "already_flat": {"enabled": False, "attempts": 0, "ratio": 2.5, "note": "", "empty": None},
    "empty_containers": {"map": {}, "array": []},
    "text_body": "leave this body alone",
    "array_body": ["leave", "this", "alone"],
    "occupied": {"nested": {"id": 9}},
    "occupied_empty": {"nested": {"id": 10}},
}
expected_views = {
    "dotted_first": {"http.status": "literal", "http.status.0": 200},
    "nested_first": {"http.status": 200, "http.status.0": "literal"},
    "suffixes": {"a.b.0": 111, "a.b.1": 222, "a.b": "base"},
    "suffix_chain": {"a.b.0.0": "nested", "a.b.0": "base"},
    "array": {"items": "red", "items.0": "blue"},
    "mixed_array": {"items.0.id": 7, "items": "tail"},
    "already_flat": cases["already_flat"],
    "empty_containers": {},
}
records = []
for number, (name, body) in enumerate(cases.items(), 1):
    attrs = [{"key": "test.case", "value": typed(name)}]
    if name in {"occupied", "occupied_empty"}:
        attrs.append({"key": "app.flattened", "value": typed("existing" if name == "occupied" else None)})
    records.append({"body": typed(body), "attributes": attrs,
                    "traceId": "11111111111111111111111111111111",
                    "spanId": format(number, "016x"),
                    "timeUnixNano": str(1796126400000000000 + number)})
Path("inputs.json").write_text(json.dumps({"records": records,
    "views": {name: typed(value) for name, value in expected_views.items()}}))
payload = {"resourceLogs": [{"scopeLogs": [{"logRecords": records}]}]}
request = Request("http://127.0.0.1:25218/v1/logs", json.dumps(payload).encode(),
                  {"Content-Type": "application/json"})
with build_opener(ProxyHandler({})).open(request, timeout=10) as response:
    assert response.status == 200
    response.read()
print("Sent twelve synthetic records")
```

```bash
python3 send.py
```

Stop the disposable Collector gracefully with Ctrl-C and wait for exit so its file exporter flushes. Save this as `verify.py`:

```python
import copy
import json
from pathlib import Path

def attrs(items):
    keys = [item["key"] for item in items]
    assert len(keys) == len(set(keys)), "Duplicate map keys"
    return {item["key"]: value(item["value"]) for item in items}

def value(item):
    if "kvlistValue" in item:
        assert set(item) == {"kvlistValue"}
        return {"kvlistValue": attrs(item["kvlistValue"].get("values", []))}
    if "arrayValue" in item:
        assert set(item) == {"arrayValue"}
        return {"arrayValue": [value(v) for v in item["arrayValue"].get("values", [])]}
    return item

def index(records):
    result = {}
    for record in records:
        row = copy.deepcopy(record)
        row["body"] = value(row.get("body", {}))
        row["attributes"] = attrs(row.get("attributes", []))
        assert row["spanId"] not in result, "Duplicate record"
        result[row["spanId"]] = row
    return result

inputs = json.loads(Path("inputs.json").read_text())
expected = index(inputs["records"])
for row in expected.values():
    name = row["attributes"]["test.case"]["stringValue"]
    if name in inputs["views"]:
        row["attributes"]["app.flattened"] = value(inputs["views"][name])
records = [record for line in Path("out.jsonl").read_text().splitlines()
           for resource in json.loads(line)["resourceLogs"]
           for scope in resource["scopeLogs"] for record in scope["logRecords"]]
actual = index(records)
assert actual == expected, (actual, expected)
assert len(actual) == 12
print("PASS: exact original bodies, typed derived views, occupied destinations, and native IDs")
```

```bash
python3 verify.py
```

The verifier preserves OTLP type tags while normalizing map ordering and omitted empty-container defaults. It checks the original hierarchy, every existing attribute, native IDs, timestamps, and exact derived view for each ordered fixture. These expected suffix assignments describe the supplied fixture and release, not a stable naming contract for arbitrary input order.

All twelve records passed. Separate controls verified default-mode overwrite behavior, array naming, positive prefix/depth behavior, invalid depth rejection, and an unguarded non-map error. Removing an original dotted key or changing a derived integer to a string made verification fail. These were local Collector/file-export tests; the original structured record remains the source of truth when evaluating a flattened projection.
