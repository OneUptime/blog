# How to Detect Aging Federated Samples While the Prometheus Federation Target Is Still Up

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Federation, Alerting, Troubleshooting

Description: Measure the age of preserved federation sample timestamps, gate freshness alerts on link health, and cover the missing-series state when old samples leave query results.

A successful federation scrape does not guarantee fresh source data. The source can continue returning an older observation while the destination reports `up=1`. A dashboard that watches only the federation endpoint can therefore miss a stalled metric pipeline.

Measure the age of the imported sample itself, and handle absence separately. Otherwise an age alert can disappear when the observation becomes too old to remain in an instant query, even though nothing recovered.

## Preserve the timestamp you intend to measure

Configure the destination's federation job explicitly:

```yaml
scrape_configs:
  - job_name: federation-west
    scrape_interval: 30s
    metrics_path: /federate
    honor_labels: true
    honor_timestamps: true
    track_timestamps_staleness: true
    params:
      match[]:
        - 'service:requests:rate5m{service="checkout"}'
    static_configs:
      - targets: ['prometheus-west.internal:9090']
        labels:
          federation_source: west
```

Reserve `federation_source` for this destination-side label. With label honoring enabled, a conflicting source label would win, so verify the actual imported label set.

The [scrape configuration reference](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#scrape_config) distinguishes timestamp preservation from timestamp staleness tracking. Keeping source timestamps allows the destination to measure their age. Tracking staleness handles disappearance or scrape failure; it does not make a repeatedly returned old observation new.

If any intermediate collector replaces the timestamp with its current time, the final sample-age query measures that rewritten timestamp. Check the entire path, not just the last scrape job.

## Calculate age before aggregation

On the destination, query:

```promql
time() - timestamp(
  service:requests:rate5m{service="checkout",federation_source="west"}
)
```

The result is seconds since the selected sample's timestamp. The [function reference](https://prometheus.io/docs/prometheus/latest/querying/functions/#timestamp) defines `timestamp()` in Unix seconds; `time()` uses the expression's evaluation time. That distinction makes the expression useful for historical investigation as well as current alerts.

Compare it with the local link health:

```promql
up{job="federation-west",federation_source="west"}
```

If the link is one but sample age keeps rising, the transport is succeeding while the selected observation is aging. Investigate source scraping, recording-rule evaluation, cached responses and timestamp rewriting.

For a per-source dashboard, aggregate the age values:

```promql
max by (federation_source) (
  time() - timestamp(service:requests:rate5m)
)
```

This reports the oldest currently visible sample among the selected series. Taking the newest timestamp instead would hide an older series behind a fresh peer. Applying `timestamp()` after an aggregation such as `sum(metric)` instead measures the evaluated expression's timestamp, which does not preserve the individual input ages.

## Alert on aging and missing data

Save these rules as `federation-freshness.yml` and add the file to the destination's `rule_files` list:

```yaml
groups:
  - name: federation-freshness
    rules:
      - alert: FederatedSampleAging
        expr: |
          (time() - timestamp(
            service:requests:rate5m{service="checkout",federation_source="west"}
          ) > 120)
          and on (federation_source)
          (up{job="federation-west"} == 1)
        for: 1m
        labels:
          severity: warning
      - alert: FederatedSampleMissing
        expr: |
          absent(service:requests:rate5m{service="checkout",federation_source="west"})
          and on (federation_source)
          (up{job="federation-west"} == 1)
        for: 1m
        labels:
          severity: warning
```

These rules assume the checkout aggregate is expected continuously. The equality matchers give the absence result a known source identity for matching with link health. They detect complete absence of that selected aggregate; if several instances match and only one disappears, compare against expected inventory to detect that individual loss.

The link gate separates freshness incidents from collection failures. Maintain a separate alert for a failed or missing federation link. Keep the comparisons as filters, without `bool`, because set matching tests whether a matching series exists.

Tune the 120-second threshold using source update cadence, recording-rule cadence, federation interval, scheduling variation and clock accuracy. Then account for the additional one-minute pending duration. With a default five-minute lookback, an alert threshold of five minutes plus another five-minute `for` duration can miss aging entirely: the series may already be absent. [Prometheus staleness semantics](https://prometheus.io/docs/prometheus/latest/querying/basics/#staleness) explain this visibility boundary.

The missing alert covers the later state. Its own pending timer can introduce a delay when the aging alert clears, so route both as evidence of the same freshness incident and choose delays deliberately. Absence must not be rendered as a healthy zero-age observation.

## Validate the failure, not just the rule syntax

```bash
promtool check config prometheus.yml
promtool check rules federation-freshness.yml
```

In a local Prometheus 3.16.0 test, a source repeatedly exposed samples timestamped about 150 seconds earlier. Two destination jobs scraped the same source. The timestamp-preserving job reported ages above 150 seconds; the job with `honor_timestamps: false` reported ages below three seconds. Both federation links remained up. Removing the samples activated the missing-data expression while the link stayed healthy.

The same fixture verified that placing `timestamp()` after aggregation produced zero apparent age. Separate `promtool test rules` cases exercised fresh samples, aging followed by lookback expiry, explicit staleness and a failed link. These checks validate the expressions and local ingestion behavior, not production clock synchronization or notification delivery.

Finally, distinguish sample freshness from application progress. A fresh recording-rule result proves that the rule produced a recent output, not that every underlying business event is recent. A regularly scraped `last_success_timestamp_seconds` gauge needs `time() - last_success_timestamp_seconds`; applying `timestamp()` to that gauge would measure the scrape observation instead. Choose the clock that represents the failure you need to detect.
