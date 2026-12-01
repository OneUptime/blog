# How to Combine PromQL Alert Conditions When One Side Has No Labels

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, PromQL, Alerting, Monitoring

Description: Combine a labeled alert condition with a global unlabeled condition using explicit vector matching, while avoiding Boolean and missing-data traps.

Two PromQL expressions each return data, but joining them with `and` produces nothing. A common cause is a mismatch between a per-instance result on one side and an aggregate with no labels on the other.

For example, you want to alert on overloaded queues only while the worker pool is short of capacity. The queue condition returns an `instance` label. A global `sum` of available workers returns a single sample with an empty label set. The conditions cannot match under the default label comparison.

## Inspect each side before changing the query

These are illustrative application gauges, not built-in Prometheus metrics:

```promql
queue_depth{job="workers"} > 50
```

```promql
sum(worker_available{job="workers"}) < 2
```

Assume the first expression returns `{job="workers", instance="a"}` with a value of 80. If only one worker is available, the second returns `{}` with a value of one.

The second result is an instant vector containing one unlabeled sample. It is not a scalar merely because it contains one value. That distinction matters because the logical set operators work on instant vectors. The [PromQL type reference](https://prometheus.io/docs/prometheus/latest/querying/basics/#expression-language-data-types) describes these result types.

## Match on an empty set of labels

When the right side intentionally represents a global gate, use an empty matching list:

```promql
(queue_depth{job="workers"} > 50)
and on ()
(sum(worker_available{job="workers"}) < 2)
```

`on ()` tells Prometheus to compare no label names. Any existing right-hand sample therefore matches the left-hand samples. The result retains the overloaded queues and their values. If the right-hand comparison is false, it returns no samples and the intersection is empty.

The [operator documentation](https://prometheus.io/docs/prometheus/latest/querying/operators/#logicalset-binary-operators) defines `and` as a membership operation. It keeps matching left-hand samples rather than combining their numeric values. This makes it suitable for a gate as long as the right side is filtered by its condition.

No `group_left` modifier is needed for `and`. Group modifiers solve cardinality relationships for arithmetic and comparison operations; set operators already have their own matching behavior.

## Do not turn the gate into a Boolean value

This superficially similar expression has a different result:

```text
(queue_depth{job="workers"} > 50)
and on ()
(sum(worker_available{job="workers"}) < bool 2)
```

When two workers are available, the right side still contains a sample, now with value zero. Since `and` checks existence rather than truthiness, it still passes the overloaded queue through.

Use a filtering comparison on the right, as in the working query. If you already have a recorded zero-or-one gate, filter it explicitly with `== 1` before intersecting it with your alert condition.

## Keep the gate within its intended scope

A global sum across every cluster may suppress an outage in one cluster because healthy workers exist elsewhere. If each cluster has its own worker pool, preserve that identity on the right and match on it:

```promql
(queue_depth{job="workers"} > 50)
and on (cluster)
(sum by (cluster) (worker_available{job="workers"}) < 2)
```

This assumes both metrics actually carry the same cluster label. Inspect their table results first; an empty or absent cluster label can accidentally join unrelated data. If capacity is isolated by tenant, region, or service, those labels may also belong in the grouping and match list.

The match key should follow the capacity boundary of the system, not whichever labels happen to make the query return a result.

## Put the completed condition in the alert rule

For a genuinely global worker pool, a minimal rule is:

```yaml
groups:
  - name: worker-pool
    rules:
      - alert: QueueBacklogWithInsufficientWorkers
        expr: |
          (queue_depth{job="workers"} > 50)
          and on ()
          (sum(worker_available{job="workers"}) < 2)
        for: 5m
        annotations:
          summary: "Queue backlog on {{ $labels.instance }}"
```

Prometheus treats each returned label set as an active alert instance. The `for` period applies to continued presence of that result, as explained in the [alerting-rule documentation](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/).

Test three cases before rollout: an overloaded queue with insufficient capacity, an overloaded queue with sufficient capacity, and missing capacity telemetry. In the last case the gate may disappear, so the combined alert can become inactive. Add a separate telemetry-absence alert if losing that metric needs attention. Missing capacity data should not silently become evidence that the worker pool is healthy.
