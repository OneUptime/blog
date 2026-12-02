# Count Replica Groups Where Every Member Matches in PromQL

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Prometheus, PromQL, Monitoring, Observability

Description: Compare each replica before aggregating, count matching groups, and verify expected membership without mistaking missing metrics for success.

---

To count replica groups where every observed instance has the expected value, compare each instance first. Reduce those Boolean results to one indicator per group, then sum the indicators.

Suppose an application exports `replica_config_generation{job="app"}` as a float gauge with `cluster`, `replica_group`, and `instance` labels. The desired configuration generation is the integer `7`:

```promql
sum by (cluster) (
  min by (cluster, replica_group) (
    replica_config_generation{job="app"} == bool 7
  )
)
```

These are example application metrics, not built-in Prometheus metrics. The queries and fixtures below were tested with **Prometheus 3.16.0**.

## Compare members before reducing the group

`== bool 7` produces `1` for a matching sample and `0` for a mismatch. Taking the minimum makes a group fail if any observed member fails. Summing those group indicators counts successful groups without counting zero-valued failures. These operations follow the [PromQL comparison and aggregation rules](https://prometheus.io/docs/prometheus/latest/querying/operators/).

```mermaid
flowchart LR
    A[Replica values 7 and 7] --> B[Member comparisons 1 and 1]
    B --> C[Group minimum 1]
    D[Replica values 7 and 8] --> E[Member comparisons 1 and 0]
    E --> F[Group minimum 0]
    C --> S[Sum group indicators]
    F --> S
    S --> R[One qualifying group]
```

| Group | Observed values | Every observed value is 7? | What remains unknown? |
|---|---|---:|---|
| `good` | 7, 7 | 1 | Whether these are all expected members |
| `mixed` | 7, 8 | 0 | Nothing can make the observed mismatch pass |
| `offset` | 6, 8 | 0 | Their average is 7, but neither member matches |
| `partial` | 7 | 1 | An expected second member may be missing |

Three tempting alternatives answer different questions:

- An average equal to `7` can hide offsetting values such as `6` and `8`.
- A minimum of the **raw values** equal to `7` accepts `7` and `8`.
- `count` of the group indicators counts both their zeros and their ones.

Keep `bool` on the member comparison. A plain `== 7` filters out mismatching members before the aggregation, removing the evidence that should disqualify their group.

For an observed cluster whose groups all fail, the sum is `0`. A cluster with no selected samples has no result. Do not add an unconditional zero fallback merely to make an unavailable query look like a measured count.

## Check expected identities, not just member counts

The first query proves agreement among selected observations. It cannot infer a replica that stopped reporting or disappeared from discovery.

Assume an independent inventory publishes `replica_expected{job="inventory"}` with value `1` for each expected `(cluster, replica_group, instance)`. Find expected members that have no selected application metric:

```promql
(replica_expected{job="inventory"} == 1)
unless on (cluster, replica_group, instance)
replica_config_generation{job="app"}
```

`unless` compares identity sets. If inventory expects `a` and `b`, observing `a` and an unexpected `c` does not satisfy `b`, even though both sets have two members. The [set-operator documentation](https://prometheus.io/docs/prometheus/latest/querying/operators/#logicalset-binary-operators) defines this presence-based behavior.

```mermaid
flowchart LR
    I[Inventory expects a and b] --> K[Compare complete member identities]
    O[Telemetry contains a and c] --> K
    K --> M[Expected member b is missing]
    M --> X[Exclude this group from the checked count]
    I --> N[Both sets have two members]
    O --> N
    N --> W[Equal counts alone miss the problem]
```

To count only inventory-known groups with every expected member present, combine that check with the observed-value predicate:

```promql
sum by (cluster) (
  (
    min by (cluster, replica_group) (
      replica_config_generation{job="app"} == bool 7
    )
    and on (cluster, replica_group)
    group by (cluster, replica_group) (replica_expected{job="inventory"} == 1)
  )
  unless on (cluster, replica_group)
  group by (cluster, replica_group) (
    (replica_expected{job="inventory"} == 1)
    unless on (cluster, replica_group, instance)
    replica_config_generation{job="app"}
  )
)
```

`and` restricts the candidate groups to inventory. The outer `unless` removes any group containing a missing expected identity. All observed members, including extra members, still participate in the value check. This does not enforce an exact inventory-to-observation set equality.

Incomplete groups are excluded, rather than assigned a synthetic status. If no eligible group remains, the result can be absent; if eligible groups exist but all have a value mismatch, their sum is zero. Monitor missing members and inventory availability separately from this count.

## Reproduce the difference

Save the following as `replica-groups.test.yml`. It tests agreement, offsetting mismatches, a mixed group, missing membership, a zero count, and the same group name in another cluster.

```yaml
evaluation_interval: 1m
tests:
  - interval: 1m
    input_series:
      - series: 'replica_config_generation{job="app",cluster="prod",replica_group="good",instance="a"}'
        values: '7'
      - series: 'replica_config_generation{job="app",cluster="prod",replica_group="good",instance="b"}'
        values: '7'
      - series: 'replica_expected{job="inventory",cluster="prod",replica_group="good",instance="a"}'
        values: '1'
      - series: 'replica_expected{job="inventory",cluster="prod",replica_group="good",instance="b"}'
        values: '1'
      - series: 'replica_config_generation{job="app",cluster="prod",replica_group="offset",instance="a"}'
        values: '6'
      - series: 'replica_config_generation{job="app",cluster="prod",replica_group="offset",instance="b"}'
        values: '8'
      - series: 'replica_expected{job="inventory",cluster="prod",replica_group="offset",instance="a"}'
        values: '1'
      - series: 'replica_expected{job="inventory",cluster="prod",replica_group="offset",instance="b"}'
        values: '1'
      - series: 'replica_config_generation{job="app",cluster="prod",replica_group="mixed",instance="a"}'
        values: '7'
      - series: 'replica_config_generation{job="app",cluster="prod",replica_group="mixed",instance="b"}'
        values: '8'
      - series: 'replica_expected{job="inventory",cluster="prod",replica_group="mixed",instance="a"}'
        values: '1'
      - series: 'replica_expected{job="inventory",cluster="prod",replica_group="mixed",instance="b"}'
        values: '1'
      - series: 'replica_config_generation{job="app",cluster="prod",replica_group="partial",instance="a"}'
        values: '7'
      - series: 'replica_expected{job="inventory",cluster="prod",replica_group="partial",instance="a"}'
        values: '1'
      - series: 'replica_expected{job="inventory",cluster="prod",replica_group="partial",instance="b"}'
        values: '1'
      - series: 'replica_config_generation{job="app",cluster="zero",replica_group="bad",instance="a"}'
        values: '0'
      - series: 'replica_expected{job="inventory",cluster="zero",replica_group="bad",instance="a"}'
        values: '1'
      - series: 'replica_config_generation{job="app",cluster="stage",replica_group="good",instance="a"}'
        values: '7'
      - series: 'replica_expected{job="inventory",cluster="stage",replica_group="good",instance="a"}'
        values: '1'
    promql_expr_test:
      - expr: |
          sum by (cluster) (
            min by (cluster, replica_group) (
              replica_config_generation{job="app"} == bool 7
            )
          )
        eval_time: 0m
        exp_samples:
          - labels: '{cluster="prod"}'
            value: 2
          - labels: '{cluster="zero"}'
            value: 0
          - labels: '{cluster="stage"}'
            value: 1
      - expr: |
          sum by (cluster) (
            (
              min by (cluster, replica_group) (
                replica_config_generation{job="app"} == bool 7
              )
              and on (cluster, replica_group)
              group by (cluster, replica_group) (replica_expected{job="inventory"} == 1)
            )
            unless on (cluster, replica_group)
            group by (cluster, replica_group) (
              (replica_expected{job="inventory"} == 1)
              unless on (cluster, replica_group, instance)
              replica_config_generation{job="app"}
            )
          )
        eval_time: 0m
        exp_samples:
          - labels: '{cluster="prod"}'
            value: 1
          - labels: '{cluster="zero"}'
            value: 0
          - labels: '{cluster="stage"}'
            value: 1
      - expr: |
          (replica_expected{job="inventory"} == 1)
          unless on (cluster, replica_group, instance)
          replica_config_generation{job="app"}
        eval_time: 0m
        exp_samples:
          - labels: 'replica_expected{job="inventory",cluster="prod",replica_group="partial",instance="b"}'
            value: 1
```

Run the [expression tests](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/) with Prometheus 3.16.0's `promtool`:

```bash
promtool --version
promtool test rules replica-groups.test.yml
```

All three published assertions passed. Additional local controls verified wrong identities despite equal member counts, wholly absent groups, groups missing from inventory, and conflicting duplicate member series. Wrong expectations based on averages, counting Boolean zeros, accepting missing members, and filling absence with zero failed. These tests use synthetic samples, not a live deployment.

## Keep the identity and freshness assumptions explicit

Use stable member identities and retain namespace or tenant boundaries if group names can collide within a cluster. Inventory must remain available independently of the replicas it describes. An inventory generated only from currently reporting application metrics cannot reveal a missing member.

Audit multiple series for the same member:

```promql
count by (cluster, replica_group, instance) (
  replica_config_generation{job="app"}
) > 1
```

Conflicting duplicates make the Boolean minimum fail, but agreeing duplicates are not evidence of additional replicas. Resolve duplicated collection or identity collisions instead of using a sample count as membership proof.

Finally, an instant query uses the selected samples at its evaluation time, subject to [lookback and staleness](https://prometheus.io/docs/prometheus/latest/querying/basics/#staleness). A matching last observation does not prove that the process is currently reachable. Keep scrape health and missing-member evidence alongside the group count.
