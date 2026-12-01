# How to Distinguish Prometheus Series Churn from a Large Stable Active-Series Set

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Metrics Cardinality, Monitoring, Troubleshooting

Description: Distinguish a large stable Prometheus series population from churn by comparing current visibility, sample-backed window counts, and exact identity changes between snapshots.

A flat series-count graph does not prove that series identities are stable. Ten series can disappear while ten different series appear, leaving the count unchanged. Conversely, a metric with 100,000 stable identities can have substantial capacity cost without continuously creating replacements.

Classify the behavior before removing labels or adding capacity. Use a narrow metric selector, a fixed observation interval, and three separate measurements: current visibility, identities seen during the interval, and identity turnover between snapshots.

## Keep the three populations separate

A current PromQL selector returns series according to lookback and staleness rules. It does not inventory every identity retained in storage. Once an ordinary scraped series becomes stale, it disappears from an instant query even though its earlier samples remain queryable. [Prometheus staleness semantics](https://prometheus.io/docs/prometheus/latest/querying/basics/#staleness).

A range query over actual samples answers a different question: which identities had data during the chosen window? The TSDB status API answers another: which series remain in the head? Do not label all three values "active series" on a dashboard.

For a controlled example, consider `stable_items` with 100 fixed `slot` labels and `churn_items` with ten slots plus a changing `generation` label. Both are gauge fixtures, not production metric naming recommendations.

## Compare current count with the window union

Start with one job and metric:

```promql
count(churn_items{job="demo"})
```

Then count identities with at least one sample in a one-minute window:

```promql
count(count_over_time(churn_items{job="demo"}[1m]))
```

The inner function produces one result per source series with samples; the outer aggregation counts those results. It does not sum sample counts. Choose a longer window for slower deployment cycles, while keeping the selector bounded. [Range-vector functions](https://prometheus.io/docs/prometheus/latest/querying/functions/).

I ran Prometheus 3.16.0 against a local exporter with a one-second scrape interval. The stable metric kept its original identities; the other metric changed generation twice. All three generations fit inside the one-minute window:

| Metric | Currently visible | Unique identities with samples | Head-retained identities |
| --- | ---: | ---: | ---: |
| `stable_items` | 100 | 100 | 100 |
| `churn_items` | 10 | 30 | 30 |

The larger current set was stable. The smaller current set had rotated through three populations. Its head count remained larger than its visible count because historical identities had not yet left the head.

The ratio between window and current counts is a clue, not a universal churn score. A scale-down, scrape outage, or temporary metric omission can produce the same gap. Check `up`, target membership, and deployment history before assigning a cause.

## Compare complete identities at two times

Capture a bounded instant query before the suspected change:

```bash
curl --fail --silent --show-error --get   'http://localhost:9090/api/v1/query'   --data-urlencode 'query=churn_items{job="demo"}'   > before.json
```

After the change, run the same request and save it as `after.json`. For a retrospective investigation, supply the API's `time` parameter with the chosen timestamp for each capture. Use the same selector and server for both. [Instant-query API](https://prometheus.io/docs/prometheus/latest/querying/api/#instant-queries).

Save this comparison as `identity_diff.py`:

```python
import json
import sys

def identities(path):
    with open(path) as handle:
        response = json.load(handle)
    if response.get('status') != 'success' or response.get('warnings'):
        raise ValueError(f'Incomplete or warned query: {path}')
    if response['data']['resultType'] != 'vector':
        raise ValueError('Expected an instant-vector query')
    return {
        tuple(sorted(row['metric'].items()))
        for row in response['data']['result']
    }

before, after = map(identities, sys.argv[1:3])
print(json.dumps({
    'before': len(before),
    'after': len(after),
    'added': len(after - before),
    'removed': len(before - after),
    'retained': len(before & after),
}, indent=2))
```

Run:

```bash
python3 identity_diff.py before.json after.json
```

In the native experiment, the stable metric returned `before=100`, `after=100`, `added=0`, `removed=0`, and `retained=100`. The rotating metric returned ten before and after, but ten added, ten removed, and zero retained.

Here "added" and "removed" describe query-visible set differences. They do not prove that Prometheus created or deleted storage entries during that interval. A previously known series can return, and an absent series can still exist in the head. Two snapshots also miss identities that appear and disappear between captures; use the sample-backed window count to reveal that gap.

Keep every identifying label in the comparison, including `__name__`, `job`, and `instance`. Removing labels before comparison can hide the exact churn you are investigating.

## Corroborate the source of turnover

Inspect target-local scrape evidence:

```promql
scrape_series_added{job="demo"}
```

This is the approximate number of new series in the latest scrape, not a cumulative counter. Do not apply `rate()` as if it were one. In the controlled run, a generation replacement reported ten additions. Repeated additions during a constant sample count are useful evidence of changing identities. [Scrape instrumentation](https://prometheus.io/docs/concepts/jobs_instances/).

Use `/api/v1/status/tsdb` for head statistics when you need the storage perspective. Do not substitute `/api/v1/series` for the sample-backed window query: the API explicitly permits metadata entries with no sample in the requested interval. [TSDB statistics and metadata caveats](https://prometheus.io/docs/prometheus/latest/querying/api/).

If both snapshot turnover and window growth stay low, investigate the cost of the stable population: useful dimensions, histogram buckets, targets, and replicas. If identities continually rotate, find the changing label and its producer. Preserve enough target identity to distinguish concurrent sources when correcting instrumentation.

The local test validated the three counts and the snapshot comparison. It did not benchmark memory, compaction, or long-term retention. Those costs depend on workload and deployment; the classification tells you which behavior to measure next.
