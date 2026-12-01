# How to Estimate Per-Tenant Metric Cardinality from Actual Label Combinations

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Metrics Cardinality, Multi-Tenant Observability, Capacity Planning

Description: Estimate per-tenant metric cardinality from observed label tuples, then account for replicas, histogram representation, observation windows, and planned tenant growth.

Multiplying the number of routes, methods, and status codes gives a possible combination count. It does not tell you how many combinations a tenant actually produces. Routes constrain methods, failures occur on particular operations, and different tenants exercise different features.

Build the estimate from observed tuples first. Then count the physical series those tuples create, including target identity and metric representation. Keep these quantities separate so a capacity spreadsheet does not multiply a replica or histogram factor twice.

## Define the identity you are counting

In this example, a tenant is identified by the application label `tenant_id`. The logical tuple is `(route, method, status)`. The physical Prometheus identity includes the metric name and every stored label, including `job` and `instance`. Changing any identifying label creates a different series. [Prometheus data model](https://prometheus.io/docs/concepts/data_model/).

Consider these three tuples observed for Acme:

| Route | Method | Status |
| --- | --- | --- |
| `/catalog` | GET | 200 |
| `/checkout` | POST | 200 |
| `/checkout` | POST | 500 |

There are two route values, two methods, and two statuses. Their product is eight, but only three tuples occurred. Eight is an upper bound for these chosen dimensions and observed value domains, not an estimate of the full physical series count.

## Count observed tuples and physical series separately

For the counter `tenant_requests_total`, count actual visible series:

```promql
count by (tenant_id) (
  tenant_requests_total{job="api",tenant_id!=""}
)
```

This counts the counter's input series, not requests. A series with a value of zero still contributes one. The `tenant_id!=""` matcher excludes missing or empty tenant labels; inventory that excluded data separately as shared or unattributed telemetry.

Now collapse only the target dimensions for analysis, retaining the complete logical tuple:

```promql
count by (tenant_id) (
  count by (tenant_id, route, method, status) (
    tenant_requests_total{job="api",tenant_id!=""}
  )
)
```

The inner aggregation creates one result per observed tuple. The outer aggregation counts tuples per tenant. This query does not delete or modify stored labels. Add any other dimension that belongs in your logical contract; omitting `region`, for example, intentionally merges regional copies. [PromQL aggregation operators](https://prometheus.io/docs/prometheus/latest/querying/operators/).

A native Prometheus 3.16.0 test scraped two local targets. Acme's three tuples existed on both targets. Beacon's two tuples existed on only one:

| Tenant | Product of observed value counts | Actual logical tuples | Counter series |
| --- | ---: | ---: | ---: |
| Acme | 8 | 3 | 6 |
| Beacon | 4 | 2 | 2 |

A fleet-wide replica multiplier of two would overcount Beacon. Count where each tenant's tuples really appear, then model any planned placement changes explicitly.

## Include the representation of each metric

The fixture also exposed a classic duration histogram for each counter tuple. It had three finite boundaries, `0.1`, `0.5`, and `1`, plus `+Inf`. Four bucket series, one sum, and one count produced six histogram series per tuple per target. The separate request counter added one more.

That gave Acme `3 × 2 × 7 = 42` physical series and Beacon `2 × 1 × 7 = 14`. These values were checked against this bounded selector:

```promql
count by (tenant_id) (
  {job="api",tenant_id!="",
   __name__=~"tenant_requests_total|tenant_request_duration_seconds_(bucket|sum|count)"}
)
```

This already includes target replication and all selected histogram components. Do not multiply its result by seven again.

The multiplier applies to this explicit classic representation. Native histograms use composite samples, and exporters may expose additional series such as creation timestamps. Inspect what your ingestion path actually stores instead of transferring this factor to another representation. [Histogram representations](https://prometheus.io/docs/concepts/metric_types/#histogram).

## Use a representative observation window

An instant query is a snapshot governed by lookback and staleness, not a complete inventory of all tenant behavior. Include peak traffic, rare error paths, scheduled jobs, and deployment transitions in your observation period.

For one metric name, count identities with samples during a window:

```promql
count by (tenant_id) (
  count_over_time(tenant_requests_total{job="api",tenant_id!=""}[1m])
)
```

The one-minute window matched the small local test and returned Acme six and Beacon two. Use an appropriately longer window for production and repeat the check per metric name. A window union counts historical identities too, so compare it with repeated current counts before treating it as a simultaneous capacity requirement. [Range-vector functions](https://prometheus.io/docs/prometheus/latest/querying/functions/).

Do not use the number of entries returned by `/api/v1/series` as proof of sample activity within that window. Its metadata results can include identities without samples in the requested interval. [HTTP API caveats](https://prometheus.io/docs/prometheus/latest/querying/api/).

## Project growth without inventing combinations

Group tenants by measured behavior, such as enabled features and placement. For an illustrative plan containing twelve Acme-like tenants and eight Beacon-like tenants, this selected metric scope would contribute:

```text
12 × 42 + 8 × 14 = 616 series
616 × 1.25 = 770 series with an illustrative 25% allowance
```

The allowance is a planning choice, not a Prometheus recommendation. Add other metric families, shared infrastructure, recording-rule outputs, and deployment overlap separately. Validate the forecast against representative high-usage tenants and expected changes in routing or replica placement.

The local checks verified tuple counts, replica effects, classic histogram expansion, and the single-metric window query. They did not measure memory or storage consumption. Query-layer deduplication and upstream cardinality caps can also change what a backend query exposes. Use the same ingestion and query scope as your capacity target, and check scrape failures or overflow before interpreting a small observed count as spare capacity.
