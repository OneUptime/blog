# Prevent Catch-All Rules from Hiding Adaptive Tail-Sampling Error Rules

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, Tail Sampling, Adaptive Sampling, OTTL

Description: Put error rules before an adaptive tail-sampling catch-all, verify startup warnings, and test the selected rule and threshold on retained traces.

Put specific error rules before your baseline catch-all. In `adaptive_tail_sampling`, the first matching rule selects the sampler, and the resulting keep or drop is final. A baseline rule at the top can therefore hide a perfectly valid error rule below it. Increasing the error rule's retention rate will not help if that rule is never reached. See the [rule semantics](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/README.md#rules).

This guide tests the **alpha processor in Collector Contrib 0.166.0**. Its [component metadata](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/metadata.yaml) identifies its stability and distribution. The [alpha tracking issue](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49311) is closed, but that does not make historical proposal text the contract for current validation.

## Recognize the hidden rule

Suppose your intent is to retain received error traces without additional local probability reduction and sample other traces at 25%:

| Rule order | What actually selects the sampler |
|---|---|
| Catch-all baseline, then errors | Baseline handles every trace; errors is unreachable |
| Errors, then catch-all baseline | Errors handles matching traces; baseline handles the remainder |

A catch-all has no `conditions`. It matches before the processor considers whether its selected sampler will keep the trace. The implementation [returns the first matching rule](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/processor.go#L1034), then applies its threshold separately. There is no fallback to the next rule after a probability rejection.

```mermaid
flowchart TD
    E["Received error trace<br/>Low randomness in this test"] --> W["Wrong order: baseline first"]
    W --> B["Catch-all selects the 25% sampler"]
    B --> D["Drop is final<br/>Error rule is never evaluated"]
    E --> F["Corrected order: errors first"]
    F --> K["Error condition selects always_sample"]
    K --> O["Keep both received spans<br/>Rule errors, threshold 0"]
```

This differs from ordinary `tail_sampling` keep-policy composition. If you are migrating processors, review [fixed versus adaptive sampling](https://oneuptime.com/blog/post/2026-12-01-choose-fixed-or-adaptive-tail-sampling/view) before translating the rule list.

## Compare the two orders on identical input

Use a fresh disposable directory for every run: the file exporter can append old output. Save this as `collector.yaml`. The pipelines differ only in rule order and output destination.

The fixed `probabilistic` sampler is intentional. It isolates routing from learned rates, warmup, and fingerprint changes; the processor also supports fixed samplers. Here an error means native `span.status.code == ERROR` on any received span. An HTTP 500 attribute alone does not set that status.

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:26030
processors:
  adaptive_tail_sampling/wrong:
    trace_timeout: 10s
    decision_delay: 1s
    num_traces: 100
    rules:
      - name: baseline
        sampler: {type: probabilistic, sampling_percentage: 25}
      - name: errors
        conditions: ['span.status.code == STATUS_CODE_ERROR']
        sampler: {type: always_sample}
  adaptive_tail_sampling/fixed:
    trace_timeout: 10s
    decision_delay: 1s
    num_traces: 100
    rules:
      - name: errors
        conditions: ['span.status.code == STATUS_CODE_ERROR']
        sampler: {type: always_sample}
      - name: baseline
        sampler: {type: probabilistic, sampling_percentage: 25}
exporters:
  file/wrong:
    path: wrong.jsonl
    flush_interval: 100ms
  file/fixed:
    path: fixed.jsonl
    flush_interval: 100ms
service:
  telemetry:
    metrics:
      level: none
  pipelines:
    traces/wrong:
      receivers: [otlp]
      processors: [adaptive_tail_sampling/wrong]
      exporters: [file/wrong]
    traces/fixed:
      receivers: [otlp]
      processors: [adaptive_tail_sampling/fixed]
      exporters: [file/fixed]
```

In one terminal, point `COLLECTOR` at Contrib 0.166.0, validate, and start it:

```bash
export COLLECTOR=/absolute/path/to/otelcol-contrib
"$COLLECTOR" --version
"$COLLECTOR" validate --config=collector.yaml
"$COLLECTOR" --config=collector.yaml
```

Validation succeeds even with the wrong order. During startup, the wrong processor emits a warning containing `catch-all rule (no conditions) is followed by other rules`, with `rule: baseline` and `unreachable_rules: 1`. The corrected processor does not emit that warning. Wait for `Everything is ready` before sending data.

This is a warning, not a configuration rejection. The [startup check](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/processor.go#L296) looks for a rule with an empty condition list before another rule. Separately, setting `match` on a no-condition catch-all is invalid; omit that option on the baseline rule. That is checked by [configuration validation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/config.go#L389).

The fixture sends four traces, each with a request span and a child. Only the child has error status in the first two traces. Explicit `rv` randomness makes the outcomes repeatable:

| Trace ID suffix | Child status | Randomness prefix | Wrong order | Corrected order |
|---|---|---|---|---|
| `01` | ERROR | `2` | Drop | Keep through errors, `th:0` |
| `02` | ERROR | `e` | Keep through baseline, `th:c` | Keep through errors, `th:0` |
| `03` | OK | `e` | Keep through baseline, `th:c` | Keep through baseline, `th:c` |
| `04` | OK | `2` | Drop | Drop |

For these inputs, `th:c` encodes the 25% threshold and `th:0` adds no probability reduction. Every input already carries `th:0`; this is a synthetic received-data test, not a representative sample or an SDK head-sampling test. See the [rate-to-threshold decision path](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/processor.go#L909).

Trace `02` is the easy case to miss: it survives both configurations, but only one uses the intended error rule. Checking merely that an error appeared in your backend would give false confidence.

Save this as `probe.py`, then run `python3 probe.py` in a second terminal in the same directory:

```python
import copy, json, time
from collections import Counter
from pathlib import Path
from urllib.request import Request, build_opener, ProxyHandler

resources = []
for number, error, rv in [(1, True, "2"), (2, True, "e"),
                          (3, False, "e"), (4, False, "2")]:
    spans = []
    for child in (False, True):
        span = {
            "traceId": f"{number:032x}", "spanId": f"{number * 10 + int(child):016x}",
            "name": "child" if child else "request", "kind": 3 if child else 2,
            "startTimeUnixNano": "1800000000000000000",
            "endTimeUnixNano": "1800000000010000000", "flags": 1,
            "traceState": f"vendor=keep,ot=rv:{rv + '0' * 13};th:0",
            "status": {"code": 2 if child and error else 1},
            "attributes": [{"key": "fixture.child", "value": {"boolValue": child}},
                           {"key": "fixture.value", "value": {"intValue": "42"}}],
        }
        if child:
            span["parentSpanId"] = f"{number * 10:016x}"
        spans.append(span)
    resources.append({
        "resource": {"attributes": [{"key": "service.name", "value": {"stringValue": "checkout"}}]},
        "scopeSpans": [{"scope": {"name": "fixture", "version": "1"}, "spans": spans}],
    })
payload = {"resourceSpans": resources}
Path("input.json").write_text(json.dumps(payload))
request = Request("http://127.0.0.1:26030/v1/traces", json.dumps(payload).encode(),
                  {"Content-Type": "application/json"})
with build_opener(ProxyHandler({})).open(request, timeout=10) as response:
    assert response.status == 200
    result = json.loads(response.read())
    assert int(result.get("partialSuccess", {}).get("rejectedSpans", 0)) == 0, result
time.sleep(4)  # Check timer-driven output before stopping the Collector.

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
            resource["attributes"] = attributes(resource["attributes"])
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
prefix = "otelcol.processor.adaptive_tail_sampling."
for mode, kept in [("wrong", {2, 3}), ("fixed", {1, 2, 3})]:
    expected = {key: copy.deepcopy(value) for key, value in source.items() if int(key[0], 16) in kept}
    for identity, (_, _, span) in expected.items():
        errors_rule = mode == "fixed" and int(identity[0], 16) in {1, 2}
        span["traceState"]["ot"]["th"] = "0" if errors_rule else "c"
        span["attributes"][prefix + "rule"] = {"stringValue": "errors" if errors_rule else "baseline"}
        span["attributes"][prefix + "trigger"] = {"stringValue": "root_span"}
    actual = index([json.loads(line) for line in Path(mode + ".jsonl").read_text().splitlines()])
    assert actual == expected, (mode, actual, expected)
    counts = Counter(span["attributes"][prefix + "rule"]["stringValue"] for _, _, span in actual.values())
    print(mode, "trace IDs:", sorted(kept), "span counts by rule:", dict(counts))
```

Expect four spans from trace IDs `02` and `03` in `wrong.jsonl`, all labelled `baseline`. Expect six spans from `01`, `02`, and `03` in `fixed.jsonl`: four labelled `errors` and two labelled `baseline`.

The assertions check every retained span against its input, allowing only the expected rule/trigger annotations and threshold changes. Native IDs, parent relationships, names, timestamps, status, flags, typed attributes, resource, scope, and vendor TraceState must survive unchanged. Both received spans of a retained trace must be present. The check runs while the Collector is alive, so shutdown flushing cannot supply the result. Stop it with Ctrl-C after the assertions pass.

## Treat the warning as one check, not a reachability proof

The startup check does not prove that arbitrary OTTL conditions are mutually exclusive. In a separate fresh run, adding `conditions: ['true']` to the first baseline rule still produced the wrong-order output, but emitted no early-catch-all warning: the condition list was no longer empty.

A broader business condition can similarly shadow a later specific rule for overlapping traffic. Review ordering even when validation and startup are quiet. For multi-condition rules, use the [any_span versus same_span guide](https://oneuptime.com/blog/post/2026-12-01-adaptive-tail-sampling-any-span-same-span/view) to check which span must provide each fact.

```mermaid
flowchart LR
    V["Validate the configuration"] --> W["Inspect startup warnings"]
    W --> T["Send matching and nonmatching traces<br/>Include low and high randomness"]
    T --> I["Compare exact retained trace and span IDs"]
    I --> A["Check rule annotations and thresholds<br/>Count spans per selected rule"]
    A --> R["Verify unchanged fields and both received spans"]
```

Use that sequence when changing a rule list. A startup warning identifies a definite unreachable suffix. Missing warnings do not establish correct routing, and exported annotations describe only retained traces. Keep known drop controls alongside positive examples.

The correction makes the error rule reachable; it cannot recover spans dropped upstream or error evidence that arrives after a decision. Keep trace-ID affinity, size buffers for your traffic, and allow an appropriate arrival window. `always_sample` also preserves stricter incoming sampling state rather than undoing it. The [processor lifecycle and limits](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/README.md#how-it-works) still apply. This local test did not exercise overload, late arrivals, adaptive convergence, or backend storage behavior.
