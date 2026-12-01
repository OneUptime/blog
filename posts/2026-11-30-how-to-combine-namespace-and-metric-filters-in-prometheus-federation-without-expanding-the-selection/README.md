# How to Combine Namespace and Metric Filters in Prometheus Federation Without Expanding the Selection

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, PromQL, Kubernetes, Observability

Description: Combine namespace and metric-name matchers in one federation selector, avoid accidental unions, and verify the exact series allowed through before deploying a scrape change.

Suppose the global Prometheus should receive two HTTP metrics from the `payments` namespace. You add one federation selector for the namespace and another for the metric names. The scrape succeeds, but its payload suddenly includes unrelated metrics and other namespaces.

The mistake is the relationship between selectors. Matchers inside one selector must all match. Separate `match[]` parameters select a union. Writing the requirement as one complete selector prevents an unexpectedly broad scrape.

## Put the whole requirement in one selector

This configuration is broader than the requirement:

```yaml
params:
  'match[]':
    - '{namespace="payments"}'
    - '{__name__=~"http_requests_total|http_request_duration_seconds_count"}'
```

It selects every metric with `namespace="payments"`, plus either named HTTP metric from any namespace. The second entry does not refine the first entry.

Use this instead:

```yaml
params:
  'match[]':
    - '{namespace="payments",__name__=~"http_requests_total|http_request_duration_seconds_count"}'
```

Prometheus documents the union of separate parameters in the [federation guide](https://prometheus.io/docs/prometheus/latest/federation/). Its [selector reference](https://prometheus.io/docs/prometheus/latest/querying/basics/#instant-vector-selectors) explains label matching, including `__name__` as the metric-name label.

For these five illustrative input series, the difference is visible:

| Metric | Namespace | Separate selectors | Combined selector |
|---|---|---|---|
| `http_requests_total` | payments | Included | Included |
| `http_request_duration_seconds_count` | payments | Included | Included |
| `queue_depth` | payments | Included | Excluded |
| `http_requests_total` | inventory | Included | Excluded |
| `http_request_duration_seconds_count` | inventory | Included | Excluded |

The regex alternation matches either complete metric name. Prometheus label regexes are fully anchored, so it will not also match a longer name merely because that name contains `http_requests_total` as a substring.

## Inspect the source before changing the destination

First confirm the labels as they are stored in the source Prometheus. Kubernetes labels are not automatically present on every metric: relabeling, exporters, and recording-rule aggregation determine the final label set.

Query the exact selector at the source:

```promql
{namespace="payments",__name__=~"http_requests_total|http_request_duration_seconds_count"}
```

Then group the matching series to inspect the dimensions:

```promql
count by (__name__, namespace) (
  {namespace="payments",__name__=~"http_requests_total|http_request_duration_seconds_count"}
)
```

Use the table view while developing the selector. A zero-result query might mean a missing namespace label, a different metric name, or no fresh samples; it does not mean the filter is inherently invalid. The [querying guide's operational advice](https://prometheus.io/docs/prometheus/latest/querying/basics/#avoiding-slow-queries-and-overloads) recommends narrowing queries before drawing large graphs.

Now test the actual federation endpoint:

```bash
source_url='http://127.0.0.1:9090'

curl --silent --show-error --fail-with-body --get \
  "$source_url/federate" \
  --data-urlencode 'match%5B%5D={namespace="payments",__name__=~"http_requests_total|http_request_duration_seconds_count"}'
```

Replace the address with your source or local port-forward. `match%5B%5D` is the encoded query parameter name; curl encodes the selector value. Check the sample labels and names, including an example you expect to be excluded. Testing only one included series can miss an accidental union.

## Make each additional selector independently safe

If `inventory` should contribute only its request counter, express that as a second complete requirement:

```yaml
scrape_configs:
  - job_name: federation-http
    honor_labels: true
    metrics_path: /federate
    params:
      'match[]':
        - '{namespace="payments",__name__=~"http_requests_total|http_request_duration_seconds_count"}'
        - 'http_requests_total{namespace="inventory"}'
    static_configs:
      - targets: ['source-prometheus.internal:9090']
```

The union is now intentional: each selector limits both the namespace and the metric names it contributes. When reviewing a configuration, read every list item as a standalone permission to include series.

Avoid replacing the positive namespace match with `namespace!="development"` unless missing namespace labels should also be included. A matcher that accepts an empty label value can select series where the label is absent. Likewise, `namespace=~".*"` does not require a meaningful namespace value.

## Verify selection and ingestion separately

Check the complete destination file with `promtool check config prometheus.yml`, deploy it, and inspect the federation target. A healthy target confirms a successful scrape; query the destination series to confirm the intended content.

If you need to reduce network traffic, narrow `match[]` at the source request. Destination `metric_relabel_configs` can discard samples after retrieval, but those samples have already crossed the network. The [scrape configuration reference](https://prometheus.io/docs/prometheus/latest/configuration/configuration/) describes where metric relabeling belongs in ingestion.

A local Prometheus 3.16.0 fixture confirmed that the combined selector returned only the two intended `payments` HTTP series, while separate selectors also returned excluded names and namespaces. Keep that included-and-excluded test pair when extending the configuration: it catches the selection error that a successful scrape alone cannot reveal.
