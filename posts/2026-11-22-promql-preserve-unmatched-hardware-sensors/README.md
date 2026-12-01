# How to Preserve Unmatched Hardware Sensors When Enriching PromQL Labels

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, PromQL, Monitoring, Observability

Description: Enrich node exporter hardware temperatures with human-readable labels while retaining sensors that have no matching metadata series.

A temperature panel showed six sensors before you added readable names and only four afterward. The missing sensors may still be reporting perfectly good measurements. An arithmetic join removes samples that cannot find matching metadata.

Keep the enrichment, then union its result with the original measurements using the sensor identity as the match key. That gives you readable labels where available without discarding unnamed hardware.

## Check the two metric families

On Linux systems with supported hardware, node exporter's hwmon collector can expose measurements such as `node_hwmon_temp_celsius` and metadata such as `node_hwmon_sensor_label`.

The [collector implementation](https://github.com/prometheus/node_exporter/blob/master/collector/hwmon_linux.go) emits the sensor-label metric with value one when the underlying sensor has a label. Its identifying labels are `chip` and `sensor`, with the readable text in a label named `label`. A readable sensor label is not guaranteed for every measurement.

Prometheus normally adds target labels such as `job` and `instance` at ingestion. Inspect your actual series before copying the examples, especially if relabeling changes their identities. The [node exporter documentation](https://github.com/prometheus/node_exporter#collectors) describes collector availability and host-access considerations.

## Understand the join that loses sensors

A typical enrichment is:

```promql
node_hwmon_temp_celsius
* on (job, instance, chip, sensor) group_left (label)
node_hwmon_sensor_label
```

Multiplication by the metadata value one leaves the temperature unchanged. `group_left(label)` copies the readable label into the result. But an unnamed sensor has no right-hand match, so it disappears.

That is the arithmetic matching behavior described in the [PromQL operator reference](https://prometheus.io/docs/prometheus/latest/querying/operators/#vector-matching). It does not imply that the exporter stopped collecting the sensor.

For example, suppose `temp1` reports 55 degrees and has the label `Package`, while `temp2` reports 42 degrees and has no label metric. The join returns only the first temperature.

## Add the original measurements as a fallback

```promql
(
  node_hwmon_temp_celsius
  * on (job, instance, chip, sensor) group_left (label)
  node_hwmon_sensor_label
)
or on (job, instance, chip, sensor)
node_hwmon_temp_celsius
```

The left side wins for an identity already present in the enriched result. The right side contributes only measurements whose identity is absent from the left side. In the example, the final result has both 55 and 42 degrees.

The explicit `on` list is essential. Without it, the extra readable label can prevent the enriched and original samples from matching under the union, leaving two versions of a named sensor in the output.

Use the full identity required by your deployment. If one query spans clusters that reuse the same instance addresses, add `cluster` on both joins. Conversely, do not match only on `sensor`: many chips and hosts can have a sensor named `temp1`.

## Supply a readable fallback without inventing a measurement

If the panel requires a `label` value for every row, copy the sensor identifier into that label on the fallback side:

```promql
(
  node_hwmon_temp_celsius
  * on (job, instance, chip, sensor) group_left (label)
  node_hwmon_sensor_label
)
or on (job, instance, chip, sensor)
label_replace(
  node_hwmon_temp_celsius,
  "label", "$1", "sensor", "(.+)"
)
```

A named sensor keeps its readable metadata label. An unnamed sensor receives its own identifier, such as `temp2`. The [label_replace documentation](https://prometheus.io/docs/prometheus/latest/querying/functions/#label_replace) defines how the captured sensor value populates the destination label.

This fallback preserves the original measured temperature. It does not substitute zero, borrow another sensor's name, or manufacture a sample for hardware that stopped reporting.

## Diagnose duplicate metadata before hiding it

The metadata side must have at most one series for each join identity. Check for duplicates:

```promql
count by (job, instance, chip, sensor) (
  node_hwmon_sensor_label
) > 1
```

Conflicting readable labels, duplicate collection paths, or an incomplete match key can violate this requirement. Fix the collection or identity problem before adding an arbitrary aggregation to make the error disappear. Choosing one conflicting name without understanding why it exists can label the wrong hardware.

Finally, compare sensor identities before and after enrichment, not just the number of legend entries. Test a named sensor, an unnamed sensor, and two hosts with the same sensor identifier. The desired result preserves every measured identity once, copies metadata only from its matching sensor, and leaves temperature values unchanged. Keep alerts for missing measurements separate from this display-oriented fallback.
