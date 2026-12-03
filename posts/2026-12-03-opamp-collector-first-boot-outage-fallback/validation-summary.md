# Validation Summary: How to Start an OpAMP-Managed Collector When the Server Is Down on First Boot

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (`otelcol-contrib` v0.166.0)
- OpenTelemetry OpAMP Supervisor (`opampsupervisor` v0.166.0, alpha)
- OpAMP Go client (`opamp-go` v0.25.0) and `cenkalti/backoff/v4` (v4.3.0)
- OTLP (`otlp` receiver, `otlp_http` exporter) and Prometheus pull reader (`otelconf/v0.3.0`)
- OneUptime OTLP ingestion (`https://oneuptime.com/otlp`)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go - Verified `Start()` ordering, `loadAndWriteInitialMergedConfig` (`#L1561-L1590`), `onConnect` (`#L1085-L1109`), `hasPersistedRemoteConfig`, `hasAgentConfigState`, `loadAndWriteFallbackConfig`, `composeFallbackConfig`, `composeMergedConfig`, `loadRemoteConfig`, `service.AllowNoPipelines` feature gate handling, `persistent_state.yaml`, `last_recv_remote_config.dat`, and exact log messages.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/config.go - Verified all Supervisor config keys (`server.endpoint`, `capabilities.*`, `agent.*`, `storage.directory`, `telemetry.metrics.*`) and `validateFallbackConfigs` / `validateFallbackConfigsWithColBin` (`#L307-L345`), including that startup validation passes `agent::args` but does not apply `agent::env`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/confmap.go - Verified `RetrieveURIAsConf` preserves `${env:...}` placeholders without resolving them in the Supervisor.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/commander/commander.go - Verified Collector execution inherits `os.Environ()` merged with `agent::env`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/telemetry/metrics.go - Verified `supervisor.agent.fallback_status` (`Int64UpDownCounter` exported as Prometheus `gauge`), description text, scope name `opamp-supervisor`, and that `supervisor.agent.health_status` is initialized to `0` at startup while `supervisor.agent.fallback_status` is not emitted until fallback activates.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/templates/opampextension.yaml, `extratelemetryconfig.yaml`, and `nooppipeline.yaml` - Verified generated `effective.yaml` structure and built-in `nop` pipeline fallback when `service.AllowNoPipelines` is unsupported.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/go.mod and `metadata.yaml` - Verified pinned `opamp-go` v0.25.0 dependency, `otelconf` v0.27.0 dependency, and `alpha` stability status.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/README.md - Verified `#startup-fallback-configuration` and `#automatic-remote-configuration-rollback` anchors and documented standalone behavior.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/specification/README.md - Verified `#operation-when-opamp-server-is-unavailable` anchor and `"the collector does not run"` wording.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/CHANGELOG.md - Verified `startup_fallback_configs` shipped in `v0.154.0` (`#44368`) and passing `agent::args` to fallback validation shipped in `v0.157.0` (`#49609`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/44368 and https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/45100#discussion_r2687686152 - Verified issue, PR, and review comment anchor exist and match the post's description.
- https://github.com/open-telemetry/opamp-go/blob/v0.25.0/client/wsclient.go and `go.mod` - Verified `cenkalti/backoff/v4` v4.3.0 usage with `MaxElapsedTime = 0`, `OnConnect` callback ordering before message exchange, and retry error log format.
- https://github.com/cenkalti/backoff/blob/v4.3.0/exponential.go - Verified exponential backoff defaults (500 ms initial interval, 1.5x multiplier, ±50% randomization factor, 60 s max base interval, resulting in 30 s to 90 s randomized waits at cap).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/metadata.yaml, `internal/memorylimiter/config.go`, `processor/batchprocessor/config.go`, and `config/configtelemetry/configtelemetry.go` - Verified `otlp_http` type (and `otlphttp` deprecated alias), `memory_limiter` fields, `batch` processor, and `level: normal`.
- https://github.com/open-telemetry/opentelemetry-go-contrib/blob/otelconf/v0.27.0/otelconf/v0.3.0/metric.go - Verified `telemetry.metrics.readers[].pull.exporter.prometheus.{host,port}` configuration schema.
- https://oneuptime.com/docs/telemetry/open-telemetry - Verified OneUptime OTLP endpoint `https://oneuptime.com/otlp` and `x-oneuptime-token` header.

## Issues Found
No technical issues found.

## Review Notes
- All 4 YAML configuration blocks parsed cleanly with valid schemas for `otelcol-contrib` v0.166.0 and `opampsupervisor` v0.166.0.
- All 3 Mermaid diagrams (`flowchart TD`, `sequenceDiagram`, `stateDiagram-v2`) have valid syntax and accurately reflect the `v0.166.0` Supervisor startup and reconnect flow.
- All external links returned HTTP 200 and all 4 internal OneUptime blog links use absolute `https://oneuptime.com/blog/post/<slug>/view` URLs matching existing post directories and titles.
- Formatting checks passed with zero em dashes, language tags on all 16 fenced code blocks, clean heading hierarchy, and no stray HTML-like generic tags in code blocks.
- `README.md` required no edits.
