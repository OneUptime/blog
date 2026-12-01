# How to Alert on Missing Metrics with `absent()` and `absent_over_time()`

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, PromQL, Alerting

Description: Choose instant or range-based absence detection, preserve useful alert labels, and test missing-metric timing without confusing absence with zero.

A rule such as `worker_jobs_processed_total == 0` cannot detect a metric that has disappeared. With no input series, the comparison has nothing to return. You need an expression that creates an output when the expected telemetry is missing.

Prometheus provides two functions for this purpose. Choosing between them depends on whether you care about the current query result or a complete interval without observations. This article uses a continuously running billing worker that is expected to expose its counter even when idle.

## Check current absence with `absent()`

Start with a narrowly defined expectation:

```promql
absent(worker_jobs_processed_total{job="billing-worker",cluster="prod"})
```

If the selector currently returns any series, the result is empty. If it returns none, the result is a single sample with value `1`. Equality matchers supply useful output labels here: `job="billing-worker"` and `cluster="prod"`. The [function reference](https://prometheus.io/docs/prometheus/latest/querying/functions/#absent) documents these semantics.

This expression means that the entire selected metric family is missing. If five worker instances match and only one disappears, the other four keep the result empty. Adding `instance="worker-1:9100"` changes the expectation to that specific endpoint, but is appropriate only if its identity is stable.

A current selector also follows Prometheus staleness and lookback rules. It does not simply ask whether a scrape occurred at the current second. A stale marker removes a series from instant selection; otherwise, a sufficiently recent earlier sample can still be selected. Consequently, one late scrape need not make `absent()` return `1`. See the [query staleness documentation](https://prometheus.io/docs/prometheus/latest/querying/basics/#staleness).

## Require an empty observation window

Use a range selector when the requirement is “no samples for five minutes”:

```promql
absent_over_time(worker_jobs_processed_total{job="billing-worker",cluster="prod"}[5m])
```

A real sample anywhere in the selected range prevents this expression from returning an absence result. A zero-valued counter still counts as a sample. This makes the expression useful for a telemetry gap, but unsuitable for detecting a worker that exports its counter normally while failing to process jobs.

Choose the range from your collection schedule and tolerance for missed scrapes. For a 30-second scrape interval, five minutes is a deliberate multi-scrape gap. For a once-hourly batch exporter, the same range would produce misleading alarms. An exporter that reports only after work occurs needs a different expectation or a continuously exported heartbeat.

## Put the expression in a rule

Save the following as `billing-telemetry.yml`:

```yaml
groups:
  - name: billing-telemetry
    interval: 30s
    rules:
      - alert: BillingWorkerMetricMissing
        expr: |
          absent_over_time(
            worker_jobs_processed_total{job="billing-worker",cluster="prod"}[5m]
          )
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: Billing worker telemetry is missing
```

The range and `for` solve different problems. The range determines whether any sample exists in the historical window. The hold requires the resulting absence condition to remain active. If the last sample is at 12:00, the expression becomes eligible around 12:05, and firing follows around 12:07, subject to evaluation alignment. A range's left boundary is excluded, so a sample exactly five minutes old is outside that range.

If the metric has never existed, there is no five-minute startup grace: the range is already empty at the first evaluation. The two-minute hold still applies. Account for this when enabling a rule before its application is deployed. The [alerting rules documentation](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/) explains how pending and firing states use `for`.

## Separate missing telemetry from failed scrapes

Compare the metric alert with target health:

```promql
up{job="billing-worker",cluster="prod"} == 0
```

Prometheus generates `up` for configured scrape targets; a failed scrape produces zero. A successful scrape can still omit an application metric because instrumentation changed, a collector failed internally, or metric relabeling removed it. Conversely, removing a target from discovery eventually removes its `up` series too. [Jobs and instances](https://prometheus.io/docs/concepts/jobs_instances/) documents the generated scrape metrics.

During investigation, inspect the target page, then the raw application endpoint, then the stored metric selector. Check deployment changes and relabel rules before concluding that the worker stopped processing jobs.

## Preserve the expectation and test it

Do not aggregate away identifying labels before applying `absent()`. For example, wrapping an unlabelled `sum(...)` leaves the function without a selector from which to infer useful routing labels. Regex matchers also do not enumerate missing label values. For per-service disappearance across a changing fleet, compare an independent expected-service inventory with observed presence using `unless`; neither absence function reconstructs a deleted inventory automatically.

Initialize counters that are expected to exist, including their known label combinations. The [instrumentation guidance](https://prometheus.io/docs/practices/instrumentation/#avoid-missing-metrics) recommends avoiding unnecessary missing-series cases. This also lets operators distinguish an idle counter from absent instrumentation.

Validate both syntax and time behavior:

```bash
promtool check rules billing-telemetry.yml
promtool test rules billing-telemetry-test.yml
```

In a [unit-test fixture](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/), use a real sample followed by `stale`, then missing samples. Assert that instant absence starts before range absence, that the alert waits for its hold, and that a continuously exported zero never triggers either function. Add a never-created series case to verify startup behavior. Those tests make the detection delay an explicit policy instead of an assumption.

## References

- [Absence functions](https://prometheus.io/docs/prometheus/latest/querying/functions/#absent)
- [Query staleness](https://prometheus.io/docs/prometheus/latest/querying/basics/#staleness)
- [Rule unit testing](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/)
