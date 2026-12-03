# Diagnose Logs Refused for Missing Randomness in OTel Probabilistic Sampler

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, Logging, Sampling, Troubleshooting, Observability

Description: Diagnose silent missing_randomness log drops and fail-open spikes in the alpha OpenTelemetry Collector probabilistic sampler using internal metrics and debug logs.

You roll out `probabilistic_sampler` in an OpenTelemetry Collector logs pipeline to trim ingestion volume to 20%. Dashboard volume falls more than expected, a couple of batch workers stop emitting logs altogether, and the Collector's own stdout shows zero warnings and zero errors. Or the opposite happens: someone sets `fail_closed: false` to stop drops, and log volume jumps to 60% of raw traffic instead of 20%.

In OpenTelemetry Collector Contrib [`v0.166.0`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/metadata.yaml), the `probabilistic_sampler` processor is `beta` for traces and `alpha` for logs. When it cannot obtain valid randomness for a log record, it tags the decision with `policy="missing_randomness"` and refuses the record silently by default.

If you already know your logs lack trace IDs and want to design a fallback attribute, see our companion guide on [choosing a fallback key for logs without trace IDs](https://oneuptime.com/blog/post/2026-12-03-fallback-key-opentelemetry-probabilistic-log-sampler/view). This guide is a diagnostic runbook for detecting, isolating, and root-causing every condition that drives `policy="missing_randomness"` (and adjacent silent refusals) in production.

## Why Refusals Stay Silent (and How to Surface Them)

The fastest way to understand why `probabilistic_sampler` drops logs without warning is to inspect `commonShouldSampleLogic` in [`sampler_mode.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/sampler_mode.go#L469-L530). Every error path splits into two distinct log levels:

- **`samplerError` values log at `debug` only (`sampler_mode.go:488`).** This includes `ErrMissingRandomness` (`"missing randomness"`), `ErrRandomnessInUse`, `ErrThresholdInUse`, and `ErrInconsistentArrivingTValue`. At the Collector's default `info` log level, all four are completely silent.
- **Attribute parse errors log at `info` (`sampler_mode.go:490`).** Malformed `sampling.randomness` or `sampling.threshold` strings fail in `newLogRecordCarrier` with standard Go errors (`ErrRValueSize`, `ErrTValueSize`, or `strconv.ParseUint` syntax errors), which are visible even without enabling `debug`.

```mermaid
flowchart TD
    A["Log record enters probabilistic_sampler"] --> B["randomnessFromLogRecord() parses carrier and extracts randomness"]
    B --> C{"Parse error in sampling.randomness or sampling.threshold?"}
    C -->|"Yes (non-samplerError)"| D["Logs at INFO level (sampler_mode.go:490)"]
    C -->|"No"| E{"consistencyCheck() or mode conflict returns samplerError?"}
    E -->|"Yes (missing randomness, in-use, inconsistent)"| F["Logs at DEBUG level only (sampler_mode.go:488)"]
    E -->|"No"| G["Evaluate configured sampling_percentage"]
    D --> H{"fail_closed setting"}
    F --> H
    H -->|"true (default)"| I["NeverSampleThreshold -> sampled=false (100% dropped)"]
    H -->|"false"| J["AlwaysSampleThreshold -> sampled=true (100% pass-through)"]
    I --> K{"Valid numeric sampling_priority on log?"}
    J --> K
    G --> K
    K -->|"Yes"| L["Overrides threshold and metric policy to sampling_priority"]
    L --> M
    K -->|"No"| M["Increment count_logs_sampled{policy, sampled}"]
```

That split gives you an immediate diagnostic shortcut: whether Collector `info` logs are noisy or silent already cuts the list of suspects in half.

### Scrape Internal Metrics First

Expose the Collector's internal Prometheus endpoint (`service.telemetry.metrics`) and keep `level: normal` (the default) or `detailed` so per-processor incoming and outgoing item counters are available alongside the sampler policy counter:

```yaml
service:
  telemetry:
    logs:
      level: info # temporarily switch to debug during active triage
      # In staging/canary, disable zap internal log sampling to see every line:
      # sampling:
      #   enabled: false
    metrics:
      level: normal
      readers:
        - pull:
            exporter:
              prometheus:
                host: 0.0.0.0
                port: 8888
```

Running `otel/opentelemetry-collector-contrib:0.166.0` locally with `sampling_percentage: 20`, `hash_seed: 42`, and default `fail_closed: true` against 100 traced logs and 100 traceless logs produces zero lines in Collector `info` logs, while scraping `/metrics` immediately reveals the drop:

```bash
curl -s http://127.0.0.1:8888/metrics | grep -E "probabilistic_sampler_count_logs|processor_(incoming|outgoing)_items"
```

```text
otelcol_processor_incoming_items{otel_signal="logs",processor="probabilistic_sampler/baseline"} 200
otelcol_processor_outgoing_items{otel_signal="logs",processor="probabilistic_sampler/baseline"} 16
# HELP otelcol_processor_probabilistic_sampler_count_logs_sampled Count of logs that were sampled or not [Development]
# TYPE otelcol_processor_probabilistic_sampler_count_logs_sampled counter
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="missing_randomness",sampled="false"} 100
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="trace_id_hash",sampled="false"} 84
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="trace_id_hash",sampled="true"} 16
```

Watch out for three non-obvious telemetry quirks in `v0.166.0` before you start grepping:

1. **No `_total` suffix and no `processor` label.** The Prometheus pull reader exposes `otelcol_processor_probabilistic_sampler_count_logs_sampled` verbatim with only `policy` and `sampled` labels. If a Collector runs multiple `probabilistic_sampler` instances across pipelines, correlate it with `otelcol_processor_incoming_items` and `otelcol_processor_outgoing_items` (which do carry `processor`).
2. **Collector `debug` logs do not print the offending application's `service.name`.** Enabling `level: debug` emits:

```text
2026-12-03T14:07:17.959Z	debug	probabilisticsamplerprocessor@v0.166.0/sampler_mode.go:488	logs sampler	{"resource": {"service.instance.id": "111718e3-ccb9-40ea-b652-0e5a10e4759e", "service.name": "otelcol-contrib", "service.version": "0.166.0"}, "otelcol.component.id": "probabilistic_sampler/baseline", "otelcol.component.kind": "processor", "otelcol.pipeline.id": "logs/baseline", "otelcol.signal": "logs", "error": "missing randomness"}
```

Notice that `"resource"` identifies the Collector process (`otelcol-contrib`), not the service whose log was refused. The `debug` line tells you *which pipeline*, *which processor instance*, and *which error*, not *which workload*.
3. **Default zap log sampling collapses bursts.** Even at `level: debug`, the Collector's internal logger samples repeated identical messages (only 10 lines appeared for our 100-record burst under default logging). In a staging reproduction, set `service.telemetry.logs.sampling.enabled: false` to capture every event.

## All Five Causes of `policy="missing_randomness"` in `v0.166.0`

Every test below was executed against `otel/opentelemetry-collector-contrib:0.166.0` and cross-checked against [`logsprocessor.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/logsprocessor.go), [`sampler_mode.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/sampler_mode.go), and [`pkg/sampling/randomness.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/sampling/randomness.go).

### 1. `equalizing` or `proportional` Mode Ignoring `from_attribute`

In [`config.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/config.go), `Config.Validate()` accepts `mode: equalizing` or `mode: proportional` alongside `from_attribute` without throwing an error or startup warning. At runtime, however, both modes execute `consistentTracestateCommon.randomnessFromLogRecord` in `logsprocessor.go:170-184`, which reads only `sampling.randomness` and `TraceID`. It never looks at `from_attribute`.

In our `v0.166.0` test (`mode: equalizing`, `sampling_percentage: 20`, `from_attribute: job.run_id`) with 100 traced logs and 100 traceless worker logs carrying `job.run_id`:

```text
otelcol_processor_incoming_items{otel_signal="logs",processor="probabilistic_sampler/eq"} 200
otelcol_processor_outgoing_items{otel_signal="logs",processor="probabilistic_sampler/eq"} 19
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="missing_randomness",sampled="false"} 100
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="trace_id_w3c",sampled="false"} 81
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="trace_id_w3c",sampled="true"} 19
```

`mode: proportional` behaved identically (100% of traceless logs refused as `missing_randomness`). Both modes require either a non-zero W3C `TraceID` or a valid 14-hex-character `sampling.randomness` string attribute (derived upstream via OTTL `SHA256` or stamped by an edge `hash_seed` Collector).

### 2. Malformed `sampling.randomness` (or `sampling.threshold`) and Wrong Attribute Types

`newLogRecordCarrier` in `logsprocessor.go:53-77` parses `sampling.randomness` with `sampling.RValueToRandomness` (`pkg/sampling/randomness.go:58-71`) and `sampling.threshold` with `sampling.TValueToThreshold` (`pkg/sampling/threshold.go:62-84`). Two implementation details make malformed attributes a subtle trap:

- **Parse errors poison even traced logs.** In `consistentTracestateCommon.randomnessFromLogRecord`, any parse error on `sampling.randomness` *or* `sampling.threshold` enters `if err != nil`, skipping `logRec.TraceID()` entirely and leaving `rnd` as `missingRandomnessMethod`. Every affected record increments `policy="missing_randomness", sampled="false"`, even when it carries a valid 16-byte `TraceID`. Unlike missing keys, these failures log at **`info` level**.
- **Non-string attribute types stay silent at `info`.** `recordCarrier.get` (`logsprocessor.go:45-51`) checks `if !ok || val.Type() != pcommon.ValueTypeStr { return "" }`. If an upstream SDK or OTTL rule writes `sampling.randomness` as an integer or bytes value instead of a string, no parse error is returned; traceless logs fall through silently to `debug`-only `"missing randomness"`.

Here are the exact `v0.166.0` results from sending batches of 10 logs into `mode: equalizing` (`sampling_percentage: 50`, `fail_closed: true`):

| Test input | Metric delta | Log level | Exact Collector error |
| --- | --- | --- | --- |
| `sampling.randomness: "abcdef123456"` (12 hex chars) | `policy="missing_randomness", sampled="false" +10` | `info` | `r-value must have 14 hex digits` |
| `sampling.randomness: "00112233445566778899aabbccddeeff"` (32-char TraceID copied in) | `policy="missing_randomness", sampled="false" +10` | `info` | `r-value must have 14 hex digits` |
| `sampling.randomness: "zzzzzzzzzzzzzz"` (14 non-hex chars) | `policy="missing_randomness", sampled="false" +10` | `info` | `strconv.ParseUint: parsing "zzzzzzzzzzzzzz": invalid syntax` |
| `sampling.randomness: 12345678901234` (`int64`, wrong type) | `policy="missing_randomness", sampled="false" +10` | `debug` only | `missing randomness` |
| Valid `TraceID` + `sampling.randomness: "bad"` | `policy="missing_randomness", sampled="false" +10` | `info` | `r-value must have 14 hex digits` |
| Valid `TraceID` + `sampling.threshold: "nothex"` (no `sampling.randomness`) | `policy="missing_randomness", sampled="false" +10` | `info` | `strconv.ParseUint: parsing "nothex": invalid syntax` |
| `sampling.randomness: "ABCDEF01234567"` (14 uppercase hex chars) | `policy="sampling_randomness", sampled="true" +10` | none | accepted by `strconv.ParseUint(..., 16, 64)` |

Sample verbatim `info` log from `v0.166.0` when `sampling.randomness` fails length validation:

```text
2026-12-03T13:58:15.313Z	info	probabilisticsamplerprocessor@v0.166.0/sampler_mode.go:490	logs sampler	{"resource": {"service.instance.id": "751275d1-accf-4da9-bbeb-a6f382330de5", "service.name": "otelcol-contrib", "service.version": "0.166.0"}, "otelcol.component.id": "probabilistic_sampler/equalizing", "otelcol.component.kind": "processor", "otelcol.pipeline.id": "logs/equalizing", "otelcol.signal": "logs", "error": "r-value must have 14 hex digits"}
```

### 3. `hash_seed` Mode With Unset, Empty, or Resource-Only `from_attribute`, or `attribute_source: record`

In `hash_seed` mode, `hashingSampler.randomnessFromLogRecord` (`logsprocessor.go:124-145`) has three frequent configuration mismatches that all surface identically as `debug`-only `"missing randomness"`:

- **Resource-only attribute.** Although the [processor README](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/README.md) mentions sampling pods using `service.instance.id`, the code calls `logRec.Attributes().Get(th.logsRandomnessSourceAttribute)` and never checks `Resource().Attributes()`. Sending 20 traceless logs with `service.instance.id` set only on the Resource resulted in **0/20 kept** (`policy="missing_randomness", sampled="false": +20`). Copying the attribute onto `log.attributes` via a `transform` processor fixes it (7/20 kept under `policy="service.instance.id"` at 50%).
- **Empty string or zero-byte attribute.** `getBytesFromValue` converts non-byte attributes via `AsString()` and requires `len(by) > 0`. Sending 20 traceless logs with `service.instance.id: ""` resulted in **0/20 kept** (`missing_randomness, sampled="false": +20`).
- **`attribute_source: record` on a mixed pipeline.** Setting `attribute_source: record` sets `logsTraceIDEnabled = false` (`sampler_mode.go:454`), turning off `TraceID` hashing completely. In our test (`attribute_source: record`, `from_attribute: job.run_id`, 20 traced API logs without `job.run_id` plus 20 traceless job logs), **all 20 traced API logs were refused** (`missing_randomness, sampled="false": +20`), while the job logs evaluated under `policy="job.run_id"`. Leave `attribute_source: traceID` (the default) on any pipeline receiving traced logs; it automatically falls back to `from_attribute` when `TraceID` is all zeros.

### 4. `fail_closed: false` Masking Drops Into 100% Pass-Through Bloat

In [`factory.go:35`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/factory.go#L35), `FailClosed` defaults to `true` (even though a stale Go doc comment in `config.go:72` still says it fails open).

When someone flips `fail_closed: false` to stop `missing_randomness` drops, the processor does **not** sample those records at `sampling_percentage`. It assigns `AlwaysSampleThreshold` (`0`) and forwards **100%** of them downstream. Re-running our 200-log mixed test (100 traced + 100 traceless at `sampling_percentage: 20`) with `fail_closed: false` produced:

```text
otelcol_processor_incoming_items{otel_signal="logs",processor="probabilistic_sampler/fail_open"} 200
otelcol_processor_outgoing_items{otel_signal="logs",processor="probabilistic_sampler/fail_open"} 116
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="missing_randomness",sampled="true"} 100
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="trace_id_hash",sampled="false"} 84
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="trace_id_hash",sampled="true"} 16
```

Instead of 20% volume, 58% of logs hit storage. Inspecting the exported traceless record in `debug` (`verbosity: detailed`) gives you a downstream fingerprint for fail-open bloat: `sampling.threshold` is stamped as `"0"` while `sampling.randomness` is absent:

```text
LogRecord #0
SeverityText: INFO
Body: Str(traceless fail-open 1)
Attributes:
     -> sampling.threshold: Str(0)
Trace ID: 
```

Watch out for one related masking effect if you configure `sampling_priority`: because `priorityFunc` runs after `consistencyCheck` (`sampler_mode.go:501`), a traceless `ERROR` log carrying numeric `sampling.priority: 100` still writes `"error": "missing randomness"` to `debug` logs, but increments `policy="sampling_priority", sampled="true"` in metrics (5/5 in our test) rather than `missing_randomness`.

### 5. Chaining `hash_seed` Twice and Mismatched Upstream Sampling Attributes

When an edge Collector runs `mode: hash_seed`, it stamps both `sampling.randomness` and `sampling.threshold` onto every surviving log record (`logsprocessor.go:162`, `sampler_mode.go:509`). If a downstream gateway Collector also runs `mode: hash_seed` (remember `hash_seed` is the default when `mode` is omitted), `hashingSampler.randomnessFromLogRecord` rejects every record carrying `sampling.randomness` with `ErrRandomnessInUse` (or `ErrThresholdInUse` if only `sampling.threshold` is present).

Here is the diagnostic twist when tier 1 strips its temporary fallback key before forwarding to tier 2:

```mermaid
sequenceDiagram
    participant App as Worker (traceless)
    participant Edge as Edge Collector (hash_seed 50%)
    participant Strip as transform (delete job.run_id)
    participant GWBad as Gateway (hash_seed 20%)
    participant GWGood as Gateway (equalizing 20%)

    App->>Edge: Log with job.run_id=run-001 (no TraceID)
    Edge->>Strip: Kept log + sampling.randomness + sampling.threshold=8
    Strip->>GWBad: Log with sampling.randomness (no TraceID, no job.run_id)
    Note over GWBad: rnd stays missing_randomness and err=ErrRandomnessInUse
    GWBad-->>GWBad: Drops 100% (policy=missing_randomness, sampled=false)
    Strip->>GWGood: Same log sent to equalizing gateway
    Note over GWGood: Reads sampling.randomness, raises threshold to cccd
    GWGood-->>GWGood: Keeps ~20% (policy=sampling_randomness, sampled=true)
```

Because `job.run_id` was removed after tier 1, `gw_bad` leaves `rnd` as `missing_randomness` *and* sets `err = ErrRandomnessInUse`. In our `v0.166.0` test (20 traced + 20 traceless job logs -> edge `hash_seed` 50% -> `transform/strip_key` -> gateway `hash_seed` 20%):

- Edge kept 15/40 logs (13 traced + 2 traceless).
- Gateway dropped **15/15** (`outgoing_items: 0`): the 13 traced logs incremented `policy="trace_id_hash", sampled="false"`, and the 2 traceless logs incremented **`policy="missing_randomness", sampled="false"`**.
- All 15 emitted the exact `debug` error at `sampler_mode.go:488`:

```text
2026-12-03T14:30:55.984Z	debug	probabilisticsamplerprocessor@v0.166.0/sampler_mode.go:488	logs sampler	{"resource": {"service.instance.id": "e6d163c3-252a-487e-b2ee-a4095bf3683d", "service.name": "otelcol-contrib", "service.version": "0.166.0"}, "otelcol.component.id": "probabilistic_sampler/gw_bad", "otelcol.component.kind": "processor", "otelcol.pipeline.id": "logs/chain", "otelcol.signal": "logs", "error": "item has sampling randomness, equalizing or proportional mode recommended"}
```

Similarly, sending 10 traceless logs carrying only `sampling.threshold: "8"` into `hash_seed` incremented `policy="missing_randomness", sampled="false": +10` with `"error": "item has sampling threshold, equalizing or proportional mode recommended"`. Switching the gateway to `mode: equalizing` dropped `missing_randomness` to zero and equalized the stream cleanly under `policy="sampling_randomness"`.

Finally, if an upstream component writes inconsistent `sampling.threshold` and `sampling.randomness` values where `threshold > randomness` (for example `sampling.threshold: "8"` paired with `sampling.randomness: "10000000000000"`), `equalizing` and `proportional` modes fail `consistencyCheck` (`sampler_mode.go:364-369`), clear `sampling.threshold`, log `"inconsistent arriving threshold: item should not have been sampled"` at `debug`, and refuse 10/10 records under `policy="sampling_randomness", sampled="false"`. That drop does **not** increment `missing_randomness`, so checking `debug` logs prevents confusing inconsistent upstream thresholds with missing randomness.

### Quick Diagnostic Reference Matrix (`v0.166.0`)

| Metric signature | Log level | Exact Collector error string | Root cause | Fix |
| --- | --- | --- | --- | --- |
| `policy="missing_randomness", sampled="false"` | `debug` (`:488`) | `missing randomness` | Empty `TraceID` with no usable fallback, `from_attribute` ignored in `equalizing`/`proportional`, resource-only/empty `from_attribute`, `attribute_source: record`, or non-string `sampling.randomness` | Coalesce fallback key in OTTL (`hash_seed`), derive 14-hex string `sampling.randomness` (`equalizing`/`proportional`), or fix `attribute_source: traceID` |
| `policy="missing_randomness", sampled="false"` | `info` (`:490`) | `r-value must have 14 hex digits` / `t-value exceeds 14 hex digits` / `strconv.ParseUint: ... invalid syntax` | Malformed string in `sampling.randomness` or `sampling.threshold` (poisons even traced logs) | Fix upstream emitter or strip/recompute invalid `sampling.*` attributes in `transform` before sampling |
| `policy="missing_randomness", sampled="true"` | `debug` (`:488`) or `info` (`:490`) | Any of the above | `fail_closed: false` passing 100% of errored logs through (stamps `sampling.threshold: "0"` on traceless records; parse and in-use errors pass through without updating `sampling.threshold` because the carrier is cleared) | Fix underlying randomness source, then restore `fail_closed: true` |
| `policy="missing_randomness"` or `trace_id_hash`, `sampled="false"` (100% drop) | `debug` (`:488`) | `item has sampling randomness, equalizing or proportional mode recommended` (or `... threshold ...`) | Two `hash_seed` tiers chained, or `sampling.randomness` / `sampling.threshold` pre-populated ahead of `hash_seed` | Switch downstream tier to `mode: equalizing` or `mode: proportional` |
| `policy="sampling_randomness"` or `trace_id_w3c`, `sampled="false"` (100% drop) | `debug` (`:488`) | `inconsistent arriving threshold: item should not have been sampled` | Upstream `sampling.threshold` exceeds the record's randomness | Do not mutate `sampling.randomness` without clearing `sampling.threshold`; verify upstream threshold encoding |

## Step-by-Step Live Diagnostic Runbook

When log volume drops or spikes unexpectedly in production, follow these four steps in order without disrupting live log delivery.

### Step 1: Quantify Drops vs Fail-Open Pass-Through on `/metrics`

Scrape one affected Collector pod's internal telemetry port and compare `incoming_items`, `outgoing_items`, and `count_logs_sampled`:

```bash
curl -s http://localhost:8888/metrics | grep -E \
  "otelcol_processor_(incoming|outgoing)_items\{.*probabilistic_sampler|otelcol_processor_probabilistic_sampler_count_logs_sampled"
```

- If `policy="missing_randomness", sampled="false"` is rising, records are being **refused and dropped** (`fail_closed: true`).
- If `policy="missing_randomness", sampled="true"` is rising, records are **bypassing sampling at 100%** (`fail_closed: false`), inflating storage cost.
- Check `otelcol_processor_outgoing_items / otelcol_processor_incoming_items` per `processor` label to identify which pipeline instance has an abnormal ratio.

### Step 2: Check Existing `info` Logs Before Changing Config

Search current Collector logs for `probabilisticsamplerprocessor` or `logs sampler`:

```bash
kubectl logs -l app=otel-collector --since=15m | grep "logs sampler" | head -n 20
```

- **Matches found at `info` (`sampler_mode.go:490`):** You have malformed `sampling.randomness` or `sampling.threshold` strings. The error text tells you whether it is a length violation or non-hex syntax error, and `otelcol.component.id` / `otelcol.pipeline.id` names the exact processor.
- **No matches at `info`:** Enable `service.telemetry.logs.level: debug` on one canary Collector replica (adding `sampling.enabled: false` only for brief low-volume captures) and re-run the grep. Check the `"error"` field to distinguish `"missing randomness"` from `"item has sampling randomness..."`, `"item has sampling threshold..."`, or `"inconsistent arriving threshold..."`.

### Step 3: Pinpoint the Offending `service.name` With a Side Tap

Because neither `count_logs_sampled` nor the Collector's `debug` log prints the offending workload's `service.name`, attach a non-invasive side pipeline to the same `otlp` receiver on a canary Collector. The `count` connector below (tested on `otelcol-contrib v0.166.0`) emits a Prometheus counter grouped by `service.name` and `k8s.pod.name` for every traceless log lacking a valid 14-hex `sampling.randomness`, while an optional `filter` + `debug` tap prints a tiny sampled snapshot of offending records:

```yaml
connectors:
  count/missing_rnd:
    logs:
      diag.logs.missing_randomness:
        description: Traceless logs lacking valid sampling.randomness by service
        conditions:
          - log.trace_id.string == "00000000000000000000000000000000" and (log.attributes["sampling.randomness"] == nil or not IsString(log.attributes["sampling.randomness"]) or not IsMatch(log.attributes["sampling.randomness"], "^[0-9a-fA-F]{14}$"))
        attributes:
          - key: service.name
            default_value: unknown
          - key: k8s.pod.name
            default_value: unknown

processors:
  filter/missing_rnd_tap:
    error_mode: ignore
    logs:
      log_record:
        # Filter drops matching records; keep only traceless logs for inspection.
        - log.trace_id.string != "00000000000000000000000000000000"

exporters:
  prometheus/diag:
    endpoint: 0.0.0.0:8889
  debug/tap:
    verbosity: detailed
    sampling_initial: 2
    sampling_thereafter: 100

service:
  pipelines:
    # Existing production logs pipeline stays untouched
    logs:
      receivers: [otlp]
      processors: [probabilistic_sampler, batch]
      exporters: [otlp_http]
    # Non-invasive diagnostic side-taps
    logs/diag_count:
      receivers: [otlp]
      exporters: [count/missing_rnd]
    metrics/diag_count:
      receivers: [count/missing_rnd]
      exporters: [prometheus/diag]
    logs/diag_tap:
      receivers: [otlp]
      processors: [filter/missing_rnd_tap]
      exporters: [debug/tap]
```

Keep the `not IsString(...)` check in the condition above: OTTL's `IsMatch` coerces 14-digit integers like `12345678901234` into strings before regex matching, whereas `probabilistic_sampler` ignores non-string `sampling.randomness` attributes. If your pipeline runs `mode: hash_seed` with a `from_attribute` (for example `job.run_id`), extend the `count` condition with `and (log.attributes["job.run_id"] == nil or log.attributes["job.run_id"] == "")`. If `info` logs (`sampler_mode.go:490`) already showed parse errors, add a second `conditions` entry without the zero-`TraceID` guard so traced logs poisoned by malformed `sampling.randomness` or `sampling.threshold` strings are counted too. Notice also that an unset OTLP `TraceID` evaluates in OTTL to 32 hex zeros (`"00000000000000000000000000000000"`), not `""`.

Scraping `http://localhost:8889/metrics` in our `v0.166.0` reproduction (20 traced `checkout-api` logs, 15 traceless `billing-cron` logs, and 7 `kafka-consumer` logs carrying malformed `sampling.randomness: "short"`) named the exact culprits in seconds:

```text
# HELP diag_logs_missing_randomness_total Traceless logs lacking valid sampling.randomness by service
# TYPE diag_logs_missing_randomness_total counter
diag_logs_missing_randomness_total{job="billing-cron",k8s_pod_name="billing-cron-0",otel_scope_name="github.com/open-telemetry/opentelemetry-collector-contrib/connector/countconnector",otel_scope_schema_url="",otel_scope_version="",service_name="billing-cron"} 15
diag_logs_missing_randomness_total{job="kafka-consumer",k8s_pod_name="kafka-c-3",otel_scope_name="github.com/open-telemetry/opentelemetry-collector-contrib/connector/countconnector",otel_scope_schema_url="",otel_scope_version="",service_name="kafka-consumer"} 7
```

`checkout-api` stayed at zero, while `billing-cron` and `kafka-consumer` jumped straight to the top, and `debug/tap` showed the exact attribute map (`sampling.randomness: "short"` vs absent keys). Remove the side-tap pipelines once you finish triage.

### Step 4: Apply the Fix and Verify Downstream Telemetry

After rolling out your fix (coalescing fallback keys in OTTL, switching a gateway tier to `equalizing`, or fixing malformed upstream attributes), verify three checkpoints:

1. `rate(otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="missing_randomness"}[5m])` drops to `0` for both `sampled="false"` and `sampled="true"`.
2. `otelcol_processor_outgoing_items / otelcol_processor_incoming_items` settles near your configured `sampling_percentage` (accounting for any `sampling_priority` keep-all overrides).
3. In your observability backend, such as [OneUptime](https://oneuptime.com/docs/telemetry/open-telemetry) receiving logs via `otlp_http`, spot-check recently ingested logs from the previously affected services and verify they carry a real threshold (`sampling.threshold: "ccd"` at 20% `hash_seed` or `"cccd"` in `equalizing`) rather than `"0"` from fail-open pass-through. Note that if your traces use `tail_sampling` instead of head sampling, `probabilistic_sampler` makes independent per-record decisions and cannot mirror tail-sampling outcomes ([Collector Contrib Discussion #45857](https://github.com/open-telemetry/opentelemetry-collector-contrib/discussions/45857)).

## Troubleshooting Decision Tree

Use this decision tree during incident triage to jump straight from the symptom to the root cause:

```mermaid
flowchart TD
    S["Unexpected log drops or volume spike on probabilistic_sampler"] --> M["Scrape /metrics: check policy=missing_randomness"]
    M -->|"missing_randomness == 0"| OTHER["Check debug logs for ErrRandomnessInUse, ErrThresholdInUse, or ErrInconsistentArrivingTValue under trace_id_hash or sampling_randomness"]
    M -->|"missing_randomness, sampled=true > 0"| FO["fail_closed is false: 100% pass-through bloat"]
    FO --> INFO
    M -->|"missing_randomness, sampled=false > 0"| INFO{"Any INFO logs at sampler_mode.go:490?"}
    INFO -->|"Yes: r-value / t-value / ParseUint error"| MAL["Malformed sampling.randomness or sampling.threshold string (can drop traced logs too)"]
    INFO -->|"No: silent at INFO"| DBG["Enable DEBUG on canary; check sampler_mode.go:488 error"]
    DBG -->|"item has sampling randomness or threshold"| CHAIN["Chained hash_seed tier -> switch downstream tier to equalizing or proportional"]
    DBG -->|"missing randomness"| MODE{"Which sampler mode?"}
    MODE -->|"equalizing or proportional"| EQ["from_attribute is ignored OR sampling.randomness has non-string type -> derive 14-hex string in OTTL or use edge hash_seed"]
    MODE -->|"hash_seed"| HS{"attribute_source == record?"}
    HS -->|"Yes"| REC["TraceID hashing disabled -> switch to attribute_source: traceID"]
    HS -->|"No (traceID)"| ATTR["from_attribute missing, empty string, or Resource-only -> promote/coalesce onto log.attributes via transform"]
```

## Prometheus Alert Rules for `missing_randomness` Spikes

Do not wait for an on-call engineer to notice missing logs during an outage or a billing alert at the end of the month. Alert on both `sampled="false"` (silent data refusal) and `sampled="true"` (fail-open ingestion bloat) from the Collector's internal metrics:

```yaml
groups:
  - name: otel-collector-probabilistic-log-sampler
    rules:
      - alert: OtelCollectorLogSamplerMissingRandomnessDrops
        expr: |
          sum by (job, instance) (
            rate(otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="missing_randomness",sampled="false"}[5m])
          ) > 0
          and
          (
            sum by (job, instance) (
              rate(otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="missing_randomness",sampled="false"}[5m])
            )
            /
            clamp_min(
              sum by (job, instance) (
                rate(otelcol_processor_probabilistic_sampler_count_logs_sampled[5m])
              ),
              1e-9
            )
          ) > 0.01
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "OTel Collector refusing logs due to missing_randomness ({{ $labels.instance }})"
          description: "More than 1% of log records on {{ $labels.instance }} are being dropped with policy=missing_randomness under fail_closed=true. Check info logs for parse errors, or enable debug and attach a count connector side-tap to identify the offending service.name."

      - alert: OtelCollectorLogSamplerFailOpenBloat
        expr: |
          sum by (job, instance) (
            rate(otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="missing_randomness",sampled="true"}[5m])
          ) > 0
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "OTel Collector passing traceless logs unsampled via fail_closed=false ({{ $labels.instance }})"
          description: "Logs hitting policy=missing_randomness on {{ $labels.instance }} are passing through at 100% instead of being sampled (traceless records are stamped with sampling.threshold=0). Fix the randomness source and restore fail_closed=true."
```

If you ship Collector internal telemetry to [OneUptime](https://oneuptime.com/docs/telemetry/open-telemetry) over OTLP alongside your application logs, you can chart `otelcol_processor_probabilistic_sampler_count_logs_sampled` by `policy` and `sampled` and configure alert monitors on the same thresholds so silent log refusals and fail-open cost spikes surface before they blind an incident response.

Treating `policy="missing_randomness"` as a first-class pipeline health metric, bisecting `info` parse errors against `debug`-only `samplerError` conditions, and using a temporary `count` connector side-tap to name offending services turns the alpha probabilistic log sampler from a silent black box into a predictable, observable pipeline.
