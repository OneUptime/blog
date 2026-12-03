# Validation Summary: Give Each Collector Pipeline Its Own Persistent queue_batch Processor

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (v0.166.0)
- `queue_batch` processor (`go.opentelemetry.io/collector/processor/queuebatchprocessor`)
- `file_storage` extension (`github.com/open-telemetry/opentelemetry-collector-contrib/extension/storage/filestorage`)
- `exporterhelper` persistent queue and retry sender (`go.opentelemetry.io/collector/exporter/exporterhelper`)
- `otlp` receiver and `otlp_http` exporter
- Python 3 standard library (`urllib.request`, `http.server`)

## Sources Consulted
- https://opentelemetry.io/docs/collector/architecture/ - Verified that each pipeline referencing a processor configuration receives its own processor instance.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/processor/queuebatchprocessor/processor.go - Verified `queue_batch` passes `set.ID` into `exporterhelper` via `exporterSettings` without including the pipeline name.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/processor/queuebatchprocessor/README.md - Verified `queue_batch` stability (beta for logs, metrics, traces; alpha for profiles), top-level `storage` setting, and `wait_for_result` incompatibility with persistent storage.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queue/persistent_queue.go - Verified persistent queue storage client lookup uses component ID and signal type (`toStorageClient`) without pipeline name, and verified `CurrentlyDispatchedItems` crash recovery behavior.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queuebatch/config.go and `generated_config.go` - Verified all `queue_batch` config keys (`storage`, `sizer`, `queue_size`, `num_consumers`, `wait_for_result`, `block_on_overflow`, `batch.{sizer,min_size,max_size,flush_timeout}`) and validation rule rejecting `storage` with `wait_for_result: true`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/README.md and `internal/retry_sender.go` - Verified sending queue behavior, `retry_on_failure` settings (`max_elapsed_time: 0s` for unlimited retries), and permanent error handling.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/README.md, `config.go`, `factory.go`, and `otlp.go` - Verified canonical `otlp_http` type name, `encoding: json`, `compression: none`, `sending_queue.enabled: false` (via `configoptional`), and `composeSignalURL` appending `/v1/logs` to `/alpha` and `/beta` base paths.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/storage/filestorage/README.md, `config.go`, `extension.go`, and `client.go` - Verified `file_storage` keys (`directory`, `create_directory`, `fsync`), per-component bbolt file naming from kind/type/name/signal, and exclusive bbolt file locking causing lock timeout on colliding IDs.
- https://github.com/open-telemetry/opentelemetry-collector-releases/blob/v0.166.0/distributions/otelcol-contrib/manifest.yaml - Verified Contrib v0.166.0 includes `queuebatchprocessor`, `filestorage`, `otlphttpexporter`, and `otlpreceiver`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command.go, `command_validate.go`, `command_components.go`, `collector.go`, and `confmap/resolver.go` - Verified CLI subcommands/flags (`--version`, `components`, `validate --config`, `--config` defaulting to `file:` scheme) and confirmed `validate` (`DryRun`) does not invoke component `Start()`.
- https://github.com/open-telemetry/opentelemetry-collector/issues/16398 - Verified upstream issue documenting the shared `queue_batch` processor ID collision with `file_storage`.

## Issues Found
No technical issues found.

## Review Notes
- All 8 links in `README.md` returned HTTP 200 and point to exact pinned `v0.166.0` documentation, source files, or issue references.
- The Collector YAML configuration, all 5 Bash command blocks, both Python scripts (syntax and end-to-end HTTP OTLP JSON round-trip), and both Mermaid flowchart diagrams were verified cleanly.
- Formatting checks passed with zero em dashes, proper heading hierarchy, language tags on every fenced code block, and no relative internal blog links.
