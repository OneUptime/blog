# How to Keep Grafana Exemplar Markers Aligned When Displaying Latency in Milliseconds

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Grafana, Prometheus, Exemplars, Observability

Description: Keep latency queries and exemplar observations in the same unit, then use Grafana formatting to show subsecond durations in milliseconds.

A latency panel can show a perfectly reasonable percentile line while its exemplar markers sit almost on the horizontal axis. If the query starts with `1000 *`, check the units before investigating trace ingestion.

For a histogram measured in seconds, keep the percentile expression in seconds and select Grafana's **seconds (s)** unit. Grafana can format subsecond values as milliseconds while the line and exemplar observations retain compatible coordinates. Selecting **milliseconds (ms)** for raw second values does not perform that conversion correctly.

## Check which values were multiplied

Consider a classic histogram named `http_request_duration_seconds`. This query produces a P95 duration in seconds:

```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(http_request_duration_seconds_bucket{job="checkout"}[5m])
  )
)
```

The `le` label must survive the aggregation because it identifies classic histogram bucket boundaries. The result is an estimated percentile over the observation window, following the [Prometheus histogram function semantics](https://prometheus.io/docs/prometheus/latest/querying/functions/#histogram_quantile).

Multiplying that expression by 1000 converts its result to milliseconds. It does not convert stored exemplars. Prometheus retrieves those through a separate endpoint: its [exemplar query implementation](https://github.com/prometheus/prometheus/blob/main/web/api/v1/api.go) extracts metric selectors from the expression and selects stored observations, rather than evaluating the expression's arithmetic on each exemplar.

For example, a 0.25-second exemplar remains `0.25` even when a percentile result of 0.30 seconds becomes `300`. Plotting both on one numerical axis makes the marker appear far below the line.

An exemplar also represents an individual observation. It does not have to sit on the P95 curve after the units are corrected. “Aligned” means the values share a meaningful scale, not that every marker coincides with the percentile.

## Let Grafana format seconds

Edit the time series panel and make these changes:

1. Remove the `1000 *` conversion from the latency expression.
2. Select the **Range** query type and enable **Exemplars**. Grafana's [query editor documentation](https://grafana.com/docs/grafana/latest/datasources/prometheus/query-editor/) states that exemplars are unavailable for Instant queries.
3. Under **Standard options**, set **Unit** to **seconds (s)**.
4. Inspect field overrides and transformations for additional multipliers, conflicting units, or separate axes introduced during earlier troubleshooting.

Grafana's [standard options](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/configure-standard-options/) control presentation without changing the underlying values. Its [seconds formatter](https://github.com/grafana/grafana/blob/main/packages/grafana-data/src/valueFormats/dateTimeFormatters.ts) displays values from 0.001 seconds up to, but excluding, 1 second in milliseconds. A raw `0.25` therefore displays as `250 ms`.

This fragment uses the classic panel JSON shape; merge these settings into your existing panel rather than importing it as a complete dashboard:

```json
{
  "fieldConfig": {
    "defaults": {
      "unit": "s"
    }
  },
  "targets": [
    {
      "refId": "A",
      "expr": "histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket{job=\"checkout\"}[5m])))",
      "range": true,
      "instant": false,
      "exemplar": true
    }
  ]
}
```

The formatter automatically chooses an appropriate duration unit. Values above the subsecond range can display in seconds, so this is not a promise that every axis label will always end in `ms`. Do not add a custom `ms` suffix to second values: that changes the label without fixing the magnitude.

## Compare the raw exemplar with the panel

Query a window containing a known request. This Bash example checks the last 15 minutes against a locally reachable Prometheus; replace the URL and selector for your deployment:

```bash
end=$(date +%s)
start=$((end - 900))
curl -fsS -G 'http://localhost:9090/api/v1/query_exemplars' \
  --data-urlencode 'query=http_request_duration_seconds_bucket{job="checkout"}' \
  --data-urlencode "start=$start" \
  --data-urlencode "end=$end"
```

The [exemplar API](https://prometheus.io/docs/prometheus/latest/querying/api/#querying-exemplars) returns each exemplar's `value`, timestamp, and labels. Find a known trace and compare its recorded observation with the panel tooltip. A value of `0.25` should mean 250 milliseconds in this example. An empty response calls for an ingestion, retention, or time-window investigation; a formatter cannot restore absent data.

Finally, compare the original instrumentation unit with the metric name. If the application actually records milliseconds, both the histogram boundaries and exemplar observations must use that unit. Do not reinterpret them as seconds just because a dashboard recipe uses a `_seconds` metric. Prometheus [recommends base units and consistent metric naming](https://prometheus.io/docs/practices/naming/). Keeping that convention through collection and querying makes display-only unit changes much easier to verify.
