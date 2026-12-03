# Choose a Fallback Key for Logs Without Trace IDs in OTel Probabilistic Sampler

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, Logging, Sampling, Observability

Description: Learn how to pick and configure a fallback key for logs without trace IDs in the alpha OpenTelemetry Collector probabilistic sampler without losing data.

You add `probabilistic_sampler` to an OpenTelemetry Collector logs pipeline at `sampling_percentage: 20` to cut log ingestion spend. Traced HTTP logs drop cleanly to roughly 20%, right on target. Then an on-call engineer notices that cron job logs, Kafka consumer boot logs, and Kubernetes node logs have vanished: not trimmed to 20%, but dropped to 0%.

The Collector logs show zero warnings or errors at the default `info` log level. Only when you scrape the Collector's internal Prometheus metrics do you find the culprit: `otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="missing_randomness",sampled="false"}` is climbing on every traceless log record.

In OpenTelemetry Collector Contrib [`v0.166.0`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/metadata.yaml), the `probabilistic_sampler` processor is `beta` for traces and `alpha` for logs. Sampling logs without trace IDs works, but only if you pick a fallback key with the right cardinality and granularity and avoid four non-obvious behaviors in the processor's implementation.

## Why Logs Without Trace IDs Disappear (or Flood Your Backend)

By default, `probabilistic_sampler` hashes the 16-byte `TraceID` of each span or log record to make a deterministic keep-or-drop decision. When a log record arrives without a trace ID (16 zero bytes) and no fallback attribute is configured, the processor cannot compute randomness. In [`sampler_mode.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/sampler_mode.go), `consistencyCheck` returns `ErrMissingRandomness` (`"missing randomness"`).

What happens next depends on `fail_closed`:

- **`fail_closed: true` (the default in [`factory.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/factory.go), even though a stale Go comment in `config.go` still mentions failing open):** the processor drops 100% of logs with missing randomness, even if `sampling_percentage` is set to `100`. Because `ErrMissingRandomness` is typed as a `samplerError`, it is logged only at `debug` level, making the drop invisible under default `info` logging.
- **`fail_closed: false`:** the processor does not sample traceless logs at your configured percentage. It passes 100% of them through (`AlwaysSampleThreshold`), unless `sampling_percentage` is `0`.

Running `otelcol-contrib v0.166.0` locally with `sampling_percentage: 20` and `hash_seed: 42` against a batch of 100 traced logs and 100 traceless logs demonstrates both failure modes immediately.

With default `fail_closed: true` and no `from_attribute`, 23 of 100 traced logs survive and 0 of 100 traceless logs survive:

```text
otelcol_processor_incoming_items{otel_signal="logs",processor="probabilistic_sampler"} 200
otelcol_processor_outgoing_items{otel_signal="logs",processor="probabilistic_sampler"} 23
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="missing_randomness",sampled="false"} 100
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="trace_id_hash",sampled="false"} 77
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="trace_id_hash",sampled="true"} 23
```

Nothing appears in Collector stdout at `level: info`. Turning on `level: debug` reveals why those 100 records vanished:

```text
2026-12-03T12:23:44.715Z	debug	probabilisticsamplerprocessor@v0.166.0/sampler_mode.go:488	logs sampler	{"otelcol.component.id": "probabilistic_sampler", "otelcol.signal": "logs", "error": "missing randomness"}
```

Flipping `fail_closed: false` stops the drop, but sends all 100 traceless logs straight to storage:

```text
otelcol_processor_incoming_items{otel_signal="logs",processor="probabilistic_sampler"} 200
otelcol_processor_outgoing_items{otel_signal="logs",processor="probabilistic_sampler"} 123
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="missing_randomness",sampled="true"} 100
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="trace_id_hash",sampled="false"} 77
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="trace_id_hash",sampled="true"} 23
```

Neither extreme is what you want. To sample traceless logs predictably at your target percentage, you need a deliberate fallback key.

## How the Processor Evaluates Modes and Fallback Attributes

Before picking a key name, inspect how [`logsprocessor.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/logsprocessor.go) and [`sampler_mode.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/sampler_mode.go) actually resolve randomness in `v0.166.0`.

```mermaid
flowchart TD
    A["Log record arrives"] --> B{"Sampler mode"}
    B -->|"hash_seed (default)"| C{"attribute_source == traceID and TraceID non-empty?"}
    C -->|"Yes"| D["FNV-1a hash of TraceID + hash_seed (policy: trace_id_hash)"]
    C -->|"No"| E{"from_attribute present on log.attributes and non-empty bytes?"}
    E -->|"Yes"| F["FNV-1a hash of attribute + hash_seed (policy: configured attribute name)"]
    E -->|"No"| G["ErrMissingRandomness (policy: missing_randomness)"]

    B -->|"equalizing or proportional"| H{"sampling.randomness attribute present (14 hex chars)?"}
    H -->|"Yes"| I["Use OTEP 235 randomness (policy: sampling_randomness)"]
    H -->|"No"| J{"TraceID non-empty?"}
    J -->|"Yes"| K["Extract 56-bit W3C randomness from TraceID (policy: trace_id_w3c)"]
    J -->|"No"| G

    D --> L["Compute threshold from mode and sampling_percentage"]
    F --> L
    I --> L
    K --> L
    G --> M{"fail_closed?"}
    M -->|"true (default)"| N["Threshold = NeverSample (0%)"]
    M -->|"false"| O["Threshold = AlwaysSample (100%)"]
    L --> P{"sampling_priority numeric attribute set?"}
    N --> P
    O --> P
    P -->|"Yes (greater than 0, up to 100)"| Q["Override threshold with priority percentage (policy: sampling_priority)"]
    P -->|"No"| R["Evaluate threshold at or below randomness"]
    Q --> R
```

Four implementation details in the diagram above trip up production rollouts:

| Mode (`v0.166.0`) | Reads `TraceID` | Reads `from_attribute` | Reads `sampling.randomness` | Safe as Tier 2 after `hash_seed`? |
| --- | --- | --- | --- | --- |
| `hash_seed` (default) | Yes, when `attribute_source: traceID` | Yes (log record attributes only) | No (rejects record with `ErrRandomnessInUse`) | No (drops surviving records under `fail_closed: true`) |
| `equalizing` | Yes (lower 56 bits, W3C spec) | **No (silently ignored)** | Yes (14 hex digits) | Yes (reads `sampling.randomness` and `sampling.threshold`) |
| `proportional` | Yes (lower 56 bits, W3C spec) | **No (silently ignored)** | Yes (14 hex digits) | Yes (multiplies incoming and local probabilities) |

### 1. Keep `attribute_source: traceID` for Mixed Pipelines

`attribute_source` defaults to `traceID`. In `hash_seed` mode, `traceID` does not mean "ignore `from_attribute`": it means "use `TraceID` when present, and fall back to `from_attribute` only when `TraceID` is empty."

Setting `attribute_source: record` disables `TraceID` hashing entirely. When we tested `attribute_source: record` with `from_attribute: job.run_id` on 100 traced HTTP logs (lacking `job.run_id`) and 100 traceless job logs (carrying `job.run_id`), all 100 traced logs were dropped as `missing_randomness`. Even if traced logs also carry the fallback attribute, hashing on the attribute instead of `TraceID` breaks log-to-trace parity with head-sampled traces. Reserve `attribute_source: record` for dedicated pipelines that never carry correlated trace IDs.

### 2. `from_attribute` Reads Log Record Attributes Only, Never Resource Attributes

The [official processor README](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/README.md) mentions sampling pods using the `service.instance.id` resource attribute. In [`logsprocessor.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/logsprocessor.go), however, `hashingSampler.randomnessFromLogRecord` calls `logRec.Attributes().Get(th.logsRandomnessSourceAttribute)` and never inspects `Resource().Attributes()`.

We verified this against `otelcol-contrib v0.166.0` by sending 50 traceless logs with `service.instance.id` set only on the OTLP Resource and `from_attribute: service.instance.id`. Result: **0 of 50 logs kept** (`policy="missing_randomness", sampled="false": 50`). If your chosen key lives on the Resource (such as `service.instance.id`, `k8s.pod.name`, or `host.name`), you must copy it onto `log.attributes` with a `transform` processor before `probabilistic_sampler`.

### 3. Empty Strings and Null Values Still Fail Closed

`getBytesFromValue` converts non-byte attributes via `AsString()`, and `randomnessFromLogRecord` checks `len(by) > 0`. A log record with `job.run_id: ""` produces zero bytes and hits `missing_randomness` just like a missing key (10 of 10 dropped in our test). Always guard against empty strings when populating or coalescing keys.

### 4. `equalizing` and `proportional` Modes Silently Ignore `from_attribute`

`Config.Validate()` accepts `mode: equalizing` alongside `from_attribute: job.run_id` with no startup error or warning. At runtime, however, both `equalizing` and `proportional` use `consistentTracestateCommon.randomnessFromLogRecord`, which only reads `sampling.randomness` and `TraceID`. In our `v0.166.0` test with `mode: equalizing` and `from_attribute: job.run_id`, 25 of 100 traced logs passed (`policy="trace_id_w3c"`), while **0 of 300** traceless logs carrying `job.run_id` passed (`policy="missing_randomness", sampled="false": 300`). We cover two verified ways to bridge fallback keys into `equalizing` and `proportional` modes below.

## How to Choose a Fallback Key

Because `probabilistic_sampler` makes stateless hash decisions (`FNV-1a` masked to 14 bits, or 16,384 buckets, in `hash_seed` mode), every log record carrying the same fallback key value gets the exact same keep-or-drop decision. That property makes key selection a trade-off between **workflow completeness** and **cardinality**.

```mermaid
flowchart TD
    A["Log record has no TraceID"] --> B{"Does the event belong to a request, message, or job?"}
    B -->|"Yes"| C["Use unit-of-work correlation ID (http.request_id, messaging.message.id, job.run_id, session.id)"]
    B -->|"No"| D{"Is fleet-slice sampling across 50+ instances intentional?"}
    D -->|"Yes"| E["Promote resource service.instance.id or k8s.pod.name onto log.attributes"]
    D -->|"No"| F["Synthesize per-record UUID() catch-all for unstructured logs"]
    C --> G["Protect ERROR and FATAL logs with sampling_priority"]
    E --> G
    F --> G
```

To see why cardinality and granularity matter in practice, we tested four candidate fallback keys in `otelcol-contrib v0.166.0` at `sampling_percentage: 20`:

| Fallback key class | Example attributes | Measured result at 20% (`v0.166.0`) | Workflow completeness | When to use |
| --- | --- | --- | --- | --- |
| **Unit-of-work correlation ID** | `job.run_id`, `http.request_id`, `messaging.message.id`, `session.id` | 69/300 logs kept across 100 3-line jobs | **23 complete jobs (3/3 lines), 0 partial jobs** | Default choice for any multi-line request, queue worker, or batch job |
| **Large-fleet instance ID (promoted)** | `service.instance.id`, `k8s.pod.name` (100 pods x 5 logs) | 135/500 logs kept (27/100 pods) | 100% of logs from kept pods; 0% from dropped pods | Only on large fleets (50+ instances) when full per-pod timelines matter more than cluster-wide coverage |
| **Low-cardinality entity key** | `k8s.pod.name` (4 pods x 100 logs), `service.name`, `http.route` | **0/400 (0%)** at `hash_seed: 42` or `0`; **300/400 (75%)** at `hash_seed: 7` | Entire pods go completely dark | **Avoid.** High risk of total blackout or severe budget overshoot |
| **Per-line unique ID** | `log.uid`, `UUID()` | 52/300 logs kept across 100 3-line jobs | **0 complete jobs (3/3 lines), 43 broken partial jobs** | Only as a last-resort catch-all for single-line unstructured logs with no correlation ID |

Two numbers in that table deserve a closer look:

1. **Low-cardinality keys cause total blackouts.** With `k` distinct key values at sampling rate `p`, the probability that every single key hashes outside the acceptance window is `(1 - p)^k`. For a 4-pod deployment sampled at 20%, `(1 - 0.20)^4 = 0.4096`: a 41% chance of keeping zero logs at all. In our test, `hash_seed` values `0`, `1`, `2`, and `42` all produced **0 of 400 logs**, while `hash_seed: 7` kept **300 of 400 (75%)** by selecting three pods completely and dropping `worker-0` completely. Never use `service.name`, `deployment.environment`, boolean flags, or small pod pools as a fallback key.
2. **Per-line unique keys shatter multi-line workflows.** If a background job emits three log lines (`started`, `processed`, `completed`) and you sample each line independently at 20% using a per-line UUID, the chance of keeping all three lines for any given run is `0.20^3 = 0.8%`. In our 100-job test with `log.uid`, zero jobs remained complete while 43 jobs survived as disconnected fragments. Using `job.run_id` kept 23 complete jobs and zero fragments.

Check two hygiene criteria as well:

- **Consistency across emitters:** Every log line belonging to the same unit of work must carry the exact same string (no timestamps or sequence suffixes).
- **PII safety:** `probabilistic_sampler` does not delete `from_attribute` after hashing it. Avoid placing raw emails, IP addresses, or tokens into a temporary fallback attribute unless you hash or delete it before export.

## Production Configuration: Coalescing Fallback Keys with OTTL

Real Collector pipelines receive mixed traffic: traced HTTP services, traceless reverse-proxy logs (`http.request_id`), async workers (`messaging.message.id`, `job.run_id`), and unstructured daemon stdout logs with no correlation attribute at all. Because `probabilistic_sampler` accepts only one `from_attribute` name, use the [Transform Processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md) ahead of it to coalesce keys in priority order into a single temporary attribute, then delete that temporary attribute afterward.

```mermaid
flowchart LR
    IN["OTLP Logs"] --> T1["transform/fallback_key (coalesce IDs + mark ERROR priority)"]
    T1 --> PS["probabilistic_sampler (hash_seed, traceID or sampling.fallback_key)"]
    PS --> T2["transform/cleanup (delete temporary keys)"]
    T2 --> B["batch"]
    B --> EXP["otlp_http exporter (OneUptime)"]
```

Watch out for one OTTL gotcha we caught while testing `otelcol-contrib v0.166.0`: for a log record without a trace ID, `log.trace_id.string` evaluates to `"00000000000000000000000000000000"` (32 hex zeros), **not** `""`. If you write `where log.trace_id.string == ""`, none of the fallback statements fire and every traceless log hits `missing_randomness`. Compare against the 32-zero string (or `log.trace_id == TraceID(0x00000000000000000000000000000000)`).

The following configuration is validated against `otelcol-contrib v0.166.0` (note that the canonical OTLP/HTTP exporter component name in `v0.166.0` is `otlp_http`, replacing the deprecated `otlphttp` alias). It preserves trace-based sampling for traced logs, coalesces correlation IDs for traceless workflows, falls back to [`UUID()`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md) for unstructured logs, keeps `ERROR` and `FATAL` logs at 100% via numeric `sampling_priority`, strips temporary attributes, and forwards the sampled logs to [OneUptime](https://oneuptime.com/docs):

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  transform/fallback_key:
    error_mode: ignore
    log_statements:
      # Only synthesize a fallback key when TraceID is all zeros (unset).
      - set(log.attributes["sampling.fallback_key"], log.attributes["http.request_id"])
          where log.trace_id.string == "00000000000000000000000000000000"
          and log.attributes["sampling.fallback_key"] == nil
          and log.attributes["http.request_id"] != nil
          and log.attributes["http.request_id"] != ""
      - set(log.attributes["sampling.fallback_key"], log.attributes["messaging.message.id"])
          where log.trace_id.string == "00000000000000000000000000000000"
          and log.attributes["sampling.fallback_key"] == nil
          and log.attributes["messaging.message.id"] != nil
          and log.attributes["messaging.message.id"] != ""
      - set(log.attributes["sampling.fallback_key"], log.attributes["job.run_id"])
          where log.trace_id.string == "00000000000000000000000000000000"
          and log.attributes["sampling.fallback_key"] == nil
          and log.attributes["job.run_id"] != nil
          and log.attributes["job.run_id"] != ""
      # Last-resort per-record catch-all so unstructured logs sample at 20%
      # instead of failing closed (0%) or failing open (100%).
      - set(log.attributes["sampling.fallback_key"], UUID())
          where log.trace_id.string == "00000000000000000000000000000000"
          and log.attributes["sampling.fallback_key"] == nil
      # Keep ERROR and FATAL logs at 100% (must be numeric int or double).
      - set(log.attributes["sampling.priority"], 100)
          where log.severity_number >= SEVERITY_NUMBER_ERROR

  probabilistic_sampler:
    mode: hash_seed
    sampling_percentage: 20
    hash_seed: 42
    attribute_source: traceID
    from_attribute: sampling.fallback_key
    sampling_priority: sampling.priority
    fail_closed: true

  transform/cleanup:
    error_mode: ignore
    log_statements:
      - delete_key(log.attributes, "sampling.fallback_key")
      - delete_key(log.attributes, "sampling.priority")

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
        - transform/fallback_key
        - probabilistic_sampler
        - transform/cleanup
        - batch
      exporters: [otlp_http]
```

Two details make this pipeline hold up in production:

- **Numeric `sampling.priority`:** `logRecordToPriorityThreshold` in `logsprocessor.go` accepts only `int` or `double` values in `(0, 100]` (setting the string `"100"`, `0`, or a value above `100` is silently ignored in `v0.166.0`). Because priority overrides run after `fail_closed`, traceless `ERROR` logs survive at 100% even if they had no correlation ID. Keep in mind that `sampling_priority` introduces bias into adjusted-count estimates, which the processor README notes under Warnings.
- **Zero `missing_randomness` and zero leaked keys:** Testing this exact pipeline in `otelcol-contrib v0.166.0` against 420 mixed logs produced:
  - Traced `INFO` logs: 23/100 kept (`policy="trace_id_hash"`)
  - Traceless HTTP logs (50 pairs): 28/100 kept (14 complete pairs, 0 partial)
  - Traceless job logs (50 pairs): 24/100 kept (12 complete pairs, 0 partial)
  - Traceless unstructured `INFO` logs (`UUID()` catch-all): 21/100 kept
  - Traceless `ERROR` logs: 20/20 kept (`policy="sampling_priority"`)
  - `missing_randomness`: 0; leaked `sampling.fallback_key` or `sampling.priority` on exported records: 0

## Using Fallback Keys with `equalizing` or `proportional` Mode

If your organization uses OTEP 235 consistent probability sampling (`mode: equalizing` to normalize mixed upstream SDK rates, or `mode: proportional` to multiply rates across collector tiers), remember that neither mode reads `from_attribute`. Both modes do read the `sampling.randomness` log record attribute, which expects 14 lowercase hexadecimal characters (56 bits of randomness). You have two tested options.

### Option 1: Derive `sampling.randomness` in OTTL (Single Tier)

Compute a deterministic 56-bit `sampling.randomness` value directly in `transform` using `Substring(SHA256(...), 0, 14)` whenever `TraceID` is all zeros and `sampling.randomness` is not already set:

```yaml
processors:
  transform/derive_randomness:
    error_mode: ignore
    log_statements:
      # Derive a 56-bit (14 lowercase hex char) OTEP 235 randomness value
      # from a unit-of-work fallback key when TraceID is unset.
      - set(log.attributes["sampling.randomness"], Substring(SHA256(log.attributes["job.run_id"]), 0, 14))
          where log.trace_id.string == "00000000000000000000000000000000"
          and log.attributes["sampling.randomness"] == nil
          and log.attributes["job.run_id"] != nil
          and log.attributes["job.run_id"] != ""
      - set(log.attributes["sampling.randomness"], Substring(SHA256(UUID()), 0, 14))
          where log.trace_id.string == "00000000000000000000000000000000"
          and log.attributes["sampling.randomness"] == nil

  probabilistic_sampler:
    mode: equalizing
    sampling_percentage: 20
    fail_closed: true
```

In our `otelcol-contrib v0.166.0` test against 100 traced logs and 100 3-line traceless jobs, both `mode: equalizing` and `mode: proportional` kept 25/100 traced logs (`policy="trace_id_w3c"`) and 69/300 traceless job logs (`policy="sampling_randomness"`, 23 complete 3/3 jobs, 0 partial, 0 `missing_randomness`), stamping `sampling.threshold: cccd` on every kept record.

Do not populate `sampling.randomness` ahead of a `hash_seed` processor: `hash_seed` rejects any record that already carries `sampling.randomness` with `ErrRandomnessInUse`.

### Option 2: Edge `hash_seed` Into Gateway `equalizing` (Two Tiers)

When a `hash_seed` processor samples a log record, it writes both `sampling.randomness` and `sampling.threshold` onto the record. That makes a two-tier deployment work out of the box:

- **Edge Collector:** runs `mode: hash_seed` (for example at 50% with `from_attribute: sampling.fallback_key`), turning each fallback key into an explicit `sampling.randomness` attribute.
- **Gateway Collector:** runs `mode: equalizing` (for example at 20%) or `mode: proportional`, reading `sampling.randomness` and lowering the effective rate consistently without needing `from_attribute` at the gateway tier.

In our `v0.166.0` two-tier test (edge `hash_seed` 50% into gateway `equalizing` 20%), the edge kept 48/100 traced logs and 135/300 traceless job logs, and the gateway cleanly equalized the stream down to 23/100 traced logs and 69/300 traceless logs (23 complete 3/3 jobs, 0 partial). Never chain two `hash_seed` processors in series: in our test, a second `hash_seed` processor rejected 100% of records surviving tier 1 with `"item has sampling randomness, equalizing or proportional mode recommended"`.

## How to Verify Your Fallback Key in Production

Always verify fallback behavior on the Collector's internal telemetry endpoint (`http://<collector>:8888/metrics`) rather than guessing from total log volume alone. After sending mixed traffic through the coalescing pipeline above, the sampler counter looks like this:

```text
otelcol_processor_incoming_items{otel_signal="logs",processor="probabilistic_sampler"} 420
otelcol_processor_outgoing_items{otel_signal="logs",processor="probabilistic_sampler"} 116
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="sampling.fallback_key",sampled="false"} 227
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="sampling.fallback_key",sampled="true"} 73
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="sampling_priority",sampled="true"} 20
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="trace_id_hash",sampled="false"} 77
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="trace_id_hash",sampled="true"} 23
```

Use the `policy` label on `otelcol_processor_probabilistic_sampler_count_logs_sampled` to monitor and alert on pipeline health:

| `policy` label value | What triggered it | Operational check |
| --- | --- | --- |
| `trace_id_hash` | Valid `TraceID` in `hash_seed` mode | Ratio of `sampled="true"` should match `sampling_percentage` |
| `trace_id_w3c` | Valid `TraceID` in `equalizing` or `proportional` mode | Ratio of `sampled="true"` should match effective target rate |
| `<from_attribute>` | Traceless log hashed on your fallback attribute (`hash_seed`) | Verify `sampled="true"` matches target rate; drift indicates low-cardinality skew |
| `sampling_randomness` | Explicit OTEP 235 `sampling.randomness` (`equalizing` or `proportional`) | Expected when using OTTL `SHA256` bridge or tier-2 gateway sampling |
| `sampling_priority` | Numeric priority attribute overrode the probabilistic decision | Expected for `ERROR`/`FATAL` keep-all rules |
| `missing_randomness` | No valid `TraceID` and no non-empty fallback source | **Alert if > 0** (under `fail_closed: true` it means silent drops; under `fail_closed: false` it means 100% unsampled pass-through) |

Next, inspect a few sampled traceless logs in OneUptime (or a temporary `debug` exporter in staging) and confirm three things:

1. Multi-line workflows sharing a correlation ID (`job.run_id`, `http.request_id`, `messaging.message.id`) appear with all of their lines intact, not scattered fragments.
2. Exported logs carry `sampling.threshold` (`ccd` for 20% in `hash_seed` mode, `cccd` in `equalizing` or `proportional` mode, or `0` for 100% priority-kept records) and `sampling.randomness`, while temporary attributes like `sampling.fallback_key` are absent.
3. If your traces use head-based probabilistic sampling with the same mode and `hash_seed` (see [configuring the probabilistic sampler processor](https://oneuptime.com/blog/post/2026-02-06-probabilistic-sampler-processor-opentelemetry-collector/view)), traced logs stay aligned with sampled traces. Note that if your traces use `tail_sampling` instead, Collector pipelines do not share tail-sampling decisions across signals ([Collector Contrib Discussion #45857](https://github.com/open-telemetry/opentelemetry-collector-contrib/discussions/45857)); see our guide on [retaining logs when tail-sampling decisions are separate](https://oneuptime.com/blog/post/2026-12-01-retain-logs-when-tail-sampling-decisions-are-separate/view) for handling traced logs alongside tail sampling.

Picking a unit-of-work fallback key, coalescing heterogeneous keys in OTTL against the 32-zero `TraceID`, and alerting on `policy="missing_randomness"` turns the alpha probabilistic log sampler from a silent data-drop hazard into a predictable, budget-safe pipeline.
