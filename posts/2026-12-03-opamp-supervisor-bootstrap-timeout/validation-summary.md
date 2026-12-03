# Validation Summary: How to Debug an OpAMP Supervisor Bootstrap Timeout Before the Collector Connects

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector (`v0.166.0`, `otelcol`, `otelcol-contrib`, `otelcol-k8s`)
- OpenTelemetry OpAMP Supervisor (`cmd/opampsupervisor` `v0.166.0`)
- OpenTelemetry OpAMP Agent Extension (`extension/opampextension` `v0.166.0`)
- OpenTelemetry Collector Builder (`ocb` `v0.166.0`)
- OneUptime OTLP ingestion and Incoming Request Monitor

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/main.go - Verified top-level `failed to start supervisor: %w` error wrapper.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go - Verified `Start()` startup order (`getFeatureGates` -> `getBootstrapInfo` -> `Supervisor starting` -> `startOpAMP`), exact bootstrap error messages and variants, `composeNoopConfig`/`composeNoopPipeline`/`composeOpAMPExtensionConfig`, log messages (`Supervisor starting`, `Connected to the OpAMP server.`, `Failed to connect to the OpAMP server`, `No last received remote config found`), and `waitForAgentReady` reuse of `agent::bootstrap_timeout` under `agent::use_hup_config_reload`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/config.go - Verified defaults (`agent::bootstrap_timeout: 3s`, `agent::stop_grace_period: 10s`, `agent::orphan_detection_interval: 5s`, storage directory defaults on POSIX and Windows), config schema keys, and `could not stat agent::executable path` validation error.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/commander/commander.go - Verified `Start()` (`agent::args` and `agent::env` propagation, environment inheritance, passthrough vs file logging to `agent.log`) and `StartOneShot()` (fixed 3s timeout for `featuregate` probe and OS pipe read behavior).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/templates/opampextension.yaml, `nooppipeline.yaml`, and `nooptelemetry.yaml` - Verified generated bootstrap `effective.yaml` keys, `service.telemetry.metrics.level: none`, and `nop` fallback pipeline.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/README.md - Verified alpha stability status, `telemetry.logs.encoding: console`, and storage directory documentation.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/specification/README.md - Verified `#bootstrapping` and `#notes-on-agentconfig_files-agentargs-and-agentenv` anchors and specification guidance.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/README.md - Verified alpha stability status and `contrib`/`k8s` distribution availability.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/CHANGELOG.md - Verified `v0.123.0` entry for PR #38809 (`service.AllowNoPipelines`) and `v0.160.0` entry for issue #50608 (bootstrap port `8888` fix).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/44913 - Verified reported error message, root cause (Collector built without `opampextension`), and older `Connected to the server.` log output.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/38809 and https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/50608 - Verified titles and scope.
- https://github.com/open-telemetry/opentelemetry-collector-releases/blob/v0.166.0/distributions/otelcol/manifest.yaml, `otelcol-contrib/manifest.yaml`, and `otelcol-k8s/manifest.yaml` - Verified component module versions (`v0.166.0` and `envprovider v1.72.0`) and presence/absence of `opampextension`, `nopreceiver`, and `nopexporter`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/README.md and `internal/metadata/generated_status.go` - Verified canonical component type is `otlp_http` and `otlphttp` is a deprecated alias.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/metadata.yaml and `service/pipelines/config.go` - Verified `service.AllowNoPipelines` remains an alpha (default-disabled) feature gate in `v0.166.0`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command_components.go, `receiver/otlpreceiver/README.md`, `processor/batchprocessor/README.md`, `service/service.go`, `service/extensions/extensions.go`, and `cmd/builder/internal/builder/config.go` - Verified `otelcol components` YAML output format (`name: opamp`), component stability/types, Collector startup log lines, and `ocb` default confmap providers.
- https://opentelemetry.io/docs/collector/custom-collector/ - Verified `ocb --config builder-config.yaml` workflow.
- https://oneuptime.com/docs/monitor/incoming-request-monitor and OneUptime OTLP ingestion documentation - Verified `https://oneuptime.com/otlp`, `x-oneuptime-token` header, and Incoming Request Monitor heartbeat usage.

## Issues Found
- **Deprecated `otlphttp` exporter type in the `v0.166.0` Collector example** (`README.md`, "A known-good starting point"): In OpenTelemetry Collector `v0.166.0`, `otlphttpexporter` defines `otlp_http` as its canonical type and explicitly deprecates the `otlphttp` alias (`exporter/otlphttpexporter/README.md`: "If you use the deprecated alias `otlphttp` in your configuration, change it to `otlp_http`."). Updated the prose and example Collector config from `otlphttp` / `otlphttp/oneuptime` to `otlp_http` / `otlp_http/oneuptime`.
- **Missing `--feature-gates service.AllowNoPipelines` caveat in Quick checklist** (`README.md`, "Quick checklist"): Because `service.AllowNoPipelines` is still an alpha (default-disabled) feature gate in Collector `v0.166.0`, running `otelcol validate --config storage_dir/effective.yaml` without the feature gate fails on pipeline-less bootstrap configs. Added the parenthetical note to pass `--feature-gates service.AllowNoPipelines` when `effective.yaml` has no `pipelines` section, matching Step 2.
- **Startup diagram attribution overstated `getBootstrapInfo` scope** (`README.md`, "What 'bootstrap' means for the Supervisor"): The intro sentence attributed the entire sequence diagram to `getBootstrapInfo` (`supervisor.go#L516-L684`), even though the first step (`collector featuregate`) runs in `getFeatureGates()` (`Start()` line 411) before `getBootstrapInfo()` and the final step connects to the remote server in `startOpAMP()` (line 422). Updated the intro sentence to describe Supervisor startup from the feature-gate probe (`supervisor.go#L411-L424`) through `getBootstrapInfo` (`supervisor.go#L516-L684`).

## Review Notes
- Verified that `v0.166.0` is the latest `opentelemetry-collector-contrib` release tag and that every source line link, anchor link, GitHub issue/PR link, and OneUptime blog/doc link resolves with HTTP 200.
- All 8 YAML code blocks parse cleanly, all 3 Mermaid diagrams (`sequenceDiagram`, `flowchart TD`, `stateDiagram-v2`) use valid syntax, all fenced code blocks have language tags and are properly closed, heading hierarchy is valid (`H1` -> `H2`), internal anchors match headings, and there are no em dashes or relative blog links.
- Preserved front matter (`# Title`, `Author:`, `Tags:`, `Description:`) untouched.
