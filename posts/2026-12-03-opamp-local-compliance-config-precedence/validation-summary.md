# Validation Summary: How to Keep Local Compliance Settings from Being Overwritten by OpAMP

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry OpAMP Supervisor (`v0.166.0`)
- OpenTelemetry Collector Contrib (`otelcol-contrib` `v0.166.0`)
- OpenTelemetry Collector `confmap` (`v1.72.0`) and `env` provider (`${env:...}`)
- OpenTelemetry Collector `attributes` processor and `otlp_http` / `otlp_grpc` exporters
- OpAMP Go (`opamp-go` `v0.25.0`)
- OneUptime OTLP ingestion (`https://oneuptime.com/otlp`, `x-oneuptime-token`)
- Python 3 / PyYAML effective-config validation

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/specification/README.md - Verified `agent::config_files` merge order, special entries (`$OWN_TELEMETRY_CONFIG`, `$OPAMP_EXTENSION_CONFIG`, `$REMOTE_CONFIG`), default insertion positions, `startup_fallback_configs` standalone behavior, empty remote config map behavior, `reports_effective_config` default (`true`), and default storage directory (`/var/lib/otelcol/supervisor` on POSIX).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/README.md - Verified alpha stability status, release tag prefix `cmd/opampsupervisor/v0.166.0`, binary naming `opampsupervisor_<VERSION>_<OS>_<ARCH>`, and fallback config notes.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go - Verified `addSpecialConfigFiles`, `composeAgentConfigFiles`, `composeMergedConfig`, `composeFallbackConfig`, `loadFallbackExtraConfigs`, `processRemoteConfigMessage`, `runAgentProcess`, `agentConfigFileName` (`effective.yaml`), `agentLogFileName` (`agent.log`), and exact error log lines (`Could not read local config file`, `Could not merge local config file: `).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/confmap.go - Verified `RetrieveURIAsConf` (preserves `${...}` references without resolving), `MergeConf`, `deduplicateExtensions` (`service::extensions`), and `mergeResourceAttributes` (`service::telemetry::resource::attributes`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/config.go - Verified `DefaultSupervisor()` (`ReportsEffectiveConfig: true`, `/var/lib/otelcol/supervisor`), `SpecialConfigFiles`, and `agent::startup_fallback_configs` / `agent::env` / `agent::config_files`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/main.go - Verified `--config` CLI flag handling and `go.mod` dependency on `github.com/open-telemetry/opamp-go v0.25.0` and `go.opentelemetry.io/collector/confmap v1.72.0`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/README.md - Verified OpAMP extension alpha stability status in `v0.166.0`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/attributesprocessor/README.md and `internal/filter/filterconfig/config.go` - Verified `delete` action syntax and `include`/`exclude` pointer fields (`*MatchProperties`).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/metadata.yaml, `README.md`, `config.go`, and `factory.go` - Verified canonical component type `otlp_http` (`otlphttp` is a deprecated alias) and per-signal endpoint override precedence (`traces_endpoint`, `logs_endpoint`, `metrics_endpoint`, `profiles_endpoint`) in `composeSignalURL`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlpexporter/metadata.yaml - Verified canonical component type `otlp_grpc` (`otlp` is a deprecated alias).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/config/configtls/metadata.yaml and `configtls.go` - Verified `tls.insecure` and `tls.insecure_skip_verify` client settings.
- https://github.com/open-telemetry/opentelemetry-collector/blob/confmap/v1.72.0/confmap/internal/conf.go, `metadata.yaml`, and `provider/envprovider/README.md` - Verified default map/scalar/list/null merge semantics (`confmap.enableMergeAppendOption` is alpha/off by default) and `${env:...}` provider syntax.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/39963 - Verified historical context for `agent::config_files` merge ordering and special placeholders.
- https://github.com/open-telemetry/opamp-go/blob/v0.25.0/protobufs/opamp.pb.go - Verified `ServerToAgent.RemoteConfig` field in `v0.25.0`.
- https://github.com/open-telemetry/opentelemetry-collector-releases/releases/tag/cmd%2Fopampsupervisor%2Fv0.166.0 and `v0.166.0` - Verified release tags and binary artifact naming.
- https://oneuptime.com/docs/telemetry/open-telemetry - Verified OneUptime OTLP endpoint `https://oneuptime.com/otlp` and `x-oneuptime-token` header.

## Issues Found
- **Deprecated OTLP exporter component aliases in `v0.166.0` (`otlphttp` / `otlp`)**: In OpenTelemetry Collector `v0.166.0`, the canonical exporter component types are `otlp_http` and `otlp_grpc`, while `otlphttp` and `otlp` are deprecated aliases. Updated all YAML config snippets and trimmed `effective.yaml` outputs in `README.md` from `otlphttp` to `otlp_http`, and updated `check_effective.py` (and its prose description) to inspect both the canonical names (`otlp_grpc`, `otlp_http`) and deprecated aliases (`otlp`, `otlphttp`) so a remote config pushing `otlp_http` or `otlp_grpc` does not silently bypass the policy check.
- **Map-merge bypass vectors on `otlp_http` (`traces_endpoint` / per-signal endpoints and `tls.insecure_skip_verify`)**: In `otlphttpexporter` `v0.166.0`, setting any signal-specific endpoint (`traces_endpoint`, `logs_endpoint`, `metrics_endpoint`, `profiles_endpoint`) overrides `endpoint`, and setting `tls.insecure_skip_verify: true` disables certificate verification even when `tls.insecure: false` is pinned. Pinned those fields in the hardened `/etc/otelcol/compliance.yaml` (`traces_endpoint: ""`, `logs_endpoint: ""`, `metrics_endpoint: ""`, `profiles_endpoint: ""`, `tls.insecure_skip_verify: false`) and extended `check_effective.py` to flag non-empty per-signal endpoints and `tls.insecure` / `tls.insecure_skip_verify`, while also guarding against empty `effective.yaml` or `None` pipeline definitions (`yaml.safe_load(f) or {}` and `(p or {}).get("processors")`).
- **Ambiguous merge-order wording**: Clarified "Your compliance file sits below the remote config" (which visually conflicted with the top-to-bottom flowchart directly above it where `compliance.yaml` appears above `$REMOTE_CONFIG`) to "Your compliance file is merged before the remote config".
- **Missing release tag distinction for Supervisor binary download**: Clarified in "Reproducing This Locally" that `opampsupervisor_0.166.0_<os>_<arch>` is published under the `cmd/opampsupervisor/v0.166.0` release tag while `otelcol-contrib_0.166.0` is under `v0.166.0`.

## Review Notes
- Verified all 12 URLs in `README.md` return HTTP 200 and point to valid destinations; all four internal OneUptime "Further Reading" links already use absolute `https://oneuptime.com/blog/post/<slug>/view` URLs and correspond to real posts.
- Verified formatting compliance: no em dashes, all 20 fenced code blocks have language tags and are properly closed, valid heading hierarchy, no `<S>`/`<B>`/`<I>`/`<U>` generics in code, and all 4 Mermaid diagrams use valid syntax.
- Verified all 7 YAML blocks, the Python policy script (including test runs against compliant, bypass-pipeline, unapproved `otlp_grpc` / `traces_endpoint` / `insecure_skip_verify`, and empty configs), both bash snippets, and the embedded OTLP/HTTP JSON payload parse cleanly.
