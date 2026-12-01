# How to Identify Prometheus Federation Gaps That Will Not Replay After a Network Outage

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Federation, Troubleshooting, Monitoring

Description: Prove whether a federation outage left permanent gaps in the destination by comparing stored source timestamps, transport health, and post-recovery samples.

When a federation link recovers, the global dashboard can start moving again while the outage interval remains incomplete. That is expected: federation retrieves selected current samples. It does not keep a per-destination cursor that later sends every observation missed during a network outage.

Diagnose the gap while the source still retains its detailed data. The key evidence is a sample timestamp that exists at the source during the outage but never arrives at the destination after recovery.

## Start with the endpoint's contract

The [official federation guide](https://prometheus.io/docs/prometheus/latest/federation/) defines `/federate` as a way to retrieve the current value of matching series. The [Prometheus 3.16.0 implementation](https://github.com/prometheus/prometheus/blob/v3.16.0/web/federate.go) queries around the current time, selects a recent sample for each matching series, and emits its source timestamp. It does not iterate through the destination's missed scrape history.

For example, a source scrapes every 15 seconds and a destination federates every 30 seconds. Even when healthy, the destination is not guaranteed to contain every source observation. After a ten-minute disconnection, the next successful federation scrape imports the then-current sample, not a batch of all intervening observations.

A longer source retention period preserves local evidence. It does not change the federation transfer protocol.

## Record the incident boundaries and labels

Capture the last successful federation scrape, first failure, first recovered scrape, and a representative metric with stable labels. Use the destination's locally generated link health:

```promql
up{job="federation-west"}
```

Check that this selector identifies the destination's federation job rather than an imported source `up` metric. Save the effective `match[]` selectors, `honor_timestamps` setting and metric relabeling rules alongside the timeline.

Use `honor_timestamps: true` when comparing source observation timestamps. If the destination assigns its own scrape time, the clocks describe different events and timestamp equality is no longer a valid comparison. Account for extra destination labels and source external labels as well: they can be present in federated data but absent from the source's local query results.

## Retrieve stored samples, not graph evaluation points

A dashboard graph is insufficient evidence of complete ingestion. An instant selector may reuse an earlier sample within lookback, and a renderer may connect points. Calling `/api/v1/query_range` evaluates an expression at chosen steps; those steps do not necessarily equal stored sample timestamps.

Instead, evaluate a range-vector selector through the instant-query endpoint. The [HTTP API reference](https://prometheus.io/docs/prometheus/latest/querying/api/#instant-queries) documents `query` and a fixed evaluation `time`. This example examines a 30-minute window ending just after recovery; replace the endpoints, time and metric with the incident's values:

```bash
SOURCE=http://prometheus-west.internal:9090
DESTINATION=http://prometheus-global.internal:9090
END=2026-11-30T10:20:00Z

curl --fail --silent --show-error --get "$SOURCE/api/v1/query" \
  --data-urlencode 'query=service:requests:rate5m{service="checkout"}[30m]' \
  --data-urlencode "time=$END" > source-samples.json

curl --fail --silent --show-error --get "$DESTINATION/api/v1/query" \
  --data-urlencode 'query=service:requests:rate5m{service="checkout",federation_source="west"}[30m]' \
  --data-urlencode "time=$END" > destination-samples.json

jq '.data.result[] | {metric, timestamps: [.values[][0]]}' \
  source-samples.json destination-samples.json
```

This example assumes a float-valued recording rule and a reserved destination label `federation_source="west"`. Inspect the returned label sets to ensure you are comparing the same source series. API timestamps are Unix seconds, so retain their fractional part when comparing observations.

Look inside the outage interval, leaving room at its edges for in-flight scrapes. A sample just before recovery may legitimately appear in the first successful response. The stronger evidence is a stretch of source observations from the middle of the outage that remains absent centrally after several recovered scrapes.

## Classify what the comparison shows

| Evidence | Investigation direction |
| --- | --- |
| Source has observations; destination link failed; destination retains an interior gap | Missed federation collection with no automatic replay |
| Both source and destination lack observations | Source scraping, recording-rule evaluation, retention or series identity |
| Destination link stayed healthy but selected series disappeared | Selection, relabeling, source staleness or changed labels |
| Destination still receives older timestamps after recovery | Source freshness or a caching/intermediary problem |

Compare raw observations before comparing rates. A counter can resume at a larger value after a gap, but that does not reconstruct when requests happened within the gap or preserve resets that were never observed. An aggregate recording rule may have changed repeatedly during the outage without those intermediate results ever reaching the destination.

## Reproduce recovery safely

A local test with Prometheus 3.16.0 kept a source scraping every 500 milliseconds while a loopback proxy returned HTTP 503 to the destination for several seconds. After recovery, the source's raw range contained observations from the outage interior. The destination contained none of those interior timestamps, while newer timestamps appeared normally. This verified recovery without historical replay; it did not simulate WAN congestion or test a production recovery objective.

Changing graph resolution, increasing lookback, or scraping faster after recovery cannot recover the missing observations through `/federate`. Historical extraction and backfill would be a separate, explicitly designed process with its own ingestion constraints.

If central continuity across transport outages is required, evaluate a transfer path with buffering and retries. Prometheus [remote write reads from the WAL and retries failed delivery](https://prometheus.io/docs/practices/remote_write/), subject to its recovery limits and receiver behavior. Test the intended outage duration rather than assuming unlimited durability. Federation remains useful when selected current aggregates meet the monitoring requirement and source-local history remains available for incident investigation.
