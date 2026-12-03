# Validation Summary: Separate Collector Enqueue Failures from Retry Exhaustion

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector (`v0.166.0`, `otelcol` CLI, `exporterhelper`, `otlp_http` exporter, `otlp` receiver, `otelconftelemetry`)
- OpenTelemetry Protocol (OTLP/HTTP JSON, partial success, status error mapping)
- Prometheus metrics and PromQL
- Python (`http.server`, `urllib.request`)
- Mermaid flowcharts

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/base_exporter.go - Verified sender chain ordering (`QueueSender` -> `obsReportSender` -> `RetrySender` -> `timeoutSender` -> exporter pusher) and rejection logging.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/obs_report_sender.go - Verified `endOp` records `otelcol_exporter_sent_*` and `otelcol_exporter_send_failed_*` after `RetrySender` returns, plus `error.type` and `error.permanent` attribute extraction.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/retry_sender.go - Verified retry budget start (`time.Now().Add(rs.cfg.MaxElapsedTime)`), permanent error short-circuiting, next-backoff budget check, intermediate `Exporting failed. Will retry the request after interval.` logs, and terminal `no more retries left` error wrapping.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queue_sender.go - Verified terminal queue drop logging (`Exporting failed. Dropping data.` with `dropped_items`).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queue/obs_queue.go - Verified `obsQueue.Offer` increments `otelcol_exporter_enqueue_failed_*` whenever `Queue.Offer` returns any non-nil error (including downstream errors when `wait_for_result: true`).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queue/memory_queue.go - Verified `errSizeTooLarge`, `ErrQueueIsFull`, `block_on_overflow`, and `wait_for_result` blocking behavior.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queue/persistent_queue.go - Verified persistent queue admission errors and item deletion in `onDone` on non-shutdown terminal export errors.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/README.md - Verified `retry_on_failure` and `sending_queue` configuration keys and failure semantics.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/metadata.yaml - Verified exact exporter metric names (`otelcol_exporter_enqueue_failed_*`, `otelcol_exporter_send_failed_*`, `otelcol_exporter_sent_*`, `otelcol_exporter_queue_size`) and `detailed` telemetry level note for `error.type` and `error.permanent`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/otlp.go - Verified HTTP status retryability, `statusutil.NewStatusFromMsgAndHTTPCode` mapping, permanent wrapping for HTTP 400, and `logsPartialSuccessHandler` warning log returning `nil`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/metadata.yaml - Verified `otlp_http` is the canonical component type (`otlphttp` deprecated).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/internal/statusutil/helper.go - Verified HTTP 400 maps to `InvalidArgument` and HTTP 503 maps to `Unavailable`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/internal/metricviews/views.go - Verified `error.type` and `error.permanent` on `otelcol_exporter_send_failed_*` are preserved at `level: detailed` and excluded below `detailed`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/internal/migration/v0.3.0.go - Verified `service.telemetry.metrics.readers` Prometheus exporter defaults (`without_type_suffix`, `without_units`, `without_scope_info`).
- https://github.com/open-telemetry/opentelemetry-go-contrib/blob/otelconf/v0.27.0/otelconf/v0.3.0/generated_config.go - Verified exact YAML/mapstructure keys (`host`, `port`, `without_type_suffix`, `without_units`) under `readers[].pull.exporter.prometheus`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/receiver/otlpreceiver/internal/logs/otlp.go and https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/receiver/otlpreceiver/internal/errors/errors.go - Verified `otelcol_receiver_refused_log_records` and HTTP 503/400 status propagation upstream.
- https://opentelemetry.io/docs/specs/otlp/#partial-success-1 - Verified OTLP/HTTP partial success anchor, JSON fields, and prohibition against retrying populated `partial_success` responses.
- https://github.com/open-telemetry/opentelemetry-collector-releases/releases/tag/v0.166.0 - Verified official `otelcol` v0.166.0 release binary and executed the lab locally.

## Issues Found
No technical issues found.

## Review Notes
- Executed the verbatim `collector.yaml`, `backend.py`, and `send.py` from `README.md` against the official `otelcol` `0.166.0` binary: `otelcol validate --config collector.yaml` exited 0 with no warnings or errors.
- Verified all four table scenarios live (`503,503,200`, `503`, `400`, and `partial`), confirming exact counter values, `error_type` (`Unavailable`, `InvalidArgument`), `error_permanent` (`false`, `true`), terminal drop logs (`no more retries left` + `dropped_items`), and partial-success warning logs (`Partial success response` with `dropped_log_records: 1`).
- Verified both additional lab tests live: queue overflow with `queue_size: 1` returned HTTP 503 (`sending queue is full`) and incremented `otelcol_exporter_enqueue_failed_log_records` and `otelcol_receiver_refused_log_records` by 2 without reaching the backend; `wait_for_result: true` with HTTP 400 returned HTTP 400 upstream and incremented `otelcol_exporter_send_failed_log_records`, `otelcol_exporter_enqueue_failed_log_records`, and `otelcol_receiver_refused_log_records` by 3 each.
- Note that the PromQL query grouping by `error_type` and `error_permanent` relies on `service.telemetry.metrics.level: detailed` (as configured in the post's `collector.yaml`); at the default `normal` level those attributes are dropped by the Collector's default metric views.
- Verified all external links return HTTP 200 (including `#partial-success-1`), no relative internal blog links exist, no em dashes or non-ASCII characters appear, all code fences have language tags and close cleanly, heading hierarchy is valid, and both Mermaid diagrams are syntactically valid.
