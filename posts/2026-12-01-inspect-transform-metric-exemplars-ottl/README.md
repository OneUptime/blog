# Inspect and Transform Metric Exemplars with OTTL

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, OTTL, Exemplars, Troubleshooting

Description: Use OTTL exemplar context to select filtered attributes while preserving native trace links, measurement values, timestamps, and parent metric data.

A metric label cleanup does not automatically clean its exemplars. Exemplars carry their own observation attributes, value, timestamp, and optional trace context. The Collector's `exemplar` context lets you inspect and edit those fields directly.

For example, this statement keeps two approved observation attributes without rewriting the exemplar's native trace or span ID:

```text
keep_keys(exemplar.filtered_attributes, ["app.operation", "app.retry_count"])
```

This guide uses **Collector Contrib 0.166.0**. The OTTL context package arrived in 0.154.0, but support in the **transform processor** arrived in **0.156.0**. The [release changelog](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/CHANGELOG.md) distinguishes those changes; the earlier [context PR](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/47490) alone is not the operational minimum for this configuration.

## Separate Exemplar Fields from Metric Attributes

In OTLP, `filtered_attributes` holds observation attributes that aggregation filtered out of the metric point. It is a separate map from `datapoint.attributes`. The exemplar's numeric value is the sampled measurement, not the containing histogram's count or sum. Its timestamp records that observation and can differ from the containing datapoint's timestamp. See the [OTLP exemplar definition](https://github.com/open-telemetry/opentelemetry-proto/blob/main/opentelemetry/proto/metrics/v1/metrics.proto).

```mermaid
flowchart TD
    M[Metric] --> P[Datapoint]
    P --> A[Datapoint attributes and aggregate value]
    P --> E[Exemplar]
    E --> F[Filtered observation attributes]
    E --> V[Observed value and timestamp]
    E --> T[Native trace ID and span ID]
    F --> K[Apply attribute allowlist here]
```

A filtered attribute named `trace_id` is just an attribute. It is not `exemplar.trace_id`, and removing that attribute does not clear the native ID. Conversely, adding such an attribute does not populate the native correlation field. Keep native IDs intact when the purpose is attribute cleanup; copying them into ordinary metric attributes can create a separate time series for each trace.

The [context reference](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/ottlexemplar/README.md) exposes these useful paths:

| Path | Meaning and editing implications |
|---|---|
| `exemplar.filtered_attributes` | Mutable observation-attribute map; targeted by this recipe |
| `exemplar.trace_id.string`, `exemplar.span_id.string` | Hexadecimal views of native IDs; writable, so preserve them deliberately |
| `exemplar.trace_id`, `exemplar.span_id` | Typed native IDs, separate from attribute-map entries |
| `exemplar.time_unix_nano`, `exemplar.time` | Observation time as an integer or time value |
| `exemplar.int_value`, `exemplar.double_value` | Integer or double measurement; setters select the corresponding numeric representation |
| `datapoint.*`, `metric.*`, `resource.*`, `scope.*` | Parent fields available for selection and, where supported, modification |

The [field setters](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/internal/ctxexemplar/exemplar.go) confirm that IDs, time, and numeric values are writable. They are not implicitly protected. This example edits only the filtered-attribute map.

## Put the Group in the Metrics Pipeline

Create a fresh scratch directory and save this as `collector.yaml`. The service and scope selectors make ownership explicit; replace them with the producers your policy actually covers.

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:25518

processors:
  transform/exemplar_attributes:
    error_mode: propagate
    metric_statements:
      - context: exemplar
        conditions:
          - resource.attributes["service.name"] == "checkout" and scope.name == "demo.exemplars"
        statements:
          - keep_keys(exemplar.filtered_attributes, ["app.operation", "app.retry_count"])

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
      processors: [transform/exemplar_attributes]
      exporters: [file]
```

This is a key-selection policy, not a complete redaction policy. It does not validate retained values, alter parent attributes, or sanitize unselected scopes. The fixture deliberately includes an unselected scope to prove that boundary.

In 0.166.0, exemplar traversal covers Gauge and Sum number points, Histogram points, and ExponentialHistogram points. Summary points have no exemplar collection to visit. The [processor traversal](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/internal/common/metrics.go) visits each existing exemplar separately:

```mermaid
flowchart LR
    A[Point with two exemplars] --> B[Run exemplar group twice]
    C[Point with one exemplar] --> D[Run exemplar group once]
    E[Point with no exemplars] --> F[Do not run exemplar group]
    B --> G[Edit each selected exemplar map]
    D --> G
```

Put parent-attribute changes that should run once per point in a separate `datapoint` group. Otherwise, a parent edit can run repeatedly for multiple exemplars and never run for an exemplar-free point. A local counter control reproduced exactly that behavior.

There are two configuration traps worth checking against the pinned release. `exemplar` belongs under `metric_statements`, even when it links to a trace. Also, this context does not support enum literals such as `METRIC_DATA_TYPE_HISTOGRAM`; use the name, scope, or resource selectors appropriate to your rule. Both an enum-based guard and an exemplar group under `log_statements` failed validation in the local controls.

## Inspect a Controlled OTLP Fixture

Save this as `send.py`. It includes multiple exemplars on one histogram point, an exemplar-free point, both numeric value representations, a zero-valued exemplar without IDs, and a Summary. All identifiers and email data are synthetic.

```python
import copy
import json
from pathlib import Path
from urllib.request import Request, ProxyHandler, build_opener

START, END = "1796126400000000000", "1796126460000000000"
def attrs(route):
    return [{"key": "http.route", "value": {"stringValue": route}}]

def exemplar(n, value, integer=False):
    return {"timeUnixNano": "1796126450000000000", "traceId": f"{n:032x}",
            "spanId": f"{n:016x}", "asInt" if integer else "asDouble": str(value) if integer else value,
            "filteredAttributes": [
                {"key": "app.operation", "value": {"stringValue": "checkout"}},
                {"key": "user.email", "value": {"stringValue": "fixture@example.invalid"}},
                {"key": "app.retry_count", "value": {"intValue": str(n)}}]}

def point(route, **fields):
    return dict(attributes=attrs(route), startTimeUnixNano=START, timeUnixNano=END, **fields)

histogram = {"name": "demo.request.duration", "description": "Request duration", "unit": "s",
    "histogram": {"aggregationTemporality": 1, "dataPoints": [
        point("/checkout", count="2", sum=1.0, explicitBounds=[0.5], bucketCounts=["1", "1"],
              min=0.3, max=0.7, exemplars=[exemplar(1, 0.3), exemplar(2, 0.7)]),
        point("/health", count="1", sum=0.2, explicitBounds=[0.5], bucketCounts=["1", "0"])]}}
metrics = [histogram,
    {"name": "demo.completed", "unit": "1", "sum": {"aggregationTemporality": 2, "isMonotonic": True,
        "dataPoints": [point("/checkout", asInt="7", exemplars=[exemplar(3, 1, True)])]}},
    {"name": "demo.load", "unit": "1", "gauge": {"dataPoints": [
        point("/checkout", asDouble=0.0, exemplars=[{"timeUnixNano": END, "asDouble": 0.0}])]}},
    {"name": "demo.queue.duration", "unit": "s", "exponentialHistogram": {"aggregationTemporality": 2,
        "dataPoints": [point("/checkout", count="2", sum=3.0,
            positive={"bucketCounts": ["2"]}, negative={}, exemplars=[exemplar(5, 1.5)])]}},
    {"name": "demo.legacy", "summary": {"dataPoints": [point("/checkout", count="2", sum=1.0,
        quantileValues=[{"quantile": 0.5, "value": 0.5}])]}}
]
payload = {"resourceMetrics": [{"resource": {"attributes": [
    {"key": "service.name", "value": {"stringValue": "checkout"}}]}, "scopeMetrics": [
        {"scope": {"name": "demo.exemplars"}, "metrics": metrics},
        {"scope": {"name": "other.library"}, "metrics": [copy.deepcopy(histogram)]}]}]}
Path("inputs.json").write_text(json.dumps(payload))
request = Request("http://127.0.0.1:25518/v1/metrics", json.dumps(payload).encode(),
                  {"Content-Type": "application/json"})
with build_opener(ProxyHandler({})).open(request, timeout=10) as response:
    assert response.status == 200
    response.read()
print("Sent four exemplar-bearing metric types, a Summary, and a nonmatching scope")
```

Run the pinned Contrib binary in that directory:

```bash
otelcol-contrib --version
otelcol-contrib validate --config=collector.yaml
otelcol-contrib --config=collector.yaml
```

After it reports that it is ready, run the sender from a second terminal in the same directory:

```bash
python3 send.py
```

Stop this Collector with Ctrl-C and wait for shutdown so its file exporter closes `out.jsonl`. This fixture sends one request, so you can inspect its captured output without modifying it:

```bash
python3 -m json.tool out.jsonl
```

Look for `filteredAttributes`, `traceId`, `spanId`, `timeUnixNano`, and the `asInt` or `asDouble` field. Numeric zero is a valid observation. Do not infer its active representation by checking which OTTL numeric getter is nonzero: there is no `exemplar.value_type` path in this release. Inspect the decoded OTLP value field instead.

## Verify Correlation and Parent Data Stay Intact

Save this as `verify.py`:

```python
import copy
import json
from pathlib import Path

KINDS = ("gauge", "sum", "histogram", "exponentialHistogram", "summary")
source = json.loads(Path("inputs.json").read_text())
expected = copy.deepcopy(source)
for metric in expected["resourceMetrics"][0]["scopeMetrics"][0]["metrics"]:
    kind = next(k for k in KINDS if k in metric)
    for point in metric[kind]["dataPoints"]:
        for exemplar in point.get("exemplars", []):
            if "filteredAttributes" in exemplar:
                exemplar["filteredAttributes"] = [a for a in exemplar["filteredAttributes"]
                    if a["key"] in {"app.operation", "app.retry_count"}]

def normalize(value):
    if isinstance(value, list):
        return [normalize(item) for item in value]
    if isinstance(value, dict):
        result = {}
        for key, item in value.items():
            if key in {"attributes", "filteredAttributes"}:
                keys = [a["key"] for a in item]
                assert len(keys) == len(set(keys)), "Duplicate attribute keys"
                item = sorted(item, key=lambda a: a["key"])
            result[key] = normalize(item)
        return result
    return value

outputs = [json.loads(line) for line in Path("out.jsonl").read_text().splitlines()]
assert normalize(outputs) == normalize([expected]), "Unexpected exemplar or parent metric change"
for metric in outputs[0]["resourceMetrics"][0]["scopeMetrics"][0]["metrics"]:
    kind = next(k for k in KINDS if k in metric)
    exemplars = [e for p in metric[kind]["dataPoints"] for e in p.get("exemplars", [])]
    for e in exemplars:
        assert ("asInt" in e) != ("asDouble" in e), "Exemplar must retain one numeric value"
    print(metric["name"], "exemplars:", len(exemplars))
print("PASS: only selected filtered attributes changed; values, IDs, times, and parent data preserved")
```

```bash
python3 verify.py
```

The comparison ignores attribute ordering, rejects duplicate attribute keys, and otherwise checks the complete payload. It preserves typed values rather than converting every attribute to text. Only selected `filteredAttributes` entries may differ; parent statistics, temporality, attributes, exemplars' IDs and timestamps, numeric representation, and the unselected scope must match.

The exact fixture passed on Contrib 0.166.0 with five selected exemplars across the four supported metric types. Negative controls that changed a native ID, switched the exemplar value representation, changed a parent sum, or converted an integer attribute into a string all failed the verifier. Repeat in a fresh directory to avoid mixing earlier file output with the next run.

These checks verify Collector processing, not downstream exemplar visibility. Exporters and backends may retain or expose different subsets of exemplars, and a valid trace ID cannot retrieve a trace that was never stored or has expired. Follow the [exemplar delivery troubleshooting guide](https://oneuptime.com/blog/post/2026-11-15-how-to-find-where-prometheus-exemplars-disappear-after-a-collector/view) when the captured output is correct but the dashboard link is missing.
