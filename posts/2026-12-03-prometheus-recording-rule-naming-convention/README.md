# How to Name Prometheus Recording Rules with `level:metric:operations`

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, PromQL, Recording Rules, Naming Convention, Observability

Description: Use Prometheus's level:metric:operations naming convention for counters, ratios, histograms, and federated rules, and enforce it with promtool and a Python linter.

During an incident, you open a firing alert whose expression reads `http_errors_5m > 0.05`. Nothing in that metric name tells you whether it is a per-second error rate or a ratio from 0 to 1, which labels (`instance`, `path`, `job`) survived aggregation, or whether someone averaged per-instance percentages instead of dividing summed totals. You end up grepping through rule repositories while pages keep firing.

`promtool` will not catch this for you. Even with every built-in linter enabled in Prometheus `v3.16.0`, `promtool check rules --lint=all --lint-fatal` validates YAML syntax, PromQL parsing, and duplicate rules, while happily accepting inconsistent or misleading recording rule names.

The [official Prometheus recording rule best practices](https://prometheus.io/docs/practices/rules/) solve this with a strict three-part format:

```text
level:metric:operations
```

When a team follows this convention consistently, any engineer can infer a series's label cardinality, source metric, and mathematical transformations directly from its name, and spot statistically invalid rollups like averaging ratios during code review.

All `promtool` checks, unit tests, federation responses, and Python linter runs below were verified against `prom/prometheus:v3.16.0`.

## Why Colons (`:`) Are Reserved for Recording Rules

In the [Prometheus data model](https://prometheus.io/docs/concepts/data_model/), colons (`:`) are explicitly reserved for user-defined recording rules and should not be used by exporters or direct instrumentation (see also the [metric and label naming guide](https://prometheus.io/docs/practices/naming/) for base unit, `_total`, and ratio conventions).

That single character restriction gives you three practical guarantees:

1. **Unambiguous visual separation:** Any metric containing `:` is precomputed by a recording rule; any metric without `:` comes directly from an exporter or instrumented service.
2. **Safe federation matching:** Hierarchical federation can pull only aggregated recording rules with `{__name__=~"job:.*"}` without accidentally scraping high-cardinality raw series.
3. **Unquoted PromQL compatibility:** Classic Prometheus metric identifiers match `[a-zA-Z_:][a-zA-Z0-9_:]*`.

Prometheus `v3.0.0` introduced [UTF-8 metric name support](https://prometheus.io/docs/guides/utf8/), which makes a subtle trap easy to trigger. A recording rule named `job.http.requests.rate5m` passes `promtool check rules` in Prometheus `v3.16.0` because dots are valid UTF-8 characters. The moment an alert or dashboard queries that name without UTF-8 quoting (`{"job.http.requests.rate5m"}`), PromQL rejects it:

```text
Checking /rules/utf8-query-fail.yml
  FAILED:
/rules/utf8-query-fail.yml: 7:15: group "utf8-pitfall", rule 2, "HighTraffic": could not parse expression: 1:4: parse error: unexpected character: '.'
```

Sticking to `[a-zA-Z_:][a-zA-Z0-9_:]*` and `level:metric:operations` avoids quoted-selector friction across dashboards, alerts, and downstream PromQL engines.

## Breaking Down the `level:metric:operations` Grammar

Each colon separates one structural fact about the recorded time series:

```mermaid
flowchart TD
    Name["path:http_request_failures_per_http_requests:ratio_rate5m"]
    Name --> L["level: path"]
    Name --> M["metric: http_request_failures_per_http_requests"]
    Name --> O["operations: ratio_rate5m"]

    L --> LDesc["Labels remaining after aggregation (plus implicit job)"]
    M --> MDesc["Original base metric(s), _total stripped after rate(), joined by _per_ for ratios"]
    O --> ODesc["Applied functions, newest (outermost) first; redundant sum omitted"]
```

### 1. `level`: Remaining Aggregation Labels

`level` lists the labels that remain on the output series after aggregation, separated by underscores (for example, `instance_path`, `path`, or `job`).

The official guidelines strongly recommend aggregating with `without (...)` instead of `by (...)` so identifying target labels like `job` (and cluster or namespace labels in Kubernetes) are preserved automatically. With `without (...)`, naming becomes mechanical:

- Start with the distinguishing labels on the input series, such as `instance_path`.
- Every label you pass to `without (...)` is removed from `level` in the output rule name (`instance_path` minus `instance` becomes `path`).
- Once no instrumentation or per-instance labels remain, write `job` as `level` (`path` minus `path` becomes `job`).
- If a rule does no aggregation (such as taking `rate()` at the leaf level), the output `level` matches the input labels (`instance_path`).
- In multi-cluster or Kubernetes setups where `namespace` or `cluster` distinguishes series above `job`, include those labels explicitly in `level` (for example, `namespace_job` or `cluster_job`).

### 2. `metric`: Unchanged Source Metric Name

Keep the original metric name intact so engineers can trace a recorded series straight back to application code or exporter docs. There are three defined adjustments:

- **Counters after `rate()` or `irate()`:** Strip the `_total` suffix (`http_requests_total` becomes `http_requests`), because the series is now a per-second rate rather than a cumulative count.
- **Counters summed without `rate()`:** Keep `_total` intact (`path:http_requests_total:sum`), because the result is still a cumulative counter.
- **Divisions and averages:** For ratios between two metrics, join numerator and denominator with `_per_` (`http_request_failures_per_http_requests`). For average observation sizes computed from a Summary or Histogram's `_sum` and `_count`, strip both `_sum` and `_count` and keep the base metric (`http_request_duration_seconds`).

### 3. `operations`: Newest Operation First

List operations from outermost to innermost (the order you read a nested PromQL expression from left to right):

- **Order newest first:** Applying `avg()` on top of a `rate5m` series produces `avg_rate5m`, not `rate5m_avg`.
- **Omit redundant `sum`:** When `sum()` is combined with another operation such as `rate5m`, drop `sum` (`path:http_requests:rate5m`, not `path:http_requests:sum_rate5m`). Use `sum` only when summing directly with no other operation (`path:http_requests_total:sum`).
- **Merge associative operations:** Repeated associative operators collapse (`min_min` becomes `min`, `max_max` becomes `max`).
- **Special suffixes:** Use `ratio` for divisions (`ratio_rate5m`) and `mean<window>` for `_sum / _count` averages (`mean5m`). For classic histogram quantiles, the widely used community extension of this convention is `p99_rate5m` or `p95_rate5m` (note that Prometheus's core naming doc defines `mean5m` explicitly, while `p<NN>_rate<window>` is the established community pattern).

### Good vs. Bad Recording Rule Names

| Scenario | Bad Name | Good Name | Why the Bad Name Fails |
| :--- | :--- | :--- | :--- |
| 5m request rate per job | `http_requests_5m` | `job:http_requests:rate5m` | Missing colons; indistinguishable from a raw metric; hides aggregation level and operation |
| Counter rate keeping `_total` | `job:http_requests_total:rate5m` | `job:http_requests:rate5m` | `_total` implies a monotonic counter, but `rate()` already converted it to a per-second rate |
| Direct counter sum | `path:http_requests:sum` | `path:http_requests_total:sum` | Dropping `_total` without `rate()` hides that the series is still a cumulative counter |
| Summed 5m rate | `path:http_requests:sum_rate5m` | `path:http_requests:rate5m` | `sum` is redundant when another operation (`rate5m`) is present |
| Reversed operation order | `job:http_requests:rate5m_avg` | `job:http_requests:avg_rate5m` | Operations must be ordered newest (outermost) first |
| Error ratio without `_per_` | `job:http_errors:ratio_rate5m` | `job:http_request_failures_per_http_requests:ratio_rate5m` | Does not state numerator and denominator, making unit and base series unclear |
| Quantile keeping `_bucket` and `le` | `job_le:http_request_duration_seconds_bucket:p99_rate5m` | `job:http_request_duration_seconds:p99_rate5m` | `histogram_quantile()` consumes buckets and drops `le`; keeping them misleads queries |
| Dotted UTF-8 metric name | `job.http.requests.rate5m` | `job:http_requests:rate5m` | Passes `promtool` in Prometheus v3 but breaks unquoted PromQL selectors |

## Naming Patterns Across Real Production Metrics

Applying `level:metric:operations` to simple counters is straightforward, but real production rule sets also handle multi-tier rollups, error ratios, classic histograms, and cross-cluster federation. Each pattern follows a small set of deterministic transformations.

### Counters, Rates, and Multi-Level Aggregation Hierarchies

Multi-level rollups work best when each tier strips one label using `without (...)` and consumes the tier immediately above it inside the **same rule group**. Because Prometheus evaluates rules sequentially within a group ([recording rules documentation](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/)), putting producers before consumers avoids one-cycle lag. See [How to Order Dependent Recording Rules for Same-Cycle Evaluation](https://oneuptime.com/blog/post/2026-11-21-prometheus-dependent-recording-rule-order/view) for the group-scheduling mechanics behind this pattern.

```mermaid
flowchart TD
    Raw["Raw Counter: http_requests_total (job, instance, path)"]
    L1["instance_path:http_requests:rate5m (rate[5m], drops _total)"]
    L2["path:http_requests:rate5m (sum without instance)"]
    L3["job:http_requests:rate5m (sum without path)"]
    Ratio["job:http_request_failures_per_http_requests:ratio_rate5m"]
    Alert["Alert: HighJobErrorRatio (preserves job)"]
    Fed["Federation: match[]={__name__=~'job:.*'}"]

    Raw --> L1
    L1 --> L2
    L2 --> L3
    L3 --> Ratio
    Ratio --> Alert
    L3 --> Fed
```

### Error Ratios Without Averaging Ratios

When aggregating a ratio to a higher level, always sum the numerator and denominator separately and divide afterward. Never average a lower-level ratio.

Suppose `/checkout` runs across two instances:

- `api-1:8080` serves `80 req/s` with `1 failure/s` (`1.25%` errors).
- `api-2:8080` serves `10 req/s` with `5 failures/s` (`50%` errors).

The real path error ratio is `(1 + 5) / (80 + 10) = 6 / 90 = 0.06667` (`6.67%`). Averaging the two instance ratios instead gives `(0.0125 + 0.50) / 2 = 0.25625` (`25.63%`), almost 4x too high.

Notice how `level:metric:operations` catches this automatically: naming the broken rule honestly produces `path:http_request_failures_per_http_requests:avg_ratio_rate5m`. Seeing `avg_ratio` or `avg_mean` in a pull request immediately flags a statistical bug.

If your application exposes a single counter with a status label (`http_requests_total{status="500"}`) instead of separate failure and request counters, record `instance_path_status:http_requests:rate5m` first, then name the filtered ratio rule explicitly so the numerator is unmistakable (for example, `job:http_requests_5xx_per_http_requests:ratio_rate5m`).

### Histograms, Quantiles (`p99_rate5m`), and Means (`mean5m`)

Classic histograms emit `_bucket` (with a `le` label), `_sum`, and `_count` series. Two naming details keep them predictable:

- **Pre-aggregating buckets:** Keep `le` in `level` and `_bucket` in `metric` (such as `job_le:http_request_duration_seconds_bucket:rate5m`) until `histogram_quantile()` runs. That tells every reader the `le` label is still present and safe to pass into `histogram_quantile()`.
- **Computing quantiles and means:** Once `histogram_quantile(0.99, ...)` runs, `le` disappears from the output, so strip `le` from `level` and `_bucket` from `metric` (`job:http_request_duration_seconds:p99_rate5m`). When dividing `_sum` by `_count` for average duration, drop `_sum` and `_count` and replace `rate` with `mean` (`path:http_request_duration_seconds:mean5m`).

Here is a complete rule file (`http-recording-rules.yml`) implementing counters, direct sums, multi-level rollups, ratios, histogram quantiles, means, chained aggregations, and same-group alerts:

```yaml
# http-recording-rules.yml
groups:
  - name: http-requests-recording-rules
    interval: 1m
    rules:
      # 1. Counter -> rate5m at leaf level (drop _total after rate())
      - record: instance_path:http_requests:rate5m
        expr: rate(http_requests_total[5m])

      - record: instance_path:http_request_failures:rate5m
        expr: rate(http_request_failures_total[5m])

      # 2. Direct counter sum without rate() (keep _total and explicit :sum)
      - record: path:http_requests_total:sum
        expr: sum without (instance) (http_requests_total)

      # 3. Roll up instance -> path -> job (omit redundant _sum when rate5m is present)
      - record: path:http_requests:rate5m
        expr: sum without (instance) (instance_path:http_requests:rate5m)

      - record: path:http_request_failures:rate5m
        expr: sum without (instance) (instance_path:http_request_failures:rate5m)

      - record: job:http_requests:rate5m
        expr: sum without (path) (path:http_requests:rate5m)

      - record: job:http_request_failures:rate5m
        expr: sum without (path) (path:http_request_failures:rate5m)

      # 4. Ratios: aggregate numerator & denominator first, then divide (_per_ + ratio)
      - record: path:http_request_failures_per_http_requests:ratio_rate5m
        expr: |2
          path:http_request_failures:rate5m
          /
          path:http_requests:rate5m

      - record: job:http_request_failures_per_http_requests:ratio_rate5m
        expr: |2
          job:http_request_failures:rate5m
          /
          job:http_requests:rate5m

      # 5. Downstream alert in the same group for same-cycle evaluation
      - alert: HighJobErrorRatio
        expr: job:http_request_failures_per_http_requests:ratio_rate5m > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High 5xx error ratio on {{ $labels.job }}"
          description: "Job {{ $labels.job }} error ratio is {{ $value | humanizePercentage }} over 5m."

  - name: http-latency-recording-rules
    interval: 1m
    rules:
      # 6. Classic histogram buckets: keep le in level and _bucket in metric until quantile
      - record: path_le:http_request_duration_seconds_bucket:rate5m
        expr: sum without (instance) (rate(http_request_duration_seconds_bucket[5m]))

      - record: job_le:http_request_duration_seconds_bucket:rate5m
        expr: sum without (path) (path_le:http_request_duration_seconds_bucket:rate5m)

      # 7. Histogram quantile: histogram_quantile drops le, strip _bucket, newest op first
      - record: job:http_request_duration_seconds:p99_rate5m
        expr: histogram_quantile(0.99, job_le:http_request_duration_seconds_bucket:rate5m)

      # 8. Mean observation size from _sum and _count: drop _sum/_count, use mean5m
      - record: instance_path:http_request_duration_seconds_sum:rate5m
        expr: rate(http_request_duration_seconds_sum[5m])

      - record: instance_path:http_request_duration_seconds_count:rate5m
        expr: rate(http_request_duration_seconds_count[5m])

      - record: path:http_request_duration_seconds:mean5m
        expr: |2
          sum without (instance) (instance_path:http_request_duration_seconds_sum:rate5m)
          /
          sum without (instance) (instance_path:http_request_duration_seconds_count:rate5m)

      # 9. Chained operations: newest operation first (avg applied after rate5m)
      - record: job:http_request_duration_seconds_count:avg_rate5m
        expr: avg without (instance, path) (instance_path:http_request_duration_seconds_count:rate5m)

      - alert: HighJobLatencyP99
        expr: job:http_request_duration_seconds:p99_rate5m > 0.5
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High p99 latency on {{ $labels.job }}"
          description: "Job {{ $labels.job }} p99 latency is {{ $value | humanizeDuration }}."
```

### Federated Recording Rules and Cross-Cluster Rollups

The [Prometheus federation documentation](https://prometheus.io/docs/prometheus/latest/federation/) relies directly on the `level:` prefix to scrape only coarse rollups from regional servers into a global Prometheus instance:

```yaml
# global-prometheus.yml
scrape_configs:
  - job_name: federate-regional
    scrape_interval: 30s
    honor_labels: true
    metrics_path: /federate
    params:
      "match[]":
        - '{__name__=~"job:.*"}'
    static_configs:
      - targets:
          - prometheus-us-east-1:9090
          - prometheus-eu-west-1:9090
```

Querying `/federate?match[]={__name__=~"job:.*"}` against a Prometheus `v3.16.0` server configured with `external_labels: {cluster: us-east-1}` and a rule chain dropping `instance`, `handler`, and `code` returns only the job-level recording rule and zero raw metrics:

```text
# TYPE job:prometheus_http_requests:rate5m untyped
job:prometheus_http_requests:rate5m{job="prometheus",cluster="us-east-1",instance=""} 0.03268282525403965 1796302570438
```

Watch out for two subtle federation pitfalls:

1. **Unremoved labels leak into `job:` series:** Prometheus's own `prometheus_http_requests_total` has both `handler` and `code`. If your rollup only runs `sum without (instance)` and `sum without (handler)`, `code="200"` stays attached to `job:prometheus_http_requests:rate5m`. Always inspect the actual label set or test it with `promtool test rules`, and include every aggregated label in `without (handler, code)`.
2. **Global cross-cluster name collisions:** If regional servers export `job:http_requests:rate5m` (each stamped with an external `cluster` label), the global Prometheus server cannot name its `sum without (cluster)` rollup `job:http_requests:rate5m` without colliding with the federated input metric. Instead, have regional servers record `cluster_job:http_requests:rate5m` and federate `{__name__=~"cluster_job:.*"}` so the global server can roll up cleanly in both directions:

```mermaid
flowchart LR
    R1["Regional Prometheus (cluster=us-east-1): cluster_job:http_requests:rate5m"]
    R2["Regional Prometheus (cluster=eu-west-1): cluster_job:http_requests:rate5m"]
    Fed["Global /federate scrape (honor_labels: true, match[]={__name__=~'cluster_job:.*'})"]
    G1["Global Rule: job:http_requests:rate5m (sum without cluster)"]
    G2["Global Rule: cluster:http_requests:rate5m (sum without job)"]

    R1 --> Fed
    R2 --> Fed
    Fed --> G1
    Fed --> G2
```

```yaml
# global-federation-rules.yml
groups:
  - name: global-federation-rollups
    interval: 1m
    rules:
      - record: job:http_requests:rate5m
        expr: sum without (cluster) (cluster_job:http_requests:rate5m)

      - record: cluster:http_requests:rate5m
        expr: sum without (job) (cluster_job:http_requests:rate5m)
```

If you ever need to federate recording rules whose expression dropped `job` entirely, see [How to Include Recording Rules Without a Job Label in Prometheus Federation](https://oneuptime.com/blog/post/2026-11-30-how-to-include-recording-rules-without-a-job-label-in-prometheus-federation/view).

## Verifying Rules with `promtool` and Enforcing Naming in CI

A solid CI pipeline validates recording rules in three layers: syntax and duplicate checks (`promtool check rules`), label and math assertions (`promtool test rules`), and naming convention linting.

### Step 1: Validate Syntax and Duplicates with `promtool check rules`

```bash
docker run --rm -v "$PWD:/rules:ro" --entrypoint promtool \
  prom/prometheus:v3.16.0 \
  check rules --lint=all --lint-fatal /rules/http-recording-rules.yml
```

Expected output:

```text
Checking /rules/http-recording-rules.yml
  SUCCESS: 18 rules found
```

Remember: `promtool check rules --lint=all --lint-fatal` only checks YAML structure, PromQL syntax, and duplicate rules (exiting with code `3` on lint errors). It does not check `level:metric:operations`.

### Step 2: Verify Preserved Labels, Math, and Alerts with `promtool test rules`

Unit tests confirm that every rule outputs the exact labels advertised by its `level` prefix, that ratios weight traffic properly, and that downstream alerts fire with the expected labels and annotations. Save this alongside `http-recording-rules.yml` as `http-recording-rules-test.yml`:

```yaml
# http-recording-rules-test.yml
rule_files:
  - http-recording-rules.yml

evaluation_interval: 1m

tests:
  - interval: 1m
    input_series:
      - series: 'http_requests_total{job="checkout-api",instance="api-1:8080",path="/checkout"}'
        values: '0+4800x15'
      - series: 'http_request_failures_total{job="checkout-api",instance="api-1:8080",path="/checkout"}'
        values: '0+60x15'
      - series: 'http_requests_total{job="checkout-api",instance="api-2:8080",path="/checkout"}'
        values: '0+600x15'
      - series: 'http_request_failures_total{job="checkout-api",instance="api-2:8080",path="/checkout"}'
        values: '0+300x15'
      - series: 'http_requests_total{job="checkout-api",instance="api-1:8080",path="/search"}'
        values: '0+600x15'
      - series: 'http_request_failures_total{job="checkout-api",instance="api-1:8080",path="/search"}'
        values: '0+0x15'

      - series: 'http_request_duration_seconds_bucket{job="checkout-api",instance="api-1:8080",path="/checkout",le="0.1"}'
        values: '0+600x15'
      - series: 'http_request_duration_seconds_bucket{job="checkout-api",instance="api-1:8080",path="/checkout",le="0.5"}'
        values: '0+2400x15'
      - series: 'http_request_duration_seconds_bucket{job="checkout-api",instance="api-1:8080",path="/checkout",le="1.0"}'
        values: '0+3000x15'
      - series: 'http_request_duration_seconds_bucket{job="checkout-api",instance="api-1:8080",path="/checkout",le="+Inf"}'
        values: '0+3000x15'
      - series: 'http_request_duration_seconds_bucket{job="checkout-api",instance="api-2:8080",path="/checkout",le="0.1"}'
        values: '0+600x15'
      - series: 'http_request_duration_seconds_bucket{job="checkout-api",instance="api-2:8080",path="/checkout",le="0.5"}'
        values: '0+2400x15'
      - series: 'http_request_duration_seconds_bucket{job="checkout-api",instance="api-2:8080",path="/checkout",le="1.0"}'
        values: '0+3000x15'
      - series: 'http_request_duration_seconds_bucket{job="checkout-api",instance="api-2:8080",path="/checkout",le="+Inf"}'
        values: '0+3000x15'

      - series: 'http_request_duration_seconds_sum{job="checkout-api",instance="api-1:8080",path="/checkout"}'
        values: '0+900x15'
      - series: 'http_request_duration_seconds_count{job="checkout-api",instance="api-1:8080",path="/checkout"}'
        values: '0+3000x15'
      - series: 'http_request_duration_seconds_sum{job="checkout-api",instance="api-2:8080",path="/checkout"}'
        values: '0+1500x15'
      - series: 'http_request_duration_seconds_count{job="checkout-api",instance="api-2:8080",path="/checkout"}'
        values: '0+3000x15'

    promql_expr_test:
      - expr: path:http_requests:rate5m
        eval_time: 5m
        exp_samples:
          - labels: 'path:http_requests:rate5m{job="checkout-api",path="/checkout"}'
            value: 90
          - labels: 'path:http_requests:rate5m{job="checkout-api",path="/search"}'
            value: 10

      - expr: job:http_requests:rate5m
        eval_time: 5m
        exp_samples:
          - labels: 'job:http_requests:rate5m{job="checkout-api"}'
            value: 100

      - expr: path:http_requests_total:sum
        eval_time: 5m
        exp_samples:
          - labels: 'path:http_requests_total:sum{job="checkout-api",path="/checkout"}'
            value: 27000
          - labels: 'path:http_requests_total:sum{job="checkout-api",path="/search"}'
            value: 3000

      - expr: job:http_request_failures_per_http_requests:ratio_rate5m
        eval_time: 5m
        exp_samples:
          - labels: 'job:http_request_failures_per_http_requests:ratio_rate5m{job="checkout-api"}'
            value: 0.06

      - expr: job:http_request_duration_seconds:p99_rate5m
        eval_time: 5m
        exp_samples:
          - labels: 'job:http_request_duration_seconds:p99_rate5m{job="checkout-api"}'
            value: 0.975

      - expr: path:http_request_duration_seconds:mean5m
        eval_time: 5m
        exp_samples:
          - labels: 'path:http_request_duration_seconds:mean5m{job="checkout-api",path="/checkout"}'
            value: 0.4

      - expr: job:http_request_duration_seconds_count:avg_rate5m
        eval_time: 5m
        exp_samples:
          - labels: 'job:http_request_duration_seconds_count:avg_rate5m{job="checkout-api"}'
            value: 50

    alert_rule_test:
      - eval_time: 10m
        alertname: HighJobErrorRatio
        exp_alerts:
          - exp_labels:
              severity: critical
              job: checkout-api
            exp_annotations:
              summary: "High 5xx error ratio on checkout-api"
              description: "Job checkout-api error ratio is 6% over 5m."
      - eval_time: 10m
        alertname: HighJobLatencyP99
        exp_alerts:
          - exp_labels:
              severity: warning
              job: checkout-api
            exp_annotations:
              summary: "High p99 latency on checkout-api"
              description: "Job checkout-api p99 latency is 975ms."
```

Run the test suite:

```bash
docker run --rm -v "$PWD:/rules:ro" --entrypoint promtool \
  prom/prometheus:v3.16.0 \
  test rules /rules/http-recording-rules-test.yml
```

Expected output:

```text
Processing test file: /rules/http-recording-rules-test.yml
  SUCCESS
```

### Step 3: Enforce `level:metric:operations` with a Python Linter

To catch naming drift automatically in CI, run a lightweight Python script (requires `pip install pyyaml`) right after `promtool`:

```python
#!/usr/bin/env python3
"""Lint Prometheus recording rule names against level:metric:operations."""

import re
import sys
from pathlib import Path
import yaml

LEGACY_NAME_RE = re.compile(r"^[a-zA-Z_:][a-zA-Z0-9_:]*$")
RATE_OPS_RE = re.compile(r"(^|_)(i?rate|increase|ratio|mean)\d*[smhdwy]?($|_)")
ASSOC_DUP_RE = re.compile(r"(^|_)(sum|min|max)_\2($|_)")
OUTER_BEFORE_RATE_RE = re.compile(
    r"(^|_)i?rate\d*[smhdwy]?_(avg|min|max|ratio|p\d+|quantile)($|_)"
)
WITHOUT_RE = re.compile(r"\bwithout\s*\(([^)]+)\)")


def check_rule(record: str, expr: str) -> list[str]:
    errors: list[str] = []

    if not LEGACY_NAME_RE.match(record):
        errors.append(
            "name uses non-legacy characters (requires quoted PromQL syntax); "
            "stick to [a-zA-Z_:][a-zA-Z0-9_:]*"
        )
        return errors

    parts = record.split(":")
    if len(parts) != 3 or any(not p for p in parts):
        errors.append(
            "expected exactly three non-empty segments in level:metric:operations format"
        )
        return errors

    level, metric, operations = parts

    if metric.endswith("_total") and RATE_OPS_RE.search(operations):
        errors.append(
            f"strip '_total' from metric '{metric}' when applying '{operations}'"
        )

    op_tokens = operations.split("_")
    if "sum" in op_tokens and len(op_tokens) > 1:
        errors.append(
            f"omit redundant 'sum' from operations '{operations}' when combined with other operations"
        )

    dup = ASSOC_DUP_RE.search(operations)
    if dup:
        errors.append(
            f"merge repeated associative operation '{dup.group(2)}_{dup.group(2)}' into '{dup.group(2)}'"
        )

    if OUTER_BEFORE_RATE_RE.search(operations):
        errors.append(
            f"list operations newest-first in '{operations}' (e.g. 'avg_rate5m', not 'rate5m_avg')"
        )

    if "ratio" in op_tokens and "_per_" not in metric:
        errors.append(
            f"ratio rule metric '{metric}' should name numerator and denominator with '_per_'"
        )

    if "histogram_quantile(" in expr:
        if metric.endswith("_bucket"):
            errors.append(
                f"strip '_bucket' from metric '{metric}' after histogram_quantile()"
            )
        if re.search(r"(^|_)le($|_)", level):
            errors.append(
                f"remove 'le' from level '{level}' because histogram_quantile() drops 'le'"
            )

    without_sets = [
        {lbl.strip() for lbl in m.group(1).split(",") if lbl.strip()}
        for m in WITHOUT_RE.finditer(expr)
    ]
    if without_sets:
        always_dropped = set.intersection(*without_sets)
        leaked = sorted(
            lbl for lbl in always_dropped
            if re.search(rf"(^|_){re.escape(lbl)}($|_)", level)
        )
        if leaked:
            errors.append(
                f"label(s) {leaked} aggregated away by without() still appear in level '{level}'"
            )

    return errors


def lint_file(path: Path) -> list[str]:
    findings: list[str] = []
    data = yaml.safe_load(path.read_text(encoding="utf-8")) or {}
    for group in data.get("groups", []):
        gname = group.get("name", "<unnamed>")
        for rule in group.get("rules", []):
            record = rule.get("record")
            if not record:
                continue
            expr = str(rule.get("expr", ""))
            for err in check_rule(record, expr):
                findings.append(f"{path}: group={gname} record={record}: {err}")
    return findings


def main(argv: list[str]) -> int:
    if not argv:
        print("Usage: lint_recording_rules.py <rule-file.yml> [...]", file=sys.stderr)
        return 2
    all_findings: list[str] = []
    for arg in argv:
        all_findings.extend(lint_file(Path(arg)))
    if all_findings:
        for line in all_findings:
            print(f"FAIL {line}")
        print(f"\nFound {len(all_findings)} naming violation(s).")
        return 1
    print(f"OK: checked {len(argv)} rule file(s) with 0 naming violations.")
    return 0


if __name__ == "__main__":
    raise SystemExit(main(sys.argv[1:]))
```

Running it against `http-recording-rules.yml` passes cleanly:

```bash
python3 lint_recording_rules.py http-recording-rules.yml
```

```text
OK: checked 1 rule file(s) with 0 naming violations.
```

Running it against a file (`bad-names.yml`) covering seven anti-patterns from the earlier table plus a rule that keeps `instance` in `level` after `without (instance)` catches all nine violations that `promtool check rules --lint=all --lint-fatal` allowed through:

```text
FAIL bad-names.yml: group=bad-naming-examples record=http_requests_5m: expected exactly three non-empty segments in level:metric:operations format
FAIL bad-names.yml: group=bad-naming-examples record=job:http_requests_total:rate5m: strip '_total' from metric 'http_requests_total' when applying 'rate5m'
FAIL bad-names.yml: group=bad-naming-examples record=job:http_requests:sum_rate5m: omit redundant 'sum' from operations 'sum_rate5m' when combined with other operations
FAIL bad-names.yml: group=bad-naming-examples record=job:http_requests:rate5m_avg: list operations newest-first in 'rate5m_avg' (e.g. 'avg_rate5m', not 'rate5m_avg')
FAIL bad-names.yml: group=bad-naming-examples record=job.http.requests.rate5m: name uses non-legacy characters (requires quoted PromQL syntax); stick to [a-zA-Z_:][a-zA-Z0-9_:]*
FAIL bad-names.yml: group=bad-naming-examples record=job_le:http_request_duration_seconds_bucket:p99_rate5m: strip '_bucket' from metric 'http_request_duration_seconds_bucket' after histogram_quantile()
FAIL bad-names.yml: group=bad-naming-examples record=job_le:http_request_duration_seconds_bucket:p99_rate5m: remove 'le' from level 'job_le' because histogram_quantile() drops 'le'
FAIL bad-names.yml: group=bad-naming-examples record=instance_path:http_requests:rate5m: label(s) ['instance'] aggregated away by without() still appear in level 'instance_path'
FAIL bad-names.yml: group=bad-naming-examples record=job:http_errors:ratio_rate5m: ratio rule metric 'http_errors' should name numerator and denominator with '_per_'

Found 9 naming violation(s).
```

### What Each CI Check Catches

| Check | Catches | Does Not Catch |
| :--- | :--- | :--- |
| `promtool check rules --lint=all --lint-fatal` | YAML schema errors, PromQL parse errors, duplicate rules | Missing colons, `_total` left after `rate()`, reversed operation order, UTF-8 names needing quotes |
| `promtool test rules` | Missing/leaked labels, wrong weighted ratios, broken alert thresholds and annotations | Stylistic naming drift if test queries use the same bad name |
| `lint_recording_rules.py` | Missing `level:metric:operations` segments, `_total` / `_bucket` / `le` leaks, redundant `sum`, reversed ops | Runtime label leaks from labels omitted in `without (...)` (caught by `promtool test rules`), or missing `_total` on direct `:sum` rules |

## Feeding Well-Named Recording Rules into Alerting and OneUptime

Consistent `level` prefixes and `without (...)` aggregations pay off immediately once alerts leave Prometheus for Alertmanager and your incident platform.

In the [OneUptime Prometheus Alertmanager integration](https://oneuptime.com/docs/en/integrations/prometheus-alertmanager), Alertmanager posts grouped alert JSON to a OneUptime Incoming Request monitor's Heartbeat URL (`https://oneuptime.com/heartbeat/<secret key>`), and OneUptime renders incident titles from `commonLabels` (for example, `{{requestBody.commonLabels.alertname}} on {{requestBody.commonLabels.job}}`) while opening one incident per `requestBody.alerts[*].fingerprint` and auto-resolving on `resolved`.

If an upstream recording rule used `sum by (path)` instead of `sum without (instance)` and silently stripped `job`, Alertmanager loses `job` in `commonLabels`, OneUptime leaves `{{requestBody.commonLabels.job}}` unexpanded in the incident title, and alerts from unrelated services merge unexpectedly. When every alerting rule targets a `job:` recording rule built with `without (...)`, the `job` label is guaranteed to arrive in Alertmanager and OneUptime:

```yaml
# alertmanager.yml
route:
  receiver: oneuptime
  group_by: ["alertname", "job"]

receivers:
  - name: oneuptime
    webhook_configs:
      - url: "https://oneuptime.com/heartbeat/<secret key>"
        send_resolved: true
```

## Review Checklist for Every New Recording Rule

Before merging any Prometheus recording rule pull request, check five things:

1. Does `record` match `[a-zA-Z_:][a-zA-Z0-9_:]*` with exactly two colons (`level:metric:operations`)?
2. Does `expr` use `without (...)` so `job` and cluster metadata survive, and does `level` exclude every label listed inside `without (...)`?
3. Was `_total` stripped after `rate()`/`irate()`, kept after a direct `sum()`, and `_bucket` + `le` stripped after `histogram_quantile()`?
4. Are operations ordered newest-first (`avg_rate5m`, `ratio_rate5m`, `p99_rate5m`) with redundant `sum` omitted and ratios computed by dividing summed rates (`_per_`)?
5. Do `promtool check rules --lint=all --lint-fatal`, `promtool test rules`, and `lint_recording_rules.py` all exit `0`?
