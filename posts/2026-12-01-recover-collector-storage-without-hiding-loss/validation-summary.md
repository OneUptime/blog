# Validation Summary: Recover Collector Queues After Power Loss Without Hiding Data Loss

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (`v0.166.0`)
- OpenTelemetry Collector Core (`v0.166.0`, `exporterhelper` persistent queue, `confmap` env provider, `otelcol` CLI, `otelconftelemetry`)
- File Storage Extension (`extension/storage/filestorage`, backed by `go.etcd.io/bbolt` `v1.5.0`)
- Python 3 (`pathlib`, `hashlib`, `shutil`, `json`, `collections.Counter`)
- ripgrep (`rg`) and Mermaid diagrams

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49735 - Verified report of `on_start` bbolt compaction nil-pointer crash on `v0.154.0` after unexpected node power loss.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/49739 - Verified merged fix adding panic recovery in `compactOnStart`, database close/cleanup on panic, and `recreate` backup/recreation handling.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/CHANGELOG.md - Verified `v0.160.0` changelog entry documenting the `#49735` fix for `extension/file_storage`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/storage/filestorage/extension.go - Verified `GetClient` database naming (`kind_type_name_signal`), `compactOnStart`, `createClientWithPanicRecovery`, `backupAndRecreateClient` (`.backup` naming and `"Corrupted database file renamed"` log), and `cleanup` on start.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/storage/filestorage/client.go - Verified `bbolt.Open` read-write opening, `initBucket` write transaction on startup, `NoSync: !cfg.FSync`, and `Compact` temporary file lifecycle.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/storage/filestorage/config.go - Verified all `file_storage` configuration keys (`directory`, `create_directory`, `recreate`, `fsync`, `compaction.on_start`, `compaction.on_rebound`, `compaction.cleanup_on_start`) and `Validate()` directory checks.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/storage/filestorage/README.md - Verified `fsync`, `recreate`, `create_directory`, and `compaction` behavior and durability caveats.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queue/persistent_queue.go - Verified persistent queue initialization, metadata reset on load error (`"Failed getting metadata, starting with new ones"`), `"Loaded queue metadata"`, debug-level `"Failed to dispatch item"` with item deletion via `itemDispatchingFinish`, `"Failed unmarshalling item"` during dispatched-item recovery, and exporter/component-ID/signal database key derivation.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/retry_sender.go - Verified `"Exporting failed. Will retry the request after interval."` log message.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queue_sender.go - Verified `"Exporting failed. Dropping data."` log message.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/base_exporter.go - Verified `"Exporting failed. Rejecting data."` log message.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command.go - Verified `--version`, `--config`, and `validate` subcommand behavior.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/collector.go - Verified `DryRun` validates config without opening storage databases.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/confmap/provider/envprovider/README.md - Verified `${env:QUEUE_RECOVERY_WORK}` configuration URI syntax.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/internal/migration/v0.3.0.go - Verified `service.telemetry.logs.level` (`debug`) and `service.telemetry.logs.encoding` (`json`).

## Issues Found
No technical issues found.

## Review Notes
- All 8 external GitHub links return HTTP 200 and point to exact pinned `v0.166.0` source files, issues, and PRs that substantiate every technical claim in the post.
- All `file_storage` and `service.telemetry.logs` YAML keys, CLI commands (`--version`, `validate --config`, `--config`), environment variable syntax (`${env:QUEUE_RECOVERY_WORK}`), and all six `rg` log patterns match the `v0.166.0` OpenTelemetry Collector and Collector Contrib implementations verbatim.
- Both Python scripts (`copy-evidence.py` and the record comparison script) were executed locally against sample inputs and edge cases (nested working path, symlinks in source tree, empty source, existing destination, missing/unexpected/duplicate records) and behaved exactly as described.
- Formatting checks passed cleanly: no em dashes, valid YAML, valid Mermaid `flowchart LR` / `flowchart TD` diagrams, all fenced code blocks have language tags and are properly closed, clean heading hierarchy (`#` and `##`), and no problematic generic tags.
