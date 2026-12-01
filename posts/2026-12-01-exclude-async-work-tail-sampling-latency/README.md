# Exclude Async Work from Tail Sampling Latency Decisions

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, OTTL, Tail Sampling, Distributed Tracing

Description: Sample by an identified inbound request span while retaining asynchronous spans, with Collector tests for parented requests, service boundaries, and thresholds.

A request can finish in 50ms while an asynchronous publish continues for another second. If both spans share a trace ID, the tail sampler's ordinary `latency` policy sees the longer trace range. That can retain traces whose request handling was fast.

Use an `ottl_condition` policy to measure the intended request span. Asynchronous spans can remain in the trace and be exported when that request qualifies. This guide tests the approach on **Collector Contrib 0.166.0**.

```mermaid
flowchart LR
    R[Request span from 0 to 50ms] --> D[Selected request duration is 50ms]
    A[Async publish from 50 to 1050ms] --> T[Whole observed trace range is 1050ms]
    R --> T
    D --> N[Does not meet a 500ms request threshold]
    T --> Y[Can meet a whole-trace latency threshold]
```

The [latency evaluator](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/latency.go) examines the earliest start and latest end across received spans. It does not infer the request-response boundary. Historical [issue 24912](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/24912) describes this asynchronous-work case. Its closure in November 2023 was not a release of different latency semantics; the pinned implementation still measures the full range.

## Define Which Request You Mean

A distributed trace can contain several `SERVER` spans in different services, plus later callbacks in the same service. The [HTTP conventions](https://opentelemetry.io/docs/specs/semconv/http/http-spans/#http-server-span) identify an inbound HTTP request with a server span; they do not make every server span the one your sampling policy intends to measure.

This example uses a specific instrumentation contract:

- The selected span belongs to resource `service.name="checkout-api"` and has kind `SERVER`.
- Instrumentation sets the **custom boolean** span attribute `app.request.entry=true` on the intended request span. It is not an automatically populated OpenTelemetry field.
- There is at most one such marked span in this service per trace. Follow-up callbacks are not marked.
- The selected span ends at the server-request boundary you want to measure; work continuing afterward uses separate spans.

If instrumentation keeps that same span open through asynchronous cleanup, selecting it cannot separate the two durations. Correct the instrumentation boundary instead of rewriting exported timestamps. This measures a service's request duration, not necessarily the user's complete network round trip.

An inbound request can have a parent from an upstream service. Requiring an empty parent span ID would restrict selection to distributed trace roots and miss valid parented requests. The [tracing API](https://opentelemetry.io/docs/specs/otel/trace/api/#spankind) distinguishes span kind from parent-child relationships.

## Select the Request Without Removing Other Spans

Create a fresh scratch directory and save this as `collector.yaml`:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:26018

processors:
  tail_sampling/request:
    sampling_strategy: trace-complete
    decision_wait: 2s
    decision_wait_after_root_received: 0s
    num_traces: 100
    policies:
      - name: slow-checkout-request
        type: ottl_condition
        ottl_condition:
          error_mode: propagate
          span:
            - >-
              resource.attributes["service.name"] == "checkout-api" and
              span.kind == SPAN_KIND_SERVER and
              span.attributes["app.request.entry"] == true and
              span.start_time_unix_nano > 0 and
              span.end_time_unix_nano >= span.start_time_unix_nano and
              (span.end_time - span.start_time) >= Duration("500ms")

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
      processors: [tail_sampling/request]
      exporters: [file]
```

Every term is in one span condition, so the service, marker, kind, and duration refer to the same candidate. The [OTTL tail-sampling evaluator](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/ottl.go) samples when any received span satisfies it. It does not enforce marker uniqueness: if multiple spans violate the stated contract, any qualifying one can retain the trace.

The timestamp guards exclude missing starts and reversed intervals. OTTL's [time subtraction](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/LANGUAGE.md#math-expressions) produces a duration; `>= Duration("500ms")` means **at least 500ms**, including the exact boundary. These are limited input checks, not proof that instrumentation recorded the right boundary.

```mermaid
flowchart TD
    G[Optional upstream gateway span] --> R[Marked checkout SERVER span]
    R --> B[Database child]
    R --> A[Async publish after response]
    R -. Measure this span .-> P{Request meets threshold?}
    P -->|Yes| K[Retain all received spans for this trace]
    P -->|No| N[No keep decision from this policy]
```

The asynchronous span contributes context when the trace is retained. No filter removes it, and no transform shortens it.

## Verify Selection and Span Preservation

The fixture deliberately includes long asynchronous work in every trace. It checks these decisions with this policy alone:

| Case | Expected result |
|---|---|
| 50ms request followed by 1s asynchronous work | Do not keep |
| 700ms marked request | Keep, including asynchronous work |
| Exactly 500ms request | Keep |
| 500ms minus 1ns | Do not keep |
| 700ms request with a gateway parent | Keep parent, request, and descendants |
| Fast request with a slow server span in another service | Do not keep |
| Fast request with a slow unmarked server callback in the same service | Do not keep |
| Wrong kind, string/missing marker, invalid timestamps, or missing service | Do not keep |

Use Contrib 0.166.0 in your path. Validate and run the local Collector:

```bash
otelcol-contrib --version
otelcol-contrib validate --config=collector.yaml
otelcol-contrib --config=collector.yaml
```

Wait for its ready message. Save this as `send.py`:

```python
import json
from pathlib import Path
from urllib.request import Request, ProxyHandler, build_opener

MS = 1_000_000
BASE = 1_796_126_460_000_000_000
cases = [
    ("fast_request_long_async", 50 * MS), ("slow_request", 700 * MS),
    ("exact_threshold", 500 * MS), ("one_ns_below", 500 * MS - 1),
    ("parented_request", 700 * MS), ("slow_other_service", 50 * MS),
    ("slow_unmarked_server", 50 * MS), ("wrong_kind", 700 * MS),
    ("string_marker", 700 * MS), ("missing_marker", 700 * MS),
    ("missing_start", 700 * MS), ("reversed_time", 700 * MS),
    ("missing_service", 700 * MS),
]
def attr(key, value): return {"key": key, "value": {"stringValue": value}}
resources = []
for n, (case, duration) in enumerate(cases, 1):
    trace_id, request_id = f"{n:032x}", f"{n * 10 + 2:016x}"
    start = BASE + n * 10_000 * MS
    def span(offset, name, kind, begin, elapsed, attributes, parent=None):
        result = {"traceId": trace_id, "spanId": f"{n * 10 + offset:016x}",
                  "name": name, "kind": kind, "startTimeUnixNano": str(begin),
                  "endTimeUnixNano": str(begin + elapsed), "attributes": attributes,
                  "status": {"code": 1}}
        if parent: result["parentSpanId"] = parent
        return result
    def add(service, spans):
        attrs = [attr("fixture.service", "synthetic")]
        if service is not None: attrs.append(attr("service.name", service))
        resources.append({"resource": {"attributes": attrs},
            "scopeSpans": [{"scope": {"name": "demo.request"}, "spans": spans}]})
    request = span(2, "POST /checkout", 2, start, duration,
        [attr("case", case), {"key": "app.request.entry", "value": {"boolValue": True}}])
    async_span = span(3, "publish follow-up", 4, start + duration, 1000 * MS,
                      [attr("messaging.system", "kafka")], request_id)
    child = span(4, "database call", 3, start + 5 * MS, 10 * MS,
                 [attr("db.system.name", "postgresql")], request_id)
    if case == "parented_request":
        gateway = span(1, "gateway", 2, start - MS, duration + 2 * MS,
                       [attr("fixture.role", "upstream")])
        request["parentSpanId"] = gateway["spanId"]
        add("gateway", [gateway])
    if case == "wrong_kind": request["kind"] = 3
    if case == "string_marker": request["attributes"][1]["value"] = {"stringValue": "true"}
    if case == "missing_marker": request["attributes"].pop()
    if case == "missing_start": request.pop("startTimeUnixNano")
    if case == "reversed_time": request["endTimeUnixNano"] = str(start - 1)
    add(None if case == "missing_service" else "checkout-api", [request, async_span, child])
    if case in ("slow_other_service", "slow_unmarked_server"):
        attrs = [attr("fixture.role", "follow-up-server")]
        if case == "slow_other_service": attrs.append({"key": "app.request.entry", "value": {"boolValue": True}})
        followup = span(5, "callback", 2, start + duration, 900 * MS, attrs, async_span["spanId"])
        add("inventory" if case == "slow_other_service" else "checkout-api", [followup])
payload = {"resourceSpans": resources}
Path("inputs.json").write_text(json.dumps(payload))
request = Request("http://127.0.0.1:26018/v1/traces", json.dumps(payload).encode(),
                  {"Content-Type": "application/json"})
with build_opener(ProxyHandler({})).open(request, timeout=10) as response:
    assert response.status == 200
    response.read()
print("Sent 13 traces containing 42 spans")
```

Save this as `verify.py`. The comparison allows batch regrouping and attribute ordering, but checks every selected span, its resource and scope, and all typed fields:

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
    result = {}
    for document in documents:
        for resource in document.get("resourceSpans", []):
            for scope in resource.get("scopeSpans", []):
                for span in scope.get("spans", []):
                    key = (span["traceId"], span["spanId"])
                    assert key not in result, "Duplicate span"
                    result[key] = normalize([resource.get("resource", {}), scope.get("scope", {}), span])
    return result

source = index([json.loads(Path("inputs.json").read_text())])
keep = {f"{n:032x}" for n in (2, 3, 5)}
expected = {key: value for key, value in source.items() if key[0] in keep}
actual = index([json.loads(line) for line in Path("out.jsonl").read_text().splitlines()])
assert actual == expected, "Wrong trace selection, missing span, or altered telemetry"
assert len(actual) == 10
print("PASS: traces 2, 3, and 5 retained with async spans, parents, timestamps, and types unchanged")
```

From another terminal in the same directory, run the fixture and verify output while the Collector remains running:

```bash
python3 send.py
sleep 6
python3 verify.py
```

The tested run selected trace IDs ending in `02`, `03`, and `05`: ten spans, including all three asynchronous publish spans and the gateway parent. Stop this local Collector with Ctrl-C afterward and wait for shutdown. Use a fresh directory for another run.

Two controls exposed common mistakes. A normal `latency` policy with `threshold_ms: 500` retained all thirteen traces. Adding an empty-parent requirement to the request predicate retained only traces 2 and 3, incorrectly excluding the parented request. The latency policy also uses integer-millisecond truncation and an exclusive lower threshold; its numeric boundary is not identical to the inclusive duration comparison here.

The verifier rejected deliberately removed or retimed asynchronous spans, a changed marker type, and an unwanted fast trace. These checks establish more than a successful OTLP response or a trace count.

## Keep Decision Timing Separate from Measured Duration

`decision_wait_after_root_received` changes when timer handling can occur after a root arrives. It does not change which timestamps the `latency` policy measures. The processor recognizes a root by an empty parent span ID, as shown in the pinned [root-detection and scheduling code](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/processor.go). This lab disables that acceleration.

`trace-complete` is a strategy name, not a completeness guarantee. Choose production waiting windows and capacity from actual arrival delays; the two-second wait and 100-trace capacity here are lab settings. All spans of a trace must reach the same sampling instance, and upstream sampling must deliver the intended request span. If that span is absent, this policy lacks evidence to retain the trace; it has not proved the request was fast.

Late spans inherit decisions only while those decisions remain available in the trace state or configured caches. A late slow request cannot restore spans already discarded. The local test delivered completed synthetic spans together; it did not test a distributed deployment or delayed export. See the [processor's late-arrival behavior](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/README.md#late-arriving-spans) when choosing production settings.

Finally, remove or deliberately retain any existing whole-trace latency policy. Normal top-level keep policies combine with OR semantics, so leaving that policy alongside the new one can still retain fast requests with long follow-up work. Other keep policies may also retain them, while an explicit drop decision can override a keep vote. Review the documented [policy decision flow](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/README.md#policy-decision-flow) and validate the final combined policy set.
