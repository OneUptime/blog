# Choose any_span or same_span in Adaptive Tail Sampling

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, Tail Sampling, Adaptive Sampling, OTTL

Description: Test whether adaptive tail-sampling conditions may match different spans or must match one span, using a payment-error fixture with exact output checks.

Use `any_span` for “the trace touches payment and contains an error somewhere.” Use `same_span` for “a span belonging to payment has an error.” Both modes require **all conditions**. The word `any` does not turn the conditions list into OR.

This guide targets the alpha `adaptive_tail_sampling` processor in **Collector Contrib 0.166.0**. [Issue 49311](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49311) tracked its alpha graduation; the behavior below comes from the [pinned implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/rules.go) and local runtime checks. The examples use `always_sample` to isolate condition matching from adaptive rate changes.

## Decide which span must supply the evidence

Consider a trace with two received spans:

| Span | Resource `service.name` | Native span status |
|---|---|---|
| Request | `checkout` | `ERROR` |
| Child call | `payment` | `OK` |

With two separate conditions, `any_span` matches: one span supplies the error, and another supplies the payment-service value. That is the intended result for “payment was involved in a failing trace.” It is a false positive only if your intended question was “did payment itself fail?”

```mermaid
flowchart TD
    A["checkout span<br/>ERROR"] -->|Error condition| C["any_span matches<br/>Both conditions have evidence"]
    B["payment span<br/>OK"] -->|Service condition| C
    A --> D["same_span does not match<br/>Neither span satisfies both"]
    B --> D
```

The two evaluation models are:

- **`any_span`:** for each condition, find some received span that satisfies it. Different conditions may find different spans. This is the default when `match` is omitted.
- **`same_span`:** find one received span that satisfies every condition.

The project's [rule tests](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/rules_test.go) cover the split-span case, a single span satisfying both checks, and the default mode.

Be precise about paths. `resource.attributes["service.name"]` reads the resource attached to the span being evaluated. A same-named span attribute is a different field. Likewise, `span.status.code` is the native OpenTelemetry status; an HTTP response-code attribute does not make this expression match by itself.

## Compare both modes on the same input

Save this as `collector.yaml` in a fresh disposable directory. Both pipelines receive the same traces and differ only in `match` and output destination. There is no fallback rule, so a trace that matches no rule is dropped.

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:26029
processors:
  adaptive_tail_sampling/any:
    trace_timeout: 10s
    decision_delay: 1s
    num_traces: 100
    rules:
      - name: payment-error
        match: any_span
        conditions:
          - 'span.status.code == STATUS_CODE_ERROR'
          - 'resource.attributes["service.name"] == "payment"'
        sampler: {type: always_sample}
  adaptive_tail_sampling/same:
    trace_timeout: 10s
    decision_delay: 1s
    num_traces: 100
    rules:
      - name: payment-error
        match: same_span
        conditions:
          - 'span.status.code == STATUS_CODE_ERROR'
          - 'resource.attributes["service.name"] == "payment"'
        sampler: {type: always_sample}
exporters:
  file/any:
    path: any.jsonl
    flush_interval: 100ms
  file/same:
    path: same.jsonl
    flush_interval: 100ms
service:
  telemetry:
    metrics:
      level: none
  pipelines:
    traces/any:
      receivers: [otlp]
      processors: [adaptive_tail_sampling/any]
      exporters: [file/any]
    traces/same:
      receivers: [otlp]
      processors: [adaptive_tail_sampling/same]
      exporters: [file/same]
```

Validate and run Contrib 0.166.0 in one terminal:

```bash
export COLLECTOR=/absolute/path/to/otelcol-contrib
"$COLLECTOR" --version
"$COLLECTOR" validate --config=collector.yaml
"$COLLECTOR" --config=collector.yaml
```

Wait for `Everything is ready`. The fixture tests these cases:

| Trace ID suffix | Input | `any_span` | `same_span` |
|---|---|---|---|
| `01` | Checkout error; payment OK | Keep | Drop |
| `02` | Checkout OK; payment error | Keep | Keep |
| `03` | Payment present; no native error | Drop | Drop |
| `04` | Checkout error; no payment resource | Drop | Drop |
| `05` | Error span missing resource service name | Drop | Drop |
| `06` | Error span has numeric service name | Drop | Drop |
| `07` | Error span has payment only in span attributes | Drop | Drop |
| `08` | Payment has HTTP 500 attribute but native status OK | Drop | Drop |

Cases `03` and `04` are important: neither a service match alone nor an error match alone satisfies `any_span`.

Save this as `probe.py`, then run `python3 probe.py` in a second terminal in the same directory:

```python
import copy, json, time
from pathlib import Path
from urllib.request import Request, build_opener, ProxyHandler

# Child service, root status, child status. Native status: OK=1, ERROR=2.
cases = [
    (1, "payment", 2, 1),  # Error and service are on different spans.
    (2, "payment", 1, 2),  # Payment child itself failed.
    (3, "payment", 1, 1),  # Service only.
    (4, "inventory", 2, 1),  # Error only.
    (5, None, 1, 2),  # Missing resource service.name.
    (6, 42, 1, 2),  # Wrong resource attribute type.
    (7, "inventory", 1, 2),  # A span attribute will impersonate service.name.
    (8, "payment", 1, 1),  # HTTP 500 attribute, but native status stays OK.
]
resources = []
for number, child_service, root_status, child_status in cases:
    for child in (False, True):
        service = child_service if child else "checkout"
        resource_attrs = [{"key": "fixture.number", "value": {"intValue": str(number)}}]
        if service is not None:
            value = {"stringValue": service} if isinstance(service, str) else {"intValue": str(service)}
            resource_attrs.append({"key": "service.name", "value": value})
        attrs = [{"key": "fixture.child", "value": {"boolValue": child}}]
        if number == 7 and child:
            attrs.append({"key": "service.name", "value": {"stringValue": "payment"}})
        if number == 8 and child:
            attrs.append({"key": "http.response.status_code", "value": {"intValue": "500"}})
        span = {
            "traceId": f"{number:032x}", "spanId": f"{number * 10 + int(child):016x}",
            "name": "child" if child else "request", "kind": 3 if child else 2,
            "startTimeUnixNano": "1800000000000000000",
            "endTimeUnixNano": "1800000000010000000", "flags": 1,
            "traceState": "vendor=keep,ot=rv:ffffffffffffff;th:0",
            "attributes": attrs, "status": {"code": child_status if child else root_status},
        }
        if child:
            span["parentSpanId"] = f"{number * 10:016x}"
        resources.append({"resource": {"attributes": resource_attrs},
                          "scopeSpans": [{"scope": {"name": "fixture", "version": "1"}, "spans": [span]}]})
payload = {"resourceSpans": resources}
Path("input.json").write_text(json.dumps(payload))
request = Request("http://127.0.0.1:26029/v1/traces", json.dumps(payload).encode(),
                  {"Content-Type": "application/json"})
with build_opener(ProxyHandler({})).open(request, timeout=10) as response:
    assert response.status == 200
    result = json.loads(response.read())
    assert int(result.get("partialSuccess", {}).get("rejectedSpans", 0)) == 0, result
time.sleep(4)  # Verify timer-driven output before stopping the Collector.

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
for mode, kept in [("any", {1, 2}), ("same", {2})]:
    expected = {key: copy.deepcopy(value) for key, value in source.items() if int(key[0], 16) in kept}
    for _, _, span in expected.values():
        prefix = "otelcol.processor.adaptive_tail_sampling."
        span["attributes"][prefix + "rule"] = {"stringValue": "payment-error"}
        span["attributes"][prefix + "trigger"] = {"stringValue": "root_span"}
    actual = index([json.loads(line) for line in Path(mode + ".jsonl").read_text().splitlines()])
    assert actual == expected, (mode, actual, expected)
    print(mode, "verified trace IDs:", sorted(kept), "spans:", len(actual))
```

Expected output is four spans from trace IDs `01` and `02` in `any.jsonl`, and two spans from `02` in `same.jsonl`. The comparison preserves resource/scope metadata, typed attributes, IDs, parents, timestamps, status, flags, and TraceState. It permits only the expected rule and trigger annotations; `th:0` remains unchanged for these inputs.

The check runs before shutdown. Stop the foreground Collector with Ctrl-C after it passes. Use a fresh directory when rerunning so older file-exporter output cannot contaminate the assertions.

Matching one span selects the trace's received spans, not just that span:

```mermaid
sequenceDiagram
    participant Input as Received trace
    participant Sampler as same_span rule
    participant Output as Export destination
    Input->>Sampler: checkout span with OK status
    Input->>Sampler: payment span with ERROR status
    Note over Sampler: Evaluate buffered spans after the decision delay
    Sampler->>Sampler: payment span satisfies both conditions
    Sampler->>Output: Both received spans with decision annotations
```

## Put a conjunction inside one condition when appropriate

For these two comparisons, this alternative rule also binds both tests to one span, even though its mode is `any_span`:

```yaml
name: payment-error
match: any_span
conditions:
  - >-
    span.status.code == STATUS_CODE_ERROR and
    resource.attributes["service.name"] == "payment"
sampler:
  type: always_sample
```

There is now one condition, and that complete expression must succeed on a single span. In a separate run replacing the first pipeline's rule with this version, both outputs retained only trace `02`. Another control omitted `match` while keeping the original two conditions; it reproduced the original `any_span` result.

This agrees with the same-span binding used in the [slow database-span guide](https://oneuptime.com/blog/post/2026-12-01-tail-sample-traces-one-slow-database-span/view), but the surrounding rule APIs differ. Do not assume every list of OTTL conditions has the same combining behavior across processors.

For expressions that can fail, rearranging conditions can change short-circuiting and error counts. The [adaptive evaluator](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/rules.go) treats a runtime evaluation error as a failed condition evaluation for that span, records a rule-labelled error, and continues where applicable. It does not establish that every missing or wrong-typed value raises an error; the simple comparisons in the fixture did not match those inputs. Invalid syntax is a separate configuration-time problem.

## Check the surrounding rules and arrival window

`match` controls the conditions **inside one rule**. Rules themselves are evaluated in order: the first matching rule chooses a sampler, and that sampler's decision is final. A later rule does not rescue a trace rejected by the selected sampler. This distinction is covered in [fixed versus adaptive sampling](https://oneuptime.com/blog/post/2026-12-01-choose-fixed-or-adaptive-tail-sampling/view).

A rule without conditions is a catch-all. Omit `match` on it: 0.166.0 rejects an explicit match mode on a catch-all, and rejects modes other than `any_span` or `same_span`. Local validation confirmed those failures and accepted a catch-all with `match` omitted. See [configuration validation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/config.go#L389). A catch-all placed early can make later rules unreachable.

Finally, both modes evaluate the spans available at the decision. They cannot combine facts that never reached the same sampling instance or arrived after its decision. The one-second delay and capacity here are lab settings. Keep trace-ID affinity, allow for observed arrival delays, and test the complete rule set with your instrumentation. This fixture verifies local matching semantics and preservation of received data; it does not prove that a distributed trace was complete or test late-span cache behavior.
