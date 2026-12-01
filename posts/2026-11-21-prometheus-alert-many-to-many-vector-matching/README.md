# How to Prevent Prometheus Alert Rules from Failing with Many-to-Many Vector Matching Errors

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Monitoring, Alerting

Description: Diagnose duplicate PromQL matching keys and repair alert joins by choosing a stable label key, aggregating intentionally, and testing multiple input series.

A rule can pass `promtool check rules` and fail only after a second replica appears. The expression was syntactically valid, but the live series no longer satisfy its vector-matching assumptions. This is common when an alert joins per-instance measurements on a service label shared by several instances.

The repair is to decide what one output series means. Adding `group_left` until the error disappears can change cardinality or still fail when the supposedly unique side contains duplicates.

## Identify the matching key

Consider this deliberately problematic expression, assuming an application exports an HTTP request counter:

```promql
rate(http_requests_total{status=~"5.."}[5m])
  / on (cluster, service)
rate(http_requests_total[5m])
```

The key is `(cluster, service)`. Neither side is necessarily unique for that key: the left can contain several instances and error status codes, while the right can contain several instances, methods, and statuses.

Prometheus arithmetic and comparison joins require a defined one-to-one or many-to-one relationship. `group_left` allows several left-hand series to match one right-hand series; it does not permit arbitrary many-to-many arithmetic. [Vector matching](https://prometheus.io/docs/prometheus/latest/querying/operators/).

Inspect the exact operands independently at a failing evaluation time. Count their series by the proposed key:

```promql
count by (cluster, service) (
  rate(http_requests_total{status=~"5.."}[5m])
) > 1
```

```promql
count by (cluster, service) (
  rate(http_requests_total[5m])
) > 1
```

Returned rows identify keys with multiple candidates. Expand those rows in the query table and inspect labels such as `instance`, `pod`, `method`, and `status`. A graph that already aggregates them can hide the ambiguity.

## Aggregate to the incident boundary

If the alert should represent one service in one cluster, aggregate both operands to that boundary:

```yaml
groups:
  - name: service-errors
    rules:
      - alert: ServiceErrorRatioHigh
        expr: |
          (
            sum by (cluster, service) (
              rate(http_requests_total{status=~"5.."}[5m])
            )
            /
            sum by (cluster, service) (
              rate(http_requests_total[5m])
            )
          ) > 0.05
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: 'High error ratio for {{ $labels.service }}'
```

Each operand now has at most one series per cluster and service, so ordinary matching is sufficient. The numerator and denominator must describe the same request population and units. Avoid counting the same traffic through duplicated scrape targets or mixed instrumentation paths.

Apply `rate` before `sum` so counter resets are handled per input series. Summing raw counters first can hide a reset in one instance behind growth in another. [Counter-rate semantics](https://prometheus.io/docs/prometheus/latest/querying/functions/#rate).

This ratio also needs a deliberate no-data policy. If the application does not create any error series before its first error, the numerator can be absent. That is separate from a matching error; do not casually replace every missing measurement with zero. Instrumentation that initializes expected labeled series can simplify this case. [Instrumentation practices](https://prometheus.io/docs/practices/instrumentation/#avoid-missing-metrics).

## Use a group modifier only for a real many-to-one relationship

Suppose a custom inventory metric exposes exactly one owner per `(cluster, service)`, with value one. An enrichment expression can preserve instance measurements while attaching the owner:

```promql
service_queue_depth
  * on (cluster, service) group_left (owner)
service_owner_info
```

Here `service_queue_depth` and `service_owner_info` are example metrics you would need to export, not built-in Prometheus metrics. Verify the unique-side contract:

```promql
count by (cluster, service) (service_owner_info) != 1
```

This finds duplicate keys among keys that exist. It cannot detect a completely missing inventory entry without an independent list of expected services. If two sources disagree on ownership, resolve that conflict; `max` or `topk(1, ...)` is not a principled way to pick an owner.

Preserve environment and cluster boundaries in the key. Matching only on `service` can join production measurements to staging metadata even when the query returns a plausible number.

## Test the cardinality transition

Check syntax first, then run rule fixtures containing two instances, multiple status codes, and multiple clusters:

```bash
promtool check rules service-errors.yml
promtool test rules service-errors.test.yml
```

Create the test file using Prometheus's [rule-testing format](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/). Assert the complete output labels and expected weighted ratio. Also include duplicate inventory entries if you use enrichment; a one-instance fixture cannot expose the production failure described here.

After deploying the corrected rule, inspect its `health` and `lastError` through the rules API and verify the result population. A syntactically accepted rule is not enough when live cardinality is the source of the problem. [Rules API](https://prometheus.io/docs/prometheus/latest/querying/api/#rules).

## References

- [PromQL vector matching and aggregation](https://prometheus.io/docs/prometheus/latest/querying/operators/)
- [Rate before aggregation](https://prometheus.io/docs/prometheus/latest/querying/functions/#rate)
- [Rule unit tests](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/)
