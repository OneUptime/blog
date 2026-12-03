# Validation Summary: Handle NaN Metric Points with OTTL Before InfluxDB Export

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib (v0.166.0)
- OpenTelemetry Transformation Language (OTTL) & Filter Processor (`filterprocessor`)
- OpenTelemetry InfluxDB Exporter (`influxdbexporter`) & `otel2influx` (`telegraf-prometheus-v1` schema)
- InfluxDB Line Protocol (`github.com/influxdata/line-protocol/v2` v2.2.1)
- OTLP/HTTP JSON (ProtoJSON) & OpenTelemetry Metrics Data Model
- Prometheus Receiver (`prometheusreceiver`) staleness handling
- Python 3 standard library (`http.server`, `urllib.request`, `json`)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/influxdbexporter/go.mod - Verified pinned dependency versions (`github.com/influxdata/line-protocol/v2 v2.2.1`, `github.com/influxdata/influxdb-observability/otel2influx v0.5.12`, `go.opentelemetry.io/collector/pdata v1.72.0`).
- https://github.com/influxdata/line-protocol/blob/v2.2.1/lineprotocol/value.go - Verified `NewValue`/`FloatValue` rejects `NaN`, `+Inf`, and `-Inf` as line-protocol field values.
- https://github.com/influxdata/line-protocol/blob/v2.2.1/lineprotocol/encoder.go - Verified `EndLine` sets `"encoding point %d: timestamp must be added after adding at least one field"` when no fields were added to a line after point 0.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/influxdbexporter/writer.go - Verified `convertFields` skips invalid field values, `EnqueuePoint` resets/discards the current buffer and returns a permanent error `"failed to encode point: %w"`, and batch flushing behavior (`payloadMaxLines`/`payloadMaxBytes`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/influxdbexporter/config.go - Verified `influxdb` exporter configuration keys (`endpoint`, `org`, `bucket`, `metrics_schema`, `sending_queue`, `retry_on_failure`).
- https://github.com/influxdata/influxdb-observability/blob/otel2influx%2Fv0.5.12/otel2influx/metrics_telegraf_prometheus_v1.go - Verified `telegraf-prometheus-v1` conversion for gauges, monotonic cumulative sums (`counter` + `start_time_unix_nano`), empty numeric datapoints (`NumberDataPointValueTypeEmpty` skipped), histograms (`+Inf` bucket field key), summaries, and exemplars.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/compare.go - Verified IEEE 754 `float64 != float64` behavior in `comparePrimitives`/`compareFloat64` and that comparing a float with a string returns `invalidComparison`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#double - Verified the `Double` converter documentation, anchor, and `StandardFloatLikeGetter` (`strconv.ParseFloat` accepting `"Inf"` and `"-Inf"`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/ottldatapoint/README.md - Verified `datapoint.value_double`, `metric.type`, `METRIC_DATA_TYPE_GAUGE`, and `METRIC_DATA_TYPE_SUM` in the datapoint context.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/internal/ctxdatapoint/datapoint.go - Verified `accessDoubleValue` returns `0.0` for non-double `NumberDataPoint` values (preserving integer and empty-value datapoints).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/grammar.go - Verified OTTL lexer elides `\s+` (including folded YAML newlines) and `boolean_value.go` short-circuits `and`/`or`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/filterprocessor/README.md - Verified `filter` processor `error_mode: propagate`, `metric_conditions` advanced `context: datapoint` syntax, OR semantics across conditions, and metric removal when all datapoints are dropped.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/receiver/prometheusreceiver/internal/metricfamily.go - Verified `value.IsStaleNaN` sets `NoRecordedValue` flag instead of setting a numeric double value on `NumberDataPoint`.
- https://opentelemetry.io/docs/specs/otel/metrics/data-model/#data-point-flags - Verified live URL, `#data-point-flags` anchor, and `NoRecordedValue` flag semantics.
- https://protobuf.dev/programming-guides/json/ - Verified ProtoJSON encoding of `"NaN"`, `"Infinity"`, and `"-Infinity"` for float/double fields and decimal strings for int64/uint64 fields.
- https://github.com/open-telemetry/opentelemetry-collector/blob/config/configoptional/v1.72.0/config/configoptional/optional.go - Verified `sending_queue: { enabled: false }` disables the optional queue in Collector v0.166.0.
- https://github.com/open-telemetry/opentelemetry-collector-releases/releases/tag/v0.166.0 - Verified official `otelcol-contrib` v0.166.0 binary release and executed all walkthrough configs and scripts end-to-end.

## Issues Found
No technical issues found.

## Review Notes
- Executed the entire walkthrough verbatim against the official `otelcol-contrib` v0.166.0 binary in an isolated `/tmp` scratch directory: `otelcol-contrib validate --config=collector.yaml` succeeded with zero warnings, and `capture.py`, `send.py`, and `verify.py` passed (`PASS: six retained OTLP points and six captured line-protocol points`) with exact OTLP JSON and InfluxDB line-protocol matches.
- Reproduced the unfiltered failure case (finite gauge, NaN, finite gauge) against `otelcol-contrib` v0.166.0 and confirmed the exact logged error (`failed to encode point: encoding point 1: timestamp must be added after adding at least one field`) with zero HTTP writes to the capture server.
- Reproduced the control cases from the final section: a synthetic empty-value `flags: 1` (`NoRecordedValue`) gauge point survived the OTTL filter in `metrics.jsonl` and was skipped by `telegraf-prometheus-v1`, while a finite histogram passed through intact with its `+Inf` bucket field key.
- Verified all 10 external URLs return HTTP 200 (including `#double` and `#data-point-flags` anchors), no relative `/blog/post/` links exist, no em dashes are present, all 11 fenced code blocks have language tags and close properly, heading hierarchy is valid (`#` followed by `##`), and both Mermaid diagrams use valid syntax.
