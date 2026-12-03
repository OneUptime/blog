# Validation Summary: Lowercase OTTL Attribute Keys Without Losing Colliding Fields

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (v0.166.0)
- OpenTelemetry Transformation Language (OTTL) & Transform Processor (`transformprocessor`)
- OpenTelemetry Collector CLI (`validate`, `print-config`), `confmap` dollar-sign escaping, OTLP/HTTP JSON receiver, and `fileexporter`
- Python 3 (OTLP/HTTP JSON verification probe)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#replace_all_patterns - Verified `replace_all_patterns` signature, optional converter function and `replacementFormat` arguments, `$$` escaping guidance, and `#replace_all_patterns` anchor.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_replace_all_patterns.go - Verified `"key"` mode rebuilds a new `pcommon.Map` via `value.MoveTo(updated.PutEmpty(...))` (preserving typed values without recursively renaming nested maps, overwriting on colliding keys in iteration order) and skips keys with `continue` when the converter helper returns an error.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_replace_pattern.go - Verified `applyOptReplaceFunction` order (regex `ExpandString` -> converter evaluation -> `applyReplaceFormat`) and single `%s` format-string validation.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_to_lower_case.go - Verified `ToLowerCase` factory name and single `ottl.StringGetter` argument.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_convert_case.go - Verified `ConvertCase` requires two arguments (`Target`, `ToCase`), incompatible with single-argument `FunctionGetter` usage.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_set.go - Verified `set(target, value)` editor semantics.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_len.go - Verified `Len` converter name and `pcommon.Map` support returning `int64`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/functions.go - Verified `FunctionGetter` parser accepts only an unparenthesized function name, rejecting partial application calls like `ConvertCase("lower")`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/internal/ctxutil/value.go - Verified `set(log.cache["candidate"], log.attributes)` deep-copies the `pcommon.Map` via `CopyTo`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/ottllog/log.go - Verified per-record `log.cache` lifecycle (cleared on `TransformContext.Close()`) and `log` context path prefixes.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/compare.go - Verified `nil == true` evaluates to `false` without error (safe under `error_mode: propagate`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md - Verified `transform` processor `error_mode: propagate`, `log_statements`, `context: log`, and `log.cache` usage.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/config.go - Verified `mapstructure` field names (`log_statements`, `statements`, `context`, `error_mode`) matching the `effective.json` lookup.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/32342 - Verified issue title (`OTTL: Support using ConvertCase with replace_* functions`) and closed-as-inactive (`NOT_PLANNED` via stale bot) status.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command_validate.go - Verified `validate --config=...` subcommand.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command_print.go - Verified `print-config --config=... --format=json` subcommand and JSON output behavior.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/confmap/resolver.go - Verified `escapeDollarSigns` converts `$$` to `$` on parsed string values after YAML decoding (YAML quoting does not disable expansion).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/config.go - Verified `service.telemetry.metrics.level: none` is valid without configuring metrics readers.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/receiver/otlpreceiver/README.md - Verified `receivers.otlp.protocols.http.endpoint` and default `/v1/logs` HTTP endpoint.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/README.md - Verified `exporters.file.path` and default newline-delimited OTLP JSON output format.
- https://opentelemetry.io/docs/specs/otlp/#json-protobuf-encoding - Verified OTLP JSON Protobuf encoding of `int64` (`intValue`) as decimal strings.
- https://oneuptime.com/blog/post/2026-12-01-preserve-dollar-signs-collector-config/view - Verified live HTTP 200 destination ("Preserve Dollar Signs in Collector Passwords and Relabel Rules").

## Issues Found
No technical issues found.

## Review Notes
- Every pinned `v0.166.0` GitHub source link, GitHub issue link, and OneUptime blog link returned HTTP 200 and matched the post's claims verbatim.
- All three YAML blocks parse cleanly, both Python snippets compile cleanly, and `probe.py` passes an end-to-end dry run against a local simulated OTLP/HTTP endpoint reproducing the configured OTTL pipeline.
- Formatting checks passed cleanly: zero em dashes, valid heading hierarchy (`#` followed by `##`), language tags on all 7 fenced code blocks, no unclosed fences, no HTML-like generics in code, and valid Mermaid syntax in both flowcharts.
