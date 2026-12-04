# How to Calculate Prometheus Pod Counts from Operator Shards and Replicas

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Prometheus Operator, Kubernetes, Observability, High Availability

Description: Calculate exact Prometheus Operator Pod, StatefulSet, and PVC counts from spec.shards and spec.replicas, including shard naming, hashmod splits, and scale-down retention.

You set `spec.shards: 3` and `spec.replicas: 2` on a `Prometheus` custom resource expecting five Pods, or three Pods with two standbys. Seconds later, `kubectl get pods` shows **six Pods** spread across **three StatefulSets**, two Pods sit `Pending` on a four-node pool because of pod anti-affinity, and `kubectl get prometheus` prints `DESIRED: 2` alongside `READY: 6`.

That mismatch happens because `shards` and `replicas` are orthogonal multipliers, not additive counts. Every shard gets its own Kubernetes `StatefulSet`, and every StatefulSet runs `spec.replicas` identical Pods. Worse, Prometheus Operator's CRD printer columns, `/scale` subresource, shard retention policy, and `shards: 0` clamping each introduce pod-count traps that break capacity math if you have not checked how the controller reconciles them.

All formulas, CRD defaults, StatefulSet naming rules, feature gate states, and relabeling logic in this guide are verified against pinned **Prometheus Operator `v0.95.2`** source code and **Prometheus `model/relabel/relabel.go`**. The `hashmod` distribution simulation, YAML manifests, `jq` filters, and shell checks were validated locally rather than applied against a live Kubernetes cluster.

## The Core Formula: Active Pods = shards * replicas

In Prometheus Operator `v0.95.2`, both `Prometheus` (`monitoring.coreos.com/v1`) and `PrometheusAgent` (`monitoring.coreos.com/v1alpha1`) embed `CommonPrometheusFields` ([`pkg/apis/monitoring/v1/prometheus_types.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/apis/monitoring/v1/prometheus_types.go)). The controller calculates active workload counts across three functions in [`pkg/prometheus/common.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/common.go):

- **`shardsNumber(p)`**: returns `1` whenever `spec.shards` is omitted (`nil`), `0`, or negative; otherwise returns `*spec.shards`.
- **`ReplicasNumberPtr(p)`**: returns `1` when `spec.replicas` is omitted (`nil`) or negative; returns `0` when `spec.replicas` is `0`; otherwise returns `*spec.replicas`.
- **`ExpectedStatefulSetShardNames(p)`**: creates one `StatefulSet` for each shard index `0` through `shardsNumber(p) - 1`, and each `StatefulSet` receives `spec.replicas = *ReplicasNumberPtr(p)`.

That gives the exact active resource counts for any StatefulSet-backed `Prometheus` or `PrometheusAgent`:

```text
Active StatefulSets = max(1, shards)          # shards omitted or <= 1 clamps to 1
Pods per StatefulSet = replicas             # replicas omitted or < 0 clamps to 1; 0 stays 0
Active Pods         = max(1, shards) * replicas
Active PVCs         = Active Pods           # when spec.storage.volumeClaimTemplate is set
```

With `spec.shards: 3` and `spec.replicas: 2`, Prometheus Operator creates three StatefulSets with two Pods each, producing **6 Pods** and **6 PVCs**:

```mermaid
flowchart TD
    CR["Prometheus CR: name=main (shards=3, replicas=2)"] --> S0["StatefulSet: prometheus-main (shard 0)"]
    CR --> S1["StatefulSet: prometheus-main-shard-1 (shard 1)"]
    CR --> S2["StatefulSet: prometheus-main-shard-2 (shard 2)"]

    T["Cluster Scrape Targets (100% of endpoints)"] --> H["hashmod(__address__, modulus=3)"]
    H -->|"hash % 3 == 0 (~33%)"| S0
    H -->|"hash % 3 == 1 (~33%)"| S1
    H -->|"hash % 3 == 2 (~33%)"| S2

    S0 --> P00["Pod: prometheus-main-0 + PVC (replica A)"]
    S0 --> P01["Pod: prometheus-main-1 + PVC (replica B)"]
    S1 --> P10["Pod: prometheus-main-shard-1-0 + PVC (replica A)"]
    S1 --> P11["Pod: prometheus-main-shard-1-1 + PVC (replica B)"]
    S2 --> P20["Pod: prometheus-main-shard-2-0 + PVC (replica A)"]
    S2 --> P21["Pod: prometheus-main-shard-2-1 + PVC (replica B)"]
```

Every Pod inside shard `0` (`prometheus-main-0` and `prometheus-main-1`) scrapes the exact same one-third slice of targets for high availability. Shard `1` scrapes a disjoint one-third slice across its own two HA replicas, and shard `2` scrapes the final third.

### Default and Edge-Case Matrix

The table below shows how Prometheus Operator `v0.95.2` resolves omitted, zero, and special values across both CRDs:

| Resource and Mode | `spec.shards` | `spec.replicas` | Active StatefulSets | Active Pods | Notes from `v0.95.2` Source |
| --- | --- | --- | --- | --- | --- |
| `Prometheus` | omitted | omitted | `1` | `1` | CRD defaults `shards` to `1`; `ReplicasNumberPtr` defaults `nil` to `1`. |
| `Prometheus` | `1` | `2` | `1` | `2` | Standard HA pair; both Pods scrape 100% of targets. |
| `Prometheus` | `3` | `1` | `3` | `3` | Horizontal sharding without HA; losing 1 Pod creates a 33% scrape blind spot. |
| `Prometheus` | `3` | `2` | `3` | `6` | Sharded HA: 3 disjoint target partitions, each scraped by 2 replicas. |
| `Prometheus` | `3` | `0` | `3` | `0` | Valid scale-to-zero; keeps 3 StatefulSets with `0` running Pods. |
| `Prometheus` | `0` | `2` | `1` | `2` | **Trap:** `shardsNumber()` clamps `<= 1` to `1`, so `shards: 0` does not stop Pods. |
| `Prometheus` | `-1` | `-1` | `1` | `1` | Both helpers clamp negative inputs to `1`. |
| `PrometheusAgent` (`StatefulSet`) | `3` | `2` | `3` | `6` | Identical multiplier math; StatefulSets use the `prom-agent-` prefix. |
| `PrometheusAgent` (`DaemonSet`) | `1` (or omitted) | forbidden | `0` (1 DaemonSet) | `1 per eligible node` | Requires `PrometheusAgentDaemonSet` gate (off by default); CRD CEL forbids `replicas`, `shards > 1`, `storage`, and `shardingStrategy`. |

Pay close attention to the `shards: 0` row. In `pkg/prometheus/common.go`, `shardsNumber(p)` forces any value `<= 1` to `1`, whereas `ReplicasNumberPtr(p)` allows `0`. If you need to pause scraping and terminate all Pods without deleting the `Prometheus` resource, set `spec.replicas: 0`, not `spec.shards: 0`.

### Two `kubectl` Surprises Built Into the Prometheus CRD

Even when your mental model of `shards * replicas` is solid, two schema details in `example/prometheus-operator-crd/monitoring.coreos.com_prometheuses.yaml` routinely trip up on-call engineers:

1. **`kubectl get prometheus` compares per-shard `DESIRED` against total `READY`.** The CRD's `additionalPrinterColumns` bind `DESIRED` to `.spec.replicas` and `READY` to `.status.availableReplicas`. Because `.status.availableReplicas` sums ready Pods across every shard ([`pkg/prometheus/operator.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/operator.go)), a healthy `shards: 3, replicas: 2` cluster renders like this:

```text
NAME   VERSION   DESIRED   READY   RECONCILED   AVAILABLE   AGE
main   v3.5.0    2         6       True         True        42m
```

Seeing `READY: 6` next to `DESIRED: 2` does not mean runaway Pods. It means 2 replicas per shard across 3 shards are all ready.

2. **`kubectl scale prometheus` changes `spec.shards`, not `spec.replicas`.** Both `Prometheus` and `PrometheusAgent` define their `/scale` subresource with `specReplicasPath: .spec.shards` and `statusReplicasPath: .status.shards`. That lets HorizontalPodAutoscaler or KEDA autoscale shards dynamically, but it means running:

```bash
kubectl scale prometheus main -n monitoring --replicas=4
```

sets `spec.shards: 4`. If `spec.replicas` is already `2`, that single command scales the cluster to **8 Pods**, not 4.

## StatefulSet, Pod, PVC, and Label Naming Rules

Prometheus Operator does **not** append `-shard-0` to the first shard. In `prometheusNameByShard` ([`pkg/prometheus/common.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/common.go)) and `statefulSetNameFromPrometheusName` ([`pkg/prometheus/operator.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/operator.go)), shard `0` keeps the unsharded StatefulSet name so enabling sharding on an existing cluster does not destroy or rename your original StatefulSet and PVCs.

The `Prefix(p)` helper returns `prometheus` for `Prometheus` and `prom-agent` for `PrometheusAgent`. When `spec.storage.volumeClaimTemplate` omits `metadata.name`, `VolumeName(p)` defaults the PVC template name to `<prefix>-<name>-db`.

For a `Prometheus` named `k8s` with `shards: 3` and `replicas: 2`:

| Shard Index | `operator.prometheus.io/shard` | StatefulSet Name | Pod Names | Default PVC Names |
| --- | --- | --- | --- | --- |
| `0` | `"0"` | `prometheus-k8s` | `prometheus-k8s-0`, `prometheus-k8s-1` | `prometheus-k8s-db-prometheus-k8s-0`, `prometheus-k8s-db-prometheus-k8s-1` |
| `1` | `"1"` | `prometheus-k8s-shard-1` | `prometheus-k8s-shard-1-0`, `prometheus-k8s-shard-1-1` | `prometheus-k8s-db-prometheus-k8s-shard-1-0`, `prometheus-k8s-db-prometheus-k8s-shard-1-1` |
| `2` | `"2"` | `prometheus-k8s-shard-2` | `prometheus-k8s-shard-2-0`, `prometheus-k8s-shard-2-1` | `prometheus-k8s-db-prometheus-k8s-shard-2-0`, `prometheus-k8s-db-prometheus-k8s-shard-2-1` |

For a `PrometheusAgent` named `edge` in StatefulSet mode with `shards: 2` and `replicas: 2`, the exact same naming rule applies with the `prom-agent-` prefix:

- Shard 0: `prom-agent-edge` -> Pods `prom-agent-edge-0`, `prom-agent-edge-1`
- Shard 1: `prom-agent-edge-shard-1` -> Pods `prom-agent-edge-shard-1-0`, `prom-agent-edge-shard-1-1`

Every managed StatefulSet and Pod also receives immutable selector labels including `operator.prometheus.io/name`, `operator.prometheus.io/shard`, and `app.kubernetes.io/name` (`prometheus` for `Prometheus`, `prometheus-agent` for `PrometheusAgent`), while each StatefulSet additionally carries `operator.prometheus.io/mode` (`server` or `agent`). You can rely on `operator.prometheus.io/shard` for `kubectl` queries and `topologySpreadConstraints` rules.

## How Shards Split Targets vs How Replicas Duplicate Them

All shards share a single generated configuration `Secret` (`prometheus-<name>`). What makes shard `0`, shard `1`, and shard `2` scrape different targets is environment-variable substitution performed inside each Pod by the `config-reloader` sidecar (`SHARD`, `POD_NAME`, `INZONE_SHARD`, and `TOPOLOGY_ZONE` from [`pkg/operator/config_reloader.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/config_reloader.go)).

### Generated `hashmod` Relabeling for Shards

For each scrape job, `appendShardingRelabelingWithLabel` in [`pkg/prometheus/promcfg.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/promcfg.go) appends three `hashmod` relabeling rules after any user-defined `relabelings` (preceded on `Prometheus` servers by two `__tmp_current_shard` guard rules when `PrometheusShardRetentionPolicy` is enabled):

```yaml
- source_labels:
  - __address__
  - __tmp_hash
  target_label: __tmp_hash
  regex: (.+);
  replacement: $1
  action: replace
- source_labels:
  - __tmp_hash
  target_label: __tmp_hash
  modulus: 3
  action: hashmod
- source_labels:
  - __tmp_hash
  - __tmp_disable_sharding
  regex: $(SHARD);|.+;.+
  action: keep
```

Three source-level details matter in production:

1. **Default hash key by resource type:** `ServiceMonitor` and `PodMonitor` always append sharding rules hashing `__address__` (even at `shards: 1` with `modulus: 1`, except in `DaemonSet` mode). `ScrapeConfig` and `additionalScrapeConfigs` append `__address__` sharding rules only when `shards > 1` and no `action: hashmod` rule is already configured (`appendShardingRelabelingWithAddressIfMissing`). `Probe` resources always hash `__param_target` (`appendShardingRelabelingForProbes` in `pkg/prometheus/promcfg.go:2317`; note that the prose docs list `__param_target__`, while the actual Go code uses `__param_target`).
2. **Custom sharding keys (`__tmp_hash`):** Because the first rule only writes `__tmp_hash` when `__tmp_hash` is currently empty (`regex: (.+);`), any user relabeling that sets `__tmp_hash` earlier takes precedence. Hashing `__meta_kubernetes_pod_namespace` and `__meta_kubernetes_pod_name` instead of `__address__` prevents targets from jumping shards when Pod IPs change during rollouts.
3. **Scraping singletons from every shard (`__tmp_disable_sharding`):** Setting `__tmp_disable_sharding` to any non-empty value matches the `|.+;.+` branch of the `keep` regex, forcing every shard to scrape that target (useful for small cluster-wide singletons like `kube-state-metrics` if you run local shard rules, though it duplicates those series across shards).

### Why Resharding Moves Most Targets (Not Consistent Hashing)

In upstream Prometheus ([`model/relabel/relabel.go`](https://github.com/prometheus/prometheus/blob/main/model/relabel/relabel.go)), `hashmod` computes the MD5 digest of the source label value, interprets the last 8 bytes as a big-endian `uint64`, and takes the remainder modulo `shards`:

```python
import hashlib
import struct

def prom_hashmod(address: str, shards: int) -> int:
    digest = hashlib.md5(address.encode("utf-8")).digest()
    return struct.unpack(">Q", digest[8:])[0] % shards
```

Because modulo hashing is not consistent hashing, changing `spec.shards` remaps the majority of your targets immediately. Running the exact `prom_hashmod` function locally across 1,000 simulated Pod endpoints (`10.244.0.10:8080` through `10.244.19.59:8080`) produces:

- **`shards: 3` distribution:** shard 0 = `307`, shard 1 = `361`, shard 2 = `332` targets.
- **`shards: 4` distribution:** shard 0 = `260`, shard 1 = `220`, shard 2 = `255`, shard 3 = `265` targets.
- **Scaling `3 -> 4` shards:** **748 of 1,000 targets (74.8%)** move to a different shard (matching the theoretical `3/4 = 75%` remap rate for coprime moduli).
- **Scaling `3 -> 2` shards:** **665 of 1,000 targets (66.5%)** move to a different shard (matching `2/3 = 66.7%`).

Existing shards do **not** drop old in-memory TSDB head series instantly when a target moves away; stale series stay in the TSDB head until head compaction flushes the current 2-hour window. At the same time, every existing shard starts ingesting its newly hashed targets immediately. Budget at least **30% to 50% temporary RAM headroom** before changing `spec.shards` in production, and avoid frequent HPA shard flapping.

### How Replicas Stay Identical and Deduplicate Downstream

Inside any single shard `i`, every replica Pod runs with the exact same `$(SHARD)=i` and therefore keeps the exact same targets. The only config difference between replicas is `global.external_labels`:

```yaml
global:
  external_labels:
    prometheus: monitoring/main
    prometheus_replica: $(POD_NAME)
```

In `pkg/prometheus/promcfg.go`, Prometheus Operator also injects an `alert_relabel_configs` rule that drops `prometheus_replica` (or your custom `spec.replicaExternalLabelName`) before sending alerts to Alertmanager so Alertmanager deduplicates identical alerts from both replicas automatically. Query layers such as Thanos Query, Cortex, and Mimir keep `prometheus_replica` on incoming series and use it to deduplicate replicas at query or ingestion time.

### Topology-Aware Sharding (`mode: Topology`)

Prometheus Operator `v0.95.2` enables the `PrometheusTopologySharding` Beta feature gate by default ([`pkg/operator/config.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/config.go)). When you set `spec.shardingStrategy.mode: Topology` with a list of zones in `topology.values`:

- The operator assigns shard `i` to zone `values[i % len(values)]`, injects `nodeSelector["topology.kubernetes.io/zone"]`, sets `external_labels.zone: $(TOPOLOGY_ZONE)`, and filters targets by zone before applying `hashmod` with `modulus = floor(shards / len(values))` and `$(INZONE_SHARD)`.
- Pod counts still obey **`Active Pods = shards * replicas`**, because `shards` is the total shard count across all zones, not per zone.
- CRD CEL validation rejects `shards < len(topology.values)`. In addition, **always pick `shards` as an exact multiple of `len(topology.values)`** (for example, `shards: 6` across 3 zones gives 2 shards per zone). If `shards % numZones != 0`, `UnbalancedTopologyShardingMessage` in `pkg/prometheus/common.go` warns that in-zone shard indices wrap around and duplicate scrapes.

## What Happens When Scaling Shards Down: `Delete` vs `Retain`

Scaling `spec.shards` up adds new StatefulSets (`-shard-N`) without deleting older data. Scaling `spec.shards` down is where pod counts and storage costs surprise teams, especially on `Prometheus` servers in `v0.95.2` where the `PrometheusShardRetentionPolicy` Beta feature gate is **enabled by default** (`pkg/operator/config.go`; `PrometheusAgent` has no local TSDB and does not expose `shardRetentionPolicy`).

```mermaid
flowchart TD
    D["Scale down spec.shards: 4 to 2 (replicas=2)"] --> P{"spec.shardRetentionPolicy.whenScaled"}
    P -->|"Delete (default)"| DEL1["Delete StatefulSets shard-2 and shard-3"]
    DEL1 --> DEL2["Active Pods drop from 8 to 4"]
    DEL2 --> PVC{"persistentVolumeClaimRetentionPolicy.whenDeleted"}
    PVC -->|"Retain (K8s default)"| ORPHAN["4 PVCs stay bound/orphaned on disk"]
    PVC -->|"Delete"| CLEAN["4 PVCs deleted automatically"]

    P -->|"Retain"| RET1["Keep StatefulSets shard-2 and shard-3 running"]
    RET1 --> RET2["Patch annotation operator.prometheus.io/deletion-deadline"]
    RET2 --> RET3["Config injects __tmp_current_shard keep regex 0|1 (retained shards scrape 0 targets)"]
    RET3 --> RET4["Cluster runs 8 Pods (4 active + 4 retained), but status.replicas reports 4"]
    RET4 --> EXP{"Current UTC time past deletion-deadline?"}
    EXP -->|"No (or zero-time if size-only retention)"| RET4
    EXP -->|"Yes"| DEL1
```

Checking `processShardRetention` and `gracePeriodForPrometheusStorage` in [`pkg/prometheus/server/operator.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/server/operator.go) reveals three critical operational details when `whenScaled: Retain` is set:

1. **Retained shards keep running Pods, but stop scraping.** In `pkg/prometheus/promcfg.go`, when `PrometheusShardRetentionPolicy` is enabled, the operator inserts a `replace` + `keep` relabel rule on `__tmp_current_shard` matching `0|1` (active shards `0..shards-1`) right before the `hashmod` rules. Shards `2` and `3` reload their config, drop all scrape targets to zero, and stay alive solely to serve historical TSDB queries (for example through Thanos Sidecar).
2. **Your actual Pod count exceeds `status.replicas` during the retention window.** The status reporter in `pkg/prometheus/operator.go` iterates strictly over `ExpectedStatefulSetShardNames(p)` (`0..spec.shards-1`). After scaling `4 -> 2` with `replicas: 2` and `whenScaled: Retain`, `status.replicas` reports **`4`** and `status.shards` reports **`2`**, while `kubectl get pods` still shows **`8` running Pods** and `8` attached PVCs until `operator.prometheus.io/deletion-deadline` passes!
3. **Size-only retention retains scaled-down shards forever.** If `shardRetentionPolicy.retain.retentionPeriod` is omitted and your `Prometheus` uses `retentionSize` or `retentionPercentage` without a time-based `spec.retention`, `gracePeriodForPrometheusStorage` returns `0` and writes the zero timestamp (`0001-01-01T00:00:00Z`) to `operator.prometheus.io/deletion-deadline`. Those extra Pods and PVCs will never auto-delete until you set `retain.retentionPeriod` or delete the StatefulSets manually.

## Capacity Planning, Sizing Math, and Anti-Affinity Traps

Scaling `replicas` and scaling `shards` have completely different resource profiles. Before changing either number, compare what actually increases:

| Dimension | Increasing `replicas` (`1 -> 2`, `shards=1`) | Increasing `shards` (`1 -> 3`, `replicas=1`) | Increasing Both (`shards=3, replicas=2`) |
| --- | --- | --- | --- |
| **Active Pods & PVCs** | `2x` (`2`) | `3x` (`3`) | `6x` (`6`) |
| **Targets per Pod** | `100%` (no relief) | `~33%` (linear split) | `~33%` per Pod |
| **RAM & Disk per Pod** | Same as 1 Pod | Drops to roughly `~1/3` (plus base overhead) | `~1/3` per Pod; `2x` total across cluster vs `replicas=1` |
| **Total Scrape Load on Targets** | `2x` requests per target | `1x` request per target | `2x` requests per target |
| **Fault Tolerance** | Survives 1 Pod/zone loss with 0 data gap | None (losing 1 Pod drops 33% of metrics) | Survives 1 replica loss per shard |
| **Local Cross-Cluster Rules** | Work intact on every Pod | **Broken** (each shard sees 33% of targets) | **Broken** (needs Thanos Ruler or Remote Write backend) |

### Worked Sizing Example

Suppose your cluster exposes **3,000,000 active time series** and your benchmarked per-Pod budget is **1,000,000 active series** (comfortably fitting in `8 GiB` RAM request, `12 GiB` RAM limit, `2 vCPU`, and `100 GiB` PVC for 7 days of local TSDB retention, leaving headroom for WAL replay and queries):

1. **Choose `shards` for ingestion capacity:** `ceil(3,000,000 / 1,000,000) = 3` shards. If you expect growth or want resharding headroom, bump to `4` shards.
2. **Choose `replicas` for high availability:** `2` replicas per shard (running `3` replicas rarely improves alert/scrape reliability enough to justify a 50% cost jump).
3. **Multiply for cluster totals (`shards: 3, replicas: 2`):**
   - **StatefulSets:** `3`
   - **Active Pods:** `3 * 2 = 6`
   - **Active PVCs:** `6 * 100 GiB = 600 GiB`
   - **Total CPU Requests:** `6 * 2 vCPU = 12 vCPU`
   - **Total Memory Requests:** `6 * 8 GiB = 48 GiB` (plus temporary capacity for `2 * (oldShards - newShards)` retained Pods if you ever scale shards down with `whenScaled: Retain`).

### Avoiding Anti-Affinity Deadlocks with `OnShard` vs `OnResource`

A classic scheduling failure occurs when engineers copy a single-shard `podAntiAffinity` rule that matches `app.kubernetes.io/instance: main` across `topology.kubernetes.io/zone` with `requiredDuringSchedulingIgnoredDuringExecution`. With `shards: 3, replicas: 2` (6 Pods) on a 3-AZ cluster, only 3 Pods can schedule and the other 3 stay `Pending` forever.

Prometheus Operator solves this directly with `additionalLabelSelectors` on `spec.topologySpreadConstraints` ([`pkg/prometheus/common.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/common.go)):

- **`additionalLabelSelectors: OnShard`**: automatically appends `operator.prometheus.io/shard` to the constraint's `labelSelector`. Each shard's `2` replicas spread across distinct availability zones, requiring only **`>= replicas` zones** (2 zones), not `shards * replicas` zones.
- **`additionalLabelSelectors: OnResource`**: appends the Prometheus resource labels while deliberately omitting `operator.prometheus.io/shard`. That balances all `6` Pods across distinct worker nodes so one node failure never takes down multiple shards simultaneously.

### Production-Ready Sharded HA `Prometheus` Manifest

```yaml
apiVersion: monitoring.coreos.com/v1
kind: Prometheus
metadata:
  name: main
  namespace: monitoring
spec:
  version: v3.5.0
  serviceAccountName: prometheus-main
  shards: 3
  replicas: 2
  retention: 7d
  shardRetentionPolicy:
    whenScaled: Retain
    retain:
      retentionPeriod: 24h
  persistentVolumeClaimRetentionPolicy:
    whenDeleted: Delete
    whenScaled: Retain
  resources:
    requests:
      cpu: "2"
      memory: 8Gi
    limits:
      memory: 12Gi
  storage:
    volumeClaimTemplate:
      spec:
        storageClassName: gp3
        accessModes:
          - ReadWriteOnce
        resources:
          requests:
            storage: 100Gi
  topologySpreadConstraints:
    # Spread replicas of each individual shard across availability zones.
    - maxSkew: 1
      topologyKey: topology.kubernetes.io/zone
      whenUnsatisfiable: DoNotSchedule
      additionalLabelSelectors: OnShard
    # Balance all 6 Pods across worker nodes so no single node hosts multiple shards.
    - maxSkew: 1
      topologyKey: kubernetes.io/hostname
      whenUnsatisfiable: ScheduleAnyway
      additionalLabelSelectors: OnResource
  serviceMonitorNamespaceSelector: {}
  serviceMonitorSelector: {}
```

If you deploy via the `kube-prometheus-stack` Helm chart, set `prometheus.prometheusSpec.shards` and `prometheus.prometheusSpec.replicas` in `values.yaml`. If an HPA or KEDA `ScaledObject` drives `spec.shards` through the `/scale` subresource, set `shards: null` in Helm values so subsequent `helm upgrade` runs do not overwrite the autoscaled shard count:

```yaml
prometheus:
  prometheusSpec:
    replicas: 2
    shards: 3 # Set to null if an HPA/KEDA ScaledObject owns spec.shards via /scale
    shardRetentionPolicy:
      whenScaled: Retain
      retain:
        retentionPeriod: 24h
```

### When to Shard vs Scale Vertically vs Drop Cardinality

Sharding adds real operational overhead (query federation, rule evaluation split, resharding churn). Use this decision flow before multiplying your Pod count:

```mermaid
flowchart LR
    S["Single Prometheus hitting RAM or CPU limits"] --> Q1{"Can metric_relabel_configs cut high-cardinality series?"}
    Q1 -->|"Yes"| A1["Drop unused metrics/labels first, keep shards=1"]
    Q1 -->|"No"| Q2{"Can the node accommodate vertical scaling safely?"}
    Q2 -->|"Yes (under ~3M to 5M active series)"| A2["Scale vertically and set replicas=2 for HA (2 Pods)"]
    Q2 -->|"No"| Q3{"Need local TSDB queries + Thanos, or remote storage?"}
    Q3 -->|"Local TSDB + Thanos"| A3["Shard Prometheus (shards=N, replicas=2) + Thanos Sidecar, Query, and Ruler"]
    Q3 -->|"Centralized remote storage"| A4["Shard PrometheusAgent (shards=N, replicas=2) with Remote Write"]
```

Before jumping from `shards: 1` to `shards: 3`, measure how much cardinality you can remove with relabeling first. See our guide on [how to measure metric relabeling savings using Prometheus pre- and post-relabel sample counts](https://oneuptime.com/blog/post/2026-11-30-how-to-measure-metric-relabeling-savings-using-prometheus-pre-and-post-relabel-sample-counts/view) to quantify drop-rule savings before adding Pods.

## Verifying Pod Counts, Retained Shards, and Target Balance

Use the commands below to compare your declared formula (`shards * replicas`), the operator's reported `.status`, and the actual Pods running in Kubernetes (including any retained scale-down shards).

### 1. Reconcile Expected vs Status vs Actual Pods with `kubectl` and `jq`

```bash
NS="monitoring"
PROM="main"

# 1. Calculate expected active Pods and compare with Prometheus .status fields.
kubectl get prometheus "$PROM" -n "$NS" -o json | jq '{
  spec_shards: (.spec.shards // 1),
  effective_shards: (if ((.spec.shards // 1) <= 1) then 1 else .spec.shards end),
  spec_replicas: (if (.spec.replicas == null or .spec.replicas < 0) then 1 else .spec.replicas end),
  expected_active_pods: (
    (if ((.spec.shards // 1) <= 1) then 1 else .spec.shards end) *
    (if (.spec.replicas == null or .spec.replicas < 0) then 1 else .spec.replicas end)
  ),
  status_shards: (.status.shards // 0),
  status_replicas: (.status.replicas // 0),
  status_available: (.status.availableReplicas // 0),
  per_shard: [
    (.status.shardStatuses // [])[] | {
      shard: .shardID,
      pods: .replicas,
      ready: .availableReplicas,
      unavailable: .unavailableReplicas
    }
  ]
}'

# 2. List every StatefulSet owned by this Prometheus, flagging retained shards.
kubectl get statefulset -n "$NS" \
  -l "operator.prometheus.io/name=${PROM},operator.prometheus.io/mode=server" -o json | jq -r '
  ["STATEFULSET", "SHARD", "SPEC_REPLICAS", "READY", "DELETION_DEADLINE"],
  (.items[] | [
    .metadata.name,
    (.metadata.labels["operator.prometheus.io/shard"] // "?"),
    (.spec.replicas | tostring),
    ((.status.readyReplicas // 0) | tostring),
    (.metadata.annotations["operator.prometheus.io/deletion-deadline"] // "active")
  ]) | @tsv
' | column -t

# 3. Count actual running Pods (catches retained shards omitted from status.replicas).
# Note: operator.prometheus.io/mode is only set on StatefulSets; Pods use app.kubernetes.io/name
# ("prometheus" for Prometheus servers, "prometheus-agent" for PrometheusAgent).
kubectl get pods -n "$NS" \
  -l "operator.prometheus.io/name=${PROM},app.kubernetes.io/name=prometheus" \
  --no-headers | wc -l
```

During a normal `shards: 3, replicas: 2` deployment, `expected_active_pods`, `status_available`, and the `wc -l` Pod count all equal `6`. Immediately after scaling down from `4 -> 2` with `whenScaled: Retain`, `expected_active_pods` and `status_available` report `4`, the StatefulSet table prints RFC3339 timestamps under `DELETION_DEADLINE` for `shard-2` and `shard-3`, and `wc -l` reports `8`.

### 2. Verify Target and Series Distribution Across Shards in PromQL

Run these PromQL queries against your global query layer (for Thanos Query, disable deduplication with `dedup=false` so `prometheus_replica` is not stripped) to verify that every active shard is balanced and that no shard is hot or empty:

```promql
# Active targets scraped per Prometheus Pod (replicas within a shard should match closely).
count by (prometheus_replica) (up)

# Active head series per Prometheus Pod (requires a ServiceMonitor scraping Prometheus /metrics).
max by (pod) (prometheus_tsdb_head_series)

# Total samples scraped per scrape cycle by Pod.
sum by (prometheus_replica) (scrape_samples_scraped)
```

If `count by (prometheus_replica) (up)` returns **no series** for `prometheus-main-shard-2-0` and `prometheus-main-shard-2-1` while those Pods are still `Running`, check their StatefulSet's `operator.prometheus.io/deletion-deadline` annotation: they are retained scale-down shards waiting for their retention window to expire. If one active shard holds 2x more `prometheus_tsdb_head_series` than its peers, a single high-cardinality exporter (such as an ingress controller or `kube-state-metrics` with `__tmp_disable_sharding` unset) landed on that shard's hash bucket.

## Why Sharding Breaks Local Rules (and Centralizing Metrics in OneUptime)

Once `spec.shards > 1`, **each Prometheus Pod only sees `1/shards` of your cluster's targets**. Any `PrometheusRule` that evaluates cluster-wide aggregations or cross-pod ratios directly inside a sharded Prometheus will silently compute partial numbers:

- `sum(rate(http_requests_total[5m]))` returns roughly one-third of actual traffic on each shard.
- `sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))` can divide errors from pods on shard 0 by only the subset of pods on shard 0, triggering false pages or hiding outages on shard 2.

Make sure you also understand how rule discovery works across namespaces (see [how to make Prometheus Operator select PrometheusRule across namespaces](https://oneuptime.com/blog/post/2026-12-03-prometheus-operator-select-rules-across-namespaces/view) and our [Prometheus recording rule naming convention](https://oneuptime.com/blog/post/2026-12-03-prometheus-recording-rule-naming-convention/view)) before moving rules out of local shards.

To restore a complete cluster-wide view across all `shards * replicas` Pods, pick one of two architectures:

1. **Thanos Sidecar + Querier + Ruler:** Keep local TSDB on each shard Pod, expose every Pod's Thanos Sidecar to Thanos Query (which fans out across shards and deduplicates on `prometheus_replica`), and move global recording/alerting rules to Thanos Ruler.
2. **Remote Write from Sharded Prometheus (or `PrometheusAgent`) to a Unified Backend:** Forward scraped samples from every shard to a centralized metrics store so dashboards, SLOs, and alerts query 100% of your targets in one place.

If you want to avoid operating Thanos Store, Compactor, and Ruler yourself, [OneUptime](https://oneuptime.com/docs/en/telemetry/compatible-endpoints) accepts Prometheus Remote Write directly at `https://oneuptime.com/telemetry/prometheus/api/v1/write` using your OneUptime Telemetry Ingestion Key as a bearer token (or `x-oneuptime-token` header). You can add `remoteWrite` directly to your sharded `Prometheus` or lightweight `PrometheusAgent` custom resource:

```yaml
apiVersion: monitoring.coreos.com/v1alpha1
kind: PrometheusAgent
metadata:
  name: cluster-agent
  namespace: monitoring
spec:
  serviceAccountName: prometheus-agent
  shards: 3
  replicas: 2
  remoteWrite:
    - url: https://oneuptime.com/telemetry/prometheus/api/v1/write
      authorization:
        type: Bearer
        credentials:
          name: oneuptime-telemetry-key
          key: token
  serviceMonitorNamespaceSelector: {}
  serviceMonitorSelector: {}
```

Because `PrometheusAgent` disables local TSDB querying, compaction, and rule evaluation, each of those `3 * 2 = 6` Pods uses significantly less memory and disk than a full `Prometheus` server while still honoring the exact same `shards * replicas` calculation. Once samples arrive in OneUptime, you can run unified [PromQL queries](https://oneuptime.com/docs/en/telemetry/promql) across all shards and route any remaining Alertmanager alerts into incidents via the [OneUptime Prometheus Alertmanager integration](https://oneuptime.com/docs/en/integrations/prometheus-alertmanager).

## Quick Verification Checklist

Before changing `spec.shards` or `spec.replicas` on a production `Prometheus` or `PrometheusAgent`:

- Calculate active Pods as **`max(1, shards) * replicas`** and verify your node pool has CPU, RAM, and PVC quota for all `shards * replicas` Pods.
- Never use `spec.shards: 0` to scale to zero; set **`spec.replicas: 0`** instead.
- Remember that `kubectl get prometheus` shows per-shard `DESIRED` next to cluster-wide `READY`, and `kubectl scale prometheus --replicas=N` changes **`spec.shards`**, not `spec.replicas`.
- Use `topologySpreadConstraints` with **`additionalLabelSelectors: OnShard`** for zone HA and **`OnResource`** for node spreading so `shards * replicas` Pods do not deadlock on 3-zone clusters.
- When `shardRetentionPolicy.whenScaled: Retain` is enabled, budget extra node capacity for retained scale-down Pods that stay running (uncounted by `status.replicas`) until `operator.prometheus.io/deletion-deadline` expires, and always configure an explicit `retain.retentionPeriod` if you rely on size-only retention.
- Pair `shards > 1` with either Thanos Query/Ruler or Remote Write so cluster-wide PromQL queries and alerts never evaluate against partial shard data.
