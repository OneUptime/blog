# Preserve Sampling Thresholds Through Tail-Sampling Rate Limiters

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, Tail Sampling, Distributed Tracing, Probability Sampling

Description: Enable and verify probability-aware tail rate limiting, preserve stricter upstream thresholds, and distinguish valid tracestate from misleading sampling attributes.

A rate limiter can keep fewer traces while leaving their incoming sampling metadata unchanged. A downstream consumer then sees a threshold describing an earlier sampling stage, not the additional selection that just happened.

In **Collector Contrib 0.166.0**, enable `processor.tailsamplingprocessor.usetracestate` to make supported tail-sampling rate limiters report their effective threshold. This is an **alpha feature, disabled by default**. It changes which traces win a constrained budget; it is more than a metadata annotation. The [feature registration](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/metadata/generated_feature_gates.go) and [TraceState documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/README.md#tracestate-handling) define the opt-in behavior.

[Issue 49710](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49710) was resolved through [PR 49979](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/49979). The limiter support appears in the [0.160.0 release history](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/CHANGELOG.md#v01600). The shipped approach ranks a group of decision-ready traces; it does not implement the issue's initial moving-average proposal.

## Start with one supported limiter

Use a fresh directory and Contrib 0.166.0. This small loopback fixture has a five-span burst and a four-span-per-second refill. Save `collector.yaml`:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:26025
processors:
  tail_sampling:
    sampling_strategy: trace-complete
    decision_wait: 3s
    decision_wait_after_root_received: 0s
    drop_pending_traces_on_shutdown: true
    num_traces: 100
    num_shards: 1
    sample_on_first_match: false
    decision_cache:
      sampled_cache_size: 100
    policies:
      - name: span-budget
        type: rate_limiting
        rate_limiting:
          spans_per_second: 4
          burst_capacity: 5
exporters:
  file:
    path: ./traces.jsonl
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

With `otelcol-contrib` on your path, validate and run the same gated configuration:

```bash
otelcol-contrib --version
otelcol-contrib validate \
  --feature-gates=+processor.tailsamplingprocessor.usetracestate \
  --config=collector.yaml
otelcol-contrib \
  --feature-gates=+processor.tailsamplingprocessor.usetracestate \
  --config=collector.yaml
```

The feature gate is a command-line option, not a processor YAML field. `trace-complete` allows the stateful limiter, root acceleration is disabled, and `sample_on_first_match` is explicitly false so another matching policy cannot be skipped when computing the effective threshold.

## Understand the threshold being preserved

OpenTelemetry represents sampling randomness as a 56-bit value `R`, and a rejection threshold as `T`. A consistent decision keeps a span when `R >= T`. The `ot` member of `tracestate` carries these as `rv` and `th`. A larger threshold means a smaller sampling probability. `th` omits trailing hexadecimal zeros, so `th:c` means `0xc0000000000000`, not the integer twelve. See the [probability-sampling specification](https://opentelemetry.io/docs/specs/otel/trace/tracestate-probability-sampling/) and [encoding rules](https://opentelemetry.io/docs/specs/otel/trace/tracestate-handling/#sampling-threshold-value-th).

For a decision group, the gated limiter sorts traces by descending randomness and spends the available tokens on a prefix of that ordering. For distinct randomness values in a partially retained group, the threshold is one greater than the first excluded value. When all eligible traces fit, its local threshold is zero; when none fit, it keeps none. Ties at the cutoff are discarded together. A trace costs its span count for `rate_limiting`, or its protobuf-marshaled size for `bytes_limiting`; neither unit means “number of requests.” This behavior is implemented by the [budget limiter](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/budget_limiting.go).

```mermaid
flowchart LR
    G["Decision-ready traces<br/>two spans each"] --> S["Sort by randomness<br/>e..., a..., 2..."]
    S --> B["Available budget: five spans"]
    B --> K["Keep e... and a...<br/>four spans charged"]
    B --> D["Exclude 2...<br/>six spans would exceed budget"]
    D --> T["Local threshold<br/>20000000000001"]
    K --> W["Write effective threshold"]
    T --> W
```

The group consists of traces due for a sampling decision, not necessarily one incoming OTLP request. Arrival timing and shard ownership can change groups and therefore thresholds. With the feature disabled, the legacy limiter performs per-trace token-bucket admission instead of this ranked batch selection.

The limiter uses the first usable explicit `rv` found in a trace, otherwise the trailing 56 bits of its trace ID. Require consistent randomness across that trace and properly randomized trace IDs when relying on the fallback. This implementation does not make sequential application IDs random or validate that every span agrees. See [randomness resolution](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/probabilistic.go#L134-L139).

For each retained span, an already stricter incoming threshold survives. Among ordinary policies that vote to keep a trace, the processor uses the smallest reported local threshold. A matching deterministic keep policy can contribute zero; a hard drop still takes precedence. The [decision code](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/processor.go#L901) and [threshold writer](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/util.go#L118-L142) implement these separate steps.

```mermaid
flowchart TD
    P["Policies that voted keep"] --> L["Smallest local threshold"]
    L --> C{"Incoming span threshold<br/>is stricter?"}
    C -->|Yes| I["Preserve incoming threshold"]
    C -->|No| U["Write local threshold"]
    I --> O["Keep randomness and other<br/>valid tracestate members"]
    U --> O
```

## Test selection and the actual exported fields

After the Collector reports readiness, save `send.py`. The explicit randomness values are synthetic test inputs, not application instrumentation advice. Production samplers should generate and propagate valid sampling state.

```python
import json
from pathlib import Path
from urllib.request import Request, build_opener, ProxyHandler

# Deliberate values make this a behavior test, not a random workload.
cases = [(1, "e0000000000000", "c"),
         (2, "a0000000000000", "0"),
         (3, "20000000000000", "0")]
doc = {"resourceSpans": []}
for identity, rv, th in cases:
    spans = []
    for child in (False, True):
        span = {
            "traceId": f"{identity:032x}", "spanId": f"{2 * identity + child:016x}",
            "traceState": f"vendor=keep,ot=rv:{rv};th:{th}",
            "name": "child" if child else "request", "kind": 1, "flags": 1,
            "startTimeUnixNano": "1806580800000000000",
            "endTimeUnixNano": "1806580800010000000",
            "attributes": [{"key": "fixture.child", "value": {"boolValue": child}}],
            "status": {}
        }
        if child: span["parentSpanId"] = f"{2 * identity:016x}"
        spans.append(span)
    doc["resourceSpans"].append({
        "resource": {"attributes": [{"key": "service.name", "value": {"stringValue": "threshold-lab"}}]},
        "scopeSpans": [{"scope": {"name": "threshold-fixture", "version": "1"}, "spans": spans}]
    })
Path("input.json").write_text(json.dumps(doc))
request = Request("http://127.0.0.1:26025/v1/traces", data=json.dumps(doc).encode(),
                  headers={"Content-Type": "application/json"})
with build_opener(ProxyHandler({})).open(request, timeout=10) as response:
    assert response.status == 200
    assert int(json.load(response).get("partialSuccess", {}).get("rejectedSpans", 0)) == 0
print("Sent three traces, two spans each")
```

The intended results are:

| Trace ID suffix | Explicit `rv` | Incoming `th` | Expected result |
|---|---|---|---|
| `01` | `e0000000000000` | `c` | Keep both spans; preserve `c` |
| `02` | `a0000000000000` | `0` | Keep both spans; write `20000000000001` |
| `03` | `20000000000000` | `0` | Drop both spans |

Save `verify.py`. It checks the precise retained IDs, the threshold on every span, and all other fields, including native parent IDs and typed attributes. It normalizes member ordering rather than requiring one serialization order for `tracestate`.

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
expected = {k: v for k, v in source.items() if int(k[0], 16) in (1, 2)}
for (trace_id, _), (_, _, span) in expected.items():
    if int(trace_id, 16) == 2:
        span["traceState"]["ot"]["th"] = "20000000000001"
actual = index([json.loads(line) for line in Path("traces.jsonl").read_text().splitlines()])
assert actual == expected and len(actual) == 4
for _, _, span in actual.values():
    ot = span["traceState"]["ot"]
    assert int(ot["rv"], 16) >= int(ot["th"].ljust(14, "0"), 16)
print("PASS: traces 1 and 2 kept, trace 3 dropped; thresholds and all other fields verified")
```

From a second terminal in the same directory, send once and verify **before stopping the Collector**:

```bash
python3 send.py
sleep 7
python3 verify.py
```

The pinned test exported exactly four spans from traces 1 and 2 while the Collector was running. Only the intended threshold fields changed. A separate run without the feature gate retained four spans but left incoming thresholds unchanged, so this verifier rejected it. Stop the Collector with Ctrl-C after verification and use a fresh directory for each rerun.

## Keep the contract narrower than “unbiased metrics”

The supported shape matters:

| Configuration or input | What to account for in 0.166.0 |
|---|---|
| Top-level `rate_limiting` / `bytes_limiting` | Supports the gated batch threshold calculation |
| Limiter inside `and` | Batch-aware wrapper restricts candidates using its other conditions |
| Limiter inside `composite` | Does not receive this batch calculation; falls back to always-sample threshold reporting |
| `sampling_strategy: span-ingest` | Rejects stateful rate limiters |
| `sample_on_first_match: true` | Can miss a later, less restrictive matching policy; do not combine with this gate |

These restrictions follow the [AND implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/and.go), [processor documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/README.md#tracestate-handling), and [stateful-policy check](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/processor.go#L257-L259).

A trace larger than the entire burst is excluded independently of randomness. Its absence is not explained by the threshold written on smaller traces. A malformed `tracestate` is another limitation: rewriting can skip that span and leave its invalid state unchanged. Local controls confirmed both behaviors; enabling the gate is not an input repair mechanism.

For late spans, 0.166.0 reuses a stored keep threshold through both the live decision and sampled decision-cache paths. A local late-child control confirmed the rewrite. That does not recover an evicted decision or an upstream-dropped span. The change is recorded in [0.162.0](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/CHANGELOG.md#v110v01620), and trace-ID affinity remains necessary.

Finally, `sampling.rate`, `sampling.probability`, or `tailsampling.policy` attributes do not establish a valid inclusion probability. Nor does dividing retained traces by received traces produce the correct threshold for each trace. This fixture uses deliberately chosen randomness and verifies behavior, not statistical unbiasedness. The [limiter source](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/budget_limiting.go#L136-L143) also cautions that extrapolation can break down when the per-second budget is not double the maximum trace cost.

Validate the complete sampling chain and downstream consumer before relying on adjusted counts. For operational request metrics that should not depend on this alpha path, use application metrics or an appropriate pre-tail metric branch, as described in [preserving unbiased request metrics](https://oneuptime.com/blog/post/2026-08-25-unbiased-metrics-tail-sampling/view).
