# Keep Traces with One Slow Database Span Using OTTL

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, OTTL, Tail Sampling, Tracing

Description: Retain traces when one PostgreSQL client span takes at least 250ms, using a same-span OTTL condition and tests that reject slow unrelated work.

To keep a trace because a database call is slow, put the database identity and duration checks in **one OTTL span condition**. The ordinary `latency` tail-sampling policy measures the observed trace's time range, which can be long even when every database call is fast.

This guide uses **Collector Contrib 0.166.0**. Its example retains a trace when any received PostgreSQL client span takes **at least 250ms**, while preserving the other received spans in that selected trace.

## Bind Both Checks to the Same Span

The built-in [latency evaluator](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/latency.go) considers the earliest observed start and latest observed end across the trace. Combining that policy with a database attribute policy does not change what duration it measures.

Even combining two separate span-based policies with a trace-level `and` is insufficient. One span can satisfy the database policy while another satisfies the duration policy:

```mermaid
flowchart LR
    A[Database span takes 10ms] -->|Database condition true| C[Independent trace-level AND]
    B[HTTP span takes 900ms] -->|Duration condition true| C
    C --> D[Incorrectly retains trace]
    A --> E[One combined condition on each span]
    B --> E
    E --> F[Neither span satisfies both checks]
    F --> G[No keep decision from this policy]
```

The [OTTL sampling evaluator](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/ottl.go) visits received spans and votes to sample as soon as a span condition matches. A single conjunction binds every test to that span. Separate entries under `span` are [alternative conditions](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/parser.go), not additional required clauses.

[Issue 33034](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/33034) raised this distinction and was closed in May 2024 after an OTTL solution was discussed. The configuration below uses the released `ottl_condition` API and was tested directly; it does not require a new span-latency policy type.

## Configure a Precise Database Predicate

Create a fresh scratch directory and save this as `collector.yaml`:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:25918

processors:
  tail_sampling/slow_database:
    sampling_strategy: trace-complete
    decision_wait: 2s
    decision_wait_after_root_received: 0s
    num_traces: 100
    policies:
      - name: slow-postgresql-client
        type: ottl_condition
        ottl_condition:
          error_mode: propagate
          span:
            - >-
              span.kind == SPAN_KIND_CLIENT and
              span.attributes["db.system.name"] == "postgresql" and
              span.start_time_unix_nano > 0 and
              span.end_time_unix_nano >= span.start_time_unix_nano and
              (span.end_time - span.start_time) >= Duration("250ms")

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
      processors: [tail_sampling/slow_database]
      exporters: [file]
```

Subtracting the two `time.Time` fields produces a duration, as defined by the [OTTL math rules](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/LANGUAGE.md#math-expressions). Comparing it with `Duration("250ms")` avoids manual epoch-unit conversion. `>=` includes exactly 250ms; the fixture checks one nanosecond on either side.

The timestamp guards exclude an unset start and an end before the start. They are limited checks, not general validation of instrumentation accuracy.

This predicate uses the current database conventions: a client span with the span attribute `db.system.name="postgresql"`. It deliberately excludes other databases, resource-only copies of the attribute, and legacy-only `db.system` telemetry. The [migration guide](https://opentelemetry.io/docs/specs/semconv/non-normative/db-migration/) describes the attribute rename. Inspect the conventions your instrumentation actually emits; upgrading the Collector does not automatically rewrite them. Adapt and retest the database predicate if you need legacy compatibility.

A [database client span](https://opentelemetry.io/docs/specs/semconv/db/database-spans/#database-client-span-duration) represents the operation as experienced by the caller and may include retries. Its duration is not a measurement of database-server execution time alone. Span names are not used to identify the database here.

## Test the Cases That Separate the Policies

The fixture sends thirteen traces, each containing a server span, a database-operation span, and an HTTP client span.

| Case | Expected result with this policy alone |
|---|---|
| PostgreSQL client takes 300ms | Keep all three spans |
| PostgreSQL client takes exactly 250ms | Keep all three spans |
| PostgreSQL client takes 250ms minus 1ns | Do not keep |
| PostgreSQL client takes 250ms plus 1ns | Keep all three spans |
| HTTP client takes 900ms; database takes 10ms | Do not keep |
| Whole trace takes 2.5s; database takes 10ms | Do not keep |
| Wrong span kind, legacy key, other database, or resource-only attribute | Do not keep |
| Missing start, reversed timestamps, or numeric database attribute | Do not keep |

Use Contrib 0.166.0 in your path. Validate and run the Collector:

```bash
otelcol-contrib --version
otelcol-contrib validate --config=collector.yaml
otelcol-contrib --config=collector.yaml
```

Wait for its ready message. Save this as `send.py` and run it from another terminal in the same directory:

```python
import json
from pathlib import Path
from urllib.request import Request, ProxyHandler, build_opener

MS = 1_000_000
BASE = 1_796_126_460_000_000_000
cases = [
    ("slow_db", 300 * MS), ("exact_threshold", 250 * MS),
    ("one_ns_below", 250 * MS - 1), ("one_ns_above", 250 * MS + 1),
    ("slow_http_fast_db", 10 * MS), ("long_trace_fast_db", 10 * MS),
    ("wrong_kind", 500 * MS), ("legacy_key", 500 * MS),
    ("other_database", 500 * MS), ("missing_start", 500 * MS),
    ("reversed_time", 500 * MS), ("resource_only", 500 * MS),
    ("wrong_attribute_type", 500 * MS),
]
def attr(key, text): return {"key": key, "value": {"stringValue": text}}
resources = []
for n, (case, db_duration) in enumerate(cases, 1):
    trace_id, root_id = f"{n:032x}", f"{n * 10 + 1:016x}"
    start = BASE + n * 10_000 * MS
    def span(offset, name, kind, begin, duration, attributes):
        result = {"traceId": trace_id, "spanId": f"{n * 10 + offset:016x}",
                  "name": name, "kind": kind, "startTimeUnixNano": str(begin),
                  "endTimeUnixNano": str(begin + duration), "attributes": attributes,
                  "status": {"code": 1}}
        if offset != 1: result["parentSpanId"] = root_id
        return result
    root = span(1, "request", 2, start,
                (2500 if case == "long_trace_fast_db" else 1000) * MS, [attr("case", case)])
    db = span(2, "database operation", 3, start + 100 * MS, db_duration,
              [attr("db.system.name", "postgresql")])
    http = span(3, "HTTP client", 3, start + 20 * MS,
                (900 if case == "slow_http_fast_db" else 20) * MS, [attr("fixture.role", "http")])
    resource_attrs = [attr("service.name", "checkout")]
    if case == "wrong_kind": db["kind"] = 1
    if case == "legacy_key": db["attributes"] = [attr("db.system", "postgresql")]
    if case == "other_database": db["attributes"] = [attr("db.system.name", "mysql")]
    if case == "missing_start": db.pop("startTimeUnixNano")
    if case == "reversed_time": db["endTimeUnixNano"] = str(int(db["startTimeUnixNano"]) - 1)
    if case == "resource_only":
        db["attributes"] = [attr("fixture.role", "database")]
        resource_attrs.append(attr("db.system.name", "postgresql"))
    if case == "wrong_attribute_type":
        db["attributes"] = [{"key": "db.system.name", "value": {"intValue": "42"}}]
    resources.append({"resource": {"attributes": resource_attrs},
        "scopeSpans": [{"scope": {"name": "demo.sampling"}, "spans": [root, db, http]}]})
payload = {"resourceSpans": resources}
Path("inputs.json").write_text(json.dumps(payload))
request = Request("http://127.0.0.1:25918/v1/traces", json.dumps(payload).encode(),
                  {"Content-Type": "application/json"})
with build_opener(ProxyHandler({})).open(request, timeout=10) as response:
    assert response.status == 200
    response.read()
print("Sent 13 traces containing 39 spans")
```

Save the following as `verify.py`. Tail sampling can regroup batches, so this compares spans by trace and span ID, including their resource and scope metadata. It rejects duplicate spans and unexpected attribute types.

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
                    result[key] = normalize([resource.get("resource", {}),
                                             scope.get("scope", {}), span])
    return result

source = index([json.loads(Path("inputs.json").read_text())])
keep = {f"{n:032x}" for n in (1, 2, 4)}
expected = {key: value for key, value in source.items() if key[0] in keep}
actual = index([json.loads(line) for line in Path("out.jsonl").read_text().splitlines()])
assert actual == expected, "Unexpected trace, missing span, changed type, or changed span data"
assert len(actual) == 9
print("PASS: only traces 1, 2, and 4 retained, with all three spans unchanged in each")
```

While the Collector is still running, send the fixture, allow time for the local decision timer, and verify the output:

```bash
python3 send.py
sleep 6
python3 verify.py
```

The local run retained only trace IDs ending in `01`, `02`, and `04`: nine spans in total. The verification also passed before shutdown, establishing that timer handling produced the output. After verification, stop this local Collector with Ctrl-C and wait for shutdown. Use a fresh directory for another run.

A separate control replaced the combined condition with independent database and slow-span policies under `and`. It incorrectly retained the fast-database/slow-HTTP case and the long-trace/fast-database case. The verifier also rejected a removed sibling span, an altered attribute type, and an injected unwanted trace. An HTTP success response alone would not detect those mistakes.

## Keep the Arrival Window and Other Policies in View

`trace-complete` is a strategy name, not proof that the Collector has every span. This example disables root-based acceleration and waits before timer evaluation. The wait concerns arrivals at the sampler, not elapsed application time. The two-second window and capacity of 100 traces are only small lab settings.

```mermaid
sequenceDiagram
    participant App as Instrumented services
    participant Sampler as One tail-sampling instance
    participant Backend as Export destination
    App->>Sampler: First spans arrive
    Note over Sampler: Buffer received spans during decision window
    App->>Sampler: Qualifying database span arrives before decision
    Sampler->>Sampler: Evaluate one complete predicate per received span
    Sampler->>Backend: Forward received spans of selected trace
    App->>Sampler: A span arrives after the decision
    Note over Sampler: Late-arrival handling depends on retained decision and caches
```

Size the window from observed first-to-last arrival delays, including SDK buffering and retries. Route all spans of a trace to the same sampling instance. A qualifying span that arrives after a remembered drop decision does not retroactively restore earlier discarded data; decision caches improve consistency, not completeness. Upstream sampling, missing instrumentation, eviction, and delivery failures can still remove the evidence this rule needs. These constraints are described in the [processor's sampling and late-span documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/README.md#late-arriving-spans).

Finally, normal top-level keep policies [combine with OR semantics](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/README.md#policy-decision-flow): an error or probabilistic policy can retain a trace this database policy does not match. An explicit `drop` decision can override a keep decision. Test the final combined policy set, not only this isolated rule.
