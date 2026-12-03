# Validation Summary: Preserve Large Identifiers When Using OTTL ParseJSON

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (`otelcol-contrib` v0.166.0)
- OpenTelemetry Transformation Language (OTTL) and `transform` processor
- OTLP/HTTP JSON Protobuf encoding and `file` exporter
- IEEE 754 binary64 / RFC 8259 JSON number interoperability
- Python 3 (`urllib.request`, `json`, `decimal`)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#parsejson - Verified `ParseJSON(target)` single-argument signature, `JSON number -> float64` mapping, and `#parsejson` anchor.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_parse_json.go - Verified `goccy/go-json` unmarshaling into `any` (recursive `float64` decoding), absence of numeric-mode options, and rejection of top-level JSON scalars with an error.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_int.go and https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_string.go and https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/expression.go - Verified `Int()` (`int64(float64)` conversion via `StandardIntLikeGetter`) and `String()` (`StandardStringLikeGetter`), as well as `delete_key`, `set`, `IsString`, `IsMap`, and `IsDouble`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md and https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/ottllog/README.md - Verified `error_mode: propagate`, `log_statements` advanced configuration (`context: log`, `statements`), and `log.cache` temporary map support.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/config.go - Verified `file` exporter `path` and `flush_interval` options and default OTLP JSON output format.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/config.go and https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command_validate.go - Verified `service.telemetry.metrics.level: none` and `otelcol-contrib validate --config=...` CLI behavior.
- https://www.rfc-editor.org/rfc/rfc8259#section-6 - Verified RFC 8259 Section 6 IEEE 754 binary64 interoperable exact-integer range `[-(2^53-1), 2^53-1]` and destination `#section-6` anchor.
- https://opentelemetry.io/docs/specs/otlp/#json-protobuf-encoding and https://github.com/open-telemetry/opentelemetry-proto/blob/v1.11.1/opentelemetry/proto/common/v1/common.proto - Verified OTLP JSON Protobuf encoding of `AnyValue.int_value` (`int64`) and `timeUnixNano` (`fixed64`) as decimal strings, `traceId`/`spanId` as hex strings, and `#json-protobuf-encoding` anchor.
- Live test execution against `otelcol-contrib` v0.166.0 release binary in a temporary scratch directory.

## Issues Found
No technical issues found.

## Review Notes
- Extracted and executed the exact `collector.yaml`, `send.py`, and `verify.py` blocks from `README.md` against `otelcol-contrib` v0.166.0; `otelcol-contrib validate --config=collector.yaml` succeeded and `verify.py` passed with `PASS: raw bodies and string IDs exact; numeric IDs rounded recursively; conversions did not restore digits`.
- Independently tested the precision boundary table (`9007199254740991`, `9007199254740992`, `9007199254740993`, `9007199254740994`, `-9007199254740993`), empty-string type check behavior, error propagation on malformed and top-level scalar JSON under `error_mode: propagate`, and preservation of native OTLP `intValue` `9223372036854775807` when bypassing `ParseJSON`; all matched the post's claims.
- Verified all external links, anchor targets, heading hierarchy, fenced code block language tags, Mermaid flowchart syntax, and absence of em dashes or relative blog links.
