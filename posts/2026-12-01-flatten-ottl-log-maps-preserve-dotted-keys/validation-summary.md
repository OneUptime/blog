# Validation Summary: Flatten OTTL Log Maps While Preserving Original Dotted Keys

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (v0.166.0)
- OpenTelemetry Transformation Language (OTTL)
- Transform Processor (`transform`)
- OTLP HTTP Receiver (`otlp`) and File Exporter (`file`)
- Python 3 (stdlib OTLP/JSON test fixture and verifier)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_flatten.go - Verified `flatten` implementation, `handleConflict` non-recursive suffix assignment (`PutEmpty` overwriting existing suffixed keys), array and mixed-array flattening behavior, empty map/slice handling, `prefix`, and `depth < 1` validation error.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_flatten_test.go - Verified `Test_flatten`, `Test_flatten_undeterministic`, and `Test_flatten_bad_depth` (rejecting `depth=0` and `-1`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#flatten - Verified `#flatten` and `#keys` anchors, named parameter example (`resolveConflicts=true`), array behavior note, and the documentation discrepancy claiming `depth=0` is a no-op.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/config.go - Verified `flatten.log` (`FlattenConfig.Log`), `error_mode: propagate`, `log_statements`, `context: log`, and `shared_cache`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/internal/logs/functions.go and `pkg/ottl/ottlfuncs/functions.go` - Verified `flatten`, `set`, `delete_key`, `IsMap`, `Keys`, and `ContainsValue` are registered in log context functions.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/grammar.go and `pkg/ottl/functions.go` - Verified `resolveConflicts=true` parses as a valid named argument matching `flattenArguments.ResolveConflicts` via `strcase.ToCamel`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_keys.go, `func_contains_value.go`, `func_is_map.go`, `func_set.go`, `func_delete_key.go`, `pkg/ottl/contexts/internal/ctxutil/map.go`, `ctxutil/value.go`, `pkg/ottl/internal/ottlcommon/value.go`, and `pkg/ottl/contexts/ottllog/log.go` - Verified `set` deep-copies `log.body` into `log.cache["candidate"]`, `IsMap` returns `false` on `nil`/non-maps without error, `ValueTypeEmpty` maps to `nil` (explaining why `ContainsValue(Keys(log.attributes), "app.flattened")` is needed), and per-record cache behavior without `shared_cache`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/config.go and `README.md` - Verified `path`, `flush_interval`, and default newline-delimited OTLP JSON output (`format: json`).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/pdata/pcommon/map.go - Verified `pcommon.Map.PutEmpty` overwrites existing keys in place and `CopyTo` safely handles self-copy.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/receiver/otlpreceiver/factory.go, `otelcol/command.go`, `otelcol/command_validate.go`, and `service/telemetry/otelconftelemetry/config.go` - Verified default `/v1/logs` OTLP HTTP path, `validate --config=...` CLI usage, and `service.telemetry.metrics.level: none`.
- https://github.com/open-telemetry/opentelemetry-collector-releases/releases/tag/v0.166.0 - Verified `v0.166.0` is a published release.

## Issues Found
No technical issues found.

## Review Notes
- All six external links (including `#flatten` and `#keys` anchors) resolve with HTTP 200 and match the pinned `v0.166.0` source tree.
- Validated the YAML configuration with Ruby's YAML parser and verified both `send.py` and `verify.py` syntactically and via an end-to-end local simulation mirroring `func_flatten.go` and OTLP/JSON serialization across all twelve synthetic test records (`dotted_first`, `nested_first`, `suffixes`, `suffix_chain`, `array`, `mixed_array`, `already_flat`, `empty_containers`, `text_body`, `array_body`, `occupied`, `occupied_empty`).
- Confirmed all formatting requirements: no em dashes, language tags on all ten fenced code blocks, clean heading hierarchy, valid Mermaid diagrams, and no unclosed fences or invalid generics.
