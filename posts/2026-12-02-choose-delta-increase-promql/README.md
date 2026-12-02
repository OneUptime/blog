# Choose delta or increase for Decreasing Prometheus Metrics

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Prometheus, PromQL, Monitoring, Counter, Gauge

Description: Choose delta for gauge changes and increase for cumulative counters, then test reset handling, extrapolation, and missing samples with Prometheus.

---

Use `delta()` for the change in a gauge. Use `increase()` for the work accumulated by a counter, including across observed resets. A falling line does not tell you which function to choose: a queue can drain normally, while a completed-jobs counter can fall after a process restart.

For example, these expressions answer different operational questions:

```promql
# Estimated net change in the number of queued jobs.
delta(queue_depth{job="worker"}[5m])
```

```promql
# Estimated number of completed jobs during the window.
increase(jobs_completed_total{job="worker"}[5m])
```

The examples below use ordinary finite float samples and **Prometheus 3.16.0**, without extended range modifiers or start-timestamp features. Native histogram behavior is outside this walkthrough.

## Choose from the metric's contract

Read the metric's documentation, exposed `TYPE`, and instrumentation when necessary. Determine whether it measures current state or a cumulative total. A `_total` suffix is a useful convention, but a name cannot repair an incorrectly implemented metric.

| What the producer measures | Meaning of a decrease | Appropriate calculation |
|---|---|---|
| Jobs currently waiting | Jobs left the queue | `delta(queue_depth[5m])` for net change |
| Memory currently allocated | Memory was released | `delta(memory_used_bytes[5m])` for net change |
| Jobs completed since the counter began | Possible reset of the cumulative counter | `increase(jobs_completed_total[5m])` for accumulated work |
| Jobs completed in the most recent minute | A smaller interval total | Neither function turns this into a cumulative counter; check the producer's aggregation contract |

Prometheus defines gauges as values that can move in either direction, and counters as cumulative values that increase between resets. A reset is the exception that makes “the value went down, therefore it is a gauge” an unreliable rule. [Metric type definitions](https://prometheus.io/docs/concepts/metric_types/).

```mermaid
flowchart TD
    A[Read the producer's metric contract] --> B{What is measured?}
    B -->|Current state| C[Gauge]
    B -->|Cumulative work| D[Counter]
    B -->|Interval total or unclear| E[Inspect the producer before choosing]
    C --> F[Use delta for net change]
    D --> G[Use increase with reset adjustment]
    F --> H[Interpret changes in the original unit]
    G --> H
```

Both functions return a change in the metric's original unit. Neither result is automatically a per-second rate. A queue's net change also cannot tell you how many jobs entered or left: substantial traffic can occur while its depth returns to the same value. Instrument those flows with separate counters when they matter.

## Run identical samples through both functions

Suppose the selected samples are `100`, `5`, and `15`, one minute apart.

For a gauge, the observed endpoint difference is `15 - 100 = -85`. For a counter, the fall from `100` to `5` is treated as a reset: the adjusted observed increase is `15 - 100 + 100 = 15`.

The queries below cover three minutes, while those samples span two minutes. In this particular fixture, boundary extrapolation multiplies both results by `3 / 2`, producing `-127.5` and `22.5`. The function documentation describes [gauge delta and counter increase](https://prometheus.io/docs/prometheus/latest/querying/functions/); the exact reset and extrapolation calculations are in the [3.16.0 implementation](https://github.com/prometheus/prometheus/blob/v3.16.0/promql/functions.go).

```mermaid
flowchart LR
    S[Selected samples 100 then 5 then 15] --> D[delta assumes gauge semantics]
    S --> I[increase assumes counter semantics]
    D --> N[Observed net change is minus 85]
    I --> R[Reset-adjusted increase is 15]
    N --> X[Fixture extrapolation gives minus 127.5]
    R --> Y[Fixture extrapolation gives 22.5]
```

Notice the consequence of the wrong choice. `increase(queue_depth[3m])` interprets normal draining as a counter reset. `delta(jobs_completed_total[3m])` reports a negative change instead of adjusting for that reset. These expressions can execute successfully on float samples; successful evaluation does not establish that their interpretation is correct.

## Reproduce the distinction locally

Save this as `delta-increase.test.yml`. It uses Prometheus's [expression unit-test format](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/) and requires no running server.

```yaml
evaluation_interval: 1m
tests:
  - interval: 1m
    input_series:
      - series: 'queue_depth{job="worker",instance="a"}'
        values: '9999 100 5 15'
      - series: 'jobs_completed_total{job="worker",instance="a"}'
        values: '9999 100 5 15'
    promql_expr_test:
      - expr: delta(queue_depth[3m])
        eval_time: 3m
        exp_samples:
          - labels: '{job="worker",instance="a"}'
            value: -127.5
      - expr: increase(jobs_completed_total[3m])
        eval_time: 3m
        exp_samples:
          - labels: '{job="worker",instance="a"}'
            value: 22.5
      # These two expressions run, but use the wrong metric semantics.
      - expr: increase(queue_depth[3m])
        eval_time: 3m
        exp_samples:
          - labels: '{job="worker",instance="a"}'
            value: 22.5
      - expr: delta(jobs_completed_total[3m])
        eval_time: 3m
        exp_samples:
          - labels: '{job="worker",instance="a"}'
            value: -127.5
      - expr: resets(jobs_completed_total[3m])
        eval_time: 3m
        exp_samples:
          - labels: '{job="worker",instance="a"}'
            value: 1
      # The sample at 0m is outside (0m, 1m]. One sample is insufficient here.
      - expr: delta(queue_depth[1m])
        eval_time: 1m
        exp_samples: []
      - expr: increase(jobs_completed_total[1m])
        eval_time: 1m
        exp_samples: []
```

Run it with the `promtool` from the Prometheus 3.16.0 release:

```bash
promtool --version
promtool test rules delta-increase.test.yml
```

The initial `9999` is deliberate. At evaluation time `3m`, the range `[3m]` selects `(0m, 3m]`, excluding the sample at exactly `0m`. Including it would change the calculation. Prometheus documents this [left-open, right-closed selection](https://prometheus.io/docs/prometheus/latest/querying/basics/#range-vector-selectors).

All seven assertions passed on 3.16.0, including exact output labels. Additional local controls covered constant, rising, negative, sparse, and returning-to-start gauges, multiple counter resets, and absent series. Deliberately expecting unextrapolated output, gauge-style counter handling, or zero for insufficient data made the tests fail. These are synthetic query tests, not a live exporter or workload test.

## Interpret the result without inventing precision

The multiplier `1.5` belongs to this fixture, not every window. The implementation considers sample spacing, distance from the range boundaries, and the counter's possible zero point. Large gaps can limit how far it extrapolates. Changing the window or evaluation time can therefore change the estimate even when the underlying application work is unchanged.

A fractional job count is not evidence that you should switch to `delta()` or round the result to manufacture exact accounting. Neither function can recover work that happened and reset entirely between observations. For that distinction, see [why sparse counter increases can be fractional](https://oneuptime.com/blog/post/2026-11-15-how-to-explain-fractional-prometheus-request-counts-with-sparse-traffic/view).

In the ordinary-sample mode tested here, both functions need at least two selected samples. An empty result means the calculation is unavailable, whereas a constant series with enough samples produces zero. Avoid filling missing results with zero unless that interpretation is explicitly justified. Prometheus 3.16.0 also has separate [start-timestamp handling](https://github.com/prometheus/prometheus/blob/v3.16.0/docs/feature_flags.md#start-timestamp-st-usage-in-promql-functions): with suitable counter start timestamps, the implementation can calculate an increase from one sample. That path was not enabled or tested here.

Finally, investigate suspicious counter decreases with restart and identity evidence. Reset adjustment does not prove that a process restarted; reused labels or incorrect instrumentation can also create a drop. Keep the metric contract and raw observations together when deciding whether to change the query or fix the producer.
