# Validation Summary: Migrate Collector Batching into Exporter Sending Queues

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector (v0.166.0)
- `otlp_http` Exporter (`otlphttpexporter`)
- Exporter Helper Sending Queue and Batching (`exporterhelper` / `queuebatch`)
- OpenTelemetry Collector Batch Processor (`batchprocessor`)
- OTLP/HTTP JSON Traces Protocol and Python `http.server` / `urllib.request`

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-releases/releases/tag/v0.166.0 - Verified v0.166.0 release availability and tested directly with the official `otelcol_0.166.0_darwin_arm64.tar.gz` binary (`otelcol --version`, `otelcol components`, `otelcol validate`, and live end-to-end runs).
- https://opentelemetry.io/blog/2026/collector-batching-migration/ - Verified official Collector batching migration guidance, `batch` processor deprecation, exporter-level `sending_queue.batch` defaults, and queue capacity considerations.
- https://opentelemetry.io/docs/collector/architecture/ - Verified pipeline architecture, shared exporter behavior across multiple pipelines, and per-pipeline processor instantiation.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/processor/batchprocessor/README.md - Verified `send_batch_size`, `send_batch_max_size`, `timeout` (including `0s`), `metadata_keys`, `metadata_cardinality_limit` (process-lifetime limit), and `#batching-and-client-metadata` anchor.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/processor/batchprocessor/config.go and https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/processor/batchprocessor/batch_processor.go - Verified batch processor validation rules and timer behavior.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/README.md - Verified `sending_queue` options, `#sending-queue-batch-settings` anchor, `batch` fields (`sizer`, `min_size`, `max_size`, `flush_timeout`, `partition.metadata_keys`, `partition.cache_size`, `partition.idle_timeout`), and persistent `storage` behavior.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queuebatch/config.go - Verified sizer inheritance from `sending_queue.sizer` to `batch.sizer`, rejection of `requests` sizer for batching, `min_size <= queue_size` check when sizers match, and `wait_for_result: true` incompatibility with persistent `storage`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queuebatch/generated_config.go - Verified `flush_timeout > 0`, `min_size >= 0`, `max_size >= 0`, `cache_size > 0`, `idle_timeout > 0`, and default `BatchConfig` / `PartitionConfig` values.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queuebatch/multi_batcher.go and https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queuebatch/partition_batcher.go - Verified LRU cache eviction flushing behavior and immediate flush behavior when `min_size: 0`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/base_exporter.go - Verified execution pipeline order (sending queue -> batcher -> retry and export) matches both Mermaid diagrams.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/config/configoptional/optional.go - Verified `configoptional.Optional` handling of `batch: {}` and `batch: {enabled: true}`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/README.md and https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/config.go - Verified `otlp_http` canonical component type name (replacing deprecated `otlphttp`), `encoding: json`, and `compression: none`.

## Issues Found
No technical issues found.

## Review Notes
- Ran live validation and end-to-end tests against the official OpenTelemetry Collector v0.166.0 binary (`otelcol`).
- Verified `collector.yaml`, `batch: {}`, `batch: {enabled: true}`, `partition.metadata_keys`/`partition.cache_size`, zero-wait (`min_size: 0`, `max_size: 6`, `flush_timeout: 500ms`), and the comparison `processors.batch` configuration all pass `otelcol validate`.
- Confirmed expected validation failures for `sending_queue.sizer: requests` without an explicit `batch.sizer`, `flush_timeout: 0s`, and `queue_size < min_size` when queue and batch sizers match.
- Executed the exact Python sink and sender scripts against `otelcol` v0.166.0 for `n = 1`, `4`, and `13` spans: observed `1` (after ~500 ms), `4` (immediate), and `6`, `6`, `1` (two immediate exports followed by remainder after ~500 ms) for exporter batching, and immediate `1`, `4`, and `6`, `6`, `1` splits for the `min_size: 0` zero-wait configuration. Also confirmed `batch: {}` enables the default 200 ms flush timer at runtime.
- Minor behavioral nuance noted during live comparison: for an isolated 1-item probe on an idle collector, the legacy `batch` processor flushes on its existing periodic timer tick (up to 500 ms depending on timer phase), whereas `sending_queue.batch` resets its timer when the first item enters the empty batch (~500 ms from arrival). The post already caveats that exact delivery timestamps are not guaranteed across scheduling differences.
- All 11 external links return HTTP 200 and referenced GitHub markdown section anchors match exact headings in v0.166.0. Markdown formatting, code fence language tags, heading hierarchy, Python syntax, YAML configs, and Mermaid diagrams are all valid with no em dashes or prohibited generic patterns.
