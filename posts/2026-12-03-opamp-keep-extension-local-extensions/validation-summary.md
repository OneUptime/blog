# Validation Summary: How to Keep the OpAMP Extension When Adding Collector Extensions Locally

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector (`otelcol-contrib` v0.166.0)
- OpenTelemetry OpAMP Supervisor (`cmd/opampsupervisor` v0.166.0)
- OpenTelemetry Collector `confmap` (v1.72.0) and `confmap.enableMergeAppendOption` feature gate
- OpenTelemetry Collector extensions (`opamp`, `health_check`, `pprof`, `basic_auth`, `zpages`) and `otlp_http` exporter
- OneUptime OTLP ingestion (`https://oneuptime.com/otlp`, `x-oneuptime-token`)

## Sources Consulted
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/templates/opampextension.yaml` - Verified verbatim injected Go template for the `opamp` extension and `service.instance.id` resource attribute.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/confmap.go` - Verified `MergeConf`, `deduplicateExtensions`, `mergeResourceAttributes`, `MarshalConfToYAML` (`yaml/v3`), and `RetrieveURIAsConf` comment (`without resolving embedded ${...} values`).
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go` - Verified `addSpecialConfigFiles` default ordering, `agentConfigFileName` (`effective.yaml`), `agentLogFileName` (`agent.log`), `Config apply timeout exceeded` error message, `getSupervisorOpAMPServerPort` random port fallback, and effective config forwarding.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/config.go` - Verified Supervisor YAML config keys (`server::endpoint`, `capabilities::accepts_remote_config`, `capabilities::reports_effective_config`, `storage::directory`, `agent::executable`, `agent::env`, `agent::config_files`, `agent::opamp_server_port`, `agent::config_apply_timeout` default `5s`, `agent::orphan_detection_interval` default `5s`).
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/specification/README.md` - Verified special config file semantics and quoted warning that these snippets are essential for the Supervisor and Collector to work together.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/README.md` - Verified alpha stability status of `cmd/opampsupervisor`.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/opamp_agent.go` & `config.go` - Verified `Failed to connect to the OpAMP server` log at line 157, `OpAMPServer` (`ws` and `http` transports, `headers`), and `composeEffectiveConfig`.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/basicauthextension/metadata.yaml` & `config.go` - Verified `basic_auth` type (`deprecated_type: basicauth`) and `client_auth` (`username`, `password`) schema with `configopaque.String`.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/healthcheckextension/metadata.yaml`, `internal/healthcheck/internal/httpserver/config.go` & `responders.go` - Verified `health_check` legacy `endpoint` config and JSON response (`status: "Server available"`, `upSince`, `uptime`).
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/pprofextension/metadata.yaml`, `config.go` & `pprofextension.go` - Verified `pprof` `endpoint` config and `/debug/pprof/` handler.
- `https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/metadata.yaml` & `config.go` - Verified `otlp_http` type (`deprecated_type: otlphttp`), `endpoint`, `headers`, and `auth::authenticator` configuration.
- `https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/confmap/metadata.yaml` & `confmap/internal/merge.go` - Verified `confmap.enableMergeAppendOption` alpha gate (since `v0.120.0`, exact description quote, deduplicated merge on `service::extensions`, `service::**::receivers`, and `service::**::exporters`).
- `https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/extensions/extensions.go`, `service/internal/builders/builders.go`, `component/componentstatus/status.go`, & `extension/zpagesextension/metadata.yaml` - Verified `Extension started.` log, dependency-computed extension start order, deprecation warning format (`"<alias>" alias is deprecated; use "<type>" instead`), `StatusStarting`/`StatusOK`, and `zpages` type.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/32050`, `https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/49172`, `https://github.com/open-telemetry/opentelemetry-collector/issues/8754` - Verified issue/PR history, titles, and status (issue #32050 filed in 2024 mentioning `pprof` and closed as stale/not planned; PR #49172 migrating Supervisor from `koanf` to `confmap`).
- `https://oneuptime.com/docs` - Verified OneUptime OTLP HTTP endpoint (`https://oneuptime.com/otlp`) and `x-oneuptime-token` header.

## Issues Found
No technical issues found.

## Review Notes
- Verified all technical claims, code excerpts (`opampextension.yaml`, `MergeConf`), config keys, error/log messages, and merge semantics directly against `opentelemetry-collector-contrib` v0.166.0 and `opentelemetry-collector` v0.166.0 (`confmap` v1.72.0).
- Verified all 13 external and internal URLs return HTTP 200 and that all 4 referenced OneUptime blog posts exist in the repository with matching titles and absolute `https://oneuptime.com/blog/post/<slug>/view` URLs.
- Validated all 6 YAML blocks with `YAML.safe_load`, checked all 5 Mermaid diagrams for syntax validity, and confirmed formatting rules (no em dashes, language tags on all 23 fenced code blocks, no unclosed fences, valid heading hierarchy, no HTML-like `<S>`/`<B>`/`<I>`/`<U>` generics in code).
- No edits to `README.md` were required.
