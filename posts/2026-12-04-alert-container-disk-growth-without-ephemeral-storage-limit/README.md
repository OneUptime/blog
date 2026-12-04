# Alert on Container Disk Growth Without an ephemeral-storage Limit

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Kubelet, Prometheus, Storage, Observability

Description: Detect runaway Kubernetes container disk growth before DiskPressure eviction using kubelet /stats/summary, OpenTelemetry kubelet_stats, and limit-free PromQL alerts.

A worker node suddenly flips to `DiskPressure=True`, kubelet starts evicting healthy BestEffort and Burstable pods across the host, and your container disk usage alerts never fired once.

When you pull up Prometheus to find out why, you hit two compounding blind spots:

1. **The offending workload had no `resources.limits.ephemeral-storage`.** Kubelet never evicted it at a per-container cap, and any alert written as `usage / kube_pod_container_resource_limits{resource="ephemeral_storage"} > 0.85` returned an empty vector because `kube-state-metrics` does not emit a limit series when no limit is declared.
2. **Standard kubelet scrape endpoints missed the container disk usage entirely.** On modern containerd clusters, `/metrics/cadvisor` (`container_fs_usage_bytes`) emits zero per-container disk series, and `/metrics/resource` emits no disk metrics at all.

This guide shows how Kubernetes actually accounts for container ephemeral storage, why kubelet's `/stats/summary` API is the single authoritative data source, how to export its container, log, pod, and volume usage metrics with OpenTelemetry Collector (`v0.166.0`), and how to deploy three limit-independent PromQL alerts that catch runaway disk leaks hours before `DiskPressure` hits a node.

All source references, manifests, and PromQL unit tests in this guide were verified against pinned upstream releases: Kubernetes `v1.37.3`, cAdvisor `lib/v0.60.5`, OpenTelemetry Collector Contrib `v0.166.0`, `kube-state-metrics v2.20.0`, `prometheus-operator v0.95.2`, and Prometheus `v3.16.0`.

## Why Limit-Based Container Disk Alerts Go Silent

When a container declares `resources.limits.ephemeral-storage`, kubelet's eviction manager enforces a hard cap on that specific pod. You can see the exact check in Kubernetes `v1.37.3` [`pkg/kubelet/eviction/eviction_manager.go`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/eviction/eviction_manager.go):

- `podEphemeralStorageLimitEviction` (lines 571-594) computes the pod's total ephemeral-storage limit via `resourcehelper.PodLimits`. If `v1.ResourceEphemeralStorage` is not present, it returns `false` immediately.
- `containerEphemeralStorageLimitEviction` (lines 596-631) populates `thresholdsMap` only for containers whose `Resources.Limits.StorageEphemeral()` is non-nil and non-zero. If a container omits the limit, kubelet skips it.

Without a configured limit, a container leaking temporary files into `/tmp`, writing unrotated stdout/stderr logs, or stuffing gigabytes into an unbounded `emptyDir` keeps growing until the host filesystem crosses one of kubelet's default hard node-pressure thresholds defined in [`pkg/kubelet/eviction/defaults_linux.go`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/eviction/defaults_linux.go) (lines 22-28):

```go
var DefaultEvictionHard = map[string]string{
	"memory.available":   "100Mi",
	"nodefs.available":   "10%",
	"nodefs.inodesFree":  "5%",
	"imagefs.available":  "15%",
	"imagefs.inodesFree": "5%",
}
```

At that point, kubelet sets the `DiskPressure` condition and runs `rankDiskPressureFunc` (`pkg/kubelet/eviction/helpers.go`, lines 829-833) to evict pods node-wide based on whether usage exceeds requests, then pod priority, then raw disk consumption above requests - frequently killing unrelated workloads before the node recovers.

The monitoring side breaks for the exact same reason. In `kube-state-metrics v2.20.0` ([`internal/store/pod.go`](https://github.com/kubernetes/kube-state-metrics/blob/v2.20.0/internal/store/pod.go), lines 177-239), `kube_pod_container_resource_limits` iterates over `c.Resources.Limits` and emits `resource="ephemeral_storage"` only if that key exists in the container spec. In PromQL, dividing a usage vector by an absent limit vector silently drops the entire left-hand series.

```mermaid
flowchart TD
    A["Container writes to rootfs, logs, or emptyDir"] --> B{"ephemeral-storage limit configured?"}
    B -- "Yes" --> C["kube_pod_container_resource_limits emits series"]
    C --> D["Percent-of-limit alert fires and kubelet evicts only that pod"]
    B -- "No (Unbounded)" --> E["No limit series emitted by kube-state-metrics"]
    E --> F["Traditional usage / limit PromQL evaluates to EMPTY VECTOR"]
    F --> G["Container fills nodefs or imagefs until DiskPressure triggers node-wide evictions"]
    E --> H["Limit-Free Strategy 1: Share of Node Allocatable"]
    E --> I["Limit-Free Strategy 2: Growth Rate and Time to Node Exhaustion"]
    E --> J["Limit-Free Strategy 3: Unbounded Absolute Ceiling via unless"]
    H --> K["Alert fires hours before nodefs.available drops below 10%"]
    I --> K
    J --> K
```

## Where Container Disk Usage Lives (and Why cAdvisor Misses It)

Before writing alerts, you need a metric source that actually sees container disk usage on modern clusters. Kubernetes splits pod ephemeral storage into three distinct buckets defined in [`staging/src/k8s.io/kubelet/pkg/apis/stats/v1alpha1/types.go`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/staging/src/k8s.io/kubelet/pkg/apis/stats/v1alpha1/types.go):

1. **Container writable layer (`ContainerStats.Rootfs.UsedBytes`, lines 173-176):** Files written inside the container filesystem (outside any mounted volume), such as `/tmp`, application caches, or unpacked archives. In [`pkg/kubelet/stats/cri_stats_provider.go`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/stats/cri_stats_provider.go) (lines 806-814), kubelet populates this directly from the CRI runtime's `ContainerStats.WritableLayer.UsedBytes` (computed by containerd or CRI-O's snapshotter).
2. **Container logs (`ContainerStats.Logs.UsedBytes`, lines 177-180):** Container stdout/stderr files stored under `/var/log/pods/<namespace>_<pod>_<uid>/<container>/` (including rotated log files). Kubelet populates this via `hostStatsProvider.getPodContainerLogStats` (`cri_stats_provider.go`, line 840).
3. **Pod ephemeral volumes (`PodStats.VolumeStats[].UsedBytes`, lines 139-144) and pod rollup (`PodStats.EphemeralStorage.UsedBytes`, lines 145-147):** In `pkg/kubelet/stats/helper.go` (`calcEphemeralStorage` and `makePodStorageStats`, lines 434-521), kubelet sums every container's `Rootfs.UsedBytes` and `Logs.UsedBytes`, every disk-backed ephemeral volume (such as `emptyDir`, excluding PersistentVolumeClaims), any top-level pod log files, and the kubelet-managed `etc-hosts` file into `pod.ephemeral-storage.usedBytes`.

Notice why the two Prometheus endpoints most teams already scrape on port `10250` cannot replace `/stats/summary`:

- **`/metrics/resource` has zero disk metrics.** In Kubernetes `v1.37.3` ([`pkg/kubelet/metrics/collectors/resource_metrics.go`](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/metrics/collectors/resource_metrics.go), lines 29-191), `NewResourceMetricsCollector` calls `GetCPUAndMemoryStats` and exposes only CPU, memory working set, swap, container start time, and scrape errors.
- **`/metrics/cadvisor` is blind to container disk usage on containerd.** Kubernetes `v1.37.3` vendors `github.com/google/cadvisor/lib v0.60.5`. Inside [`lib/container/containerd/handler.go`](https://github.com/google/cadvisor/blob/lib/v0.60.5/lib/container/containerd/handler.go) (lines 181-184 and 201-211), cAdvisor's containerd handler hardcodes `hasFilesystem := false` (`TODO: Since we dont collect disk usage stats for containerd`) and never populates `stats.Filesystem`. As a result, `container_fs_usage_bytes` on containerd clusters reports only host-level `id="/"` filesystems - never individual container writable layers, container logs, or `emptyDir` volumes. Even on CRI-O, cAdvisor's handler only walks the overlay `diff` directory and the active log path, omits `emptyDir` volumes, and reports the entire host device size as `container_fs_limit_bytes`.

```mermaid
flowchart LR
    subgraph Pod["Pod Local Ephemeral Storage"]
        R["Container Writable Layer (rootfs)"]
        L["Container Stdout/Stderr Logs (/var/log/pods)"]
        E["Disk-Backed emptyDir Volumes"]
    end

    subgraph Host["Node Host Filesystems"]
        IFS["imagefs (or shared root disk)"]
        NFS["nodefs (/var/lib/kubelet, /var/log)"]
    end

    R --> IFS
    L --> NFS
    E --> NFS

    subgraph Endpoints["Kubelet Telemetry Endpoints"]
        MR["/metrics/resource: CPU, Memory, Swap only"]
        MC["/metrics/cadvisor: containerd hasFilesystem=false (No per-container disk)"]
        SS["/stats/summary: Full CRI Rootfs + Host Logs + Pod EphemeralStorage + Volumes"]
    end

    IFS -. "Blind on containerd" .-> MC
    NFS -. "Missing emptyDir and rotated logs" .-> MC
    R --> SS
    L --> SS
    E --> SS
    SS --> EV["Kubelet Eviction Manager (Exact same stats source)"]
```

The table below summarizes what each endpoint actually provides in Kubernetes `v1.37.3`:

| Data Source | Container `rootfs` (containerd) | Container `rootfs` (CRI-O) | Container `logs` | Pod `emptyDir` Volumes | Pod Total Ephemeral | Node `nodefs` / `imagefs` |
| --- | --- | --- | --- | --- | --- | --- |
| Kubelet `/metrics/resource` | None | None | None | None | None | None |
| Kubelet `/metrics/cadvisor` | None (`hasFilesystem=false`) | Partial (overlay `diff`) | Partial (CRI-O only) | None | None | Host `id="/"` only |
| Kubelet `/stats/summary` | Yes (CRI `WritableLayer`) | Yes (CRI `WritableLayer`) | Yes (`hostStatsProvider`) | Yes (`volume[]` without `pvcRef`) | Yes (`ephemeral-storage`) | Yes (`node.fs` + `node.runtime.imageFs`) |
| OTel `kubelet_stats` (`v0.166.0`) | Yes (default + opt-in) | Yes (default + opt-in) | **Opt-in only** (`fs.type="logs"`) | **Opt-in + `volume` group** | Yes (`k8s.pod.filesystem.usage`) | `nodefs` only (`imageFs` TODO) |

## Collecting `/stats/summary` with OpenTelemetry Collector (`v0.166.0`)

Kubelet's `/stats/summary` endpoint returns JSON, not Prometheus exposition text, so you need a lightweight DaemonSet scraper to turn it into time series. The OpenTelemetry Collector Contrib `kubelet_stats` receiver (`v0.166.0`) reads `/stats/summary` directly from the local kubelet on every node and can export simultaneously to Prometheus and [OneUptime](https://oneuptime.com/docs/en/telemetry/open-telemetry).

Before copying a configuration from an older tutorial, watch out for four specific behaviors verified directly in `opentelemetry-collector-contrib v0.166.0`:

1. **Renamed component IDs:** The receiver was renamed from `kubeletstats` to `kubelet_stats` in `v0.152.0` (the old name logs deprecation warnings), the OTLP HTTP exporter is `otlp_http`, and the Prometheus exporter replaced `resource_to_telemetry_conversion` with `resource_constant_labels`.
2. **Container log usage is disabled by default:** Look at [`accumulator.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/receiver/kubeletstatsreceiver/internal/kubelet/accumulator.go) (lines 134-137). The default metric `container.filesystem.usage` reads **only** `s.Rootfs`. Container `s.Logs` is emitted **only** when you explicitly opt into `k8s.container.ephemeral_storage.usage` (`enabled: false` by default in [`metadata.yaml`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/receiver/kubeletstatsreceiver/metadata.yaml), lines 266-275), which produces separate series tagged with `fs.type="rootfs"` and `fs.type="logs"`.
3. **Volume metrics are excluded by default:** `defaultMetricGroups` in `factory.go` (lines 27-31) contains only `container`, `pod`, and `node`. You must add `volume` to `metric_groups` and opt into `k8s.pod.volume.usage` to track per-volume `emptyDir` consumption.
4. **Pod and container metrics omit `k8s.node.name` by default:** `kubelet_stats` attaches `k8s.node.name` to node metrics (`accumulator.go`, line 68) but not to pod, container, or volume metrics (`resource.go`, lines 15-45). Adding a `resource/node` processor that upserts `k8s.node.name` from the Downward API environment variable `K8S_NODE_NAME` makes every pod and container series immediately joinable with its hosting node's disk metrics.

```mermaid
flowchart LR
    K["Local Kubelet (:10250/stats/summary)"] --> R["kubelet_stats Receiver (metric_groups: node, pod, container, volume)"]
    R --> P1["memory_limiter Processor"]
    P1 --> P2["resource/node Processor (upsert k8s.node.name)"]
    P2 --> P3["batch Processor"]
    P3 --> E1["prometheus Exporter (:8889/metrics)"]
    P3 --> E2["otlp_http/oneuptime Exporter (https://oneuptime.com/otlp)"]
    E1 --> PR["Prometheus + Alertmanager (Limit-Free Rules)"]
    E2 --> OU["OneUptime Metrics Monitor (PromQL Alerts & On-Call)"]
```

### Kubelet `v1alpha1.Summary` to OTel and Prometheus Metric Mapping

The table below maps each `/stats/summary` field to its exact OTel metric name, default enablement in `v0.166.0`, and the exact Prometheus metric name emitted by the `prometheus` exporter (verified by running `otel/opentelemetry-collector-contrib:0.166.0` against a live mock `/stats/summary` server):

| Kubelet `/stats/summary` JSON Field | OTel `kubelet_stats` Metric (`v0.166.0`) | Default Enabled | Prometheus Exported Metric Name | Key Labels / Attributes (with `resource/node`) |
| --- | --- | --- | --- | --- |
| `pods[].ephemeral-storage.usedBytes` | `k8s.pod.filesystem.usage` | Yes | `k8s_pod_filesystem_usage_bytes` | `k8s_namespace_name`, `k8s_pod_name`, `k8s_pod_uid`, `k8s_node_name` |
| `pods[].containers[].rootfs.usedBytes` | `container.filesystem.usage` | Yes | `container_filesystem_usage_bytes` | `k8s_namespace_name`, `k8s_pod_name`, `k8s_container_name`, `k8s_node_name` |
| `pods[].containers[].rootfs.usedBytes` | `k8s.container.ephemeral_storage.usage` | **No (opt-in)** | `k8s_container_ephemeral_storage_usage_bytes` | `fs_type="rootfs"`, `k8s_container_name`, `k8s_pod_name`, `k8s_node_name` |
| `pods[].containers[].logs.usedBytes` | `k8s.container.ephemeral_storage.usage` | **No (opt-in)** | `k8s_container_ephemeral_storage_usage_bytes` | `fs_type="logs"`, `k8s_container_name`, `k8s_pod_name`, `k8s_node_name` |
| `pods[].volume[].usedBytes` | `k8s.pod.volume.usage` | **No (opt-in + `volume` group)** | `k8s_pod_volume_usage_bytes` | `k8s_namespace_name`, `k8s_pod_name`, `k8s_volume_name`, `k8s_volume_type`, `k8s_node_name` |
| `node.fs.availableBytes` | `k8s.node.filesystem.available` | Yes | `k8s_node_filesystem_available_bytes` | `k8s_node_name` |
| `node.fs.capacityBytes` | `k8s.node.filesystem.capacity` | Yes | `k8s_node_filesystem_capacity_bytes` | `k8s_node_name` |
| `node.fs.inodes` / `inodesFree` | `k8s.node.filesystem.inode.count` / `.free` | **No (opt-in)** | `k8s_node_filesystem_inode_count` / `_free` | `k8s_node_name` |

Note one upstream limitation visible in `accumulator.go` line 66 (`// todo s.Runtime.ImageFs`): `kubelet_stats` in `v0.166.0` exports `node.fs` (`nodefs`) but does not yet emit a separate metric for `node.runtime.imageFs`. On nodes where `/var/lib/containerd` sits on a dedicated mount point separate from `/var/lib/kubelet`, keep `node_exporter` scraping `node_filesystem_avail_bytes` on the `imagefs` mount as well. For more on mapping kubelet's filesystem signals to host mounts, see [Map Kubelet Filesystem Eviction Signals to Host Mounts](https://oneuptime.com/blog/post/2026-11-29-map-kubelet-filesystem-signals-to-host-mounts/view).

### Least-Privilege RBAC and DaemonSet Collector Config

Grant the Collector DaemonSet `get` on `nodes/stats` (and `nodes/pods` only if you enable `extra_metadata_labels: [k8s.volume.type]` to distinguish `emptyDir` from PVCs). Avoid broad `nodes/proxy` permissions on production scrapers; see [Replace nodes/proxy With Fine-Grained Kubelet Permissions](https://oneuptime.com/blog/post/2026-11-29-replace-nodes-proxy-fine-grained-kubelet-permissions/view) for details.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: otel-kubelet-disk-monitor
rules:
  - apiGroups: [""]
    resources: ["nodes/stats"]
    verbs: ["get"]
  # Required only when extra_metadata_labels (such as k8s.volume.type) is enabled
  - apiGroups: [""]
    resources: ["nodes/pods"]
    verbs: ["get"]
```

Next, deploy the OpenTelemetry Collector DaemonSet configuration below (passing `K8S_NODE_NAME` via the Downward API `fieldRef: spec.nodeName` and `ONEUPTIME_TOKEN` from a Kubernetes Secret). This exact configuration passes `otel/opentelemetry-collector-contrib:0.166.0 validate` with exit code `0` and zero deprecation warnings:

```yaml
receivers:
  kubelet_stats:
    collection_interval: 30s
    auth_type: serviceAccount
    endpoint: "https://${env:K8S_NODE_NAME}:10250"
    ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
    metric_groups:
      - node
      - pod
      - container
      - volume
    extra_metadata_labels:
      - k8s.volume.type
    metrics:
      k8s.container.ephemeral_storage.usage:
        enabled: true
      k8s.pod.volume.usage:
        enabled: true
      k8s.node.filesystem.inode.count:
        enabled: true
      k8s.node.filesystem.inode.free:
        enabled: true

processors:
  memory_limiter:
    check_interval: 5s
    limit_mib: 256
    spike_limit_mib: 64
  resource/node:
    attributes:
      - key: k8s.node.name
        value: "${env:K8S_NODE_NAME}"
        action: upsert
  batch:
    send_batch_size: 1024
    timeout: 10s

exporters:
  prometheus:
    endpoint: "0.0.0.0:8889"
    without_scope_info: true
    resource_constant_labels:
      included:
        - "k8s.*"
  otlp_http/oneuptime:
    endpoint: "https://oneuptime.com/otlp"
    headers:
      x-oneuptime-token: "${env:ONEUPTIME_TOKEN}"
    compression: gzip
    timeout: 30s

service:
  pipelines:
    metrics:
      receivers: [kubelet_stats]
      processors: [memory_limiter, resource/node, batch]
      exporters: [prometheus, otlp_http/oneuptime]
```

On clusters whose kubelet serving certificate is signed by a custom CA instead of the cluster service account CA (common on AKS or self-managed clusters without kubelet serving cert bootstrapping), point `ca_file` at your kubelet CA bundle rather than disabling TLS verification.

Here is an excerpt of the actual Prometheus output produced by `otel/opentelemetry-collector-contrib:0.166.0` scraping a realistic `v1alpha1.Summary` and `/pods` fixture:

```text
container_filesystem_usage_bytes{k8s_container_name="worker",k8s_namespace_name="analytics",k8s_node_name="worker-node-01",k8s_pod_name="log-flooder-9a1b",k8s_pod_uid="3f2a1d80-6c4e-4b7a-9e12-8a4c2d1f0b3e"} 4.194304e+07
k8s_container_ephemeral_storage_usage_bytes{fs_type="logs",k8s_container_name="worker",k8s_namespace_name="analytics",k8s_node_name="worker-node-01",k8s_pod_name="log-flooder-9a1b",k8s_pod_uid="3f2a1d80-6c4e-4b7a-9e12-8a4c2d1f0b3e"} 7.301444403e+09
k8s_container_ephemeral_storage_usage_bytes{fs_type="rootfs",k8s_container_name="worker",k8s_namespace_name="analytics",k8s_node_name="worker-node-01",k8s_pod_name="log-flooder-9a1b",k8s_pod_uid="3f2a1d80-6c4e-4b7a-9e12-8a4c2d1f0b3e"} 4.194304e+07
k8s_node_filesystem_available_bytes{k8s_node_name="worker-node-01"} 4.294967296e+10
k8s_node_filesystem_capacity_bytes{k8s_node_name="worker-node-01"} 1.073741824e+11
k8s_pod_filesystem_usage_bytes{k8s_namespace_name="analytics",k8s_node_name="worker-node-01",k8s_pod_name="log-flooder-9a1b",k8s_pod_uid="3f2a1d80-6c4e-4b7a-9e12-8a4c2d1f0b3e"} 7.343387443e+09
k8s_pod_volume_usage_bytes{k8s_namespace_name="payments",k8s_node_name="worker-node-01",k8s_pod_name="payments-api-7f8c",k8s_pod_uid="9b7c4e12-1a3f-4d8e-b205-5c9e1f2a7d44",k8s_volume_name="scratch-dir",k8s_volume_type="emptyDir"} 4.294967296e+09
```

Look closely at `log-flooder-9a1b/worker` above: `container_filesystem_usage_bytes` shows only `40 MiB`, while `k8s_container_ephemeral_storage_usage_bytes{fs_type="logs"}` reveals the real culprit - `6.8 GiB` of container logs. Without opting into `k8s.container.ephemeral_storage.usage`, per-container log floods stay invisible until you inspect the pod rollup. Also notice that `resource_constant_labels` (`"k8s.*"`) carries `k8s_pod_uid` onto every pod, container, and volume metric, which is why the recording rules below deduplicate with `max by (...)` before summing `rootfs` and `logs` so DaemonSet rolling updates or StatefulSet pod recreations never double-count usage.

## Three Limit-Independent PromQL Alerting Patterns

Since unbounded containers have no `ephemeral-storage` limit to divide against, replace the broken `usage / limit` ratio with three complementary guardrails plus a low-noise governance alert:

1. **Share of Node Allocatable (`PodEphemeralStorageHighNodeShare`):** Alerts when a single pod consumes more than `15%` of its hosting node's allocatable `ephemeral-storage` (`kube_node_status_allocatable{resource="ephemeral_storage"}`, which already subtracts kubelet eviction reserves as explained in [Why Local Ephemeral Storage Allocatable Is Less Than Node Disk Capacity](https://oneuptime.com/blog/post/2026-08-28-local-ephemeral-storage-less-allocatable-than-node-disk-capacity/view)). Because the denominator is the pod's own node, the alert adapts automatically across heterogeneous node pools (`60 GiB` vs `500 GiB` disks).
2. **Growth Rate and Time-to-Node-Exhaustion (`PodEphemeralStorageFastGrowthExhaustion`):** Catches fast leaks while absolute usage is still small (for example `2 GiB`). One subtle PromQL math trap: avoid comparing `predict_linear(pod_usage[1h], 4 * 3600)` directly against `k8s_node_filesystem_available_bytes`, because the pod's *current* bytes have already been subtracted from the node's available space. Instead, compare the pod's **additional projected 4-hour growth** (`deriv(pod_usage[1h]) * 4 * 3600`) against the node's remaining free headroom above the `15%` `DiskPressure` buffer (`clamp_min(available - 0.15 * capacity, 0)`), and pair it via `or` with `predict_linear(pod_usage[1h], 4 * 3600) > 20 GiB` so leaks on huge 500 GiB+ disks still page early. Requiring `deriv > 512 KiB/s`, current size `> 1 GiB`, and `for: 15m` suppresses benign short-lived temp-file spikes.
3. **Unbounded Container Absolute Ceiling (`UnboundedContainerEphemeralStorageHigh`):** Sums `fs_type="rootfs"` and `fs_type="logs"` per container, checks whether combined usage exceeds `5 GiB`, and uses `unless` against `kube_pod_container_resource_limits{resource="ephemeral_storage"}` so it targets **only** containers without an `ephemeral-storage` limit. Legitimately large ETL containers that declare an explicit `20 GiB` limit will not trigger false pages.
4. **Namespace Governance Signal (`NamespaceContainersMissingEphemeralStorageLimit`):** Emits an `info`-level alert when non-system namespaces run containers without `ephemeral-storage` limits for over an hour, pointing directly to missing `LimitRange` or admission policy coverage.

| Alert Rule | What It Catches | Primary Signal | Handles Heterogeneous Nodes | Noise Guardrail |
| --- | --- | --- | --- | --- |
| `PodEphemeralStorageHighNodeShare` | Large static or slow-growing pods (`rootfs` + `logs` + `emptyDir`) | `pod_usage / node_allocatable > 0.15` | Yes (per-node denominator) | `for: 10m` |
| `PodEphemeralStorageFastGrowthExhaustion` | Fast leaks even when current usage is only 1-3 GiB | `deriv * 4h > node_headroom` or `predict_linear(4h) > 20 GiB` | Yes (uses live node headroom) | `deriv > 512 KiB/s`, `usage > 1 GiB`, `for: 15m` |
| `UnboundedContainerEphemeralStorageHigh` | Any unbounded container exceeding `5 GiB` across `rootfs + logs` | `container_usage > 5 GiB unless container_limit` | Fixed cluster safety cap | Scoped via `unless` to unbounded containers, `for: 10m` |
| `NamespaceContainersMissingEphemeralStorageLimit` | Policy drift when new workloads omit `ephemeral-storage` limits | Running containers `unless` `ephemeral_storage` limit | N/A (policy signal) | Excludes `kube-system`, `for: 1h`, `severity: info` |

### Complete `PrometheusRule` Manifest

The manifest below validates cleanly against the `prometheus-operator v0.95.2` `PrometheusRule` OpenAPI v3 CRD schema and passes `promtool check rules` in `quay.io/prometheus/prometheus:v3.16.0`:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: unbounded-container-disk-growth
  namespace: monitoring
  labels:
    release: kube-prometheus-stack
spec:
  groups:
    - name: k8s-ephemeral-storage.recording
      interval: 1m
      rules:
        - record: k8s:pod_ephemeral_storage_usage:bytes
          expr: |
            max by (k8s_namespace_name, k8s_pod_name, k8s_node_name) (
              k8s_pod_filesystem_usage_bytes
            )
        - record: k8s:container_ephemeral_storage_usage:bytes
          expr: |
            sum by (k8s_namespace_name, k8s_pod_name, k8s_container_name, k8s_node_name) (
              max by (k8s_namespace_name, k8s_pod_name, k8s_container_name, k8s_node_name, fs_type) (
                k8s_container_ephemeral_storage_usage_bytes{fs_type=~"rootfs|logs"}
              )
            )
        - record: k8s:container_ephemeral_storage_limit:bytes
          expr: |
            label_replace(
              label_replace(
                label_replace(
                  max by (namespace, pod, container) (
                    kube_pod_container_resource_limits{resource="ephemeral_storage", unit="byte"} > 0
                  ),
                  "k8s_namespace_name", "$1", "namespace", "(.*)"
                ),
                "k8s_pod_name", "$1", "pod", "(.*)"
              ),
              "k8s_container_name", "$1", "container", "(.*)"
            )
        - record: k8s:node_ephemeral_storage_allocatable:bytes
          expr: |
            label_replace(
              max by (node) (
                kube_node_status_allocatable{resource="ephemeral_storage", unit="byte"}
              ),
              "k8s_node_name", "$1", "node", "(.*)"
            )
        - record: k8s:node_filesystem_headroom:bytes
          expr: |
            clamp_min(
              max by (k8s_node_name) (k8s_node_filesystem_available_bytes)
              - (0.15 * max by (k8s_node_name) (k8s_node_filesystem_capacity_bytes)),
              0
            )

    - name: k8s-ephemeral-storage-unbounded.alerts
      interval: 1m
      rules:
        - alert: PodEphemeralStorageHighNodeShare
          expr: |
            (
              k8s:pod_ephemeral_storage_usage:bytes
              / on (k8s_node_name) group_left()
              k8s:node_ephemeral_storage_allocatable:bytes
            ) > 0.15
          for: 10m
          labels:
            severity: warning
          annotations:
            summary: "Pod {{ $labels.k8s_namespace_name }}/{{ $labels.k8s_pod_name }} uses >15% of node allocatable ephemeral storage"
            description: "Pod {{ $labels.k8s_namespace_name }}/{{ $labels.k8s_pod_name }} on node {{ $labels.k8s_node_name }} is consuming {{ $value | humanizePercentage }} of node allocatable ephemeral storage (writable layers + logs + disk-backed emptyDir)."

        - alert: PodEphemeralStorageFastGrowthExhaustion
          expr: |
            (
              (
                deriv(k8s:pod_ephemeral_storage_usage:bytes[1h]) * 4 * 3600
                > on (k8s_node_name) group_left()
                k8s:node_filesystem_headroom:bytes
              )
              or
              (
                predict_linear(k8s:pod_ephemeral_storage_usage:bytes[1h], 4 * 3600)
                > (20 * 1024 * 1024 * 1024)
              )
            )
            and
            (deriv(k8s:pod_ephemeral_storage_usage:bytes[1h]) > 524288)
            and
            (k8s:pod_ephemeral_storage_usage:bytes > 1073741824)
          for: 15m
          labels:
            severity: critical
          annotations:
            summary: "Pod {{ $labels.k8s_namespace_name }}/{{ $labels.k8s_pod_name }} ephemeral disk is growing rapidly"
            description: "Pod {{ $labels.k8s_namespace_name }}/{{ $labels.k8s_pod_name }} on node {{ $labels.k8s_node_name }} is projected to exhaust node DiskPressure headroom or exceed 20 GiB within 4 hours at its current 1-hour growth rate."

        - alert: UnboundedContainerEphemeralStorageHigh
          expr: |
            (
              k8s:container_ephemeral_storage_usage:bytes
              > (5 * 1024 * 1024 * 1024)
            )
            unless on (k8s_namespace_name, k8s_pod_name, k8s_container_name)
            k8s:container_ephemeral_storage_limit:bytes
          for: 10m
          labels:
            severity: warning
          annotations:
            summary: "Unbounded container {{ $labels.k8s_namespace_name }}/{{ $labels.k8s_pod_name }}/{{ $labels.k8s_container_name }} exceeds 5 GiB"
            description: "Container {{ $labels.k8s_container_name }} in {{ $labels.k8s_namespace_name }}/{{ $labels.k8s_pod_name }} on {{ $labels.k8s_node_name }} has no ephemeral-storage limit and is using {{ $value | humanize1024 }}B across rootfs and logs."

        - alert: NamespaceContainersMissingEphemeralStorageLimit
          expr: |
            count by (namespace) (
              (
                max by (namespace, pod, container) (
                  kube_pod_container_info{namespace!~"kube-system|kube-public|kube-node-lease"}
                )
                and on (namespace, pod)
                (max by (namespace, pod) (kube_pod_status_phase{phase="Running"}) == 1)
              )
              unless on (namespace, pod, container)
              (kube_pod_container_resource_limits{resource="ephemeral_storage", unit="byte"} > 0)
            ) > 0
          for: 1h
          labels:
            severity: info
          annotations:
            summary: "Namespace {{ $labels.namespace }} has {{ $value }} running containers without an ephemeral-storage limit"
            description: "One or more running containers in namespace {{ $labels.namespace }} have no resources.limits.ephemeral-storage configured. Add a LimitRange or admission policy so kubelet can enforce per-container eviction before node DiskPressure."
```

### Unit-Testing the Rules with `promtool test rules`

Never ship rate or `unless` alert rules without unit tests. Extract `spec` from the `PrometheusRule` into `rules.yaml` and run `promtool test rules` against synthetic series covering healthy workloads, multi-node isolation, sustained leaks vs short-lived bursts, and bounded-container exclusions:

```yaml
rule_files:
  - /work/rules.yaml

evaluation_interval: 1m

tests:
  # 1. Share-of-node-allocatable and multi-node isolation
  - interval: 1m
    input_series:
      - series: 'kube_node_status_allocatable{node="worker-node-01", resource="ephemeral_storage", unit="byte"}'
        values: '91268055040x30'
      - series: 'kube_node_status_allocatable{node="worker-node-02", resource="ephemeral_storage", unit="byte"}'
        values: '429496729600x30'
      # 1 GiB healthy pod on worker-node-01 -> silent
      - series: 'k8s_pod_filesystem_usage_bytes{k8s_namespace_name="payments", k8s_pod_name="normal-app", k8s_node_name="worker-node-01"}'
        values: '1073741824x30'
      # 16 GiB pod on 85 GiB allocatable node (18.8%) -> fires
      - series: 'k8s_pod_filesystem_usage_bytes{k8s_namespace_name="analytics", k8s_pod_name="big-cache", k8s_node_name="worker-node-01"}'
        values: '17179869184x30'
      # Identical 16 GiB pod on 400 GiB allocatable node (4%) -> silent
      - series: 'k8s_pod_filesystem_usage_bytes{k8s_namespace_name="analytics", k8s_pod_name="big-cache-node2", k8s_node_name="worker-node-02"}'
        values: '17179869184x30'
    alert_rule_test:
      - eval_time: 15m
        alertname: PodEphemeralStorageHighNodeShare
        exp_alerts:
          - exp_labels:
              severity: warning
              k8s_namespace_name: analytics
              k8s_pod_name: big-cache
              k8s_node_name: worker-node-01
            exp_annotations:
              summary: "Pod analytics/big-cache uses >15% of node allocatable ephemeral storage"
              description: "Pod analytics/big-cache on node worker-node-01 is consuming 18.82% of node allocatable ephemeral storage (writable layers + logs + disk-backed emptyDir)."

  # 2. Sustained leak vs benign short-lived burst
  - interval: 1m
    input_series:
      - series: 'k8s_node_filesystem_capacity_bytes{k8s_node_name="worker-node-01"}'
        values: '107374182400x90'
      - series: 'k8s_node_filesystem_available_bytes{k8s_node_name="worker-node-01"}'
        values: '37580963840x90'
      # Sustained +100 MiB/min leak -> +23.4 GiB in 4h > 20 GiB node headroom -> fires
      - series: 'k8s_pod_filesystem_usage_bytes{k8s_namespace_name="payments", k8s_pod_name="leaky-api", k8s_node_name="worker-node-01"}'
        values: '1073741824+104857600x89'
      # Brief 10-minute spike to 4 GiB then cleaned up -> silent
      - series: 'k8s_pod_filesystem_usage_bytes{k8s_namespace_name="batch", k8s_pod_name="short-burst", k8s_node_name="worker-node-01"}'
        values: '209715200x40 209715200+400000000x10 209715200x39'
    alert_rule_test:
      - eval_time: 75m
        alertname: PodEphemeralStorageFastGrowthExhaustion
        exp_alerts:
          - exp_labels:
              severity: critical
              k8s_namespace_name: payments
              k8s_pod_name: leaky-api
              k8s_node_name: worker-node-01
            exp_annotations:
              summary: "Pod payments/leaky-api ephemeral disk is growing rapidly"
              description: "Pod payments/leaky-api on node worker-node-01 is projected to exhaust node DiskPressure headroom or exceed 20 GiB within 4 hours at its current 1-hour growth rate."

  # 3. Unbounded container ceiling (rootfs + logs combined), duplicate-scrape safety, and bounded exclusion
  - interval: 1m
    input_series:
      # Unbounded log-flooder (with overlapping collector scrape / UID duplicate): 40 MiB rootfs + 6.5 GiB logs -> fires without double-counting
      - series: 'k8s_container_ephemeral_storage_usage_bytes{fs_type="rootfs", k8s_namespace_name="analytics", k8s_pod_name="log-flooder", k8s_container_name="worker", k8s_node_name="worker-node-01", k8s_pod_uid="uid-1"}'
        values: '41943040x25'
      - series: 'k8s_container_ephemeral_storage_usage_bytes{fs_type="logs", k8s_namespace_name="analytics", k8s_pod_name="log-flooder", k8s_container_name="worker", k8s_node_name="worker-node-01", k8s_pod_uid="uid-1"}'
        values: '6979321856x25'
      - series: 'k8s_container_ephemeral_storage_usage_bytes{fs_type="logs", k8s_namespace_name="analytics", k8s_pod_name="log-flooder", k8s_container_name="worker", k8s_node_name="worker-node-01", k8s_pod_uid="uid-1", instance="collector-new:8889"}'
        values: '6979321856x25'
      # Bounded container: 6.6 GiB total WITH a 10 GiB limit -> excluded by unless
      - series: 'k8s_container_ephemeral_storage_usage_bytes{fs_type="rootfs", k8s_namespace_name="etl", k8s_pod_name="bounded-job", k8s_container_name="etl", k8s_node_name="worker-node-01", k8s_pod_uid="uid-2"}'
        values: '6979321856x25'
      - series: 'k8s_container_ephemeral_storage_usage_bytes{fs_type="logs", k8s_namespace_name="etl", k8s_pod_name="bounded-job", k8s_container_name="etl", k8s_node_name="worker-node-01", k8s_pod_uid="uid-2"}'
        values: '104857600x25'
      - series: 'kube_pod_container_resource_limits{namespace="etl", pod="bounded-job", container="etl", node="worker-node-01", resource="ephemeral_storage", unit="byte"}'
        values: '10737418240x25'
    alert_rule_test:
      - eval_time: 15m
        alertname: UnboundedContainerEphemeralStorageHigh
        exp_alerts:
          - exp_labels:
              severity: warning
              k8s_namespace_name: analytics
              k8s_pod_name: log-flooder
              k8s_container_name: worker
              k8s_node_name: worker-node-01
            exp_annotations:
              summary: "Unbounded container analytics/log-flooder/worker exceeds 5 GiB"
              description: "Container worker in analytics/log-flooder on worker-node-01 has no ephemeral-storage limit and is using 6.539GiB across rootfs and logs."

  # 4. Namespace governance signal (excludes Completed pods and system namespaces)
  - interval: 1m
    input_series:
      - series: 'kube_pod_container_info{namespace="payments", pod="api-1", container="app"}'
        values: '1x70'
      - series: 'kube_pod_container_info{namespace="payments", pod="api-1", container="sidecar"}'
        values: '1x70'
      - series: 'kube_pod_status_phase{namespace="payments", pod="api-1", phase="Running"}'
        values: '1x70'
      - series: 'kube_pod_container_resource_limits{namespace="payments", pod="api-1", container="sidecar", resource="ephemeral_storage", unit="byte"}'
        values: '1073741824x70'
      # Completed Job pod without a limit -> excluded by phase="Running" == 1
      - series: 'kube_pod_container_info{namespace="batch", pod="nightly-1", container="worker"}'
        values: '1x70'
      - series: 'kube_pod_status_phase{namespace="batch", pod="nightly-1", phase="Running"}'
        values: '0x70'
      # System namespace pod without a limit -> excluded by namespace regex
      - series: 'kube_pod_container_info{namespace="kube-system", pod="coredns-1", container="coredns"}'
        values: '1x70'
      - series: 'kube_pod_status_phase{namespace="kube-system", pod="coredns-1", phase="Running"}'
        values: '1x70'
    alert_rule_test:
      - eval_time: 65m
        alertname: NamespaceContainersMissingEphemeralStorageLimit
        exp_alerts:
          - exp_labels:
              severity: info
              namespace: payments
            exp_annotations:
              summary: "Namespace payments has 1 running containers without an ephemeral-storage limit"
              description: "One or more running containers in namespace payments have no resources.limits.ephemeral-storage configured. Add a LimitRange or admission policy so kubelet can enforce per-container eviction before node DiskPressure."
```

Run both checks with the Prometheus `v3.16.0` image:

```bash
docker run --rm --entrypoint promtool \
  -v "$(pwd):/work:ro" \
  quay.io/prometheus/prometheus:v3.16.0 \
  check rules /work/rules.yaml

docker run --rm --entrypoint promtool \
  -v "$(pwd):/work:ro" \
  quay.io/prometheus/prometheus:v3.16.0 \
  test rules /work/rules_test.yaml
```

```text
Checking /work/rules.yaml
  SUCCESS: 9 rules found
Processing test file: /work/rules_test.yaml
  SUCCESS
```

## Instant On-Call Triage: Ranking `rootfs`, `logs`, and `emptyDir` Live

When an alert fires - or when you need to diagnose a node that does not yet have the OTel Collector DaemonSet deployed - an on-call engineer with API-server `nodes/proxy` access can query kubelet's `/stats/summary` directly via `kubectl get --raw` with zero agents installed (while production DaemonSet scrapers continue using direct least-privilege `nodes/stats` access).

Save the script below as `audit-node-ephemeral.sh`. It uses `jq` safely against optional/null fields (common for newly created containers whose first stats tick has not completed) and excludes PersistentVolumeClaims (`select(.pvcRef == null)`) from the non-PVC volume column so a 20 GiB database PVC never obscures a 4 GiB `emptyDir` leak:

```bash
#!/usr/bin/env bash
set -euo pipefail

NODE="${1:-}"
TOP_N="${2:-15}"

if [[ -z "$NODE" ]]; then
  echo "Usage: $0 <node-name> [top-n]" >&2
  exit 1
fi

SUMMARY_JSON=$(kubectl get --raw "/api/v1/nodes/${NODE}/proxy/stats/summary")

printf '=== Node %s Filesystem Summary ===\n' "$NODE"
jq -r '
  def mib(b): ((b // 0) / 1048576 | floor);
  def pct(a; c): if (c // 0) > 0 then (((a // 0) * 1000 / c) | floor / 10) else 0 end;
  [
    ["FILESYSTEM", "CAPACITY_MiB", "USED_MiB", "AVAIL_MiB", "AVAIL_PCT", "INODES_FREE_PCT"],
    [
      "nodefs",
      mib(.node.fs.capacityBytes),
      mib(.node.fs.usedBytes),
      mib(.node.fs.availableBytes),
      pct(.node.fs.availableBytes; .node.fs.capacityBytes),
      pct(.node.fs.inodesFree; .node.fs.inodes)
    ],
    (if .node.runtime.imageFs then [
      "imagefs",
      mib(.node.runtime.imageFs.capacityBytes),
      mib(.node.runtime.imageFs.usedBytes),
      mib(.node.runtime.imageFs.availableBytes),
      pct(.node.runtime.imageFs.availableBytes; .node.runtime.imageFs.capacityBytes),
      pct(.node.runtime.imageFs.inodesFree; .node.runtime.imageFs.inodes)
    ] else empty end),
    (if .node.runtime.containerFs then [
      "containerfs",
      mib(.node.runtime.containerFs.capacityBytes),
      mib(.node.runtime.containerFs.usedBytes),
      mib(.node.runtime.containerFs.availableBytes),
      pct(.node.runtime.containerFs.availableBytes; .node.runtime.containerFs.capacityBytes),
      pct(.node.runtime.containerFs.inodesFree; .node.runtime.containerFs.inodes)
    ] else empty end)
  ] | .[] | @tsv
' <<< "$SUMMARY_JSON" | column -t

printf '\n=== Top %s Pods by Ephemeral Storage (MiB) ===\n' "$TOP_N"
jq -r --argjson n "$TOP_N" '
  def mib(b): ((b // 0) / 1048576 | floor);
  (["NAMESPACE", "POD", "EPHEMERAL_MiB", "ROOTFS_MiB", "LOGS_MiB", "NON_PVC_VOL_MiB"],
  (
    (.pods // [])
    | map({
        ns: (.podRef.namespace // "-"),
        pod: (.podRef.name // "-"),
        eph: (.["ephemeral-storage"].usedBytes // 0),
        rootfs: ([(.containers // [])[] | (.rootfs.usedBytes // 0)] | add // 0),
        logs: ([(.containers // [])[] | (.logs.usedBytes // 0)] | add // 0),
        vols: ([(.volume // [])[] | select(.pvcRef == null) | (.usedBytes // 0)] | add // 0)
      })
    | sort_by(-.eph)
    | .[:$n][]
    | [.ns, .pod, mib(.eph), mib(.rootfs), mib(.logs), mib(.vols)]
  )) | @tsv
' <<< "$SUMMARY_JSON" | column -t

printf '\n=== Top %s Containers by Writable Layer + Logs (MiB) ===\n' "$TOP_N"
jq -r --argjson n "$TOP_N" '
  def mib(b): ((b // 0) / 1048576 | floor);
  (["NAMESPACE", "POD", "CONTAINER", "TOTAL_MiB", "ROOTFS_MiB", "LOGS_MiB"],
  (
    (.pods // [])
    | map(. as $p | (.containers // [])[] | {
        ns: ($p.podRef.namespace // "-"),
        pod: ($p.podRef.name // "-"),
        ctr: (.name // "-"),
        rootfs: (.rootfs.usedBytes // 0),
        logs: (.logs.usedBytes // 0),
        total: ((.rootfs.usedBytes // 0) + (.logs.usedBytes // 0))
      })
    | sort_by(-.total)
    | .[:$n][]
    | [.ns, .pod, .ctr, mib(.total), mib(.rootfs), mib(.logs)]
  )) | @tsv
' <<< "$SUMMARY_JSON" | column -t
```

Running `./audit-node-ephemeral.sh worker-node-01 10` against a live `/stats/summary` payload immediately separates writable-layer leaks, log floods, and `emptyDir` growth:

```text
=== Node worker-node-01 Filesystem Summary ===
FILESYSTEM  CAPACITY_MiB  USED_MiB  AVAIL_MiB  AVAIL_PCT  INODES_FREE_PCT
nodefs      102400        61440     40960      40         88.5
imagefs     102400        17408     40960      40         88.5

=== Top 10 Pods by Ephemeral Storage (MiB) ===
NAMESPACE  POD                EPHEMERAL_MiB  ROOTFS_MiB  LOGS_MiB  NON_PVC_VOL_MiB
payments   payments-api-7f8c  13856          9228        532       4096
analytics  log-flooder-9a1b   7003           40          6963      0
default    starting-pod-0001  0              0           0         0

=== Top 10 Containers by Writable Layer + Logs (MiB) ===
NAMESPACE  POD                CONTAINER  TOTAL_MiB  ROOTFS_MiB  LOGS_MiB
payments   payments-api-7f8c  api        9728       9216        512
analytics  log-flooder-9a1b   worker     7003       40          6963
payments   payments-api-7f8c  envoy      32         12          20
default    starting-pod-0001  init-wait  0          0           0
```

Once you see which column dominates, follow a deterministic remediation path instead of blindly cordoning the node:

```mermaid
flowchart TD
    A["Limit-free alert fires on pod or container"] --> B["Run audit-node-ephemeral.sh against hosting node"]
    B --> C{"Which bucket dominates?"}
    C -- "ROOTFS_MiB" --> D["Inspect writable layer paths (/tmp, /var/cache, heap dumps)"]
    D --> E["Recycle pod to reclaim overlayfs upperdir, set readOnlyRootFilesystem: true"]
    C -- "LOGS_MiB" --> F["Check container verbosity and kubelet containerLogMaxSize / containerLogMaxFiles"]
    F --> G["Lower log level or fix crash-looping stack traces; verify kubelet log rotation"]
    C -- "NON_PVC_VOL_MiB" --> H["Check emptyDir mount path and application scratch cleanup"]
    H --> I["Set emptyDir.sizeLimit or move scratch to generic ephemeral PVC"]
    E --> J["Add namespace LimitRange for ephemeral-storage defaults"]
    G --> J
    I --> J
```

| Dominant Bucket | Typical Root Cause | Immediate Mitigation | Permanent Prevention |
| --- | --- | --- | --- |
| `ROOTFS_MiB` (Writable layer) | Uncleaned `/tmp` uploads, JVM heap dumps, debug files written to container overlayfs | Roll/delete the single pod to release its overlayfs writable layer | Set `securityContext.readOnlyRootFilesystem: true`, mount bounded `emptyDir` for scratch, add `ephemeral-storage` limit |
| `LOGS_MiB` (Container stdout/stderr) | Unthrottled `DEBUG` logging, tight error retry loops, misconfigured kubelet log rotation | Reduce log verbosity or restart pod; check kubelet `containerLogMaxSize` and `containerLogMaxFiles` | Enforce kubelet log rotation (`containerLogMaxSize`, `containerLogMaxFiles`), add `ephemeral-storage` limit |
| `NON_PVC_VOL_MiB` (`emptyDir`) | Unbounded scratch/cache directory growing on `nodefs` | Clear stale scratch files or roll pod | Set `emptyDir.sizeLimit` and pod `ephemeral-storage` limits (see [emptyDir sizeLimit vs ephemeral-storage Limit](https://oneuptime.com/blog/post/2026-08-28-emptydir-sizelimit-vs-ephemeral-storage-limit/view)) |
| Node `nodefs` / `imagefs` high, pods low | Unreclaimed dead containers, huge image layers, or deleted-but-open host files | Inspect `crictl images` and `lsof +L1` on the host | Tune kubelet image GC thresholds; see [Why DiskPressure Stays True After Freeing Disk Space](https://oneuptime.com/blog/post/2026-11-29-explain-diskpressure-after-freeing-node-disk-space/view) |

## Closing the Gap Permanently (LimitRange + OneUptime Alerts)

Limit-free alerting stops outages today, but you still want kubelet to isolate runaway pods individually instead of waiting for a human to respond. Applying a namespace `LimitRange` injects default `ephemeral-storage` requests and limits onto every container that omits them at admission time:

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: default-ephemeral-storage
  namespace: payments
spec:
  limits:
    - type: Container
      default:
        ephemeral-storage: 4Gi
      defaultRequest:
        ephemeral-storage: 512Mi
```

Keep two operational facts in mind when rolling out a `LimitRange`:

- Kubernetes injects `LimitRange` defaults only when pods are **created**; existing running pods remain unbounded until you roll their Deployments or StatefulSets.
- Keep the three limit-free alerts enabled even after rolling out `LimitRange` defaults, because newly created namespaces, third-party Helm charts, or DaemonSets frequently slip through without limits. For a complete namespace governance setup including `ResourceQuota`, see [Configure Namespace Defaults and Quotas for Ephemeral Storage](https://oneuptime.com/blog/post/2026-08-28-namespace-defaults-quotas-kubernetes-ephemeral-storage/view) and [Configure Ephemeral Storage Limits in Kubernetes](https://oneuptime.com/blog/post/2026-02-09-ephemeral-storage-limits/view).

If you centralize cluster telemetry in OneUptime, the `otlp_http/oneuptime` exporter in the Collector DaemonSet above already streams `k8s.pod.filesystem.usage`, `k8s.container.ephemeral_storage.usage` (`rootfs` and `logs`), `k8s.pod.volume.usage`, and `k8s.node.filesystem.available` straight into OneUptime's [OpenTelemetry ingestion pipeline](https://oneuptime.com/docs/en/telemetry/open-telemetry). From there, you can run the exact same share-of-node and `deriv` / `predict_linear` queries inside a [OneUptime Metrics Monitor](https://oneuptime.com/docs/en/monitor/metrics-monitor) using [PromQL](https://oneuptime.com/docs/en/telemetry/promql) to trigger on-call incidents long before `DiskPressure` evicts a single pod.

## Summary

- Never rely solely on `usage / kube_pod_container_resource_limits{resource="ephemeral_storage"}` for container disk alerting - it returns an empty vector for every container that lacks a limit.
- Do not rely on `/metrics/resource` (no disk metrics) or `/metrics/cadvisor` (`hasFilesystem := false` for containerd in cAdvisor `lib/v0.60.5`). Scrape kubelet `/stats/summary` instead - it is the exact data source kubelet's eviction manager uses.
- In OpenTelemetry Collector `v0.166.0`, use `kubelet_stats`, add `volume` to `metric_groups`, opt into `k8s.container.ephemeral_storage.usage` (to capture `fs.type="logs"` alongside `rootfs`) and `k8s.pod.volume.usage`, and upsert `k8s.node.name` via the `resource` processor.
- Combine share-of-node-allocatable (`> 15%`), 4-hour growth-rate / node-headroom exhaustion (`deriv` + `predict_linear`), and an `unless`-scoped absolute ceiling (`> 5 GiB`) to catch every unbounded disk leak hours before `DiskPressure` hits a node.
