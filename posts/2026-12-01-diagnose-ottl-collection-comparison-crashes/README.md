# Diagnose OTTL Collection Comparisons That Crash the Collector

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, OTTL, Troubleshooting

Description: Diagnose OTTL collection comparison panics, distinguish runtime failures from valid configuration, and test a cache-based workaround on Collector 0.166.0.

A Collector can validate its configuration, start normally, and then panic when one OTTL condition evaluates. If the log contains `comparing uncomparable type []string`, inspect comparisons involving collection-producing converters such as `Split`.

In **Collector Contrib 0.166.0**, directly comparing two `Split` results with `==` or `!=` can trigger this failure. A tested workaround is to store both results in separate ordinary cache entries before comparing them. This preserves ordered-list equality instead of replacing it with a weaker length check.

## Identify the Runtime Failure

Capture the exact binary version, rendered OTTL statement, panic stack, and a sanitized input that reaches the condition:

```bash
otelcol-contrib --version
rg -n 'comparing uncomparable|ottlValueComparator|pkg/ottl.*compare' collector.log
```

A problematic expression is `Split(log.body, ",") == Split(log.attributes["copy"], ",")`. Even with two valid input strings, the returned values are typed Go slices. The pinned [Split implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_split.go) returns `[]string`; the [comparator](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/compare.go) lacks a dedicated handler for that type and falls back to Go equality, which panics for two such slices.

This does **not** mean every map or list comparison crashes. The same comparator explicitly handles `pcommon.Slice`, `pcommon.Map`, `[]any`, and `map[string]any` by content. The representation reaching the operator matters.

As of **December 1, 2026**, [issue 52946](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/52946) and proposed fixes [52953](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/52953) and [53581](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/53581) remained open. The local 0.166.0 tests reproduced the failure; there is no verified fixed release to recommend here.

## Separate a Returned Error from a Panic

`error_mode` controls errors returned during statement execution. It does not turn a Go panic into a normal OTTL error. The [transform processor documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md#general-config) describes the returned-error modes.

```mermaid
flowchart TD
    A[Configuration validates] --> B[Telemetry reaches condition]
    B --> C{Evaluation outcome}
    C -->|Boolean result| D[Execute or skip statement]
    C -->|Returned error| E[Configured error mode applies]
    C -->|Go panic| F[Execution unwinds outside normal error handling]
    F --> G{Recovered by the calling stack?}
    G -->|Yes| H[Request can fail while process survives]
    G -->|No| I[Collector process exits]
```

The isolated test pipeline connected the OTLP receiver directly to transform and file export, with no asynchronous processor or sending queue. With `error_mode: ignore`:

| Test | Observed result in 0.166.0 |
|---|---|
| Direct `Split` equality or inequality over HTTP | Connection closed without a response; a subsequent control request succeeded |
| Direct `Split` equality over gRPC | Panic and process exit code 2 |
| Ordinary `Len` error on a missing value | Error logged; the following statement ran |

These transport observations describe that synchronous pipeline. HTTP is not a fix: asynchronous components can move execution to another goroutine, changing whether a surrounding HTTP handler can recover it. A panic can also interrupt processing after earlier statements have changed data. Do not infer successful export from process survival.

## Normalize Both Results in One Record's Cache

Create a fresh scratch directory and save this complete, safe example as `collector.yaml`. The processor owns the diagnostic attribute `demo.comparison`.

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:25818

processors:
  transform/compare:
    error_mode: propagate
    log_statements:
      - context: log
        shared_cache: false
        statements:
          - set(log.attributes["demo.comparison"], "skipped")
          - set(log.cache["left"], Split(log.body, ",")) where IsString(log.body) and IsString(log.attributes["copy"])
          - set(log.cache["right"], Split(log.attributes["copy"], ",")) where IsString(log.body) and IsString(log.attributes["copy"])
          - set(log.attributes["demo.comparison"], "equal") where IsList(log.cache["left"]) and IsList(log.cache["right"]) and log.cache["left"] == log.cache["right"]
          - set(log.attributes["demo.comparison"], "different") where IsList(log.cache["left"]) and IsList(log.cache["right"]) and log.cache["left"] != log.cache["right"]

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
      processors: [transform/compare]
      exporters: [file]
```

For these string lists, storing each result through `set` puts it into the cache's pdata representation. Comparing the two cached lists uses the comparator's supported content-comparison path. This is a **tested workaround for the pinned release**, not an upstream promise that every converter's return type is interchangeable.

Both writes and comparisons stay in one statement group with `shared_cache: false`. The [log context implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/ottllog/log.go) maintains and clears the ordinary record cache. Missing or nonstring inputs receive `skipped`, without reusing an earlier record's data.

```mermaid
flowchart LR
    A[Body string] --> B[Split result]
    C[Copy attribute string] --> D[Split result]
    B --> E[Store in log cache left]
    D --> F[Store in log cache right]
    E --> G[Compare supported cached lists]
    F --> G
    G --> H[Equal or different diagnostic]
```

Normalize **both** operands. In the tests, comparing a direct `Split` result with an equivalent list literal or cached list returned false rather than panicking. [Issue 53374](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/53374) tracks this separate cross-representation problem.

## Preserve the Comparison You Actually Need

The [comparison rules](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/LANGUAGE.md#comparison-rules) distinguish equality from ordering. For the cached lists in this example:

| Question | Appropriate comparison |
|---|---|
| Same elements in the same order? | Compare both normalized lists with `==` or `!=` |
| Same number of elements? | Compare `Len` results after list guards |
| First element equals a string? | Check list type, nonempty length, and element type before comparing index zero |
| Which list sorts before another? | Collection `<`, `<=`, `>`, and `>=` do not define that ordering |

Equal lengths do not establish equal contents. Our `a,b` versus `a,c` control had equal lengths but unequal lists. All four ordering operators returned false for the equal cached-list control; `<=` is not an alternative equality test.

A safe first-element predicate, when that is the intended rule, is:

```ottl
IsList(log.cache["left"]) and Len(log.cache["left"]) > 0 and IsString(log.cache["left"][0]) and log.cache["left"][0] == "a"
```

The guards precede dependent indexing. Avoid joining or serializing arbitrary collections merely to bypass the comparison: that introduces representation and delimiter rules instead of establishing the original equality contract.

## Verify Actual Output with Mixed Records

Use Contrib 0.166.0 in your path. Validate and start the Collector in the scratch directory:

```bash
otelcol-contrib validate --config=collector.yaml
otelcol-contrib --config=collector.yaml
```

Wait for its ready message. Save this as `send.py` and run it from another terminal in the same directory:

```python
import json
from pathlib import Path
from urllib.request import Request, ProxyHandler, build_opener

s = lambda text: {"stringValue": text}
cases = [
    ("equal", s("a,b"), s("a,b")),
    ("same_length", s("a,b"), s("a,c")),
    ("reordered", s("a,b"), s("b,a")),
    ("extra_item", s("a,b"), s("a,b,")),
    ("empty_strings", s(""), s("")),
    ("whitespace", s("a, b"), s("a,b")),
    ("missing_copy", s("a,b"), None),
    ("numeric_copy", s("a,b"), {"intValue": "42"}),
    ("map_body", {"kvlistValue": {"values": [{"key": "message", "value": s("a,b")}] }}, s("a,b")),
]
records = []
for n, (name, body, other) in enumerate(cases, 1):
    attributes = [{"key": "case", "value": s(name)}]
    if other is not None:
        attributes.append({"key": "copy", "value": other})
    records.append({"timeUnixNano": "1796126460000000000", "traceId": f"{n:032x}",
                    "spanId": f"{n:016x}", "body": body, "attributes": attributes})
payload = {"resourceLogs": [{"resource": {"attributes": [
    {"key": "service.name", "value": s("comparison-lab")}]},
    "scopeLogs": [{"scope": {"name": "demo.compare"}, "logRecords": records}]}]}
Path("inputs.json").write_text(json.dumps(payload))
request = Request("http://127.0.0.1:25818/v1/logs", json.dumps(payload).encode(),
                  {"Content-Type": "application/json"})
with build_opener(ProxyHandler({})).open(request, timeout=10) as response:
    assert response.status == 200
    response.read()
print("Sent nine comparison cases")
```

```bash
python3 send.py
```

After sending, stop this local Collector with Ctrl-C and wait for shutdown to close the file exporter. Save this as `verify.py`:

```python
import copy
import json
from pathlib import Path

source = json.loads(Path("inputs.json").read_text())
expected = copy.deepcopy(source)
results = {"equal": "equal", "same_length": "different", "reordered": "different",
           "extra_item": "different", "empty_strings": "equal", "whitespace": "different",
           "missing_copy": "skipped", "numeric_copy": "skipped", "map_body": "skipped"}
for record in expected["resourceLogs"][0]["scopeLogs"][0]["logRecords"]:
    attrs = record["attributes"]
    assert len({a["key"] for a in attrs}) == len(attrs)
    case = next(a["value"]["stringValue"] for a in attrs if a["key"] == "case")
    attrs.append({"key": "demo.comparison", "value": {"stringValue": results[case]}})

def normalize(value):
    if isinstance(value, list): return [normalize(v) for v in value]
    if not isinstance(value, dict): return value
    result = {k: normalize(v) for k, v in value.items()}
    if "attributes" in result:
        attrs = result["attributes"]
        assert len({a["key"] for a in attrs}) == len(attrs), "Duplicate attribute keys"
        attrs.sort(key=lambda a: a["key"])
    return result

output = [json.loads(line) for line in Path("out.jsonl").read_text().splitlines()]
assert normalize(output) == normalize([expected]), "Unexpected result, type, record count, or metadata change"
print("PASS: exact ordered comparisons, guarded skips, and original telemetry preserved")
```

```bash
python3 verify.py
```

This verifies the complete exported payload modulo attribute ordering, allowing only the diagnostic addition. Bodies, source attributes, native trace/span IDs, timestamps, OTLP types, and record count must remain unchanged.

`Split` preserves order, whitespace, and trailing empty fields. Splitting an empty string on a comma produces a single empty-string element, not an empty list; the fixture intentionally tests that case.

The local validation also deliberately changed an equal-length result, altered a body's type, and removed a record; the verifier rejected all three. Crash reproduction used separate disposable children with core dumps disabled, and no production endpoints. When adopting a future fix, rerun both the safe fixtures and isolated representation controls against that exact binary before removing the workaround.
