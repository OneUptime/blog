# Compare Retained Log Cohorts Before Changing the OTel Sampler Hash Seed

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, Log Sampling, Logging, Observability, SRE

Description: Audit retained log cohorts, whale-tenant volume swings, FNV-1a bucket clustering, and trace-log correlation breaks before changing hash_seed in the alpha OTel probabilistic_sampler.

You run the OpenTelemetry Collector Contrib [`probabilistic_sampler`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/README.md) on a production logs pipeline at `sampling_percentage: 10`, hashing either `TraceID` or a record key such as `tenant.id` or `service.instance.id`. During a configuration cleanup, you change `hash_seed` from the implicit default `0` to an explicit pinned seed such as `20261207` - or switch from `mode: hash_seed` to `mode: equalizing`. On paper, `sampling_percentage` stays at `10`, and the Collector emits zero errors.

Immediately after rollout, three incidents hit at once:

1. **Cohort cliff:** Roughly 90% of previously retained entities (tenants, pods, sessions, or `trace_id`s) disappear from your log explorer at the deployment timestamp and a fresh set of entities replaces them, snapping longitudinal dashboards and customer-specific monitors in half.
2. **Whale-tenant volume swing:** When hashing on a low- or medium-cardinality entity attribute with skewed traffic (for example, 200 tenants where the top 5 enterprise customers produce nearly half of all logs), changing `hash_seed` flips high-volume tenants between kept and dropped - swinging actual ingest volume by 2x to 25x even though `sampling_percentage` never changed.
3. **Trace-to-log correlation collapse:** Teams often run independent probabilistic log sampling on `TraceID` because trace `tail_sampling` cannot drive log pipeline decisions (as covered in [Discussion #45857](https://github.com/open-telemetry/opentelemetry-collector-contrib/discussions/45857)). If you change `hash_seed` on the logs pipeline without atomically updating the traces sampler, 90% of sampled traces suddenly have zero matching logs and 90% of kept logs point to dropped traces.

In OpenTelemetry Collector Contrib [`v0.166.0`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/metadata.yaml), `probabilistic_sampler` is `beta` for traces and `alpha` for logs. Every hash formula, FNV-1a clustering benchmark, series-chaining test, OTTL statement, and live shadow pipeline configuration in this guide was verified against pinned `opentelemetry-collector` and `opentelemetry-collector-contrib v0.166.0` Go packages.

This guide complements our companion walkthroughs on [pinning `hash_seed` for trace determinism](https://oneuptime.com/blog/post/2026-08-25-tail-sampling-hash-seed/view), [choosing a fallback key for traceless logs](https://oneuptime.com/blog/post/2026-12-03-fallback-key-opentelemetry-probabilistic-log-sampler/view), [configuring per-log `sampling_priority` overrides](https://oneuptime.com/blog/post/2026-12-03-log-sampling-priority-opentelemetry-probabilistic-sampler/view), [preserving `sampling.threshold` and `sampling.randomness` through transforms](https://oneuptime.com/blog/post/2026-12-04-preserve-otel-probabilistic-log-sampler-threshold-attributes/view), [detecting compounded app-plus-Collector log loss](https://oneuptime.com/blog/post/2026-12-07-detect-compounded-log-loss-app-logger-otel-collector-sampling/view), and [estimating rare-error miss probabilities under log sampling](https://oneuptime.com/blog/post/2026-12-07-estimate-chance-log-sampling-misses-rare-error/view).

## How `hash_seed` Works Inside `probabilistic_sampler` (`v0.166.0`)

Before comparing seeds, inspect what [`fnvhasher.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/fnvhasher.go), [`sampler_mode.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/sampler_mode.go), and [`logsprocessor.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/logsprocessor.go) actually execute on every log record.

In `mode: hash_seed` (the default when `mode` is omitted), the processor computes a 32-bit FNV-1a hash by writing `hash_seed` as **4 little-endian bytes** followed by the raw key bytes:

- When `attribute_source: traceID` (the default) and `TraceID` is non-empty, the key is the **16 raw bytes** of `TraceID` (not its 32-character hex string).
- When `attribute_source: record`, or when `attribute_source: traceID` and `TraceID` is empty, the processor reads `log.Attributes().Get(from_attribute)` (never `resource.attributes`), using raw bytes for `ValueTypeBytes` or UTF-8 bytes of `AsString()` for all other types.

It then extracts only the **lowest 14 bits** (`hashed32 & 0x3FFF`, producing 16,384 buckets) and compares against a 32-bit float-truncated threshold:

```go
// Exact v0.166.0 logic across fnvhasher.go and sampler_mode.go
const (
    numHashBuckets        = 0x4000 // 16384 = 2^14
    bitMaskHashBuckets    = numHashBuckets - 1
    percentageScaleFactor = numHashBuckets / 100.0 // 163.84
)

// 1. Threshold (computed once in makeSampler, float32 multiply + uint32 truncate)
scaledSamplerate := uint32(pct * percentageScaleFactor) // e.g., 10% -> 1638 / 16384 = 9.99756%
reject56         := uint64(numHashBuckets - scaledSamplerate) << 42

// 2. Per-record hash (fnvhasher.go + randomnessFromBytes)
h := fnv.New32a()
binary.LittleEndian.PutUint32(seedBytes[:], hashSeed)
h.Write(seedBytes[:])
h.Write(keyBytes)
hashed32 := h.Sum32()
hashed   := uint64(hashed32 & bitMaskHashBuckets) // bottom 14 bits: [0, 16383]
rprime14 := uint64(numHashBuckets - 1) - hashed   // inverted for OTEP 235 (T <= R)
// Equivalent keep condition: reject56 <= rnd56  <=>  hashed < scaledSamplerate
```

```mermaid
flowchart TD
    IN["Incoming log record"] --> SRC{"attribute_source + TraceID"}
    SRC -->|"attribute_source=traceID & TraceID present"| K1["Key = raw 16-byte TraceID"]
    SRC -->|"record mode or empty TraceID"| K2{"log.attributes has non-empty from_attribute?"}
    K2 -->|"Yes"| K3["Key = raw bytes or UTF-8 AsString"]
    K2 -->|"No"| MISS["ErrMissingRandomness (fail_closed=true drops unless sampling_priority overrides)"]

    K1 --> FNV["FNV-1a 32-bit: write little-endian uint32 hash_seed + key bytes"]
    K3 --> FNV
    FNV --> MASK["Mask lowest 14 bits: hashed = hashed32 & 0x3FFF (0..16383)"]
    MASK --> STAMP["Write sampling.randomness (56-bit inverted R) to log.attributes"]
    STAMP --> CMP{"hashed below uint32(float32(pct) * 163.84)?"}
    CMP -->|"No"| DROP["Drop log record (unless sampling_priority overrides)"]
    CMP -->|"Yes"| KEEP["Write sampling.threshold and emit log record"]
    KEEP --> CHAIN{"Sent into a 2nd hash_seed sampler in series?"}
    CHAIN -->|"Yes"| ERR["ErrRandomnessInUse (drops 100% under fail_closed=true)"]
    CHAIN -->|"No (parallel fan-out or equalizing Tier 2)"| OK["Safe downstream processing"]
```

### Where `hash_seed` Applies Across All Three Sampler Modes

A frequent source of confusion is assuming `hash_seed` affects `equalizing` or `proportional` modes. Inspecting `makeSampler` in [`sampler_mode.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/sampler_mode.go) and `consistentTracestateCommon.randomnessFromLogRecord` in [`logsprocessor.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/logsprocessor.go) shows that neither `equalizingSampler` nor `proportionalSampler` stores a `hashSeed` field at all:

| Sampler `mode` (`v0.166.0`) | Uses `hash_seed`? | Uses `from_attribute`? | Randomness source | What happens if you change `hash_seed` | What happens if you migrate FROM `hash_seed` |
| --- | --- | --- | --- | --- | --- |
| `hash_seed` (or unset) | **Yes** (4-byte LE prefix into FNV-1a) | **Yes** (`log.attributes` only) | 14-bit FNV-1a (`policy="trace_id_hash"` or attribute name) | **Full cohort reshuffle** (new independent bucket map) | Baseline |
| `equalizing` | **No (silently ignored)** | **No (silently ignored)** | `sampling.randomness` attr, else lower 56 bits of W3C `TraceID` | **No effect** on kept cohort | **Full cohort reshuffle** (FNV-1a switched to W3C `TraceID`); traceless logs fail closed under default `fail_closed: true` |
| `proportional` | **No (silently ignored)** | **No (silently ignored)** | `sampling.randomness` attr, else lower 56 bits of W3C `TraceID` | **No effect** on kept cohort | **Full cohort reshuffle** (FNV-1a switched to W3C `TraceID`); traceless logs fail closed under default `fail_closed: true` |

Two additional `v0.166.0` details matter directly when planning a seed comparison:

1. **You cannot chain two `hash_seed` samplers in series.** Because the first `hash_seed` sampler stamps `sampling.randomness` onto every kept record (`logsprocessor.go`), a second `hash_seed` sampler rejects every arriving record with `ErrRandomnessInUse` (logged at `debug` level only). Running 1,000 traced logs through `probabilistic_sampler` (`seed=0`, `10%`) into a second `probabilistic_sampler` (`seed=42`, `10%`) in Go against `v0.166.0` confirms both failure modes:
   - Default `fail_closed: true` (set in [`factory.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/factory.go)): `1,000 -> 89` after stage 1, **`0`** after stage 2 (89 `ErrRandomnessInUse` debug logs).
   - `fail_closed: false`: `1,000 -> 89` after stage 1, **`89`** after stage 2 (all stage-1 survivors pass through untouched with zero second-stage re-sampling).
   Do not trust older inline comments in `config.go` or `testdata/config.yaml` that mention using different seeds at different tiers; always use parallel fan-out for shadow comparisons and `equalizing` or `proportional` for multi-tier reduction.
2. **Sub-`0.0061%` rates truncate to 0%.** Because `scaledSamplerate := uint32(pct * 163.84)` truncates toward zero in `float32`, any `sampling_percentage` below `100 / 16384 = 0.0061035%` produces `scaledSamplerate == 0` and silently falls back to `neverSampler`.

## Why Fixed `sampling_percentage` Still Causes Cohort Shock

When you replace `hash_seed = S_old` with `hash_seed = S_new` at a fixed retention rate `p` (say `p = 0.10`), the 4-byte seed prefix changes the FNV-1a initial state before the first key byte is mixed. For every distinct sampling key, the old and new keep decisions behave as two independent draws with probability `p`:

```text
Kept by Old Seed only (churned out) : p * (1 - p)
Kept by Both Seeds (overlap)        : p^2
Kept by New Seed only (newly added) : (1 - p) * p
Dropped by Both Seeds               : (1 - p)^2

Retention continuity (|Old ∩ New| / |Old|) : p
Cohort churn rate    (1 - continuity)      : 1 - p
Jaccard similarity   (|Old ∩ New| / |Old ∪ New|) : p / (2 - p)
```

```mermaid
flowchart LR
    ALL["100% of distinct keys (TraceIDs or tenant.id)"] --> OLD_Y["Old seed keeps 10%"]
    ALL --> OLD_N["Old seed drops 90%"]

    OLD_Y --> BOTH["Kept by BOTH seeds: 1% (p^2) - only survivors"]
    OLD_Y --> CHURN["Old ONLY (dropped): 9% - 90% of old cohort lost"]
    OLD_N --> ADDED["New ONLY (added): 9% - fresh entities appear"]
    OLD_N --> NONE["Dropped by BOTH: 81%"]

    CHURN --> IMPACT1["Breaks customer dashboards + trace-log links"]
    ADDED --> IMPACT2["Whale flips swing ingest volume"]
```

The math is stark at typical production log sampling rates:

| Configured rate (`p`) | Kept by each seed (`p`) | Both-seeds overlap (`p^2`) | Old-only dropped (`p(1-p)`) | New-only added (`p(1-p)`) | Cohort churn rate (`1-p`) | Jaccard similarity (`p/(2-p)`) |
| --- | --- | --- | --- | --- | --- | --- |
| **1%** | 1.00% | **0.01%** | 0.99% | 0.99% | **99.00%** | **0.50%** |
| **5%** | 5.00% | **0.25%** | 4.75% | 4.75% | **95.00%** | **2.56%** |
| **10%** | 10.00% | **1.00%** | 9.00% | 9.00% | **90.00%** | **5.26%** |
| **25%** | 25.00% | **6.25%** | 18.75% | 18.75% | **75.00%** | **14.29%** |
| **50%** | 50.00% | **25.00%** | 25.00% | 25.00% | **50.00%** | **33.33%** |
| **75%** | 75.00% | **56.25%** | 18.75% | 18.75% | **25.00%** | **60.00%** |

On top of baseline `1 - p` churn, **three real-world multipliers** turn a harmless-looking seed change into a production outage.

### Multiplier 1: Zipf / Pareto Whale-Tenant Volume Swings

When you sample by a business or infrastructure key (`tenant.id`, `customer.id`, `k8s.pod.name`, `service.instance.id`), traffic is rarely uniform. On a synthetic 50,000-log stream distributed across 200 **random UUIDv4** tenants following a Zipf (`s = 1.15`) distribution (where the top 5 enterprise whales generate 49.4% of all logs), changing `hash_seed` at fixed `sampling_percentage: 10` still produced dramatic volume swings despite completely uniform UUID keys:

- `hash_seed: 0 -> 42`: kept keys moved from `16` to `21` (overlap `1`), while retained log volume jumped from `884` (`1.77%`) to `1,983` (`3.97%`) - a **`+124.3%` ingest jump**.
- `hash_seed: 0 -> 20261207`: kept keys moved from `16` to `20` (overlap `2`), while volume jumped from `884` (`1.77%`) to `1,637` (`3.27%`) - a **`+85.2%` ingest jump**.

If a single whale tenant flips from dropped to kept (or vice versa), your ingest bill or storage quota jumps overnight even though the YAML percentage never moved.

### Multiplier 2: FNV-1a Low-14-Bit Streak Clustering on Sequential Keys

If your `from_attribute` contains **short sequential strings** - such as `tenant-001`..`tenant-200`, StatefulSet pods `worker-01`..`worker-200`, or `pod-1`..`pod-200` - `probabilistic_sampler` (`v0.166.0`) exhibits a much sharper distortion caused by the FNV-1a algorithm itself.

32-bit FNV-1a updates its state with `h = (h ^ byte) * 0x01000193`. Because the lowest 14 bits of the FNV prime are `0x0193` (`403`) and `sampler_mode.go` extracts only the **unmixed lowest 14 bits (`hashed32 & 0x3FFF`)**, two sequential keys differing only in the lowest bit of their final ASCII digit (`'0'` vs `'1'`, `'2'` vs `'3'`) land exactly **`403` buckets apart** modulo `16,384` - less than one-quarter of the `1,638`-bucket acceptance window for 10% sampling (for example, under `hash_seed: 0`, `tenant-090` lands in bucket `1033`, `tenant-091` in `630`, and `tenant-092` in `227`). As a result, consecutive IDs pass or fail in streaks (`89, 90, 91, 92` or `10, 11, 12, 13`), pushing effective key retention wildly outside binomial expectations:

| `hash_seed` (at `sampling_percentage: 10`) | `tenant-001`..`tenant-200` kept | `pod-1`..`pod-200` kept | `worker-01`..`worker-200` kept | `SHA256(tenant-001..200)` pre-hashed kept |
| --- | --- | --- | --- | --- |
| `0` | **5 / 200 (2.5%)** `[89, 90, 91, 92, 97]` | 11 / 200 (5.5%) | 15 / 200 (7.5%) | **21 / 200 (10.5%)** |
| `1` | 13 / 200 (6.5%) | 13 / 200 (6.5%) | 9 / 200 (4.5%) | **18 / 200 (9.0%)** |
| `7` | **35 / 200 (17.5%)** | **8 / 200 (4.0%)** | 18 / 200 (9.0%) | **24 / 200 (12.0%)** |
| `22` | 24 / 200 (12.0%) | 10 / 200 (5.0%) | 15 / 200 (7.5%) | **21 / 200 (10.5%)** |
| `42` | 27 / 200 (13.5%) | 19 / 200 (9.5%) | **32 / 200 (16.0%)** | **17 / 200 (8.5%)** |
| `1337` | 17 / 200 (8.5%) | 21 / 200 (10.5%) | 20 / 200 (10.0%) | 32 / 200 (16.0%) |
| `20261207` | 24 / 200 (12.0%) | **45 / 200 (22.5%)** | 19 / 200 (9.5%) | **21 / 200 (10.5%)** |
| `314159265` | 21 / 200 (10.5%) | 19 / 200 (9.5%) | 17 / 200 (8.5%) | **17 / 200 (8.5%)** |

Under a well-avalanched hash on 200 keys at 10%, the standard deviation is `sqrt(200 * 0.1 * 0.9) = 4.24` keys; seeing `5 / 200` (`-3.5 sigma`) or `45 / 200` (`+5.9 sigma`) happens routinely under raw sequential FNV-1a keys because consecutive IDs bunch together. Pre-hashing sequential attributes with OTTL `SHA256(...)` before `probabilistic_sampler` breaks those low-bit streaks immediately.

### Multiplier 3: Trace-Log Correlation Collapse and Rolling-Deploy Split-Brain

When `attribute_source: traceID` is used to keep logs aligned with head-sampled traces, changing `hash_seed` on logs alone (or changing `mode: hash_seed` to `mode: equalizing` on logs while traces remain on `hash_seed`) drops trace-to-log overlap from `100%` to `p` (`10%`). Similarly, during a slow Kubernetes rolling update across Collector gateway replicas, requests whose logs land on different pods during the rollout window get split: logs hitting an `old_seed` pod are kept while logs from the same `TraceID` hitting a `new_seed` pod are dropped.

## Step 1: Capture a Production Slice and Run an Offline Cohort Diff

Before touching any live Collector sampling configuration, export a bounded 5-to-15 minute raw log sample **before** `probabilistic_sampler` using the Collector's `file` exporter (`format: json`, which writes one OTLP `ExportLogsServiceRequest` JSON document per line):

```yaml
exporters:
  file/seed_audit_capture:
    path: /var/tmp/otel-seed-audit/raw-logs.jsonl
    format: json
    rotation:
      max_megabytes: 250
      max_backups: 2
      max_days: 1
```

Attach `file/seed_audit_capture` to a temporary tap pipeline (or a single staging/canary Collector replica) ahead of `probabilistic_sampler`, collect 50,000 to 500,000 real log records spanning a full traffic cycle, then remove the file exporter.

### Zero-Dependency Go Cohort Diff CLI (Bit-Exact with `v0.166.0`)

Save the following pure-Go CLI as `seeddiff/main.go`. It requires zero external dependencies and reproduces [`probabilisticsamplerprocessor@v0.166.0`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/sampler_mode.go) and [`pkg/sampling/probability.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/sampling/probability.go) bit-for-bit - verified with **0 mismatches across 12,000 test decisions** spanning `hash_seed`, `equalizing`, `attribute_source: traceID` and `record`, fallback keys, empty attributes, `fail_closed`, and `sampling_priority`:

```go
package main

import (
	"bufio"
	"bytes"
	"encoding/base64"
	"encoding/binary"
	"encoding/hex"
	"encoding/json"
	"flag"
	"fmt"
	"hash/fnv"
	"math"
	"os"
	"sort"
	"strconv"
	"strings"
)

// Constants matching open-telemetry/opentelemetry-collector-contrib@v0.166.0
// processor/probabilisticsamplerprocessor/sampler_mode.go and pkg/sampling/threshold.go
const (
	numHashBuckets        = 0x4000 // 16384 = 2^14
	numHashBucketsLg2     = 14
	bitMaskHashBuckets    = numHashBuckets - 1
	percentageScaleFactor = numHashBuckets / 100.0
	maxAdjustedCount      = uint64(1) << 56
)

type SamplerConfig struct {
	Mode               string // "hash_seed" or "equalizing"
	SamplingPercentage float32
	HashSeed           uint32
	AttributeSource    string // "traceID" or "record"
	FromAttribute      string
	SamplingPriority   string
	FailClosed         bool
	SamplingPrecision  int
}

type LogEvent struct {
	TraceIDRaw []byte
	TraceIDHex string
	Attrs      map[string]AttrVal
	ResAttrs   map[string]AttrVal
}

type AttrVal struct {
	Kind      string
	StrVal    string
	IntVal    int64
	DoubleVal float64
	BytesVal  []byte
}

func (a AttrVal) AsBytes() []byte {
	if a.Kind == "bytes" {
		return a.BytesVal
	}
	return []byte(a.StrVal)
}

func (a AttrVal) AsString() string {
	if a.Kind == "bytes" {
		return base64.StdEncoding.EncodeToString(a.BytesVal)
	}
	return a.StrVal
}

// computeHash matches fnvhasher.go in probabilisticsamplerprocessor@v0.166.0 exactly.
func computeHash(b []byte, seed uint32) uint32 {
	h := fnv.New32a()
	var seedBytes [4]byte
	binary.LittleEndian.PutUint32(seedBytes[:], seed)
	_, _ = h.Write(seedBytes[:])
	_, _ = h.Write(b)
	return h.Sum32()
}

// randomnessFromBytes matches sampler_mode.go in probabilisticsamplerprocessor@v0.166.0.
func randomnessFromBytes(b []byte, hashSeed uint32) uint64 {
	hashed32 := computeHash(b, hashSeed)
	hashed := uint64(hashed32 & bitMaskHashBuckets)
	rprime14 := uint64(numHashBuckets-1) - hashed
	unused18 := uint64(hashed32 >> (32 - numHashBucketsLg2))
	mixed28 := unused18 ^ (unused18 << 10)
	return (rprime14 << 42) | (mixed28 << 14) | hashed
}

// traceIDToW3CRandomness matches pkg/sampling/randomness.go TraceIDToRandomness.
func traceIDToW3CRandomness(tid []byte) uint64 {
	leastHalf := binary.BigEndian.Uint64(tid[8:16])
	return leastHalf & (maxAdjustedCount - 1)
}

// probToThresholdWithPrecision matches pkg/sampling/probability.go@v0.166.0.
func probToThresholdWithPrecision(fraction float64, precision int) (uint64, bool) {
	const numHexDigits = 14
	const hexBits = 4
	minProb := 1.0 / float64(maxAdjustedCount)
	if precision <= 0 {
		precision = numHexDigits
	}
	if fraction < minProb || fraction > 1 || math.IsNaN(fraction) {
		return maxAdjustedCount, false
	}
	if fraction == 1 {
		return 0, true
	}
	_, expF := math.Frexp(fraction)
	_, expR := math.Frexp(1.0 - fraction)
	p := precision
	if cand := precision + expF/-hexBits; cand > p {
		p = cand
	}
	if cand := precision + expR/-hexBits; cand > p {
		p = cand
	}
	if p > numHexDigits {
		p = numHexDigits
	}
	scaled := uint64(math.Round(fraction * float64(maxAdjustedCount)))
	th := maxAdjustedCount - scaled
	if shift := uint(hexBits * (numHexDigits - p)); shift != 0 {
		half := uint64(1) << (shift - 1)
		th += half
		th >>= shift
		th <<= shift
	}
	return th, true
}

func isAllZero(b []byte) bool {
	if len(b) == 0 {
		return true
	}
	for _, v := range b {
		if v != 0 {
			return false
		}
	}
	return true
}

type Decision struct {
	Sampled     bool
	Key         string
	Policy      string
	MissingRand bool
	PriorityHit bool
}

func evaluate(ev LogEvent, cfg SamplerConfig) Decision {
	pct := cfg.SamplingPercentage
	if pct > 100 {
		pct = 100
	}
	isNever := pct == 0 || (cfg.Mode != "equalizing" && uint32(pct*percentageScaleFactor) == 0)
	if isNever {
		rnd := maxAdjustedCount - 1
		th := maxAdjustedCount
		priorityHit := false
		if cfg.SamplingPriority != "" {
			if pth, ok := priorityThreshold(ev, cfg.SamplingPriority, cfg.SamplingPrecision); ok {
				th = pth
				priorityHit = true
			}
		}
		return Decision{
			Sampled:     th <= rnd,
			Key:         extractLogicalKey(ev, cfg),
			Policy:      "sampling_priority",
			PriorityHit: priorityHit,
		}
	}

	var (
		rnd      uint64
		hasRnd   bool
		policy   = "missing_randomness"
		keyLabel = ""
	)

	if cfg.Mode == "equalizing" {
		if len(ev.TraceIDRaw) == 16 && !isAllZero(ev.TraceIDRaw) {
			rnd = traceIDToW3CRandomness(ev.TraceIDRaw)
			hasRnd = true
			policy = "trace_id_w3c"
			keyLabel = ev.TraceIDHex
		}
	} else {
		if cfg.AttributeSource == "traceID" && len(ev.TraceIDRaw) == 16 && !isAllZero(ev.TraceIDRaw) {
			rnd = randomnessFromBytes(ev.TraceIDRaw, cfg.HashSeed)
			hasRnd = true
			policy = "trace_id_hash"
			keyLabel = ev.TraceIDHex
		}
		if !hasRnd && cfg.FromAttribute != "" {
			if v, ok := ev.Attrs[cfg.FromAttribute]; ok {
				raw := v.AsBytes()
				if len(raw) > 0 {
					rnd = randomnessFromBytes(raw, cfg.HashSeed)
					hasRnd = true
					policy = cfg.FromAttribute
					keyLabel = v.AsString()
				}
			}
		}
	}

	var th uint64
	missing := !hasRnd
	if missing {
		rnd = maxAdjustedCount - 1
		if cfg.FailClosed {
			th = maxAdjustedCount
		} else {
			th = 0
		}
	} else if cfg.Mode == "equalizing" {
		ratio := float64(pct) / 100.0
		var ok bool
		th, ok = probToThresholdWithPrecision(ratio, cfg.SamplingPrecision)
		if !ok {
			th = maxAdjustedCount
		}
	} else {
		scaled := uint32(pct * percentageScaleFactor)
		if scaled == 0 {
			th = maxAdjustedCount
		} else {
			reject := uint64(numHashBuckets - scaled)
			th = reject << 42
		}
	}

	priorityHit := false
	if cfg.SamplingPriority != "" {
		if pth, ok := priorityThreshold(ev, cfg.SamplingPriority, cfg.SamplingPrecision); ok {
			th = pth
			policy = "sampling_priority"
			priorityHit = true
		}
	}

	return Decision{
		Sampled:     th <= rnd,
		Key:         keyLabel,
		Policy:      policy,
		MissingRand: missing,
		PriorityHit: priorityHit,
	}
}

func priorityThreshold(ev LogEvent, attr string, precision int) (uint64, bool) {
	v, ok := ev.Attrs[attr]
	if !ok {
		return maxAdjustedCount, false
	}
	var minProb float64
	switch v.Kind {
	case "double":
		minProb = v.DoubleVal / 100.0
	case "int":
		minProb = float64(v.IntVal) / 100.0
	default:
		return maxAdjustedCount, false
	}
	if minProb == 0 {
		return maxAdjustedCount, false
	}
	return probToThresholdWithPrecision(minProb, precision)
}

func extractLogicalKey(ev LogEvent, cfg SamplerConfig) string {
	if cfg.AttributeSource == "traceID" && len(ev.TraceIDRaw) == 16 && !isAllZero(ev.TraceIDRaw) {
		return ev.TraceIDHex
	}
	if cfg.FromAttribute != "" {
		if v, ok := ev.Attrs[cfg.FromAttribute]; ok {
			return v.AsString()
		}
	}
	return ""
}

type otlpExportLogs struct {
	ResourceLogs []struct {
		Resource struct {
			Attributes []otlpKV `json:"attributes"`
		} `json:"resource"`
		ScopeLogs []struct {
			LogRecords []struct {
				TraceID    string   `json:"traceId"`
				Attributes []otlpKV `json:"attributes"`
			} `json:"logRecords"`
		} `json:"scopeLogs"`
	} `json:"resourceLogs"`
}

type otlpKV struct {
	Key   string   `json:"key"`
	Value otlpAnyV `json:"value"`
}

type otlpAnyV struct {
	StringValue *string         `json:"stringValue"`
	IntValue    json.RawMessage `json:"intValue"`
	DoubleValue *float64        `json:"doubleValue"`
	BoolValue   *bool           `json:"boolValue"`
	BytesValue  *string         `json:"bytesValue"`
	ArrayValue  *struct {
		Values []otlpAnyV `json:"values"`
	} `json:"arrayValue"`
	KvlistValue *struct {
		Values []otlpKV `json:"values"`
	} `json:"kvlistValue"`
}

// float64AsString matches go.opentelemetry.io/collector/pdata/pcommon Value.AsString.
func float64AsString(f float64) string {
	if math.IsNaN(f) {
		return "NaN"
	}
	if math.IsInf(f, 1) {
		return "Infinity"
	}
	if math.IsInf(f, -1) {
		return "-Infinity"
	}
	var scratch [64]byte
	b := scratch[:0]
	abs := math.Abs(f)
	format := byte('f')
	if abs != 0 && (abs < 1e-6 || abs >= 1e21) {
		format = 'e'
	}
	b = strconv.AppendFloat(b, f, format, -1, 64)
	if format == 'e' {
		n := len(b)
		if n >= 4 && b[n-4] == 'e' && b[n-3] == '-' && b[n-2] == '0' {
			b[n-2] = b[n-1]
			b = b[:n-1]
		}
	}
	return string(b)
}

func marshalJSONNoHTMLEscape(v any) string {
	var buf bytes.Buffer
	enc := json.NewEncoder(&buf)
	enc.SetEscapeHTML(false)
	_ = enc.Encode(v)
	return strings.TrimRight(buf.String(), "\n")
}

func parseIntRaw(raw json.RawMessage) (int64, bool) {
	s := strings.TrimSpace(string(raw))
	if s == "" || s == "null" {
		return 0, false
	}
	if len(s) >= 2 && s[0] == '"' && s[len(s)-1] == '"' {
		s = s[1 : len(s)-1]
	}
	iv, err := strconv.ParseInt(s, 10, 64)
	return iv, err == nil
}

func otlpValToRaw(v otlpAnyV) any {
	switch {
	case v.StringValue != nil:
		return *v.StringValue
	case len(v.IntValue) > 0:
		if iv, ok := parseIntRaw(v.IntValue); ok {
			return iv
		}
	case v.DoubleValue != nil:
		return *v.DoubleValue
	case v.BoolValue != nil:
		return *v.BoolValue
	case v.BytesValue != nil:
		raw, _ := base64.StdEncoding.DecodeString(*v.BytesValue)
		return raw
	case v.ArrayValue != nil:
		arr := make([]any, len(v.ArrayValue.Values))
		for i, elem := range v.ArrayValue.Values {
			arr[i] = otlpValToRaw(elem)
		}
		return arr
	case v.KvlistValue != nil:
		m := make(map[string]any, len(v.KvlistValue.Values))
		for _, kv := range v.KvlistValue.Values {
			m[kv.Key] = otlpValToRaw(kv.Value)
		}
		return m
	}
	return nil
}

func parseKV(kvs []otlpKV) map[string]AttrVal {
	out := make(map[string]AttrVal, len(kvs))
	for _, kv := range kvs {
		v := kv.Value
		switch {
		case v.StringValue != nil:
			out[kv.Key] = AttrVal{Kind: "string", StrVal: *v.StringValue}
		case len(v.IntValue) > 0:
			if iv, ok := parseIntRaw(v.IntValue); ok {
				out[kv.Key] = AttrVal{Kind: "int", IntVal: iv, StrVal: strconv.FormatInt(iv, 10)}
			}
		case v.DoubleValue != nil:
			out[kv.Key] = AttrVal{Kind: "double", DoubleVal: *v.DoubleValue, StrVal: float64AsString(*v.DoubleValue)}
		case v.BoolValue != nil:
			out[kv.Key] = AttrVal{Kind: "bool", StrVal: strconv.FormatBool(*v.BoolValue)}
		case v.BytesValue != nil:
			raw, _ := base64.StdEncoding.DecodeString(*v.BytesValue)
			out[kv.Key] = AttrVal{Kind: "bytes", BytesVal: raw}
		case v.ArrayValue != nil:
			out[kv.Key] = AttrVal{Kind: "slice", StrVal: marshalJSONNoHTMLEscape(otlpValToRaw(v))}
		case v.KvlistValue != nil:
			out[kv.Key] = AttrVal{Kind: "map", StrVal: marshalJSONNoHTMLEscape(otlpValToRaw(v))}
		}
	}
	return out
}

func loadOTLPJSONL(path string) ([]LogEvent, error) {
	f, err := os.Open(path)
	if err != nil {
		return nil, err
	}
	defer f.Close()

	var events []LogEvent
	scanner := bufio.NewScanner(f)
	scanner.Buffer(make([]byte, 1024*1024), 64*1024*1024)
	lineNo := 0
	for scanner.Scan() {
		lineNo++
		line := strings.TrimSpace(scanner.Text())
		if line == "" {
			continue
		}
		var batch otlpExportLogs
		if err := json.Unmarshal([]byte(line), &batch); err != nil {
			return nil, fmt.Errorf("line %d: %w", lineNo, err)
		}
		for _, rl := range batch.ResourceLogs {
			resAttrs := parseKV(rl.Resource.Attributes)
			for _, sl := range rl.ScopeLogs {
				for _, lr := range sl.LogRecords {
					var tidRaw []byte
					tidHex := strings.ToLower(strings.TrimSpace(lr.TraceID))
					if tidHex != "" {
						if dec, err := hex.DecodeString(tidHex); err == nil && len(dec) == 16 {
							tidRaw = dec
						}
					}
					events = append(events, LogEvent{
						TraceIDRaw: tidRaw,
						TraceIDHex: tidHex,
						Attrs:      parseKV(lr.Attributes),
						ResAttrs:   resAttrs,
					})
				}
			}
		}
	}
	return events, scanner.Err()
}

type CohortStat struct {
	Name    string
	Total   int
	OldKept int
	NewKept int
	Both    int
}

func main() {
	inputPath := flag.String("input", "", "Path to OTLP JSONL file exported by OTel Collector file exporter")
	pct := flag.Float64("pct", 10.0, "sampling_percentage (0..100)")
	oldSeed := flag.Uint64("old-seed", 0, "Current hash_seed (uint32)")
	newSeed := flag.Uint64("new-seed", 42, "Candidate hash_seed (uint32)")
	newMode := flag.String("new-mode", "hash_seed", "Candidate mode: hash_seed or equalizing")
	attrSource := flag.String("attribute-source", "traceID", "attribute_source: traceID or record")
	fromAttr := flag.String("from-attribute", "", "from_attribute log record attribute name")
	priorityAttr := flag.String("sampling-priority", "", "sampling_priority log record attribute name")
	failClosed := flag.Bool("fail-closed", true, "fail_closed setting (default true)")
	cohortAttr := flag.String("cohort-attr", "tenant.id", "Log or resource attribute to audit cohort shifts")
	topN := flag.Int("top", 10, "Number of top cohort movers to print")
	maxVolDriftPct := flag.Float64("max-volume-drift-pct", 0, "CI gate: fail if relative volume change exceeds this % (0 = disabled)")
	requireCohort := flag.String("require-cohort", "", "CI gate: comma-separated cohort values that must not drop to 0 retained logs")
	flag.Parse()

	if *inputPath == "" {
		fmt.Fprintln(os.Stderr, "error: --input path is required")
		os.Exit(2)
	}
	if *newMode != "hash_seed" && *newMode != "equalizing" {
		fmt.Fprintf(os.Stderr, "error: --new-mode must be hash_seed or equalizing (got %q)\n", *newMode)
		os.Exit(2)
	}
	if *attrSource != "traceID" && *attrSource != "record" {
		fmt.Fprintf(os.Stderr, "error: --attribute-source must be traceID or record (got %q)\n", *attrSource)
		os.Exit(2)
	}
	if math.IsNaN(*pct) || math.IsInf(*pct, 0) || *pct < 0 {
		fmt.Fprintf(os.Stderr, "error: --pct must be a finite number >= 0 (got %v)\n", *pct)
		os.Exit(2)
	}
	if *oldSeed > math.MaxUint32 || *newSeed > math.MaxUint32 {
		fmt.Fprintln(os.Stderr, "error: --old-seed and --new-seed must fit in uint32 (0..4294967295)")
		os.Exit(2)
	}
	if *topN < 0 {
		fmt.Fprintf(os.Stderr, "error: --top must be >= 0 (got %d)\n", *topN)
		os.Exit(2)
	}

	events, err := loadOTLPJSONL(*inputPath)
	if err != nil {
		fmt.Fprintf(os.Stderr, "error reading %s: %v\n", *inputPath, err)
		os.Exit(1)
	}
	if len(events) == 0 {
		fmt.Fprintf(os.Stderr, "error: %s contains 0 log records\n", *inputPath)
		os.Exit(1)
	}

	oldCfg := SamplerConfig{
		Mode:               "hash_seed",
		SamplingPercentage: float32(*pct),
		HashSeed:           uint32(*oldSeed),
		AttributeSource:    *attrSource,
		FromAttribute:      *fromAttr,
		SamplingPriority:   *priorityAttr,
		FailClosed:         *failClosed,
		SamplingPrecision:  4,
	}
	newCfg := oldCfg
	newCfg.Mode = *newMode
	newCfg.HashSeed = uint32(*newSeed)

	var (
		total, oldKept, newKept, bothKept int
		oldOnly, newOnly                  int
		oldMissing, newMissing            int
		priorityHits, preStamped          int
		oldKeys                           = map[string]bool{}
		newKeys                           = map[string]bool{}
		allKeys                           = map[string]bool{}
		cohorts                           = map[string]*CohortStat{}
		tracedOldKept, tracedBothKept     int
		tracedNewKept                     int
	)

	for _, ev := range events {
		total++
		if _, hasR := ev.Attrs["sampling.randomness"]; hasR {
			preStamped++
		} else if _, hasT := ev.Attrs["sampling.threshold"]; hasT {
			preStamped++
		}
		dOld := evaluate(ev, oldCfg)
		dNew := evaluate(ev, newCfg)

		if dOld.MissingRand {
			oldMissing++
		}
		if dNew.MissingRand {
			newMissing++
		}
		if dOld.PriorityHit {
			priorityHits++
		}
		if dOld.Sampled {
			oldKept++
		}
		if dNew.Sampled {
			newKept++
		}
		switch {
		case dOld.Sampled && dNew.Sampled:
			bothKept++
		case dOld.Sampled && !dNew.Sampled:
			oldOnly++
		case !dOld.Sampled && dNew.Sampled:
			newOnly++
		}

		key := dOld.Key
		if key == "" {
			key = dNew.Key
		}
		if key != "" {
			allKeys[key] = true
			if dOld.Sampled {
				oldKeys[key] = true
			}
			if dNew.Sampled {
				newKeys[key] = true
			}
		}

		if len(ev.TraceIDRaw) == 16 && !isAllZero(ev.TraceIDRaw) {
			if dOld.Sampled {
				tracedOldKept++
				if dNew.Sampled {
					tracedBothKept++
				}
			}
			if dNew.Sampled {
				tracedNewKept++
			}
		}

		cName := "(unset)"
		if v, ok := ev.Attrs[*cohortAttr]; ok && v.AsString() != "" {
			cName = v.AsString()
		} else if v, ok := ev.ResAttrs[*cohortAttr]; ok && v.AsString() != "" {
			cName = v.AsString()
		}
		cs, ok := cohorts[cName]
		if !ok {
			cs = &CohortStat{Name: cName}
			cohorts[cName] = cs
		}
		cs.Total++
		if dOld.Sampled {
			cs.OldKept++
		}
		if dNew.Sampled {
			cs.NewKept++
		}
		if dOld.Sampled && dNew.Sampled {
			cs.Both++
		}
	}

	var keyOverlap, keyUnion int
	for k := range allKeys {
		inOld := oldKeys[k]
		inNew := newKeys[k]
		if inOld && inNew {
			keyOverlap++
		}
		if inOld || inNew {
			keyUnion++
		}
	}

	volDriftRel := 0.0
	if oldKept > 0 {
		volDriftRel = (float64(newKept-oldKept) / float64(oldKept)) * 100.0
	} else if newKept > 0 {
		volDriftRel = math.Inf(1)
	}
	recJaccard := 0.0
	if oldKept+newKept-bothKept > 0 {
		recJaccard = float64(bothKept) / float64(oldKept+newKept-bothKept) * 100.0
	}
	keyContinuity, keyChurn := 0.0, 0.0
	if len(oldKeys) > 0 {
		keyContinuity = float64(keyOverlap) / float64(len(oldKeys)) * 100.0
		keyChurn = 100.0 - keyContinuity
	}
	keyJaccard := 0.0
	if keyUnion > 0 {
		keyJaccard = float64(keyOverlap) / float64(keyUnion) * 100.0
	}

	if preStamped > 0 {
		fmt.Fprintf(os.Stderr, "warning: %d records already contain sampling.randomness or sampling.threshold; capture raw logs BEFORE probabilistic_sampler\n", preStamped)
	}

	fmt.Printf("=== OTel Probabilistic Log Sampler Cohort Diff (v0.166.0) ===\n")
	fmt.Printf("Input: %s (%d log records)\n", *inputPath, total)
	fmt.Printf("Old config: mode=hash_seed, hash_seed=%d, pct=%.2f%%, source=%s, from_attribute=%q\n",
		*oldSeed, *pct, *attrSource, *fromAttr)
	fmt.Printf("New config: mode=%s, hash_seed=%d, pct=%.2f%%, source=%s, from_attribute=%q\n",
		*newMode, *newSeed, *pct, *attrSource, *fromAttr)
	fmt.Printf("Missing randomness: old=%d, new=%d | sampling_priority overrides: %d\n\n",
		oldMissing, newMissing, priorityHits)

	fmt.Printf("Record-level retention:\n")
	fmt.Printf("  Old retained : %7d / %d (%.2f%%)\n", oldKept, total, float64(oldKept)/float64(total)*100)
	fmt.Printf("  New retained : %7d / %d (%.2f%%)  [relative delta: %+.2f%%]\n", newKept, total, float64(newKept)/float64(total)*100, volDriftRel)
	fmt.Printf("  Overlap both : %7d (%.2f%% of total, Jaccard=%.2f%%)\n", bothKept, float64(bothKept)/float64(total)*100, recJaccard)
	fmt.Printf("  Dropped old  : %7d | Newly added: %d\n\n", oldOnly, newOnly)

	fmt.Printf("Unique sampling-key cohort (%d distinct keys):\n", len(allKeys))
	fmt.Printf("  Old kept keys: %d | New kept keys: %d | Overlap: %d\n", len(oldKeys), len(newKeys), keyOverlap)
	fmt.Printf("  Continuity   : %.2f%% retained | Churn: %.2f%% replaced | Jaccard: %.2f%%\n\n",
		keyContinuity, keyChurn, keyJaccard)

	if tracedOldKept > 0 {
		parityLoss := (1.0 - float64(tracedBothKept)/float64(tracedOldKept)) * 100.0
		orphanLogs := 0.0
		if tracedNewKept > 0 {
			orphanLogs = (1.0 - float64(tracedBothKept)/float64(tracedNewKept)) * 100.0
		}
		fmt.Printf("Trace-log correlation risk (if traces stay on old_seed=%d):\n", *oldSeed)
		fmt.Printf("  Old-kept trace logs lost under new config : %.2f%%\n", parityLoss)
		fmt.Printf("  New-kept logs orphaned from old traces    : %.2f%%\n\n", orphanLogs)
	}

	movers := make([]*CohortStat, 0, len(cohorts))
	var cohortsDroppedToZero, cohortsNewlyAppeared int
	for _, cs := range cohorts {
		if cs.OldKept > 0 && cs.NewKept == 0 {
			cohortsDroppedToZero++
		}
		if cs.OldKept == 0 && cs.NewKept > 0 {
			cohortsNewlyAppeared++
		}
		movers = append(movers, cs)
	}
	sort.Slice(movers, func(i, j int) bool {
		di := math.Abs(float64(movers[i].NewKept - movers[i].OldKept))
		dj := math.Abs(float64(movers[j].NewKept - movers[j].OldKept))
		if di != dj {
			return di > dj
		}
		return movers[i].Total > movers[j].Total
	})

	fmt.Printf("Cohort breakdown by %q (%d cohorts: %d flipped KEPT->0, %d flipped 0->KEPT):\n",
		*cohortAttr, len(cohorts), cohortsDroppedToZero, cohortsNewlyAppeared)
	fmt.Printf("  %-22s %8s %8s %8s %9s  %s\n", "COHORT", "TOTAL", "OLD", "NEW", "DELTA", "TRANSITION")
	limit := *topN
	if limit > len(movers) {
		limit = len(movers)
	}
	for _, cs := range movers[:limit] {
		delta := cs.NewKept - cs.OldKept
		status := "SHIFT"
		switch {
		case cs.OldKept == 0 && cs.NewKept == 0:
			status = "STILL_DROPPED"
		case cs.OldKept > 0 && cs.NewKept == 0:
			status = "KEPT->DROPPED"
		case cs.OldKept == 0 && cs.NewKept > 0:
			status = "DROPPED->KEPT"
		case cs.OldKept == cs.NewKept && cs.Both == cs.OldKept:
			status = "STABLE"
		}
		fmt.Printf("  %-22s %8d %8d %8d %+9d  %s\n", cs.Name, cs.Total, cs.OldKept, cs.NewKept, delta, status)
	}

	failed := false
	if *maxVolDriftPct > 0 && math.Abs(volDriftRel) > *maxVolDriftPct {
		fmt.Fprintf(os.Stderr, "\nGATE FAILED: relative volume drift %.2f%% exceeds --max-volume-drift-pct=%.2f%%\n",
			math.Abs(volDriftRel), *maxVolDriftPct)
		failed = true
	}
	if *requireCohort != "" {
		for _, req := range strings.Split(*requireCohort, ",") {
			req = strings.TrimSpace(req)
			if req == "" {
				continue
			}
			cs, ok := cohorts[req]
			if !ok || cs.NewKept == 0 {
				fmt.Fprintf(os.Stderr, "\nGATE FAILED: required cohort %q has 0 retained logs under new config\n", req)
				failed = true
			}
		}
	}
	if failed {
		os.Exit(3)
	}
}
```

### Real Audit Output 1: Skewed Sequential `tenant.id` (`hash_seed: 0 -> 20261207`)

Running `seeddiff` against 50,000 OTLP JSONL logs distributed across 200 Zipf-skewed sequential tenants (`tenant-001`..`tenant-200`) immediately exposes both FNV-1a clustering and whale-tenant flips, and trips the CI gate with exit code `3`:

```bash
go run ./seeddiff \
  --input data/tenant_skewed.jsonl \
  --pct 10 \
  --old-seed 0 \
  --new-seed 20261207 \
  --attribute-source record \
  --from-attribute tenant.id \
  --cohort-attr tenant.id \
  --top 5 \
  --max-volume-drift-pct 15 \
  --require-cohort tenant-001,tenant-004
```

```text
=== OTel Probabilistic Log Sampler Cohort Diff (v0.166.0) ===
Input: data/tenant_skewed.jsonl (50000 log records)
Old config: mode=hash_seed, hash_seed=0, pct=10.00%, source=record, from_attribute="tenant.id"
New config: mode=hash_seed, hash_seed=20261207, pct=10.00%, source=record, from_attribute="tenant.id"
Missing randomness: old=0, new=0 | sampling_priority overrides: 0

Record-level retention:
  Old retained :     349 / 50000 (0.70%)
  New retained :    9102 / 50000 (18.20%)  [relative delta: +2508.02%]
  Overlap both :       0 (0.00% of total, Jaccard=0.00%)
  Dropped old  :     349 | Newly added: 9102

Unique sampling-key cohort (200 distinct keys):
  Old kept keys: 5 | New kept keys: 24 | Overlap: 0
  Continuity   : 0.00% retained | Churn: 100.00% replaced | Jaccard: 0.00%

Cohort breakdown by "tenant.id" (200 cohorts: 5 flipped KEPT->0, 24 flipped 0->KEPT):
  COHORT                    TOTAL      OLD      NEW     DELTA  TRANSITION
  tenant-004                 2400        0     2400     +2400  DROPPED->KEPT
  tenant-005                 1893        0     1893     +1893  DROPPED->KEPT
  tenant-010                  860        0      860      +860  DROPPED->KEPT
  tenant-011                  774        0      774      +774  DROPPED->KEPT
  tenant-012                  660        0      660      +660  DROPPED->KEPT

GATE FAILED: relative volume drift 2508.02% exceeds --max-volume-drift-pct=15.00%

GATE FAILED: required cohort "tenant-001" has 0 retained logs under new config
exit status 3
```

Notice three findings that aggregate `sampling_percentage: 10` completely hid:

- The legacy `hash_seed: 0` was only retaining **0.70%** of total log volume (5 of 200 tenants), not 10%.
- Switching to `hash_seed: 20261207` caused **100.00% cohort churn** (`0` overlap) and a **`+2,508%` storage spike** (from `349` to `9,102` logs) because whales `tenant-004` and `tenant-005` plus the consecutive streak `tenant-010..013` flipped from dropped to kept.
- The enterprise anchor `tenant-001` had zero coverage under both seeds until explicitly protected with `sampling.priority = 100` (when protected on the same dataset, overlap jumped from `0` to `24,569` records and record Jaccard rose from `0.00%` to `82.65%`).

### Real Audit Output 2: Traced Requests (`hash_seed` Change and `equalizing` Migration)

Running `seeddiff` against 50,000 traced logs (10,000 distinct 16-byte `TraceID`s x 5 logs per trace across 20 services) shows the opposite failure profile: **volume stays flat within 2%**, yet **trace-log correlation collapses by ~90%** if traces are not switched at the exact same instant:

```bash
# Audit A: Changing hash_seed from 0 to 20261207 on TraceID
go run ./seeddiff \
  --input data/traced_requests.jsonl \
  --pct 10 --old-seed 0 --new-seed 20261207 \
  --attribute-source traceID --cohort-attr service.name --top 5

# Audit B: Migrating from mode: hash_seed (seed 0) to mode: equalizing (W3C TraceID)
go run ./seeddiff \
  --input data/traced_requests.jsonl \
  --pct 10 --old-seed 0 --new-mode equalizing \
  --attribute-source traceID --cohort-attr service.name --top 5
```

```text
# Audit A (hash_seed 0 -> 20261207)
Record-level retention:
  Old retained :    5005 / 50000 (10.01%)
  New retained :    4915 / 50000 (9.83%)  [relative delta: -1.80%]
  Overlap both :     535 (1.07% of total, Jaccard=5.70%)
  Dropped old  :    4470 | Newly added: 4380
Unique sampling-key cohort (10000 distinct keys):
  Old kept keys: 1001 | New kept keys: 983 | Overlap: 107
  Continuity   : 10.69% retained | Churn: 89.31% replaced | Jaccard: 5.70%
Trace-log correlation risk (if traces stay on old_seed=0):
  Old-kept trace logs lost under new config : 89.31%
  New-kept logs orphaned from old traces    : 89.11%

# Audit B (mode: hash_seed -> mode: equalizing)
Record-level retention:
  Old retained :    5005 / 50000 (10.01%)
  New retained :    5025 / 50000 (10.05%)  [relative delta: +0.40%]
  Overlap both :     490 (0.98% of total, Jaccard=5.14%)
Trace-log correlation risk (if traces stay on old_seed=0):
  Old-kept trace logs lost under new config : 90.21%
  New-kept logs orphaned from old traces    : 90.25%
```

### Pre-Rollout Cohort Audit Guardrails

Use these six metrics to gate any `hash_seed` or mode change in CI before promoting to staging or production:

| Audit Metric | Formula / Meaning | Safe Threshold (High-Cardinality `TraceID`) | Safe Threshold (Low-Cardinality Entity Key) | Root Cause When Violated |
| --- | --- | --- | --- | --- |
| **Relative Volume Drift** | `(New - Old) / Old` | Within `+-5%` | Within `+-15%` (or pre-approved budget delta) | Zipf whale flip or FNV-1a streak clustering |
| **Key Continuity** | `|Old ∩ New| / |Old|` | Expected `~p` (informational; confirms independent seed) | High only for `sampling_priority`-pinned cohorts | Alert dashboards relying on entity continuity will snap |
| **Top-Mover Cohort Flip** | Any entity with `OLD > 0, NEW = 0` or `0 -> KEPT` | `0` services dropped to zero | Zero critical/canary/SLA tenants flipped to `0` | Missing `sampling_priority = 100` protection |
| **Trace-Log Parity Loss** | `1 - (TracedBoth / TracedOld)` | **Must be mitigated by atomic traces+logs cutover** | N/A (`attribute_source: record` already decouples traces) | Updating logs seed without matching traces seed |
| **Missing Randomness Delta** | `NewMissing - OldMissing` | Must be `0` | Must be `0` | Switching to `equalizing`/`proportional` when traceless logs exist |
| **Key-Count Skew vs `p`** | `|KeptKeys / TotalKeys - p|` | Within `+-1%` | Within `+-3%` after `SHA256` pre-hash | Sequential key strings hitting FNV-1a low-14-bit clumps |

## Step 2: Run a Live Shadow Comparison Pipeline in OTel Collector `v0.166.0`

Offline replay catches whale flips and FNV-1a skew fast, but a 10-minute file capture can miss diurnal batch jobs, regional tenants, or weekend traffic spikes. Before flipping production `hash_seed`, run a **24-hour live shadow comparison** inside your OpenTelemetry Collector with zero duplicate log storage cost.

Because `probabilistic_sampler` declares `consumer.Capabilities{MutatesData: true}` (`logsprocessor.go`), attaching two pipelines (`logs/current` and `logs/candidate_audit`) to the same `otlp` receiver causes the Collector's [`fanoutconsumer`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/internal/fanoutconsumer/logs.go) to automatically deep-clone `plog.Logs` for the first mutating branch. Each branch evaluates a clean, unmodified copy of every incoming log batch - avoiding the `ErrRandomnessInUse` drop that occurs when chaining in series.

```mermaid
flowchart LR
    APP["Services (OTLP Logs)"] --> RCV["otlp receiver"]
    RCV -->|"fanoutconsumer deep-clones plog.Logs"| CUR["logs/current: probabilistic_sampler (old hash_seed=0)"]
    RCV -->|"independent copy"| CAND["logs/candidate_audit: probabilistic_sampler (new hash_seed=20261207)"]

    CUR -->|"forward/prod_export"| PROD["batch + otlp_http/oneuptime (Production Logs, untagged)"]
    CUR -->|"forward/current_audit"| T1["transform/tag_current (audit.seed_branch=current)"]
    CAND --> T2["transform/tag_candidate (audit.seed_branch=candidate)"]

    T1 --> CNT["count/seed_audit connector (Delta Sum)"]
    T1 --> NOP1["nop exporter"]
    T2 --> CNT
    T2 --> NOP2["nop exporter (0 duplicate log storage cost)"]

    CNT --> DTC["delta_to_cumulative processor (Cumulative Sum)"]
    DTC --> MET["otlp_http/oneuptime (Shadow Cohort Metrics)"]
```

### Verified `v0.166.0` Shadow Comparison Collector Config

Every component name (`otlp`, `probabilistic_sampler`, `transform`, `forward`, `count`, `delta_to_cumulative`, `batch`, `otlp_http`, `nop`), OTTL statement, and attribute key below matches `opentelemetry-collector-contrib v0.166.0` (and every processor/connector configuration was validated directly against `v0.166.0` factories):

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
    spike_limit_mib: 256

  probabilistic_sampler/current:
    mode: hash_seed
    sampling_percentage: 10
    hash_seed: 0
    attribute_source: record
    from_attribute: tenant.id
    sampling_priority: sampling.priority
    fail_closed: true

  probabilistic_sampler/candidate:
    mode: hash_seed
    sampling_percentage: 10
    hash_seed: 20261207
    attribute_source: record
    from_attribute: tenant.id
    sampling_priority: sampling.priority
    fail_closed: true

  transform/tag_current:
    error_mode: ignore
    log_statements:
      - set(log.attributes["audit.seed_branch"], "current")

  transform/tag_candidate:
    error_mode: ignore
    log_statements:
      - set(log.attributes["audit.seed_branch"], "candidate")

  # count connector emits monotonic Delta Sum metrics; convert to Cumulative
  # for Prometheus scraping and PromQL rate()/increase() queries
  delta_to_cumulative:
    max_stale: 10m
    max_streams: 10000

  batch:
    send_batch_size: 1024
    timeout: 2s

connectors:
  forward/prod_export: {}
  forward/current_audit: {}

  count/seed_audit:
    logs:
      log.sampler.shadow.kept:
        description: Retained log records per shadow hash_seed branch and cohort tier
        attributes:
          # Always set default_value: count skips records missing any listed key
          - key: audit.seed_branch
            default_value: unknown
          - key: tenant.tier
            default_value: unknown
          - key: service.name
            default_value: unknown

exporters:
  otlp_http/oneuptime:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: "${env:ONEUPTIME_INGESTION_TOKEN}"
  nop: {}

service:
  telemetry:
    metrics:
      level: normal
  pipelines:
    logs/current:
      receivers: [otlp]
      processors:
        - memory_limiter
        - probabilistic_sampler/current
      exporters: [forward/prod_export, forward/current_audit]

    logs/prod_export:
      receivers: [forward/prod_export]
      processors: [batch]
      exporters: [otlp_http/oneuptime]

    logs/current_audit:
      receivers: [forward/current_audit]
      processors: [transform/tag_current]
      exporters: [count/seed_audit, nop]

    logs/candidate_audit:
      receivers: [otlp]
      processors:
        - memory_limiter
        - probabilistic_sampler/candidate
        - transform/tag_candidate
      exporters: [count/seed_audit, nop]

    metrics/seed_audit:
      receivers: [count/seed_audit]
      processors:
        - delta_to_cumulative
        - batch
      exporters: [otlp_http/oneuptime]
```

Three operational notes on this `v0.166.0` configuration:

1. **Keep cardinality bounded in `count/seed_audit`.** Dimension `log.sampler.shadow.kept` by low-cardinality cohort buckets such as `tenant.tier`, `service.name`, or a pre-tagged `tenant.cohort_bucket` (top-20 whale names + `"long_tail"`), never raw `trace_id` or unbounded `user.id`, so `delta_to_cumulative` stays well under `max_streams: 10000`.
2. **Always specify `default_value` on every `count` attribute.** In [`connector/countconnector/counter.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/countconnector/counter.go), `count` silently skips incrementing a metric for any log record missing a listed attribute unless `default_value` is set.
3. **Remember `v0.166.0` internal Prometheus metric names and default labels.** In [`otelconftelemetry/factory.go`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/factory.go), the built-in Prometheus reader defaults to `without_type_suffix: true`, `without_units: true`, and `without_scope_info: true`, and the `telemetry.newPipelineTelemetry` feature gate is still `alpha` (disabled by default). As a result, the internal sampler counter is named `otelcol_processor_probabilistic_sampler_count_logs_sampled` (no `_total` suffix) and exposes `policy` and `sampled` labels without per-component scope labels unless you explicitly enable `+telemetry.newPipelineTelemetry` and set `without_scope_info: false`.

### PromQL Queries to Compare Live Shadow Branches

Run these queries in [OneUptime PromQL](https://oneuptime.com/docs/en/telemetry/promql) (or Prometheus; OneUptime accepts both `log_sampler_shadow_kept` and `log_sampler_shadow_kept_total`, while standalone Prometheus OTLP ingestion with default suffixing appends `_total`) over a 24-hour shadow window:

```promql
# 1. Overall volume ratio: candidate vs current (target: 0.90 to 1.10; skips idle windows)
sum(rate(log_sampler_shadow_kept{audit_seed_branch="candidate"}[15m]))
/
(sum(rate(log_sampler_shadow_kept{audit_seed_branch="current"}[15m])) > 0)

# 2a. Per-tier and per-service drift, including KEPT -> 0 drops (-1.0 = 100% lost)
(
  (
    sum by (service_name, tenant_tier) (rate(log_sampler_shadow_kept{audit_seed_branch="candidate"}[15m]))
    or
    0 * sum by (service_name, tenant_tier) (rate(log_sampler_shadow_kept{audit_seed_branch="current"}[15m]))
  )
  -
  sum by (service_name, tenant_tier) (rate(log_sampler_shadow_kept{audit_seed_branch="current"}[15m]))
)
/
(sum by (service_name, tenant_tier) (rate(log_sampler_shadow_kept{audit_seed_branch="current"}[15m])) > 0)

# 2b. Newly appearing cohorts (0 -> KEPT under candidate that had no current series)
sum by (service_name, tenant_tier) (rate(log_sampler_shadow_kept{audit_seed_branch="candidate"}[15m])) > 0
unless
(sum by (service_name, tenant_tier) (rate(log_sampler_shadow_kept{audit_seed_branch="current"}[15m])) > 0)

# 3. Verify no unexpected missing_randomness drops across the Collector's samplers
# (v0.166.0 internal telemetry: without_type_suffix=true & without_scope_info=true by default)
sum by (policy, sampled) (
  rate(otelcol_processor_probabilistic_sampler_count_logs_sampled[5m])
)
```

Splitting `logs/current` through `forward/prod_export` and `forward/current_audit` guarantees that production logs exported to OneUptime stay cleanly batched and never pick up the temporary `audit.seed_branch` attribute, while both shadow branches feed identical metric dimensions into `count/seed_audit`.

## Step 3: Fix Cohort Instability and Cut Over Atomically

Once your offline `seeddiff` audit and 24-hour live shadow run show where the cohort moves, follow this decision flow before promoting the new `hash_seed`:

```mermaid
flowchart TD
    START["Need to change hash_seed or sampler mode"] --> OFFLINE["Run seeddiff on raw OTLP JSONL capture"]
    OFFLINE --> Q1{"Whale or canary cohort flips to 0?"}
    Q1 -->|"Yes"| FIX1["Pin critical cohorts + ERROR logs with sampling.priority = 100"]
    Q1 -->|"No"| Q2{"Sequential key clustering (kept keys far from p)?"}
    FIX1 --> Q2
    Q2 -->|"Yes"| FIX2["Pre-hash key in transform with SHA256 before sampler"]
    Q2 -->|"No"| SHADOW["Run 24h parallel shadow pipeline (current vs candidate)"]
    FIX2 --> SHADOW
    SHADOW --> Q3{"Shadow drift within budget and 0 missing_randomness regression?"}
    Q3 -->|"No"| TUNE["Pick alternate seed or widen sampling_priority rules"]
    TUNE --> OFFLINE
    Q3 -->|"Yes"| Q4{"Logs correlated with head-sampled traces on TraceID?"}
    Q4 -->|"Yes"| ATOMIC["Roll out matching hash_seed to traces + logs in one atomic deploy"]
    Q4 -->|"No"| ROLL["Roll out logs config across all Collector replicas simultaneously"]
    ATOMIC --> VERIFY["Verify volume, canaries, and trace-log links in OneUptime"]
    ROLL --> VERIFY
```

### Fix 1: Shield Critical Cohorts and Errors from Seed Churn

Never leave enterprise SLA customers, canary tenants, or `ERROR`/`FATAL` logs inside the `hash_seed` lottery. Assign a numeric `sampling.priority` integer (`100`) in a `transform` processor **before** `probabilistic_sampler`, and optionally pre-hash sequential keys with `SHA256` to remove FNV-1a low-14-bit streak clustering (both OTTL statements verified on `transformprocessor@v0.166.0`):

```yaml
processors:
  transform/prepare_sampling_key:
    error_mode: ignore
    log_statements:
      # Break FNV-1a low-14-bit clustering on sequential IDs (tenant-001, pod-01)
      - set(log.attributes["sampling.key"], SHA256(log.attributes["tenant.id"])) where log.attributes["tenant.id"] != nil and log.attributes["tenant.id"] != ""
      # Guarantee 100% retention for enterprise/canary cohorts and ERROR+ logs
      # Must be numeric int or double in (0, 100]; string "100" is ignored in v0.166.0
      - set(log.attributes["sampling.priority"], 100) where log.attributes["tenant.tier"] == "enterprise" or log.severity_number >= SEVERITY_NUMBER_ERROR

  probabilistic_sampler/logs:
    mode: hash_seed
    sampling_percentage: 10
    hash_seed: 20261207
    attribute_source: record
    from_attribute: sampling.key
    sampling_priority: sampling.priority
    fail_closed: true
```

Remember that introducing `SHA256(tenant.id)` as `from_attribute: sampling.key` is itself a cohort transition - run `seeddiff` before deploying it, and treat it as a one-time cleanup paired with your `hash_seed` pinning so you never have to reshuffle cohorts a second time.

### Fix 2: Cut Over Traces, Logs, and Replicas Atomically

When `attribute_source: traceID` keeps logs aligned with head-sampled traces:

- **Update traces and logs in the same Collector config revision.** Both `probabilistic_sampler` instances must carry the exact same `mode` and `hash_seed` (or migrate both together to `mode: equalizing`).
- **Minimize split-brain during rollout.** Pin the seed in version-controlled config with a ConfigMap content hash annotation, shorten `maxSurge` / `maxUnavailable` rollover time (or perform a blue/green switch behind your OTLP load balancer) so old-seed and new-seed pods coexist for seconds rather than tens of minutes.
- **For multi-tier pipelines, never chain a second `hash_seed`.** Keep Tier 1 on `hash_seed` (writing `sampling.randomness` and `sampling.threshold`) and configure Tier 2 with `mode: equalizing` or `mode: proportional`, preserving both attributes across every intermediate `transform` and `redaction` step.

### Fix 3: Verify End-to-End Continuity in OneUptime

After cutting over your Collector pipelines exporting to [OneUptime over OTLP](https://oneuptime.com/docs/en/telemetry/open-telemetry) (`https://oneuptime.com/otlp` with `x-oneuptime-token`), run four post-cutover checks within the first 15 minutes:

1. **Ingest volume parity:** Compare live post-cutover log ingest against your shadow prediction in [OneUptime PromQL](https://oneuptime.com/docs/en/telemetry/promql) and verify you stay well inside your project's [Ingestion Budgets](https://oneuptime.com/docs/en/telemetry/ingestion-budgets).
2. **Protected cohort survival:** Open [OneUptime Logs Explorer](https://oneuptime.com/docs/en/telemetry/logs-explorer) and confirm that every `sampling.priority = 100` enterprise/canary cohort and `ERROR` stream continues arriving without a gap across the rollout timestamp, backed by a [Logs Monitor](https://oneuptime.com/docs/en/monitor/logs-monitor) alerting on unexpected cohort drop-offs.
3. **Zero `missing_randomness` spike:** Inspect `otelcol_processor_probabilistic_sampler_count_logs_sampled{policy="missing_randomness",sampled="false"}` to verify no fallback key or `equalizing` migration regression started dropping traceless logs.
4. **Trace-to-log click-through:** Open 10 newly sampled traces generated *after* the rollout timestamp and verify their correlated log records appear cleanly for the same `trace_id` (confirming traces and logs cut over onto the same seed together).

## Summary

- **`sampling_percentage` stays flat while your cohort turns over:** Changing `hash_seed` in the alpha `probabilistic_sampler` logs processor retains only `p^2` overlap (`1%` at `10%` sampling), replacing `1 - p` (`90%`) of retained keys immediately.
- **Know which modes actually read `hash_seed`:** Only `mode: hash_seed` (or unset `mode`) reads `hash_seed` and `from_attribute`; `equalizing` and `proportional` silently ignore both and hash the lower 56 bits of W3C `TraceID`, so migrating modes causes the exact same cohort reshuffle.
- **Watch for FNV-1a low-14-bit clustering on sequential keys:** Because `v0.166.0` masks the lowest 14 bits of 32-bit FNV-1a without finalizer mixing, sequential keys (`tenant-001`, `pod-01`) pass or fail in streaks (`2.5%` to `22.5%` key retention at `10%`). Pre-hash sequential entity keys with OTTL `SHA256(...)` and pin critical cohorts with `sampling.priority = 100`.
- **Audit offline first, then shadow in parallel:** Capture raw OTLP JSONL logs with the `file` exporter, gate PRs with the bit-exact `seeddiff` Go CLI, and run a zero-storage-cost parallel fan-out shadow pipeline (`count` + `delta_to_cumulative` + `nop`) rather than chaining `hash_seed` samplers in series (which fails closed via `ErrRandomnessInUse`).
- **Cut over atomically:** Update traces, logs, and all Collector replicas in one coordinated revision, then verify ingest volume, canary survival, and trace-log parity in OneUptime.

### References

- [OpenTelemetry Collector Contrib `v0.166.0`: `probabilisticsamplerprocessor` README](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/README.md)
- [OpenTelemetry Collector Contrib `v0.166.0`: `fnvhasher.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/fnvhasher.go) and [`sampler_mode.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/sampler_mode.go)
- [OpenTelemetry Collector Contrib `v0.166.0`: `logsprocessor.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/logsprocessor.go) and [`metadata.yaml`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/metadata.yaml)
- [OpenTelemetry Collector Contrib Discussion #45857: Sample logs based on `trace_id` sampled using tail-based sampling](https://github.com/open-telemetry/opentelemetry-collector-contrib/discussions/45857)
- [OpenTelemetry Collector `v0.166.0`: `fanoutconsumer/logs.go`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/internal/fanoutconsumer/logs.go) and [`otelconftelemetry/factory.go`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/factory.go)
- [OpenTelemetry Collector Contrib `v0.166.0`: `countconnector`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/countconnector/README.md) and [`deltatocumulativeprocessor`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/deltatocumulativeprocessor/README.md)
- [OneUptime OpenTelemetry Documentation](https://oneuptime.com/docs/en/telemetry/open-telemetry), [Logs Explorer](https://oneuptime.com/docs/en/telemetry/logs-explorer), and [PromQL Reference](https://oneuptime.com/docs/en/telemetry/promql)
