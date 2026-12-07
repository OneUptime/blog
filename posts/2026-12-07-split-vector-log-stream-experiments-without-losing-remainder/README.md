# Split a Vector Log Stream for Experiments Without Losing the Remainder

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Vector, Log Sampling, Logging, Observability, OpenTelemetry, SRE

Description: Split a Vector log stream across experimental and baseline pipelines with remap, exclusive_route, and _unmatched so zero events are lost or duplicated.

You want to test a new Vector VRL parser, PII redactor, or alternative log sink on 10% of production traffic while keeping the remaining 90% flowing through your existing production pipeline untouched. You reach for Vector's [`sample` transform](https://vector.dev/docs/reference/configuration/transforms/sample/) with `ratio: 0.10` - and hit an immediate architectural wall: `sample` has **no output port for unsampled events**. Every log line not selected for the 10% experiment is permanently discarded inside the transform.

So you try the next obvious workaround: wire two conditions in Vector's [`route` transform](https://vector.dev/docs/reference/configuration/transforms/route/) calling `random_float(0.0, 1.0) < 0.10` for the experiment arm and `random_float(0.0, 1.0) >= 0.10` for baseline. Your total output volume looks fine (`9,987` events out of `10,000`), so you ship it to staging. What the top-line count hides is catastrophic: **919 events (9.19%) were duplicated into both pipelines** and **932 events (9.32%) were silently dropped** into an unwired `_unmatched` port. Because duplicates and drops occur with equal probability (`0.10 * 0.90 = 9%`), they cancel out in naive volume totals while corrupting nearly one-fifth of your telemetry.

This guide shows how to split a Vector log stream into mutually exclusive experimental and baseline pipelines with mathematically guaranteed **100% event conservation** (`experiment + remainder == ingress`, zero duplicates, zero silent drops), both for stateless random splits and deterministic transaction-cohesive multi-arm experiments.

Every Rust behavior, VRL function signature, OTLP payload, 10,000-event benchmark, and `vector test` assertion below was verified directly against pinned upstream source in **Vector `v0.63.0`** ([`src/transforms/sample/config.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/sample/config.rs), [`src/transforms/sample/transform.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/sample/transform.rs), [`src/transforms/route.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/route.rs), [`src/transforms/exclusive_route/config.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/exclusive_route/config.rs), [`src/transforms/exclusive_route/transform.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/exclusive_route/transform.rs), [`src/sources/internal_metrics/mod.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/sources/internal_metrics/mod.rs), and [`src/sinks/opentelemetry/mod.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/sinks/opentelemetry/mod.rs)) and executed live with the `vector 0.63.0` (`aarch64-apple-darwin`) binary.

## Under the Hood: Why `sample` Drops the Remainder and How `route` vs `exclusive_route` Actually Work

### 1. Why `sample` Cannot Partition a Stream (Issue `#16432`)

In February 2023, Vector users opened [`vectordotdev/vector#16432`](https://github.com/vectordotdev/vector/issues/16432) ("Route percentage of logs through different pipelines") asking for a second output or `reroute_dropped` port on `sample`. Maintainers linked it to the broader discarded-events RFC ([`vectordotdev/vector#14708`](https://github.com/vectordotdev/vector/pull/14708)). As of **Vector `v0.63.0`**, both `#16432` and `#14708` remain **open**.

Inspecting `SampleConfig::outputs()` in [`src/transforms/sample/config.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/sample/config.rs) confirms that `sample` declares exactly one unnamed default output port:

```rust
fn outputs(
    &self,
    _: &TransformContext,
    input_definitions: &[(OutputId, schema::Definition)],
) -> Vec<TransformOutput> {
    vec![TransformOutput::new(
        DataType::Log | DataType::Trace,
        /* single default output port - no _dropped or _unsampled port */
        ...
    )]
}
```

When an event fails the sampling check in [`src/transforms/sample/transform.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/sample/transform.rs), `StatefulTransform::transform` emits `SampleEventDiscarded` (incrementing `component_discarded_events_total{intentional="true"}` in [`src/internal_events/sample.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/internal_events/sample.rs)) and lets the `Event` drop out of scope:

```rust
if should_sample {
    // attach sample_rate_key if configured
    output.push(None, event);
} else {
    emit(SampleEventDiscarded {
        group: discarded_group,
        include_group_tag: self.include_group_tag,
    });
}
```

Once an event enters `sample` and is not selected, it is gone forever.

```mermaid
flowchart TD
    In["Incoming Log Stream (10,000 events)"] --> SplitChoice{"Which Vector Pattern?"}

    SplitChoice -- "sample (ratio: 0.10)" --> Samp["sample transform (single default port)"]
    Samp -- "10% kept (~1,000)" --> ExpDrop["Experimental Pipeline"]
    Samp -- "90% dropped (~9,000)" --> Trash["SampleEventDiscarded (PERMANENTLY LOST)"]

    SplitChoice -- "remap + exclusive_route" --> Bucket["remap: compute ONE ._split_bucket in [0, 9999]"]
    Bucket --> ExRoute["exclusive_route (first-match-wins)"]
    ExRoute -- "experiment: bucket < 1000 (~1,000)" --> ExpSafe["Experimental Pipeline"]
    ExRoute -- "_unmatched: bucket >= 1000 (~9,000)" --> BaseSafe["Baseline Production Pipeline (0% lost, 0% duplicated)"]
```

### 2. `route` vs `exclusive_route`: Non-Exclusive Fan-Out vs Strict Partition

After PR [`#16768`](https://github.com/vectordotdev/vector/pull/16768) added VRL `random_*` functions in Vector `v0.29.0`, splitting via `remap` + routing became practical. However, choosing between [`route`](https://vector.dev/docs/reference/configuration/transforms/route/) and [`exclusive_route`](https://vector.dev/docs/reference/configuration/transforms/exclusive_route/) determines whether a subtle config typo can silently duplicate traffic.

Compare the exact `SyncTransform::transform` loops in Vector `v0.63.0`:

- **`route`** ([`src/transforms/route.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/route.rs)):
  ```rust
  fn transform(&self, event: Event, output: &mut TransformOutputsBuf) {
      let mut check_failed: usize = 0;
      for (output_name, condition) in &self.conditions {
          let (result, event) = condition.check(event.clone());
          if result {
              output.push(Some(output_name), event);
          } else {
              check_failed += 1;
          }
      }
      if self.reroute_unmatched && check_failed == self.conditions.len() {
          output.push(Some(UNMATCHED_ROUTE), event);
      }
  }
  ```
  `route` evaluates **every** condition against a cloned copy of the event. An event matching two routes is emitted to **both** outputs. `reroute_unmatched` defaults to `true`, sending events matching zero routes to `{transform}._unmatched` (setting `reroute_unmatched: false` silently discards unmatched events).

- **`exclusive_route`** ([`src/transforms/exclusive_route/transform.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/exclusive_route/transform.rs)):
  ```rust
  fn transform(&self, event: Event, output: &mut TransformOutputsBuf) {
      for route in &self.routes {
          let (result, event) = route.condition.check(event.clone());
          if result {
              output.push(Some(&route.name), event);
              return;
          }
      }

      output.push(Some(UNMATCHED_ROUTE), event);
  }
  ```
  `exclusive_route` evaluates its ordered `routes:` list from first to last and **returns immediately on the first match**. If no route matches, it **unconditionally** pushes the event to `{transform}._unmatched` (there is no `reroute_unmatched: false` flag in [`ExclusiveRouteConfig`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/exclusive_route/config.rs)).

That early `return` gives `exclusive_route` a structural conservation guarantee: for every single input event, **exactly one** output port emits that event. Even if an engineer writes overlapping thresholds (`canary_a: bucket < 500`, `canary_b: bucket < 1000`) or adds a pinned QA tenant override ahead of percentage bands, `exclusive_route` can never duplicate an event across arms.

## Four Silent Traps Caught Live on Vector `v0.63.0`

Before adopting a production pattern, look closely at four traps we reproduced live against the `vector 0.63.0` binary. Every one of these either fails config validation unexpectedly or corrupts split traffic without raising an error.

### Trap 1: Calling `random_float()` Inside Multiple `route` Conditions

```yaml
# BROKEN ANTI-PATTERN - DO NOT USE
transforms:
  broken_split:
    type: route
    inputs: [app_logs]
    route:
      experiment: 'random_float(0.0, 1.0) < 0.10'
      baseline: 'random_float(0.0, 1.0) >= 0.10'
```

Each condition invokes an **independent** random draw on the same event:

- Probability of landing in **both** `experiment` and `baseline`: `0.10 * 0.90 = 9.0%` (duplicated).
- Probability of landing in **neither** (dumped into unwired `_unmatched`): `0.90 * 0.10 = 9.0%` (silently dropped).
- Expected combined count (`experiment + baseline`): `10% + 90% = 100%`, hiding the corruption behind a reassuring total event count.

In our live 10,000-event test on Vector `v0.63.0`, `experiment` received `1,003`, `baseline` received `8,984`, total wired output was `9,987`, while **919 events were duplicated** and **932 events were lost** to `_unmatched`.

### Trap 2: Overlapping Thresholds in Non-Exclusive `route`

Writing `canary_a: bucket < 500` and `canary_b: bucket < 1000` in a standard `route` transform duplicates 100% of `canary_a` into `canary_b`. Across 10,000 live events, `canary_a` received `558`, `canary_b` received `1,143` (more than double its 5% target), `_unmatched` received `8,857`, and **558 events were duplicated** (`10,558` total emitted). Using `exclusive_route` eliminates this class of bug completely.

### Trap 3: Signed 64-Bit `seahash()` + Truncated VRL `mod()` Sends 55% to a 10% Arm

VRL's [`seahash()`](https://vector.dev/docs/reference/vrl/functions/) returns a **signed 64-bit integer** (`i64`), so half of all hashed keys are negative (`seahash("trace-123") == -5906251436025685350`). Meanwhile, VRL's `mod(a, b)` computes truncated remainder (`mod(-5, 10000) == -5`), **not** non-negative Euclidean modulo.

If you write `._split_bucket = mod(seahash("exp-v1:" + key), 10000)` and route `._split_bucket < 1000`:

- Every negative hash (~50% of traffic) lands in `[-9999, 0]`, which is **always `< 1000`**.
- Half of the remaining positive hashes in `[0, 999]` (~5% of traffic) also satisfy `< 1000`.
- Your "10%" experiment receives **~55%** of production traffic (in our 10,000-event live run: **5,413 events, 54.13%**) - a 5.4x overload.

And do not try to patch it with `abs(seahash(...))` or `parse_int(slice!(sha2(...), 0, 16), base: 16)`:

- `abs(-9223372036854775808)` returns **`-9223372036854775808`** in VRL (signed `i64::MIN` cannot negate cleanly).
- `parse_int!(slice!(sha2(...), 0, 16), base: 16)` fails at runtime ~50% of the time with `number too large to fit in target type` whenever the 64-bit digest exceeds `i64::MAX` (`0x7fff_ffff_ffff_ffff`).
- `mod(xxhash(key, variant: "XXH32"), 10000)` fails VRL compilation with `error[E110]: invalid argument type` unless wrapped in `int!(...)`, because `xxhash` also supports `XXH3-128` string returns.

The clean, overflow-proof Euclidean modulo formula in VRL for `seahash()` is:

```vrl
h = seahash("exp-parser-v2:" + raw_key)
._split_bucket = mod(mod(h, 10000) + 10000, 10000)
```

Even at `i64::MIN` (`-9223372036854775808`), `mod(mod(-9223372036854775808, 10000) + 10000, 10000)` evaluates cleanly to `4192` - always guaranteed in `[0, 9999]`.

### Trap 4: VRL `E100` Unhandled Comparison Error and Missing-Key Clustering

Two more runtime and compile-time traps show up immediately when moving to production configs:

1. **Dynamic field comparison fails `vector validate` (`error[E100]`)**: Inside a `route` or `exclusive_route` condition, Vector treats `._split_bucket` as dynamic type `any`, so `._split_bucket < 1000` is rejected at load time with `error[E100]: unhandled error`. Always coerce with a fail-safe out-of-range sentinel: `(int(._split_bucket) ?? 10000) < 1000`. If an event ever bypasses the bucketing `remap`, it evaluates `10000 < 1000` (`false`) and safely lands in `_unmatched` (baseline) instead of crashing or entering the experiment.
2. **Hashing missing `trace_id` as `""` dumps 100% of orphan logs into one arm**: Background jobs, health checks, and startup logs frequently lack `trace_id` (and some stacks emit numeric integer trace/request IDs that `string()` rejects). If you coerce `key = string(.trace_id) ?? ""` and hash `""`, every single untraceable log line gets the exact same bucket - biasing either your experiment or baseline arm. Accept string or integer IDs explicitly (`is_string(.trace_id) || is_integer(.trace_id)`), hash when `raw_key != ""`, and fall back to `random_int(0, 10000)` when `trace_id` is absent or empty.

### Comparison of Vector Stream-Splitting Patterns

| Pattern | Vector Transforms Used | Total Egress Volume | Duplicates | Silent Drops | Transaction Cohesion (`trace_id`) | Recommended For |
| --- | --- | --- | --- | --- | --- | --- |
| Direct `sample` | `sample` | 10% | 0% | **90% (discarded)** | Yes (`key_field`) | Cost reduction only - **never** for splitting |
| Inline `random_float` in `route` | `route` (2 routes) | ~100% (misleading) | **~9%** | **~9% (`_unmatched`)** | No | **Never use** (silent data corruption) |
| Overlapping `route` thresholds | `remap` + `route` | >100% (inflated) | **100% of lower arm** | 0% (if `_unmatched` wired) | Yes | **Never use** (switch to `exclusive_route`) |
| Disjoint Split (`remap` + `route`) | `remap` + `route` (explicit bounds + `_unmatched`) | **100% (exact)** | **0%** | **0%** | Yes (with hash) | Works if every arm specifies explicit `[low, high)` bounds |
| **Disjoint Split (`remap` + `exclusive_route`)** | `remap` + `exclusive_route` (`_unmatched`) | **100% (exact)** | **0%** | **0%** | Yes (with hash) | **Default production choice** for A/B pipelines & sink migrations |
| **Shadow Mirror (Fork + `sample`)** | Fan-out + `sample` | **110%** (100% + 10% copy) | 10% (intentional to separate sink) | **0% on production** | Yes (`key_field`) | Destructive parser/schema experiments where production must stay 100% untouched |

## Architectural Decision: Disjoint Partition vs Shadow Mirror

Before writing YAML, decide whether your experiment should **partition** traffic (100% total volume) or **shadow-mirror** traffic (110% total volume).

```mermaid
flowchart LR
    subgraph Disjoint["Pattern A: Disjoint Partition (100% Total Volume)"]
        InA["Ingress Logs (100%)"] --> RemapA["remap: ._split_bucket in [0, 9999]"]
        RemapA --> ExA["exclusive_route"]
        ExA -- "experiment (10%)" --> PipeExpA["Experimental Transform"] --> SinkExpA["Target Sink / Index"]
        ExA -- "_unmatched (90%)" --> PipeBaseA["Baseline Transform"] --> SinkBaseA["Production Sink / Index"]
    end

    subgraph Shadow["Pattern B: Shadow Mirror (110% Total Volume)"]
        InB["Ingress Logs (100%)"] --> PipeBaseB["Baseline Transform (100% Untouched)"] --> SinkProdB["Production Sink (100%)"]
        InB --> SampB["sample (ratio: 0.10, key_field: trace_id)"] --> PipeExpB["Experimental Destructive Parser (10% Copy)"] --> SinkStageB["Isolated Staging Sink (10%)"]
    end
```

| Evaluation Criteria | Disjoint Partition (`remap` + `exclusive_route`) | Shadow Mirror (Fan-Out + `sample`) |
| --- | --- | --- |
| Total log volume billed | **100%** (zero double-billing) | **110%** (100% prod + 10% staging) |
| Risk to production logs if experiment parser bugs out | 10% of production logs are affected by the experimental transform | **Zero** - production still receives 100% baseline output |
| Can both arms write into the **same** log store without duplicates? | **Yes** (every event arrives once, tagged with `pipeline.arm`) | **No** (the 10% shadow events would duplicate unless written to a separate sink/dataset) |
| Direct paired diff of the exact same log line before/after parser | No (each log goes to one arm only) | **Yes** (compare identical `event_id` / `trace_id` across prod and staging) |
| Best suited for | Gradual traffic ramp (`1% -> 10% -> 50% -> 100%`), sink migrations, A/B sampling/enrichment cost tests | Early validation of destructive VRL rewrites, regex parsers, or schema migrations |

> **Practical rollout sequence:** Start brand-new destructive parser rewrites with a **Shadow Mirror** to an isolated staging sink until VRL error rates hit `0` and output schemas match expectations. Once validated, switch to a **Disjoint Partition** to ramp production traffic from `5% -> 25% -> 50% -> 100%` without paying for duplicate ingestion.

## Pattern 1: Stateless Lossless 2-Way Split (`remap` + `exclusive_route`)

Use this when you need a fast, uniform percentage split at the individual log-line level (for example, testing a new compression/batching setting, sink endpoint, or field enrichment rule that does not require grouping logs by `trace_id`).

Using `random_int(0, 10000)` gives **0.01% (1 basis point)** granularity (`0..9999`), exact integer comparisons without floating-point rounding drift, and trivial ramp-ups (change `< 1000` for 10% to `< 2500` for 25%).

```yaml
# vector-stateless-split.yaml (validated and tested on Vector v0.63.0)
sources:
  app_logs:
    type: stdin
    decoding:
      codec: json

transforms:
  assign_split_bucket:
    type: remap
    inputs: [app_logs]
    source: |
      # Unconditionally overwrite ._split_bucket with ONE uniform integer in [0, 9999]
      # (0.01% / 1 bps resolution) so untrusted incoming JSON cannot spoof routing or bypass kill switches
      ._split_bucket = random_int(0, 10000)

  split_stream:
    type: exclusive_route
    inputs: [assign_split_bucket]
    routes:
      - name: experiment
        condition:
          type: vrl
          # 10.00% of [0, 9999]; sentinel 10000 sends missing/invalid buckets to _unmatched
          source: '(int(._split_bucket) ?? 10000) < 1000'

  experiment_pipeline:
    type: remap
    inputs: [split_stream.experiment]
    source: |
      .pipeline_arm = "experiment"
      .service = string(.service) ?? "unknown"
      # Place experimental transform logic here (new parser, enrichment, redaction)
      del(._split_bucket)

  baseline_pipeline:
    type: remap
    inputs: [split_stream._unmatched]
    source: |
      .pipeline_arm = "baseline"
      .service = string(.service) ?? "unknown"
      del(._split_bucket)

sinks:
  out_experiment:
    type: console
    inputs: [experiment_pipeline]
    encoding:
      codec: json
  out_baseline:
    type: console
    inputs: [baseline_pipeline]
    encoding:
      codec: json
```

Notice three defensive habits built into this config:

1. **Single unconditional draw in `remap`**: `._split_bucket` is computed and overwritten once before routing, so downstream conditions inspect an immutable integer and untrusted client JSON containing `"_split_bucket": 0` (or `-1`) can never spoof arm placement or bypass a `< 0` kill switch (for unit tests targeting specific bucket boundaries, inject directly at `insert_at: split_stream`).
2. **Fail-safe sentinel `10000`**: `(int(._split_bucket) ?? 10000) < 1000` satisfies VRL's compile-time error checker (`E100`) and guarantees any malformed event falls into `_unmatched` (baseline) instead of the experiment.
3. **Scratch field cleanup**: `del(._split_bucket)` strips the internal routing integer in both arms before shipping logs downstream so you do not pollute log schemas or pay extra storage bytes.

## Pattern 2: Deterministic Transaction-Cohesive Multi-Arm Split

Stateless random splitting breaks distributed troubleshooting: if a single HTTP request emits 5 log lines with the same `trace_id`, a stateless 10% split scatters 1 line into `experiment` and 4 lines into `baseline`. For transaction-level A/B experiments (such as testing a new JSON parser, multi-line trace correlation, or downstream sampling rule while keeping entire requests intact, as covered in [How to Sample All Logs for a Transaction Together with Vector `key_field`](https://oneuptime.com/blog/post/2026-12-01-how-to-sample-all-logs-for-a-transaction-together-with-vector-key-field/view)), hash a stable entity key (`trace_id`, `request_id`, or `tenant_id`) into `[0, 9999]`.

```mermaid
flowchart TD
    In["Incoming Log Event"] --> CheckKey{"Non-empty trace_id?"}
    CheckKey -- "Yes" --> Hash["seahash('exp-parser-v2:' + trace_id)"]
    Hash --> Eucl["Euclidean mod: mod(mod(h, 10000) + 10000, 10000) -> [0, 9999]"]
    CheckKey -- "No (missing / null / empty)" --> Rand["Fallback: random_int(0, 10000) -> [0, 9999]"]

    Eucl --> Route["exclusive_route (First-Match-Wins)"]
    Rand --> Route

    Route -- "Rule 1: tenant_id == 'internal-qa' OR bucket < 500" --> ArmA["canary_a (Pinned QA + 5% Cohort)"]
    Route -- "Rule 2: bucket < 1000 (evaluated only if Rule 1 false)" --> ArmB["canary_b (Disjoint 5% Cohort: [500, 1000))"]
    Route -- "_unmatched (all remaining events)" --> Base["baseline (90% Remainder: [1000, 10000))"]
```

### Choosing the Right VRL Hash Function in Vector `v0.63.0`

Every hash expression below was executed live in `vector vrl` on Vector `v0.63.0`:

| VRL Bucketing Expression | Output Range | Handles `i64::MIN` / Signed Values? | Compiles Without Extra Casts? | Cross-Tool Portable? | Notes |
| --- | --- | --- | --- | --- | --- |
| `random_int(0, 10000)` | `[0, 9999]` | N/A | Yes | No (stateless) | Fastest for stateless line-level splits |
| `mod(mod(seahash(salt + k), 10000) + 10000, 10000)` | `[0, 9999]` | **Yes** (`-9223372036854775808 -> 4192`) | **Yes** | Vector/Rust SeaHash | Fast 64-bit non-crypto hash; **recommended default** |
| `mod(int!(xxhash(salt + k, variant: "XXH32")), 10000)` | `[0, 9999]` | **Yes** (unsigned 32-bit `0..2^32-1`) | Needs `int!()` (`E110` without it) | Any XXH32 implementation | Fast 32-bit hash; note `XXH64` and `XXH3-64` return signed `i64` |
| `mod(parse_int!(slice!(sha2(salt + k, variant: "SHA-256"), 0, 8), base: 16), 10000)` | `[0, 9999]` | **Yes** (32-bit positive slice `0..4294967295`) | Yes (`!` infallible on hex slice) | **Yes** (Python, Go, SQL, OTel) | Best when correlating cohorts across Vector, app SDKs, and SQL warehouses |
| `mod(seahash(k), 10000)` | `[-9999, 9999]` | **BROKEN** (~50% negative) | Yes (compiles silently!) | No | **TRAP:** routes ~55% to `< 1000` |
| `parse_int!(slice!(sha2(k, variant: "SHA-256"), 0, 16), base: 16)` | Crashes ~50% | **BROKEN** (overflows `i64::MAX`) | Runtime panic/error | No | **TRAP:** never slice 16 hex chars into signed `i64` (use 8 or at most 15) |

Always **salt** the hash input with an experiment identifier (e.g., `"exp-parser-v2:" + raw_key`). If an upstream Vector `sample` stage already hashed `trace_id` with unsalted `seahash`, reusing unsalted `seahash(trace_id)` downstream correlates the two stages - just as changing a hash seed shifts cohort membership (see [How to Compare Retained Log Cohorts Before Changing an OTel Hash Seed](https://oneuptime.com/blog/post/2026-12-07-compare-retained-log-cohorts-before-changing-otel-hash-seed/view) and [How to Record Vector Sampling Rates in Events for Downstream Count Estimates](https://oneuptime.com/blog/post/2026-12-07-record-vector-sampling-rates-in-events-downstream-counts/view)).

### Complete Multi-Arm Deterministic Config (`exclusive_route`)

```yaml
# vector-deterministic-multiarm-split.yaml (validated and tested on Vector v0.63.0)
sources:
  app_logs:
    type: stdin
    decoding:
      codec: json

transforms:
  assign_deterministic_bucket:
    type: remap
    inputs: [app_logs]
    source: |
      # Accept string or integer trace_ids; fall back on null, empty, booleans, or missing keys
      raw_key = if is_string(.trace_id) || is_integer(.trace_id) { to_string(.trace_id) ?? "" } else { "" }
      if raw_key != "" {
        # Salt with experiment ID so independent experiments never correlate
        h = seahash("exp-parser-v2:" + raw_key)
        # Euclidean modulo maps full signed i64 range uniformly to [0, 9999]
        ._split_bucket = mod(mod(h, 10000) + 10000, 10000)
        ._split_mode = "deterministic"
      } else {
        # Fall back to stateless random split so missing trace_id logs do not cluster in one arm
        ._split_bucket = random_int(0, 10000)
        ._split_mode = "random_fallback"
      }

  split_arms:
    type: exclusive_route
    inputs: [assign_deterministic_bucket]
    routes:
      - name: canary_a
        condition:
          type: vrl
          # Pinned QA tenant plus deterministic 5.00% bucket [0, 500)
          source: '(string(.tenant_id) ?? "") == "internal-qa" || (int(._split_bucket) ?? 10000) < 500'
      - name: canary_b
        condition:
          type: vrl
          # First-match-wins: only events NOT matched by canary_a reach this check -> [500, 1000) (5.00%)
          source: '(int(._split_bucket) ?? 10000) < 1000'

  canary_a_pipeline:
    type: remap
    inputs: [split_arms.canary_a]
    source: |
      .pipeline_arm = "canary_a"
      .split_mode = ._split_mode
      del(._split_bucket)
      del(._split_mode)

  canary_b_pipeline:
    type: remap
    inputs: [split_arms.canary_b]
    source: |
      .pipeline_arm = "canary_b"
      .split_mode = ._split_mode
      del(._split_bucket)
      del(._split_mode)

  baseline_pipeline:
    type: remap
    inputs: [split_arms._unmatched]
    source: |
      .pipeline_arm = "baseline"
      .split_mode = ._split_mode
      del(._split_bucket)
      del(._split_mode)

sinks:
  out_canary_a:
    type: console
    inputs: [canary_a_pipeline]
    encoding:
      codec: json
  out_canary_b:
    type: console
    inputs: [canary_b_pipeline]
    encoding:
      codec: json
  out_baseline:
    type: console
    inputs: [baseline_pipeline]
    encoding:
      codec: json
```

### Need Critical Logs Excluded from Experiments Altogether?

With `exclusive_route`, protecting compliance logs or `error`/`fatal` records from experimental transforms takes a single high-priority rule placed **first** in `routes:` (similar in spirit to [Exclude Critical Events from Vector Sampling](https://oneuptime.com/blog/post/2026-12-01-how-to-keep-critical-events-out-of-vector-sampling-with-an-explicit-exclusion-condition/view)):

```yaml
  split_arms:
    type: exclusive_route
    inputs: [assign_deterministic_bucket]
    routes:
      - name: protected_baseline
        condition:
          type: vrl
          source: 'downcase(string(.level) ?? "") == "error" || (bool(.compliance_audit) ?? false)'
      - name: canary_a
        condition:
          type: vrl
          source: '(int(._split_bucket) ?? 10000) < 500'
      - name: canary_b
        condition:
          type: vrl
          source: '(int(._split_bucket) ?? 10000) < 1000'
```

Then wire `baseline_pipeline` to `inputs: [split_arms.protected_baseline, split_arms._unmatched]`. Every error or audit event bypasses both canaries deterministically while still preserving exact 100% conservation.

### Cross-Tool Portable SHA-256 Variant (or Explicit-Range `route`)

If you run an older Vector deployment without `exclusive_route`, or need the exact same bucket assignment in SQL/Python/OpenTelemetry Collectors outside Vector, use an 8-hex-character (32-bit unsigned) SHA-256 prefix with explicit non-overlapping bounds in `route`:

```yaml
# vector-route-explicit-ranges.yaml (validated on Vector v0.63.0)
transforms:
  assign_sha2_bucket:
    type: remap
    inputs: [app_logs]
    source: |
      # Accept string or integer trace_ids; fall back on null, empty, booleans, or missing keys
      raw_key = if is_string(.trace_id) || is_integer(.trace_id) { to_string(.trace_id) ?? "" } else { "" }
      if raw_key != "" {
        # Portable 32-bit slice (8 hex chars = 0..4294967295) always fits non-negative i64
        digest = sha2("exp-parser-v2:" + raw_key, variant: "SHA-256")
        ._split_bucket = mod(parse_int!(slice!(digest, 0, 8), base: 16), 10000)
      } else {
        ._split_bucket = random_int(0, 10000)
      }

  split_route:
    type: route
    inputs: [assign_sha2_bucket]
    reroute_unmatched: true
    route:
      canary_a: '(int(._split_bucket) ?? 10000) < 500'
      canary_b: 'b = int(._split_bucket) ?? 10000; b >= 500 && b < 1000'
```

## Pattern 3: Shadow Mirror (`fork + sample`) for Zero-Risk Parser Experiments

When testing a brand-new destructive VRL parser or schema rewrite where even a 1% production regression is unacceptable, do not partition production logs yet. Instead, fan out `app_logs` to **both** your untouched production pipeline (100%) and a `sample` transform feeding an isolated staging sink (10%):

```yaml
# vector-shadow-mirror.yaml (validated and tested on Vector v0.63.0)
sources:
  app_logs:
    type: stdin
    decoding:
      codec: json

transforms:
  baseline_pipeline:
    type: remap
    inputs: [app_logs]
    source: |
      .pipeline_arm = "baseline"

  shadow_sample:
    type: sample
    inputs: [app_logs]
    ratio: 0.10
    key_field: trace_id
    sample_rate_key: ""

  shadow_experiment:
    type: remap
    inputs: [shadow_sample]
    source: |
      .pipeline_arm = "shadow_experiment"
      # Safe place to test destructive parser or schema rewrites against a 10% shadow copy

sinks:
  prod_sink:
    type: console
    inputs: [baseline_pipeline]
    encoding:
      codec: json
  staging_experiment_sink:
    type: console
    inputs: [shadow_experiment]
    encoding:
      codec: json
```

Here `sample` is doing the exact job it was designed for: throttling a **cloned shadow copy** down to 10% while `prod_sink` continues receiving 100% of events independently. Note `sample_rate_key: ""` prevents `sample` from injecting a `"sample_rate": "0.1"` field into your shadow schema.

## Proving Conservation Live: Internal Metrics, `log_to_metric`, and OneUptime OTLP Monitoring

Never trust a split configuration solely on code review. Vector's [`internal_metrics` source](https://vector.dev/docs/reference/configuration/sources/internal_metrics/) emits per-output event counters for `route` and `exclusive_route` automatically:

- `component_received_events_total{component_id="split_stream", component_type="exclusive_route"}`
- `component_sent_events_total{component_id="split_stream", component_type="exclusive_route", output="experiment"}`
- `component_sent_events_total{component_id="split_stream", component_type="exclusive_route", output="_unmatched"}`

Pairing those internal router counters with a [`log_to_metric`](https://vector.dev/docs/reference/configuration/transforms/log_to_metric/) counter (`vector.log_split_events_total`) lets you verify conservation at **two layers**: inside Vector's router itself AND after downstream experimental transforms (catching any VRL drop/error inside `experiment_pipeline`!).

```mermaid
flowchart LR
    App["Application Logs"] --> Bucket["remap: assign_split_bucket"]
    Bucket --> Split["exclusive_route: split_stream"]
    Split -- "experiment (10%)" --> Exp["experiment_pipeline (pipeline_arm=experiment)"]
    Split -- "_unmatched (90%)" --> Base["baseline_pipeline (pipeline_arm=baseline)"]

    Exp --> OtlpLog["remap: to_otlp_logs (pipeline.arm attr)"]
    Base --> OtlpLog

    Exp --> L2M["log_to_metric: vector.log_split_events_total"]
    Base --> L2M
    L2M --> Agg["aggregate (15s) -> incremental_to_absolute"]

    IM["internal_metrics source"] --> Filt["filter: component_id == split_stream"]

    OtlpLog -->|"POST /otlp/v1/logs (protobuf + x-oneuptime-token)"| OU["OneUptime OTLP Ingestion"]
    Agg -->|"POST /otlp/v1/metrics (cumulative protobuf)"| OU
    Filt -->|"POST /otlp/v1/metrics (cumulative protobuf)"| OU

    OU --> LogsUI["OneUptime Logs (slice by pipeline.arm)"]
    OU --> AlertsUI["OneUptime Metrics & Conservation Alert (sent / received == 1.0)"]
```

Here is the complete Vector `v0.63.0` configuration exporting split logs and conservation metrics to [OneUptime's OpenTelemetry OTLP endpoints](https://oneuptime.com/docs/telemetry/open-telemetry) (tested live against a local OTLP HTTP capture server, verifying `Content-Type: application/x-protobuf` and zero template warnings):

```yaml
# vector-oneuptime-conservation.yaml (validated and tested on Vector v0.63.0)
sources:
  app_logs:
    type: stdin
    decoding:
      codec: json

  vector_internal_metrics:
    type: internal_metrics
    scrape_interval_secs: 15

transforms:
  assign_split_bucket:
    type: remap
    inputs: [app_logs]
    source: |
      .service = string(.service) ?? "unknown"
      # Accept string or integer trace_ids; fall back on null, empty, booleans, or missing keys
      raw_key = if is_string(.trace_id) || is_integer(.trace_id) { to_string(.trace_id) ?? "" } else { "" }
      if raw_key != "" {
        h = seahash("exp-parser-v2:" + raw_key)
        ._split_bucket = mod(mod(h, 10000) + 10000, 10000)
        ._split_mode = "deterministic"
      } else {
        ._split_bucket = random_int(0, 10000)
        ._split_mode = "random_fallback"
      }

  split_stream:
    type: exclusive_route
    inputs: [assign_split_bucket]
    routes:
      - name: experiment
        condition:
          type: vrl
          source: '(int(._split_bucket) ?? 10000) < 1000'

  experiment_pipeline:
    type: remap
    inputs: [split_stream.experiment]
    source: |
      .pipeline_arm = "experiment"
      del(._split_bucket)
      del(._split_mode)

  baseline_pipeline:
    type: remap
    inputs: [split_stream._unmatched]
    source: |
      .pipeline_arm = "baseline"
      del(._split_bucket)
      del(._split_mode)

  split_arm_metrics:
    type: log_to_metric
    inputs: [experiment_pipeline, baseline_pipeline]
    metrics:
      - type: counter
        field: pipeline_arm
        name: log_split_events_total
        namespace: vector
        tags:
          arm: "{{ pipeline_arm }}"
          service: "{{ service }}"

  aggregate_split_arm_metrics:
    type: aggregate
    inputs: [split_arm_metrics]
    interval_ms: 15000

  cumulative_split_arm_metrics:
    type: incremental_to_absolute
    inputs: [aggregate_split_arm_metrics]

  filter_split_internal_metrics:
    type: filter
    inputs: [vector_internal_metrics]
    condition:
      type: vrl
      source: |
        .tags.component_id == "split_stream" &&
        (.name == "component_received_events_total" ||
         .name == "component_sent_events_total" ||
         .name == "component_discarded_events_total")

  to_otlp_logs:
    type: remap
    inputs: [experiment_pipeline, baseline_pipeline]
    source: |
      # Handle both native VRL Timestamp objects and RFC3339 string timestamps safely
      ts = timestamp(.timestamp) ?? parse_timestamp(to_string(.timestamp) ?? "", format: "%+") ?? now()
      ts_ns = to_unix_timestamp!(ts, unit: "nanoseconds")
      sev = upcase(to_string(.level) ?? "INFO")
      svc = to_string(.service) ?? "unknown"
      body = to_string(.message) ?? ""
      arm = to_string(.pipeline_arm) ?? "baseline"
      tid = to_string(.trace_id) ?? ""

      . = {
        "resourceLogs": [{
          "resource": {
            "attributes": [
              { "key": "service.name", "value": { "stringValue": svc } }
            ]
          },
          "scopeLogs": [{
            "scope": { "name": "vector.stream_splitter" },
            "logRecords": [{
              "timeUnixNano": ts_ns,
              "severityText": sev,
              "body": { "stringValue": body },
              "attributes": [
                { "key": "pipeline.arm", "value": { "stringValue": arm } },
                { "key": "trace_id", "value": { "stringValue": tid } }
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
    inputs: [cumulative_split_arm_metrics, filter_split_internal_metrics]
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

> **Vector `v0.63.0` OTLP & secrets notes (verified live):**
> 1. **Environment variable interpolation is off by default in `v0.63.0`**: without passing `--dangerously-allow-env-var-interpolation` (or setting `VECTOR_DANGEROUSLY_ALLOW_ENV_VAR_INTERPOLATION=true`), Vector sends the literal string `"${ONEUPTIME_TOKEN}"` in the `x-oneuptime-token` header. For production clusters, prefer Vector's `secret:` provider (`SECRET[backend.oneuptime_token]`) instead of static env interpolation.
> 2. **OTLP vs Prometheus metric names**: Vector's `encoding.codec: otlp` dot-joins `namespace` and `name`, emitting `vector.component_received_events_total`, `vector.component_sent_events_total`, and `vector.log_split_events_total` (verified directly in our captured protobuf payloads). Prometheus scrapers and PromQL backends normalize dots to underscores (`vector_component_received_events_total`).
> 3. **Temporality & PromQL `rate()` compatibility**: `internal_metrics` defaults to `emit_incremental: false` (cumulative OTLP sums: `AGGREGATION_TEMPORALITY_CUMULATIVE`), whereas `log_to_metric` emits per-event `incremental` counters (delta OTLP sums: `AGGREGATION_TEMPORALITY_DELTA`). Running PromQL `rate()` directly on unaggregated delta counters (`1, 1, 1...`) returns `0` or triggers bogus counter-reset math. Chaining `aggregate` (`interval_ms: 15000`) into `incremental_to_absolute` both collapses per-log metric volume and converts `vector.log_split_events_total` into a monotonic cumulative counter matching `internal_metrics` (verified in captured OTLP protobufs; its default 300-second idle eviction resets cleanly under PromQL `rate()`).

### PromQL Conservation Guardrails and Alerts

Configure these four queries in OneUptime Metrics or Prometheus to detect duplication, silent loss, or experimental-transform drops within minutes:

```promql
# 1. Router conservation ratio (MUST equal 1.00; >1.0 indicates duplication, <1.0 indicates loss)
sum by (component_id) (
  rate(vector_component_sent_events_total{component_id="split_stream"}[5m])
)
/
(
  sum by (component_id) (
    rate(vector_component_received_events_total{component_id="split_stream"}[5m])
  ) > 0
)

# 2. Alert expression: fire if conservation drifts outside [0.999, 1.001] for 2 minutes while receiving traffic
(
  abs(
    (
      sum(rate(vector_component_sent_events_total{component_id="split_stream"}[5m]))
      /
      (sum(rate(vector_component_received_events_total{component_id="split_stream"}[5m])) > 0)
    ) - 1.0
  ) > 0.001
)

# 3. Actual experimental traffic share (verifies ramp matches configured threshold, e.g. 0.10)
sum(rate(vector_component_sent_events_total{component_id="split_stream", output="experiment"}[5m]))
/
(sum(rate(vector_component_sent_events_total{component_id="split_stream"}[5m])) > 0)

# 4. End-to-end post-transform conservation (catches VRL drops INSIDE experiment_pipeline)
sum(rate(vector_log_split_events_total[5m]))
/
(sum(rate(vector_component_received_events_total{component_id="split_stream"}[5m])) > 0)
```

Notice two subtle details here:

- **Guard denominators with `> 0` instead of `clamp_min(..., 1e-9)`**: clamping a zero denominator to `1e-9` turns idle overnight traffic (`0 / 1e-9 = 0`) into `abs(0 - 1.0) == 1.0 > 0.001`, causing Query #2 to fire false-positive conservation alerts whenever traffic drops to zero. Filtering with `> 0` cleanly drops idle series instead.
- **Query #4 catches post-split losses**: even if `exclusive_route` preserves 100% of events, a buggy VRL expression inside `experiment_pipeline` (`drop_on_error: true` or an accidental `abort`) can still drop logs *after* routing. Comparing cumulative post-transform `vector_log_split_events_total` against pre-split `vector_component_received_events_total` catches post-split losses immediately.

## Live 10,000-Event Verification Results on Vector `v0.63.0`

To verify every claim empirically, we generated a 10,000-event NDJSON dataset (`9,700` logs across `1,940` five-line transactions, `200` logs with missing/null/empty `trace_id`, and `100` logs for `tenant_id: "internal-qa"`) and piped it through all six patterns via `vector 0.63.0`:

| Benchmark Scenario | Target Split | Arm Outputs Observed | Total Wired Emitted | Duplicates | Missing / Dropped | Split Transactions | Verdict |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **B1:** Inline `random_float` in 2 `route` arms | 10% / 90% | exp: `1,003`, base: `8,984`, `_unmatched`: `932` | `9,987` (exp + base) | **919 (9.19%)** | **932 (9.32%)** | N/A | **FAIL** (corrupts 18.51% while hiding in total count) |
| **B2:** Naive signed `mod(seahash(k), 10000)` | 10% / 90% | exp: **`5,413` (54.13%)**, base: `4,587` | `10,000` | `0` | `0` | `0` | **FAIL** (5.4x experiment overload) |
| **B3:** Stateless `random_int` + `exclusive_route` | 10% / 90% | exp: `964` (9.64%), base: `9,036` (90.36%) | **`10,000`** | **`0`** | **`0`** | N/A (stateless) | **PASS** (100% conservation) |
| **B4:** Salted Euclidean `seahash` + fallback + multi-arm `exclusive_route` | QA pinned + 5% A + 5% B + 90% base | A: `651` (100 QA + 545 det + 6 fallback), B: `581`, base: `8,768` | **`10,000`** | **`0`** | **`0`** | **`0` / `2,040`** | **PASS** (100% conservation, 0 split traces, safe orphan fallback) |
| **B5:** Shadow Mirror (100% base + 10% `sample`) | 100% + 10% shadow | base: `10,000`, shadow: `914` | `10,914` (109.14%) | `914` (intentional shadow) | `0` on prod | `0` | **PASS** (zero prod risk) |
| **B6:** Non-exclusive `route` (`< 500` & `< 1000`) | 5% / 5% / 90% | A: `558`, B: **`1,143`**, base: `8,857` | `10,558` | **558 (100% of A)** | `0` | `0` | **FAIL** (silently doubles Arm B) |

## End-to-End CI Verification with `vector test`

Lock down every routing boundary, pinned override, missing-key fallback, and scratch-field cleanup in CI using Vector's native [unit testing framework](https://vector.dev/guides/level-up/unit-testing/). Append this `tests:` block directly to `vector-deterministic-multiarm-split.yaml` (the `trace-sample-48`, `trace-sample-20`, and `trace-sample-0` IDs hash deterministically to buckets `188`, `571`, and `1171` under `seahash("exp-parser-v2:" + trace_id)`):

```yaml
tests:
  - name: all_logs_for_same_trace_id_land_in_canary_a
    inputs:
      - insert_at: assign_deterministic_bucket
        type: log
        log_fields:
          trace_id: trace-sample-48
          tenant_id: prod-tenant
          message: "step 1"
      - insert_at: assign_deterministic_bucket
        type: log
        log_fields:
          trace_id: trace-sample-48
          tenant_id: prod-tenant
          message: "step 2"
    outputs:
      - extract_from: canary_a_pipeline
        conditions:
          - type: vrl
            source: '.pipeline_arm == "canary_a" && .split_mode == "deterministic" && .message == "step 1" && !exists(._split_bucket)'
          - type: vrl
            source: '.pipeline_arm == "canary_a" && .split_mode == "deterministic" && .message == "step 2" && !exists(._split_bucket)'
    no_outputs_from:
      - canary_b_pipeline
      - baseline_pipeline

  - name: trace_in_second_band_routes_exclusively_to_canary_b
    inputs:
      - insert_at: assign_deterministic_bucket
        type: log
        log_fields:
          trace_id: trace-sample-20
          tenant_id: prod-tenant
          message: "step 1"
    outputs:
      - extract_from: canary_b_pipeline
        conditions:
          - type: vrl
            source: '.pipeline_arm == "canary_b" && !exists(._split_bucket)'
    no_outputs_from:
      - canary_a_pipeline
      - baseline_pipeline

  - name: trace_in_remainder_routes_exclusively_to_baseline
    inputs:
      - insert_at: assign_deterministic_bucket
        type: log
        log_fields:
          trace_id: trace-sample-0
          tenant_id: prod-tenant
          message: "step 1"
    outputs:
      - extract_from: baseline_pipeline
        conditions:
          - type: vrl
            source: '.pipeline_arm == "baseline" && !exists(._split_bucket)'
    no_outputs_from:
      - canary_a_pipeline
      - canary_b_pipeline

  - name: pinned_qa_tenant_overrides_baseline_bucket_into_canary_a
    inputs:
      - insert_at: assign_deterministic_bucket
        type: log
        log_fields:
          trace_id: trace-sample-0
          tenant_id: internal-qa
          message: "qa synthetic probe"
    outputs:
      - extract_from: canary_a_pipeline
        conditions:
          - type: vrl
            source: '.pipeline_arm == "canary_a" && .tenant_id == "internal-qa"'
    no_outputs_from:
      - canary_b_pipeline
      - baseline_pipeline

  - name: missing_trace_id_falls_back_cleanly_without_crashing
    inputs:
      - insert_at: assign_deterministic_bucket
        type: log
        log_fields:
          tenant_id: prod-tenant
          message: "cron tick without trace_id"
    outputs:
      - extract_from: assign_deterministic_bucket
        conditions:
          - type: vrl
            source: 'b = int(._split_bucket) ?? -1; ._split_mode == "random_fallback" && b >= 0 && b < 10000'
```

Run validation and unit tests locally or in your CI gate:

```bash
vector validate --no-environment vector-deterministic-multiarm-split.yaml
vector test vector-deterministic-multiarm-split.yaml
```

Actual output verified on Vector `v0.63.0`:

```text
√ Loaded ["vector-deterministic-multiarm-split.yaml"]
√ Transforms configuration
√ Sinks configuration
-----------------------------------------------------------------------------------
                                                                          Validated
Running tests
test all_logs_for_same_trace_id_land_in_canary_a ... passed
test trace_in_second_band_routes_exclusively_to_canary_b ... passed
test trace_in_remainder_routes_exclusively_to_baseline ... passed
test pinned_qa_tenant_overrides_baseline_bucket_into_canary_a ... passed
test missing_trace_id_falls_back_cleanly_without_crashing ... passed
```

Notice how `no_outputs_from:` in `vector test` explicitly asserts **mutual exclusivity**: if someone mistakenly swaps `exclusive_route` for non-exclusive `route` with overlapping thresholds (`< 500` and `< 1000`), `all_logs_for_same_trace_id_land_in_canary_a` (whose bucket `188` satisfies both conditions) immediately fails its `no_outputs_from: [canary_b_pipeline]` check in CI before the config ever reaches production. And pinning `.message == "step 1"` and `.message == "step 2"` on the two output conditions ensures neither event in the transaction can be silently dropped while letting the test pass.

## Safe Experiment Ramp-Up and Zero-Loss Rollback Checklist

Because deterministic buckets are monotonic (`[0, 100)` is a strict subset of `[0, 500)`, which is a strict subset of `[0, 2500)`), ramping an experiment up never churns already-enrolled transactions back to baseline:

| Rollout Stage | `_split_bucket` Condition | Experiment Share | Baseline (`_unmatched`) Share | Required Guardrail Before Advancing |
| --- | --- | --- | --- | --- |
| **0. Kill Switch / Dry Run** | `false` (or `< 0`) | 0% (or QA tenant only) | 100% | `vector validate` + `vector test` pass; conservation ratio `== 1.000` |
| **1. Canary Smoke Test** | `< 100` | 1% | 99% | Zero VRL errors in `experiment_pipeline`; `component_discarded_events_total == 0` |
| **2. Initial Experiment** | `< 500` | 5% | 95% | Compare latency, CPU, parsed field completeness, and byte size across `pipeline.arm` in OneUptime |
| **3. Expanded Cohort** | `< 2500` | 25% | 75% | Post-transform conservation ratio in `[0.999, 1.001]` over 24h peak traffic |
| **4. 50/50 Bake** | `< 5000` | 50% | 50% | Sink backpressure, retry rate, and billing footprint within budget |
| **5. Full Promotion** | `< 10000` -> remove splitter | 100% | 0% | Remove `assign_split_bucket` and `split_stream` in a follow-up cleanup PR |
| **Emergency Rollback** | Set condition to `false` (or `< 0`) | 0% | **100% instant restore** | Reload Vector (`SIGHUP` or rolling config update); `_unmatched` absorbs 100% with zero dropped logs |

## Summary

- **Do not use `sample` to partition a log stream**: even in Vector `v0.63.0` (with [`#16432`](https://github.com/vectordotdev/vector/issues/16432) and RFC [`#14708`](https://github.com/vectordotdev/vector/pull/14708) still open), `sample` exposes a single default output port and permanently discards non-matching events.
- **Pre-compute one bucket in `remap`, then route via `exclusive_route` + `_unmatched`**: computing a single integer in `[0, 9999]` before routing avoids the inline `random_float()` double-draw bug (which silently duplicated 9.19% and dropped 9.32% in our 10,000-event test) and prevents overlapping-threshold duplication across arms.
- **Avoid signed modulo traps in deterministic splits**: VRL's `seahash()` returns signed `i64` and `mod()` preserves negative signs, routing ~55% to `< 1000`. Use Euclidean modulo `mod(mod(seahash("exp-id:" + key), 10000) + 10000, 10000)` (or an 8-hex-character `sha2` slice for cross-tool portability), coerce with `(int(._split_bucket) ?? 10000)` to prevent `E100` errors, and fall back to `random_int(0, 10000)` when `trace_id` is absent.
- **Match the pattern to your blast radius**: use a **Shadow Mirror** (fan-out + `sample`, 110% volume) to validate brand-new destructive parsers safely, then transition to a **Disjoint Partition** (`remap` + `exclusive_route`, 100% volume) to ramp traffic without double-billing.
- **Prove conservation continuously**: export `internal_metrics` (`component_received_events_total` and per-output `component_sent_events_total`) alongside post-transform `log_to_metric` counters (normalized with `aggregate` + `incremental_to_absolute` for PromQL `rate()` compatibility) via `opentelemetry` (`encoding.codec: otlp`) to OneUptime, and alert if `sent / received` ever drifts from `1.0` during active traffic.
