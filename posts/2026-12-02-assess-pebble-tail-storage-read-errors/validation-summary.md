# Validation Summary: Assess Partial Traces After Pebble Tail-Storage Read Errors

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (v0.166.0)
- `pebble_tail_storage` Extension (`pebbletailstorageextension`)
- Tail Sampling Processor (`tail_sampling` / `tailsamplingprocessor`)
- Pebble Storage Engine
- OpenTelemetry Collector File Exporter and Internal Prometheus Telemetry

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/tailstorage/pebbletailstorageextension/config.go - Verified `on_read_error` (`drop_trace`, `return_partial`), `directory`, `max_storage_size_mib`, and validation error for unsupported policy values.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/tailstorage/pebbletailstorageextension/factory.go - Verified `createDefaultConfig` defaults `OnReadError` to `drop_trace`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/tailstorage/pebbletailstorageextension/storage.go - Verified `Take`, `TakeMany`, `readTraceFromIter`, `resolveReadError`, range deletion before policy resolution, shared iterator behavior in `TakeMany`, warning log fields (`trace_id`, `on_read_error`, `resource_spans`), and startup database clearing.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/tailstorage/pebbletailstorageextension/extension.go - Verified per-trace operation counting for `Append`, `Take`, `TakeMany`, and `Delete` with `operation` and `outcome` labels.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/tailstorage/pebbletailstorageextension/metadata.yaml - Verified `alpha` stability status and metric definitions (`extension_pebble_tail_storage_operations`, `read_errors`, `read_error_trace_drops`, `read_error_partial_returns`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/tailstorage/pebbletailstorageextension/storage_read_error_policy_test.go - Verified upstream unit tests for `drop_trace`, `return_partial`, default policy, and post-take empty range consumption.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/tailstorage/pebbletailstorageextension/README.md#limitations - Verified documented limitations, restart data clearing, append failure behavior, `num_shards > 1` restriction, and `#limitations` anchor.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/processor.go - Verified `Failed to retrieve trace from tail storage` error log, `dropTrace` eviction on retrieval failure, skipping policy evaluation when `ResourceSpans().Len() == 0`, pre-read `SpanCount` accumulation, and failed-append handling.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/config.go - Verified `tail_storage`, `num_shards`, `sampling_strategy: trace-complete`, `decision_wait`, `decision_wait_after_root_received`, `drop_pending_traces_on_shutdown`, `status_code` policy configuration, and feature gate validation.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/metadata.yaml - Verified `processor.tailsamplingprocessor.tailstorageextension` alpha feature gate and `processor_tail_sampling_global_count_traces_sampled` metric.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/config.go - Verified `path` and `flush_interval` options for the `file` exporter.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/CHANGELOG.md#v120v01630 - Verified v0.163.0 changelog entry introducing `on_read_error` defaulting to `drop_trace` and confirmed the `#v120v01630` heading anchor.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49906 - Verified issue describing prior best-effort read behavior and requesting an operator choice.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/51648 - Verified merged PR implementing `on_read_error` (`drop_trace` and `return_partial`).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command.go - Verified Cobra flag parsing for `otelcol-contrib --feature-gates=... validate --config=...`.
- https://github.com/open-telemetry/opentelemetry-collector-releases/releases/tag/v0.166.0 - Executed official `otelcol-contrib` v0.166.0 binary locally in an isolated scratch directory to test `collector.yaml`, `probe.py`, and negative validation cases.
- https://oneuptime.com/blog/post/2026-08-25-tail-sampling-pebble-storage/view - Verified live destination of the referenced Pebble setup guide.

## Issues Found
- Relative internal blog link on line 261 (`(/blog/post/2026-08-25-tail-sampling-pebble-storage)`) was converted to the absolute URL `(https://oneuptime.com/blog/post/2026-08-25-tail-sampling-pebble-storage/view)` in `README.md` to comply with internal link formatting rules and verified to return HTTP 200.

## Review Notes
- Executed the exact `collector.yaml`, `otelcol-contrib` validation/startup commands, and `probe.py` from the post against the official `otelcol-contrib` v0.166.0 binary for both `on_read_error: drop_trace` and `on_read_error: return_partial`; both passed all assertions, exporting the three expected spans for traces 1 and 3 and reporting three successful `append` and three successful `take` operations with no read-error series emitted.
- Verified all three negative validation cases mentioned in the post against `otelcol-contrib` v0.166.0: missing `--feature-gates=+processor.tailsamplingprocessor.tailstorageextension`, `num_shards: 2`, and `on_read_error: retry` all fail validation with the expected errors.
- Confirmed all technical claims about Pebble tail-storage error-handling branches, shared iterator behavior in `TakeMany`, metric semantics, warning log fields, and tail-sampling processor handling match pinned Collector Contrib v0.166.0 source code.
- Confirmed markdown formatting: no em dashes, valid heading hierarchy, properly tagged and closed code fences, valid Mermaid diagrams, and all external URLs and heading anchors resolve cleanly.
