# Validation Summary: Inspect and Transform Metric Exemplars with OTTL

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (v0.166.0)
- OpenTelemetry Transformation Language (OTTL) (`ottlexemplar` context, `keep_keys`)
- OpenTelemetry Collector Transform Processor (`processor/transform`)
- OpenTelemetry Collector OTLP Receiver and File Exporter
- OTLP/HTTP JSON Metrics Protocol (`opentelemetry.proto.metrics.v1.Exemplar`)
- Python 3 (`urllib.request`, `json.tool`)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/CHANGELOG.md - Verified `v0.154.0` introduced `pkg/ottl` `ottlexemplar` context (#47490) and `v0.156.0` added `exemplar` context support to `processor/transform` (#49022), and confirmed `v0.166.0` release tag.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/47490 - Verified PR title (`Pkg ottl exemplar context`) and link validity (HTTP 200).
- https://github.com/open-telemetry/opentelemetry-proto/blob/main/opentelemetry/proto/metrics/v1/metrics.proto - Verified `Exemplar` protobuf schema (`filtered_attributes`, `time_unix_nano`, `oneof value { as_double, as_int }`, `span_id`, `trace_id`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/ottlexemplar/README.md - Verified documented `exemplar` context paths and parent context references.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/ottlexemplar/exemplar.go - Verified `scope` (`ctxscope.Name`) and `instrumentation_scope` (`ctxscope.LegacyName`) path prefixes, parent context parsers (`resource`, `scope`, `metric`, `datapoint`, `exemplar`, `otelcol`), and that `parseEnum` rejects enum literals (`"exemplar context does not support enums"`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/internal/ctxexemplar/exemplar.go - Verified all `exemplar.*` getters and writable setters (`time_unix_nano`, `time`, `double_value`, `int_value`, `trace_id`, `trace_id.string`, `span_id`, `span_id.string`, `filtered_attributes`) and confirmed there is no `exemplar.value_type` path in v0.166.0.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_keep_keys.go - Verified `keep_keys(target, keys)` signature and in-place map filtering behavior.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/internal/common/metrics.go - Verified exemplar traversal covers Sum, Gauge, Histogram, and ExponentialHistogram datapoints, skips Summary and Empty metrics, and evaluates statements once per existing exemplar (skipping exemplar-free datapoints).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/config.go - Verified `error_mode: propagate`, `metric_statements` with `context: exemplar`, `conditions`, and `statements`, and confirmed `exemplar` is only registered on `metric_statements` (not `log_statements`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md - Verified `transform` processor advanced configuration syntax and signal-to-context path prefix mapping.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/README.md - Verified `file` exporter `path`, `flush_interval`, default OTLP JSON newline-delimited output, and shutdown flush/close behavior.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/config.go - Verified `service.telemetry.metrics.level: none` validation behavior.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command.go - Verified `--version`, `--config`, and `validate` subcommand (`command_validate.go`).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/pdata/internal/generated_proto_exemplar.go - Verified `pmetric.JSONMarshaler` serialization rules for `Exemplar`, `Histogram`, `ExponentialHistogramDataPoint`, `NumberDataPoint`, and `SummaryDataPoint`.
- https://oneuptime.com/blog/post/2026-11-15-how-to-find-where-prometheus-exemplars-disappear-after-a-collector/view - Verified link returns HTTP 200 and points to the published Prometheus exemplar delivery troubleshooting guide.

## Issues Found
No technical issues found.

## Review Notes
- All pinned Collector Contrib `v0.166.0` source references, changelog version milestones (`0.154.0` vs `0.156.0`), OTTL exemplar paths, writable setters, enum limitations, and per-exemplar traversal semantics were verified directly against upstream source files.
- Verified `collector.yaml` parses cleanly as valid YAML and conforms to the `otlp` receiver, `transform` processor, `file` exporter, and `service.telemetry.metrics` schemas in v0.166.0.
- Executed the `send.py`, `python3 -m json.tool out.jsonl`, and `verify.py` snippets locally against a loopback mock OTLP/HTTP endpoint in a temporary scratch directory; both the positive verification and all four documented negative controls behaved as described.
- Verified all 8 URLs return HTTP 200, both Mermaid flowcharts use valid syntax, all fenced code blocks have language tags, heading hierarchy is valid, and no em dashes, unclosed fences, or relative internal blog links are present.
