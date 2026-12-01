# How to Include Recording Rules Without a Job Label in Prometheus Federation

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, PromQL, Observability

Description: Find recording-rule results excluded by job-based federation selectors, inspect their stored labels, and include the intended aggregates without broadening the scrape unnecessarily.

Your source Prometheus shows a recording-rule result, but the central server never receives it. Raw application metrics federate successfully, and the federation target is healthy. The missing piece can be a label that disappeared during aggregation: a selector such as `{job="demo"}` cannot select a recorded series that no longer has `job`.

The fix is to inspect the recorded result and select its actual identity. Do not add a label to every rule merely to satisfy an inherited scrape filter.

## Find out which labels the rule retains

Consider a source rule that combines HTTP counters across instances:

```yaml
groups:
  - name: service-requests
    interval: 30s
    rules:
      - record: service:http_requests:rate5m
        expr: sum by (service) (rate(http_requests_total[5m]))
```

The aggregation retains `service`. It removes other input labels, including `job`, `instance`, and `status`, unless you explicitly retain or reintroduce them. The recording rule gives the result the metric name `service:http_requests:rate5m`. Prometheus documents these behaviors in its [aggregation operators](https://prometheus.io/docs/prometheus/latest/querying/operators/#aggregation-operators) and [recording-rule reference](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/).

An input and its recorded result might look like this:

```text
http_requests_total{job="demo",instance="app-1:8080",service="checkout"} 1200
service:http_requests:rate5m{service="checkout"} 7.5
```

The values are illustrative. The important difference is the label set. The `service:` prefix is a naming convention, not a label named `service`; the explicit `service="checkout"` label comes from the aggregation.

## Query the stored result at the source

Use a source address available from your diagnostic environment:

```bash
source_url='http://127.0.0.1:9090'

curl --silent --show-error --fail-with-body --get \
  "$source_url/api/v1/query" \
  --data-urlencode 'query=service:http_requests:rate5m'
```

Inspect every result's `metric` object in the JSON. Confirm that `job` is absent and that the intended service labels exist. Then compare with the filtered query:

```promql
service:http_requests:rate5m{job="demo"}
```

If the unfiltered query returns data and the filtered query does not, the label mismatch is established before you involve the destination server.

If both queries are empty, first check the source's Rules page or `/api/v1/rules`. Verify that the file is loaded through `rule_files`, the rule has evaluated, and its expression produces data. A `rate()` expression needs enough counter samples in its range. A successful configuration reload alone does not prove that a rule has produced a sample. The [HTTP API](https://prometheus.io/docs/prometheus/latest/querying/api/) describes both instant-query and rule-inspection responses.

## Federate the result by name

Test the narrowest useful selector directly:

```bash
curl --silent --show-error --fail-with-body --get \
  "$source_url/federate" \
  --data-urlencode 'match%5B%5D=service:http_requests:rate5m'
```

For a specific service, use `service:http_requests:rate5m{service="checkout"}`. The encoded parameter name decodes to `match[]`; curl encodes the selector value separately.

Once that succeeds, add the selector alongside the existing raw-metric selector:

```yaml
scrape_configs:
  - job_name: federation-services
    honor_labels: true
    metrics_path: /federate
    params:
      'match[]':
        - '{job="demo"}'
        - 'service:http_requests:rate5m'
    static_configs:
      - targets: ['source-prometheus.internal:9090']
```

Separate `match[]` entries select a union. This configuration includes raw series carrying `job="demo"` and the named aggregate, even though the aggregate lacks that label. It does not require a series to satisfy both conditions. See the [federation configuration](https://prometheus.io/docs/prometheus/latest/federation/).

For an intentionally standardized family of rules, a selector such as `{__name__=~"service:http_.*"}` can work. Review the actual matching names first. A broad prefix can silently include future rules and increase transfer volume.

## Verify both ends without confusing their jobs

Run `promtool check config prometheus.yml` against the complete destination configuration, apply the change, and query the recorded metric at the destination after a successful scrape.

A result without a source `job` label can acquire the destination scrape job label during ingestion. That label identifies the federation scrape; it does not recover the original application job discarded by `sum by (service)`. Conversely, existing source labels are preserved with `honor_labels: true`. Do not use one assumed job label to locate every kind of federated series.

If the aggregate genuinely needs job-level separation, change the rule to `sum by (job, service) (...)` deliberately. That changes its meaning and number of series, so update consumers and capacity expectations together.

A local Prometheus 3.16.0 check confirmed the failure pattern: the recorded service rates had no `job`, the job-filtered federation request was empty, and the metric-name selector returned both service aggregates. The useful diagnostic sequence is therefore source labels, source selector, federation response, and finally destination ingestion.
