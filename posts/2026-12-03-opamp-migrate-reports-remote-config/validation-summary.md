# Validation Summary: How to Migrate OpAMP Supervisor Configs Away from reports_remote_config

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib OpAMP Supervisor (`cmd/opampsupervisor`, `v0.158.0`, `v0.160.0`-`v0.166.0`)
- OpenTelemetry Collector OpAMP Extension (`extension/opampextension`, `v0.166.0`)
- OpenTelemetry Collector OTLP/HTTP Exporter (`otlp_http`, `v0.166.0`)
- OpAMP Protocol Specification (`AgentCapabilities`, `RemoteConfigStatus`, `RemoteConfigStatuses`) and `opamp-go` (`v0.25.0`)
- YAML, Go templates (`gotmpl`), Python 3, Bash, and Mermaid

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/CHANGELOG.md - Verified breaking change entries across `v0.158.0`, `v0.161.0`, `v0.163.0`, and `v0.166.0` for `reports_package_statuses` (#49762) and `reports_remote_config` (#49763).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/config.go - Verified `Load()` (L53-L69), `Capabilities` struct (L92-L104), `SupportedCapabilities()` (L106-L161), `Agent.Validate()`, `HealthCheck`, and `DefaultSupervisor()` defaults and storage directory (L438-L502).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/confmap.go - Verified `file` and `env` confmap providers supporting `${env:OPAMP_TOKEN}` during `config.Load()`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/main.go - Verified CLI flags (`-config`, `-feature-gates`) and startup order (`config.Load` -> `telemetry.NewLogger` -> `supervisor.NewSupervisor` -> `supervisor.Start`, L33-L51).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go - Verified `confmap.Validate(cfg)` in `NewSupervisor()`, `accepts_packages` startup error, log line numbers (L419, L1086, L1618), storage filenames (`agent.log`, `effective.yaml`, `last_recv_remote_config.dat`, `last_working_remote_config.dat`, `persistent_state.yaml`), and `saveAndReportConfigStatus()` gating on `AcceptsRemoteConfig` (L2500-L2525).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/persistence.go - Verified `persistent_state.yaml` fields (`instance_id`, `last_remote_config_status.status`, hex-encoded `last_remote_config_hash`, `error_message`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/telemetry/logger.go - Verified default `json` encoding vs `console` encoding with ISO8601 timestamps.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/README.md - Verified alpha stability status and `healthcheck::endpoint` configuration.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.160.0/cmd/opampsupervisor/supervisor/config/config.go and https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.160.0/cmd/opampsupervisor/supervisor/supervisor.go - Verified independent `accepts_remote_config` / `reports_remote_config` defaults (L428-L470) and early return in `saveAndReportConfigStatus()` (L2438-L2462) skipping rollback snapshots when `ReportsRemoteConfig` was `false`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.161.0/cmd/opampsupervisor/supervisor/config/config.go, https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.161.0/cmd/opampsupervisor/supervisor/supervisor.go, and https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.162.0/cmd/opampsupervisor/supervisor/config/config.go - Verified Phase 1 capability unification and `Start()` deprecation log message (L387-L394).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.163.0/cmd/opampsupervisor/supervisor/config/config.go and https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.165.0/cmd/opampsupervisor/supervisor/config/config.go - Verified Phase 2 `Capabilities.Validate()` (L112-L120) failing only when `reports_remote_config: true` and remaining in `v0.165.0`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.158.0/cmd/opampsupervisor/supervisor/config/config.go - Verified removal of `reports_package_statuses` in `v0.158.0`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/config.go - Verified standalone `opamp` extension `Capabilities` struct (L85-L97) has only 5 keys and never had `reports_remote_config`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/internal/metadata/generated_status.go and https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/README.md - Verified `otlp_http` is the current component type in `v0.166.0` and `otlphttp` is a deprecated alias.
- https://github.com/open-telemetry/opamp-spec/blob/main/specification.md#agenttoservercapabilities and https://github.com/open-telemetry/opamp-go/blob/v0.25.0/protobufs/opamp.pb.go - Verified `#agenttoservercapabilities` anchor, all `AgentCapabilities` hex bitmask values, and `RemoteConfigStatuses` enum values (`UNSET=0`, `APPLIED=1`, `APPLYING=2`, `FAILED=3`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49763, #48206, #49762 and PRs #50684, #51728, #52748 - Verified issue and PR titles and HTTP 200 status.
- https://oneuptime.com/docs - Verified OneUptime OTLP/HTTP endpoint (`https://oneuptime.com/otlp`) and `x-oneuptime-token` header, plus verified all five sibling blog cross-links exist locally with exact matching titles.

## Issues Found
- Line 486 referenced the deprecated `otlphttp` exporter alias when describing shipping OTLP telemetry from `v0.166.0` Collectors to OneUptime. Updated `otlphttp` to `otlp_http` in `README.md` to match OpenTelemetry Collector `v0.166.0` (`exporter/otlphttpexporter` where `otlp_http` is the canonical component type and `otlphttp` is deprecated).

## Review Notes
- Downloaded and executed official macOS arm64 release binaries `opampsupervisor` `v0.165.0` and `v0.166.0` in `/tmp` to reproduce exact startup errors for `reports_remote_config: true`, `reports_remote_config: false`, and `reports_package_statuses: false`, as well as clean decoding of all migrated YAML examples (including `${env:OPAMP_TOKEN}` expansion) and `--help` flags.
- Executed the published Python 3 audit/cleanup script in audit, `--apply`, and re-audit modes (confirming `[REVIEW: ...]` and `[BEHAVIOR CHANGE ...]` warnings and comment preservation) and executed the Bash CI schema-gating script against failing and passing configs.
- Verified all 5 YAML snippets parse cleanly, all 25 fenced code blocks have language tags and are properly closed, all 3 Mermaid diagrams have valid syntax, no em dashes or `<S>`/`<B>`/`<I>`/`<U>` generics are present, heading hierarchy is valid, and all internal cross-links use absolute `https://oneuptime.com/blog/post/<slug>/view` URLs.
