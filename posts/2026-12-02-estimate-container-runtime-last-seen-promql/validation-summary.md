# Validation Summary: Estimate Container Runtime from Last-Seen Observations

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Prometheus (v3.16.0 / `promtool`)
- PromQL (`max_over_time`, `min_over_time`, `count_over_time`, `changes`, `time`, range selectors, lookback/staleness)
- cAdvisor (v0.61.1 Prometheus exporter metrics)
- Docker (`docker container start` lifecycle behavior)

## Sources Consulted
- https://github.com/google/cadvisor/blob/v0.61.1/docs/storage/prometheus.md - Verified `container_last_seen` is documented as a Gauge (`Last time a container was seen by the exporter`) with unit `timestamp`.
- https://github.com/google/cadvisor/blob/v0.61.1/lib/metrics/prometheus.go - Verified `container_last_seen` sets `value: float64(now.Now().Unix())` (whole Unix seconds) and `timestamp: now.Now()` from the exporter clock, while CPU metrics (`container_cpu_user_seconds_total`, `container_cpu_system_seconds_total`, `container_cpu_usage_seconds_total`, `container_cpu_cfs_*`) use `timestamp: s.Timestamp` from collected container stats, emitted via `prometheus.NewMetricWithTimestamp`.
- https://prometheus.io/docs/prometheus/latest/querying/functions/ - Verified behavior and signatures of `max_over_time()`, `min_over_time()`, `count_over_time()`, `changes()`, and `time()`.
- https://prometheus.io/docs/prometheus/latest/querying/basics/#range-vector-selectors - Verified `#range-vector-selectors` anchor and that range selectors use a left-open, right-closed interval `(t - d, t]` (left boundary excluded, right boundary included).
- https://prometheus.io/docs/prometheus/latest/querying/basics/#staleness - Verified `#staleness` anchor, 5-minute default lookback period reuse for instant selectors, and staleness handling.
- https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/ - Verified `rule_files`, `start_timestamp` (RFC3339 support and interaction with `eval_time` and `time()`), `input_series` expanding notation (`a+bxn`, `axn`, `_`, `_xn`), `promql_expr_test`, and `exp_samples`.
- https://github.com/prometheus/prometheus/releases/tag/v3.16.0 - Verified Prometheus v3.16.0 release exists and executed `promtool` v3.16.0 (`promtool test rules`) directly against the exact YAML fixture in the post (`SUCCESS`).
- https://docs.docker.com/reference/cli/docker/container/start/ - Verified `docker container start` restarts one or more stopped containers (preserving the existing container ID).
- https://oneuptime.com/blog/post/2026-11-20-tune-cadvisor-housekeeping-prometheus-scrape-intervals/view - Verified internal cross-reference uses the absolute URL format, returns HTTP 200, and corresponds to an existing post on cAdvisor housekeeping and Prometheus scrape intervals.

## Issues Found
No technical issues found.

## Review Notes
- Extracted the `container-seen.test.yml` fixture verbatim from `README.md` and ran Prometheus v3.16.0 `promtool test rules` in an isolated scratch directory; all four `promql_expr_test` assertions passed (`SUCCESS`), confirming timestamps (`2026-12-02T12:00:00Z` = `1796212800`), left-open range selection (`(12:00, 12:02]`), sample counts, value changes, timestamp spans, lookback age (`time() - container_last_seen`), and absence of `/docker/absent`.
- Verified all 10 Markdown links return HTTP 200 and that fragment anchors exist on the target pages.
- Verified formatting requirements: no em dashes, all 8 fenced code blocks have language tags and are properly closed, valid heading hierarchy (single H1, five H2s), valid Mermaid `flowchart LR` syntax, and no HTML-conflicting generic parameters (`<S>`, `<B>`, `<I>`, `<U>`).
