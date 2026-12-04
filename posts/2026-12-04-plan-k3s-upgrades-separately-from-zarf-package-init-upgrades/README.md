# How to Plan K3s Upgrades Separately from Zarf Package and Init Upgrades

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, k3s, Zarf, Air-Gapped, Platform Engineering

Description: Decouple air-gapped K3s node upgrades from Zarf CLI, init package, and workload package rollouts with webhook-safe draining, etcd snapshots, and phased gates.

Air-gapped K3s clusters initialized with Zarf fail during upgrades for a predictable reason: teams treat Kubernetes, Zarf's cluster-wide init services, and Zarf-deployed application packages as a single release. Either an operator bundles a K3s minor bump, a Zarf `init` upgrade, and new Helm workload packages into one maintenance window - making rollback almost impossible when pods stall - or someone re-runs `zarf init --components=k3s` hoping Zarf will patch K3s across their nodes.

That exact lifecycle boundary is where most air-gapped upgrade plans break down, even though [Zarf's Init Package reference](https://docs.zarf.dev/ref/init-package/) treats K3s as an optional single-node appliance bootstrap component rather than a fleet manager. Zarf excels at moving container images, charts, and Git repositories across an air gap, while K3s owns host systemd services, embedded etcd quorum, containerd, and node-level system images. Treating them as three independent upgrade layers with separate change windows, compatibility gates, and rollback boundaries turns a fragile maintenance night into routine operations.

> **Verification scope:** All Zarf `v1.1.0` init templates, Helm charts, workflows, and Go source references (`packages/init/v1beta1/zarf.tpl.yaml`, `packages/init/v1beta1/k3s/`, `packages/init/v1beta1/MIGRATION.md`, `packages/init/v1alpha1/zarf-agent/chart/`, `packages/init/v1alpha1/zarf-registry/chart/`, `.github/workflows/release.yml`, `.github/workflows/publish-v1beta1-init-package.yml`, `src/cmd/initialize.go`, `src/cmd/zarf_tools.go`, `src/cmd/package.go`, `src/pkg/cluster/cluster.go`, `src/pkg/cluster/zarf.go`, `src/pkg/packager/deploy.go`, `src/pkg/pki/pki.go`, `src/pkg/state/state.go`, `src/pkg/feature/feature.go`, `src/internal/packager/helm/chart.go`, and `go.mod`), K3s `v1.36.7+k3s1` and `v1.37.3+k3s1` release assets (`sha256sum-amd64.txt`, `k3s-images.txt`, release notes, and `get.k3s.io`), Fairwinds Pluto CLI flags, Kubernetes version skew policy, and official Zarf and K3s documentation were verified directly against pinned upstream files. The `zarf v1.1.0` Linux binary was used to verify keyless Sigstore signatures on `oci://ghcr.io/zarf-dev/packages/v1beta1/init:v1.1.0` and `oci://ghcr.io/zarf-dev/packages/init:v1.1.0`, render `init-values.yaml` via `zarf package inspect manifests --kube-version 1.37.3`, validate `init-values.yaml` against `agent/values.schema.json` and `registry/values.schema.json`, and run `zarf tools gen-pki`. Every Bash script passed `bash -n`, all YAML manifests passed `yaml.safe_load_all`, and the `jq` / `gzip` / `openssl` pipelines were tested against mock `zarf-state` and `zarf-package-*` Secret payloads. Live cluster `kubectl`, `k3s`, and `zarf init` commands were not executed against a running multi-node cluster in this environment.

## The three distinct upgrade lifecycles

Every air-gapped K3s + Zarf cluster actually runs three separate software lifecycles stacked on top of each other. They use different artifacts, mutate different state stores, fail in different ways, and require different rollback mechanisms.

```mermaid
flowchart TD
    subgraph L3["Layer 3: Zarf Workload Packages (App & Platform Teams)"]
        PKG["zarf-package-app-amd64-v2.4.0.tar.zst"]
        PSEC["Secret: zarf/zarf-package-app (gzipped JSON)"]
        HELM["Helm v4 Releases in App Namespaces"]
        PKG --> PSEC
        PKG --> HELM
    end

    subgraph L2["Layer 2: Zarf Control Plane (CLI + Init Package)"]
        CLI["Bastion CLI: zarf v1.1.0"]
        INIT["zarf-init-amd64-v1.1.0.tar.zst (v1beta1)"]
        ZSTATE["Secret: zarf/zarf-state (plain JSON)"]
        AGENT["Deployment: zarf/agent-hook + MutatingWebhookConfiguration/zarf"]
        REG["Deployment: zarf/zarf-docker-registry (or External Registry)"]
        CLI --> INIT
        INIT --> ZSTATE
        INIT --> AGENT
        INIT --> REG
    end

    subgraph L1["Layer 1: K3s Cluster Infrastructure (Node & OS Ops)"]
        BIN["Host Binaries: /usr/local/bin/k3s (v1.37.3+k3s1)"]
        TAR["Node Air-Gap Tarball: /var/lib/rancher/k3s/agent/images/k3s-airgap-images-amd64.tar.zst"]
        ETCD["Embedded etcd Quorum + /var/lib/rancher/k3s/server/token"]
        KSYS["kube-system Pods (CoreDNS, metrics-server, local-path-provisioner)"]
        BIN --> ETCD
        TAR --> KSYS
    end

    L3 -->|"Images pulled via registry; Pods mutated by zarf-agent"| L2
    L2 -->|"Runs on Kubernetes API, scheduler, CNI, and StorageClass"| L1
```

Separating ownership and artifacts across those three layers makes it obvious why one upgrade tool cannot safely own all three:

| Dimension | Layer 1: K3s Infrastructure | Layer 2: Zarf CLI and Init Package | Layer 3: Zarf Workload Packages |
| --- | --- | --- | --- |
| Primary artifacts | `k3s` binary, `k3s-airgap-images-<arch>.tar.zst`, `install.sh`, `sha256sum-<arch>.txt` | `zarf` bastion binary, `zarf-init-<arch>-<ver>.tar.zst` (`v1beta1`), `init-values.yaml` | `zarf-package-<name>-<arch>-<ver>.tar.zst`, package values files |
| Where state lives | Host `/etc/rancher/k3s/config.yaml`, `/var/lib/rancher/k3s/server/token`, embedded etcd | `zarf/zarf-state` (plain JSON), `zarf/zarf-package-init` (gzipped JSON in `v1.0.0+`), Helm releases in `zarf` | `zarf/zarf-package-<name>` (gzipped JSON in `v1.0.0+`), Helm releases in workload namespaces |
| Image delivery path | Node-local containerd import from `/var/lib/rancher/k3s/agent/images/` | Seeded via `zarf-injector` into internal `zarf-docker-registry` or pushed to external registry | Pushed by `zarf package deploy` into existing registry; rewritten by `agent-hook` |
| Typical upgrade cadence | Monthly patch / quarterly minor (`+1` minor max) | Quarterly or when adopting new Zarf features / K8s client support | Weekly or per application release |
| Blast radius on failure | Control-plane API outage, etcd quorum loss, kubelet/CNI failure | Webhook pod-creation block (`MutatingWebhookConfiguration/zarf`), registry pull failures | Scoped to one application's namespace / Helm release |
| Primary rollback path | Stop K3s on all nodes, restore embedded etcd snapshot + previous `k3s` binary | Re-run prior matching `zarf` CLI + `zarf-init-<arch>-<prev>.tar.zst` (or `zarf tools update-creds` rollback) | Re-deploy archived prior `zarf-package-<name>-<arch>-<prev>.tar.zst` (or `helm rollback` for chart-only fixes) |

### Why `zarf init --components=k3s` is never a K3s upgrade path

If you bootstrapped your cluster properly before running `zarf init` (as covered in [How to Bootstrap Multi-Node Air-Gapped K3s Before Initializing Zarf](https://oneuptime.com/blog/post/2026-12-04-bootstrap-multi-node-air-gapped-k3s-before-zarf-init/view)), you must continue omitting `--components=k3s` during every future Zarf upgrade.

Inspecting Zarf `v1.1.0`'s optional `k3s` component in [`packages/init/v1beta1/k3s/amd64.tpl.yaml`](https://github.com/zarf-dev/zarf/blob/v1.1.0/packages/init/v1beta1/k3s/amd64.tpl.yaml), [`common.tpl.yaml`](https://github.com/zarf-dev/zarf/blob/v1.1.0/packages/init/v1beta1/k3s/common.tpl.yaml), and [`k3s.service`](https://github.com/zarf-dev/zarf/blob/v1.1.0/packages/init/v1beta1/k3s/k3s.service) shows exactly what happens if someone accidentally passes `--components=k3s` while upgrading Zarf from `v1.0.1` to `v1.1.0`:

- **Silent two-minor-version K3s downgrade:** Zarf `v1.1.0` still pins K3s `v1.34.3+k3s1` inside its `k3s` component and writes it to `/usr/sbin/k3s` (along with `/var/lib/rancher/k3s/agent/images/k3s.tar.zst`). On a cluster already running K3s `v1.36.7+k3s1`, deploying that component pushes an unsupported downgrade binary onto the local machine.
- **Clobbered systemd unit and firewall rules:** `common.tpl.yaml` overwrites `/etc/systemd/system/k3s.service` with a single-node SQLite unit (`ExecStart=/usr/sbin/k3s server --write-kubeconfig-mode=700 --write-kubeconfig /root/.kube/config --disable traefik`), restarts `k3s` immediately, and runs `systemctl disable firewalld --now` on RHEL-family hosts.
- **Zero multi-node awareness:** `zarf init` only writes host files on the machine executing the CLI; it cannot SSH into remote server or worker nodes, take an etcd snapshot, or enforce server-before-agent rolling order.

Even on a single-node appliance cluster originally installed with `--components=k3s`, migrating K3s upgrades onto standard `/etc/rancher/k3s/config.yaml` and manual binary staging decouples Kubernetes security patching from Zarf's release cycle.

## Why K3s and Zarf must not share a change window

Bundling a K3s node upgrade with a Zarf init or workload upgrade creates three concrete failure interactions that are baked directly into Zarf `v1.1.0`'s default Helm charts.

### 1. `zarf-agent` defaults to fail-closed with no PDB and no anti-affinity

Look at Zarf `v1.1.0`'s mutating webhook template in [`packages/init/v1alpha1/zarf-agent/chart/templates/webhook.yaml`](https://github.com/zarf-dev/zarf/blob/v1.1.0/packages/init/v1alpha1/zarf-agent/chart/templates/webhook.yaml):

- None of the webhooks (`agent-pod.zarf.dev`, Flux, or Argo CD rules) declare `failurePolicy`. In Kubernetes `admissionregistration.k8s.io/v1`, omitting `failurePolicy` defaults to **`Fail`**.
- Look at [`packages/init/v1alpha1/zarf-agent/chart/values.yaml`](https://github.com/zarf-dev/zarf/blob/v1.1.0/packages/init/v1alpha1/zarf-agent/chart/values.yaml) and [`deployment.yaml`](https://github.com/zarf-dev/zarf/blob/v1.1.0/packages/init/v1alpha1/zarf-agent/chart/templates/deployment.yaml): `agent-hook` sets `replicaCount: 2` and `priorityClassName: system-node-critical`, **but** `affinity` defaults to `{}` and the chart ships **no `PodDisruptionBudget`**.
- That means Kubernetes can schedule **both** `agent-hook` replicas onto the same worker node. If you drain that worker during a K3s upgrade, both webhook endpoints disappear at once.

Not everything dies during that outage - understanding the exact exemptions saves hours of guessing during an incident:

- **Exempt from `zarf-agent` mutation:** `kube-system` (excluded via `namespaceSelector` `kubernetes.io/metadata.name NotIn ["kube-system"]`), K3s Klipper load-balancer pods (excluded via `objectSelector` `svccontroller.k3s.cattle.io/svcname DoesNotExist`), any namespace or object labeled `zarf.dev/agent: ignore` or `zarf.dev/agent: skip`, and the `agent-hook` and `zarf-docker-registry` pods themselves (both pod templates hardcode `zarf.dev/agent: ignore`).
- **Blocked during a webhook outage:** Every `CREATE` or `UPDATE` on pods, Flux `OCIRepository`/`HelmRepository`/`GitRepository`, or Argo CD objects in Zarf-managed application namespaces fails immediately with `failed calling webhook "agent-pod.zarf.dev": no endpoints available for service "agent-hook"`. Rescheduled workload pods evicted from the draining node cannot be recreated until `agent-hook` comes back up.

### 2. `zarf-docker-registry` ships with `PodDisruptionBudget` `minAvailable: 1` on a `ReadWriteOnce` PVC

Inspect [`packages/init/v1alpha1/zarf-registry/chart/values.yaml`](https://github.com/zarf-dev/zarf/blob/v1.1.0/packages/init/v1alpha1/zarf-registry/chart/values.yaml) (lines 49-54 and 82-83) and [`templates/poddisruptionbudget.yaml`](https://github.com/zarf-dev/zarf/blob/v1.1.0/packages/init/v1alpha1/zarf-registry/chart/templates/poddisruptionbudget.yaml):

- By default, Zarf's internal registry runs with `persistence.accessMode: ReadWriteOnce` (backed by K3s's node-local `local-path` StorageClass), `autoscaling.minReplicas: 1`, and a `PodDisruptionBudget` enforcing `minAvailable: 1`.
- When you run `kubectl drain k3s-wrk-01 --ignore-daemonsets --delete-emptydir-data` on the worker hosting `zarf-docker-registry`, the eviction API refuses to evict the sole registry pod: `Cannot evict pod as it would violate the pod's disruption budget`.
- Even if you bypass the drain or reboot the worker, `local-path` pins that PVC to `k3s-wrk-01`, so the internal registry stays unavailable until `k3s-wrk-01` rejoins. Any workload pod evicted to `k3s-wrk-02` whose image is not already cached in `k3s-wrk-02`'s containerd immediately enters `ImagePullBackOff`.
- Meanwhile, K3s's own system pods (`coredns`, `metrics-server`, `local-path-provisioner`, `klipper-lb`) do **not** pull from Zarf's registry; they load from K3s's node-local `/var/lib/rancher/k3s/agent/images/k3s-airgap-images-<arch>.tar.zst`.

```mermaid
sequenceDiagram
    participant Ops as Bastion (ops-01)
    participant API as K3s API Server
    participant Agent as zarf/agent-hook (2 replicas)
    participant Reg as zarf/zarf-docker-registry (RWO + PDB minAvailable=1)
    participant W1 as k3s-wrk-01 (draining)
    participant W2 as k3s-wrk-02 (target)

    Ops->>API: kubectl drain k3s-wrk-01 --ignore-daemonsets --delete-emptydir-data
    API->>W1: Evict workload pods

    alt Unhardened: both agent-hook replicas landed on k3s-wrk-01
        API->>W1: Evict both agent-hook pods (no PDB, no anti-affinity)
        API->>Agent: Webhook call /mutate/pod for rescheduled app pod
        Agent--xAPI: Connection refused / no endpoints (failurePolicy defaults to Fail)
        API--xW2: App pod creation blocked until agent-hook restarts
    else Hardened: podAntiAffinity spreads agent-hook across W1 and W2
        API->>Agent: Webhook call /mutate/pod hits healthy replica on W2
        Agent-->>API: Image rewritten to registry address + pullSecret injected
        API->>W2: Schedule replacement app pod
    end

    Note over API,W1: kube-system pods bypass zarf webhook and pull from local k3s-airgap-images tarball
    API->>Reg: Attempt eviction of zarf-docker-registry on W1
    Reg--xAPI: PDB violation (minAvailable=1 with 1 RWO replica) blocks drain
```

### 3. Coupled state breaks clean rollback

Suppose you upgrade K3s from `v1.36.7+k3s1` to `v1.37.3+k3s1`, immediately run `zarf init` for `v1.1.0`, and deploy three new application packages in the same window. Two hours later, a CNI or kernel regression forces a K3s embedded etcd snapshot restore. Rolling back etcd rewinds `zarf/zarf-state`, `zarf/zarf-package-*` secrets, and Helm release history - while any external registry, external Git server, external databases, and bastion `zarf` CLI version have already moved forward. Isolating each layer into its own window with a soak period guarantees that any rollback touches only one layer.

## Deciding the upgrade order across layers

Use the matrix below to choose which layer moves first when multiple upgrades are queued.

| Scenario | Recommended sequence | Minimum gate between phases | Why this order matters |
| --- | --- | --- | --- |
| Routine quarterly maintenance (K3s + Zarf + apps all compatible) | 1. **K3s** -> 2. **Zarf CLI & Init** -> 3. **Workload packages** | Healthy nodes, etcd, webhook, and registry soak (at least 24h in production) | Stabilizes the cluster API and kubelets first; verifies Zarf `v1.1.0` supports target K8s before touching workloads |
| Workload Helm chart uses a Kubernetes API removed in target K3s minor | 1. **Workload package** (API-compatible release) -> 2. **K3s** -> 3. **Zarf CLI & Init** | Confirm zero deprecated APIs in live cluster and Helm releases | Prevents K3s API server from rejecting stored/managed workload manifests after the minor bump |
| Current Zarf CLI / init package does not support the target K3s minor (or migrating `v0.x` -> `v1.1.0`) | 1. **Zarf CLI & Init** -> 2. **K3s** -> 3. **Workload packages** | Verify `zarf package list`, webhook mutation, and registry pulls on existing K3s | Zarf `v1.1.0` links `k8s.io/client-go v0.37.2` and `helm.sh/helm/v4 v4.3.0`; older Zarf CLIs may fail against newer K8s APIs |
| `agent-hook` TLS certificate approaching 375-day expiration | 1. **`zarf tools update-creds agent`** (standalone) -> then normal K3s / Zarf schedule | Confirm new CA bundle on `MutatingWebhookConfiguration/zarf` and webhook pod restart | Keeps certificate rotation out of node-drain windows so webhook TLS errors never masquerade as K3s upgrade faults |
| Emergency CVE patch in one application | **Workload packages only** (do not touch K3s or Zarf init) | Standard app rollout and readiness probe checks | Zero cluster-wide blast radius; fast single-package rollback |

Notice the Kubernetes version skew constraint from the [official Kubernetes Version Skew Policy](https://kubernetes.io/releases/version-skew-policy/) and [K3s Manual Upgrades documentation](https://docs.k3s.io/upgrades/manual):

- **Never skip Kubernetes minor versions.** Going from K3s `v1.35.11+k3s1` to `v1.37.3+k3s1` requires a full cluster upgrade to `v1.36.7+k3s1` first (servers, then agents, then verification), followed by a second upgrade to `v1.37.3+k3s1`.
- **Upgrade all control-plane servers sequentially before any agent node.** In an HA cluster, `kubelet` must never be newer than any `kube-apiserver` instance.

The end-to-end phased runbook for our concrete example - upgrading a 5-node air-gapped cluster (3 HA servers `k3s-srv-01..03` + 2 workers `k3s-wrk-01..02`) from K3s `v1.36.7+k3s1` + Zarf `v1.0.1` to K3s `v1.37.3+k3s1` + Zarf `v1.1.0` + updated workload packages - follows four explicit gates:

```mermaid
flowchart TD
    PRE["Preflight Gate: Inventory versions, agent cert expiry, K8s API deprecation audit, harden agent anti-affinity"] --> API_OK{"Any deployed package uses APIs removed in K3s v1.37?"}
    API_OK -->|"Yes"| PRE_APP["Upgrade affected workload package first on K3s v1.36.7+k3s1"]
    PRE_APP --> P1_BAK
    API_OK -->|"No"| P1_BAK["Phase 1A: Embedded etcd snapshot + copy /var/lib/rancher/k3s/server/token off-node"]

    P1_BAK --> P1_STAGE["Phase 1B: Stage K3s v1.37.3+k3s1 binary and airgap tarball on all 5 nodes"]
    P1_STAGE --> P1_SRV["Phase 1C: Rolling upgrade k3s-srv-01, then srv-02, then srv-03 (verify etcd quorum after each)"]
    P1_SRV --> P1_WRK["Phase 1D: Rolling upgrade k3s-wrk-01, then k3s-wrk-02"]
    P1_WRK --> GATE1{"Soak Gate 1: All nodes v1.37.3+k3s1 Ready, etcd healthy, webhook & registry green?"}
    GATE1 -->|"No"| RB1["Halt and recover Layer 1 only"]
    GATE1 -->|"Yes (separate change window)"| P2_CLI["Phase 2A: Upgrade bastion zarf CLI to v1.1.0 + verify v1beta1 init tarball"]

    P2_CLI --> P2_INIT["Phase 2B: Run zarf init (NO --components=k3s) with preserved init-values.yaml"]
    P2_INIT --> GATE2{"Soak Gate 2: zarf-state intact, agent-hook 2/2 spread across nodes, test pod mutation passes?"}
    GATE2 -->|"No"| RB2["Re-run prior Zarf v1.0.1 init package"]
    GATE2 -->|"Yes (separate change window)"| P3_APP["Phase 3: Deploy updated Zarf workload packages one by one"]

    P3_APP --> GATE3["Final Gate: zarf package list, Helm release revisions, workload SLOs"]
```

## Preflight checks before touching any layer

Run this preflight script from your air-gapped bastion (`ops-01`) before scheduling Phase 1. Two Zarf `v1.0.0+` details matter here:

1. `zarf/zarf-state` stores **plain JSON** under `.data.state` ([`src/pkg/cluster/cluster.go`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/pkg/cluster/cluster.go#L472-L534)).
2. `zarf/zarf-package-*` Secrets store **gzip-compressed JSON** under `.data.data` with annotation `zarf.dev/compression-format: gzip` ([`src/pkg/cluster/zarf.go`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/pkg/cluster/zarf.go#L109-L181), introduced in [Zarf `v1.0.0`](https://github.com/zarf-dev/zarf/releases/tag/v1.0.0) PR `#5619`). Pre-`v1.0.0` secrets without that annotation contain plain JSON.

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "=== 1. K3s node versions and roles ==="
kubectl get nodes -o custom-columns='NAME:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,VERSION:.status.nodeInfo.kubeletVersion,ARCH:.status.nodeInfo.architecture'

echo "=== 2. Bastion Zarf CLI and deployed packages ==="
zarf version
zarf package list -o json | jq -r '(. // [])[] | "\(.package)\t\(.version)\tcomponents=\((.components // []) | join(","))"'

echo "=== 3. Inspect zarf-state (plain JSON) ==="
STATE_JSON=$(kubectl -n zarf get secret zarf-state -o jsonpath='{.data.state}' | base64 -d)
echo "${STATE_JSON}" | jq '{
  zarfAppliance,
  ipFamily,
  registryMode: .registryInfo.registryMode,
  registryAddress: .registryInfo.address,
  gitMode: .gitServer.gitServerMode,
  agentMutationPolicy: .agentInfo.mutationPolicy,
  agentTLSUserProvided: .agentInfo.tlsUserProvided
}'

echo "=== 4. Check agent-hook TLS certificate expiry (default 375d validity) ==="
echo "${STATE_JSON}" | jq -r '.agentInfo.tls.cert // .agentTLS.cert' | base64 -d | openssl x509 -noout -subject -dates

echo "=== 5. Check agent-hook and registry pod placement across nodes ==="
kubectl -n zarf get pods -o custom-columns=POD:.metadata.name,NODE:.spec.nodeName,STATUS:.status.phase,READY:.status.containerStatuses[0].ready
kubectl -n zarf get pdb

echo "=== 6. Decode gzipped zarf-package-init secret metadata ==="
COMP=$(kubectl -n zarf get secret zarf-package-init -o jsonpath='{.metadata.annotations.zarf\.dev/compression-format}')
if [[ "${COMP}" == "gzip" ]]; then
  kubectl -n zarf get secret zarf-package-init -o jsonpath='{.data.data}' | base64 -d | gunzip \
    | jq '{name, generation, cliVersion, deployedComponents: [.deployedComponents[].name]}'
else
  kubectl -n zarf get secret zarf-package-init -o jsonpath='{.data.data}' | base64 -d \
    | jq '{name, generation, cliVersion, deployedComponents: [.deployedComponents[].name]}'
fi
```

Check two red flags in the preflight output before moving on:

- **Both `agent-hook` pods on the same worker node:** Before draining any node for a K3s upgrade, add `podAntiAffinity` in your `init-values.yaml` (shown in Phase 2) or patch the deployment spread so a single worker drain never takes down both webhook pods.
- **`agent-hook` TLS certificate expiring soon:** Zarf's auto-generated webhook PKI defaults to `375` days (`const validFor = time.Hour * 24 * 375` in [`src/pkg/pki/pki.go`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/pkg/pki/pki.go#L32-L34)). If the certificate has under 30 days remaining, rotate it cleanly with `zarf tools update-creds agent` before starting a K3s upgrade.

### Audit workload packages for removed Kubernetes APIs before bumping K3s

Zarf's `zarf package inspect manifests` command supports `--kube-version` ([`src/cmd/package.go`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/cmd/package.go#L1111-L1135)), which renders every Helm chart and manifest inside an air-gapped package tarball offline against your target Kubernetes version:

```bash
# Render all charts and manifests inside an air-gapped package against target K3s v1.37.3
zarf package inspect manifests ./packages/zarf-package-app-amd64-v2.3.0.tar.zst \
  --kube-version 1.37.3 \
  > /tmp/rendered-app-manifests.yaml

# Scan rendered manifests offline with Pluto (if mirrored on the bastion)
pluto detect /tmp/rendered-app-manifests.yaml --target-versions k8s=v1.37.0

# Also scan live Helm releases already deployed across all namespaces
pluto detect-helm --target-versions k8s=v1.37.0
```

If any deployed chart still emits an API version removed in Kubernetes `1.37`, upgrade that **Layer 3 workload package** to an API-compatible release while still on K3s `v1.36.7+k3s1`, verify it is healthy, and only then schedule Phase 1.

## Phase 1: Upgrading K3s independently (`v1.36.7+k3s1` to `v1.37.3+k3s1`)

During Phase 1, do **not** run `zarf init`, do **not** push new Zarf application packages, and do **not** upgrade the bastion `zarf` binary yet. Keep every variable outside K3s frozen.

### Step 1.1: Stage and verify K3s `v1.37.3+k3s1` offline artifacts

On your internet-connected staging host, download the exact target K3s binary, matching air-gap image tarball, `k3s-images.txt`, `sha256sum-amd64.txt`, and `install.sh`, verify SHA-256 hashes, and transfer the bundle across the air gap to `ops-01`:

```bash
#!/usr/bin/env bash
set -euo pipefail

K3S_VERSION="v1.37.3+k3s1"
K3S_URL_VERSION="${K3S_VERSION//+/%2B}"
ARCH="amd64"
STAGE_DIR="./k3s-upgrade-v1.37.3"

mkdir -p "${STAGE_DIR}"

curl -fsSL -o "${STAGE_DIR}/k3s" \
  "https://github.com/k3s-io/k3s/releases/download/${K3S_URL_VERSION}/k3s"
curl -fsSL -o "${STAGE_DIR}/k3s-airgap-images-${ARCH}.tar.zst" \
  "https://github.com/k3s-io/k3s/releases/download/${K3S_URL_VERSION}/k3s-airgap-images-${ARCH}.tar.zst"
curl -fsSL -o "${STAGE_DIR}/k3s-images.txt" \
  "https://github.com/k3s-io/k3s/releases/download/${K3S_URL_VERSION}/k3s-images.txt"
curl -fsSL -o "${STAGE_DIR}/sha256sum-${ARCH}.txt" \
  "https://github.com/k3s-io/k3s/releases/download/${K3S_URL_VERSION}/sha256sum-${ARCH}.txt"
curl -fsSL -o "${STAGE_DIR}/install.sh" "https://get.k3s.io"
chmod +x "${STAGE_DIR}/k3s" "${STAGE_DIR}/install.sh"

(
  cd "${STAGE_DIR}"
  sha256sum --ignore-missing -c "sha256sum-${ARCH}.txt"
)
```

For K3s `v1.37.3+k3s1` on `amd64`, the official `k3s-images.txt` lists the eight system images imported locally from `k3s-airgap-images-amd64.tar.zst` (none of which come from Zarf's registry):

```text
docker.io/rancher/klipper-helm:v0.14.0-build20261106
docker.io/rancher/klipper-lb:v0.4.18
docker.io/rancher/local-path-provisioner:v0.0.37
docker.io/rancher/mirrored-coredns-coredns:1.15.0
docker.io/rancher/mirrored-library-busybox:1.38.0
docker.io/rancher/mirrored-library-traefik:3.7.19
docker.io/rancher/mirrored-metrics-server:v0.9.1
docker.io/rancher/mirrored-pause:3.10.2
```

### Step 1.2: Take an on-demand embedded etcd snapshot and back up the server token

Before touching a single node binary, take a fresh compressed etcd snapshot on `k3s-srv-01` and copy both the snapshot **and** `/var/lib/rancher/k3s/server/token` off-node to your bastion or offline backup share. As the [K3s Datastore Backup and Restore docs](https://docs.k3s.io/datastore/backup-restore) warn, the server token encrypts confidential cluster data inside etcd; without that exact token, the snapshot cannot be restored.

```bash
# Run on k3s-srv-01
sudo k3s etcd-snapshot save \
  --name pre-k3s-1-37-3 \
  --etcd-snapshot-compress

sudo k3s etcd-snapshot ls
```

Copy the snapshot and token off `k3s-srv-01` from `ops-01` (with strict `0600` permissions):

```bash
# Run on ops-01
BACKUP_DIR="./backups/k3s-pre-1.37.3-$(date +%Y%m%d)"
mkdir -p "${BACKUP_DIR}"
chmod 700 "${BACKUP_DIR}"

LATEST_SNAP=$(ssh admin@10.20.0.11 'sudo ls -1t /var/lib/rancher/k3s/server/db/snapshots/pre-k3s-1-37-3* | head -n 1')
ssh admin@10.20.0.11 "sudo cat '${LATEST_SNAP}'" > "${BACKUP_DIR}/$(basename "${LATEST_SNAP}")"
ssh admin@10.20.0.11 'sudo cat /var/lib/rancher/k3s/server/token' > "${BACKUP_DIR}/server-token"
chmod 600 "${BACKUP_DIR}/"*
ls -lh "${BACKUP_DIR}"
```

### Step 1.3: Pre-stage the new air-gap tarball on every node first

Copy `k3s-airgap-images-amd64.tar.zst` to `/var/lib/rancher/k3s/agent/images/` on **all five nodes** before restarting any K3s service, replacing the old tarball in place (do not leave two old and new tarballs side by side, or K3s re-imports stale image archives on restart). Also copy the new `k3s` binary into a staging path like `/opt/k3s-upgrade/k3s` on each node so you can verify checksums before replacing `/usr/local/bin/k3s`.

```bash
# Run on each node (k3s-srv-01..03 and k3s-wrk-01..02)
sudo mkdir -p /opt/k3s-upgrade /var/lib/rancher/k3s/agent/images
sudo cp ./k3s-upgrade-v1.37.3/k3s /opt/k3s-upgrade/k3s
sudo cp ./k3s-upgrade-v1.37.3/install.sh /opt/k3s-upgrade/install.sh
sudo cp ./k3s-upgrade-v1.37.3/sha256sum-amd64.txt /opt/k3s-upgrade/sha256sum-amd64.txt
sudo cp ./k3s-upgrade-v1.37.3/k3s-airgap-images-amd64.tar.zst \
  /var/lib/rancher/k3s/agent/images/k3s-airgap-images-amd64.tar.zst

# Verify staged binary and tarball checksums match release manifest
(
  cd /opt/k3s-upgrade
  sha256sum --ignore-missing -c sha256sum-amd64.txt
)
(
  cd /var/lib/rancher/k3s/agent/images
  sha256sum --ignore-missing -c /opt/k3s-upgrade/sha256sum-amd64.txt
)
```

### Step 1.4: Rolling upgrade servers one at a time, then workers one at a time

Upgrade `k3s-srv-01`, wait for it to return `Ready` and rejoin etcd quorum, then `k3s-srv-02`, then `k3s-srv-03`. Keep your K3s options inside `/etc/rancher/k3s/config.yaml` rather than passing CLI flags to `install.sh` - per the [K3s Manual Upgrades docs](https://docs.k3s.io/upgrades/manual), re-running `install.sh` without repeating original `INSTALL_K3S_EXEC` / `K3S_*` flags resets the systemd unit, whereas `config.yaml` is untouched.

In fact, when all node configuration lives in `/etc/rancher/k3s/config.yaml` and your systemd unit already points to `/usr/local/bin/k3s` (confirm with `systemctl cat k3s | grep ExecStart`), a clean binary swap + service restart is deterministic and avoids accidental unit rewrites (if you do use `install.sh`, always set `INSTALL_K3S_SKIP_DOWNLOAD=true` and `INSTALL_K3S_EXEC="server"` or `"agent"`):

```bash
# Step A (from ops-01): Cordon and drain one server node
NODE="k3s-srv-01"
kubectl cordon "${NODE}"
kubectl drain "${NODE}" --ignore-daemonsets --delete-emptydir-data --timeout=180s
```

```bash
# Step B (on k3s-srv-01): Atomically replace /usr/local/bin/k3s and restart k3s
sudo cp /usr/local/bin/k3s /opt/k3s-upgrade/k3s.previous
sudo install -m 0755 /opt/k3s-upgrade/k3s /usr/local/bin/k3s.new
sudo mv -f /usr/local/bin/k3s.new /usr/local/bin/k3s
sudo systemctl restart k3s

# Verify systemd started the new binary (not an older path like /usr/sbin/k3s)
sudo k3s --version
sudo systemctl is-active k3s
```

If `kubectl get nodes` still reports the previous K3s version after restarting the service, check whether a legacy `/usr/sbin/k3s` binary from an older Zarf appliance install is referenced by `ExecStart` (see [How to Diagnose an Offline K3s Upgrade That Still Starts the Previous Binary](https://oneuptime.com/blog/post/2026-11-28-k3s-offline-upgrade-previous-binary/view)).

```bash
# Step C (from ops-01): Verify node Ready, new kubelet version, and etcd health before uncordon
kubectl get node "${NODE}" -o wide
kubectl get --raw='/readyz?verbose' | grep -E "etcd|readyz|failed"
kubectl uncordon "${NODE}"
```

Repeat Steps A through C for `k3s-srv-02` and then `k3s-srv-03`. Only after **all three servers** report `Ready` on `v1.37.3+k3s1` should you upgrade worker agents (`k3s-wrk-01`, then `k3s-wrk-02`) by swapping `/usr/local/bin/k3s` and running `sudo systemctl restart k3s-agent`.

**Handling the worker hosting a single-replica internal `zarf-docker-registry`:**

- **Best long-term fix:** Run Zarf with an external private registry (`--registry-mode=external`, see [Initialize Zarf with an Existing Registry and Separate Pull/Push Credentials](https://oneuptime.com/blog/post/2026-12-03-zarf-init-existing-registry-separate-credentials/view)) or back the internal registry with a `ReadWriteMany` StorageClass and `registry.autoscaling.mapReplicasToNodes: true`. Then every worker drains cleanly without PDB stalls.
- **If you are on the default single-replica `local-path` RWO internal registry:** Freeze workload deployments during the worker upgrade window, cordon the worker hosting `zarf-docker-registry`, drain all other workloads off it (or pause new scheduling), and restart `k3s-agent` **in place without evicting `zarf-docker-registry`**. As documented in the [K3s Manual Upgrades guide](https://docs.k3s.io/upgrades/manual), running pod containers continue executing across a `k3s-agent` restart, so the registry pod stays bound to its local volume and avoids the `minAvailable: 1` PDB deadlock. Once `k3s-agent` reports `Ready` on `v1.37.3+k3s1`, uncordon the worker.

### Manual air-gapped upgrades vs Rancher `system-upgrade-controller`

Teams often ask whether to replace manual K3s upgrades with Rancher's [`system-upgrade-controller`](https://docs.k3s.io/upgrades/automated). Both work offline, with a clear tradeoff in Zarf clusters:

- **Manual `INSTALL_K3S_SKIP_DOWNLOAD=true` / binary swap (often simpler with Zarf internal registry):** Zero in-cluster dependency on `zarf-docker-registry` or `zarf-agent` while nodes are upgrading, full operator control over etcd snapshots between servers, and works cleanly even when the internal registry sits on a `local-path` RWO PVC.
- **`system-upgrade-controller` (better for 10+ node fleets with an external registry):** Automates rolling upgrades via `Plan` CRDs (`concurrency: 1`, `cordon: true`), but you must mirror `rancher/k3s-upgrade` and target images into an always-available registry, pin exact `version:` fields instead of online channels (see [Pin Offline K3s Upgrade Plans Without an Internet Release Channel](https://oneuptime.com/blog/post/2026-11-28-k3s-pinned-offline-upgrade-plans/view) and [Stage K3s Images for Offline system-upgrade-controller Rollouts](https://oneuptime.com/blog/post/2026-11-28-k3s-offline-upgrade-system-image-staging/view)), and enforce the `+1` minor version skew rule yourself because the controller does not block skipped minor versions.

### Soak Gate 1 before touching Zarf

Do not start Phase 2 immediately. Let K3s `v1.37.3+k3s1` soak (at least a few hours in staging and 24 hours in production) and confirm all nodes are `Ready`, embedded etcd is healthy, `kube-system` pods are stable, and existing Zarf-mutated workloads pull and restart normally.

## Phase 2: Upgrading Zarf CLI and the Init Package (`v1.0.1` to `v1.1.0`)

Per the [official Zarf Upgrading guide](https://docs.zarf.dev/best-practices/upgrading-zarf/), keep the bastion `zarf` CLI version aligned with the `init` package deployed in your cluster.

### Step 2.1: Stage and verify Zarf `v1.1.0` CLI and `v1beta1` init package

On your connected staging host, download `zarf_v1.1.0_Linux_amd64`, verify its SHA-256 against `checksums.txt`, pull the matching `v1beta1` init package with `zarf tools download-init`, and verify its keyless Sigstore signature before moving the files across the air gap:

```bash
#!/usr/bin/env bash
set -euo pipefail

ZARF_VERSION="v1.1.0"
ARCH="amd64"
STAGE_DIR="./zarf-upgrade-${ZARF_VERSION}"

mkdir -p "${STAGE_DIR}"

curl -fsSL -o "${STAGE_DIR}/zarf_${ZARF_VERSION}_Linux_${ARCH}" \
  "https://github.com/zarf-dev/zarf/releases/download/${ZARF_VERSION}/zarf_${ZARF_VERSION}_Linux_${ARCH}"
curl -fsSL -o "${STAGE_DIR}/checksums.txt" \
  "https://github.com/zarf-dev/zarf/releases/download/${ZARF_VERSION}/checksums.txt"
chmod +x "${STAGE_DIR}/zarf_${ZARF_VERSION}_Linux_${ARCH}"

(
  cd "${STAGE_DIR}"
  # Verify only the CLI binary against GitHub Release checksums.txt
  # (checksums.txt hashes the legacy v1alpha1 init tarball, not the v1beta1 OCI pull below)
  grep "  zarf_${ZARF_VERSION}_Linux_${ARCH}$" checksums.txt | sha256sum -c -
)

# Pull the v1beta1 init package from oci://ghcr.io/zarf-dev/packages/v1beta1/init:v1.1.0
"${STAGE_DIR}/zarf_${ZARF_VERSION}_Linux_${ARCH}" tools download-init \
  -a "${ARCH}" \
  -o "${STAGE_DIR}"

# Verify keyless Sigstore signature (uses embedded TrustedRoot offline too)
# Note: v1beta1 init packages from download-init are signed by publish-v1beta1-init-package.yml;
# legacy v1alpha1 GitHub Release tarballs are signed by release.yml.
"${STAGE_DIR}/zarf_${ZARF_VERSION}_Linux_${ARCH}" package verify \
  "${STAGE_DIR}/zarf-init-${ARCH}-${ZARF_VERSION}.tar.zst" \
  --certificate-identity "https://github.com/zarf-dev/zarf/.github/workflows/publish-v1beta1-init-package.yml@refs/tags/${ZARF_VERSION}" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com"
```

Watch that workflow identity distinction from [`.github/workflows/release.yml`](https://github.com/zarf-dev/zarf/blob/v1.1.0/.github/workflows/release.yml#L66-L102) and [`.github/workflows/publish-v1beta1-init-package.yml`](https://github.com/zarf-dev/zarf/blob/v1.1.0/.github/workflows/publish-v1beta1-init-package.yml): `zarf tools download-init` pulls the default `v1beta1` init package signed by `publish-v1beta1-init-package.yml`, whereas downloading the GitHub Release attachment directly fetches the legacy `v1alpha1` tarball signed by `release.yml`.

### Step 2.2: Harden `init-values.yaml` and re-run `zarf init` (never `--components=k3s`)

Before running `zarf init`, keep your cluster's `init-values.yaml` in version control and pass it on every re-init. Per [`packages/init/v1beta1/MIGRATION.md`](https://github.com/zarf-dev/zarf/blob/v1.1.0/packages/init/v1beta1/MIGRATION.md), omitted values revert to package defaults on upgrade (existing registry PVCs automatically preserve their immutable `storageClassName` via Helm `lookup` in [`pvc.yaml`](https://github.com/zarf-dev/zarf/blob/v1.1.0/packages/init/v1alpha1/zarf-registry/chart/templates/pvc.yaml#L27-L31), but PVC size, resource requests, nodeSelectors, and agent affinity must stay in your values file).

Include `agent.affinity.podAntiAffinity` so the two `agent-hook` replicas spread across distinct worker nodes before your next K3s drain:

```yaml
# init-values.yaml (validated against Zarf v1.1.0 v1beta1 agent and registry schemas)
# Assumes worker nodes carry node-role.kubernetes.io/worker=true (via K3s config.yaml node-label or kubectl label)
agent:
  nodeSelector:
    node-role.kubernetes.io/worker: "true"
  affinity:
    podAntiAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 100
          podAffinityTerm:
            labelSelector:
              matchExpressions:
                - key: app
                  operator: In
                  values:
                    - agent-hook
            topologyKey: kubernetes.io/hostname

registry:
  persistence:
    enabled: true
    size: 40Gi
    storageClass: "local-path"
    accessMode: ReadWriteOnce
  nodeSelector:
    node-role.kubernetes.io/worker: "true"
```

Using `preferredDuringSchedulingIgnoredDuringExecution` (weight `100`) keeps both `agent-hook` replicas on separate nodes on a 2-worker cluster while still letting the second replica reschedule if one worker stays down for maintenance. On clusters with 3+ workers, you can tighten that to `requiredDuringSchedulingIgnoredDuringExecution` for a hard anti-affinity guarantee.

Install the `v1.1.0` CLI on `ops-01` and upgrade the cluster init package **without** `--components=k3s` and **without** re-passing credential flags:

```bash
# On ops-01: keep previous CLI binary alongside the new version for quick rollback
sudo cp /usr/local/bin/zarf /usr/local/bin/zarf-v1.0.1
sudo install -m 0755 ./zarf-upgrade-v1.1.0/zarf_v1.1.0_Linux_amd64 /usr/local/bin/zarf
zarf version

# Re-run zarf init to upgrade zarf-registry and zarf-agent in place
# Existing zarf-state registry/git creds, registryMode, and agent TLS certs are preserved automatically
zarf init ./zarf-upgrade-v1.1.0/zarf-init-amd64-v1.1.0.tar.zst \
  --values ./init-values.yaml \
  --confirm
```

**What Zarf `v1.1.0` preserves vs rejects on re-init:**

Inspecting [`src/cmd/initialize.go`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/cmd/initialize.go#L404-L424) (`validateExistingState`) and [`src/pkg/cluster/cluster.go`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/pkg/cluster/cluster.go#L251-L330) (`InitState`) reveals a critical safety check:

- When `zarf/zarf-state` already exists, Zarf preserves your existing registry address/credentials, Git credentials, `registryMode`, and `agent-hook` TLS certificates.
- If you pass a different `--registry-url`, `--registry-push-password`, `--registry-pull-password`, `--git-*`, or `--agent-tls-*` value to `zarf init` on an already-initialized cluster, Zarf `v1.1.0` **refuses to run** and exits with:
  `cannot change registry information after initial init, to update run 'zarf tools update-creds registry'` (and equivalent errors for `git` and `agent`).
- **Upgrading from Zarf `v0.x` (`v0.89.0` or earlier) to `v1.1.0`?** Review the [Zarf `v1.0.0` release notes](https://github.com/zarf-dev/zarf/releases/tag/v1.0.0) and [`MIGRATION.md`](https://github.com/zarf-dev/zarf/blob/v1.1.0/packages/init/v1beta1/MIGRATION.md) first: legacy `--set` / `ZARF_VAR_*` init variables are replaced by `--values` / `--set-values` on `v1beta1` init packages, the internal artifact server was removed (`#5561`), `storageclass` and `distro` were dropped from `zarf-state` (`#5624`), and `zarf-package-*` secrets switch to gzip compression on write (`#5619`).

### Step 2.3: Rotate credentials or webhook TLS separately with `zarf tools update-creds`

Never mix credential or certificate rotation with a K3s upgrade or an init version jump. When rotation is needed, run the dedicated subcommands in [`src/cmd/zarf_tools.go`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/cmd/zarf_tools.go#L220-L627), which apply Helm/Secret updates inside `runWithRollback` so a mid-rotation failure automatically restores prior credentials:

```bash
# Option 1: Rotate Zarf-managed agent-hook TLS certs (refreshes secret + MutatingWebhookConfiguration caBundle)
zarf tools update-creds agent --confirm

# Option 2: Generate and rotate user-managed 1-year agent-hook TLS certs offline
zarf tools gen-pki agent-hook.zarf.svc --duration 8760h
zarf tools update-creds agent \
  --agent-tls-ca ./tls.ca \
  --agent-tls-cert ./tls.crt \
  --agent-tls-key ./tls.key \
  --confirm

# Option 3: Rotate external registry push/pull credentials across all Zarf-managed namespaces
zarf tools update-creds registry \
  --registry-url registry.internal.example/platform \
  --registry-push-username zarf-push \
  --registry-push-password "${NEW_REGISTRY_PUSH_PASS}" \
  --registry-pull-username zarf-pull \
  --registry-pull-password "${NEW_REGISTRY_PULL_PASS}" \
  --confirm
```

### Soak Gate 2: Verify Zarf control plane before upgrading workloads

Confirm `zarf-package-init` updated to `v1.1.0`, both `agent-hook` pods sit on different worker nodes, and a quick smoke-test pod in a Zarf-managed namespace is mutated cleanly:

```bash
kubectl -n zarf rollout status deployment/agent-hook --timeout=120s
kubectl -n zarf get pods -l app=agent-hook -o wide
zarf package list init -o json | jq '.'

# If using internal registry:
kubectl -n zarf rollout status deployment/zarf-docker-registry --timeout=120s
```

## Phase 3: Upgrading Zarf workload packages independently

Only after K3s and Zarf init have passed their soak gates should you roll out updated application packages. When you run `zarf package deploy` against an already-deployed package in Zarf `v1.1.0`:

- Zarf pushes new container image blobs into your existing registry without touching `zarf-state` or re-running the injector.
- [`src/pkg/packager/deploy.go`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/pkg/packager/deploy.go#L285-L320) increments `Generation`, records an `InProgress` `PackageEvent` (followed by `Succeeded` at [`L517`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/pkg/packager/deploy.go#L517)), and updates the gzipped `zarf/zarf-package-<name>` Secret.
- [`src/internal/packager/helm/chart.go`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/internal/packager/helm/chart.go#L113-L130) detects existing Helm release history and runs a Helm v4 upgrade retaining `maxHelmHistory = 10` revisions ([`L40`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/internal/packager/helm/chart.go#L40)).

```bash
# 1. Always inspect images and verify package integrity before deploying
zarf package inspect images ./packages/zarf-package-app-amd64-v2.4.0.tar.zst

# 2. Deploy one workload package at a time with explicit timeout and retry bounds
zarf package deploy ./packages/zarf-package-app-amd64-v2.4.0.tar.zst \
  --values ./app-values-prod.yaml \
  --timeout 15m \
  --retries 3 \
  --confirm

# 3. Verify package state and Helm revision history
zarf package list app -o json | jq '.'
helm -n app-prod history app-release
```

Keep the previously deployed `zarf-package-<name>-<arch>-<prev-ver>.tar.zst` tarball archived on `ops-01` until the new release clears its soak window. Rolling back a Layer 3 package is as simple as re-running `zarf package deploy` with the archived prior package tarball and its matching values file (keeping both Helm state and `zarf/zarf-package-<name>` metadata aligned).

## Rollback boundaries and verification gates

Keeping the three layers decoupled means every rollback stays strictly inside one blast-radius boundary:

```mermaid
flowchart TD
    FAIL["Upgrade regression detected"] --> WHICH{"Which layer changed in this window?"}

    WHICH -->|"Layer 3: Workload package"| RB3["Re-deploy archived prior zarf-package-app-prev.tar.zst (keeps Zarf secret + Helm revision in sync)"]
    WHICH -->|"Layer 2: Zarf CLI and Init"| RB2["Switch to /usr/local/bin/zarf-v1.0.1 and re-run zarf-init-amd64-v1.0.1.tar.zst with prior init-values.yaml"]
    WHICH -->|"Layer 1: K3s binary or etcd"| RB1_CHK{"Minor version crossed or etcd corrupted?"}

    RB1_CHK -->|"Patch issue on single node only"| RB1_BIN["Restore /opt/k3s-upgrade/k3s.previous on affected node + restart k3s/k3s-agent"]
    RB1_CHK -->|"Minor upgrade regression"| RB1_ETCD["Stop K3s across all nodes (k3s-killall.sh), restore /var/lib/rancher/k3s/server/token + k3s server --cluster-reset --cluster-reset-restore-path=SNAPSHOT_PATH, rejoin servers and agents on prior K3s binary"]
```

### Pre-upgrade and post-upgrade verification gate checklist

| Gate | Command to run on `ops-01` (or server node) | Required pass signal |
| --- | --- | --- |
| Preflight: API compatibility | `zarf package inspect manifests <pkg.tar.zst> --kube-version 1.37.3 \| pluto detect - --target-versions k8s=v1.37.0` | Zero removed Kubernetes API versions reported |
| Preflight: etcd + token backup | `sudo k3s etcd-snapshot ls` and `ls -lh ./backups/.../server-token` | Fresh compressed snapshot and `server-token` verified off-node |
| Preflight: webhook cert & spread | `openssl x509 -noout -dates` on `zarf-state` cert; `kubectl -n zarf get pods -l app=agent-hook -o wide` | Certificate valid > 30 days; 2 `agent-hook` pods on different worker nodes |
| Gate 1: K3s servers & agents | `kubectl get nodes -o wide` and `kubectl get --raw='/readyz?verbose'` | All 5 nodes `Ready` on `v1.37.3+k3s1`; `etcd` checks report `ok`; `kube-system` pods 100% Ready |
| Gate 2: Zarf CLI & init | `zarf version`, `zarf package list init -o json`, `kubectl -n zarf get pods -o wide`, and `zarf-state` `zarfAppliance` check | CLI and `init` package both `v1.1.0`; `zarfAppliance: false`; `agent-hook` 2/2 spread; registry Ready |
| Gate 3: Workload packages | `zarf package list <pkg> -o json`, `helm -n <ns> status <release>`, and `kubectl -n <ns> get pods` | Package version updated in `zarf package list`; Helm status `deployed`; app pods `Running` with zero `ImagePullBackOff` |

### Common multi-layer upgrade failure modes and recovery

| Symptom or error | Root cause | Recovery action |
| --- | --- | --- |
| K3s node drops from `v1.36.7+k3s1` to `v1.34.3+k3s1` or loses HA `etcd` config | Operator ran `zarf init --components=k3s` during a Zarf upgrade | Stop `k3s`, restore `/etc/systemd/system/k3s.service` pointing to `/usr/local/bin/k3s` + `/etc/rancher/k3s/config.yaml`, remove `/usr/sbin/k3s`, and restart `k3s`; never pass `--components=k3s` on pre-bootstrapped clusters |
| `kubectl drain` hangs with `Cannot evict pod as it would violate the pod's disruption budget` | Default internal `zarf-docker-registry` runs 1 replica on RWO `local-path` with PDB `minAvailable: 1` | Pause deployments, cordon the worker, and restart `k3s-agent` in place without evicting the registry pod; long term, move to an external registry or RWX storage |
| `failed calling webhook "agent-pod.zarf.dev": no endpoints available` during worker drain | Both `agent-hook` replicas were co-located on the drained worker (`affinity: {}` default, `failurePolicy` defaults to `Fail`) | Uncordon the worker (or wait for `agent-hook` to start elsewhere since its pod template carries `zarf.dev/agent: ignore`), then add `agent.affinity.podAntiAffinity` in `init-values.yaml` |
| `cannot change registry information after initial init, to update run 'zarf tools update-creds registry'` | Credential or URL flags passed to `zarf init` differed from existing `zarf/zarf-state` | Re-run `zarf init` without credential flags to upgrade init components; run `zarf tools update-creds registry` (or `git` / `agent`) in a separate step for credential changes |
| `kube-system` pods hit `ImagePullBackOff` after K3s upgrade | Target `k3s-airgap-images-<arch>.tar.zst` was not staged on every node before restarting `k3s` / `k3s-agent` | Copy the target release's air-gap tarball into `/var/lib/rancher/k3s/agent/images/` (removing older tarballs) and restart `k3s` / `k3s-agent` |
| `jq` fails with `Invalid numeric literal` when decoding `zarf/zarf-package-*` Secret | Zarf `v1.0.0+` gzip-compresses deployed package secrets (`zarf.dev/compression-format: gzip`) | Pipe through `base64 -d \| gunzip \| jq` (or use `zarf package list -o json`), while keeping plain `base64 -d \| jq` for `zarf/zarf-state` |

## Observing phased air-gapped upgrades with OneUptime

Decoupling K3s, Zarf init, and workload upgrades only pays off if your monitoring stack clearly tells you whether each soak gate actually passed before you open the next change window. If you run [OneUptime in your air-gapped Kubernetes environment](https://oneuptime.com/docs/en/installation/air-gapped) (or monitor isolated clusters from an internal OneUptime hub), align your observability workflow directly with the three layers:

- **Create separate maintenance windows per layer** using [OneUptime scheduled maintenance templates](https://oneuptime.com/docs/en/scheduled-maintenance/templates) - one for the K3s rolling node window, one for the Zarf `init` upgrade, and separate windows for application packages - so alerts during the soak period between phases page on-call engineers immediately instead of being silenced under one giant catch-all window.
- **Track node readiness, `kube-system`, and `zarf` namespace health** continuously with the [OneUptime Kubernetes Agent](https://oneuptime.com/docs/en/monitor/kubernetes-agent), watching kubelet version convergence, `agent-hook` replica spread and webhook admission latency (`apiserver_admission_webhook_admission_duration_seconds`), and container registry HTTP health before approving Gate 1 and Gate 2.
- **Treat OneUptime itself as an isolated Layer 3 workload package** when upgrading it on your air-gapped K3s cluster - never in the same window as a K3s minor bump or Zarf `init` upgrade - following [How to Upgrade OneUptime in an Air-Gapped Kubernetes Cluster](https://oneuptime.com/blog/post/2026-11-20-upgrade-oneuptime-air-gapped-kubernetes/view) so your monitoring control plane stays healthy while you upgrade the infrastructure underneath it.
