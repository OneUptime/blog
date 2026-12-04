# How to Choose initial_value for OTel Counters During Application Scale-Up

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, Telemetry, Kubernetes, Observability

Description: Learn how OpenTelemetry Collector cumulative_to_delta initial_value modes (auto, keep, drop) handle HPA scale-ups, restarts, missing start times, and staleness.

When Kubernetes Horizontal Pod Autoscaler (HPA) spins up new replicas during a traffic spike, teams converting cumulative counters to delta temporality in the OpenTelemetry Collector usually hit one of two failure modes:

1. **Missing scale-up telemetry:** New Pods boot, serve hundreds of requests during their first scrape or export window (or exit after a single export in a Kubernetes Job), and those counts vanish completely from dashboards and SLO burn alerts.
2. **Catastrophic phantom spikes:** Switching the processor to keep initial values fixes the scale-up blind spot, right up until the next Collector rolling update or Pod reschedule. Every long-running application Pod suddenly dumps its lifetime cumulative total (for example, `5,000,000` requests) as a single 15-second delta spike, firing false-positive alerts across every service.

This exact tension between application scale-up lifecycles and Collector restart lifecycles led to [opentelemetry-collector-contrib issue #20770](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/20770) and [PR #21905](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/21905), which introduced the `initial_value` setting (`auto`, `keep`, and `drop`) on the `cumulative_to_delta` processor after [PR #18224](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/18224) initially forced an unconditional first-point drop.

Every behavior, configuration snippet, and edge case in this guide is verified directly against pinned [`opentelemetry-collector-contrib v0.166.0`](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.166.0/processor/cumulativetodeltaprocessor) source code and live-tested against `otel/opentelemetry-collector-contrib:0.166.0` in Docker.

## Why Application Scale-Ups Break Cumulative-to-Delta Conversion

A cumulative monotonic counter records total events since the counter started (`[StartTimestamp, Timestamp]`). A delta counter records only the events that occurred since the previous observation (`[PrevTimestamp, Timestamp]`).

Converting cumulative to delta inside an out-of-process Collector requires an in-memory map of the previous value for every metric stream. Whenever a datapoint arrives for a stream that is **not** currently in that map, the Collector faces an ambiguity:

- **Case 1 (Fresh HPA scale-up):** A brand-new Pod booted 15 seconds ago, started its counter at `0`, served `120` requests, and exported `120`. The true delta for this interval is `+120`.
- **Case 2 (Collector restart or rebalance):** The Collector Pod just restarted in front of a 6-hour-old application Pod whose counter is already at `5,000,000`. The true delta over the last 15 seconds might be `+40`, **not** `+5,000,000`.
- **Case 3 (Staleness eviction):** A low-traffic counter on an existing Pod stopped incrementing longer than `max_staleness`, got evicted from the Collector's in-memory state map, and later incremented from `1,000` to `1,005`. The true delta is `+5`, **not** `+1,005`.

The sequence diagram below shows how the three `initial_value` modes diverge across Case 1 (HPA scale-up) and Case 2 (Collector restart):

```mermaid
sequenceDiagram
    participant HPA as Fresh HPA Pod (Start > Collector Boot)
    participant Old as Long-Running Pod (Start = Boot - 6h)
    participant C2D as Collector cumulative_to_delta
    participant Out as Delta Backend

    Note over C2D: Collector starts at T_boot

    rect rgb(235, 245, 255)
        Note over HPA,Out: Scenario A - Fresh HPA Scale-Up Pod
        HPA->>C2D: Point 1: cumulative=120, Start=T_boot+1s
        C2D-->>Out: auto emits Delta +120 | keep emits Delta +120 | drop DROPS point
        HPA->>C2D: Point 2: cumulative=155, Start=T_boot+1s
        C2D-->>Out: auto emits Delta +35 | keep emits Delta +35 | drop emits Delta +35
    end

    rect rgb(255, 240, 235)
        Note over Old,Out: Scenario B - Collector Restart in Front of Existing Pod
        Old->>C2D: Point 1: cumulative=5000000, Start=T_boot-6h
        C2D-->>Out: auto DROPS point | keep emits FAKE +5000000 SPIKE | drop DROPS point
        Old->>C2D: Point 2: cumulative=5000040, Start=T_boot-6h
        C2D-->>Out: auto emits Delta +40 | keep emits Delta +40 | drop emits Delta +40
    end
```

## Exact initial_value Decision Logic in v0.166.0 Source Code

Before choosing a mode, check the component naming and defaults in `opentelemetry-collector-contrib v0.166.0`:

- **Canonical processor name:** `cumulative_to_delta` (`processor/cumulativetodeltaprocessor/metadata.yaml`, line 2). The older `cumulativetodelta` name is a deprecated alias (`metadata.yaml`, line 3) that logs `"cumulativetodelta" alias is deprecated; use "cumulative_to_delta" instead` at startup.
- **Default `initial_value`:** `auto` (Go zero-value `InitialValueAuto = iota` in `internal/tracking/tracker.go`, line 40).
- **Default `max_staleness`:** `1h` (`factory.go`, line 35: `MaxStaleness: 1 * time.Hour`). Setting `0s` disables eviction and retains stream state indefinitely.

When the processor starts, `NewMetricTracker` snapshots the Collector's wall-clock startup timestamp (`internal/tracking/tracker.go`, lines 90-101):

```go
func NewMetricTracker(ctx context.Context, logger *zap.Logger, maxStaleness time.Duration, initialValue InitialValue) *MetricTracker {
	t := &MetricTracker{
		logger:       logger,
		maxStaleness: maxStaleness,
		initialValue: initialValue,
		startTime:    pcommon.NewTimestampFromTime(time.Now()),
	}
	if maxStaleness > 0 {
		go t.sweeper(ctx, t.removeStale)
	}
	return t
}
```

For each incoming datapoint, the processor builds a hashable `MetricIdentity` that includes resource attributes, scope metadata, metric name, unit, monotonicity, datapoint attributes, **and `StartTimestamp`** (`internal/tracking/identity.go`, line 70). Then `Convert()` calls `t.states.LoadOrStore(hashableID, &state{prevPoint: metricPoint})`.

When `!ok` (first time this stream identity is seen in memory), `internal/tracking/tracker.go` lines 170-183 execute the exact `initial_value` branch:

```go
		switch t.initialValue {
		case InitialValueAuto:
			if metricID.StartTimestamp < t.startTime || metricPoint.ObservedTimestamp == metricID.StartTimestamp {
				reason = ReasonInitial
				return out, valid, reason
			}
			out.StartTimestamp = metricID.StartTimestamp
			valid = true
		case InitialValueKeep:
			valid = true
		case InitialValueDrop:
			reason = ReasonInitial
		}
		return out, valid, reason
```

Reading those 15 lines reveals three critical implementation details that documentation summaries routinely gloss over:

1. **How `auto` handles missing start times and True Reset Points:** Because `t.startTime` is a positive Unix nanosecond timestamp, an unset `StartTimestamp` (`0`) automatically fails `metricID.StartTimestamp < t.startTime` and is dropped. Likewise, a True Reset Point (`StartTimestamp == Timestamp`, which the [OpenTelemetry Metrics Data Model](https://opentelemetry.io/docs/specs/otel/metrics/data-model/) defines as a reset at an unknown start time) triggers `metricPoint.ObservedTimestamp == metricID.StartTimestamp` and is dropped.
2. **The `keep` zero-`StartTimestamp` quirk:** Notice that `case InitialValueKeep:` sets `valid = true` without assigning `out.StartTimestamp = metricID.StartTimestamp`. Back in `processor.go` line 282, the processor runs `dp.SetStartTimestamp(delta.StartTimestamp)`, which **overwrites the first emitted delta point's `StartTimestamp` to `0` (`1970-01-01 00:00:00 +0000 UTC`)**. Downstream backends that require a non-zero delta interval (`Timestamp - StartTimestamp > 0`) can reject or mis-bucket that first point.
3. **Why `StartTimestamp` in `MetricIdentity` helps StatefulSet restarts:** Because `StartTimestamp` is part of the stream key (`identity.go`, line 70), if a Pod restarts with the exact same `k8s.pod.name` (such as StatefulSet Pod `checkout-0`) and reports a new `StartTimestamp >= t.startTime`, `LoadOrStore` treats it as a new identity and `auto` emits its first post-restart value cleanly instead of treating the counter drop as a reset.

The flowchart below maps every branch of `MetricTracker.Convert()` on an unseen stream:

```mermaid
flowchart TD
    A["Incoming cumulative datapoint (Sum, Histogram, or ExpHistogram)"] --> B{"Stream hashableID in t.states? (includes StartTimestamp)"}
    B -- "Yes (known stream)" --> C["Compute delta = current - prevPoint"]
    C --> D{"Value decreased (reset)?"}
    D -- "Yes" --> E["Drop point (reason = reset) and update baseline"]
    D -- "No" --> F["Emit Delta with StartTimestamp = prevPoint.ObservedTimestamp"]

    B -- "No (first observation or evicted)" --> G["Store prevPoint in t.states and increment streams_tracked"]
    G --> H{"Check initial_value"}
    H -- "drop" --> I["Drop point (reason = initial)"]
    H -- "keep" --> J["Emit full cumulative value as Delta (StartTimestamp = 0)"]
    H -- "auto" --> K{"StartTimestamp < collector.startTime OR StartTimestamp == Timestamp?"}
    K -- "Yes" --> L["Drop point (reason = initial)"]
    K -- "No" --> M["Emit full cumulative value as Delta (StartTimestamp preserved)"]
```

### What About Histograms, Exponential Histograms, and UpDownCounters?

In `processor/cumulativetodeltaprocessor/processor.go` (lines 131-202), metric types behave as follows:

- **Monotonic Cumulative `Sum` (`isMonotonic: true`):** Converted to `Delta` and governed by `initial_value`.
- **Non-Monotonic Cumulative `Sum` (`UpDownCounter`, `isMonotonic: false`):** Explicitly skipped (`if !ms.IsMonotonic() { return false }`, lines 139-141) and forwarded untouched as `Cumulative`.
- **Cumulative `Histogram` and `ExponentialHistogram`:** Converted to `Delta` through the exact same `initial_value` branch in `tracker.go` (lines 158-183). Because min/max cannot be derived by subtracting two cumulative snapshots, `dp.RemoveMin()` and `dp.RemoveMax()` strip min/max fields on converted points (`processor.go`, lines 329-330 and 393-394).
- **Already-`Delta` metrics, `Gauge`, and `Summary`:** Forwarded unchanged.

### Comparing the Three initial_value Modes

| Dimension | `auto` (default) | `keep` | `drop` |
| --- | --- | --- | --- |
| Fresh HPA Pod with valid `StartTimestamp > Collector boot` | **Emits first delta** (no scale-up loss) | **Emits first delta** (but rewrites `StartTimestamp` to `0`) | **Drops first point** (loses entire first interval) |
| Short-lived Kubernetes Job / CrashLoop Pod (1 export only) | **Emits full count** (if `StartTimestamp >= boot`) | **Emits full count** (`StartTimestamp = 0`) | **100% data loss** (never emits) |
| Collector restart in front of 6-hour-old Pod | **Drops first point safely** (`StartTimestamp < boot`) | **Emits fake `+5,000,000` spike** | **Drops first point safely** |
| Prometheus target without `_created` (`StartTimestamp == 0`) | **Drops first point** (`0 < boot`) | **Emits full count** (risks spikes on restart) | **Drops first point** |
| Low-traffic counter evicted by `max_staleness` on post-boot HPA Pod | **Double-counts cumulative total** (`StartTimestamp` still `>= boot`) | **Double-counts cumulative total** | **Drops point safely** (loses only the idle-gap increment) |
| Recommended Collector topology | Gateway / DaemonSet with OTLP SDKs or OpenMetrics `_created` | Pod-scoped sidecar ONLY (`max_staleness: 0s`) | High-churn gateways with untrusted clocks or aggressive `max_staleness` |

## Live Verification on otel/opentelemetry-collector-contrib:0.166.0

To confirm every edge case empirically rather than relying on documentation alone, we ran three live `otel/opentelemetry-collector-contrib:0.166.0` containers (`initial_value: auto`, `keep`, and `drop`, each with `max_staleness: 3s`, `debug` exporter at `verbosity: detailed`, and internal Prometheus telemetry at `level: detailed`) and sent real OTLP/HTTP cumulative metric payloads across five Kubernetes production scenarios:

- **Scenario A (Fresh HPA Pod):** `StartTimestamp = T_boot + 1s`; Point 1 `120`, Point 2 `155`.
- **Scenario A2 (Short-lived Job):** `StartTimestamp = T_boot + 1s`; single export `42`, then exits.
- **Scenario B (Collector restart / long-running Pod):** `StartTimestamp = T_boot - 6h`; Point 1 `5,000,000`, Point 2 `5,000,040`.
- **Scenario C1 (Prometheus text 0.0.4, `StartTimestamp = 0`):** Point 1 `120`, Point 2 `155`.
- **Scenario D1 (Idle eviction, pre-boot Pod):** `StartTimestamp = T_boot - 6h`; Point 1 `1,000`, wait `7.5s` (`> 2 * max_staleness`), Point 2 `1,005`.
- **Scenario D2 (Idle eviction, post-boot HPA Pod):** `StartTimestamp = T_boot + 0.1s`; Point 1 `1,000`, wait `7.5s`, Point 2 `1,005`.
- **Scenario E (Non-monotonic `UpDownCounter` and `Histogram`):** Fresh HPA Pod sends `UpDownCounter = 14` and `Histogram` (`count=10, sum=2.5` then `count=14, sum=3.7`).

### Empirical Results Matrix (v0.166.0 Live Output)

| Scenario | Input Cumulative Points | `initial_value: auto` Output | `initial_value: keep` Output | `initial_value: drop` Output |
| --- | --- | --- | --- | --- |
| **A: Fresh HPA Pod** | `120` -> `155` | `Delta 120` (Start preserved), `Delta 35` | `Delta 120` (`Start=0`), `Delta 35` | *(dropped)*, `Delta 35` |
| **A2: Short-lived Job** | `42` (single point) | `Delta 42` (Start preserved) | `Delta 42` (`Start=0`) | *(dropped - 100% lost)* |
| **B: Collector Restart (6h Pod)** | `5,000,000` -> `5,000,040` | *(dropped)*, `Delta 40` | **`Delta 5,000,000` SPIKE**, `Delta 40` | *(dropped)*, `Delta 40` |
| **C1: Missing `StartTimestamp` (`0`)** | `120` -> `155` | *(dropped)*, `Delta 35` | `Delta 120` (`Start=0`), `Delta 35` | *(dropped)*, `Delta 35` |
| **D1: Stale Eviction (Pre-Boot Pod)** | `1,000` -> *(evicted)* -> `1,005` | *(dropped)*, *(dropped)* | **`Delta 1,000`**, **`Delta 1,005`** | *(dropped)*, *(dropped)* |
| **D2: Stale Eviction (Post-Boot HPA Pod)** | `1,000` -> *(evicted)* -> `1,005` | **`Delta 1,000`**, **`Delta 1,005` DOUBLE-COUNT** | **`Delta 1,000`**, **`Delta 1,005`** | *(dropped)*, *(dropped)* |
| **E: `UpDownCounter` (`isMonotonic=false`)** | `14` | `Cumulative 14` (untouched) | `Cumulative 14` (untouched) | `Cumulative 14` (untouched) |
| **E: Cumulative `Histogram`** | `cnt=10/sum=2.5` -> `cnt=14/sum=3.7` | `Delta cnt=10/sum=2.5`, `Delta cnt=4/sum=1.2` | `Delta cnt=10/sum=2.5` (`Start=0`), `Delta cnt=4/sum=1.2` | *(dropped)*, `Delta cnt=4/sum=1.2` |

Look directly at the `debug` exporter output from `otelcol-contrib:0.166.0` comparing Point 1 of Scenario A under `auto` vs `keep`:

```text
# MODE: auto (StartTimestamp preserved from the HPA Pod)
Metric #0 -> Name: scen_a_hpa_requests | DataType: Sum | IsMonotonic: true | AggregationTemporality: Delta
StartTimestamp: 2026-12-04 21:18:32.843283968 +0000 UTC
Timestamp:      2026-12-04 21:18:47.843283968 +0000 UTC
Value: 120

# MODE: keep (tracker.go:178-179 leaves out.StartTimestamp at 0)
Metric #0 -> Name: scen_a_hpa_requests | DataType: Sum | IsMonotonic: true | AggregationTemporality: Delta
StartTimestamp: 1970-01-01 00:00:00 +0000 UTC
Timestamp:      2026-12-04 21:18:47.843283968 +0000 UTC
Value: 120
```

And the Collector's own `:8888/metrics` endpoint (enabled via `service.telemetry.metrics.level: detailed`) reports exact drop reasons per metric type:

```text
# MODE: auto
otelcol_cumulativetodelta_datapoints{metric_type="histogram"} 2
otelcol_cumulativetodelta_datapoints{metric_type="sum"} 7
otelcol_cumulativetodelta_datapoints_dropped{metric_type="sum",reason="initial"} 4
otelcol_cumulativetodelta_streams_tracked 7

# MODE: drop
otelcol_cumulativetodelta_datapoints{metric_type="histogram"} 1
otelcol_cumulativetodelta_datapoints{metric_type="sum"} 3
otelcol_cumulativetodelta_datapoints_dropped{metric_type="histogram",reason="initial"} 1
otelcol_cumulativetodelta_datapoints_dropped{metric_type="sum",reason="initial"} 8
otelcol_cumulativetodelta_streams_tracked 7
```

### The Hidden max_staleness Eviction Double-Count Trap (Scenario D2)

Scenario D2 uncovered a subtle production trap that catches teams running `initial_value: auto`:

1. Suppose your Collector boots at `10:00`, with the default `max_staleness: 1h`.
2. HPA scales up a new Pod at `10:15` (`StartTimestamp = 10:15`). An error counter (`http.server.errors{status="503"}`) hits `1,000` during a brief dependency hiccup and `auto` accurately emits `+1,000`.
3. The incident clears. That 503 stream goes silent for 90 minutes. Because `sweeper()` (`tracker.go`, lines 363-375) ticks every `max_staleness` and deletes any entry where `lastObserved < now - max_staleness`, the stream is evicted between `1h` and `2h` after its last observation.
4. At `12:30`, five more 503 errors occur and the Pod exports cumulative `1,005` with its unchanged `StartTimestamp = 10:15`.
5. `LoadOrStore` misses (`ok == false`), enters the `InitialValueAuto` branch, and checks `StartTimestamp (10:15) >= collector.startTime (10:00)` - **which is still true**. The processor emits **`+1,005` instead of `+5`**, double-counting the original `1,000` errors.

If you run `initial_value: auto` in a gateway Collector, set `max_staleness` longer than the longest expected idle period of sparse counters on live Pods (for example, `24h` when Pod churn keeps cardinality bounded), or switch to `drop` for low-frequency billing/error counters where double-counting is worse than losing a sparse increment.

Also watch out for a silent YAML duration trap we verified live on `v0.166.0`: writing a unitless integer like `max_staleness: 60` **passes `otelcol-contrib validate` with exit code 0**, because Go's `time.Duration` parses bare integers as **nanoseconds (`60ns`)**. In our live test sending 3 sequential counter updates 500ms apart under `initial_value: drop` and `max_staleness: 60`, every stream was evicted microseconds after creation:

```text
otelcol_cumulativetodelta_datapoints_dropped{metric_type="sum",reason="initial"} 3
otelcol_cumulativetodelta_streams_tracked 0
```

Always include an explicit Go duration unit (`1h`, `24h`, `0s`).

## Why StartTimestamp Reliability Decides Whether auto Works

Because `initial_value: auto` makes its keep-or-drop decision solely from `StartTimestamp` relative to `collector.startTime`, its accuracy depends completely on how upstream receivers populate `StartTimestamp`:

| Metric Source (v0.166.0) | How `StartTimestamp` Is Populated | Verified Source Behavior | Behavior Under `initial_value: auto` |
| --- | --- | --- | --- |
| **OpenTelemetry SDKs (OTLP/gRPC or OTLP/HTTP)** | Meter / instrument initialization time (`start_time_unix_nano`) | Populated accurately on every cumulative datapoint | **Works out of the box** (keeps new HPA Pods, drops pre-boot Pods) |
| **`kubeletstats` receiver** | Node, Pod, and Container `StartTime` from Kubelet `/stats/summary` | `internal/kubelet/accumulator.go` lines 70, 107, 140 (`WithStartTimeOverride`) | **Works out of the box** (keeps newly scaled Pods/containers, drops old ones) |
| **`hostmetrics` receiver** | OS host boot time (`host.BootTimeWithContext`) | `cpuscraper/cpu_scraper.go` line 56 | Drops first scrape on existing nodes (host booted before Collector) |
| **`prometheus` receiver (Prometheus Text `0.0.4`)** | Unset (`0`) | `internal/metricfamily.go` lines 459-463 (`createdSeconds == 0`) | **Drops first scrape of every new HPA Pod** unless enriched upstream |
| **`prometheus` receiver (OpenMetrics `1.0.0` with `_created`)** | Parsed from `<counter>_created` line | `internal/metricfamily.go` lines 575-578 (`isCreatedMetric`) | **Works out of the box** when `OpenMetricsText1.0.0` is negotiated |
| **`prometheus` receiver (PrometheusProto / OpenMetrics `2.0.0` `st@`)** | Populated only with feature gate enabled | Alpha gate `receiver.prometheusreceiver.EnableCreatedTimestampZeroIngestion` (plus `receiver.prometheus.EnableOpenMetrics2` for OpenMetrics `2.0.0`; both disabled by default) | Drops first scrape unless the required alpha gate(s) are enabled |

### Recovering First-Interval Scale-Up Metrics from Prometheus Targets

If your workloads expose `/metrics` for Prometheus scraping rather than pushing OTLP, you have two verified options in `v0.166.0` to stop `initial_value: auto` from dropping the first scrape of every newly scaled-up HPA Pod.

#### Option 1: Negotiate OpenMetrics 1.0 (`_created` Timestamps)

Many Prometheus client libraries (Python `prometheus_client`, Go `client_golang` with OpenMetrics enabled, Java Micrometer/Prometheus) emit `<counter>_created <unix_seconds>` lines when the scraper negotiates `OpenMetricsText1.0.0`.

In our live `prometheus` receiver test on `v0.166.0` scraping two identical endpoints on a newly booted Pod (first scrape `120`, second scrape `155`, third scrape `155`), OpenMetrics 1.0 populated `StartTimestamp` natively while Prometheus Text 0.0.4 left it at `0`:

```text
# OpenMetrics 1.0 target (exposes demo_om_requests_created > Collector boot)
SCRAPED & EMITTED demo_om_requests_total  | temp=Delta | val=120.000000 | start=2026-12-04 21:20:51.663000106 +0000 UTC
SCRAPED & EMITTED demo_om_requests_total  | temp=Delta | val=35.000000  | start=2026-12-04 21:20:52.049 +0000 UTC
SCRAPED & EMITTED demo_om_requests_total  | temp=Delta | val=0.000000   | start=2026-12-04 21:20:54.049 +0000 UTC

# Prometheus Text 0.0.4 target (no _created line -> StartTimestamp == 0)
# Scrape #1 (120) was DROPPED by cumulative_to_delta (initial_value: auto)
SCRAPED & EMITTED demo_p04_requests_total | temp=Delta | val=35.000000  | start=2026-12-04 21:20:52.478 +0000 UTC
SCRAPED & EMITTED demo_p04_requests_total | temp=Delta | val=0.000000   | start=2026-12-04 21:20:54.478 +0000 UTC
```

#### Option 2: Place `metric_start_time` Ahead of `cumulative_to_delta`

When targets expose plain Prometheus Text `0.0.4` without `_created` lines, place the [`metric_start_time` processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.166.0/processor/metricstarttimeprocessor) (canonical name in `v0.166.0`, replacing deprecated `metricstarttime`) directly ahead of `cumulative_to_delta`.

We live-tested all three `metric_start_time` strategies ahead of `cumulative_to_delta` (`initial_value: auto`) on `v0.166.0` with three workloads: a fresh HPA Pod (`120 -> 155 -> counter reset to 10`), a 6-hour-old Pod (`5,000,000 -> 5,000,040`), and a target missing `process_start_time_seconds` (`900 -> 925`):

- **`strategy: true_reset_point` (default):** Sets Point 1's `StartTimestamp = Timestamp`, so `auto` still drops the initial `120` and emits `+35` on Point 2. However, on a mid-stream counter reset (`155 -> 10`), `truereset/adjuster.go` sets the reset point's `StartTimestamp = Timestamp - 1ms`, creating a fresh `MetricIdentity` that `auto` **emits as `+10`** instead of dropping as `ReasonReset`.
- **`strategy: subtract_initial_point`:** Drops Point 1 (`120`) inside `metric_start_time` itself, subtracts `120` from Point 2 (`35`), and tags Point 2 with `StartTimestamp = T1`. `cumulative_to_delta` emits `+35` and `+10` on reset.
- **`strategy: start_time_metric`:** Reads the target's `process_start_time_seconds` gauge (hardcoded default in `internal/starttimemetric/adjuster.go`, line 24, parsed as Unix **seconds** via `timestampFromFloat64`, lines 167-171) and writes it to `StartTimestamp` on every counter in the scrape batch. In our live test:
  - Fresh HPA Pod (`process_start_time_seconds > Collector boot`): **emits `Delta 120` on scrape #1**, then `Delta 35`, then `Delta 10` on reset.
  - Long-running Pod (`process_start_time_seconds = T_boot - 6h`): **drops `5,000,000` safely**, emits `Delta 40`.
  - Target missing `process_start_time_seconds`: falls back to `approximateCollectorStartTime.Unix()` (`starttimemetric/adjuster.go`, lines 37-39 and 61, truncated to whole seconds before `cumulative_to_delta` initializes `t.startTime`), so `StartTimestamp < t.startTime` and `auto` **safely drops `900`** and emits `Delta 25` without spiking.

Important constraint: `metric_start_time` with `strategy: start_time_metric` **must run before any batching**, because `getStartTime()` scans a single incoming `pmetric.Metrics` batch and applies the first matched `process_start_time_seconds` value to all resources in that batch.

## Production Collector Configurations (Validated on v0.166.0)

Every configuration below passed `otel/opentelemetry-collector-contrib:0.166.0 validate` and started cleanly with zero deprecation warnings.

### 1. Gateway or DaemonSet Collector for OTLP SDK Workloads (`initial_value: auto`)

Use `initial_value: auto` whenever workloads push OTLP directly from OpenTelemetry SDKs (or `kubeletstats`). Because `cumulative_to_delta` is stateful, ensure each metric stream consistently hits the same Collector replica (via DaemonSet node-local collection or consistent stream routing; see our guides on [profiling CPU spikes in OTel Collector streamID routing](https://oneuptime.com/blog/post/2026-12-04-profile-cpu-spikes-otel-streamid-routing-metric-batches/view) and [diagnosing missing service.name in metric routing retry loops](https://oneuptime.com/blog/post/2026-12-04-diagnose-missing-service-name-otel-metric-routing-retry-loops/view)).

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
  cumulative_to_delta:
    initial_value: auto
    max_staleness: 24h
    include:
      metric_types:
        - sum
        - histogram
        - exponentialhistogram

exporters:
  otlp_http/delta_backend:
    endpoint: https://metrics.delta-backend.example.com/otlp
    sending_queue:
      batch:
        flush_timeout: 5s

service:
  telemetry:
    metrics:
      level: detailed
      readers:
        - pull:
            exporter:
              prometheus:
                host: 0.0.0.0
                port: 8888
  pipelines:
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, cumulative_to_delta]
      exporters: [otlp_http/delta_backend]
```

### 2. Pod-Scoped Sidecar Collector (`initial_value: keep`)

`initial_value: keep` is safe **only** when the Collector container shares a 1:1 lifecycle with the application container inside the same Kubernetes Pod, guaranteeing the Collector never restarts independently of the process emitting cumulative counters. Set `max_staleness: 0s` so an idle counter inside a long-lived Pod is never evicted and double-counted, and verify that your downstream backend accepts `StartTimestamp: 0` on the very first datapoint.

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:4318

processors:
  cumulative_to_delta:
    initial_value: keep
    # Retain state for the full lifetime of this co-located Pod so an idle
    # counter is never evicted and double-counted as a fresh first observation.
    max_staleness: 0s

exporters:
  otlp_http/delta_backend:
    endpoint: https://metrics.delta-backend.example.com/otlp

service:
  pipelines:
    metrics:
      receivers: [otlp]
      processors: [cumulative_to_delta]
      exporters: [otlp_http/delta_backend]
```

### 3. Prometheus Scraper Pipeline (`metric_start_time` + `cumulative_to_delta`)

For Prometheus-instrumented Kubernetes workloads scraped by a gateway or Target-Allocator Collector, prefer `OpenMetricsText1.0.0` in `scrape_protocols` and place `metric_start_time` (`strategy: start_time_metric`) directly before `cumulative_to_delta` (`initial_value: auto`):

```yaml
receivers:
  prometheus:
    discovery_reload_on_startup: true
    config:
      global:
        # Prefer OpenMetrics 1.0 so targets emitting <counter>_created populate
        # StartTimestamp natively before metric_start_time even runs.
        scrape_protocols:
          - OpenMetricsText1.0.0
          - OpenMetricsText0.0.1
          - PrometheusText0.0.4
      scrape_configs:
        - job_name: checkout-api
          scrape_interval: 15s
          static_configs:
            - targets: ['checkout-api.default.svc.cluster.local:9090']

processors:
  # Must run BEFORE any batching so process_start_time_seconds stays in the
  # same per-target scrape batch as the counters it annotates.
  metric_start_time:
    strategy: start_time_metric
    gc_interval: 1h
  cumulative_to_delta:
    initial_value: auto
    max_staleness: 24h

exporters:
  otlp_http/delta_backend:
    endpoint: https://metrics.delta-backend.example.com/otlp
    sending_queue:
      batch:
        flush_timeout: 5s

service:
  pipelines:
    metrics:
      receivers: [prometheus]
      processors: [metric_start_time, cumulative_to_delta]
      exporters: [otlp_http/delta_backend]
```

## Do You Even Need cumulative_to_delta? Native OTLP Ingestion in OneUptime

Before accepting the operational overhead of stateful delta conversion (in-memory stream tracking, consistent hash routing, `max_staleness` eviction tuning, and first-point lifecycle tradeoffs), check whether your backend actually requires delta temporality. If you want to compare why teams choose delta vs cumulative at the SDK level, see [using delta temporality to manage cardinality explosions](https://oneuptime.com/blog/post/2026-02-06-delta-temporality-manage-cardinality-explosions/view).

[OneUptime](https://oneuptime.com/docs/en/telemetry/open-telemetry) natively ingests **both cumulative and delta OTLP metrics** over `https://oneuptime.com/otlp` with your `x-oneuptime-token` header. That gives you two cleaner architectures:

1. **OneUptime as your primary backend:** Skip `cumulative_to_delta` completely and forward cumulative OTLP streams straight through a stateless Collector tier. New HPA Pods never lose their first interval, Collector restarts never inject fake counter spikes, and you can scale Collector replicas behind a standard Kubernetes Service without sticky routing.
2. **Dual-backend fan-out (OneUptime + a legacy delta-only vendor):** Isolate `cumulative_to_delta` onto a dedicated `metrics/delta_backend` pipeline while keeping `metrics/oneuptime` stateless. Because `cumulative_to_delta` declares `consumer.Capabilities{MutatesData: true}` (`factory.go`, line 21), the Collector's internal fan-out consumer automatically clones each batch before mutating temporality on the delta pipeline, leaving your OneUptime stream untouched.

```mermaid
flowchart LR
    Apps["HPA Pods (OTLP SDKs)"] --> R1["otlp receiver"]
    Prom["Prometheus Targets"] --> R2["prometheus receiver"]

    R1 --> P1["metrics/oneuptime (stateless: memory_limiter)"]
    R2 --> P1
    P1 --> OU["otlp_http/oneuptime (cumulative native)"]

    R1 --> P2["metrics/delta_otlp (stateful: cumulative_to_delta auto)"]
    R2 --> P3["metrics/delta_prom (metric_start_time then cumulative_to_delta auto)"]
    P2 --> DB["otlp_http/delta_backend (delta only)"]
    P3 --> DB

    C2DMetrics["Collector Internal Telemetry (level: detailed)"] --> OU
```

Here is a complete dual-pipeline Collector configuration (validated on `v0.166.0`) that routes untouched cumulative metrics and the Collector's own `cumulative_to_delta` health telemetry to OneUptime while isolating stateful conversion for a delta-only downstream backend:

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
  cumulative_to_delta:
    initial_value: auto
    max_staleness: 24h

exporters:
  otlp_http/oneuptime:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: "${env:ONEUPTIME_INGESTION_TOKEN}"
    sending_queue:
      batch:
        flush_timeout: 5s
  otlp_http/delta_backend:
    endpoint: https://metrics.delta-backend.example.com/otlp
    sending_queue:
      batch:
        flush_timeout: 5s

service:
  telemetry:
    metrics:
      level: detailed
      readers:
        - periodic:
            interval: 30000
            exporter:
              otlp:
                protocol: http/protobuf
                endpoint: https://oneuptime.com/otlp/v1/metrics
                headers:
                  - name: x-oneuptime-token
                    value: "${env:ONEUPTIME_INGESTION_TOKEN}"
  pipelines:
    # OneUptime ingests cumulative OTLP metrics natively: no stateful
    # cumulative_to_delta conversion, zero first-interval drops, zero eviction spikes.
    metrics/oneuptime:
      receivers: [otlp]
      processors: [memory_limiter]
      exporters: [otlp_http/oneuptime]
    # Isolate stateful delta conversion to the delta-only downstream backend.
    metrics/delta_backend:
      receivers: [otlp]
      processors: [memory_limiter, cumulative_to_delta]
      exporters: [otlp_http/delta_backend]
```

With `service.telemetry.metrics.level: detailed` shipping to OneUptime, configure [PromQL metric alerts](https://oneuptime.com/docs/en/telemetry/promql) on the processor's own counters so unexpected initial-point drops or state churn surface immediately:

```promql
# Alert if first-point drops climb continuously outside Collector rollouts
# (indicates missing StartTimestamp, overly short max_staleness, or non-sticky routing)
sum by (metric_type) (
  rate(otelcol_cumulativetodelta_datapoints_dropped{reason="initial"}[5m])
) > 1

# Track active in-memory streams per Collector replica to size memory limits and max_staleness
# (instance maps to service.instance.id in OneUptime PromQL; use resource_k8s_pod_name if set)
sum by (instance) (otelcol_cumulativetodelta_streams_tracked)
```

## Diagnosing Missing First-Minute Scale-Up Metrics vs Phantom Spikes

Use this troubleshooting flowchart when dashboards show either missing scale-up data or sudden multi-million counter spikes:

```mermaid
flowchart TD
    S["Symptom in Delta Backend"] --> Q1{"What is wrong?"}

    Q1 -- "First interval of new HPA Pods or Jobs missing" --> M1{"Check initial_value setting"}
    M1 -- "drop" --> F1["Switch to auto (gateway) or keep (sidecar only)"]
    M1 -- "auto" --> M2{"Inspect raw StartTimestamp before cumulative_to_delta"}
    M2 -- "StartTimestamp == 0 or == Timestamp" --> F2["Enable OpenMetrics 1.0 _created OR add metric_start_time (start_time_metric) before batching"]
    M2 -- "StartTimestamp > 0 but < Collector boot" --> F3["Check clock skew between application Node and Collector Node (NTP/chrony)"]

    Q1 -- "Huge phantom counter spike" --> P1{"Check initial_value setting"}
    P1 -- "keep" --> F4["Remove keep from shared Gateway/DaemonSet; switch to auto or drop"]
    P1 -- "auto" --> P2{"Did spike happen on a sparse counter after an idle gap?"}
    P2 -- "Yes" --> F5["Increase max_staleness beyond longest idle gap (with time unit!) or use drop"]
    P2 -- "No" --> P3{"Are multiple Collector replicas behind round-robin LB?"}
    P3 -- "Yes" --> F6["Pin streams to one Collector replica via DaemonSet or streamID consistent routing"]
    P3 -- "No" --> F7["Check if upstream Pod clock jumped ahead of Collector startTime"]
```

### Common Configuration Pitfalls and Exact Fixes

| Pitfall | Symptom | Root Cause (Verified on `v0.166.0`) | Exact Fix |
| --- | --- | --- | --- |
| Using `cumulativetodelta` or `metricstarttime` keys | Startup deprecation warnings in Collector logs | Renamed to `cumulative_to_delta` and `metric_start_time` (`metadata.yaml`) | Use canonical `cumulative_to_delta` and `metric_start_time` names |
| Writing `max_staleness: 60` without a time unit | Every datapoint dropped under `drop`, or constant double-counting under `auto`/`keep`; `streams_tracked` stays `0` | Go `time.Duration` parses bare `60` as `60ns` and passes `validate` cleanly | Always specify a unit (`max_staleness: 1h`, `24h`, or `0s`) |
| Setting `initial_value: keep` on a shared Gateway or DaemonSet | Massive fake spikes equal to lifetime counter totals after every Collector rollout | `keep` unconditionally emits first seen cumulative value regardless of `StartTimestamp` | Restrict `keep` to 1:1 Pod sidecars; use `auto` or `drop` on gateways |
| Backend rejects first point under `initial_value: keep` | Ingestion errors or epoch-1970 timestamps on newly booted Pods | `tracker.go` lines 178-179 leave `out.StartTimestamp = 0` on first `keep` point | Switch to `auto` (which preserves `StartTimestamp`) if Pod sets start time |
| Low-traffic HPA counter evicted past `max_staleness` under `auto` | Counter double-counts its full cumulative total after an idle gap | Post-boot Pod still satisfies `StartTimestamp >= collector.startTime` after eviction | Raise `max_staleness` (e.g., `24h`) above idle gaps, or use `drop` |
| Placing `batch` before `metric_start_time` (`start_time_metric`) | Wrong `StartTimestamp` applied across mixed Pods, causing false drops or spikes | `starttimemetric/adjuster.go` applies first matched `process_start_time_seconds` to the entire batch | Run `metric_start_time` immediately after `prometheus` receiver, before batching |
| Load-balancing stateful `cumulative_to_delta` Collectors round-robin | Continuous `reason="initial"` drops and alternating spikes | Each Collector replica maintains an isolated in-memory `t.states` map | Deploy as node-local DaemonSet or shard streams deterministically upstream |

## Summary Checklist

- **Skip `cumulative_to_delta` if your backend supports cumulative OTLP natively** (such as [OneUptime](https://oneuptime.com/docs/en/telemetry/open-telemetry)). Keeping your Collector tier stateless eliminates first-point drops, restart spikes, and sticky-routing complexity altogether.
- **Default to `initial_value: auto` on Gateway and DaemonSet Collectors** when receiving OTLP SDK or `kubeletstats` metrics. It preserves the first interval of newly scaled HPA Pods and short-lived Kubernetes Jobs while safely dropping pre-existing counters after a Collector restart.
- **Reserve `initial_value: keep` strictly for Pod-scoped sidecars** with `max_staleness: 0s`, and confirm your backend tolerates `StartTimestamp: 0` on the first emitted point.
- **Use `initial_value: drop` when double-counting is unacceptable** on sparse counters that may sit idle past `max_staleness`, or when upstream clocks are untrusted.
- **Enrich Prometheus scrapes before `cumulative_to_delta` (`auto`)** by negotiating `OpenMetricsText1.0.0` (`_created` lines) or placing `metric_start_time` (`strategy: start_time_metric`) ahead of any batching.
- **Monitor `otelcol_cumulativetodelta_datapoints_dropped{reason="initial"}` and `otelcol_cumulativetodelta_streams_tracked`** at `service.telemetry.metrics.level: detailed`, and always write `max_staleness` with an explicit duration unit.
