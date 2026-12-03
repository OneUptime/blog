# Validation Summary: Bound Tenant Batch Cardinality in the OpenTelemetry Collector

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (v0.166.0)
- OpenTelemetry Collector Batch Processor (`batchprocessor`)
- OpenTelemetry Collector OTLP Receiver (`otlpreceiver`) and OTLP HTTP Exporter (`otlp_http`)
- OpenTelemetry Collector Headers Setter Extension (`headers_setter`)
- OpenTelemetry Collector Exporter Helper (`exporterhelper`)
- OpenTelemetry Collector Prometheus Telemetry Reader (`otelconftelemetry`)
- Python 3 (`http.server`, `urllib.request`)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/processor/batchprocessor/README.md - Verified `metadata_keys`, `metadata_cardinality_limit` default (1000) and lifetime semantics, `include_metadata: true`, `memory_limiter` ordering, and `otelcol_processor_batch_metadata_cardinality`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/processor/batchprocessor/config.go - Verified `Config` fields, distinct handling of empty vs. unset metadata, and case-insensitive duplicate key validation.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/processor/batchprocessor/factory.go - Verified `defaultMetadataCardinalityLimit = 1000`, `defaultSendBatchSize = 8192`, and `defaultTimeout = 200ms`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/processor/batchprocessor/batch_processor.go - Verified `errTooManyBatchers` permanent error message, `metadataLimit != 0` check (0 disables the bound), permanent slot retention without idle eviction, per-shard `newItem` buffered channels (`runtime.NumCPU()`), and whole-request addition before splitting via `send_batch_max_size`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/processor/batchprocessor/metadata.yaml - Verified `processor_batch_metadata_cardinality` telemetry definition and `otelcol_processor_batch_metadata_cardinality` metric naming with `processor` label.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/processor/batchprocessor/metrics.go - Verified `processor` attribute binding (`set.ID.String()`) for `otelcol_processor_batch_metadata_cardinality`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/README.md - Verified `sending_queue.batch.partition` options (`metadata_keys`, `cache_size`, `idle_timeout`, and LRU eviction behavior) as distinct from the batch processor's lifetime limit.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/metadata.yaml - Verified canonical component type `otlp_http` (replacing deprecated alias `otlphttp`) in v0.166.0.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/config.go - Verified `encoding: json`, `compression: none`, `auth.authenticator`, `timeout`, `retry_on_failure`, and `sending_queue` (`configoptional.Optional`).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/config/configoptional/optional.go - Verified `sending_queue.enabled: false` support for disabling `configoptional.Optional` sections.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/receiver/otlpreceiver/internal/errors/errors.go - Verified permanent errors without a gRPC status map to `codes.Internal` (code 13) and HTTP 500 in the OTLP/HTTP receiver.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/consumer/consumererror/permanent.go - Verified `Permanent error: ` prefix formatted on `consumererror.NewPermanent` errors.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/internal/migration/v0.3.0.go - Verified Prometheus pull reader configuration keys (`host`, `port`, `without_type_suffix`, `without_units`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/headerssetterextension/README.md - Verified `headers_setter` configuration (`action: upsert`, `key`, `from_context`) and interaction with `include_metadata: true` and batch processor `metadata_keys`.
- https://github.com/open-telemetry/opentelemetry-collector-releases/blob/v0.166.0/distributions/otelcol-contrib/manifest.yaml - Verified `otelcol-contrib` v0.166.0 bundles `batchprocessor`, `headerssetterextension`, `otlphttpexporter`, and `otlpreceiver` at v0.166.0.
- https://opentelemetry.io/docs/collector/architecture/#processors - Verified the `#processors` anchor exists and documents that reusing a processor name across pipelines creates independent instances with separate state.

## Issues Found
No technical issues found.

## Review Notes
- Verified all 9 external links return HTTP 200 and that the `#processors` anchor resolves on the Collector architecture page.
- Validated `collector.yaml` directly using the official `otelcol-contrib` v0.166.0 binary (`otelcol-contrib validate --config collector.yaml`), which passed with zero errors or deprecation warnings.
- Executed the full local fixture (`capture.py`, `otelcol-contrib` v0.166.0, `sender.py`, and the Prometheus metrics `curl` check) in an isolated scratch environment and confirmed every claimed output verbatim: `a1`, `b1`, `a2`, and `a-after-idle` returned HTTP 200; both `gamma` requests (`c1` and `c-after-idle`) returned HTTP 500 with `{"code":13,"message":"Permanent error: too many batcher metadata-value combinations"}`; captured batches isolated Acme and Beta records with zero Gamma arrivals; and `otelcol_processor_batch_metadata_cardinality{processor="batch/tenant"}` remained at `2` after flushing.
- Empirically confirmed both additional edge cases mentioned in the post: selecting `[x-tenant-id, x-region]` caused `(acme, us)` and `(acme, eu)` to consume both slots, and absent vs. empty `X-Tenant-ID` headers occupied separate slots.
- Verified capacity arithmetic (`200 * 512 * 2 KiB = 200 MiB`), Mermaid diagram syntax, fenced code language tags, heading hierarchy, and absence of em dashes or relative internal blog links.
