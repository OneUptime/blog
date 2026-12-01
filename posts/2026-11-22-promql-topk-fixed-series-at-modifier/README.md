# How to Keep PromQL topk Graphs to a Fixed Set of Series with the @ Modifier

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, PromQL, Monitoring, Observability

Description: Freeze the membership of a PromQL topk graph while keeping each selected series' values moving through the dashboard time range.

A dashboard asks for the five busiest services, but its legend contains twenty names. The query can be correct: different services enter the top five at different evaluation times. What you want is one selection of services and a graph of their changing values.

Prometheus introduced the `@` modifier for this use case. The [original announcement](https://prometheus.io/blog/2021/02/18/introducing-the-@-modifier/) explains the changing-membership problem. Use the current language reference for deployment requirements; the feature-flag instructions in that 2021 announcement describe its historical introduction.

## Separate the ranking from the graph

Assume `http_requests_total` is a counter with a `service` label. Start with a request-rate graph:

```promql
sum by (service) (
  rate(http_requests_total{job="api"}[5m])
)
```

Wrapping that expression in `topk(5, ...)` selects winners independently at every graph step. Instead, calculate the ranking at the end of the range and use it as a membership filter:

```promql
sum by (service) (
  rate(http_requests_total{job="api"}[5m])
)
and on (service)
topk(5,
  sum by (service) (
    rate(http_requests_total{job="api"}[30m] @ end())
  )
)
```

The left side provides the changing five-minute rates. The right side ranks services using thirty-minute rates at one fixed timestamp. `and` keeps the left-hand values for matching services; it does not replace those values with the ranking scores.

This example deliberately uses different windows. A longer ranking window can avoid choosing a service because of a brief final spike, while the shorter display window shows changes more clearly. That is a dashboard design choice, not a requirement of `@`.

According to the [querying reference](https://prometheus.io/docs/prometheus/latest/querying/basics/), `end()` is the range query's end timestamp for every step. For an instant query it is simply that query's evaluation timestamp. Put `@` immediately after the selector or subquery it modifies, as shown inside `rate`; it is not a modifier attached to `topk` itself.

## Understand the membership guarantee

Consider two queues:

| Minute | Queue A | Queue B |
|---|---:|---:|
| 0 | 100 | 10 |
| 1 | 80 | 50 |
| 2 | 20 | 90 |

A changing `topk(1, worker_queue_depth)` graph includes A early and B later. A fixed selection at minute two chooses B, so the graph shows B's sequence of 10, 50, and 90. It does not show the maximum value across all queues at each minute.

You can reproduce that distinction with a fixed Unix timestamp:

```promql
worker_queue_depth
and on (queue)
topk(1, worker_queue_depth @ 120)
```

Here `120` is suitable only for synthetic data beginning at the Unix epoch. In a real investigation, replace it with the timestamp at which you want to choose winners. This is useful when comparing several dashboards against the same incident checkpoint.

The [operator documentation](https://prometheus.io/docs/prometheus/latest/querying/operators/#aggregation-operators) defines `topk` as selecting input samples while retaining their labels. Five is an upper bound, not a guarantee of five visible lines: there may be fewer candidates, or a selected service may have no data during part of the range. Freezing membership does not fill gaps.

## Keep both sides at the same identity level

In the request example, both sides aggregate by `service`. If your environment reuses a service name across clusters, preserve the cluster on both sides:

```promql
sum by (cluster, service) (
  rate(http_requests_total{job="api"}[5m])
)
and on (cluster, service)
topk(5,
  sum by (cluster, service) (
    rate(http_requests_total{job="api"}[30m] @ end())
  )
)
```

This ranks five cluster-service pairs across the selected data. If you want five services per cluster, change the ranking to `topk by (cluster) (5, ...)`. Those are different questions, so name the panel accordingly.

Avoid matching only on `service` while leaving `instance` or `method` on the left unless you intentionally want every matching detail series. A membership filter can select five service identities and still produce many instance lines.

## Check the result before changing the panel

Run the right-hand expression as an instant query at the intended end timestamp and inspect its labels. Then query the complete expression over a range that includes a change in the winners. The returned membership should remain within that fixed candidate set, while the values still vary.

Finally, move the dashboard end time. A new end time can produce a new set of winners; that is expected. If incident comparison requires the same membership after refreshes, use a fixed timestamp instead of `end()`. The choice should match the question the dashboard is supposed to answer.
