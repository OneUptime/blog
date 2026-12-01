# Replace StatsD Name Mappings with OTTL Attribute Extraction

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, StatsD, OTTL, Migration

Description: Convert encoded StatsD metric names into stable names and data point attributes with OTTL, preserving measurements and testing unmatched names safely.

A StatsD name such as `shop.checkout.requests.ok` contains two useful dimensions: the shop and the result. When replacing Prometheus `statsd_exporter`, moving the UDP receiver is only part of the migration. You also need to preserve those dimensions in the new metric model.

This tutorial tests the naming transformation with **OpenTelemetry Collector Contrib 0.166.0**. The Collector receives StatsD, extracts named regex groups into data point attributes, then changes the metric name. It does not convert metric types or aggregate the renamed series together.

## Translate the Mapping's Intent

A `statsd_exporter` mapping might look like this:

```yaml
mappings:
  - match: "shop.*.requests.*"
    name: "shop_requests"
    labels:
      shop: "$1"
      result: "$2"
```

The wildcards become labels according to the exporter's [mapping rules](https://github.com/prometheus/statsd_exporter/blob/master/README.md#metric-mapping-and-configuration). In OTTL, use named regex captures and write their results into **data point attributes**. Resource attributes describe the producing entity and are the wrong place for a dimension that varies between measurements.

The example deliberately accepts only shops `checkout` and `billing`, and results `ok` and `error`. This tightens the original wildcard rule; expand the allowlist intentionally if your actual schema permits other values.

```mermaid
flowchart LR
    A[StatsD datagrams] --> B[Receiver aggregation]
    B --> C[Before JSON capture]
    B --> D[Extract shop and result]
    D --> E[Rename the metric]
    E --> F[After JSON capture]
```

The [StatsD receiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/receiver/statsdreceiver/README.md) aggregates before the transform processor runs. Its documented deployment model is a single receiving agent, without horizontal scaling support. This lab verifies name mapping, not full protocol, timer, aggregation, or Prometheus exposition compatibility with `statsd_exporter`.

## Build a Local Before-and-After Capture

Create a fresh scratch directory for each run. Save the following as `collector.yaml` there. It binds only to loopback and writes local files.

```yaml
receivers:
  statsd:
    endpoint: 127.0.0.1:28125
    transport: udp
    aggregation_interval: 1s
    is_monotonic_counter: true

processors:
  transform/name_mapping:
    error_mode: propagate
    metric_statements:
      - context: datapoint
        conditions:
          - metric.type == METRIC_DATA_TYPE_SUM and IsMatch(metric.name, "^shop[.](checkout|billing)[.]requests[.](ok|error)$")
        statements:
          - merge_maps(datapoint.attributes, ExtractPatterns(metric.name, "^shop[.](?P<shop>checkout|billing)[.]requests[.](?P<result>ok|error)$"), "upsert")
      - context: metric
        statements:
          - set(metric.name, "shop_requests") where metric.type == METRIC_DATA_TYPE_SUM and IsMatch(metric.name, "^shop[.](checkout|billing)[.]requests[.](ok|error)$")

exporters:
  file/before:
    path: ./before.jsonl
    flush_interval: 100ms
  file/after:
    path: ./after.jsonl
    flush_interval: 100ms

service:
  telemetry:
    metrics:
      level: none
  pipelines:
    metrics/before:
      receivers: [statsd]
      exporters: [file/before]
    metrics/after:
      receivers: [statsd]
      processors: [transform/name_mapping]
      exporters: [file/after]
```

`ExtractPatterns` returns a map from named captures; `merge_maps` applies it to the existing attributes. The `upsert` strategy makes the encoded name authoritative for `shop` and `result`, while retaining other tags. If incoming tags should win, choose and test a different conflict policy rather than overwriting them accidentally. See the pinned [extraction function](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#extractpatterns) and [map merge semantics](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#merge_maps).

The type guard excludes gauges, even when their names match. The explicit monotonic setting is appropriate for this fixture's positive counters; the receiver's default depends on its feature gate, and your real counters may allow negative changes. The transform itself leaves values, timestamps, units, sum temporality, and monotonicity unchanged.

`error_mode: propagate` makes transformation errors fail processing instead of silently continuing with incomplete mappings. UDP senders receive no error response or retry request. Invalid OTTL still fails configuration validation. Review the [processor's error modes](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md#general-config) before choosing this behavior for production.

## Extract Every Point Before Renaming

A metric's name is shared by all its data points. Renaming it inside the data point group can change the input before subsequent points are examined. The separate metric-context group avoids that dependency.

```mermaid
flowchart TD
    M[Original shared metric name] --> P1[Extract attributes for point 1]
    P1 --> P2[Extract attributes for point 2]
    P2 --> PN[Finish remaining points]
    PN --> R[Metric group renames once]
    R --> O[All points retain their dimensions]
```

The [data point context](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/ottldatapoint/README.md) exposes both the current point and its parent metric. Explicit groups make their different mutation scopes visible. In an additional local OTLP control, one metric contained two points with different `region` tags: both received `shop` and `result` with this ordering.

## Send Valid and Deliberately Unmatched Inputs

From the scratch directory, validate and start the pinned executable:

```bash
otelcol-contrib --version
otelcol-contrib validate --config collector.yaml
otelcol-contrib --config collector.yaml
```

After the Collector reports that it is ready, run this as `send.py` in another terminal:

```python
import socket

lines = [
    "shop.checkout.requests.ok:3|c|#region:east",
    "shop.checkout.requests.ok:5|c|#region:west,shop:spoofed",
    "shop.billing.requests.error:2|c|#region:east",
    "shop.checkout.requests.ok.extra:7|c",
    "shop.user123.requests.ok:11|c",
    "shop.checkout.requests:13|c",
    "shop.checkout.requests.error:17|g",
    "shop_requests:19|c",
]
with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as sock:
    sock.sendto(("\n".join(lines) + "\n").encode(), ("127.0.0.1", 28125))
```

Wait for both capture files to contain the fixture, then stop this disposable Collector with Ctrl-C. UDP provides no delivery acknowledgment: a successful `sendto` does not prove receipt. The [file exporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/README.md#file-format) supplies the actual emitted OTLP JSON.

Use this as `inspect.py` to inspect both files, comparing matching measurements rather than relying on output order:

```python
import json
from pathlib import Path

for filename in ("before.jsonl", "after.jsonl"):
    print(filename)
    for line in Path(filename).read_text().splitlines():
        for resource in json.loads(line).get("resourceMetrics", []):
            for scope in resource.get("scopeMetrics", []):
                for metric in scope.get("metrics", []):
                    kind = "sum" if "sum" in metric else "gauge"
                    body = metric[kind]
                    for point in body["dataPoints"]:
                        attrs = {a["key"]: a["value"].get("stringValue")
                                 for a in point.get("attributes", [])}
                        print(metric["name"], kind,
                              point.get("asInt", point.get("asDouble")),
                              attrs, body.get("aggregationTemporality"),
                              body.get("isMonotonic"))
```

The script handles this fixture's sums, gauges, and string attributes. It is not a general decoder for every metric type.

| Input | Expected result |
|---|---|
| Checkout/ok counters, values 3 and 5 | `shop_requests`; `shop=checkout`, `result=ok`; both region tags retained |
| Billing/error counter, value 2 | `shop_requests`; `shop=billing`, `result=error` |
| Extra suffix, unknown shop, or missing result | Original names and values 7, 11, and 13 retained |
| Matching name with gauge type, value 17 | Original gauge name and value retained |
| Already named `shop_requests`, value 19 | Unchanged; no dimensions invented |

The local 0.166.0 run produced these results, including overwriting `shop=spoofed` with `checkout`. Check the unmodified capture too: it establishes what the receiver produced before OTTL touched it.

## Check Identity Before Replacing the Existing Exporter

Every meaningful dimension removed from a name needs to survive in attributes. Otherwise two distinct inputs can acquire the same metric identity. Overwriting existing tags can also collapse previously distinct tag sets, so reserve the extracted keys in your schema. Renaming does not provide a cross-metric aggregation step or resolve duplicate points for you. Reserve the target name, and audit existing `shop_requests` producers before deploying this mapping.

The allowlist bounds only the values this extraction adds. Existing tags can still have high cardinality, and unmatched names remain untouched. Decide separately whether unknown families should be retained, routed for investigation, or filtered.

Finally, compare downstream queries with representative traffic. This test preserves the receiver's metric semantics, but it does not prove equivalence to the old exporter's counter accumulation, timer conversion, naming normalization, or scrape behavior. Keep that broader migration check separate from a passing name-mapping test.
