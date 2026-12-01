# How to Estimate the Series Added by One New Classic Histogram Bucket Across All Label Sets

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Monitoring, Observability

Description: Calculate the marginal series and sample cost of a new classic histogram boundary using observed label combinations, target counts, scrape intervals, and explicit optional-series accounting.

Adding one classic histogram boundary adds one bucket series for every affected histogram label set. The calculation is simple once you define the population correctly. The frequent mistakes are counting `+Inf` twice, multiplying by replicas twice, or assuming every possible label combination actually exists.

This guide covers ordinary classic duration histograms with `_bucket`, `_sum`, and `_count` samples. Native histograms use composite samples, so this series-per-boundary arithmetic does not apply to them. The distinction is described in the [Prometheus metric types documentation](https://prometheus.io/docs/concepts/metric_types/#histogram).

## Count the existing family explicitly

Let `F` be the number of distinct finite bucket boundaries. For each initialized combination of application labels on one target, count:

| Component | Series |
| --- | ---: |
| Finite `_bucket{le="..."}` samples | F |
| `_bucket{le="+Inf"}` | 1 |
| `_sum` | 1 |
| `_count` | 1 |
| Optional stored `_created` | C, either 0 or 1 |
| Total | F + 3 + C |

Here, `C` means the additional creation-time series actually stored by your scrape path. For example, the [Python client exports `_created` by default](https://prometheus.github.io/client_python/instrumenting/#disabling-_created-metrics). Other clients and negotiated protocols can differ, so inspect your actual endpoint and stored series instead of assuming it always exists.

If your configuration list already includes `+Inf`, do not add it again. Adding a finite boundary does not create another sum, count, infinity bucket, or creation-time series. Provided everything else stays constant:

```text
additional series = affected initialized label sets across all targets
```

For heterogeneous populations, sum the affected label sets target by target. If some exporters already expose that boundary, or relabeling drops it, exclude those combinations from the stored-series increase.

## Measure the multiplier instead of guessing it

For one named classic histogram, this query counts its currently visible `_count` series:

```promql
count(checkout_request_duration_seconds_count{job="checkout"})
```

Each `_count` should represent one histogram label set, including target labels such as `instance`. If this returns 2,400 across the whole job, adding one boundary everywhere adds approximately 2,400 series. Do not multiply that fleet-wide result by the number of targets again.

Inspect the distribution per target:

```promql
count by (instance) (
  checkout_request_duration_seconds_count{job="checkout"}
)
```

Use representative traffic and peak workload phases. An exporter may initialize labeled histograms only after observing the associated operation. Missing targets, dropped `_count` metrics, or a partially deployed version can make this query undercount the intended population. An instant query measures the current visible population, not every identity retained historically.

A product such as `routes × methods × status codes × targets` is a useful upper bound only when those dimensions can coexist independently. Twenty routes and four methods do not imply eighty observed combinations if many routes support only one method. Prefer measured distinct combinations, then add an explicit allowance for planned growth.

## Work through a capacity example

Suppose a representative target has 120 initialized label sets and the planned fleet has 20 targets. The current histogram has eight finite boundaries and no separately stored `_created`:

```text
current: 120 × 20 × (8 + 3) = 26,400 series
planned: 120 × 20 × (9 + 3) = 28,800 series
increase:                       2,400 series
```

If `_created` is stored for every label set, both totals increase by 2,400; the marginal bucket cost remains 2,400.

At a 15-second scrape interval, the new bucket adds about 160 samples per second, or 13,824,000 samples per day per full scraping replica. Two independent Prometheus replicas double that ingestion before any downstream deduplication. These figures assume every target is scraped successfully and every new bucket sample is retained.

Do not turn that sample count into a fixed memory or disk bill. Label size, churn, compression, retention, and storage architecture also matter. During a rolling release, include the actual peak number of overlapping targets; distinct old and new Pod identities can temporarily exceed the steady-state fleet.

## Verify with a small reproducible fixture

This standard-library Python script writes four label sets with two finite boundaries, then adds `0.3` to all four:

```python
from itertools import product
from pathlib import Path

name = "checkout_request_duration_seconds"
observations = [0.05, 0.2, 0.8, 1.2]
for filename, bounds in [
    ("before.prom", [0.1, 1.0]),
    ("after.prom", [0.1, 0.3, 1.0]),
]:
    lines = [f"# HELP {name} Request duration.", f"# TYPE {name} histogram"]
    for route, method in product(["/orders", "/checkout"], ["GET", "POST"]):
        labels = f'route="{route}",method="{method}"'
        for bound in bounds:
            count = sum(value <= bound for value in observations)
            lines.append(f'{name}_bucket{{{labels},le="{bound}"}} {count}')
        lines.extend([
            f'{name}_bucket{{{labels},le="+Inf"}} 4',
            f'{name}_sum{{{labels}}} 2.25',
            f'{name}_count{{{labels}}} 4',
        ])
    Path(filename).write_text("\n".join(lines) + "\n")
```

Check both files with the same pinned tool:

```bash
promtool check metrics --extended < before.prom
promtool check metrics --extended < after.prom
```

With promtool 3.16.0, both passed linting and reported totals of 20 and 24. A native Prometheus 3.16.0 scrape of the candidate also stored four `_count` series and four series for `le="0.3"`, with 24 exposed samples overall. The fixture omits `_created` explicitly.

For the real change, verify the new boundary across the affected population:

```promql
count(checkout_request_duration_seconds_bucket{job="checkout", le="0.3"})
```

Compare that count with the eligible `_count` population after rollout. If they disagree, inspect version coverage, lazy initialization, and relabeling before trusting the estimate. Finally, confirm the new boundary serves a useful SLO or quantile calculation; the [histogram guidance](https://prometheus.io/docs/practices/histograms/) explains how boundary placement affects what the distribution can tell you.
