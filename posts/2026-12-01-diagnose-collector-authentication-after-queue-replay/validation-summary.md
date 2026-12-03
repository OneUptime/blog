# Validation Summary: Diagnose Collector Authentication Failures After Queue Replay

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector / Collector Contrib (v0.166.0)
- `exporterhelper` persistent sending queue and retry configuration
- `file_storage` extension (`filestorage`, bbolt-backed)
- `headers_setter` extension (`headerssetterextension`)
- `otlp` receiver and `otlp_http` exporter (`confighttp`, `client.Info`, `pdata/xpdata/request`)
- Python 3 standard library (`http.server`, `urllib.request`, `shutil`) and Bash/`curl`

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/README.md - Verified persistent queue context propagation behavior (client metadata and span context preserved; Auth extension context not propagated), `sending_queue` options (`storage`, `sizer`, `queue_size`, `num_consumers`), and `retry_on_failure` options (`max_elapsed_time: 0s`).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/pdata/xpdata/request/context.go - Verified `encodeContext` encodes span context, client metadata, and client address, and `decodeContext` restores `client.Info` without `Auth`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queue/persistent_queue.go - Verified `Offer`/`putInternal` marshals and `Read`/`getNextItem` unmarshals on every item even without restart, `onDone` preserves items on shutdown errors and deletes them on terminal failure, and `toStorageClient` keys storage by component kind, exporter ID, and signal.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/headerssetterextension/internal/source/attribute.go - Verified `AttributeSource.Get` directly calls `cl.Auth.GetAttribute(ts.Key)` without a nil check on `cl.Auth`, causing a nil-pointer panic when `Auth` is absent while returning an empty string when `Auth` is present and the attribute is missing.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/headerssetterextension/README.md - Verified `from_attribute` reads `client.Info.Auth` (not telemetry payload attributes), `from_context` reads `client.Metadata`, and `headers` configuration (`action: upsert`, `key`, `from_context`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/34257 - Verified issue discussion on `headers_setter` distinguishing request context from telemetry attributes.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/storage/filestorage/README.md - Verified `file_storage` configuration (`directory`, `create_directory`, `fsync`, `recreate`, `compaction.on_start`, `compaction.on_rebound`) and component-derived database filenames (`extension/storage/filestorage/extension.go` and `config.go`).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/README.md - Verified `otlp_http` canonical exporter type (replacing deprecated `otlphttp`), `encoding: json`, `compression: none`, `headers`, `auth.authenticator`, `timeout`, and HTTP 503 retryable vs. HTTP 401 permanent failure handling (`exporter/otlphttpexporter/otlp.go`, `config.go`, `factory.go`).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/config/confighttp/clientinfohandler.go - Verified `include_metadata: true` clones all incoming HTTP headers (including `Authorization`) into `client.Metadata` (not an allowlist) and `config/confighttp/client.go` applies static `headers` alongside `auth` round-trippers.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/processor/batchprocessor/batch_processor.go - Verified `batch.metadata_keys` behavior and checked `exporter/exporterhelper/internal/queuebatch/queue_batch.go` confirming persistent queue admission occurs prior to queue batching.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command.go - Verified `--version`, `validate --config`, and `--config` CLI usage (`confmap/resolver.go`, `confmap/provider/envprovider/README.md`, and `service/telemetry/otelconftelemetry/config.go` for `service.telemetry.metrics.level: none`).

## Issues Found
No technical issues found.

## Review Notes
- Every pinned `v0.166.0` OpenTelemetry Collector and Collector Contrib link and GitHub issue URL returned HTTP 200 and accurately matched the claims in the post.
- All configuration keys in `collector.yaml` (`file_storage`, `headers_setter`, `otlp`, `otlp_http`, `sending_queue`, `retry_on_failure`, `${env:...}` interpolation, and `service.telemetry.metrics.level: none`) were verified against `v0.166.0` config structs and schemas; `pkg.exporterhelper.queueBatchEnabled` remains alpha (disabled by default in `v0.166.0`), so `queue_size: 20` validates cleanly.
- Verified YAML parsing, Python AST parsing, and live execution of the `capture.py` handler, `curl` `/accept` toggle, and `shutil.copytree` queue-copy snippet in an isolated temporary directory (subsequently removed).
- Confirmed formatting compliance: no em dashes, all fenced code blocks include language tags, heading hierarchy is valid, no unclosed fences or unsupported generic tags, and both Mermaid flowcharts use valid syntax.
