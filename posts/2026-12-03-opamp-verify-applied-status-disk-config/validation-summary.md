# Validation Summary: How to Verify an OpAMP APPLIED Status Matches Collector Config on Disk

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry OpAMP Supervisor (`cmd/opampsupervisor` v0.166.0)
- OpenTelemetry Collector Contrib (`otelcol-contrib` v0.166.0) and core OpenTelemetry Collector (`v0.166.0`)
- OpenTelemetry Collector OpAMP Extension (`extension/opampextension` v0.166.0)
- Open Agent Management Protocol (OpAMP) Specification and `opamp-go` (v0.25.0)
- Python 3 (standard library protobuf wire decoder and state verifier)
- Bash / Linux & macOS process and filesystem diagnostics (`ls`, `pgrep`, `ps`, `ss`, `lsof`, `curl`, `systemctl`)
- OneUptime OpenTelemetry OTLP Ingestion (`otlp_http` exporter, `x-oneuptime-token`)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go - Verified all pinned line ranges (`L930-L944`, `L1561-L1589`, `L1766-L1785`, `L1832-L1902`, `L1996-L2011`, `L2058-L2085`, `L2352-L2362`, `L2670-L2709`), verbatim `stopAgentApplyConfig()` and `createEffectiveConfigMsg()` snippets, `hupReloadAgent()` and `configApplyTimeoutTimer` behavior, `reportActiveConfigStatus()` rollback semantics, `normalizeTelemetryResourceConfig()`, `agent.log` path, `0700`/`0600` file modes, and exact log messages/caller lines.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/persistence.go - Verified `RemoteConfigStatus` YAML fields (`status`, `last_remote_config_hash`, `error_message`), hex hash encoding, and `0600` file permissions (`L31-L38`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/config.go - Verified Supervisor defaults (`storage::directory` default `/var/lib/otelcol/supervisor`, `capabilities::reports_effective_config: true`, `agent::use_hup_config_reload: false`, `agent::automatic_config_rollback`, `agent::config_files`, `agent::startup_fallback_configs`, `agent::passthrough_logs`, `$REMOTE_CONFIG`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/confmap.go - Verified `RetrieveURIAsConf` preserves unexpanded `${env:...}` placeholders during Supervisor config merging.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/README.md - Verified Supervisor alpha stability, storage defaults, startup fallback, and automatic rollback documentation.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/opamp_agent.go - Verified `NotifyConfigSnapshot` implementing `ConfigSnapshotWatcher` (`L262-L273`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/factory.go - Verified `reports_effective_config` defaults to `true` in `opampextension`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/config.go - Verified expanded effective config is stored under key `""` of `config_map`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/README.md - Verified `opampextension` alpha stability and configuration defaults.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/healthcheckextension/internal/metadata/generated_status.go - Verified `health_check` extension component type and `internal/healthcheck/config.go` HTTP port defaults (`13133`).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/internal/metadata/generated_status.go - Verified `otlp_http` is the current non-deprecated component type in v0.166.0 (`otlphttp` is deprecated).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/config.go - Verified `service::telemetry::resource` accepts both declarative attributes and legacy inline attribute maps.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/collector.go - Verified HUP reload log lines and caller line numbers (`L310`, `L476`).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/service.go - Verified Collector ready log message and caller line number (`L258`).
- https://github.com/open-telemetry/opamp-spec/blob/main/specification.md - Verified section anchors `#remoteconfigstatus-message`, `#effectiveconfig-message`, and `#configuration-objects`.
- https://github.com/open-telemetry/opamp-go/blob/v0.25.0/protobufs/opamp.pb.go - Verified `opamp-go` v0.25.0 release tag, `RemoteConfigStatuses` enum values (`0=UNSET`, `1=APPLIED`, `2=APPLYING`, `3=FAILED`), `CommandType_Restart`, and wire field tags for `AgentRemoteConfig` (field 1 `config`, field 2 `config_hash`), `AgentConfigMap` (field 1 `config_map` map entries), and `AgentConfigObject` (field 1 `body`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/52299 - Verified open issue tracking false `APPLIED` status when retrying a failed remote configuration.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/53388 - Verified open PR and diff confirming it addresses both the HUP retry path (`hupReloadAgent` / `configApplyTimeoutTimer`) and the default stop-and-restart write error path (`stopAgentApplyConfig`).
- https://oneuptime.com/docs/telemetry/open-telemetry - Verified OneUptime OTLP ingestion endpoint (`https://oneuptime.com/otlp`) and `x-oneuptime-token` header documentation.

## Issues Found
No technical issues found.

## Review Notes
- Verified all 20 external and internal URLs return HTTP 200 OK (excluding the local probe `http://127.0.0.1:13134/` and OTLP base endpoint `https://oneuptime.com/otlp` inside YAML), and confirmed all three cross-linked sibling OneUptime blog posts exist in the repository under matching slugs and titles.
- Validated formatting rules: zero em dashes, all 16 fenced code blocks have valid language tags and are properly closed, valid H1 -> H2 -> H3 heading hierarchy, no `<S>`/`<B>`/`<I>`/`<U>` generics in code, and valid Mermaid syntax across all three diagrams (`flowchart LR`, `sequenceDiagram`, `flowchart TD`).
- Validated all three Bash snippets with `bash -n`, validated Python syntax via AST, and executed the published Python 3 verification script against synthetic `AgentRemoteConfig` protobuf, `persistent_state.yaml`, and `effective.yaml` fixtures covering synced (with normalized `service.telemetry.resource.attributes`), desynced, read-only (`0400`), and `FAILED` states.
- `README.md` required no edits.
