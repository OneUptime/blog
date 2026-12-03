# Validation Summary: Share Alpha OTel Routing Across Signals Without Crossing Pipeline Types

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (`otelcol-contrib v0.166.0`)
- OpenTelemetry Collector Core (`v0.166.0`)
- Routing Connector (`routingconnector`, alpha for traces/metrics/logs)
- OpenTelemetry Transformation Language (OTTL) contexts (`resource`, `otelcol`, `span`, `metric`, `datapoint`, `log`)
- OTLP Receiver (`otlp`), OTLP HTTP Exporter (`otlp_http`), File Exporter (`file`), Batch Processor (`batch`), Forward Connector (`forward`), Count Connector (`count`), Span Metrics Connector (`span_metrics`)
- OneUptime OTLP Telemetry Ingestion

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/README.md - Verified alpha status, supported pipeline types, context inference, `action: copy`/`move`, `error_mode`, and `otelcol.client.metadata` / `otelcol.grpc.metadata` paths.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/metadata.yaml - Verified `type: routing`, alpha stability (`traces_to_traces`, `metrics_to_metrics`, `logs_to_logs`), and stable `connector.routing.defaultErrorModeIgnore` feature gate.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/factory.go#L134-L140 - Verified exact registered same-signal factory pairs and default `ErrorMode: ottl.IgnoreError`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/config.go#L90-L105 and `#L129-L143` - Verified non-empty table/pipeline validation and parser collection validation across all six OTTL contexts without signal-type matching.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/router.go#L95-L179 and `#L191-L312` - Verified `newParserCollection`, `registerDefaultConsumer`, and `registerRouteConsumers` consumer lookup behavior.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/traces.go#L69-L156, `metrics.go#L66-L184`, and `logs.go#L65-L152` - Verified per-signal context switches with no `default:` branch, confirming the silent wrong-context runtime no-op.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/connector/README.md#supported-data-types - Verified connector `(exporter pipeline type -> receiver pipeline type)` rules.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/internal/graph/graph.go#L176-L233 - Verified `createNodes` connector validation errors, `createConnector` deduplication, `buildComponents`, and `warnIfDoubleBatching`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/internal/graph/connector.go#L40-L47 - Verified `newConnectorNode` keying and signal-scoped `NewTracesRouter` / `NewMetricsRouter` / `NewLogsRouter` construction.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/connector/internal/router.go#L35-L55 - Verified `BaseRouter.Consumer` `missing consumer: "<pipelineID>"` error formatting.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/connector/forwardconnector/README.md and `metadata.yaml` - Verified `forward` connector beta same-signal support and config-less behavior.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/countconnector/README.md and `metadata.yaml` - Verified `count` connector metrics emission and signal-separated config blocks.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/spanmetricsconnector/README.md and `metadata.yaml` - Verified canonical component type `span_metrics` superseding deprecated `spanmetrics` alias in `v0.166.0`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/README.md, `factory.go`, and `metadata.yaml` - Verified canonical `otlp_http` type (deprecated `otlphttp` alias), automatic `/v1/traces`, `/v1/metrics`, `/v1/logs` path appending, and default sending queue batching disabled (no double-batching warning with `batch` processor).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/confmap/provider/envprovider/README.md - Verified `${env:VAR}` syntax.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/ottlspan/README.md, `ottllog/README.md`, `ottlmetric/README.md`, and `ottlotelcol/README.md` - Verified `STATUS_CODE_ERROR`, `SEVERITY_NUMBER_ERROR`, `metric.name`, `otelcol.client.metadata`, and `otelcol.grpc.metadata`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/43897 and https://github.com/open-telemetry/opentelemetry-collector-contrib/discussions/35762 - Verified issue and discussion context.
- https://oneuptime.com/docs/telemetry/open-telemetry - Verified OneUptime OTLP endpoint (`https://oneuptime.com/otlp`) and `x-oneuptime-token` header.
- Local sibling posts (`2026-12-03-migrate-otel-log-body-routing-connector` and `2026-12-03-migrate-otel-routing-match-once`) and live URLs - Verified exact titles and HTTP 200 resolution.

## Issues Found
- **Deprecated connector name in Mermaid decision flowchart (`README.md` line 130)**: The decision diagram listed `spanmetrics` alongside `count` as an example cross-signal connector. In `otelcol-contrib v0.166.0`, the canonical component type is `span_metrics` (`spanmetrics` is a deprecated alias per `connector/spanmetricsconnector/metadata.yaml` and `README.md`). Updated `(count, spanmetrics)` to `(count, span_metrics)` for consistency with `v0.166.0` canonical naming.

## Review Notes
- Verified all 20 external and internal URLs return HTTP 200, with no relative internal blog links, no em dashes, valid heading hierarchy, language tags on every fenced code block, no unclosed code fences, and valid Mermaid syntax.
- Executed official `otelcol-contrib v0.166.0` (`darwin/arm64`) locally to independently reproduce all 8 failure modes in the comparison table, the silent wrong-context runtime no-op, same-signal fan-in (`traces/in_primary` + `traces/in_partner` -> `routing/traces`), the verbatim three-signal `collector.yaml` with the Python OTLP fixture sender and assertion script (all 9 JSONL streams matched verbatim), and both `validate` and clean startup (zero warnings/deprecations) of `collector-oneuptime.yaml`.
- Live network export to production OneUptime was not executed; `collector-oneuptime.yaml` was verified via config validation and local startup/shutdown with placeholder tokens only.
