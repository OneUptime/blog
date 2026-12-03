# Assess Partial Traces After Pebble Tail-Storage Read Errors

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, Tail Sampling, Pebble, Troubleshooting

Description: Understand Pebble tail-storage read-error policies, distinguish discarded traces from partial returns, and verify how missing spans change sampling evidence.

A Pebble read error does not necessarily mean the tail sampler kept an incomplete trace. In **Collector Contrib 0.166.0**, `on_read_error` defaults to `drop_trace`. Returning readable fragments is an explicit alternative, `return_partial`.

The distinction matters when your policy depends on an ERROR span that storage cannot recover. Keeping the remaining spans cannot recreate that evidence, and declining to sample them is different from discarding a trace before policy evaluation.

## Establish the version and failure path

[Issue 49906](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49906) described historical best-effort reads. [PR 51648](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/51648) added the operator choice; the [v0.163.0 changelog](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/CHANGELOG.md#v120v01630) records the new default. Do not apply the issue's original behavior to every later release.

The extension remains [alpha](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/tailstorage/pebbletailstorageextension/metadata.yaml). This guide examines the `trace-complete` strategy, where stored batches are fetched before policy evaluation.

| Read-error policy | Result after successful deletion of the stored range | Consequence |
|---|---|---|
| `drop_trace` | Empty result plus an error | Processor discards this pending trace before evaluating policies |
| `return_partial` | Readable batches, with no returned error | Policies can evaluate incomplete evidence |

Both choices consume the stored range. Neither is a retry or recovery queue. The [upstream policy tests](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/tailstorage/pebbletailstorageextension/storage_read_error_policy_test.go) inject a bad payload and check both outcomes, including that a subsequent take finds no stored data.

There are two important qualifications in the [implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/tailstorage/pebbletailstorageextension/storage.go). Deletion or batch-commit failures return errors before the read-error policy resolves. Also, `return_partial` can return nothing readable. The [processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/processor.go) skips policy evaluation when the returned trace has no resource groups.

```mermaid
flowchart TD
    R["Read stored trace batches"] --> D{"Deletion or commit error?"}
    D -->|Yes| F["Return storage error<br/>Processor discards pending trace"]
    D -->|No| E{"Read or decode error?"}
    E -->|No| G{"Any resource groups returned?"}
    E -->|Yes| P{"on_read_error"}
    P -->|drop_trace| F
    P -->|return_partial| G
    G -->|No| Z["No policy evaluation"]
    G -->|Yes| S["Evaluate returned data<br/>Possibly incomplete"]
```

A retrieval failure is logged as `Failed to retrieve trace from tail storage`. It occurs before the policy candidates are built, so it is not an OTTL evaluation error or an ordinary `not_sampled` vote. Pre-read span-count metadata also does not certify how many span bodies were recovered.

## Test policy sensitivity without damaging storage

The following test uses a fresh local database. It deliberately sends three different input shapes; it **does not simulate a Pebble failure**. This separates the question “what would my policy do with these spans?” from the storage implementation's error-handling contract.

Save this as `collector.yaml` in a new disposable directory:

```yaml
extensions:
  pebble_tail_storage:
    directory: ./tail-storage
    max_storage_size_mib: 64
    on_read_error: drop_trace
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:26034
processors:
  tail_sampling:
    tail_storage: pebble_tail_storage
    num_shards: 1
    num_traces: 32
    sampling_strategy: trace-complete
    decision_wait: 1s
    decision_wait_after_root_received: 0s
    drop_pending_traces_on_shutdown: true
    policies:
      - name: errors
        type: status_code
        status_code:
          status_codes: [ERROR]
exporters:
  file:
    path: traces.jsonl
    flush_interval: 100ms
service:
  extensions: [pebble_tail_storage]
  telemetry:
    metrics:
      level: detailed
      readers:
        - pull:
            exporter:
              prometheus:
                host: 127.0.0.1
                port: 26035
                without_type_suffix: true
                without_units: true
  pipelines:
    traces:
      receivers: [otlp]
      processors: [tail_sampling]
      exporters: [file]
```

Use the official Contrib 0.166.0 binary. The extension must be enabled in `service.extensions`, and its alpha feature gate must be enabled for the processor reference:

```bash
otelcol-contrib \
  --feature-gates=+processor.tailsamplingprocessor.tailstorageextension \
  validate --config=collector.yaml

otelcol-contrib \
  --feature-gates=+processor.tailsamplingprocessor.tailstorageextension \
  --config=collector.yaml
```

Wait for startup to finish. Save this as `probe.py` and run it from another terminal in the same directory. It checks decisions and exact exported span fields while the Collector is still running.

```python
import copy, json, re, time
from pathlib import Path
from urllib.request import Request, build_opener, ProxyHandler

opener = build_opener(ProxyHandler({}))
resources = []
# Trace 1: complete fixture. Trace 2: no error child. Trace 3: only error child.
for trace, positions in [(1, [0, 1]), (2, [0]), (3, [1])]:
    spans = []
    for position in positions:
        span = {
            "traceId": f"{trace:032x}", "spanId": f"{trace * 10 + position:016x}",
            "name": "database" if position else "request", "kind": 1,
            "startTimeUnixNano": "1800000000000000000",
            "endTimeUnixNano": "1800000000010000000", "flags": 1,
            "traceState": "vendor=fixture", "status": {"code": 2 if position else 1},
            "attributes": [{"key": "fixture.trace", "value": {"intValue": str(trace)}},
                           {"key": "fixture.child", "value": {"boolValue": bool(position)}}],
        }
        if position:
            span["parentSpanId"] = f"{trace * 10:016x}"
        spans.append(span)
    resources.append({
        "resource": {"attributes": [{"key": "service.name", "value": {"stringValue": "canary"}}]},
        "scopeSpans": [{"scope": {"name": "pebble-test", "version": "1"}, "spans": spans}],
    })
payload = {"resourceSpans": resources}
Path("input.json").write_text(json.dumps(payload))
request = Request("http://127.0.0.1:26034/v1/traces", json.dumps(payload).encode(),
                  {"Content-Type": "application/json"})
with opener.open(request, timeout=10) as response:
    assert response.status == 200
    result = json.loads(response.read())
    assert int(result.get("partialSuccess", {}).get("rejectedSpans", 0)) == 0, result

def total(raw, name, **wanted):
    count = 0.0
    for line in raw.splitlines():
        match = re.fullmatch(re.escape(name) + r'(?:\{(.*)\})?\s+(\S+)', line)
        if not match:
            continue
        labels = dict(re.findall(r'(\w+)="([^"\n]*)"', match[1] or ""))
        if all(labels.get(key) == value for key, value in wanted.items()):
            count += float(match[2])
    return count

deadline = time.monotonic() + 20
while time.monotonic() < deadline:
    with opener.open("http://127.0.0.1:26035/metrics", timeout=10) as response:
        metrics = response.read().decode()
    if total(metrics, "otelcol_processor_tail_sampling_global_count_traces_sampled") == 3:
        break
    time.sleep(0.1)
else:
    raise AssertionError("three timer decisions did not arrive")
Path("metrics.txt").write_text(metrics)
prefix = "otelcol_extension_pebble_tail_storage_"
assert total(metrics, prefix + "operations", operation="append", outcome="success") == 3
assert total(metrics, prefix + "operations", operation="take", outcome="success") == 3
assert total(metrics, prefix + "operations", outcome="failure") == 0
for suffix in ["read_errors", "read_error_trace_drops", "read_error_partial_returns"]:
    assert total(metrics, prefix + suffix) == 0

def attrs(items):
    result = {item["key"]: item["value"] for item in items}
    assert len(result) == len(items), "duplicate attribute key"
    return result

def index(documents):
    result = {}
    for doc in documents:
        for rs in doc["resourceSpans"]:
            resource = copy.deepcopy(rs["resource"])
            resource["attributes"] = attrs(resource["attributes"])
            for ss in rs["scopeSpans"]:
                for original in ss["spans"]:
                    span = copy.deepcopy(original)
                    span["attributes"] = attrs(span["attributes"])
                    key = (span["traceId"], span["spanId"])
                    assert key not in result
                    result[key] = (resource, ss["scope"], span)
    return result

expected = {k: v for k, v in index([payload]).items() if int(k[0], 16) in {1, 3}}
while time.monotonic() < deadline:
    path = Path("traces.jsonl")
    text = path.read_text() if path.exists() else ""
    if text.endswith("\n"):
        actual = index([json.loads(line) for line in text.splitlines()])
        if len(actual) == len(expected):
            assert actual == expected
            break
    time.sleep(0.1)
else:
    raise AssertionError("expected output did not arrive before the deadline")
print("Verified traces 1 and 3: three unchanged spans, three successful takes.")
print("No storage errors observed in this fresh healthy-storage fixture.")
```

```bash
python3 probe.py
```

The expected result is three exported spans belonging to traces 1 and 3:

```mermaid
flowchart LR
    subgraph Complete["Trace 1: complete fixture"]
        R1["Request: OK"] --> E1["Database: ERROR"]
    end
    subgraph MissingError["Trace 2: error child absent"]
        R2["Request: OK"]
    end
    subgraph MissingParent["Trace 3: parent absent"]
        R3["Absent request"] -.-> E3["Database: ERROR"]
    end
    Complete --> K1["Keep both received spans"]
    MissingError --> N["No ERROR match"]
    MissingParent --> K3["Keep child with original parent ID"]
```

Stop the Collector after the probe passes. Repeat in a fresh directory with `on_read_error: return_partial`. Both runs should produce the same healthy-storage result. Changing this setting does not create missing spans or change how intact batches are sampled.

Locally, both configurations passed; the gate-disabled configuration, `num_shards: 2`, and an unsupported policy value `retry` failed validation. The failure branches described above were checked against pinned source and upstream tests, not reproduced by corrupting a database.

## Interpret storage counters before sampling counters

With this example's Prometheus translation settings, names have the prefix `otelcol_extension_pebble_tail_storage_` and the suffixes below. The [metric definitions](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/tailstorage/pebbletailstorageextension/metadata.yaml) distinguish error events from trace outcomes.

| Suffix | Meaning |
|---|---|
| `read_errors` | Iterator creation, value-read, decode, or terminal-iterator errors |
| `read_error_trace_drops` | Trace outcomes resolved through `drop_trace` after a read error |
| `read_error_partial_returns` | Trace outcomes resolved through `return_partial`, possibly with no readable data |
| `operations` | Operations with `operation` and `outcome` labels, including failed appends or takes |

Do not assume one read error equals one affected trace. The current `TakeMany` path shares an iterator: one iterator-creation error can affect several requested traces. Deletion failures can also bypass the policy-outcome counters. These counters are not interchangeable or additive measures of lost spans.

A partial return normally counts as a successful take because it returns no error. Conversely, `drop_trace` contributes a failed take. The [extension wrapper](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/tailstorage/pebbletailstorageextension/extension.go) counts take outcomes per requested trace, including requests processed together by `TakeMany`.

In the fresh fixture, three successful appends and three successful takes were present, with no read-error series emitted. The probe treats those unrecorded error counters as zero only alongside a successful scrape and positive operation checks. An absent metric in a production dashboard is not proof of healthy storage.

## Assess an incident without mistaking partial data for recovery

Capture the Collector version, effective `on_read_error` setting, storage warnings, trace IDs, and metric changes for the same time window. The extension's outcome warnings include the trace ID and policy; the `resource_spans` field on a partial-return warning counts resource groups, not individual spans.

Compare affected traces with known canary roles or application evidence. A missing ERROR span can remove a keep condition; a readable ERROR child can preserve a trace whose parent is absent. Neither result establishes that the original request was successful or that the exported trace is complete.

Check failed appends separately. A batch that never reached storage can leave incomplete evidence even with `drop_trace`, because the later read can succeed. The [existing Pebble setup guide](https://oneuptime.com/blog/post/2026-08-25-tail-sampling-pebble-storage/view) covers that boundary, trace affinity, and capacity planning.

Finally, restarting this experimental extension is not a replay procedure: the [documented startup behavior](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/tailstorage/pebbletailstorageextension/README.md#limitations) clears stored pending traces. Preserve incident evidence before operational changes. Choose `return_partial` only when decisions from the readable subset are an accepted tradeoff; it does not repair the storage failure or restore missing telemetry.
