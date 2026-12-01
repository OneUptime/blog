# How to Find Applications That Never Expose a Tenant Label Using PromQL

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, PromQL, Monitoring, Observability

Description: Find applications with no tenant-labeled series by subtracting application identities, and distinguish current missing labels from absence throughout a chosen time window.

A selector such as `http_requests_total{tenant=""}` finds series without a populated tenant label. It does not find applications that never expose that label. An application might publish both tenant-specific traffic and unlabeled health-check traffic, so one unlabeled series does not establish an instrumentation failure.

To answer the application-level question, build two sets: applications observed in the metric family, and applications observed with a nonempty tenant. Subtract the second set from the first.

## Define which metrics and identities count

The examples assume `http_requests_total` carries `cluster` and `app`, and that tenant attribution is expected for this metric. Adjust those names and the scrape job to your environment.

Use a metric family with a clear tenant contract. Runtime metrics such as process CPU or garbage collection often have no meaningful tenant dimension. Scanning every metric can flag applications that correctly expose tenant labels only on request metrics.

The [Prometheus data model](https://prometheus.io/docs/concepts/data_model/) considers an empty label value equivalent to a missing label. A `tenant!=""` matcher therefore selects series with a nonempty tenant value. An empty tenant is not a separate category you can reliably distinguish from an absent label using this model.

## Compare application sets at the current timestamp

```promql
group by (cluster, app) (
  http_requests_total{job="api", app!=""}
)
unless on (cluster, app)
group by (cluster, app) (
  http_requests_total{job="api", app!="", tenant!=""}
)
```

`group` collapses all matching series into one sample per application identity. `unless` removes identities present on the right. Its remaining samples have value one and identify applications without a currently visible tenant-labeled series.

The [set-operator reference](https://prometheus.io/docs/prometheus/latest/querying/operators/#logicalset-binary-operators) defines `unless` as this complement operation. It does not compare the underlying counter values. An application with zero recorded requests can still appear if the counter series exists.

Consider these observations:

| Application | Unlabeled series | Tenant-labeled series | Selected? |
|---|---|---|---|
| checkout | yes | yes | no |
| search | yes | no | yes |
| billing | no | yes | no |
| reports | no telemetry | no telemetry | absent |

The last row is a separate monitoring problem. Without an independent application inventory, PromQL cannot infer that reports should exist from a metric it has never observed.

## Give “never” an explicit time window

An instant query answers what is visible now, subject to lookback and staleness. A restart or rollout can remove tenant-bearing series temporarily. To find applications that had observations but no tenant-bearing observations anywhere in the last day, add a range function on both sides:

```promql
group by (cluster, app) (
  present_over_time(
    http_requests_total{job="api", app!=""}[24h]
  )
)
unless on (cluster, app)
group by (cluster, app) (
  present_over_time(
    http_requests_total{job="api", app!="", tenant!=""}[24h]
  )
)
```

`present_over_time` marks each series that has a sample within the selected interval. Grouping then collapses historical series into application identities. The [range-function documentation](https://prometheus.io/docs/prometheus/latest/querying/functions/#aggregation_over_time) describes this presence calculation.

Suppose checkout emitted a tenant-labeled series this morning, then stopped exposing it after deployment. The daily query excludes checkout because it did expose the label within the day. The instant query may select it now. Both results can be correct; use the instant query to investigate the current regression and the historical query to find persistent absence.

“Never” here means never observed during the chosen interval in the queried data. It does not mean never in the application's lifetime. Retention, scrape failures, and relabeling can all limit that evidence.

## Decide whether the requirement applies to every instance

Grouping only by application deliberately ignores instance-level inconsistency. One correctly instrumented replica is enough to remove the entire application from the result.

If every replica must carry the label, add `instance` to both groupings and to the `unless on` list. If tenant attribution applies only to a particular route, add the same route filter on both sides. Avoid changing the scope on just one side, which can let unrelated traffic satisfy the requirement.

Do not add tenant labels indiscriminately to fix the query. Labels create separate time series, and an unbounded tenant population can significantly increase cardinality. First confirm which metrics need tenant attribution and whether the label is removed intentionally before storage.

Finally, test a mixed application, a wholly unlabeled application, and an application whose tenant series disappeared recently. Those cases show whether your query matches the policy you actually want to enforce, while a separate inventory or scrape-health check covers applications missing altogether.
