# Validation Summary: Pass Parsed OTTL Values Between Groups Without Mixing Records

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (v0.166.0)
- OpenTelemetry Transformation Language (OTTL)
- OpenTelemetry Collector Transform Processor (`transform`)
- OpenTelemetry Collector OTLP Receiver (`otlp`) and File Exporter (`file`)
- OTLP/HTTP JSON log ingestion and Python 3 verification scripts

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/50563 - Verified PR introducing `shared_cache` for sharing cache across advanced statement blocks over multiple passes.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/internal/common/cache.go - Verified `NewSharedCaches` allocates one `*pcommon.Map` per enabled `ContextID` per processing invocation and `LoadContextCache` returns `nil` when `shared_cache` is false.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/internal/logs/processor.go - Verified `ProcessLogs` creates invocation-scoped shared caches and executes each statement group sequentially over incoming `plog.Logs`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/internal/common/logs.go - Verified `ConsumeLogs` iterates across all `ResourceLogs`, `ScopeLogs`, and `LogRecords`, passing `ottllog.WithCache(cache)` for each record.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/internal/common/config.go - Verified `ContextStatements` `mapstructure:"shared_cache"` field defaults to `false`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/internal/logs/processor_test.go - Verified unit tests covering `shared_cache` across groups, context isolation (`resource` vs `log`), and persistence across resources and scopes.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/ottllog/log.go - Verified `TransformContext.Close()` clears the local cache while leaving `externalCache` intact, and `MarshalLogObject` logs record attributes and cache.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/internal/ctxcache/cache.go - Verified the OTTL cache path segment name is `cache` (accessed via `log.cache[...]`, not `shared_cache[...]`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#parsejson - Verified `ParseJSON` converts JSON numbers to `float64` and verified `IsString`, `IsMatch`, `IsMap`, `IsDouble`, `set`, and `delete_key` signatures and behavior.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md#general-config - Verified `error_mode: ignore`, advanced group configuration, and `shared_cache` documentation.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/README.md - Verified `file` exporter `path`, `flush_interval`, and default newline-delimited OTLP JSON output format.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command_validate.go - Verified `validate` subcommand (`otelcol-contrib validate --config=collector.yaml`).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/internal/migration/v0.3.0.go - Verified `service.telemetry.metrics.level: none` configuration.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/receiver/otlpreceiver/README.md - Verified OTLP HTTP receiver `endpoint` config and `/v1/logs` JSON ingestion path.

## Issues Found
No technical issues found.

## Review Notes
- Verified every pinned v0.166.0 GitHub URL, anchor (`#parsejson`, `#general-config`), PR link, and author link returned HTTP 200 and matched the claims in the article.
- Empirically tested `otelcol-contrib` `v0.166.0` in an isolated scratch directory against the exact YAML configurations, `send.py`, and `verify.py` from the post:
  - Both the two-group temporary-attribute config and the one-group config passed `otelcol-contrib validate --config=collector.yaml`, logged the single expected malformed-JSON warning for `{broken`, and passed `verify.py` (`PASS: eight records retain their identities and get only their own parsed values`).
  - A two-group `shared_cache: true` control reproduced the exact cross-record mixing described in the post: all six records in invocation 1 received `amount = 3.75`, records without an existing `order.id` received `gamma` while record `b` preserved `inventory-beta`, and invocation 2 (`n3`, `n4`) had no stale fields.
- Formatting checks passed with no issues: no em dashes, valid heading hierarchy (`H1` -> `H2`), all fenced code blocks tagged with languages and closed cleanly, valid Mermaid `sequenceDiagram` and `flowchart LR` diagrams, no `<S>`/`<B>`/`<I>`/`<U>` generics, and no relative internal links.
