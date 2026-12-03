# Validation Summary: Diagnose a Stalled Collector Queue When Health Checks Pass

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector / Collector Contrib (v0.166.0)
- `exporterhelper` sending queue (`memoryQueue`, `persistentQueue`, `obsQueue`, `retrySender`, `obsReportSender`)
- `health_check` extension (`extension.healthcheck.useComponentStatus` feature gate)
- `pprof` extension (`net/http/pprof` goroutine profiles)
- Collector internal telemetry Prometheus pull reader (`otelconftelemetry` / `otelconf/v0.3.0`)
- Bash / `curl` diagnostic collection scripting

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/healthcheckextension/README.md - Verified legacy Ready/NotReady default behavior, `extension.healthcheck.useComponentStatus` feature gate (disabled by default), `check_collector_pipeline` warning, and default endpoint/path configuration.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/healthcheckextension/healthcheckextension.go - Verified extension HTTP handler and JSON response format on `/` by default.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/pprofextension/README.md - Verified `pprof` extension type, default `endpoint` (`localhost:1777`), and Go `net/http/pprof` exposure.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/README.md - Verified `sending_queue` options (`block_on_overflow`, `wait_for_result`, `num_consumers`, `queue_size`, `sizer`, persistent queue `storage`) and `retry_on_failure` configuration.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queue/memory_queue.go - Verified capacity stays charged while requests are in flight until `onDone()`, `block_on_overflow` wait behavior, `wait_for_result` error return path, and mutex-protected `Size()`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queue/obs_queue.go - Verified `obsQueue.Offer` increments `MetricEnqueueFailure` whenever `Queue.Offer` returns an error (including downstream export errors when `wait_for_result: true`).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/base_exporter.go - Verified sender wrapping order (`timeoutSender` -> `retrySender` -> `obsReportSender` -> `QueueSender`), placing observation outside retry handling.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/obs_report_sender.go - Verified `obsReportSender.endOp` records `MetricSent` and `MetricSendFailure` once after the inner `retrySender.Send` returns.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/retry_sender.go - Verified `retrySender.Send` method signature, exponential backoff loop, and per-retry info logging.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queue/exporter_obs_metrics.go - Verified `exporter` label on all exporter metrics and `data_type` label on queue gauges (`otelcol_exporter_queue_size`, `otelcol_exporter_queue_capacity`).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/metadata/generated_telemetry.go - Verified exact metric instrument names (`otelcol_exporter_queue_size`, `otelcol_exporter_queue_capacity`, `otelcol_exporter_sent_log_records`, `otelcol_exporter_send_failed_log_records`, `otelcol_exporter_enqueue_failed_log_records`).
- https://opentelemetry.io/docs/collector/internal-telemetry/ - Verified `service.telemetry.metrics.level`, `readers[].pull.exporter.prometheus` structure, and `without_type_suffix` / `without_units` behavior.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/factory.go - Verified `otelconf/v0.3.0` Prometheus reader config keys (`host`, `port`, `without_type_suffix`, `without_units`) in v0.166.0.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command_validate.go - Verified `validate` subcommand and `--config` / `--version` CLI flags.
- https://github.com/open-telemetry/opentelemetry-collector/issues/15700 - Verified historical v0.157.0 sending queue deadlock report with `block_on_overflow: true`, responsive health endpoint, and blocked `Size()` / queue operations.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/CHANGELOG.md - Verified Issue #15700 was fixed in `v1.69.0/v0.163.0` (and confirmed the updated `cond.Signal` lock-release fix in `v0.166.0` `exporter/exporterhelper/internal/queue/cond.go`).

## Issues Found
No technical issues found.

## Review Notes
- Every external URL (all 10 pinned GitHub/OpenTelemetry references plus the author profile link) resolved with HTTP 200 and matched the exact claims in the post.
- All configuration keys in the YAML fragment parsed cleanly and matched OpenTelemetry Collector Contrib v0.166.0 schemas (`health_check`, `pprof`, and `service.telemetry.metrics.readers` Prometheus pull exporter via `otelconf/v0.3.0`).
- Both Bash code blocks passed syntax checking (`bash -n`), and both Mermaid diagrams (`flowchart LR` and `flowchart TD`) use valid syntax without unquoted special characters.
- Formatting checks confirmed zero em dashes, proper heading hierarchy, language tags on all fenced code blocks, balanced fences, and no broken or relative links.
- No edits to `README.md` were required.
