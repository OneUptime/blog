# How to Separate Label-Count and Label-Length Failures from Prometheus Series Cardinality

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Monitoring, Observability

Description: Diagnose Prometheus label-count and UTF-8 label-length scrape failures using final sample labels, and distinguish these per-sample limits from time-series cardinality growth.

A target can fail a label limit while exposing only one series. Another target can expose thousands of series while every sample passes the same label limits. These are different problems, so start with the actual scrape error before changing instrumentation or raising thresholds.

This walkthrough uses Prometheus 3.16.0. Its native test cases distinguish label count, label-name length, label-value length, and a larger population of valid series.

## Identify what the limit measures

The [scrape configuration reference](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#scrape_config) defines separate controls:

| Setting | Unit being limited |
| --- | --- |
| `label_limit` | Labels on one final sample |
| `label_name_length_limit` | UTF-8 bytes in one label name |
| `label_value_length_limit` | UTF-8 bytes in one label value |
| `sample_limit` | Samples remaining in one scrape after metric relabeling |

Zero disables each of these limits. Exceeding any of them fails the scrape; they do not silently keep the first allowed subset. A limit is exceeded when the measured quantity is greater than the configured number, so a value exactly at the limit passes that particular check.

Cardinality instead counts distinct metric names and label sets. One short `tenant` label with 100 distinct values can produce 100 series while adding only one label to each sample. A per-scrape sample limit is related to population size, but does not cap the number of unique series accumulated through churn across many scrapes.

## Read the failure before examining counts

Inspect the active target's last scrape result:

```bash
curl --fail --silent --show-error \
  'http://127.0.0.1:9090/api/v1/targets' |
  jq '.data.activeTargets[]
      | select(.labels.job == "queue-test")
      | {labels, health, lastError}'
```

The [targets API](https://prometheus.io/docs/prometheus/latest/querying/api/#targets) exposes target health and the last error. Look for the specific setting named in `lastError`, rather than assuming every failure means too many series.

In the native tests, the count case reported `label_limit exceeded` with five labels and a limit of four. The name and value cases named their corresponding length limits. Save the failing configuration revision and the endpoint fixture so a later deployment does not erase the evidence.

## Count labels after Prometheus transforms them

Consider an endpoint sample:

```text
queue_depth{queue="email",region="eu"} 1
```

It displays two ordinary labels, but a simple static scrape also supplies `job` and `instance`. The metric name is represented as `__name__`. With no other transformations, the checked label set therefore contains five labels:

```text
__name__="queue_depth"
queue="email"
region="eu"
job="queue-test"
instance="127.0.0.1:18080"
```

The [3.16.0 scrape implementation](https://github.com/prometheus/prometheus/blob/v3.16.0/scrape/scrape.go) adds target labels, applies metric relabeling, and validates the resulting labels. Its count includes `__name__`; its length checks include every final label name and value. A long metric name can consequently trip the label-value limit.

Inspect service-discovery label mappings and existing metric relabel rules too. A Kubernetes metadata copy may add labels the endpoint never exposed. Conflicts between endpoint labels and target labels can introduce `exported_` labels, depending on `honor_labels`. Counting only the text inside the endpoint's braces misses these effects.

## Check bytes rather than displayed characters

A label value containing 33 copies of `é` is 33 Unicode characters but 66 UTF-8 bytes:

```python
value = "é" * 33
print(len(value))                  # 33
print(len(value.encode("utf-8")))  # 66
```

That value fails `label_value_length_limit: 64`. Inspect the decoded value, not the literal JSON escaping used to display it. Similarly, a long label name fails independently of whether its associated value is short. Reducing the number of distinct values does not shorten an individual oversized string.

## Reproduce one failure at a time

Use a disposable target and a small configuration such as this. The thresholds are intentionally small test values:

```yaml
global:
  scrape_interval: 15s
scrape_configs:
  - job_name: queue-test
    static_configs:
      - targets: ['127.0.0.1:18080']
    label_limit: 4
    label_name_length_limit: 20
    label_value_length_limit: 64
    sample_limit: 1000
```

Validate the file before starting the test server:

```bash
promtool check config prometheus.yml
```

Then change one fixture or threshold at a time. These cases were actually scraped by a local Prometheus 3.16.0 process:

| Fixture and relevant limit | Observed outcome |
| --- | --- |
| One `queue_depth` sample with `queue` and `region`; label limit 4 | Failed: 5 final labels |
| One sample with `customer_segment`; name limit 12 | Failed: 16-byte label name |
| One sample with the 33-character `é` value; value limit 64 | Failed: 66-byte value |
| 100 samples with distinct three-digit `tenant` values; limits 4/20/64 and sample limit 1000 | Succeeded: 100 stored series |

All three failing fixtures produced `up = 0` and no stored application sample in their fresh test databases. The successful population produced `up = 1` and `count(queue_depth) = 100`. Configuration validation alone cannot discover these data-dependent failures.

## Apply the fix to the measured problem

For excess labels, remove unnecessary metadata copying or preserve only useful dimensions. Before using `labeldrop`, verify that the remaining full identities stay unique: deleting a distinguishing label does not aggregate samples.

For excessive lengths, replace verbose descriptions with bounded identifiers or move free-form diagnostic detail to logs. For excessive cardinality, remove unbounded value dimensions or aggregate at instrumentation time. Increasing a label-length limit will not solve a stream of fresh request IDs.

After the correction, require healthy scrapes and the expected application series. Compare the final label set with the intended metric contract. A lower series count caused by rejected scrapes is missing telemetry, not successful cardinality control.
