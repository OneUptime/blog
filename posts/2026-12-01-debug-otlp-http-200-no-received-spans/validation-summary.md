# Validation Summary: Debug OTLP HTTP 200 Responses with No Received Spans

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Protocol (OTLP/HTTP JSON)
- OpenTelemetry Collector Contrib 0.166.0 (`otlpreceiver`, `fileexporter`, `otelconftelemetry`)
- OpenTelemetry Protobuf definitions (`v1.11.1`)
- Prometheus internal telemetry scraping (`service.telemetry.metrics.readers`)
- Python 3 standard library (`urllib.request`, `json`, `secrets`, `pathlib`)

## Sources Consulted
- https://opentelemetry.io/docs/specs/otlp/#full-success-1 - Verified OTLP/HTTP full-success rules, including the recommendation to return HTTP 200 for empty requests and the requirement to leave `partial_success` unset on full success, as well as the `#full-success-1` anchor.
- https://opentelemetry.io/docs/specs/otlp/#json-protobuf-encoding - Verified OTLP/JSON encoding rules requiring receivers to ignore unknown JSON fields and confirming hex encoding for `traceId`/`spanId` and integer enum values, as well as the `#json-protobuf-encoding` anchor.
- https://github.com/open-telemetry/opentelemetry-proto/blob/v1.11.1/opentelemetry/proto/collector/trace/v1/trace_service.proto - Verified `ExportTraceServiceResponse` and `ExportTracePartialSuccess` comments confirming an empty `partial_success` message is equivalent to full success and that no received-span count field exists.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/pdata/internal/generated_proto_exporttraceservicerequest.go - Verified `ExportTraceServiceRequest.UnmarshalJSON` accepts `resourceSpans`/`resource_spans` and skips unknown fields via `HandleUnknownField`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/pdata/internal/generated_proto_exporttraceserviceresponse.go - Verified `ExportTraceServiceResponse.MarshalJSON` emits `{"partialSuccess":{}}` even when `PartialSuccess` has zero `RejectedSpans` and an empty `ErrorMessage`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/receiver/otlpreceiver/internal/trace/otlp.go - Verified `Receiver.Export` returns early without invoking `obsreport` or `nextConsumer.ConsumeTraces` when `td.SpanCount() == 0`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/receiver/otlpreceiver/internal/metrics/otlp.go - Verified the metrics receiver similarly returns early when `md.DataPointCount() == 0` for the wrong-signal `/v1/metrics` probe.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/receiver/otlpreceiver/otlphttp.go - Verified HTTP decoding errors return HTTP 400 before invoking `tracesReceiver.Export`, leaving `otelcol_receiver_refused_spans` unchanged, and verified `statusutil` maps HTTP 400 to gRPC status code 3 (`InvalidArgument`).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/internal/migration/v0.3.0.go - Verified `applyPrometheusDefaults` applies `WithoutScopeInfo: true`, `WithoutUnits: true`, and `WithoutTypeSuffix: true` for configured Prometheus readers, explaining the raw `otelcol_receiver_accepted_spans` and `otelcol_receiver_refused_spans` series names without `_total` suffixes.
- https://opentelemetry.io/docs/collector/internal-telemetry/#configure-internal-metrics - Verified the `service.telemetry.metrics.readers` Prometheus pull exporter schema, `without_type_suffix` default behavior, and the `#configure-internal-metrics` anchor.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/README.md - Verified `fileexporter` configuration options (`path`, `format: json`, `flush_interval`), default truncation on startup (`append: false`), and newline-delimited OTLP JSON output.
- https://github.com/open-telemetry/opentelemetry-collector/discussions/12913 - Verified the upstream discussion reported Collector `0.123.1` returning HTTP 200 `{"partialSuccess":{}}` with no output from the `debug` exporter at `DEBUG` log level.
- https://github.com/open-telemetry/opentelemetry-collector-releases/releases/download/v0.166.0/otelcol-contrib_0.166.0_darwin_arm64.tar.gz - Ran the exact `collector.yaml`, `otelcol-contrib validate`, `probe.py`, and verification script locally against Collector Contrib `0.166.0`.

## Issues Found
No technical issues found.

## Review Notes
- Executed the verbatim `collector.yaml`, `probe.py`, and verification Python script against `otelcol-contrib` `0.166.0` in an isolated scratch directory (`/tmp/val-2026-12-01-debug-otlp-http-200-no-received-spans`, cleaned up afterward). Every command, HTTP status code, JSON response body (`{"partialSuccess":{}}`, HTTP 400 with `"code":3`, HTTP 404 plain text), Prometheus counter series (`otelcol_receiver_accepted_spans{receiver="otlp/probe",transport="http"} 1` and `otelcol_receiver_refused_spans{receiver="otlp/probe",transport="http"} 0`), and `received.jsonl` span verification matched the article verbatim.
- Confirmed `otelcol-contrib validate --config=collector.yaml` exited 0 and `otelcol-contrib --config=collector.yaml` started and shut down cleanly with no deprecation warnings.
- Verified all 12 links (including both internal OneUptime blog post links in absolute `/view` form and all fragment anchors) return HTTP 200 and point to accurate targets.
- Verified markdown formatting: no em dashes, valid heading hierarchy, all 9 code fences have language tags and are properly closed, no `<S>`/`<B>`/`<I>`/`<U>` generics, and both Mermaid flowcharts use valid syntax.
