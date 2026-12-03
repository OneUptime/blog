# Validation Summary: Preserve Correlation Fields When OTTL Limits Attribute Counts

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Logs Data Model & OTLP/JSON
- OpenTelemetry Collector Contrib (`otelcol-contrib` v0.166.0)
- OpenTelemetry Transformation Language (OTTL) `limit` function
- OpenTelemetry Collector Transform Processor (`transform`)
- OpenTelemetry Collector OTLP Receiver (`otlp`) and File Exporter (`file`)
- Python (`urllib.request`, `json`)

## Sources Consulted
- https://opentelemetry.io/docs/specs/otel/logs/data-model/ - Verified dedicated `TraceId`, `SpanId`, `Resource`, `InstrumentationScope`, `Body`, and `Attributes` (`AnyValue`) fields in the OpenTelemetry Logs Data Model.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_limit.go - Verified `limit` implementation in v0.166.0: rejects `limit < 0` and `limit < len(priorityKeys)` (allowing equality), checks `len(priorityKeys)` before deduplication, counts present keys by iterating `priorityKeys` (causing duplicate keys to consume extra capacity), preserves present empty `AnyValue` keys, never creates missing keys, and counts only top-level `pcommon.Map` entries.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_limit_test.go - Verified upstream unit tests covering equality (`keep same # of keys as limit`), zero limit, absent priority keys, negative limit, and duplicate priority key rejection (`keep: []string{"test", "test"}, limit: 1`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#limit - Verified the `#limit` anchor and documented wording stating priority key count must be less than `limit` and dropped non-priority items are random.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/ottllog/README.md - Verified Log Context paths (`log.attributes`, `log.trace_id`, `log.span_id`, `resource.attributes`) in v0.166.0.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md#general-config - Verified `#general-config` anchor, `error_mode` policies (`ignore`, `silent`, `propagate`), and `log_statements` configuration.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/config.go - Verified `Config.Validate()` parses all `log_statements` during configuration validation regardless of `error_mode`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/parser.go - Verified `prependContextToStatementPaths` leaves `log.attributes` untouched when `context: log` is explicitly configured.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/README.md - Verified `path`, `flush_interval`, and default newline-delimited OTLP JSON output format.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command_validate.go - Verified `validate` subcommand and `--config` flag support (`otelcol/flags.go`).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/receiver/otlpreceiver/README.md - Verified `protocols.http.endpoint` configuration and default `/v1/logs` HTTP/JSON ingestion path.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/config.go - Verified `service.telemetry.metrics.level: none` validation behavior.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/pdata/pcommon/map.go - Verified `Map.Get` returns `(_, true)` for keys whose `AnyValue` is `ValueTypeEmpty`.
- https://github.com/open-telemetry/opentelemetry-collector-releases/releases/tag/v0.166.0 - Verified `v0.166.0` is an official OpenTelemetry Collector Contrib release.
- https://oneuptime.com/blog/post/2026-12-01-build-ottl-attribute-allowlist-runtime-slice/view - Verified HTTP 200 and alignment with the sibling OTTL allowlist post.

## Issues Found
No technical issues found.

## Review Notes
- Every claim about OTTL `limit` boundary behavior (including the subtle discrepancy between the v0.166.0 README and `func_limit.go` on equality, and duplicate priority keys consuming extra capacity during runtime counting) matches the pinned v0.166.0 Go source and tests.
- The `collector.yaml` snippet parses as valid YAML and uses valid v0.166.0 configuration keys for `otlp`, `transform`, `file`, and `service.telemetry.metrics.level`.
- Both Python scripts (`send.py` and `verify.py`) pass AST validation and were executed end-to-end against a faithful local OTLP/JSON handler implementing `func_limit.go`, passing all assertions across all seven test records.
- All links return HTTP 200 with valid fragment anchors, both Mermaid diagrams use valid `flowchart` syntax, all fenced code blocks include language tags, heading hierarchy is clean, and no em dashes or invalid generic markers are present.
