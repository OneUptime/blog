# Diagnose Zarf Image Pulls When NodePort Registry Access Is Blocked

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Zarf, Air-Gapped, Networking, Troubleshooting

Description: Diagnose why Zarf pods fail to pull images from 127.0.0.1:31999 on restricted Kubernetes networks and fix it with Zarf v1.0.1 proxy mode, custom ports, or an external registry.

Deploying a Zarf package into a multi-node or hardened Kubernetes cluster often fails in a confusing way: `zarf package deploy` pushes every container image to the internal registry cleanly, installs the Helm charts, and then every new Pod stalls in `ImagePullBackOff`.

Running `kubectl describe pod` shows the image rewritten to loopback port `31999` with a connection failure from the container runtime:

```text
Warning  Failed  12s (x3 over 42s)  kubelet  Failed to pull image "127.0.0.1:31999/otel/opentelemetry-collector-k8s:0.166.0-zarf-2501659613":
rpc error: code = Unknown desc = failed to pull and unpack image "127.0.0.1:31999/otel/opentelemetry-collector-k8s:0.166.0-zarf-2501659613":
failed to do request: Head "http://127.0.0.1:31999/v2/otel/opentelemetry-collector-k8s/manifests/0.166.0-zarf-2501659613":
dial tcp 127.0.0.1:31999: connect: connection refused
```

On clusters with strict host firewalls, blocked CNI overlays, or default-deny `NetworkPolicy` rules, the error ends with `i/o timeout` instead of `connection refused`. On greenfield clusters where localhost NodePorts are blocked from the start, `zarf init` itself hangs during `zarf-seed-registry` while `zarf-docker-registry` fails to pull `127.0.0.1:<injectorNodePort>/library/registry:3.1.1`.

Zarf's default internal registry relies on **localhost NodePort routing** (`127.0.0.1:31999`). As maintainers confirmed in [Zarf Discussion #4761](https://github.com/zarf-dev/zarf/discussions/4761), `kube-proxy` in `nftables` mode and restrictive CNIs can block NodePort loopback access, requiring either Zarf's [registry proxy mode](https://docs.zarf.dev/ref/init-package/#proxy-mode-alpha), adjusted NodePort/firewall rules, or an external private registry.

> **Verification scope:** All Zarf `v1.0.1` CLI help outputs, flag validation checks, `zarf tools download-init -a amd64`, `zarf package inspect definition`, `zarf package inspect manifests --no-color`, `helm template` renders for proxy mode, and Go source/Helm chart references below were verified offline (`KUBECONFIG=/dev/null`) against `zarf` `v1.0.1`, the official `v1beta1` init package (`oci://ghcr.io/zarf-dev/packages/v1beta1/init:v1.0.1`), and the pinned `v1.0.1` source tree. Live cluster commands (`kubectl`, `crictl`, `curl`, `nft`, `iptables`, `cilium-dbg`, and live `zarf init` runs) were not executed against a live Kubernetes cluster; their expected outputs reflect standard Kubernetes, containerd, and kube-proxy behavior.

## Why Zarf pushes succeed while kubelet pulls fail

The push path and the pull path use completely different network routes, which is why `zarf package deploy` succeeds while worker nodes fail to pull the exact same image.

```mermaid
flowchart LR
    subgraph Push["Push Path (zarf package deploy)"]
        CLI["Zarf CLI"] -->|"API server port-forward"| API["kube-apiserver"]
        API -->|"Pod network :5000"| REG1["zarf-docker-registry Pod"]
    end

    subgraph Pull["Pull Path (Worker Node kubelet)"]
        WH["zarf-agent webhook"] -.->|"Rewrites image to 127.0.0.1:31999/..."| POD["Workload PodSpec"]
        KUB["kubelet and CRI on Worker Node"] -->|"TCP 127.0.0.1:31999"| NP["Loopback + NodePort DNAT (kube-proxy or CNI)"]
        NP -->|"Cross-node overlay or direct route"| FW["Host firewall / NetworkPolicy"]
        FW -->|"TCP :5000"| REG2["zarf-docker-registry Pod"]
    end
```

Four pieces of Zarf `v1.0.1` code explain this split:

1. **CLI image pushes bypass NodePort.** In [`src/pkg/cluster/tunnel.go`](https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/cluster/tunnel.go#L150-L199), `ConnectToZarfRegistryEndpoint` detects an internal registry and opens a Kubernetes port-forward directly to `svc/zarf-docker-registry:5000` in namespace `zarf`. Images land in the registry even when `127.0.0.1:31999` is unreachable on every worker node.
2. **Loopback `127.0.0.1:31999` avoids per-node CRI TLS edits.** Containerd and CRI-O allow plain HTTP pulls from loopback by default (except CRI-O 1.35+, noted below). In [`src/pkg/state/state.go`](https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/state/state.go#L132-L134) and [lines 465-491](https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/state/state.go#L465-L491), `FillInEmptyValues` defaults internal NodePort mode to `31999` (`ZarfInClusterContainerRegistryNodePort`) and sets `RegistryInfo.Address` to `127.0.0.1:31999` (IPv4 or dual-stack) or `[::1]:31999` (IPv6-only).
3. **The `zarf-agent` webhook rewrites Pod specs to that address.** In [`src/internal/agent/hooks/pods.go`](https://github.com/zarf-dev/zarf/blob/v1.0.1/src/internal/agent/hooks/pods.go#L56-L139), `mutatePod` reads `RegistryInfo.Address` from Secret `zarf/zarf-state`, replaces `/spec/imagePullSecrets` with `[{name: "private-registry"}]`, saves `zarf.dev/original-image-<container>` annotations, adds label `zarf-agent: patched`, and calls `transform.ImageTransformHost` ([`src/pkg/transform/image.go`](https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/transform/image.go#L34-L51)). Tagged images get a `-zarf-<crc32>` suffix (`crc32.ChecksumIEEE` of the normalized image name, such as `docker.io/otel/opentelemetry-collector-k8s` -> `2501659613`); digest-pinned references preserve `@sha256:...`.
4. **The default `zarf-registry` chart exposes a `NodePort` Service on `31999`.** You can inspect the rendered manifests offline from the official `v1.0.1` `v1beta1` init package:

```bash
export KUBECONFIG=/dev/null
zarf tools download-init -a amd64
zarf package inspect manifests zarf-init-amd64-v1.0.1.tar.zst \
  --components zarf-registry --no-color
```

From [`packages/init/v1alpha1/zarf-registry/chart/templates/service.yaml`](https://github.com/zarf-dev/zarf/blob/v1.0.1/packages/init/v1alpha1/zarf-registry/chart/templates/service.yaml) and [`packages/init/v1beta1/registry/registry-configmap.yaml`](https://github.com/zarf-dev/zarf/blob/v1.0.1/packages/init/v1beta1/registry/registry-configmap.yaml), Zarf renders:

```yaml
# Source: docker-registry/templates/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: zarf-docker-registry
  namespace: zarf
spec:
  type: NodePort
  ipFamilyPolicy: PreferDualStack
  ports:
    - port: 5000
      protocol: TCP
      name: http-5000
      targetPort: 5000
      nodePort: 31999
  selector:
    app: docker-registry
    release: zarf-docker-registry
---
#source: kep-1755-registry-annotation-0.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: local-registry-hosting
  namespace: kube-public
data:
  localRegistryHosting.v1: |
    host: "127.0.0.1:31999"
    help: "https://github.com/zarf-dev/zarf"
```

Because `zarf-docker-registry` defaults to a single replica on a `ReadWriteOnce` PVC, any Pod scheduled on another worker node must traverse `127.0.0.1:31999` -> loopback NodePort DNAT -> cross-node pod routing -> `zarf-docker-registry:5000`.

## Why NodePort loopback access gets blocked

Six cluster network or runtime configurations commonly break `127.0.0.1:31999` pulls:

- **`kube-proxy` in `nftables` mode (Kubernetes 1.33+ GA):** Defaults to `--nodeport-addresses primary` and refuses NodePort traffic on `127.0.0.1` ([Kubernetes Virtual IPs docs](https://kubernetes.io/docs/reference/networking/virtual-ips/), [Zarf Issue #3684](https://github.com/zarf-dev/zarf/issues/3684)). Newer Talos Linux and `k0s` clusters frequently enable `nftables` by default.
- **Restricted `nodePortAddresses`, `--iptables-localhost-nodeports=false`, or hardened `route_localnet`:** Even in `iptables` mode, setting `nodePortAddresses` to a node subnet excludes `127.0.0.0/8`, passing `--iptables-localhost-nodeports=false` disables loopback NodePorts explicitly, and CIS/STIG baselines enforcing `net.ipv4.conf.all.route_localnet=0` break loopback DNAT.
- **IPv6-only clusters (`[::1]:31999`):** Linux IPv6 has no `route_localnet` equivalent for DNATing loopback NodePorts ([Zarf init package docs](https://docs.zarf.dev/ref/init-package/#nodeport-mode-default)).
- **CNI data plane, host firewalls, and cloud security groups:** Cilium's kube-proxy replacement serves `127.0.0.1:<nodePort>` when `socketLB.enabled=true` ([Cilium docs](https://docs.cilium.io/en/stable/network/kubernetes/kubeproxy-free/)), but fails if `socketLB` is disabled, if CNI chaining pairs with `nftables`, or if host firewalls / security groups block inter-node overlay ports (such as UDP `8472` for VXLAN or UDP `6081` for Geneve). OpenShift's OVN-Kubernetes also blocks rewriting NodePort traffic to localhost.
- **Default-deny `NetworkPolicy` in namespace `zarf`:** NodePort DNAT typically SNATs requests to the worker node IP or CNI bridge IP; an ingress `NetworkPolicy` in `zarf` that omits worker node CIDRs silently drops pulls to `app=docker-registry:5000`.
- **Restricted NodePort range or port `31999` ACL:** Clusters running a narrowed `--service-node-port-range` (such as `30000-31000`) or port allowlists block `31999` and random injector NodePorts.

> **CRI-O 1.35+ caveat:** Zarf `v1.0.1` emits a bootstrap warning in [`src/pkg/packager/deploy_diagnostics.go`](https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/packager/deploy_diagnostics.go#L54-L75) when it detects CRI-O 1.35+, which may attempt HTTPS against Zarf's plain-HTTP injector (`http: server gave HTTP response to HTTPS client`, tracked in [Issue #5325](https://github.com/zarf-dev/zarf/issues/5325)). That is a runtime TLS policy issue; `--registry-mode=proxy` does not fix it on its own.

## Diagnose the blocked image pull step by step

Trace from the failing Pod down to the worker node's dataplane to separate network blocks from missing images, pull-secret drift, or CPU architecture mismatches.

```mermaid
flowchart TD
    S["Pod stuck in ImagePullBackOff"] --> P1["Step 1: Check Pod image, annotations, and zarf-state"]
    P1 --> C1{"Image points to 127.0.0.1:31999 or [::1]:31999?"}
    C1 -->|"No (still upstream URL)"| F1["Check zarf-agent webhook, namespace labels, and mutation policy"]
    C1 -->|"Yes"| P2["Step 2: Verify zarf-docker-registry Pod, Service, and Endpoints"]
    P2 --> C2{"Registry Pod Ready and Endpoints populated?"}
    C2 -->|"No"| F2["Fix registry Pod first (PVC, CrashLoopBackOff, or wrong arch)"]
    C2 -->|"Yes"| P3["Step 3: On failing node, curl 127.0.0.1:31999 vs NODE_IP:31999 vs POD_IP:5000"]
    P3 --> C3{"Which target fails?"}
    C3 -->|"Only 127.0.0.1:31999 fails"| F3["Localhost NodePort blocked (nftables, nodePortAddresses, route_localnet, IPv6, or socketLB)"]
    C3 -->|"127.0.0.1 and NODE_IP fail on remote nodes only"| F4["Inter-node overlay, host firewall, or zarf NetworkPolicy blocking cross-node traffic"]
    C3 -->|"All curls return 401 cleanly"| P4["Step 4: Test crictl pull and inspect private-registry secret and CRI TLS config"]
```

### Step 1: Verify `zarf-agent` mutation and `zarf-state`

Confirm that the Pod was mutated, check which node it landed on, and read the active registry mode from `zarf/zarf-state`:

```bash
kubectl -n monitoring get pod <failing-pod> \
  -o jsonpath='{.metadata.labels.zarf-agent}{"\n"}{.spec.nodeName}{"\n"}{.spec.imagePullSecrets[*].name}{"\n"}{range .spec.containers[*]}{.name}{": "}{.image}{"\n"}{end}'

kubectl -n zarf get secret zarf-state -o jsonpath='{.data.state}' | base64 -d \
  | jq '{ipFamily, registryInfo: {registryMode: .registryInfo.registryMode, address: .registryInfo.address, port: .registryInfo.port, mtlsStrategy: .registryInfo.mtlsStrategy}}'
```

If `zarf-agent` is `patched`, `imagePullSecrets` contains `private-registry`, and `zarf-state` shows `"registryMode": "nodeport"` with `"address": "127.0.0.1:31999"`, admission mutation is healthy. If `zarf init` itself stalled, run `kubectl -n zarf describe pod -l app=docker-registry` to check whether it failed to pull from `127.0.0.1:<injectorNodePort>`.

### Step 2: Check `zarf-docker-registry` health and node placement

Verify the registry Pod is Ready, has endpoints, and note which node hosts it:

```bash
kubectl -n zarf get pod -l app=docker-registry -o wide
kubectl -n zarf get svc zarf-docker-registry
kubectl -n zarf get endpointslice -l kubernetes.io/service-name=zarf-docker-registry
```

If `zarf-docker-registry` is in `CrashLoopBackOff` with `exec format error` on a mixed-architecture cluster, follow [Diagnose Zarf Registry CrashLoopBackOff on Mixed AMD64 and ARM64 Clusters](https://oneuptime.com/blog/post/2026-12-03-zarf-registry-crashloopbackoff-amd64-arm64/view). If Pods start cleanly on the same node as `zarf-docker-registry` and fail only on other worker nodes, the block is on cross-node traffic.

### Step 3: Run the three-hop node connectivity test

From the failing worker node, test loopback NodePort, primary node IP NodePort, and direct registry Pod IP in order:

```bash
# 1. Exact address kubelet and containerd dial
curl -sv --max-time 5 http://127.0.0.1:31999/v2/

# 2. Primary node IP (isolates localhost-only NodePort blocks)
curl -sv --max-time 5 http://<NODE_IP>:31999/v2/

# 3. Direct registry Pod IP (isolates NodePort DNAT from cross-node pod routing)
curl -sv --max-time 5 http://<REGISTRY_POD_IP>:5000/v2/
```

A reachable registry responds with HTTP `401 Unauthorized` and `Www-Authenticate: Basic realm="Registry Realm"`.

- **Only Test 1 fails (`connection refused`), Tests 2 and 3 return `401`:** Loopback NodePort access is disabled (`nftables`, `nodePortAddresses`, `route_localnet=0`, or Cilium without `socketLB`).
- **Tests 1 and 2 time out, Test 3 returns `401`:** Cross-node pod routing works, but NodePort DNAT or host port `31999` rules drop the packets.
- **All three time out on remote nodes only:** Inter-node overlay ports (VXLAN/Geneve), cloud security groups, or a `NetworkPolicy` in namespace `zarf` is blocking worker-to-registry traffic.

### Step 4: Inspect `kube-proxy`, CNI rules, `NetworkPolicy`, and `crictl`

Confirm the dataplane rule responsible on the failing node:

```bash
# Check kube-proxy mode and nodePortAddresses
kubectl -n kube-system get configmap kube-proxy -o yaml | grep -E "mode:|nodePortAddresses:"

# nftables vs iptables checks on the node
sudo nft list table ip kube-proxy 2>/dev/null | grep -E "31999|nodeport"
sysctl net.ipv4.conf.all.route_localnet
sudo iptables -t nat -S KUBE-NODEPORTS | grep 31999

# Cilium kube-proxy replacement and service map
kubectl -n kube-system exec ds/cilium -- cilium-dbg status --verbose | grep -E "KubeProxyReplacement|Host firewall|Socket LB"
kubectl -n kube-system exec ds/cilium -- cilium-dbg service list | grep 31999

# Restrictive NetworkPolicies in namespace zarf
kubectl -n zarf get networkpolicy
```

If you are planning an `iptables`-to-`nftables` migration, check the `kube-proxy` metric `iptables_localhost_nodeports_accepted_packets_total`; a non-zero counter confirms the cluster depends on localhost NodePorts.

If `curl http://127.0.0.1:31999/v2/` returns `401`, test an authenticated CRI pull directly to rule out stale secrets or CRI TLS policies:

```bash
PULL_USER=$(kubectl -n zarf get secret zarf-state -o jsonpath='{.data.state}' | base64 -d | jq -r '.registryInfo.pullUsername')
PULL_PASS=$(kubectl -n zarf get secret zarf-state -o jsonpath='{.data.state}' | base64 -d | jq -r '.registryInfo.pullPassword')

sudo crictl pull --creds "${PULL_USER}:${PULL_PASS}" \
  127.0.0.1:31999/otel/opentelemetry-collector-k8s:0.166.0-zarf-2501659613
```

## Symptom to cause to fix matrix

| Observed symptom | Likely root cause | Fastest verification | Recommended fix |
| --- | --- | --- | --- |
| `dial tcp 127.0.0.1:31999: connect: connection refused`, `<NODE_IP>:31999` returns `401` | `kube-proxy` `nftables`, restricted `nodePortAddresses`, `route_localnet=0`, or Cilium `socketLB` off | Check `kube-proxy` `ConfigMap` or `sysctl net.ipv4.conf.all.route_localnet` | Use `--registry-mode=proxy` or an external registry |
| `dial tcp 127.0.0.1:31999: i/o timeout` only on nodes not hosting `zarf-docker-registry` | Blocked inter-node CNI overlay/firewall or default-deny `NetworkPolicy` in `zarf` | Compare `curl` from registry node vs remote node; check `kubectl -n zarf get networkpolicy` | Open CNI overlay ports and `zarf` ingress to TCP `5000`, or use an external registry |
| `dial tcp [::1]:31999: connect: connection refused` on IPv6-only cluster | Linux IPv6 cannot DNAT loopback NodePorts | Confirm `ipFamily: ipv6` in `zarf-state` | Use `--registry-mode=proxy` (auto-enables `hostNetwork: true`) or external registry |
| `zarf init` hangs at `zarf-seed-registry` pulling `127.0.0.1:<port>/library/registry:3.1.1` | NodePort loopback blocked during bootstrap or random injector port blocked | `kubectl -n zarf describe pod -l app=docker-registry` | Use `--registry-mode=proxy --injector-image=<pause>`, pin `--injector-port`, or use `--registry-url` |
| `http: server gave HTTP response to HTTPS client` on `127.0.0.1:<port>` | CRI-O 1.35+ HTTPS policy on localhost ([Issue #5325](https://github.com/zarf-dev/zarf/issues/5325)) | Check node `ContainerRuntimeVersion` and Zarf bootstrap warning | Configure node `registries.conf` or use an external TLS registry |
| `connection refused` on `:31999` or `401 Unauthorized` after switching registry mode | Un-restarted Pods still hold old `127.0.0.1:31999` image spec, or a non-Zarf-managed namespace holds a stale `private-registry` secret | Compare Pod `spec.containers[].image` and `private-registry` `.dockerconfigjson` against `zarf-state` | Rollout-restart workloads so `zarf-agent` re-mutates to the new address, and refresh any manually managed pull secrets |

## Fix 1: Switch to Zarf registry proxy mode (Alpha)

Zarf `v1.0.1` includes **proxy mode** (`--registry-mode=proxy`) with the `registry-proxy` feature gate enabled by default ([`src/pkg/feature/feature.go`](https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/feature/feature.go#L234-L240)).

```mermaid
flowchart LR
    subgraph NP["Default NodePort Mode (v1.0.1)"]
        N1["kubelet on Worker Node"] -->|"HTTP 127.0.0.1:31999"| N2["NodePort Service (31999)"]
        N2 -->|"Unencrypted cross-node HTTP"| N3["zarf-docker-registry :5000"]
    end

    subgraph PX["Proxy Mode (--registry-mode=proxy)"]
        P1["kubelet on Worker Node"] -->|"Local HTTP 127.0.0.1:5000 (hostPort or hostNetwork)"| P2["zarf-registry-proxy DaemonSet (socat)"]
        P2 -->|"mTLS (zarf-registry-client-tls)"| P3["ClusterIP Service zarf-docker-registry:5000"]
        P3 -->|"HTTPS :5000"| P4["zarf-docker-registry Pod (zarf-registry-server-tls)"]
    end
```

Rendering the `v1.0.1` `docker-registry` chart offline with `proxy.enabled=true` and `mtls.enabled=true` confirms how it removes the NodePort dependency ([`packages/init/v1alpha1/zarf-registry/chart/templates/`](https://github.com/zarf-dev/zarf/tree/v1.0.1/packages/init/v1alpha1/zarf-registry/chart/templates)):

- `Service/zarf-docker-registry` switches from `type: NodePort` (`31999`) to `type: ClusterIP` (`5000`).
- Zarf generates `zarf-registry-server-tls` and `zarf-registry-client-tls` Secrets in `zarf` and serves the registry over mTLS.
- A `zarf-registry-proxy` DaemonSet (`alpine/socat:1.8.0.3`, `priorityClassName: system-node-critical`) exposes port `5000` (`ZarfRegistryHostPort`) on loopback via `hostPort` + `hostIP: "127.0.0.1"` (or via `hostNetwork: true`, binding `[::1]` on IPv6-only clusters) and tunnels over mTLS (`OPENSSL:zarf-docker-registry:5000,...,verify=1`) to the `ClusterIP` Service.
- A long-lived `zarf-injector` DaemonSet listens on port `5001` (`ZarfInjectorDefaultHostPort`) so newly joined nodes can bootstrap `alpine/socat` and `registry:3.1.1` locally.

### Run `zarf init` in proxy mode

First-time proxy initialization (and switching from `nodeport` to `proxy`) requires `--injector-image`. Omitting it fails immediately (verified offline with `zarf` `v1.0.1`):

```text
ERR --injector-image is required for proxy registry mode when no previous proxy injector image is saved in cluster state
```

Locate a `pause` image already cached on every node (kubelet reports only the 50 largest images in node status, so check your distro docs if this returns empty):

```bash
zarf tools kubectl get node <node-name> -o yaml \
  | zarf tools yq -r '.status.images[].names[] | select(contains("pause"))'
```

Then run `zarf init` in proxy mode:

```bash
zarf init ./zarf-init-amd64-v1.0.1.tar.zst \
  --registry-mode=proxy \
  --injector-image=registry.k8s.io/pause:3.10 \
  --confirm
```

On IPv4 clusters where the CNI disables `hostPort`, blocks localhost NAT, or rejects loopback `hostIP` bindings (such as OpenShift OVN-Kubernetes, or Cilium kube-proxy replacement where binding `hostPort` to loopback `hostIP` `127.0.0.1` is unsupported), enable `hostNetwork: true` via `v1beta1` values. On IPv6-only clusters, Zarf enables `hostNetwork: true` and `dnsPolicy: ClusterFirstWithHostNet` automatically ([`_helpers.tpl`](https://github.com/zarf-dev/zarf/blob/v1.0.1/packages/init/v1alpha1/zarf-registry/chart/templates/_helpers.tpl#L96-L102)):

```yaml
# init-proxy-values.yaml (v1beta1 init package, Zarf v1.0.1)
registry:
  proxy:
    hostNetwork: true
    tolerations:
      - operator: Exists
```

```bash
zarf init ./zarf-init-amd64-v1.0.1.tar.zst \
  --registry-mode=proxy \
  --injector-image=registry.k8s.io/pause:3.10 \
  --values init-proxy-values.yaml \
  --confirm
```

### Switching an existing cluster from NodePort to proxy mode

Re-running `zarf init --registry-mode=proxy --injector-image=<pause-image>` on an existing NodePort cluster updates `zarf-state` to `127.0.0.1:5000` and runs `UpdateZarfManagedImageSecrets` ([`src/pkg/packager/deploy.go`](https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/packager/deploy.go#L633-L637)) to refresh `private-registry` pull secrets across all Zarf-managed namespaces (fixing [Issue #5396](https://github.com/zarf-dev/zarf/issues/5396)). Already-created Pods keep `127.0.0.1:31999/...` in their spec until recreated, so restart workloads so `zarf-agent` re-mutates them to `127.0.0.1:5000/...`:

```bash
kubectl -n monitoring rollout restart deployment,statefulset,daemonset
```

Before choosing proxy mode for production, account for four tradeoffs: it is still Alpha in `v1.0.1`; both DaemonSets ignore `registry.nodeSelector` (breaking mixed AMD64/ARM64 clusters); it needs a Pod Security admission exemption for `hostPort` or `hostNetwork` in namespace `zarf`; and it retains ~32 MiB of `zarf-payload-*` ConfigMaps plus two `system-node-critical` pods per node (100m CPU / 256Mi memory request each), requiring `--injector-image` to stay cached on every new or upgraded node.

## Fix 2: Keep NodePort mode with custom ports or network rules

If your cluster runs `iptables` or Cilium with `socketLB` and the block is only a port ACL or firewall gap, you can keep NodePort mode:

- **Pin custom NodePorts:** In Zarf `v1.0.1`, `--registry-port` replaces legacy `--nodeport`, and `--injector-port` pins the temporary bootstrap NodePort inside your allowed range:

```bash
zarf init ./zarf-init-amd64-v1.0.1.tar.zst \
  --registry-mode=nodeport \
  --registry-port=30333 \
  --injector-port=30334 \
  --confirm
```

- **Open required firewall and `NetworkPolicy` paths:** Permit inter-node CNI overlay ports (for example UDP `8472` for VXLAN or UDP `6081` for Geneve) between all nodes, and if namespace `zarf` uses default-deny ingress, allow TCP `5000` to `app: docker-registry` from worker node CIDRs.
- **Last-resort `nftables` override:** Kubernetes 1.37+ offers an alpha `KubeProxyNFTablesLocalhostNodePorts` feature gate with `--nodeport-addresses=primary,localhost` ([Kubernetes Virtual IPs](https://kubernetes.io/docs/reference/networking/virtual-ips/)). Switching Zarf to proxy mode or an external registry is usually safer than enabling an alpha `kube-proxy` gate.

## Fix 3: Use an external private registry (recommended for production)

Pointing Zarf at an external private registry (such as Harbor or Distribution over internal DNS and trusted TLS) removes localhost NodePort routing, `hostPort`/`hostNetwork` DaemonSets, and the single-node `ReadWriteOnce` registry bottleneck.

For a fresh cluster, passing `--registry-url` automatically selects `--registry-mode=external` and skips `zarf-injector`, `zarf-seed-registry`, and `zarf-registry` ([`src/pkg/packager/deploy.go`](https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/packager/deploy.go#L579-L584)):

```bash
zarf init ./zarf-init-amd64-v1.0.1.tar.zst \
  --registry-mode=external \
  --registry-url=registry.internal.example \
  --registry-push-username=zarf-push \
  --registry-push-password="${REGISTRY_PUSH_PASS}" \
  --registry-pull-username=zarf-pull \
  --registry-pull-password="${REGISTRY_PULL_PASS}" \
  --confirm
```

On an already-initialized cluster, [`zarf tools update-creds registry`](https://github.com/zarf-dev/zarf/blob/v1.0.1/src/cmd/zarf_tools.go#L318-L462) migrates `zarf-state` and `private-registry` pull secrets across namespaces without wiping the cluster:

```bash
zarf tools update-creds registry \
  --registry-url=registry.internal.example \
  --registry-push-username=zarf-push \
  --registry-push-password="${REGISTRY_PUSH_PASS}" \
  --registry-pull-username=zarf-pull \
  --registry-pull-password="${REGISTRY_PULL_PASS}" \
  --confirm
```

Redeploy your Zarf packages so images are pushed to `registry.internal.example`, then rollout-restart workloads so `zarf-agent` mutates Pods to the new host.

## Zarf v1.0.1 registry mode comparison and v1beta1 vs v1alpha1 mapping

| Criterion | NodePort mode (`default`) | Proxy mode (`--registry-mode=proxy`) | External registry (`--registry-mode=external`) |
| --- | --- | --- | --- |
| Default registry address | `127.0.0.1:31999` | `127.0.0.1:5000` (or `[::1]:5000`) | `registry.internal.example` |
| Works with `kube-proxy` `nftables` | No (without alpha kube-proxy gate) | Yes | Yes |
| Works on IPv6-only clusters | No | Yes (auto `hostNetwork: true`) | Yes |
| Cross-node pull encryption | Plain HTTP | mTLS (`zarf-registry-*-tls`) | TLS (your internal CA) |
| Pod Security exemption | None | Required (`hostPort` or `hostNetwork`) | None |
| Mixed-arch node safety | Needs `registry.nodeSelector` | DaemonSets omit `nodeSelector` | Full multi-arch support |

When updating scripts from legacy `v1alpha1` init tarballs to Zarf `v1.0.1`'s default `v1beta1` OCI init package ([`MIGRATION.md`](https://github.com/zarf-dev/zarf/blob/v1.0.1/packages/init/v1beta1/MIGRATION.md)), use these exact flags and values:

| Setting | Zarf `v1.0.1` CLI flag or `v1beta1` value | Legacy `v1alpha1` equivalent |
| --- | --- | --- |
| Registry mode | `--registry-mode` (`nodeport`, `proxy`, or `external`) | Same CLI flag |
| Internal registry port | `--registry-port=<port>` | Legacy `--nodeport` (replaced in `v1.0.1`) |
| Injector port | `--injector-port=<port>` | Same CLI flag |
| Proxy injector image | `--injector-image=<image>` | Same CLI flag |
| Force `hostNetwork` on proxy | `--set-values registry.proxy.hostNetwork=true` | `--set-variables HOST_NETWORK_PROXY=true` |
| Proxy DaemonSet tolerations | `registry.proxy.tolerations` (YAML list via `--values`) | `--set-variables PROXY_TOLERATIONS=...` |

## Verify the fix on the cluster

Confirm pull health on a worker node that does **not** host `zarf-docker-registry`:

```bash
kubectl -n zarf get secret zarf-state -o jsonpath='{.data.state}' | base64 -d \
  | jq '{ipFamily, registryInfo: {registryMode: .registryInfo.registryMode, address: .registryInfo.address, port: .registryInfo.port, mtlsStrategy: .registryInfo.mtlsStrategy}}'
kubectl -n zarf get svc zarf-docker-registry
kubectl -n zarf get daemonset zarf-registry-proxy zarf-injector
kubectl -n monitoring get pods -o 'custom-columns=NAME:.metadata.name,NODE:.spec.nodeName,STATUS:.status.phase,IMAGE:.spec.containers[0].image'
```

Expected output after switching to proxy mode:

```text
NAME                              NODE        STATUS    IMAGE
otel-collector-6d7f9c4b8f-k9p2v   worker-02   Running   127.0.0.1:5000/otel/opentelemetry-collector-k8s:0.166.0-zarf-2501659613
```

## Connecting this to air-gapped OneUptime and observability stacks

Observability workloads trigger blocked-NodePort failures immediately because they span multiple worker nodes. A [Zarf-packaged monitoring Helm release](https://oneuptime.com/blog/post/2026-12-03-package-monitoring-helm-release-with-zarf/view) deploying OpenTelemetry Collector and `kube-state-metrics` schedules collectors across worker pools, and self-hosting [OneUptime in an air-gapped Kubernetes cluster](https://oneuptime.com/docs/en/installation/air-gapped) distributes the platform services, probes, PostgreSQL, ClickHouse, and Valkey across nodes.

Validate image pulls on a multi-node staging cluster matching your target `kube-proxy` backend (`iptables` vs `nftables`), CNI, and firewall policy before moving artifacts across the air gap. For small single-architecture sites without external registry infrastructure, Zarf `v1.0.1` proxy mode removes the localhost NodePort dependency while adding cross-node mTLS. For production air-gapped OneUptime clusters spanning multiple nodes or CPU architectures, pair Zarf with an external private registry (`--registry-mode=external`) so kubelet pulls use standard internal DNS and HTTPS.
