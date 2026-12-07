# Test Vector Log Sampling Counts Across Bursts, Not Just Event Content

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Vector, Log Sampling, Logging, Testing, Observability, SRE

Description: Test Vector log sampling counts across realistic input bursts in CI instead of relying on content-only vector test checks that miss rate, exclude, group_by, and key_field bugs.

A teammate opens a small pull request to adjust a Vector [`sample` transform](https://vector.dev/docs/reference/configuration/transforms/sample/). One typo slips in: `rate: 10` becomes `rate: 1` (turning off sampling completely), or `rate: 100` (dropping 99% of logs), or an `exclude` condition changes from `"error"` to `"err"`, or `group_by: "{{ service }}"` gets deleted during a refactor. CI runs [`vector test`](https://vector.dev/docs/reference/configuration/unit-tests/), every unit test reports `passed`, the change rolls out, and an hour later you are staring at either a 10x log ingestion bill spike or an empty error panel during a production incident.

This happens because standard `vector test` assertions inspect **whether at least one output event matches a content predicate**, not how many events survived across a realistic stream of traffic. Even after Vector added `expected_event_count` in `v0.56.0`, checking a single aggregate integer on a handful of YAML fixtures still cannot verify per-service fairness, exclude isolation, or transaction-level `key_field` coherence across thousands of events.

Every Rust code citation, YAML configuration, `vector test` output, and burst benchmark in this guide was verified against pinned upstream source in **Vector `v0.63.0`** ([`src/config/unit_test/unit_test_components.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/config/unit_test/unit_test_components.rs), [`src/config/unit_test/mod.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/config/unit_test/mod.rs), [`src/transforms/sample/config.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/sample/config.rs), [`src/transforms/sample/transform.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/sample/transform.rs), [`lib/vector-common/src/sampling.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/lib/vector-common/src/sampling.rs), [`src/internal_events/sample.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/internal_events/sample.rs), and [`lib/opentelemetry-proto/src/metrics.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/lib/opentelemetry-proto/src/metrics.rs)) and executed live with the `vector 0.63.0` binary.

## Why Content-Only `vector test` Checks Miss Sampling Regressions

Look at how Vector's unit-test sink evaluates `outputs[].conditions` in [`UnitTestSink::run`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/config/unit_test/unit_test_components.rs):

```rust
for (j, condition) in check.iter().enumerate() {
    let mut condition_errors = Vec::new();
    for event in &output_events {
        match condition.check_with_context(event.clone()).0 {
            Ok(()) => {
                condition_errors.clear();
                break;
            }
            Err(error) => {
                condition_errors.push(format!("  condition[{j}]: {error}"));
            }
        }
    }
    check_errors.extend(condition_errors);
}
```

Notice the `break;` inside the `Ok(())` arm. Each condition is an **existential check**: it clears all previous failures and immediately succeeds as soon as **a single output event** satisfies the condition. It does not check whether *all* emitted events satisfy the condition, and it does not check *how many* events reached the sink.

Now pair that with how [`StaticSampleState::sample`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/sample/transform.rs) initializes a counter-based sampler:

```rust
Self::Rate { rate, counter } => {
    let old_counter_value = *counter;
    *counter += 1;
    old_counter_value % *rate == 0
}
```

Because `counter` starts at `0` and `0 % rate == 0` is `true` for every positive integer `rate`, **event #0 is always retained**. Feed 1 event - or even 20 events - into a content-only unit test:

```yaml
transforms:
  sample_info:
    type: sample
    inputs: [app_logs]
    rate: 10

tests:
  - name: naive_content_only
    inputs:
      - insert_at: sample_info
        type: log
        log_fields:
          level: info
          service: checkout
    outputs:
      - extract_from: sample_info
        conditions:
          - type: vrl
            source: '.level == "info" && .service == "checkout"'
```

Running this exact test on `vector 0.63.0` with `rate: 10`, `rate: 1`, and `rate: 100` (even when expanded to 20 input events) produces the exact same green result every time:

```text
--- rate: 10 ---
test content_only_20_events_rate_10 ... passed
--- rate: 1 ---
test content_only_20_events_rate_1 ... passed
--- rate: 100 ---
test content_only_20_events_rate_100 ... passed
```

A 100x shift in production log volume leaves zero signal in CI.

### What `expected_event_count` Fixed (and Three Gaps That Remain)

Community issue [vectordotdev/vector#20278](https://github.com/vectordotdev/vector/issues/20278) requested event-count assertions in `vector test`, and [PR #25186](https://github.com/vectordotdev/vector/pull/25186) landed `expected_event_count` in **Vector `v0.56.0`**. In [`UnitTestSink::run`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/config/unit_test/unit_test_components.rs), setting `expected_event_count` checks `output_events.len()` against a single exact integer:

```yaml
outputs:
  - extract_from: sample_info
    expected_event_count: 2
    conditions:
      - type: vrl
        source: '.level == "info"'
```

With 20 input events, `expected_event_count: 2` catches simple static `rate` typos on `vector 0.63.0`:

```text
--- rate: 1 ---
expected 2 events from transforms ["sample_info"], but received 20

--- rate: 100 ---
expected 2 events from transforms ["sample_info"], but received 1
```

That is a huge improvement over content-only checks, and you should use it on Vector `v0.56.0+` (older Vector releases reject the field entirely). However, `expected_event_count` still leaves **three critical blind spots** for real sampling pipelines:

1. **No burst generator in `tests[].inputs[]`:** In [`build_and_validate_inputs`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/config/unit_test/mod.rs), every `inputs[]` block produces one `Event`. With only 1 to 10 YAML events, `ceil(10 / 10) == ceil(10 / 100) == 1`, so even `expected_event_count: 1` cannot distinguish `rate: 10` from `rate: 100`. Maintaining 1,000 to 10,000 handwritten YAML input items is unworkable.
2. **Total count only - cancelling bugs still pass:** Suppose a test feeds 5 `error` logs and 20 `info` logs into a `rate: 10` sampler with `exclude: '.level == "error"'`. The expected total is `5 + 2 = 7`. Now break **both** `exclude` (`'.level == "err"'`) and `rate` (`rate: 4`): Vector samples all 25 events 1-in-4, emitting `ceil(25 / 4) = 7` total events (`2` errors and `5` info). We ran that exact broken config on `vector 0.63.0` with `expected_event_count: 7` plus conditions for both `level == "error"` and `level == "info"` - and **`vector test` passed**, even though 60% of production errors were silently dropped! The same blind spot hides missing `group_by` when a noisy service takes 202 slots and starves a quiet service to `0` (`202 + 0 == 200 + 2`).
3. **Exact integer equality breaks on `key_field`:** Hash-based transaction sampling (`key_field: trace_id`) does not emit an exact `M / N` count across distinct keys; it follows a binomial distribution around `n * p`, and its main correctness invariant is **zero split transactions** (every kept trace keeps all of its lines). `expected_event_count` supports neither tolerance intervals nor per-key integrity checks.

```mermaid
flowchart TD
    In["Burst Input (e.g. 200 error + 1,000 info, or 2,000 traces x 5 lines)"] --> Sample["Vector sample transform"]
    Sample --> Out["Emitted Events (output_events)"]

    Out --> C1["vector test: conditions only"]
    C1 --> C1R["Breaks on 1st matching event -> rate:1, rate:10, rate:100 ALL PASS"]

    Out --> C2["vector test: expected_event_count"]
    C2 --> C2R["Checks total len() == N only -> misses cancelling exclude/group_by bugs and key_field splits"]

    Out --> C3["Streaming --config Burst Harness"]
    C3 --> C3A["Exact per-level counts + exclude isolation"]
    C3 --> C3B["Per-group counts under asymmetric floods"]
    C3 --> C3C["All-or-nothing key_field check + 4-sigma binomial bounds"]
```

## Under the Hood: Exact Counting Math in Vector's `sample` Transform

To write tight, non-flaky burst assertions, you need the exact mechanics inside [`src/transforms/sample/transform.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/sample/transform.rs) and [`lib/vector-common/src/sampling.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/lib/vector-common/src/sampling.rs) for Vector `v0.63.0`. Five details directly dictate what counts your tests must expect.

### 1. Static `rate: N` Starts at Counter `0`

For a single stream of `M` non-excluded events (`M >= 1`) without `key_field`, `StaticSampleState::Rate` retains events at zero-based indices `0, N, 2N, ...`. The exact retained count is:

```text
kept(M, N) = ceil(M / N) = (M + N - 1) // N
```

For `rate: 10`, `M = 1000` retains exact `100`, while `M = 1001` retains exact `101`.

### 2. Static `ratio: p` Uses a Floating-Point Phase Accumulator

In [`lib/vector-common/src/sampling.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/lib/vector-common/src/sampling.rs), `RatioSampler` initializes `value = 1.0 - ratio` and advances on each event:

```rust
pub fn sample(&mut self) -> bool {
    let increment = self.value + self.ratio;
    self.value = if increment >= 1.0 {
        increment - 1.0
    } else {
        increment
    };
    increment >= 1.0
}
```

Because `RatioSampler` accumulates in IEEE-754 `f64`, dyadic fractions (`0.25`, `0.5`, `0.75`) are exact while non-dyadic decimals (`0.1`, `0.3`) can land `1e-16` below `1.0` on boundary events. Running `vector 0.63.0` live across `M = 1000` and `M = 1001` events shows this immediately:

```text
ratio=0.1:  M=1000 -> 100, M=1001 -> 100   (float drift delays boundary by 1 event)
ratio=0.13: M=1000 -> 130, M=1001 -> 131
ratio=0.25: M=1000 -> 250, M=1001 -> 251   (exact binary64)
ratio=0.3:  M=1000 -> 300, M=1001 -> 300   (float drift delays boundary by 1 event)
ratio=0.75: M=1000 -> 750, M=1001 -> 751   (exact binary64)
```

For `ratio: p` over `M` events, assert `math.floor(M * p) <= kept <= math.ceil(M * p)` (or exact `round(M * p)` when `M * p` is an integer multiple like `M = 1000, p = 0.13 -> 130`), rather than rigidly assuming `ceil(M * p)` on off-boundary burst sizes.

### 3. `exclude` Short-Circuits Before Counters and `sample_rate`

At the top of `Sample::transform` in [`transform.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/sample/transform.rs), `exclude` returns immediately when matched:

```rust
if let Some(condition) = self.exclude.as_ref() {
    let (result, event) = condition.check(event);
    if result {
        output.push(None, event);
        return;
    }
    event
}
```

Excluded events (such as `level == "error"` or `level == "fatal"`) are:

- Retained at **100%** (exact `E / E`).
- Emitted **without** a `sample_rate` field (see [Exclude Critical Events from Vector Sampling](https://oneuptime.com/blog/post/2026-12-01-how-to-keep-critical-events-out-of-vector-sampling-with-an-explicit-exclusion-condition/view) and [How to Record Vector Sampling Rates in Events for Downstream Count Estimates](https://oneuptime.com/blog/post/2026-12-07-record-vector-sampling-rates-in-events-downstream-counts/view)).
- Completely isolated from the sampling state: injecting 200 or 20,000 excluded errors in the middle of an `info` burst does **not** advance the `info` counter or create `group_by` entries.

### 4. `group_by` Takes a Template String and Staggers New Groups

Two details in `v0.63.0` trip up teams frequently:

- **Syntax:** In [`src/transforms/sample/config.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/sample/config.rs), `sample.group_by` is an `Option<UnconfinedTemplate>` - a **single template string** such as `group_by: "{{ service }}"` or `group_by: "{{ hostname }}-{{ service }}"`, **not** a YAML array like `reduce.group_by`. Passing `group_by: ["{{ service }}"]` fails `vector validate` with `Coercion failed at 'transforms.s.group_by': No matching oneOf variant`.
- **Staggered group admission:** In [`transform.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/sample/transform.rs), when an unseen group arrives, Vector does **not** initialize every new group at `counter = 0`. Instead, `Sample::sample_group` clones `state.next_group_state.take_next()`, advancing the shared admission counter by 1 per newly admitted group. This prevents high-cardinality or LRU-evicted groups (`max_state_bytes`, default 128 MiB) from accidentally keeping 100% of first events.

We verified this live on `vector 0.63.0` with `rate: 10`, `group_by: "{{ service }}"`, and 5 events each for `checkout` and `billing`:

```text
checkout_first (5 checkout, then 5 billing) -> kept: [('checkout', 0)]
billing_first  (5 billing,  then 5 checkout) -> kept: [('billing', 0)]
```

The first admitted group starts at phase `0` (keeps `seq=0`), while the second admitted group starts at phase `1` (keeps `0` of its first 5 events, then keeps its 10th event when its counter hits `10`).

The testing takeaway is clean: for a group receiving `M` events at `rate: N`, the kept count is always within `[floor(M / N), ceil(M / N)]` - and whenever `M` is an exact multiple of `N` (such as `20` or `2000` for `rate: 10`), **every starting phase yields exact `M / N`** (`2` and `200`), making per-group assertions order-independent and exact.

### 5. `key_field` Hashing Is All-or-Nothing With Binomial Variance

When `key_field` is set (for example `key_field: trace_id`), [`SampleMode::hash_within_ratio`](https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/sample/transform.rs) hashes `value.to_string_lossy().as_bytes()` using `seahash::hash`:

- With `rate: N`: kept when `hash.is_multiple_of(rate)` (`hash % rate == 0`).
- With `ratio: p`: kept when `hash <= (ratio * u128::from(u64::MAX) as f64) as u64`.
- **Silent fallback:** If an event lacks `key_field`, `static_key_sample` evaluates to `None`, and Vector silently falls back to `group_state.static_state.sample()` (independent counter/ratio sampling), shattering transactions into partial traces!

Because each distinct key hashes independently with retention probability `p` (`1 / N` or `ratio`), across `n` distinct keys each emitting `L` lines, the number of retained keys `K` follows `Binomial(n, p)` with mean `mu = n * p` and standard deviation `sigma = sqrt(n * p * (1 - p))`, while total retained lines are `K * L` (for deeper math on why line percentage diverges from transaction percentage under skewed sizes, see [How to Sample All Logs for a Transaction Together with Vector `key_field`](https://oneuptime.com/blog/post/2026-12-01-how-to-sample-all-logs-for-a-transaction-together-with-vector-key-field/view) and [Why Vector Transaction Sampling Does Not Keep a Fixed Percentage of Lines](https://oneuptime.com/blog/post/2026-12-01-how-to-explain-why-vector-transaction-sampling-does-not-keep-the-configured-percentage-of-log-lines/view)).

### Vector `v0.63.0` Sampling Count Formulas and CI Assertion Matrix

| `sample` Feature | Internal Mechanism (`v0.63.0`) | Exact Count Across Burst of `M` Events | Recommended CI Assertion | Primary Bug Caught |
| --- | --- | --- | --- | --- |
| `rate: N` (single stream) | `counter` starts at `0`, keeps `c % N == 0` | Exact `ceil(M / N)` | `kept == math.ceil(M / N)` and `sample_rate == str(N)` | Wrong `rate` (`1`, `100`, typo) |
| `ratio: p` (single stream) | `RatioSampler` (`f64` phase accumulator from `1 - p`) | `[floor(M * p), ceil(M * p)]` (IEEE-754 drift up to 1) | `floor(M * p) <= kept <= ceil(M * p)` | Wrong `ratio` (`1.0`, `0.01`) |
| `exclude` (e.g. `error`) | Early return before counter and `rate_key` | Exact `E / E` kept, `0` counter drift on non-excluded | `kept_err == E`, `"sample_rate" not in err`, exact non-excluded indices | Broken VRL predicate, case/field mismatch |
| `group_by: "{{ service }}"` | Per-group LRU cache with staggered `next_group_state` | Exact `M_g / N` when `M_g % N == 0`; else `[floor(M_g/N), ceil(M_g/N)]` | Exact per-group counts under worst-case interleaved flood | Missing `group_by`, bad template field, tenant starvation |
| `key_field: trace_id` | `seahash::hash(key)` (`% rate == 0` or `<= threshold`) | `K ~ Binomial(n, p)` keys, every kept key has `L / L` lines | `0` split keys AND `K` inside `[mu - 4*sigma, mu + 4*sigma]` | Missing/renamed `key_field` fallback, wrong `rate`/`ratio` |

```mermaid
flowchart TD
    Q1{"Does the sample transform use key_field?"}
    Q1 -- "Yes" --> KF["Generate n >= 1,000 distinct keys x L lines"]
    KF --> KF1["Shuffle burst with fixed PRNG seed (e.g. Random(42))"]
    KF1 --> KF2["Assert 0 split keys (every retained key has count == L)"]
    KF2 --> KF3["Assert kept_keys in 4-sigma Binomial interval (mu +/- 4*sigma)"]

    Q1 -- "No" --> Q2{"Does it use group_by?"}
    Q2 -- "Yes" --> GB["Interleave noisy group + quiet group aligned off mod N"]
    GB --> GB1["Choose per-group burst sizes M_g divisible by N"]
    GB1 --> GB2["Assert exact per-group count M_g / N (order-independent)"]

    Q2 -- "No" --> Q3{"rate: N or ratio: p?"}
    Q3 -- "rate: N" --> R1["Assert exact kept == ceil(M / N) across M >= 1,000"]
    Q3 -- "ratio: p" --> R2["Assert floor(M * p) <= kept <= ceil(M * p) across M >= 1,000"]

    GB2 --> EX{"Has exclude condition?"}
    R1 --> EX
    R2 --> EX
    KF3 --> EX
    EX -- "Yes" --> EX1["Interleave E excluded events; assert E/E kept, no sample_rate, 0 sampling drift"]
    EX -- "No" --> Done["Ready for CI gate"]
    EX1 --> Done
```

## Checking Counts Inside `vector test` With a `reduce` Overlay (and Its Limits)

Before wiring an external test harness, it is worth knowing what you **can** accomplish purely inside `vector test` by combining your untouched production `transforms.yaml` with a test-only `reduce` overlay file (using Vector's [`reduce` transform](https://vector.dev/docs/reference/configuration/transforms/reduce/)).

Because `UnitTest::run` drains all unit-test sources and calls `topology.stop()`, `reduce` cleanly flushes its in-memory groups at the end of each unit test. You can attach a tiny `remap` + `reduce` pair in `tests/reduce-smoke.yaml` to count retained events per `level`:

```yaml
# tests/reduce-smoke.yaml (passed alongside pipeline/transforms.yaml)
transforms:
  tag_unit:
    type: remap
    inputs: [sample_info_logs]
    source: |
      .kept_count = 1

  count_by_level:
    type: reduce
    inputs: [tag_unit]
    group_by: ["level"]
    merge_strategies:
      kept_count: sum

tests:
  - name: multi_file_reduce_smoke
    inputs:
      # 2 error events + 11 info events (at rate: 10 -> 2 error + ceil(11/10)=2 info)
      - insert_at: sample_info_logs
        type: log
        log_fields: { level: error, service: checkout }
      - insert_at: sample_info_logs
        type: log
        log_fields: { level: error, service: checkout }
      - insert_at: sample_info_logs
        type: log
        log_fields: { level: info, service: checkout }
      - insert_at: sample_info_logs
        type: log
        log_fields: { level: info, service: checkout }
      - insert_at: sample_info_logs
        type: log
        log_fields: { level: info, service: checkout }
      - insert_at: sample_info_logs
        type: log
        log_fields: { level: info, service: checkout }
      - insert_at: sample_info_logs
        type: log
        log_fields: { level: info, service: checkout }
      - insert_at: sample_info_logs
        type: log
        log_fields: { level: info, service: checkout }
      - insert_at: sample_info_logs
        type: log
        log_fields: { level: info, service: checkout }
      - insert_at: sample_info_logs
        type: log
        log_fields: { level: info, service: checkout }
      - insert_at: sample_info_logs
        type: log
        log_fields: { level: info, service: checkout }
      - insert_at: sample_info_logs
        type: log
        log_fields: { level: info, service: checkout }
      - insert_at: sample_info_logs
        type: log
        log_fields: { level: info, service: checkout }
    outputs:
      - extract_from: count_by_level
        expected_event_count: 2
        conditions:
          - type: vrl
            source: '.level == "error" && .kept_count == 2'
          - type: vrl
            source: '.level == "info" && .kept_count == 2'
```

Running `vector test pipeline/transforms.yaml tests/reduce-smoke.yaml` passes on the valid config (`2` error + `2` info = `4` events) and catches the exact cancelling bug (`rate: 4` + broken `exclude`, which still emits `ceil(13 / 4) = 4` total events - `1` error and `3` info - fooling a plain `expected_event_count: 4` check):

```text
check[0] for transforms ["count_by_level"] failed conditions:
  condition[0]: source execution resolved to false
  condition[0]: source execution resolved to false
  condition[1]: source execution resolved to false
  condition[1]: source execution resolved to false

output payloads from ["count_by_level"] (events encoded as JSON):
  {"kept_count":3,"level":"info","sample_rate":"4",...}
  {"kept_count":1,"level":"error","sample_rate":"4",...}
```

### Why `reduce` Inside `vector test` Still Hits a Wall on Real Bursts

- **YAML fixture explosion:** Testing `rate: 100` or 2,000 traces x 5 lines requires thousands of `inputs:` entries.
- **Existential trap on high-cardinality keys:** If you `reduce` by `trace_id` and write a condition `.kept_count == 5`, Vector's existential `break;` loop passes as long as **1 trace** kept 5 lines, even if **199 other traces** were split into 1 line each! You would have to bolt on an extra `route` transform filtering `.kept_count != 5` plus `no_outputs_from` just to detect split traces.
- **No statistical tolerance bands:** `vector test` cannot compute binomial confidence bounds over thousands of `seahash` keys.

### Comparison of Vector Sampling Verification Approaches

| Approach | Tests Exact Production YAML? | Burst Scale | Catches `rate` / `ratio` Typos | Catches `exclude` + `group_by` Skew | Catches `key_field` Split Traces | Best Role |
| --- | --- | --- | --- | --- | --- | --- |
| `vector test` (content conditions only) | Yes | 1-20 events | No | No | No | Field parsing and VRL schema checks only |
| `vector test` + `expected_event_count` (`v0.56.0+`) | Yes | 20-50 events | Partial (if `M > N`) | No (cancelling totals pass) | No | Fast sanity check for fan-out VRL transforms |
| `vector test` + `reduce` overlay | Yes (multi-file) | 20-100 events | Yes | Yes (for small groups) | Only with extra `route` + `no_outputs_from` | Fast deterministic unit smoke check |
| Live `--config` stdin/stdout burst harness | Yes (multi-file) | 1,000-50,000+ events in ~1-2 s | Yes (exact / `+- 1`) | Yes (worst-case interleaving) | Yes (0 splits + 4-sigma bounds) | **Primary CI gate for sampling logic** |
| Production `internal_metrics` -> OneUptime | Live fleet | Millions/min | Yes (runtime drift) | Yes (with bounded `include_group_tag`) | Indirectly (overall ratio shift) | **Continuous production safeguard** |

## Building a Fast CI Burst Harness Over Untouched Production YAML

The cleanest way to test sampling counts at realistic burst scale is to run the real `vector` binary in CI with **two `--config` flags**:

1. Your **untouched production transforms file** (`pipeline/transforms.yaml`).
2. An **ephemeral test harness file** that wires `stdin` (JSONL) into the production transform inputs and sends the transform outputs to `console` (`target: stdout`, `encoding.codec: json`).

When `stdin` hits EOF, Vector flushes every transform buffer cleanly to `stdout` and exits with code `0` in roughly 300-400 ms per invocation - with zero bytes on `stderr` under `--quiet`.

> **Important config layout rule:** Keep `transforms:` in its own file (`pipeline/transforms.yaml`) separate from production `sources:` and `sinks:` (`pipeline/prod-io.yaml`), and load both in production via `--config-dir` or multiple `--config` flags. If you overlay a harness defining `sources.app_logs` on top of a monolithic file that *also* defines `sources.app_logs`, Vector rejects the duplicate component key immediately (`x duplicate source id found: app_logs`).

```mermaid
flowchart LR
    subgraph Shared["Untouched Production Config"]
        T["pipeline/transforms.yaml (sample_info_logs, sample_tx_logs)"]
    end

    subgraph Prod["Production Deploy (--config-dir)"]
        PSrc["pipeline/prod-io.yaml (kubernetes_logs / otlp sources)"]
        PSink["pipeline/prod-io.yaml (OneUptime log & metric sinks)"]
    end

    subgraph CI["CI Burst Harness (--config transforms.yaml --config harness.yaml)"]
        Gen["Python Burst Generator (JSONL -> stdin)"] --> S["harness.yaml (stdin source)"]
        Out["harness.yaml (console stdout JSONL sink)"] --> Assert["Python Count, Exclude, Group & Split-Trace Assertions"]
    end

    PSrc --> T
    T --> PSink
    S --> T
    T --> Out
```

### Step 1: Production `pipeline/transforms.yaml`

Here is a realistic production transforms file with two sampling pipelines: one counter-based multi-service `info` sampler (`rate: 10`, `group_by: "{{ service }}"`, `exclude` errors) and one `key_field: trace_id` transaction sampler (`rate: 10`, `exclude` errors).

```yaml
# pipeline/transforms.yaml
transforms:
  sample_info_logs:
    type: sample
    inputs: [app_logs]
    rate: 10
    group_by: "{{ service }}"
    exclude:
      type: vrl
      source: '.level == "error" || .level == "fatal"'
    internal_metrics:
      include_group_tag: true

  sample_tx_logs:
    type: sample
    inputs: [tx_logs]
    rate: 10
    key_field: trace_id
    exclude:
      type: vrl
      source: '.level == "error" || .level == "fatal"'
```

### Step 2: Zero-Dependency Python 3 Burst Harness (`tests/test_sampling_bursts.py`)

This script uses only the Python 3 standard library, runs all four burst scenarios against the real `vector` binary and the untouched `pipeline/transforms.yaml`, and catches rate, exclude, group isolation, and transaction-splitting regressions in under 1.5 seconds.

```python
#!/usr/bin/env python3
"""Burst-count test harness for Vector sample transforms.

Executes the untouched production transforms YAML via multi-file --config overlay
with a stdin/console harness, verifying exact deterministic counts, exclude isolation,
group_by fairness, and key_field transaction coherence across multi-thousand-event bursts.
"""

from __future__ import annotations

import argparse
import collections
import json
import math
import os
import random
import subprocess
import sys
import tempfile
import time
from pathlib import Path
from typing import Any


def run_vector_burst(
    vector_bin: str,
    prod_transforms_path: Path,
    harness_yaml: str,
    events: list[dict[str, Any]],
) -> tuple[list[dict[str, Any]], float]:
    """Run Vector with prod transforms + ephemeral harness YAML over JSONL stdin/stdout."""
    with tempfile.NamedTemporaryFile("w", suffix=".yaml", delete=False) as tf:
        tf.write(harness_yaml)
        harness_path = Path(tf.name)

    try:
        payload = "".join(json.dumps(e, separators=(",", ":")) + "\n" for e in events)
        t0 = time.perf_counter()
        proc = subprocess.run(
            [
                vector_bin,
                "--quiet",
                "--config",
                str(prod_transforms_path),
                "--config",
                str(harness_path),
            ],
            input=payload,
            text=True,
            capture_output=True,
            check=False,
            timeout=30,
        )
        elapsed_ms = (time.perf_counter() - t0) * 1000.0
        if proc.returncode != 0:
            raise RuntimeError(
                f"vector exited with code {proc.returncode}:\n{proc.stderr}"
            )
        out_events = [
            json.loads(line) for line in proc.stdout.splitlines() if line.strip()
        ]
        return out_events, elapsed_ms
    finally:
        harness_path.unlink(missing_ok=True)


# Note: unused production transforms in the same file still need a finite dummy source
# (demo_logs with count: 0) and a blackhole sink so Vector validates and exits at EOF.
HARNESS_INFO = """\
sources:
  app_logs:
    type: stdin
    decoding:
      codec: json
  tx_logs:
    type: demo_logs
    format: json
    count: 0

sinks:
  out_info:
    type: console
    inputs: [sample_info_logs]
    target: stdout
    encoding:
      codec: json
  drop_tx:
    type: blackhole
    inputs: [sample_tx_logs]
"""

HARNESS_TX = """\
sources:
  app_logs:
    type: demo_logs
    format: json
    count: 0
  tx_logs:
    type: stdin
    decoding:
      codec: json

sinks:
  drop_info:
    type: blackhole
    inputs: [sample_info_logs]
  out_tx:
    type: console
    inputs: [sample_tx_logs]
    target: stdout
    encoding:
      codec: json
"""


def test_steady_rate_burst(vector_bin: str, prod_yaml: Path) -> str:
    """Scenario 1: 1,000 info logs at rate: 10 must retain exact ceil(1000/10) = 100."""
    n_events = 1000
    rate = 10
    expected = math.ceil(n_events / rate)
    events = [
        {"seq": i, "level": "info", "service": "checkout", "msg": "order ok"}
        for i in range(n_events)
    ]
    out, ms = run_vector_burst(vector_bin, prod_yaml, HARNESS_INFO, events)
    assert len(out) == expected, f"expected {expected} events, got {len(out)}"
    bad_rate = [e for e in out if e.get("sample_rate") != str(rate)]
    assert not bad_rate, f"{len(bad_rate)} events missing sample_rate={rate}"
    return f"PASS steady_rate_burst: {len(out)}/{n_events} kept (exact={expected}) in {ms:.0f} ms"


def test_mixed_exclude_error_spike(vector_bin: str, prod_yaml: Path) -> str:
    """Scenario 2: 200 errors interleaved with 1,000 info logs.

    Errors must be 100% retained with NO sample_rate field, and must NOT advance
    the info sampler counter (info must keep exact modulo-10 indices 0, 10, ..., 990).
    """
    events: list[dict[str, Any]] = []
    info_seq = 0
    err_seq = 0
    for i in range(1000):
        events.append({"seq": info_seq, "level": "info", "service": "checkout"})
        info_seq += 1
        if i % 5 == 0:
            events.append({"seq": err_seq, "level": "error", "service": "checkout"})
            err_seq += 1

    out, ms = run_vector_burst(vector_bin, prod_yaml, HARNESS_INFO, events)
    errors = [e for e in out if e.get("level") == "error"]
    infos = [e for e in out if e.get("level") == "info"]

    assert len(errors) == 200, f"expected 200/200 errors kept, got {len(errors)}"
    assert all("sample_rate" not in e for e in errors), "excluded errors must not be stamped"
    assert len(infos) == 100, f"expected 100/1000 info kept, got {len(infos)}"
    info_seqs = [e["seq"] for e in infos]
    assert info_seqs == list(range(0, 1000, 10)), "interleaved errors perturbed info counter"
    return (
        f"PASS mixed_exclude_error_spike: errors={len(errors)}/200, "
        f"info={len(infos)}/1000 (0 counter drift) in {ms:.0f} ms"
    )


def test_asymmetric_multitenant_group_by(vector_bin: str, prod_yaml: Path) -> str:
    """Scenario 3: Noisy checkout (2,000) + quiet billing (20) interleaved off mod 10.

    Every billing event lands on global index 10*b + 1 (always == 1 mod 10).
    With group_by: "{{ service }}", billing gets its own counter and retains exact 2/20.
    Without group_by, billing starves to 0/20 while checkout absorbs 202/2000!
    """
    events: list[dict[str, Any]] = []
    checkout_sent = 0
    for b in range(20):
        events.append({"seq": checkout_sent, "level": "info", "service": "checkout"})
        checkout_sent += 1
        events.append({"seq": b, "level": "info", "service": "billing"})
        for _ in range(8):
            events.append({"seq": checkout_sent, "level": "info", "service": "checkout"})
            checkout_sent += 1
    while checkout_sent < 2000:
        events.append({"seq": checkout_sent, "level": "info", "service": "checkout"})
        checkout_sent += 1

    out, ms = run_vector_burst(vector_bin, prod_yaml, HARNESS_INFO, events)
    counts = collections.Counter(e["service"] for e in out)
    assert counts["checkout"] == 200 and counts["billing"] == 2, (
        f"expected checkout=200 & billing=2, got checkout={counts['checkout']} & billing={counts['billing']}"
    )
    return (
        f"PASS asymmetric_multitenant_group_by: checkout={counts['checkout']}/2000, "
        f"billing={counts['billing']}/20 in {ms:.0f} ms"
    )


def test_key_field_transaction_coherence(vector_bin: str, prod_yaml: Path) -> str:
    """Scenario 4: 2,000 traces x 5 lines = 10,000 events with key_field: trace_id.

    Asserts:
      1. All-or-nothing per trace_id: ZERO split traces (every kept trace has 5 lines).
      2. Retained trace count lies within the 4-sigma binomial interval around n * p = 200.
    """
    n_traces = 2000
    lines_per_trace = 5
    p = 1.0 / 10.0

    events: list[dict[str, Any]] = []
    for step in range(lines_per_trace):
        for t in range(n_traces):
            events.append(
                {
                    "trace_id": f"trace-{t:05d}",
                    "step": step,
                    "level": "info",
                    "service": "payments",
                }
            )

    # Critical: shuffle deterministically so a broken key_field falling back to counter
    # sampling cannot phase-lock with a round-robin period divisible by rate (2000 % 10 == 0).
    random.Random(42).shuffle(events)

    out, ms = run_vector_burst(vector_bin, prod_yaml, HARNESS_TX, events)
    by_trace = collections.Counter(e.get("trace_id") for e in out)

    split_traces = {tid: c for tid, c in by_trace.items() if c != lines_per_trace}
    assert not split_traces, (
        f"found {len(split_traces)} split traces (sample: {list(split_traces.items())[:5]})"
    )

    kept_traces = len(by_trace)
    mean = n_traces * p
    sigma = math.sqrt(n_traces * p * (1.0 - p))
    lo = math.floor(mean - 4.0 * sigma)
    hi = math.ceil(mean + 4.0 * sigma)
    assert lo <= kept_traces <= hi, (
        f"kept_traces={kept_traces} outside 4-sigma interval [{lo}, {hi}] (expected ~{mean:.0f})"
    )
    return (
        f"PASS key_field_transaction_coherence: kept_traces={kept_traces}/{n_traces} "
        f"(lines={len(out)}/{len(events)}, 0 split traces, bounds=[{lo},{hi}]) in {ms:.0f} ms"
    )


def main() -> int:
    parser = argparse.ArgumentParser()
    parser.add_argument("--vector-bin", default=os.environ.get("VECTOR_BIN", "vector"))
    parser.add_argument("--prod-transforms", type=Path, required=True)
    args = parser.parse_args()

    tests = [
        test_steady_rate_burst,
        test_mixed_exclude_error_spike,
        test_asymmetric_multitenant_group_by,
        test_key_field_transaction_coherence,
    ]
    failures = 0
    for fn in tests:
        try:
            print(fn(args.vector_bin, args.prod_transforms))
        except AssertionError as exc:
            print(f"FAIL {fn.__name__}: {exc}", file=sys.stderr)
            failures += 1
        except Exception as exc:
            print(f"ERROR {fn.__name__}: {exc}", file=sys.stderr)
            failures += 1
    return 1 if failures else 0


if __name__ == "__main__":
    sys.exit(main())
```

### Subtle Pitfall: Periodic Synthetic Bursts Can Hide Broken `key_field` Configs

Look closely at `random.Random(42).shuffle(events)` in `test_key_field_transaction_coherence`. Before we added that shuffle during live testing on `vector 0.63.0`, we mutated `key_field: trace_id` to `key_field: traceId` (forcing Vector to fall back to modulo-10 counter sampling) - and the unshuffled test **passed with zero split traces**!

Why? Because the unshuffled loop emitted `t = 0..1999` five times in lockstep, and `2000` is an exact multiple of `rate = 10`. Every line of `trace-00000` landed on global indices `0, 2000, 4000, 6000, 8000` (all `0 mod 10`), accidentally keeping all 5 lines of every 10th trace even though `key_field` was completely broken. Adding `random.Random(42).shuffle(events)` broke the periodic resonance while remaining 100% deterministic across CI runs, immediately failing the mutated config with **`822` split traces**.

Always shuffle synthetic `key_field` bursts with a fixed PRNG seed (or mix variable trace lengths) so counter fallback can never phase-lock onto trace boundaries.

### Step 3: Wire It Into GitHub Actions CI

```yaml
# .github/workflows/vector-sampling-tests.yaml
name: Vector Sampling Burst Tests

on:
  pull_request:
    paths:
      - "pipeline/**"
      - "tests/**"

jobs:
  verify-sampling:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install Vector v0.63.0
        run: |
          curl -sSL https://github.com/vectordotdev/vector/releases/download/v0.63.0/vector-0.63.0-x86_64-unknown-linux-musl.tar.gz \
            | sudo tar -xz --strip-components=3 -C /usr/local/bin ./vector-x86_64-unknown-linux-musl/bin/vector
          vector --version

      - name: Validate production pipeline syntax
        run: vector validate --no-environment pipeline/transforms.yaml pipeline/prod-io.yaml

      - name: Run deterministic vector unit tests
        run: vector test pipeline/transforms.yaml tests/reduce-smoke.yaml

      - name: Run streaming burst-count verification
        run: python3 tests/test_sampling_bursts.py --prod-transforms pipeline/transforms.yaml
```

## Live Benchmark and Mutation Scorecard on Vector `v0.63.0`

Running `tests/test_sampling_bursts.py` against `vector 0.63.0` on our clean `pipeline/transforms.yaml` processes **14,220 events across four full Vector executions in 1.38 seconds**:

```text
PASS steady_rate_burst: 100/1000 kept (exact=100) in 422 ms
PASS mixed_exclude_error_spike: errors=200/200, info=100/1000 (0 counter drift) in 312 ms
PASS asymmetric_multitenant_group_by: checkout=200/2000, billing=2/20 in 311 ms
PASS key_field_transaction_coherence: kept_traces=225/2000 (lines=1125/10000, 0 split traces, bounds=[146,254]) in 332 ms
```

Notice `kept_traces=225/2000` (`11.25%` rather than `10.0%`). Because `seahash` over `trace-00000..trace-01999` lands 1.86 standard deviations above the mean `200`, an exact `expected_event_count: 1000` assertion would falsely reject a healthy config (`1125 != 1000`), while the 4-sigma binomial interval `[146, 254]` (false-positive probability `< 0.0063%` across random key sets, and 100% deterministic for fixed keys) passes reliably while catching genuine rate regressions.

To prove the harness has zero blind spots, we injected **five real production bugs** one at a time into `pipeline/transforms.yaml` and recorded the exact failure output on `vector 0.63.0`:

| Injected Config Regression | Content-Only `vector test` | `expected_event_count` Only | Live Burst Harness (`vector 0.63.0`) | Exact Failure Diagnostic |
| --- | --- | --- | --- | --- |
| Clean `pipeline/transforms.yaml` | PASS | PASS (except `key_field`) | **4/4 PASS** (1,377 ms) | All invariants hold |
| `rate: 10` -> `rate: 1` (10x bill spike) | **MISSED** (PASS) | Caught if `M > 10` | **CAUGHT** (3/4 FAIL) | `expected 100 events, got 1000` |
| `rate: 10` -> `rate: 100` (10x log blindness) | **MISSED** (PASS) | **MISSED** if `M <= 10` | **CAUGHT** (3/4 FAIL) | `expected 100 events, got 10` |
| `exclude` typo (`"err"` instead of `"error"`) | **MISSED** (PASS) | **MISSED** if `rate` cancels | **CAUGHT** (FAIL) | `expected 200/200 errors kept, got 0` |
| Deleted `group_by: "{{ service }}"` | **MISSED** (PASS) | **MISSED** (`202 + 0 == 202`) | **CAUGHT** (FAIL) | `expected checkout=200 & billing=2, got checkout=202 & billing=0` |
| Renamed `key_field: traceId` (counter fallback) | **MISSED** (PASS) | **MISSED** (`1000` lines kept!) | **CAUGHT** (FAIL) | `found 822 split traces (sample: [('trace-01771', 1), ...])` |

Look especially at the last two rows: deleting `group_by` left the total output count at **exact `202`** while starving `billing` to **0% retention**, and misnaming `key_field` left total output lines at **exact `1,000`** (`10.0%` of `10,000`) while shattering **822 transactions**. Neither bug is visible to total-count checks; both fail loudly in ~320 ms under burst verification.

## Closing the Loop in Production: Monitor Live Sampling Ratios in OneUptime

CI burst tests prove your transform config behaves correctly before merge, but production traffic still introduces runtime surprises: an upstream app release might rename `trace_id`, a high-cardinality `group_by` template might thrash `max_state_bytes` LRU eviction, or a flood of excluded `error` logs might push effective retention from 10% to 70%.

Vector's `internal_metrics` source emits three exact counters for every `sample` transform (verified live on `vector 0.63.0` with `namespace: "vector"` and `kind: "absolute"`):

- `component_received_events_total` (tags: `component_id`, `component_type="sample"`)
- `component_sent_events_total` (tags: `component_id`, `component_type="sample"`, `output="_default"`)
- `component_discarded_events_total` (tags: `component_id`, `component_type="sample"`, `intentional="true"`, plus `group="<rendered>"` when `internal_metrics.include_group_tag: true` is enabled on bounded group keys)

```mermaid
flowchart LR
    PR["PR Changes pipeline/transforms.yaml"] --> CI["CI Burst Gate (vector validate + vector test + test_sampling_bursts.py)"]
    CI -- "Pass" --> Fleet["Production Vector Fleet (sample_info_logs)"]
    Fleet --> Logs["Sampled Logs -> Log Backend"]
    Fleet --> IM["internal_metrics source (received / sent / discarded counters)"]
    IM --> Filter["filter_sample_metrics"]
    Filter --> OTLP["opentelemetry sink -> https://oneuptime.com/otlp/v1/metrics"]
    OTLP --> Alert["OneUptime Metrics Alert (keep ratio outside expected band)"]
    Alert -- "Drift detected" --> PR
```

Add this `internal_metrics` pipeline to `pipeline/prod-io.yaml` (keeping it out of `pipeline/transforms.yaml` so your CI `stdin` harness still exits cleanly at EOF rather than waiting on `internal_metrics`'s infinite timer):

```yaml
# pipeline/prod-io.yaml (excerpt for production metric shipping)
sources:
  vector_internal_metrics:
    type: internal_metrics
    scrape_interval_secs: 30

transforms:
  filter_sample_metrics:
    type: filter
    inputs: [vector_internal_metrics]
    condition:
      type: vrl
      source: |
        .tags.component_id == "sample_info_logs" &&
        includes(
          [
            "component_received_events_total",
            "component_sent_events_total",
            "component_discarded_events_total"
          ],
          .name
        )

sinks:
  oneuptime_metrics:
    type: opentelemetry
    inputs: [filter_sample_metrics]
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

> **Vector `v0.63.0` deployment notes:**
> 1. Environment variable interpolation (`${ONEUPTIME_TOKEN}`) is disabled by default in Vector `v0.63.0`. Pass `--dangerously-allow-env-var-interpolation` (or set `VECTOR_DANGEROUSLY_ALLOW_ENV_VAR_INTERPOLATION=true`), or load the token through a Vector `secret:` backend (`SECRET[vault.oneuptime_token]`) so credentials are never expanded into config dumps.
> 2. In [`lib/opentelemetry-proto/src/metrics.rs`](https://github.com/vectordotdev/vector/blob/v0.63.0/lib/opentelemetry-proto/src/metrics.rs), Vector's OTLP encoder joins `namespace` and `name` with a dot (`format!("{namespace}.{name}")`), so OTLP-native metric views show `vector.component_sent_events_total` while PromQL layers normalize dots to underscores (`vector_component_sent_events_total`). See the [OneUptime OpenTelemetry documentation](https://oneuptime.com/docs/telemetry/open-telemetry) for ingesting OTLP metrics and setting up alerts.

With those counters flowing into OneUptime, alert on effective keep-ratio drift across a 5-minute window:

```promql
# Alert if effective keep ratio for sample_info_logs drops below 8% (under-sampling / blackout)
# or climbs above 25% (over-sampling / rate misconfiguration or sustained error-exclude flood).
# The `> 0` denominator guard avoids divide-by-zero and prevents clamp_min() false positives
# during zero- or low-traffic windows (raise `> 0` to a floor like `> 0.1` on quiet services).
(
  sum by (component_id) (rate(vector_component_sent_events_total{component_id="sample_info_logs"}[5m]))
  /
  (sum by (component_id) (rate(vector_component_received_events_total{component_id="sample_info_logs"}[5m])) > 0)
) < 0.08
or
(
  sum by (component_id) (rate(vector_component_sent_events_total{component_id="sample_info_logs"}[5m]))
  /
  (sum by (component_id) (rate(vector_component_received_events_total{component_id="sample_info_logs"}[5m])) > 0)
) > 0.25
```

And if you enabled `internal_metrics.include_group_tag: true` on a bounded `group_by: "{{ service }}"` field (never enable it on unbounded keys like `request_id` or `trace_id`), you can verify that each service is actively shedding traffic as expected:

```promql
sum by (group) (
  rate(vector_component_discarded_events_total{component_id="sample_info_logs", intentional="true"}[5m])
)
```

For teams running A/B sampling rollouts or shadow comparisons alongside production streams, pair this harness with [Split a Vector Log Stream for Experiments Without Losing the Remainder](https://oneuptime.com/blog/post/2026-12-07-split-vector-log-stream-experiments-without-losing-remainder/view) so experimental rate changes never drop production events.

## Summary Checklist

- **Never rely solely on content-only `vector test` checks for `sample` transforms:** `UnitTestSink::run` breaks on the first matching event and `rate: N` always keeps event #0, so `rate: 1`, `rate: 10`, and `rate: 100` all pass identically.
- **Know what `expected_event_count` (`v0.56.0+`) covers and misses:** Use it for fast transform sanity checks, and layer a `reduce` overlay for tiny deterministic multi-level smoke tests, but do not treat a single total count as proof against cancelling `exclude` or `group_by` regressions.
- **Split `pipeline/transforms.yaml` from `sources:` / `sinks:`:** Pass `--config pipeline/transforms.yaml --config harness.yaml` in CI so you test the exact untouched production sampling definitions with zero copy-paste drift.
- **Match your assertion math to Vector's Rust implementation:** Assert exact `ceil(M / N)` for `rate`, `[floor(M * p), ceil(M * p)]` for `ratio` (accounting for IEEE-754 `RatioSampler` drift), exact multiples `M_g / N` for staggered `group_by` counters, and `0` split keys plus a 4-sigma binomial interval for `key_field`.
- **Deterministically shuffle synthetic `key_field` bursts (`random.Random(42).shuffle`):** Unshuffled round-robin streams whose trace count is divisible by `rate` can phase-lock with counter fallback and hide a broken `key_field`.
- **Guard runtime drift in OneUptime:** Ship Vector `internal_metrics` (`component_received_events_total`, `component_sent_events_total`, `component_discarded_events_total`) via OTLP so real-world schema shifts or error floods trigger alerts before they skew dashboards or bills.
