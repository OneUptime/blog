# How to Write Prometheus Ratio Alerts When Numerator and Denominator Labels Differ

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, PromQL, Alerting

Description: Align ratio populations and label sets with aggregation or explicit many-to-one matching, while preserving meaningful traffic and missing-data policies.

Two PromQL operands can each return sensible numbers while their division returns nothing. A common cause is a numerator with an extra label, such as an error code, and a denominator containing only a service identity. Arithmetic matches series by labels before dividing values.

The repair depends on the question. Do you want one failure ratio per service, or the contribution of each error code to that service's traffic? Those are different calculations and produce different alert populations.

## Inspect the input contract

Assume your application exports these custom counters:

```text
api_request_errors_total{cluster="prod",service="checkout",code="500",instance="a"} 120
api_request_errors_total{cluster="prod",service="checkout",code="503",instance="a"} 60
api_requests_total{cluster="prod",service="checkout",instance="a"} 6000
```

The errors counter counts failed requests once, while the requests counter counts all completed requests, including failures. Both must describe the same traffic boundary. An ingress request count divided by downstream retry attempts is not automatically a valid failure proportion, even if labels can be made to match.

Evaluate each operand separately in table view, including its `rate` and aggregation. Write down the remaining labels. The [PromQL operator documentation](https://prometheus.io/docs/prometheus/latest/querying/operators/) explains that default arithmetic requires matching label sets; metric names are not the identity you are trying to align here.

## Aggregate away a dimension you do not need

For one service-level error ratio, remove `code` and `instance` from the numerator and remove `instance` from the denominator:

```promql
sum by (cluster, service) (rate(api_request_errors_total[5m]))
/
sum by (cluster, service) (rate(api_requests_total[5m]))
```

Each side now has the same output labels and at most one series for each cluster and service. No group modifier is necessary. Include namespace or tenant in both lists if service names can collide within a cluster.

Apply `rate` to each counter before aggregating so independent counter resets remain detectable. The [rate reference](https://prometheus.io/docs/prometheus/latest/querying/functions/#rate) documents this ordering. Aggregate numerator and denominator separately, then divide; an average of per-instance ratios gives a low-traffic instance the same weight as a busy one. This follows the [recording-rule aggregation guidance](https://prometheus.io/docs/practices/rules/#aggregation).

## Retain the extra label when it answers the question

If the on-call team wants each code's share of total traffic, preserve `code` on the numerator and explicitly request many-to-one matching:

```promql
sum by (cluster, service, code) (rate(api_request_errors_total[5m]))
  / on (cluster, service) group_left
sum by (cluster, service) (rate(api_requests_total[5m]))
```

The denominator is unique per matching key. Every left-side code for that key can therefore divide by the same request rate. `group_left` preserves the numerator's extra dimension. It does not create a denominator for a missing service or permit duplicate denominators.

For example, 4 failures per second with code 500 and 2 with code 503, divided by 100 total requests per second, produce `0.04` and `0.02`. The combined failure ratio is `0.06`. A per-code threshold of five percent would not fire for either code in that example, although a service-level threshold of five percent would. Choose the rule that matches the incident you want to detect.

## Add a traffic policy to the alert

Here is a complete rule for a code responsible for more than five percent of requests, with a minimum of ten requests per second:

```yaml
groups:
  - name: request-error-shares
    interval: 30s
    rules:
      - alert: ErrorCodeShareHigh
        expr: |
          (
            sum by (cluster, service, code) (
              rate(api_request_errors_total[5m])
            )
            / on (cluster, service) group_left
            sum by (cluster, service) (
              rate(api_requests_total[5m])
            )
            > 0.05
          )
          and on (cluster, service)
          (
            sum by (cluster, service) (
              rate(api_requests_total[5m])
            ) > 10
          )
        for: 5m
        labels:
          severity: warning
```

`and` retains the ratio result only for services passing the traffic condition. Its value remains a fraction, not a percentage. The traffic floor is an example policy: calibrate it to your service, and cover low-volume critical operations with a separate signal.

Do not replace the denominator with `clamp_min(..., 1)` merely to avoid zero division. That changes every denominator below one request per second and can hide large failure proportions. A missing denominator also removes the ratio result entirely. Treat telemetry absence separately from the traffic gate.

An errors series might not exist until the first error. Initialize expected counter label combinations where practical; the [instrumentation guidance](https://prometheus.io/docs/practices/instrumentation/#avoid-missing-metrics) discusses this problem. Only introduce a zero fallback when your instrumentation contract proves that missing error series mean zero errors. A fallback cannot repair an unavailable exporter.

## Verify labels as well as numbers

Save the rule as `error-shares.yml` and run:

```bash
promtool check rules error-shares.yml
promtool test rules error-shares-test.yml
```

Use [unit-test fixtures](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/) containing multiple codes, two instances, and a second cluster with the same service name. Assert each output label set and numeric ratio. Include zero traffic and a missing denominator, then check the pending-to-firing transition separately. A test that checks only one unlabeled value cannot detect cross-service matches or an accidentally dropped code label.

## References

- [Vector matching and group modifiers](https://prometheus.io/docs/prometheus/latest/querying/operators/)
- [Aggregation of recording rules](https://prometheus.io/docs/practices/rules/)
- [Rule unit testing](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/)
