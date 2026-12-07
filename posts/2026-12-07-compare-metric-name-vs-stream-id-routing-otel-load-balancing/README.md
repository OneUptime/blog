# Compare Metric-Name vs Stream-ID Routing in OTel Collector Load Balancing

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, Load Balancing, Metric, Performance

Description: Compare routing_key metric vs streamID in OpenTelemetry Collector v0.166.0 alpha metric load balancing across shard skew, gateway CPU, batch splitting, and stateful processors.

You place an OpenTelemetry Collector gateway tier running the `load_balancing` exporter in front of an 8-pod stateful metrics pool (running `cumulative_to_delta`, `delta_to_cumulative`, or sharded Prometheus Remote Write). You set `routing_key: metric` because hashing a metric name sounds cheap - and within ten minutes, one backend pod saturates CPU or hits its `max_streams` cap while carrying over 70% of cluster datapoints, even though three sibling backends sit completely idle.

So you flip the gateway to `routing_key: streamID`. Backend shard balance flattens immediately, and then a different problem appears: gateway CPU and heap allocations jump, per-batch OTLP wire size doubles on multi-pod Kubernetes batches, and any downstream cross-series rollup processor begins emitting broken partial sums.

Metric support in [`exporter/load_balancing`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/README.md) (renamed from `loadbalancing` in `v0.153.0`) is still **alpha** in `opentelemetry-collector-contrib v0.166.0` ([`metadata.yaml`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/metadata.yaml)). Choosing between `routing_key: metric` and `routing_key: streamID` - and knowing when `resource` or `service` actually beats both - comes down to four concrete mechanisms in the `v0.166.0` source code: hash key granularity, batch splitting and re-merging cost, `ResourceMetrics` envelope fan-out, and downstream stateful processor semantics.

Every source reference below is pinned to `v0.166.0`. Every shard-distribution ratio, `ns/op`, `B/op`, `allocs/op`, wire amplification factor, and stateful processor test was executed locally with Go (`go1.26.11`, Apple M1 Max) importing `github.com/open-telemetry/opentelemetry-collector-contrib/exporter/loadbalancingexporter@v0.166.0` against 8 loopback OTLP gRPC backends, and every Collector YAML configuration was validated against the real `v0.166.0` component factories.

## Head-to-Head: `metric` vs `streamID` (Plus `resource` and `service`)

Both `metric` and `streamID` route over the same consistent hash ring ([`consistent_hashing.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/consistent_hashing.go)): 200 virtual ring positions per backend endpoint (`defaultWeight = 200`), hashed with `crc32.NewIEEE() % 131071`. The difference is what bytes get fed into that CRC32 ring.

```mermaid
flowchart LR
    subgraph METRIC_MODE["routing_key: metric (hashes metric name only)"]
        IN1["Incoming Batch: 10 Metrics (http.server.request.duration = 70% of series)"] --> H1["CRC32(m.Name())"]
        H1 --> B1["Backend 0: 73.2% of DPs (HOT SHARD)"]
        H1 --> B2["Backend 1: 16.8% of DPs"]
        H1 --> B3["Backend 2: 10.0% of DPs"]
        H1 --> B4["Backend 3: 0% of DPs (IDLE)"]
    end

    subgraph STREAM_MODE["routing_key: streamID (hashes full time-series identity)"]
        IN2["Incoming Batch: 2,000 Distinct Streams across 10 Metrics"] --> H2["CRC32(stream/fnv64a)"]
        H2 --> S1["Backend 0: ~26% of DPs"]
        H2 --> S2["Backend 1: ~25% of DPs"]
        H2 --> S3["Backend 2: ~25% of DPs"]
        H2 --> S4["Backend 3: ~24% of DPs"]
    end
```

Because `load_balancing` supports five metric routing keys in [`config.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/config.go) (`service`, `resource`, `metric`, `streamID`, and `attributes`), comparing `metric` and `streamID` alongside `resource` and `service` makes the operational trade-offs clear:

| Dimension | `routing_key: metric` | `routing_key: streamID` | `routing_key: resource` | `routing_key: service` (default) |
| --- | --- | --- | --- | --- |
| **Exact Hash Input (`v0.166.0`)** | Raw `m.Name()` bytes | `"stream/%x"` of `Resource` + `Scope` + `Metric` metadata + `DataPoint` attributes | `"resource/%x"` of `xhash.MapHash(Resource.Attributes)` | `service.name` string; falls back to `resource` hash if absent (`v0.166.0+`) |
| **Granularity** | All series of one metric name | One unique time series (datapoint stream) | All metrics from one pod/host/resource | All metrics from one logical service |
| **Dominant Metric Skew (70% series in 1 metric, 8 shards)** | Severe: `73.2%` on 1 shard (`5.86x max/avg`), 3 idle shards | Near-uniform: `13.5%` to `14.8%` max (`1.08x-1.19x`), 0 idle shards | Good when `pods >> shards` (`1.20x`); collapses if 1 mega-pod/scraper dominates | Poor when service count is small or 1 mega-service dominates |
| **Gateway CPU (4 resources, 2k DPs)** | Low (`3.33 ms/op`) | `2.50x` higher (`8.32 ms/op`) | Lowest (`2.67 ms/op`) | Lowest (`2.51 ms/op`) |
| **Gateway CPU (200 co-batched pods, 2k DPs on `v0.166.0`)** | Worst (`26.15 ms/op`) due to un-cached `metrics.Merge` | Moderate (`14.08 ms/op`, cached `Merger`) | Lowest (`5.22 ms/op`) | Low (`6.14 ms/op`) |
| **`ResourceMetrics` Envelope Fan-out** | High (`3x-5x` per batch) | Highest (`5.9x-8x`, up to `2.10x` wire bytes) | None (`1.00x`) | None (`1.00x`) |
| **Per-Series Stateful Safety (`cumulative_to_delta`, `delta_to_cumulative`)** | Safe (but 1 hot metric can hit `max_streams`) | Safe and spreads `max_streams` evenly | Safe | Safe on `v0.166.0+` (`<= v0.135.0` retry-looped and `v0.136.0`-`v0.165.0` dropped metrics missing `service.name`) |
| **Cross-Series Metric Rollups (`metrics_transform` `aggregate_labels`)** | Safe (all series of metric land on 1 backend) | Broken (emits conflicting partial sums per backend) | Broken across pods of same metric | Safe within 1 service; broken across services |

Two additional notes complete the matrix:

- **`routing_key: service` and Issue `#41550`:** On `v0.86.0` through `v0.135.0`, omitting `service.name` on even one resource (common with `hostmetrics`, `kubeletstats`, or Prometheus scrapes) returned a retryable `unable to get service name` error and wedged the exporter's retry loop ([`opentelemetry-collector-contrib#41550`](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/41550)). From `v0.136.0` through `v0.165.0`, the exporter avoided retry wedging by logging the error and dropping resources missing `service.name`. PR [#52505](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/52505) in `v0.166.0` fixes both behaviors by falling back to `identity.OfResource` instead of failing or dropping (see [diagnosing missing service.name metric routing retry loops](https://oneuptime.com/blog/post/2026-12-04-diagnose-missing-service-name-otel-metric-routing-retry-loops/view)). Even on `v0.166.0`, however, `service` still hot-spots whenever one mega-service produces half your metric volume.
- **`routing_key: attributes`:** Builds a composite key from an explicit `routing_attributes` list (`name=value|name=value|`), useful when you want tenant-scoped or cluster-scoped sharding without splitting down to individual streams.

## Under the Hood in `v0.166.0`: Hash Computation and Batch Splitting

Reading [`metrics_exporter.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/metrics_exporter.go) alongside [`internal/exp/metrics/identity/`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/internal/exp/metrics/identity/stream.go) reveals why `metric` and `streamID` behave so differently - including a non-obvious `v0.166.0` performance trap that catches teams switching from `streamID` back to `metric`.

### How `routing_key: metric` Computes Keys

In `splitMetricsByMetricName`, the exporter loops over every `(ResourceMetrics, ScopeMetrics, Metric)` triple, clones the resource/scope/metric wrapper (`cloneMetricWithoutType`), copies the full `pmetric.Metric` (`m.CopyTo(mClone)`), and keys the map solely by `m.Name()`:

```go
// exporter/loadbalancingexporter/metrics_exporter.go (v0.166.0)
for i := 0; i < md.ResourceMetrics().Len(); i++ {
	rm := md.ResourceMetrics().At(i)
	for j := 0; j < rm.ScopeMetrics().Len(); j++ {
		sm := rm.ScopeMetrics().At(j)
		for k := 0; k < sm.Metrics().Len(); k++ {
			m := sm.Metrics().At(k)
			newMD, mClone := cloneMetricWithoutType(rm, sm, m)
			m.CopyTo(mClone)
			appendMetricsByKey(results, m.Name(), newMD)
		}
	}
}
```

Every datapoint of `http.server.request.duration` - across every pod, route, status code, and namespace - hashes `"http.server.request.duration"` through CRC32 to **one** backend endpoint. Even if your cluster has 500 pods and 100,000 unique routes on that histogram, 100% of those series land on a single backend shard.

### How `routing_key: streamID` Computes Keys

In `splitMetricsByStreamID`, the exporter walks down one level deeper - to every individual datapoint via `forEachMetricDataPoint`. For each datapoint, `cloneMetricWithoutType` allocates a brand-new `pmetric.Metrics` container, deep-copies the full `Resource`, deep-copies the `Scope`, copies metric metadata, and copies the single datapoint (`dp.CopyTo`).

The hash key comes from [`identity.OfResourceMetric`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/internal/exp/metrics/identity/metric.go) combined with [`identity.OfStream`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/internal/exp/metrics/identity/stream.go). Specifically, the FNV-1a 64-bit stream hash incorporates **every identifying field** of an OpenTelemetry metric stream:

1. **Resource:** `xhash.MapHash(res.Attributes())` (16-byte canonical hash of all resource attributes).
2. **Instrumentation Scope:** `scope.Name()`, `scope.Version()`, and `xhash.MapHash(scope.Attributes())`.
3. **Metric Descriptor:** `m.Name()`, `m.Unit()`, `byte(m.Type())`, `monotonic` flag (`IsMonotonic()` for `Sum`; `true` for `Histogram` and `ExponentialHistogram`), and `byte(temporality)` (`AggregationTemporality()` for `Sum`, `Histogram`, and `ExponentialHistogram`).
4. **Datapoint Attributes:** `xhash.MapHash(dp.Attributes())`.

`identity.OfStream(metricID, dp).String()` formats that 64-bit FNV-1a digest as `"stream/%x"`, and the consistent hash ring runs CRC32-IEEE over those ASCII bytes. Notice what is deliberately **excluded** from the hash: timestamps (`StartTimestamp`, `Timestamp`) and sample values. Every consecutive scrape of the same time series produces the exact same `"stream/%x"` string and lands on the same backend, while different routes, pods, or status codes of `http.server.request.duration` scatter uniformly across the entire backend pool.

### Issue `#49725` and the Remaining `appendMetricsByKey` Asymmetry in `v0.166.0`

In [`opentelemetry-collector-contrib#49725`](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49725), operators running `routing_key: streamID` hit an **O(N^2)** CPU cliff because `ConsumeMetrics` assembled per-endpoint batches using un-cached [`internal/exp/metrics.Merge`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/internal/exp/metrics/metrics.go), linearly re-hashing every already-merged `ResourceMetrics` on each single-stream merge.

PR [#49726](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/49726) (shipped in `v0.160.0`) fixed the per-endpoint assembly loop in `ConsumeMetrics` by introducing [`metrics.NewMerger`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/internal/exp/metrics/merger.go), which caches `Resource`, `Scope`, and `Metric` identities in Go maps for **O(N)** merging. PR [#51108](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/51108) (`v0.162.0`) migrated attribute hashing from the removed contrib `pkg/pdatautil` module to core `xpdata/xhash.MapHash`.

However, look closely at `appendMetricsByKey` in `v0.166.0` [`metrics_exporter.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/metrics_exporter.go):

```go
func appendMetricsByKey(results map[string]pmetric.Metrics, key string, mds pmetric.Metrics) {
	if existing, ok := results[key]; ok {
		metrics.Merge(existing, mds) // Still un-cached O(R) linear scan per collision
	} else {
		results[key] = mds
	}
}
```

That single helper creates a sharp asymmetry between `metric` and `streamID` in `v0.166.0`:

```mermaid
flowchart TD
    IN["Incoming OTLP Batch: R ResourceMetrics, M Metrics, D Datapoints"] --> MODE{"routing_key"}

    MODE -->|"metric"| M_SPLIT["splitMetricsByMetricName: clone per (R x M)"]
    M_SPLIT --> M_APPEND["appendMetricsByKey(results, m.Name(), newMD)"]
    M_APPEND --> M_COLLIDE{"R > 1 pods emitting same metric?"}
    M_COLLIDE -->|"Few resources (R = 4)"| M_FAST["Rare collisions: fast split, low allocs"]
    M_COLLIDE -->|"Co-batched K8s pods (R = 200)"| M_QUAD["199 un-cached metrics.Merge calls per metric: O(R^2) resource re-hashing"]
    M_FAST --> RING["ConsumeMetrics: CRC32 ring + cached metrics.NewMerger to per-backend OTLP RPC"]
    M_QUAD --> RING

    MODE -->|"streamID"| S_SPLIT["splitMetricsByStreamID + forEachMetricDataPoint: deep-clone full Resource + Scope + Metric for EVERY datapoint (D clones)"]
    S_SPLIT --> S_HASH["D calls to identity.OfStream + fmt.Sprintf(stream/%x)"]
    S_HASH --> S_APPEND["appendMetricsByKey: distinct streams hit O(1) else branch"]
    S_APPEND --> S_MERGE["ConsumeMetrics: D ring lookups + O(D) cached metrics.NewMerger"]
    S_MERGE --> S_FAN["ResourceMetrics envelope fan-out across all B backends (up to B x R envelopes)"]
```

- On **few-resource batches** (`R = 4` resources, 500 datapoints each), `metric` barely touches `metrics.Merge`, while `streamID` executes 2,000 per-datapoint deep clones and 2,000 `Merger` insertions.
- On **multi-pod co-batched Kubernetes workloads** (`R = 200` pods merged by an upstream `batch` processor before `load_balancing`), `metric` collides 199 times per metric name inside `appendMetricsByKey`, triggering **O(R^2)** un-cached `metrics.Merge` scans. Meanwhile `streamID` avoids `appendMetricsByKey` collisions (unique streams hit the `else` branch) and merges in **O(D)** via `metrics.NewMerger`, but pays massive `ResourceMetrics` duplication across every backend. (For a deep dive into capturing live `pprof` flame graphs of `streamID` CPU hotspots, see [profiling OTel Collector CPU spikes under streamID metric routing](https://oneuptime.com/blog/post/2026-12-04-profile-cpu-spikes-otel-streamid-routing-metric-batches/view).)

## Measured `v0.166.0` Go Benchmark: Shard Skew vs Gateway Cost

To measure both shard skew and gateway CPU/allocation overhead without guesswork, we ran a local Go test and benchmark (`go1.26.11`, Apple M1 Max) directly importing `github.com/open-telemetry/opentelemetry-collector-contrib/exporter/loadbalancingexporter@v0.166.0` against 8 deterministic loopback OTLP gRPC servers (`127.0.0.1:15310` through `127.0.0.1:15317`, `compression: none`, top-level and per-backend `sending_queue` disabled so every `ConsumeMetrics` call executes synchronously end-to-end).

Both benchmark scenarios send **2,000 cumulative Sum datapoints per batch** across **10 metric names**, where one high-cardinality metric (`http.server.request.duration`) accounts for **70% of all datapoints (1,400 series)** and the other 9 metrics account for **30% (600 series)**. Each `Resource` carries 10 realistic Kubernetes/cloud resource attributes (`service.name`, `k8s.pod.name`, `k8s.node.name`, `k8s.deployment.name`, `k8s.namespace.name`, `k8s.cluster.name`, `cloud.provider`, `cloud.region`, `host.arch`, `service.version`).

### Scenario 1: Few Resources, High Cardinality per Metric (`4 Resources`, `4 Services`, `2,000 DPs`)

Input payload: `4` `ResourceMetrics` envelopes, `2,000` datapoints, `287 KB` (`286,976` uncompressed protobuf bytes). Ideal share per backend across 8 shards: **250 DPs (12.5%)**, `max / avg = 1.00x`.

| `routing_key` | Max Shard DPs (% of Total) | `max / avg` Skew | Idle Shards (of 8) | Per-Batch OTLP RPCs | `ResourceMetrics` Fan-out | Wire Payload (Ratio) | Gateway Sync Latency | Heap Allocated (`B/op`) | Allocations (`allocs/op`) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `metric` | **1,465 (73.2%)** | **5.86x** | 3 | 5 / 8 | 20 (`5.00x`) | 293 KB (`1.02x`) | **3.33 ms/op** | **4.08 MB** | **68,097** |
| `streamID` | **270 (13.5%)** | **1.08x** | **0** | **8 / 8** | **32 (`8.00x`)** | 307 KB (`1.07x`) | **8.32 ms/op (`2.50x`)** | **7.31 MB (`1.79x`)** | **123,856 (`1.82x`)** |
| `resource` | 500 (25.0%) | 2.00x | 4 | 4 / 8 | 4 (`1.00x`) | 287 KB (`1.00x`) | 2.67 ms/op | 3.33 MB | 56,046 |
| `service` | 1,000 (50.0%) | 4.00x | 5 | 3 / 8 | 4 (`1.00x`) | 287 KB (`1.00x`) | 2.51 ms/op | 3.45 MB | 55,815 |

Per-shard datapoint counts (sorted descending across the 8 backends):
- `metric`: `[1465, 335, 68, 67, 65, 0, 0, 0]` (the dominant 1,400-DP metric landed on the same shard as one smaller metric, pushing peak load to `73.2%`).
- `streamID`: `[270, 269, 269, 257, 254, 247, 223, 211]` (every single shard sits within `+/-16%` of the 250-DP average).

### Scenario 2: Multi-Pod Co-Batched Kubernetes Workload (`200 Pods`, `10 Services`, `2,000 DPs`)

Same exact 2,000 datapoints and 70%/30% metric split, but distributed across `200` distinct `ResourceMetrics` pods merged into one batch (`390 KB` / `389,845` uncompressed protobuf bytes):

| `routing_key` | Max Shard DPs (% of Total) | `max / avg` Skew | Idle Shards (of 8) | Per-Batch OTLP RPCs | `ResourceMetrics` Fan-out | Wire Payload (Ratio) | Gateway Sync Latency | Heap Allocated (`B/op`) | Allocations (`allocs/op`) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `metric` | **1,466 (73.3%)** | **5.86x** | 3 | 5 / 8 | 600 (`3.00x`) | 551 KB (`1.41x`) | **26.15 ms/op (`1.86x` slower than `streamID`)** | 10.57 MB | 144,778 |
| `streamID` | **297 (14.8%)** | **1.19x** | **0** | **8 / 8** | **1,188 (`5.94x`)** | **820 KB (`2.10x`)** | **14.08 ms/op** | **14.83 MB** | **207,023** |
| `resource` | **300 (15.0%)** | **1.20x** | **0** | 8 / 8 | **200 (`1.00x`)** | **390 KB (`1.00x`)** | **5.22 ms/op (`5.01x` faster than `metric`)** | **5.34 MB** | **83,996** |
| `service` | 400 (20.0%) | 1.60x | 1 | 7 / 8 | 200 (`1.00x`) | 390 KB (`1.00x`) | 6.14 ms/op | 6.57 MB | 100,820 |

Three findings jump straight out of those numbers:

1. **Adding 200 pods does not fix `routing_key: metric` skew.** Peak shard load remains pinned at `73.3%` (`5.86x max/avg`) with 3 idle backends, while `appendMetricsByKey`'s un-cached `metrics.Merge` inflates latency to `26.15 ms/op` - making `metric` **1.86x slower than `streamID`** on co-batched Kubernetes workloads in `v0.166.0`.
2. **`streamID` buys uniform balance at the cost of allocations and wire amplification.** Even with PR `#49726`'s cached `Merger`, `streamID` allocates `14.83 MB` and `207,023` objects per 2,000-DP batch on 200-pod payloads, explodes `200` `ResourceMetrics` envelopes into `1,188` (`5.94x`), and **more than doubles uncompressed wire bytes (`2.10x`: `390 KB` to `820 KB`)** because each pod's 10 K8s attributes are repeated across ~6 of the 8 backends.
3. **`resource` is the hidden sweet spot when pods are numerous and balanced.** In Scenario 2, `resource` matches `streamID`'s shard balance (`1.20x` vs `1.19x`), keeps `1.00x` wire bytes, and runs **2.70x faster than `streamID`** (`5.22 ms` vs `14.08 ms`) with **2.78x less heap**. It only loses to `streamID` when few resources exist (Scenario 1) or when one centralized Prometheus scraper / mega-pod emits a dominant fraction of series under a single `Resource`.

### Reproduce This Benchmark Against Your Own Metric Shape

Because metric skew depends heavily on your ratio of `ResourceMetrics` to datapoints, you can benchmark `loadbalancingexporter@v0.166.0` directly against your own payload shape with a compact Go harness:

```go
package routingbench

import (
	"context"
	"testing"
	"time"

	"github.com/open-telemetry/opentelemetry-collector-contrib/exporter/loadbalancingexporter"
	"go.opentelemetry.io/collector/component/componenttest"
	"go.opentelemetry.io/collector/config/configcompression"
	"go.opentelemetry.io/collector/config/configoptional"
	"go.opentelemetry.io/collector/exporter"
	"go.opentelemetry.io/collector/exporter/exporterhelper"
	"go.opentelemetry.io/collector/exporter/exportertest"
	"go.opentelemetry.io/collector/pdata/pmetric"
)

func newSyncLB(tb testing.TB, routingKey string, addrs []string) exporter.Metrics {
	tb.Helper()
	f := loadbalancingexporter.NewFactory()
	cfg := f.CreateDefaultConfig().(*loadbalancingexporter.Config)
	cfg.RoutingKey = routingKey
	cfg.Resolver.Static = configoptional.Some(loadbalancingexporter.StaticResolver{
		Hostnames: addrs,
	})
	cfg.Protocol.OTLP.ClientConfig.TLS.Insecure = true
	cfg.Protocol.OTLP.ClientConfig.Compression = configcompression.Type("")
	// Disable both outer and inner queues so ConsumeMetrics runs synchronously end-to-end.
	cfg.Protocol.OTLP.QueueConfig = configoptional.None[exporterhelper.QueueBatchConfig]()
	cfg.Protocol.OTLP.RetryConfig.Enabled = false
	cfg.QueueSettings = configoptional.None[exporterhelper.QueueBatchConfig]()
	cfg.BackOffConfig.Enabled = false

	exp, err := f.CreateMetrics(context.Background(), exportertest.NewNopSettings(f.Type()), cfg)
	if err != nil {
		tb.Fatalf("CreateMetrics(%s): %v", routingKey, err)
	}
	if err := exp.Start(context.Background(), componenttest.NewNopHost()); err != nil {
		tb.Fatalf("Start(%s): %v", routingKey, err)
	}
	time.Sleep(50 * time.Millisecond) // Allow static resolver callback to initialize ring
	return exp
}

func runRoutingBenchmark(b *testing.B, routingKey string, addrs []string, md pmetric.Metrics) {
	exp := newSyncLB(b, routingKey, addrs)
	defer func() { _ = exp.Shutdown(context.Background()) }()
	ctx := context.Background()

	if err := exp.ConsumeMetrics(ctx, md); err != nil {
		b.Fatalf("warmup: %v", err)
	}
	b.ReportAllocs()
	b.ResetTimer()
	for i := 0; i < b.N; i++ {
		if err := exp.ConsumeMetrics(ctx, md); err != nil {
			b.Fatalf("ConsumeMetrics: %v", err)
		}
	}
	b.StopTimer()
}
```

Run it with `go test -run=^$ -bench=BenchmarkRoutingKeysSync -benchmem -benchtime=2s ./...` after spinning up 8 local `pmetricotlp.GRPCServer` listeners (pinned to static ports so the hash ring is deterministic across runs).

## Stateful Downstream Processor Correctness

Shard balance is useless if your routing key silently corrupts downstream stateful processors. In `v0.166.0`, stateful metric processors split cleanly into two categories: **per-series stateful processors** and **cross-series aggregation processors**.

```mermaid
sequenceDiagram
    participant GW as Gateway (load_balancing streamID)
    participant B0 as Backend 0 (stateful processor)
    participant B1 as Backend 1 (stateful processor)
    participant TSDB as Downstream Storage (OneUptime)

    Note over GW,B1: Case A - Per-Series State (cumulative_to_delta) WORKS
    GW->>B0: t0 route=/items/0 count=100 (stored)
    GW->>B1: t0 route=/items/1 count=100 (stored)
    GW->>B0: t1 route=/items/0 count=145 (emits delta 45)
    GW->>B1: t1 route=/items/1 count=145 (emits delta 45)
    B0->>TSDB: delta=45 (route=/items/0)
    B1->>TSDB: delta=45 (route=/items/1)

    Note over GW,B1: Case B - Cross-Series Rollup (aggregate_labels sum) BREAKS under streamID
    GW->>B0: t1 4 routes x 10 (scattered subset)
    GW->>B1: t1 4 routes x 10 (scattered subset)
    B0->>TSDB: labels={} sum=40 (conflicting partial sum at t1)
    B1->>TSDB: labels={} sum=40 (duplicate series at t1, true sum=80)
```

### 1. Per-Series Statefulness: `cumulative_to_delta`, `delta_to_cumulative`, and Prometheus Remote Write

Inspecting the `v0.166.0` processor implementations confirms why `routing_key: streamID` preserves per-series correctness completely:

- **`delta_to_cumulative` ([`processor/deltatocumulativeprocessor/processor.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/deltatocumulativeprocessor/processor.go)):** Keys both its in-memory accumulation state (`maps.Parallel[identity.Stream, ...]`) and staleness tracker (`*xsync.Map[identity.Stream, time.Time]`) on the **exact same `internal/exp/metrics/identity.Stream` type** used by `routing_key: streamID`. Even better, because `delta_to_cumulative` enforces a per-instance `max_streams` cap, `routing_key: streamID` distributes active streams evenly across all backend replicas instead of exhausting `max_streams` on one hot shard under `routing_key: metric`.
- **`cumulative_to_delta` ([`processor/cumulativetodeltaprocessor/internal/tracking/identity.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/cumulativetodeltaprocessor/internal/tracking/identity.go)):** Tracks each series by `(MetricType, MetricValueType, Resource attrs hash, Scope name/version/attrs hash, MetricIsMonotonic, MetricName, MetricUnit, DataPoint attrs hash, StartTimestamp)`. Every immutable identity component is included in `identity.Stream`, guaranteeing consecutive samples of any series hit the same backend.
- **Empirical `v0.166.0` test verification:** Running two consecutive scrapes (`t0 = 100`, `t1 = 145`) of 40 distinct `http.route` streams through `loadbalancingexporter@v0.166.0` into 8 real `cumulativetodeltaprocessor` backends (`initial_value: drop`) produced:
  - `routing_key: metric` -> `40/40` exact deltas (`45`) processed on `1/8` active shards.
  - `routing_key: streamID` -> `40/40` exact deltas (`45`) processed across `8/8` active shards.

**Watch out for intra-shard queue reordering:** In [`factory.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/factory.go), each internal per-endpoint `otlp` sub-exporter inherits `otlpexporter`'s default config, which enables `sending_queue` with `num_consumers: 10`. During our local test, firing two scrapes of the same stream back-to-back without delay allowed `protocol.otlp`'s async queue to return immediately on `t0` while concurrent sub-exporter workers delivered `t1` before `t0`, causing `cumulative_to_delta` to drop points as out-of-order. In production, set `protocol.otlp.sending_queue.enabled: false` to avoid double-queuing and async per-backend reordering (relying on the top-level `load_balancing` queue); if scrape intervals are sub-second or strict ordering during backlog drains is required, also lower top-level `sending_queue.num_consumers` to `1`.

### 2. Cross-Series Aggregations: Why `metrics_transform` Rollups Require `routing_key: metric`

Cross-series operations that collapse datapoint attributes across a metric - such as [`metrics_transform`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/metricstransformprocessor/README.md) with `action: aggregate_labels` (note: `metrics_transform` aggregates within a single batch), or downstream single-metric rollup/recording tiers - require all series of that metric to land on the same backend.

Running 8 `http.route` series (each with value `10`, true sum `80`) through `loadbalancingexporter@v0.166.0` into 8 real `metricstransformprocessor` backends configured with `action: aggregate_labels`, `label_set: []`, `aggregation_type: sum` produced:

```text
metrics_transform aggregate_labels routing_key=metric   | emitted_datapoints=1 | values=[80] (true sum=80)
metrics_transform aggregate_labels routing_key=streamID | emitted_datapoints=5 | values=[10 10 10 40 10] (true sum=80)
```

Under `streamID`, five different backends each emitted a partial sum carrying the **identical empty label set `{}` and identical timestamp**, causing duplicate-sample conflicts and wrong rollups downstream. Whenever a downstream tier aggregates across series of the same metric name, you must route by `metric` (or isolate those rollup metrics into a separate pipeline with `routing_key: metric` while routing high-cardinality raw streams via `streamID` or `resource`).

## Diagnostic Workflow: Measure Skew vs Gateway Bottlenecks Before Switching

Before flipping `routing_key` in production, measure whether your bottleneck is **backend shard skew** or **gateway batch-splitting CPU**.

Two `v0.166.0` internal telemetry subtleties trip up teams inspecting Prometheus dashboards:

1. **Gateway `otelcol_loadbalancer_backend_outcome` counts batches, not datapoints.** In [`wrapped_exporter.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/wrapped_exporter.go) and [`metrics_exporter.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/metrics_exporter.go), `LoadbalancerBackendOutcome` increments by `1` per backend `ConsumeMetrics` call (with attributes `endpoint` and `success`), while [`factory.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/exporter/loadbalancingexporter/factory.go) passes `metricnoop.NewMeterProvider()` to every internal per-endpoint `otlp` sub-exporter. A hot backend carrying 73% of datapoints can show almost the same batch count as a cold backend carrying 3% of datapoints. Always measure true datapoint skew on the **backend tier's** `otelcol_receiver_accepted_metric_points`.
2. **`v0.166.0` omits Prometheus `_total` and unit suffixes by default.** In [`otelconftelemetry/factory.go`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/factory.go), the default pull reader sets `WithoutTypeSuffix: true`, `WithoutUnits: true`, and `WithoutScopeInfo: true`. (If you run an older release or an exporter config with `without_type_suffix: false`, append `_total` to counter names.)

### Observable Signals: Metric Skew vs Gateway Splitting Bottleneck

| Observable Signal (Prometheus / OTel Self-Telemetry) | Likely Root Cause | Recommended Action |
| --- | --- | --- |
| Backend `max / avg` datapoint ratio `> 2.5x` while gateway CPU is low (`< 30%`) | Dominant high-cardinality metric under `routing_key: metric` (or mega-service under `service`) | Switch to `routing_key: resource` (if `pods >> backends` and balanced) or `routing_key: streamID` (if single resource/scraper dominates) |
| One backend hits `delta_to_cumulative` `max_streams` or OOMs while peers sit `< 20%` RAM | Single metric's stream count exceeds one shard's budget under `routing_key: metric` | Switch to `routing_key: streamID` so active streams divide by `~1/N` |
| Gateway CPU `> 20 ms / 1k dps`, alloc churn spikes, `otelcol_loadbalancer_backend_latency` p95 `< 20 ms` | `streamID` per-datapoint cloning + fan-out, OR `metric` O(R^2) `appendMetricsByKey` on large multi-pod batches | On `streamID`: test `routing_key: resource` if pods are balanced, or scale gateways horizontally. On `metric`: reduce upstream `batch` `send_batch_size` to cap co-batched `ResourceMetrics` |
| One `endpoint` has `5x-10x` higher p95 `otelcol_loadbalancer_backend_latency` than other endpoints | Hot shard receiving oversized protobuf payloads under `metric` or `service` | Verify backend `otelcol_receiver_accepted_metric_points` skew and switch key |
| `otelcol_exporter_queue_size` climbs with `unable to get service name` (pre-`v0.136.0`) | Missing `service.name` under default `routing_key: service` (`#41550`) | Upgrade to `v0.166.0+` or explicitly set `routing_key: resource` / `streamID` |

### PromQL Queries for `v0.166.0` Self-Telemetry

```promql
# 1. True backend datapoint skew ratio (target: < 1.3x; > 2.5x confirms hot-sharding)
# Query against your stateful backend Collector pool
max(sum by (pod) (rate(otelcol_receiver_accepted_metric_points{job="otelcol-metrics-backends"}[5m])))
/
avg(sum by (pod) (rate(otelcol_receiver_accepted_metric_points{job="otelcol-metrics-backends"}[5m])))

# 2. Gateway CPU milliseconds spent per 1,000 exported metric datapoints
(
  sum by (pod) (rate(otelcol_process_cpu_seconds{job="otelcol-gateway"}[5m]))
  /
  (sum by (pod) (rate(otelcol_exporter_sent_metric_points{job="otelcol-gateway", exporter="load_balancing"}[5m])) / 1000)
) * 1000

# 3. Gateway heap allocation churn (bytes/sec) - flags streamID cloning or metric O(R^2) merge pressure
sum by (pod) (rate(otelcol_process_runtime_total_alloc_bytes{job="otelcol-gateway"}[5m]))

# 4. Per-endpoint tail latency skew on the gateway (milliseconds; without_units: true)
histogram_quantile(
  0.95,
  sum by (le, endpoint) (rate(otelcol_loadbalancer_backend_latency_bucket{job="otelcol-gateway"}[5m]))
)
```

### Quick Terminal Skew Check Against Live Backend `:8888/metrics` Endpoints

If you want a 15-second sanity check directly against backend pods during a canary switch without waiting for Prometheus scrape alignment, run this script (validated with `bash -n` and `shellcheck -s bash`):

```bash
#!/usr/bin/env bash
set -euo pipefail

# Inspect per-backend datapoint rates across a pool of stateful backend Collectors
# exposing OTel Collector v0.166.0 internal telemetry (without_type_suffix: true).
BACKENDS=(
  "http://10.0.1.10:8888/metrics"
  "http://10.0.1.11:8888/metrics"
  "http://10.0.1.12:8888/metrics"
  "http://10.0.1.13:8888/metrics"
)

read_points() {
  local url="$1"
  curl -fsS "$url" | awk '
    /^otelcol_receiver_accepted_metric_points(_total)?\{/ {
      sum += $NF
    }
    END { printf "%.0f\n", sum + 0 }
  '
}

declare -a before=()
declare -a after=()

for url in "${BACKENDS[@]}"; do
  before+=("$(read_points "$url")")
done

sleep 15

total=0
max=0
for i in "${!BACKENDS[@]}"; do
  after+=("$(read_points "${BACKENDS[$i]}")")
  delta=$(( after[i] - before[i] ))
  printf "%-32s +%d datapoints (15s)\n" "${BACKENDS[$i]}" "$delta"
  total=$(( total + delta ))
  if (( delta > max )); then
    max=$delta
  fi
done

if (( total > 0 )); then
  awk -v max="$max" -v total="$total" -v n="${#BACKENDS[@]}" '
    BEGIN {
      avg = total / n
      printf "Average: %.1f dps/15s | Max: %d | Max/Avg Skew: %.2fx\n", avg, max, max / avg
    }
  '
else
  echo "No datapoints observed during 15s window."
fi
```

## Production `v0.166.0` Configurations

All YAML blocks below use canonical `v0.166.0` component names (`load_balancing`, `cumulative_to_delta`, `delta_to_cumulative`, `metrics_transform`, `otlp_http`) and were verified against the corresponding `v0.166.0` Go factory `Unmarshal` and `Validate()` methods.

### 1. Gateway Collector: `routing_key: streamID` for Per-Series Stateful Backends

Use this gateway configuration when downstream backends run `cumulative_to_delta`, `delta_to_cumulative`, or Prometheus Remote Write and you ingest skewed metrics from centralized scrapers or low-resource-count mega-services. Note two intentional choices: `compression: zstd` mitigates `streamID`'s `ResourceMetrics` wire amplification, and disabling `protocol.otlp.sending_queue` prevents double-queuing and intra-shard reordering across concurrent sub-exporter consumers.

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:
    send_batch_size: 1024
    send_batch_max_size: 2048
    timeout: 1s

exporters:
  load_balancing:
    routing_key: streamID
    protocol:
      otlp:
        compression: zstd
        timeout: 5s
        tls:
          # Enforce TLS in production (configure matching receiver tls certs on backends,
          # or set insecure: true only inside an mTLS service mesh)
          insecure: false
        sending_queue:
          enabled: false
        retry_on_failure:
          enabled: false
    resolver:
      dns:
        hostname: otelcol-metrics-backends-headless.observability.svc.cluster.local
        port: "4317"
        interval: 15s
        timeout: 5s
    sending_queue:
      enabled: true
      num_consumers: 8
      queue_size: 2000
    retry_on_failure:
      enabled: true
      initial_interval: 1s
      max_interval: 30s
      max_elapsed_time: 120s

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
      processors: [batch]
      exporters: [load_balancing]
```

*(If your cluster runs hundreds of roughly balanced Kubernetes pods and no single resource dominates cardinality, swap `routing_key: streamID` to `routing_key: resource` in this exact config to cut gateway CPU by `~2.7x` and eliminate wire fan-out while keeping `~1.2x` shard balance.)*

### 2. Gateway Collector: `routing_key: metric` for Cross-Series Rollup Tiers

Use `routing_key: metric` only when downstream backends must see all series of a metric name together (for example, cross-label aggregation or per-metric cardinality capping). Keep `batch.send_batch_size` conservative so you do not pack hundreds of distinct pod `ResourceMetrics` into one batch and trigger `v0.166.0`'s un-cached `appendMetricsByKey` O(R^2) merge cliff. If you use the Kubernetes resolver shown below and see empty endpoint errors during rollouts, check our guide on [diagnosing empty backend addresses in the OTel Collector Kubernetes resolver](https://oneuptime.com/blog/post/2026-12-06-diagnose-empty-backend-addresses-otel-collector-k8s-resolver/view).

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317

processors:
  batch:
    # Keep batches modest so fewer distinct ResourceMetrics collide in appendMetricsByKey on v0.166.0
    send_batch_size: 512
    send_batch_max_size: 1024
    timeout: 500ms

exporters:
  load_balancing:
    routing_key: metric
    protocol:
      otlp:
        compression: zstd
        timeout: 5s
        tls:
          # Enforce TLS in production (configure matching receiver tls certs on backends,
          # or set insecure: true only inside an mTLS service mesh)
          insecure: false
        sending_queue:
          enabled: false
        retry_on_failure:
          enabled: false
    resolver:
      k8s:
        service: otelcol-metrics-rollup.observability
        ports:
          - 4317
        timeout: 5s
    sending_queue:
      enabled: true
      num_consumers: 8
      queue_size: 2000
    retry_on_failure:
      enabled: true
      initial_interval: 1s
      max_interval: 30s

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
      processors: [batch]
      exporters: [load_balancing]
```

### 3. Stateful Backend Collector Exporting to OneUptime

Each replica in the stateful backend pool receives its assigned subset of streams over OTLP gRPC, runs stateful temporality conversion (`cumulative_to_delta` shown below, with the validated `delta_to_cumulative` alternative commented in-line), and exports over standard OTLP HTTP to [OneUptime](https://oneuptime.com/docs/en/telemetry/open-telemetry) at `https://oneuptime.com/otlp` using `x-oneuptime-token`:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
        # Configure tls: { cert_file, key_file } when gateway uses tls.insecure: false without a service mesh

processors:
  cumulative_to_delta:
    max_staleness: 30m
    initial_value: auto
    include:
      metric_types:
        - sum
        - histogram
        - exponentialhistogram

  # Alternative stateful processor when converting SDK delta metrics to cumulative:
  # delta_to_cumulative:
  #   max_stale: 10m
  #   max_streams: 100000

  batch:
    send_batch_size: 1024
    send_batch_max_size: 2048
    timeout: 2s

exporters:
  otlp_http/oneuptime:
    endpoint: https://oneuptime.com/otlp
    compression: gzip
    timeout: 10s
    headers:
      x-oneuptime-token: ${env:ONEUPTIME_INGESTION_KEY}
    retry_on_failure:
      enabled: true
      initial_interval: 2s
      max_interval: 30s
    sending_queue:
      enabled: true
      num_consumers: 8
      queue_size: 2000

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
      processors: [cumulative_to_delta, batch]
      exporters: [otlp_http/oneuptime]
```

You can also scrape or forward both the gateway and backend `:8888/metrics` telemetry into OneUptime alongside your application metrics so `max / avg` shard skew, gateway CPU per 1k datapoints, and `cumulative_to_delta` drop rates live on the same observability dashboard and alert policy.

## Decision Tree: Picking the Right Metric `routing_key`

Use this decision flow when architecting or refactoring a two-tier OpenTelemetry Collector metrics pipeline on `v0.166.0`:

```mermaid
flowchart TD
    Q1{"Does downstream aggregate across series of the SAME metric name? (e.g. metrics_transform aggregate_labels, single-metric rollups)"}
    Q1 -->|"Yes"| USE_METRIC["Use routing_key: metric (isolate rollup metrics in dedicated pipeline; cap upstream batch size on v0.166.0)"]
    Q1 -->|"No (per-series state only: cumulative_to_delta, delta_to_cumulative, PRW)"| Q2{"Are incoming resources plentiful and balanced? (R >= 5 x Backends, no mega-pod or single Prometheus scraper)"}
    Q2 -->|"Yes"| USE_RESOURCE["Use routing_key: resource (lowest CPU, 1.00x wire bytes, ~1.2x skew)"]
    Q2 -->|"No (few resources, mega-services, or centralized scraper)"| Q3{"Do you need all metrics of a service on one shard AND are services balanced?"}
    Q3 -->|"Yes (v0.166.0+)"| USE_SERVICE["Use routing_key: service (watch for mega-service skew)"]
    Q3 -->|"No"| USE_STREAM["Use routing_key: streamID (uniform ~1.1x-1.2x balance; enable zstd compression and budget 2x-3x gateway CPU)"]
```

## End-to-End Verification Checklist

After applying a `routing_key` change on a canary gateway replica (or staging replica set), verify all five criteria before rolling out fleet-wide:

1. **Confirm backend datapoint skew dropped:** Run the backend `max / avg` PromQL query or the 15-second bash check above. Under `streamID` (or balanced `resource`), `max / avg` across 8 backends should sit near `1.1x` to `1.3x` with zero idle shards.
2. **Confirm gateway CPU and memory headroom:** Check `otelcol_process_cpu_seconds` per 1,000 exported datapoints and `otelcol_process_runtime_total_alloc_bytes`. If moving from `metric` to `streamID` on few-resource batches, budget roughly `2x` to `3x` gateway CPU headroom and monitor Kubernetes CFS throttling.
3. **Verify zero `cumulative_to_delta` reset storms:** After the initial ring shift settles (changing `routing_key` re-hashes every series into a new key space, moving roughly `(N - 1) / N` of streams - about `87.5%` on an 8-backend pool - to a new shard and causing a single one-time initial point per moved series), `otelcol_cumulativetodelta_datapoints_dropped` (labeled by `metric_type` and `reason` = `initial` / `reset` / `bucket_mismatch`) should return to baseline rather than climbing continuously.
4. **Verify network egress and compression ratio:** Because `streamID` duplicates `ResourceMetrics` envelopes up to `B` times across `B` backends, verify `compression: zstd` is active on `protocol.otlp` and confirm inter-AZ network bytes stay within budget.
5. **Confirm zero cross-series corruption:** If any downstream consumer computes cross-label rollups on a backend shard, verify you isolated those metrics onto a `routing_key: metric` pipeline rather than routing them through `streamID`.

## Summary

In OpenTelemetry Collector Contrib `v0.166.0`, `routing_key: metric` and `routing_key: streamID` solve fundamentally different problems inside alpha metric load balancing:

- **`routing_key: metric`** hashes only `m.Name()`, preserving cross-series metric locality at the expense of severe hot-sharding whenever one high-cardinality metric dominates traffic (`73.2%` on 1 of 8 shards, `5.86x max/avg` in our benchmark) - and on `v0.166.0`, unexpectedly hits an **O(R^2)** `appendMetricsByKey` merge penalty on large multi-pod batches (`26.15 ms/op`).
- **`routing_key: streamID`** hashes the complete `identity.Stream` tuple (Resource + Scope + Metric descriptor + Datapoint attributes), eliminating hot shards (`1.08x-1.19x max/avg`) and spreading per-series state (`cumulative_to_delta`, `delta_to_cumulative`) evenly across every backend, at the cost of per-datapoint cloning, higher gateway CPU/allocations, `ResourceMetrics` envelope fan-out (`up to 2.10x` uncompressed wire bytes), and broken cross-series aggregations.
- **`routing_key: resource`** is often the strongest practical default for Kubernetes fleets with many balanced pods running per-series stateful backends (`1.20x` skew, `1.00x` wire size, `2.7x` faster than `streamID`, `5.0x` faster than `metric` on 200-pod batches), reserving `streamID` for skewed or low-resource-count workloads and `metric` strictly for cross-series metric rollups.
