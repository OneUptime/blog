# How to Retrieve Raw Prometheus Samples Instead of Resampled query_range Results

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, PromQL, Monitoring, Observability

Description: Retrieve stored sample timestamps through an instant query with a range selector, and understand why query_range returns a different time grid.

The Prometheus HTTP API has a `query_range` endpoint, so it seems like the obvious way to download every sample between two times. That endpoint actually evaluates a PromQL expression repeatedly on a requested time grid. The values can repeat an earlier observation, and their returned timestamps describe evaluations rather than the original scrape timestamps.

For a bounded raw-sample inspection, send a range selector to the instant `query` endpoint instead. Both responses can have the result type `matrix`; the endpoint and expression determine what the timestamps mean.

## Request a range vector at one evaluation time

Suppose `queue_depth` is an application gauge and you want its stored samples during the ten minutes ending at midnight:

```bash
curl --fail-with-body --get 'http://localhost:9090/api/v1/query' \
  --data-urlencode 'query=queue_depth{job="workers",instance="worker-1"}[10m]' \
  --data-urlencode 'time=2026-11-22T00:00:00Z' \
  --output raw-samples.json
```

This evaluates once, at the specified end time. The expression itself requests a ten-minute range vector. The [language reference](https://prometheus.io/docs/prometheus/latest/querying/basics/) permits a range vector as the result of an instant query, while range queries require an instant vector or scalar expression.

The interval is open on the left and closed on the right. In this example, a sample exactly at 23:50:00 is excluded and a sample exactly at 00:00:00 is included. Account for those boundaries when splitting a larger extraction into adjacent windows.

A response for a float metric has this general structure:

```json
{
  "status": "success",
  "data": {
    "resultType": "matrix",
    "result": [
      {
        "metric": {"__name__": "queue_depth", "instance": "worker-1"},
        "values": [[1795305001, "7"], [1795305063, "12"]]
      }
    ]
  }
}
```

The numbers are Unix timestamps in seconds, potentially with fractional parts. The values are JSON strings, allowing representations such as `NaN`. Actual labels and times depend on the stored series. The [API reference](https://prometheus.io/docs/prometheus/latest/querying/api/#range-vectors) documents this encoding, including separate histogram samples for native histogram data.

## Compare with the graph endpoint

A graph request might instead look like this:

```bash
curl --fail-with-body --get 'http://localhost:9090/api/v1/query_range' \
  --data-urlencode 'query=queue_depth{job="workers",instance="worker-1"}' \
  --data-urlencode 'start=2026-11-21T23:50:00Z' \
  --data-urlencode 'end=2026-11-22T00:00:00Z' \
  --data-urlencode 'step=60s' \
  --output graph-samples.json
```

That request evaluates the instant selector every minute. A stored sample from 23:50:45 may provide the value at 23:51:00. The returned timestamp is 23:51:00, not 23:50:45. If no new sample arrives before the next step, the same observation may be reused subject to lookback and staleness rules.

Reducing `step` does not turn this operation into a raw export. A one-second grid can create many repeated values from a metric scraped every thirty seconds. Matching the nominal scrape interval also does not guarantee matching timestamps, because scrape timing can vary.

For example, three stored observations at offsets 0, 61, and 121 seconds produce three entries in the instant range-vector response. A graph request from offset 0 through 180 with a sixty-second step has four evaluation timestamps: 0, 60, 120, and 180. This is normal resampling, not evidence that Prometheus collected four measurements.

## Inspect safely before exporting more

Check the API status and result type, then inspect each series separately:

```python
import json

with open("raw-samples.json") as stream:
    response = json.load(stream)
if response.get("status") != "success":
    raise RuntimeError(response)
if response["data"]["resultType"] != "matrix":
    raise ValueError("Expected a range-vector result")
for series in response["data"]["result"]:
    print(series["metric"])
    for timestamp, value in series.get("values", []):
        print(timestamp, value)
    if series.get("histograms"):
        print("Native histograms require a separate decoder")
```

Do not discard labels when combining results: the same timestamp can occur in many independent series. Also inspect response warnings and infos when present. A successful HTTP status alone is not a statement about the completeness of your monitoring data.

Start with a narrow selector and short duration. Large range vectors can hit query sample or memory limits, and this technique is not a backup strategy. Retention, missing scrapes, and earlier relabeling still determine which observations exist.

For troubleshooting, the useful comparison is straightforward: retrieve stored timestamps through the instant endpoint, then compare them with the graph's evaluation grid. That separates a collection gap from a visualization choice before you investigate the exporter or application.
