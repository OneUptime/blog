# Validation Summary: How to Calculate Latency SLO Burn Rates from Prometheus Histogram Buckets

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Prometheus v3.8+ / v3.9+ / v3.16.0 (`promtool`, classic & native histograms, recording/alerting rules, rule unit tests)
- PromQL (`rate()`, `histogram_quantile()`, `histogram_fraction()`, `histogram_count()`, `clamp_min()`, vector matching)
- Go `prometheus/client_golang` (`prometheus.DefBuckets`, `prometheus.NewHistogramVec`, `prometheus.HistogramOpts`)
- OpenTelemetry HTTP Semantic Conventions (`ExplicitBucketBoundaries`)
- Google SRE Workbook Chapter 5 Multi-Window Multi-Burn-Rate Alerting
- Prometheus Alertmanager (`route`, `matchers`, `inhibit_rules`, `webhook_configs`) and OneUptime Alertmanager integration

## Sources Consulted
- https://raw.githubusercontent.com/prometheus/prometheus/main/CHANGELOG.md - Verified Prometheus v3.8.0 (native histograms promoted to stable, `scrape_native_histograms`), v3.9.0 (`native-histograms` feature flag turned into no-op), and v3.16.0 release existence.
- https://raw.githubusercontent.com/prometheus/prometheus/v3.8.0/docs/feature_flags.md & https://raw.githubusercontent.com/prometheus/prometheus/v3.16.0/cmd/prometheus/main.go - Verified `--enable-feature=native-histograms` deprecation in v3.8.0 and no-op behavior in v3.9.0+/v3.16.0.
- https://prometheus.io/docs/prometheus/latest/configuration/configuration/ - Verified `scrape_native_histograms` and `always_scrape_classic_histograms` scrape configuration keys.
- https://prometheus.io/docs/specs/native_histograms/ - Verified standard exponential schemas (`-4` through `+8`), bucket boundary formula `(2^(2^-n))^(i-1)` to `(2^(2^-n))^i`, and automatic schema merging across mixed schemas.
- https://prometheus.io/docs/prometheus/latest/querying/functions/#histogram_fraction & https://raw.githubusercontent.com/prometheus/prometheus/v3.16.0/promql/quantile.go - Verified `histogram_fraction()` anchor, empty-histogram `NaN` behavior, exponential interpolation, and `NaN` observation handling difference between `1 - histogram_fraction(0, 0.3, h)` and `histogram_fraction(0.3, +Inf, h)`.
- https://prometheus.io/docs/concepts/metric_types/#histogram, https://prometheus.io/docs/practices/histograms/, https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/, and https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/ - Verified HTTP 200 status, anchors, histogram practices, recording rule syntax, and unit test format.
- https://raw.githubusercontent.com/prometheus/client_golang/main/prometheus/histogram.go & https://pkg.go.dev/github.com/prometheus/client_golang/prometheus - Verified `DefBuckets` values, `NewHistogramVec` signature, `HistogramOpts` fields (`NativeHistogramBucketFactor`, `NativeHistogramMaxBucketNumber`), and `pickSchema` mapping (`1.1` -> schema 3, `1.05` -> schema 4, `1.025` -> schema 5).
- https://opentelemetry.io/docs/specs/semconv/http/http-metrics/ - Verified HTTP `ExplicitBucketBoundaries` default bucket array (`[0.005, 0.01, 0.025, 0.05, 0.075, 0.1, 0.25, 0.5, 0.75, 1, 2.5, 5, 7.5, 10]`).
- https://sre.google/workbook/alerting-on-slos/ - Verified Google SRE Workbook Chapter 5 multi-window burn-rate framework and `1h/5m (14.4x)`, `6h/30m (6x)`, `24h/2h (3x)`, `3d/6h (1x)` parameters.
- https://prometheus.io/docs/alerting/latest/configuration/ & https://oneuptime.com/docs/en/integrations/prometheus-alertmanager - Verified Alertmanager `matchers`, `inhibit_rules` (`source_matchers`, `target_matchers`, `equal`), and OneUptime `webhook_configs` with `send_resolved: true`.

## Issues Found
No technical issues found.

## Review Notes
- Verified all 15 URLs in `README.md` return HTTP 200, including anchors `#histogram` and `#histogram_fraction`, and confirmed all 3 referenced OneUptime sibling blog post slugs exist with matching titles and absolute `/view` URLs.
- Verified formatting compliance: zero em dashes (`—`), all 14 fenced code blocks have language tags and are properly closed, clean heading hierarchy (`#` -> `##` -> `###`), no `<S>`/`<B>`/`<I>`/`<U>` generics, and valid Mermaid syntax across all 3 diagrams (`flowchart TD` and `sequenceDiagram`).
- Independently reproduced all YAML parsing, Go syntax checks (`gofmt -e`), Python mathematical verification of all three tables and interpolation bounds, `promtool v3.16.0` (`check config`, `check rules`, and `test rules` on verbatim `prometheus.yml`, `classic_latency_slo_rules.yml`, `native_latency_slo_rules.yml`, `classic_latency_slo_test.yml`, and `native_latency_slo_test.yml`), additional `promtool` unit tests confirming Table 1 values, Trap 1 empty vector, Trap 3 `0.50` ratio and `LatencySLOBucketCoverageIncomplete` alert, and sequence diagram recovery/decay timestamps (`t=376m`, `t=388m`, `t=427m`, `t=428m`), plus `amtool v0.35.1` (`check-config` and `config routes test` on `alertmanager.yml` with placeholder URLs substituted).
- Live Prometheus scraping of a compiled Go binary and live Alertmanager webhook delivery to OneUptime were not executed locally.
