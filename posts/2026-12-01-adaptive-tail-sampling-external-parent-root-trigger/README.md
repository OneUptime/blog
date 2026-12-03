# Trigger Adaptive Tail Sampling for Spans with External Parents

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, Tail Sampling, Adaptive Sampling, Distributed Tracing

Description: Recognize an inbound span as an adaptive sampling trigger, preserve external parent IDs, and verify root-triggered versus timeout decisions.

An inbound SERVER span can be the first operation your Collector observes while still carrying a parent from an upstream caller. The adaptive tail sampler's default root check sees that nonempty parent ID and keeps waiting for a root or another trigger. If your sampling boundary intentionally starts at this service, use `root_span_condition` to recognize its entry span while preserving the actual parent relationship.

This guide targets **Collector Contrib 0.166.0**, where `adaptive_tail_sampling` is [alpha](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/metadata.yaml). The [alpha tracking issue](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49311) provides project history; the examples use the released [root-span configuration](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/config.go#L103).

## Select a local entry point without rewriting parentage

The default is `IsRootSpan()`, which tests whether `ParentSpanID` is empty. A missing upstream span in the Collector's input does not make its observed child a root. Preserve the child's trace ID and parent ID: those fields describe the relationship to the caller, as defined by the [tracing API](https://opentelemetry.io/docs/specs/otel/trace/api/).

```mermaid
flowchart TD
    U["Upstream parent<br/>Not exported to this pipeline"] -.-> E["gateway SERVER entry<br/>Nonempty parent ID"]
    E --> C["Local child span"]
    E --> D["Default empty-parent check<br/>Does not trigger"]
    E --> M["Custom gateway SERVER check<br/>Starts decision delay"]
    M --> P["Original parent and trace IDs remain intact"]
```

Our example contract is that SERVER spans belonging to resource `service.name = gateway` represent the local entry points we want to recognize. This selects matching gateway SERVER spans regardless of whether their parents are local or remote; it does not discover external-parent status. Narrow the condition further if the service has several kinds of SERVER operations with different boundaries.

The custom expression **replaces** the default. Include `IsRootSpan() or ...` when you want ordinary empty-parent roots to keep triggering as well. The [official tests](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/processor_test.go#L1120) cover both parented custom triggers and overrides that leave even a true root waiting for timeout.

This setting changes the processor's trigger, not the meaning of `IsRootSpan()` elsewhere. A sampling rule that independently requires `IsRootSpan()` still tests for an empty parent and will not match the parented entry solely because the custom trigger accepted it. The [OTTL helper](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_is_root_span.go) reads the original parent ID.

## Compare the default and custom triggers

Save this as `collector.yaml` in a fresh disposable directory. Both pipelines keep received traces so we can inspect timing and annotations without probability obscuring the result. Only the custom pipeline changes root detection.

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:26031
processors:
  adaptive_tail_sampling/default:
    trace_timeout: 10s
    decision_delay: 1s
    num_traces: 100
    rules:
      - name: inspect
        sampler: {type: always_sample}
  adaptive_tail_sampling/custom:
    trace_timeout: 10s
    decision_delay: 1s
    num_traces: 100
    root_span_condition: >-
      IsRootSpan() or
      (span.kind == SPAN_KIND_SERVER and
       resource.attributes["service.name"] == "gateway")
    rules:
      - name: inspect
        sampler: {type: always_sample}
exporters:
  file/default:
    path: default.jsonl
    flush_interval: 100ms
  file/custom:
    path: custom.jsonl
    flush_interval: 100ms
service:
  telemetry:
    metrics:
      level: none
  pipelines:
    traces/default:
      receivers: [otlp]
      processors: [adaptive_tail_sampling/default]
      exporters: [file/default]
    traces/custom:
      receivers: [otlp]
      processors: [adaptive_tail_sampling/custom]
      exporters: [file/custom]
```

Validate and start Contrib 0.166.0 in one terminal:

```bash
export COLLECTOR=/absolute/path/to/otelcol-contrib
"$COLLECTOR" --version
"$COLLECTOR" validate --config=collector.yaml
"$COLLECTOR" --config=collector.yaml
```

Wait for `Everything is ready`. The test sends six traces, each containing an entry and a child, in one request. The upstream parent spans are deliberately absent. All entries except trace `02` have a nonempty external parent ID.

| Trace suffix | Entry metadata | Default trigger | Custom trigger |
|---|---|---|---|
| `01` | gateway SERVER | `trace_timeout` | `root_span` |
| `02` | Empty-parent worker INTERNAL | `root_span` | `root_span` |
| `03` | payments SERVER | `trace_timeout` | `trace_timeout` |
| `04` | gateway CLIENT | `trace_timeout` | `trace_timeout` |
| `05` | SERVER with numeric service name | `trace_timeout` | `trace_timeout` |
| `06` | SERVER without service name | `trace_timeout` | `trace_timeout` |

The numeric service name is an intentional wrong-type control. Neither it nor a missing service name matches the string comparison. `resource.attributes["service.name"]` reads resource metadata, not a same-named span attribute.

Save the following as `probe.py`, then run `python3 probe.py` in a second terminal in the same directory. It checks an early snapshot before the ten-second timeout, then checks all timeout decisions while the Collector is still running. The bounded polling allows scheduling variation without turning delayed timeout output into a false early-trigger success.

```python
import copy, json, time
from pathlib import Path
from urllib.request import Request, build_opener, ProxyHandler

# Number, service, entry kind, has an external parent. SERVER=2, CLIENT=3.
cases = [(1, "gateway", 2, True), (2, "worker", 1, False),
         (3, "payments", 2, True), (4, "gateway", 3, True),
         (5, 42, 2, True), (6, None, 2, True)]
resources = []
for number, service, kind, external_parent in cases:
    spans = []
    for child in (False, True):
        span = {
            "traceId": f"{number:032x}", "spanId": f"{number * 10 + int(child):016x}",
            "name": "child" if child else "entry", "kind": 1 if child else kind,
            "startTimeUnixNano": "1800000000000000000",
            "endTimeUnixNano": "1800000000010000000", "flags": 1,
            "traceState": "vendor=keep,ot=rv:ffffffffffffff;th:0",
            "status": {"code": 1},
            "attributes": [{"key": "fixture.child", "value": {"boolValue": child}},
                           {"key": "fixture.value", "value": {"intValue": "42"}}],
        }
        if child:
            span["parentSpanId"] = f"{number * 10:016x}"
        elif external_parent:
            span["parentSpanId"] = "aaaaaaaaaaaaaaaa"
        spans.append(span)
    attrs = []
    if service is not None:
        value = {"stringValue": service} if isinstance(service, str) else {"intValue": str(service)}
        attrs.append({"key": "service.name", "value": value})
    resources.append({"resource": {"attributes": attrs},
                      "scopeSpans": [{"scope": {"name": "fixture", "version": "1"}, "spans": spans}]})
payload = {"resourceSpans": resources}
Path("input.json").write_text(json.dumps(payload))

def attributes(items):
    result = {item["key"]: item["value"] for item in items}
    assert len(result) == len(items), "duplicate attribute key"
    return result

def state(raw):
    parts = raw.split(",")
    result = dict(part.split("=", 1) for part in parts)
    assert len(result) == len(parts)
    fields = result["ot"].split(";")
    result["ot"] = dict(field.split(":", 1) for field in fields)
    assert len(result["ot"]) == len(fields)
    return result

def index(documents):
    result = {}
    for document in documents:
        for rs in document["resourceSpans"]:
            resource = copy.deepcopy(rs["resource"])
            resource["attributes"] = attributes(resource.get("attributes", []))
            for ss in rs["scopeSpans"]:
                for original in ss["spans"]:
                    span = copy.deepcopy(original)
                    span["attributes"] = attributes(span["attributes"])
                    span["traceState"] = state(span["traceState"])
                    identity = (span["traceId"], span["spanId"])
                    assert identity not in result
                    result[identity] = (resource, ss["scope"], span)
    return result

source = index([payload])
roots = {"default": {2}, "custom": {1, 2}}

def read_output(mode):
    path = Path(mode + ".jsonl")
    raw = path.read_text() if path.exists() else ""
    if raw and not raw.endswith("\n"):
        return None  # Do not parse a line while the exporter is writing it.
    return index([json.loads(line) for line in raw.splitlines()])

def wait_counts(counts, deadline):
    while time.monotonic() < deadline:
        actual = {mode: read_output(mode) for mode in counts}
        if all(actual[m] is not None and len(actual[m]) == counts[m] for m in counts):
            return actual
        time.sleep(0.1)
    raise AssertionError("output counts did not arrive before the test deadline")

def verify(mode, actual, early):
    selected = roots[mode] if early else set(range(1, 7))
    expected = {key: copy.deepcopy(value) for key, value in source.items() if int(key[0], 16) in selected}
    for identity, (_, _, span) in expected.items():
        trigger = "root_span" if int(identity[0], 16) in roots[mode] else "trace_timeout"
        prefix = "otelcol.processor.adaptive_tail_sampling."
        span["attributes"][prefix + "rule"] = {"stringValue": "inspect"}
        span["attributes"][prefix + "trigger"] = {"stringValue": trigger}
    assert actual == expected, (mode, early, actual, expected)

started = time.monotonic()
request = Request("http://127.0.0.1:26031/v1/traces", json.dumps(payload).encode(),
                  {"Content-Type": "application/json"})
with build_opener(ProxyHandler({})).open(request, timeout=10) as response:
    assert response.status == 200
    result = json.loads(response.read())
    assert int(result.get("partialSuccess", {}).get("rejectedSpans", 0)) == 0, result

early = wait_counts({m: len(ids) * 2 for m, ids in roots.items()}, started + 6)
assert time.monotonic() - started < 8, "early check missed the pre-timeout window"
for mode, actual in early.items():
    verify(mode, actual, early=True)
    Path("early-" + mode + ".jsonl").write_bytes(Path(mode + ".jsonl").read_bytes())
print("Early trigger checks passed at", round(time.monotonic() - started, 2), "seconds")

final = wait_counts({"default": 12, "custom": 12}, started + 20)
for mode, actual in final.items():
    verify(mode, actual, early=False)
print("Final checks passed: 12 spans per pipeline, with exact parents and triggers")
```

The early check should find two spans in `default.jsonl` and four in `custom.jsonl`. The final check should find twelve in each. Every survivor is compared with its original fields and types, allowing only the `inspect` rule and expected trigger annotations. The external entry parent and local child's parent must both remain unchanged; `th:0` and vendor TraceState also remain unchanged for these inputs.

Stop the Collector with Ctrl-C after both checks pass. Use a new directory and a fresh Collector process on the next run so leftover files, cached decisions, or repeated writes to a running Collector cannot contaminate the assertions. In the local validation, the early checks passed around 1.1 seconds after sending; that is an observation from this fixture, not a timing guarantee.

A separate fresh run removed `IsRootSpan() or` from the custom expression. The gateway SERVER entry still triggered early, but the empty-parent worker trace waited for `trace_timeout` in that pipeline. This confirmed that the custom expression replaces rather than extends the default automatically.

## Account for the delay after the trigger

For normal timer-driven decisions, a matching root condition or `trace_timeout` moves the trace into the decision-delay phase. In 0.166.0, the timeout for a new, untriggered trace is armed after its input batch is buffered. It is not measured from span timestamps, and later arrivals do not restart it. In this fixture, a nonmatching trace therefore takes approximately ten seconds plus the one-second delay before export. Scheduling and exporter flushing add variability. See the [lifecycle documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/README.md#how-it-works).

```mermaid
flowchart TD
    A["First received span"] --> B["Accumulate received spans"]
    B -->|Root condition matches first| D["Wait decision_delay"]
    B -->|trace_timeout fires first| D
    D --> E["Evaluate rules on buffered spans"]
    B -->|Span-limit trigger wins| E
    B -->|Capacity eviction| V["Apply configured eviction policy immediately"]
```

A later matching span does not restart a decision delay that has already begun. A span-limit trigger skips that delay when it wins, and capacity eviction can force an earlier decision through the configured eviction policy. The [trigger implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/processor.go#L790) and eviction path make those separate cases explicit. The ten-second timeout is not a minimum residence time under every condition.

If an OTTL root condition raises an evaluation error, that evaluation is treated as nonmatching and counted with the `_root_span_condition` rule label. Invalid syntax is rejected during configuration validation. The simple missing/wrong-type comparisons above were nonmatches; do not assume all malformed inputs produce evaluation errors. See the [root-condition evaluator](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/processor.go#L760).

Changing this condition also changes which spans contribute to `root.`-scoped fingerprints. Those selectors use all matching spans at decision time, not just the first span that started the timer. Recheck your categories if you use them; the [fingerprint guide](https://oneuptime.com/blog/post/2026-12-01-preserve-rare-trace-patterns-adaptive-fingerprints/view) explains their scope.

Choose the trigger from an instrumentation boundary you understand, then size the delay using observed arrival patterns. An ended entry span does not prove every descendant has arrived. Keep trace-ID affinity, ensure upstream spans are recorded and exported, and test late arrivals separately. This fixture intentionally supplied complete local units in one request; it did not test overload, late-span caches, adaptive learning, or reconstruction of the absent upstream parent.
