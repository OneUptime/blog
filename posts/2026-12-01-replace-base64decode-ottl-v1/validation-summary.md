# Validation Summary: Replace Base64Decode When Upgrading OTTL to v1

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Transformation Language (OTTL) v1
- OpenTelemetry Collector Contrib (v0.161.0, v0.164.0, v0.166.0)
- OpenTelemetry Collector Transform Processor (`transformprocessor`)
- OpenTelemetry Collector OTLP Receiver (`otlpreceiver`) and File Exporter (`fileexporter`)
- OTLP/JSON (`pdata`) and ProtoJSON encoding
- Go `encoding/base64`
- Python 3 (`urllib.request`, `base64`, `json`)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/CHANGELOG.md#v01610 - Verified that `Base64Decode` was removed in Contrib v0.161.0 with replacement `Decode(..., "base64")` via PR #50875.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/50875 - Verified PR title (`[pkg/ottl]: remove deprecated Base64Decode converter`) and live URL.
- https://opentelemetry.io/blog/2026/ottl-v1/ - Verified the OTTL v1 stability announcement placing stable OTTL for traces, metrics, and logs at `opentelemetry-collector-contrib` v0.164.0 and referencing removal of `Base64Decode`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#decode - Verified `Decode(target, encoding)` documentation, supported inputs (string or byte array), string return type, and the four Base64 encoding names (`base64`, `base64-raw`, `base64-url`, `base64-raw-url`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_decode.go - Verified `asDecoder` mapping to `base64.StdEncoding`, `RawStdEncoding`, `URLEncoding`, `RawURLEncoding`, support for string/`[]byte`/`pcommon.ByteSlice`/`pcommon.Value`, string return type, and error handling discarding partial decodes.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_decode_test.go - Verified unit tests matching the four `Go?/Z~x` test vectors and error cases.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.160.0/pkg/ottl/ottlfuncs/func_base64decode.go - Verified that the removed `Base64Decode` converter also returned a Go `string`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/functions.go - Verified the parse-time error format `undefined function %q` (`undefined function "Base64Decode"`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_is_string.go - Verified `IsString` returns `false` without error on `ottl.TypeError` (non-strings and unset cache values) and `true` on strings including empty string.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_set.go - Verified `set` aborts before writing target if the value getter (`Decode`) returns an error.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md#general-config - Verified `error_mode` policies (`ignore`, `silent`, `propagate`), `log_statements` advanced config with `context: log`, and `shared_cache` behavior.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/internal/common/logs.go - Verified per-record `TransformContext` creation and `ParseStatementsWithContext` handling of `log.` path prefixes.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/ottllog/log.go - Verified ordinary `log.cache` is cleared on `TransformContext.Close()` after each log record.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/README.md - Verified `file` exporter `path` and `flush_interval` options and default newline-delimited OTLP JSON output.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/receiver/otlpreceiver/README.md - Verified `otlp` HTTP receiver `endpoint` setting and `/v1/logs` HTTP/JSON ingestion path.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/config.go - Verified `service.telemetry.metrics.level: none` config schema and validation.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command_validate.go - Verified `validate --config=...` CLI subcommand syntax.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/pdata/internal/generated_proto_logrecord.go - Verified `LogRecord.MarshalJSON` and `AnyValue.MarshalJSON` field emission matching `send.py` and `verify.py`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/pdata/internal/json/stream.go - Verified `jsoniter.Stream.WriteString` usage for `stringValue` serialization.
- https://pkg.go.dev/encoding/base64#Encoding.DecodeString - Verified Go `DecodeString` ignores `\r` and `\n`, rejects trailing spaces and malformed padding/alphabet, and anchor `#Encoding.DecodeString` exists.
- https://protobuf.dev/programming-guides/json/ - Verified ProtoJSON encodes `bytes` fields as Base64 strings.

## Issues Found
No technical issues found.

## Review Notes
- Verified all 9 external links return HTTP 200 and all fragment anchors (`#v01610`, `#decode`, `#Encoding.DecodeString`, `#general-config`) match headings/IDs on their target pages.
- Verified all four Base64 variant test vectors (`R28/L1p+eA==`, `R28/L1p+eA`, `R28_L1p-eA==`, `R28_L1p-eA`), the invalid UTF-8 vector (`//4=` -> `FF FE`), and all `send.py` cases locally with Go `encoding/base64` and Python 3.
- Verified YAML syntax for `collector.yaml`, Python AST syntax and end-to-end fixture simulation for `send.py` and `verify.py`, and Mermaid syntax for both `flowchart` diagrams.
- Checked formatting compliance: zero em dashes, zero relative links, all 11 fenced code blocks carry language tags and are properly closed, clean heading hierarchy (`#` to `##`), and no problematic generic tags.
