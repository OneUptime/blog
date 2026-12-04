# Restore Missing Node Labels in kube-state-metrics Without Enabling All Labels

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Kube-state-metrics, Prometheus, Cardinality, Observability

Description: Configure kube-state-metrics --metric-labels-allowlist to export specific Kubernetes node labels in kube_node_labels without triggering wildcard cardinality spikes.

You upgrade `kube-state-metrics` (or deploy a fresh monitoring stack with `kube-prometheus-stack` or `grafana/k8s-monitoring`) and open your cluster capacity dashboards. Every panel grouped by availability zone, instance type, or node pool is blank.

You run `kubectl get nodes --show-labels` and confirm the labels are definitely there: `topology.kubernetes.io/zone`, `node.kubernetes.io/instance-type`, `eks.amazonaws.com/nodegroup`, `karpenter.sh/nodepool`. Then you curl `kube-state-metrics` directly on `/metrics` and see the same symptom reported in [grafana/k8s-monitoring-helm#687](https://github.com/grafana/k8s-monitoring-helm/issues/687):

```text
# HELP kube_node_annotations Kubernetes annotations converted to Prometheus labels.
# TYPE kube_node_annotations gauge
# HELP kube_node_created [STABLE] Unix creation timestamp
# TYPE kube_node_created gauge
kube_node_created{node="ip-10-0-0-121"} 1.701279673e+09
kube_node_created{node="ip-10-0-0-185"} 1.70127964e+09
# HELP kube_node_labels [STABLE] Kubernetes labels converted to Prometheus labels.
# TYPE kube_node_labels gauge
# HELP kube_node_role The role of a cluster node.
# TYPE kube_node_role gauge
kube_node_role{node="ip-10-0-0-121",role="control-plane"} 1
```

The `# HELP` and `# TYPE` lines for `kube_node_labels` are present, `kube_node_role` right underneath is populated, and yet there are zero `kube_node_labels` time series.

Search GitHub issues for that symptom and the top copy-paste answer is almost always:

```yaml
metricLabelsAllowlist:
  - nodes=[*]
```

That fixes the blank dashboard in two minutes, and quietly plants a cardinality and label-collision trap in your Prometheus TSDB. Here is why `kube_node_labels` drops node labels by default, how `kube-state-metrics` parses and sanitizes `--metric-labels-allowlist` under the hood, and how to export only the exact node labels your queries need across standalone deployments, `kube-prometheus-stack`, and `grafana/k8s-monitoring`.

---

## Why `kube_node_labels` Is Empty by Default

`kube-state-metrics` changed how it handles Kubernetes object labels across two major milestones:

1. **`v2.0.0` (April 2021):** Introduced `--metric-labels-allowlist` with an empty default. Previously in `v1.x`, every label on every object was exported automatically, causing severe memory spikes in large clusters. Between `v2.0.0` and `v2.9.2`, `kube_node_labels` still emitted one bare sample per node carrying only the `node` label (`kube_node_labels{node="my-node"} 1`) with zero `label_*` labels, as seen in [kubernetes/kube-state-metrics#1968](https://github.com/kubernetes/kube-state-metrics/issues/1968).
2. **`v2.10.0` (August 2023, PR #2145):** Stopped emitting `kube_*_labels` and `kube_*_annotations` series completely whenever their allowlist is empty, saving memory for clusters that do not opt in.

In `kube-state-metrics` `v2.20.0`, you can see this exact check in [`internal/store/node.go`](https://github.com/kubernetes/kube-state-metrics/blob/v2.20.0/internal/store/node.go#L210-L233):

```go
func createNodeLabelsGenerator(allowLabelsList []string) generator.FamilyGenerator {
	return *generator.NewFamilyGeneratorWithStability(
		descNodeLabelsName,
		descNodeLabelsHelp,
		metric.Gauge,
		basemetrics.STABLE,
		"",
		wrapNodeFunc(func(n *v1.Node) *metric.Family {
			if len(allowLabelsList) == 0 {
				return &metric.Family{}
			}
			labelKeys, labelValues := createPrometheusLabelKeysValues("label", n.Labels, allowLabelsList)
			return &metric.Family{
				Metrics: []*metric.Metric{
					{
						LabelKeys:   labelKeys,
						LabelValues: labelValues,
						Value:       1,
					},
				},
			}
		}),
	)
}
```

Three subtle details in `internal/store/node.go` explain everything you saw in `/metrics`:

- **Why `# HELP` and `# TYPE` still show up:** `ExtractMetricFamilyHeaders` in `pkg/metric_generator/generator.go` renders the family headers for every registered generator even when the generator returns an empty `&metric.Family{}`.
- **Why `kube_node_role` still works:** `createNodeRoleFamilyGenerator` (`internal/store/node.go:235-259`) scans `n.Labels` directly for keys starting with `node-role.kubernetes.io/` and does not consult `--metric-labels-allowlist`.
- **What default labels `kube_node_labels` attaches:** `wrapNodeFunc` (`internal/store/node.go:538-550`) merges `descNodeLabelsDefaultLabels = []string{"node"}` onto every node metric. Unlike pod metrics, `kube_node_labels` carries only `node="<name>"` plus whatever allowlisted `label_*` pairs match.

Here is the complete pipeline from a Kubernetes `Node` object to a PromQL join:

```mermaid
flowchart LR
    K8sNode["Kubernetes Node Object (n.Labels map)"]
    Check{"allowLabelsList for nodes empty?"}
    Empty["Return empty metric.Family (HELP/TYPE only, 0 series)"]
    Match["createPrometheusLabelKeysValues (exact lookup or single-* pattern)"]
    Sanitize["SanitizeLabelName + toSnakeCase + prefix label_"]
    Conflict["Resolve collisions (_conflict1, _conflict2 in ASCII order)"]
    Emit["Emit kube_node_labels gauge (node + allowed label_* keys = 1)"]
    Scrape["Prometheus / Alloy / OTel Scrape"]
    Join["PromQL * on (cluster, node) group_left (...)"]

    K8sNode --> Check
    Check -- "Yes (default)" --> Empty
    Check -- "No (--metric-labels-allowlist)" --> Match
    Match --> Sanitize
    Sanitize --> Conflict
    Conflict --> Emit
    Emit --> Scrape
    Scrape --> Join
```

---

## Why `nodes=[*]` Is a Cardinality and Stability Trap

People often defend `nodes=[*]` by pointing out that clusters have far fewer nodes than pods, so exporting all node labels seems harmless. In real production clusters, `nodes=[*]` still breaks things in three distinct ways.

### 1. Massive Label Bloat from Hardware and Cloud Agents

A bare kubeadm node starts with roughly 6-8 labels. A production EKS, GKE, or GPU node quickly accumulates 50-120+ labels from:

- **Node Feature Discovery (NFD):** `feature.node.kubernetes.io/cpu-cpuid.*`, `feature.node.kubernetes.io/kernel-config.*`, `feature.node.kubernetes.io/pci-*` (easily 60+ labels per node).
- **GPU Operator and device plugins:** `nvidia.com/cuda.driver.*`, `nvidia.com/gpu.*`, `nvidia.com/mig.*`.
- **CSI drivers and storage topologies:** `topology.ebs.csi.aws.com/zone`, `topology.disk.csi.azure.com/zone`, `csi.volume.kubernetes.io/nodeid`.
- **Autoscalers and fleet automation:** Karpenter capacity/instance attributes, image-builder build IDs, patch status tags, or draining state labels.

Every one of those labels is repeated on every scrape of `kube_node_labels`, inflating scrape payload size, Prometheus head-block memory, WAL size, and remote-write bandwidth. For a deeper breakdown of how host-level label bloat translates directly into ingestion cost, see our guide on [how high-cardinality host labels inflate metrics cost](https://oneuptime.com/blog/post/2026-07-31-high-cardinality-host-labels/view).

### 2. Label Churn Multiplies Active Time Series and Breaks `group_left` Joins

In Prometheus, a time series is uniquely identified by its metric name plus its **entire** set of label key-value pairs. Whenever any controller adds, removes, or updates a single allowlisted label on a node (for example, a compliance agent updating a patch-timestamp label, a GPU MIG reconfigurator, or a custom health-labeler), `kube-state-metrics` emits a brand-new `kube_node_labels` labelset.

```mermaid
sequenceDiagram
    participant Ctrl as Node Label Controller
    participant KSM as kube-state-metrics
    participant Prom as Prometheus TSDB

    Note over Ctrl,Prom: Case A: nodes=[*] (Full Wildcard)
    KSM->>Prom: Scrape t1: kube_node_labels{node="n1", label_topology_kubernetes_io_zone="us-east-1a", label_patch_rev="41"} 1
    Ctrl->>KSM: Watch update: patch-rev changed from 41 to 42
    KSM->>Prom: Scrape t2: kube_node_labels{node="n1", label_topology_kubernetes_io_zone="us-east-1a", label_patch_rev="42"} 1
    Note over Prom: Old series stays in TSDB head until compaction; new series created
    Note over Prom: Overlapping scrapes, HA replicas, or missing staleness markers break joins

    Note over Ctrl,Prom: Case B: Explicit Allowlist nodes=[topology.kubernetes.io/zone]
    KSM->>Prom: Scrape t1: kube_node_labels{node="n1", label_topology_kubernetes_io_zone="us-east-1a"} 1
    Ctrl->>KSM: Watch update: patch-rev changed from 41 to 42
    KSM->>Prom: Scrape t2: kube_node_labels{node="n1", label_topology_kubernetes_io_zone="us-east-1a"} 1
    Note over Prom: Exact same labelset. Zero new time series, zero join errors.
```

If you are already seeing Prometheus memory climbs from dynamic label churn, our [Prometheus cardinality explosion label investigation playbook](https://oneuptime.com/blog/post/2026-09-29-prometheus-cardinality-explosion-label-investigation/view) walks through isolating the exact churning label keys.

### 3. Silent `_conflictN` Label Renames

When two distinct Kubernetes labels on the same node normalize to the same Prometheus label name, `kube-state-metrics` cannot emit duplicate label keys (Prometheus rejects samples with duplicate label names). Instead, `mapToPrometheusLabels` in [`internal/store/utils.go`](https://github.com/kubernetes/kube-state-metrics/blob/v2.20.0/internal/store/utils.go#L85-L163) renames **both** colliding labels with `_conflict1` and `_conflict2` suffixes.

Under `nodes=[*]`, a single new node label added by a third-party chart (for example, `ec2.amazonaws.com/name` colliding with `ec2.amazonaws.com/Name`, or `team.owner` colliding with `team-owner`) can rename an existing dashboard label into `label_team_owner_conflict1` on nodes that carry both keys while leaving it as `label_team_owner` on nodes that carry only one.

### Choosing the Right Strategy

```mermaid
flowchart TD
    Start["Need node metadata in Prometheus queries?"]
    BuiltIn{"Is it only node role, kernel/OS image, provider ID, or taints?"}
    UseNative["Keep allowlist empty: use kube_node_role, kube_node_info, kube_node_spec_taint"]
    KnownKeys{"Do you know the exact 5-15 node label keys needed?"}
    Explicit["BEST: Explicit allowlist nodes=[topology.kubernetes.io/zone,...]"]
    ScopedPrefix{"Do all custom labels share a clean, bounded prefix?"}
    PartialWild["GOOD: Exact keys + single-* prefix nodes=[topology.kubernetes.io/*,platform.company.io/*]"]
    WildcardWarn["AVOID nodes=[*]: only use temporarily in staging, or pair with strict metric_relabel_configs labelkeep"]

    Start --> BuiltIn
    BuiltIn -- "Yes" --> UseNative
    BuiltIn -- "No" --> KnownKeys
    KnownKeys -- "Yes" --> Explicit
    KnownKeys -- "No" --> ScopedPrefix
    ScopedPrefix -- "Yes" --> PartialWild
    ScopedPrefix -- "No" --> WildcardWarn
```

---

## Exact `--metric-labels-allowlist` Syntax and Parser Gotchas

Every detail below is verified against `kube-state-metrics` `v2.20.0` source (`pkg/options/types.go`, `internal/store/builder.go`, and `internal/store/utils.go`) and tested directly against the `registry.k8s.io/kube-state-metrics/kube-state-metrics:v2.20.0` container image.

### Basic Grammar

Pass a comma-separated list of `resource=[label1,label2,...]` pairs, using the **plural** Kubernetes resource name:

```text
--metric-labels-allowlist=nodes=[topology.kubernetes.io/zone,topology.kubernetes.io/region,node.kubernetes.io/instance-type,kubernetes.io/arch,kubernetes.io/os]
```

To allow labels on multiple resources in the same flag, separate resource blocks with a comma:

```text
--metric-labels-allowlist=nodes=[topology.kubernetes.io/zone,node.kubernetes.io/instance-type],namespaces=[team,environment]
```

### Partial Wildcards (Single `*` Only)

You do **not** have to choose between listing every single key manually and enabling `nodes=[*]`. `kube-state-metrics` supports **partial wildcards** per label pattern, such as `topology.kubernetes.io/*` or `karpenter.sh/*`.

In `internal/store/utils.go:234-249`, `expandWildcard` escapes all literal regex characters with `regexp.QuoteMeta` (so dots like `.` match literal dots, not arbitrary characters), replaces `*` with `.*`, and anchors the pattern with `^...$`.

However, `MaxPartialWildcardsPerLabel` (`pkg/options/types.go:35`) is hardcoded to `1`. Passing two `*` characters in a single key pattern causes `kube-state-metrics` to exit immediately at startup:

```bash
$ docker run --rm registry.k8s.io/kube-state-metrics/kube-state-metrics:v2.20.0 \
    --metric-labels-allowlist='nodes=[*gpu*]'
Error: invalid argument "nodes=[*gpu*]" for "--metric-labels-allowlist" flag: invalid format, only one wildcard per label allowed
```

### Six Parser Pitfalls That Silently Drop Labels or Crash Startup

| Configuration Mistake | What Actually Happens in `v2.20.0` | Source Reference | Fix |
| :--- | :--- | :--- | :--- |
| Repeating `nodes=[...]` twice in Helm `metricLabelsAllowlist` (rendered as `nodes=[a],nodes=[b]`) | `LabelsAllowList.Set` resets `m[name] = []string{}` on each `=`; the **second entry silently overwrites the first**, dropping `a` | `pkg/options/types.go:272-278` | Combine all node labels into one `nodes=[a,b]` entry |
| Passing `--metric-labels-allowlist` twice in `args:` | `Set` allocates a fresh map `m` and replaces `*l = m`; the **second flag silently wipes out the first** | `pkg/options/types.go:251,316` | Pass a single `--metric-labels-allowlist=...` flag |
| Putting full `*` after another key (`nodes=[kubernetes.io/os,*]`) | Full wildcard `*` is only honored at index `0`; later `*` entries are **silently ignored** | `internal/store/utils.go:203-208` | Use explicit keys or scoped prefix patterns (`prefix/*`) |
| Combining `*=[...]` with `nodes=[...]` (`nodes=[zone],*=[app]`) | Resource key `*` **takes precedence over all other resource keys** and replaces `nodes` with `[app]` | `internal/store/builder.go:255-264` | List each resource explicitly instead of mixing `*` |
| Using singular `node=[...]` instead of `nodes=[...]` | Fails at startup: `resource node does not exist. Available resources: ...` | `internal/store/builder.go:249-253` | Always use plural resource names (`nodes`, `pods`, `namespaces`) |
| Using more than one `*` in a pattern (`nodes=[*gpu*]`) | Fails at startup: `invalid format, only one wildcard per label allowed` | `pkg/options/types.go:35,309-313` | Limit each pattern to one `*` (e.g., `nvidia.com/*`) |

---

## How Kubernetes Node Labels Convert to Prometheus `label_*` Names

Before writing PromQL queries, it helps to know the exact deterministic transformation `kube-state-metrics` applies in [`internal/store/utils.go`](https://github.com/kubernetes/kube-state-metrics/blob/v2.20.0/internal/store/utils.go#L85-L163):

1. **Replace invalid characters:** `SanitizeLabelName` replaces every character matching `[^a-zA-Z0-9_]` (dots `.`, slashes `/`, hyphens `-`) with `_`.
2. **Convert camelCase to snake_case:** `toSnakeCase` splits `([a-z0-9])([A-Z])` into `${1}_${2}` and lowercases the entire string. So `ec2.amazonaws.com/aws-autoscaling-groupName` becomes `ec2_amazonaws_com_aws_autoscaling_group_name`.
3. **Prepend `label_`:** `labelName` prepends `"label_"` to the sanitized result.
4. **Resolve collisions in ASCII sort order:** All matched Kubernetes label keys on a node are sorted lexicographically (`slices.Sort`). If two keys produce the same Prometheus name, the first emitted key is retroactively renamed to `<name>_conflict1` and the second gets `<name>_conflict2`. Because ASCII `-` (45) sorts before `.` (46) which sorts before `_` (95), a node carrying both `tier-name` and `tier.name` gets:
   - `tier-name` -> `label_tier_name_conflict1`
   - `tier.name` -> `label_tier_name_conflict2`

Watch out for case collisions too. Even the curated default list in `grafana/k8s-monitoring` includes both `ec2.amazonaws.com/Name` and `ec2.amazonaws.com/name` as well as `ec2.amazonaws.com/aws-autoscaling-groupName` and `ec2.amazonaws.com/aws-autoscaling-group-name`. If a single node carries both spellings, `kube-state-metrics` renames them to `_conflict1` and `_conflict2` automatically. Keep your own allowlist free of pairs that normalize to the same Prometheus name.

---

## Recommended Minimal Node Label Allowlist

Before editing your Helm values or Deployment manifest, inspect what labels actually exist on your cluster nodes and how many each node carries:

```bash
# Count how many labels each node currently has
kubectl get nodes -o json \
  | jq -r '.items[] | "\(.metadata.name)\t\(.metadata.labels | length) labels"'

# List all distinct label keys across all nodes with node counts
kubectl get nodes -o json \
  | jq -r '.items[].metadata.labels | keys[]' \
  | sort | uniq -c | sort -rn
```

For most Kubernetes clusters, 8-12 static topology, compute, and pool labels cover almost every operational dashboard, SLO breakdown, and cost-attribution query while keeping cardinality strictly bounded to **one series per node**:

| Kubernetes Node Label Key | Prometheus Label in `kube_node_labels` | Platform | Typical Use Case |
| :--- | :--- | :--- | :--- |
| `topology.kubernetes.io/zone` | `label_topology_kubernetes_io_zone` | All K8s | AZ failure detection, zonal capacity balance |
| `topology.kubernetes.io/region` | `label_topology_kubernetes_io_region` | All K8s | Multi-region dashboards and rollups |
| `node.kubernetes.io/instance-type` | `label_node_kubernetes_io_instance_type` | All K8s | Instance family mix, right-sizing, cost |
| `kubernetes.io/arch` | `label_kubernetes_io_arch` | All K8s | `amd64` vs `arm64` Graviton/Tau tracking |
| `kubernetes.io/os` | `label_kubernetes_io_os` | All K8s | Linux vs Windows node pool separation |
| `eks.amazonaws.com/nodegroup` | `label_eks_amazonaws_com_nodegroup` | AWS EKS | Managed node group utilization & alerts |
| `eks.amazonaws.com/capacityType` | `label_eks_amazonaws_com_capacity_type` | AWS EKS | `ON_DEMAND` vs `SPOT` capacity tracking |
| `karpenter.sh/nodepool` | `label_karpenter_sh_nodepool` | Karpenter | NodePool saturation and provisioning health |
| `karpenter.sh/capacity-type` | `label_karpenter_sh_capacity_type` | Karpenter | Spot vs on-demand ratio on Karpenter nodes |
| `cloud.google.com/gke-nodepool` | `label_cloud_google_com_gke_nodepool` | GCP GKE | GKE node pool capacity and upgrades |
| `cloud.google.com/gke-spot` | `label_cloud_google_com_gke_spot` | GCP GKE | Spot VM usage tracking |
| `agentpool` | `label_agentpool` | Azure AKS | AKS agent pool health and utilization |
| `kubernetes.azure.com/scalesetpriority` | `label_kubernetes_azure_com_scalesetpriority` | Azure AKS | Spot vs regular AKS pool tracking |
| `platform.example.com/workload-tier` | `label_platform_example_com_workload_tier` | Custom | Team or workload-isolation tier dashboards |

Notice we intentionally omit `node-role.kubernetes.io/*` (already exposed cleanly via `kube_node_role`), `kubernetes.io/hostname` (almost always duplicates `node`), deprecated `beta.kubernetes.io/*` keys (unless legacy dashboards still require them), and any dynamic per-node timestamps or NFD hardware flags.

---

## Configuring the Allowlist Across All Three Production Stacks

Exact Helm value paths differ significantly depending on which chart (and major version) manages `kube-state-metrics` in your cluster.

| Stack / Chart | Tested Version | Exact Configuration Path | Scraper Filter Also Needed? |
| :--- | :--- | :--- | :--- |
| Standalone `kube-state-metrics` Deployment | `v2.20.0` | `spec.template.spec.containers[].args` (`--metric-labels-allowlist=...`) | Only if Prometheus uses `metric_relabel_configs` |
| `prometheus-community/kube-state-metrics` | `9.1.1` (`appVersion: 2.20.0`) | `metricLabelsAllowlist` | No (unless custom ServiceMonitor drops it) |
| `prometheus-community/kube-prometheus-stack` | `94.4.2` (bundles KSM `9.1.1`) | `kube-state-metrics.metricLabelsAllowlist` | No (scraped by default via ServiceMonitor) |
| `grafana/k8s-monitoring` v1.x (Issue `#687`) | `1.4.6` | `kube-state-metrics.metricLabelsAllowlist` (defaults to `[]`) | Default allowlist already includes `kube_node.*`; only needed if `useDefaultAllowList: false` or for non-node label metrics (`metrics.kube-state-metrics.metricsTuning.includeMetrics`) |
| `grafana/k8s-monitoring` v2.x / v3.x | `3.8.13` | `clusterMetrics.kube-state-metrics.metricLabelsAllowlist` | Default allowlist already includes `kube_node.*` |
| `grafana/k8s-monitoring` v4.x | `4.6.2` | `telemetryServices.kube-state-metrics.metricLabelsAllowlist` | Default allowlist already includes `kube_node.*` |

### 1. Standalone Deployment (or `--config` YAML)

If you manage `kube-state-metrics` directly via raw manifests or Kustomize, add a single `--metric-labels-allowlist` flag to the container `args`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: kube-state-metrics
  namespace: kube-system
spec:
  replicas: 1
  strategy:
    # Recreate prevents brief duplicate kube_node_labels series during rollouts
    type: Recreate
  selector:
    matchLabels:
      app.kubernetes.io/name: kube-state-metrics
  template:
    metadata:
      labels:
        app.kubernetes.io/name: kube-state-metrics
    spec:
      serviceAccountName: kube-state-metrics
      containers:
        - name: kube-state-metrics
          image: registry.k8s.io/kube-state-metrics/kube-state-metrics:v2.20.0
          args:
            - --port=8080
            - --telemetry-port=8081
            - --metric-labels-allowlist=nodes=[topology.kubernetes.io/zone,topology.kubernetes.io/region,node.kubernetes.io/instance-type,kubernetes.io/arch,kubernetes.io/os,eks.amazonaws.com/nodegroup,karpenter.sh/nodepool]
          ports:
            - name: http-metrics
              containerPort: 8080
            - name: telemetry
              containerPort: 8081
```

If you prefer managing long allowlists in a ConfigMap instead of a single long CLI line, `kube-state-metrics` also supports `--config=/etc/ksm/config.yaml` with the `labels_allow_list` key (`pkg/options/options.go:44`), which enforces the exact same single-wildcard validation via `UnmarshalYAML`:

```yaml
labels_allow_list:
  nodes:
    - topology.kubernetes.io/zone
    - topology.kubernetes.io/region
    - node.kubernetes.io/instance-type
    - kubernetes.io/arch
    - kubernetes.io/os
    - eks.amazonaws.com/nodegroup
    - karpenter.sh/nodepool
```

Note that when `--config` is provided, keys defined in the YAML file override command-line flags.

### 2. `prometheus-community/kube-state-metrics` and `kube-prometheus-stack`

In the upstream [`prometheus-community/kube-state-metrics`](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-state-metrics) Helm chart (tested on chart `9.1.1`), `templates/deployment.yaml` joins the `metricLabelsAllowlist` array with commas:

```gotemplate
{{- if .Values.metricLabelsAllowlist }}
- --metric-labels-allowlist={{ .Values.metricLabelsAllowlist | join "," }}
{{- end }}
```

For a standalone `kube-state-metrics` Helm release (`ksm-values.yaml`):

```yaml
# Chart: oci://ghcr.io/prometheus-community/charts/kube-state-metrics (v9.1.1)
metricLabelsAllowlist:
  - nodes=[topology.kubernetes.io/zone,topology.kubernetes.io/region,node.kubernetes.io/instance-type,kubernetes.io/arch,kubernetes.io/os,eks.amazonaws.com/nodegroup,karpenter.sh/nodepool]
```

For `kube-prometheus-stack` (tested on chart `94.4.2`, which embeds `kube-state-metrics` as a subchart under `kube-state-metrics:`):

```yaml
# Chart: oci://ghcr.io/prometheus-community/charts/kube-prometheus-stack (v94.4.2)
kube-state-metrics:
  metricLabelsAllowlist:
    - nodes=[topology.kubernetes.io/zone,topology.kubernetes.io/region,node.kubernetes.io/instance-type,kubernetes.io/arch,kubernetes.io/os,eks.amazonaws.com/nodegroup,karpenter.sh/nodepool]
```

Watch out for two Helm traps here:

1. **Inconsistent key casing in the upstream chart:** `metricLabelsAllowlist` uses a lowercase `l` in `Allowlist`, while `metricAnnotationsAllowList` right below it in `values.yaml` uses an uppercase `L` in `AllowList`. A typo in casing is silently ignored by Helm.
2. **Never split `nodes=[...]` across two YAML list items.** If you write two `- nodes=[...]` lines, Helm joins them into `--metric-labels-allowlist=nodes=[labelA],nodes=[labelB]`, and `kube-state-metrics` overwrites `m["nodes"]` with only the second block. Put all labels for `nodes` inside a single `nodes=[...]` entry, and only use additional list items for **other** resources like `- namespaces=[team,env]`.

You can dry-run the rendered Deployment arguments locally before upgrading:

```bash
helm template kps oci://ghcr.io/prometheus-community/charts/kube-prometheus-stack \
  --version 94.4.2 \
  -f kps-values.yaml \
  -s charts/kube-state-metrics/templates/deployment.yaml \
  | grep -A 3 "args:"
```

Expected output (verified locally with Helm):

```yaml
        args:
        - --port=8080
        - --resources=certificatesigningrequests,configmaps,cronjobs,daemonsets,deployments,endpointslices,horizontalpodautoscalers,ingresses,jobs,leases,limitranges,mutatingwebhookconfigurations,namespaces,networkpolicies,nodes,persistentvolumeclaims,persistentvolumes,poddisruptionbudgets,pods,replicasets,replicationcontrollers,resourcequotas,secrets,services,statefulsets,storageclasses,validatingwebhookconfigurations,volumeattachments
        - --metric-labels-allowlist=nodes=[topology.kubernetes.io/zone,topology.kubernetes.io/region,node.kubernetes.io/instance-type,kubernetes.io/arch,kubernetes.io/os,eks.amazonaws.com/nodegroup,karpenter.sh/nodepool]
```

### 3. `grafana/k8s-monitoring` (v4.x, v3.x, and Legacy v1.x)

`grafana/k8s-monitoring` has a **two-stage pipeline** that catches many teams off guard (as happened in [issue #687](https://github.com/grafana/k8s-monitoring-helm/issues/687)):

1. **Stage 1 (`kube-state-metrics` exporter):** Controls which Kubernetes labels are emitted in `kube_node_labels` via `metricLabelsAllowlist`.
2. **Stage 2 (Grafana Alloy scraper `metricsTuning`):** Applies a post-scrape `prometheus.relabel` allowlist so only required metrics are forwarded to your metrics backend.

Additionally, the subchart path moved between major versions of `grafana/k8s-monitoring`:

#### `grafana/k8s-monitoring` v4.x (verified on `4.6.2`)

In v4.x, `kube-state-metrics` moved under `telemetryServices.kube-state-metrics`, and `feature-cluster-metrics`'s default scraper allowlist already includes `kube_node.*`:

```yaml
# Chart: k8s-monitoring v4.6.2 (https://grafana.github.io/helm-charts)
cluster:
  name: prod-us-east

destinations:
  prometheus:
    type: prometheus
    url: http://prometheus.monitoring.svc:9090/api/v1/write

clusterMetrics:
  enabled: true
  collector: alloy-metrics

collectors:
  alloy-metrics:
    presets: [clustered, statefulset]

telemetryServices:
  kube-state-metrics:
    deploy: true
    metricLabelsAllowlist:
      - nodes=[topology.kubernetes.io/zone,topology.kubernetes.io/region,node.kubernetes.io/instance-type,kubernetes.io/arch,kubernetes.io/os,eks.amazonaws.com/nodegroup,karpenter.sh/nodepool]
```

#### `grafana/k8s-monitoring` v2.x / v3.x (verified on `3.8.13`)

In v2.x and v3.x, `kube-state-metrics` lives directly under `clusterMetrics.kube-state-metrics`:

```yaml
# Chart: k8s-monitoring v3.8.13
clusterMetrics:
  enabled: true
  kube-state-metrics:
    deploy: true
    metricLabelsAllowlist:
      - nodes=[topology.kubernetes.io/zone,topology.kubernetes.io/region,node.kubernetes.io/instance-type,kubernetes.io/arch,kubernetes.io/os,eks.amazonaws.com/nodegroup,karpenter.sh/nodepool]
```

**Important Helm array-override warning for v2/v3/v4:** `grafana/k8s-monitoring` v2+ ships a built-in default `metricLabelsAllowlist` containing standard cloud node labels. Because Helm **replaces** YAML arrays instead of merging them, setting `metricLabelsAllowlist: ["nodes=[my-custom-label]"]` will wipe out all built-in topology and cloud labels. Always keep the standard topology/instance/pool keys you rely on inside the same `nodes=[...]` entry when adding custom labels.

#### `grafana/k8s-monitoring` v1.x (verified on `1.4.6` from Issue `#687`)

On legacy v1.x releases, `kube-state-metrics.metricLabelsAllowlist` defaulted to an empty list `[]`, which is why `kube_node_labels` emitted zero series out of the box in [issue #687](https://github.com/grafana/k8s-monitoring-helm/issues/687). In `1.4.6`, `default_allow_lists/kube_state_metrics.yaml` already includes `kube_node.*` when `useDefaultAllowList: true` is kept enabled, so `metricsTuning.includeMetrics` is only strictly required if you set `useDefaultAllowList: false` or also export non-wildcarded metrics such as `kube_pod_labels` or `kube_namespace_labels`. Listing `kube_node_labels` explicitly in `includeMetrics` is harmless and protects your dashboard if you later tighten `metricsTuning` (and avoids the `nodes=[*]` recommendation from the issue comment):

```yaml
# Chart: k8s-monitoring v1.4.6
metrics:
  kube-state-metrics:
    enabled: true
    metricsTuning:
      useDefaultAllowList: true
      includeMetrics:
        - kube_node_labels

kube-state-metrics:
  metricLabelsAllowlist:
    - nodes=[topology.kubernetes.io/zone,topology.kubernetes.io/region,node.kubernetes.io/instance-type,kubernetes.io/arch,kubernetes.io/os,eks.amazonaws.com/nodegroup,karpenter.sh/nodepool]
```

---

## Verifying the Change and Joining `kube_node_labels` in PromQL

### Step 1: Verify Directly on the `kube-state-metrics` `/metrics` Endpoint

After rolling out your updated Deployment or Helm release, bypass Prometheus first and verify the raw scrape output:

```bash
kubectl -n monitoring port-forward svc/kube-state-metrics 8080:8080 &
PF_PID=$!
sleep 2

curl -s http://127.0.0.1:8080/metrics | grep -E '^(# (HELP|TYPE) kube_node_labels|kube_node_labels\{)' | head -n 10

kill "$PF_PID"
```

You should now see one clean sample per node containing **only** your allowlisted `label_*` dimensions:

```text
# HELP kube_node_labels [STABLE] Kubernetes labels converted to Prometheus labels.
# TYPE kube_node_labels gauge
kube_node_labels{node="ip-10-0-1-10",label_eks_amazonaws_com_nodegroup="general-amd64",label_kubernetes_io_arch="amd64",label_kubernetes_io_os="linux",label_node_kubernetes_io_instance_type="m6i.2xlarge",label_topology_kubernetes_io_region="us-east-1",label_topology_kubernetes_io_zone="us-east-1a"} 1
kube_node_labels{node="ip-10-0-2-20",label_karpenter_sh_nodepool="compute-spot",label_kubernetes_io_arch="arm64",label_kubernetes_io_os="linux",label_node_kubernetes_io_instance_type="c7g.4xlarge",label_topology_kubernetes_io_region="us-east-1",label_topology_kubernetes_io_zone="us-east-1b"} 1
```

### Step 2: Verify in Prometheus and Check for Label Churn

Query Prometheus's HTTP API to confirm the metric survived scrape relabeling and check that each node produces exactly one time series over the last 24 hours:

```bash
# Confirm kube_node_labels series are ingested
curl -sG 'http://prometheus.monitoring.svc:9090/api/v1/query' \
  --data-urlencode 'query=count(kube_node_labels)' | jq .

# Detect any node whose allowlisted labels are churning (should return empty)
curl -sG 'http://prometheus.monitoring.svc:9090/api/v1/query' \
  --data-urlencode 'query=count by (cluster, node) (count_over_time(kube_node_labels[24h])) > 1' | jq .
```

If that second query returns nodes, one of the labels in your allowlist is mutating over time (or two scrapers are duplicating `kube-state-metrics` with different external labels). Remove the mutating key from `--metric-labels-allowlist` before it causes dashboard errors or TSDB churn.

### Step 3: Clean PromQL `group_left` Joins

`kube_node_labels` is a classic Prometheus "info" gauge whose value is always `1`. Multiply your operational metric by `kube_node_labels` using `* on (cluster, node) group_left (...)` to attach node metadata on the fly. All three queries below were validated with `promtool test rules`:

#### Ready Nodes by Availability Zone and Instance Type

```promql
sum by (label_topology_kubernetes_io_zone, label_node_kubernetes_io_instance_type) (
  kube_node_status_condition{condition="Ready", status="true"}
  * on (cluster, node) group_left (label_topology_kubernetes_io_zone, label_node_kubernetes_io_instance_type)
  kube_node_labels
)
```

#### Requested CPU Cores by Zone and Karpenter NodePool

```promql
sum by (label_topology_kubernetes_io_zone, label_karpenter_sh_nodepool) (
  kube_pod_container_resource_requests{resource="cpu", unit="core"}
  * on (cluster, node) group_left (label_topology_kubernetes_io_zone, label_karpenter_sh_nodepool)
  kube_node_labels
)
```

#### Zonal CPU Allocation Ratio (Requests Divided by Allocatable)

```promql
sum by (label_topology_kubernetes_io_zone) (
  kube_pod_container_resource_requests{resource="cpu", unit="core"}
  * on (cluster, node) group_left (label_topology_kubernetes_io_zone)
  kube_node_labels
)
/
sum by (label_topology_kubernetes_io_zone) (
  kube_node_status_allocatable{resource="cpu", unit="core"}
  * on (cluster, node) group_left (label_topology_kubernetes_io_zone)
  kube_node_labels
)
```

Two practical details to keep in mind when writing these joins:

- **Include `cluster` in `on (cluster, node)`** whenever multiple clusters write to the same Prometheus, Thanos, Mimir, or OneUptime backend. Otherwise, matching solely `on (node)` will fail with `many-to-many matching not allowed` as soon as two clusters share a node hostname (like `worker-1` or identical private IP hostnames). Drop `cluster` only in single-cluster Prometheus setups that do not attach a `cluster` label.
- **Unscheduled and completed pods:** `kube_pod_container_resource_requests` sets `node=""` for Pending pods that have not been bound to a node yet, so `* on (cluster, node) group_left (...) kube_node_labels` naturally excludes Pending pods from per-zone node utilization. If you want to monitor unscheduled pods separately, see our walkthrough on [measuring Kubernetes pod pending time with kube-state-metrics](https://oneuptime.com/blog/post/2026-11-15-how-to-measure-kubernetes-pod-pending-time-with-kube-state-metrics/view). Also note that `kube_pod_container_resource_requests` continues reporting non-deleted `Succeeded` and `Failed` Job pods until garbage-collected, so in Job-heavy clusters you should also filter by active pod phases via `kube_pod_status_phase`.

---

## Troubleshooting Checklist

| Symptom | Most Likely Cause | Quick Verification | Fix |
| :--- | :--- | :--- | :--- |
| `/metrics` shows `# HELP` and `# TYPE` for `kube_node_labels`, but zero samples | `--metric-labels-allowlist` is unset, or misspelled Helm key (e.g., `metricLabelsAllowList` with capital `L`) | `kubectl get deploy kube-state-metrics -o jsonpath='{.spec.template.spec.containers[0].args}'` | Set `metricLabelsAllowlist` (lowercase `l`) at the right chart path for your stack |
| `/metrics` has `kube_node_labels`, but Prometheus returns empty | Downstream scraper allowlist (`grafana/k8s-monitoring` custom `metricsTuning` with `useDefaultAllowList: false`, or Prometheus `metric_relabel_configs`) is dropping `kube_node_labels` | Check Alloy config or Prometheus `/config` for `keep` rules on `__name__` | Add `kube_node_labels` to `includeMetrics` or your `metric_relabel_configs` keep regex |
| Only the last node label appears; earlier labels disappeared | Two `- nodes=[...]` list items in Helm values or two `--metric-labels-allowlist` flags | Check rendered Deployment `args` for repeated `nodes=[` | Combine all node labels into one `nodes=[label1,label2,...]` entry |
| Label appears as `label_foo_bar_conflict1` instead of `label_foo_bar` | Two allowlisted K8s labels on the same node sanitize to the same Prometheus name (e.g., `foo.bar` and `foo-bar`, or `Name` and `name`) | `kubectl get node <node-name> --show-labels` | Remove the duplicate/legacy label spelling from your allowlist |
| `kube-state-metrics` pod CrashLoopBackOff at startup | Singular resource name (`node=[...]`) or more than one `*` in a label pattern (`nodes=[*gpu*]`) | `kubectl logs deploy/kube-state-metrics --previous` | Use plural `nodes=[...]` and at most one `*` per label pattern |
| PromQL join fails with `many-to-many matching not allowed` | Missing `cluster` in `on (cluster, node)`, duplicate KSM scrape targets, or a mutating label creating two series in one lookback window | Run `count by (cluster, node) (kube_node_labels) > 1` | Add `cluster` to `on (...)`, set `strategy.type: Recreate` on KSM, and drop churning labels |

---

## Turning Clean Node Labels into Actionable Alerts in OneUptime

Once `kube_node_labels` exposes only your curated topology, instance-type, and node-pool dimensions, you get predictable, fixed-cardinality metadata (`1 series per node`) that works cleanly across dashboards, SLOs, and incident alerts.

If you forward `kube-state-metrics` telemetry into OneUptime via an [OpenTelemetry Collector pipeline](https://oneuptime.com/docs/en/telemetry/open-telemetry) or monitor cluster health with the [OneUptime Kubernetes Agent](https://oneuptime.com/docs/en/monitor/kubernetes-agent), those allowlisted node labels let you build high-signal alerts that route directly to the right on-call team, such as:

- **Availability zone degradation:** Alert when more than 20% of nodes in a single `label_topology_kubernetes_io_zone` lose `Ready="true"`.
- **Node pool exhaustion:** Alert when requested CPU or memory in a `label_karpenter_sh_nodepool` or `label_eks_amazonaws_com_nodegroup` stays above 90% of allocatable capacity.
- **Spot capacity concentration:** Track the share of workloads running on Spot versus On-Demand nodes without ingesting 80 unused NFD hardware labels per host.

And if you ever need cluster metrics from Custom Resource Definitions (like Karpenter `NodePool` or Argo CD `Application` objects) beyond standard built-in labels, check out our guide on [creating custom Kubernetes metrics with kube-state-metrics](https://oneuptime.com/blog/post/2026-01-19-kubernetes-kube-state-metrics-custom/view).
