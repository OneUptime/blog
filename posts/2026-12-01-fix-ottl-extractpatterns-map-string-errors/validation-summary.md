# Validation Summary: Fix Map and String Type Errors in OTTL ExtractPatterns

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (v0.166.0)
- OpenTelemetry Transformation Language (OTTL)
- Transform Processor (`transformprocessor`)
- OTLP/HTTP Receiver (`otlpreceiver`)
- File Exporter (`fileexporter`)
- Python 3 (standard library `urllib.request`, `json`, `pathlib`)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/LANGUAGE.md#converters - Verified OTTL converter grammar, converter-result map indexing (`ExtractPatterns(...)["level"]`), short-circuiting boolean operators, and YAML `: ` scalar quoting guidance.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_extract_patterns.go - Verified `ExtractPatterns` returns `pcommon.Map`, uses `FindStringSubmatch` (first match), returns an empty `pcommon.Map` on nonmatch, populates `""` for non-participating/empty named capture groups, and performs the `at least 1 named capture group must be supplied in the given regex` check at execution time.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/regex_helpers.go - Verified `newDynamicRegex` compiles literal regex patterns at startup/validation time, so malformed literal regexes fail `validate`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#extractpatterns - Verified `#extractpatterns` anchor and confirmed the doc states missing named capture groups error on startup while the v0.166.0 implementation checks during execution.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#string - Verified `#string` anchor and that `String(...)` serializes maps as JSON strings.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/expression.go - Verified direct converter-result map indexing returns `key not found in map` on missing keys, `StandardStringGetter.Get` returns `expected string but got pcommon.Map`, and `StandardStringLikeGetter.Get` marshals `pcommon.Map` via `json.Marshal`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/ottllog/README.md - Verified native log field types (`log.severity_text` is `string`, `log.body` is `any`, `log.attributes[""]` and `log.cache[""]` support nested map indexing).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/internal/ctxlog/log.go - Verified `log.severity_text` setter enforces `string` via `ctxutil.ExpectType[string]` and does not modify `severity_number`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/internal/ctxutil/typecheck.go - Verified `ExpectType` produces exact error message `expects string but got pcommon.Map`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/internal/ctxutil/map.go and `value.go` - Verified path-based map indexing (`log.cache["fields"]["level"]`) returns `nil, nil` on missing keys rather than erroring.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_is_string.go and `func_is_map.go` - Verified `IsString` returns `true` for empty strings and `false` on `TypeError` (including `nil`), and `IsMap` checks `pcommon.Map`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/boolean_value.go - Verified `and` expressions short-circuit left-to-right.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md, `config.go`, `internal/logs/processor.go`, `internal/common/cache.go`, and `pkg/ottl/contexts/ottllog/log.go` - Verified `error_mode: propagate`, `context: log`, and `shared_cache: false` keep `log.cache` scoped and cleared per log record.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/config.go and `marshaller.go` - Verified `path`, `flush_interval: 100ms`, and default OTLP JSONL marshaling via `plog.JSONMarshaler`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/receiver/otlpreceiver/otlphttp.go, `internal/logs/otlp.go`, `internal/errors/errors.go`, and `factory.go` - Verified `/v1/logs` default endpoint and that non-permanent downstream processor errors return gRPC `Unavailable` mapped to HTTP 503.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command.go, `command_validate.go`, `flags.go`, and `service/telemetry/otelconftelemetry/internal/migration/v0.3.0.go` - Verified `--version`, `validate --config=...`, and `service.telemetry.metrics.level: none`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/pdata/internal/generated_proto_logrecord.go and `pdata/internal/json/stream.go` - Verified OTLP/JSON serialization matches the schema compared in `verify.py` (omitting unset zero fields and encoding `uint64`/`int64` as decimal strings).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/29435 - Verified the historical issue was filed on Collector 0.89.0 and resolved by the author as a missing closing parenthesis and backslash escaping issue.

## Issues Found
No technical issues found.

## Review Notes
- All pinned `v0.166.0` GitHub URLs and fragment anchors (`#converters`, `#string`, `#extractpatterns`) resolve with HTTP 200 and match the target headings and source lines.
- Exact error strings (`expects string but got pcommon.Map`, `expected string but got pcommon.Map`, `key not found in map`, and `at least 1 named capture group must be supplied in the given regex`) match the pinned Go source code verbatim.
- YAML configuration parses cleanly with the `>-` folded block scalar handling the `: ` sequence inside `(?: request_id=...)`; both Python scripts parse cleanly and match the OTLP/JSON log schema and simulated execution across all seven test cases.
- Formatting checks passed: no em dashes, valid heading hierarchy, all 10 fenced code blocks have language tags and are properly closed, no `<S>`/`<B>`/`<I>`/`<U>` generics in code, valid Mermaid `flowchart` diagrams, and no relative internal blog links.
