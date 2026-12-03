# Validation Summary: Extract URL Components with OTTL Without Exporting Credentials

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (v0.166.0)
- OpenTelemetry Transformation Language (OTTL) and Transform Processor (`transform`)
- OTLP/HTTP Logs Receiver (`otlp`) and File Exporter (`file`)
- OpenTelemetry Semantic Conventions for URL attributes
- Python 3 standard library (`urllib.request`, `json`)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_url.go - Verified `URL()` OTTL converter delegates to `parseutils.ParseURI(urlString, true)` and returns an error on empty input.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/internal/coreinternal/parseutils/uri.go - Verified `ParseURI` and `urlToSemconvMap` return flat dotted keys (`url.original`, `url.domain`, `url.scheme`, `url.path`, integer `url.port`, `url.fragment`, `url.user_info`, `url.username`, `url.password`, `url.query`, `url.extension`) and accept relative references and query-only inputs.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md#general-config - Verified `#general-config` anchor, `error_mode` semantics (`ignore` logs statement errors at warn level vs `silent` suppresses them), advanced `log_statements` with `context: log`, and debug logging of `TransformContext`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md - Verified signatures and behavior of `URL`, `keep_keys`, `merge_maps`, `set`, `IsString`, and `IsMap`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/ottllog/log.go and https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/internal/ctxscope/context.go - Verified `log.cache`, `log.attributes`, `resource.attributes`, `scope.attributes`, `log.body`, and `TransformContext.MarshalLogObject` debug serialization.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/README.md - Verified `file` exporter `path` option and default newline-delimited OTLP JSON output.
- https://opentelemetry.io/docs/specs/semconv/registry/attributes/url/ - Verified URL semantic conventions (`url.full` must not contain credentials; `url.original` represents the unmodified original and may contain credentials).
- https://opentelemetry.io/docs/collector/internal-telemetry/ - Verified `service.telemetry.logs.level: info` and `service.telemetry.metrics.level: none`.
- https://github.com/open-telemetry/opentelemetry-collector-releases/releases/download/v0.166.0/otelcol-contrib_0.166.0_darwin_arm64.tar.gz - Verified official v0.166.0 binary execution against the exact `collector.yaml` and `probe.py` in the post.

## Issues Found
No technical issues found.

## Review Notes
- Executed `otelcol-contrib validate --config=collector.yaml`, ran `otelcol-contrib` v0.166.0 with the exact YAML from the post, and executed `probe.py` verbatim; all 9 test cases, attribute allowlists, integer `url.port`, correlation IDs, and canary-absence assertions passed.
- Independently verified with `otelcol-contrib` v0.166.0 that switching `error_mode: silent` to `error_mode: ignore` logs the credential-bearing malformed URL (`CANARY_PASS`) at `warn` level, and verified raw `URL()` output matches all 11 documented keys as well as percent-decoded credentials (`CANARY%5FUSER`/`CANARY%5FPASS` -> `CANARY_USER`/`CANARY_PASS`).
- Verified all 5 external links return HTTP 200, both Mermaid flowcharts use valid syntax, all 6 fenced code blocks have language tags and close cleanly, headings follow valid hierarchy, and no em dashes or invalid generic tags are present.
