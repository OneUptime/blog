# Subtract Each Cluster Minimum from Its Member Series in PromQL

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Prometheus, PromQL, Monitoring, Observability

Description: Subtract a cluster's current minimum from every member while preserving labels, and distinguish this from historical or global minimum calculations.

---

To show each member's distance above its cluster minimum, aggregate the baseline on the right and keep the original member series on the left:

```promql
worker_clock_offset_seconds{job="clock-agent",cluster!=""}
- on (cluster) group_left()
min by (cluster) (
  worker_clock_offset_seconds{job="clock-agent",cluster!=""}
)
```

Here, `worker_clock_offset_seconds` is an example float gauge measuring signed clock offset from a common reference. Negative values are legitimate. The query assumes finite observations and populated cluster identities. It was tested with **Prometheus 3.16.0**.

The minimum is simply the chosen relative baseline. The most negative clock is not necessarily the most accurate clock, and this calculation does not certify synchronization.

## Broadcast one baseline to each cluster's members

`min by (cluster)` produces one sample per observed cluster. `on (cluster)` matches that sample to its members, and `group_left()` permits several member series to use the same baseline. The [aggregation and matching rules](https://prometheus.io/docs/prometheus/latest/querying/operators/#vector-matching) define that relationship.

For this snapshot:

| Cluster | Member values in seconds | Cluster minimum | Member results in seconds |
|---|---|---:|---|
| `east` | -2, 5, -2 | -2 | 0, 7, 0 |
| `west` | 10, 14 | 10 | 0, 4 |
| `solo` | -8 | -8 | 0 |

```mermaid
flowchart LR
    A[East member a at -2] --> M[East minimum -2]
    B[East member b at 5] --> M
    C[East member c at -2] --> M
    M --> J[Match baseline to each east member]
    A --> J
    B --> J
    C --> J
    J --> R[Keep a and b and c with values 0 and 7 and 0]
```

The output retains the left-hand `cluster`, `instance`, `zone`, and `job` labels. Arithmetic removes the metric name; it does not remove the member identity. These label rules also appear in the [3.16.0 evaluation implementation](https://github.com/prometheus/prometheus/blob/v3.16.0/promql/engine.go).

Adding `instance` to both `on(...)` and `min by (...)` changes the calculation. With one series per instance, each member subtracts its own value and produces zero. Its identity is already preserved by the left-hand side; it does not need to become part of the baseline's grouping key.

## Define the comparison population once

Keep identical selectors on both sides. The example excludes other jobs and series without a nonempty `cluster` label. Otherwise, a different population can supply the baseline.

If cluster names are reused by tenants, include `tenant` in both `on (tenant, cluster)` and `min by (tenant, cluster)`. Likewise, retain a namespace, service, or metric dimension when it defines a separate comparison group. Labels that merely describe individual members can remain on the left.

Two common edits break the query:

- Removing both `on (cluster)` and `group_left()` leaves the member and aggregate label sets unmatched.
- Keeping `on (cluster)` but removing `group_left()` fails when several members match the same baseline.

The right-hand aggregation must remain unique for the matching key. Adding `zone` there while still matching only on `cluster` can create multiple baselines for one cluster. For that separate failure, see the [vector-matching troubleshooting guide](https://oneuptime.com/blog/post/2026-11-21-prometheus-alert-many-to-many-vector-matching/view).

## Choose the right meaning of minimum

The cluster query compares series at one evaluation time. A range function instead searches each individual series' history:

```promql
worker_clock_offset_seconds{job="clock-agent",cluster!=""}
- min_over_time(
  worker_clock_offset_seconds{job="clock-agent",cluster!=""}[2m]
)
```

If east member `a` previously reported `-5` and now reports `-2`, this returns `3`. The cluster-relative query returns `0`, because `-2` is the current east minimum. [Range functions](https://prometheus.io/docs/prometheus/latest/querying/functions/#aggregation_over_time) operate separately on each series.

A global baseline is another distinct calculation:

```promql
worker_clock_offset_seconds{job="clock-agent",cluster!=""}
- scalar(min(worker_clock_offset_seconds{job="clock-agent",cluster!=""}))
```

In the table above, the global minimum is `-8`. West member `a` therefore becomes `18`, instead of its cluster-relative `0`. `scalar` converts a single float result into a scalar; converting a grouped minimum containing several clusters returns `NaN`. See the [scalar function contract](https://prometheus.io/docs/prometheus/latest/querying/functions/#scalar).

```mermaid
flowchart TD
    A[Choose the baseline population] --> B[Members of each cluster at this evaluation]
    A --> C[Historical samples of each member]
    A --> D[All selected members across clusters]
    B --> E[Grouped minimum per cluster]
    C --> F[Separate historical minimum per member]
    D --> G[One global minimum converted to a scalar]
    E --> H[Distance above cluster baseline]
    F --> I[Distance above own historical minimum]
    G --> J[Distance above global baseline]
```

## Test values and labels together

Save this as `cluster-minimum.test.yml`. It checks negative values, ties, a singleton, a stale cluster, selector exclusions, and an absent cluster. Each result explicitly lists the member labels that must survive.

```yaml
evaluation_interval: 1m
tests:
  - interval: 1m
    input_series:
      - series: 'worker_clock_offset_seconds{job="clock-agent",cluster="east",instance="a",zone="az1"}'
        values: '-5 -2'
      - series: 'worker_clock_offset_seconds{job="clock-agent",cluster="east",instance="b",zone="az2"}'
        values: '3 5'
      - series: 'worker_clock_offset_seconds{job="clock-agent",cluster="east",instance="c",zone="az3"}'
        values: '-2 -2'
      - series: 'worker_clock_offset_seconds{job="clock-agent",cluster="west",instance="a",zone="az1"}'
        values: '2 10'
      - series: 'worker_clock_offset_seconds{job="clock-agent",cluster="west",instance="b",zone="az2"}'
        values: '14 14'
      - series: 'worker_clock_offset_seconds{job="clock-agent",cluster="solo",instance="s",zone="az1"}'
        values: '-9 -8'
      - series: 'worker_clock_offset_seconds{job="clock-agent",cluster="gone",instance="g",zone="az1"}'
        values: '1 stale'
      - series: 'worker_clock_offset_seconds{job="clock-agent",instance="unscoped",zone="az1"}'
        values: '-100 -100'
      - series: 'worker_clock_offset_seconds{job="other",cluster="east",instance="other",zone="az1"}'
        values: '-100 -100'
    promql_expr_test:
      - expr: |
          worker_clock_offset_seconds{job="clock-agent",cluster!=""}
          - on (cluster) group_left()
          min by (cluster) (
            worker_clock_offset_seconds{job="clock-agent",cluster!=""}
          )
        eval_time: 1m
        exp_samples:
          - labels: '{cluster="east",instance="a",job="clock-agent",zone="az1"}'
            value: 0
          - labels: '{cluster="east",instance="b",job="clock-agent",zone="az2"}'
            value: 7
          - labels: '{cluster="east",instance="c",job="clock-agent",zone="az3"}'
            value: 0
          - labels: '{cluster="west",instance="a",job="clock-agent",zone="az1"}'
            value: 0
          - labels: '{cluster="west",instance="b",job="clock-agent",zone="az2"}'
            value: 4
          - labels: '{cluster="solo",instance="s",job="clock-agent",zone="az1"}'
            value: 0
      - expr: |
          min by (cluster) (
            worker_clock_offset_seconds{job="clock-agent",cluster!=""}
          )
        eval_time: 1m
        exp_samples:
          - labels: '{cluster="east"}'
            value: -2
          - labels: '{cluster="west"}'
            value: 10
          - labels: '{cluster="solo"}'
            value: -8
      - expr: |
          worker_clock_offset_seconds{job="clock-agent",cluster="missing"}
          - on (cluster) group_left()
          min by (cluster) (
            worker_clock_offset_seconds{job="clock-agent",cluster="missing"}
          )
        eval_time: 1m
        exp_samples: []
```

Run the [expression tests](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/) using Prometheus 3.16.0's `promtool`:

```bash
promtool --version
promtool test rules cluster-minimum.test.yml
```

The three published assertions passed. Additional local checks compared the historical and global baselines, tested tenant separation, and verified the missing-group-modifier error. Deliberately treating historical or global results as cluster-relative results failed the assertions. These are synthetic query tests, not tests of clock instrumentation or a live cluster.

## Interpret the result without hiding missing data

For the finite values here, every observed cluster has at least one zero, including every tied minimum. A singleton also returns zero. Zero therefore means “equal to the selected cluster minimum,” not “healthy” or “accurate.” An absent cluster produces no result, rather than a fabricated zero-valued member.

The result remains in seconds. It is not scaled to the range 0–1. Subtracting different baselines also removes the absolute offset needed to assess clock accuracy across clusters; keep the original metric available alongside this view.

At each graph step, Prometheus selects instant samples subject to [lookback and staleness](https://prometheus.io/docs/prometheus/latest/querying/basics/#staleness). They need not represent simultaneous physical measurements. If a minimum-valued member disappears, the remaining members' relative values can change even when their own measurements stay constant. Check membership and scrape health before interpreting that change as an improvement.
