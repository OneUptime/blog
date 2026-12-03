# Validation Summary: Audit OTTL set Statements After Nil Values Stop Being Ignored

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (v0.166.0)
- OpenTelemetry Transformation Language (OTTL) (`set`, `delete_key`, `IsString`, `Coalesce`)
- Transform Processor (`transformprocessor`)
- OTLP/HTTP Receiver (`otlpreceiver`) & File Exporter (`fileexporter`)
- Python 3 (standard library regression test harness)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/CHANGELOG.md - Verified the `ottl.set.allowNil` feature gate lifecycle: introduced in `v0.159.0` (#48714), promoted to beta/default-on in `v0.161.0` (#49741), promoted to stable in `v1.1.0/v0.162.0` (#49741), and removed in `v1.3.0/v0.164.0` (#48714).
- https://opentelemetry.io/blog/2026/ottl-v1/ - Verified the OTTL v1 announcement notes `v0.164.0` removes the `ottl.set.allowNil` gate and advises removing obsolete gates before upgrading.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_set.go - Verified `set` evaluates `value.Get`, returns source lookup errors before assignment, and passes `nil` directly to `target.Set`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/internal/ctxutil/value.go - Verified `SetValue` turns `nil` into `pcommon.NewValueEmpty()`, `SetIndexableValue` creates missing map keys, and `getIndexableValue` returns `nil, nil` on missing map keys while raising an error when indexing non-map/non-slice types (such as booleans).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/internal/ctxutil/map.go - Verified `SetMapValue` uses `m.GetOrPutEmpty`, `SetMap` clears a `pcommon.Map` via `target.FromRaw(nil)` when assigned `nil`, and `GetMapValue` returns `nil, nil` for missing keys.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/internal/ctxutil/typecheck.go - Verified `ExpectType[T]` returns `ErrSetNil` (`setting a value to nil is not supported`) for scalar and non-container struct setters.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/internal/ctxutil/slice.go - Verified container-slice setters (`SetCommonTypedSliceValues`, `SetPSliceValue`, `SetCommonIntSliceValues`) clear slices to empty on `nil`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/internal/ctxlog/log.go - Verified `log.attributes["destination"]`, `log.body`, `log.attributes`, `log.severity_text`, and `log.time` getter/setter behavior.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/internal/ctxresource/resource.go - Verified `resource.attributes` uses `MapGetSetter` over the shared resource attribute map.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/internal/ottlcommon/value.go - Verified `GetValue` returns `nil` for `pcommon.ValueTypeEmpty`, matching missing attribute lookup return values.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_delete_key.go - Verified `delete_key` removes the entry from `pcommon.Map` via `val.Remove(keyVal)`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_is_string.go - Verified `IsString` returns `false, nil` on `ottl.TypeError` (including `nil`) and `true, nil` for empty and non-empty strings.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_coalesce.go - Verified `Coalesce` returns the first non-nil value (not first non-empty or type-checked value) and returns `nil` if all inputs are `nil`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#coalesce - Verified `#coalesce` heading anchor and function documentation for `set`, `delete_key`, `IsString`, and `Coalesce`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/parser.go - Verified `prependContextToPaths` preserves already-prefixed `log.*` paths when `context: log` is configured.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md#general-config - Verified `#general-config` anchor, `error_mode` semantics (`ignore`, `silent`, `propagate`), and `log_statements` advanced configuration schema.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/config.go - Verified `path` and `flush_interval` configuration keys for `fileexporter`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/48714 - Verified the original issue discussed alternative designs (including erroring on `nil` vs setting targets back to empty).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/featuregate/registry.go - Verified unknown feature gates return `no such feature gate`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command_validate.go - Verified `validate` subcommand and `--config` / `--feature-gates` CLI flags.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/receiver/otlpreceiver/factory.go - Verified default OTLP/HTTP logs path `/v1/logs`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/config.go - Verified `service.telemetry.metrics.level: none` disables telemetry metric reader requirements.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/pdata/pcommon/map.go - Verified `Map.FromRaw(nil)` clears all entries from a `pcommon.Map`.

## Issues Found
No technical issues found.

## Review Notes
- Every pinned GitHub `v0.166.0` source link, anchor (`#coalesce`, `#general-config`), OpenTelemetry blog link, issue link, and internal OneUptime blog link returned HTTP 200 and matched the post's claims.
- All code blocks have valid language tags, valid YAML/Python syntax, valid Mermaid diagrams (`flowchart TD` and `flowchart LR`), proper heading hierarchy, no em dashes, and no relative internal blog links.
- Simulated the `send.py` and `verify.py` regression fixture against a local HTTP listener and OTLP JSON transformation in an isolated temporary directory; both scripts executed cleanly and verified all nine cases before cleanup.
