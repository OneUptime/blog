# How to Federate a PromQL Aggregation by Materializing It as a Recording Rule

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, PromQL, Observability

Description: Turn a PromQL aggregation into a stored recording-rule result, federate the named series, and verify labels, units, evaluation timing, and destination queries.

A query such as `sum by (namespace) (rate(http_requests_total[5m]))` works in the Prometheus expression browser. Putting that same expression into a federation `match[]` parameter fails. Federation selects stored series; it does not run arbitrary PromQL expressions for each scrape.

Materialize the aggregation at the source with a recording rule. The destination can then select its metric name like any other series. This also makes the computation's frequency and output labels explicit.

## Separate the computation from the transfer

The intended flow is:

```mermaid
flowchart LR
    A[Application counters] --> B[Source Prometheus storage]
    B --> C[Recording rule evaluates rate and sum]
    C --> D[Stored namespace rate series]
    D --> E[Federation scrape]
    E --> F[Destination Prometheus]
```

The [federation endpoint](https://prometheus.io/docs/prometheus/latest/federation/) accepts instant-vector selectors. The [recording-rule mechanism](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/) evaluates an expression on a schedule and stores its result under a chosen name. Those are separate operations, so test them separately.

For this walkthrough, assume `http_requests_total` is a counter with a `namespace` label. Verify the actual metric type and labels in your source before copying the expression.

## Create a source recording rule

Save this as `rules/federation.yml` in your Prometheus configuration directory:

```yaml
groups:
  - name: federation-http
    interval: 30s
    rules:
      - record: namespace:http_requests:rate5m
        expr: sum by (namespace) (rate(http_requests_total[5m]))
```

`rate()` first calculates a per-second rate for each input counter; the outer aggregation combines those rates by namespace. Keeping `rate()` before aggregation allows counter resets to be handled per input series. The [rate function reference](https://prometheus.io/docs/prometheus/latest/querying/functions/#rate) explains this ordering.

The result represents requests per second over a five-minute window. It is no longer a monotonically increasing request counter. Its labels retain `namespace` and drop instance-level dimensions, which is what reduces the number of series sent upstream.

Add the rule file to the source's existing `rule_files` list:

```yaml
rule_files:
  - rules/federation.yml
```

Keep other rule files already listed. Validate the rule and the complete source configuration from the intended working directory:

```bash
promtool check rules rules/federation.yml
promtool check config prometheus.yml
```

Deploy and reload through your existing process. Prometheus can reload via `SIGHUP`, or via `POST /-/reload` when the lifecycle endpoint is enabled. Do not assume a reload endpoint is available on every deployment.

## Wait for a real recorded sample

At the source, query:

```promql
namespace:http_requests:rate5m
```

Inspect the source's Rules page if the result is empty. The rule may not be loaded, may have an evaluation error, or may be waiting for enough counter samples. A successful `promtool check` checks configuration and expression validity; it does not prove that your production input series exist.

Compare the recorded result with the original expression at the rule's evaluation timestamp. Comparing two queries evaluated at different times can produce small differences on a changing workload. Check that each output namespace has the expected value and that no unwanted dimensions survived.

For a repeatable arithmetic check, Prometheus supports [rule unit tests](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/). Two counters increasing at one and two requests per second should produce a namespace aggregate of three requests per second when enough samples are available.

## Federate the recorded metric

Test the named selector directly from an environment that can reach the source:

```bash
source_url='http://127.0.0.1:9090'

curl --silent --show-error --fail-with-body --get \
  "$source_url/federate" \
  --data-urlencode 'match%5B%5D=namespace:http_requests:rate5m'
```

Then configure the destination:

```yaml
scrape_configs:
  - job_name: federation-namespace-rates
    scrape_interval: 30s
    honor_labels: true
    metrics_path: /federate
    params:
      'match[]':
        - 'namespace:http_requests:rate5m'
    static_configs:
      - targets: ['source-prometheus.internal:9090']
```

Validate the complete destination file before deployment. After a successful scrape, query `namespace:http_requests:rate5m` there. If multiple independent source clusters contribute, preserve a source-cluster label so their samples remain distinct. Two redundant Prometheus replicas scraping the same workloads need a deliberate duplication policy before their results are summed.

## Preserve the meaning downstream

Use the recorded rate directly in dashboards and alerts. Applying `rate()` again would treat a rate-valued series as a counter and produce misleading results. To combine independent clusters, sum the rate values over the intended grouping dimensions.

The source evaluation interval and destination scrape interval both contribute to when a new result becomes visible. Increasing the federation frequency cannot force the source rule to evaluate more frequently. Federation also transfers current selected samples; it is not a replay mechanism for every rule evaluation missed during a network outage.

A local Prometheus 3.16.0 check rejected the aggregation as a federation selector, successfully evaluated its recording rule, and returned the named result through `/federate`. A separate rule unit test verified the three-requests-per-second example. These checks distinguish expression correctness from the later network and scrape configuration work.
