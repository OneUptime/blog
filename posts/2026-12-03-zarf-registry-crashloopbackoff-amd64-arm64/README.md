# Diagnose Zarf Registry CrashLoopBackOff on Mixed AMD64 and ARM64 Clusters

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Zarf, Air-Gapped, Multi-Architecture, Troubleshooting

Description: Diagnose and fix zarf-docker-registry CrashLoopBackOff on mixed AMD64 and ARM64 Kubernetes clusters using Zarf v1.0.1 nodeSelector values, affinity rules, or an external registry.

Running `zarf init` against a Kubernetes cluster that mixes AMD64 and ARM64 nodes produces a sharp failure mode: pre-flight checks pass, the ephemeral injector pod starts cleanly, and then initialization hangs until timeout while `zarf-docker-registry` loops in `CrashLoopBackOff`.

Checking the container logs shows why:

```text
exec /bin/registry: exec format error
```

The container image pulled without error, yet the Linux kernel rejected `/bin/registry` because Kubernetes scheduled a single-architecture registry pod onto a worker node with the opposite CPU architecture. This behavior was reported in [Zarf Discussion #3759](https://github.com/zarf-dev/zarf/discussions/3759) and remains tracked in [Issue #3817](https://github.com/zarf-dev/zarf/issues/3817). As of Zarf `v1.0.1`, official init packages are still built per architecture (`zarf-init-amd64-v1.0.1.tar.zst` and `zarf-init-arm64-v1.0.1.tar.zst`), and the registry chart still omits `nodeSelector` by default. However, Zarf `v1.0.1` exposes `nodeSelector` (added to the registry and agent charts in [PR #4565](https://github.com/zarf-dev/zarf/pull/4565)) and custom `affinity` through its `v1beta1` init package (`oci://ghcr.io/zarf-dev/packages/v1beta1/init:v1.0.1`, downloaded by default via `zarf tools download-init`), letting you initialize mixed-architecture clusters reliably.

> **Verification scope:** All Zarf `v1.0.1` source behavior, chart defaults, OCI image metadata, `values.schema.json` errors, and rendered Deployments below were verified offline (`KUBECONFIG=/dev/null`) against `zarf` `v1.0.1`, the pinned `v1.0.1` source tree, the official `v1beta1` init package (`oci://ghcr.io/zarf-dev/packages/v1beta1/init:v1.0.1`, `amd64`), and the GitHub Release `v1alpha1` `zarf-init-amd64-v1.0.1.tar.zst` archive. Live `kubectl` pod snippets represent standard containerd/runc behavior and were not captured from a live mixed-architecture cluster.

## Why zarf-docker-registry CrashLoops on mixed-architecture clusters

The failure looks surprising because Zarf validates cluster architecture and selects a matching node for the bootstrap injector. Four behaviors in Zarf `v1.0.1` allow the registry pod to land on the wrong CPU architecture anyway.

```mermaid
flowchart TD
  A["Run zarf init with amd64 init package"] --> B["verifyClusterCompatibility checks node archs"]
  B --> C{"Any node matches amd64?"}
  C -->|"Yes (amd64 + arm64 cluster)"| D["StartInjection pins injector via spec.nodeName"]
  D --> E["zarf-seed-registry deploys docker-registry chart"]
  E --> F["Default registry.nodeSelector is empty"]
  F --> G{"kube-scheduler places zarf-docker-registry"}
  G -->|"Lands on amd64 node"| H["Registry starts by luck"]
  G -->|"Lands on arm64 node"| I["kubelet pulls single-arch amd64 manifest"]
  I --> J["Kernel rejects /bin/registry (ENOEXEC)"]
  J --> K["CrashLoopBackOff until zarf init times out"]
```

### 1. Cluster compatibility checks pass if any node matches

In [`src/pkg/packager/deploy.go`](https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/packager/deploy.go), `verifyClusterCompatibility` collects distinct `node.Status.NodeInfo.Architecture` values and fails only when `!slices.Contains(architectures, pkg.Metadata.Architecture)`. On a mixed cluster reporting `amd64` and `arm64`, either single-arch init package passes without warning.

### 2. Official init packages bundle single-architecture manifests

For tagged image references without an index digest, [`src/pkg/images/pull.go`](https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/images/pull.go) resolves each upstream multi-platform index down to the single-platform manifest for the build architecture.

Inspecting the `v1beta1` `amd64` init package (`zarf-init-amd64-v1.0.1.tar.zst` downloaded via `zarf tools download-init -a amd64`, or directly via `oci://ghcr.io/zarf-dev/packages/v1beta1/init:v1.0.1`) lists four images:

```bash
zarf package inspect images zarf-init-amd64-v1.0.1.tar.zst
```

```text
- docker.io/library/registry:3.1.1
- docker.io/alpine/socat:1.8.0.3
- ghcr.io/zarf-dev/zarf/agent:v1.0.1
- ghcr.io/go-gitea/gitea:1.27.3-rootless
```

(The legacy `v1alpha1` tarball attached to the GitHub Release omits the `docker.io/` prefix on the first two entries, printing `library/registry:3.1.1` and `alpine/socat:1.8.0.3`, but bundles the same single-architecture manifests.)

In the archive's `images/index.json`, every entry is a single-platform manifest (`application/vnd.oci.image.manifest.v1+json` or `application/vnd.docker.distribution.manifest.v2+json`) for `linux/amd64`, not a multi-platform OCI index:

```json
{
  "mediaType": "application/vnd.oci.image.manifest.v1+json",
  "digest": "sha256:3d527cee870ddd0fc8a31f99b2fdfb6451801a8dd4f5a92c1ec36dae24c14274",
  "annotations": {
    "org.opencontainers.image.ref.name": "docker.io/library/registry:3.1.1"
  },
  "platform": {
    "architecture": "amd64",
    "os": "linux"
  }
}
```

Because containerd receives a single-platform manifest, image pull succeeds on an `arm64` node. The mismatch triggers only when `runc` calls `execve("/bin/registry", ...)` and the kernel returns `ENOEXEC` (`exec format error`).

### 3. Default init values omit nodeSelector and nodeAffinity

In [`packages/init/v1beta1/registry/registry-values.yaml`](https://github.com/zarf-dev/zarf/blob/v1.0.1/packages/init/v1beta1/registry/registry-values.yaml), `registry.nodeSelector` and `registry.affinity.custom` both default to `{}`. In [`packages/init/v1alpha1/zarf-registry/chart/templates/deployment.yaml`](https://github.com/zarf-dev/zarf/blob/v1.0.1/packages/init/v1alpha1/zarf-registry/chart/templates/deployment.yaml):

```yaml
{{- if .Values.nodeSelector }}
      nodeSelector:
{{ toYaml .Values.nodeSelector | indent 8 }}
{{- end }}
```

Because an empty map is falsy in Helm, `spec.template.spec.nodeSelector` is omitted completely from both `zarf-seed-registry` and `zarf-registry`. Default `affinity` only adds a soft `podAffinity` on `kubernetes.io/hostname` for `ReadWriteOnce` PVC co-location, with no `nodeAffinity` on `kubernetes.io/arch`.

`agent.nodeSelector` (`agent-hook`) and `gitServer.nodeSelector` (`zarf-gitea`) also default to `{}`. Even if `zarf-docker-registry` lands on a matching node by chance, `agent-hook` or a rescheduled registry pod can still land on the wrong architecture.

### 4. Hidden scheduling traps in injector and proxy modes

Checking [`src/pkg/cluster/injector.go`](https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/cluster/injector.go), [`packages/init/v1alpha1/zarf-registry/chart/templates/injector-daemonset.yaml`](https://github.com/zarf-dev/zarf/blob/v1.0.1/packages/init/v1alpha1/zarf-registry/chart/templates/injector-daemonset.yaml), and [`packages/init/v1alpha1/zarf-registry/chart/templates/proxy-daemonset.yaml`](https://github.com/zarf-dev/zarf/blob/v1.0.1/packages/init/v1alpha1/zarf-registry/chart/templates/proxy-daemonset.yaml) reveals two extra traps:

- **Passing `--injector-image` in NodePort mode disables node pinning.** When `--injector-image` is empty, `getInjectorImageAndNode` skips nodes where `node.Status.NodeInfo.Architecture != architecture` and pins the `injector` pod via `spec.nodeName`. When `--injector-image` is set, `StartInjection` skips node discovery and leaves `spec.nodeName` empty with no `nodeSelector`, letting the single-arch `zarf-injector` Rust binary schedule onto a wrong-arch node.
- **Alpha proxy mode (`--registry-mode=proxy`) deploys unconstrained DaemonSets.** Both `zarf-injector` and `zarf-registry-proxy` render as DaemonSets without templating `.Values.nodeSelector`. Every opposite-arch node tries to run the single-arch injector binary and `alpine/socat:1.8.0.3` image and enters `CrashLoopBackOff`.

| Init component (`v1.0.1`) | Packaged binary or image | Default arch constraint | Behavior on wrong-arch node |
| --- | --- | --- | --- |
| `zarf-injector` (NodePort, auto) | `zarf-injector-<arch>` v0.3.0 | Pinned via `spec.nodeName` | Avoided automatically |
| `zarf-injector` (NodePort + `--injector-image`) | `zarf-injector-<arch>` v0.3.0 | None (`nodeName` empty) | Fails with `exec format error` |
| `zarf-seed-registry` / `zarf-registry` | `registry:3.1.1` (single-arch) | None (`nodeSelector` omitted) | `CrashLoopBackOff` |
| `zarf-agent` | `zarf/agent:v1.0.1` (single-arch) | None (empty `nodeSelector`) | `CrashLoopBackOff`, breaks mutation |
| `git-server` (optional) | `gitea:1.27.3-rootless` (single-arch) | None (`nodeSelector` omitted) | `CrashLoopBackOff` |
| `zarf-injector` / `zarf-registry-proxy` (Proxy) | `zarf-injector-<arch>` + `socat:1.8.0.3` | None (DaemonSets ignore `nodeSelector`) | Crashes on opposite-arch nodes |

## Diagnose the CrashLoopBackOff step by step

Confirm the failure is a CPU architecture mismatch rather than a PVC mount error, port conflict, or secret issue.

```mermaid
flowchart TD
  S["zarf-docker-registry in CrashLoopBackOff"] --> L["Check logs --previous and kubectl describe pod"]
  L --> M{"Shows exec format error (exit 255 or 1)?"}
  M -->|"Yes"| N["Compare pod node arch vs init package arch"]
  N --> F["Pin via --values nodeSelector or use external registry"]
  M -->|"No"| E{"Exit code 132 (SIGILL)?"}
  E -->|"Yes"| Y["Same arch family, missing CPU instruction set"]
  Y --> Z["Use an image targeting baseline CPU ISA"]
  E -->|"No"| O["Inspect PVC binding, secrets, and probes"]
```

### 1. Compare the pod's node against cluster node architectures

```bash
kubectl -n zarf get pods -o wide
kubectl get nodes -L kubernetes.io/arch,kubernetes.io/os
```

Representative output when an `amd64` init package schedules onto an `arm64` node:

```text
NAME                                    READY   STATUS             RESTARTS      AGE   IP           NODE
zarf-docker-registry-6b8d79c4fd-k92lm   0/1     CrashLoopBackOff   4 (42s ago)   2m    10.42.2.18   worker-arm64-01

NAME              STATUS   ROLES           AGE   VERSION   ARCH    OS
cp-amd64-01       Ready    control-plane   14d   v1.34.1   amd64   linux
worker-amd64-01   Ready    <none>          14d   v1.34.1   amd64   linux
worker-arm64-01   Ready    <none>          14d   v1.34.1   arm64   linux
```

### 2. Inspect previous logs and container termination state

```bash
kubectl -n zarf logs -l app=docker-registry --previous
kubectl -n zarf describe pod -l app=docker-registry
```

Representative output:

```text
exec /bin/registry: exec format error
```

```text
Last State:     Terminated
  Reason:       Error
  Exit Code:    255
  Started:      Thu, 03 Dec 2026 12:10:04 +0000
  Finished:     Thu, 03 Dec 2026 12:10:04 +0000
```

| Observed symptom | Exit code / status | Root cause |
| --- | --- | --- |
| `exec /bin/registry: exec format error` | `255` (`runc` exec failure) or `1` | `amd64` binary run on `arm64` (or vice versa) without emulation |
| Instant crash without `exec format error` | `132` (`SIGILL`, signal 4) | Same CPU family, unsupported instruction extension (such as AVX2) |
| `no matching manifest for linux/arm64` | `ImagePullBackOff` | Multi-arch OCI index lacks a child manifest for the node's platform |
| `unbound immediate PersistentVolumeClaims` | `Pending` | StorageClass or PVC issue unrelated to architecture |

### 3. Verify the init archive architecture and API version

Pass `--no-color` when piping `zarf package inspect definition` into `yq`; otherwise Zarf emits ANSI color escape bytes that cause `yq` to fail with a control-character parse error:

```bash
zarf package inspect definition zarf-init-amd64-v1.0.1.tar.zst --no-color \
  | zarf tools yq eval '{"apiVersion": .apiVersion, "name": .metadata.name, "version": .metadata.version, "architecture": .metadata.architecture}' -
```

```text
apiVersion: zarf.dev/v1beta1
name: init
version: v1.0.1
architecture: amd64
```

Check `apiVersion` closely: `zarf.dev/v1beta1` accepts `--values` files, whereas `apiVersion: null` means you have the legacy `v1alpha1` tarball (for example, downloaded directly from the GitHub Releases page) which ignores `--values` and requires `--set-variables` instead.

## Three ways to fix Zarf init on mixed-architecture clusters

| Approach | Internal registry? | Serves both archs? | Best fit |
| --- | --- | --- | --- |
| Pin `registry`, `agent`, and `gitServer` with `--values` | Yes (NodePort) | Yes | Air-gapped clusters using Zarf's built-in registry on a stable arch pool |
| External registry (`--registry-url`) + `agent.nodeSelector` | No (Harbor, Zot, Distribution) | Yes (HA + multi-arch) | Production mixed-arch fleets with an existing private registry |
| Custom init package with multi-arch registry image | Seed injection still requires single-arch `v1.Image` | Requires pinning bootstrap | Hardened custom images (still pair with `nodeSelector`) |

One frequent point of confusion: **pinning `zarf-docker-registry` to an `amd64` node does not prevent `arm64` nodes from pulling `arm64` images from it.** An OCI registry serves manifests and blobs over HTTP; its own binary architecture only constrains where the registry pod runs.

### Fix 1 (Recommended for internal registry): Pin init components with `--values`

In Zarf `v1.0.1`, pull the `v1beta1` [init package](https://docs.zarf.dev/ref/init-package/) and pass a YAML values file via `--values`. Pin every single-arch init component you deploy, not just `registry`, so `agent-hook` and optional `git-server` stay on matching nodes too.

Download the `v1beta1` init package with `zarf tools download-init` (which defaults to `--api-version=v1beta1`, pulling `oci://ghcr.io/zarf-dev/packages/v1beta1/init:v1.0.1` as `zarf-init-amd64-v1.0.1.tar.zst`):

```bash
zarf tools download-init -a amd64
```

> **Important:** The `zarf-init-amd64-v1.0.1.tar.zst` asset attached to the GitHub Release page is still `v1alpha1`. Passing `--values` to that `v1alpha1` tarball silently leaves `nodeSelector` unset. Either pull the `v1beta1` package via `zarf tools download-init` (recommended) or use `--set-variables` as shown below.

Save `init-values.yaml` (swap `amd64` for `arm64` if using `zarf-init-arm64-v1.0.1.tar.zst`):

```yaml
registry:
  nodeSelector:
    kubernetes.io/arch: amd64
agent:
  nodeSelector:
    kubernetes.io/arch: amd64
gitServer:
  nodeSelector:
    kubernetes.io/arch: amd64
```

Initialize in default NodePort mode without `--registry-mode=proxy` or `--injector-image`:

```bash
zarf init zarf-init-amd64-v1.0.1.tar.zst \
  --values init-values.yaml \
  --confirm
```

#### Why `--set-values` fails for `kubernetes.io/arch`

Do not pass dotted Kubernetes labels via `--set-values`. In Zarf `v1.0.1`, `Path.Segments()` in [`src/pkg/value/value.go`](https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/value/value.go) splits paths with `strings.Split(s, ".")` and does not unescape `\.`. Both `kubernetes.io/arch` and `kubernetes\.io/arch` fail `values.schema.json` validation during `zarf package inspect manifests` and `zarf init`:

```bash
# Fails schema validation in Zarf v1.0.1
zarf package inspect manifests zarf-init-amd64-v1.0.1.tar.zst \
  --components zarf-registry \
  --set-values 'registry.nodeSelector.kubernetes.io/arch=amd64'
```

```text
ERR inspect values validation failed: schema validation failed for .../values.schema.json:
registry.nodeSelector.kubernetes: Invalid type. Expected: string, given: object
```

(`zarf init --set-values 'registry.nodeSelector.kubernetes.io/arch=amd64'` fails with the same schema error prefixed `values validation failed:`.) Always use `--values init-values.yaml` for dotted node label keys.

#### Using `nodeAffinity` instead of `nodeSelector`

If you schedule infrastructure with `nodeAffinity`, set `registry.affinity.custom`. Because `custom` replaces the chart's default `podAffinity` block in [`deployment.yaml`](https://github.com/zarf-dev/zarf/blob/v1.0.1/packages/init/v1alpha1/zarf-registry/chart/templates/deployment.yaml), preserve `podAffinity` when using a `ReadWriteOnce` PVC:

```yaml
registry:
  affinity:
    enabled: true
    custom:
      nodeAffinity:
        requiredDuringSchedulingIgnoredDuringExecution:
          nodeSelectorTerms:
            - matchExpressions:
                - key: kubernetes.io/arch
                  operator: In
                  values:
                    - amd64
      podAffinity:
        preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchExpressions:
                  - key: app
                    operator: In
                    values:
                      - docker-registry
              topologyKey: kubernetes.io/hostname
agent:
  nodeSelector:
    kubernetes.io/arch: amd64
```

#### Recovering a failed init or legacy `v1alpha1` packages

- **Failed mid-init:** Re-run `zarf init` with `--values init-values.yaml`. Zarf removes leftover injector resources and reconciles the `zarf-docker-registry` Helm release with your `nodeSelector`. Avoid relying on manual `kubectl patch` edits because Helm upgrades overwrite them.
- **Legacy `v1alpha1` packages (including the GitHub Release tarball):** Per [`MIGRATION.md`](https://github.com/zarf-dev/zarf/blob/v1.0.1/packages/init/v1beta1/MIGRATION.md), `v1alpha1` init packages ignore `--values` and instead require `REGISTRY_NODE_SELECTOR`, `AGENT_NODE_SELECTOR`, and `GIT_SERVER_NODE_SELECTOR` via `--set-variables`:

```bash
# Only needed if your init archive reports apiVersion: null (v1alpha1)
zarf init zarf-init-amd64-v1.0.1.tar.zst \
  --set-variables 'REGISTRY_NODE_SELECTOR=kubernetes.io/arch: amd64' \
  --set-variables 'AGENT_NODE_SELECTOR=kubernetes.io/arch: amd64' \
  --set-variables 'GIT_SERVER_NODE_SELECTOR=kubernetes.io/arch: amd64' \
  --confirm
```

Moving to the `v1beta1` init package with `--values` avoids inline YAML string escaping and removes the `v1alpha1` deprecation warning.

### Fix 2 (Best for production mixed-arch fleets): Use an external registry

If you already operate a private air-gapped registry (such as Harbor, Zot, or Distribution), pass `--registry-*` flags to [`zarf init`](https://docs.zarf.dev/commands/zarf_init/). In [`src/pkg/packager/deploy.go`](https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/packager/deploy.go), Zarf skips `zarf-injector`, `zarf-seed-registry`, and `zarf-registry` when an external registry is configured.

Because `zarf-agent` still runs in-cluster as a single-arch image, keep `agent.nodeSelector` in `agent-values.yaml`:

```yaml
agent:
  nodeSelector:
    kubernetes.io/arch: amd64
```

```bash
zarf init zarf-init-amd64-v1.0.1.tar.zst \
  --registry-url registry.internal.example:5000 \
  --registry-push-username zarf-push \
  --registry-push-password "$REGISTRY_PUSH_PASSWORD" \
  --registry-pull-username zarf-pull \
  --registry-pull-password "$REGISTRY_PULL_PASSWORD" \
  --values agent-values.yaml \
  --confirm
```

### Fix 3: Why a multi-arch registry image alone cannot fix seed bootstrap

Zarf `v1.0.1` preserves multi-platform OCI indexes in application packages when images are pinned by index digest (`@sha256:...`), and `verifyClusterCompatibility` permits them via `HasImageIndex()`. However, replacing `registry:3.1.1` with a digest-pinned multi-arch image in a custom init package still does not remove the bootstrap requirement:

1. During `zarf-seed-registry`, `createPayloadConfigMaps` in [`src/pkg/cluster/injector.go`](https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/cluster/injector.go) calls `utils.LoadOCIImage` in [`src/pkg/utils/image.go`](https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/utils/image.go), which loads a single-platform `v1.Image` (`layoutPath.Image(manifest.Digest)`) rather than a `v1.ImageIndex`.
2. The `zarf-injector` Rust binary is compiled per architecture (`zarf-injector-amd64` vs `zarf-injector-arm64`).

Pinning init workloads with `--values` (Fix 1) or using an external registry (Fix 2) therefore remains necessary in Zarf `v1.0.1`.

## Verify rendered manifests offline and post-init in cluster

Confirm your `init-values.yaml` passes schema validation and injects `nodeSelector` into every init Deployment before running against the cluster (this also catches accidentally using a `v1alpha1` archive, which would still show `nodeSelector: null`):

```bash
zarf package inspect manifests zarf-init-amd64-v1.0.1.tar.zst \
  --no-color \
  --components zarf-seed-registry,zarf-registry,zarf-agent,git-server \
  --values init-values.yaml \
  | zarf tools yq eval 'select(.kind == "Deployment") | {
      "name": .metadata.name,
      "image": .spec.template.spec.containers[0].image,
      "nodeSelector": .spec.template.spec.nodeSelector
    }' -
```

Verified output from `zarf` `v1.0.1` against the `v1beta1` `amd64` init package:

```text
name: zarf-docker-registry
image: "127.0.0.1:0/library/registry:3.1.1"
nodeSelector:
  kubernetes.io/arch: amd64
---
name: zarf-docker-registry
image: "127.0.0.1:31999/library/registry:3.1.1"
nodeSelector:
  kubernetes.io/arch: amd64
---
name: agent-hook
image: "127.0.0.1:31999/zarf-dev/zarf/agent:v1.0.1"
nodeSelector:
  kubernetes.io/arch: amd64
---
name: zarf-gitea
image: "ghcr.io/go-gitea/gitea:1.27.3-rootless"
nodeSelector:
  kubernetes.io/arch: amd64
```

Without `--values`, that same command outputs `nodeSelector: null` on both `zarf-docker-registry` stages and `zarf-gitea`, and `nodeSelector: {}` on `agent-hook`.

After `zarf init` completes, verify pod placement and rendered selectors in the cluster:

```bash
kubectl -n zarf get pods -o wide
kubectl -n zarf get deploy zarf-docker-registry agent-hook \
  -o custom-columns=NAME:.metadata.name,NODESELECTOR:.spec.template.spec.nodeSelector
```

## Running air-gapped observability stacks on mixed-architecture clusters

Many air-gapped clusters place stateful platform and observability services on AMD64 infrastructure nodes while scaling application or edge workloads on ARM64 pools.

```mermaid
flowchart LR
  subgraph AMD64["AMD64 Infrastructure and Observability Pool"]
    REG["zarf-docker-registry (nodeSelector: amd64)"]
    AGT["agent-hook (nodeSelector: amd64)"]
    OU["OneUptime Stack (App, ClickHouse, PostgreSQL, Valkey)"]
  end

  subgraph ARM64["ARM64 Compute and Edge Pool"]
    APP["ARM64 Application Pods"]
    COL["Multi-Arch Telemetry Collector DaemonSet"]
  end

  APP -->|"Pulls arm64 images via Service"| REG
  COL -->|"Pulls arm64 images via Service"| REG
  COL -->|"OTLP traces, metrics, logs"| OU
  REG -.->|"Optional OTLP traces"| OU
```

When deploying a self-hosted [OneUptime air-gapped installation](https://oneuptime.com/docs/en/installation/air-gapped) with Zarf on a mixed-architecture cluster:

1. **Pin Zarf control components to your infrastructure architecture.** Keeping `zarf-docker-registry` and `agent-hook` pinned to the AMD64 pool prevents silent `CrashLoopBackOff` failures during node drains while serving images to both AMD64 and ARM64 nodes.
2. **Audit DaemonSets and Operator-spawned images across both architectures.** Cluster-wide collectors such as the [OneUptime Kubernetes Agent](https://oneuptime.com/docs/en/monitor/kubernetes-agent) or OpenTelemetry Collector DaemonSets run on every node, so package multi-arch digest-pinned images or arch-scoped pools, and capture images created dynamically by Operators. See [Find Operator-Created Images Missing from Zarf Helm Discovery](https://oneuptime.com/blog/post/2026-11-21-zarf-discover-operator-created-images/view) for a complete offline inventory workflow.
3. **Enable registry tracing only after bootstrap stabilizes.** Zarf `v1.0.1` sets `OTEL_TRACES_EXPORTER=none` by default through `registry.opentelemetry.exporter`; once `zarf-docker-registry` and your OTLP endpoint in OneUptime are healthy, you can opt in to registry traces safely.

## References

- [Zarf Init Package Reference](https://docs.zarf.dev/ref/init-package/)
- [Zarf Deploy Reference](https://docs.zarf.dev/ref/deploy/)
- [Zarf `zarf init` Command Reference](https://docs.zarf.dev/commands/zarf_init/)
- [GitHub Discussion #3759: `zarf init` into existing multi-architecture cluster](https://github.com/zarf-dev/zarf/discussions/3759)
- [GitHub Issue #3817: Support `zarf init` into existing multi-architecture clusters](https://github.com/zarf-dev/zarf/issues/3817)
- [GitHub PR #4565: Add `nodeSelector` to Zarf agent and registry charts](https://github.com/zarf-dev/zarf/pull/4565)
- [Zarf `v1.0.1` Source: `src/pkg/cluster/injector.go`](https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/cluster/injector.go)
- [Zarf `v1.0.1` Source: `src/pkg/packager/deploy.go`](https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/packager/deploy.go)
- [Zarf `v1.0.1` Source: `packages/init/v1alpha1/zarf-registry/chart/templates/deployment.yaml`](https://github.com/zarf-dev/zarf/blob/v1.0.1/packages/init/v1alpha1/zarf-registry/chart/templates/deployment.yaml)
- [OneUptime Air-Gapped Installation Documentation](https://oneuptime.com/docs/en/installation/air-gapped)
