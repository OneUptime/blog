# Retain Logs When Tail-Sampling Decisions Are Separate

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, Tail Sampling, Logging, Distributed Tracing

Description: Retain logs independently of tail-sampled traces, verify both pipelines with exact identities, and understand why trace flags cannot share a later keep decision.

If you want logs available when investigating a retained trace, a straightforward Collector setup is to retain logs independently and tail sample only traces. That preserves received logs for sampled traces, but also stores logs whose traces were rejected or never arrived. It does not implement “store only the logs selected by the tail sampler.”

This guide tests that setup on **Collector Contrib 0.166.0** and makes the distinction observable rather than relying on matching trace IDs.

## Understand the Missing Decision Channel

The pinned [`tail_sampling` factory](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/factory.go) registers trace processing only. Putting it in a logs pipeline fails configuration validation with `telemetry type is not supported`.

The [Collector architecture](https://opentelemetry.io/docs/collector/architecture/) defines separate signal pipelines. Reusing an OTLP receiver does not join records by trace ID, and reusing a supported processor configuration creates separate processor instances. A normal traces/logs pipeline pair does not publish the tail sampler's decisions into the logs path.

```mermaid
flowchart LR
    R[OTLP receiver] -->|Spans| T[Trace buffer and tail policy]
    T --> S[Selected traces]
    R -->|Log records| L[Independent log exporter]
    L --> A[Retained logs]
    S --> Q[Correlate by trace ID when investigating]
    A --> Q
```

A log's native `TraceId` identifies correlation, while `TraceFlags` carries trace-context flags. The [logs data model](https://opentelemetry.io/docs/specs/otel/logs/data-model/#trace-context-fields) does not define these fields as a subscription to a future Collector decision. A log emitted with the sampled bit set can still refer to a trace rejected later by tail sampling. Filtering logs on that bit would test the captured flag, not the later decision.

[Discussion 45857](https://github.com/open-telemetry/opentelemetry-collector-contrib/discussions/45857) asks for exactly this decision sharing. As checked on December 1, 2026, it remains unanswered with one community reply. Treat the suggested architectures as discussion, not as documentation for a released decision-sharing component.

## Keep Received Logs Independently

Create a fresh local directory and save this as `collector.yaml`:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:26022
processors:
  tail_sampling:
    sampling_strategy: trace-complete
    decision_wait: 2s
    decision_wait_after_root_received: 0s
    num_traces: 100
    policies:
      - name: error-traces
        type: status_code
        status_code:
          status_codes: [ERROR]
exporters:
  file/traces:
    path: ./traces.jsonl
    flush_interval: 100ms
  file/logs:
    path: ./logs.jsonl
    flush_interval: 100ms
service:
  telemetry:
    metrics:
      level: none
  pipelines:
    traces:
      receivers: [otlp]
      processors: [tail_sampling]
      exporters: [file/traces]
    logs:
      receivers: [otlp]
      processors: []
      exporters: [file/logs]
```

The trace policy selects traces containing a received span with status `ERROR`. The logs pipeline exports every received log; it has no sampling or filtering processor. An `ERROR` log does not automatically change a span's status: the [status-code policy](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/status_code.go) evaluates spans.

These file exporters make the experiment inspectable. They are not a production retention service. For a deployment, connect each signal to its intended backend and configure log retention there. A retained log still depends on successful collection, export, ingestion, and the backend's retention window.

The two-second wait and 100-trace capacity are lab values. The [`trace-complete` strategy](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/README.md#sampling-strategies) uses buffered evaluation; its name does not guarantee complete distributed traces. The test sends completed synthetic spans together and disables root acceleration.

Run Contrib 0.166.0 and wait for its ready message:

```bash
otelcol-contrib --version
otelcol-contrib validate --config=collector.yaml
otelcol-contrib --config=collector.yaml
```

## Prove the Signals Are Independent

The fixture includes several cases that a trace count alone would miss:

| Input | Trace outcome | Log outcome |
|---|---|---|
| Trace 1 has an error span and a child; logs L1/L2 refer to them | Both spans retained | Both logs retained unchanged |
| Trace 2 has only OK spans; L3/L4 have sampled flags set | Trace rejected | Both logs retained with flags unchanged |
| L4 has ERROR log severity, but its trace spans are OK | Still rejected | Error log retained |
| Trace 3 has an error span, but no logs are sent for it | Trace retained | No logs invented |
| L5 refers to trace 4, whose spans are never sent | No received trace to evaluate | Log retained |
| L6 has no trace context | No trace association | Log retained |

`fixture.log_id` is just a test attribute used to identify records. Correlation uses the native OTLP trace and span fields.

Save this as `send.py`. It submits logs first and confirms their output exists before submitting any trace data. This deliberately exposes the timing gap:

```python
import json
import time
from pathlib import Path
from urllib.request import Request, ProxyHandler, build_opener

BASE = 1_796_126_460_000_000_000
resource = {"attributes": [{"key": "service.name", "value": {"stringValue": "demo"}}]}
scope = {"name": "fixture.independent-signals", "version": "1.0"}
spans = []
for n, count, status in [(1, 2, 2), (2, 2, 1), (3, 1, 2)]:
    for j in range(1, count + 1):
        span = {"traceId": f"{n:032x}", "spanId": f"{n * 10 + j:016x}",
            "name": "request" if j == 1 else "child", "kind": 1, "flags": 1,
            "startTimeUnixNano": str(BASE + n * 1_000_000_000 + j),
            "endTimeUnixNano": str(BASE + n * 1_000_000_000 + j + 10_000_000),
            "attributes": [{"key": "fixture.trace", "value": {"intValue": str(n)}}],
            "status": {"code": status if j == 1 else 1}}
        if j != 1: span["parentSpanId"] = f"{n * 10 + 1:016x}"
        spans.append(span)
logs = []
# L1/L2: kept trace. L3/L4: rejected trace. L5: no trace received. L6: no context.
for i, n, j, severity in [(1, 1, 1, 9), (2, 1, 2, 17), (3, 2, 1, 9),
                           (4, 2, 2, 17), (5, 4, 1, 9), (6, None, None, 9)]:
    record = {"timeUnixNano": str(BASE + i), "observedTimeUnixNano": str(BASE + i + 100),
        "severityNumber": severity, "severityText": "ERROR" if severity == 17 else "INFO",
        "body": {"stringValue": f"Synthetic log L{i}"},
        "attributes": [{"key": "fixture.log_id", "value": {"stringValue": f"L{i}"}},
                       {"key": "fixture.synthetic", "value": {"boolValue": True}}]}
    if n is not None:
        record.update(traceId=f"{n:032x}", spanId=f"{n * 10 + j:016x}")
    if n in (1, 2): record["flags"] = 1
    logs.append(record)
trace_input = {"resourceSpans": [{"resource": resource, "scopeSpans": [{"scope": scope, "spans": spans}]}]}
log_input = {"resourceLogs": [{"resource": resource, "scopeLogs": [{"scope": scope, "logRecords": logs}]}]}
Path("inputs.json").write_text(json.dumps({"traces": trace_input, "logs": log_input}))
opener = build_opener(ProxyHandler({}))
def send(signal, payload):
    request = Request(f"http://127.0.0.1:26022/v1/{signal}", json.dumps(payload).encode(),
                      {"Content-Type": "application/json"})
    with opener.open(request, timeout=10) as response:
        assert response.status == 200
        response.read()
send("logs", log_input)
deadline = time.monotonic() + 10
while time.monotonic() < deadline:
    path = Path("logs.jsonl")
    if path.exists() and path.stat().st_size > 0:
        try:
            received = [json.loads(line) for line in path.read_text().splitlines()]
            count = sum(len(s.get("logRecords", [])) for d in received
                        for r in d.get("resourceLogs", []) for s in r.get("scopeLogs", []))
            if count == 6: break
        except json.JSONDecodeError:
            pass  # A concurrent file flush may not have finished its last line.
    time.sleep(0.1)
else:
    raise AssertionError("Logs did not arrive before trace submission")
assert not Path("traces.jsonl").exists() or not Path("traces.jsonl").read_text().strip()
print("All six logs exported before any trace was submitted")
send("traces", trace_input)
print("Sent three traces containing five spans")
```

```mermaid
sequenceDiagram
    participant F as Fixture
    participant L as Logs pipeline
    participant T as Trace pipeline
    participant O as Local output files
    F->>L: Submit six logs
    L->>O: Export all six
    F->>O: Confirm logs exist before trace input
    F->>T: Submit three traces
    T->>T: Buffer and evaluate error policy
    T->>O: Export traces 1 and 3
    Note over L,T: Earlier log records are not rewritten by the trace decision
```

Save the verifier as `verify.py`. It compares exact identities and typed record fields, permitting only regrouping into batches and attribute reordering:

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

def index(documents, signal):
    root, scopes, records = ("resourceSpans", "scopeSpans", "spans") if signal == "traces" else ("resourceLogs", "scopeLogs", "logRecords")
    result = {}
    for document in documents:
        for resource in document.get(root, []):
            for scope in resource.get(scopes, []):
                for record in scope.get(records, []):
                    value = normalize([{k: v for k, v in resource.items() if k != scopes},
                                       {k: v for k, v in scope.items() if k != records}, record])
                    if signal == "traces": key = (record["traceId"], record["spanId"])
                    else:
                        attrs = {a["key"]: a["value"] for a in record["attributes"]}
                        key = attrs["fixture.log_id"]["stringValue"]
                    assert key not in result, "Duplicate record identity"
                    result[key] = value
    return result

def load(name): return [json.loads(line) for line in Path(name).read_text().splitlines()]
inputs = json.loads(Path("inputs.json").read_text())
source_traces = index([inputs["traces"]], "traces")
expected_traces = {k: v for k, v in source_traces.items() if int(k[0], 16) in (1, 3)}
actual_traces = index(load("traces.jsonl"), "traces")
assert actual_traces == expected_traces and len(actual_traces) == 3
actual_logs = index(load("logs.jsonl"), "logs")
assert actual_logs == index([inputs["logs"]], "logs")
assert set(actual_logs) == {f"L{i}" for i in range(1, 7)}
assert actual_logs["L3"][-1]["flags"] == 1  # Its trace was still rejected.
print("PASS: traces 1 and 3 retained, all six logs unchanged, no log invented for trace 3")
```

From another terminal in the same directory, run:

```bash
python3 send.py
sleep 6
python3 verify.py
```

Keep the Collector running until verification finishes. The tested run exported all six logs before trace submission, then retained three spans across traces 1 and 3. Verification passed before shutdown and confirmed that L3 still had `flags: 1` although its trace was rejected. Stop this local Collector with Ctrl-C afterward and wait for shutdown; use fresh output files for another run.

Additional negative controls removed a correlated log, altered a flag or trace ID, changed an attribute's OTLP type, removed a retained child span, and reintroduced the rejected trace. Each failed the verifier. Separately, adding `tail_sampling` to the logs pipeline failed `validate`, matching the registered signal support.

## Choose the Retention Tradeoff Deliberately

| Approach | What it achieves | Main limitation |
|---|---|---|
| Retain logs independently, as tested above | Received logs remain searchable for retained traces and other requests | Stores more logs; retention and ingestion cost are independent of trace sampling |
| Apply the same deterministic probabilistic decision to both signals | Can align a common subset by trace ID under matched settings | Does not reproduce content-based tail decisions such as errors or latency |
| Gate buffered logs on an explicitly shared tail decision | Would target logs for the selected trace-ID set | Requires a supported coordination implementation; ordinary pipeline YAML does not provide it |

For deterministic sampling, the pinned [`probabilistic_sampler` documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/README.md) describes trace-ID-based selection for spans and logs. Matching percentages alone is insufficient. Align the algorithm/mode, input key, seed or randomness handling, and overrides; specify what happens to logs without trace IDs. Test the exact kept-ID sets. A tail policy that additionally retains errors can select traces outside that shared probabilistic subset, leaving their independently sampled logs absent. This article does not validate a second probabilistic configuration.

For exact tail-driven log selection, require an explicit implementation and test its decision publication, tenant-aware trace identity, buffering, timeout behavior, late records, retries, and restart recovery. A decision cache inside a trace processor is not automatically available to log processors. Merely delaying logs with a batch processor adds no lookup or agreement mechanism. No custom coordinator or backend retention join is claimed or tested here.

If the goal is investigation, querying already-retained logs by a sampled trace's ID often satisfies it without ingestion-time decision sharing. That query narrows what you view; it does not reduce the logs already stored. Choose a log retention window that covers expected investigation delays, and preserve useful logs without trace context too.

Finally, this recipe cannot recover logs disabled at the logger, removed by upstream filters, lost in export, or expired in storage. Nor can tail sampling reconstruct spans omitted upstream: the [SDK sampling specification](https://opentelemetry.io/docs/specs/otel/trace/sdk/#sampling) defines decisions before completed spans reach this Collector. Production trace-ID routing, buffering capacity, and arrival delays still determine which evidence the tail policy sees. The local proof establishes pipeline behavior, not backend durability or distributed completeness.
