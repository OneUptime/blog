# Validate Tail-Sampling Thresholds Across Overlapping Policies

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, Tail Sampling, Distributed Tracing, Probability Sampling

Description: Test OR and AND sampling thresholds, stricter upstream state, deterministic keeps, and hard drops with a fixture that detects errors hidden by unchanged trace counts.

Two tail-sampling configurations can export exactly the same spans while writing different sampling thresholds. If your backend uses those thresholds for adjusted counts, checking only how many traces survived misses an important failure.

This test targets **Collector Contrib 0.166.0**, with `sampling_strategy: trace-complete`, `sample_on_first_match: false`, and the alpha `processor.tailsamplingprocessor.usetracestate` feature gate enabled. The gate is disabled by default. These settings matter: the test verifies the ordinary multi-policy evaluation path, not every sampling strategy. See the [pinned TraceState documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/README.md#tracestate-handling).

## Write down the expected thresholds first

OpenTelemetry's consistent sampling model keeps an item when its randomness `R` is at least the rejection threshold `T`. A larger `T` corresponds to a smaller probability. In `tracestate`, `th` uses hexadecimal with trailing zeros omitted: 50% has `th:8`, while 25% has `th:c`. The full thresholds are `0x80000000000000` and `0xc0000000000000`. See the [probability specification](https://opentelemetry.io/docs/specs/otel/trace/tracestate-probability-sampling/).

For valid inputs in this processor path:

| Situation | Expected threshold behavior |
|---|---|
| Several ordinary top-level policies vote keep | Smallest threshold among those keep votes |
| All subpolicies in an `and` policy pass | Largest subpolicy threshold |
| An ERROR-status keep policy matches | Its local contribution is zero |
| A span already has a stricter upstream `th` | Preserve that stricter value on that span |
| A top-level hard `drop` policy matches | Export no spans for the decided trace |

The [decision loop](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/processor.go#L901), [AND evaluator](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/and.go#L51), and [threshold writer](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/util.go#L105) implement these separate operations.

With a shared randomness value, the 25% selection is contained within the 50% selection. Their OR is 50%, and their AND is 25%; these are not independent draws whose probabilities should be added or multiplied.

```mermaid
flowchart TD
    R["Same trace randomness<br/>passes both policies"] --> A["25% policy<br/>th:c"]
    R --> B["50% policy<br/>th:8"]
    A --> O["Top-level OR<br/>min threshold = 8"]
    B --> O
    A --> N["AND subpolicies<br/>max threshold = c"]
    B --> N
    O --> U["Preserve any stricter<br/>upstream span threshold"]
    N --> U
```

## Compare two pipelines with identical input

Use a fresh directory, Python 3, and a Contrib 0.166.0 binary named `otelcol-contrib` on your path. Save `collector.yaml` below.

The OR pipeline has two probabilistic keep policies and an ERROR-status keep policy. The AND pipeline requires both probabilities and deliberately has **no ERROR override**. Both have the same hard-drop rule. Putting that rule last also checks the processor's documented drop precedence; [policy loading moves top-level drop policies ahead of ordinary policies](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/processor.go#L239).

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:26026
processors:
  tail_sampling/or:
    sampling_strategy: trace-complete
    decision_wait: 3s
    decision_wait_after_root_received: 0s
    drop_pending_traces_on_shutdown: true
    sample_on_first_match: false
    num_traces: 100
    policies:
      - name: narrow-25
        type: probabilistic
        probabilistic: {sampling_percentage: 25}
      - name: broad-50
        type: probabilistic
        probabilistic: {sampling_percentage: 50}
      - name: errors
        type: status_code
        status_code: {status_codes: [ERROR]}
      - name: hard-drop
        type: drop
        drop:
          drop_sub_policy:
            - name: blocked
              type: boolean_attribute
              boolean_attribute: {key: fixture.block, value: true}
  tail_sampling/and:
    sampling_strategy: trace-complete
    decision_wait: 3s
    decision_wait_after_root_received: 0s
    drop_pending_traces_on_shutdown: true
    sample_on_first_match: false
    num_traces: 100
    policies:
      - name: both-probabilities
        type: and
        and:
          and_sub_policy:
            - name: narrow-25
              type: probabilistic
              probabilistic: {sampling_percentage: 25}
            - name: broad-50
              type: probabilistic
              probabilistic: {sampling_percentage: 50}
      - name: hard-drop
        type: drop
        drop:
          drop_sub_policy:
            - name: blocked
              type: boolean_attribute
              boolean_attribute: {key: fixture.block, value: true}
exporters:
  file/or:
    path: ./or.jsonl
    flush_interval: 100ms
  file/and:
    path: ./and.jsonl
    flush_interval: 100ms
service:
  telemetry:
    metrics:
      level: none
  pipelines:
    traces/or:
      receivers: [otlp]
      processors: [tail_sampling/or]
      exporters: [file/or]
    traces/and:
      receivers: [otlp]
      processors: [tail_sampling/and]
      exporters: [file/and]
```

Validate and start the Collector in one terminal:

```bash
otelcol-contrib validate \
  --feature-gates=+processor.tailsamplingprocessor.usetracestate \
  --config=collector.yaml
otelcol-contrib \
  --feature-gates=+processor.tailsamplingprocessor.usetracestate \
  --config=collector.yaml
```

The receiver is loopback-only. The three-second timer is for this finite fixture; it does not establish that a real distributed trace has finished. Disabling root acceleration makes the test use the ordinary timer path.

```mermaid
flowchart LR
    I["Seven synthetic traces<br/>two spans each"] --> R["One OTLP receiver"]
    R --> O["OR pipeline<br/>25%, 50%, ERROR, drop"]
    R --> A["AND pipeline<br/>25% AND 50%, drop"]
    O --> F["or.jsonl<br/>five traces, ten spans"]
    A --> G["and.jsonl<br/>three traces, six spans"]
    F --> V["Verify IDs, every th,<br/>and unchanged remaining fields"]
    G --> V
```

## Send a small overlap matrix

Each trace carries an explicit 14-digit `rv`. These values are deliberately chosen test data, not a production randomness generator. All spans within a trace share the same `rv` and incoming `th`.

| ID | `rv` starts with | Incoming `th` | Extra condition | OR output `th` | AND output `th` |
|---|---|---|---|---|---|
| 1 | `e` | `0` | Both probabilities pass | `8` | `c` |
| 2 | `a` | `0` | Only 50% passes | `8` | Dropped |
| 3 | `f` | `e` | Stricter upstream threshold | `e` | `e` |
| 4 | `e` | `0` | ERROR plus both probabilities | `0` | `c` |
| 5 | `2` | `0` | ERROR, neither probability passes | `0` | Dropped |
| 6 | `e` | `0` | ERROR and hard-drop marker | Dropped | Dropped |
| 7 | `2` | `0` | No keep policy matches | Dropped | Dropped |

Save `send.py`. Only the child of trace 6 carries the hard-drop marker, so the test also checks that the veto applies to the received trace rather than just that marked span.

```python
import json
from pathlib import Path
from urllib.request import Request, build_opener, ProxyHandler

# identity, first rv hex digit, incoming th, ERROR status, hard-drop marker
cases = [(1, "e", "0", False, False), (2, "a", "0", False, False),
         (3, "f", "e", False, False), (4, "e", "0", True, False),
         (5, "2", "0", True, False), (6, "e", "0", True, True),
         (7, "2", "0", False, False)]
doc = {"resourceSpans": []}
for identity, rv, th, error, blocked in cases:
    spans = []
    for child in (False, True):
        span = {
            "traceId": f"{identity:032x}", "spanId": f"{2 * identity + child:016x}",
            "traceState": f"vendor=keep,ot=rv:{rv}0000000000000;th:{th}",
            "name": "child" if child else "request", "kind": 1 if child else 2,
            "flags": 1, "startTimeUnixNano": "1806580800000000000",
            "endTimeUnixNano": "1806580800010000000",
            "attributes": [{"key": "fixture.child", "value": {"boolValue": child}}],
            "status": {"code": 2, "message": "synthetic failure"} if error and not child else {}
        }
        if child:
            span["parentSpanId"] = f"{2 * identity:016x}"
            if blocked: span["attributes"].append({"key": "fixture.block", "value": {"boolValue": True}})
        spans.append(span)
    doc["resourceSpans"].append({
        "resource": {"attributes": [{"key": "service.name", "value": {"stringValue": "overlap-lab"}}]},
        "scopeSpans": [{"scope": {"name": "overlap-fixture", "version": "1"}, "spans": spans}]
    })
Path("input.json").write_text(json.dumps(doc))
request = Request("http://127.0.0.1:26026/v1/traces", data=json.dumps(doc).encode(),
                  headers={"Content-Type": "application/json"})
with build_opener(ProxyHandler({})).open(request, timeout=10) as response:
    assert response.status == 200
    assert int(json.load(response).get("partialSuccess", {}).get("rejectedSpans", 0)) == 0
print("Sent seven synthetic traces, two spans each")
```

## Inspect exported state, not just retention

Save `verify.py`. It compares each span with its original resource and scope, normalizes attribute and TraceState member ordering, and allows only the expected `th` changes. Native trace/span IDs, parent IDs, status, timestamps, typed attributes, randomness, and the unrelated `vendor` entry must survive unchanged. Duplicate record identities or attribute keys fail verification.

```python
import copy
import json
from pathlib import Path

def normalize(value):
    if isinstance(value, list): return [normalize(v) for v in value]
    if not isinstance(value, dict): return value
    result = {k: normalize(v) for k, v in value.items()}
    if "attributes" in result:
        attrs = result["attributes"]
        assert len({a["key"] for a in attrs}) == len(attrs), "Duplicate attribute keys"
        attrs.sort(key=lambda a: a["key"])
    return result

def index(documents):
    result = {}
    for document in documents:
        for resource in document.get("resourceSpans", []):
            for scope in resource.get("scopeSpans", []):
                for source in scope.get("spans", []):
                    span = copy.deepcopy(source)
                    members = [item.split("=", 1) for item in span["traceState"].split(",")]
                    assert len(dict(members)) == len(members)
                    state = dict(members)
                    fields = [item.split(":", 1) for item in state["ot"].split(";")]
                    assert len(dict(fields)) == len(fields)
                    state["ot"] = dict(fields)
                    span["traceState"] = state
                    key = (span["traceId"], span["spanId"])
                    assert key not in result, "Duplicate span identity"
                    result[key] = normalize([
                        {k: v for k, v in resource.items() if k != "scopeSpans"},
                        {k: v for k, v in scope.items() if k != "spans"}, span])
    return result

source = index([json.loads(Path("input.json").read_text())])
thresholds = {"or": {1: "8", 2: "8", 3: "e", 4: "0", 5: "0"},
              "and": {1: "c", 3: "e", 4: "c"}}
for pipeline, expected_thresholds in thresholds.items():
    expected = {k: copy.deepcopy(v) for k, v in source.items()
                if int(k[0], 16) in expected_thresholds}
    for (trace_id, _), (_, _, span) in expected.items():
        span["traceState"]["ot"]["th"] = expected_thresholds[int(trace_id, 16)]
    actual = index([json.loads(line) for line in Path(pipeline + ".jsonl").read_text().splitlines()])
    assert actual == expected, pipeline + " changed IDs, thresholds, or other fields"
    assert len(actual) == 2 * len(expected_thresholds)
    print(pipeline, "PASS:", len(actual), "spans; all thresholds and remaining fields match")
```

After the Collector reports readiness, run these commands in a second terminal in the same directory:

```bash
python3 send.py
sleep 7
python3 verify.py
```

Keep the Collector running through verification. The tested release exported ten OR spans and six AND spans with exactly the table's thresholds. `drop_pending_traces_on_shutdown: true` prevents shutdown from supplying a misleading successful result for pending traces. Stop the process with Ctrl-C after the check; start from a fresh directory for another run.

## Use first-keep exit as a negative control

For a separate disposable run, change only `tail_sampling/or.sample_on_first_match` to `true`. Keep the same policy order and fixtures. The existing verifier **must fail**.

In the tested control, the OR pipeline retained the same five traces and ten spans. However, traces 1 and 4 carried `th:c`: the first 25% keep stopped evaluation before the broader 50% policy or ERROR policy could contribute `th:8` or `th:0`. The AND pipeline remained unchanged. This is why a dashboard showing the expected retained count is insufficient.

The warning concerns stopping after a successful keep in this multi-policy model. A different rule engine can select the first matching condition and make that rule's keep-or-drop decision final; that is a different contract, discussed in [issue 48898](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/48898). Its historical proposal is not the source of truth for the current `tail_sampling` API.

Keep this recipe scoped to `trace-complete`. In 0.166.0, [the span-ingest path returns on its first terminal keep](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/processor.go#L993) rather than performing this full OR-minimum pass, even with `sample_on_first_match: false`.

Finally, this fixture proves selection and metadata behavior, not population-count accuracy. Production needs valid upstream randomness and thresholds, trace-ID affinity, and a downstream consumer that understands the sampling contract. Policy labels and vote counters are useful diagnostics, but checking the exported `th` on every retained span is the verification that catches this failure. For the broader metric implications, see [preserving unbiased request metrics](https://oneuptime.com/blog/post/2026-08-25-unbiased-metrics-tail-sampling/view).
