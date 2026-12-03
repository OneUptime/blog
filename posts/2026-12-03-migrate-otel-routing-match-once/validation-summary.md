# Validation Summary: Migrate Removed match_once in OTel Routing Without Duplicating Defaults

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (`otelcol-contrib` `v0.166.0`)
- OpenTelemetry Routing Connector (`routingconnector`, alpha for logs, metrics, and traces)
- OpenTelemetry Transformation Language (OTTL)
- OpenTelemetry Collector OTLP HTTP Exporter (`otlp_http`) and File Exporter (`file`)
- OneUptime OpenTelemetry (OTLP) Ingestion

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/README.md - Verified routing connector configuration options, context inference, `table[].action` (`move`/`copy`), `error_mode` default (`ignore`), `#example-with-default_pipelines` anchor, and upstream combination/layered examples.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/metadata.yaml - Verified alpha stability for `traces_to_traces`, `metrics_to_metrics`, `logs_to_logs`, and stable feature gate `connector.routing.defaultErrorModeIgnore`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/internal/metadata/generated_feature_gates.go - Confirmed `connector.routing.defaultErrorModeIgnore` is registered at `StageStable` (`from_version: v0.155.0`, `to_version: v0.166.0`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/config.go - Verified `Config` fields (`error_mode`, `default_pipelines`, `table`), `Action` (`copy`/`move`), and removal of `match_once`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/factory.go - Verified `createDefaultConfig` defaults `ErrorMode` to `ottl.IgnoreError`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/router.go - Verified context inference with fallback to `resource` context for unqualified paths (`attributes["env"]`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/logs.go (plus `traces.go` and `metrics.go`) - Verified `Capabilities{MutatesData: true}`, in-place `move`/`copy` loop, and forwarding of remaining data via `groupAllLogs(groups, c.router.defaultConsumer, ld)` (and `groupAllTraces`/`groupAllMetrics`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.115.0/connector/routingconnector/logs.go - Verified legacy `match_once: false` (`matchAllLogs`) `noRoutesMatch` tracking behavior.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.92.0/connector/routingconnector/config.go (plus `v0.92.0` `factory.go`/`logs.go`, `v0.117.0` `factory.go`, and `v0.118.0` `config.go`/`logs.go`) - Verified `match_once` introduction (default `false`), default flip to `true` in `v0.117.0`, and disconnect with deprecation error log in `v0.118.0`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/CHANGELOG.md - Verified all release numbers and issue/PR references (`#26353`, `#29882`, `#36824`, `#45061`, `#38080`, `#44762`, `#48418`, `#52352`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/45061 and https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/45278 - Verified motivation and implementation for `action: copy` / `action: move`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/LANGUAGE.md#comparison-rules - Verified OTTL `nil` comparison rules (`nil == "prod"` evaluates to `false`).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/README.md (and `metadata.yaml`, `factory.go`) - Verified `otlp_http` is the canonical exporter component name in `v0.166.0` and `otlphttp` is a deprecated alias.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command.go and `internal/fanoutconsumer/logs.go` - Verified default `env` scheme for `${VAR}` config expansion and fanout consumer cloning for `MutatesData: true` consumers.
- https://oneuptime.com/docs/telemetry/open-telemetry - Verified OneUptime OTLP HTTP base endpoint (`https://oneuptime.com/otlp`) and `x-oneuptime-token` header.

## Issues Found
- **Deprecated `otlphttp` exporter component name on `otelcol-contrib v0.166.0` (lines 382-394):** The OneUptime forwarding section used `otlphttp/oneuptime_prod` and `otlphttp/oneuptime_default`. In OpenTelemetry Collector `v0.166.0` (`exporter/otlphttpexporter/metadata.yaml` and `README.md`), `otlp_http` is the canonical component type and `otlphttp` is a deprecated alias that logs `"otlphttp" alias is deprecated; use "otlp_http" instead` on startup. Updated the prose and YAML snippet in `README.md` to use `otlp_http` while noting it is the non-deprecated name for `otlphttp` in `v0.166.0`, and verified zero startup warnings with `otelcol-contrib v0.166.0`.

## Review Notes
- Independently reproduced and passed all scenarios locally with official `otelcol-contrib v0.166.0` (macOS arm64): exact `match_once` validation error message, Traps 1-4 exact destination record counts and memberships, Option 1 (`collector.yaml` verbatim), Option 2, Option 3, mixed `resource.` and `log.` context gatekeeper routing, `ParseJSON(log.body)` failure handling under `error_mode: ignore` (0 records in `default.jsonl`) vs `error_mode: propagate` (HTTP 503), and `otlp_http` OneUptime exporter validation and startup without deprecation warnings.
- Verified all 17 external and internal OneUptime links return HTTP 200 (all 5 linked sibling blog posts also exist locally in `posts/`), with no relative blog links.
- Verified formatting compliance: no em dashes, all fenced code blocks have language tags, valid heading hierarchy, no unclosed code fences, no `<S>`/`<B>`/`<I>`/`<U>` generics, and all 3 Mermaid flowcharts use valid syntax with quoted labels.
