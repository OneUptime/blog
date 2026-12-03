# Validation Summary: Convert Collector Queue Capacity Between Requests, Items, and Bytes

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector (`v0.166.0`)
- OpenTelemetry Collector `exporterhelper` sending queue (`requests`, `items`, and `bytes` sizers; in-memory queue; optional exporter batching)
- OpenTelemetry Collector `otlp_http` exporter and `otlp` HTTP receiver
- OpenTelemetry Collector internal telemetry (`otelconftelemetry` / Prometheus pull reader and `detailed` metrics)
- OpenTelemetry `pdata` (`v1.72.0`) OTLP protobuf/JSON log serialization
- Python 3 standard library (`http.server`, `urllib.request`)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/request/sizer.go - Verified `requests`, `items`, and `bytes` sizer types and `Sizeof` implementations.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queuebatch/logs.go - Verified `logsRequest.ItemsCount()` (`LogRecordCount()`) and `BytesSize()` (`plog.ProtoMarshaler.LogsSize()`).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/README.md - Verified `sending_queue`, `sending_queue.batch`, `retry_on_failure`, and `batch.sizer` inheritance documentation.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queuebatch/config.go - Verified `sending_queue.batch.sizer` inheritance from `sending_queue.sizer` during unmarshaling and validation rules.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queuebatch/queue_batch.go - Verified queue admission (`Offer`) executes before exporter batching/splitting (`Batcher.Consume`).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queuebatch/generated_config.go - Verified `sending_queue` config keys (`sizer`, `queue_size`, `num_consumers`, `wait_for_result`, `block_on_overflow`, `batch`).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/config/configoptional/optional.go - Verified `enabled: true` handling on `configoptional.Optional` (`sending_queue`).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queue/memory_queue.go - Verified capacity is charged on admission (`add`), held while exporting/retrying until `onDone` calls `freeCapacity`, and requests larger than `cap` fail immediately with `errSizeTooLarge` even when `block_on_overflow: true`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queue/obs_queue.go - Verified `MetricEnqueueSize` (`ItemsCount()`) and `MetricEnqueueSizeBytes` (`BytesSize()`) are recorded before `Queue.Offer` admission.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queue/exporter_obs_metrics.go - Verified `otelcol_exporter_enqueue_size` and `otelcol_exporter_enqueue_size_bytes` attribute sets include `exporter` without `data_type`, matching the post's guidance to measure one exporter and signal in isolation.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/metadata.yaml - Verified metric names (`otelcol_exporter_queue_size`, `otelcol_exporter_queue_capacity`, `otelcol_exporter_enqueue_failed_log_records`, `otelcol_exporter_enqueue_size`, `otelcol_exporter_enqueue_size_bytes`) and `detailed` telemetry level requirement for enqueue size histograms.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/metadata.yaml - Verified `otlp_http` is the canonical exporter type in `v0.166.0` (with `otlphttp` as deprecated alias).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/otlp.go - Verified `encoding: json`, HTTP 503 retry behavior, and HTTP 200 `{}` JSON partial-success handling.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/config/confighttp/compression.go - Verified `compressRoundTripper` buffers gzip payloads into `*bytes.Buffer` so `Content-Length` is sent to the lab backend.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/receiver/otlpreceiver/internal/errors/errors.go - Verified non-permanent `ErrQueueIsFull` maps to `codes.Unavailable` and HTTP 503 on the OTLP/HTTP receiver.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/factory.go - Verified `service.telemetry.metrics.readers[].pull.exporter.prometheus` configuration structure.
- https://github.com/open-telemetry/opentelemetry-go-contrib/blob/otelconf/v0.27.0/otelconf/v0.3.0/generated_config.go - Verified `host`, `port`, `without_type_suffix`, and `without_units` Prometheus reader config fields.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command.go - Verified `otelcol --version`, `otelcol validate --config`, and `otelcol --config` CLI commands.

## Issues Found
No technical issues found.

## Review Notes
- Verified every pinned `v0.166.0` GitHub source link and the author profile link return HTTP 200 and match the behavior described in the post.
- Executed a local Go verification program against `go.opentelemetry.io/collector/pdata@v1.72.0` (the `pdata` version pinned by Collector `v0.166.0`) and confirmed exact byte counts for the lab fixture: request 1 protobuf size = `48` bytes (gzipped JSON = `103` bytes), request 2 protobuf size = `340` bytes (gzipped JSON = `104` bytes), combined protobuf size = `388` bytes.
- Verified YAML syntax of `collector.yaml`, Python syntax of both scripts, Mermaid flowchart syntax, heading hierarchy, fenced code block language tags, and absence of em dashes or relative blog links.
- No edits to `README.md` were required.
