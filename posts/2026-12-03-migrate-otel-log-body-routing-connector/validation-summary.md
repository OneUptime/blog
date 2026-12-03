# Validation Summary: Migrate Log-Body Routing from Legacy OTel Processor to Alpha Routing Connector

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (`otelcol-contrib` v0.166.0)
- OpenTelemetry Routing Connector (`routingconnector`) and legacy Routing Processor (`routingprocessor`)
- OpenTelemetry Transform Processor (`transformprocessor`) and Attributes Processor (`attributesprocessor`)
- OpenTelemetry Transformation Language (OTTL `v1.5.0`)
- OTLP/HTTP Exporter (`otlp_http`) and File Exporter (`file`)
- OneUptime OpenTelemetry Ingestion

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/README.md - Verified `routingconnector` configuration (`default_pipelines`, `table`, `condition`, `statement`, `action`, `error_mode`) and examples.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/metadata.yaml - Verified `alpha` stability across traces/metrics/logs, distributions (`contrib`, `k8s`), and `connector.routing.defaultErrorModeIgnore` feature gate (`stable`, `v0.155.0` to `v0.166.0`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/config.go - Verified supported contexts (`resource`, `span`, `metric`, `datapoint`, `log`, `otelcol`, deprecated `request`), default `move` / `copy` actions, and startup OTTL validation in `Validate()`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/logs.go - Verified `MoveRecordsWithContextIf` and `CopyRecordsWithContextIf` per-record splitting, execution of OTTL statements before copying on `action: copy`, and silent non-match fallback when `error_mode: ignore` is active.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/internal/plogutil/logs.go - Verified `CopyRecordsWithContextIf` invokes the predicate on the source `LogRecord` before copying, confirming `delete_key` mutates the remaining record on `action: copy`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/functions.go - Verified inclusion of all standard OTTL converters plus `route`, `delete_key`, `delete_matching_keys` (and omission of `set`/`merge_maps`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/go.mod - Verified `pkg/ottl v1.5.0` dependency version in `v0.166.0`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/CHANGELOG.md - Verified version history: `v0.113.0` (`ottllog` context), `v0.116.0` (`routingprocessor` deprecation, released December 2024), `v0.122.0` (standard converters), `v0.133.0` (`routingprocessor` removal), `v0.145.0` (`move`/`copy` actions), `v0.156.0` (context inference), `v0.157.0` (`defaultErrorModeIgnore` beta), `v0.163.0` (startup OTTL validation), `v0.165.0` (`defaultErrorModeIgnore` stabilized).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.132.0/processor/routingprocessor/README.md - Verified legacy `routingprocessor` deprecation date (`2024-12-05`), `attribute_source` (`context`/`resource`), `drop_resource_routing_attribute`, default `error_mode: propagate`, multi-match default, and OTTL tech preview limitations (`route`, `IsMatch`, `delete_key`, `delete_matching_keys` on resource attributes only).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/20298 - Verified the JSON log samples (`prod: some log data`, `nonprod: some other log data`), failure with `attributes` + `routing`, and the maintainer (`atoulme`) 4-processor workaround (`logstransform`, `groupbyattrs`, `logstransform/copy`, `routing`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/attributesprocessor/README.md - Verified `attributesprocessor` operates on existing attributes only and is superseded by `transformprocessor`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/logstransformprocessor/metadata.yaml - Verified `development` stability and empty `distributions: []`.
- https://github.com/open-telemetry/opentelemetry-collector-releases/blob/v0.166.0/distributions/otelcol-contrib/manifest.yaml - Verified `routingconnector` is included while `routingprocessor` and `logstransformprocessor` are absent from `otelcol-contrib v0.166.0`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md - Verified `log_statements`, `context: log`, `error_mode: ignore`, and `log.cache` staging pattern.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/internal/common/logs.go - Verified `context: log` with `log.*`-prefixed paths parses cleanly via `ParseStatementsWithContext`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/expression.go#L98-L114 - Verified `getIndexedValue` returns `key not found in map` when indexing a missing key on a Converter map result (`pcommon.Map` or `map[string]any`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/internal/ctxlog/log.go - Verified line 202 emits `log bodies of type %s cannot be indexed` when indexing non-map/non-slice `log.body`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/parser.go - Verified line 526 logs `failed to execute statement` at `warn` level when `error_mode` is `ignore`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md - Verified `IsMatch`, `IsMap`, `IsString`, `ParseJSON`, and `ExtractPatterns` specifications and anchors (`#converters`, `#ismatch`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/ottllog/README.md - Verified `log.body`, `log.cache`, and `log.attributes` paths.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/metadata.yaml - Verified `type: otlp_http` and `deprecated_type: otlphttp`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/factory.go - Verified `WithDeprecatedTypeAlias(metadata.DeprecatedType)`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/processor/batchprocessor/README.md - Verified `batch` processor usage.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/README.md - Verified `file` exporter `path` configuration and newline-delimited OTLP JSON output.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/config.go - Verified `service.telemetry.metrics.level: none` allows omitting telemetry readers.
- https://oneuptime.com/docs/telemetry/open-telemetry - Verified OneUptime OTLP endpoint (`https://oneuptime.com/otlp`) and `x-oneuptime-token` header.

## Issues Found
No technical issues found.

## Review Notes
- Verified all 13 external URLs return HTTP 200 and all 4 internal OneUptime blog post links use the canonical `https://oneuptime.com/blog/post/<slug>/view` format pointing to existing local posts with matching titles.
- Validated all 6 YAML blocks (via Ruby `YAML.safe_load`), the 8-record OTLP JSON fixture, and the `jq` inspection pipeline directly against the fixture JSON.
- Confirmed zero em dashes, proper heading hierarchy (`#` -> `##` -> `###`), language tags on all 19 fenced code blocks, no invalid `<S>`/`<B>`/`<I>`/`<U>` generics, and valid Mermaid syntax across all 3 diagrams.
- `otelcol-contrib` was not installed in this validation environment; runtime behaviors, error strings, OTTL semantics, and config schemas were verified directly against the pinned `v0.166.0` and `v0.132.0` upstream Go sources and documentation.
