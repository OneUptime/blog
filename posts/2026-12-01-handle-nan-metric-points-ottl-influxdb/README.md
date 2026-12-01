# Handle NaN Metric Points with OTTL Before InfluxDB Export

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, OTTL, InfluxDB, Data Quality

Description: Filter NaN and infinite scalar metric points with OTTL before InfluxDB export, preserve finite values, and verify the actual line protocol output.

A metric can legitimately report `NaN` when a measurement is unavailable or a calculation has no result. Replacing it with zero invents a measurement. Sending it unchanged to the wrong destination can also interrupt delivery of valid neighboring points.

This walkthrough uses **OpenTelemetry Collector Contrib 0.166.0** to drop nonfinite Gauge and Sum points before the InfluxDB exporter. It preserves the remaining points and tests both their OTLP representation and the emitted line protocol. The policy deliberately creates gaps; it does not recover missing measurements.

## Find the Failure Before Changing the Data

The pinned exporter uses a [line-protocol encoder](https://github.com/influxdata/line-protocol/blob/v2.2.1/lineprotocol/value.go) that rejects NaN and positive or negative infinity as numeric field values. Its [writer](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/influxdbexporter/writer.go) skips fields it cannot encode. If that leaves a point without any fields, ending the line produces an error.

In a local unfiltered test, a finite gauge followed by NaN and another finite gauge produced this error, with **zero HTTP writes** reaching the capture server:

```text
failed to encode point: encoding point 1: timestamp must be added after adding at least one field
```

```mermaid
flowchart LR
    A[Finite point] --> B[Buffered line]
    B --> C[NaN point has no encodable fields]
    C --> D[Permanent encoding error]
    D --> E[Current buffer discarded]
    D --> F[Later points not converted]
```

That is a specific small-batch result, not an atomicity guarantee. Large payloads can flush earlier chunks before encountering a bad point. A point with another valid field, such as the start timestamp added by this schema, can also behave differently. Check the conversion error and received payload instead of assuming every NaN always rejects an entire batch.

## Filter Points, Not Entire Gauge Metrics

NaN has a useful property: it is unequal to itself. The pinned [OTTL comparison implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/compare.go) preserves that floating-point behavior. Therefore:

```text
datapoint.value_double != datapoint.value_double
```

detects a NaN numeric value. Comparing the value with the text `"NaN"` does not perform the same test. Infinity equals itself, so this recipe adds explicit comparisons using the released [`Double` converter](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#double).

| Scalar point | Policy |
|---|---|
| Finite double, including zero or a negative value | Keep unchanged |
| Integer | Keep its integer representation |
| NaN | Drop the point |
| Positive or negative infinity | Drop the point |
| Histogram or Summary | Outside this rule's scope |

The [filter processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/filterprocessor/README.md) drops telemetry when a condition is **true**. Separate conditions are ORed. A standalone condition selecting all Gauge metrics would discard them before a more selective datapoint condition helps. Keep the type guard and value test together, and explicitly select the datapoint context.

```mermaid
flowchart TD
    A[Received metric point] --> B{Gauge or Sum?}
    B -->|No| C[Leave to a separate metric policy]
    B -->|Yes| D{NaN or infinity?}
    D -->|Yes| E[Drop this point]
    D -->|No| F[Keep value, attributes and timestamps]
    C --> G[InfluxDB exporter]
    F --> G
    E --> H[Metric disappears only if no points remain]
```

## Configure a Local Verification Pipeline

Create a fresh scratch directory. Save this as `collector.yaml` and use the Contrib 0.166.0 binary. The local endpoint below is a capture server, not a database. Queuing and retries are disabled only to make this test's outcome directly observable.

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:24618

processors:
  filter/nonfinite:
    error_mode: propagate
    metric_conditions:
      - context: datapoint
        conditions:
          - >-
            (metric.type == METRIC_DATA_TYPE_GAUGE or metric.type == METRIC_DATA_TYPE_SUM)
            and (datapoint.value_double != datapoint.value_double
              or datapoint.value_double == Double("Inf")
              or datapoint.value_double == Double("-Inf"))

exporters:
  file:
    path: ./metrics.jsonl
  influxdb:
    endpoint: http://127.0.0.1:24686
    org: lab
    bucket: lab
    metrics_schema: telegraf-prometheus-v1
    sending_queue:
      enabled: false
    retry_on_failure:
      enabled: false

service:
  telemetry:
    metrics:
      level: none
  pipelines:
    metrics:
      receivers: [otlp]
      processors: [filter/nonfinite]
      exporters: [file, influxdb]
```

`error_mode: propagate` makes a condition evaluation error fail the payload instead of letting an unfiltered point continue. That can itself lose telemetry, so validate the exact configuration and inputs before deployment. It is an explicit choice for this narrow rule, not a recommendation to change every filter's error policy.

Save the following as `capture.py`. It records each request before acknowledging it; it does not validate or persist data like InfluxDB.

```python
from http.server import BaseHTTPRequestHandler, HTTPServer
import json

class Capture(BaseHTTPRequestHandler):
    def do_POST(self):
        body = self.rfile.read(int(self.headers["Content-Length"])).decode()
        with open("capture.jsonl", "a", encoding="utf-8") as output:
            output.write(json.dumps({"path": self.path, "body": body}) + "\n")
        self.send_response(204)
        self.end_headers()

    def log_message(self, *args):
        pass

HTTPServer(("127.0.0.1", 24686), Capture).serve_forever()
```

In one terminal, start the capture server:

```bash
python3 capture.py
```

In another terminal in the same directory, validate and start the Collector:

```bash
otelcol-contrib validate --config=collector.yaml
NO_PROXY='*' no_proxy='*' otelcol-contrib --config=collector.yaml
```

## Send Special Values and Verify the Survivors

OTLP JSON follows [ProtoJSON's floating-point encoding](https://protobuf.dev/programming-guides/json/): `"NaN"`, `"Infinity"`, and `"-Infinity"` are valid representations inside `asDouble`. They are still numeric data points. Bare, unquoted NaN is not valid JSON.

Save this as `send.py`, then run it after the Collector starts:

```python
import json
from pathlib import Path
from urllib.request import Request, ProxyHandler, build_opener

stamp = 1796126400000000000
start = stamp - 10000000000

def point(case, value, integer=False, offset=0, counter=False):
    result = {
        "attributes": [{"key": "case", "value": {"stringValue": case}}],
        "timeUnixNano": str(stamp + offset),
        "asInt" if integer else "asDouble": str(value) if integer else value,
    }
    if counter:
        result["startTimeUnixNano"] = str(start)
    return result

metrics = [
    {"name": "lab_gauge", "gauge": {"dataPoints": [
        point("before", 1.25), point("nan", "NaN"), point("after", 2.5),
        point("zero", 0.0), point("integer", 7, integer=True),
        point("posinf", "Infinity"), point("neginf", "-Infinity"),
    ]}},
    {"name": "lab_counter", "sum": {
        "aggregationTemporality": 2, "isMonotonic": True, "dataPoints": [
            point("counter", 100, integer=True, counter=True),
            point("counter", "NaN", offset=1, counter=True),
            point("counter", 105, integer=True, offset=2, counter=True),
        ],
    }},
    {"name": "all_nan", "gauge": {"dataPoints": [point("allnan", "NaN")]}},
]
payload = {"resourceMetrics": [{"scopeMetrics": [{"metrics": metrics}]}]}
body = json.dumps(payload, allow_nan=False).encode()
Path("input.json").write_bytes(body)
request = Request("http://127.0.0.1:24618/v1/metrics", body,
                  {"Content-Type": "application/json"})
with build_opener(ProxyHandler({})).open(request, timeout=10) as response:
    print("OTLP response:", response.status, response.read().decode())
```

```bash
python3 send.py
```

After the response, stop **this Collector process** gracefully with Ctrl-C and wait for it to exit so the file exporter flushes. Save this as `verify.py` and run it in the same directory:

```python
import copy
import json
from pathlib import Path

def metrics(payload):
    return [metric for resource in payload["resourceMetrics"]
            for scope in resource["scopeMetrics"] for metric in scope["metrics"]]

expected = copy.deepcopy(metrics(json.loads(Path("input.json").read_text())))
for metric in expected:
    data = metric.get("gauge", metric.get("sum"))
    # Only this fixture encodes its three special double values as strings.
    data["dataPoints"] = [point for point in data["dataPoints"]
                          if not isinstance(point.get("asDouble"), str)]
expected = [metric for metric in expected
            if metric.get("gauge", metric.get("sum"))["dataPoints"]]
actual = [metric for line in Path("metrics.jsonl").read_text().splitlines()
          for metric in metrics(json.loads(line))]
assert actual == expected, (actual, expected)

writes = [json.loads(line) for line in Path("capture.jsonl").read_text().splitlines()]
assert all(write["path"].startswith("/api/v2/write?") for write in writes)
lines = [line for write in writes for line in write["body"].splitlines()]
# This fixture has no escaped spaces or commas in its names or tags.
observed = {}
for line in lines:
    series, fields, timestamp = line.split(" ")
    key = (series, timestamp)
    assert key not in observed, ("duplicate point", key)
    observed[key] = dict(field.split("=", 1) for field in fields.split(","))
stamp = 1796126400000000000
start = str(stamp - 10000000000) + "i"
expected_lines = {
    ("lab_gauge,case=before", str(stamp)): {"gauge": "1.25"},
    ("lab_gauge,case=after", str(stamp)): {"gauge": "2.5"},
    ("lab_gauge,case=zero", str(stamp)): {"gauge": "0"},
    ("lab_gauge,case=integer", str(stamp)): {"gauge": "7i"},
    ("lab_counter,case=counter", str(stamp)):
        {"start_time_unix_nano": start, "counter": "100i"},
    ("lab_counter,case=counter", str(stamp + 2)):
        {"start_time_unix_nano": start, "counter": "105i"},
}
assert observed == expected_lines, (observed, expected_lines)
print("PASS: six retained OTLP points and six captured line-protocol points")
```

```bash
python3 verify.py
```

Stop the capture server afterward. Use a new directory for each run so old output cannot satisfy the assertions. The test checks retained values, integer/double fields, attributes, timestamps, and the counter's cumulative/monotonic settings. HTTP success alone would not establish any of those properties. The capture server proves the emitted request, not database indexing or query behavior.

## Keep the Remaining Policy Explicit

A cumulative counter remains a cumulative counter after filtering: the example keeps 100 and 105 without inserting a false reset to zero. Dropping a delta point loses that interval's contribution; filtering cannot reconstruct it. Make missing-data behavior visible in dashboards rather than silently filling gaps with zero.

Prometheus staleness is a separate case. The pinned [Prometheus receiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/receiver/prometheusreceiver/internal/metricfamily.go) recognizes the special stale-NaN representation and creates a point marked `NoRecordedValue` instead of setting an ordinary numeric NaN value. That [flag carries its own meaning](https://opentelemetry.io/docs/specs/otel/metrics/data-model/#data-point-flags). A synthetic empty-value marker survived this filter in an additional local control; the selected exporter schema skipped its empty numeric value. This does not establish handling for every flagged point or reproduce a live Prometheus scrape.

Histogram sums, Summary quantiles, exemplars, and other nonfinite fields need separate decisions. A finite histogram control remained unchanged, but this scalar rule does not make every possible metric exportable. Likewise, an infinity bucket label is not an invalid numeric field value. Preserve that distinction when inspecting line protocol, and verify the selected [InfluxDB schema conversion](https://github.com/influxdata/influxdb-observability/blob/otel2influx%2Fv0.5.12/otel2influx/metrics_telegraf_prometheus_v1.go) independently of what the filter preserves.
