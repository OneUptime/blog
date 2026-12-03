# Validation Summary: How to Diagnose OpAMP Supervisor Panics from Empty Persistent State Files

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry OpAMP Supervisor (`cmd/opampsupervisor` v0.165.0 and v0.166.0)
- OpenTelemetry Collector (`otelcol-contrib` and `extension/opampextension`)
- `opamp-go` (v0.25.0)
- Go (`gopkg.in/yaml.v3` / `go.yaml.in/yaml/v3`, `google/uuid`, `os.WriteFile`)
- Linux systemd (`opampsupervisor.service`), POSIX `sh`, Docker/Kubernetes persistent storage
- OneUptime OTLP ingestion (`x-oneuptime-token`)

## Sources Consulted
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/52720` - Verified issue title and tracking of the empty/null persistent state startup panic.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/52733` - Verified PR title and fix shipped in `v0.166.0`.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/releases/tag/v0.166.0` - Verified release date (`2026-11-24T17:31:48Z`, November 24, 2026) and `v0.165.0` release tag.
- `https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector-contrib/v0.165.0/cmd/opampsupervisor/supervisor/persistence.go` - Verified `writeState()` (`os.WriteFile(..., 0o600)`), `loadOrCreatePersistentState` line 83, `loadPersistentState` lines 94-110, and nil dereference at line 106.
- `https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector-contrib/v0.166.0/cmd/opampsupervisor/supervisor/persistence.go` and `main` branch - Verified `writeState()` at lines 70-77 (unchanged in v0.165.0, v0.166.0, and `main`) and PR #52733 guards at lines 82-116.
- `https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector-contrib/v0.165.0/cmd/opampsupervisor/supervisor/supervisor.go`, `v0.165.0/cmd/opampsupervisor/main.go`, and `v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go` - Verified stack trace line numbers (`supervisor.go:386`, `main.go:51`), v0.165.0 log line numbers (`supervisor.go:407`, `supervisor.go:1074`), exact log messages (`Could not save last remote config status`, `Failed to persist new instance ID`, `could not get bootstrap info from the Collector`, `collector's OpAMP client never connected to the Supervisor`), `/health` handler, `os.WriteFile(..., 0o600)` for `.dat` files, `hasPersistedRemoteConfig()`, `remoteConfigForStartup()`, `configApplyTimeoutTimer` initial-startup behavior, and `processRemoteConfigMessage()` status persistence.
- `https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector-contrib/v0.166.0/cmd/opampsupervisor/supervisor/config/config.go` and `v0.166.0/cmd/opampsupervisor/README.md` - Verified `alpha` stability, `/var/lib/otelcol/supervisor` default storage directory, `agent::passthrough_logs`, `agent::automatic_config_rollback`, `agent::instance_id`, `agent::startup_fallback_configs`, and `healthcheck::endpoint` configuration schema.
- `https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector-contrib/v0.166.0/cmd/opampsupervisor/supervisor/templates/opampextension.yaml` - Verified `instance_uid` and `service.instance.id` structure emitted into `effective.yaml`.
- `https://raw.githubusercontent.com/open-telemetry/opamp-go/v0.25.0/client/internal/sender.go`, `client/internal/clientcommon.go`, and `protobufs/opamp.pb.go` - Verified `v0.25.0` release, `"cannot set instance uid to empty value"` error on all-zero UID, `RemoteConfigStatuses` enum values (`UNSET=0`, `APPLIED=1`, `APPLYING=2`, `FAILED=3`), and `nil` `RemoteConfigStatus` defaulting to `UNSET`.
- `https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector-releases/main/cmd/opampsupervisor/Dockerfile`, `opampsupervisor.service`, `config.example.yaml`, and `.goreleaser.yaml` - Verified container UID/GID `10001:10001`, systemd service unit name `opampsupervisor`, and `.deb`/`.rpm` package storage path `/var/lib/opampsupervisor/`.
- `https://oneuptime.com/docs/telemetry/open-telemetry` - Verified live URL (HTTP 200) and `x-oneuptime-token` header documentation.

## Issues Found
No technical issues found.

## Review Notes
- Verified every code snippet, pinned GitHub line anchor, stack trace line number, error string, config option, and behavioral claim directly against pinned `v0.165.0`, `v0.166.0`, `main`, `opamp-go v0.25.0`, and `opentelemetry-collector-releases` source files.
- Verified all external URLs return HTTP 200 and all three internal OneUptime blog links use absolute `https://oneuptime.com/blog/post/<slug>/view` URLs matching existing sibling posts.
- Validated all JSON and YAML blocks, verified formatting (no em dashes, all 23 fenced code blocks carry language tags, valid heading hierarchy, valid Mermaid syntax, no HTML generics), and tested the bash recovery snippet and POSIX `sh` pre-start guard script locally against `0`-byte, `{}`, `null`, truncated-UUID, valid, missing, and all-zero `effective.yaml` test cases.
