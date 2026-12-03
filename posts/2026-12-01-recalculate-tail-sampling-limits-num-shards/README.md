# Recalculate Tail-Sampling Rate and Cache Limits with num_shards

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, Tail Sampling, Distributed Tracing

Description: Recalculate trace slots, decision caches, rates, and burst capacity when enabling tail-sampling shards, then test why spare capacity in another shard cannot help.

Adding `num_shards: 4` gives the tail sampler four independent processing loops. It also changes where capacity is available. A busy shard can evict a trace while another shard has free slots, and the combined burst allowance can grow even when you leave the rate configuration unchanged.

This guide targets **Collector Contrib 0.166.0**. The original sharding feature shipped in 0.159.0, but use the implementation for your installed release when calculating limits; the initial proposal is not the complete current contract. See the [release history](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/CHANGELOG.md#v01590) and [merged sharding PR](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/48699).

## Calculate what each shard receives

Keep aggregate settings in the configuration. **Do not divide them manually and then enable sharding**, because the processor performs its own division.

For four shards, these are examples of the effective allocations. Rates in this table refer to top-level policies; it is not a claim about every possible nested policy tree.

| Setting | Configured value | Each shard | Sum across four shards |
|---|---:|---:|---:|
| `num_traces` | 100,003 entries | 25,000 | 100,000 |
| `expected_new_traces_per_sec` | 5,003 | 1,250 | 5,000 |
| `decision_cache.sampled_cache_size` | 200,003 IDs | 50,000 | 200,000 |
| `decision_cache.non_sampled_cache_size` | 800,003 IDs | 200,000 | 800,000 |
| `rate_limiting.spans_per_second` | 1,003 spans/s | 250 | 1,000 |
| `bytes_limiting.bytes_per_second` | 1,048,579 bytes/s | 262,144 | 1,048,576 |
| `composite.max_total_spans_per_second` | 1,003 spans/s | 250 | 1,000 |

For positive trace, cache, and rate limits, the per-shard result is `max(1, floor(value / shards))`. Remainders are not distributed to selected shards. The allocation hint, `expected_new_traces_per_sec`, simply floors, without that minimum. It helps allocate data structures; it does not throttle incoming traces. These calculations follow the [pinned sharding implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/sharded_processor.go) and [configuration definitions](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/config.go).

Small values expose the minimum: a positive cache or rate setting of `3` becomes `1` on each of four shards, totaling `4`. A cache explicitly disabled with `0` remains disabled. In contrast, an allocation hint of `3` becomes `0` per shard. The [upstream tests](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/sharded_processor_test.go) cover minimum rates and disabled caches.

Choose multiples of the shard count when exact division matters. That fixes rounding, but does not make the resulting allocations interchangeable between shards.

## Recheck burst capacity separately

A trace is evaluated whole on one shard. Consequently, `burst_capacity` is **not divided**. When it is omitted, version 0.166.0 pins it to twice the original configured rate *before* dividing that rate. This applies to both span and byte policies in [divideSharedPolicyRates](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/sharded_processor.go#L132-L147) and is exercised by the [policy-division tests](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/sharded_processor_test.go#L99-L169).

```mermaid
flowchart LR
    C["Configured: 1003 spans/s<br/>burst omitted"] --> R["Divide rate by four<br/>250 spans/s per shard"]
    C --> B["Pin burst before division<br/>2006 spans per shard"]
    R --> T["Four independent buckets<br/>1000 spans/s combined refill<br/>8024 spans combined capacity"]
    B --> T
```

With one shard, the same configuration has a burst capacity of 2,006 spans. With four shards, the sum is 8,024. An explicit burst of 3,000 also stays 3,000 **per shard**.

If you instead set an explicit burst of 500 to obtain a combined capacity of 2,000 across four shards, a trace containing more than 500 spans cannot pass that limiter. Spare tokens on another shard cannot help it. These are token-bucket capacities, not strict wall-clock-second export ceilings. The [span limiter](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/rate_limiting.go) charges spans; the [byte limiter](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/bytes_limiting.go) measures protobuf trace size, not heap usage or compressed network traffic.

Sharding does not divide `decision_wait`, `decision_wait_after_root_received`, or `maximum_trace_size_bytes`. Composite allocation percentages also stay unchanged. Review the policy structure separately: another ordinary keep policy can select a trace that a rate policy rejects, and cached keep decisions can forward late spans without another policy evaluation. A rate setting therefore should not be treated as a universal export cap. See the [processor's policy and late-span behavior](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/README.md).

## Prove that free slots are not pooled

The following disposable test sends identical input to one-shard and four-shard pipelines. Both use `num_traces: 10`, so the four-shard pipeline gets **two slots per shard**, eight in total.

Three traces deliberately hash to shard 0; one trace goes to each remaining shard. With `block_on_overflow: false`, the busy shard evicts its oldest trace. This is the behavior implemented by [the processor's overflow handling](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/processor.go#L628).

```mermaid
flowchart TD
    I["Six traces in arrival order"] --> H["Hash trace ID"]
    H --> S0["Shard 0: three arrivals<br/>two slots<br/>first trace evicted"]
    H --> S1["Shard 1: one arrival<br/>one spare slot"]
    H --> S2["Shard 2: one arrival<br/>one spare slot"]
    H --> S3["Shard 3: one arrival<br/>one spare slot"]
    S0 --> O["Five traces exported<br/>unused slots cannot be borrowed"]
    S1 --> O
    S2 --> O
    S3 --> O
```

Use a fresh directory, Python 3, and a Contrib 0.166.0 executable named `otelcol-contrib` on your path. These tiny limits are a test fixture, not production recommendations. Save `collector.yaml`:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:26024
processors:
  tail_sampling/single:
    num_shards: 1
    num_traces: 10
    sampling_strategy: trace-complete
    decision_wait: 3s
    decision_wait_after_root_received: 0s
    block_on_overflow: false
    drop_pending_traces_on_shutdown: true
    policies:
      - name: keep
        type: always_sample
  tail_sampling/four:
    num_shards: 4
    num_traces: 10
    sampling_strategy: trace-complete
    decision_wait: 3s
    decision_wait_after_root_received: 0s
    block_on_overflow: false
    drop_pending_traces_on_shutdown: true
    policies:
      - name: keep
        type: always_sample
exporters:
  file/single:
    path: ./single.jsonl
    flush_interval: 100ms
  file/four:
    path: ./four.jsonl
    flush_interval: 100ms
service:
  telemetry:
    metrics:
      level: none
  pipelines:
    traces/single:
      receivers: [otlp]
      processors: [tail_sampling/single]
      exporters: [file/single]
    traces/four:
      receivers: [otlp]
      processors: [tail_sampling/four]
      exporters: [file/four]
```

Validate and start it in one terminal. The receiver listens only on loopback:

```bash
otelcol-contrib --version
otelcol-contrib validate --config=collector.yaml
otelcol-contrib --config=collector.yaml
```

After the Collector reports that it is ready, save and run this `send.py` from another terminal in the same directory. The hash mirrors this release solely to generate a deterministic test; do not make application routing depend on it. Separate resource groups preserve the intended per-shard arrival order.

```python
import json
from pathlib import Path
from urllib.request import Request, build_opener, ProxyHandler

# Mirror 0.166.0 traceIDToShard only to construct this test.
def shard(trace_id):
    raw = bytes.fromhex(trace_id)
    h = int.from_bytes(raw[:8], "little") ^ int.from_bytes(raw[8:], "little")
    mask = (1 << 64) - 1
    h = ((h ^ (h >> 30)) * 0xbf58476d1ce4e5b9) & mask
    h = ((h ^ (h >> 27)) * 0x94d049bb133111eb) & mask
    return (h ^ (h >> 31)) % 4

groups = [[] for _ in range(4)]
for i in range(1, 10000):
    tid = f"{i:032x}"
    bucket = groups[shard(tid)]
    if len(bucket) < 3: bucket.append(tid)
    if all(len(g) == 3 for g in groups): break
assert all(len(g) == 3 for g in groups)
trace_ids = groups[0] + [g[0] for g in groups[1:]]
doc = {"resourceSpans": []}
for number, tid in enumerate(trace_ids):
    spans = []
    for child in (False, True):
        span = {
            "traceId": tid, "spanId": f"{2 * number + 1 + child:016x}",
            "name": "child" if child else "root", "kind": 1,
            "startTimeUnixNano": "1806580800000000000",
            "endTimeUnixNano": "1806580800010000000", "flags": 1,
            "attributes": [{"key": "fixture.child", "value": {"boolValue": child}}],
            "status": {}
        }
        if child: span["parentSpanId"] = f"{2 * number + 1:016x}"
        spans.append(span)
    # One resource group per trace preserves the arrival order within a shard.
    doc["resourceSpans"].append({
        "resource": {"attributes": [{"key": "service.name", "value": {"stringValue": "shard-lab"}}]},
        "scopeSpans": [{"scope": {"name": "shard-fixture", "version": "1"}, "spans": spans}]
    })
Path("input.json").write_text(json.dumps(doc))
Path("expected.json").write_text(json.dumps({"evicted": trace_ids[0], "shards": groups}))
request = Request("http://127.0.0.1:26024/v1/traces", data=json.dumps(doc).encode(),
                  headers={"Content-Type": "application/json"})
with build_opener(ProxyHandler({})).open(request, timeout=10) as response:
    assert response.status == 200
    body = json.load(response)
    assert not body.get("partialSuccess", {}).get("rejectedSpans", 0)
print("Sent six traces: three to shard 0 and one to each other shard")
```

Save `verify.py`. It compares every surviving span together with its resource and scope, preserving OTLP attribute types and rejecting duplicate identities. Only grouping and attribute order are normalized.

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
                    result[key] = normalize([
                        {k: v for k, v in resource.items() if k != "scopeSpans"},
                        {k: v for k, v in scope.items() if k != "spans"}, span])
    return result

def load(name): return [json.loads(line) for line in Path(name).read_text().splitlines()]
source = index([json.loads(Path("input.json").read_text())])
evicted = json.loads(Path("expected.json").read_text())["evicted"]
single, four = index(load("single.jsonl")), index(load("four.jsonl"))
assert single == source and len(single) == 12
assert four == {k: v for k, v in source.items() if k[0] != evicted}
assert len(four) == 10
print("PASS: one shard kept 6 traces; four shards kept 5; all surviving fields unchanged")
```

Run the sender once, allow the three-second decision timer and file flush to finish, and verify **while the Collector is still running**:

```bash
python3 send.py
sleep 7
python3 verify.py
```

In the tested run, the single-shard pipeline exported six traces and twelve spans. The four-shard pipeline exported five traces and ten spans, with exactly the first shard-0 trace absent. All surviving fields were unchanged. `drop_pending_traces_on_shutdown: true` also prevents shutdown from supplying a misleading successful result for pending traces. Stop the Collector with Ctrl-C after verification; use another fresh directory for a rerun.

## Apply the numbers to your deployment

Live trace slots and decision caches serve different purposes. Caches retain trace IDs and decisions after span data is released; they are LRU capacities, not retention durations. A hot shard can churn through its decision cache while other caches have free space. The [cache documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/README.md#late-arriving-spans) explains why that matters for late arrivals.

Nor is `num_traces` a RAM limit. Trace sizes vary, and caches, queued input, batchers, and additional event loops consume memory. The shared `otelcol_processor_tail_sampling_sampling_traces_on_memory` gauge reports a processor-wide count; it does not turn separate shard capacities into a shared pool. Verify memory and eviction behavior under your own workload rather than assuming constant bytes per slot. See the [shared-counter implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/sharded_processor.go#L37-L44).

Shards live inside one processor instance. Adding Collector replicas creates additional independent capacities and buckets; it does not divide these settings across the fleet. Continue routing all spans of a trace to the same Collector instance, as required by the [tail sampler's scaling guidance](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/README.md#scaling-collectors-with-the-tail-sampling-processor).

Finally, 0.166.0 rejects `num_shards` above 256 and rejects `num_shards > 1` together with `tail_storage`. Both validation failures were checked locally. The [configuration validator](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/config.go#L404) is authoritative for these restrictions. The test above establishes allocation and eviction behavior on a small fixture; it is not a throughput benchmark or evidence that four shards is the right production setting.
