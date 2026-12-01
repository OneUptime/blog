# How to Preserve the Winning Series Labels When Taking a PromQL Maximum

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, PromQL, Monitoring, Observability

Description: Use topk or a comparison against a grouped maximum to identify the source series behind a maximum value without losing its diagnostic labels.

A queue dashboard says the largest backlog is 800 messages, but it no longer tells you which worker owns that backlog. The query probably aggregated away the very label you need to investigate.

There are two useful questions here: which single series should represent each group, and which series are tied for the maximum? Choose the query based on that distinction before adding labels to an aggregation.

## Why adding another grouping label changes the answer

Assume an application exports a gauge called `worker_queue_depth`, with `service`, `instance`, and `zone` labels. These names describe an example application metric; replace them with your own instrumentation.

```promql
max by (service) (worker_queue_depth)
```

This returns the largest value for each service. The output has the service identity, but `instance` and `zone` have been removed. That is the intended behavior of aggregation.

Changing the grouping to `max by (service, instance, zone)` does not recover the identity of the earlier winner. It asks for a maximum within every more-specific group. With one series per instance, that may simply return every original series.

The [aggregation reference](https://prometheus.io/docs/prometheus/latest/querying/operators/#aggregation-operators) distinguishes value-reducing aggregators such as `max` from selectors such as `topk`, which return selected input samples with their labels.

## Keep one winning series per service

Use a grouped `topk` selection:

```promql
topk by (service) (1, worker_queue_depth)
```

For example, with these samples:

```text
worker_queue_depth{service="checkout",instance="a",zone="east"} 40
worker_queue_depth{service="checkout",instance="b",zone="west"} 90
worker_queue_depth{service="search",instance="c",zone="east"} 20
```

The result selects instance `b` for checkout and instance `c` for search. Their `instance` and `zone` labels remain available for a table, legend, or diagnostic link.

If `service` names are reused across clusters, group by `(cluster, service)`. Otherwise, a worker in one cluster can displace a worker with the same service name in another cluster. The grouping identifies the competition; the output retains the chosen sample's other labels.

Do not rely on a particular winner when two series have equal values. `topk(1, ...)` expresses a request for one selected series, not a stable business tie-breaking rule such as alphabetically smallest hostname. A tied winner may change, and a range query can show different winners at different steps.

## Return every tied winner

If ties matter, compare each original series to its group's maximum:

```promql
worker_queue_depth
== on (service) group_left
max by (service) (worker_queue_depth)
```

The right side has one sample per service. The left side can have many instances per service, so `group_left` permits that relationship. The comparison filters out smaller values and retains equal values. It does not create a 0/1 result because there is no `bool` modifier.

For checkout workers with values 90 and 90, both are returned. If you expected one row and now see two, that is evidence of a tie, not a duplicate-query bug. Inspect whether the two series represent distinct workers or duplicate collection of the same worker.

The [vector matching rules](https://prometheus.io/docs/prometheus/latest/querying/operators/#vector-matching) require the right side to remain unique for the chosen key. The grouped maximum supplies that uniqueness. If you later replace it with a metadata metric, check for duplicates before reusing the comparison. Give a recording rule its own descriptive name if you need a reusable result.

## Distinguish a current winner from a historical peak

These examples operate at the query's evaluation timestamp. A range query repeats the selection at successive timestamps, so the result may contain more than one instance over the full graph.

If you want the largest value each worker reached during the last hour and the workers with the largest peaks, calculate each worker's peak first:

```promql
topk by (service) (
  1,
  max_over_time(worker_queue_depth[1h])
)
```

This keeps the labels of the worker whose hourly peak is highest. It does not tell you when the peak happened or which worker had the highest value at each moment. The [range-function documentation](https://prometheus.io/docs/prometheus/latest/querying/functions/#aggregation_over_time) describes the per-series operation; the outer selection compares those resulting peaks.

## Verify with ties and absent data

Check the query in table view using a small set of known instances. Test an ordinary winner, a tie, and a service with no samples. A missing group is absent, rather than a synthetic zero-valued worker.

For alerts, consider whether selecting just one winner hides additional unhealthy workers. `worker_queue_depth > 500` is often a better paging expression when every overloaded worker needs investigation. A winner query is particularly useful for ranking and diagnosis; its selection rule should not accidentally become your definition of health.
