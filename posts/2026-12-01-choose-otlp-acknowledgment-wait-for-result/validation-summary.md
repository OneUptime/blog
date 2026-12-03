# Validation Summary: Choose OTLP Acknowledgment Timing with wait_for_result

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector (v0.166.0)
- OTLP/HTTP (`otlp` receiver and `otlp_http` exporter)
- Exporter Helper (`sending_queue`, `wait_for_result`, `block_on_overflow`, `retry_on_failure`)
- OpenTelemetry Collector `batch` processor
- Python 3 (`http.server`) and `curl`

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/README.md - Verified `sending_queue` options (`enabled`, `wait_for_result`, `block_on_overflow`, `sizer`, `queue_size`, `num_consumers`, `storage`), `retry_on_failure` options (`enabled`, `max_elapsed_time`), and `timeout` semantics in v0.166.0.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queuebatch/config.go - Verified validation error when combining persistent queue `storage` with `wait_for_result: true` and verified `queuebatch` config fields.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queue/memory_queue.go - Verified `waitForResult` vs `blockOnOverflow` behavior, `errSizeTooLarge` check before blocking, queued request abandonment on caller cancellation, waiting on `done.ch` once dequeued by a consumer, and `context.WithoutCancel` detachment when `wait_for_result` is `false`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/retry_sender.go - Verified permanent error short-circuiting (`consumererror.IsPermanent`), backoff scheduling, and `max_elapsed_time` behavior.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/otlp.go - Verified `otlp_http` exporter canonical component name, retryable status code classification (503 retryable, 400 permanent), HTTP-to-gRPC status conversion, and partial-success handling (warning log, returning `nil` without propagating rejection counts upstream).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/README.md - Verified `otlp_http` exporter configuration keys (`endpoint`, `encoding`, `compression`, `timeout`, `retry_on_failure`, `sending_queue`).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/receiver/otlpreceiver/otlphttp.go - Verified OTLP/HTTP receiver error-to-HTTP-status mapping and response marshaling.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/processor/batchprocessor/batch_processor.go - Verified that the `batch` processor enqueues records onto an internal channel and returns `nil` before flushing asynchronously downstream.
- https://opentelemetry.io/docs/specs/otlp/#partial-success-1 - Verified that the `#partial-success-1` anchor targets OTLP/HTTP Partial Success and specifies that clients MUST NOT retry populated `partial_success` responses.
- https://github.com/open-telemetry/opentelemetry-collector-releases/releases/tag/v0.166.0 - Verified official `otelcol` v0.166.0 release binary and CLI commands (`otelcol --version`, `otelcol validate --config`, `otelcol --config`).

## Issues Found
No technical issues found.

## Review Notes
- Verified every pinned v0.166.0 GitHub URL and the OTLP specification URL (including the `#partial-success-1` anchor) return HTTP 200 and match the claimed implementation details.
- Validated the YAML configurations and reproduced all six direct-pipeline test cases (200/503/400/partial-success across `wait_for_result` settings) plus the `batch` processor scenario live against the official `otelcol` v0.166.0 binary using the post's exact YAML, Python backend, and `curl` command; all observed HTTP status codes, timings, and logs matched the post's results table and narrative.
- Checked formatting rules: no em dashes, all fenced code blocks carry valid language tags and are properly closed, valid heading hierarchy, both Mermaid flowcharts use valid syntax, and no relative internal blog links exist.
