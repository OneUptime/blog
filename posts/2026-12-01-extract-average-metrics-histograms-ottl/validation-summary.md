# Validation Summary: Extract Histogram Averages with OTTL and Keep the Distribution

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (v0.162.0 introduction, v0.166.0 tested)
- OpenTelemetry Transformation Language (OTTL) and Transform Processor (`extract_avg_metric`)
- OpenTelemetry Metrics Data Model and OTLP/HTTP JSON (ProtoJSON)
- OpenTelemetry Collector OTLP Receiver and File Exporter
- Python 3 (`urllib.request`, `json`, `pathlib`)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/CHANGELOG.md - Verified `extract_avg_metric` was added in Collector Contrib `v0.162.0` (`#49238`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49238 - Verified the closed feature issue `[processor/transform] Add extract_avg_metric OTTL function`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md#extract_avg_metric - Verified the `#extract_avg_metric` anchor, function signature `extract_avg_metric(Optional[suffix])`, default `_avg` suffix, supported metric types, copied fields, and Transform Processor configuration schema.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/internal/metrics/func_extract_avg_metric.go - Verified implementation details: Gauge output with double values, `HasSum() && Count() > 0` check for Histograms and ExponentialHistograms, `Count() > 0` check for Summary, skipping empty output metrics, copying attributes/timestamps/description/unit without flags or exemplars, error on Gauge/Sum, and pass-through of NaN/Inf/NoRecordedValue inputs.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/internal/metrics/func_extract_avg_metric_test.go - Verified unit test expectations including errors for Gauge and Sum inputs and handling of zero-count and missing-sum points.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/internal/common/metrics.go - Verified `metricStatements.ConsumeMetrics` loops with `for k := 0; k < metrics.Len(); k++`, visiting appended metrics within the same statement group.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/ottlmetric/metrics.go - Verified `metric`, `scope`, `instrumentation_scope`, and `resource` path context prefixes and `METRIC_DATA_TYPE_*` enum support in `ottlmetric`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/config.go - Verified `path` and `flush_interval` configuration keys and default JSON output behavior.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/config.go - Verified `service.telemetry.metrics.level: none` is valid in Collector v0.166.0.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command_validate.go - Verified `otelcol-contrib validate --config=...` CLI subcommand and flags.
- https://opentelemetry.io/docs/specs/otel/metrics/data-model/#histogram - Verified `#histogram` anchor and delta vs. cumulative histogram semantics.
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-proto/main/opentelemetry/proto/metrics/v1/metrics.proto - Verified OTLP metrics schema (`optional double sum` on histograms, required `double sum` on Summary, no `aggregation_temporality` on Gauge, `AggregationTemporality` enum numbers 1 and 2, `DATA_POINT_FLAGS_NO_RECORDED_VALUE_MASK = 1`).
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-proto/main/docs/specification.md - Verified OTLP/HTTP JSON encoding rules (`/v1/metrics`, integer enums, hex-encoded traceId/spanId, string-encoded 64-bit integers).

## Issues Found
No technical issues found.

## Review Notes
- Executed the post's `collector.yaml`, `send.py`, and `verify.py` verbatim against the official `otelcol-contrib` `v0.166.0` macOS arm64 release binary in an isolated `/tmp` scratch directory. `otelcol-contrib --version`, `otelcol-contrib validate --config=collector.yaml`, `python3 send.py`, and `python3 verify.py` all succeeded (`PASS: original distributions unchanged; three exact Gauge points added; invalid averages omitted`).
- Independently reproduced and verified the edge-case controls on `v0.166.0`: an appended Gauge was visited by a statement placed before `extract_avg_metric` in the same statement group, NaN and Infinity sums passed through to derived Gauge values, and a point carrying `flags: 1` (`NoRecordedValue`) with a valid sum and count still emitted a Gauge point without that flag.
- Verified all 7 URLs return HTTP 200 and match their referenced anchors and content.
- Verified formatting requirements: no em dashes, all fenced code blocks have language tags, valid heading hierarchy, valid Mermaid diagram syntax, no relative internal blog links, and no disallowed generic tags.
