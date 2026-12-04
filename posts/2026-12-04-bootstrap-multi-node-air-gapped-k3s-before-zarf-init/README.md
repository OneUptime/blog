# How to Bootstrap Multi-Node Air-Gapped K3s Before Initializing Zarf

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, k3s, Zarf, Air-Gapped, High Availability

Description: Bootstrap a 3-server HA air-gapped K3s cluster with embedded etcd and worker nodes before running zarf init, covering staging, ports, readiness checks, and registry modes.

Running `zarf init --components=k3s --confirm` on a single bare-metal Linux machine works smoothly, which makes it tempting to try the same approach when building a multi-node air-gapped cluster. As soon as you add a second control-plane server or worker node, that shortcut breaks down: Zarf's optional `k3s` component only writes files to the local host, boots a single-server SQLite cluster pinned to an older K3s release, writes `/root/.kube/config` against `127.0.0.1:6443`, and has no built-in mechanism to SSH into other hosts or form an embedded etcd quorum.

In [Zarf Discussion #4761](https://github.com/zarf-dev/zarf/discussions/4761), Zarf maintainers confirmed that `zarf package deploy` has no awareness of remote filesystems and recommended bootstrapping multi-node K3s clusters first (imperatively or with tooling such as Ansible), then running `zarf init` **without** the `k3s` component against the ready cluster. Once `zarf-agent` and the registry are running, newly joined worker nodes participate in image mutation and pulls automatically, subject to your CNI and `kube-proxy` network configuration.

> **Verification scope:** All Zarf `v1.0.1` component templates, Helm charts, workflows, and Go source references (`packages/init/v1beta1/zarf.tpl.yaml`, `packages/init/v1beta1/k3s/`, `packages/init/v1beta1/registry/registry-values.yaml`, `packages/init/v1beta1/registry/values.schema.json`, `packages/init/v1beta1/template-values.yaml`, `packages/init/v1alpha1/zarf-agent/chart/templates/webhook.yaml`, `packages/init/v1alpha1/zarf-registry/chart/templates/`, `.github/workflows/publish-v1beta1-init-package.yml`, `src/cmd/initialize.go`, `src/pkg/cluster/cluster.go`, `src/pkg/cluster/injector.go`, `src/pkg/packager/deploy.go`, and `src/pkg/state/state.go`), K3s `v1.36.7+k3s1` release assets and source (`sha256sum-amd64.txt`, `sha256sum-arm64.txt`, `k3s-images.txt`, `manifests/local-storage.yaml`, `pkg/daemons/agent/agent_linux.go`, `pkg/daemons/config/types.go`, `pkg/cluster/bootstrap.go`, `pkg/util/labels.go`, `pkg/cli/cmds/server.go`, and `pkg/cli/cmds/agent.go`), `get.k3s.io` script flags, and official K3s and Zarf docs were verified directly against pinned upstream files. Keyless signature verification for `oci://ghcr.io/zarf-dev/packages/v1beta1/init:v1.0.1` was tested live with the `zarf v1.0.1` CLI, `init-values.yaml` was validated against Zarf `v1.0.1`'s `values.schema.json`, and all YAML, JSON, and shell snippets were syntax-checked offline. Live multi-node K3s installation, `kubectl`, and `zarf init` commands were not executed against a live cluster in this environment. Zarf `v1.1.0` keeps the same `v1beta1` init package layout and `k3s` appliance component.

## Why Zarf's built-in `k3s` component does not fit multi-node HA

In Zarf `v1.0.1`'s default `v1beta1` init package ([`packages/init/v1beta1/zarf.tpl.yaml`](https://github.com/zarf-dev/zarf/blob/v1.0.1/packages/init/v1beta1/zarf.tpl.yaml)), `k3s` is an `optional: true` component alongside `git-server`. The core cluster components are `zarf-injector`, `zarf-seed-registry`, `zarf-registry`, and `zarf-agent`.

Inspecting [`packages/init/v1beta1/k3s/amd64.tpl.yaml`](https://github.com/zarf-dev/zarf/blob/v1.0.1/packages/init/v1beta1/k3s/amd64.tpl.yaml), [`common.tpl.yaml`](https://github.com/zarf-dev/zarf/blob/v1.0.1/packages/init/v1beta1/k3s/common.tpl.yaml), [`k3s.service`](https://github.com/zarf-dev/zarf/blob/v1.0.1/packages/init/v1beta1/k3s/k3s.service), and [`k3s-values.yaml`](https://github.com/zarf-dev/zarf/blob/v1.0.1/packages/init/v1beta1/k3s/k3s-values.yaml) shows why the component is explicitly labeled `Install K3s for appliance mode; requires root on Linux`:

- **Local single-server unit file:** `k3s.service` runs `ExecStart=/usr/sbin/k3s server --write-kubeconfig-mode=700 --write-kubeconfig /root/.kube/config {{ .Values.k3s.args }}` with default `k3s.args: --disable traefik`. It never passes `--cluster-init` or `--tls-san` by default, starts embedded SQLite rather than etcd, and cannot create `k3s-agent` services on remote hosts.
- **Pinned older binary in a non-standard path:** Zarf `v1.0.1` bundles K3s `v1.34.3+k3s1` into `/usr/sbin/k3s` instead of upstream `get.k3s.io`'s default `/usr/local/bin/k3s`, and its `onDeploy` hook enforces a single host architecture (`uname -m`) and runs `systemctl disable firewalld --now` on `/etc/redhat-release` hosts.
- **Coupled cluster lifecycle:** When `k3s` is deployed, [`src/pkg/packager/deploy.go`](https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/packager/deploy.go#L545-L557) passes `ApplianceMode: true` to `InitState`, which persists `"zarfAppliance": true` in `zarf/zarf-state` ([`src/pkg/state/state.go`](https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/state/state.go#L164-L166)), and `onRemove` runs `/opt/zarf/zarf-clean-k3s.sh`. You do not want an init package removal or re-architecture to own your production control plane.

While maintainers noted in [Discussion #4761](https://github.com/zarf-dev/zarf/discussions/4761) that teams can wrap a K3s-only Zarf package and run it imperatively node by node through Ansible, bootstrapping K3s directly with official air-gap artifacts and `/etc/rancher/k3s/config.yaml` keeps your Kubernetes upgrades, etcd lifecycle, and firewall posture clean and independent from Zarf.

| Dimension | Zarf built-in `k3s` component (`v1.0.1`) | Pre-bootstrapped K3s + `zarf init` (recommended) |
| --- | --- | --- |
| Intended topology | Single-node Linux appliance | Multi-node HA (3+ servers, 2+ worker agents) |
| Default datastore | Embedded SQLite | Embedded etcd (`cluster-init: true`) or external DB |
| K3s version control | Pinned by Zarf release (`v1.34.3+k3s1`) | Operator-controlled (for example `v1.36.7+k3s1`) |
| Binary path | `/usr/sbin/k3s` | `/usr/local/bin/k3s` (upstream `get.k3s.io` default) |
| Host firewall handling | Runs `systemctl disable firewalld --now` on RHEL | Controlled host firewall rules per node role |
| API endpoint in kubeconfig | `127.0.0.1:6443` in `/root/.kube/config` | HA VIP or DNS SAN (for example `k3s-api.internal.example:6443`) |
| Mixed AMD64/ARM64 nodes | Fails `uname -m` check against single-arch init tarball | Each node loads its own matching K3s binary and tarball |
| `zarf-state` `zarfAppliance` | `true` (ties K3s cleanup to init package) | `false` (Zarf treats cluster as existing infrastructure) |

## Reference topology and air-gap staging architecture

Throughout this walkthrough, we bootstrap a five-node air-gapped K3s cluster behind a fixed TCP load balancer / VIP before running `zarf init` from an air-gapped bastion host:

- **Fixed API VIP / Load Balancer:** `10.20.0.10` (`k3s-api.internal.example:6443`, backed by HAProxy + Keepalived or Kube-VIP forwarding TCP `6443` to the three servers per the [K3s cluster load balancer guide](https://docs.k3s.io/datastore/cluster-loadbalancer))
- **3 HA K3s server nodes (embedded etcd quorum of 2):** `k3s-srv-01` (`10.20.0.11`), `k3s-srv-02` (`10.20.0.12`), `k3s-srv-03` (`10.20.0.13`)
- **2 K3s worker agent nodes:** `k3s-wrk-01` (`10.20.0.21`), `k3s-wrk-02` (`10.20.0.22`)
- **Air-gapped bastion host:** `ops-01` (`10.20.0.5`) running `kubectl` and `zarf` `v1.0.1`

```mermaid
flowchart LR
    subgraph Connected["Connected Staging Host"]
        K3S_DL["K3s v1.36.7+k3s1 binary, airgap tarball, install.sh, sha256sum"]
        ZARF_DL["zarf v1.0.1 binary + zarf-init-amd64-v1.0.1.tar.zst"]
        VERIFY["Verify SHA-256 checksums + Sigstore signature"]
        K3S_DL --> VERIFY
        ZARF_DL --> VERIFY
    end

    VERIFY -->|"Offline media transfer"| OPS["Air-Gapped Bastion (ops-01: 10.20.0.5)"]

    subgraph AirGap["Air-Gapped Cluster Network"]
        LB["API VIP / Load Balancer (10.20.0.10:6443)"]
        subgraph ControlPlane["3 HA K3s Servers (Embedded etcd)"]
            S1["k3s-srv-01 (10.20.0.11)"]
            S2["k3s-srv-02 (10.20.0.12)"]
            S3["k3s-srv-03 (10.20.0.13)"]
            S1 <-->|"TCP 2379-2380"| S2
            S2 <-->|"TCP 2379-2380"| S3
            S1 <-->|"TCP 2379-2380"| S3
        end
        subgraph Workers["K3s Worker Agents"]
            W1["k3s-wrk-01 (10.20.0.21)"]
            W2["k3s-wrk-02 (10.20.0.22)"]
            W1 <-->|"UDP 8472 VXLAN"| W2
        end
        LB --> S1
        LB --> S2
        LB --> S3
        W1 -->|"TCP 6443"| LB
        W2 -->|"TCP 6443"| LB
    end

    OPS -->|"1. Stage K3s binaries + airgap tarballs"| ControlPlane
    OPS -->|"1. Stage K3s binaries + airgap tarballs"| Workers
    OPS -->|"2. Readiness gates + zarf init (no k3s component)"| LB
```

Why three servers instead of two? Per the [K3s HA embedded etcd documentation](https://docs.k3s.io/datastore/ha-embedded), etcd requires an odd number of server nodes with quorum `(n/2) + 1`. A two-server cluster needs two healthy nodes for quorum and actually has worse fault tolerance than a single server, whereas three servers survive one server failure without losing writes.

## Step 1: Stage and verify artifacts on the connected host

On an internet-connected staging workstation, download and verify the exact K3s release artifacts (using `v1.36.7+k3s1` as a concrete release), the official `get.k3s.io` installer script, the `zarf` `v1.0.1` CLI binary, and the matching `v1beta1` init package.

```bash
#!/usr/bin/env bash
set -euo pipefail

K3S_VERSION="v1.36.7+k3s1"
K3S_URL_VERSION="v1.36.7%2Bk3s1"
ZARF_VERSION="v1.0.1"
ARCH="amd64"
STAGE_DIR="./airgap-bundle"

mkdir -p "${STAGE_DIR}/k3s" "${STAGE_DIR}/zarf"

# 1. K3s binary, air-gap image tarball (.tar.zst), image list, checksums, and install script
curl -fsSL -o "${STAGE_DIR}/k3s/k3s" \
  "https://github.com/k3s-io/k3s/releases/download/${K3S_URL_VERSION}/k3s"
curl -fsSL -o "${STAGE_DIR}/k3s/k3s-airgap-images-${ARCH}.tar.zst" \
  "https://github.com/k3s-io/k3s/releases/download/${K3S_URL_VERSION}/k3s-airgap-images-${ARCH}.tar.zst"
curl -fsSL -o "${STAGE_DIR}/k3s/k3s-images.txt" \
  "https://github.com/k3s-io/k3s/releases/download/${K3S_URL_VERSION}/k3s-images.txt"
curl -fsSL -o "${STAGE_DIR}/k3s/sha256sum-${ARCH}.txt" \
  "https://github.com/k3s-io/k3s/releases/download/${K3S_URL_VERSION}/sha256sum-${ARCH}.txt"
curl -fsSL -o "${STAGE_DIR}/k3s/install.sh" "https://get.k3s.io"
chmod +x "${STAGE_DIR}/k3s/k3s" "${STAGE_DIR}/k3s/install.sh"

# Verify K3s downloads against the official release SHA-256 manifest
(
  cd "${STAGE_DIR}/k3s"
  sha256sum --ignore-missing -c "sha256sum-${ARCH}.txt"
)

# 2. Zarf v1.0.1 Linux binary and checksums
curl -fsSL -o "${STAGE_DIR}/zarf/zarf_${ZARF_VERSION}_Linux_${ARCH}" \
  "https://github.com/zarf-dev/zarf/releases/download/${ZARF_VERSION}/zarf_${ZARF_VERSION}_Linux_${ARCH}"
curl -fsSL -o "${STAGE_DIR}/zarf/checksums.txt" \
  "https://github.com/zarf-dev/zarf/releases/download/${ZARF_VERSION}/checksums.txt"
chmod +x "${STAGE_DIR}/zarf/zarf_${ZARF_VERSION}_Linux_${ARCH}"

(
  cd "${STAGE_DIR}/zarf"
  sha256sum --ignore-missing -c checksums.txt
)

# 3. Download the official v1beta1 init package matching the Zarf CLI version
"${STAGE_DIR}/zarf/zarf_${ZARF_VERSION}_Linux_${ARCH}" tools download-init \
  -a "${ARCH}" \
  -o "${STAGE_DIR}/zarf"

# Verify keyless Sigstore signature on the v1beta1 init package while online
# (v1beta1 init packages are signed by publish-v1beta1-init-package.yml; legacy v1alpha1 uses release.yml)
"${STAGE_DIR}/zarf/zarf_${ZARF_VERSION}_Linux_${ARCH}" package verify \
  "${STAGE_DIR}/zarf/zarf-init-${ARCH}-${ZARF_VERSION}.tar.zst" \
  --certificate-identity "https://github.com/zarf-dev/zarf/.github/workflows/publish-v1beta1-init-package.yml@refs/tags/${ZARF_VERSION}" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com"
```

Keep three staging details in mind before crossing the air gap:

1. **Inspect `k3s-images.txt` so you know the exact bundled pause image.** In K3s `v1.36.7+k3s1`, `k3s-images.txt` contains eight system images:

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

Notice the pause image is `docker.io/rancher/mirrored-pause:3.10.2`, **not** `registry.k8s.io/pause:3.10`. If you initialize Zarf in proxy mode or pass `--injector-image` on a tainted control plane, you must pass K3s's actual cached pause image or the injector pod will stall in `ImagePullBackOff`.
2. **Stage ARM64 files separately for ARM64 or mixed-architecture nodes.** On ARM64 hosts, download `k3s-arm64` (rename to `/usr/local/bin/k3s` on the node), `k3s-airgap-images-arm64.tar.zst`, and `sha256sum-arm64.txt`. If your cluster mixes AMD64 and ARM64 nodes, review [Diagnose Zarf Registry CrashLoopBackOff on Mixed AMD64 and ARM64 Clusters](https://oneuptime.com/blog/post/2026-12-03-zarf-registry-crashloopbackoff-amd64-arm64/view) before running `zarf init`.
3. **Stage `k3s-selinux` on SELinux-enforcing RHEL-family hosts.** Per the [K3s air-gap installation docs](https://docs.k3s.io/installation/airgap), air-gapped RHEL, Rocky, or AlmaLinux nodes with SELinux enabled need the `k3s-selinux` RPM installed ahead of time along with OS packages `container-selinux`, `policycoreutils`, and `selinux-policy`.

## Step 2: Verify network, port, firewall, and storage prerequisites

Most multi-node K3s plus Zarf failures happen because a required port, host route, `kube-proxy` setting, or StorageClass was assumed rather than verified.

### Required ports across K3s and Zarf

| Protocol | Port | Source | Destination | Purpose and conflict notes |
| --- | --- | --- | --- | --- |
| TCP | `6443` | Bastion, LB, Servers, Agents | K3s Servers (`10.20.0.11-13`) | K3s supervisor and Kubernetes API Server |
| TCP | `2379-2380` | K3s Servers | K3s Servers | Embedded etcd client and peer Raft quorum |
| UDP | `8472` | All K3s nodes | All K3s nodes | Flannel VXLAN overlay (default); never expose outside cluster subnet |
| UDP | `51820` / `51821` | All K3s nodes | All K3s nodes | Required only if using `--flannel-backend=wireguard-native` (IPv4 / IPv6) |
| TCP | `10250` | All K3s nodes | All K3s nodes | Kubelet metrics and API (`metrics-server`) |
| TCP | `31999` + temporary injector NodePort | Worker loopback (`127.0.0.1`) via kube-proxy | `zarf-docker-registry` (`:5000`) / `zarf-injector` (`:5000`) | Default Zarf NodePort registry mode (`ZarfInClusterContainerRegistryNodePort`; injector picks an ephemeral `30000-32767` NodePort unless `--injector-port` is set) |
| TCP | `5000` | Worker loopback (`127.0.0.1:5000`) | `zarf-registry-proxy` -> `zarf-docker-registry:5000` | Zarf `--registry-mode=proxy` (`ZarfRegistryHostPort`) |
| TCP | `5001` | Localhost / All nodes | All nodes | **Collision warning:** Zarf proxy mode's default `zarf-injector` (`ZarfInjectorDefaultHostPort = 5001`) collides with K3s's optional Spegel mirror (`--embedded-registry`, TCP `5001`) |

Watch that TCP `5001` overlap carefully. K3s's [embedded distributed registry mirror (Spegel)](https://docs.k3s.io/installation/registry-mirror) is disabled by default, but if you enable `embedded-registry: true`, every node binds TCP `5001` for peer-to-peer image metadata. Meanwhile, Zarf `v1.0.1` defines `ZarfInjectorDefaultHostPort = 5001` in [`src/pkg/state/state.go`](https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/state/state.go#L132-L134) for `--registry-mode=proxy`. If you run both, pass `--injector-port=5002` to `zarf init`.

### Host firewall, default route, `kube-proxy`, and StorageClass checks

Before running `install.sh` on any node, confirm four host-level details:

- **Host firewalls (`firewalld` / `ufw`):** Per the [K3s installation requirements](https://docs.k3s.io/installation/requirements), either disable the host firewall or explicitly allow the cluster CIDRs and node-to-node ports:

```bash
# Example for firewalld on K3s server nodes (omit 2379-2380 and 6443 on pure worker agents)
sudo firewall-cmd --permanent --add-port=6443/tcp
sudo firewall-cmd --permanent --add-port=2379-2380/tcp
sudo firewall-cmd --permanent --add-port=8472/udp
sudo firewall-cmd --permanent --add-port=10250/tcp
sudo firewall-cmd --permanent --zone=trusted --add-source=10.42.0.0/16
sudo firewall-cmd --permanent --zone=trusted --add-source=10.43.0.0/16
sudo firewall-cmd --reload
```

```bash
# Equivalent ufw rules on Ubuntu/Debian server nodes
sudo ufw allow 6443/tcp
sudo ufw allow 2379:2380/tcp
sudo ufw allow 8472/udp
sudo ufw allow 10250/tcp
sudo ufw allow from 10.42.0.0/16 to any
sudo ufw allow from 10.43.0.0/16 to any
```

- **Default route on isolated VLANs:** If an air-gapped node has no default gateway at all, K3s cannot auto-detect its primary IP and `kube-proxy` ClusterIP routing breaks. The [K3s air-gap guide](https://docs.k3s.io/installation/airgap) recommends adding a black-hole dummy route (persist it via `systemd-networkd` or NetworkManager across reboots):

```bash
sudo ip link add dummy0 type dummy
sudo ip link set dummy0 up
sudo ip addr add 203.0.113.254/31 dev dummy0
sudo ip route add default via 203.0.113.255 dev dummy0 metric 1000
```

- **Unique hostnames and SSD storage:** Every node must have a unique RFC1123 hostname (otherwise set `--node-name` or `--with-node-id`). Run embedded etcd on SSD-backed disks on all three server nodes; SD cards and slow eMMC storage cause Raft leader elections and API timeouts.
- **`kube-proxy` mode and `StorageClass`:** In K3s `v1.36.7+k3s1` ([`pkg/daemons/agent/agent_linux.go`](https://github.com/k3s-io/k3s/blob/v1.36.7%2Bk3s1/pkg/daemons/agent/agent_linux.go#L35-L48)), K3s explicitly sets `"proxy-mode": "iptables"` by default, which allows Zarf's default `127.0.0.1:31999` NodePort mode on IPv4 as long as `net.ipv4.conf.all.route_localnet` is not forced to `0`. If you switch K3s to `--kube-proxy-arg=proxy-mode=nftables`, run IPv6-only, or replace Flannel with a CNI that blocks localhost NodePorts, plan to initialize Zarf with `--registry-mode=proxy` or `--registry-mode=external` (see [Diagnose Zarf Image Pulls When NodePort Registry Access Is Blocked](https://oneuptime.com/blog/post/2026-12-03-diagnose-zarf-image-pulls-blocked-nodeport/view)).
- **`local-path` StorageClass behavior:** K3s's built-in [`manifests/local-storage.yaml`](https://github.com/k3s-io/k3s/blob/v1.36.7%2Bk3s1/manifests/local-storage.yaml) creates default `StorageClass/local-path` (`rancher.io/local-path`, `volumeBindingMode: WaitForFirstConsumer`, provisioning host-local `ReadWriteOnce` volumes). Do **not** add `local-storage` to `disable:` in K3s unless you deploy another default `StorageClass` (such as Longhorn or Rook-Ceph) before `zarf init` or pass `--registry-mode=external`; otherwise `zarf-docker-registry`'s default 20Gi PVC ([`registry-values.yaml`](https://github.com/zarf-dev/zarf/blob/v1.0.1/packages/init/v1beta1/registry/registry-values.yaml)) stays `Pending`.

## Step 3: Bootstrap the 3-server HA K3s cluster and worker nodes

The sequence below coordinates offline node staging, sequential embedded-etcd server startup, worker agent registration through the HA VIP, and Zarf initialization after the cluster passes readiness gates.

```mermaid
sequenceDiagram
    participant Ops as Bastion (ops-01)
    participant S1 as k3s-srv-01 (10.20.0.11)
    participant S23 as k3s-srv-02 & 03
    participant W as k3s-wrk-01 & 02
    participant VIP as API VIP (10.20.0.10:6443)

    Ops->>S1: Copy k3s binary, airgap .tar.zst, install.sh, config.yaml (cluster-init: true)
    Ops->>S23: Copy k3s binary, airgap .tar.zst, install.sh, config.yaml (server: S1)
    Ops->>W: Copy k3s binary, airgap .tar.zst, install.sh, config.yaml (server: VIP)

    Ops->>S1: INSTALL_K3S_SKIP_DOWNLOAD=true INSTALL_K3S_EXEC="server" ./install.sh
    S1-->>Ops: Single-member etcd ready + k3s.yaml generated

    Ops->>S23: Start k3s-srv-02, wait Ready, then start k3s-srv-03
    S23->>S1: Join embedded etcd cluster (TCP 6443, 2379-2380)
    S1-->>S23: 3-node etcd quorum established

    Ops->>W: INSTALL_K3S_SKIP_DOWNLOAD=true INSTALL_K3S_EXEC="agent" ./install.sh
    W->>VIP: Register agents with agent-token (TCP 6443)
    VIP-->>W: Nodes join cluster + Flannel VXLAN mesh (UDP 8472)

    Ops->>VIP: Run pre-zarf readiness gates (nodes, etcd, CoreDNS, local-path, cross-node pod test)
    VIP-->>Ops: All readiness gates passed

    Ops->>VIP: zarf init zarf-init-amd64-v1.0.1.tar.zst --confirm (no k3s component)
    VIP-->>Ops: zarf-docker-registry + zarf-agent active across all nodes
```

### 1. Stage binaries and air-gap tarballs on every server and agent

Server nodes in K3s also run the embedded agent and containerd, so copy the K3s binary, install script, and `k3s-airgap-images-amd64.tar.zst` to **every** server and worker node (adjust for `arm64` on ARM hosts):

```bash
# Run on every K3s node (k3s-srv-01..03 and k3s-wrk-01..02)
sudo install -m 0755 ./airgap-bundle/k3s/k3s /usr/local/bin/k3s
sudo install -m 0755 ./airgap-bundle/k3s/install.sh /usr/local/sbin/k3s-install.sh

sudo mkdir -p /var/lib/rancher/k3s/agent/images /etc/rancher/k3s
sudo cp ./airgap-bundle/k3s/k3s-airgap-images-amd64.tar.zst \
  /var/lib/rancher/k3s/agent/images/k3s-airgap-images-amd64.tar.zst
```

If your nodes run on slower local disks and you want faster subsequent K3s restarts, you can opt into conditional air-gap image imports (`sudo touch /var/lib/rancher/k3s/agent/images/.cache.json`) as covered in [How to Reduce Air-Gapped K3s Restart Delays with Conditional Image Imports](https://oneuptime.com/blog/post/2026-11-28-k3s-conditional-airgap-image-imports/view).

Generate two strong random tokens once on `ops-01`: one `token` for joining control-plane servers and a separate `agent-token` for worker agents (so worker hosts never hold the server-join secret):

```bash
SERVER_TOKEN=$(openssl rand -hex 32)
AGENT_TOKEN=$(openssl rand -hex 32)
```

### 2. Initialize `k3s-srv-01` using `/etc/rancher/k3s/config.yaml`

Always persist cluster flags in `/etc/rancher/k3s/config.yaml` rather than passing them only via CLI arguments to `install.sh`. As the [K3s configuration docs](https://docs.k3s.io/installation/configuration) warn, re-running `install.sh` without repeating flags resets the systemd unit options, while `config.yaml` stays intact across upgrades and makes it easy to diff critical flags across all three servers.

Write `/etc/rancher/k3s/config.yaml` on `k3s-srv-01` (`chmod 0600`):

```yaml
# /etc/rancher/k3s/config.yaml on k3s-srv-01 (10.20.0.11)
cluster-init: true
token: "REPLACE_WITH_SERVER_TOKEN"
agent-token: "REPLACE_WITH_AGENT_TOKEN"
node-ip: "10.20.0.11"
tls-san:
  - "10.20.0.10"
  - "k3s-api.internal.example"
cluster-cidr: "10.42.0.0/16"
service-cidr: "10.43.0.0/16"
flannel-backend: "vxlan"
write-kubeconfig-mode: "0600"
secrets-encryption: true
disable:
  - traefik
```

Install and start the first server offline:

```bash
sudo chmod 0600 /etc/rancher/k3s/config.yaml
sudo INSTALL_K3S_SKIP_DOWNLOAD=true INSTALL_K3S_EXEC="server" /usr/local/sbin/k3s-install.sh

sudo systemctl status k3s --no-pager
sudo k3s kubectl get nodes -o wide
```

Wait until `k3s-srv-01` shows `Ready` with roles `control-plane,etcd` before joining the second server.

### 3. Join `k3s-srv-02` and `k3s-srv-03` sequentially

On `k3s-srv-02` (`10.20.0.12`), replace `cluster-init: true` with `server: "https://10.20.0.11:6443"` (or `https://10.20.0.10:6443` if your load balancer is already forwarding to `k3s-srv-01`). Every critical cluster flag (`cluster-cidr`, `service-cidr`, `flannel-backend`, `secrets-encryption`, and `embedded-registry`) **must match `k3s-srv-01` identically**, or K3s refuses to join with `failed to validate server configuration: critical configuration value mismatch between servers`. Keep `disable:` identical across all servers as well so a joining server does not re-deploy disabled packaged addons such as Traefik.

```yaml
# /etc/rancher/k3s/config.yaml on k3s-srv-02 (10.20.0.12)
server: "https://10.20.0.11:6443"
token: "REPLACE_WITH_SERVER_TOKEN"
agent-token: "REPLACE_WITH_AGENT_TOKEN"
node-ip: "10.20.0.12"
tls-san:
  - "10.20.0.10"
  - "k3s-api.internal.example"
cluster-cidr: "10.42.0.0/16"
service-cidr: "10.43.0.0/16"
flannel-backend: "vxlan"
write-kubeconfig-mode: "0600"
secrets-encryption: true
disable:
  - traefik
```

Start `k3s-srv-02` and wait until it becomes `Ready`:

```bash
sudo chmod 0600 /etc/rancher/k3s/config.yaml
sudo INSTALL_K3S_SKIP_DOWNLOAD=true INSTALL_K3S_EXEC="server" /usr/local/sbin/k3s-install.sh
sudo k3s kubectl get nodes -o wide
```

Repeat the exact same steps on `k3s-srv-03` (changing only `node-ip: "10.20.0.13"`). Joining servers one at a time avoids concurrent etcd learner promotion races.

> **Control-plane taint caveat for `zarf init`:** Many teams add `node-taint: ["CriticalAddonsOnly=true:NoExecute"]` to server nodes so application workloads stay on workers. That is good practice, but inspect [`src/pkg/cluster/injector.go`](https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/cluster/injector.go#L302-L406) first: in default NodePort mode without `--injector-image`, Zarf skips nodes with `NoSchedule` or `NoExecute` taints and searches untainted nodes for an already-running pod image. If CoreDNS, `local-path-provisioner`, and `metrics-server` all land on tainted servers and your workers have zero running pods yet, `zarf init` fails with `no suitable injector image or node exists`. Pass `--injector-image=docker.io/rancher/mirrored-pause:3.10.2` (Step 5) to bypass that search cleanly.

### 4. Join worker agent nodes (`k3s-wrk-01` and `k3s-wrk-02`)

Point every worker agent at your HA VIP (`https://10.20.0.10:6443`) using `AGENT_TOKEN` in `/etc/rancher/k3s/config.yaml`:

```yaml
# /etc/rancher/k3s/config.yaml on k3s-wrk-01 (10.20.0.21)
server: "https://10.20.0.10:6443"
token: "REPLACE_WITH_AGENT_TOKEN"
node-ip: "10.20.0.21"
node-label:
  - "node-role.kubernetes.io/worker=true"
```

When `server:` and `token:` live inside `config.yaml` instead of `K3S_URL` / `K3S_TOKEN` environment variables, you **must** set `INSTALL_K3S_EXEC="agent"` explicitly so `install.sh` creates `k3s-agent.service` rather than defaulting to `k3s.service` (server mode):

```bash
sudo chmod 0600 /etc/rancher/k3s/config.yaml
sudo INSTALL_K3S_SKIP_DOWNLOAD=true INSTALL_K3S_EXEC="agent" /usr/local/sbin/k3s-install.sh
sudo systemctl status k3s-agent --no-pager
```

Repeat on `k3s-wrk-02` with `node-ip: "10.20.0.22"`.

### 5. Configure bastion `KUBECONFIG` against the HA VIP

Zarf loads Kubernetes configuration through standard client-go rules ([`src/pkg/cluster/cluster.go`](https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/cluster/cluster.go#L124-L136)) (`$KUBECONFIG` or `~/.kube/config`); it does not read `/etc/rancher/k3s/k3s.yaml` automatically, and `k3s.yaml` points to `https://127.0.0.1:6443`.

On `ops-01`, stream `/etc/rancher/k3s/k3s.yaml` from `k3s-srv-01` over SSH (without writing admin credentials to `/tmp`), rewrite the server URL to your `tls-san` endpoint, and install the `zarf` CLI:

```bash
mkdir -p ~/.kube
ssh admin@10.20.0.11 'sudo cat /etc/rancher/k3s/k3s.yaml' > ~/.kube/config
chmod 0600 ~/.kube/config

# Point kubeconfig at the HA VIP/DNS SAN instead of 127.0.0.1
sed -i 's|https://127.0.0.1:6443|https://k3s-api.internal.example:6443|g' ~/.kube/config
export KUBECONFIG=~/.kube/config

sudo install -m 0755 ./airgap-bundle/zarf/zarf_v1.0.1_Linux_amd64 /usr/local/bin/zarf
kubectl cluster-info
```

If `admin` requires an interactive `sudo` password on `k3s-srv-01`, pass `-t` to `ssh` or copy `/etc/rancher/k3s/k3s.yaml` with `scp` as root rather than leaving a copy in world-readable `/tmp`.

## Step 4: Run pre-`zarf init` cluster readiness gates

Do not run `zarf init` the second `kubectl get nodes` responds. Run these five gates from `ops-01` to prove the multi-node K3s foundation is genuinely healthy before Zarf writes `zarf-state` and seeds its registry.

```bash
# Gate 1: All 3 servers (control-plane,etcd) and all workers are Ready with expected arch
kubectl get nodes -o wide -L kubernetes.io/arch

# Gate 2: API server + embedded etcd health checks pass via the HA VIP
kubectl get --raw='/readyz?verbose' | grep -E "etcd|ok|failed"
kubectl get nodes -l node-role.kubernetes.io/etcd=true

# Gate 3: CoreDNS, local-path-provisioner, metrics-server, and default StorageClass are ready
kubectl -n kube-system rollout status deployment/coredns --timeout=120s
kubectl -n kube-system rollout status deployment/local-path-provisioner --timeout=120s
kubectl get storageclass
```

Expected node and StorageClass output on a healthy 5-node AMD64 cluster:

```text
NAME         STATUS   ROLES                AGE   VERSION        INTERNAL-IP   ARCH
k3s-srv-01   Ready    control-plane,etcd   12m   v1.36.7+k3s1   10.20.0.11    amd64
k3s-srv-02   Ready    control-plane,etcd   9m    v1.36.7+k3s1   10.20.0.12    amd64
k3s-srv-03   Ready    control-plane,etcd   7m    v1.36.7+k3s1   10.20.0.13    amd64
k3s-wrk-01   Ready    worker               4m    v1.36.7+k3s1   10.20.0.21    amd64
k3s-wrk-02   Ready    worker               3m    v1.36.7+k3s1   10.20.0.22    amd64

NAME                   PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
local-path (default)   rancher.io/local-path   Delete          WaitForFirstConsumer   false                  12m
```

Next, run **Gate 4 (offline cross-node Pod networking and DNS test)** using `docker.io/rancher/mirrored-library-busybox:1.38.0`, which is already preloaded on every node by `k3s-airgap-images-amd64.tar.zst`:

```bash
kubectl create namespace k3s-netcheck

# 1. Start the server pod on k3s-wrk-01 and wait until httpd is listening and Ready
cat <<'EOF' | kubectl -n k3s-netcheck apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: netcheck-srv
  labels:
    app: netcheck-srv
spec:
  nodeName: k3s-wrk-01
  containers:
    - name: httpd
      image: docker.io/rancher/mirrored-library-busybox:1.38.0
      imagePullPolicy: IfNotPresent
      command: ["sh", "-c", "mkdir -p /www && echo ok > /www/index.html && httpd -f -p 8080 -h /www"]
      ports:
        - containerPort: 8080
      readinessProbe:
        tcpSocket:
          port: 8080
        initialDelaySeconds: 1
        periodSeconds: 2
---
apiVersion: v1
kind: Service
metadata:
  name: netcheck-srv
spec:
  selector:
    app: netcheck-srv
  ports:
    - port: 8080
      targetPort: 8080
EOF

kubectl -n k3s-netcheck wait --for=condition=Ready pod/netcheck-srv --timeout=60s

# 2. Query the Service from a separate worker node (k3s-wrk-02)
cat <<'EOF' | kubectl -n k3s-netcheck apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: netcheck-cli
spec:
  nodeName: k3s-wrk-02
  restartPolicy: Never
  containers:
    - name: client
      image: docker.io/rancher/mirrored-library-busybox:1.38.0
      imagePullPolicy: IfNotPresent
      command: ["sh", "-c", "wget -qO- -T 5 http://netcheck-srv.k3s-netcheck.svc.cluster.local:8080/"]
EOF

kubectl -n k3s-netcheck wait --for=jsonpath='{.status.phase}'=Succeeded pod/netcheck-cli --timeout=60s
kubectl -n k3s-netcheck logs pod/netcheck-cli
kubectl delete namespace k3s-netcheck
```

Seeing `ok` proves Flannel VXLAN (UDP `8472`), `kube-proxy` ClusterIP rules, and CoreDNS resolution work across separate worker nodes completely offline.

Finally, run **Gate 5 (cached pause image and injector capacity check)** on each worker node:

```bash
# Run on k3s-wrk-01 and k3s-wrk-02
sudo k3s crictl images | grep mirrored-pause
```

For multi-node fleets where you want automated per-node image verification before moving workloads, follow [Verify Air-Gap Image Coverage Before Rescheduling K3s Pods](https://oneuptime.com/blog/post/2026-11-28-k3s-airgap-image-coverage-before-rescheduling/view).

| Readiness gate | Verification command | Pass signal | What fails during `zarf init` if skipped |
| --- | --- | --- | --- |
| 1. Node & arch health | `kubectl get nodes -o wide -L kubernetes.io/arch` | All 3 servers + workers `Ready`, arch matches init tarball | `zarf-docker-registry` lands on wrong-arch node (`exec format error`) |
| 2. API VIP & etcd quorum | `kubectl get --raw='/readyz?verbose'` | `etcd` checks `ok` via VIP SAN | `zarf init` fails mid-deploy with TLS SAN error or etcd leader loss |
| 3. CoreDNS & StorageClass | `kubectl get storageclass` + rollout status | `coredns` + `local-path-provisioner` Ready; default SC present | `zarf-docker-registry` PVC stalls in `Pending` |
| 4. Cross-node overlay | Offline `mirrored-library-busybox` pod-to-service check | `netcheck-cli` prints `ok` across `k3s-wrk-01` and `k3s-wrk-02` | Remote worker nodes time out pulling from `zarf-docker-registry` |
| 5. Injector preconditions | `crictl images \| grep mirrored-pause` + untainted node check | `rancher/mirrored-pause:3.10.2` cached; untainted node has >= 500m CPU / 64Mi RAM (NodePort injector) or 200m CPU / 512Mi RAM per node (proxy DaemonSets) | `no suitable injector image or node exists` or proxy DaemonSet `ImagePullBackOff` |

## Step 5: Choose a Zarf registry mode and run `zarf init`

With K3s already bootstrapped and verified, run `zarf init` **without** `--components=k3s`. Omitting `k3s` deploys only the core cluster components (`zarf-injector`, `zarf-seed-registry`, `zarf-registry`, and `zarf-agent`) and leaves `zarfAppliance: false` in `zarf-state`. Add `--components=git-server` only if you want Zarf's optional in-cluster Gitea instance.

Use this decision flow to pick the right registry mode for your multi-node K3s cluster:

```mermaid
flowchart TD
    START["Pre-zarf readiness gates passed on multi-node K3s"] --> EXT{"External private registry available (Harbor, Nexus, Artifactory)?"}
    EXT -->|"Yes (recommended for production HA / mixed-arch)"| MODE_EXT["Run zarf init --registry-mode=external --registry-url=..."]
    EXT -->|"No (use Zarf internal registry)"| NET{"IPv4 + iptables kube-proxy + loopback NodePort allowed?"}
    NET -->|"Yes (standard K3s default)"| TAINT{"Control-plane servers tainted and workers empty?"}
    TAINT -->|"No"| MODE_NP["Run zarf init --registry-mode=nodeport"]
    TAINT -->|"Yes"| MODE_NP_IMG["Run zarf init --registry-mode=nodeport --injector-image=docker.io/rancher/mirrored-pause:3.10.2"]
    NET -->|"No (nftables, IPv6-only, route_localnet=0, or restrictive CNI)"| SPEGEL{"K3s embedded-registry (Spegel) enabled on TCP 5001?"}
    SPEGEL -->|"No"| MODE_PX["Run zarf init --registry-mode=proxy --injector-image=docker.io/rancher/mirrored-pause:3.10.2"]
    SPEGEL -->|"Yes"| MODE_PX_PORT["Run zarf init --registry-mode=proxy --injector-port=5002 --injector-image=docker.io/rancher/mirrored-pause:3.10.2"]
```

### Option A: Default NodePort mode (standard IPv4 K3s with `iptables`)

On a standard IPv4 K3s cluster running K3s's default `iptables` `kube-proxy`, NodePort mode (`127.0.0.1:31999`) works out of the box. In Zarf `v1.0.1`, customize storage size or non-default StorageClass using `v1beta1` values (`--values` or `--set-values`) rather than legacy `v1alpha1` variables or removed `--storage-class` flags:

```yaml
# init-values.yaml (Zarf v1.0.1 v1beta1 init package)
registry:
  persistence:
    enabled: true
    size: 40Gi
    storageClass: "local-path"
    accessMode: ReadWriteOnce
  nodeSelector:
    node-role.kubernetes.io/worker: "true"
```

```bash
zarf init ./airgap-bundle/zarf/zarf-init-amd64-v1.0.1.tar.zst \
  --registry-mode=nodeport \
  --injector-image=docker.io/rancher/mirrored-pause:3.10.2 \
  --values init-values.yaml \
  --confirm
```

Setting `registry.nodeSelector` pins `zarf-docker-registry` onto your worker pool instead of a control-plane server. Keep in mind that `local-path` is a single-node `ReadWriteOnce` volume: if the worker hosting `zarf-docker-registry` is drained or fails, pods on other nodes cannot pull new images until that node returns (unless you back the registry with a `ReadWriteMany` StorageClass plus `registry.autoscaling.mapReplicasToNodes: true` per the [Zarf init package HA registry docs](https://docs.zarf.dev/ref/init-package/#making-the-registry-highly-available), or switch to Option C).

### Option B: Registry proxy mode (Alpha, for `nftables`, IPv6-only, or locked-down loopback)

If you configured K3s with `--kube-proxy-arg=proxy-mode=nftables`, IPv6-only networking, or `route_localnet=0`, use `--registry-mode=proxy` with K3s's bundled pause image (`docker.io/rancher/mirrored-pause:3.10.2`):

```bash
zarf init ./airgap-bundle/zarf/zarf-init-amd64-v1.0.1.tar.zst \
  --registry-mode=proxy \
  --injector-image=docker.io/rancher/mirrored-pause:3.10.2 \
  --values init-values.yaml \
  --confirm
```

Add `--injector-port=5002` if K3s's `--embedded-registry` (Spegel) is active on TCP `5001`. Proxy mode replaces NodePort `31999` with per-node `zarf-registry-proxy` (`alpine/socat:1.8.0.3`) and `zarf-injector` DaemonSets plus mTLS between the proxy and `zarf-docker-registry:5000`. Note that proxy mode is Alpha in `v1.0.1` and its DaemonSets ignore `registry.nodeSelector`, so only use it on homogeneous single-architecture clusters (see [Diagnose Zarf Image Pulls When NodePort Registry Access Is Blocked](https://oneuptime.com/blog/post/2026-12-03-diagnose-zarf-image-pulls-blocked-nodeport/view) for `hostNetwork: true` and Pod Security admission notes).

### Option C: External private registry (recommended for production HA)

For production multi-node K3s clusters, mixed AMD64/ARM64 worker pools, or strict storage resilience, point Zarf at an existing private registry (Harbor, Nexus, or Artifactory) with separate push and read-only pull accounts:

```bash
zarf init ./airgap-bundle/zarf/zarf-init-amd64-v1.0.1.tar.zst \
  --registry-mode=external \
  --registry-url=registry.internal.example/platform \
  --registry-push-username=zarf-push \
  --registry-push-password="${REGISTRY_PUSH_PASS}" \
  --registry-pull-username=zarf-pull \
  --registry-pull-password="${REGISTRY_PULL_PASS}" \
  --confirm
```

Passing `--registry-url` skips `zarf-injector`, `zarf-seed-registry`, and `zarf-registry` cleanly ([`src/pkg/packager/deploy.go`](https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/packager/deploy.go#L579-L584)), eliminating the single-node `local-path` registry PVC altogether. For exact push/pull RBAC permissions and credential verification steps, see [Initialize Zarf with an Existing Registry and Separate Pull/Push Credentials](https://oneuptime.com/blog/post/2026-12-03-zarf-init-existing-registry-separate-credentials/view).

## Step 6: Verify Zarf across nodes and scale workers later

Confirm `zarf-state` records `zarfAppliance: false`, verify `agent-hook` and `zarf-docker-registry` placement, and verify `zarf-agent` mutates pods on every worker node:

```bash
kubectl -n zarf get secret zarf-state -o jsonpath='{.data.state}' | base64 -d \
  | jq '{zarfAppliance, ipFamily, registryInfo: {registryMode: .registryInfo.registryMode, address: .registryInfo.address, port: .registryInfo.port}}'

kubectl -n zarf get pods,svc,pvc -o wide
kubectl get mutatingwebhookconfigurations zarf
```

Expected `zarf-state` snippet for Option A:

```json
{
  "zarfAppliance": false,
  "ipFamily": "ipv4",
  "registryInfo": {
    "registryMode": "nodeport",
    "address": "127.0.0.1:31999",
    "port": 31999
  }
}
```

When you add `k3s-wrk-03` weeks later, you do **not** re-run `zarf init`. Stage the same K3s binary and `k3s-airgap-images-<arch>.tar.zst`, drop `/etc/rancher/k3s/config.yaml` pointing at `https://10.20.0.10:6443` with `AGENT_TOKEN`, and run `INSTALL_K3S_SKIP_DOWNLOAD=true INSTALL_K3S_EXEC="agent" /usr/local/sbin/k3s-install.sh`. Because `zarf-agent` is a cluster-level mutating webhook and Kubernetes routes NodePort (or schedules the `zarf-registry-proxy` DaemonSet in proxy mode) automatically onto new nodes, workloads land and pull images on `k3s-wrk-03` immediately.

## Troubleshooting common multi-node K3s and `zarf init` failures

| Error or symptom | Root cause | Fix |
| --- | --- | --- |
| `failed to validate server configuration: critical configuration value mismatch between servers` | `k3s-srv-02` or `03` `config.yaml` differs from `k3s-srv-01` on `cluster-cidr`, `service-cidr`, `flannel-backend`, `secrets-encryption`, `embedded-registry`, or another `CriticalControlArgs` flag | Diff `/etc/rancher/k3s/config.yaml` across all three servers, align critical keys (and `disable:` entries so disabled addons like Traefik are not re-deployed), and restart `k3s` |
| `no suitable injector image or node exists` | All servers carry `NoExecute`/`NoSchedule` taints and untainted workers have no running pods (or no node matches init package arch) | Pass `--injector-image=docker.io/rancher/mirrored-pause:3.10.2` and verify matching-arch worker nodes are `Ready` |
| `zarf-docker-registry` PVC stays `Pending` | K3s started with `--disable local-storage` and no replacement default `StorageClass` is installed | Re-enable `local-storage`, install your storage driver and set `registry.persistence.storageClass`, or use `--registry-mode=external` |
| `zarf-injector` pod fails binding port `5001` in proxy mode | Collision with K3s `--embedded-registry` (Spegel) on TCP `5001` | Pass `--injector-port=5002` to `zarf init` or disable `embedded-registry` |
| `x509: certificate is valid for 127.0.0.1, not 10.20.0.10` | HA VIP or DNS hostname missing from `tls-san` in server `config.yaml` | Add VIP and DNS name under `tls-san:` on all three servers and restart `k3s` sequentially |
| Worker pods fail with `127.0.0.1:31999: connection refused` or `i/o timeout` | Blocked localhost NodePort (`nftables`, `route_localnet=0`) or blocked UDP `8472` VXLAN between nodes | Follow [Diagnose Zarf Image Pulls When NodePort Registry Access Is Blocked](https://oneuptime.com/blog/post/2026-12-03-diagnose-zarf-image-pulls-blocked-nodeport/view) |

## Running air-gapped observability and OneUptime on multi-node K3s

A clean three-server HA K3s cluster initialized with Zarf is the exact foundation needed for stateful air-gapped observability stacks. Deploying a [Zarf-packaged monitoring Helm release](https://oneuptime.com/blog/post/2026-12-03-package-monitoring-helm-release-with-zarf/view) spreads OpenTelemetry Collectors and exporters across every worker node, and running [OneUptime in an air-gapped Kubernetes cluster](https://oneuptime.com/docs/en/installation/air-gapped) schedules platform services, synthetic probes, PostgreSQL, ClickHouse, and Valkey across worker pools where control-plane downtime or a single-node SQLite crash would take down alerting during an incident.

Before promoting your air-gapped K3s + Zarf cluster to host OneUptime in production, keep embedded etcd isolated on SSD-backed server nodes, pair Zarf with an external private registry (or replicated storage for stateful databases and the registry PVC), and wire alerts for etcd quorum health, node readiness, and `zarf-agent` admission webhook availability on day one.
