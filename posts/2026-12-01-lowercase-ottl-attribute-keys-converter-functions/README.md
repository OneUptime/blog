# Lowercase OTTL Attribute Keys Without Losing Colliding Fields

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, OTTL, Log Processing

Description: Lowercase attribute keys with OTTL converter functions, preserve typed values, and detect collisions before replacing the original attribute map.

When one producer sends `Vendor.Host` and another sends `vendor.host`, queries become unnecessarily complicated. The Collector can normalize those names with `replace_all_patterns` and a converter function. The difficult part is deciding what happens when both spellings appear on the same record.

This tutorial uses **OpenTelemetry Collector Contrib 0.166.0**. We will normalize a vendor-owned prefix, preserve attribute values, and leave a record's original keys intact if normalization would collapse two fields.

## Pass a Converter Reference

For a map whose keys are known not to collide, the basic statement is:

```yaml
- replace_all_patterns(log.attributes, "key", "^(.+)$", "$$1", ToLowerCase)
```

`ToLowerCase` is a function reference here: omit parentheses. The replacement machinery supplies its string argument. The [function documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#replace_all_patterns) describes the optional converter argument, while the [converter implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_to_lower_case.go) performs the lowercase conversion.

| Part | Purpose |
|---|---|
| `"key"` | Rewrite map keys |
| `"^(.+)$"` | Capture a complete, nonempty single-line key |
| `"$$1"` | Preserve the capture reference through Collector configuration expansion |
| `ToLowerCase` | Convert the expanded replacement string |

```mermaid
flowchart LR
    A["YAML replacement: $$1"] --> B["Collector resolves it to $1"]
    B --> C["Regex capture: Vendor.Host"]
    C --> D[ToLowerCase]
    D --> E["New key: vendor.host"]
```

Regex expansion happens before the converter runs. An optional final format can add a prefix afterward; for example, this rewrites `Vendor.Host` to `vendor.host`:

```yaml
- replace_all_patterns(log.attributes, "key", "^Vendor[.](.+)$", "$$1", ToLowerCase, "vendor.%s")
```

Use exactly one `%s` in that format. The [replacement helper](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_replace_pattern.go) shows the expansion, conversion, and formatting order.

These examples are standalone Collector YAML. YAML quoting does not disable Collector interpolation. If another tool renders the file first, inspect its output rather than applying a universal dollar-count rule. The [dollar-sign guide](https://oneuptime.com/blog/post/2026-12-01-preserve-dollar-signs-collector-config/view) covers those additional boundaries.

Do not substitute `ConvertCase("lower")` as a partially applied function. [Issue 32342](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/32342) requested that capability and was closed as inactive, not as an implemented feature.

## Choose a Collision Policy Before Rewriting

Key mode moves each original value under its rewritten key. It preserves the value's type and does not recursively rename keys inside nested maps. However, the [implementation rebuilds a map](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_replace_all_patterns.go), so two inputs targeting one key overwrite each other.

In the local 0.166.0 test, reversing `vendor.host` and `Vendor.Host` reversed which value survived an unguarded rewrite. Do not use insertion order as your conflict policy or assume the already-lowercase spelling wins.

Our policy is explicit: normalize a temporary copy, compare its key count with the original, and apply it only when no key disappeared. Otherwise, preserve the original attributes and set `normalization.rejected=true`.

```mermaid
flowchart TD
    A[Original attributes] --> B[Copy into record cache]
    B --> C[Normalize candidate keys]
    C --> D{Key count unchanged?}
    D -->|Yes| E[Replace attributes with candidate]
    D -->|No| F[Keep original attributes]
    E --> G[Mark rejected false]
    F --> H[Mark rejected true]
```

This count check fits this fixed renaming operation: it detects collisions, not arbitrary transformation correctness. It also costs an extra map copy. Keep the pattern scoped to keys you own instead of rewriting standardized attributes indiscriminately.

## Configure the Guarded Transformation

Create a fresh scratch directory and save this as `collector.yaml`. Reserve `normalization.rejected` for the pipeline; the processor deliberately sets that marker even if a producer supplies it.

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:24418

processors:
  transform/keys:
    error_mode: propagate
    log_statements:
      - context: log
        statements:
          - set(log.cache["candidate"], log.attributes)
          - replace_all_patterns(log.cache["candidate"], "key", "^(Vendor[.].+)$", "$$1", ToLowerCase)
          - set(log.cache["rejected"], true) where Len(log.cache["candidate"]) < Len(log.attributes)
          - set(log.attributes, log.cache["candidate"]) where Len(log.cache["candidate"]) == Len(log.attributes)
          - set(log.attributes["normalization.rejected"], false)
          - set(log.attributes["normalization.rejected"], true) where log.cache["rejected"] == true

exporters:
  file:
    path: ./logs.jsonl

service:
  telemetry:
    metrics:
      level: none
  pipelines:
    logs:
      receivers: [otlp]
      processors: [transform/keys]
      exporters: [file]
```

The marker is inserted **after** the count comparisons, so it cannot affect them. `log.cache` holds temporary per-record state; it is not an exported attribute. The [transform processor documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md) describes cache usage and error modes. Here, errors returned by statements propagate instead of being ignored. However, in 0.166.0 the key-replacement loop skips a key if its converter returns an error; that smaller candidate also fails the count check. Error mode alone does not detect key collisions.

Validate and inspect the effective statements:

```bash
otelcol-contrib validate --config=collector.yaml
otelcol-contrib print-config --config=collector.yaml --format=json > effective.json
python3 - <<'PY'
import json
config = json.load(open("effective.json"))
statements = config["processors"]["transform/keys"]["log_statements"][0]["statements"]
assert '"$1", ToLowerCase)' in statements[1], statements[1]
print("Capture reference survived configuration expansion")
PY
otelcol-contrib --config=collector.yaml
```

Wait for the ready message. Leave the Collector running and use a second terminal in the same scratch directory for the probe below. Use fresh output files for each run so old records cannot make the checks pass.

## Verify Values and Both Collision Orders

Save this as `probe.py`. It sends six records with ASCII attribute keys, waits for their exported representations, and compares complete OTLP `AnyValue` objects. An integer represented by `intValue` must remain an integer; the string `"7"` would fail the assertion.

```python
import json
import time
from pathlib import Path
from urllib.request import Request, ProxyHandler, build_opener

def kv(key, value):
    return {"key": key, "value": value}

canonical = kv("vendor.host", {"stringValue": "canonical"})
mixed = kv("Vendor.Host", {"stringValue": "mixed"})
cases = {
    "types": [
        kv("Vendor.Host", {"stringValue": "API-01"}),
        kv("Vendor.Count", {"intValue": "7"}),
        kv("Vendor.Enabled", {"boolValue": True}),
        kv("Vendor.Ratio", {"doubleValue": 1.5}),
        kv("Vendor.Meta", {"kvlistValue": {"values": [
            kv("InnerKey", {"stringValue": "Keep"}),
            kv("Count", {"intValue": "42"})]}}),
        kv("Vendor.Labels", {"arrayValue": {"values": [
            {"stringValue": "RED"}, {"stringValue": "Blue"}]}}),
        kv("Other.KEY", {"stringValue": "KeepCase"}),
    ],
    "canonical_first": [canonical, mixed],
    "mixed_first": [mixed, canonical],
    "two_upper": [kv("Vendor.Host", {"intValue": "1"}),
                  kv("Vendor.HOST", {"intValue": "2"})],
    "nonmatching": [kv("OTHER.KEY", {"stringValue": "UNCHANGED"})],
    "empty": [],
}
records = [{"body": {"stringValue": name}, "attributes": attrs}
           for name, attrs in cases.items()]
payload = {"resourceLogs": [{"scopeLogs": [{"logRecords": records}]}]}
request = Request("http://127.0.0.1:24418/v1/logs",
                  json.dumps(payload).encode(),
                  {"Content-Type": "application/json"})
with build_opener(ProxyHandler({})).open(request, timeout=3) as response:
    assert response.status == 200
    response.read()

deadline = time.monotonic() + 10
while True:
    output = []
    try:
        for line in Path("logs.jsonl").read_text().splitlines():
            for resource in json.loads(line).get("resourceLogs", []):
                for scope in resource.get("scopeLogs", []):
                    output.extend(scope.get("logRecords", []))
    except (FileNotFoundError, json.JSONDecodeError):
        pass
    if len(output) >= len(cases):
        break
    assert time.monotonic() < deadline, "Export did not complete in time"
    time.sleep(0.1)

assert len(output) == len(cases), "Missing or duplicate records"
seen = set()
for record in output:
    name = record["body"]["stringValue"]
    assert name in cases and name not in seen
    seen.add(name)
    original = {a["key"]: a["value"] for a in cases[name]}
    candidate = {(k.lower() if k.startswith("Vendor.") else k): v
                 for k, v in original.items()}
    rejected = len(candidate) != len(original)
    expected = dict(original if rejected else candidate)
    expected["normalization.rejected"] = {"boolValue": rejected}
    actual = {a["key"]: a["value"] for a in record["attributes"]}
    assert len(actual) == len(record["attributes"])
    assert actual == expected, (name, actual, expected)
print("Verified six records, typed values, and collision preservation")
```

Run `python3 probe.py`, then stop this test Collector with Ctrl+C. The `types` record should contain `vendor.count` as an integer and `vendor.meta` with its original nested `InnerKey`. All three collision records retain their original spellings and carry a true rejection marker. The nonmatching record keeps `OTHER.KEY`.

The local validation also checked the optional-format variant and confirmed that a deliberately changed integer-to-string output fails comparison. These are bounded functional checks, not a throughput benchmark. Before deployment, add fixtures from your actual producers and decide how rejected records should be investigated. Preserving them gives you evidence to fix the producer or introduce an explicit field-by-field precedence rule.
