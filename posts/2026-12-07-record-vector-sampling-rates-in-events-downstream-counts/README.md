# How to Record Vector Sampling Rates in Events for Downstream Count Estimates

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Vector, Log Sampling, Logging, Observability, OpenTelemetry, SRE

Description: Record Vector sample_rate_key as normalized numeric weights across excluded events and multi-stage pipelines so downstream SQL, PromQL, and OTLP counts stay accurate.

You enable 1-in-10 sampling in Vector to bring log ingestion costs under control, add an `exclude` rule so `error` logs always pass through, and tell every service team to query `SUM(sample_rate)` instead of `COUNT(*)` to estimate real traffic. Two days later, three things break silently at once:

- Your `log_to_metric` counter drops every single `error` log with `error_code="field_not_found"` because excluded events never receive a `sample_rate` field.
- A team switches their pipeline from `rate: 10` to `ratio: 0.1` (still 10% retention), and their volume dashboard drops by **100x** because Vector now writes `"0.1"` instead of `"10"` into the exact same `sample_rate` field.
- A central Vector aggregator applies a second 1-in-5 sample stage on top of edge agents sampling 1-in-10, silently **overwriting** `sample_rate: "10"` with `"5"` and undercounting production volume by **10x**.

Vector's [`sample` transform](https://vector.dev/docs/reference/configuration/transforms/sample/) does attach sampling metadata by default via `sample_rate_key`, which makes it tempting to treat that field as a ready-made numeric multiplier. In practice, `sample_rate_key` is a raw string label emitted for a single transform's internal mode, not a normalized statistical weight.

Every behavior, configuration, OTLP export payload, and `vector test` assertion in this guide was verified against pinned upstream Rust source in **Vector `v0.63.0`** ([`src/transforms/sample/config.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/sample/config.rs), [`src/transforms/sample/transform.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/sample/transform.rs), [`lib/vector-common/src/sampling.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/lib/vector-common/src/sampling.rs), [`src/transforms/log_to_metric.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/log_to_metric.rs), and [`src/sinks/opentelemetry/mod.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/sinks/opentelemetry/mod.rs)) and executed live with the `vector 0.63.0` binary and 20,000-trial Monte Carlo checks in Python.

## Under the Hood: Five Gotchas in Vector's `sample_rate_key`

Inspecting `src/transforms/sample/transform.rs` and `src/transforms/sample/config.rs` in Vector `v0.63.0` reveals five exact behaviors that break naive downstream count queries.

### 1. `sample_rate_key` Always Writes a String, Never a Number

In [`config.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/sample/config.rs), `sample_rate_key` defaults to `"sample_rate"` (`OptionalValuePath`). Setting `sample_rate_key: ""` disables tagging completely. When enabled, Vector declares the output schema as `Kind::bytes()` and formats the value via Rust's `Display` / `to_string()` implementation in [`transform.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/sample/transform.rs):

```rust
impl fmt::Display for SampleMode {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            Self::Rate { rate, .. } => write!(f, "{rate}"),
            Self::Ratio { ratio, .. } => write!(f, "{ratio}"),
        }
    }
}
```

Every sampled JSON log receives `"sample_rate": "10"` (a string), not `"sample_rate": 10`. Strict columnar warehouses like ClickHouse, BigQuery, and OpenTelemetry numeric attributes reject or fail to sum strings unless you cast every query or normalize the field inside Vector.

### 2. `rate` Writes a Weight While `ratio` Writes a Probability

Look closely at the two branches of `SampleMode` (and dynamic `EventSampleMode` for `rate_field` / `ratio_field`) in [`transform.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/sample/transform.rs):

- `rate: 10` (keep 1 in 10) writes `"10"` - the inverse inclusion probability (expansion weight `w = 10`).
- `ratio: 0.1` (keep 10%) writes `"0.1"` - the inclusion probability (`p = 0.1`), **not** the expansion weight (`1 / 0.1 = 10`).

Both write into the exact same `sample_rate` field. If a downstream query assumes `SUM(toFloat64(sample_rate))`, switching a pipeline from `rate: 10` to `ratio: 0.1` produces an estimate of `0.1 * kept` instead of `10 * kept`, a **100x undercount**.

### 3. Excluded Events Never Receive `sample_rate`

In [`transform.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/sample/transform.rs), the `exclude` condition short-circuits at the very top of `StatefulTransform::transform`:

```rust
let mut event = {
    if let Some(condition) = self.exclude.as_ref() {
        let (result, event) = condition.check(event);
        if result {
            output.push(None, event);
            return;
        }
        event
    } else {
        event
    }
};
```

Because `transform()` returns before reaching `self.rate_key.path`, excluded events (such as `level == "error"` or `audit == true`) leave the transform with **no `sample_rate` field at all** unless an upstream stage already attached one. Two things break immediately:

1. SQL `SUM(toFloat64OrNull(sample_rate))` ignores `NULL` rows, so excluded errors contribute `0` instead of `1` to total volume (and filtering `WHERE level = 'error'` returns `NULL` or `0`).
2. Vector's `log_to_metric` transform with `increment_by_value: true` fails `PathNotFound` on missing fields and **drops the metric event completely**, silencing error counters on the very records you excluded to protect.

### 4. Multi-Stage Sampling Overwrites Upstream Rates

When an event is retained, [`transform.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/sample/transform.rs) writes the new label with `LegacyKey::Overwrite(path)`:

```rust
event.namespace().insert_source_metadata(
    self.name.as_str(),
    event,
    Some(LegacyKey::Overwrite(path)),
    path,
    sample_rate,
);
```

If an edge Vector agent samples at `rate: 10` (writing `"10"`) and a central aggregator samples again at `rate: 5` (writing `"5"`), the aggregator **clobbers** `"10"` with `"5"`. The true effective weight is `10 * 5 = 50`, so downstream sums undercount by 10x.

### 5. Reusing `key_field` Across Stages Creates Silent Hash Correlation

Even if you fix the overwrite bug, [`SampleMode::hash_within_ratio`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/sample/transform.rs) hashes `key_field` with the exact same `seahash::hash(value)` function in every stage:

- For `rate`, Vector checks `hash.is_multiple_of(rate)` (`hash % rate == 0`).
- For `ratio`, Vector checks `hash <= hash_ratio_threshold(ratio)`.

If Stage 1 runs `rate: 10` on `key_field: trace_id` and Stage 2 runs `rate: 5` on the **same** `key_field: trace_id`, every hash divisible by 10 is already divisible by 5. Stage 2 retains **100%** of Stage 1's survivors instead of 20%. The same collapse happens with `ratio: 0.1` followed by `ratio: 0.2` (every hash `<= 0.1 * u64::MAX` is already `<= 0.2 * u64::MAX`). Multiplying `10 * 5 = 50` without salting Stage 2's hash key turns a 10x undercount into a **5x overcount**.

```mermaid
flowchart TD
    In["Incoming Log Event"] --> Excl{"Matches exclude condition?"}
    Excl -- "Yes (e.g. level == error)" --> Early["Early return: no sample_rate written"]
    Early --> Bug1["Downstream bug: SQL SUM skips NULL; log_to_metric drops event"]
    Excl -- "No" --> Keep{"Retained by rate / ratio / key_field?"}
    Keep -- "No" --> Drop["Event discarded (SampleEventDiscarded)"]
    Keep -- "Yes" --> Mode{"sample_rate_key & mode?"}
    Mode -- "rate: 10" --> StrRate["Writes string '10' via LegacyKey::Overwrite"]
    Mode -- "ratio: 0.1" --> StrRatio["Writes string '0.1' via LegacyKey::Overwrite"]
    Mode -- "sample_rate_key: ''" --> NoKey["No field written"]
    StrRate --> Bug2["Stage 2 overwrites '10' with '5' (10x undercount)"]
    StrRatio --> Bug3["Naive SUM treats '0.1' as weight (100x undercount)"]
```

### Vector `v0.63.0` `sample_rate_key` Behavior Matrix

| Pipeline Scenario | `sample_rate_key` Config | Field Value Written | JSON Type | True Expansion Weight (`w`) | Failure Mode Without Normalization |
| --- | --- | --- | --- | --- | --- |
| Static `rate: 10` (sampled) | Default (`"sample_rate"`) | `"10"` | String | `10.0` | Typed SQL `SUM()` fails without cast |
| Static `ratio: 0.1` (sampled) | Default (`"sample_rate"`) | `"0.1"` | String | `10.0` (`1 / 0.1`) | Summing `"0.1"` undercounts by **100x** |
| Static `ratio: 0.3` (sampled) | Default (`"sample_rate"`) | `"0.3"` | String | `3.3333...` (`1 / 0.3`) | Integer rounding introduces **10% bias** (`3` vs `3.333`) |
| `exclude` matches (e.g. `error`) | Default (`"sample_rate"`) | Absent (unset) | Missing | `1.0` | SQL `SUM()` ignores row; `log_to_metric` **drops** event |
| Disabled tagging | `sample_rate_key: ""` | Absent (unset) | Missing | Unknown downstream | No self-describing rate on events |
| Multi-stage (`rate: 10` -> `rate: 5`, no `key_field`) | Default on both stages | `"5"` (overwritten) | String | `50.0` | Stage 2 erases `10x` factor (**10x undercount**) |
| Multi-stage (`rate: 10` -> `rate: 5`, same `key_field`) | Default on both stages | `"5"` (overwritten) | String | `10.0` (Stage 2 is no-op!) | Default gives 2x undercount; unsalted `10*5` gives **5x overcount** |

## Diagnostic Workflow: Confirming Broken Weights in 60 Seconds

Before changing production pipelines, reproduce the exact output your Vector version emits using stdin and inspect both log payloads and `log_to_metric` errors.

### Step 1: Verify Field Types and Missing Excluded Keys Live

Save a minimal diagnostic config that mirrors your `sample` transform and pipe one `info` event and one excluded `error` event through `vector`:

```yaml
# diagnose_sample_rate.yaml
sources:
  in:
    type: stdin
    decoding:
      codec: json

transforms:
  sample_rate_mode:
    type: sample
    inputs: [in]
    rate: 10
    exclude: '.level == "error"'

  sample_ratio_mode:
    type: sample
    inputs: [in]
    ratio: 0.1
    exclude: '.level == "error"'

  stage1_edge:
    type: sample
    inputs: [in]
    rate: 10

  stage2_agg:
    type: sample
    inputs: [stage1_edge]
    rate: 5

  broken_metrics:
    type: log_to_metric
    inputs: [sample_rate_mode]
    metrics:
      - type: counter
        field: sample_rate
        name: log_events_estimated_total
        increment_by_value: true
        tags:
          level: "{{ level }}"

sinks:
  out:
    type: console
    inputs: [sample_rate_mode, sample_ratio_mode, stage2_agg, broken_metrics]
    encoding:
      codec: json
```

Run it against two test lines:

```bash
printf '%s\n' \
  '{"seq":1,"level":"info","message":"GET /health 200"}' \
  '{"seq":2,"level":"error","message":"payment gateway timeout"}' \
  | vector --config diagnose_sample_rate.yaml
```

On Vector `v0.63.0`, that command prints the exact string outputs and the silent drop on the excluded error event:

```text
ERROR transform{component_kind="transform" component_id=broken_metrics component_type=log_to_metric}: vector::internal_events::parser: Field does not exist. field=.sample_rate error_code="field_not_found" error_type="condition_failed" stage="processing"
ERROR transform{component_kind="transform" component_id=broken_metrics component_type=log_to_metric}: vector_common::internal_event::component_events_dropped: Events dropped intentional=false count=1 reason="Field does not exist."
{"level":"info","message":"GET /health 200","sample_rate":"10","seq":1,...}
{"level":"error","message":"payment gateway timeout","seq":2,...}
{"level":"info","message":"GET /health 200","sample_rate":"0.1","seq":1,...}
{"level":"info","message":"GET /health 200","sample_rate":"5","seq":1,...}
{"name":"log_events_estimated_total","tags":{"level":"info"},"kind":"incremental","counter":{"value":10.0}}
```

Notice what is missing from the metric output: there is **no counter event for `level="error"`** at all.

### Step 2: Audit Existing Log Storage for Missing or Mismatched Weights

If you are already shipping Vector logs to ClickHouse or another SQL analytics store, run a quick distribution check on `sample_rate` before trusting weighted dashboards:

```sql
SELECT
    level,
    count() AS retained_rows,
    countIf(sample_rate IS NULL OR sample_rate = '') AS missing_rate_rows,
    countIf(
        toFloat64OrZero(coalesce(sample_rate, '')) > 0
        AND toFloat64OrZero(coalesce(sample_rate, '')) < 1
    ) AS ratio_not_weight_rows,
    min(toFloat64OrNull(coalesce(sample_rate, ''))) AS min_recorded,
    max(toFloat64OrNull(coalesce(sample_rate, ''))) AS max_recorded
FROM logs
WHERE timestamp >= now() - INTERVAL 1 HOUR
GROUP BY level
ORDER BY retained_rows DESC;
```

Any non-zero `missing_rate_rows` points to excluded events (or `sample_rate_key: ""`), and any non-zero `ratio_not_weight_rows` exposes a stage writing `ratio` probabilities instead of expansion weights.

## Fix 1: Normalize `sample_rate_key` to Numeric Weights in VRL

The cleanest way to eliminate every downstream ambiguity is to establish an explicit event contract right after every `sample` transform:

1. Point `sample_rate_key` at a private scratch field (`_stage_sample_rate` for `rate` transforms, `_stage_sample_ratio` for `ratio` transforms) so the `sample` transform never clobbers upstream weights.
2. Immediately run a `remap` (VRL) transform that converts the stage result into three stable, typed fields and deletes the scratch key:
   - `.sample_weight`: `float >= 1.0`, the exact Horvitz-Thompson expansion weight (`1 / p`) used by every SQL `SUM()`, ClickHouse query, and `log_to_metric` counter. Keeping this as a float avoids rounding bias on non-integer inverse ratios (such as `ratio: 0.3` where `w = 3.333333...`).
   - `.sample_rate`: `int >= 1` (`to_int(round(.sample_weight))`) for backwards compatibility with legacy dashboards or filters expecting an integer `sample_rate`.
   - `.sampled`: `bool` (`effective_weight > 1.0`) so responders can immediately see whether a record came from a sampled stream or an unsampled exclusion lane.

> **Watch out for two subtle VRL traps:** First, `to_float(null)` does **not** return an error - it returns `0.0`. If you write `prev_weight = to_float(.sample_weight) ?? 1.0`, missing `.sample_weight` evaluates to `0.0` and multiplies every downstream weight to `0.0`! Second, `to_float("inf")` parses as IEEE `+Infinity`, which passes `w >= 1.0`, serializes as JSON `null`, and overflows `to_int(round(w))` to `i64::MAX`. Always guard with `exists(.field) && !is_null(.field)` and validate a finite bound (`w >= 1.0 && w <= 1000000000.0`).

Here is the single-stage pattern for a `rate`-based sampler (with critical logs excluded as detailed in [Exclude Critical Events from Vector Sampling](https://oneuptime.com/blog/post/2026-12-01-how-to-keep-critical-events-out-of-vector-sampling-with-an-explicit-exclusion-condition/view)):

```yaml
transforms:
  sample_info_logs:
    type: sample
    inputs: [parsed_logs]
    rate: 10
    key_field: trace_id
    sample_rate_key: _stage_sample_rate
    exclude: '.level == "error" || .level == "fatal" || .audit == true'

  normalize_sample_weight:
    type: remap
    inputs: [sample_info_logs]
    source: |
      # Guard presence (to_float(null) == 0.0) and finite bounds (to_float("inf") == +Inf).
      # Legacy .sample_rate fallback assumes upstream rate >= 1 (weight) semantics.
      prev_weight = if exists(.sample_weight) && !is_null(.sample_weight) {
        w, err = to_float(.sample_weight)
        if err == null && w >= 1.0 && w <= 1000000000.0 { w } else { 1.0 }
      } else if exists(.sample_rate) && !is_null(.sample_rate) {
        w, err = to_float(.sample_rate)
        if err == null && w >= 1.0 && w <= 1000000000.0 { w } else { 1.0 }
      } else {
        1.0
      }

      # Excluded events lack _stage_sample_rate, so they get stage_weight = 1.0
      stage_weight = if exists(._stage_sample_rate) && !is_null(._stage_sample_rate) {
        parsed, err = to_float(._stage_sample_rate)
        if err == null && parsed >= 1.0 && parsed <= 1000000000.0 { parsed } else { 1.0 }
      } else {
        1.0
      }

      effective_weight = prev_weight * stage_weight
      if effective_weight > 1000000000.0 { effective_weight = 1000000000.0 }
      .sample_weight = effective_weight
      .sample_rate = to_int(round(effective_weight))
      .sampled = effective_weight > 1.0
      del(._stage_sample_rate)
```

If your stage uses `ratio` (or dynamic `ratio_field` paired with a static `ratio` fallback so the scratch field never mixes probabilities and integer rates), invert the probability `p` in `(0, 1]` to obtain the Horvitz-Thompson weight `1.0 / p`:

```vrl
stage_weight = if exists(._stage_sample_ratio) && !is_null(._stage_sample_ratio) {
  p, err = to_float(._stage_sample_ratio)
  if err == null && p > 0.0 && p <= 1.0 {
    inv = (1.0 / p) ?? 1.0
    if inv >= 1.0 && inv <= 1000000000.0 { inv } else { 1.0 }
  } else {
    1.0
  }
} else {
  1.0
}
```

Notice the `(1.0 / p) ?? 1.0` fallback and finite upper bound: VRL's type checker treats floating-point division as fallible, and guarding `inv <= 1000000000.0` prevents tiny subnormal ratios (like `1e-320`) from overflowing `1.0 / p` to `+Infinity`.

## Fix 2: Compound Multi-Stage Sampling Without Hash Correlation

In production topologies, logs frequently pass through two sampling tiers: a node-level DaemonSet agent (e.g., `rate: 10`) and a central aggregator or gateway tier (e.g., `ratio: 0.2`, effective `1:50` on noisy `info` logs while keeping `warn` at the edge rate `1:10` and `error` at `1:1`). If you also sample inside application loggers upstream, see [Detect Compounded Log Loss Across App Loggers and OTel Collector Sampling](https://oneuptime.com/blog/post/2026-12-07-detect-compounded-log-loss-app-logger-otel-collector-sampling/view) for catching invisible in-process drops before logs even reach Vector.

When chaining two Vector `sample` transforms that both use `key_field` for transaction coherence (see [How to Sample All Logs for a Transaction Together with Vector `key_field`](https://oneuptime.com/blog/post/2026-12-01-how-to-sample-all-logs-for-a-transaction-together-with-vector-key-field/view)), you must avoid the `seahash` correlation trap:

- **Broken (unsalted key):** Edge hashes `trace_id` with `rate: 10`; aggregator hashes the same `trace_id` with `rate: 5`. Because `hash % 10 == 0` implies `hash % 5 == 0`, the aggregator keeps **100%** of incoming events.
- **Fixed Option A (independent multi-stage compounding):** Prefix a stage salt before Stage 2 (`._agg_sample_key = "stage2:" + to_string!(.trace_id)`), hash `_agg_sample_key` at Stage 2, and multiply `effective_weight = prev_weight * stage_weight`. Every log line for a retained transaction still shares one decision at Stage 2, while Stage 2's hash is statistically independent of Stage 1.
- **Fixed Option B (nested consistent `ratio` thresholds):** If both stages use `ratio` on the exact same unsalted `trace_id` (`ratio_1 = 0.2` at edge, `ratio_2 = 0.05` at aggregator), then `hash <= 0.05 * u64::MAX` is a strict subset of `hash <= 0.2 * u64::MAX`. The effective keep probability is `min(ratio_1, ratio_2) = 0.05` (`effective_weight = max(prev_weight, stage_weight) = 20.0`), **not** `prev_weight * stage_weight = 100.0`!

```mermaid
flowchart LR
    subgraph Broken["Broken Multi-Stage (Default sample_rate_key + Unsalted key_field)"]
        B1["Edge: rate=10, key_field=trace_id"] -->|"sample_rate='10'"| B2["Agg: rate=5, key_field=trace_id"]
        B2 -->|"seahash(id)%10==0 implies %5==0; keeps 100% and overwrites to '5'"| B3["Result: 2x undercount (sum '5') OR 5x overcount (if multiplied to 50)"]
    end

    subgraph Fixed["Hardened Multi-Stage (Scratch Key + Salted Stage 2 + VRL Compounding)"]
        F1["Edge: rate=10, key_field=trace_id, sample_rate_key=_stage_sample_rate"] --> F2["VRL: sample_weight = 10.0 (error = 1.0)"]
        F2 --> F3["VRL: _agg_sample_key = 'stage2:' + trace_id"]
        F3 --> F4["Agg: ratio=0.2, key_field=_agg_sample_key, exclude=warn, error"]
        F4 --> F5["VRL: info=50.0, warn=10.0, error=1.0; del scratch keys"]
    end
```

### Complete Live-Tested Two-Stage Vector Pipeline

This complete `vector.yaml` combines Stage 1 (`rate: 10`), Stage 2 (salted `ratio: 0.2`), excluded-event unit weights, and dual `log_to_metric` counters:

```yaml
# vector-multistage-weights.yaml (verified on Vector v0.63.0)
sources:
  app_logs:
    type: stdin
    decoding:
      codec: json

transforms:
  # Stage 1 (edge agent): keep 1 in 10 non-error transactions
  edge_sample:
    type: sample
    inputs: [app_logs]
    rate: 10
    key_field: trace_id
    sample_rate_key: _stage_sample_rate
    exclude: '.level == "error" || .level == "fatal"'

  edge_normalize_weight:
    type: remap
    inputs: [edge_sample]
    source: |
      # Legacy .sample_rate fallback assumes upstream rate >= 1 (weight) semantics
      prev_weight = if exists(.sample_weight) && !is_null(.sample_weight) {
        w, err = to_float(.sample_weight)
        if err == null && w >= 1.0 && w <= 1000000000.0 { w } else { 1.0 }
      } else if exists(.sample_rate) && !is_null(.sample_rate) {
        w, err = to_float(.sample_rate)
        if err == null && w >= 1.0 && w <= 1000000000.0 { w } else { 1.0 }
      } else {
        1.0
      }

      stage_weight = if exists(._stage_sample_rate) && !is_null(._stage_sample_rate) {
        parsed, err = to_float(._stage_sample_rate)
        if err == null && parsed >= 1.0 && parsed <= 1000000000.0 { parsed } else { 1.0 }
      } else {
        1.0
      }

      effective_weight = prev_weight * stage_weight
      if effective_weight > 1000000000.0 { effective_weight = 1000000000.0 }
      .sample_weight = effective_weight
      .sample_rate = to_int(round(effective_weight))
      .sampled = effective_weight > 1.0
      del(._stage_sample_rate)

  # Salt trace_id so Stage 2's seahash is independent of Stage 1's seahash
  agg_prepare_key:
    type: remap
    inputs: [edge_normalize_weight]
    source: |
      if exists(.trace_id) && !is_null(.trace_id) {
        ._agg_sample_key = "stage2:" + to_string!(.trace_id)
      }

  # Stage 2 (central aggregator): keep 20% (weight 5.0) of info/debug logs
  agg_sample:
    type: sample
    inputs: [agg_prepare_key]
    ratio: 0.2
    key_field: _agg_sample_key
    sample_rate_key: _stage_sample_ratio
    exclude: '.level == "error" || .level == "fatal" || .level == "warn"'

  agg_compound_weight:
    type: remap
    inputs: [agg_sample]
    source: |
      prev_weight = if exists(.sample_weight) && !is_null(.sample_weight) {
        w, err = to_float(.sample_weight)
        if err == null && w >= 1.0 && w <= 1000000000.0 { w } else { 1.0 }
      } else if exists(.sample_rate) && !is_null(.sample_rate) {
        w, err = to_float(.sample_rate)
        if err == null && w >= 1.0 && w <= 1000000000.0 { w } else { 1.0 }
      } else {
        1.0
      }

      # Invert ratio p in (0, 1] to finite Horvitz-Thompson weight 1/p
      stage_weight = if exists(._stage_sample_ratio) && !is_null(._stage_sample_ratio) {
        p, err = to_float(._stage_sample_ratio)
        if err == null && p > 0.0 && p <= 1.0 {
          inv = (1.0 / p) ?? 1.0
          if inv >= 1.0 && inv <= 1000000000.0 { inv } else { 1.0 }
        } else {
          1.0
        }
      } else {
        1.0
      }

      effective_weight = prev_weight * stage_weight
      if effective_weight > 1000000000.0 { effective_weight = 1000000000.0 }
      .sample_weight = effective_weight
      .sample_rate = to_int(round(effective_weight))
      .sampled = effective_weight > 1.0
      del(._stage_sample_ratio)
      del(._agg_sample_key)

  weighted_log_metrics:
    type: log_to_metric
    inputs: [agg_compound_weight]
    metrics:
      - type: counter
        field: sample_weight
        name: log_events_estimated_total
        increment_by_value: true
        tags:
          service: "{{ service }}"
          level: "{{ level }}"
          sampled: "{{ sampled }}"
      - type: counter
        field: sample_weight
        name: log_events_retained_total
        increment_by_value: false
        tags:
          service: "{{ service }}"
          level: "{{ level }}"
          sampled: "{{ sampled }}"

sinks:
  logs_out:
    type: console
    inputs: [agg_compound_weight]
    encoding:
      codec: json
  metrics_out:
    type: console
    inputs: [weighted_log_metrics]
    encoding:
      codec: json
```

### Live 10,000-Event Empirical Benchmark on Vector `v0.63.0`

Feeding 10,000 deterministic JSON logs (2,000 distinct `trace_id` transactions `tx-0000` through `tx-1999`, 5 log lines each: 9,000 `info`, 800 `warn`, and 200 `error`) through Vector `v0.63.0` confirms both the unsalted trap and the hardened salted pipeline:

| Pipeline Variant | Log Level | True Events | Retained Events | Recorded Value | Estimated Count (`SUM`) | Relative Error |
| --- | --- | --- | --- | --- | --- | --- |
| Unsalted `rate: 10` -> `rate: 5` (default overwrite) | All levels | `10,000` | `990` (`198` tx) | `"5"` | `4,950.0` | **-50.5%** (2x undercount) |
| Unsalted `rate: 10` -> `rate: 5` (naive `10 * 5`) | All levels | `10,000` | `990` (`198` tx) | `50.0` | `49,500.0` | **+395.0%** (5x overcount) |
| Hardened salted pipeline (`rate: 10` -> `ratio: 0.2`) | `error` (excluded both) | `200` | `200` (`200` tx) | `1.0` | `200.0` | **0.0%** (exact, 95% CI `+/- 0.0`) |
| Hardened salted pipeline (`rate: 10` -> `ratio: 0.2`) | `warn` (excluded stage 2) | `800` | `74` (`74` tx) | `10.0` | `740.0` | -7.5% (within 95% cluster CI `+/- 160.0`) |
| Hardened salted pipeline (`rate: 10` -> `ratio: 0.2`) | `info` (both stages) | `9,000` | `170` (`37` tx) | `50.0` | `8,500.0` | -5.6% (within 95% cluster CI `+/- 2,726.8`) |

Notice two crucial takeaways from that live run:

1. `log_events_estimated_total` from `log_to_metric` matched `SUM(sample_weight)` on the log stream to the exact decimal (`8,500.0`, `740.0`, `200.0`), with zero dropped `error` metrics.
2. At `1:50` cluster sampling across 2,000 traces, only ~40 transactions survive (`37` in this run), producing a `+/- 2,726.8` (`+/- 30.3%`) 95% cluster confidence half-width around `9,000` - which leads directly into calculating honest confidence intervals below.

## Fix 3: Emit Weighted Metrics and Ship OTLP Protobuf to OneUptime

Once every log carries a numeric `.sample_weight`, you can solve two observability workflows from the same Vector pipeline:

1. **Real-time volume & SLO alerting via `log_to_metric`**: Setting `increment_by_value: true` on `field: sample_weight` in [`log_to_metric`](https://vector.dev/docs/reference/configuration/transforms/log_to_metric/) emits an incremental counter already scaled to true unsampled volume, while a companion `log_events_retained_total` counter (`increment_by_value: false`) tracks actual storage ingest.
2. **Self-describing OTLP logs & metrics to OneUptime**: In Vector `v0.63.0`, the [`opentelemetry` sink](https://vector.dev/docs/reference/configuration/sinks/opentelemetry/) supports `encoding.codec: otlp` ([`lib/codecs/src/encoding/format/otlp.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/lib/codecs/src/encoding/format/otlp.rs)), which encodes both OTLP `resourceLogs` records and native Vector `Event::Metric` objects (from `log_to_metric`) into standard OTLP protobuf (`application/x-protobuf`) with native batching. Avoid the legacy `encoding.codec: json` path unless you set `batch.max_events: 1` (Vector [#22054](https://github.com/vectordotdev/vector/issues/22054) notes that multi-event JSON batches produce newline-delimited JSON that OTLP receivers reject with HTTP 400).

```mermaid
flowchart LR
    App["Application Logs"] --> Sample["Vector sample (scratch key + exclude errors)"]
    Sample --> VRL["Vector remap (numeric sample_weight + sample_rate)"]
    VRL --> OtlpLogRemap["Vector remap (OTLP resourceLogs with doubleValue sample.weight)"]
    VRL --> L2M["Vector log_to_metric (increment_by_value: true)"]
    OtlpLogRemap -->|"POST /otlp/v1/logs (protobuf + x-oneuptime-token)"| OU["OneUptime OTLP Ingestion"]
    L2M -->|"POST /otlp/v1/metrics (protobuf + x-oneuptime-token)"| OU
    OU --> LogsUI["OneUptime Log Analytics (SUM sample.weight)"]
    OU --> MetricsUI["OneUptime Metrics & Monitors (log_events_estimated_total)"]
```

Here is the live-verified Vector `v0.63.0` configuration for exporting normalized weighted logs and pre-weighted counters directly to [OneUptime's OpenTelemetry OTLP endpoints](https://oneuptime.com/docs/telemetry/open-telemetry):

```yaml
# vector-oneuptime-otlp.yaml (verified with Vector v0.63.0)
transforms:
  to_otlp_logs:
    type: remap
    inputs: [agg_compound_weight]
    source: |
      # Handle both native VRL Timestamp objects and RFC3339 string timestamps in JSON logs
      ts = timestamp(.timestamp) ?? parse_timestamp(to_string(.timestamp) ?? "", format: "%+") ?? now()
      ts_ns = to_unix_timestamp!(ts, unit: "nanoseconds")
      sev = upcase(to_string(.level) ?? "INFO")
      svc = to_string(.service) ?? "unknown"
      body = to_string(.message) ?? ""
      weight = to_float!(.sample_weight)
      rate_int = to_int!(.sample_rate)
      trace_id = to_string(.trace_id) ?? ""

      . = {
        "resourceLogs": [{
          "resource": {
            "attributes": [
              { "key": "service.name", "value": { "stringValue": svc } }
            ]
          },
          "scopeLogs": [{
            "scope": { "name": "vector.sampler" },
            "logRecords": [{
              "timeUnixNano": ts_ns,
              "severityText": sev,
              "body": { "stringValue": body },
              "attributes": [
                { "key": "sample.weight", "value": { "doubleValue": weight } },
                { "key": "sample.rate", "value": { "intValue": rate_int } },
                { "key": "trace_id", "value": { "stringValue": trace_id } }
              ]
            }]
          }]
        }]
      }

sinks:
  oneuptime_logs:
    type: opentelemetry
    inputs: [to_otlp_logs]
    protocol:
      type: http
      uri: https://oneuptime.com/otlp/v1/logs
      method: post
      encoding:
        codec: otlp
      request:
        headers:
          x-oneuptime-token: "${ONEUPTIME_TOKEN}"

  oneuptime_metrics:
    type: opentelemetry
    inputs: [weighted_log_metrics]
    protocol:
      type: http
      uri: https://oneuptime.com/otlp/v1/metrics
      method: post
      encoding:
        codec: otlp
      request:
        headers:
          x-oneuptime-token: "${ONEUPTIME_TOKEN}"
```

> **Vector `v0.63.0` secrets & metrics temporality notes:**
> 1. Environment variable interpolation (`${ONEUPTIME_TOKEN}`) in Vector config files is disabled by default in `v0.63.0` - without enabling it, Vector sends the literal string `"${ONEUPTIME_TOKEN}"` in the `x-oneuptime-token` header. Either pass `--dangerously-allow-env-var-interpolation` (or `VECTOR_DANGEROUSLY_ALLOW_ENV_VAR_INTERPOLATION=true`), or use a Vector `secret:` provider (`SECRET[backend.oneuptime_token]`) in production so ingestion keys are not expanded into static config dumps.
> 2. `log_to_metric` emits `incremental` counters (one metric event per retained log line), which `encoding.codec: otlp` encodes as OTLP `AGGREGATION_TEMPORALITY_DELTA` sums. For high-throughput pipelines, insert Vector's `aggregate` transform before `oneuptime_metrics` to collapse increments per flush window, and add `incremental_to_absolute` if shipping OTLP metrics to a cumulative-only receiver (or use Vector's `prometheus_exporter` / `prometheus_remote_write` sinks, which accumulate incremental counters automatically).

## Estimating True Counts and Confidence Intervals Downstream

Recording `.sample_weight` lets you compute unbiased volume estimates via the **Horvitz-Thompson estimator** even when a single query mixes multiple weights (for example, `error` at `w = 1`, `warn` at `w = 10`, and `info` at `w = 50`).

### Unbiased Point Estimate and Variance

Let each original event `i` in a target query slice have inclusion probability `p_i` and recorded weight `w_i = 1 / p_i`:

```text
Point estimate (unbiased):
  N_hat = SUM(w_i)                       over retained events i

Independent-event variance estimator (unbiased):
  Var_hat(N_hat) = SUM(w_i * (w_i - 1))  over retained events i
  SE_hat         = sqrt(SUM(w_i * (w_i - 1)))
  95% CI         = N_hat +/- 1.96 * SE_hat
```

Check the edge case `w_i = 1` (excluded `error` events): `1 * (1 - 1) = 0`. Excluded records contribute **zero variance** to the confidence interval, which is why excluding critical events gives exact error counts alongside estimated `info` baselines.

### Why `key_field` Requires a Cluster-Aware Variance Formula

When Vector samples on `key_field: trace_id`, all `M_c` log lines belonging to transaction `c` are kept or dropped together as a single cluster (explained in detail in [Why Vector Transaction Sampling Does Not Keep a Fixed Percentage of Lines](https://oneuptime.com/blog/post/2026-12-01-how-to-explain-why-vector-transaction-sampling-does-not-keep-the-configured-percentage-of-log-lines/view)). The point estimate `SUM(w_i) = SUM_c(w_c * M_c)` remains **unbiased**, but the variance grows proportionally to cluster size squared:

```text
Cluster-aware variance estimator (when sampling on key_field):
  Var_hat_cluster(N_hat) = SUM_c( w_c * (w_c - 1) * M_c^2 )
```

In a 20,000-trial Monte Carlo simulation of `1,000` transactions emitting `10` log lines each (`N = 10,000` lines) at `rate: 10`:

- **Line-level independent sampling (`N = 10,000, w = 10`):** Theoretical SD = `300.00`, empirical SD = `297.46`, Horvitz-Thompson `sqrt(SUM(w*(w-1)))` mean SD = `299.99`.
- **Cluster sampling (`1,000` traces x `10` lines, `w = 10`):** True SD jumps by `sqrt(10) = 3.16x` to `948.68` (empirical `951.41`). Using the naive line-level formula (`SD = 300.08`) collapses actual 95% CI coverage to **47.70%**, while the cluster-aware formula (`SD = 948.93`) restores **94.31%** coverage.

What about static `rate` or `ratio` **without** `key_field`? In [`lib/vector-common/src/sampling.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/lib/vector-common/src/sampling.rs), `RatioSampler` uses a deterministic phase accumulator (`value + ratio >= 1.0`) and `StaticSampleState::Rate` uses `counter % rate == 0`. For the **entire ungrouped stream**, deterministic spacing yields error bounded within `+/- 1` retained event. However, as soon as you filter downstream by an attribute that was not in `group_by` (like `WHERE route = '/checkout'`), events in that slice behave like an approximate random sample, making Horvitz-Thompson intervals a sound conservative bound (and keep in mind that high sampling rates still risk missing rare events completely - see [Estimate the Chance Log Sampling Misses Every Occurrence of a Rare Error](https://oneuptime.com/blog/post/2026-12-07-estimate-chance-log-sampling-misses-rare-error/view)).

### Horvitz-Thompson 95% CI Relative Half-Width Reference

The table below shows `1.96 * sqrt((w - 1) / N)` (with expected retained count in parentheses) for independent event sampling. Multiply these half-widths by `sqrt(M)` if you sample clusters of `M` log lines per `key_field`:

| Effective Weight (`w`) | `N = 100` | `N = 1,000` | `N = 10,000` | `N = 100,000` |
| --- | --- | --- | --- | --- |
| `1` (100% / excluded) | `+/- 0.00%` (`100`) | `+/- 0.00%` (`1,000`) | `+/- 0.00%` (`10,000`) | `+/- 0.00%` (`100,000`) |
| `5` (20% kept) | `+/- 39.20%` (`20`) | `+/- 12.40%` (`200`) | `+/- 3.92%` (`2,000`) | `+/- 1.24%` (`20,000`) |
| `10` (10% kept) | `+/- 58.80%` (`10`) | `+/- 18.59%` (`100`) | `+/- 5.88%` (`1,000`) | `+/- 1.86%` (`10,000`) |
| `50` (2% kept) | `+/- 137.20%` (`2`) | `+/- 43.39%` (`20`) | `+/- 13.72%` (`200`) | `+/- 4.34%` (`2,000`) |
| `100` (1% kept) | `+/- 195.02%` (`1`) | `+/- 61.67%` (`10`) | `+/- 19.50%` (`100`) | `+/- 6.17%` (`1,000`) |

### ClickHouse SQL Queries (Line-Level, Cluster-Aware, and Weighted Error Rate)

For line-level or non-`key_field` streams, compute estimated counts and 95% confidence bounds directly from `sample_weight` (using `greatest(coalesce(..., 1.0), 1.0)` as defense in depth so missing or invalid `< 1.0` weights never yield `NaN` inside `sqrt()`):

```sql
-- Line-level weighted count + 95% CI in ClickHouse
SELECT
    service,
    level,
    count() AS retained_events,
    round(sum(greatest(coalesce(sample_weight, 1.0), 1.0)), 1) AS estimated_events,
    round(
        1.96 * sqrt(sum(
            greatest(coalesce(sample_weight, 1.0), 1.0)
            * (greatest(coalesce(sample_weight, 1.0), 1.0) - 1.0)
        )),
        1
    ) AS ci95_half_width
FROM logs
WHERE timestamp >= now() - INTERVAL 15 MINUTE
GROUP BY service, level
ORDER BY estimated_events DESC;
```

When sampling transactions with `key_field: trace_id`, aggregate to the cluster (`trace_id`) level first before computing variance so confidence intervals are not artificially narrow. Exclude rows with empty or `NULL` `trace_id` from the clustered query (Vector samples events without `key_field` independently, so grouping blank IDs together would manufacture one giant fake cluster):

```sql
-- Cluster-aware weighted count + 95% CI for key_field: trace_id
WITH per_trace AS (
    SELECT
        service,
        level,
        trace_id,
        count() AS lines_in_trace,
        max(greatest(coalesce(sample_weight, 1.0), 1.0)) AS w
    FROM logs
    WHERE timestamp >= now() - INTERVAL 15 MINUTE
      AND trace_id IS NOT NULL
      AND trace_id != ''
    GROUP BY service, level, trace_id
)
SELECT
    service,
    level,
    count() AS retained_traces,
    sum(lines_in_trace) AS retained_events,
    round(sum(w * lines_in_trace), 1) AS estimated_events,
    round(1.96 * sqrt(sum(w * (w - 1.0) * pow(lines_in_trace, 2))), 1) AS ci95_cluster_half_width
FROM per_trace
GROUP BY service, level
ORDER BY estimated_events DESC;
```

To compute an unbiased service error rate when `error` logs are excluded (`w = 1`) and `info` logs are sampled (`w = 50`):

```sql
SELECT
    service,
    sumIf(greatest(coalesce(sample_weight, 1.0), 1.0), level = 'error') AS est_errors,
    sum(greatest(coalesce(sample_weight, 1.0), 1.0)) AS est_total_events,
    round(100.0 * est_errors / nullIf(est_total_events, 0), 4) AS est_error_pct
FROM logs
WHERE timestamp >= now() - INTERVAL 15 MINUTE
GROUP BY service;
```

### PromQL Queries Over `log_to_metric` Weighted Counters

When shipping `log_events_estimated_total` and `log_events_retained_total` as cumulative counters (via Vector's `prometheus_exporter` / `prometheus_remote_write` sinks, or via `aggregate` + `incremental_to_absolute` into an OTLP-to-PromQL backend such as OneUptime Metrics or Prometheus):

```promql
# Estimated true log volume per second by service and level
sum by (service, level) (
  rate(log_events_estimated_total[5m])
)

# Effective average expansion weight (verifies multi-stage sampling behavior)
sum by (service, level) (rate(log_events_estimated_total[5m]))
/
sum by (service, level) (rate(log_events_retained_total[5m]))

# Unbiased error ratio combining 1:1 error counts with 1:50 estimated info volume
sum by (service) (rate(log_events_estimated_total{level="error"}[5m]))
/
sum by (service) (rate(log_events_estimated_total[5m]))
```

### Downstream Estimation Comparison

| Backend / Tool | Estimator Formula | Handles Mixed Weights (`1`, `10`, `50`)? | Supports Error Bars / CI? | Best Used For |
| --- | --- | --- | --- | --- |
| Vector `log_to_metric` (`increment_by_value: true`) | Counter incremented by `.sample_weight` | Yes (exact per event) | No (use separate variance counter if needed) | Real-time rate dashboards, SLO burn alerts, cheap long-term metrics |
| ClickHouse / SQL Log Store | `SUM(greatest(coalesce(sample_weight, 1.0), 1.0))` | Yes | Yes (line-level and `GROUP BY trace_id` cluster CI) | Ad-hoc slicing, incident forensics, exact confidence bounds |
| PromQL (Prometheus / OneUptime Metrics) | `sum(rate(log_events_estimated_total[5m]))` | Yes (pre-weighted by Vector) | Approximate via `estimated / retained` effective weight | High-speed alerting and volume monitors |
| OneUptime Log Analytics (OTLP) | Filter/aggregate `sample.weight` (`doubleValue`) attribute | Yes (typed OTLP double + int attributes) | Via ClickHouse / metric monitors | Unified logs + metrics + incident monitors from one OTLP pipeline |

### Diagnostic Decision Tree for Choosing Normalization and Estimator Mode

```mermaid
flowchart TD
    Start["Downstream Count Estimation from Vector Sampled Logs"] --> Q1{"Are any events excluded via exclude?"}
    Q1 -- "Yes" --> FixExcl["Add VRL remap setting missing stage weight to 1.0 before sinks or log_to_metric"]
    Q1 -- "No" --> Q2{"Using ratio or ratio_field?"}
    FixExcl --> Q2
    Q2 -- "Yes" --> Inv["Invert p to float sample_weight = 1.0 / p"]
    Q2 -- "No (rate / rate_field)" --> KeepW["Cast rate string to float sample_weight = float(rate)"]
    Inv --> Q3{"More than one Vector sample stage?"}
    KeepW --> Q3
    Q3 -- "Yes" --> Q4{"Do multiple stages share key_field?"}
    Q4 -- "Yes" --> Salt["Salt Stage 2 key ('stage2:' + id) and multiply weights, OR use max(w) for nested ratio"]
    Q4 -- "No" --> Mult["Use scratch sample_rate_key and multiply prev_weight * stage_weight"]
    Q3 -- "No" --> Q5{"Computing 95% CI on key_field logs?"}
    Salt --> Q5
    Mult --> Q5
    Q5 -- "Yes" --> ClustCI["Aggregate by key_field first: 1.96 * sqrt(SUM(w*(w-1)*M^2))"]
    Q5 -- "No" --> LineCI["Use line-level CI: 1.96 * sqrt(SUM(w*(w-1)))"]
```

## End-to-End Verification with `vector test`

Never deploy sampling weight normalization without unit tests. Append this `tests:` block directly to `vector-multistage-weights.yaml` to lock down four critical invariants in CI (notice each metric counter has its own `- type: vrl` entry under `conditions:` so the test fails immediately if either counter is dropped or misconfigured):

1. Excluded `error` events receive `sample_weight == 1.0`, `sample_rate == 1`, `sampled == false`, and emit both `log_events_estimated_total` (`1.0`) and `log_events_retained_total` (`1.0`).
2. `warn` events sampled `1:10` at the edge and excluded at the aggregator preserve `sample_weight == 10.0` (not overwritten to `1.0`).
3. `info` events sampled `1:10` at the edge and `ratio: 0.2` at the aggregator compound to `sample_weight == 50.0` with all scratch fields removed.
4. Legacy upstream events carrying only a string `sample_rate: "10"` still compound cleanly (`10 * 4 = 40.0`).

```yaml
tests:
  - name: excluded_error_gets_unit_weight_and_metric
    inputs:
      - insert_at: edge_sample
        type: log
        log_fields:
          service: checkout
          level: error
          trace_id: tx-err-1
          message: "payment timeout"
    outputs:
      - extract_from: agg_compound_weight
        conditions:
          - type: vrl
            source: |
              .sample_weight == 1.0 &&
              .sample_rate == 1 &&
              .sampled == false &&
              !exists(._stage_sample_rate) &&
              !exists(._stage_sample_ratio) &&
              !exists(._agg_sample_key)
      - extract_from: weighted_log_metrics
        conditions:
          - type: vrl
            source: '.name == "log_events_estimated_total" && .counter.value == 1.0 && .tags.level == "error"'
          - type: vrl
            source: '.name == "log_events_retained_total" && .counter.value == 1.0 && .tags.level == "error"'

  - name: warn_sampled_at_edge_excluded_at_aggregator_keeps_edge_weight
    inputs:
      - insert_at: edge_normalize_weight
        type: log
        log_fields:
          service: checkout
          level: warn
          trace_id: tx-warn-1
          _stage_sample_rate: "10"
          message: "retry attempt 2"
    outputs:
      - extract_from: agg_compound_weight
        conditions:
          - type: vrl
            source: |
              .sample_weight == 10.0 &&
              .sample_rate == 10 &&
              .sampled == true &&
              !exists(._stage_sample_rate) &&
              !exists(._stage_sample_ratio) &&
              !exists(._agg_sample_key)
      - extract_from: weighted_log_metrics
        conditions:
          - type: vrl
            source: '.name == "log_events_estimated_total" && .counter.value == 10.0 && .tags.level == "warn"'
          - type: vrl
            source: '.name == "log_events_retained_total" && .counter.value == 1.0 && .tags.level == "warn"'

  - name: info_sampled_at_both_stages_compounds_to_50
    inputs:
      - insert_at: agg_compound_weight
        type: log
        log_fields:
          service: checkout
          level: info
          trace_id: tx-info-1
          sample_weight: 10.0
          _stage_sample_ratio: "0.2"
          message: "order confirmed"
    outputs:
      - extract_from: agg_compound_weight
        conditions:
          - type: vrl
            source: |
              .sample_weight == 50.0 &&
              .sample_rate == 50 &&
              .sampled == true &&
              !exists(._stage_sample_ratio) &&
              !exists(._agg_sample_key)
      - extract_from: weighted_log_metrics
        conditions:
          - type: vrl
            source: '.name == "log_events_estimated_total" && .counter.value == 50.0 && .tags.level == "info"'
          - type: vrl
            source: '.name == "log_events_retained_total" && .counter.value == 1.0 && .tags.level == "info"'

  - name: legacy_upstream_string_sample_rate_still_compounds
    inputs:
      - insert_at: agg_compound_weight
        type: log
        log_fields:
          service: checkout
          level: info
          trace_id: tx-legacy-1
          sample_rate: "10"
          _stage_sample_ratio: "0.25"
          message: "legacy edge log"
    outputs:
      - extract_from: agg_compound_weight
        conditions:
          - type: vrl
            source: |
              .sample_weight == 40.0 &&
              .sample_rate == 40 &&
              .sampled == true
```

Run validation and the full unit-test suite locally or in CI:

```bash
vector validate --no-environment vector-multistage-weights.yaml
vector test vector-multistage-weights.yaml
```

Expected output on Vector `v0.63.0`:

```text
√ Loaded ["vector-multistage-weights.yaml"]
√ Transforms configuration
√ Sinks configuration
------------------------------------------------------
                                             Validated
Running tests
test excluded_error_gets_unit_weight_and_metric ... passed
test warn_sampled_at_edge_excluded_at_aggregator_keeps_edge_weight ... passed
test info_sampled_at_both_stages_compounds_to_50 ... passed
test legacy_upstream_string_sample_rate_still_compounds ... passed
```

## Summary

- **Never trust raw `sample_rate_key` values downstream**: in Vector `v0.63.0`, `sample` always writes a string, mixes expansion weights (`"10"` for `rate`) with keep probabilities (`"0.1"` for `ratio`), omits the field completely on `exclude`d events, and overwrites upstream values in multi-stage pipelines.
- **Normalize into a typed float `.sample_weight` immediately after every `sample` transform**: write `sample_rate_key` to a scratch field, default excluded events to `1.0`, invert `ratio` (`1.0 / p`), multiply `prev_weight * stage_weight`, and explicitly check `exists() && !is_null()` so VRL's `to_float(null) == 0.0` never zeroes out weights.
- **Salt `key_field` between independent stages**: reusing the same `key_field` across two `sample` transforms correlates `seahash::hash(value)` and can turn Stage 2 into a 100% no-op.
- **Emit pre-weighted metrics at the edge**: pair `log_to_metric` (`increment_by_value: true` on `sample_weight`) with an unweighted `log_events_retained_total` counter and export both logs and metrics via `opentelemetry` (`encoding.codec: otlp`) to OneUptime or your OTLP backend.
- **Account for `key_field` clustering in confidence intervals**: `SUM(sample_weight)` stays unbiased under transaction sampling, but 95% confidence bounds require aggregating by `key_field` (`1.96 * sqrt(SUM(w * (w - 1) * M^2))`) so error bars stay honest.
