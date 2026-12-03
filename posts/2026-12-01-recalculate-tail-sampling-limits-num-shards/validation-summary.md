# Validation Summary: Recalculate Tail-Sampling Rate and Cache Limits with num_shards

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (`v0.166.0`)
- OpenTelemetry Collector Core (`v0.166.0`)
- Tail Sampling Processor (`processor/tailsamplingprocessor`, `num_shards`)
- File Exporter (`exporter/fileexporter`)
- OTLP/HTTP JSON traces ingestion and Python 3 verification scripts

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/CHANGELOG.md#v01590 - Verified `num_shards` shipped in `v0.159.0` via PR #48699 and checked release notes through `v0.166.0`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/48699 - Verified merged sharding PR title and destination.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/sharded_processor.go - Verified per-shard division formulas (`num_traces`, `expected_new_traces_per_sec`, decision caches, top-level/composite/and/not/drop policy rates), `divideRate` minimum of 1 and preservation of `0`, `burst_capacity` pinning to `2x` original rate before division in `divideSharedPolicyRates`, `splitmix64` hash in `traceIDToShard`, `MutatesData: true` capability, and `shardShared.tracesOnMemory` at lines 37-44.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/sharded_processor_test.go - Verified `TestShardedProcessorDisabledDecisionCacheStaysDisabled`, `TestDividePolicyRates` (lines 99-169), and `TestShardedProcessorMinNumTraces`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/config.go - Verified `Config` and policy struct tags, `sampling_strategy` values, `maxNumShards = 256`, and `Config.Validate()` restrictions at lines 404-413.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/processor.go - Verified `waitForSpace` overflow eviction at line 628, `drop_pending_traces_on_shutdown`, `processCachedTrace`, `splitResourceSpansByTrace`/`moveSingleTrace` arrival ordering, and `getSharedPolicyEvaluator` default burst behavior.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/rate_limiting.go - Verified token-bucket span charging via `golang.org/x/time/rate` `AllowN`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/bytes_limiting.go - Verified token-bucket byte charging using `ProtoMarshaler.TracesSize()`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/README.md - Verified `#late-arriving-spans` and `#scaling-collectors-with-the-tail-sampling-processor` section anchors, policy decision flow, and `num_shards` documentation.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/documentation.md - Verified exact emitted gauge metric name `otelcol_processor_tail_sampling_sampling_traces_on_memory`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/config.go - Verified `path`, `flush_interval`, and default JSON-lines format.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/config.go - Verified `service.telemetry.metrics.level: none` validation rules in Collector `v0.166.0`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command.go - Verified `--version`, `validate --config=...`, and `--config=...` CLI flags.

## Issues Found
- **Inaccurate source line anchor and shorthand metric name in deployment notes (`README.md` line 240):** The text referred to the gauge as `traces_on_memory` (from an inline Go comment) and linked `sharded_processor.go#L31`, which points to `shardedProcessor.shards` instead of the shared counter. Updated the metric name to the exact emitted gauge `otelcol_processor_tail_sampling_sampling_traces_on_memory` and updated the anchor to `sharded_processor.go#L37-L44` (`shardShared.tracesOnMemory`).
- **Mid-function test anchor and attribution for burst pinning (`README.md` line 37):** The link `sharded_processor_test.go#L110` landed mid-struct inside `TestDividePolicyRates` (skipping the function declaration and `RateLimitingCfg` case), and `TestDividePolicyRates` explicitly asserts unset-burst pinning on `BytesLimitingCfg` and explicit-burst preservation on `RateLimitingCfg` while `divideSharedPolicyRates` implements pinning for both. Updated the sentence to cite `divideSharedPolicyRates` (`sharded_processor.go#L132-L147`) alongside `TestDividePolicyRates` (`sharded_processor_test.go#L99-L169`).

## Review Notes
- All division table calculations, rounding edge cases (`max(1, floor(value / shards))` vs floor-only for `expected_new_traces_per_sec`, disabled cache `0` preservation), and burst-capacity totals (2,006 single-shard vs 8,024 combined across four shards) match `v0.166.0` source code exactly.
- Cross-checked the Python `shard(trace_id)` function in `send.py` against a compiled Go test of `traceIDToShard` across 100 trace IDs with zero mismatches, and verified both `send.py` and `verify.py` end-to-end against a mock local OTLP/HTTP receiver.
- Verified all URLs return HTTP 200, all Markdown anchors match GitHub headings/lines, and all formatting checks pass (no em dashes, valid heading hierarchy, language tags on all fenced code blocks, no unclosed fences, no invalid generics, valid Mermaid flowcharts).
