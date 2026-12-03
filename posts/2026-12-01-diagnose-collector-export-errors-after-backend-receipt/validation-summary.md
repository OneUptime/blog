# Validation Summary: Diagnose Collector Export Errors After the Backend Receives Data

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (v0.166.0)
- OTLP/HTTP (`otlp_http` exporter and `otlp` HTTP receiver)
- OpenTelemetry Protocol (OTLP) Specification (1.11.1)
- OpenTelemetry Collector internal telemetry (Prometheus pull reader via `otelconf` v0.3.0)
- Python (`http.server`, `urllib.request`)

## Sources Consulted
- https://opentelemetry.io/docs/specs/otlp/ - Verified OTLP 1.11.1 hop-by-hop acknowledgment scope, partial success HTTP 200 responses, `#duplicate-data` anchor and guidance, and `#retryable-response-codes` anchor (429, 502, 503, 504 retryable; HTTP 500 non-retryable).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/otlp.go - Verified `maxHTTPResponseReadBytes = 64 * 1024`, empty-body and `io.ErrUnexpectedEOF` handling in `readResponseBody`, exact `Content-Type` switch bypassing unknown content types in `logsPartialSuccessHandler`, `"error parsing json response"` message, and wrapping 2xx body read/parse errors in `consumererror.NewPermanent`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/internal/metadata/generated_status.go - Verified canonical `otlp_http` exporter type name (`otlphttp` deprecated alias) in v0.166.0.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/config.go - Verified `encoding: json`, `sending_queue`, `retry_on_failure`, and squashed `confighttp.ClientConfig` keys (`endpoint`, `compression: none`, `timeout`).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/retry_sender.go - Verified permanent errors immediately stop retries (`consumererror.IsPermanent(err)`).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/base_exporter.go - Verified sender wrapping order (`QueueSender` -> `obsReportSender` -> `RetrySender` -> `timeoutSender` -> exporter pusher).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/obs_report_sender.go - Verified outcome-level recording of `MetricSent` and `MetricSendFailure`, omission of zero-valued failure series (`if numFailedToSend > 0`), and `error.type="_OTHER"` / `error.permanent=true` attributes for non-gRPC-status permanent errors.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/metadata.yaml - Verified `exporter_sent_log_records`, `exporter_send_failed_log_records` (with `error.type` and `error.permanent` at detailed telemetry level), and `exporter_queue_size` metric definitions.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/receiver/otlpreceiver/internal/logs/otlp.go - Verified receiver calls `obsreport.EndLogsOp` (incrementing `otelcol_receiver_refused_log_records`) and maps errors via `errors.GetStatusFromError`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/receiver/otlpreceiver/internal/errors/errors.go - Verified non-gRPC permanent errors map to gRPC `codes.Internal` (code 13) and HTTP 500 (`http.StatusInternalServerError`).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/config/configoptional/optional.go - Verified `sending_queue` supports `enabled: true` and `enabled: false` via `configoptional.Optional`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/internal/migration/v0.3.0.go - Verified `service.telemetry.metrics.level: detailed` and `readers` Prometheus pull exporter configuration (`host`, `port`, `without_type_suffix`, `without_units` via `otelconf/v0.3.0`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/releases/tag/v0.166.0 - Verified Collector Contrib v0.166.0 release (published 2026-11-24).
- https://github.com/open-telemetry/opentelemetry-collector/issues/16389 - Verified open issue reporting HTTP/2 GOAWAY 2xx body read failure on Collector v0.160.0.
- https://github.com/open-telemetry/opentelemetry-collector/pull/16397 - Verified open PR proposing warning-and-success handling for unreadable 2xx response bodies.
- https://github.com/open-telemetry/opentelemetry-collector/pull/15389 - Verified merged PR that introduced `consumererror.NewPermanent` on 2xx body parsing failures to prevent duplicate retries.
- https://raw.githubusercontent.com/mermaid-js/mermaid/develop/packages/mermaid/src/diagrams/flowchart/parser/flow.jison - Verified Mermaid `flowchart TD` and `sequenceDiagram` syntax validity.

## Issues Found
No technical issues found.

## Review Notes
- Verified every configuration key in `collector.yaml` (`otlp` HTTP receiver, `otlp_http` exporter, `retry_on_failure`, `sending_queue`, `service.telemetry.metrics.readers` Prometheus pull config) against pinned v0.166.0 Go structs and YAML parsing.
- Tested all three Python scripts (`backend.py` in `good`, `bad-json`, and `drop-once` modes; `send.py` against HTTP 200 and HTTP 500 responses; and the identity verification snippet) locally in an isolated `/tmp` directory; all executed cleanly with expected results.
- Verified all 12 links (including OTLP spec anchors `#duplicate-data` and `#retryable-response-codes`), CLI commands (`otelcol-contrib --version`, `validate --config=collector.yaml`), metric names, error strings (`Permanent error: error parsing json response`), heading hierarchy, fenced code block language tags, absence of em dashes, and Mermaid syntax.
