# Keep Rare Trace Patterns with Adaptive Sampling Fingerprints

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, Tail Sampling, Adaptive Sampling, Distributed Tracing

Description: Design stable adaptive-sampling fingerprints, verify their grouping and hashes, and understand why warmup and key limits can change rare-trace retention.

A busy checkout route can dominate your trace traffic while an unusual refund path appears only occasionally. Adaptive sampling can give those categories different learned rates, allowing more of the unusual traffic to survive. The categories come from **fingerprints** you configure; the processor does not automatically recognize an interesting call graph.

This guide uses the alpha `adaptive_tail_sampling` processor in **Contrib 0.166.0**, which pins [`dynsampler-go` 0.6.4](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/go.mod). For choosing the processor and understanding rule order, start with [fixed versus adaptive tail sampling](https://oneuptime.com/blog/post/2026-12-01-choose-fixed-or-adaptive-tail-sampling/view). The older [proposal](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/48898) used `dynamic_sampling`; the examples below use the released configuration.

## Decide what should count as the same pattern

A useful category might combine the entry service, entry route template, and the set of dependency classes touched by the trace. Prefer controlled strings such as `checkout`, `/orders/{id}`, and `inventory`. Request IDs, user IDs, and raw URLs usually split similar work into unrelated keys.

Fingerprint entries are scoped selectors, not arbitrary OTTL expressions:

| Selector | What it reads |
|---|---|
| `resource.attributes["service.name"]` | Values across the trace's resources |
| `scope.attributes["app.library.class"]` | Instrumentation scope attributes |
| `span.attributes["app.dependency"]` | Values across the received spans |
| `any.attributes["app.category"]` | Union of resource, scope, and span attributes |
| `root.span.attributes["http.route"]` | Values on spans matching `root_span_condition` |

The `root.` prefix must include an origin: `root.resource.`, `root.scope.`, `root.span.`, or `root.any.`. `root.attributes[...]` is invalid. By default, the root matcher checks for an empty parent span ID; customize it deliberately if your observed inbound span has an external parent. See the [selector parser](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/internal/sampler/selector.go).

Within each selector, the processor converts values to strings, removes duplicates, sorts them, and joins them with commas. It joins selector results in configuration order with `•`. A selector finding nothing contributes `<missing>`. This is implemented in [key.go](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/internal/sampler/key.go).

```mermaid
flowchart LR
    A["Dependencies<br/>inventory, payments, inventory"] --> S["Distinct sorted values<br/>inventory,payments"]
    B["Dependencies in another order<br/>payments, inventory, inventory"] --> S
    R["Root service: checkout<br/>Root route: /checkout"] --> K["checkout•/checkout•inventory,payments"]
    S --> K
    K --> L["One learned sampling category"]
```

This intentionally loses repetition, ordering, and topology. It also has no escaping or type tags: one value `a,b` can collide with the two values `a` and `b`; numeric `42` can collide with string `"42"`; a literal `<missing>` can collide with absence. Use a controlled value vocabulary excluding the separators and placeholder when those distinctions matter. Hashing the resulting key cannot undo an earlier collision.

## Verify the fingerprint before tuning rates

The following disposable test uses `record_fingerprint: hash`. Every retained span receives the first eight bytes of the raw key's SHA-256, encoded as 16 hexadecimal characters. This makes comparison convenient, but guessable values remain guessable. It is not a credential-redaction mechanism. See the [recording options](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/README.md#recording-the-fingerprint).

Use a fresh directory for each run because the file exporter can append previous results. Save this as `collector.yaml`:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:26028
processors:
  adaptive_tail_sampling/patterns:
    trace_timeout: 10s
    decision_delay: 1s
    num_traces: 100
    record_fingerprint: hash
    rules:
      - name: by-pattern
        sampler:
          type: adaptive_percentage
          goal_percentage: 25
          adjustment_interval: 1h  # Freeze learning during this grouping test.
          max_keys: 100
          fingerprint_attributes:
            - root.resource.attributes["service.name"]
            - root.span.attributes["http.route"]
            - span.attributes["app.dependency"]
exporters:
  file:
    path: traces.jsonl
    flush_interval: 100ms
service:
  telemetry:
    metrics:
      level: none
  pipelines:
    traces:
      receivers: [otlp]
      processors: [adaptive_tail_sampling/patterns]
      exporters: [file]
```

The one-hour adjustment interval keeps this short test in its bootstrap phase. It is a test setting, not a production tuning recommendation. In one terminal, point `COLLECTOR` at Contrib 0.166.0, validate, and start it:

```bash
export COLLECTOR=/absolute/path/to/otelcol-contrib
"$COLLECTOR" --version
"$COLLECTOR" validate --config=collector.yaml
"$COLLECTOR" --config=collector.yaml
```

Wait for `Everything is ready`. Save the following as `probe.py`, then run `python3 probe.py` in a second terminal in the same directory. The first two traces should share a fingerprint despite different child ordering. Another route produces a different key; a missing root route produces the missing-value category. Child resource names and child routes must not replace the selected root values.

The high `rv` values keep those examples inspectable. The fifth trace has a new, one-off pattern and low randomness: it must drop at the bootstrap rate. These deliberately chosen randomness values test behavior; they are not a representative traffic sample.

```python
import copy, hashlib, json, time
from pathlib import Path
from urllib.request import Request, build_opener, ProxyHandler

# Explicit expected keys; child resource/span values must not replace the root's.
cases = [
    (1, "/checkout", ["inventory", "payments", "inventory"], "f",
     "checkout•/checkout•inventory,payments"),
    (2, "/checkout", ["payments", "inventory", "inventory"], "f",
     "checkout•/checkout•inventory,payments"),
    (3, "/refund", ["ledger"], "f", "checkout•/refund•ledger"),
    (4, None, ["inventory"], "f", "checkout•<missing>•inventory"),
    (5, "/one-off", ["ledger"], "0", "checkout•/one-off•ledger"),
]

def attr(key, value):
    return {"key": key, "value": {"stringValue": value}}

def trace(number, route, dependencies, rv):
    root_id = f"{number * 100:016x}"
    result = []
    for position, dependency in enumerate([None] + dependencies):
        attributes = [attr("service.name", "span-decoy"),
                      {"key": "fixture.value", "value": {"intValue": "42"}}]
        if position:
            attributes += [attr("app.dependency", dependency), attr("http.route", "/child")]
        elif route is not None:
            attributes.append(attr("http.route", route))
        span = {
            "traceId": f"{number:032x}", "spanId": f"{number * 100 + position:016x}",
            "name": "child" if position else "request", "kind": 3 if position else 2,
            "startTimeUnixNano": "1800000000000000000",
            "endTimeUnixNano": "1800000000010000000", "flags": 1,
            "traceState": f"vendor=keep,ot=rv:{rv * 14};th:0",
            "attributes": attributes, "status": {"code": 1},
        }
        if position:
            span["parentSpanId"] = root_id
        result.append({
            "resource": {"attributes": [attr("service.name", "worker" if position else "checkout")]},
            "scopeSpans": [{"scope": {"name": "fixture", "version": "1"}, "spans": [span]}],
        })
    return result

payload = {"resourceSpans": [rs for n, route, deps, rv, _ in cases for rs in trace(n, route, deps, rv)]}
Path("input.json").write_text(json.dumps(payload))
request = Request("http://127.0.0.1:26028/v1/traces", json.dumps(payload).encode(),
                  {"Content-Type": "application/json"})
with build_opener(ProxyHandler({})).open(request, timeout=10) as response:
    assert response.status == 200
    result = json.loads(response.read())
    assert int(result.get("partialSuccess", {}).get("rejectedSpans", 0)) == 0, result
time.sleep(4)  # Inspect output before stopping the Collector.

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
expected = {key: copy.deepcopy(value) for key, value in source.items() if int(key[0], 16) != 5}
keys = {number: key for number, _, _, _, key in cases}
for identity, (_, _, span) in expected.items():
    fingerprint = hashlib.sha256(keys[int(identity[0], 16)].encode()).hexdigest()[:16]
    prefix = "otelcol.processor.adaptive_tail_sampling."
    for key, value in [("rule", "by-pattern"), ("trigger", "root_span"), ("fingerprint", fingerprint)]:
        span["attributes"][prefix + key] = {"stringValue": value}
    span["traceState"]["ot"]["th"] = "c"
actual = index([json.loads(line) for line in Path("traces.jsonl").read_text().splitlines()])
assert actual == expected, (actual, expected)
hashes = {span["attributes"][prefix + "fingerprint"]["stringValue"] for _, _, span in actual.values()}
assert len(actual) == 12 and len(hashes) == 3
print("Verified 12 spans, three fingerprints, and the cold-start drop")
```

The expected result is twelve retained spans and three distinct recorded fingerprints. The two spans from the one-off trace are absent. Every survivor keeps its original resource, scope, native IDs, parent ID, timestamps, status, and typed values; only the documented adaptive annotations and `th:c` are added or updated. The probe checks output while the Collector is running. Stop it with Ctrl-C after the assertions pass.

## Understand what learning changes

The sampler receives the fingerprint and the number of buffered spans. It learns from that **received span volume**, so a rarely occurring but enormous trace does not count like a tiny trace. A `goal_percentage` is an overall span-volume target across keys, not a promise to retain that percentage of every category. The [Collector wrapper](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/internal/sampler/sampler.go) passes those counts to the dependency.

In a separate bounded local test, a 10% goal and two-second EMA adjustment interval received 100 common two-span traces and one rare two-span trace. After an adjustment, follow-up probes showed:

| Category | Observed rejection threshold | Low-randomness probe |
|---|---|---|
| Common | `th:e6666666666666` | Dropped |
| Rare | `th:0` | Kept |

This demonstrates different learned rates in that fixture. It does not establish long-term convergence or guarantee the next rare pattern will survive. The public cold-start control shows why that guarantee would be wrong.

```mermaid
flowchart TD
    T["Received trace"] --> K["Build fingerprint"]
    K --> R["Look up current per-key rate"]
    C["Observed span counts and adjustment cycles"] --> R
    R --> H["Combine local threshold with upstream sampling state"]
    H --> D{"Does trace randomness pass?"}
    D -->|Yes| O["Export received spans and fingerprint annotation"]
    D -->|No| X["Drop received spans"]
```

Rarity is local to the matched rule and processor instance. Missing upstream spans, an early decision, or a different Collector receiving part of the trace can change its fingerprint. Keep trace-ID affinity and inspect arrival behavior. An earlier head-sampling drop cannot be reversed by choosing better fingerprint fields.

## Bound categories without confusing limits with guarantees

Set a positive `max_keys` based on measured categories; its [default is 500 and zero means unlimited](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/config.go). This is a tracking limit, not an output-rate ceiling or a complete heap bound. In the pinned EMA dependency, admission checks apply to the current-count map, while learned state has its own update and aging behavior.

Warmup and unseen-key behavior depend on the algorithm:

| Sampler | Before it has learned rates | Key without a learned rate after warmup |
|---|---|---|
| `adaptive_percentage` with EMA | Configured goal rate | Local rate 1 |
| `adaptive_throughput` with EMA | `initial_sampling_percentage`, default 10% | Local rate 1 |
| `adaptive_throughput` with `algorithm: windowed` | Initial percentage | Initial percentage; also used for overflow |

“Local rate 1” means no additional local probability reduction; upstream sampling and the rest of the pipeline still matter. Existing learned EMA rates can continue to apply. The relevant branches are in [`EMASampleRate`](https://github.com/honeycombio/dynsampler-go/blob/v0.6.4/emasamplerate.go), [`EMAThroughput`](https://github.com/honeycombio/dynsampler-go/blob/v0.6.4/emathroughput.go), and [`WindowedThroughput`](https://github.com/honeycombio/dynsampler-go/blob/v0.6.4/windowedthroughput.go). The Collector wrapper replaces windowed's missing/overflow rate with the configured bootstrap rate. Do not apply the README's blanket “keep everything” overflow warning to the windowed algorithm.

Inspect keyspace and sampled-volume metrics alongside recorded fingerprints. Exported hashes show only retained traces, so their distinct count is not the total number of categories observed. Watch for missing-value buckets, unexpected combinations, and categories introduced by new instrumentation. If particular failures must receive an explicit keep policy, configure that policy before the adaptive rule and test its scope; do not express that requirement only as hoped-for rarity.

This validation covered grouping, hashes, cold start, and one small learning scenario on a local 0.166.0 process. Fleet coordination, sustained load, backend weighting, and general retention probabilities were not tested.
