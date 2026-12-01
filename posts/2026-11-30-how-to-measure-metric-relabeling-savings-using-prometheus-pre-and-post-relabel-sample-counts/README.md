# How to Measure Metric Relabeling Savings Using Prometheus Pre- and Post-Relabel Sample Counts

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Monitoring, Observability

Description: Calculate per-target and weighted job-level sample reductions from Prometheus scrape gauges, exclude failed scrapes, and verify that filtering preserves required telemetry.

A metric drop rule should produce a measurable reduction in retained samples while preserving healthy scrapes and required metrics. Prometheus already records the two counts needed to measure that change: `scrape_samples_scraped` and `scrape_samples_post_metric_relabeling`.

Compare these gauges for the same target and scrape. Then compare the result across equivalent workload periods to decide whether the rule provides useful savings.

## Understand what the numbers describe

The [jobs and instances documentation](https://prometheus.io/docs/concepts/jobs_instances/#automatically-generated-labels-and-time-series) defines the first gauge as the samples exposed by the target and the second as the samples remaining after metric relabeling. Their difference measures the samples removed by that stage.

They are per-scrape gauges, not cumulative counters. The [Prometheus 3.16.0 implementation](https://github.com/prometheus/prometheus/blob/v3.16.0/scrape/scrape.go) explicitly declares both as gauges. Do not apply `rate()` to them: a flat value of 1,000 means roughly 1,000 samples each scrape, not zero ingestion.

These values also exclude the automatically generated scrape instrumentation itself. They do not measure response bytes, unique historical series, or the remote backend's bill. An exporter can still generate and transmit every sample that metric relabeling later drops.

## Start with the absolute reduction

For healthy targets in one job:

```promql
(
  scrape_samples_scraped{job="checkout"}
  - scrape_samples_post_metric_relabeling{job="checkout"}
)
and (up{job="checkout"} == 1)
```

A target reporting 10,000 scraped samples and 6,000 post-relabel samples has 4,000 filtered samples per successful scrape. These metrics normally carry the same target labels. Default vector matching preserves the full identity instead of accidentally joining different clusters that share a `job` and `instance`.

Do not subtract unrelated historical maxima. The maximum scraped count and maximum post-relabel count may come from different scrapes. Calculate the paired difference first, then graph or summarize that result over time.

## Calculate a percentage without masking failures

This query returns the removed fraction for each healthy, nonempty target:

```promql
100 * (
  (
    scrape_samples_scraped{job="checkout"}
    - scrape_samples_post_metric_relabeling{job="checkout"}
  )
  / scrape_samples_scraped{job="checkout"}
)
and (up{job="checkout"} == 1)
and (scrape_samples_scraped{job="checkout"} > 0)
```

The positive denominator filter excludes empty scrapes. The health filter excludes failed scrapes, whose reported counts can reflect incomplete processing or rejected ingestion. Neither case should appear as successful savings.

Keep a separate target-failure panel alongside the reduction:

```promql
up{job="checkout"} == 0
```

A filtered-out target is missing from the savings result, so an apparently good percentage does not imply every expected target is healthy. Check target inventory and required metric presence too. Prometheus's [set operators](https://prometheus.io/docs/prometheus/latest/querying/operators/) retain matching series with `and`; they do not turn excluded failures into zero-valued results.

## Weight job totals by sample volume

A simple average of target percentages gives small and large exporters equal influence. For a job-wide fraction, sum the healthy populations first:

```promql
(
  100 * (
    1 -
    sum by (job) (
      scrape_samples_post_metric_relabeling{job="checkout"}
      and (up{job="checkout"} == 1)
    )
    /
    sum by (job) (
      scrape_samples_scraped{job="checkout"}
      and (up{job="checkout"} == 1)
    )
  )
)
and (
  sum by (job) (
    scrape_samples_scraped{job="checkout"}
    and (up{job="checkout"} == 1)
  ) > 0
)
```

For one target dropping 500 of 1,000 samples and another dropping none of 100, the weighted result is about 45.45%, rather than the 25% average of their percentages. In a shared backend, retain `cluster` or other ownership labels in the aggregation when you want separate budgets.

These are latest-scrape population ratios. For throughput estimates, also account for scrape intervals. Dropping 4,000 samples every 30 seconds saves approximately 133 samples per second per target. With different intervals, calculate each target's contribution before summing; the population ratio alone is not a throughput-weighted ratio.

## Validate the proposed rule with known data

Suppose a test exporter exposes 60 retained gauge samples and 40 debug gauge samples. Append this rule to its scrape configuration:

```yaml
metric_relabel_configs:
  - source_labels: [__name__]
    regex: 'demo_debug_value'
    action: drop
```

The [configuration reference](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#metric_relabel_configs) places metric relabeling immediately before ingestion. Validate the complete file with `promtool check config`, then compare the baseline and proposed configurations against the same endpoint population.

Local Prometheus 3.16.0 tests produced these results:

| Test | Scraped | Post-relabel | Health | Reported reduction |
| --- | ---: | ---: | --- | --- |
| Baseline | 100 | 100 | `up = 1` | 0% |
| Drop debug family | 100 | 60 | `up = 1` | 40% |
| Same rule with sample limit 50 | 100 | 60 | `up = 0` | Excluded |
| Empty endpoint | 0 | 0 | `up = 1` | Excluded |

The successful filtered scrape stored all 60 retained series and no debug series. The sample-limit case stored no application samples in its fresh database. The published percentage and job-total expressions were evaluated against these fixtures, including failure and empty-scrape exclusion. A separate promtool expression test verified the 45.45% weighted example with failed and empty targets present.

## Interpret the result before expanding rollout

Compare baseline and candidate under representative, equivalent workloads, feature flags, and target populations. Otherwise a smaller workload can look like filtering success. Existing drop rules are already included in the pre/post difference; attribute the incremental improvement to your new rule only after controlling those conditions.

A pure `labeldrop` usually leaves sample counts unchanged. If it collapses distinct identities, that is a correctness problem rather than evidence of aggregation or valid savings. Check final stored series and required dashboards alongside these gauges.

Finally, measure other stages separately. `write_relabel_configs` affects remote-write output after local ingestion, so its savings will not appear in this scrape-stage difference. Expand the rule only when sample reductions, healthy target coverage, and preserved application metrics agree.
