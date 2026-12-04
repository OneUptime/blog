# Profile OTel Collector CPU Spikes Under streamID Metric Routing

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, Profiling, Performance, Observability

Description: Profile OpenTelemetry Collector CPU spikes when load_balancing routing_key streamID splits high-cardinality metric batches, using pprof, diff_base, and live v0.159.0 vs v0.166.0 benchmarks.

Your OpenTelemetry Collector gateway tier routes metrics to stateful downstream collectors - such as sharded Prometheus remote-write pools or `cumulativetodelta` pipelines - using the `load_balancing` exporter (formerly `loadbalancing`, renamed in `v0.153.0`) with `routing_key: streamID`. Without a matching jump in raw datapoint volume, gateway CPU spikes past 70% of allocated cores, Kubernetes CFS throttling kicks in, and `sending_queue` depth climbs even while `otelcol_loadbalancer_backend_latency` stays in single-digit milliseconds.

The problem is not your network or downstream storage. Metrics support in the `load_balancing` exporter is still **alpha** in `v0.166.0`, and `routing_key: streamID` splits every incoming batch down to individual datapoints before reassembling per-backend payloads. Depending on which Collector release you run, `pprof` exposes one of two distinct CPU regimes:

1. **On `v0.159.0` and earlier (`opentelemetry-collector-contrib#49725`):** Assembling `N` single-stream sub-batches into per-endpoint payloads calls un-cached `internal/exp/metrics.Merge`, triggering **O(N^2)** resource identity re-hashing on every `ConsumeMetrics` call - compounded by `pkg/pdatautil.MapHash` sorting attribute keys and calling linear-scan `pcommon.Map.Get` on every key. Production and lab profiles spend **70% to 81% of total Collector CPU** inside `metrics.Merge`.
2. **On `v0.160.0` through `v0.166.0` (after PR [#49726](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/49726) in `v0.160.0` and PR [#51108](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/51108) in `v0.162.0`):** Replacing `metrics.Merge` with an incremental `metrics.Merger` and moving hashing to `xhash.MapHash` cuts `streamID` CPU by **3.5x**, yet `streamID` still burns **2.0x more CPU** and **1.65x more heap allocations** than `routing_key: resource` because of per-datapoint deep cloning, `Merger` map indexing, Go GC scanning, and backend `ResourceMetrics` fanout. Worse, switching blindly from `streamID` to `routing_key: metric` on `v0.166.0` can actually make CPU **56% worse** on multi-pod Kubernetes batches because `appendMetricsByKey` still calls un-cached `metrics.Merge`.

Every source reference below is pinned to upstream release tags (`v0.159.0`, `v0.160.0`, `v0.162.0`, and `v0.166.0`). Every benchmark number, `go tool pprof` symbol, `-diff_base` delta, and Collector YAML snippet was executed and validated locally in Docker against `otel/opentelemetry-collector-contrib:0.159.0` and `0.166.0`.

## Why streamID Splitting Burns CPU on High-Cardinality Batches

Understanding what happens inside [`exporter/loadbalancingexporter/metrics_exporter.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/metrics_exporter.go#L101-L161) makes every `pprof` stack frame immediately readable. A single `ConsumeMetrics(ctx, md)` call executes three stages:

1. **Split by routing key ([`splitMetricsByStreamID`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/metrics_exporter.go#L228-L252)):** Iterates every `ResourceMetrics`, `ScopeMetrics`, `Metric`, and datapoint via [`forEachMetricDataPoint`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/metrics_exporter.go#L337-L409). For every individual datapoint, [`cloneMetricWithoutType`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/metrics_exporter.go#L423-L440) allocates a brand-new `pmetric.NewMetrics()`, deep-copies the entire `Resource` (all Kubernetes pod/node labels), deep-copies the `Scope`, copies metric metadata, and deep-copies the datapoint (`dp.CopyTo`). It then computes `identity.OfStream(metricID, dp).String()`, which hashes the datapoint attributes, runs FNV-1a, and formats `"stream/%x"`.
2. **Assign to backend endpoints and re-merge ([`ConsumeMetrics`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/metrics_exporter.go#L125-L140)):** Loops over every entry in `batches` (potentially thousands of 1-datapoint `pmetric.Metrics`), acquires `lb.updateLock.RLock()` inside [`exporterAndEndpoint`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/loadbalancer.go#L281-L296) to run CRC32 consistent hashing on the ring, and merges the single-stream payload into that backend's accumulator.
3. **Serialize and push per-backend batches (`wrappedExporter.ConsumeMetrics`):** Each downstream OTLP exporter marshals and compresses its merged `pmetric.Metrics`. Because a single pod's datapoints hash to different streams, they scatter across every backend - duplicating that pod's `ResourceMetrics` attributes up to `B` times across `B` backends.

```mermaid
flowchart TD
    IN["Incoming OTLP Batch: 250 Pods x 2 Metrics x 4 DataPoints = 2,000 Streams"] --> SPLIT_CHOICE{"routing_key"}

    SPLIT_CHOICE -->|"resource"| RES_CLONE["splitMetricsByResourceID: 250 whole-ResourceMetrics clones"]
    RES_CLONE --> RES_RING["250 consistent-hash lookups: 1 pod to 1 backend"]
    RES_RING --> RES_OUT["4 backend payloads: ~62 ResourceMetrics each, 250 total envelopes"]

    SPLIT_CHOICE -->|"streamID"| STR_CLONE["splitMetricsByStreamID + forEachMetricDataPoint: 2,000 clones of full Resource + Scope + Metric + 1 DP"]
    STR_CLONE --> STR_HASH["2,000 identity.OfStream hashes (MapHash + FNV-1a + fmt.Sprintf)"]
    STR_HASH --> STR_MERGE{"Collector Version"}

    STR_MERGE -->|"v0.159.0 and earlier"| OLD_MERGE["Un-cached metrics.Merge: O(N^2) OfResource + pdatautil.MapHash + Map.Get"]
    STR_MERGE -->|"v0.160.0+ (PR #49726)"| NEW_MERGE["Cached metrics.Merger: O(N) map lookup + 2,000 OfResource/OfScope/OfMetric hashes"]

    OLD_MERGE --> STR_FANOUT["4 backend payloads: ~900 ResourceMetrics envelopes (~3.6x fanout)"]
    NEW_MERGE --> STR_FANOUT
    STR_FANOUT --> STR_GZIP["~2x more OTLP protobuf Marshal + gzip CPU across sub-exporters"]
```

### How the Bottleneck Changed Across Contrib Releases

Issue [#49725](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49725) documented the quadratic merge cliff on `v0.154.0` (~9k datapoints/sec). Two upstream PRs subsequently reshaped the CPU profile:

| Contrib Release Era | Per-Endpoint Assembly | Attribute Map Hashing | Primary `streamID` CPU Hotspot | Hidden Trap to Watch For |
| --- | --- | --- | --- | --- |
| `<= v0.159.0` | [`internal/exp/metrics.Merge`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.159.0/exporter/loadbalancingexporter/metrics_exporter.go#L129-L147) (linear scan over dest) | [`pkg/pdatautil.MapHash`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.159.0/pkg/pdatautil/hash.go#L100-L150) (`sort.Strings` + `pcommon.Map.Get`) | **O(N^2)** resource re-hashing (`70%-81%` CPU in `metrics.Merge`) | Any batch with hundreds of distinct pods saturates CPU |
| `v0.160.0` - `v0.161.0` | [`internal/exp/metrics.Merger`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.160.0/exporter/loadbalancingexporter/metrics_exporter.go#L133-L151) (PR [#49726](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/49726), cached O(N)) | `pkg/pdatautil.MapHash` (still `sort.Strings` + `Map.Get`) | `(*Merger).Merge` + per-datapoint cloning + `Map.Get` on wide maps | Wide resource maps (20+ K8s labels) still pay O(M^2) per hash |
| `v0.162.0` - `v0.166.0` | `internal/exp/metrics.Merger` (cached O(N)) | [`pdata/xpdata/xhash.MapHash`](https://github.com/open-telemetry/opentelemetry-collector/blob/pdata/xpdata/v0.166.0/pdata/xpdata/xhash/hash.go#L121-L174) (PR [#51108](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/51108), single-pass `{key, val}` + `slices.SortFunc`) | `(*Merger).Merge` (`28%`), OTLP gzip fanout (`22%`), `forEachMetricDataPoint` (`16%` CPU / `29%` allocs), Go GC (`~20%`) | [`appendMetricsByKey`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/metrics_exporter.go#L415-L421) STILL calls un-cached `metrics.Merge`, causing O(R^2) CPU on `routing_key: metric` and low-service-count `service` |

Look closely at [`appendMetricsByKey`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/metrics_exporter.go#L415-L421) in `v0.166.0`:

```go
func appendMetricsByKey(results map[string]pmetric.Metrics, key string, mds pmetric.Metrics) {
	if existing, ok := results[key]; ok {
		metrics.Merge(existing, mds)
	} else {
		results[key] = mds
	}
}
```

PR #49726 converted the per-endpoint assembly loop in `ConsumeMetrics` to `metrics.NewMerger`, leaving `appendMetricsByKey` untouched. Under `routing_key: streamID`, keys rarely collide within a single batch (unless multiple scrape timestamps for the same series arrive in one batch), so `appendMetricsByKey` mostly takes the `else` branch. Under `routing_key: metric`, however, 250 pods emitting the same metric name hit `metrics.Merge(existing, mds)` 249 times per metric name - reintroducing O(R^2) quadratic resource hashing directly inside `splitMetricsByMetricName`. We prove this in the live `v0.166.0` `pprof` trace below.

## Step 1: Confirm Splitting Is the Culprit Before Profiling

Before attaching `pprof`, check the Collector's built-in internal telemetry and Kubernetes cAdvisor metrics so you do not chase a downstream network stall or DNS flapping bug.

Enable `service.telemetry.metrics.level: detailed` on the gateway tier (if not already enabled) and run five quick checks. Note that `otelcol-contrib v0.166.0`'s default Prometheus pull reader emits counter names without a `_total` suffix (for example, `otelcol_process_cpu_seconds`); if your scraper or an older Collector release appends `_total`, adjust the counter names accordingly:

```promql
# 1. CPU milliseconds burned per 1,000 exported metric datapoints (per pod)
# Baseline on v0.166.0 resource routing: ~10 ms / 1k dps
# Elevated on v0.166.0 streamID: ~20 ms / 1k dps | Quadratic on <= v0.159.0: 65+ ms / 1k dps
(
  sum by (pod) (rate(otelcol_process_cpu_seconds[5m]))
  /
  (sum by (pod) (rate(otelcol_exporter_sent_metric_points{exporter="load_balancing"}[5m])) / 1000)
) * 1000

# 2. Heap allocation churn rate (bytes/sec)
# High churn (>40-50 MB/s per 10k dps/s) signals per-datapoint cloning and Merger map pressure
rate(otelcol_process_runtime_total_alloc_bytes[5m])

# 3. Rule out downstream stalls: backend p95 latency stays low (<20ms) while CPU spikes
histogram_quantile(
  0.95,
  sum by (le, endpoint) (rate(otelcol_loadbalancer_backend_latency_bucket[5m]))
)

# 4. Rule out resolver churn (should stay near 0 outside deployments)
sum by (resolver) (increase(otelcol_loadbalancer_num_backend_updates[15m]))

# 5. Check Kubernetes CFS CPU throttling ratio on the Collector container
sum by (pod) (rate(container_cpu_cfs_throttled_periods_total{container="otel-collector"}[5m]))
  / sum by (pod) (rate(container_cpu_cfs_periods_total{container="otel-collector"}[5m]))
```

If you see **high CPU ms per 1k datapoints**, **elevated `otelcol_process_runtime_total_alloc_bytes` rate**, **zero `otelcol_loadbalancer_num_backend_updates` churn**, and **healthy `otelcol_loadbalancer_backend_latency`**, you have confirmed an in-process Collector CPU hotspot and are ready to capture profiles. (If instead `otelcol_exporter_queue_size` is pinned at capacity with `unable to get service name` retries on `v0.135.0` or earlier, see our guide on [diagnosing missing service.name metric routing retry loops](https://oneuptime.com/blog/post/2026-12-04-diagnose-missing-service-name-otel-metric-routing-retry-loops/view).)

## Step 2: Safely Enable the pprof Extension on One Canary Replica

Do not roll `pprof` out across your entire fleet at once, and never bind it to an externally reachable Service or Ingress. Exposing `/debug/pprof/` on `0.0.0.0:1777` lets any caller dump command-line flags, goroutine stacks, heap samples, or trigger overlapping CPU profiles.

Instead, enable `extension/pprof` on a **single canary pod** bound strictly to loopback (`127.0.0.1:1777`). Checking [`extension/pprofextension/pprofextension.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/pprofextension/pprofextension.go#L32-L86) and [`config.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/pprofextension/config.go#L11-L31) reveals three runtime gotchas worth avoiding up front:

- **One instance per process:** `pprofextension` guards startup with a package-level `running.CompareAndSwap(false, true)`. Defining two `pprof` extensions in one config fails startup.
- **Do not combine `save_to_file` with HTTP `/debug/pprof/profile`:** Setting `save_to_file` starts `pprof.StartCPUProfile(f)` at boot and holds the Go runtime's single CPU profiler lock until shutdown, causing every HTTP `/debug/pprof/profile` scrape to fail with `cpu profiling already in use`.
- **Keep `block_profile_fraction: 0` and `mutex_profile_fraction: 0` initially:** Both add instrumentation overhead on synchronization primitives (see [how to measure Go pprof overhead before production use](https://oneuptime.com/blog/post/2026-11-15-how-to-measure-go-pprof-overhead-before-production-use/view)). Turn on `mutex_profile_fraction: 5` only if you suspect `lb.updateLock.RLock()` contention during resolver updates.

Merge this extension and telemetry snippet into one canary Collector configuration (shown and validated in full with `otelcol-contrib validate` on `v0.166.0` in Step 4 below):

```yaml
extensions:
  pprof:
    endpoint: 127.0.0.1:1777
    block_profile_fraction: 0
    mutex_profile_fraction: 0

service:
  extensions: [pprof]
  telemetry:
    metrics:
      level: detailed
      readers:
        - pull:
            exporter:
              prometheus:
                host: 0.0.0.0
                port: 8888
```

### Capture Synchronized CPU, Allocation, and Metrics Snapshots

Forward only loopback ports from your workstation to the single canary pod, capture Prometheus `/metrics` immediately before and after a 15-second or 30-second CPU profile so you can normalize CPU seconds against exact datapoint throughput, and grab `/debug/pprof/allocs` right afterward:

```mermaid
sequenceDiagram
    participant Op as Operator Workstation
    participant API as Kubernetes API Server
    participant Pod as Canary OTel Collector Pod
    participant Pprof as pprof (127.0.0.1:1777)
    participant Prom as Internal Metrics (:8888)

    Op->>API: kubectl port-forward pod/otel-gw-canary 1777:1777 8888:8888
    API-->>Pod: SPDY/WebSocket loopback tunnel (no public ingress)
    Op->>Prom: GET /metrics (T0 baseline counters)
    Prom-->>Op: cpu_seconds, sent_metric_points, total_alloc_bytes
    Op->>Pprof: GET /debug/pprof/profile?seconds=30
    Note over Pod,Pprof: 100 Hz SIGPROF stack sampling under live traffic
    Pprof-->>Op: canary_streamid.cpu.pprof
    Op->>Prom: GET /metrics (T1 post-window counters)
    Op->>Pprof: GET /debug/pprof/allocs
    Pprof-->>Op: canary_streamid.allocs.pprof
    Op->>Op: go tool pprof -top -cum -diff_base=baseline.pprof canary.pprof
```

Run this capture script against the forwarded canary pod:

```bash
#!/usr/bin/env bash
set -euo pipefail

POD="${1:?usage: $0 <canary-pod-name> [namespace] [label]}"
NS="${2:-observability}"
LABEL="${3:-streamid}"
STAMP="$(date -u +%Y%m%dT%H%M%SZ)"
OUT="pprof-${LABEL}-${STAMP}"
mkdir -p "$OUT"

kubectl -n "$NS" port-forward "pod/${POD}" 1777:1777 8888:8888 >"$OUT/port-forward.log" 2>&1 &
PF_PID=$!
trap 'kill "$PF_PID" 2>/dev/null || true' EXIT

# Wait for local tunnel readiness
READY=0
for _ in $(seq 1 20); do
  if curl -fsS http://127.0.0.1:8888/metrics >/dev/null 2>&1; then
    READY=1
    break
  fi
  sleep 0.25
done
if [ "$READY" -ne 1 ]; then
  echo "port-forward tunnel did not become ready; check $OUT/port-forward.log" >&2
  exit 1
fi

curl -fsS http://127.0.0.1:8888/metrics >"$OUT/metrics-before.txt"
curl -fsS "http://127.0.0.1:1777/debug/pprof/profile?seconds=30" -o "$OUT/cpu.pprof"
curl -fsS http://127.0.0.1:8888/metrics >"$OUT/metrics-after.txt"
curl -fsS "http://127.0.0.1:1777/debug/pprof/allocs" -o "$OUT/allocs.pprof"
curl -fsS "http://127.0.0.1:1777/debug/pprof/goroutine?debug=1" -o "$OUT/goroutines.txt"

echo "Captured profiles in $OUT"
```

Use this cheat sheet to map each `pprof` endpoint to the exact `load_balancing` failure mode it isolates:

| `pprof` Endpoint | `go tool pprof` Flag | What It Exposes Under `routing_key: streamID` |
| --- | --- | --- |
| `/debug/pprof/profile?seconds=30` | `-top -cum -focus=ConsumeMetrics` | Distinguishes `<= v0.159.0` quadratic `internal/exp/metrics.Merge` (`70%+`) from `v0.166.0` `(*Merger).Merge` + `forEachMetricDataPoint` + OTLP `gzip` fanout + Go GC scan (`runtime.scanObject`) |
| `/debug/pprof/allocs` | `-alloc_space -top -cum` and `-alloc_objects -top -cum` | Pinpoints short-lived heap churn in `cloneMetricWithoutType`, `CopyKeyValueSlice`, `NewAnyValue_StringValue`, and `(*Merger).indexResource` / `indexScope` / `indexMetric` |
| `/debug/pprof/heap` | `-inuse_space -top` | Checks whether live heap is retained (for example, backed-up `sending_queue` requests) vs transient GC churn (if RSS stays high while `inuse_space` is small, see [explaining high Go RSS when pprof shows a small heap](https://oneuptime.com/blog/post/2026-11-20-go-high-rss-small-pprof-heap/view)) |
| `/debug/pprof/mutex` | `-top -cum` (requires `mutex_profile_fraction > 0`) | Exposes `sync.(*RWMutex).RLock` stalls inside `(*loadBalancer).exporterAndEndpoint` when DNS or Kubernetes EndpointSlice updates contend with `num_consumers` workers |
| `/debug/pprof/goroutine?debug=1` | plain text inspect | Verifies `sending_queue` workers (`num_consumers`) are busy hashing/merging rather than blocked on downstream gRPC `SendMsg` |

## Step 3: Read the Real pprof Signatures (v0.159.0 vs v0.166.0)

To give you exact, unedited reference profiles, we ran a controlled local Docker benchmark against `otel/opentelemetry-collector-contrib:0.159.0` and `0.166.0` (2 CPU limit, `sending_queue.num_consumers: 4`, 4 static OTLP gRPC sink backends in a separate Collector container so sink decoding never pollutes the gateway profile). Every run ingested an identical OTLP/HTTP protobuf stream at **10,000 datapoints/sec** (5 batches/sec x 250 distinct Kubernetes pods x 10 resource attributes x 2 metrics x 4 datapoints x 6 datapoint attributes = **2,000 unique streams per batch**), profiled for **15 seconds** after a 3-second warm-up with zero dropped datapoints:

| Collector Version + `routing_key` | CPU Time (15s Window) | Core Usage | CPU per 1k Datapoints | Heap Allocated (15s) | Alloc Rate | Dominant `ConsumeMetrics` Hotspot (`pprof`) |
| --- | --- | --- | --- | --- | --- | --- |
| `v0.159.0` + `streamID` | `10.60s` (`10.49s` pprof) | `70.6%` of 1 core | `69.74 ms` | `702.8 MB` | `46.8 MB/s` | `internal/exp/metrics.Merge` (`81.03%`) -> `pdatautil.MapHash` (`77.98%`) -> `sort.Strings` (`33.84%`) |
| `v0.166.0` + `metric` | `4.74s` (`4.69s` pprof) | `31.6%` of 1 core | `31.60 ms` | `638.6 MB` | `42.5 MB/s` | `splitMetricsByMetricName` (`74.41%`) -> `appendMetricsByKey` -> un-cached `metrics.Merge` (`72.28%`) |
| `v0.166.0` + `streamID` | `3.03s` (`2.95s` pprof) | `20.2%` of 1 core | `20.20 ms` | `843.4 MB` | `56.2 MB/s` | `(*Merger).Merge` (`28.14%`), OTLP `pushMetrics`/`gzip` (`21.69%`), `splitMetricsByStreamID` (`15.93%`), GC (`~20%`) |
| `v0.166.0` + `resource` | `1.54s` (`1.47s` pprof) | `10.3%` of 1 core | `10.27 ms` | `509.9 MB` | `34.0 MB/s` | Balanced OTLP export (`~24%`) + HTTP receive (`~24%`); zero per-datapoint cloning or resource fanout |
| `v0.166.0` + `service` (12 services, ~21 pods/svc) | `1.34s` (`1.30s` pprof) | `8.9%` of 1 core | `8.93 ms` | `586.6 MB` | `39.1 MB/s` | OTLP `pushMetrics` (`21.54%`); `appendMetricsByKey` -> `metrics.Merge` already `15.38%` (grows quadratically if one service owns hundreds of pods) |

Notice an important systems detail in that table: upgrading `streamID` from `v0.159.0` to `v0.166.0` cut CPU by **3.5x** (`10.60s -> 3.03s`), while total heap allocations actually **increased by 20%** (`702.8 MB -> 843.4 MB`). That is a classic time-space trade-off: `metrics.Merger` allocates per-resource, per-scope, and per-metric Go identity maps to avoid O(N^2) re-hashing.

### Signature A: Quadratic Re-Hashing on `<= v0.159.0`

Run `go tool pprof -top -cum` and `-peek="ConsumeMetrics$"` on your CPU profile. If you are hitting issue `#49725`, `internal/exp/metrics.Merge` dominates the entire process:

```text
$ go tool pprof -top -cum -nodecount=12 v0159_streamID.cpu.pprof
Duration: 15s, Total samples = 10.49s (69.93%)
      flat  flat%   sum%        cum   cum%
         0     0%     0%      9.69s 92.37%  .../exporter/loadbalancingexporter.(*metricExporterImp).ConsumeMetrics
     0.17s  1.62%  1.62%      8.50s 81.03%  .../internal/exp/metrics.Merge
     0.15s  1.43%  3.05%      8.18s 77.98%  .../pkg/pdatautil.MapHash
     0.02s  0.19%  3.24%      8.17s 77.88%  .../internal/exp/metrics/identity.OfResource
     0.54s  5.15%  8.39%      6.92s 65.97%  .../pkg/pdatautil.(*hashWriter).writeMapHash
     0.02s  0.19%  8.58%      3.55s 33.84%  sort.Strings
     1.62s 15.44% 24.31%      3.50s 33.37%  slices.insertionSortOrdered[go.shape.string]
```

Calling `-peek="ConsumeMetrics$"` breaks down `ConsumeMetrics` cleanly into its direct children:

```text
$ go tool pprof -peek="ConsumeMetrics$" v0159_streamID.cpu.pprof
      flat  flat%   sum%        cum   cum%   calls calls% + context
         0     0%     0%      9.69s 92.37%                | .../loadbalancingexporter.(*metricExporterImp).ConsumeMetrics
                                             8.50s 87.72% |   .../internal/exp/metrics.Merge
                                             0.72s  7.43% |   .../loadbalancingexporter.(*wrappedExporter).ConsumeMetrics
                                             0.43s  4.44% |   .../loadbalancingexporter.splitMetricsByStreamID
                                             0.01s   0.1% |   .../loadbalancingexporter.(*loadBalancer).exporterAndEndpoint
```

`metrics.Merge` alone accounts for **87.72% of `ConsumeMetrics`** (8.50s out of 9.69s), while actual OTLP network export (`wrappedExporter.ConsumeMetrics`) is just 7.43% and consistent-hash ring lookup (`exporterAndEndpoint`) is 0.1%.

### Signature B: Post-Fix `v0.166.0` CPU and Allocation Hotspots

On `v0.166.0`, strip out generic `exporterhelper` wrapper frames with `-hide` so the real work inside `ConsumeMetrics` stands out immediately:

```text
$ go tool pprof -top -cum -nodecount=15 -focus=ConsumeMetrics \
    -hide="exporterhelper|WaitGroup|ConsumeMetricsFunc" v0166_streamID.cpu.pprof
Duration: 15s, Total samples = 2.95s (19.67%)
      flat  flat%   sum%        cum   cum%
         0     0%     0%      1.98s 67.12%  .../loadbalancingexporter.(*metricExporterImp).ConsumeMetrics
     0.08s  2.71%  2.71%      0.83s 28.14%  .../internal/exp/metrics.(*Merger).Merge
         0     0%  2.71%      0.65s 22.03%  .../loadbalancingexporter.(*wrappedExporter).ConsumeMetrics
         0     0%  2.71%      0.64s 21.69%  .../exporter/otlpexporter.(*baseExporter).pushMetrics
         0     0%  2.71%      0.47s 15.93%  .../loadbalancingexporter.splitMetricsByStreamID
         0     0%  2.71%      0.44s 14.92%  .../pdata/xpdata/xhash.MapHash
         0     0%  2.71%      0.41s 13.90%  .../loadbalancingexporter.forEachMetricDataPoint
     0.01s  0.34%  3.05%      0.41s 13.90%  .../pdata/xpdata/xhash.(*hashWriter).writeMapHash
         0     0%  3.05%      0.36s 12.20%  compress/gzip.(*Writer).Write
         0     0%  3.05%      0.36s 12.20%  .../internal/exp/metrics/identity.OfResource
     0.04s  1.36% 11.53%      0.26s  8.81%  go.opentelemetry.io/collector/pdata/internal.CopyKeyValueSlice
```

Now inspect the matching `allocs.pprof` with `-alloc_space` and `-alloc_objects`. This is where the remaining `v0.166.0` overhead becomes unmistakable:

```text
$ go tool pprof -alloc_space -top -cum -nodecount=12 -focus=ConsumeMetrics \
    -hide="exporterhelper|WaitGroup|ConsumeMetricsFunc" v0166_streamID.allocs.pprof
Showing nodes accounting for 393.21MB, 39.29% of 1000.87MB total
      flat  flat%   sum%        cum   cum%
    3.50MB  0.35%  0.35%   597.93MB 59.74%  .../loadbalancingexporter.(*metricExporterImp).ConsumeMetrics
       1MB   0.1%  0.45%   293.35MB 29.31%  .../loadbalancingexporter.forEachMetricDataPoint
         0     0%  0.45%   293.35MB 29.31%  .../loadbalancingexporter.splitMetricsByStreamID
         0     0%  0.45%   285.69MB 28.54%  .../internal/exp/metrics.(*Merger).Merge
  158.55MB 15.84% 16.29%   235.55MB 23.53%  go.opentelemetry.io/collector/pdata/internal.CopyKeyValueSlice
         0     0% 16.29%   154.03MB 15.39%  .../loadbalancingexporter.cloneMetricWithoutType
   12.04MB  1.20% 17.49%   153.16MB 15.30%  .../internal/exp/metrics.(*Merger).indexResource
   53.53MB  5.35% 22.84%   141.12MB 14.10%  .../internal/exp/metrics.(*mergerResource).indexScope
   87.60MB  8.75% 31.59%    87.60MB  8.75%  .../internal/exp/metrics.(*mergerScope).indexMetric
      77MB  7.69% 39.29%       77MB  7.69%  go.opentelemetry.io/collector/pdata/internal.NewAnyValue_StringValue
```

In `-alloc_objects`, `ConsumeMetrics` allocates **10.09 million heap objects** (`65.07%` of the Collector's entire object churn), and **`NewAnyValue_StringValue` alone accounts for 5.05 million objects (`32.54%`)** purely from copying string resource and datapoint attributes twice (once in `cloneMetricWithoutType`, once in `(*Merger).Merge`). That short-lived pointer churn drives Go's background GC scanner (`runtime.tryDeferToSpanScan` at `9.83%` cum and `runtime.scanObject` at `7.46%` cum in our `v0.166.0` CPU profile).

```mermaid
flowchart LR
    CM["(*metricExporterImp).ConsumeMetrics"] --> OLD_PATH["v0.159.0 and earlier: 9.69s (92.4% CPU)"]
    CM --> NEW_PATH["v0.166.0: 1.98s (67.1% CPU)"]

    OLD_PATH --> O_M["metrics.Merge: 8.50s (81.0% CPU)"]
    O_M --> O_R["identity.OfResource: 8.17s"]
    O_R --> O_H["pdatautil.MapHash: 8.18s total (sort.Strings + Map.Get)"]

    NEW_PATH --> N_M["(*Merger).Merge: 0.83s CPU / 285.7MB allocs"]
    N_M --> N_IDX["indexResource + indexScope + indexMetric: 153.2MB maps"]
    N_M --> N_H["xhash.MapHash: 0.44s total across Merge + split"]
    NEW_PATH --> N_S["splitMetricsByStreamID: 0.47s CPU / 293.4MB allocs"]
    N_S --> N_CLONE["cloneMetricWithoutType: 154.0MB (5.05M string objs w/ Merger)"]
    NEW_PATH --> N_W["wrappedExporter + otlpexporter.pushMetrics: 0.65s CPU"]
    N_W --> N_GZ["compress/gzip + Marshal over ~3.6x ResourceMetrics fanout"]
```

### Signature C: Prove Exact Savings with `go tool pprof -diff_base`

When comparing two collector versions or testing a `routing_key` change on a canary pod, `-diff_base` subtracts the baseline profile from the target profile sample-for-sample.

First, comparing `v0.166.0` (`streamID`) against `v0.159.0` (`streamID`) proves the exact PR #49726 + PR #51108 win:

```text
$ go tool pprof -top -cum -nodecount=10 -hide="exporterhelper|WaitGroup|ConsumeMetricsFunc" \
    -diff_base=v0159_streamID.cpu.pprof v0166_streamID.cpu.pprof
      flat  flat%   sum%        cum   cum%
    -0.17s  1.62%  1.62%     -8.50s 81.03%  .../internal/exp/metrics.Merge
    -0.15s  1.43%  3.05%     -8.18s 77.98%  .../pkg/pdatautil.MapHash
    -0.02s  0.19%  3.24%     -7.81s 74.45%  .../internal/exp/metrics/identity.OfResource
         0     0%  3.24%     -7.71s 73.50%  .../loadbalancingexporter.(*metricExporterImp).ConsumeMetrics
    -0.54s  5.15%  8.39%     -6.92s 65.97%  .../pkg/pdatautil.(*hashWriter).writeMapHash
    -0.02s  0.19%  8.58%     -3.55s 33.84%  sort.Strings
    -0.79s  7.53% 50.43%     -0.87s  8.29%  go.opentelemetry.io/collector/pdata/pcommon.Map.Get
```

Second, comparing `v0.166.0` (`streamID`) against `v0.166.0` (`resource`) reveals the **hidden second-order cost** of `streamID`:

```text
$ go tool pprof -top -cum -nodecount=10 -hide="exporterhelper|WaitGroup|ConsumeMetricsFunc" \
    -diff_base=v0166_resource.cpu.pprof v0166_streamID.cpu.pprof
      flat  flat%   sum%        cum   cum%
         0     0%     0%     1230ms 83.67%  .../loadbalancingexporter.(*metricExporterImp).ConsumeMetrics
      70ms  4.76%  4.76%      580ms 39.46%  .../internal/exp/metrics.(*Merger).Merge
         0     0%  4.76%      470ms 31.97%  .../loadbalancingexporter.splitMetricsByStreamID
         0     0%  4.76%      410ms 27.89%  .../loadbalancingexporter.forEachMetricDataPoint
         0     0%  4.76%      330ms 22.45%  .../loadbalancingexporter.(*wrappedExporter).ConsumeMetrics
         0     0%  4.76%      320ms 21.77%  .../exporter/otlpexporter.(*baseExporter).pushMetrics
         0     0%  4.76%      320ms 21.77%  runtime.systemstack
         0     0%  4.76%      290ms 19.73%  .../pdata/xpdata/xhash.MapHash
```

Notice that **`otlpexporter.(*baseExporter).pushMetrics` alone added `+320ms` of CPU** (`21.77%` of the `1.47s` `resource` baseline CPU - over a fifth of the entire `+1.48s` delta!) under `streamID`. Scattering each pod's 8 datapoints across 4 backends forces the Collector to serialize and gzip that pod's 10-attribute `Resource` block up to 4 times per batch instead of once.

### Signature D: Why Blindly Switching to `routing_key: metric` Backfires on `v0.166.0`

Notice in [`config.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/config.go#L29-L37) that the YAML value for metric-name routing is `routing_key: metric` (not `metricName`). Intuitively, routing by metric name sounds cheaper than `streamID` because it splits per metric instead of per datapoint. Yet on our 250-pod workload in `v0.166.0`, `routing_key: metric` consumed **4.74s CPU** vs **3.03s** for `streamID`:

```text
$ go tool pprof -top -cum -nodecount=10 -focus=ConsumeMetrics \
    -hide="exporterhelper|WaitGroup|ConsumeMetricsFunc" v0166_metric.cpu.pprof
Duration: 15s, Total samples = 4.69s (31.26%)
      flat  flat%   sum%        cum   cum%
         0     0%     0%      3.84s 81.88%  .../loadbalancingexporter.(*metricExporterImp).ConsumeMetrics
         0     0%     0%      3.49s 74.41%  .../loadbalancingexporter.splitMetricsByMetricName
         0     0%     0%      3.39s 72.28%  .../loadbalancingexporter.appendMetricsByKey (inline)
     0.01s  0.21%  0.21%      3.39s 72.28%  .../internal/exp/metrics.Merge
         0     0%  0.21%      3.32s 70.79%  .../internal/exp/metrics/identity.OfResource
     0.07s  1.49%  1.71%      3.32s 70.79%  go.opentelemetry.io/collector/pdata/xpdata/xhash.MapHash
     0.21s  4.48%  6.18%      2.86s 60.98%  go.opentelemetry.io/collector/pdata/xpdata/xhash.(*hashWriter).writeMapHash
```

Because every pod emits the same two metric names (`http.server.request.count.0` and `container.cpu.usage.1`), `splitMetricsByMetricName` repeatedly hits `appendMetricsByKey` -> un-cached `internal/exp/metrics.Merge`, burning **72.28% of Collector CPU** re-hashing every already-merged pod resource on every insert. Always run a `-diff_base` canary profile before switching `routing_key` in production.

## Step 4: Mitigations and Configuration Tuning

Use this decision flow to pick the right fix for your workload and downstream requirements:

```mermaid
flowchart TD
    START["High Gateway CPU Under routing_key: streamID"] --> VER{"Collector Version below v0.162.0?"}
    VER -->|"Yes"| UPGRADE["Upgrade to v0.162.0+ (v0.166.0) for PR #49726 Merger + PR #51108 xhash"]
    UPGRADE --> REPROFILE["Re-capture 30s pprof CPU + allocs on canary"]
    VER -->|"No (v0.162.0+)"| NEED_STREAM{"Does downstream require per-stream sharding across backends?"}
    REPROFILE --> NEED_STREAM

    NEED_STREAM -->|"No: per-pod / per-target stickiness is enough"| USE_RES["Switch to routing_key: resource (2x lower CPU, 40% fewer allocs, zero fanout)"]
    NEED_STREAM -->|"Yes: single resource has huge cardinality needing multi-backend split"| PRUNE["Add OTTL transform processor before load_balancing to prune noisy attributes"]

    PRUNE --> TUNE["Cap outer sending_queue.batch max_size (2048-4096), test zstd/none compression, give GC CPU headroom + GOMEMLIMIT"]
    USE_RES --> TUNE
    TUNE --> VERIFY["Verify with pprof -diff_base and monitor cpu_ms per 1k dps"]
```

### 1. Upgrade to `v0.162.0+` (Ideally `v0.166.0`)

If your `pprof` trace shows `internal/exp/metrics.Merge` and `pkg/pdatautil.MapHash`, upgrading to `v0.162.0` or newer (`v0.166.0` is the current release) is the highest-leverage fix:

- **`v0.160.0`** (PR [#49726](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/49726)) replaces O(N^2) `metrics.Merge` in `ConsumeMetrics` with O(N) `metrics.NewMerger`.
- **`v0.162.0`** (PR [#51108](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/51108)) replaces `pdatautil.MapHash` with `xhash.MapHash`, removing quadratic `pcommon.Map.Get` linear scans on wide attribute maps.
- **`v0.153.0+`** renamed the component from `loadbalancing` to `load_balancing` (keeping `loadbalancing` as a deprecated alias). Update your YAML key to `load_balancing` during the upgrade.

### 2. Re-Evaluate Whether `routing_key: resource` Satisfies Downstream Stickiness

Ask why `routing_key: streamID` was selected originally. Most stateful metric processors - such as `cumulativetodelta`, Prometheus remote-write target sharding, or per-host staleness tracking - only require **every datapoint of a given time series to land on the same backend**. Because every time series emitted by a Kubernetes pod already shares that pod's `Resource` (including `k8s.pod.uid` or `k8s.pod.name`), `routing_key: resource` guarantees complete time-series stickiness while avoiding per-datapoint cloning and 4x resource-envelope fanout.

Keep `routing_key: streamID` only when a **single** `Resource` (for example, one giant central scrape target or load balancer with no per-pod resource split) produces more active series than one downstream collector replica can handle. Avoid `routing_key: metric` on high-pod-count fleets in `v0.166.0` because of `appendMetricsByKey`'s un-cached `metrics.Merge`.

### 3. Prune High-Cardinality and Unused Attributes Before `load_balancing`

Every attribute on a `Resource` or `DataPoint` increases both `xhash.MapHash` sort cost and `CopyKeyValueSlice` / `NewAnyValue_StringValue` heap churn. Use an OTTL `transform` processor upstream of `load_balancing` to strip noisy labels (such as `client.address`, `client.port`, unbounded `url.full`, or bulk `k8s.pod.labels.*`). If application SDKs are attaching trace or request IDs directly as metric attributes, move them out of labels altogether - see [replacing trace ID metric labels with Prometheus exemplars](https://oneuptime.com/blog/post/2026-12-04-replace-trace-id-metric-labels-with-prometheus-exemplars/view).

### 4. Right-Size Batching, Compression, and Kubernetes CPU Limits

Below is a production-hardened canary configuration (validated with `otelcol-contrib validate` on `v0.166.0`):

```yaml
extensions:
  pprof:
    endpoint: 127.0.0.1:1777
    block_profile_fraction: 0
    mutex_profile_fraction: 0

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
    limit_percentage: 75
    spike_limit_percentage: 20

  # Prune noisy attributes before load_balancing splits and hashes
  transform/prune_stream_attrs:
    error_mode: ignore
    metric_statements:
      - context: datapoint
        statements:
          - delete_key(attributes, "client.address")
          - delete_key(attributes, "client.port")
          - delete_key(attributes, "url.full")
      - context: resource
        statements:
          - delete_matching_keys(attributes, "^k8s\\.pod\\.labels\\..*")

exporters:
  load_balancing:
    routing_key: resource # Switch from streamID if per-pod stickiness suffices
    protocol:
      otlp:
        timeout: 10s
        compression: zstd # Faster than gzip at high resource fanout; use none on trusted local mesh
        tls:
          insecure: true
        # Keep queuing on the outer load_balancing exporter instead of duplicating per backend
        sending_queue:
          enabled: false
        retry_on_failure:
          enabled: false
    sending_queue:
      enabled: true
      num_consumers: 8
      queue_size: 500
      batch:
        flush_timeout: 200ms
        sizer: items
        min_size: 2048
        max_size: 4096
    retry_on_failure:
      enabled: true
      initial_interval: 1s
      max_interval: 30s
      max_elapsed_time: 5m
    resolver:
      k8s:
        service: otel-downstream-headless.observability
        ports:
          - 4317

service:
  extensions: [pprof]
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
      processors: [memory_limiter, transform/prune_stream_attrs]
      exporters: [load_balancing]
```

Three tuning rules that matter specifically when `streamID` stays enabled:

- **Cap `sending_queue.batch.max_size` (2,048 to 4,096 datapoints):** Letting an upstream `batch` processor glue 25,000+ datapoints into a single batch amplifies per-call `Merger` map allocations and GC pause spikes (and on `<= v0.159.0`, pushes O(N^2) runtime off a cliff). Using exporter-level queue batching also keeps sizing explicit; see [migrating Collector batching to exporter sending queues](https://oneuptime.com/blog/post/2026-12-01-migrate-collector-batching-exporter-sending-queues/view).
- **Disable inner `protocol.otlp.sending_queue` when the outer queue handles buffering:** Running queues on both layers doubles in-flight memory retention during downstream hiccups without improving routing throughput.
- **Give Go GC CPU headroom (avoid tight Kubernetes CPU `limits`):** Under `streamID`, Go allocates ~56 MB/s per 10k datapoints/sec. When a Kubernetes container's CFS CPU quota throttles Go's concurrent GC mark workers (`runtime.scanObject`), mutator goroutines hit GC assist stalls and OTLP latency spikes sharply. Pair generous CPU headroom (or remove tight CPU limits while keeping `requests` accurate) with `GOMEMLIMIT` set to roughly 80% of the pod's memory limit.

| Mitigation | Measured / Expected CPU Impact | Heap Allocation Impact | Downstream Stickiness Trade-Off | Key Caveat |
| --- | --- | --- | --- | --- |
| Upgrade `<= v0.159.0` -> `v0.166.0` | **-71% CPU** on `streamID` (`10.60s -> 3.03s` in lab) | **+20% allocs** (`Merger` identity maps) | None (identical stream routing) | Verify pod memory headroom for `Merger` maps and migrate `loadbalancing` -> `load_balancing` |
| Switch `streamID` -> `resource` (`v0.166.0`) | **-49% additional CPU** (`3.03s -> 1.54s`) | **-40% allocs** (`843 MB -> 510 MB`) | All streams of one pod share one backend | Uneven shard balance only if one monolithic resource generates most of your fleet's metrics |
| Switch `streamID` -> `metric` (`v0.166.0`) | **+56% WORSE CPU** on multi-pod fleets (`3.03s -> 4.74s`) | `-24% allocs` (`639 MB`) | All pods emitting one metric name hit one backend | Hits un-cached O(R^2) `metrics.Merge` in `appendMetricsByKey`; avoid until fixed upstream |
| Prune attributes with OTTL `transform` | Moderate reduction in `xhash.MapHash` + `CopyKeyValueSlice` | Directly reduces `NewAnyValue_StringValue` churn | Dropped attributes no longer distinguish streams | Confirm downstream alerts/dashboards do not group by removed keys |
| Cap batch `max_size` + `compression: zstd` / `none` | Cuts `compress/gzip` (`12.2%` CPU) + bounds per-call spikes | Smooths GC mark spikes under CFS limits | None | `compression: none` increases intra-cluster network bandwidth; only use within same AZ/mesh |

## Exporting Final Metrics and Collector Self-Telemetry to OneUptime

Once your downstream tier finishes stateful processing (or directly from the gateway tier if you do not need downstream sharding), forward both workload metrics and the Collector's own internal health metrics to [OneUptime](https://oneuptime.com/docs/en/telemetry/open-telemetry) over OTLP/HTTP using the `otlp_http` exporter (validated with `otelcol-contrib validate` on `v0.166.0`):

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317

processors:
  memory_limiter:
    check_interval: 1s
    limit_percentage: 75
    spike_limit_percentage: 20

exporters:
  otlp_http/oneuptime:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: "${env:ONEUPTIME_INGESTION_TOKEN}"
    compression: gzip
    sending_queue:
      enabled: true
      num_consumers: 8
      queue_size: 1000
      batch:
        flush_timeout: 5s
        sizer: items
        min_size: 4096
        max_size: 8192

service:
  telemetry:
    metrics:
      level: detailed
      readers:
        - periodic:
            interval: 15000
            exporter:
              otlp:
                protocol: http/protobuf
                endpoint: https://oneuptime.com/otlp/v1/metrics
                headers:
                  - name: x-oneuptime-token
                    value: "${env:ONEUPTIME_INGESTION_TOKEN}"
  pipelines:
    metrics:
      receivers: [otlp]
      processors: [memory_limiter]
      exporters: [otlp_http/oneuptime]
```

In OneUptime's [PromQL metric alerts](https://oneuptime.com/docs/en/telemetry/promql), build four early-warning monitors on the Collector's self-telemetry so cardinality creep shows up before pods start dropping batches:

- **Routing CPU efficiency:** Alert when CPU ms per 1,000 exported datapoints (`otelcol_process_cpu_seconds` divided by `otelcol_exporter_sent_metric_points`) climbs >50% above your `pprof`-verified baseline.
- **Allocation churn:** Alert when `rate(otelcol_process_runtime_total_alloc_bytes[5m])` jumps disproportionately to datapoint volume, which catches new high-cardinality attributes hitting `cloneMetricWithoutType`.
- **Queue saturation:** Alert when `otelcol_exporter_queue_size / otelcol_exporter_queue_capacity > 0.7` for 5 minutes.
- **Backend failures:** Alert on any sustained increase in `otelcol_loadbalancer_backend_outcome{success="false"}` or sudden spikes in `otelcol_loadbalancer_num_backend_updates`.

## Key Takeaways

- **Check your version first:** On `otelcol-contrib <= v0.159.0`, `routing_key: streamID` suffers from O(N^2) identity re-hashing inside `internal/exp/metrics.Merge` ([issue #49725](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49725)). Upgrading to `v0.162.0+` (`v0.166.0`) delivers both PR [#49726](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/49726) (`metrics.Merger`) and PR [#51108](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/51108) (`xhash.MapHash`), cutting `streamID` CPU by ~3.5x in our 10k dps/s lab benchmark.
- **Profile safely on one canary pod:** Bind `extension/pprof` strictly to `127.0.0.1:1777`, omit `save_to_file`, tunnel with `kubectl port-forward`, and always compare candidate changes with `go tool pprof -diff_base` plus synchronized `/metrics` snapshots.
- **Do not assume `routing_key: metric` is cheaper on `v0.166.0`:** Because `appendMetricsByKey` still invokes un-cached `internal/exp/metrics.Merge`, multi-pod workloads sharing a small set of metric names can burn **more** CPU under `routing_key: metric` than under `streamID`.
- **Use `routing_key: resource` whenever per-pod stickiness is sufficient:** It eliminates per-datapoint deep cloning, `Merger` map churn, and `ResourceMetrics` serialization fanout - cutting `v0.166.0` CPU by half and heap allocations by 40% compared to `streamID`.
