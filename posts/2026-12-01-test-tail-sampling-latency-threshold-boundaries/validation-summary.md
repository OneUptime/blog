# Validation Summary: Test Tail-Sampling Latency Boundaries and Span Order

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (`0.166.0`)
- Tail Sampling Processor (`tailsamplingprocessor`) latency policy (`threshold_ms`, `upper_threshold_ms`)
- OTLP/HTTP JSON trace ingestion (`otlpreceiver`)
- File Exporter (`fileexporter`) JSONL output
- Python 3 (`urllib.request`, `itertools`, `json`)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/latency.go - Verified integer-millisecond truncation (`int64(maxTime-minTime) / int64(time.Millisecond)`), exclusive lower bound (`thresholdMs < ms`), inclusive upper bound (`ms <= upperThresholdMs`), `upperThresholdMs == 0` unbounded branch, and early-returning callback passed to `hasSpanWithCondition`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/util.go - Verified `hasSpanWithCondition` and `hasInstrumentationLibrarySpanWithCondition` return `samplingpolicy.Sampled` immediately upon the first span callback returning `true`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/config.go - Verified `LatencyCfg` (`threshold_ms`, `upper_threshold_ms` as `int64`) and `Config` fields (`sampling_strategy`, `decision_wait`, `decision_wait_after_root_received`, `num_traces`, `policies`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/README.md#sampling-strategies - Verified `trace-complete` vs `span-ingest` sampling strategy documentation and anchor link validity.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/43948 - Verified issue was reported against `0.137.0` and closed as `NOT_PLANNED` with label `closed as inactive` on `2026-03-06` (`2026-03-06T05:33:21Z`) with no linked closing pull request.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/config.go - Verified `file` exporter `path` and `flush_interval` options and default JSON format.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command.go and https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command_validate.go - Verified `otelcol-contrib --version`, `otelcol-contrib validate --config=...`, and `otelcol-contrib --config=...` CLI invocations.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/config.go - Verified `service.telemetry.metrics.level: none` is valid and disables internal metrics telemetry without requiring readers.
- https://github.com/open-telemetry/opentelemetry-collector-releases/releases/download/v0.166.0/otelcol-contrib_0.166.0_darwin_arm64.tar.gz - Executed live validation runs using the exact pinned `otelcol-contrib` `0.166.0` binary in an isolated scratch directory.

## Issues Found
No technical issues found.

## Review Notes
- Executed the exact `collector.yaml`, `send.py`, and `verify.py` blocks from `README.md` against `otelcol-contrib` `0.166.0`: `otelcol-contrib validate --config=collector.yaml` exited `0`, `send.py` sent 22 traces / 36 spans with HTTP 200, and `verify.py` passed (`PASS: 10 traces / 19 unchanged spans match the pinned behavior`).
- Executed all four variants in the "Verify Defaults Separately" table against `otelcol-contrib` `0.166.0`:
  - `threshold_ms: 100` (upper omitted): 14 traces / 28 spans (IDs `9..22`).
  - `threshold_ms: 100`, `upper_threshold_ms: 0`: identical 14 traces / 28 spans (IDs `9..22`).
  - Lower omitted, `upper_threshold_ms: 200`: 17 traces / 30 spans (IDs `4..13, 15, 17..22`), confirming lower defaults to `0` and the upper-bound traversal defect still applies.
  - `latency: {}`: 19 traces / 33 spans (IDs `4..22`), confirming `0ns`, `1ns`, and `999,999ns` (IDs `1..3`) are excluded.
- Verified all 6 external URLs return HTTP 200, with no relative internal blog links.
- Verified formatting compliance: no em dashes (`—`), all 8 fenced code blocks have language tags and are properly closed, heading hierarchy (`#` -> `##`) is valid, no `<S>`/`<B>`/`<I>`/`<U>` generics in code, and both Mermaid diagrams (`flowchart LR` and `flowchart TD`) use valid syntax.
