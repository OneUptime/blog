# Validation Summary: Keep Collector Pipeline Components When Merging Config Files

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (v0.166.0)
- OpenTelemetry Collector `confmap` resolver and merge behavior (`koanf` / `confmap.enableMergeAppendOption`)
- OpenTelemetry Collector CLI (`--version`, `validate`, `print-config`, `--config`, `--feature-gates`)
- OTLP HTTP/JSON Receiver (`otlp`), Attributes Processor (`attributes`), and File Exporter (`file`)
- Bash, YAML, Python 3, `curl`, and Mermaid

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/confmap/resolver.go - Verified ordered URI retrieval and sequential `retMap.Merge(retCfgMap)` resolution behavior.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/confmap/internal/conf.go - Verified default `koanf.Merge` behavior versus `confmap.enableMergeAppendOption` dispatch to `mergeAppend`.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/confmap/internal/merge.go - Verified `mergeAppend` glob patterns (`service::extensions`, `service::**::receivers`, `service::**::exporters`), deduplicating slice append order (earlier members preserved first), non-inclusion of `processors` or component lists, and retention of earlier members when merging an empty list.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/confmap/metadata.yaml - Verified `confmap.enableMergeAppendOption` is at `alpha` stage (disabled by default) and will not become the default merge strategy.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/confmap/README.md - Verified `#null-maps` anchor, null-map clearing vs `{}` / omission semantics, and `confmap.enableMergeAppendOption` documentation.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command.go - Verified `--version`, `validate`, and `print-config` subcommands and shared flag registration in v0.166.0.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command_print.go - Verified `print-config` flags (`--format=json` marked unstable, default YAML, default `--mode=redacted`, default `--validate=true`, `--validate=false`), plus decoding occurring before validation.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command_validate.go - Verified `validate` subcommand and `DryRun` execution.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/config.go - Verified missing processor reference validation error (`service::pipelines::<id>: references processor "<ref>" which is not configured`).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/pipelines/config.go - Verified pipeline list structure and validation (empty `processors: []` allowed; non-empty `receivers` and `exporters` required).
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/config.go and https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/internal/migration/v0.3.0.go - Verified `service.telemetry.metrics.level: none` is valid in v0.166.0.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/receiver/otlpreceiver/README.md - Verified OTLP HTTP/JSON endpoint configuration and `/v1/logs` default path.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/attributesprocessor/README.md - Verified `attributes` processor logs support and `actions` (`key`, `value: true`, `action: upsert`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/README.md and `config.go` - Verified `file` exporter defaults (`format: json` newline-delimited OTLP JSON, `append: false` truncating existing files by default, flush on shutdown).
- https://github.com/open-telemetry/opentelemetry-collector/issues/8754 - Verified issue #8754 ("Append components flag") exists and remains open.
- https://github.com/open-telemetry/opentelemetry-collector-releases/releases/tag/v0.166.0 - Verified official Collector Contrib v0.166.0 release exists.
- https://opentelemetry.io/docs/collector/configuration/ - Verified Service section documentation and exact heading anchor (`#service`).

## Issues Found
- Broken URL fragment on line 17: `[service configuration](https://opentelemetry.io/docs/collector/configuration/#service-section)` pointed to a non-existent anchor (`#service-section`). Fixed in `README.md` to `https://opentelemetry.io/docs/collector/configuration/#service`, matching the actual `<h2 id="service">Service section</h2>` heading anchor on the official OpenTelemetry documentation page.

## Review Notes
- All technical claims about OpenTelemetry Collector Contrib v0.166.0 configuration merging, null maps, `validate`, `print-config` (`--format=json`, `--validate=false`, redaction), `file` exporter truncation, and `confmap.enableMergeAppendOption` scope match the pinned v0.166.0 source code verbatim.
- All YAML configs, Bash commands, Python 3 verification scripts, OTLP JSON log payload, and Mermaid diagrams were syntax-checked and validated.
- Formatting checks passed: pure ASCII (no em dashes), all 17 fenced code blocks have language tags and are properly closed, heading hierarchy is valid (`#` followed by `##`), and no disallowed generic tags appear in code blocks.
- Front matter (`# Title`, `Author:`, `Tags:`, `Description:`) was left untouched.
