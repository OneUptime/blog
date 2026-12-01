# How to Diagnose an Entire Prometheus Federation Scrape Rejected by sample_limit

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Federation, Troubleshooting, Monitoring

Description: Identify federation scrapes rejected by sample_limit, interpret scrape counters correctly, and reduce the post-relabel sample set before restoring ingestion.

A federation endpoint can return HTTP 200 with valid metrics while the destination records `up=0` and imports none of the response. If the response exceeds `sample_limit`, Prometheus rejects the whole scrape. It does not keep the first samples up to the configured limit.

Check the destination's target error before debugging the source application. A successful manual request proves that the endpoint responds; it does not prove that the destination accepted the payload.

## Confirm the rejection on the destination

Inspect the federation target in Prometheus's Targets page or use the [targets API](https://prometheus.io/docs/prometheus/latest/querying/api/#targets):

```bash
DESTINATION=http://prometheus-global.internal:9090
curl --fail --silent --show-error \
  "$DESTINATION/api/v1/targets?state=active" |
  jq '.data.activeTargets[]
      | select(.scrapePool == "federation-west")
      | {labels, health, lastError, scrapeUrl}'
```

For this failure, expect a down target and an error such as `sample limit exceeded`. The exact error is more useful than `up=0` alone, which also covers timeouts, authentication failures and invalid exposition.

Then inspect these locally generated series on the destination:

```promql
up{job="federation-west"}
scrape_samples_scraped{job="federation-west"}
scrape_samples_post_metric_relabeling{job="federation-west"}
```

Run the expressions separately. The [scrape metric definitions](https://prometheus.io/docs/concepts/jobs_instances/#automatically-generated-labels-and-time-series) distinguish the samples exposed by the endpoint from those remaining after metric relabeling. Neither count alone proves successful ingestion. On a limit rejection, a positive post-relabel count can describe a scrape whose imported data was rolled back.

Ensure these selectors use the destination's federation job. Imported scrape-health metrics can retain their source job labels when federation preserves labels.

## Locate the effective limit

A federation job might look like this:

```yaml
scrape_configs:
  - job_name: federation-west
    scrape_interval: 30s
    metrics_path: /federate
    honor_labels: true
    honor_timestamps: true
    sample_limit: 50000
    params:
      match[]:
        - '{__name__=~"service:.*",namespace="payments"}'
    static_configs:
      - targets: ['prometheus-west.internal:9090']
```

The 50,000 value is illustrative, not a recommended capacity. Inspect the loaded configuration rather than only an edited file, especially when a deployment system generates the final job.

The [configuration reference](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#scrape_config) states that the comparison happens after metric relabeling. More samples than the configured value fail the scrape; exactly that number is allowed. Zero disables this limit. The [Prometheus 3.16.0 scrape implementation](https://github.com/prometheus/prometheus/blob/v3.16.0/scrape/scrape.go) applies the limit after relabeling and rolls back the failed append before reporting scrape health.

Do not confuse this setting with `body_size_limit`, `label_limit` or `target_limit`. A sample-count limit is not a response-byte budget, a per-series label budget, or a service-discovery target limit. Their errors require different remedies.

## Prove the all-or-nothing behavior with a small fixture

Use a disposable source exposing three float series:

```text
demo_value{item="0"} 1
demo_value{item="1"} 2
demo_value{item="2"} 3
```

Federate only `demo_value` and set the destination job's `sample_limit` to two. With a fresh destination, expect `up=0`, three scraped samples, three post-relabel samples, and no imported `demo_value` series.

Next, keep the same limit and add this fragment inside that destination scrape job:

```yaml
metric_relabel_configs:
  - source_labels: [item]
    regex: '2'
    action: drop
```

Now three samples arrive from the source, two remain after relabeling, and both remaining series are imported successfully. A local Prometheus 3.16.0 source/destination test exercised both jobs and observed those results. This checks the ingestion boundary using a tiny float-metric payload; it does not establish production memory or histogram capacity.

For an existing destination, older observations may remain queryable according to timestamp and staleness settings. Their presence is not evidence that the failed scrape partially succeeded. Compare stored timestamps or use a fresh fixture to avoid that ambiguity.

## Reduce the expensive selection

Inspect the selected series at the source. For the example selector, this query identifies large metric families:

```promql
topk(10, count by (__name__) (
  {__name__=~"service:.*",namespace="payments"}
))
```

This is a point-in-time cardinality estimate before destination metric relabeling. Check for newly added labels, broader recording-rule output and changed selectors. Multiple `match[]` arguments form a union, so adding a second selector can expand the response instead of narrowing it.

Prefer reducing the source selection or federating suitable aggregates when the destination does not need the detail. Destination-side drops can restore acceptance but still require transferring and parsing the larger response. Raise the limit only after measuring the intended series set and resource headroom.

Prometheus also exposes `prometheus_target_scrapes_exceeded_sample_limit_total`; its [3.16.0 metric definition](https://github.com/prometheus/prometheus/blob/v3.16.0/scrape/metrics.go) counts rejected scrapes. It is a server-wide counter, not a counter labeled by the failing target. If you scrape the destination's own metrics, use it as supporting evidence and use target status to locate the job.

Validate the revised configuration with `promtool check config prometheus.yml`, apply it, and confirm several consecutive successful scrapes with advancing imported timestamps. Keep enough margin for expected growth, and alert on federation collection failures so the next cardinality change does not silently remove the global view.
