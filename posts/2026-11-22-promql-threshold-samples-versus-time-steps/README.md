# How to Distinguish PromQL Threshold-Breach Samples from Resampled Time Steps

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, PromQL, Monitoring, Observability

Description: Separate counts of stored threshold-breaching samples from counts of PromQL evaluation steps, and choose an appropriate query or raw-sample calculation.

You know a queue exceeded its limit once, yet a PromQL query reports two breaches. Before changing the threshold, check what the query is counting. A stored sample, an evaluation step, and an incident are three different things.

The examples below use a float gauge called `queue_depth` and a threshold of five. Substitute your actual metric and label filters. This distinction matters for dashboards, incident reports, and any calculation that turns sampled measurements into a duration.

## A subquery creates an evaluation grid

Consider three stored samples for one instance:

| Timestamp | Stored value | Above five? |
|---|---:|---|
| 00:00 | 1 | No |
| 00:01 | 9 | Yes |
| 00:02 | 1 | No |

Evaluate this expression at 00:02:

```promql
sum_over_time((queue_depth > bool 5)[2m:30s])
```

The subquery evaluates the comparison every thirty seconds. At 00:01:00 it sees the value nine. At 00:01:30 it can still see that same most-recent sample. Those are two true evaluations backed by one breaching stored sample.

For this fixture, the result is two. The two-minute range ending at 00:02 excludes its left boundary, leaving four evaluation points at 00:00:30, 00:01:00, 00:01:30, and 00:02:00. Their Boolean values are zero, one, one, and zero.

The [querying basics](https://prometheus.io/docs/prometheus/latest/querying/basics/) explain both subquery evaluation and the lookback behavior of instant selectors. Scrape timing and query resolution do not have to match. Staleness markers can also stop an earlier sample from being reused, so missing-data behavior deserves its own test.

## Count true steps without counting false ones

A comparison with `bool` returns zero or one for existing samples. Therefore this query counts every resulting step, including false ones:

```promql
count_over_time((queue_depth > bool 5)[2m:30s])
```

Its result for the fixture is four. To count true steps, sum the Boolean values, as in the first query. An alternative is to omit `bool` so false comparisons are filtered out:

```promql
count_over_time((queue_depth > 5)[2m:30s])
```

This returns two for the fixture as well. Neither approach counts the original raw samples. The [comparison documentation](https://prometheus.io/docs/prometheus/latest/querying/operators/#comparison-binary-operators) defines the filtering and Boolean behaviors; the [range functions](https://prometheus.io/docs/prometheus/latest/querying/functions/#aggregation_over_time) then operate on the subquery's output.

A missing series is another case entirely. `bool` does not manufacture a zero for an absent input. Consequently, a ratio of true steps to observed steps can look healthy while observation coverage is poor. Track coverage separately and decide whether missing data should invalidate the report.

## Count stored samples when that is the actual requirement

Use an instant API query whose expression is a range selector, then count the returned float values. This retrieves a matrix of stored samples rather than resampling an instant expression onto a graph grid:

```bash
curl --fail-with-body --get 'http://localhost:9090/api/v1/query' \
  --data-urlencode 'query=queue_depth{job="workers"}[10m]' \
  --data-urlencode 'time=2026-11-22T00:10:00Z' \
  --output samples.json
```

The [HTTP API reference](https://prometheus.io/docs/prometheus/latest/querying/api/) documents the instant endpoint and matrix result format. For ordinary float gauges, a small script can count breaches per series:

```python
import json
import math

with open("samples.json") as stream:
    response = json.load(stream)
assert response["status"] == "success", response
assert response["data"]["resultType"] == "matrix", response
for series in response["data"]["result"]:
    values = [float(value) for _, value in series.get("values", [])]
    finite = [value for value in values if math.isfinite(value)]
    print(series["metric"], {
        "breaching_samples": sum(value > 5 for value in finite),
        "finite_samples": len(finite),
        "nonfinite_samples": len(values) - len(finite),
    })
```

This deliberately reports nonfinite values separately. It does not process native histogram samples, estimate what happened between scrapes, or turn one sustained breach into one incident.

## Choose the unit before naming the panel

A step count can support an approximate time estimate when multiplied by the resolution, provided the sampling assumptions and gaps are understood. A raw-sample count is useful for inspecting collected measurements. An incident count needs a definition of transitions, recovery, and grouping.

Name the result accordingly: “breaching evaluation steps,” “breaching stored samples,” or “distinct incidents.” Testing the same input with two subquery resolutions is a quick diagnostic: if the count changes, you are measuring the evaluation grid. That can be useful, but it should never be mistaken for additional observations from the application.
