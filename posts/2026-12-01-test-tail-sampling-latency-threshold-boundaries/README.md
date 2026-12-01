# Test Tail-Sampling Latency Boundaries and Span Order

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, Tail Sampling, Distributed Tracing, Latency

Description: Test both latency thresholds with nanosecond fixtures and span permutations, exposing millisecond truncation and an upper-bound defect in Collector 0.166.0.

A latency policy with `threshold_ms: 100` and `upper_threshold_ms: 200` looks like a straightforward duration band. Test it before relying on that interpretation. In **Collector Contrib 0.166.0**, integer-millisecond truncation shifts the effective boundaries, and a traversal defect can admit a trace whose complete observed range exceeds the upper limit.

The local test below separates those two effects. It verifies which trace IDs survive and checks that every exported span, resource, and instrumentation scope remains unchanged. It is a characterization of this pinned release, including the defect, rather than an assertion that its upper-bound behavior is correct.

## Establish the Single-Span Boundaries

For a valid nonnegative interval, the pinned [latency evaluator](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/latency.go) truncates elapsed nanoseconds to whole milliseconds. With a nonzero upper threshold, the comparison is:

```text
milliseconds = elapsed_nanoseconds // 1_000_000
keep when lower < milliseconds <= upper
```

The lower bound is exclusive; the upper bound is inclusive **after truncation**. With lower 100 and upper 200, these single-span results follow:

| Duration | Integer milliseconds | Kept? |
|---|---:|---|
| 100ms − 1ns | 99 | No |
| 100ms | 100 | No |
| 100ms + 1ns | 100 | No |
| 101ms − 1ns | 100 | No |
| 101ms | 101 | Yes |
| 200ms − 1ns | 199 | Yes |
| 200ms | 200 | Yes |
| 200ms + 1ns | 200 | Yes |
| 201ms − 1ns | 200 | Yes |
| 201ms | 201 | No |

Thus the single-span acceptance interval is `[101ms, 201ms)`, not the unrounded `(100ms, 200ms]` interval you might expect. These statements assume populated, ordered timestamps and ordinary representable durations; the policy is not a timestamp validator.

```mermaid
flowchart LR
    N[Elapsed nanoseconds] --> M[Truncate to whole milliseconds]
    M --> L{More than 100?}
    L -->|No| R[No keep decision]
    L -->|Yes| U{At most 200?}
    U -->|Yes| K[Keep]
    U -->|No| R
```

## Check the Whole Traversal, Not Just Each Span

The documented duration is the extent from the earliest received start to the latest received end, including gaps. It is neither the sum of span durations nor necessarily one request's response time. However, the 0.166.0 implementation updates those extrema *inside* a callback. Its [iteration helper](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/util.go) returns as soon as that callback matches. A matching partial traversal can therefore stop evaluation before a later span expands the range past the upper limit.

For two spans starting together, one lasting 150ms and the other 300ms:

```mermaid
flowchart TD
    A[Short span visited first] --> B[Running range is 150ms]
    B --> C[Matches and returns Keep]
    C --> D[Both buffered spans exported despite 300ms total range]
    E[Long span visited first] --> F[Running range is 300ms]
    F --> G[Short span cannot reduce that range]
    G --> H[No match]
```

This is not simply a check that any individual span lies inside the band. Consider three spans: A covers 0–50ms, B covers 100–150ms, and C covers 250–300ms. Each lasts only 50ms, but some partial traversals span 150ms or 200ms:

| Traversal order | First matching running range | Observed result |
|---|---|---|
| A, B, C | 150ms after B | Keep all three |
| A, C, B | None | Do not keep |
| B, A, C | 150ms after A | Keep all three |
| B, C, A | 200ms after C | Keep all three |
| C, A, B | None | Do not keep |
| C, B, A | 200ms after B | Keep all three |

[Issue 43948](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/43948) reports this upper-threshold problem against 0.137.0. It was closed as inactive/not planned on March 6, 2026, not resolved by a linked implementation fix. The runtime results here reproduce the behavior on 0.166.0; issue closure alone does not establish a fixed release.

## Run a Small Local Characterization Test

Use a fresh directory and Contrib **0.166.0**. Save this as `collector.yaml`. The only policy is the latency band, avoiding other keep policies that could obscure the result.

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:26020
processors:
  tail_sampling:
    sampling_strategy: trace-complete
    decision_wait: 2s
    decision_wait_after_root_received: 0s
    num_traces: 100
    policies:
      - name: bounded-latency
        type: latency
        latency:
          threshold_ms: 100
          upper_threshold_ms: 200
exporters:
  file:
    path: ./out.jsonl
    flush_interval: 100ms
service:
  telemetry:
    metrics:
      level: none
  pipelines:
    traces:
      receivers: [otlp]
      processors: [tail_sampling]
      exporters: [file]
```

`trace-complete` chooses the timer-based strategy; it does not guarantee that every span has arrived. The lab sends each trace's spans together, disables root acceleration, and uses a two-second decision wait. Those settings let us test traversal of already-buffered spans without deliberately introducing late arrivals. See the pinned [sampling strategies](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/README.md#sampling-strategies) for the distinction.

Start the local process:

```bash
otelcol-contrib --version
otelcol-contrib validate --config=collector.yaml
otelcol-contrib --config=collector.yaml
```

Wait for the ready message. Save this as `send.py`. It sends fourteen single-span boundaries, both orders of the two-span example, and all six orders of the three-span example. The extra 0ns, 1ns, sub-millisecond, and 1ms cases also support testing the default lower bound.

```python
import itertools
import json
from pathlib import Path
from urllib.request import Request, ProxyHandler, build_opener

MS = 1_000_000
BASE = 1_796_126_460_000_000_000
cases = [
    ("zero", 0), ("one_ns", 1), ("below_one_ms", MS - 1), ("one_ms", MS),
    ("lower_minus_1ns", 100 * MS - 1), ("lower_exact", 100 * MS),
    ("lower_plus_1ns", 100 * MS + 1), ("below_101ms", 101 * MS - 1),
    ("exact_101ms", 101 * MS), ("upper_minus_1ns", 200 * MS - 1),
    ("upper_exact", 200 * MS), ("upper_plus_1ns", 200 * MS + 1),
    ("below_201ms", 201 * MS - 1), ("exact_201ms", 201 * MS),
]
traces = [(name, [("only", 0, duration)]) for name, duration in cases]
for order in itertools.permutations([("short", 0, 150 * MS), ("long", 0, 300 * MS)]):
    traces.append(("-".join(s[0] for s in order), order))
for order in itertools.permutations([("A", 0, 50 * MS), ("B", 100 * MS, 50 * MS),
                                     ("C", 250 * MS, 50 * MS)]):
    traces.append(("-".join(s[0] for s in order), order))
resources = []
for n, (case, layout) in enumerate(traces, 1):
    start = BASE + n * 1000 * MS
    spans = []
    for j, (name, offset, duration) in enumerate(layout, 1):
        spans.append({"traceId": f"{n:032x}", "spanId": f"{n * 10 + j:016x}",
            "name": name, "kind": 1, "traceState": "vendor=boundary", "flags": 1,
            "startTimeUnixNano": str(start + offset),
            "endTimeUnixNano": str(start + offset + duration),
            "attributes": [{"key": "fixture.case", "value": {"stringValue": case}},
                           {"key": "fixture.index", "value": {"intValue": str(n)}}],
            "status": {"code": 1}})
    resources.append({"resource": {"attributes": [
        {"key": "service.name", "value": {"stringValue": "boundary-lab"}}]},
        "scopeSpans": [{"scope": {"name": "fixture.latency", "version": "1.0"},
                        "spans": spans}]})
payload = {"resourceSpans": resources}
Path("inputs.json").write_text(json.dumps(payload))
request = Request("http://127.0.0.1:26020/v1/traces", json.dumps(payload).encode(),
                  {"Content-Type": "application/json"})
with build_opener(ProxyHandler({})).open(request, timeout=10) as response:
    assert response.status == 200
    response.read()
print("Sent 22 traces containing 36 spans")
```

Save the following as `verify.py`. The expected IDs deliberately record 0.166.0's observed behavior, including traces admitted by the defect. A future corrected implementation should change that result; investigate the difference instead of weakening the assertion.

```python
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
    output = {}
    for document in documents:
        for resource in document.get("resourceSpans", []):
            for scope in resource.get("scopeSpans", []):
                for span in scope.get("spans", []):
                    key = (span["traceId"], span["spanId"])
                    assert key not in output, "Duplicate span"
                    output[key] = normalize([
                        {k: v for k, v in resource.items() if k != "scopeSpans"},
                        {k: v for k, v in scope.items() if k != "spans"}, span])
    return output

source = index([json.loads(Path("inputs.json").read_text())])
# Observed 0.166.0 behavior, including the upper-bound traversal defect.
keep = {f"{n:032x}" for n in [9, 10, 11, 12, 13, 15, 17, 19, 20, 22]}
expected = {k: v for k, v in source.items() if k[0] in keep}
actual = index([json.loads(line) for line in Path("out.jsonl").read_text().splitlines()])
assert actual == expected, "Unexpected selection or changed span/resource/scope fields"
assert len(actual) == 19
print("PASS: 10 traces / 19 unchanged spans match the pinned behavior")
```

In another terminal in the same directory, run:

```bash
python3 send.py
sleep 6
python3 verify.py
```

Keep the Collector running until verification finishes. That demonstrates timer-driven output rather than relying on shutdown to flush pending decisions. The tested run selected ten traces containing nineteen spans. The verifier accepts batch regrouping and attribute reordering, but rejects missing or added spans, changed timestamps, altered scope metadata, and changed OTLP attribute types. Negative controls deliberately made those changes and failed the comparison.

Afterward, stop this local Collector with Ctrl-C and wait for shutdown. Use a new directory for each further run so previous file output cannot contaminate the result.

## Verify Defaults Separately

The pinned [configuration fields](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/config.go) are integer milliseconds. Additional isolated runs of the same fixture confirmed these settings:

| Latency configuration | Observed meaning in 0.166.0 |
|---|---|
| `threshold_ms: 100`, upper omitted | No upper limit; accepts integer milliseconds greater than 100 |
| `threshold_ms: 100`, `upper_threshold_ms: 0` | Same result as omitting the upper limit |
| Lower omitted, `upper_threshold_ms: 200` | Lower defaults to 0; accepts positive whole milliseconds through 200, subject to the traversal defect |
| `latency: {}` | Both default to 0; no upper limit, but 0ns, 1ns, and 999,999ns do not qualify |

An upper value of zero does **not** mean “only zero-duration traces.” These variants intentionally produce different selected IDs from the public bounded-policy verifier; use separately specified expectations when testing them.

## Use the Results When Choosing a Policy

Do not rely on this pinned upper threshold as a strict whole-trace exclusion rule. Span order can change through instrumentation, batching, and regrouping; sorting one input example or increasing `decision_wait` does not repair the early return inside the evaluator. The local test contains all intended spans before evaluation and still reproduces the problem.

If the actual requirement is simply to keep slow traces with no upper cutoff, a lower-only policy expresses that different requirement. If you mean one inbound request span, select that span explicitly; excluding asynchronous work from the measured duration is a different decision from bounding the entire trace extent. Neither change should be presented as an equivalent fix for a strict whole-trace band.

Retain this fixture when evaluating an upgrade and add representative production trace layouts. The local checks do not cover distributed routing, clock skew, malformed timestamps, or late arrivals. Keep trace-ID affinity and sufficient buffering, then test the complete policy set: another top-level keep policy can retain a trace that this latency policy does not select.
