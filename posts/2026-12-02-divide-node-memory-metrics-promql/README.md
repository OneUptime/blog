# Divide Node Memory Metrics Without Losing Their Categories

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Prometheus, PromQL, Node Exporter, Memory Monitoring

Description: Preserve memory categories before PromQL division, match each node to its own total RAM, and test missing, zero, and duplicate denominators.

---

To divide several node memory metrics by total RAM in one query, copy the distinguishing part of each metric name into a normal label **before** division. Arithmetic removes `__name__`; without another category label, the resulting series can become indistinguishable.

This query returns separate fractions for free, available, and cached memory:

```promql
label_replace(
  {job="node",__name__=~"node_memory_(MemFree|MemAvailable|Cached)_bytes"},
  "memory_field", "$1", "__name__", "node_memory_(.+)_bytes"
)
/ on (cluster, job, instance) group_left()
(node_memory_MemTotal_bytes{job="node"} > 0)
```

The example assumes `cluster`, `job`, and `instance` are stored labels identifying the scraped node. In particular, `cluster` is present in the test data; do not assume it exists in your local series merely because you configured [external labels](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#configuration-file). Adapt the key to the labels actually returned by your query.

The query was tested with **Prometheus 3.16.0**. The selected Linux metric names and gauge types were checked against node_exporter **1.13.1**: its [Linux meminfo collector](https://github.com/prometheus/node_exporter/blob/v1.13.1/collector/meminfo_linux.go) supplies these byte fields, and the [common collector](https://github.com/prometheus/node_exporter/blob/v1.13.1/collector/meminfo.go) exposes them as gauges.

## Why the direct division fails

This version has no persistent category label:

```promql
{job="node",__name__=~"node_memory_(MemFree|MemAvailable|Cached)_bytes"}
/ on (cluster, job, instance) group_left()
(node_memory_MemTotal_bytes{job="node"} > 0)
```

For one node, the selected numerator series can differ only in `__name__`. All three match the same denominator. Once division removes the names, they have identical result labels. The fixture on 3.16.0 reports `grouping labels must ensure unique matches`.

`group_left()` permits several numerator series to use one denominator; it does not invent labels to distinguish the outputs. Prometheus documents both [arithmetic name removal and group matching](https://prometheus.io/docs/prometheus/latest/querying/operators/).

```mermaid
flowchart LR
    F[MemFree with node labels] --> D[Divide by this node's MemTotal]
    A[MemAvailable with identical node labels] --> D
    C[Cached with identical node labels] --> D
    D --> N[Metric names are removed]
    N --> X[Three results have the same labels]
    X --> E[Evaluation fails]
```

In the corrected query, `label_replace` extracts `MemFree`, `MemAvailable`, or `Cached` into `memory_field`. That ordinary label survives division. The [function reference](https://prometheus.io/docs/prometheus/latest/querying/functions/#label_replace) defines the capture expansion; the broader name-preservation pattern is also covered in the [cardinality-alert guide](https://oneuptime.com/blog/post/2026-11-15-how-to-preserve-metric-names-in-prometheus-cardinality-alerts/view).

Reserve `memory_field` for this query. A matching replacement overwrites an existing destination label, so choose a different name if your inputs already use it for another purpose. Keep the explicit metric selection: not every `node_memory_*` field represents a comparable quantity of RAM in bytes.

```mermaid
flowchart LR
    S[Select three byte-valued memory fields] --> L[Copy field name into memory_field]
    L --> M[Match cluster job and instance]
    T[One positive MemTotal for each node] --> M
    M --> R[Divide bytes by bytes]
    R --> O[Distinct ratios retain node identity and memory_field]
```

## Keep the denominator meaningful

The `> 0` expression filters totals while retaining their byte values. Do **not** change it to `> bool 0`: that would replace positive totals with `1`, so the division would no longer calculate a fraction of RAM. The explicit empty `group_left()` list also separates the group modifier from the parenthesized denominator.

| Input condition | Result of the corrected query |
|---|---|
| One matching positive total | One ratio per selected memory field |
| Missing or zero total | No ratios for that node |
| Missing numerator field | That field is absent, rather than zero |
| Zero numerator with a positive total | A real zero ratio |
| Two positive totals for the matching key | Duplicate-key evaluation error |

Check the **unfiltered** totals separately:

```promql
node_memory_MemTotal_bytes{job="node"} <= 0
```

```promql
count by (cluster, job, instance) (node_memory_MemTotal_bytes{job="node"}) > 1
```

The second check matters even when the ratio query succeeds. One positive total and one zero-valued duplicate can leave only one denominator after filtering, hiding the collection problem. These checks identify bad values or duplicates among existing series; detecting entirely missing totals requires comparison with an expected target inventory.

Do not sum duplicate totals to silence the error. Establish whether you have redundant scrape replicas, reused node identities, or a matching key that omits a necessary boundary. Two clusters can reuse the same `instance` address, which the fixture below deliberately tests.

## Verify the output labels and fractions

Save this as `memory-ratios.test.yml`. The numbers model an 8 GiB node in `prod` and a 16 GiB node in `stage`, both named `a:9100`, plus invalid and missing totals.

```yaml
evaluation_interval: 1m
tests:
  - interval: 1m
    input_series:
      - series: 'node_memory_MemTotal_bytes{cluster="prod",job="node",instance="a:9100"}'
        values: '8589934592'
      - series: 'node_memory_MemFree_bytes{cluster="prod",job="node",instance="a:9100"}'
        values: '1073741824'
      - series: 'node_memory_MemAvailable_bytes{cluster="prod",job="node",instance="a:9100"}'
        values: '3221225472'
      - series: 'node_memory_Cached_bytes{cluster="prod",job="node",instance="a:9100"}'
        values: '2147483648'
      - series: 'node_memory_MemTotal_bytes{cluster="stage",job="node",instance="a:9100"}'
        values: '17179869184'
      - series: 'node_memory_MemFree_bytes{cluster="stage",job="node",instance="a:9100"}'
        values: '1073741824'
      - series: 'node_memory_MemTotal_bytes{cluster="prod",job="node",instance="zero:9100"}'
        values: '0'
      - series: 'node_memory_MemFree_bytes{cluster="prod",job="node",instance="zero:9100"}'
        values: '1073741824'
      - series: 'node_memory_MemFree_bytes{cluster="prod",job="node",instance="missing:9100"}'
        values: '1073741824'
    promql_expr_test:
      - expr: |
          label_replace(
            {job="node",__name__=~"node_memory_(MemFree|MemAvailable|Cached)_bytes"},
            "memory_field", "$1", "__name__", "node_memory_(.+)_bytes"
          )
          / on (cluster, job, instance) group_left()
          (node_memory_MemTotal_bytes{job="node"} > 0)
        eval_time: 0m
        exp_samples:
          - labels: '{cluster="prod",job="node",instance="a:9100",memory_field="MemFree"}'
            value: 0.125
          - labels: '{cluster="prod",job="node",instance="a:9100",memory_field="MemAvailable"}'
            value: 0.375
          - labels: '{cluster="prod",job="node",instance="a:9100",memory_field="Cached"}'
            value: 0.25
          - labels: '{cluster="stage",job="node",instance="a:9100",memory_field="MemFree"}'
            value: 0.0625
      - expr: node_memory_MemTotal_bytes{job="node"} <= 0
        eval_time: 0m
        exp_samples:
          - labels: 'node_memory_MemTotal_bytes{cluster="prod",job="node",instance="zero:9100"}'
            value: 0
      - expr: count by (cluster, job, instance) (node_memory_MemTotal_bytes{job="node"}) > 1
        eval_time: 0m
        exp_samples: []
```

Run the [expression tests](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/) with the `promtool` from Prometheus 3.16.0:

```bash
promtool --version
promtool test rules memory-ratios.test.yml
```

All three assertions passed locally. Additional controls reproduced the original name collision and duplicate-total error, checked zero numerators and bounded selection, and detected the zero-valued duplicate hidden by filtering. Wrong category labels, the wrong node's denominator, and the `bool` substitution failed verification. No live node exporter or Linux host was queried.

## Display fields separately, not as a memory partition

The result is dimensionless: `0.125` means 12.5%. Configure the display for a fraction-to-percent conversion, or multiply by 100 and use a 0–100 percentage scale, but do not apply both conversions.

These fields overlap. `MemAvailable` estimates memory usable for new applications and incorporates free and reclaimable memory; it is not a disjoint category alongside `MemFree` and `Cached`. The kernel explicitly warns that [meminfo fields can overlap](https://docs.kernel.org/filesystems/proc.html#meminfo). Use separate lines or table rows, not a pie chart or stacked total that claims they add up to 100%. For alert selection rather than category display, see [MemFree versus MemAvailable](https://oneuptime.com/blog/post/2026-07-31-memfree-vs-memavailable/view).
