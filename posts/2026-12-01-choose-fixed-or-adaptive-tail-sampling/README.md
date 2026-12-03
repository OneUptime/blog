# Choose Fixed Policies or Alpha Adaptive Tail Sampling

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, Tail Sampling, Adaptive Sampling, Distributed Tracing

Description: Choose between explicit tail-sampling policies and adaptive targets, then test the different rule semantics before migrating a Collector pipeline.

Use `tail_sampling` when you want explicit retention rules such as “keep errors, slow requests, or a baseline sample.” Consider `adaptive_tail_sampling` when you want rates to adjust across categories of traffic and can accept an alpha component. The migration changes how rules compose, so copying a policy list into `rules` can change which traces survive.

This guide targets **Collector Contrib 0.166.0**. Its metadata marks [`tail_sampling` as beta](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/metadata.yaml) and [`adaptive_tail_sampling` as alpha](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/metadata.yaml). The adaptive processor joined the Contrib distribution in [0.163.0](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/CHANGELOG.md#v120v01630); the [alpha tracking issue](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49311) is closed. Old `dynamic_sampling` proposal examples are not the configuration used here.

## Choose the decision model first

“Fixed” describes configured policies, not a promise of stateless processing: a rate limiter has changing token state. Conversely, the adaptive processor also supports fixed `probabilistic` and `always_sample` samplers. Automatic adjustment happens with its `adaptive_percentage` and `adaptive_throughput` types.

| Requirement | `tail_sampling` | `adaptive_tail_sampling` |
|---|---|---|
| Independent reasons to keep a trace | Ordinary keep policies combine as OR; an explicit hard drop takes precedence | First matching condition selects one sampler; that sampler's keep or drop is final |
| Fixed percentage or explicit error/latency rules | Direct policy configuration | Fixed samplers and OTTL conditions are available |
| Adjust rates across traffic categories | No equivalent learned fingerprint target in the ordinary policy list | Adaptive samplers learn rates for fingerprints |
| Target units | Depend on policy: percentages, spans/s, bytes/s, and others | Percentage goal measures span volume; throughput goal is spans/s |
| Decision metadata | Threshold reporting is available behind the alpha `usetracestate` gate | Writes rule/trigger annotations and effective `ot=th` |

The ordinary-policy comparison here uses **`sampling_strategy: trace-complete`**. Its [`sample_on_first_match`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/processor.go) setting stops after the first successful keep. A normal rejection still lets another policy keep the trace. Adaptive routing instead returns the [first condition-matching rule](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/processor.go#L1032) before making the probability decision.

```mermaid
flowchart TD
    Q["What should happen when a matching sampler rejects?"] --> F["Another independent keep rule may retain the trace"]
    Q --> A["That traffic category's decision must be final"]
    F --> T["Use ordinary tail_sampling policies"]
    A --> R["Consider adaptive rule routing"]
    R --> G["Need learned rates by traffic category?"]
    G --> Y["Use an adaptive sampler and pilot its targets"]
    G --> N["A fixed sampler can test routing semantics first"]
```

Threshold reporting alone is not a reason to migrate. Although the adaptive README's relationship section still says the ordinary processor cannot emit thresholds, the current [`ThresholdEvaluator` contract](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/pkg/samplingpolicy/samplingpolicy.go) and [TraceState documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/README.md#tracestate-handling) show that it can. Neither a rule annotation nor a tiny smoke test proves unbiased estimates for your workload.

## Reproduce the routing difference locally

Check the actual binary, since [distributions contain different components](https://opentelemetry.io/docs/collector/distributions/):

```bash
export COLLECTOR=/absolute/path/to/otelcol-contrib
"$COLLECTOR" --version
"$COLLECTOR" components
```

The tested 0.166.0 binary lists `adaptive_tail_sampling`. Use a fresh disposable directory and a restarted Collector for each run; the file exporter truncates on startup by default (`append: false` without `rotation`), but sending another probe to the same running Collector appends to the open output files.

Save this as `collector.yaml`. The two pipelines receive the same input. The later keep-all fallback is deliberately generous so you can see whether it rescues a rejected trace; this is a semantics test, not a production sampling recommendation.

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:26027
processors:
  tail_sampling/fixed:
    sampling_strategy: trace-complete
    decision_wait: 3s
    decision_wait_after_root_received: 0s
    drop_pending_traces_on_shutdown: true
    num_traces: 100
    sample_on_first_match: false
    policies:
      - name: budgeted-quarter
        type: and
        and:
          and_sub_policy:
            - name: marked
              type: boolean_attribute
              boolean_attribute: {key: fixture.budgeted, value: true}
            - name: quarter
              type: probabilistic
              probabilistic: {sampling_percentage: 25}
      - name: fallback
        type: always_sample
  adaptive_tail_sampling/routed:
    trace_timeout: 10s
    decision_delay: 1s
    num_traces: 100
    rules:
      - name: budgeted-quarter
        conditions:
          - 'span.attributes["fixture.budgeted"] == true'
        sampler:
          type: probabilistic
          sampling_percentage: 25
      - name: fallback
        sampler:
          type: always_sample
exporters:
  file/fixed:
    path: fixed.jsonl
    flush_interval: 100ms
  file/routed:
    path: routed.jsonl
    flush_interval: 100ms
service:
  telemetry:
    metrics:
      level: none
  pipelines:
    traces/fixed:
      receivers: [otlp]
      processors: [tail_sampling/fixed]
      exporters: [file/fixed]
    traces/routed:
      receivers: [otlp]
      processors: [adaptive_tail_sampling/routed]
      exporters: [file/routed]
```

In one terminal, validate and start it. Wait for `Everything is ready`:

```bash
"$COLLECTOR" validate --config=collector.yaml
"$COLLECTOR" --config=collector.yaml
```

The ordinary pipeline keeps all four test traces through its fallback. The adaptive pipeline routes only boolean-marked traces into its 25% sampler. We supply explicit randomness so the adaptive outcomes are deterministic:

| Trace | Marker on child span | Randomness prefix | Ordinary pipeline | Adaptive pipeline |
|---|---|---|---|---|
| 1 | Boolean `true` | `e` | Keep | Keep with `th:c` |
| 2 | Boolean `true` | `2` | Keep | Drop; fallback is not consulted |
| 3 | Missing | `2` | Keep | Fallback keep with `th:0` |
| 4 | String `"true"` | `2` | Keep | Fallback keep with `th:0` |

Here `th:c` represents 25% retention; `th:0` represents no additional probability reduction. These are synthetic received traces, not a demonstration of SDK head-sampling behavior. The ordinary pipeline leaves the TraceState feature gate disabled and uses its [legacy trace-ID hash](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/probabilistic.go); the explicit `rv` values control the adaptive outcomes.

```mermaid
flowchart LR
    T["Trace 2<br/>marked child and low randomness"] --> F["Ordinary conditional keep rejects"]
    F --> K["Later always_sample keeps both spans"]
    T --> M["Adaptive condition matches"]
    M --> S["Selected 25% sampler rejects"]
    S --> D["Final drop of both spans"]
```

Save the following as `probe.py` and run it from a second terminal in the same directory with `python3 probe.py`. It waits for decisions while the Collector is running, then checks native IDs, parents, timestamps, typed attributes, scope/resource metadata, and the intended adaptive annotations.

```python
import copy, json, time
from pathlib import Path
from urllib.request import Request, build_opener, ProxyHandler

resources = []
for number, rv, marker in [(1, "e", True), (2, "2", True),
                            (3, "2", None), (4, "2", "true")]:
    spans = []
    for child in (False, True):
        span = {
            "traceId": f"{number:032x}",
            "spanId": f"{number * 10 + int(child):016x}",
            "name": "child" if child else "request", "kind": 1,
            "startTimeUnixNano": "1800000000000000000",
            "endTimeUnixNano": "1800000000010000000",
            "traceState": f"vendor=keep,ot=rv:{rv + '0' * 13};th:0",
            "flags": 1, "status": {"code": 1},
            "attributes": [{"key": "fixture.value", "value": {"intValue": "42"}}],
        }
        if child:
            span["parentSpanId"] = f"{number * 10:016x}"
            if marker is not None:
                value = {"boolValue": marker} if isinstance(marker, bool) else {"stringValue": marker}
                span["attributes"].append({"key": "fixture.budgeted", "value": value})
        spans.append(span)
    resources.append({
        "resource": {"attributes": [{"key": "service.name", "value": {"stringValue": "checkout"}}]},
        "scopeSpans": [{"scope": {"name": "fixture", "version": "1"}, "spans": spans}],
    })
payload = {"resourceSpans": resources}
Path("input.json").write_text(json.dumps(payload))
request = Request("http://127.0.0.1:26027/v1/traces", json.dumps(payload).encode(),
                  {"Content-Type": "application/json"})
with build_opener(ProxyHandler({})).open(request, timeout=10) as response:
    assert response.status == 200
    result = json.loads(response.read())
    assert int(result.get("partialSuccess", {}).get("rejectedSpans", 0)) == 0, result
time.sleep(7)  # Check timer decisions while the Collector is still running.

def attributes(items):
    result = {item["key"]: item["value"] for item in items}
    assert len(result) == len(items), "duplicate attribute key"
    return result

def state(raw):
    result = dict(part.split("=", 1) for part in raw.split(","))
    assert len(result) == len(raw.split(","))
    fields = result["ot"].split(";")
    result["ot"] = dict(field.split(":", 1) for field in fields)
    assert len(result["ot"]) == len(fields)
    return result

def index(documents):
    result = {}
    for doc in documents:
        for rs in doc["resourceSpans"]:
            resource = copy.deepcopy(rs["resource"])
            resource["attributes"] = attributes(resource.get("attributes", []))
            for ss in rs["scopeSpans"]:
                for original in ss["spans"]:
                    span = copy.deepcopy(original)
                    span["attributes"] = attributes(span.get("attributes", []))
                    span["traceState"] = state(span["traceState"])
                    key = (span["traceId"], span["spanId"])
                    assert key not in result
                    result[key] = (resource, ss["scope"], span)
    return result

source = index([payload])
for output, retained in [("fixed", {1, 2, 3, 4}), ("routed", {1, 3, 4})]:
    documents = [json.loads(line) for line in Path(output + ".jsonl").read_text().splitlines()]
    actual = index(documents)
    expected = {key: copy.deepcopy(value) for key, value in source.items() if int(key[0], 16) in retained}
    if output == "routed":
        for key, (_, _, span) in expected.items():
            marked = int(key[0], 16) == 1
            span["traceState"]["ot"]["th"] = "c" if marked else "0"
            prefix = "otelcol.processor.adaptive_tail_sampling."
            span["attributes"][prefix + "rule"] = {"stringValue": "budgeted-quarter" if marked else "fallback"}
            span["attributes"][prefix + "trigger"] = {"stringValue": "root_span"}
    assert actual == expected, (output, actual, expected)
    print(output, "verified spans:", len(actual))
```

The expected output is `fixed verified spans: 8` and `routed verified spans: 6`. Stop the foreground Collector with Ctrl-C after the checks pass. Changing only `sample_on_first_match` to `true` in a separate fresh run still produced eight ordinary-pipeline spans: stopping after a keep does not make an earlier ordinary rejection final.

## Decide whether you need adaptation

After checking routing, an adaptive throughput experiment can replace the first rule's `sampler` block with:

```yaml
        sampler:
          type: adaptive_throughput
          goal_throughput: 200
          initial_sampling_percentage: 10
          fingerprint_attributes:
            - resource.attributes["service.name"]
            - span.attributes["http.route"]
          max_keys: 500
          adjustment_interval: 15s
```

This block was validated inside the complete 0.166.0 configuration. It targets sustained span volume **for that matched rule**, not an exact per-second ceiling or the combined output of every rule. The fallback remains outside that target. The [configuration definitions](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/config.go) distinguish `goal_throughput` from `goal_percentage`; the latter also measures spans, so unequal trace sizes matter.

The [sampler implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/internal/sampler/sampler.go) learns from observations over time. Bootstrap sampling, adjustment intervals, traffic shifts, and fingerprint overflow affect results. The local routing test uses fixed samplers intentionally; it does not establish convergence to 200 spans/s.

Choose bounded classifications such as service and route template for fingerprints. Avoid request IDs, user IDs, or raw URLs: they can create a new key for almost every request. `max_keys` defaults to 500; explicitly setting zero removes that limit. Overflow behavior differs between EMA and windowed algorithms, so reaching the key limit is not proof of a bounded output rate. Monitor learned key counts and sampled volume before expanding a pilot. See the [fingerprint and sampler guidance](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/README.md#samplers).

## Keep the deployment constraints in the decision

Both processors need trace-ID affinity so one instance sees the spans used for a decision. Upstream instrumentation must record and export them first. Adaptive triggers include root arrival, `trace_timeout`, and `span_limit`; a decision delay gives more spans time to arrive but cannot prove the distributed trace is complete. Later spans depend on decision-cache behavior. These are reasons to test your arrival pattern, not just the policy expression. See the [adaptive lifecycle](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/README.md#how-it-works).

Throughput goals are per processor instance by default. Optional `fleet_tracker` divides a rule's target by reported member count, with integer division and a minimum of one span/s per instance. It shares a count, not trace buffers, learned fingerprint rates, or decisions. Separate processor pipelines still multiply the target. The [fleet implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/fleettracker.go) therefore does not remove trace-affinity requirements.

Keep the ordinary processor when its explicit retention rules meet your needs. Pilot the alpha adaptive processor when learned per-category rates solve a concrete traffic problem, and check rule routing, output thresholds, key cardinality, memory, and actual retained examples before expanding it. This test exercised one local Contrib binary; it did not test fleet coordination, backend weighting, sustained load, or adaptive convergence.
