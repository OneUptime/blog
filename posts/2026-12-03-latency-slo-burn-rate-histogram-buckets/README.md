# How to Calculate Latency SLO Burn Rates from Prometheus Histogram Buckets

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, PromQL, SLO, Burn Rate, Latency, Alerting

Description: Calculate multi-window latency SLO burn rates from Prometheus classic and native histogram buckets without histogram_quantile traps, verified with promtool v3.16.0.

Your latency SLO says "95% of requests complete within 300ms over 30 days," so you write a Prometheus alert on `histogram_quantile(0.95, sum by (service, le) (rate(http_request_duration_seconds_bucket[5m]))) > 0.3`. At 3 AM, the alert pages on-call for a 350ms spike that is barely burning 1.2x of your monthly budget. The next week, a database lock pushes half your traffic to 480ms (burning the entire 30-day budget in 3 days), yet its p95 (`0.48s`) looks calmer than a minor fat-tail blip (`0.58s`). Worse, you cannot plug a duration in seconds into Google SRE's multi-window burn-rate framework at all.

Burn-rate alerting from [Chapter 5 of the Google SRE Workbook](https://sre.google/workbook/alerting-on-slos/) requires a **bad-event ratio** (`slow_requests / total_requests`), not a percentile duration. Classic Prometheus histograms already store cumulative bucket counters that give you that exact ratio directly:

```promql
1 - (
  sum by (cluster, namespace, service) (
    rate(http_request_duration_seconds_bucket{status!~"5..",le="0.3"}[5m])
  )
  /
  sum by (cluster, namespace, service) (
    rate(http_request_duration_seconds_count{status!~"5.."}[5m])
  )
)
```

Turning that expression into production-grade multi-window latency burn-rate alerts hits four concrete traps: missing or mismatched `le` bucket boundaries, silent vector-matching drops if `le` is not stripped, false 50x pages during rolling bucket deployments, and `NaN` pollution on idle services. In Prometheus `v3.8+` (verified here on `prom/prometheus:v3.16.0`), stable [native histograms](https://prometheus.io/docs/concepts/metric_types/#histogram) with `histogram_fraction()` remove fixed-bucket lock-in entirely, with one small interpolation trade-off to understand.

## Why Thresholding `histogram_quantile()` Breaks Burn-Rate Math

As [Prometheus's histogram practices documentation](https://prometheus.io/docs/practices/histograms/) notes, `histogram_quantile()` answers "what latency sits at the 95th percentile?" A latency SLO burn rate asks the inverse question: "what fraction of requests missed our 300ms target, and how fast is that fraction consuming our error budget?" (See [Why histogram_quantile Is the Wrong PromQL for a Threshold-Based Latency SLO](https://oneuptime.com/blog/post/2026-08-29-why-histogram-quantile-is-the-wrong-promql-for-a-threshold-based-latency-slo/view) for the conceptual split.)

```mermaid
flowchart TD
    H["Prometheus Histogram (http_request_duration_seconds)"] --> Q["Anti-pattern: histogram_quantile(0.95, ...)"]
    H --> C["Direct Counting: 1 - bucket(le=0.3) / _count"]
    Q --> D["Output: duration in seconds (e.g. 0.48s)"]
    D --> X1["Cannot divide by (1 - SLO) for burn rate"]
    D --> X2["Cannot average across pods or time windows"]
    D --> X3["Higher p95 can hide an 8x lower burn rate"]
    C --> R["Output: exact bad-event ratio (0.0 to 1.0)"]
    R --> B["Burn rate = bad_ratio / (1 - SLO)"]
    B --> M["Multi-window alerting (1h/5m, 6h/30m, 1d/2h, 3d/6h)"]
```

Three concrete failures happen whenever you threshold `histogram_quantile()` instead of counting slow events:

1. **Quantiles cannot rank error-budget severity.** Consider a 95% <= 300ms SLO (error budget `B = 1 - 0.95 = 0.05`) across three services sharing buckets `[0.1, 0.25, 0.3, 0.5, 1.0, +Inf]`, plus a fourth healthy service running default `prometheus.DefBuckets` (which omit `0.3`):

| Service | Traffic Distribution | True Slow Ratio (`> 0.3s`) | True Burn Rate (`slow / 0.05`) | `histogram_quantile(0.95)` | Direct `le="0.3"` Burn Rate | Classic `1 - histogram_fraction(0, 0.3)` |
| --- | --- | --- | --- | --- | --- | --- |
| `mild-narrow` | 94% <= 0.3s, 6% in `(0.3, 0.5]` | 6.0% | `1.2x` (ticket) | `0.3333s` | `1.2x` | `0.06` (`1.2x`) |
| `severe-lock` | 50% <= 0.3s, 50% in `(0.3, 0.5]` | 50.0% | `10.0x` (page!) | `0.4800s` | `10.0x` | `0.50` (`10.0x`) |
| `mild-tail` | 94% <= 0.3s, 6% in `(0.5, 1.0]` | 6.0% | `1.2x` (ticket) | **`0.5833s`** | `1.2x` | `0.06` (`1.2x`) |
| `defbuckets-healthy` | 100% at 260ms inside `(0.25, 0.5]` | **0.0%** | **`0.0x` (healthy)** | **`0.4875s`** | **empty (dropped)** | **`0.80` (`16x` fake burn)** |

Look at `severe-lock` vs. `mild-tail`: `mild-tail` produces a higher p95 (`0.5833s`) than `severe-lock` (`0.4800s`), even though `severe-lock` is burning your error budget **8.3x faster** (`10x` vs. `1.2x`). And `defbuckets-healthy` serves 100% of requests at 260ms (zero SLO violations), yet linear interpolation across `(0.25, 0.5]` reports `p95 = 0.4875s` and `1 - histogram_fraction(0, 0.3, ...)` estimates `80%` slow (`16x` fake burn).

2. **Quantiles cannot be averaged across time or pods.** Computing `avg_over_time(p95_5m[1h])` or `avg by (service) (p95_per_pod)` is statistically invalid. If eleven 5-minute intervals serve 10 req/min at 100ms and one busy 5-minute spike serves 1,000 req/min at 450ms, averaging the twelve p95 values yields `0.13s` (looks healthy) while roughly 90% of the hour's requests missed 300ms. Summing cumulative bucket rates (`sum by (...) (rate(..._bucket[1h])) / sum by (...) (rate(..._count[1h]))`) weights every request accurately across both pods and time.
3. **You cannot derive burn-rate thresholds from a duration.** Burn-rate thresholds scale directly with your error budget `B = 1 - SLO`. Latency SLOs often have larger error budgets than 99.9% availability SLOs (`99%` gives `B = 0.01`, `95%` gives `B = 0.05`, `90%` gives `B = 0.10`), which changes which burn rates are reachable:

| 30-Day Latency SLO | Error Budget (`B`) | Max Burn (`1 / B`) | `14.4x` Fast Page (2% in 1h) | `6x` Slow Page (5% in 6h) | `3x` Fast Ticket (10% in 1d) | `1x` Slow Ticket (10% in 3d) |
| --- | --- | --- | --- | --- | --- | --- |
| `99.9%` <= 300ms | `0.001` (0.1%) | `1,000x` | `1.44%` slow | `0.60%` slow | `0.30%` slow | `0.10%` slow |
| `99.0%` <= 300ms | `0.010` (1.0%) | `100x` | `14.40%` slow | `6.00%` slow | `3.00%` slow | `1.00%` slow |
| `95.0%` <= 300ms | `0.050` (5.0%) | `20x` | `72.00%` slow | `30.00%` slow | `15.00%` slow | `5.00%` slow |
| `90.0%` <= 300ms | `0.100` (10.0%) | `10x` | **Unreachable (144%)** | `60.00%` slow | `30.00%` slow | `10.00%` slow |

If you run a 7-day, 28-day, or 90-day compliance window or a 90% latency SLO where `14.4x` exceeds `1 / B`, derive custom multipliers with `r = c * (P / W)` as shown in [How to Derive SLO Burn-Rate Thresholds from Error-Budget Spend](https://oneuptime.com/blog/post/2026-12-03-derive-slo-burn-rate-thresholds/view).

## Four Classic Histogram Traps That Break Latency Burn Rates

Classic Prometheus histograms flatten each observation into separate `_bucket{le="..."}`, `_count`, and `_sum` counter series. Each bucket is cumulative: `le="0.3"` counts every observation less than or equal to `0.3` seconds, and `_count` counts all observations. That makes `1 - (good / total)` exact, provided you avoid four failure modes.

### Trap 1: Unstripped `le` Label Drops Every Series Silently

A frequent mistake is writing the bucket division directly without aggregating away `le`:

```promql
# BROKEN: _bucket has le="0.3", _count has no le label -> returns empty vector!
1 - (
  rate(http_request_duration_seconds_bucket{le="0.3"}[5m])
  /
  rate(http_request_duration_seconds_count[5m])
)
```

In PromQL, binary `/` performs exact one-to-one label matching by default. Because the left side carries `le="0.3"` and `_count` has no `le` label, zero pairs match. The rule passes `promtool check rules` with `SUCCESS` and silently emits nothing at runtime.

Always aggregate both sides to the same canonical SLO key with `sum by (cluster, namespace, service)` before dividing (which also aggregates across pods and routes cleanly and strips `le` and `status` in one step).

### Trap 2: Missing Exact `le` Boundary in Default Client Buckets

Classic bucket selectors do not interpolate. Neither [Prometheus Go client's `prometheus.DefBuckets`](https://pkg.go.dev/github.com/prometheus/client_golang/prometheus) (`[.005, .01, .025, .05, .1, .25, .5, 1, 2.5, 5, 10]`) nor [OpenTelemetry's HTTP `ExplicitBucketBoundaries`](https://opentelemetry.io/docs/specs/semconv/http/http-metrics/) (`[0.005, 0.01, 0.025, 0.05, 0.075, 0.1, 0.25, 0.5, 0.75, 1, 2.5, 5, 7.5, 10]`) includes `0.3`.

If your SLO threshold is 300ms (`0.3s`) and you ship default buckets:

- Querying `le="0.3"` returns an empty vector, creating a silent blind spot.
- Substituting `le="0.25"` treats 251ms to 300ms requests as SLO breaches, causing false pages.
- Substituting `le="0.5"` ignores 301ms to 500ms requests, masking real SLO burn.
- Calling `histogram_fraction(0, 0.3, ...)` on a classic histogram without `le="0.3"` linearly interpolates across `(0.25, 0.5]`, which we saw above turns 100% healthy 260ms traffic into an `80%` fake slow ratio.

For classic histograms, you **must** configure an explicit bucket boundary at the exact SLO threshold (e.g., `0.3`) in your instrumentation and keep the unit consistent (`0.3` for seconds, never `300`).

### Trap 3: Mixed-Bucket Rolling Deploys Trigger False 50x Burn Pages

Suppose you add `0.3` to your histogram buckets and begin a rolling deployment. While half your pods (`checkout-new`) expose `le="0.3"` and half (`checkout-old`) still expose `DefBuckets`:

- `sum by (service) (rate(http_request_duration_seconds_bucket{le="0.3"}[5m]))` sums **only** `checkout-new` (500 req/min).
- `sum by (service) (rate(http_request_duration_seconds_count[5m]))` sums **both** `checkout-new` and `checkout-old` (1,000 req/min).
- `1 - (500 / 1000)` evaluates to **`0.50`** (50% slow = `50x` burn on a 99% SLO!), paging on-call even though 0% of requests exceeded 300ms.

Deploy the new `0.3` bucket first, wait until 100% of scraped pods expose `le="0.3"`, and pair your SLO alerts with a bucket-coverage guard alert (included in the classic rule file below) that compares `count(..._bucket{le="0.3"})` against `count(..._count)`.

### Trap 4: Population Mismatch (`5xx`) and Idle-Service `NaN`

Decide whether server errors (`5xx`) belong in your latency SLO population, and apply the exact same label filter to both numerator and denominator:

- **Latency among successful/eligible requests** (most common, paired with a separate availability SLO): filter **both** `_bucket` and `_count` with `status!~"5.."`. Otherwise, fast 5ms HTTP `500` errors inflate your good-latency count, or slow timeouts double-count against both budgets.
- **5xx responses count as bad latency**: keep `status!~"5.."` on the good `_bucket` numerator (so `5xx` responses never count as fast) while dropping the status filter from the `_count` denominator (so all responses count in the total).

Also guard against zero traffic: dividing `0 / 0` produces `NaN`. Filtering the denominator with `> 0` causes idle services to emit no sample instead of `NaN`. Unlike availability error counters (which require `or on (...) (0 * total)` when zero `5xx` series exist yet, detailed in [How to Write Multi-Window Burn-Rate PromQL Without Vector-Matching Bugs](https://oneuptime.com/blog/post/2026-12-03-burn-rate-promql-vector-matching/view)), `1 - (good / total)` automatically records `0` for healthy traffic because `le="0.3"` equals `_count` when every request is fast. Wrap the subtraction in `clamp_min(..., 0)` so tiny counter-extrapolation rounding cannot yield `-1e-16`.

## Production Classic-Bucket Recording and Burn-Rate Rules

These [recording rules](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/) and alerting rules implement a **99% of eligible (`status!~"5.."`) HTTP requests <= 300ms over 30 days** SLO (`B = 0.01`). Keep one canonical label set `(cluster, namespace, service)` on every ratio rule, encode window durations in metric names rather than labels, combine branches with `or on (cluster, namespace, service)` to avoid duplicate alerts, and omit `for:` on multi-window burn-rate alerts so severe outages page immediately.

```yaml
# classic_latency_slo_rules.yml
groups:
  - name: latency_slo_classic_recording
    interval: 1m
    rules:
      - record: slo:http_request_latency_slow:ratio_rate5m
        expr: |
          clamp_min(
            1 - (
              sum by (cluster, namespace, service) (
                rate(http_request_duration_seconds_bucket{status!~"5..",le="0.3"}[5m])
              )
              /
              (
                sum by (cluster, namespace, service) (
                  rate(http_request_duration_seconds_count{status!~"5.."}[5m])
                ) > 0
              )
            ),
            0
          )

      - record: slo:http_request_latency_slow:ratio_rate30m
        expr: |
          clamp_min(
            1 - (
              sum by (cluster, namespace, service) (
                rate(http_request_duration_seconds_bucket{status!~"5..",le="0.3"}[30m])
              )
              /
              (
                sum by (cluster, namespace, service) (
                  rate(http_request_duration_seconds_count{status!~"5.."}[30m])
                ) > 0
              )
            ),
            0
          )

      - record: slo:http_request_latency_slow:ratio_rate1h
        expr: |
          clamp_min(
            1 - (
              sum by (cluster, namespace, service) (
                rate(http_request_duration_seconds_bucket{status!~"5..",le="0.3"}[1h])
              )
              /
              (
                sum by (cluster, namespace, service) (
                  rate(http_request_duration_seconds_count{status!~"5.."}[1h])
                ) > 0
              )
            ),
            0
          )

      - record: slo:http_request_latency_slow:ratio_rate2h
        expr: |
          clamp_min(
            1 - (
              sum by (cluster, namespace, service) (
                rate(http_request_duration_seconds_bucket{status!~"5..",le="0.3"}[2h])
              )
              /
              (
                sum by (cluster, namespace, service) (
                  rate(http_request_duration_seconds_count{status!~"5.."}[2h])
                ) > 0
              )
            ),
            0
          )

      - record: slo:http_request_latency_slow:ratio_rate6h
        expr: |
          clamp_min(
            1 - (
              sum by (cluster, namespace, service) (
                rate(http_request_duration_seconds_bucket{status!~"5..",le="0.3"}[6h])
              )
              /
              (
                sum by (cluster, namespace, service) (
                  rate(http_request_duration_seconds_count{status!~"5.."}[6h])
                ) > 0
              )
            ),
            0
          )

      - record: slo:http_request_latency_slow:ratio_rate1d
        expr: |
          clamp_min(
            1 - (
              sum by (cluster, namespace, service) (
                rate(http_request_duration_seconds_bucket{status!~"5..",le="0.3"}[1d])
              )
              /
              (
                sum by (cluster, namespace, service) (
                  rate(http_request_duration_seconds_count{status!~"5.."}[1d])
                ) > 0
              )
            ),
            0
          )

      - record: slo:http_request_latency_slow:ratio_rate3d
        expr: |
          clamp_min(
            1 - (
              sum by (cluster, namespace, service) (
                rate(http_request_duration_seconds_bucket{status!~"5..",le="0.3"}[3d])
              )
              /
              (
                sum by (cluster, namespace, service) (
                  rate(http_request_duration_seconds_count{status!~"5.."}[3d])
                ) > 0
              )
            ),
            0
          )

  - name: latency_slo_classic_alerts
    interval: 1m
    rules:
      # Page: 2% of 30d budget in 1h (14.4x) OR 5% of 30d budget in 6h (6x).
      - alert: LatencySLOBurnRatePage
        expr: |
          (
            slo:http_request_latency_slow:ratio_rate1h > (14.4 * 0.01)
            and on (cluster, namespace, service)
            slo:http_request_latency_slow:ratio_rate5m > (14.4 * 0.01)
          )
          or on (cluster, namespace, service)
          (
            slo:http_request_latency_slow:ratio_rate6h > (6 * 0.01)
            and on (cluster, namespace, service)
            slo:http_request_latency_slow:ratio_rate30m > (6 * 0.01)
          )
        labels:
          severity: page
          slo: latency_300ms_99pct_30d
        annotations:
          summary: "High latency SLO burn rate on {{ $labels.service }}"
          description: "{{ $labels.service }} slow-request ratio (>300ms) is {{ printf \"%.4f\" $value }} (99% 30d latency SLO; 14.4x=0.1440, 6x=0.0600)."

      # Ticket: 10% of 30d budget in 1d (3x) OR 10% of 30d budget in 3d (1x).
      - alert: LatencySLOBurnRateTicket
        expr: |
          (
            slo:http_request_latency_slow:ratio_rate1d > (3 * 0.01)
            and on (cluster, namespace, service)
            slo:http_request_latency_slow:ratio_rate2h > (3 * 0.01)
          )
          or on (cluster, namespace, service)
          (
            slo:http_request_latency_slow:ratio_rate3d > (1 * 0.01)
            and on (cluster, namespace, service)
            slo:http_request_latency_slow:ratio_rate6h > (1 * 0.01)
          )
        labels:
          severity: ticket
          slo: latency_300ms_99pct_30d
        annotations:
          summary: "Elevated latency SLO burn rate on {{ $labels.service }}"
          description: "{{ $labels.service }} slow-request ratio (>300ms) is {{ printf \"%.4f\" $value }} (99% 30d latency SLO; 3x=0.0300, 1x=0.0100)."

      # Guard: alert if any pod drops le="0.3" during a rollout.
      - alert: LatencySLOBucketCoverageIncomplete
        expr: |
          (
            count by (cluster, namespace, service) (
              http_request_duration_seconds_bucket{status!~"5..",le="0.3"}
            )
            or on (cluster, namespace, service)
            (
              0 * count by (cluster, namespace, service) (
                http_request_duration_seconds_count{status!~"5.."}
              )
            )
          )
          <
          count by (cluster, namespace, service) (
            http_request_duration_seconds_count{status!~"5.."}
          )
        for: 5m
        labels:
          severity: warning
          slo: latency_300ms_99pct_30d
        annotations:
          summary: "Missing le=0.3 histogram bucket on {{ $labels.service }}"
          description: "Fewer series expose le=0.3 than _count for {{ $labels.service }}; classic latency burn-rate ratios are unreliable."
```

## Eliminating Bucket Mismatch with Prometheus v3 Native Histograms

Classic histograms force you to redeploy every instrumented service whenever product or SRE changes an SLO threshold from `300ms` to `250ms` or `400ms`. **Native histograms** - promoted to a stable feature in Prometheus `v3.8.0` (where `--enable-feature=native-histograms` became deprecated and turned into a no-op in `v3.9.0+`) - store dynamic exponential buckets inside a single time series instead of separate `_bucket{le="..."}` series.

Enable them in your Go service (`client_golang`) with `NativeHistogramBucketFactor: 1.1` (which selects exponential schema `3`) and in `prometheus.yml` via [`scrape_native_histograms: true`](https://prometheus.io/docs/prometheus/latest/configuration/configuration/):

```go
requestDuration := prometheus.NewHistogramVec(
    prometheus.HistogramOpts{
        Name:                           "http_request_duration_seconds",
        Help:                           "HTTP request latency in seconds.",
        NativeHistogramBucketFactor:    1.1, // maps to schema 3 (~9.05% bucket growth)
        NativeHistogramMaxBucketNumber: 100,
    },
    []string{"service", "status"},
)
```

```yaml
# prometheus.yml (Prometheus v3.9+ / verified on v3.16.0)
scrape_configs:
  - job_name: checkout-api
    scrape_native_histograms: true
    # Set true only during dual-ingestion migration from classic buckets
    always_scrape_classic_histograms: false
    static_configs:
      - targets: ['checkout-api:8080']
```

### How Native Histogram Resolution Affects `histogram_fraction()`

Per the [Prometheus native histogram specification](https://prometheus.io/docs/specs/native_histograms/), standard schema `n` divides every power of two into `2^n` buckets with growth factor `2^(2^-n)`. Because `0.3` is not a power of two, [`histogram_fraction(0, 0.3, ...)`](https://prometheus.io/docs/prometheus/latest/querying/functions/#histogram_fraction) uses exponential interpolation inside the single bucket that straddles `0.3s`:

| Schema (`n`) | Growth Factor (`2^(2^-n)`) | Bucket Straddling `0.3s` | Straddling Bucket Width | SLO Suitability |
| --- | --- | --- | --- | --- |
| `0` | `2.0000` | `(0.25000s, 0.50000s]` | `250.00ms` | Too coarse for 300ms SLO |
| `1` | `1.4142` | `(0.25000s, 0.35355s]` | `103.55ms` | Coarse |
| `3` (`factor: 1.1`) | `1.0905` | `(0.29730s, 0.32421s]` | **`26.91ms`** | Practical default |
| `4` (`factor: 1.05`) | `1.0443` | `(0.29730s, 0.31046s]` | **`13.16ms`** | High precision |
| `5` (`factor: 1.025`) | `1.0219` | `(0.29730s, 0.30381s]` | **`6.51ms`** | Very high precision |
| `8` (max standard) | `1.0027` | `(0.29973s, 0.30054s]` | **`0.81ms`** | Sub-millisecond |

With `schema 3` (`NativeHistogramBucketFactor: 1.1`), only requests landing inside the narrow `26.91ms` band `(297.30ms, 324.21ms]` are interpolated; every request at or below `297.30ms` or above `324.21ms` is counted with zero interpolation error. Even better, if pods temporarily run mixed schemas (such as `schema 3` and `schema 4` during a rollout), Prometheus automatically merges them down to the coarser schema during `sum by (...) (rate(...))` with zero false burn spikes.

### Production Native Histogram Recording and Alerting Rules

One subtlety verified directly in `promtool v3.16.0`: `histogram_fraction()` returns `NaN` on an empty native histogram (zero observations in the window). Guard every recording rule with `and on (cluster, namespace, service) (sum by (...) (histogram_count(rate(...[W]))) > 0)` so idle services emit no sample rather than `NaN`.

Notice also that `1 - histogram_fraction(0, 0.3, h)` and `histogram_fraction(0.3, +Inf, h)` agree for normal non-negative durations, with one edge difference: if `NaN` observations ever entered the histogram, `1 - histogram_fraction(0, 0.3, h)` treats them as bad while `histogram_fraction(0.3, +Inf, h)` excludes them. Using `1 - histogram_fraction(0, 0.3, ...)` is the conservative default for SLO accounting.

```yaml
# native_latency_slo_rules.yml
groups:
  - name: latency_slo_native_recording
    interval: 1m
    rules:
      - record: slo:http_request_latency_slow_native:ratio_rate5m
        expr: |
          clamp_min(
            1 - histogram_fraction(
              0,
              0.3,
              sum by (cluster, namespace, service) (
                rate(http_request_duration_seconds{status!~"5.."}[5m])
              )
            ),
            0
          )
          and on (cluster, namespace, service)
          (
            sum by (cluster, namespace, service) (
              histogram_count(rate(http_request_duration_seconds{status!~"5.."}[5m]))
            ) > 0
          )

      - record: slo:http_request_latency_slow_native:ratio_rate30m
        expr: |
          clamp_min(
            1 - histogram_fraction(
              0,
              0.3,
              sum by (cluster, namespace, service) (
                rate(http_request_duration_seconds{status!~"5.."}[30m])
              )
            ),
            0
          )
          and on (cluster, namespace, service)
          (
            sum by (cluster, namespace, service) (
              histogram_count(rate(http_request_duration_seconds{status!~"5.."}[30m]))
            ) > 0
          )

      - record: slo:http_request_latency_slow_native:ratio_rate1h
        expr: |
          clamp_min(
            1 - histogram_fraction(
              0,
              0.3,
              sum by (cluster, namespace, service) (
                rate(http_request_duration_seconds{status!~"5.."}[1h])
              )
            ),
            0
          )
          and on (cluster, namespace, service)
          (
            sum by (cluster, namespace, service) (
              histogram_count(rate(http_request_duration_seconds{status!~"5.."}[1h]))
            ) > 0
          )

      - record: slo:http_request_latency_slow_native:ratio_rate2h
        expr: |
          clamp_min(
            1 - histogram_fraction(
              0,
              0.3,
              sum by (cluster, namespace, service) (
                rate(http_request_duration_seconds{status!~"5.."}[2h])
              )
            ),
            0
          )
          and on (cluster, namespace, service)
          (
            sum by (cluster, namespace, service) (
              histogram_count(rate(http_request_duration_seconds{status!~"5.."}[2h]))
            ) > 0
          )

      - record: slo:http_request_latency_slow_native:ratio_rate6h
        expr: |
          clamp_min(
            1 - histogram_fraction(
              0,
              0.3,
              sum by (cluster, namespace, service) (
                rate(http_request_duration_seconds{status!~"5.."}[6h])
              )
            ),
            0
          )
          and on (cluster, namespace, service)
          (
            sum by (cluster, namespace, service) (
              histogram_count(rate(http_request_duration_seconds{status!~"5.."}[6h]))
            ) > 0
          )

      - record: slo:http_request_latency_slow_native:ratio_rate1d
        expr: |
          clamp_min(
            1 - histogram_fraction(
              0,
              0.3,
              sum by (cluster, namespace, service) (
                rate(http_request_duration_seconds{status!~"5.."}[1d])
              )
            ),
            0
          )
          and on (cluster, namespace, service)
          (
            sum by (cluster, namespace, service) (
              histogram_count(rate(http_request_duration_seconds{status!~"5.."}[1d]))
            ) > 0
          )

      - record: slo:http_request_latency_slow_native:ratio_rate3d
        expr: |
          clamp_min(
            1 - histogram_fraction(
              0,
              0.3,
              sum by (cluster, namespace, service) (
                rate(http_request_duration_seconds{status!~"5.."}[3d])
              )
            ),
            0
          )
          and on (cluster, namespace, service)
          (
            sum by (cluster, namespace, service) (
              histogram_count(rate(http_request_duration_seconds{status!~"5.."}[3d]))
            ) > 0
          )

  - name: latency_slo_native_alerts
    interval: 1m
    rules:
      - alert: NativeLatencySLOBurnRatePage
        expr: |
          (
            slo:http_request_latency_slow_native:ratio_rate1h > (14.4 * 0.01)
            and on (cluster, namespace, service)
            slo:http_request_latency_slow_native:ratio_rate5m > (14.4 * 0.01)
          )
          or on (cluster, namespace, service)
          (
            slo:http_request_latency_slow_native:ratio_rate6h > (6 * 0.01)
            and on (cluster, namespace, service)
            slo:http_request_latency_slow_native:ratio_rate30m > (6 * 0.01)
          )
        labels:
          severity: page
          slo: latency_300ms_99pct_30d
        annotations:
          summary: "High latency SLO burn rate on {{ $labels.service }} (native histogram)"
          description: "{{ $labels.service }} slow-request ratio (>300ms) is {{ printf \"%.4f\" $value }} (99% 30d latency SLO; 14.4x=0.1440, 6x=0.0600)."

      - alert: NativeLatencySLOBurnRateTicket
        expr: |
          (
            slo:http_request_latency_slow_native:ratio_rate1d > (3 * 0.01)
            and on (cluster, namespace, service)
            slo:http_request_latency_slow_native:ratio_rate2h > (3 * 0.01)
          )
          or on (cluster, namespace, service)
          (
            slo:http_request_latency_slow_native:ratio_rate3d > (1 * 0.01)
            and on (cluster, namespace, service)
            slo:http_request_latency_slow_native:ratio_rate6h > (1 * 0.01)
          )
        labels:
          severity: ticket
          slo: latency_300ms_99pct_30d
        annotations:
          summary: "Elevated latency SLO burn rate on {{ $labels.service }} (native histogram)"
          description: "{{ $labels.service }} slow-request ratio (>300ms) is {{ printf \"%.4f\" $value }} (99% 30d latency SLO; 3x=0.0300, 1x=0.0100)."
```

### Choosing Between Classic Buckets and Native Histograms

```mermaid
flowchart TD
    Start["Latency SLO Burn Rate Implementation"] --> V3{"Running Prometheus v3.8+ with native histogram scraping?"}
    V3 -->|Yes| Exact{"Need 0.00% interpolation error right at the threshold (e.g. contractual SLA)?"}
    V3 -->|No| Classic["Use classic cumulative buckets: 1 - bucket(le=T) / _count"]
    Exact -->|Yes| Classic
    Exact -->|No| Native["Use native histograms (schema >= 3) + histogram_fraction(0, T, ...)"]
    Classic --> Check["Add exact le=T bucket to 100% of pods + deploy BucketCoverageIncomplete guard"]
    Native --> Guard["Add histogram_count(...) > 0 guard to suppress empty-window NaN"]
```

## Verifying Both Classic and Native Rules Locally with `promtool v3.16.0`

Never rely on `promtool check rules` alone: as we proved above, unstripped `le` labels and mixed-bucket rollouts pass syntax checks while failing silently or paging falsely at runtime. Write [Prometheus rule unit tests](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/) for both rule sets.

### Classic Multi-Window Unit Test

This test simulates two pods serving 500 req/min each across a 6-hour clean baseline, followed by a 25-minute burst where 50% of requests exceed 300ms (`50x` instantaneous burn), plus excluded `status="500"` slow requests, a healthy `payments-api` (`0` ratio), an idle `idle-api` (absent, no `NaN`), and a separate steady 8% slow degradation (`8x` burn) that fires via the `6h / 30m` branch.

```mermaid
sequenceDiagram
    participant Traffic as Checkout API Pods
    participant Short as 5m Short Window
    participant Long as 1h Long Window
    participant Alert as LatencySLOBurnRatePage
    participant OU as Alertmanager to OneUptime

    Note over Traffic,Alert: t=0m..360m: Clean 6h baseline (0% slow, threshold 0.1440)
    Traffic->>Short: t=361m: 50% slow burst starts (500 slow/min)
    Short-->>Alert: 5m slow ratio = 0.5000 (50x) - above 0.1440
    Long-->>Alert: t=376m: 1h slow ratio = 0.1356 (13.6x) - below 0.1440
    Traffic->>Long: t=377m (17m of burst): 1h ratio crosses 0.1441
    Alert->>OU: FIRING webhook opens OneUptime incident
    Traffic->>Short: t=386m: Burst mitigated (0% slow resumes)
    Note over Long: 1h ratio stays above 0.1440 for ~42m (until t=428m)
    Short-->>Alert: t=388m (3m post-recovery): 5m ratio drops to 0.1250
    Alert->>OU: RESOLVED webhook auto-resolves incident
```

```yaml
# classic_latency_slo_test.yml
rule_files:
  - classic_latency_slo_rules.yml

evaluation_interval: 1m

tests:
  - interval: 1m
    input_series:
      - series: 'http_request_duration_seconds_bucket{cluster="prod-us",namespace="commerce",service="checkout-api",pod="checkout-1",status="200",le="0.3"}'
        values: '0+500x360 180250+250x24 186750+500x24'
      - series: 'http_request_duration_seconds_count{cluster="prod-us",namespace="commerce",service="checkout-api",pod="checkout-1",status="200"}'
        values: '0+500x410'

      - series: 'http_request_duration_seconds_bucket{cluster="prod-us",namespace="commerce",service="checkout-api",pod="checkout-2",status="200",le="0.3"}'
        values: '0+500x360 180250+250x24 186750+500x24'
      - series: 'http_request_duration_seconds_count{cluster="prod-us",namespace="commerce",service="checkout-api",pod="checkout-2",status="200"}'
        values: '0+500x410'

      # Slow 500s must be excluded from latency SLO via status!~"5.."
      - series: 'http_request_duration_seconds_bucket{cluster="prod-us",namespace="commerce",service="checkout-api",pod="checkout-1",status="500",le="0.3"}'
        values: '0+0x410'
      - series: 'http_request_duration_seconds_count{cluster="prod-us",namespace="commerce",service="checkout-api",pod="checkout-1",status="500"}'
        values: '0+100x410'

      # Healthy service records 0; idle service emits no sample (no NaN)
      - series: 'http_request_duration_seconds_bucket{cluster="prod-us",namespace="commerce",service="payments-api",pod="pay-1",status="200",le="0.3"}'
        values: '0+1000x410'
      - series: 'http_request_duration_seconds_count{cluster="prod-us",namespace="commerce",service="payments-api",pod="pay-1",status="200"}'
        values: '0+1000x410'

      - series: 'http_request_duration_seconds_bucket{cluster="prod-us",namespace="commerce",service="idle-api",pod="idle-1",status="200",le="0.3"}'
        values: '0+0x410'
      - series: 'http_request_duration_seconds_count{cluster="prod-us",namespace="commerce",service="idle-api",pod="idle-1",status="200"}'
        values: '0+0x410'

    promql_expr_test:
      # Prometheus [1h] at 1m scrape interval covers 59 intervals: 17 * 0.5 / 59 = 0.1441
      - expr: round(slo:http_request_latency_slow:ratio_rate1h, 0.0001)
        eval_time: 377m
        exp_samples:
          - labels: '{cluster="prod-us",namespace="commerce",service="checkout-api"}'
            value: 0.1441
          - labels: '{cluster="prod-us",namespace="commerce",service="payments-api"}'
            value: 0

    alert_rule_test:
      - eval_time: 376m
        alertname: LatencySLOBurnRatePage
        exp_alerts: []

      - eval_time: 377m
        alertname: LatencySLOBurnRatePage
        exp_alerts:
          - exp_labels:
              cluster: prod-us
              namespace: commerce
              service: checkout-api
              severity: page
              slo: latency_300ms_99pct_30d
            exp_annotations:
              summary: "High latency SLO burn rate on checkout-api"
              description: "checkout-api slow-request ratio (>300ms) is 0.1441 (99% 30d latency SLO; 14.4x=0.1440, 6x=0.0600)."

      - eval_time: 387m
        alertname: LatencySLOBurnRatePage
        exp_alerts:
          - exp_labels:
              cluster: prod-us
              namespace: commerce
              service: checkout-api
              severity: page
              slo: latency_300ms_99pct_30d
            exp_annotations:
              summary: "High latency SLO burn rate on checkout-api"
              description: "checkout-api slow-request ratio (>300ms) is 0.2119 (99% 30d latency SLO; 14.4x=0.1440, 6x=0.0600)."

      - eval_time: 388m
        alertname: LatencySLOBurnRatePage
        exp_alerts: []

  # Steady 8% slow degradation (8x burn) fires a single Page alert via the 6h/30m branch
  - interval: 5m
    input_series:
      - series: 'http_request_duration_seconds_bucket{cluster="prod-us",namespace="commerce",service="search-api",pod="search-1",status="200",le="0.3"}'
        values: '0+4600x80'
      - series: 'http_request_duration_seconds_count{cluster="prod-us",namespace="commerce",service="search-api",pod="search-1",status="200"}'
        values: '0+5000x80'

    alert_rule_test:
      - eval_time: 6h30m
        alertname: LatencySLOBurnRatePage
        exp_alerts:
          - exp_labels:
              cluster: prod-us
              namespace: commerce
              service: search-api
              severity: page
              slo: latency_300ms_99pct_30d
            exp_annotations:
              summary: "High latency SLO burn rate on search-api"
              description: "search-api slow-request ratio (>300ms) is 0.0800 (99% 30d latency SLO; 14.4x=0.1440, 6x=0.0600)."
```

### Native Histogram Unit Test

`promtool v3.16.0` natively supports `{{schema:... offset:... buckets:[...]}}` syntax inside `input_series`. This test verifies mixed-schema aggregation (`schema:3` on `p1` + `schema:4` on `p2`), exact exponential interpolation inside the `schema:3` straddling bucket `idx=-13` (`(0.29730, 0.32421]`), healthy zero-slow traffic, empty-histogram `NaN` suppression, and multi-window alerting:

```yaml
# native_latency_slo_test.yml
rule_files:
  - native_latency_slo_rules.yml

evaluation_interval: 1m

tests:
  - interval: 1m
    input_series:
      # schema:3: idx -14 is (0.27263, 0.29730], idx -13 is (0.29730, 0.32421], idx -12 is (0.32421, 0.35355]
      - series: 'http_request_duration_seconds{cluster="prod-us",namespace="commerce",service="checkout-native",pod="p1",status="200"}'
        values: '{{schema:3 count:0 sum:0 offset:-14 buckets:[0 0 0]}}+{{schema:3 count:500 sum:150 offset:-14 buckets:[400 0 100]}}x70'

      # Mixed-schema pod (schema:4): idx -28 is (0.28470, 0.29730], idx -25 is (0.32421, 0.33856]
      - series: 'http_request_duration_seconds{cluster="prod-us",namespace="commerce",service="checkout-native",pod="p2",status="200"}'
        values: '{{schema:4 count:0 sum:0 offset:-28 buckets:[0 0 0 0]}}+{{schema:4 count:500 sum:150 offset:-28 buckets:[400 0 0 100]}}x70'

      # Healthy native histogram records 0
      - series: 'http_request_duration_seconds{cluster="prod-us",namespace="commerce",service="payments-native",pod="pay-1",status="200"}'
        values: '{{schema:3 count:0 sum:0 offset:-14 buckets:[0]}}+{{schema:3 count:1000 sum:200 offset:-14 buckets:[1000]}}x70'

      # 100% of observations in schema:3 straddling bucket (0.29730, 0.32421]
      - series: 'http_request_duration_seconds{cluster="prod-us",namespace="commerce",service="straddle-test",pod="s1",status="200"}'
        values: '{{schema:3 count:0 sum:0 offset:-13 buckets:[0]}}+{{schema:3 count:1000 sum:310 offset:-13 buckets:[1000]}}x10'

      # Zero traffic: unguarded histogram_fraction() returns NaN; guard suppresses series
      - series: 'http_request_duration_seconds{cluster="prod-us",namespace="commerce",service="idle-native",pod="i1",status="200"}'
        values: '{{schema:3 count:0 sum:0 offset:-14 buckets:[0]}}x70'

    promql_expr_test:
      - expr: round(slo:http_request_latency_slow_native:ratio_rate5m, 0.0001)
        eval_time: 5m
        exp_samples:
          - labels: '{cluster="prod-us",namespace="commerce",service="checkout-native"}'
            value: 0.2
          - labels: '{cluster="prod-us",namespace="commerce",service="payments-native"}'
            value: 0
          - labels: '{cluster="prod-us",namespace="commerce",service="straddle-test"}'
            value: 0.8957

      - expr: |
          round(
            histogram_fraction(
              0.3,
              +Inf,
              sum by (cluster, namespace, service) (
                rate(http_request_duration_seconds{service="checkout-native",status!~"5.."}[5m])
              )
            ),
            0.0001
          )
        eval_time: 5m
        exp_samples:
          - labels: '{cluster="prod-us",namespace="commerce",service="checkout-native"}'
            value: 0.2

    alert_rule_test:
      - eval_time: 65m
        alertname: NativeLatencySLOBurnRatePage
        exp_alerts:
          - exp_labels:
              cluster: prod-us
              namespace: commerce
              service: checkout-native
              severity: page
              slo: latency_300ms_99pct_30d
            exp_annotations:
              summary: "High latency SLO burn rate on checkout-native (native histogram)"
              description: "checkout-native slow-request ratio (>300ms) is 0.2000 (99% 30d latency SLO; 14.4x=0.1440, 6x=0.0600)."
```

Run validation and both unit test suites with `prom/prometheus:v3.16.0`:

```bash
docker run --rm -v "$(pwd):/work" --entrypoint promtool prom/prometheus:v3.16.0 \
  check config /work/prometheus.yml

docker run --rm -v "$(pwd):/work" --entrypoint promtool prom/prometheus:v3.16.0 \
  check rules /work/classic_latency_slo_rules.yml /work/native_latency_slo_rules.yml

docker run --rm -v "$(pwd):/work" --entrypoint promtool prom/prometheus:v3.16.0 \
  test rules /work/classic_latency_slo_test.yml /work/native_latency_slo_test.yml
```

```text
Checking /work/prometheus.yml
 SUCCESS: /work/prometheus.yml is valid prometheus config file syntax

Checking /work/classic_latency_slo_rules.yml
  SUCCESS: 10 rules found

Checking /work/native_latency_slo_rules.yml
  SUCCESS: 9 rules found

Processing test file: /work/classic_latency_slo_test.yml
  SUCCESS

Processing test file: /work/native_latency_slo_test.yml
  SUCCESS
```

## Routing Latency Burn-Rate Alerts to OneUptime

Once Prometheus evaluates your multi-window latency burn-rate rules, route `severity="page"` alerts into on-call paging through the [OneUptime Prometheus Alertmanager integration](https://oneuptime.com/docs/en/integrations/prometheus-alertmanager). Keep `send_resolved: true` so the short window (`5m` or `30m`) automatically closes the incident in OneUptime minutes after latency recovers, and inhibit `severity="ticket"` while `severity="page"` is already firing for the same service:

```yaml
# alertmanager.yml
route:
  group_by: ['alertname', 'cluster', 'namespace', 'service']
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 3h
  receiver: 'oneuptime-ticket'
  routes:
    - matchers:
        - severity = "page"
      receiver: 'oneuptime-page'

inhibit_rules:
  - source_matchers:
      - severity = "page"
    target_matchers:
      - severity = "ticket"
    equal: ['cluster', 'namespace', 'service', 'slo']

receivers:
  - name: 'oneuptime-page'
    webhook_configs:
      - url: 'YOUR_ONEUPTIME_PAGE_WEBHOOK_URL'
        send_resolved: true

  - name: 'oneuptime-ticket'
    webhook_configs:
      - url: 'YOUR_ONEUPTIME_TICKET_WEBHOOK_URL'
        send_resolved: true
```

## Summary

- Count slow events directly with `1 - (sum by (...) (rate(..._bucket{le="0.3"}[W])) / sum by (...) (rate(..._count[W])))` instead of thresholding `histogram_quantile()`, which cannot rank burn rate or aggregate across time and instances.
- With classic histograms, deploy the exact SLO threshold bucket across 100% of pods before enabling burn-rate alerts, strip `le` via matching `sum by (...)` on both sides, filter `5xx` consistently, guard `_count > 0`, and run a bucket-coverage alert.
- On Prometheus `v3.8+`, switch to native histograms (`scrape_native_histograms: true`, schema `3` or finer) with `1 - histogram_fraction(0, 0.3, ...)` guarded by `histogram_count(...) > 0` so future latency threshold changes never require re-instrumenting services.
