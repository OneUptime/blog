# Validation Summary: Replace StatsD Name Mappings with OTTL Attribute Extraction

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (`v0.166.0`)
- OpenTelemetry Transformation Language (OTTL) and Transform Processor (`transformprocessor`)
- StatsD Receiver (`statsdreceiver`)
- File Exporter (`fileexporter`)
- Prometheus `statsd_exporter` metric mappings
- Python 3 (`socket`, `json`, `pathlib`)

## Sources Consulted
- https://github.com/prometheus/statsd_exporter/blob/master/README.md#metric-mapping-and-configuration - Verified glob mapping YAML syntax (`mappings`, `match`, `name`, `labels`, `$1`/`$2`) and heading anchor.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/receiver/statsdreceiver/README.md - Verified `statsd` receiver configuration keys (`endpoint`, `transport`, `aggregation_interval`, `is_monotonic_counter`), single-agent deployment model (no horizontal scaling support), pre-processor aggregation, DogStatsD `#key:value` tag syntax, and counter/gauge OTLP translation.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/receiver/statsdreceiver/config.go - Verified `Config` fields (`NetAddr`, `AggregationInterval`, `IsMonotonicCounter`) and validation rules.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/receiver/statsdreceiver/documentation.md - Verified the `receiver.statsd.monotonicCounterDefault` alpha feature gate (`v0.159.0+`) controlling the default value of `is_monotonic_counter`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/receiver/statsdreceiver/internal/transport/packet_server.go and https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/receiver/statsdreceiver/internal/parser/statsd_parser.go and https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/receiver/statsdreceiver/internal/parser/metric_translator.go - Verified newline splitting of multi-line UDP datagrams, DogStatsD tag parsing, Delta Sum (`asInt`) counter and Gauge (`asDouble`) emission, and per-tag-set metric emission.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md#general-config - Verified `error_mode: propagate` semantics, `metric_statements` advanced syntax (`context`, `conditions`, `statements`), and heading anchor.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/factory.go and https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/config.go and https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/internal/common/metrics.go - Verified `MutatesData: true` (ensuring `metrics/before` and `metrics/after` fan-out isolation), config-time OTTL validation, sequential execution of `datapoint` and `metric` statement groups, and `datapoint.attributes` / `metric.name` / `metric.type` path resolution with explicit contexts.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/ottldatapoint/README.md and https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/ottlmetric/README.md - Verified `datapoint.attributes`, `metric.name`, `metric.type`, and `METRIC_DATA_TYPE_SUM` enum symbol.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#extractpatterns and https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#merge_maps - Verified `ExtractPatterns`, `merge_maps` (`upsert` strategy), `IsMatch`, and `set` signatures, semantics, and heading anchors.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/README.md#file-format and https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/fileexporter/config.go - Verified `path`, `flush_interval`, newline-delimited OTLP JSON default output format, and heading anchor.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/config.go and https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/internal/migration/v0.3.0.go and https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/command.go - Verified `service.telemetry.metrics.level: none` config validation and `otelcol-contrib --version`, `validate --config`, and `--config` CLI flags.
- https://github.com/open-telemetry/opentelemetry-collector-releases/releases/tag/v0.166.0 - Verified `v0.166.0` is an existing published release tag.

## Issues Found
No technical issues found.

## Review Notes
- All 8 external links return HTTP 200 and all 5 markdown fragment anchors match unique headings in their target documents.
- Both YAML configuration snippets parse cleanly, and every receiver, processor, exporter, and service telemetry key matches OpenTelemetry Collector / Contrib `v0.166.0` schemas.
- Both Python scripts (`send.py` and `inspect.py`) pass AST syntax checks; `inspect.py` was additionally verified against representative OTLP JSON output matching `statsdreceiver` and `fileexporter`, and the OTTL regexes were simulated against all 8 fixture inputs in `send.py` with results matching the summary table.
- Because `transformprocessor` declares `consumer.Capabilities{MutatesData: true}`, fan-out from the shared `statsd` receiver isolates `metrics/before` from `metrics/after` as shown in the architecture diagram.
- Separating attribute extraction (`context: datapoint`) from renaming (`context: metric`) accurately prevents mutating the shared `metric.name` before all points in a multi-point metric are processed.
- Formatting checks passed: no em dashes, all fenced code blocks carry language tags, valid heading hierarchy (single H1, five H2s), valid Mermaid diagrams, and no relative internal blog links.
