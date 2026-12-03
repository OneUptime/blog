# Validation Summary: How to Preserve OpAMP Collector Identity and Cached Config Across Pod Restarts

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (`otelcol-contrib` v0.166.0)
- OpenTelemetry OpAMP Supervisor (`opampsupervisor` v0.166.0)
- OpAMP Protocol Specification and `opamp-go` (v0.25.0)
- Kubernetes Storage and Workload Security (`StatefulSet`, `DaemonSet`, RWO PVC, `hostPath`, `securityContext`, `fsGroup`)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go - Verified storage directory creation mode (`0700` at line 276), state filenames (`L75-L87`), `0600` file write modes, interrupted `APPLYING` to `FAILED` recovery (`L394-L401`), non-persistence of `OpAMPConnectionSettings` (`L1111-L1192`), single-connection `409 Conflict` enforcement (`L895-L899`), `/health` endpoint checks (`L811-L837`), `validate-config-*.yaml` temp files (`L2322`), `AgentIdentification` handling (`L2607-L2637`, `L2720-L2749`), and `supervisor.service.instance.id` injection (`L1321-L1325`, `L1370-L1377`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/persistence.go - Verified `persistent_state.yaml` YAML schema, hex-encoded `last_remote_config_hash`, `0600` file mode, and `loadOrCreatePersistentState` precedence (`L82-L94`) with `uuid.NewV7()`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/config.go - Verified default `storage::directory` (`/var/lib/otelcol/supervisor` on Unix, `%ProgramData%\Otelcol\Supervisor` on Windows), `agent::instance_id` UUID validation (`L258-L262`), `agent::passthrough_logs`, `agent::automatic_config_rollback`, `agent::description::include_supervisor_instance_id`, `agent::startup_fallback_configs`, and `healthcheck::endpoint` config structure.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/confmap.go - Verified `${env:...}` resolution via `envprovider` and `fileprovider`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/commander/commander.go and https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/commander/commander_others.go - Verified `passthrough_logs` stdout/stderr forwarding and `agent.log` creation with `O_CREATE|O_WRONLY|O_TRUNC|O_APPEND` and mode `0644` (`L31-L33`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/templates/opampextension.yaml - Verified `effective.yaml` injection of `instance_uid` and `service.instance.id`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/main.go and https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/README.md - Verified `--config` flag, startup error prefixes (`failed to create supervisor` vs `failed to start supervisor`), and alpha stability status.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/opamp_agent.go and https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/logger.go - Verified `parseInstanceIDString` UUID/ULID fallback (`L388-L400`) and `logger.go:26` error log format.
- https://github.com/open-telemetry/opentelemetry-collector-releases/blob/cmd/opampsupervisor/v0.166.0/cmd/opampsupervisor/Dockerfile and https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/Dockerfile - Verified Alpine 3.24 base image, UID/GID `10001`, and binary/directory layout.
- https://github.com/open-telemetry/opamp-spec/blob/main/specification.md#duplicate-websocket-connections, https://github.com/open-telemetry/opamp-spec/blob/main/proto/opamp/v1/opamp.proto, https://github.com/open-telemetry/opamp-spec/pull/186, and https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/32034 - Verified UUIDv7 recommendation, `RemoteConfigStatuses` enum values (`UNSET=0`, `APPLIED=1`, `APPLYING=2`, `FAILED=3`), and duplicate `instance_uid` / `AgentIdentification` rules.
- https://github.com/open-telemetry/opamp-go (tag `v0.25.0`) - Verified tag availability.
- https://kubernetes.io/docs/reference/storage/volume-types/#hostpath and https://kubernetes.io/docs/tasks/configure-pod-container/security-context/ - Verified `#hostpath` anchor, `DirectoryOrCreate` default `0755` kubelet ownership, `fsGroup` / `fsGroupChangePolicy: OnRootMismatch` behavior, and that `fsGroup` does not apply to `hostPath`.
- https://github.com/mermaid-js/mermaid/blob/develop/packages/mermaid/src/diagrams/sequence/parser/sequenceDiagram.jison and https://github.com/mermaid-js/mermaid/blob/develop/packages/mermaid/src/diagrams/flowchart/parser/flow.jison - Verified Mermaid grammar rules for sequence diagrams and flowcharts.
- https://oneuptime.com/docs/telemetry/open-telemetry and referenced OneUptime blog posts (`2026-12-03-opamp-collector-first-boot-outage-fallback`, `2026-12-03-opamp-supervisor-bootstrap-timeout`, `2026-02-06-opamp-supervisor-collector-lifecycle-auto-restart`) - Verified all destinations return HTTP 200 and match post titles.

## Issues Found
- **Mermaid `sequenceDiagram` syntax error on line 363**: `Note over A,B: Same netns hits 409 Conflict; separate pods hit connection refused` contained a literal semicolon (`;`). In Mermaid's `sequenceDiagram.jison` lexer, `TXT` stops at `;` (`[^#\n;]*`) and `;` is tokenized as `NEWLINE`, causing the remainder of the note to fail parsing. Fixed directly in `README.md` by rephrasing the note to `Note over A,B: Same netns hits 409 Conflict, while separate pods hit connection refused`.

## Review Notes
- All 25 external and internal URLs (excluding the local `curl` example `http://127.0.0.1:4318/v1/logs`) returned HTTP 200, with no relative internal blog links.
- All JSON, YAML (including embedded `supervisor.yaml` inside the `ConfigMap`, `StatefulSet`, and `DaemonSet` manifests), and Mermaid code blocks were checked for syntax and schema accuracy.
- Verified formatting compliance: no em dashes, every fenced code block has an explicit language tag, heading hierarchy has no skipped levels, no unclosed fences, and no `<S>`/`<B>`/`<I>`/`<U>` generics in code.
- Verified `busybox:1.37` image tag exists on Docker Hub for the `DaemonSet` `initContainer` example.
