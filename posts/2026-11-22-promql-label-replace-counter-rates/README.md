# How to Apply label_replace to Counter Rates Without an Unnecessary PromQL Subquery

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, PromQL, Monitoring, Observability

Description: Calculate counter rates before rewriting labels so PromQL uses stored counter samples directly and preserves reset handling before aggregation.

You want request rates grouped by a service name extracted from another label. An initial attempt calls `label_replace` on a counter and then appends `[5m]` before passing the result to `rate`. Prometheus rejects that expression because an ordinary range selector cannot be attached to a function result.

A subquery can make that shape syntactically valid, but label rewriting usually does not need to happen before the rate calculation. Calculate each original counter's rate first, then rewrite the labels on the resulting instant vector.

## Start with the counter's own sample history

Assume an application exposes `http_requests_total` with job labels such as `checkout:blue` and `checkout:green`. The text before the colon identifies the service; the suffix identifies a deployment.

```promql
label_replace(
  rate(http_requests_total{job=~"[^:]+:.+"}[5m]),
  "service", "$1", "job", "([^:]+):.+"
)
```

`rate` consumes the counter's stored samples in the five-minute range and returns an instant vector. `label_replace` then extracts the service name from the job label. The numeric values remain request rates; the new label makes them easier to group and display.

The [function reference](https://prometheus.io/docs/prometheus/latest/querying/functions/#label_replace) specifies an instant-vector input for `label_replace`. That fits the result of `rate` directly. The [querying reference](https://prometheus.io/docs/prometheus/latest/querying/basics/#range-vector-selectors) explains the different roles of a range selector and a subquery.

## Recognize the tempting workaround

This expression shape is invalid:

```text
rate(label_replace(http_requests_total, ...)[5m])
```

The ordinary `[5m]` selector belongs on a vector selector, not on the result of `label_replace`. Replacing it with `[5m:30s]` creates a subquery that evaluates the inner expression every thirty seconds. That adds an evaluation grid between the stored counter history and `rate`.

The new grid may reuse earlier samples, miss changes between evaluation points, and change the observations available to reset detection. There are legitimate uses for subqueries, but extracting a service label after calculating the rate does not require one. Moving the label operation outward removes this extra choice of resolution.

This is also easier to inspect: first check a rate for one instance, then check its extracted label, and only then add aggregation. Each step has a clear purpose.

## Aggregate after each original series has its rate

To combine deployments into one service rate:

```promql
sum by (service) (
  label_replace(
    rate(http_requests_total{job=~"[^:]+:.+"}[5m]),
    "service", "$1", "job", "([^:]+):.+"
  )
)
```

If one deployment restarts while another continues, their counters must be interpreted independently before their rates are added. Summing the counters first can hide a reset behind increases from another series.

The [rate documentation](https://prometheus.io/docs/prometheus/latest/querying/functions/#rate) specifically recommends calculating rates before aggregation. Its result is a per-second estimate over the range, including reset handling and boundary extrapolation; it is not simply the last counter value divided by five minutes.

If your service names are reused across clusters, preserve that boundary:

```promql
sum by (cluster, service) (
  label_replace(
    rate(http_requests_total{job=~"[^:]+:.+"}[5m]),
    "service", "$1", "job", "([^:]+):.+"
  )
)
```

Choose the rate window based on scrape cadence and the responsiveness you need. A label transformation does not justify shrinking it until only one counter sample remains; a rate needs enough observations to calculate a change.

## Check the extraction assumptions

The selector in these examples admits only jobs with nonempty text on both sides of a colon. The extraction pattern uses the first colon as the separator. If your naming scheme allows colons inside service names, choose another pattern or expose `service` directly in instrumentation.

When a `label_replace` regular expression does not match, the original series is returned unchanged. That can leave an absent service label and cause unrelated unmatched series to collapse together during `sum by (service)`. The explicit selector reduces that risk, but it also excludes nonconforming jobs. Audit those jobs separately instead of silently assuming they do not exist.

Also check whether the metric already has a `service` label. A successful replacement writes the destination label, so an existing value can be overwritten. Use a separate destination such as `derived_service` while validating a migration.

## Verify a reset before reusing the query

Test two instances of the same service, with one counter resetting inside the selected window. Confirm that the rate calculation still happens independently for both original label sets and that the final sum contains the intended service identity.

Inspect an unmatched job and a service-name collision as well. These checks distinguish numeric correctness from label correctness: the rate can be accurate while the grouping combines the wrong applications. Once both are sound, a recording rule can reuse the final expression without introducing a subquery merely to rearrange labels.
