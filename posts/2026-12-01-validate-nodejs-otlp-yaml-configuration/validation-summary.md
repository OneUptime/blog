# Validation Summary: Validate Node.js OTLP Signals After Moving SDK Settings to YAML

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Node.js (`>=22.15.0`, tested on v24.1.0)
- OpenTelemetry JS SDK (`@opentelemetry/sdk-node@0.301.2`, `@opentelemetry/configuration@0.301.2`, `@opentelemetry/api@1.10.0`, `@opentelemetry/sdk-metrics@3.1.1`)
- OpenTelemetry Declarative Configuration (YAML schema `file_format: "1.1"`)
- OpenTelemetry Collector (`otelcol` core distribution `v0.166.0`, OTLP HTTP receiver, `debug` exporter)
- OTLP/HTTP JSON transport (`/v1/traces`, `/v1/metrics`, `/v1/logs`)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.301.2/experimental/packages/opentelemetry-sdk-node/package.json - Verified Node.js engine requirement (`>=22.15.0`), `@opentelemetry/configuration@0.301.2` dependency, and `@opentelemetry/api` peer dependency (`>=1.10.0 <1.11.0`).
- https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.301.2/experimental/packages/opentelemetry-sdk-node/src/start.ts - Verified `startNodeSdk()` reads `OTEL_CONFIG_FILE`, invokes `startNodeSdkFromConfig()`, catches provider creation errors, logs via `diag.error`, returns `NOOP_SDK`, and returns an already-started `{ shutdown }` handle.
- https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.301.2/experimental/packages/opentelemetry-sdk-node/src/sdk.ts - Verified `new NodeSDK(...).start()` does not read `OTEL_CONFIG_FILE` for declarative YAML loading.
- https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.301.2/experimental/packages/opentelemetry-sdk-node/src/create-from-config.ts - Verified per-signal `otlp_http`/`otlp_grpc` exporter factories, `encoding` (`json`/`protobuf`), `timeout` handling, `PeriodicExportingMetricReader` mapping, and `TODO(6959)` regarding omitted exporter options falling back to environment variables.
- https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.301.2/experimental/packages/configuration/README.md - Verified experimental status, supported schema versions `1.0` and `1.1`, and link to the JS language support matrix.
- https://github.com/open-telemetry/opentelemetry-js/blob/experimental/v0.301.2/experimental/packages/configuration/src/parse.ts - Verified `parseConfigFile()` validates `file_format` (`1.0`/`1.1`) and JSON schema and throws on parse or schema errors.
- https://github.com/open-telemetry/opentelemetry-js/blob/api/v1.10.0/api/src/index.ts - Verified `@opentelemetry/api@1.10.0` exports `trace`, `metrics`, and `logs` directly.
- https://github.com/open-telemetry/opentelemetry-js/blob/v3.1.1/packages/sdk-metrics/src/export/PeriodicExportingMetricReader.ts - Verified explicit `exportIntervalMillis < exportTimeoutMillis` throws an error during provider creation.
- https://github.com/open-telemetry/opentelemetry-collector-releases/releases/tag/v0.166.0 - Verified `v0.166.0` core `otelcol` release artifacts exist.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/debugexporter/README.md - Verified `debug` exporter `verbosity: detailed` option and unstable output format warning.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/receiver/otlpreceiver/README.md - Verified OTLP HTTP receiver `endpoint` setting and default `/v1/traces`, `/v1/metrics`, `/v1/logs` paths.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/metrics.go - Verified `service.telemetry.metrics.level: none` disables the Collector's internal metrics listener.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command_validate.go - Verified `otelcol validate --config=...` subcommand.

## Issues Found
No technical issues found.

## Review Notes
- Executed the exact `npm install`, `sdk.yaml`, `collector.yaml`, and `smoke.mjs` steps end-to-end in an isolated scratch directory using Node.js v24.1.0, the exact pinned npm packages (`@opentelemetry/api@1.10.0`, `@opentelemetry/sdk-node@0.301.2`, `@opentelemetry/configuration@0.301.2`), and the official `otelcol` v0.166.0 binary.
- Confirmed `otelcol validate --config=collector.yaml` exits 0 and `otelcol --config=collector.yaml` logs `Internal metrics telemetry disabled`, listens on `127.0.0.1:14318`, and receives all three signals (trace span `yaml-migration-check`, counter `yaml.migration.check` with value `1`, and log record body `yaml-migration-check`) with matching `validation.run_id` and resource `service.name: yaml-migration-smoke`.
- Confirmed via loopback HTTP capture that each signal posts `application/json` to `/v1/traces`, `/v1/metrics`, and `/v1/logs` respectively.
- Verified both negative tests: setting `interval: 1000` with `timeout: 3000` passes `parseConfigFile()`, logs `exportIntervalMillis must be greater than or equal to exportTimeoutMillis`, returns a no-op SDK handle, and exits 0 with 0 signals received; removing `logger_provider` delivers traces and metrics only with no log records.
- Verified all 8 external URLs return HTTP 200, with no relative blog links, no em dashes, valid heading hierarchy, properly tagged and closed code fences, and valid Mermaid flowcharts.
