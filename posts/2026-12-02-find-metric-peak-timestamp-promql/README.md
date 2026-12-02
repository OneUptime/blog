# Find Peak Timestamps with Experimental PromQL

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Prometheus, PromQL, Monitoring, Observability

Description: Find when a metric reached its peak with ts_of_max_over_time, test latest-tie and window-boundary behavior, and distinguish occurrence time from query time.

A queue-depth graph tells you a worker reached 30 queued messages. To correlate that peak with logs, you also need its timestamp. For each series, this query returns when its largest observed value occurred during the last five minutes:

```promql
ts_of_max_over_time(worker_queue_depth[5m])
```

Use a finite float-valued gauge for this walkthrough. `worker_queue_depth` is an example application metric; replace it with your own metric and selection labels. The function selects the **last occurrence when several samples share the maximum value**. It returns an instant vector whose numeric values are Unix timestamps in seconds. [Function reference](https://prometheus.io/docs/prometheus/latest/querying/functions/#aggregation_over_time), [Prometheus 3.16.0 implementation](https://github.com/prometheus/prometheus/blob/v3.16.0/promql/functions.go#L1722-L1762)

## Enable the experimental function in the evaluator

These examples were tested with **Prometheus 3.16.0 `promtool`** from the [official release](https://github.com/prometheus/prometheus/releases/tag/v3.16.0). In this version, the function requires `--enable-feature=promql-experimental-functions`.

For queries against a Prometheus server, enable that feature in the server's startup configuration. For the offline test below, pass it to `promtool`. Enabling it in a local test does not enable it in the server behind your dashboard. Experimental functions can change syntax or semantics, or be removed, so retain the test when upgrading. [Feature-flag documentation](https://prometheus.io/docs/prometheus/latest/feature_flags/#experimental-promql-functions)

## Check ties and the exact window

Suppose these samples were recorded on December 2, 2026:

| UTC time | Worker a | Worker b |
|---|---:|---:|
| 12:00 | 999 | 0 |
| 12:01 | 20 | 2 |
| 12:02 | 5 | 30 |
| 12:03 | 20 | 3 |
| 12:04 | 2 | 4 |
| 12:05 | 1 | missing |

Evaluating `[5m]` at `12:05` selects `(12:00, 12:05]`. Worker a's value of 999 is outside that selection. Its selected maximum is 20, reached twice; the function chooses `12:03`. Worker b's maximum is 30 at `12:02`, even though it has no sample at the evaluation time. The range is left-open and right-closed. [Range-selector boundaries](https://prometheus.io/docs/prometheus/latest/querying/basics/#range-vector-selectors)

```mermaid
flowchart LR
  A["Worker a samples<br/>12:00 through 12:05"] --> W["Select five-minute window<br/>Exclude 12:00"]
  W --> M["Maximum value: 20<br/>At 12:01 and 12:03"]
  M --> T["Choose latest tie<br/>12:03 UTC"]
  T --> R["Result value: 1796212980<br/>Keep worker identity labels"]
```

Run the peak-value query alongside the timestamp query:

```promql
max_over_time(worker_queue_depth[5m])
```

Both outputs retain `cluster`, `service`, and `instance` for these series, while the metric name is removed. Match rows by those identities. You should see a peak of 20 at `12:03` for a, and 30 at `12:02` for b.

This is a per-series operation. Taking `max()` of the returned timestamps would select the most recent peak time, which in this example belongs to a despite b having the larger peak. To select a global or grouped winning series, rank the **peak values** first; see [preserving winning series labels](https://oneuptime.com/blog/post/2026-11-22-promql-maximum-winning-series-labels/view).

## Keep occurrence time separate from result time

This expression does not recover the peak's occurrence time:

```promql
timestamp(max_over_time(worker_queue_depth[5m]))
```

`max_over_time` produces a new result at the evaluation timestamp. Wrapping it in `timestamp()` returns that result timestamp: `12:05` for both workers here. In contrast, `timestamp(worker_queue_depth)` returns the timestamp of the selected raw sample, which is `12:04` for b. The offline test asserts all three meanings separately. [Timestamp function](https://prometheus.io/docs/prometheus/latest/querying/functions/#timestamp)

```mermaid
flowchart TD
  B["Worker b at evaluation 12:05"] --> P["Peak sample<br/>30 at 12:02"]
  B --> L["Latest raw sample<br/>4 at 12:04"]
  B --> E["Computed maximum<br/>30 evaluated at 12:05"]
  P --> PT["ts_of_max_over_time<br/>value represents 12:02"]
  L --> LT["timestamp of raw metric<br/>value represents 12:04"]
  E --> ET["timestamp of computed maximum<br/>value represents 12:05"]
```

The occurrence time is the **value** returned by `ts_of_max_over_time`. For example, `1796212980` represents `2026-12-02T12:03:00Z`. It is not a millisecond count. If a display API requires milliseconds, convert at that display boundary. Prometheus's HTTP result format distinguishes the result sample's timestamp from its numeric value; do not read the first timestamp in the response as the peak time. [HTTP result types](https://prometheus.io/docs/prometheus/latest/querying/api/#expression-query-result-formats)

For the elapsed time since each selected peak, in seconds:

```promql
time() - ts_of_max_over_time(worker_queue_depth[5m])
```

At `12:05`, this returns 120 for a and 180 for b. A range query repeats the calculation at each evaluation step with a sliding window. Use an instant query for a table answering “when was each series' peak in this window?”

## Reproduce the behavior offline

Save this as `peak-time.test.yml`. It checks exact identities and values, including an absent series. The test's start timestamp gives the epoch-second results a human-readable date. [Prometheus rule-test format](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/)

```yaml
rule_files: []
evaluation_interval: 1m
tests:
- start_timestamp: '2026-12-02T12:00:00Z'
  interval: 1m
  input_series:
  - series: 'worker_queue_depth{cluster="prod",service="checkout",instance="a"}'
    values: '999 20 5 20 2 1'
  - series: 'worker_queue_depth{cluster="prod",service="checkout",instance="b"}'
    values: '0 2 30 3 4 _'
  promql_expr_test:
  - expr: max_over_time(worker_queue_depth[5m])
    eval_time: 5m
    exp_samples:
    - labels: '{cluster="prod",service="checkout",instance="a"}'
      value: 20
    - labels: '{cluster="prod",service="checkout",instance="b"}'
      value: 30
  - expr: ts_of_max_over_time(worker_queue_depth[5m])
    eval_time: 5m
    exp_samples:
    - labels: '{cluster="prod",service="checkout",instance="a"}'
      value: 1796212980
    - labels: '{cluster="prod",service="checkout",instance="b"}'
      value: 1796212920
  - expr: timestamp(max_over_time(worker_queue_depth[5m]))
    eval_time: 5m
    exp_samples:
    - labels: '{cluster="prod",service="checkout",instance="a"}'
      value: 1796213100
    - labels: '{cluster="prod",service="checkout",instance="b"}'
      value: 1796213100
  - expr: timestamp(worker_queue_depth)
    eval_time: 5m
    exp_samples:
    - labels: '{cluster="prod",service="checkout",instance="a"}'
      value: 1796213100
    - labels: '{cluster="prod",service="checkout",instance="b"}'
      value: 1796213040
  - expr: ts_of_max_over_time(worker_queue_depth{instance="missing"}[5m])
    eval_time: 5m
    exp_samples: []
```

First run without the feature flag. This is an intentional negative test:

```bash
promtool test rules peak-time.test.yml
```

On 3.16.0, the experimental expressions fail with `function "ts_of_max_over_time" is not enabled`. Then enable the feature for the test process:

```bash
promtool --enable-feature=promql-experimental-functions \
  test rules peak-time.test.yml
```

All five expression tests should pass. The flag belongs to `promtool`'s global options; `--experimental`, which enables experimental commands, is a separate option. [promtool command reference](https://prometheus.io/docs/prometheus/latest/command-line/promtool/)

Additional local controls checked the boundary one millisecond before and after `12:05`, separate clusters, elapsed-time calculations, zeros, negative values, and empty windows. Deliberately expecting the first tied peak, millisecond units, or a zero for an absent series made the tests fail.

## Interpret missing and non-finite data carefully

An empty range produces no result for that series. Filling it with zero would fabricate a timestamp at the Unix epoch. Missing scrapes can hide a real-world peak, and a stored sample timestamp locates an observation rather than proving when the underlying event began.

Native histogram samples are ignored by this function: a histogram-only range has no output, while a mixed range considers its float samples and emits an info annotation about ignored histograms. It does not find the time of the largest individual observation inside a histogram. [Range-function histogram behavior](https://prometheus.io/docs/prometheus/latest/querying/functions/#aggregation_over_time)

A timestamp alone is also not a data-quality check. In the tested 3.16.0 implementation, an all-`NaN` range returned the last `NaN` sample's timestamp. Keep the peak value visible and validate the input metric's meaning before using its timestamp for incident correlation. The local checks covered query evaluation, not a live server, dashboard rendering, or production scrape completeness.
