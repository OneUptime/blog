# Extract Histogram Averages with OTTL and Keep the Distribution

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, OTTL, Observability, Troubleshooting

Description: Append average Gauges from OpenTelemetry histograms with OTTL, preserve the original distribution, and verify naming, metadata, and missing-sum behavior.

A dashboard may need average request duration while your latency investigations still need histogram buckets. OTTL can emit both: `extract_avg_metric(".mean")` appends a Gauge calculated from each eligible source point's sum and count, leaving the histogram in place.

The function was added in **Collector Contrib 0.162.0**. This guide uses **0.166.0**, with a local regression test that compares the original histograms and the new Gauge points. The [release changelog](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/CHANGELOG.md) records the implementation of [issue 49238](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49238).

## Understand the Added Metric

For a point with sum 2 seconds and count 4, the derived value is 0.5 seconds. Each attribute set gets its own result; this operation does not combine separate series.

```mermaid
flowchart LR
    H[Source histogram point] --> O[Original histogram remains unchanged]
    H --> S{Sum present and count positive?}
    S -->|Yes| M[Divide sum by count]
    M --> G[Append point to a new Gauge]
    S -->|No| K[Skip this average point]
    O --> E[Export distribution and available averages]
    G --> E
```

The [function reference](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md#extract_avg_metric) and [released implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/internal/metrics/func_extract_avg_metric.go) establish these boundaries:

| Detail | Result in 0.166.0 |
|---|---|
| Supported source types | Histogram, ExponentialHistogram, and Summary |
| Name | Original name plus suffix; default suffix is `_avg` |
| Output type | Gauge containing double-valued points |
| Metric description and unit | Copied; resource and scope remain the same |
| Point metadata | Attributes, start timestamp, and timestamp copied |
| Buckets, exemplars, and flags | Stay on the original; not copied to the Gauge |
| Histogram point with zero count or absent sum | No derived point |
| All points skipped | No new metric appended |

Summary uses count greater than zero; its sum field is required. Calling the function on a Gauge or Sum produces an execution error. The recipe below selects only the two histogram types.

## Guard the Source and Reserve the Output Name

Create a fresh scratch directory and save this as `collector.yaml`. The example selects three fixture metric names from one service and instrumentation scope. Adapt those selectors to your own instrumentation before deployment.

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:25318

processors:
  transform/mean:
    error_mode: propagate
    metric_statements:
      - context: metric
        statements:
          - extract_avg_metric(".mean") where scope.name == "demo.histograms" and resource.attributes["service.name"] == "checkout" and (metric.name == "demo.request.duration" or metric.name == "demo.queue.duration" or metric.name == "demo.idle.duration") and (metric.type == METRIC_DATA_TYPE_HISTOGRAM or metric.type == METRIC_DATA_TYPE_EXPONENTIAL_HISTOGRAM)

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
      processors: [transform/mean]
      exporters: [file]
```

The resulting names are `demo.request.duration.mean` and `demo.queue.duration.mean`. Reserve those names in the selected resource and scope: the function does not check whether an output metric already exists.

The type guard matters because appended metrics are also visited by the statement group. The [metric traversal](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/internal/common/metrics.go) uses the growing metric list. A local control confirmed that an appended Gauge reached a statement placed before extraction in the group.

```mermaid
flowchart TD
    A[Visit original histogram] --> B[Source name and type match]
    B --> C[Append average Gauge]
    C --> D[Later visit appended Gauge in the same group]
    D --> E[Source guard excludes Gauge]
    E --> F[Keep both metrics]
```

Run extraction once for each source metric. A second extraction statement or another processor applying the same operation to that source can append another metric with the same name. In local controls, both repeated extraction and a preexisting output name produced duplicates. The guard protects generated Gauges from extraction; it does not make repeated extraction idempotent.

## Keep the Mean's Time Window Straight

The [metrics data model](https://opentelemetry.io/docs/specs/otel/metrics/data-model/#histogram) distinguishes delta and cumulative histograms. The derived Gauge is the mean of the observations represented by its source point. A cumulative source therefore produces a mean over its accumulation interval, not automatically over the latest scrape or dashboard window. The Gauge itself has no aggregation-temporality field.

When combining non-overlapping populations measured in the same unit over the same interval, calculate:

```text
combined mean = sum of source sums / sum of source counts
```

For example, one series with sum 10 and count 1 has mean 10. Another with sum 99 and count 99 has mean 1. Their combined mean is 109 / 100 = 1.09, not the unweighted average 5.5. Keep the original sum and count available for such calculations, and keep buckets for distribution and percentile queries. The derived Gauge alone cannot reconstruct them.

Use recorded points with finite sums as the input contract. Extraction is not a data-quality validator: 0.166.0 controls passed NaN and infinities through to derived values, and a deliberately inconsistent point carrying `NoRecordedValue` still produced a Gauge point without that flag. A successful transformation does not establish that those inputs are meaningful or that a backend will accept them. Check producer quality separately rather than treating a missing observation as zero.

## Verify the Original and the Derived Points

Save the following as `send.py`. It sends multiple explicit-histogram points, an exponential histogram, an all-skipped histogram, a nonmatching Gauge, and the same histogram in a different scope. The original includes typed attributes and an exemplar so the comparison checks more than just sum and count.

```python
import copy
import json
from pathlib import Path
from urllib.request import Request, ProxyHandler, build_opener

START, END = "1796126400000000000", "1796126460000000000"
def point(case, count, total=None):
    result = {"attributes": [{"key": "case", "value": {"stringValue": case}},
                              {"key": "attempt", "value": {"intValue": "1"}}],
              "startTimeUnixNano": START, "timeUnixNano": END, "count": str(count)}
    if total is not None:
        result["sum"] = total
    return result

def explicit(case, count, total, buckets):
    return dict(point(case, count, total), explicitBounds=[0.25, 0.75], bucketCounts=buckets)

hist = [explicit("fast", 4, 2.0, ["1", "2", "1"]),
        explicit("slow", 2, 3.0, ["0", "1", "1"]),
        explicit("zero", 0, 0.0, ["0", "0", "0"]),
        explicit("missing_sum", 2, None, ["1", "1", "0"])]
hist[0].update({"min": 0.1, "max": 1.0, "exemplars": [{
    "timeUnixNano": END, "asDouble": 0.4,
    "traceId": "11111111111111111111111111111111", "spanId": "1111111111111111"}]})
expo = [dict(point("queue", 3, 6.0), positive={"bucketCounts": ["3"]}),
        point("zero", 0, 0.0),
        dict(point("missing_sum", 1), positive={"bucketCounts": ["1"]})]
for p in expo:
    p.setdefault("positive", {})
    p.setdefault("negative", {})
metrics = [
    {"name": "demo.request.duration", "description": "Request duration", "unit": "s",
     "histogram": {"aggregationTemporality": 1, "dataPoints": hist}},
    {"name": "demo.queue.duration", "description": "Queue duration", "unit": "s",
     "exponentialHistogram": {"aggregationTemporality": 2, "dataPoints": expo}},
    {"name": "demo.idle.duration", "unit": "s",
     "histogram": {"aggregationTemporality": 1, "dataPoints": copy.deepcopy(hist[2:])}},
    {"name": "demo.active", "gauge": {"dataPoints": [{"timeUnixNano": END, "asInt": "7"}]}},
]
resource = {"attributes": [{"key": "service.name", "value": {"stringValue": "checkout"}}]}
scopes = [{"scope": {"name": "demo.histograms", "version": "1.0"}, "metrics": metrics},
          {"scope": {"name": "other.library"}, "metrics": [copy.deepcopy(metrics[0])]}]
payload = {"resourceMetrics": [{"resource": resource, "scopeMetrics": scopes}]}
Path("inputs.json").write_text(json.dumps(payload))
request = Request("http://127.0.0.1:25318/v1/metrics", json.dumps(payload).encode(),
                  {"Content-Type": "application/json"})
with build_opener(ProxyHandler({})).open(request, timeout=10) as response:
    assert response.status == 200
    response.read()
print("Sent explicit and exponential histograms, skipped-point cases, and a nonmatching scope")
```

Run the pinned Contrib binary in the scratch directory:

```bash
otelcol-contrib --version
otelcol-contrib validate --config=collector.yaml
otelcol-contrib --config=collector.yaml
```

After the Collector reports that it is ready, use a second terminal in the same directory:

```bash
python3 send.py
```

Stop that Collector with Ctrl-C and wait for shutdown to finish so the file exporter closes its output. Save the following as `verify.py`, then run it. Use a fresh directory for every repeat; an old `out.jsonl` would mix runs.

```python
import copy
import json
from pathlib import Path

def normalize(metric):
    metric = copy.deepcopy(metric)
    # ProtoJSON may omit a scalar count's zero default. Optional sum stays distinct.
    for kind in ("histogram", "exponentialHistogram"):
        for point in metric.get(kind, {}).get("dataPoints", []):
            point.setdefault("count", "0")
    return metric

def by_name(metrics):
    names = [metric["name"] for metric in metrics]
    assert len(names) == len(set(names)), "Duplicate metric name in fixture scope"
    return {metric["name"]: normalize(metric) for metric in metrics}

source = json.loads(Path("inputs.json").read_text())["resourceMetrics"][0]
outputs = [resource for line in Path("out.jsonl").read_text().splitlines()
           for resource in json.loads(line)["resourceMetrics"]]
assert len(outputs) == 1
out = outputs[0]
assert out["resource"] == source["resource"]
assert len(out["scopeMetrics"]) == len(source["scopeMetrics"])
for original_scope, output_scope in zip(source["scopeMetrics"], out["scopeMetrics"]):
    assert output_scope["scope"] == original_scope["scope"]
    original, actual = by_name(original_scope["metrics"]), by_name(output_scope["metrics"])
    assert all(actual[name] == metric for name, metric in original.items()), "Original metric changed"
    if original_scope["scope"]["name"] != "demo.histograms":
        assert actual == original
        continue
    assert actual.keys() == original.keys() | {"demo.request.duration.mean", "demo.queue.duration.mean"}
    for name, kind, values in [("demo.request.duration", "histogram", [0.5, 1.5]),
                               ("demo.queue.duration", "exponentialHistogram", [2.0])]:
        base = original[name]
        points = base[kind]["dataPoints"][:len(values)]
        expected_points = [dict(attributes=point["attributes"],
                                startTimeUnixNano=point["startTimeUnixNano"],
                                timeUnixNano=point["timeUnixNano"], asDouble=value)
                           for point, value in zip(points, values)]
        assert actual[name + ".mean"] == {
            "name": name + ".mean", "description": base["description"], "unit": base["unit"],
            "gauge": {"dataPoints": expected_points}}, actual[name + ".mean"]
print("PASS: original distributions unchanged; three exact Gauge points added; invalid averages omitted")
```

```bash
python3 verify.py
```

The comparison tolerates only omission of the scalar zero count's ProtoJSON default. The sender makes empty exponential bucket objects explicit. Original metric fields, typed attribute values, exemplars, timestamps, and distribution data must otherwise match. Derived points must use `asDouble`, retain the correct attributes and times, and contain the expected value for that exact point.

On Contrib 0.166.0, this fixture preserved all original metrics and added exactly three Gauge points: 0.5, 1.5, and 2.0. No average appeared for zero-count or missing-sum points, and the all-skipped metric produced no new metric. Negative controls that changed an original bucket or swapped averages between attribute sets both failed the verifier. These are local Collector and file-export checks; they do not establish how a particular backend stores or displays the additional Gauges.
