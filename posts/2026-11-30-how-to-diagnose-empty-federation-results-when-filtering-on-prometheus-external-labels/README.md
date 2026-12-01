# How to Diagnose Empty Federation Results When Filtering on Prometheus External Labels

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, PromQL, Observability

Description: Explain why a cluster label visible in a federation response may not work in match[] selectors, and distinguish stored labels from external labels before changing configuration.

You see `cluster="west"` in a Prometheus federation response. You add that label to the request selector, expecting a narrower result, and the response becomes empty. Removing the label makes the samples reappear.

This happens when `cluster` is an external label rather than a label stored on the source series. Federation selects local series first and adds external labels afterward. A label visible in the response is therefore not necessarily available to the selector that produced it.

## Locate the label's origin

A source configuration might contain:

```yaml
global:
  external_labels:
    cluster: west
```

Prometheus uses external labels when communicating with external systems, including federation. This setting does not rewrite every locally stored series. The [configuration reference](https://prometheus.io/docs/prometheus/latest/configuration/configuration/) describes that scope.

A simplified data path is:

```mermaid
flowchart LR
    A[match selectors] --> B[Select locally stored series]
    B --> C[Read current samples]
    C --> D[Attach missing external labels]
    D --> E[Encode federation response]
```

This ordering is visible in the [Prometheus 3.16.0 federation handler](https://github.com/prometheus/prometheus/blob/v3.16.0/web/federate.go): storage selection precedes external-label attachment. The local checks for this article used that release.

## Compare a local query with the federation response

Use the source URL or a local port-forward and an actual scrape job:

```bash
source_url='http://127.0.0.1:9090'

curl --silent --show-error --fail-with-body --get \
  "$source_url/api/v1/query" \
  --data-urlencode 'query=up{job="demo"}'
```

Inspect the `metric` object in the JSON response. If it contains `job` and `instance` but no `cluster`, the selected local series does not have that label. The [instant-query API](https://prometheus.io/docs/prometheus/latest/querying/api/#instant-queries) exposes the labels associated with the query result.

Now request the same series through federation:

```bash
curl --silent --show-error --fail-with-body --get \
  "$source_url/federate" \
  --data-urlencode 'match%5B%5D=up{job="demo"}'
```

The response can include `cluster="west"`. Finally, reproduce the empty selection:

```bash
curl --silent --show-error --fail-with-body --get \
  "$source_url/federate" \
  --data-urlencode 'match%5B%5D=up{job="demo",cluster="west"}'
```

For a source where `cluster` exists only in `external_labels`, the last selector cannot find the local series. A successful HTTP response with no sample lines is consistent with that mismatch. It does not establish a network failure or a broken exporter.

Check the source's loaded configuration as well as the file you intended to deploy. A stale configuration or a query sent to another replica can otherwise make these observations appear contradictory.

## Select sources and series at the appropriate place

If your goal is to collect the `west` cluster, configure the destination to scrape that source's endpoint. Select the desired locally stored metrics with `match[]`:

```yaml
scrape_configs:
  - job_name: federation-west
    honor_labels: true
    metrics_path: /federate
    params:
      'match[]':
        - 'up{job="demo"}'
    static_configs:
      - targets: ['prometheus-west.internal:9090']
```

The response carries the external cluster label into the destination. After ingestion, a destination query can use the label because it is now part of the ingested series:

```promql
up{cluster="west",job="demo"}
```

The [federation guide](https://prometheus.io/docs/prometheus/latest/federation/) recommends `honor_labels: true` to preserve source labels when they conflict with destination target labels. Keep the source label and the destination scrape job conceptually separate when inspecting results.

## Add a stored label only when local queries need it

If the source itself must query by cluster, add an appropriate label during ingestion or rule creation. For a simple static target, a source scrape configuration can attach it this way:

```yaml
scrape_configs:
  - job_name: demo
    static_configs:
      - targets: ['application.internal:8080']
        labels:
          cluster: west
```

This is a label-model change, not merely a federation repair. New label sets create new time series; historical samples are not retroactively relabeled. Review recording rules, joins, dashboards, and retention expectations before applying it across many jobs.

Do not assume `external_labels` will overwrite an existing stored cluster identity. When the series already carries a nonempty label of that name, federation preserves that value instead of replacing it with the global default. The configuration reference also states that external labels only fill labels not already present.

The local verification produced all three useful observations: no cluster label in the source query, a cluster label in the unfiltered federation response, and an empty result after filtering on that external-only label. Reproducing those steps makes the correction clear: filter using source-stored labels, and use the exported cluster identity after the data reaches its destination.
