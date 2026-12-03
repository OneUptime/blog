# Validation Summary: Parse Custom-Delimited Key-Value Log Fields with OTTL

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (`v0.166.0`)
- OpenTelemetry Transformation Language (OTTL)
- OpenTelemetry Collector Transform Processor (`transform`)
- OpenTelemetry Collector OTLP Receiver (`otlp`) and File Exporter (`file`)
- OTLP/JSON log serialization (`pdata`)
- Python 3 (`urllib.request`, `json`, `pathlib`)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/30998 - Verified the original feature request is closed (completed) and proposed `ParseKeyValuePairs`, whereas the released OTTL function name is `ParseKeyValue`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#parsekeyvalue - Verified the `ParseKeyValue(target, Optional[delimiter], Optional[pair_delimiter])` signature, defaults (`=` and single space), and anchor validity.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#merge_maps - Verified `merge_maps` conflict strategies (`insert`, `update`, `upsert`) and anchor validity.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_parse_key_value.go - Verified empty-delimiter and equal-delimiter config validation errors, empty-target runtime error, and string-only `pcommon.Map` output via `FromRaw`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/internal/coreinternal/parseutils/parser.go - Verified quote handling (`"` and `'`), outer quote stripping, backslash escape retention, unquoted separator splitting after backslashes, `strings.SplitN(..., 2)` on first key/value delimiter, `strings.TrimSpace` on keys and values, duplicate key last-write-wins behavior, and empty-map return on separator-only inputs.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_parse_key_value_test.go - Verified upstream quoting, delimiter, error, and newline-with-space test cases.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md#general-config - Verified `error_mode` (`ignore`, `silent`, `propagate`), `log_statements`, `context: log`, and anchor validity.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/internal/common/logs.go - Verified `context: log` works with explicit `log.` path prefixes via `ParseStatementsWithContext` and that per-record `log.cache` is cleared between log records (`ottllog.TransformContext.Close()`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/boolean_value.go - Verified short-circuiting of `and` in `IsMap(log.cache["fields"]) and Len(log.cache["fields"]) > 0`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/README.md - Verified `path`, `flush_interval`, and default newline-delimited OTLP JSON output format.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/receiver/otlpreceiver/README.md - Verified `protocols.http.endpoint` and default `/v1/logs` HTTP/JSON path.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command.go - Verified `--version`, `--config`, and `validate --config` CLI flags/subcommands.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/config.go - Verified `service.telemetry.metrics.level: none` disables self-telemetry metrics without requiring metrics readers.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/pdata/internal/generated_proto_keyvalue.go - Verified `KeyValue.MarshalJSON` omits the `"key"` JSON field when `orig.Key == ""`, matching the verifier's `attribute.get("key", "")` handling.
- https://github.com/open-telemetry/opentelemetry-collector-releases/releases/tag/v0.166.0 - Verified release `v0.166.0` exists.

## Issues Found
No technical issues found.

## Review Notes
- Exercised the exact `v0.166.0` `SplitString` and `ParseKeyValuePairs` Go implementation against all 10 test cases from `send.py` plus the tab-separated default-delimiter case and backslash-before-unquoted-separator edge case; every claimed outcome in the post matches upstream behavior.
- Verified `collector.yaml` parses as valid YAML and uses valid `v0.166.0` component, OTTL, and `service.telemetry` schemas.
- Verified `send.py` and `verify.py` parse cleanly and pass end-to-end against a local mock matching `v0.166.0` OTTL and `pdata` OTLP/JSON serialization.
- Verified all 7 external URLs and fragment anchors resolve (HTTP 200), heading hierarchy is valid (`H1` -> `H2`), all 7 fenced code blocks have language tags, both Mermaid diagrams use valid syntax, and no em dashes, relative blog links, or problematic generic tags appear.
