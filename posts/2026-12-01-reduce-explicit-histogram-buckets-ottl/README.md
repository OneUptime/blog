# Reduce Explicit Histogram Buckets with OTTL for Backend Limits

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, OTTL, Observability, Troubleshooting

Description: Cap explicit histogram buckets with OTTL, understand uniform coarsening, and verify preserved counts, metadata, and backend compatibility.

When a backend rejects explicit histograms with too many buckets, the Collector can merge adjacent buckets before export. The released OTTL API is:

```text
merge_histogram_buckets(20, method="limit_buckets")
```

Use it in **datapoint context**. Omitting `method` selects boundary removal instead: `merge_histogram_buckets(20)` removes a boundary near the value 20; it does not request a twenty-bucket cap.

This guide tests **Collector Contrib 0.166.0**. The `limit_buckets` method shipped in 0.154.0, and its compaction strategy was improved in 0.155.0. The [changelog](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/CHANGELOG.md) records both changes. [Issue 48527](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/48527) is closed; the proposed `limit_histogram_buckets` name was not the released API.

## Count Buckets, Including the Overflow Bucket

For a histogram containing bucket data, `N` explicit bounds require `N + 1` bucket counts. The final bucket has an implicit upper boundary of positive infinity. Therefore, a limit of twenty buckets permits at most nineteen explicit bounds. Confirm whether your backend's documented limit counts buckets or finite boundaries.

OTLP buckets contain individual interval counts, not the cumulative `le` counts of Prometheus classic histogram exposition. Their sum must equal the point's total count. Finite upper boundaries are inclusive: bounds `[4, 32]` describe `(-Inf, 4]`, `(4, 32]`, and `(32, +Inf)`. These rules come from the [OTLP histogram definition](https://github.com/open-telemetry/opentelemetry-proto/blob/main/opentelemetry/proto/metrics/v1/metrics.proto).

The limit is a count of buckets, independent of the metric's measurement unit. The example below uses milliseconds.

## Understand Which Boundaries Survive

The [released function](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md#merge_histogram_buckets) makes one uniform compaction pass. For `B` source buckets and cap `L`, it groups adjacent buckets in chunks of `ceil(B / L)`, retaining a partial final group.

With seven buckets and cap three, the group size is three:

```mermaid
flowchart LR
    A[First three counts: 1 + 2 + 3] --> D[Count 6, upper bound 4 ms]
    B[Next three counts: 4 + 5 + 6] --> E[Count 15, upper bound 32 ms]
    C[Final overflow count: 7] --> F[Count 7, implicit positive infinity]
```

The transformation adds integer counts; it does not interpolate measurements. Bucket widths and populations do not influence the grouping. Four buckets capped at three become two groups of two, so the result can have fewer buckets than the cap.

The [0.166.0 implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/internal/metrics/func_merge_histogram_buckets.go) changes only the two distribution arrays:

| Field | Effect |
|---|---|
| Explicit bounds | Keeps a subset of original boundaries |
| Bucket counts | Adds adjacent counts into the corresponding wider intervals |
| Total count, sum, min, max | Unchanged, including optional-field absence |
| Attributes, timestamps, flags, exemplars | Unchanged |
| Metric name, unit, description, temporality | Unchanged |

This modifies each selected point in place. It does not retain a second copy of the original distribution or combine separate series. Coarser buckets lose detail that percentile estimates and threshold queries may need. An SLO boundary can disappear, even though total count and sum remain correct.

If exact boundaries are important, configure a common layout at the producer, or deliberately remove known unwanted boundaries. A bucket cap does not standardize different incoming layouts. Check quantile behavior and backend acceptance with representative traffic before applying the rule to every exporter.

## Apply a Narrowly Scoped Rule

Create a fresh scratch directory and save this as `collector.yaml`. Three buckets makes the local test easy to inspect; replace that cap with your verified backend limit. The selectors restrict the change to one metric, service, and instrumentation scope.

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:25418

processors:
  transform/bucket_cap:
    error_mode: propagate
    metric_statements:
      - context: datapoint
        statements:
          - merge_histogram_buckets(3, method="limit_buckets") where metric.name == "demo.request.duration" and metric.type == METRIC_DATA_TYPE_HISTOGRAM and scope.name == "demo.histograms" and resource.attributes["service.name"] == "checkout"

exporters:
  file:
    path: ./out.jsonl
    flush_interval: 100ms

service:
  telemetry:
    metrics:
      level: none
  pipelines:
    metrics:
      receivers: [otlp]
      processors: [transform/bucket_cap]
      exporters: [file]
```

Explicit histograms already within the cap remain unchanged. Other metric types, including exponential histograms, are no-ops for this function; the type guard also makes the configuration's intended scope clear.

## Treat Shape Validation as a Separate Check

A literal cap for `limit_buckets` must be a positive integer. Zero and fractional literals failed configuration validation in the tested binary. However, malformed data does not necessarily raise an execution error:

```mermaid
flowchart TD
    A[Incoming explicit histogram point] --> B{Valid shape and above cap?}
    B -->|Yes| C[Merge adjacent groups]
    B -->|No| D[Leave point unchanged]
    C --> E[Inspect exported shape and count invariant]
    D --> E
    E --> F{Meets backend contract?}
    F -->|Yes| G[Check distribution usefulness and deploy]
    F -->|No| H[Fix producer data or routing policy]
```

In 0.166.0, mismatched array lengths and unordered bounds are silently left unchanged. Such a point can still exceed the backend limit. Points without distribution arrays also pass through. A zero total count with populated, valid bucket arrays can still be compacted. The function does not check or repair an inconsistent total count: a control with bucket counts totaling 28 and `count=100` retained that inconsistency after merging.

Consequently, `error_mode: propagate` does not turn those no-op cases into validation failures. Inspect actual exported points; HTTP success alone does not establish a valid histogram or backend acceptance.

## Test the Exported Distribution

Save this as `send.py`. It sends seven-bucket, four-bucket, already-within-cap, and absent-statistics cases. A second scope provides a control that must remain unchanged.

```python
import copy
import json
from pathlib import Path
from urllib.request import Request, ProxyHandler, build_opener

START, END = "1796126400000000000", "1796126460000000000"
def point(case, bounds, counts, total=None):
    p = {"attributes": [{"key": "case", "value": {"stringValue": case}},
                         {"key": "attempt", "value": {"intValue": "1"}}],
         "startTimeUnixNano": START, "timeUnixNano": END,
         "count": str(sum(counts)), "explicitBounds": bounds,
         "bucketCounts": [str(n) for n in counts]}
    if total is not None:
        p["sum"] = total
    return p

points = [point("seven", [1, 2, 4, 8, 16, 32], [1, 2, 3, 4, 5, 6, 7], 769.0),
          point("four", [1, 2, 4], [1, 2, 3, 4], 49.0),
          point("within", [2, 4], [2, 3, 1], 24.0),
          point("optional_absent", [1, 2, 4, 8, 16, 32], [1, 2, 3, 4, 5, 6, 7])]
points[0].update({"min": 1.0, "max": 64.0, "exemplars": [{
    "timeUnixNano": END, "asDouble": 8.0,
    "traceId": "11111111111111111111111111111111", "spanId": "1111111111111111"}]})
metric = {"name": "demo.request.duration", "description": "Request duration", "unit": "ms",
          "histogram": {"aggregationTemporality": 1, "dataPoints": points}}
scopes = [{"scope": {"name": "demo.histograms"}, "metrics": [metric]},
          {"scope": {"name": "other.library"}, "metrics": [copy.deepcopy(metric)]}]
payload = {"resourceMetrics": [{"resource": {"attributes": [
    {"key": "service.name", "value": {"stringValue": "checkout"}}]}, "scopeMetrics": scopes}]}
Path("inputs.json").write_text(json.dumps(payload))
request = Request("http://127.0.0.1:25418/v1/metrics", json.dumps(payload).encode(),
                  {"Content-Type": "application/json"})
with build_opener(ProxyHandler({})).open(request, timeout=10) as response:
    assert response.status == 200
    response.read()
print("Sent four histogram cases and a nonmatching scope")
```

Run the pinned Contrib binary from the scratch directory:

```bash
otelcol-contrib --version
otelcol-contrib validate --config=collector.yaml
otelcol-contrib --config=collector.yaml
```

After the Collector reports that it is ready, run the sender in another terminal in the same directory:

```bash
python3 send.py
```

Stop this Collector with Ctrl-C and wait for shutdown to finish, allowing the file exporter to close its output. Save the following as `verify.py`:

```python
import copy
import json
from pathlib import Path

source = json.loads(Path("inputs.json").read_text())
expected = copy.deepcopy(source)
points = expected["resourceMetrics"][0]["scopeMetrics"][0]["metrics"][0]["histogram"]["dataPoints"]
shapes = [([4, 32], [6, 15, 7]), ([2], [3, 7]),
          ([2, 4], [2, 3, 1]), ([4, 32], [6, 15, 7])]
for point, (bounds, counts) in zip(points, shapes):
    point["explicitBounds"] = bounds
    point["bucketCounts"] = [str(n) for n in counts]

outputs = [json.loads(line) for line in Path("out.jsonl").read_text().splitlines()]
assert outputs == [expected], "Unexpected shape, metadata, point order, or extra output"
for point in outputs[0]["resourceMetrics"][0]["scopeMetrics"][0]["metrics"][0]["histogram"]["dataPoints"]:
    counts, bounds = point["bucketCounts"], point["explicitBounds"]
    assert len(counts) <= 3
    assert len(counts) == len(bounds) + 1
    assert sum(map(int, counts)) == int(point["count"])
    assert all(a < b for a, b in zip(bounds, bounds[1:]))
print("PASS: exact coarsened buckets; counts and metadata preserved; other scope unchanged")
```

```bash
python3 verify.py
```

The verifier compares the entire exported payload with the input plus only the expected array changes. It checks the exact retained boundaries, typed attributes, optional statistics, exemplars, timestamps, and untouched scope, then checks the cap and count invariant. Use a fresh directory for each run so previous file-export output cannot mix with the new test.

This fixture passed on Contrib 0.166.0. Separate controls confirmed cumulative temporality and flags were preserved, a cap of one collapsed all counts into a single unbounded bucket, and malformed shapes remained unchanged. Negative controls that changed the total count, substituted a wrong retained boundary, or removed an exemplar all failed the verifier. These local checks establish the tested Collector behavior; validate the resulting distributions against your actual backend and queries before rollout.
