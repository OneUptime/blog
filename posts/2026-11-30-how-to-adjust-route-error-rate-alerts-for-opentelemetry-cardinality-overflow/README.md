# How to Adjust Route Error-Rate Alerts for OpenTelemetry Cardinality Overflow

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Prometheus, Metrics Cardinality, Monitoring

Description: Make route error-rate alerts explicitly detect incomplete dimensions caused by OpenTelemetry cardinality overflow, and test the behavior before restoring normal paging.

A route error-rate alert can turn green while requests are still failing if OpenTelemetry merges measurements into its overflow point. Adjusting the denominator does not repair the alert: overflow removes the route and error classification together. Treat the breakdown as incomplete, raise a telemetry alert, and restore bounded instrumentation before trusting the route ratio again.

This walkthrough uses a custom synchronous counter, `checkout.requests`, with `http.route`, `outcome`, and an accidentally added `request.id`. The example rules assume the Prometheus names `checkout_requests_total`, `http_route`, and `otel_metric_overflow`.

## Reproduce the information loss

The OpenTelemetry SDK specification defines an overflow point whose measurement attributes contain only `otel.metric.overflow=true`. Synchronous measurements must contribute exactly once, either to their original aggregation or overflow. That preserves an additive counter total; it does not preserve its route breakdown. [OpenTelemetry cardinality specification](https://opentelemetry.io/docs/specs/otel/metrics/sdk/#cardinality-limits).

I tested Go SDK 1.47.0 with Prometheus exporter 0.69.0, a fresh registry, and a provider limit of three. In this version, one slot is reserved for overflow. These four additions used distinct request IDs in the listed order:

| Route | Outcome | Requests added | Exported destination |
| --- | --- | ---: | --- |
| `/checkout` | `ok` | 90 | Original attributes |
| `/checkout` | `error` | 2 | Original attributes |
| `/checkout` | `error` | 8 | Overflow |
| `/other` | `ok` | 100 | Overflow |

The collected counter contained 90 successes, two errors, and 108 overflow requests. Its total was 200. Checkout actually had ten errors among 100 requests, but its visible breakdown was `2 / 92`, approximately 2.17%.

Adding the 108 overflow requests to the denominator would mix unknown routes into checkout traffic while still omitting eight errors. Neither a global denominator nor assigning all overflow to an arbitrary route can reconstruct the missing dimensions. This follows the failure mode described in the [OpenTelemetry practical guide](https://opentelemetry.io/blog/2026/cardinality-limits-in-opentelemetry/).

## Confirm the exporter label names

Do not deploy rules based solely on the OTLP attribute spelling. The test explicitly selected underscore translation:

```go
exporter, err := prometheus.New(
    prometheus.WithRegisterer(registry),
    prometheus.WithTranslationStrategy(
        otlptranslator.UnderscoreEscapingWithSuffixes,
    ),
)
```

Here `prometheus` is `go.opentelemetry.io/otel/exporters/prometheus`, and `otlptranslator` is `github.com/prometheus/otlptranslator`. Check `err` before using the exporter. With that setting, the gathered metric family was `checkout_requests_total`, and the overflow label was `otel_metric_overflow="true"`. Exporter defaults and translation settings can differ. [Pinned exporter configuration](https://pkg.go.dev/go.opentelemetry.io/otel/exporters/prometheus@v0.69.0#WithTranslationStrategy).

Inspect your actual endpoint or backend series, including the labels identifying a service. This example groups by `job`. In a shared backend, add labels such as `cluster` and `namespace` consistently to every aggregation and matching clause so unrelated deployments do not affect each other's alerts.

## Separate errors from incomplete telemetry

Save the following as `route-rules.yml`:

```yaml
groups:
- name: route-errors
  rules:
  - record: route:error_ratio:rate5m
    expr: |
      sum by (job, http_route) (
        rate(checkout_requests_total{outcome="error",otel_metric_overflow!="true"}[5m])
      )
      /
      sum by (job, http_route) (
        rate(checkout_requests_total{otel_metric_overflow!="true"}[5m])
      )
  - alert: RouteErrorRateHigh
    expr: |
      (route:error_ratio:rate5m > 0.05)
      unless on (job)
      count by (job) (
        last_over_time(checkout_requests_total{otel_metric_overflow="true"}[5m])
      )
    for: 5m
    labels:
      severity: critical
  - alert: RouteErrorTelemetryIncomplete
    expr: |
      count by (job) (
        last_over_time(checkout_requests_total{otel_metric_overflow="true"}[5m])
      ) > 0
    labels:
      severity: critical
```

Include `route-rules.yml` in Prometheus's `rule_files` configuration, then reload or redeploy through your normal release process.

The recording rule calculates the visible route ratio. `rate()` is applied before aggregation so counter resets are handled separately for each input series. The `unless on (job)` clause removes route alerts for jobs with overflow evidence in the same window. [Prometheus rate semantics](https://prometheus.io/docs/prometheus/latest/querying/functions/#rate), [set matching](https://prometheus.io/docs/prometheus/latest/querying/operators/).

Deploy the suppression only together with the critical `RouteErrorTelemetryIncomplete` alert and its notification routing. Otherwise it can silence a service without explaining why. Keep independent availability checks active. If the service already has an independent bounded error counter, use it for fallback paging; the overflowing stream cannot supply the missing error classifications.

This example deliberately invalidates the entire job's route breakdown because overflow has no route label. A cumulative overflow series may remain exported even after new overflow stops, so its presence is conservative evidence of compromised dimensions, not proof of ongoing overflow traffic. A restart can remove that series, but restart alone does not fix an unbounded attribute.

## Repair and test before re-enabling trust

Remove `request.id` from the metric stream with an SDK View, and record route templates rather than raw URL paths. Keep the dimensions required by the alert, then size the cap for their legitimate combinations. Filtering downstream in the Collector cannot recover attributes already discarded by the SDK.

Exercise enough unique request IDs to trigger the old failure, plus successes and errors on multiple routes. After the fix, assert both the absence of overflow and the correct per-route counts. Do not use a no-traffic interval as the success criterion.

Validate the rules using:

```bash
promtool check rules route-rules.yml
```

The local Prometheus 3.16.0 rule test supplied two jobs with a visible 10% error rate, one also emitting overflow. It verified that the ordinary error alert fired only for the unaffected job and the telemetry alert fired for the overflowed job. The Go test independently verified the total, lost dimensions, and exporter naming. Alertmanager delivery and a live Collector pipeline were not exercised; test those integrations in your staging environment. The [official rule-test format](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/) provides fixtures for checking alert labels and evaluation times.
