# Validation Summary: How to Validate OpAMP Remote Configs Without a Stale effective.yaml

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector (`otelcol-contrib`, `confmap`, `otelcol validate` / `Collector.DryRun`)
- OpenTelemetry OpAMP Supervisor (`cmd/opampsupervisor`, v0.148.0 through v0.166.0)
- OpenTelemetry OpAMP Agent Extension (`extension/opampextension`)
- OpAMP Go (`opamp-go` v0.25.0)
- OneUptime OTLP HTTP ingestion (`otlp_http`, `x-oneuptime-token`)

## Sources Consulted
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/releases/tag/v0.166.0` - Verified `v0.166.0` is the latest release as of 2026-12-03.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.148.0/cmd/opampsupervisor/supervisor/config/config.go` and `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.149.0/cmd/opampsupervisor/supervisor/config/config.go` - Verified `agent::validate_config` was absent in `v0.148.0` and introduced in `v0.149.0` (default `false`).
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.149.0/CHANGELOG.md` and `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.160.0/CHANGELOG.md` - Verified `#41068` (config validation added in `v0.149.0`) and `#50153` (stale `effective.yaml` masking fix in `v0.160.0`).
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.159.0/cmd/opampsupervisor/supervisor/commander/commander.go#L111-L115` and `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.159.0/cmd/opampsupervisor/supervisor/supervisor.go` - Verified pre-v0.160.0 `Commander.ValidateConfig` appended `c.args` (containing `--config effective.yaml`) and verified caller line numbers in the v0.159.0 log excerpt.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.160.0/cmd/opampsupervisor/supervisor/commander/commander.go` and `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/commander/commander.go#L130-L148` - Verified `c.args` removal in `v0.160.0`, `additionalArgs` + `c.cfg.Arguments` (`agent::args`) ordering, and `Start()` also appending `c.cfg.Arguments`.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/config.go#L226` - Verified `agent::validate_config`, `automatic_config_rollback`, `collector_crash_log_snippet_kib`, `config_files`, `args`, `startup_fallback_configs`, `$OPAMP_EXTENSION_CONFIG`, `$OWN_TELEMETRY_CONFIG`, `$REMOTE_CONFIG`, and default values.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/specification/README.md` - Verified `validate_config` is still undocumented in the `v0.166.0` specification README.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go` - Verified exact line ranges and behavior for `Start()` (`#L422-L448`), `getBootstrapInfo()` (`#L615-L650`), `remoteConfigForStartup()` (`#L1638-L1658`), `composeMergedConfig()` (`#L1884-L1899`), `validateConfig()` (`#L2315-L2350`, 10s timeout at `#L2341`, `s.commander == nil` skip at `#L2315-L2319`), `saveAndReportConfigStatus()` (`#L2500-L2524`), `processRemoteConfigMessage()` (`#L2680-L2705`), `service.AllowNoPipelines` feature gate detection, 5-second restart timer, and storage file names.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/README.md`, `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/templates/opampextension.yaml`, `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/metadata.yaml`, and `https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/config.go` - Verified alpha stability of both Supervisor and OpAMP extension, plus `opamp` extension YAML schema used in `ci/opamp-stub.yaml`.
- `https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/confmap/resolver.go#L170-L186`, `https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/collector.go#L366-L395`, `https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command_validate.go`, and `https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/internal/metadata/generated_status.go` - Verified ordered `--config` map merging, `validate` invoking `Collector.DryRun` without calling `Start()`, and `otlp_http` as the current non-deprecated OTLP/HTTP exporter type in `v0.166.0`.
- `https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/41068`, `https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/46144`, `https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/50153`, `https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/50154`, and `https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/52299` - Verified all issue/PR titles, status (`#52299` open), and discussion references.
- `https://github.com/open-telemetry/opamp-go/blob/v0.25.0/protobufs/opamp.pb.go` - Verified `v0.25.0` release and `RemoteConfigStatuses` enum (`FAILED = 3`).
- `https://ghcr.io/v2/open-telemetry/opentelemetry-collector-releases/opentelemetry-collector-opampsupervisor/manifests/0.166.0` - Verified GHCR image manifest exists for tag `0.166.0` (HTTP 200) and does not exist for `v0.166.0` (HTTP 404).
- `https://oneuptime.com/docs/telemetry/open-telemetry` - Verified OneUptime OTLP endpoint (`https://oneuptime.com/otlp`) and `x-oneuptime-token` header.

## Issues Found
No technical issues found.

## Review Notes
- Every pinned GitHub URL, line range, issue/PR link, config key, default value, error message, and version note in `README.md` was verified directly against official `opentelemetry-collector-contrib` (`v0.148.0`, `v0.149.0`, `v0.159.0`, `v0.160.0`, `v0.166.0`), `opentelemetry-collector` (`v0.166.0`), `opamp-go` (`v0.25.0`), GHCR manifests, and OneUptime OTLP documentation.
- All four internal OneUptime blog links use absolute `https://oneuptime.com/blog/post/<slug>/view` URLs and correspond to existing sibling posts in `posts/`.
- Formatting checks passed cleanly: no em dashes, all 22 fenced code blocks have language tags and are properly closed, heading hierarchy has no skipped levels, no `<S>`/`<B>`/`<I>`/`<U>` generics in code, and all three Mermaid diagrams use valid syntax.
- `README.md` required no edits.
