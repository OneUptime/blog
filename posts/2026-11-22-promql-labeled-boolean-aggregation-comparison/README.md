# How to Return a Labeled 0 or 1 When Comparing Two PromQL Aggregations

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, PromQL, Monitoring, Observability

Description: Compare grouped Prometheus metrics with the bool modifier while preserving useful labels and treating missing matches explicitly.

A dashboard needs one row per service: one when its ready-worker count matches the desired count, and zero otherwise. A normal PromQL equality comparison does not produce that table. It filters away mismatches and retains the left-hand values of matches.

Use the `bool` modifier for a numeric comparison result, then decide separately how missing telemetry should behave. A false comparison and an impossible comparison are different states.

## Keep the same identity labels on both aggregations

Assume your application exports two float gauges, `worker_ready_count` and `worker_desired_count`, with `cluster`, `service`, and `pool` labels. Each pool reports its own count, so summing pools gives a service total. Do not use this summation if several exporters repeat the same whole-service total.

```promql
sum by (cluster, service) (worker_ready_count)
== bool on (cluster, service)
sum by (cluster, service) (worker_desired_count)
```

The output contains the matching `cluster` and `service` labels, with value one for equality and zero for inequality. Aggregation has intentionally removed the pool label. The [comparison reference](https://prometheus.io/docs/prometheus/latest/querying/operators/#comparison-binary-operators) explains that `bool` changes a comparison from filtering to zero-or-one output for matched elements.

An example makes the difference clear:

| Service | Ready total | Desired total | Boolean result |
|---|---:|---:|---:|
| checkout | 3 | 3 | 1 |
| search | 2 | 4 | 0 |
| billing | missing | 2 | absent |

Without `bool`, checkout would return its ready count of three, search would disappear, and billing would still be absent. The modifier changes the values of comparisons that can be made; it does not supply missing operands.

## Do not accidentally remove the labels first

An ungrouped `sum(worker_ready_count)` collapses every series into one total. Comparing two such totals can produce a useful global indicator, but it cannot retain service identities that were removed by the aggregation.

Likewise, grouping one side by service and the other by instance does not establish a meaningful comparison. First choose the entity being compared, then build both sides at that level. Inspect their table results before adding `bool`.

The [data model](https://prometheus.io/docs/concepts/data_model/) treats each distinct label set as a separate series. Preserving cluster as well as service prevents identically named services in different clusters from being combined into one misleading result.

## Choose an explicit policy for missing ready counts

Sometimes the desired-count metric is authoritative inventory, and an absent ready-count series intentionally means zero ready workers. In that specific instrumentation model, build zero-valued fallback samples from the desired side:

```promql
(
  sum by (cluster, service) (worker_ready_count)
  or on (cluster, service)
  (0 * sum by (cluster, service) (worker_desired_count))
)
== bool on (cluster, service)
sum by (cluster, service) (worker_desired_count)
```

The multiplication creates zeros with inventory labels. The `or` retains actual ready counts where present and fills only unmatched inventory identities. Billing now compares zero ready workers with two desired workers and returns zero.

Do not use this fallback when an absent metric means a failed scrape or broken exporter. In that situation, zero would conceal uncertainty behind a seemingly precise measurement. Keep the comparison absent and alert separately on telemetry health or missing expected series.

The fallback also cannot invent a service missing from both operands. Your inventory must come from a source that remains available when the monitored workers fail.

## Detect missing operands separately

This query lists desired-count identities with no matching ready-count result:

```promql
sum by (cluster, service) (worker_desired_count)
unless on (cluster, service)
sum by (cluster, service) (worker_ready_count)
```

Reverse the operands to find ready-count identities missing from the desired inventory. These queries help diagnose label changes, incomplete rollout, and collection gaps before you decide whether a zero fallback is appropriate.

For dashboards, preserve a visible “no data” state unless the fallback is an intentional part of the metric contract. A green equality row with both counts equal to zero can be correct for a deliberately scaled-down service; if at least one worker is required, add that separate requirement.

## Filter the Boolean result before alerting

A Boolean comparison returns both zero-valued and one-valued samples. Prometheus alerting activates on returned series, not on a language-style true/false interpretation of their values. The [alerting documentation](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/) makes that membership rule explicit.

If one means healthy, an alert expression should filter the completed comparison with `== 0`. Keep missing-data alerts separate. Test equality, inequality, a missing left operand, and a missing right operand before deploying the rule; those four cases expose most surprises in a labeled status indicator.
