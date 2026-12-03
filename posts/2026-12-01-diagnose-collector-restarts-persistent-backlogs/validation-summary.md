# Validation Summary: Diagnose Slow Collector Restarts with Persistent Queue Backlogs

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (`v0.166.0`) and OpenTelemetry Collector Core (`v0.166.0`)
- File Storage Extension (`file_storage`) and bbolt (`v1.5.0`)
- Exporter Persistent Sending Queue (`exporterhelper/internal/queue`)
- Health Check Extension (`health_check`) and Performance Profiler Extension (`pprof`)
- Kubernetes (`startupProbe`, `readinessProbe`, `kubectl` diagnostics)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/52868 - Verified the reported 5.6 GB queue file on network-attached storage, two-minute startup probe termination, Contrib `v0.165.0` and bbolt `v1.5.0` investigation references, and open issue status as of December 2026.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/storage/filestorage/client.go - Verified `bboltOptions` (`NoFreelistSync: true`, `NoSync: !cfg.FSync`, `Timeout: cfg.Timeout`), `Compact()` flow, and log levels (`Debug("starting compaction")` vs `Info("finished compaction")`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/storage/filestorage/config.go - Verified available config fields (`directory`, `timeout`, `fsync`, `recreate`, `compaction.on_start`, etc.) and absence of any `freelist_sync` field in `v0.166.0`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/storage/filestorage/extension.go - Verified that `Start()` does not open component databases, `GetClient()` opens the database before optional `on_start` compaction, file naming depends on component ID and directory, and `recreate: true` backs up and replaces corrupted files with a fresh DB.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/storage/filestorage/go.mod - Verified Contrib `v0.166.0` pins `go.etcd.io/bbolt v1.5.0`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/storage/filestorage/README.md - Verified `file_storage` configuration options, defaults, compaction behavior, and `recreate` semantics.
- https://github.com/etcd-io/bbolt/blob/v1.5.0/db.go#L419-L437 - Verified `loadFreelist()` line range and behavior (`PreLoadFreelist` in read-write `Open()` reconstructs freelist via `freepages()` when unsynced), and verified `options.Timeout` applies only to `flock()`.
- https://github.com/etcd-io/bbolt/blob/v1.5.0/bolt_unix.go and https://github.com/etcd-io/bbolt/blob/v1.5.0/errors/errors.go - Verified `flock()` advisory lock polling and `ErrTimeout` (`"timeout"`).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/service.go and https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/extensions/extensions.go - Verified startup ordering (extensions start and log `"Extension started."`, then pipelines start, then `NotifyPipelineReady()`, then `"Everything is ready. Begin running and processing data."`).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queue/persistent_queue.go and https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queue/async_queue.go - Verified `persistentQueue` type name, `"Loaded queue metadata"` log message, dispatched-item recovery, asynchronous consumer startup, and queue `sizer` config.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/healthcheckextension/README.md#backward-compatibility, `factory.go`, `healthcheckextension.go`, and `metadata.yaml` - Verified legacy HTTP 503/200 `Ready()`/`NotReady()` behavior, default port `13133` and path `/`, and alpha (disabled by default) `extension.healthcheck.useComponentStatus` feature gate.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/pprofextension/README.md, `config.go`, and `pprofextension.go` - Verified `pprof` listener binds during extension `Start()` before pipeline startup and serves `net/http/pprof` endpoints on `127.0.0.1:1777`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/internal/migration/v0.3.0.go - Verified `service.telemetry.logs.level: debug` configuration.
- https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/ and https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/ - Verified `startupProbe` suppresses liveness and readiness probes until success, container termination on `failureThreshold * periodSeconds` exhaustion subject to `restartPolicy`, and `readinessProbe` semantics.

## Issues Found
- **Inaccurate log level description for compaction finish message (README.md line 102)**: The diagnostic table listed `"Compaction stacks and debug start/finish messages"`, implying both compaction messages are logged at `debug` level. In OpenTelemetry Collector Contrib `v0.166.0` (`extension/storage/filestorage/client.go`), `"starting compaction"` is logged at `debug` level (`c.logger.Debug`, line 259) whereas `"finished compaction"` is logged at `info` level (`c.logger.Info`, line 310). Updated line 102 in `README.md` to "Compaction stacks and start (`debug`) / finish (`info`) messages".

## Review Notes
- All 10 markdown links (including pinned `v0.166.0` and `v1.5.0` GitHub source links, `#L419-L437`, `#backward-compatibility`, and Kubernetes docs) returned HTTP 200 and matched the claimed code and documentation behavior.
- Formatting checks passed: pure ASCII (no em dashes), all 8 fenced code blocks carry language tags and are properly closed, YAML snippets parse cleanly, Bash snippets pass `bash -n`, both Mermaid diagrams have valid flowchart syntax, and heading hierarchy (`#` followed by `##`) is clean.
- Front matter (`# Title`, `Author:`, `Tags:`, `Description:`) was left untouched.
