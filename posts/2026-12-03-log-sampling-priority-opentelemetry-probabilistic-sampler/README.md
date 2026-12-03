# Set Percentage-Based Log Priorities in OTel Probabilistic Sampler

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, Logging, Sampling, Observability

Description: Configure per-log percentage overrides with sampling_priority in OpenTelemetry Collector probabilistic_sampler, avoiding silent fallbacks and 0% base-rate bugs.

You want one OpenTelemetry Collector logs pipeline to apply tiered retention: keep 1% of `DEBUG` logs, 5% of routine `INFO`, 25% of `WARN`, 50% for enterprise tenants, and 100% of `ERROR`, `FATAL`, and audit logs. You wire up `probabilistic_sampler` with `sampling_priority: sampling.priority` based on the [processor README](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/README.md#sampling-priority), deploy it, and hit three silent surprises with zero warnings at `info` log level:

- Health-check logs tagged `sampling.priority = 0` are not dropped; they keep flowing at your base `sampling_percentage`.
- Error logs carrying a string `"100"` or an unclipped value like `150` drop to your base rate instead of surviving at 100%.
- Setting `sampling_percentage: 0` to drop untagged logs while assigning `sampling.priority = 10` to warnings sends 100% of those warnings to storage.

In OpenTelemetry Collector Contrib [`v0.166.0`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/metadata.yaml), `probabilistic_sampler` is `beta` for traces and `alpha` for logs. Unlike traces (where the hardcoded `sampling.priority` attribute is a binary OpenTracing switch: `0` drops and `> 0` keeps 100%), logs `sampling_priority` accepts a configurable attribute name carrying a numeric percentage override in `(0, 100]`. As discussed in [Issue #38469](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/38469), this lets an OTTL `transform` processor assign per-record probabilities ahead of a single sampler.

Making it reliable in production requires working with what [`logsprocessor.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/logsprocessor.go) and [`pkg/sampling/probability.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/sampling/probability.go) actually execute, not what the README promises.

## How `sampling_priority` Works in `v0.166.0`

Every log record enters `commonShouldSampleLogic` in [`sampler_mode.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/sampler_mode.go). The processor first extracts 56 bits of randomness, runs consistency and error checks (`fail_closed`), calculates the mode's base threshold, and only then invokes `logsProcessor.priorityFunc`.

```mermaid
flowchart TD
    A["Log record arrives"] --> B["Extract randomness and carrier (mode-specific)"]
    B --> C{"Consistency or parse error?"}
    C -->|"Yes + fail_closed: true"| D["threshold = NeverSample (0%)"]
    C -->|"Yes + fail_closed: false"| E["threshold = AlwaysSample (100%)"]
    C -->|"No"| F["threshold = sampler.decide(carrier)"]
    D --> G["priorityFunc: lookup log.attributes[sampling_priority]"]
    E --> G
    F --> G
    G --> H{"Numeric int or double in (0, 100]?"}
    H -->|"No (absent, 0, negative, over 100, string, bool)"| I["Keep current threshold and original policy name"]
    H -->|"Yes"| J["Unconditionally replace threshold via ProbabilityToThresholdWithPrecision"]
    J --> K["Override metric policy label to sampling_priority"]
    I --> L{"threshold at or below randomness?"}
    K --> L
    L -->|"True"| M["Keep log and update sampling.threshold (if not lowering threshold)"]
    L -->|"False"| N["Drop log record"]
```

Look closely at [`logsprocessor.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/logsprocessor.go) lines 240-271:

```go
func (lsp *logsProcessor) priorityFunc(logRec plog.LogRecord, rnd randomnessNamer, threshold sampling.Threshold) (randomnessNamer, sampling.Threshold) {
	// Note: in logs, unlike traces, the sampling priority
	// attribute is interpreted as a request to be sampled.
	if lsp.samplingPriority != "" {
		priorityThreshold, has := lsp.logRecordToPriorityThreshold(logRec)
		if has {
			threshold = priorityThreshold
			rnd = newSamplingPriorityMethod(rnd.randomness()) // override policy name
		}
	}
	return rnd, threshold
}

func (lsp *logsProcessor) logRecordToPriorityThreshold(logRec plog.LogRecord) (sampling.Threshold, bool) {
	if localPriority, ok := logRec.Attributes().Get(lsp.samplingPriority); ok {
		// Potentially raise the sampling probability to minProb
		minProb := 0.0
		switch localPriority.Type() {
		case pcommon.ValueTypeDouble:
			minProb = localPriority.Double() / 100.0
		case pcommon.ValueTypeInt:
			minProb = float64(localPriority.Int()) / 100.0
		}
		if minProb != 0 {
			if th, err := sampling.ProbabilityToThresholdWithPrecision(minProb, lsp.precision); err == nil {
				// The record has supplied a valid alternative sampling probability
				return th, true
			}
		}
	}
	return sampling.NeverSampleThreshold, false
}
```

Despite the inline Go comment about raising probability, `threshold = priorityThreshold` is an unconditional assignment. That means `sampling_priority` overrides `sampling_percentage` in **both directions**: you can lower noisy `DEBUG` logs below the base rate and raise `WARN`, VIP, and `ERROR` logs above it.

Running `otelcol-contrib v0.166.0` locally (`mode: hash_seed`, `sampling_percentage: 10`, `hash_seed: 42`, `sampling_priority: sampling.priority`) against 500 traced logs split across five tiers confirms bidirectional overrides and per-tier threshold stamping:

```text
debug_2pct          (priority=2):    kept=  2/100  sampling.threshold=fae14
info_default_10pct  (absent):        kept= 15/100  sampling.threshold=e668
warn_25.5pct        (priority=25.5): kept= 31/100  sampling.threshold=beb8
vip_50pct           (priority=50):   kept= 54/100  sampling.threshold=8
error_100pct        (priority=100):  kept=100/100  sampling.threshold=0

otelcol_processor_incoming_items{otel_signal="logs",processor="probabilistic_sampler"} 500
otelcol_processor_outgoing_items{otel_signal="logs",processor="probabilistic_sampler"} 202
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="sampling_priority",sampled="false"} 213
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="sampling_priority",sampled="true"} 187
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="trace_id_hash",sampled="false"} 85
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="trace_id_hash",sampled="true"} 15
```

All 400 logs carrying a valid priority attribute are accounted for under `policy="sampling_priority"` (187 kept + 213 dropped), while the 100 untagged `INFO` logs fall through to `policy="trace_id_hash"` (15 kept + 85 dropped).

## Type, Range, and README Traps Reproduced Live

In [`pkg/sampling/probability.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/sampling/probability.go), `ProbabilityToThresholdWithPrecision` enforces `MinSamplingProbability <= prob <= 1`, where `MinSamplingProbability = 1 / 2^56` (roughly `1.39e-15%`). Combined with `logsprocessor.go`, any attribute value outside `(0, 100]` or with a non-numeric type causes `logRecordToPriorityThreshold` to return `has = false` and silently fall back to the processor's base `sampling_percentage`.

That implementation directly contradicts the `v0.166.0` [processor README](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/README.md#sampling-priority) in two critical places (`0` and `> 100`). To verify every boundary case, we sent the exact same 100 traced logs through `otelcol-contrib v0.166.0` (`mode: hash_seed`, `sampling_percentage: 20`, `hash_seed: 42`) with each priority value in turn:

| Input on `sampling.priority` | README claim (`v0.166.0`) | Measured kept (`v0.166.0`) | Stamped `sampling.threshold` | Metric `policy` label | Actual behavior |
| --- | --- | --- | --- | --- | --- |
| Absent (baseline) | Base 20% | 17/100 | `ccd` | `trace_id_hash` | Normal base-rate sampling |
| Int `0` | 0% (never sample) | **17/100** | `ccd` | `trace_id_hash` | **Silently ignored** (`if minProb != 0` skips it) |
| Double `0.0` | 0% (never sample) | **17/100** | `ccd` | `trace_id_hash` | **Silently ignored** (falls back to 20%) |
| Int `-10` | Unspecified | **17/100** | `ccd` | `trace_id_hash` | **Silently ignored** (`ErrProbabilityRange`) |
| Int `150` | 100% (`>= 100`) | **17/100** | `ccd` | `trace_id_hash` | **Silently ignored** (`1.5 > 1`, does not clamp) |
| Double `100.5` | 100% (`>= 100`) | **17/100** | `ccd` | `trace_id_hash` | **Silently ignored** (falls back to 20%) |
| String `"100"` | Unspecified | **17/100** | `ccd` | `trace_id_hash` | **Silently ignored** (`ValueTypeStr` not parsed) |
| Bool `true` | Unspecified | **17/100** | `ccd` | `trace_id_hash` | **Silently ignored** |
| Double `1e-16` | Unspecified | **17/100** | `ccd` | `trace_id_hash` | **Silently ignored** (below `100 / 2^56`) |
| Resource attr `100` | Unspecified | **17/100** | `ccd` | `trace_id_hash` | **Silently ignored** (reads log record attrs only) |
| Double `5.5` | 5.5% | 3/100 | `f1eb8` | `sampling_priority` | Valid override (lowers below base 20%) |
| Int `20` | 20% | 17/100 | `cccd` | `sampling_priority` | Valid override (4-hex-digit precision vs 14-bit `ccd`) |
| Double `50.0` | 50% | 50/100 | `8` | `sampling_priority` | Valid override |
| Int `100` | 100% | 100/100 | `0` | `sampling_priority` | Valid override (`AlwaysSampleThreshold`) |

Engineers moving from traces to logs often get tripped up because [`tracesprocessor.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/tracesprocessor.go) parses `sampling.priority` differently:

| Behavior (`v0.166.0`) | Traces (`tracesprocessor.go`) | Logs (`logsprocessor.go`) |
| --- | --- | --- |
| Attribute name | Hardcoded `sampling.priority` | Configurable via `sampling_priority` |
| Value `0` or `0.0` | Drops 100% (`NeverSampleThreshold`) | **Ignored; falls back to `sampling_percentage`** |
| Positive values (`1`, `25`, `150`) | All keep 100% (`AlwaysSampleThreshold`) | `(0, 100]` sets percentage; `> 100` is **ignored** |
| String `"100"` / `"0"` | Parsed via `strconv.ParseFloat` | **Ignored** (only `int` and `double` accepted) |
| Resource attributes | Ignored (span attributes only) | Ignored (log record attributes only) |

Because `0` never drops a log record in `v0.166.0`, never use `sampling_priority` to discard noisy routes or health checks. Place a [`filter` processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/filterprocessor/README.md) ahead of `probabilistic_sampler` to drop 0% traffic cleanly.

## Three Subtle Interactions That Break Production Pipelines

Even when every priority attribute is a valid numeric value in `(0, 100]`, three interactions inside `sampler_mode.go` and `logsprocessor.go` can cause unexpected 100% pass-throughs or silent error drops.

### 1. The `sampling_percentage: 0` Trap (`neverSampler` Keeps 100% of Fractional Priorities)

A common pattern is setting `sampling_percentage: 0` to drop all untagged logs while relying on `sampling_priority` to keep `DEBUG` at 1%, `WARN` at 10%, and `ERROR` at 100%.

Do not do this in `v0.166.0`. When `sampling_percentage` is `0` (or in `hash_seed` mode when `uint32(pct * 163.84) == 0`, such as `0.001`), `makeSampler` returns `&neverSampler{}`. Look at `neverSampler.randomnessFromLogRecord` in [`logsprocessor.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/logsprocessor.go) lines 115-120:

```go
func (*neverSampler) randomnessFromLogRecord(logRec plog.LogRecord) (randomnessNamer, samplingCarrier, error) {
	// We return a fake randomness value, since it will not be used.
	// This avoids a consistency check error for missing randomness.
	lrc, err := newLogRecordCarrier(logRec)
	return newSamplingPriorityMethod(sampling.AllProbabilitiesRandomness), lrc, err
}
```

`AllProbabilitiesRandomness` is `0xffffffffffffff` (the maximum 56-bit value, `2^56 - 1`). Because `neverSampler` skips hashing the `TraceID` and `from_attribute`, every log with any valid fractional `sampling_priority` passes `threshold <= 0xffffffffffffff` and survives at **100%**.

We reproduced this in `otelcol-contrib v0.166.0` across all three modes at `sampling_percentage: 0` and in `hash_seed` at `0.001` (400 traced logs per mode: 100 untagged, 100 at priority `1`, 100 at priority `10`, 100 at priority `100`):

```text
mode=hash_seed    pct=0     : no_prio=0/100, prio_1=100/100 (th=fd70a), prio_10=100/100 (th=e666), prio_100=100/100 (th=0)
mode=equalizing   pct=0     : no_prio=0/100, prio_1=100/100 (th=fd70a), prio_10=100/100 (th=e666), prio_100=100/100 (th=0)
mode=proportional pct=0     : no_prio=0/100, prio_1=100/100 (th=fd70a), prio_10=100/100 (th=e666), prio_100=100/100 (th=0)
mode=hash_seed    pct=0.001 : no_prio=0/100, prio_1=100/100 (th=fd70a), prio_10=100/100 (th=e666), prio_100=100/100 (th=0)

otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="sampling_priority",sampled="false"} 100
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="sampling_priority",sampled="true"} 300
```

Notice two extra pitfalls in that output: `prio_1` and `prio_10` are stamped with `fd70a` (1%) and `e666` (10%) even though 100% of them passed through (creating a 100x and 10x error in adjusted counts), and the 100 dropped untagged logs are also labeled `policy="sampling_priority"` because `neverSampler` returns `newSamplingPriorityMethod(...)`.

**Fix:** Always set `sampling_percentage` to a positive default tier rate (for example `5`, and at least `0.01` in `hash_seed` mode so `uint32(pct * 163.84) >= 1`), and use `filter` ahead of `probabilistic_sampler` to drop log classes you want at 0%.

### 2. Missing Randomness and `fail_closed`: 100% Rescues Errors, Fractional Priorities Leak 100%

In `commonShouldSampleLogic`, `priorityFunc` runs **after** `fail_closed`. What happens when a traceless log (all-zero `TraceID`, no `from_attribute`) arrives with a priority attribute?

In `sampler_mode.go`, `missingRandomnessMethod.randomness()` also returns `AllProbabilitiesRandomness` (`0xffffffffffffff`). That creates a split behavior:

- **With `sampling.priority = 100`:** `priorityFunc` overrides `fail_closed: true` and keeps 100% of traceless `ERROR` logs (`sampling.threshold: "0"`). That is desirable for critical errors.
- **With any fractional priority (such as `25` for `WARN`):** `0xc0000000000000 <= 0xffffffffffffff` is always true. Regardless of whether `fail_closed` is `true` or `false`, **100% of traceless logs pass through** and get stamped with `sampling.threshold: "c"` (claiming 25% sampling) and no `sampling.randomness`.

Reproducing this in `v0.166.0` with 300 traceless logs (`sampling_percentage: 20`, `hash_seed: 42`):

```text
fail_closed=true,  no from_attribute     : no_prio=  0/100, prio_25=100/100 (th=c, has_rnd=0),  prio_100=100/100 (th=0, has_rnd=0)
fail_closed=false, no from_attribute     : no_prio=100/100, prio_25=100/100 (th=c, has_rnd=0),  prio_100=100/100 (th=0, has_rnd=0)
fail_closed=true,  from_attribute=job.run_id : no_prio= 23/100, prio_25= 26/100 (th=c, has_rnd=26), prio_100=100/100 (th=0, has_rnd=100)
```

If you use fractional `sampling_priority` tiers on traceless logs (cron jobs, queue workers, daemon logs), you must supply a valid randomness key so `probabilistic_sampler` hashes real entropy instead of `AllProbabilitiesRandomness`. See our dedicated guide on [choosing a fallback key for logs without trace IDs](https://oneuptime.com/blog/post/2026-12-03-fallback-key-opentelemetry-probabilistic-log-sampler/view) for selecting and coalescing fallback attributes without breaking multi-line workflows.

### 3. `hash_seed`, `equalizing`, and `proportional` in Multi-Tier Pipelines

On fresh traced logs with no incoming `sampling.threshold`, `sampling_priority` behaves identically across `hash_seed`, `equalizing`, and `proportional`: it replaces the base threshold in both directions. In our `v0.166.0` single-tier test at `sampling_percentage: 20` on 400 traced logs, both `equalizing` and `proportional` kept the exact same records: 8/100 at `priority=5` (`f3333`), 25/100 at default 20% (`cccd`), 52/100 at `priority=50` (`8`), and 100/100 at `priority=100` (`0`).

When logs pass through **two Collector tiers** (for example, an edge Collector running `hash_seed` into a central gateway running `equalizing` or `proportional`), three rules govern how `sampling_priority` interacts with an incoming `sampling.threshold`:

| Tier 2 configuration | Incoming `sampling.threshold` | Tier 2 `sampling.priority` | Measured Tier 2 result (`v0.166.0`) | Why |
| --- | --- | --- | --- | --- |
| `proportional` (50%) | `8` (50%, 200 surviving logs) | Absent | 98/200 kept, `sampling.threshold: "c"` | Multiplies `50% * 50% = 25%` |
| `proportional` (50%) | `8` (50%, 200 surviving logs) | `25` | **98/200 kept, `sampling.threshold: "c"`** | `priorityFunc` sets an **absolute** 25% threshold, not `50% * 25% = 12.5%` |
| `equalizing` (20%) or `proportional` (50%) | `8` (50%, 200 surviving logs) | `100` | 200/200 kept, **`sampling.threshold: "8"` preserved** | `updateThreshold` refuses to lower an existing threshold (`cannot raise existing sampling probability` at `debug` level) |
| `equalizing` (20%) | `0` (100% `ERROR` from Tier 1) | **Stripped at Tier 1** | **21/100 kept (`cccd`)** | Gateway sees `threshold="0"` with no priority override and downsamples errors to 20% |
| `equalizing` (20%) | `0` (100% `ERROR` from Tier 1) | **Preserved (`100`) for Tier 2** | **100/100 kept (`0`)** | Gateway applies `sampling_priority` override and keeps all errors |

That last row is a frequent multi-tier incident. Deleting `sampling.priority` at the edge Collector leaves `ERROR` logs stamped with `sampling.threshold: "0"` (100%), which tells a downstream `equalizing: 20` gateway "this log has not been sampled down to 20% yet."

```mermaid
flowchart LR
    subgraph Bad["Strip priority too early (drops 79% of ERRORs)"]
        E1["Edge (hash_seed 50% + priority=100)"] -->|"th=0, priority deleted"| G1["Gateway (equalizing 20%)"]
        G1 -->|"21/100 ERRORs (th=cccd)"| O1["Backend"]
    end

    subgraph Good["Keep priority until final sampling tier"]
        E2["Edge (hash_seed 50% + priority=100)"] -->|"th=0, priority=100"| G2["Gateway (equalizing 20% + priority=100)"]
        G2 -->|"cleanup priority"| O2["Backend (100/100 ERRORs, th=0)"]
    end
```

In our live chained `v0.166.0` test (Edge `hash_seed` 50% into Gateway `equalizing` 20% on 100 `INFO` + 100 `ERROR` logs), stripping `sampling.priority` at the edge dropped `ERROR` logs down to **21/100** (`cccd`), while keeping `sampling.priority` until the gateway cleanup processor kept **100/100 `ERROR` logs** (`0`) and equalized `INFO` logs to 17/100 (`cccd`) with zero leaked priority attributes.

When Tier 2 receives logs already sampled at 50% (`sampling.threshold: "8"`) with `sampling.priority: 100`, `updateThreshold` logs at `debug` level and leaves `sampling.threshold: "8"` untouched because Tier 2 cannot recover the 50% already dropped upstream:

```text
2026-12-03T14:33:18.517Z	debug	probabilisticsamplerprocessor@v0.166.0/sampler_mode.go:513	logs sampler	{"otelcol.component.id": "probabilistic_sampler", "otelcol.signal": "logs", "error": "cannot raise existing sampling probability"}
```

## Production Configuration: OTTL Priority Rules, Cleanup, and OneUptime Export

Put all of these pieces together into one deterministic pipeline: drop 0% noise with `filter`, assign numeric priorities in `(0, 100]` with `transform/priority` (ordered lowest to highest so critical overrides always win), sample with a positive base `sampling_percentage`, strip internal routing attributes after the final sampling tier, and export to [OneUptime](https://oneuptime.com/docs/telemetry/open-telemetry).

```mermaid
flowchart LR
    IN["OTLP Logs"] --> FLT["filter/drop_noise (drop 0% routes)"]
    FLT --> TR1["transform/priority (fallback key + cast/clamp + tiered rules)"]
    TR1 --> PS["probabilistic_sampler (base 5% + sampling_priority)"]
    PS --> TR2["transform/cleanup (delete temporary keys, keep sampling.threshold)"]
    TR2 --> BAT["batch"]
    BAT --> EXP["otlp_http exporter (OneUptime)"]
```

The configuration below was validated with `otelcol-contrib v0.166.0` (`otelcol-contrib validate` exited `0`) and uses the canonical `otlp_http` exporter component name. Notice how it also safely converts numeric string attributes (such as `app.sampling_priority: "40"` from JSON loggers) into doubles and clamps values above `100` to `100` so app-emitted overrides are never silently discarded:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  # 1. Drop known noise outright (sampling_priority: 0 does NOT drop logs in v0.166.0).
  filter/drop_noise:
    error_mode: ignore
    log_conditions:
      - 'log.attributes["http.route"] == "/healthz" and log.severity_number < SEVERITY_NUMBER_WARN'

  # 2. Assign numeric sampling priorities in (0, 100] and ensure traceless logs have randomness.
  transform/priority:
    error_mode: ignore
    log_statements:
      # Provide a fallback randomness key for traceless logs so fractional
      # priorities sample at their target percentage instead of passing 100%.
      - set(log.attributes["sampling.fallback_key"], log.attributes["job.run_id"])
          where log.trace_id.string == "00000000000000000000000000000000"
          and log.attributes["job.run_id"] != nil
          and log.attributes["job.run_id"] != ""
      - set(log.attributes["sampling.fallback_key"], UUID())
          where log.trace_id.string == "00000000000000000000000000000000"
          and log.attributes["sampling.fallback_key"] == nil

      # Tiered percentage overrides ordered lowest -> highest so critical rules win.
      # Untouched INFO and unspecified-severity logs fall through to sampling_percentage: 5.
      - set(log.attributes["sampling.priority"], 1)
          where log.severity_number >= SEVERITY_NUMBER_TRACE
          and log.severity_number <= SEVERITY_NUMBER_DEBUG4
      - set(log.attributes["sampling.priority"], 25)
          where log.severity_number >= SEVERITY_NUMBER_WARN
          and log.severity_number < SEVERITY_NUMBER_ERROR
      - set(log.attributes["sampling.priority"], 50)
          where log.attributes["tenant.tier"] == "enterprise"
          and log.severity_number >= SEVERITY_NUMBER_INFO
          and log.severity_number < SEVERITY_NUMBER_ERROR

      # Optional: coerce numeric string priorities emitted by apps (e.g. "40")
      # into doubles and clamp > 100 to 100 so they are not silently ignored.
      # Placed before audit/ERROR rules so apps cannot downgrade critical logs.
      - set(log.attributes["sampling.priority"], Double(log.attributes["app.sampling_priority"]))
          where log.attributes["app.sampling_priority"] != nil
          and IsMatch(log.attributes["app.sampling_priority"], "^[0-9]+(\\.[0-9]+)?$")
      - set(log.attributes["sampling.priority"], 100)
          where log.attributes["sampling.priority"] != nil
          and log.attributes["sampling.priority"] > 100

      - set(log.attributes["sampling.priority"], 100)
          where log.attributes["audit.event"] == true
      - set(log.attributes["sampling.priority"], 100)
          where log.severity_number >= SEVERITY_NUMBER_ERROR

  # 3. Sample probabilistically (always keep sampling_percentage > 0).
  probabilistic_sampler:
    mode: hash_seed
    sampling_percentage: 5
    hash_seed: 42
    attribute_source: traceID
    from_attribute: sampling.fallback_key
    sampling_priority: sampling.priority
    fail_closed: true

  # 4. Strip internal routing keys after the FINAL sampling tier; keep sampling.threshold.
  transform/cleanup:
    error_mode: ignore
    log_statements:
      - delete_key(log.attributes, "sampling.priority")
      - delete_key(log.attributes, "sampling.fallback_key")

  batch: {}

exporters:
  otlp_http:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: ${env:ONEUPTIME_TOKEN}

service:
  telemetry:
    metrics:
      readers:
        - pull:
            exporter:
              prometheus:
                host: 0.0.0.0
                port: 8888
  pipelines:
    logs:
      receivers: [otlp]
      processors:
        - filter/drop_noise
        - transform/priority
        - probabilistic_sampler
        - transform/cleanup
        - batch
      exporters: [otlp_http]
```

### What to Delete vs What to Keep After Sampling

`probabilistic_sampler` never deletes your `sampling_priority` attribute after reading it. Follow two rules in `transform/cleanup`:

1. **Delete temporary routing keys (`sampling.priority`, `sampling.fallback_key`) after the final sampling tier.** Keeping them wastes indexed storage in OneUptime and leaks internal collector policy metadata. In multi-tier setups, run `transform/cleanup` on the gateway tier only, not the edge tier.
2. **Keep `sampling.threshold` if you want weighted volume estimates.** Every kept log record carries `sampling.threshold`, whose inverse probability (`adjusted_count = 1 / probability`) records how many original logs that record represents (`1` for `"0"`, `4` for `"c"`, `20` for `"f334"`). Because `sampling_priority` intentionally samples by log content (warning: Biased counts in the processor README), always group adjusted-count queries by priority class or severity rather than mixing `ERROR` and `INFO` records into a single ungrouped estimate.

If your traces pipeline also uses head-based probabilistic sampling with the same mode and `hash_seed` (see [how to configure the probabilistic sampler processor](https://oneuptime.com/blog/post/2026-02-06-probabilistic-sampler-processor-opentelemetry-collector/view)), higher-priority logs remain a consistent superset of sampled traces. Remember that `probabilistic_sampler` is stateless and cannot follow `tail_sampling` decisions ([Collector Contrib Discussion #45857](https://github.com/open-telemetry/opentelemetry-collector-contrib/discussions/45857)); if your traces use `tail_sampling`, see [retaining logs when tail-sampling decisions are separate](https://oneuptime.com/blog/post/2026-12-01-retain-logs-when-tail-sampling-decisions-are-separate/view).

## How to Verify Priority Sampling Metrics and Thresholds

We sent 1,050 mixed logs across all nine classes through the exact production pipeline above on `otelcol-contrib v0.166.0` and inspected both exported records and `/metrics`:

```text
healthz_info          (filtered 0%):        kept=  0/100  sampling.threshold=-      leaked_temp=0
debug_1pct            (priority=1):         kept=  5/200  sampling.threshold=fd70a  leaked_temp=0
info_default_5pct     (base 5%):            kept= 13/200  sampling.threshold=f334   leaked_temp=0
warn_25pct            (priority=25):        kept= 46/200  sampling.threshold=c      leaked_temp=0
vip_50pct             (priority=50):        kept= 44/100  sampling.threshold=8      leaked_temp=0
traceless_warn_25pct  (fallback + prio=25): kept= 26/100  sampling.threshold=c      leaked_temp=0
cast_str_40pct        (str "40" -> 40.0):   kept= 18/50   sampling.threshold=999a   leaked_temp=0
audit_100pct          (priority=100):       kept= 50/50   sampling.threshold=0      leaked_temp=0
error_100pct          (priority=100):       kept= 50/50   sampling.threshold=0      leaked_temp=0

otelcol_processor_incoming_items{otel_signal="logs",processor="filter/drop_noise"} 1050
otelcol_processor_outgoing_items{otel_signal="logs",processor="filter/drop_noise"} 950
otelcol_processor_incoming_items{otel_signal="logs",processor="probabilistic_sampler"} 950
otelcol_processor_outgoing_items{otel_signal="logs",processor="probabilistic_sampler"} 252
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="sampling_priority",sampled="false"} 511
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="sampling_priority",sampled="true"} 239
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="trace_id_hash",sampled="false"} 187
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="trace_id_hash",sampled="true"} 13
```

Use this reference table (verified on `v0.166.0` at default `sampling_precision: 4`) to spot-check `sampling.threshold` attributes arriving in OneUptime:

| Priority percentage | Stamped `sampling.threshold` (`sampling_precision: 4`) | Approximate adjusted count (`1 / p`) | Notes |
| --- | --- | --- | --- |
| `100` | `0` | `1` | `AlwaysSampleThreshold` |
| `50` | `8` | `2` | Trailing hex zeros are stripped |
| `40` | `999a` | `2.5` | Rounded to 4 significant hex digits |
| `25.5` | `beb8` (`bf` at `sampling_precision: 2`) | `~3.92` | Lower `sampling_precision` rounds coarsely |
| `25` | `c` | `4` | Exact binary fraction (`1/4`) |
| `20` | `cccd` (`ccd` for base `hash_seed` 20%) | `5` | `sampling_priority` uses `sampling_precision`, not 14-bit hash rounding |
| `10` | `e666` (`e668` for base `hash_seed` 10%) | `10` | `sampling_priority` vs 14-bit base threshold |
| `5` | `f3333` (`f334` for base `hash_seed` 5%) | `20` | `Frexp` adds 1 hex digit for leading `f` to preserve relative precision |
| `2` | `fae14` | `50` | Automatic 5-digit precision near 0% |
| `1` | `fd70a` | `100` | Automatic 5-digit precision near 0% |

Before rolling the pipeline out across production services, confirm four checks on your Collector metrics (`http://<collector>:8888/metrics`) and in OneUptime Logs:

1. **`policy="sampling_priority"` shows both `sampled="true"` and `sampled="false"`** when fractional priorities (`1`, `25`, `50`) are active. If `sampled="false"` is zero despite fractional tiers, check for `sampling_percentage: 0` (`neverSampler`) or traceless logs missing a fallback key.
2. **`policy="missing_randomness"` is `0`.** Any non-zero count means untagged traceless logs are dropping silently (`fail_closed: true`) or passing through at 100% (`fail_closed: false`) because no fallback key was set. Remember that traceless logs carrying a valid `sampling.priority` are counted under `policy="sampling_priority"` instead of `policy="missing_randomness"`, so also verify Check 1 and confirm kept fractional-priority logs carry `sampling.randomness`.
3. **Exported `ERROR` and audit logs carry `sampling.threshold: "0"`,** and in two-tier deployments, `sampling.priority` survives into the gateway tier before cleanup removes it.
4. **No exported log in OneUptime carries `sampling.priority` or `sampling.fallback_key`,** confirming `transform/cleanup` ran at the end of the final sampling tier.

Treating `sampling_priority` strictly as a numeric `(0, 100]` override, filtering 0% noise beforehand, keeping `sampling_percentage` positive, and preserving the attribute through multi-tier gateways lets you trim low-value log spend aggressively without losing a single error or audit record.
