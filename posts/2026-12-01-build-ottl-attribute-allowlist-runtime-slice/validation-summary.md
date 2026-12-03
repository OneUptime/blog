# Validation Summary: Build an OTTL Attribute Allowlist from a Runtime Slice

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (v0.166.0)
- OpenTelemetry Transformation Language (OTTL) (`keep_keys`, `delete_key`, `IsList`, `pkg.ottl.functions.enableDynamicSliceArguments`)
- Transform Processor (`transformprocessor`)
- OTLP/HTTP Receiver (`otlpreceiver`) and OTLP JSON Protocol
- File Exporter (`fileexporter`)
- Python 3 (`urllib.request`, `json`, `pathlib`)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/CHANGELOG.md - Verified `v0.163.0` introduced dynamic slice support for `keep_keys` (#45980) and the beta `pkg.ottl.functions.enableDynamicSliceArguments` feature gate (#51565), and confirmed `v0.166.0` is a valid release tag.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/README.md#pkgottlfunctionsenabledynamicslicearguments - Verified the `pkg.ottl.functions.enableDynamicSliceArguments` feature gate anchor, `beta` status, default-enabled behavior in v0.166.0, and separation from the alpha `ottl.functions.enableLambda` gate.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#keep_keys - Verified `keep_keys(target, keys[])`, `delete_key`, and `IsList` signatures, behavior, and anchor links.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_keep_keys.go - Verified `keep_keys` builds the complete `keySet` before calling `val.RemoveIf`, clears the map when empty, performs exact key matching, and returns `keys cannot be nil` on nil slices.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_keep_keys_test.go - Verified tests covering empty slices, nil slices (`keys cannot be nil`), non-slices (`expected a slice`), non-string slice items (`expected string`), and preserving the original map unchanged on evaluation errors.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/internal/slicegetter/slicegetter.go - Verified runtime slice type checks and element coercion error handling.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_is_list.go - Verified `IsList` checks only container slice types and does not inspect slice element types.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md#general-config - Verified `error_mode` (`ignore`, `silent`, `propagate`), `log_statements`, `context: log`, and `#general-config` anchor.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/README.md - Verified `path`, `flush_interval`, and newline-delimited OTLP JSON output format.
- https://opentelemetry.io/docs/specs/otlp/#retryable-response-codes - Verified `#retryable-response-codes` anchor and that HTTP `503 Service Unavailable` is a retryable OTLP/HTTP response code.
- https://github.com/open-telemetry/opentelemetry-collector-releases/releases/tag/v0.166.0 - Executed the official `otelcol-contrib` v0.166.0 binary end to end against the verbatim `collector.yaml`, `send.py`, and `verify.py` fixtures.

## Issues Found
No technical issues found.

## Review Notes
- Executed `otelcol-contrib validate --config=collector.yaml` on v0.166.0 (passed) and confirmed `--feature-gates=-pkg.ottl.functions.enableDynamicSliceArguments` fails validation with the exact error explaining that a path or converter requires the gate.
- Ran the verbatim `collector.yaml`, `send.py`, and `verify.py` against `otelcol-contrib` v0.166.0: all six valid records passed exact typed-value, key, and identity assertions, while all seven malformed-list requests returned HTTP 503 with OTLP JSON `code: 14`, the exact error substrings listed in the post (`keys cannot be nil`, `expected a slice`, `expected string`), and zero leaked companion records in `out.jsonl`.
- Verified the `error_mode: ignore` control locally on v0.166.0: a malformed list left original unwanted attributes intact while returning HTTP 200 and exporting the unfiltered record after `delete_key` removed `_policy.allowed_keys`.
- Checked all external links and anchors (all HTTP 200 with valid heading anchors), Mermaid diagrams, fenced code block language tags, heading hierarchy, and formatting (no em dashes, no relative blog links, no unclosed fences, no problematic generics).
