# How to Configure Staleness Tracking for Timestamped Prometheus Federation Samples

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Federation, Monitoring, Troubleshooting

Description: Preserve source timestamps in Prometheus federation while marking missing samples stale, and verify the behavior separately for omitted series and failed federation scrapes.

A federated metric can remain visible after the source stops exporting it. The federation endpoint supplies source sample timestamps, and explicitly timestamped samples do not use the same default staleness tracking as ordinary samples assigned a scrape timestamp. That difference can make a disappearing service look present in a global dashboard.

Use `track_timestamps_staleness: true` on the destination's federation scrape job when disappearance should remove those series from instant queries. Keep `honor_timestamps: true` if their source observation times matter. These settings solve different problems: one controls disappearance, while the other controls which timestamp gets stored.

## Establish which Prometheus owns the behavior

Consider a source Prometheus scraping application targets and a destination Prometheus scraping the source's `/federate` endpoint. The destination owns the scrape configuration below. Changing only the application's scrape job on the source does not configure the destination's handling of federation samples.

The [federation documentation](https://prometheus.io/docs/prometheus/latest/federation/) describes the endpoint as a view of selected current series. Inspect a response before changing settings:

```bash
SOURCE=http://prometheus-west.internal:9090
curl --fail --silent --show-error --get "$SOURCE/federate" \
  -H 'Accept: text/plain; version=0.0.4' \
  --data-urlencode 'match%5B%5D=service:requests:rate5m'
```

In this text format, a sample's optional final field is its timestamp in milliseconds. Confirm that the expected metric and labels appear. An empty response caused by a selector mistake is a selection problem, even though its subsequent disappearance may also trigger staleness handling.

## Configure the destination explicitly

```yaml
scrape_configs:
  - job_name: federation-west
    scrape_interval: 30s
    scrape_timeout: 10s
    metrics_path: /federate
    honor_labels: true
    honor_timestamps: true
    track_timestamps_staleness: true
    params:
      match[]:
        - service:requests:rate5m
    static_configs:
      - targets: ['prometheus-west.internal:9090']
        labels:
          federation_source: west
```

Reserve `federation_source` for the destination's target configuration so imported metrics do not override it. `honor_labels: true` preserves source labels such as `job` and `instance`; it is independent of timestamp handling.

The [configuration reference](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#scrape_config) documents `honor_timestamps` as enabled by default and `track_timestamps_staleness` as disabled by default. With timestamp staleness tracking enabled, an omitted metric or failed target scrape causes a stale marker to be inserted. The [Prometheus 3.16.0 scrape implementation](https://github.com/prometheus/prometheus/blob/v3.16.0/scrape/scrape.go) includes timestamped series in its staleness cache when that option is enabled.

Validate with the `promtool` shipped alongside your Prometheus:

```bash
promtool check config prometheus.yml
```

Apply the configuration using your normal deployment process. A configuration reload can use `SIGHUP`; the HTTP `/-/reload` endpoint requires `--web.enable-lifecycle`. Check the destination's loaded configuration and target status after applying the change.

## Test omission and transport failure independently

Use a disposable source with a metric that can safely disappear. First confirm the imported series exists:

```promql
service:requests:rate5m{federation_source="west"}
```

Then stop exposing that metric while leaving the source and federation endpoint reachable. After the source and destination have both completed their relevant scrapes, the series should disappear from the destination's instant query. The destination's locally generated link metric should still report success:

```promql
up{job="federation-west",federation_source="west"}
```

Restore the metric and wait for it to reappear. Next, make the federation endpoint fail in the disposable environment. The local link `up` should become zero, and tracked imported series should disappear after the failed scrape is processed. These two tests distinguish successful collection of an incomplete payload from failure to collect any payload.

A local Prometheus 3.16.0 test used two destination jobs against the same source: one with tracking enabled and one disabled. Both initially imported three series. Omitting the metric removed all three from the tracked job while the untracked job retained their previous values and both links stayed up. Returning HTTP 503 produced the same difference in imported-series visibility, with both links down. This was a loopback functional test, not a production failover or capacity test.

## Interpret what disappears

A stale marker changes instant-query visibility; it does not erase historical observations. A historical range can still contain samples from before the failure. The [querying reference](https://prometheus.io/docs/prometheus/latest/querying/basics/#staleness) explains that instant selectors stop returning a series after its stale marker, while a usable older sample can otherwise remain eligible within the lookback period, which defaults to five minutes.

Do not change `honor_timestamps` to false simply to make old values look current. That substitutes destination scrape time for source time and changes what freshness queries measure.

Tracking also cannot detect every stale-data scenario. If an endpoint keeps returning the same old timestamped sample, the series is still present in the payload. Use a separate sample-age check such as `time() - timestamp(metric)` and a missing-data alert for that contract. Likewise, a series intentionally excluded by a revised federation selector should disappear; staleness tracking cannot determine whether that configuration change was desirable.

When behavior differs from the test, inspect the destination's effective job settings, imported labels, raw federation response and ingestion errors. Increasing query lookback may make an old value visible longer, but it does not fix the missing observation that caused the incident.
