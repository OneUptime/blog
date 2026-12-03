# Validation Summary: Choose Fixed Policies or Alpha Adaptive Tail Sampling

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (v0.166.0)
- `tail_sampling` processor (`processor/tailsamplingprocessor`)
- `adaptive_tail_sampling` processor (`processor/adaptivetailsamplingprocessor`)
- `file` exporter (`exporter/fileexporter`)
- OpenTelemetry Transformation Language (OTTL)
- W3C TraceState OpenTelemetry probability sampling (`ot=rv` / `ot=th`)
- Python 3 (local OTLP/HTTP verification probe)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/metadata.yaml - Verified `tail_sampling` beta stability, Contrib distribution membership, and the alpha `processor.tailsamplingprocessor.usetracestate` feature gate.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/metadata.yaml - Verified `adaptive_tail_sampling` alpha stability and Contrib distribution membership.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/CHANGELOG.md#v120v01630 - Verified the heading anchor (`#v120v01630`), promotion to alpha and inclusion in Contrib in v0.163.0 (#49311), and rename from `dynamic_sampling` in v0.160.0 (#50367).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49311 - Verified the alpha tracking issue is closed.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/config.go - Verified `sampling_strategy: trace-complete`, `decision_wait`, `decision_wait_after_root_received`, `drop_pending_traces_on_shutdown`, `num_traces`, `sample_on_first_match`, and `and`/`boolean_attribute`/`probabilistic`/`always_sample` policy schemas.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/processor.go - Verified OR composition across ordinary keep policies, drop precedence, and `sample_on_first_match` short-circuiting only on `Sampled` (not `NotSampled`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/pkg/samplingpolicy/samplingpolicy.go - Verified `ThresholdEvaluator` contract exists in v0.166.0.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/README.md#tracestate-handling - Verified `#tracestate-handling` anchor and `usetracestate` threshold-rewriting behavior.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/probabilistic.go - Verified legacy FNV-1a trace-ID hash behavior when `usetracestate` is disabled.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/config.go - Verified `trace_timeout`, `decision_delay`, `num_traces`, `rules`, `probabilistic`, `always_sample`, `adaptive_percentage`, `adaptive_throughput`, `goal_throughput`, `goal_percentage` (span-volume semantics), `initial_sampling_percentage`, `fingerprint_attributes`, `max_keys` (default 500, explicit 0 unlimited), `adjustment_interval`, and `fleet_tracker`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/processor.go#L1032 - Verified line anchor `#L1032` (`evaluate`), first-match routing, final keep/drop decision, `ot=th` calculation, and stamped `otelcol.processor.adaptive_tail_sampling.rule` / `trigger` attributes.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/internal/sampler/sampler.go - Verified sampler wrappers, `Deterministic` 25% -> rate 4 mapping, and differing EMA vs windowed `max_keys` overflow behavior.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/README.md#samplers - Verified `#samplers` and `#how-it-works` anchors, EMA vs windowed overflow behavior, lifecycle triggers, and that its relationship section still states `tail_sampling` cannot emit thresholds.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/adaptivetailsamplingprocessor/fleettracker.go - Verified `SubscribeMemberCount` contract, integer division `max(r.goalThroughput/count, 1)`, and that only member count is shared.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/sampling/threshold.go and https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/sampling/probability.go - Verified 25% probability encodes to `th:c` (`0xc0000000000000`) and `ShouldSample` evaluates `th <= rv`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/config.go and https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/factory.go - Verified `file` exporter defaults to `append: false` (opens with `os.O_TRUNC` on startup when `rotation` is unset) and `flush_interval`.
- https://opentelemetry.io/docs/collector/distributions/ - Verified live documentation link on Collector distributions.
- https://github.com/open-telemetry/opentelemetry-collector-releases/releases/tag/v0.166.0 - Executed official `otelcol-contrib` v0.166.0 binary locally to validate configs and run `probe.py`.

## Issues Found
- **Imprecise `file` exporter append claim (line 50)**: The post stated *"Use a fresh disposable directory for each run; the file exporter can otherwise append old results."* In Collector Contrib 0.166.0 (`exporter/fileexporter/config.go` and `factory.go`), `append` defaults to `false` and `rotation` is unset, so restarting the Collector in the same directory truncates existing output files on startup (`os.O_TRUNC`) rather than appending across restarts; appending occurs when sending repeated probes to the same running Collector (or when `append: true` / `rotation` is configured). Updated line 50 in `README.md` to accurately explain that a fresh directory and restarted Collector avoid mixing results because the file exporter truncates on startup by default but appends to open files during a live session.

## Review Notes
- End-to-end verification was executed against the official `otelcol-contrib` v0.166.0 binary:
  - `otelcol-contrib --version` reported `0.166.0` and `otelcol-contrib components` listed both `tail_sampling` and `adaptive_tail_sampling`.
  - `otelcol-contrib validate --config=collector.yaml` exited 0 for the base configuration, the `sample_on_first_match: true` variant, and the configuration with the `adaptive_throughput` sampler snippet substituted into the first rule.
  - Running `probe.py` against the live Collector produced `fixed verified spans: 8` and `routed verified spans: 6` for both `sample_on_first_match: false` and `sample_on_first_match: true`, matching all assertions on IDs, parents, timestamps, typed attributes, W3C TraceState (`th:c` / `th:0`), and `otelcol.processor.adaptive_tail_sampling.rule` / `trigger` attributes.
- Verified all 16 external URLs and GitHub fragment/line anchors return HTTP 200 and point to the exact referenced headings or code lines.
- Verified formatting compliance: front matter preserved unchanged, no em dashes, all 7 fenced code blocks have language tags and are properly closed, valid heading hierarchy (`#` followed by `##`), no `<S>`/`<B>`/`<I>`/`<U>` generics in code, and valid Mermaid diagrams.
