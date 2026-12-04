# Preserve OTel Probabilistic Log Sampler Threshold Attributes in Transforms

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, Logging, Sampling, OTTL, Observability

Description: Preserve sampling.threshold and sampling.randomness through OTel Collector transform and redaction processors to protect multi-tier log sampling and volume counts.

You roll out two-tier probabilistic log sampling in the OpenTelemetry Collector: edge collectors sample at 10%, then a central gateway applies an additional 50% proportional reduction to land at 5% total volume. In between, your standard cleanup pipeline runs `transform` to prune noisy attributes and `redaction` to scrub PII. After deployment, storage spend is double your budget, log-volume dashboards undercount actual traffic by 5x, or 90% of surviving logs quietly vanish at the gateway, while the Collector's `info` logs report zero warnings and zero errors.

In OpenTelemetry Collector Contrib [`v0.166.0`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/metadata.yaml), the `probabilistic_sampler` processor is `beta` for traces and `alpha` for logs. When teams sample logs independently on trace ID or fallback keys (for example, to stay consistent with head-sampled traces where `tail_sampling` cannot drive log decisions, as covered in [Discussion #45857](https://github.com/open-telemetry/opentelemetry-collector-contrib/discussions/45857)), the processor records its effective sampling state directly on each kept log record's attributes. Any downstream `transform` or `redaction` rule that drops, truncates, renames, masks, or type-casts those attributes breaks both weighted volume reconstruction and every downstream `equalizing` or `proportional` sampling hop.

This guide complements our companion walkthroughs on [diagnosing missing_randomness drops](https://oneuptime.com/blog/post/2026-12-03-diagnose-missing-randomness-opentelemetry-log-sampler/view), [choosing a fallback key](https://oneuptime.com/blog/post/2026-12-03-fallback-key-opentelemetry-probabilistic-log-sampler/view), and [setting per-log sampling_priority overrides](https://oneuptime.com/blog/post/2026-12-03-log-sampling-priority-opentelemetry-probabilistic-sampler/view). Every behavior, failure mode, and configuration below was verified against the pinned `v0.166.0` Go source and reproduced live on `otel/opentelemetry-collector-contrib:0.166.0`.

## What `probabilistic_sampler` Actually Writes on Log Records

Unlike trace spans, which carry sampling metadata inside the W3C `tracestate` header (`ot=th:...;rv:...`, covered for tail rate limiters in [preserving sampling thresholds through tail-sampling rate limiters](https://oneuptime.com/blog/post/2026-12-01-preserve-sampling-thresholds-through-tail-rate-limiters/view)), log records have no `tracestate` field in OTLP. In [`logsprocessor.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/logsprocessor.go#L45-L109), `probabilistic_sampler` reads and writes **two hardcoded log record string attributes**:

- **`sampling.threshold`** (variable-length lowercase hex string, 1 to 14 characters): Encodes the OTEP 235 rejection threshold (`T`) with trailing hex zeros removed (`"0"` for 100%, `"8"` for 50%, `"c"` for 25%, `"e666"` for 10% at default precision). Written on every kept log record in **all three modes** (`hash_seed`, `equalizing`, and `proportional`) by `updateThreshold` (`logsprocessor.go:90-97`), provided the new threshold does not lower an existing incoming threshold.
- **`sampling.randomness`** (fixed 14-character lowercase hex string): Encodes 56 bits of explicit sampling randomness (`R`). Written by `hashingSampler.randomnessFromLogRecord` (`logsprocessor.go:159-163`) whenever `mode: hash_seed` hashes a `TraceID` or `from_attribute`. In `equalizing` and `proportional` modes, `consistentTracestateCommon.randomnessFromLogRecord` (`logsprocessor.go:170-184`) reads `sampling.randomness` first and only falls back to the trailing 56 bits of `TraceID` when it is absent; it does not stamp `sampling.randomness` if none arrived.

Three source-level implementation details in `v0.166.0` catch engineers off guard:

1. **The attribute names are not configurable.** [`config.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/config.go) has no `threshold_attribute` or `randomness_attribute` field. Both names are hardcoded string literals in `logsprocessor.go:58`, `logsprocessor.go:67`, `logsprocessor.go:95`, `logsprocessor.go:102`, and `logsprocessor.go:108`.
2. **Only log record attributes are inspected.** `recordCarrier.get` calls `rc.record.Attributes().Get(key)` (`logsprocessor.go:45-51`). Copying or moving `sampling.threshold` onto `resource.attributes` or `instrumentation_scope.attributes` hides it completely from downstream samplers.
3. **Non-string types are silently treated as absent.** Look directly at `recordCarrier.get` in [`logsprocessor.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/logsprocessor.go#L45-L51):

```go
func (rc *recordCarrier) get(key string) string {
	val, ok := rc.record.Attributes().Get(key)
	if !ok || val.Type() != pcommon.ValueTypeStr {
		return ""
	}
	return val.Str()
}
```

If an OTTL transform casts `"0"` or `"8"` to an integer or double, `recordCarrier.get` returns `""` with zero log output. Downstream samplers behave exactly as if the attribute had been deleted.

## Why Losing or Mutating These Attributes Breaks Multi-Tier Pipelines

When a log record passes through a single sampler and straight to storage, losing `sampling.threshold` only breaks volume reconstruction (every kept log looks like `adjusted_count = 1` instead of `10` or `100`). When a second collector tier runs `equalizing` or `proportional` sampling downstream, stripping or corrupting either attribute causes active data loss, over-retention, or silent threshold corruption.

```mermaid
flowchart LR
    IN["1,000 raw traced logs"] --> E1["Edge proportional 10% (keeps 100, stamps th=e666)"]
    E1 --> OK["Safe transform keeps sampling.threshold"]
    OK --> G1["Gateway proportional 50% (reads th=e666, computes 0.10 x 0.50)"]
    G1 --> R1["50 logs kept, th=f333, est. volume 999.9"]

    E1 --> BAD1["Transform strips sampling.threshold"]
    BAD1 --> G2["Gateway proportional 50% (assumes incoming=1.0, computes th=8)"]
    G2 --> R2["100 logs kept (2x bill), th=8, est. volume 200.0 (5x undercount)"]

    IN --> E2["Edge hash_seed 10% (keeps 82, stamps th=e668 + rv=fnv)"]
    E2 --> BAD2["Transform keeps th only, drops sampling.randomness"]
    BAD2 --> G3["Gateway equalizing 10% (falls back to W3C TraceID, R mismatch)"]
    G3 --> R3["fail_closed=true: 7/82 kept (91.5% silent loss via debug error)"]
```

To measure every failure mode concretely, we sent 1,000 uniformly distributed traced logs through nine two-tier pipelines on `otel/opentelemetry-collector-contrib:0.166.0` (edge sampler -> mid-pipeline `transform` or `redaction` -> gateway sampler) and recorded exported counts, exported `sampling.threshold` strings, estimated volume (`sum(adjusted_count)`), and Collector internal logs:

| Scenario (1,000 raw input logs) | Mid-pipeline mutation | Edge out | Gateway out | Exported `sampling.threshold` | Estimated volume | Collector log level | What broke |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Edge `proportional` 10% -> GW `proportional` 50% | Preserved (`keep_keys` allowlist) | 100 | **50** | `f333` | **999.9** | None | Exact baseline (5% combined rate) |
| Edge `proportional` 10% -> GW `proportional` 50% | Stripped `sampling.threshold` | 100 | **100** | `8` | **200.0** | None (silent) | **2x over-retention** (0% GW cut) and **5x undercount** |
| Edge `equalizing` 20% -> GW `equalizing` 50% | Preserved (`keep_keys` allowlist) | 200 | **200** | `cccd` | **1000.0** | None | Preserved stricter 20% threshold |
| Edge `equalizing` 20% -> GW `equalizing` 50% | Stripped `sampling.threshold` | 200 | **200** | `8` | **400.0** | None (silent) | Threshold silently downgraded from 20% to 50% (**2.5x undercount**) |
| Edge `hash_seed` 10% -> GW `equalizing` 10% | Kept both `th` and `rv` | 82 | **82** | `e668` | **820.2** | None | Gateway reused `sampling.randomness` (`policy="sampling_randomness"`) |
| Edge `hash_seed` 10% -> GW `equalizing` 10% (`fail_closed: true`) | Kept `th` only, **dropped `rv`** | 82 | **7** | `e668` | **70.0** | `debug` only | `ErrInconsistentArrivingTValue` on 75/82 logs (**91.5% silent loss**) |
| Edge `hash_seed` 10% -> GW `equalizing` 10% (`fail_closed: false`) | Kept `th` only, **dropped `rv`** | 82 | **82** | `0` (75 logs), `e668` (7 logs) | **145.0** | `debug` only | `consistencyCheck` cleared `th`; fail-open stamped `"0"` (**5.7x undercount**) |
| Edge `equalizing` 20% -> GW `equalizing` 10% | `redaction` masked `th` to `"****"` | 200 | **0** | none | **0.0** | `info` | `ParseUint` error poisoned carrier; skipped `TraceID` (`missing_randomness: 200`) |
| Edge `proportional` 50% -> GW `proportional` 50% | `Int(log.attributes["sampling.threshold"])` | 500 | **500** | `8` | **1000.0** | None (silent) | Non-string `8` ignored; **2x over-retention** (500 kept instead of 250) |

Three mechanisms in [`sampler_mode.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/sampler_mode.go) explain why these failures are so severe:

1. **Missing `sampling.threshold` makes `proportional` assume 100% incoming traffic.** In `proportionalSampler.decide` (`sampler_mode.go:285-303`), `incoming` initializes to `1.0` whenever `carrier.threshold()` returns `false`. When edge logs were already sampled at 10% (`R >= 0xe666...`), a 50% proportional gateway without `sampling.threshold` computes `T = 0x8000...` (`"8"`). Every single surviving edge log already satisfies `R >= 0x8000...`, so the gateway drops zero records and stamps `"8"` (`adjusted_count = 2`) onto 10%-sampled data.
2. **Keeping `sampling.threshold` without `sampling.randomness` breaks `hash_seed` -> `equalizing`/`proportional` composition.** Edge `hash_seed` hashes `TraceID` with FNV-1a (`R_fnv`), keeps records where `T <= R_fnv`, and writes `sampling.randomness = R_fnv`. If a downstream transform preserves `sampling.threshold` but deletes `sampling.randomness`, the gateway falls back to the raw trailing 56 bits of `TraceID` (`R_w3c`), which is completely uncorrelated with `R_fnv`. Roughly 90% of a 10%-sampled stream fails `consistencyCheck` (`sampler_mode.go:350-373`) with `ErrInconsistentArrivingTValue` (logged at `debug` level only). Under default `fail_closed: true`, those logs disappear silently:

```text
2026-12-04T10:32:15.597Z	debug	probabilisticsamplerprocessor@v0.166.0/sampler_mode.go:488	logs sampler	{"otelcol.component.id": "probabilistic_sampler/gw_eq_10_drop_rv_closed", "otelcol.pipeline.id": "logs/2d_hash_drop_rv_closed", "error": "inconsistent arriving threshold: item should not have been sampled"}
```

3. **Corrupting `sampling.threshold` poisons even valid traced logs.** When `redaction` masks `sampling.threshold` to `"****"`, `newLogRecordCarrier` returns a `strconv.ParseUint` syntax error. Because `err != nil`, `consistentTracestateCommon.randomnessFromLogRecord` (`logsprocessor.go:174-176`) sets `lrc = nil` and skips `TraceID` extraction completely. Unlike missing keys, this parse failure prints at `info` level (`sampler_mode.go:490`) and drops 100% of records under `fail_closed: true`:

```text
2026-12-04T10:32:15.593Z	info	probabilisticsamplerprocessor@v0.166.0/sampler_mode.go:490	logs sampler	{"otelcol.component.id": "probabilistic_sampler/gw_eq_10_masked", "otelcol.pipeline.id": "logs/2e_masked_th", "error": "strconv.ParseUint: parsing \"****\": invalid syntax"}
```

## OTTL and Redaction Traps That Destroy Threshold Attributes

Even engineers who know `sampling.threshold` exists routinely lose it to generic hygiene rules in [`transform`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md) and [`redaction`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/redactionprocessor/README.md). Every trap below was reproduced live on `otel/opentelemetry-collector-contrib:0.166.0` against 200 traced logs carrying seven application attributes and a JSON body:

| Processor / Function | Common production config | Live `v0.166.0` outcome | Verified fix |
| --- | --- | --- | --- |
| `transform` `keep_keys` | `keep_keys(log.attributes, ["http.method", "http.status_code"])` | Deleted `sampling.threshold` and `sampling.randomness` on 94/94 kept logs | Include `"sampling.threshold"` and `"sampling.randomness"` in the key list |
| `transform` `keep_matching_keys` | `keep_matching_keys(log.attributes, "^(http\|service)\\.")` | Deleted both keys | Extend regex: `"^(http\|service)\\.\|^sampling\\.(threshold\|randomness)$"` |
| `transform` `delete_matching_keys` | `delete_matching_keys(log.attributes, "^sampling\\.")` to clean up `sampling.priority` | Deleted `sampling.threshold` and `sampling.randomness` on 94/94 logs | Use explicit `delete_key` calls or `log.cache` stash-and-restore (Go RE2 rejects `(?!...)`) |
| `transform` `limit` | `limit(log.attributes, 4, [])` | **Deterministically evicted** both keys on 94/94 logs (appended last in map) | Pass `priority_keys`: `limit(log.attributes, 4, ["sampling.threshold", "sampling.randomness"])` |
| `transform` `truncate_all` | `truncate_all(log.attributes, 8)` | Truncated `e6666666666666` to `e6666666` and `sampling.randomness` to 8 chars (`ErrRValueSize`) | Run `truncate_all` before `probabilistic_sampler` or wrap with `log.cache` stash-and-restore |
| `transform` `replace_all_patterns` | `replace_all_patterns(log.attributes, "key", "\\.", "_")` | Renamed to `sampling_threshold` and `sampling_randomness` (invisible to downstream samplers) | Run key normalization before sampling or wrap with `log.cache` stash-and-restore |
| `transform` `merge_maps` | `merge_maps(log.attributes, ParseJSON(log.body), "upsert")` | Untrusted JSON key `"sampling.threshold": "0"` overwrote `"8"` on 94/94 logs | Parse JSON body before sampling (and strip untrusted `sampling.threshold` + `sampling.randomness` before the sampler); if run after sampling, use `"insert"` and also guard `sampling.randomness` with `log.cache` so an unset randomness key cannot be injected |
| `transform` `Int()` / `Double()` | Casting numeric-looking strings (`"0"`, `"8"`) to `int64` | `recordCarrier.get` ignored non-string attribute silently; 2x over-retention | Guard type conversions with `where` or skip `sampling.threshold` and `sampling.randomness` |
| `redaction` `allowed_keys` only | `allow_all_keys: false` with `allowed_keys` omitting sampling keys | Deleted both (listed in `redaction.redacted.keys` under `summary: debug`) | Add both keys to `ignored_keys` |
| `redaction` `allowed_keys` + `blocked_values` | Both keys in `allowed_keys`, plus `blocked_values: ["[0-9a-f]{12,}"]` | Masked `sampling.randomness` to `"****"` (`redaction.masked.keys: sampling.randomness` under `summary: debug`) | Move both keys to **`ignored_keys`** (allows AND bypasses all value/key regex masks) |

Three of those traps are subtle enough to examine closely.

### 1. `limit()` Deterministically Evicts Sampler Attributes First

In [`pkg/ottl/ottlfuncs/func_limit.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_limit.go#L64-L85), `limit` counts any `priority_keys` first and then scans `pcommon.Map` in order, keeping the first `limit` keys and removing the rest. Because `probabilistic_sampler` appends `sampling.threshold` and `sampling.randomness` *after* the application's existing attributes, they sit at the tail of the slice-backed attribute map. Whenever a log carries more attributes than your cap, `limit(log.attributes, N, [])` does not evict sampling attributes "randomly" - it evicts them **100% of the time** (`0/94` survived in our live test).

Adding both keys to the third parameter keeps the attribute cap strict while guaranteeing survival (`94/94` survived with total attribute count locked at 4):

```yaml
processors:
  transform/cap_attributes:
    error_mode: ignore
    log_statements:
      - limit(log.attributes, 64, ["sampling.threshold", "sampling.randomness"])
```

### 2. `delete_matching_keys` Cannot Use Negative Lookaheads (Use `log.cache` Instead)

Teams often store temporary keys under the `sampling.` prefix (`sampling.priority`, `sampling.fallback_key`, `sampling.tier`) and then try to clean them up after sampling with a regex. Writing `delete_matching_keys(log.attributes, "^sampling\\.")` wipes out `sampling.threshold` and `sampling.randomness` too. Reaching for a PCRE negative lookahead fails config validation immediately because Go's `regexp` package (RE2) does not support lookaheads:

```text
Error: processors::transform: unable to parse OTTL statement "delete_matching_keys(log.attributes, \"^sampling\\\\.(?!threshold|randomness)\")": 1:1: statement failed to parse near `delete_mat`: couldn't create function: the regex pattern supplied to delete_matching_keys '"^sampling\\.(?!threshold|randomness)"' is not a valid pattern: error parsing regexp: invalid or unsupported Perl syntax: `(?!`
```

Whenever you must run a broad map-mutating OTTL function after `probabilistic_sampler` (`delete_matching_keys`, `truncate_all`, or `replace_all_patterns`, none of which accept an `ignored_keys` list in `v0.166.0`), stash both attributes in `log.cache` before the destructive statements and restore them immediately after:

```yaml
processors:
  transform/post_sample_safe:
    error_mode: ignore
    log_statements:
      - set(log.cache["sampling.threshold"], log.attributes["sampling.threshold"]) where log.attributes["sampling.threshold"] != nil
      - set(log.cache["sampling.randomness"], log.attributes["sampling.randomness"]) where log.attributes["sampling.randomness"] != nil
      # Safe to run broad cleanup, truncation, or key normalization here
      - delete_matching_keys(log.attributes, "^sampling\\.")
      - truncate_all(log.attributes, 256)
      - set(log.attributes["sampling.threshold"], log.cache["sampling.threshold"]) where log.cache["sampling.threshold"] != nil
      - set(log.attributes["sampling.randomness"], log.cache["sampling.randomness"]) where log.cache["sampling.randomness"] != nil
```

Note one interaction if you combine `log.cache` stash-and-restore with `limit()`: restoring two keys after `limit(log.attributes, N, [])` yields up to `N + 2` attributes. Pass `["sampling.threshold", "sampling.randomness"]` directly into `limit()`'s `priority_keys` argument when you need an exact ceiling of `N`.

### 3. In `redaction`, Put Sampling Keys in `ignored_keys`, Not `allowed_keys`

Look at the exact evaluation order in [`processor/redactionprocessor/processor.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/redactionprocessor/processor.go#L371-L398):

1. `shouldIgnoreKey(k)` runs first (`processor.go:371`) and immediately `continue`s, skipping deletion **and** all value/key masking.
2. `shouldRedactKey(k)` runs second (`processor.go:375`), deleting keys absent from `allowed_keys` when `allow_all_keys: false`.
3. `shouldMaskKey(k)` (`blocked_key_patterns`) and `processStringValueForAttribute` (`blocked_values`, URL sanitizer, DB obfuscator) run **after** `allowed_keys` (`processor.go:388-398`).

That ordering explains our live test output when `blocked_values` contained `"[0-9a-f]{12,}"` (a common pattern for scrubbing hex session tokens or API keys) with `summary: debug` enabled (the default `summary` is silent):

```text
# With sampling.threshold and sampling.randomness in allowed_keys ONLY:
sampling.threshold='8'
sampling.randomness='****'
redaction.masked.keys='sampling.randomness'

# With sampling.threshold and sampling.randomness in ignored_keys:
sampling.threshold='8'
sampling.randomness='86c82cad299e4d'
redaction.ignored.count=2
```

Putting both keys in `ignored_keys` keeps them alive even under `allow_all_keys: false` **and** protects their hex values from `blocked_values` and `blocked_key_patterns`.

## Processor Ordering Across Edge and Gateway Tiers

The cleanest way to eliminate transform conflicts is to separate **pre-sampling hygiene** (which runs before `probabilistic_sampler`), **inter-tier preservation** (which keeps both `sampling.threshold` and `sampling.randomness` intact between collectors), and **post-final-tier cleanup** (which strips `sampling.randomness` after the last sampler while preserving `sampling.threshold` for volume estimation).

```mermaid
sequenceDiagram
    participant App as Application / SDK
    participant Pre as Edge transform/pre_sample
    participant EdgeS as Edge probabilistic_sampler (hash_seed 20%)
    participant Post as Edge transform/post_sample + redaction/pii
    participant GwS as Gateway probabilistic_sampler (proportional 50%)
    participant Fin as Gateway transform/finalize
    participant Back as OneUptime OTLP

    App->>Pre: Log with JSON body, PII, spoofed sampling.threshold="0"
    Pre->>EdgeS: Parse JSON body, delete untrusted sampling.*, truncate, set fallback_key
    EdgeS->>Post: Keep 20%, stamp sampling.threshold="ccd" and sampling.randomness="14-hex-chars"
    Post->>GwS: Delete fallback_key, cap attrs with priority_keys, mask PII (ignored_keys protects th + rv)
    GwS->>Fin: Read th="ccd" + rv, keep 50% (10% total), update sampling.threshold="e668"
    Fin->>Back: Compute sampling.adjusted_count=10.0024, delete sampling.randomness, keep sampling.threshold="e668"
```

### Don't Skip Pre-Sampling Spoof Protection at Untrusted Ingress

At your edge ingress (receiving logs directly from applications, containers, or third-party forwarders), you should **delete** any pre-existing `sampling.threshold` and `sampling.randomness` **before** `probabilistic_sampler` runs - and critically, **after** any `merge_maps(log.attributes, ParseJSON(log.body), ...)` statement so a JSON log body cannot smuggle those keys in.

When we sent 2,000 traced logs carrying an application-supplied `sampling.threshold: "0"` into an edge `mode: hash_seed` sampler configured at **`sampling_percentage: 100`** (`fail_closed: true`):

- **Without pre-sampling cleanup:** `0 / 2,000` logs survived. `hashingSampler.randomnessFromLogRecord` (`logsprocessor.go:155-158`) returned `ErrThresholdInUse` at `debug` level and refused every record, even at 100%.
- **With `delete_key` after `merge_maps` before `probabilistic_sampler`:** `2,000 / 2,000` logs survived cleanly.

Only skip pre-sampling deletion on **trusted intermediate tiers** (like a gateway receiving already-sampled logs from edge collectors or SDKs configured with OTEP 235 consistent head sampling).

Use this decision tree whenever you add a processor to a sampled logs pipeline:

```mermaid
flowchart TD
    A["Adding a transform or redaction rule to a logs pipeline"] --> B{"Runs BEFORE the first trusted sampler?"}
    B -->|"Yes (untrusted ingress)"| C["Parse JSON body, truncate, normalize keys, then delete untrusted sampling.threshold and sampling.randomness"]
    B -->|"No (runs AFTER a sampler)"| D{"Are there more probabilistic_sampler tiers downstream?"}
    D -->|"Yes (inter-tier hop)"| E["Must preserve BOTH sampling.threshold AND sampling.randomness as strings"]
    D -->|"No (after final sampler)"| F["Preserve sampling.threshold; safe to delete sampling.randomness and sampling.priority"]
    E --> G{"Which processor or OTTL function?"}
    F --> G
    G -->|"keep_keys or limit"| H["Include protected keys in allowlist or priority_keys"]
    G -->|"redaction processor"| I["Add protected keys to ignored_keys (not allowed_keys alone)"]
    G -->|"delete_matching_keys, truncate_all, replace_all_patterns"| J["Wrap with log.cache stash-and-restore statements"]
    G -->|"merge_maps from log body"| K["Prefer running before sampling; if after, use insert and guard unset sampling.randomness"]
```

## Decode `sampling.threshold` to `adjusted_count`

Under the [OpenTelemetry probability sampling specification](https://opentelemetry.io/docs/specs/otel/trace/tracestate-probability-sampling/) and [`pkg/sampling/threshold.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/sampling/threshold.go#L62-L144), a `sampling.threshold` string `th` represents a 56-bit unsigned rejection threshold `T` with trailing hex zeros omitted:

```text
T              = int(pad_right_with_zeros(th, 14), base=16)
probability    = (2^56 - T) / 2^56
adjusted_count = 1 / probability = 2^56 / (2^56 - T)
```

where `2^56 = 72057594037927936` (`0x100000000000000`). Summing `adjusted_count` across kept logs reconstructs the original pre-sampled log volume for dashboards, SLO error budgets, and anomaly alerts.

Because [`ProbabilityToThresholdWithPrecision`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/sampling/probability.go#L33-L82) uses `math.Frexp` to add hex digits for leading `f` nibbles near 0% while `hash_seed` quantizes onto 14 bits (16,384 buckets), the exact threshold string depends on both mode and `sampling_precision`. Every value below was captured live from `otel/opentelemetry-collector-contrib:0.166.0`:

| Configured `sampling_percentage` | `equalizing`/`proportional` (`sampling_precision: 4`, default) | `adjusted_count` (`p=4`) | `equalizing`/`proportional` (`sampling_precision: 14`) | `adjusted_count` (`p=14`) | `hash_seed` (14-bit buckets) | `adjusted_count` (`hash_seed`) |
| --- | --- | --- | --- | --- | --- | --- |
| `100` | `0` | `1.0000` | `0` | `1.0000` | `0` | `1.0000` |
| `50` | `8` | `2.0000` | `8` | `2.0000` | `8` | `2.0000` |
| `25` | `c` | `4.0000` | `c` | `4.0000` | `c` | `4.0000` |
| `20` | `cccd` | `5.0001` | `cccccccccccccc` | `5.0000` | `ccd` | `5.0012` |
| `10` | `e666` | `9.9994` | `e6666666666666` | `10.0000` | `e668` | `10.0024` |
| `5` | `f3333` | `19.9999` | `f3333333333333` | `20.0000` | `f334` | `20.0049` |
| `2` | `fae14` | `49.9989` | `fae147ae147ae1` | `50.0000` | `fae4` | `50.1040` |
| `1` | `fd70a` | `99.9977` | `fd70a3d70a3d71` | `100.0000` | `fd74` | `100.5153` |
| `0.1` | `ffbe77` | `1000.0129` | `ffbe76c8a3d70a` | `1000.0000` | `ffc` | `1024.0000` |

Notice the `0.1%` row: `hash_seed`'s 14-bit quantization rounds `0.1%` to `16 / 16384` (`"ffc"`, `adjusted_count = 1024`, a 2.4% rounding error), whereas `equalizing` and `proportional` at default `sampling_precision: 4` automatically expand to six hex digits (`"ffbe77"`, `adjusted_count = 1000.0129`).

### Compute Numeric `sampling.adjusted_count` Directly in OTTL

If your observability backend or SQL/log-aggregation queries do not natively parse hex OTEP 235 thresholds, you can compute a `double` `sampling.adjusted_count` attribute right inside the final `transform` processor in `v0.166.0` using standard OTTL functions (`Concat`, `Substring`, `ParseInt`, `Double`) while keeping `sampling.threshold` intact:

```yaml
processors:
  transform/adjusted_count:
    error_mode: ignore
    log_statements:
      - set(log.cache["th_hex14"], Substring(Concat([log.attributes["sampling.threshold"], "00000000000000"], ""), 0, 14)) where IsString(log.attributes["sampling.threshold"]) and IsMatch(log.attributes["sampling.threshold"], "^[0-9a-fA-F]{1,14}$")
      - set(log.cache["th_int"], ParseInt(log.cache["th_hex14"], 16)) where log.cache["th_hex14"] != nil
      - set(log.attributes["sampling.adjusted_count"], 72057594037927936.0 / Double(72057594037927936 - log.cache["th_int"])) where log.cache["th_int"] != nil
```

Because a 56-bit threshold never exceeds `0xffffffffffffff` (`72057594037927935`), `ParseInt(..., 16)` fits inside signed `int64` with zero overflow risk. Subtracting `72057594037927936 - log.cache["th_int"]` in exact `int64` arithmetic *before* converting to `Double` (matching `float64(MaxAdjustedCount-th.unsigned)` in `pkg/sampling/probability.go:81`) is critical: IEEE 754 `float64` only has 53 bits of significand precision, so calling `Double(th_int)` first rounds extreme 14-digit thresholds like `ffffffffffffff` up to `72057594037927936.0` and triggers a runtime divide-by-zero warning. The `IsString` + regex guard prevents malformed inputs from triggering parse errors.

To spot-check exported OTLP JSONL files locally or validate thresholds in CI, use this equivalent Python helper:

```python
MAX_ADJUSTED_COUNT = 1 << 56  # 72057594037927936


def threshold_to_adjusted_count(th_hex: str) -> float:
    if not th_hex or len(th_hex) > 14:
        raise ValueError(f"invalid sampling.threshold length: {th_hex!r}")
    t_val = int(th_hex.ljust(14, "0"), 16)
    return MAX_ADJUSTED_COUNT / (MAX_ADJUSTED_COUNT - t_val)


for sample in ("0", "8", "c", "e666", "e6666666666666", "f3333", "ffc"):
    print(f"{sample:>14s} -> adjusted_count={threshold_to_adjusted_count(sample):.4f}")
```

## Validated Two-Tier Production Configuration for OneUptime

The two Collector configs below passed `otelcol-contrib validate` and ran end-to-end across two live `otel/opentelemetry-collector-contrib:0.166.0` containers. Note that `v0.166.0` uses `otlp_http` as the canonical OTLP/HTTP exporter name.

### Tier 1: Edge Collector (`edge-collector.yaml`)

The edge tier parses JSON bodies, strips spoofed sampling headers from untrusted clients, builds a fallback key for traceless logs, samples at 20% in `hash_seed` mode, caps attributes safely, scrubs PII and hex tokens while ignoring `sampling.threshold` and `sampling.randomness`, and forwards to the gateway:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 512

  # 1. Pre-sampling hygiene at untrusted edge ingress.
  #    Delete spoofed sampling.* keys AFTER merge_maps so JSON bodies cannot smuggle them.
  transform/pre_sample:
    error_mode: ignore
    log_statements:
      - merge_maps(log.attributes, ParseJSON(log.body), "insert") where IsString(log.body) and IsMatch(log.body, "^\\s*\\{")
      - delete_key(log.attributes, "sampling.threshold")
      - delete_key(log.attributes, "sampling.randomness")
      - truncate_all(log.attributes, 256)
      - set(log.attributes["sampling.fallback_key"], Coalesce([log.attributes["job.run_id"], resource.attributes["service.instance.id"], UUID()])) where log.trace_id == TraceID(0x00000000000000000000000000000000)

  # 2. Edge sampler: stamps sampling.threshold ("ccd") and sampling.randomness (<14-hex>).
  probabilistic_sampler/edge:
    mode: hash_seed
    hash_seed: 42
    sampling_percentage: 20
    attribute_source: traceID
    from_attribute: sampling.fallback_key
    fail_closed: true

  # 3. Post-sampling transform: protect BOTH threshold and randomness for the gateway tier.
  transform/post_sample:
    error_mode: ignore
    log_statements:
      - set(log.cache["sampling.threshold"], log.attributes["sampling.threshold"]) where log.attributes["sampling.threshold"] != nil
      - set(log.cache["sampling.randomness"], log.attributes["sampling.randomness"]) where log.attributes["sampling.randomness"] != nil
      - delete_key(log.attributes, "sampling.fallback_key")
      - limit(log.attributes, 64, ["sampling.threshold", "sampling.randomness"])
      - set(log.attributes["sampling.threshold"], log.cache["sampling.threshold"]) where log.cache["sampling.threshold"] != nil
      - set(log.attributes["sampling.randomness"], log.cache["sampling.randomness"]) where log.cache["sampling.randomness"] != nil

  # 4. PII and secret redaction: ignored_keys allows sampling metadata AND skips blocked_values.
  redaction/pii:
    allow_all_keys: false
    allowed_keys:
      - http.request.method
      - http.response.status_code
      - service.env
      - job.run_id
      - user.email
      - auth.token
    ignored_keys:
      - sampling.threshold
      - sampling.randomness
    blocked_values:
      - "[0-9a-fA-F]{12,}"
      - "\\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}\\b"

  batch:
    send_batch_size: 1024
    timeout: 1s

exporters:
  otlp_http/gateway:
    endpoint: http://otel-gateway:4318

service:
  telemetry:
    metrics:
      level: normal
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
        - memory_limiter
        - transform/pre_sample
        - probabilistic_sampler/edge
        - transform/post_sample
        - redaction/pii
        - batch
      exporters: [otlp_http/gateway]
```

### Tier 2: Gateway Collector Exporting to OneUptime (`gateway-collector.yaml`)

The gateway reads the preserved `sampling.threshold` and `sampling.randomness`, applies a 50% proportional reduction (landing at 10% combined rate across both traced and traceless logs), computes numeric `sampling.adjusted_count`, removes `sampling.randomness` now that no further sampling stages exist, and exports OTLP logs to [OneUptime](https://oneuptime.com/docs/en/telemetry/open-telemetry):

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 1024

  # Tier 2 proportional sampler composes cleanly with edge hash_seed output.
  probabilistic_sampler/gateway:
    mode: proportional
    sampling_percentage: 50
    sampling_precision: 5
    fail_closed: true

  # Compute numeric weight for dashboards/alerts, keep sampling.threshold, drop randomness.
  transform/finalize:
    error_mode: ignore
    log_statements:
      - set(log.cache["th_hex14"], Substring(Concat([log.attributes["sampling.threshold"], "00000000000000"], ""), 0, 14)) where IsString(log.attributes["sampling.threshold"]) and IsMatch(log.attributes["sampling.threshold"], "^[0-9a-fA-F]{1,14}$")
      - set(log.cache["th_int"], ParseInt(log.cache["th_hex14"], 16)) where log.cache["th_hex14"] != nil
      - set(log.attributes["sampling.adjusted_count"], 72057594037927936.0 / Double(72057594037927936 - log.cache["th_int"])) where log.cache["th_int"] != nil
      - delete_key(log.attributes, "sampling.randomness")

  batch:
    send_batch_size: 2048
    timeout: 2s

exporters:
  otlp_http/oneuptime:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: ${env:ONEUPTIME_TOKEN}

service:
  telemetry:
    metrics:
      level: normal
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
        - memory_limiter
        - probabilistic_sampler/gateway
        - transform/finalize
        - batch
      exporters: [otlp_http/oneuptime]
```

### Live Two-Container Verification Output (`v0.166.0`)

Sending 1,000 mixed logs (500 traced + 500 traceless), every single one containing a spoofed `sampling.threshold: "0"` in both attributes and JSON body, `user.email: "alice@example.com"`, and a 16-character hex `auth.token: "abcdef1234567890"`, produced the following live metrics and exported record attributes:

```text
# Edge Collector (/metrics)
otelcol_processor_incoming_items{otel_signal="logs",processor="probabilistic_sampler/edge"} 1000
otelcol_processor_outgoing_items{otel_signal="logs",processor="probabilistic_sampler/edge"} 231
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="sampling.fallback_key",sampled="false"} 367
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="sampling.fallback_key",sampled="true"} 133
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="trace_id_hash",sampled="false"} 402
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="trace_id_hash",sampled="true"} 98

# Gateway Collector (/metrics)
otelcol_processor_incoming_items{otel_signal="logs",processor="probabilistic_sampler/gateway"} 231
otelcol_processor_outgoing_items{otel_signal="logs",processor="probabilistic_sampler/gateway"} 109
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="sampling_randomness",sampled="false"} 122
otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="sampling_randomness",sampled="true"} 109
```

Inspecting the exported records confirmed all invariants held simultaneously:

```json
{
  "http.request.method": "POST",
  "http.response.status_code": "200",
  "service.env": "prod",
  "auth.token": "****",
  "user.email": "****",
  "sampling.threshold": "e668",
  "sampling.adjusted_count": 10.002442002442002
}
```

- **109 / 1,000 logs exported** (45 traced, 64 traceless), matching the 20% x 50% = 10% target.
- **Estimated volume = 1,090.3** (`109 * 10.0024`), accurately reconstructing the 1,000-record input within sampling variance.
- **Zero `missing_randomness` and zero `ErrInconsistentArrivingTValue`**, with all 231 gateway records evaluated cleanly under `policy="sampling_randomness"`.
- **Both PII (`user.email`) and hex secrets (`auth.token`) masked to `"****"`**, while `sampling.threshold` survived intact and temporary `sampling.fallback_key` and `sampling.randomness` were stripped before storage.

In OneUptime Logs, retaining both `sampling.threshold` and `sampling.adjusted_count` lets you keep OTLP-compliant threshold provenance while summing `sampling.adjusted_count` across filtered severity or service views so rate-based alerts do not drift whenever you tune edge or gateway percentages.

## Production Verification Checklist

Validate every Collector config change in CI and staging before deploying:

```bash
otelcol-contrib validate --config=edge-collector.yaml
otelcol-contrib validate --config=gateway-collector.yaml
```

After sending synthetic traced and traceless test batches through your staging tiers, confirm these five checks on `/metrics` (`curl -s http://<collector>:8888/metrics`) and on exported logs:

1. **Gateway metrics report `policy="sampling_randomness"` after an edge `hash_seed` tier.** If the gateway instead reports `policy="trace_id_w3c"` on records arriving from a `hash_seed` edge, `sampling.randomness` was stripped or masked in transit, and surviving traced logs are being dropped by `ErrInconsistentArrivingTValue`.
2. **`policy="missing_randomness"` is `0` on both tiers.** Any spike on the gateway tier when upstream logs have valid trace IDs is a strong signal that `sampling.threshold` or `sampling.randomness` was masked (for example, to `"****"`) or truncated to fewer than 14 hex characters.
3. **Exported `sampling.threshold` is a string matching `^[0-9a-f]{1,14}$` and equals the composed rate.** For a 20% edge + 50% proportional gateway, seeing `"8"` instead of `"e666"`/`"e668"` proves `sampling.threshold` was deleted or cast to a non-string before the gateway.
4. **No application payload can spoof `sampling.threshold`.** Include a synthetic log carrying `"sampling.threshold": "0"` in both attributes and JSON body in your CI smoke test and confirm it is sampled at your configured rate rather than dropped by `ErrThresholdInUse` or forced to 100%.
5. **`sampling.randomness` and temporary routing keys (`sampling.fallback_key`, `sampling.priority`) are absent in final storage.** Keep `sampling.randomness` across every intermediate hop, delete it only after the final `probabilistic_sampler`, and retain `sampling.threshold` (plus `sampling.adjusted_count` if your dashboards sum numeric weights).
