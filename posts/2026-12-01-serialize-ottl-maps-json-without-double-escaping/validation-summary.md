# Validation Summary: Serialize OTTL Maps as JSON Without Double-Escaping Nested Values

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (v0.166.0)
- OpenTelemetry Transformation Language (OTTL) (`String`, `ParseJSON`, `IsMap`, `IsString`, `ToKeyValueString`)
- OpenTelemetry Collector Transform Processor (`transform`)
- OpenTelemetry Collector File Exporter (`file`) and OTLP HTTP Receiver (`otlp`)
- OTLP JSON Protobuf Encoding & OpenTelemetry Logs Data Model
- Python 3 (`urllib.request`, `json`)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md - Verified `String`, `ParseJSON`, `IsMap`, `IsString`, and `ToKeyValueString` converter documentation and heading anchors (`#string`, `#tokeyvaluestring`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/expression.go - Verified `StandardStringLikeGetter.Get` marshals `pcommon.Map` and `pcommon.Slice` via `json.Marshal(v.AsRaw())`, leaves existing strings unchanged, and returns `( "", false, nil )` for `nil` values.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_string.go - Verified `String()` returns `nil` when `StandardStringLikeGetter` reports `!ok` (missing/`nil` value).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_parse_json.go - Verified `ParseJSON` unmarshals with `github.com/goccy/go-json`, converts JSON numbers to `float64`, and accepts only top-level JSON objects (`map[string]any`) or arrays (`[]any`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/functions.go - Verified `ToJSON` is not present in standard OTTL converters in v0.166.0.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/ottllog/README.md - Verified `log.body`, `log.body[""]`, and `log.cache[""]` paths in the Log Context.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md - Verified `error_mode: propagate` and `log_statements` advanced configuration schema (`context: log`, `statements`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/README.md - Verified `path`, `flush_interval`, and default newline-delimited OTLP JSON output format.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/config.go - Verified `service.telemetry.metrics.level: none` is valid in v0.166.0.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49715 - Verified issue #49715 ("Add ToJSON converter to pkg/ottl") remains open as an enhancement request.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/49724 - Verified PR #49724 ("[pkg/ottl] Add ToJSON converter function") was closed without merging.
- https://opentelemetry.io/docs/specs/otel/logs/data-model/#field-body - Verified `#field-body` anchor and `AnyValue` specification for structured and string log bodies.
- https://opentelemetry.io/docs/specs/otlp/#json-protobuf-encoding - Verified `#json-protobuf-encoding` anchor and OTLP JSON Protobuf transport representation.
- https://github.com/open-telemetry/opentelemetry-collector-releases/releases/tag/v0.166.0 - Downloaded and executed `otelcol-contrib` v0.166.0 locally in an isolated temporary directory to empirically validate all configurations and Python scripts.

## Issues Found
No technical issues found.

## Review Notes
- Executed both the base `collector.yaml` pipeline and the repaired `ParseJSON` + `log.cache` pipeline end-to-end against the official `otelcol-contrib` v0.166.0 binary with the exact `send.py` and `verify.py` scripts from the post; `otelcol-contrib validate` and both verification runs (`verify.py` and `verify.py --repaired`) passed cleanly with zero warnings or errors.
- Confirmed `otelcol-contrib validate` rejects `ToJSON(log.body)` with `undefined function "ToJSON"`.
- Verified edge cases of the repaired pipeline against `otelcol-contrib` v0.166.0: a JSON array string (`"[1,2,3]"`) in `payload` is not promoted because of `IsMap(log.cache["payload"])`, and malformed JSON (`"{not-json"`) propagates an error under `error_mode: propagate`.
- Verified all 9 external URLs return HTTP 200 and all fragment anchors resolve on their target pages; no relative internal blog links, em dashes, unclosed code fences, missing fence language tags, or invalid Mermaid diagrams were found.
