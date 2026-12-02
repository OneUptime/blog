# Diagnose Tail-Sampling OTTL Errors Separately from Nonmatches

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, OTTL, Tail Sampling, Troubleshooting

Description: Distinguish false OTTL conditions from tail-sampling evaluation errors using a local fixture, exact counters, and the behavior of each error mode.

A missing trace does not tell you whether an OTTL condition returned false or failed to evaluate. A successful OTLP response does not answer that question either: the tail sampler can accept spans, buffer them, and evaluate its policies later.

This guide uses **Collector Contrib 0.166.0** with `sampling_strategy: trace-complete`. We will deliberately supply one invalid numeric string, distinguish it from an ordinary nonmatch, and verify what happens when another policy keeps the same trace.

## Follow the error to the right boundary

Consider this condition:

```text
Double(span.attributes["fixture.score"]) > 100.0
```

A score of `"200"` matches. A score of `"20"` evaluates successfully and returns false. A score of `"bad"` produces a conversion error. The [Double implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_double.go) uses the [numeric getter](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/expression.go), which attempts to parse string inputs.

With `error_mode: propagate`, that error leaves the OTTL policy evaluator. The trace-complete decision loop records it and continues to other policies. It does not turn the original, already accepted OTLP request into a failed response. Another keep policy can still retain the trace; an explicit hard-drop policy has precedence. These are the tail sampler's [decision rules](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/processor.go#L903), rather than the transform processor's payload error behavior.

```mermaid
flowchart TD
    I["Received spans"] --> B["Buffer by trace ID"]
    B --> T["Timer evaluates policies"]
    T --> S{"Score condition"}
    S -->|false| N["Record a nonmatching vote"]
    S -->|error with propagate| E["Increment evaluation errors<br/>No vote for this policy"]
    S -->|true| K["Record a keep vote"]
    N --> P["Evaluate remaining policies"]
    E --> P
    K --> P
    P --> F["One final trace decision"]
    F --> O["Export buffered spans if retained"]
```

The [OTTL tail policy](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/ottl.go) stops at its first successful match or propagated error. Consequently, error counts are not a census of every malformed span: an earlier match can prevent a later bad value from being inspected.

## Reproduce a nonmatch, an error, and a rescued trace

Use a fresh disposable directory for each run. Save the following as `collector.yaml`. The second policy keeps traces carrying the boolean attribute `fixture.keep: true`. `sample_on_first_match: false` ensures both policies execute for this test.

Debug logging is useful here because all inputs are synthetic. OTTL debug messages can include the complete transform context, so use it deliberately when troubleshooting real telemetry.

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:26032
processors:
  tail_sampling/diagnose:
    sampling_strategy: trace-complete
    decision_wait: 1s
    decision_wait_after_root_received: 0s
    drop_pending_traces_on_shutdown: true
    num_traces: 100
    sample_on_first_match: false
    policies:
      - name: score
        type: ottl_condition
        ottl_condition:
          error_mode: propagate
          span:
            - 'Double(span.attributes["fixture.score"]) > 100.0'
      - name: backup
        type: boolean_attribute
        boolean_attribute: {key: fixture.keep, value: true}
exporters:
  file:
    path: traces.jsonl
    flush_interval: 100ms
service:
  telemetry:
    logs:
      level: debug
    metrics:
      level: detailed
      readers:
        - pull:
            exporter:
              prometheus:
                host: 127.0.0.1
                port: 26033
                without_type_suffix: true
                without_units: true
  pipelines:
    traces:
      receivers: [otlp]
      processors: [tail_sampling/diagnose]
      exporters: [file]
```

With the official Contrib 0.166.0 executable on your path, run:

```bash
otelcol-contrib validate --config=collector.yaml
otelcol-contrib --config=collector.yaml
```

Wait for the Collector to report that it is ready. Validation alone is insufficient evidence that this policy can start: in this version, replacing the condition with the malformed expression `Double(` passed `validate` but failed startup with `failed to create policy evaluator for "score"`. A well-formed expression can then encounter a separate, data-dependent error after startup.

Save this as `probe.py`. It sends five traces, waits for timer-based decisions while the Collector is running, and compares the exported spans with their original typed values, parent IDs, timestamps, resource, and scope.

```python
import copy, json, re, sys, time
from pathlib import Path
from urllib.request import Request, build_opener, ProxyHandler

mode = sys.argv[1]
assert mode in {"propagate", "ignore", "silent"}
opener = build_opener(ProxyHandler({}))
resources = []
for number, scores, backup in [(1, ["200"], False), (2, ["20"], False),
                               (3, ["bad"], False), (4, ["bad"], True),
                               (5, ["bad", "200"], False)]:
    spans = []
    for position, score in enumerate(scores):
        span = {
            "traceId": f"{number:032x}", "spanId": f"{number * 10 + position:016x}",
            "name": "child" if position else "request", "kind": 1,
            "startTimeUnixNano": "1800000000000000000",
            "endTimeUnixNano": "1800000000010000000", "flags": 1,
            "traceState": "vendor=keep", "status": {"code": 1},
            "attributes": [{"key": "fixture.score", "value": {"stringValue": score}},
                           {"key": "fixture.keep", "value": {"boolValue": backup}},
                           {"key": "fixture.number", "value": {"intValue": str(number)}}],
        }
        if position:
            span["parentSpanId"] = f"{number * 10:016x}"
        spans.append(span)
    resources.append({
        "resource": {"attributes": [{"key": "service.name", "value": {"stringValue": "fixture"}}]},
        "scopeSpans": [{"scope": {"name": "policy-test", "version": "1"}, "spans": spans}],
    })
payload = {"resourceSpans": resources}
Path("input.json").write_text(json.dumps(payload))
request = Request("http://127.0.0.1:26032/v1/traces", json.dumps(payload).encode(),
                  {"Content-Type": "application/json"})
with opener.open(request, timeout=10) as response:
    assert response.status == 200
    result = json.loads(response.read())
    assert int(result.get("partialSuccess", {}).get("rejectedSpans", 0)) == 0, result

def total(raw, suffix, **wanted):
    name = "otelcol_processor_tail_sampling_" + suffix
    value = 0.0
    for line in raw.splitlines():
        match = re.fullmatch(re.escape(name) + r'(?:\{(.*)\})?\s+(\S+)', line)
        if not match:
            continue
        labels = {key: json.loads('"' + val + '"') for key, val in
                  re.findall(r'(\w+)="((?:\\.|[^"\\])*)"', match[1] or "")}
        if all(labels.get(key) == val for key, val in wanted.items()):
            value += float(match[2])
    return value

deadline = time.monotonic() + 20
while time.monotonic() < deadline:
    with opener.open("http://127.0.0.1:26033/metrics", timeout=10) as response:
        metrics = response.read().decode()
    if total(metrics, "global_count_traces_sampled") == 5:
        break
    time.sleep(0.1)
else:
    raise AssertionError("five decisions were not recorded before the deadline")
Path("metrics.txt").write_text(metrics)
expected_kept = {1, 4} if mode == "propagate" else {1, 4, 5}
assert total(metrics, "global_count_traces_sampled", sampled="true") == len(expected_kept)
assert total(metrics, "sampling_policy_evaluation_error") == (3 if mode == "propagate" else 0)
assert total(metrics, "sampling_policy_execution_count", policy="diagnose.score") == 5
assert total(metrics, "sampling_policy_execution_count", policy="diagnose.backup") == 5
assert total(metrics, "count_traces_sampled", policy="diagnose.score") == (2 if mode == "propagate" else 5)

def attributes(items):
    result = {item["key"]: item["value"] for item in items}
    assert len(result) == len(items), "duplicate attribute key"
    return result

def index(documents):
    result = {}
    for doc in documents:
        for rs in doc["resourceSpans"]:
            resource = copy.deepcopy(rs["resource"])
            resource["attributes"] = attributes(resource["attributes"])
            for ss in rs["scopeSpans"]:
                for original in ss["spans"]:
                    span = copy.deepcopy(original)
                    span["attributes"] = attributes(span["attributes"])
                    key = (span["traceId"], span["spanId"])
                    assert key not in result
                    result[key] = (resource, ss["scope"], span)
    return result

source = index([payload])
expected = {key: value for key, value in source.items() if int(key[0], 16) in expected_kept}
while time.monotonic() < deadline:
    path = Path("traces.jsonl")
    raw = path.read_text() if path.exists() else ""
    if raw.endswith("\n"):
        actual = index([json.loads(line) for line in raw.splitlines()])
        if len(actual) == len(expected):
            assert actual == expected, (actual, expected)
            break
    time.sleep(0.1)
else:
    raise AssertionError("expected exported spans did not arrive")
print(mode, "verified trace IDs:", sorted(expected_kept), "spans:", len(actual))
print("Policy errors:", total(metrics, "sampling_policy_evaluation_error"),
      "score executions:", total(metrics, "sampling_policy_execution_count", policy="diagnose.score"),
      "score votes:", total(metrics, "count_traces_sampled", policy="diagnose.score"))
```

In a second terminal, in the same directory, run:

```bash
python3 probe.py propagate
```

After it passes, stop the Collector. Repeat in a **fresh directory with a fresh Collector process**, changing only `error_mode` to `ignore` and then `silent`; pass the corresponding mode to `probe.py`. Fresh processes reset the counters, and fresh directories prevent earlier output from contaminating the comparison.

## Compare the outcomes instead of counting missing traces

All three runs accepted the request with HTTP 200 and no reported rejected spans. Their later decisions differed:

| Trace | Scores in traversal order | Backup keep | `propagate` | `ignore` / `silent` |
|---|---|---|---|---|
| 1 | `"200"` | false | Keep | Keep |
| 2 | `"20"` | false | Do not keep | Do not keep |
| 3 | `"bad"` | false | Policy errors; no keep | Failed condition skipped; no keep |
| 4 | `"bad"` | true | Other policy keeps | Other policy keeps |
| 5 | `"bad"`, then `"200"` | false | Policy stops at error; no keep | Continue to matching child; keep both spans |

Trace 4 demonstrates why three evaluation errors do not mean three lost traces. Trace 5 demonstrates that switching error mode changes sampling behavior, not just log verbosity. Both retained spans of trace 5 remain unchanged.

The [condition sequence implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/parser.go#L578) defines how these modes handle runtime errors:

```mermaid
flowchart TD
    E["Condition conversion fails"] --> M{"error_mode"}
    M -->|propagate| P["Return error from this policy<br/>Tail sampler checks other policies"]
    M -->|ignore| I["Warn and continue condition evaluation"]
    M -->|silent| S["Continue without the error warning"]
    I --> L["A later matching span can retain the trace"]
    S --> L
    P --> C["Aggregate policy error counter increases"]
```

`silent` suppresses the error warning, but it does not suppress debug-level `condition evaluation result` messages. In this fixture, `ignore` produced three `failed to eval condition` warnings. `propagate` produced three debug-level `Sampling policy error` messages. Neither message appeared with `silent`.

## Read execution counts, votes, and final decisions separately

The Prometheus settings above intentionally disable type and unit suffixes. Each metric name below has the prefix `otelcol_processor_tail_sampling_`; different translation settings can produce different scrape names. The [metric definitions](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/metadata.yaml) specify their labels.

| Metric suffix and selection | `propagate` | `ignore` / `silent` | What it measures here |
|---|---:|---:|---|
| `sampling_policy_evaluation_error` | 3 | 0 | Errors returned from policy evaluation |
| `sampling_policy_execution_count`, `policy="diagnose.score"` | 5 | 5 | Score-policy executions, including errors |
| `count_traces_sampled`, `policy="diagnose.score"`, all decisions | 2 | 5 | Recorded score-policy votes |
| `global_count_traces_sampled`, all decisions | 5 | 5 | Final trace decisions |
| `global_count_traces_sampled`, `sampled="true"` | 2 | 3 | Final keep decisions |

The evaluation-error counter has **no policy label** in this release. Filtering it with `policy="diagnose.score"` does not isolate that policy. The execution and vote series do have policy labels; for this named processor their values are `diagnose.score` and `diagnose.backup`.

A propagated error increments execution time/count but skips the policy vote. Using vote count as the denominator for evaluation errors therefore omits the failing evaluations. Conversely, zero aggregate errors under `ignore` or `silent` does not prove every conversion succeeded: those modes consume the errors before the tail sampler sees them.

Use a fresh, isolated reproduction to identify the failing condition, then inspect the actual input type and value. `IsString(...)` alone would not make `"bad"` a valid number. Prefer a consistent numeric attribute contract, or validate accepted string formats before conversion. Do not replace malformed values with zero just to silence diagnostics; that changes the sampling decision.

This test covers buffered trace-complete policy evaluation on one local Collector. Its five final decisions are the fixture's decision population, not an end-to-end delivery percentage. It does not measure upstream sampling, cache hits, late spans, evictions, or backend delivery. Inspect those boundaries separately once the policy itself behaves as intended.
