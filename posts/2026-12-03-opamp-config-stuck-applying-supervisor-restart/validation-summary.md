# Validation Summary: How to Investigate OpAMP Configs Stuck in APPLYING After a Supervisor Restart

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib OpAMP Supervisor (`cmd/opampsupervisor` `v0.165.0` and `v0.166.0`)
- OpenTelemetry Collector `opamp` extension (`extension/opampextension`) and `health_check` extension (`extension/healthcheckextension`)
- Open Agent Management Protocol (OpAMP) specification and `opamp-go` (`v0.25.0`)
- OneUptime OTLP ingestion (`https://oneuptime.com/otlp`)

## Sources Consulted
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go` - Verified `configApplyInterruptedMessage` (L91), `Supervisor.Start()` interrupted `APPLYING` -> `FAILED` recovery (L392-L401), `Supervisor starting` log (L419-L420), `last_recv_remote_config.dat` / `last_working_remote_config.dat` filenames (L75-L76), `remoteConfigForStartup` rollback behavior (L1612-L1658), `composeMergedConfig` & `validateConfig` (L1832-L1891), `runAgentProcess` and `configApplyTimeoutTimer` (L2039-L2198), `waitForAgentReady` / `hupReloadAgent` (L2227-L2285), `Shutdown()` behavior without altering `RemoteConfigStatus` (L2364-L2432), `saveAndReportConfigStatus` (L2500-L2524), and `processRemoteConfigMessage` (L2670-L2709).
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.165.0/cmd/opampsupervisor/supervisor/supervisor.go` - Confirmed absence of startup `APPLYING` recovery, `StartSettings.RemoteConfigStatus` loading persisted status (L715), and stopped `configApplyTimeoutTimer` in `runAgentProcess` (L2019-L2020).
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/persistence.go` - Verified `persistentState` / `RemoteConfigStatus` YAML schema (L18-L38), in-memory mutation prior to `writeState()` in `SetLastRemoteConfigStatus` (L45-L52), initial `last_remote_config_status: null`, and UUIDv7 generation (L118-L138).
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/config.go` - Verified `Supervisor`, `OpAMPServer`, `Capabilities`, `Agent`, `Storage`, and `Telemetry` keys, `AutomaticConfigRollback` field (L224, default `false`), `config_apply_timeout` default `5s`, `bootstrap_timeout` default `3s`, and OS-specific `storage::directory` defaults (`/var/lib/otelcol/supervisor` on Unix, `%ProgramData%\Otelcol\Supervisor` on Windows).
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/confmap.go` - Verified `MarshalConfToYAML` marshals `conf.ToStringMap()`, confirming YAML comments are stripped during config merge/diff.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/commander/commander.go` - Verified `agent::passthrough_logs: false` writes Collector stdout/stderr to `agent.log`.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/telemetry/metrics.go` - Verified the Supervisor exports only `supervisor.agent.health_status` and `supervisor.agent.fallback_status`, with no `RemoteConfigStatus` transition metrics.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/README.md` and `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/metadata.yaml` - Verified alpha stability status for both components.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/healthcheckextension/factory.go` - Verified default `health_check` extension port `13133`.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/52300`, `https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/52538`, and `https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/52299` - Verified issue `#52300` (filed against `v0.154.0`), PR `#52538` diff and changelog entry shipping in `v0.166.0`, and issue `#52299` description.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/releases/tag/v0.166.0`, `https://github.com/open-telemetry/opentelemetry-collector-releases/releases/tag/cmd/opampsupervisor/v0.166.0`, and GHCR manifest for `ghcr.io/open-telemetry/opentelemetry-collector-releases/opentelemetry-collector-opampsupervisor:0.166.0` - Verified November 24, 2026 release date, tag naming, and published container image manifest.
- `https://github.com/open-telemetry/opamp-spec/blob/main/specification.md` - Verified `RemoteConfigStatus` enum values (`UNSET=0`, `APPLIED=1`, `APPLYING=2`, `FAILED=3`), `last_remote_config_hash` comparison semantics, and section anchor fragments.
- `https://github.com/open-telemetry/opamp-go/blob/v0.25.0/client/internal/clientcommon.go` and `protobufs/opamp.pb.go` - Verified `nil` `RemoteConfigStatus` defaults to `RemoteConfigStatuses_UNSET` (`0`) and protobuf enum string names.
- `https://oneuptime.com/docs/telemetry/open-telemetry` - Verified OneUptime OTLP endpoint (`https://oneuptime.com/otlp`) and `x-oneuptime-token` header.

## Issues Found
No technical issues found.

## Review Notes
- All pinned `v0.165.0` and `v0.166.0` source file links and line ranges match the upstream code verbatim, including the quoted Go snippet from `Supervisor.Start()` (`L394-L401`).
- Every external URL returned HTTP 200, all four internal OneUptime blog links use absolute `https://oneuptime.com/blog/post/<slug>/view` URLs matching existing posts, and the GHCR `0.166.0` image manifest resolves cleanly.
- All 12 fenced code blocks include language tags, JSON/YAML/bash blocks parse cleanly, all three Mermaid diagrams (`stateDiagram-v2`, `sequenceDiagram`, `flowchart TD`) follow valid syntax, and no em dashes, relative `/blog/` links, broken tables, or invalid heading jumps were found.
- `README.md` required no modifications.
