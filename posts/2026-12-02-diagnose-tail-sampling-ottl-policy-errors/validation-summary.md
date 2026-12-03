# Validation Summary: Diagnose Tail-Sampling OTTL Errors Separately from Nonmatches

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (v0.166.0)
- Tail Sampling Processor (`tail_sampling`)
- OpenTelemetry Transformation Language (OTTL)
- OTLP/HTTP Receiver & File Exporter
- Prometheus Internal Telemetry Exporter (`service.telemetry.metrics`)
- Python 3 (`urllib.request`, `json`, `re`)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_double.go - Verified `Double` OTTL converter uses `ottl.FloatLikeGetter[K]`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/expression.go - Verified `StandardFloatLikeGetter.Get` parses string inputs with `strconv.ParseFloat` and returns a conversion error on invalid strings such as `"bad"`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_is_string.go - Verified `IsString` checks only string type membership rather than numeric string validity.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/parser.go#L578 - Verified `ConditionSequence.Eval` line anchor and exact behavior of `propagate`, `ignore` (`Warn("failed to eval condition")`), `silent`, and debug-level `condition evaluation result` logging with `TransformContext`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/processor.go#L903 - Verified `makeDecision` line anchor, error recording (`evaluateErrorCount++`, debug `"Sampling policy error"`), skipping `addDecision` votes while still incrementing execution count/time, `componentID.policyName` label formatting (`diagnose.score`, `diagnose.backup`), drop-policy precedence, and startup error string `failed to create policy evaluator for %q`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/config.go - Verified `sampling_strategy: trace-complete`, `decision_wait`, `decision_wait_after_root_received`, `drop_pending_traces_on_shutdown`, `num_traces`, `sample_on_first_match`, `ottl_condition`, `boolean_attribute`, and that `Config.Validate()` does not parse OTTL policy expressions.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/ottl.go - Verified `ottlConditionFilter.Evaluate` stops at the first matching span or propagated error.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/metadata.yaml - Verified metric definitions and attributes, including that `processor_tail_sampling_sampling_policy_evaluation_error` has no `policy` label while execution count and per-policy trace count include `policy`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/metadata/generated_telemetry.go - Verified `otelcol_processor_tail_sampling_*` metric names.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/config.go - Verified `file` exporter `path` and `flush_interval` options.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md - Verified `transform` processor `error_mode: propagate` payload-dropping behavior contrasted in the guide.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/internal/migration/v0.3.0.go - Verified `service.telemetry.metrics.readers` Prometheus pull exporter fields (`host`, `port`, `without_type_suffix`, `without_units`) and `level: detailed`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command_validate.go - Verified `otelcol-contrib validate --config=...` CLI behavior.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/receiver/otlpreceiver/otlphttp.go - Verified OTLP/HTTP `/v1/traces` JSON request/response handling.
- https://github.com/open-telemetry/opentelemetry-collector-releases/releases/tag/v0.166.0 - Executed the exact `collector.yaml` and `probe.py` snippets live against the official `otelcol-contrib` 0.166.0 binary.

## Issues Found
No technical issues found.

## Review Notes
- Executed `otelcol-contrib` 0.166.0 live with the exact `collector.yaml` and `probe.py` from the post across all three modes (`propagate`, `ignore`, `silent`) in fresh directories:
  - `propagate`: kept trace IDs `[1, 4]` (2 spans), `sampling_policy_evaluation_error=3`, `sampling_policy_execution_count{policy="diagnose.score"}=5`, `count_traces_sampled{policy="diagnose.score"}=2`, 3 debug `Sampling policy error` logs, 5 debug `condition evaluation result` logs.
  - `ignore`: kept trace IDs `[1, 4, 5]` (4 spans), `sampling_policy_evaluation_error=0`, `sampling_policy_execution_count{policy="diagnose.score"}=5`, `count_traces_sampled{policy="diagnose.score"}=5`, 3 warn `failed to eval condition` logs, 6 debug `condition evaluation result` logs.
  - `silent`: kept trace IDs `[1, 4, 5]` (4 spans), `sampling_policy_evaluation_error=0`, `sampling_policy_execution_count{policy="diagnose.score"}=5`, `count_traces_sampled{policy="diagnose.score"}=5`, 0 warn/error logs, 6 debug `condition evaluation result` logs containing full `TransformContext`.
- Confirmed malformed condition `Double(` passes `otelcol-contrib validate --config=collector.yaml` (exit code 0) and fails startup (exit code 1) with `failed to create policy evaluator for "score"`.
- Verified all 7 URLs in the post return HTTP 200 and that both GitHub line anchors (`#L903`, `#L578`) point to the exact functions documented.
- Verified formatting compliance: zero em dashes, all code fences closed and tagged with languages, valid heading hierarchy, valid Mermaid flowchart syntax, no `<S>`/`<B>`/`<I>`/`<U>` generics.
