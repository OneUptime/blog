# How to Verify RKE2 Uses a Private Mirror When Image Names Still Show docker.io

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, RKE2, Air-Gapped, Containerd, Security

Description: Prove RKE2 pulls images from your private mirror even though kubectl and crictl still show docker.io, using hosts.toml, sentinel tags, debug logs, and tcpdump.

You configure `/etc/rancher/rke2/registries.yaml` on every RKE2 node to mirror `docker.io` to your internal Harbor, Nexus, or OCI registry, restart `rke2-server` and `rke2-agent`, and deploy a workload. Then you inspect the cluster to confirm the mirror is active and hit an unsettling surprise:

- `kubectl describe pod` still reports `Image: nginx:1.27` and `Image ID: docker.io/library/nginx@sha256:...`.
- `crictl images` still lists `docker.io/library/nginx` with zero mention of your internal registry hostname.
- Even `/var/lib/rancher/rke2/agent/containerd/containerd.log` at its default `info` log level only records `Pulled image "nginx:1.27" with ... repo tag "docker.io/library/nginx:1.27"`.

Nothing is broken. Containerd registry mirrors operate strictly at the HTTP transport layer and deliberately keep the original canonical OCI image name (`docker.io/...`) in containerd's image metadata store, CRI responses, and Kubernetes pod statuses. Because the visible image name never changes, you cannot tell from `kubectl` or `crictl images` alone whether an image came from your private mirror, from Docker Hub, or from a stale node cache.

This guide explains the exact containerd and RKE2 code path behind that behavior, contrasts `registries.yaml` mirrors against `system-default-registry`, and walks through a 5-layer verification playbook that gives you undeniable, audit-ready proof of where every image pull actually went.

> **Verification Scope:** All file paths, TOML templates, CRI behaviors, CLI flags, and log messages below are verified directly against pinned upstream source code for RKE2 [`v1.37.3+rke2r1`](https://github.com/rancher/rke2/releases/tag/v1.37.3%2Brke2r1), its vendored K3s commit [`3edc88564a66`](https://github.com/k3s-io/k3s/blob/3edc88564a66/pkg/agent/containerd/config.go), embedded `k3s-io/containerd` [`v2.3.7-k3s1`](https://github.com/k3s-io/containerd/blob/v2.3.7-k3s1/internal/cri/server/images/image_pull.go), and `cri-tools v1.37.0`. Every YAML, TOML, and Bash snippet was syntax-validated locally, and the audit script (`verify-rke2-mirror.sh`) was executed end-to-end against realistic rendered `config.toml`/`hosts.toml` fixtures and an ephemeral local HTTPS OCI `/v2/` endpoint; no multi-node RKE2 cluster was booted inside this environment.

## Why `kubectl` and `crictl` Still Show `docker.io`

When an RKE2 node pulls an image through a `registries.yaml` mirror, four distinct steps happen across K3s's embedded agent layer and containerd's CRI plugin. Following the reference string through those four steps makes it obvious why `docker.io` never disappears from Kubernetes output.

### Step 1: RKE2 Renders `config.toml` and `certs.d/docker.io/hosts.toml`

On startup, RKE2 runs K3s's `SetupContainerdConfig` (`pkg/agent/containerd/config_linux.go`), which reads `/etc/rancher/rke2/registries.yaml` and generates two artifacts under `/var/lib/rancher/rke2/agent/etc/containerd/`:

1. `config.toml` rendered from [`ContainerdConfigTemplateV3`](https://github.com/k3s-io/k3s/blob/3edc88564a66/pkg/agent/templates/templates.go) (containerd 2.x config version 3), which sets `use_local_image_pull = true` and points the CRI image plugin at the `certs.d` directory:
   ```toml
   [plugins.'io.containerd.cri.v1.images'.registry]
     config_path = "/var/lib/rancher/rke2/agent/etc/containerd/certs.d"
   ```
2. One `certs.d/<registry>/hosts.toml` file per mirrored or configured registry rendered from `HostsTomlTemplate` (`pkg/agent/containerd/config.go`, `writeContainerdHosts`). For `docker.io`, this file lives at `/var/lib/rancher/rke2/agent/etc/containerd/certs.d/docker.io/hosts.toml`.

### Step 2: CRI Normalizes the Image Reference Once

When kubelet or `crictl pull` calls CRI `PullImage` with `nginx:1.27`, containerd normalizes the string once in [`internal/cri/server/images/image_pull.go`](https://github.com/k3s-io/containerd/blob/v2.3.7-k3s1/internal/cri/server/images/image_pull.go) using `distribution.ParseDockerRef(name)`, turning `nginx:1.27` into the canonical reference `docker.io/library/nginx:1.27`.

### Step 3: The HTTP Transport Resolver Redirects to the Mirror

Because RKE2's v3 config enables `use_local_image_pull = true`, CRI calls `pullImageWithLocalPull` using `config.ConfigureHosts` and `config.HostDirFromRoot(c.config.Registry.ConfigPath)` ([`core/remotes/docker/config/hosts.go`](https://github.com/k3s-io/containerd/blob/v2.3.7-k3s1/core/remotes/docker/config/hosts.go)). Inside [`core/remotes/docker/resolver.go`](https://github.com/k3s-io/containerd/blob/v2.3.7-k3s1/core/remotes/docker/resolver.go), containerd:

- Reads `certs.d/docker.io/hosts.toml` and builds an ordered list of HTTP target hosts (your mirror first).
- Applies any configured `rewrite` regex to the repository path (`withRewritesFromHost`) purely on the outbound HTTP request.
- Appends `?ns=docker.io` to the request URL (`req.addNamespace`) whenever the target host differs from the original registry namespace (`isProxy` returns `true`).
- Downloads the manifest and content-addressed blobs (`sha256:...`) over HTTPS from your private mirror.

### Step 4: CRI Indexes the Image Under the Original `namedRef`

Once the blobs land in `/var/lib/rancher/rke2/agent/containerd/io.containerd.content.v1.content`, containerd's CRI plugin writes the image metadata back to containerd's `k8s.io` namespace using `namedRef` - the original `docker.io/library/nginx:1.27` reference parsed in Step 2, never the mirror hostname or rewritten repository path:

```go
// k3s-io/containerd v2.3.7-k3s1: internal/cri/server/images/image_pull.go
repoDigest, repoTag := util.GetRepoDigestAndTag(namedRef, image.Target().Digest)
for _, r := range []string{imageID, repoTag, repoDigest} {
	if r == "" {
		continue
	}
	if err := c.createOrUpdateImageReference(ctx, r, image.Target(), labels); err != nil {
		return "", fmt.Errorf("failed to create image reference %q: %w", r, err)
	}
	if err := c.imageStore.Update(ctx, r); err != nil {
		return "", fmt.Errorf("failed to update image store %q: %w", r, err)
	}
}
```

In `internal/cri/util/references.go`, `GetRepoDigestAndTag` sets `repoTag` to `docker.io/library/nginx:1.27` and `repoDigest` to `docker.io/library/nginx@sha256:<manifest-digest>`. As the [RKE2 Private Registry documentation](https://docs.rke2.io/install/private_registry) explicitly notes, `crictl image ls` continues showing the original `docker.io/...` reference even when the image came from a mirror with a completely different hostname and rewritten path.

```mermaid
sequenceDiagram
    participant K as kubelet / crictl
    participant CRI as containerd CRI (image_pull.go)
    participant H as certs.d/docker.io/hosts.toml
    participant M as Private Mirror (mirror.internal.corp:5000)
    participant DB as containerd Metadata Store (k8s.io)

    K->>CRI: PullImage(nginx:1.27)
    Note right of CRI: ParseDockerRef -> docker.io/library/nginx:1.27
    CRI->>H: HostDirFromRoot(certs.d) for docker.io
    H-->>CRI: Endpoint https://mirror.internal.corp:5000/v2 (+ optional rewrite)
    CRI->>M: HEAD /v2/library/nginx/manifests/1.27?ns=docker.io
    M-->>CRI: 200 OK (Docker-Content-Digest: sha256:abc...)
    CRI->>M: GET /v2/library/nginx/blobs/sha256:...?ns=docker.io
    M-->>CRI: 200 OK (image layers & config)
    Note right of CRI: GetRepoDigestAndTag uses ORIGINAL namedRef
    CRI->>DB: Store tag docker.io/library/nginx:1.27 & digest docker.io/library/nginx@sha256:abc...
    CRI-->>K: Return imageID (kubectl & crictl still display docker.io/...)
```

Because that design intentionally decouples logical image identity from transport routing (so Kubernetes manifests, admission policies, and pod specs stay portable across environments), most Kubernetes-level surfaces show `docker.io` while only transport-level surfaces reveal the mirror:

| Inspection Surface | What It Displays After a Mirrored Pull | Proves Mirror Was Used? |
| :--- | :--- | :--- |
| `Pod.spec.containers[].image` | `nginx:1.27` or `docker.io/library/nginx:1.27` | No (user manifest text) |
| `Pod.status.containerStatuses[].image` | `docker.io/library/nginx:1.27` | No (CRI `RepoTags` from `namedRef`) |
| `Pod.status.containerStatuses[].imageID` | `docker.io/library/nginx@sha256:...` | No (CRI `RepoDigests` from `namedRef`) |
| `crictl images` / `crictl inspecti` | `docker.io/library/nginx` / `docker.io/library/nginx@sha256:...` | No (reads CRI `imageStore`) |
| `ctr -n k8s.io images ls` | `docker.io/library/nginx:1.27` | No (reads containerd BoltDB metadata) |
| `containerd.log` at default `level=info` (success) | `Pulled image "docker.io/library/nginx:1.27" ...` | No (resolver URLs only log at `debug` on success) |
| `containerd.log` at `level=debug` (or on mirror error) | `host="mirror.internal.corp:5000"` + `url="https://mirror.internal.corp:5000/v2/...?ns=docker.io"` | **Yes** |
| Mirror HTTP access logs & node `tcpdump` | `HEAD/GET /v2/...?ns=docker.io` with `User-Agent: containerd/...` to mirror IP | **Yes (strongest proof)** |

## Registry Mirrors (`registries.yaml`) vs. `system-default-registry` (`config.yaml`)

Part of the confusion comes from seeing *some* pods in RKE2 (`kube-apiserver`, `etcd`, `coredns`, `rke2-traefik`, `rke2-canal`) display your private registry hostname (`mirror.internal.corp:5000/rancher/...`) while application pods still display `docker.io/...`.

Those are two completely different mechanisms:

- **`system-default-registry` in `/etc/rancher/rke2/config.yaml`** (server-only, propagated to agents on bootstrap) rewrites image references *before* containerd ever sees them. In `rancher/rke2/pkg/images/images.go` (`Resolver.GetReference`) and `pkg/bootstrap/bootstrap.go`, RKE2 prepends your private registry to its static control-plane pods (`etcd`, `kube-apiserver`, `kube-controller-manager`, `kube-scheduler`, `kube-proxy`, `pause`) and injects `global.systemDefaultRegistry` and `global.cattle.systemDefaultRegistry` into bundled Helm charts. Because the Pod manifest itself says `mirror.internal.corp:5000/rancher/hardened-kubernetes:...`, `kubectl` and `crictl` display your private hostname for those system pods.
- **`mirrors:` in `/etc/rancher/rke2/registries.yaml`** (required on every server and agent node) never edits Pod manifests. It tells containerd to redirect `docker.io` (or `ghcr.io`, `quay.io`, `"*"`) pulls at the transport layer. User workloads referencing `nginx:1.27` or `busybox:1.37` keep `docker.io/...` everywhere in Kubernetes.

```mermaid
flowchart LR
    subgraph SDR["system-default-registry (config.yaml on servers)"]
        A1["RKE2 static pods & bundled Helm charts"] --> A2["RKE2 Resolver prepends mirror.internal.corp:5000"]
        A2 --> A3["Pod spec = mirror.internal.corp:5000/rancher/..."]
        A3 --> A4["kubectl & crictl show mirror.internal.corp:5000"]
    end

    subgraph MIR["registries.yaml mirrors (every server & agent)"]
        B1["Workload Pod spec = nginx:1.27"] --> B2["CRI normalizes to docker.io/library/nginx:1.27"]
        B2 --> B3["containerd certs.d/docker.io/hosts.toml redirects HTTP to mirror.internal.corp:5000"]
        B3 --> B4["kubectl & crictl STILL show docker.io/library/nginx:1.27"]
    end
```

| Dimension | `registries.yaml` (`mirrors:`) | `system-default-registry` (`config.yaml`) |
| :--- | :--- | :--- |
| **Applies to** | Any container image matching the mirrored registry (system pods and user workloads) | RKE2 core static pods, `rke2-runtime`, `pause`, and bundled RKE2 Helm charts only |
| **Where configured** | Every server and agent node (`/etc/rancher/rke2/registries.yaml`) | Server nodes only (`/etc/rancher/rke2/config.yaml`); inherited by agents |
| **Visible in `kubectl` and `crictl`** | Original upstream name (`docker.io/library/nginx:1.27`) | Rewritten private registry name (`mirror.internal.corp:5000/rancher/...`) |
| **Supports regex path `rewrite:`** | Yes (`mirrors.<reg>.rewrite` -> `hosts.toml`) | Optional path prefix in registry string (e.g., `mirror.internal.corp:5000/rke2-prefix`) |
| **Provides TLS CA and auth** | Yes (under `configs."<mirror-host:port>"`) | No (still requires `registries.yaml` `configs:` for private CA or credentials) |
| **Used together in air-gap?** | **Yes** - use `system-default-registry` for RKE2 bootstrap/system images and `registries.yaml` for workload mirrors + TLS/auth | **Yes** |

## The 5-Layer Verification Playbook

Do not rely on a single surface. Use the verification ladder below to move from "RKE2 generated the right containerd files" all the way to "undeniable cryptographic and wire-level proof that zero packets touched Docker Hub."

```mermaid
flowchart TD
    L1["Layer 1: Inspect rendered config.toml & certs.d/docker.io/hosts.toml"] --> L2["Layer 2: Live HTTP trace via ctr --http-dump or containerd debug logs"]
    L2 --> L3["Layer 3: Pull a mirror-only sentinel tag (positive control) + miss check (negative control)"]
    L3 --> L4["Layer 4: Verify on the wire with tcpdump and in mirror HTTP access logs (?ns=docker.io)"]
    L4 --> L5["Layer 5: Run verify-rke2-mirror.sh fleet-wide & monitor continuously in OneUptime"]
```

| Verification Layer | Proves Mirror Served Image? | Needs RKE2 Restart? | Safe on Production Nodes? | Immune to Cached-Image False Positives? |
| :--- | :--- | :--- | :--- | :--- |
| **Layer 1: Rendered `config.toml` + `hosts.toml`** | Config only (prerequisite) | No | Yes (read-only) | N/A |
| **Layer 2A: `ctr --debug --http-dump --hosts-dir`** | Yes (for `hosts.toml` path) | **No** | Yes (if tag is cleaned up) | Only with uncached tag |
| **Layer 2B: `crictl pull` + `CONTAINERD_LOG_LEVEL=debug`** | Yes (full CRI + auth path) | Yes (to toggle debug env) | Staging / maintenance window | Only after `crictl rmi` or new tag |
| **Layer 3: Mirror-only sentinel tag (`crictl pull`)** | **100% mathematical proof** | **No** | **Yes** | **Yes (cannot exist on Docker Hub)** |
| **Layer 4: `tcpdump` + Mirror access logs (`?ns=docker.io`)** | **100% wire & server proof** | **No** | **Yes** | Only when manifest/blobs are fetched |
| **Layer 5: `verify-rke2-mirror.sh` + OneUptime** | Continuous fleet drift detection | **No** | **Yes** | **Yes (with optional `RUN_PULL=1`)** |

---

### Layer 1: Verify RKE2 Rendered `config.toml` and `certs.d/docker.io/hosts.toml`

Before running pull tests, verify that RKE2 actually parsed `/etc/rancher/rke2/registries.yaml` and emitted valid containerd v3 configuration on **both** a server node and an agent node.

First, confirm your `/etc/rancher/rke2/registries.yaml` matches your registry's repository layout.

**Direct OCI mirror layout** (mirror serves `library/nginx` directly under `/v2/library/nginx/...`):

```yaml
# /etc/rancher/rke2/registries.yaml
mirrors:
  docker.io:
    endpoint:
      - "https://mirror.internal.corp:5000"

configs:
  "mirror.internal.corp:5000":
    auth:
      username: "rke2-puller"
      password: "replace-with-robot-token"
    tls:
      ca_file: "/etc/rancher/rke2/tls/internal-registry-ca.crt"
```

**Harbor / Nexus / Artifactory project-prefix layout** (mirror stores Docker Hub under a proxy project such as `dockerhub-proxy`):

```yaml
# /etc/rancher/rke2/registries.yaml (Harbor proxy-cache project layout)
mirrors:
  docker.io:
    endpoint:
      - "https://harbor.internal.corp"
    rewrite:
      "^(.*)": "dockerhub-proxy/$1"

configs:
  "harbor.internal.corp":
    auth:
      username: "robot$rke2-puller"
      password: "replace-with-robot-token"
    tls:
      ca_file: "/etc/rancher/rke2/tls/internal-registry-ca.crt"
```

Note that Harbor proxy-cache projects can also be referenced using a sub-path endpoint (`https://harbor.internal.corp/v2/dockerhub-proxy`), in which case K3s's `normalizeEndpointAddress()` (`pkg/agent/containerd/config.go:263-270`) automatically emits `override_path = true` in `hosts.toml`. If you use a `rewrite:` rule instead, remember `rewrite:` operates on the **normalized** repository path (`library/nginx`, not `nginx`, because CRI already expanded official images via `ParseDockerRef`).

Now inspect the three rendered artifacts on the node:

```bash
# 1. Confirm RKE2 did not log a YAML parse error or invalid endpoint warning at startup
sudo journalctl -u rke2-server -u rke2-agent --since -30m \
  | grep -iE "registries|containerd|hosts\.toml|invalid endpoint" || true

# 2. Confirm rendered config.toml points CRI images registry config_path at certs.d
sudo grep -nA3 "registry]" /var/lib/rancher/rke2/agent/etc/containerd/config.toml

# 3. Inspect the generated hosts.toml for docker.io (and _default if using wildcard "*")
sudo cat /var/lib/rancher/rke2/agent/etc/containerd/certs.d/docker.io/hosts.toml
```

On RKE2 `v1.37.3+rke2r1` (containerd 2.x, config version 3), `config.toml` must contain:

```toml
[plugins.'io.containerd.cri.v1.images'.registry]
  config_path = "/var/lib/rancher/rke2/agent/etc/containerd/certs.d"
```

(If you maintain a legacy v2 template at `config.toml.tmpl`, the table name is `[plugins."io.containerd.grpc.v1.cri".registry]` instead; RKE2 checks `config-v3.toml.tmpl` first and falls back to `config.toml.tmpl`, per `k3s-io/k3s/pkg/agent/containerd/config.go:31-64` and the [RKE2 Advanced Configuration docs](https://docs.rke2.io/advanced).)

And `/var/lib/rancher/rke2/agent/etc/containerd/certs.d/docker.io/hosts.toml` should look like this (shown with `disable-default-registry-endpoint: true` and `rewrite` configured; without `disable-default-registry-endpoint: true`, RKE2 also renders `server = "https://registry-1.docker.io/v2"` and `capabilities = ["pull", "resolve", "push"]` above `[host]`):

```toml
# File generated by rke2. DO NOT EDIT.

[host]

[host."https://harbor.internal.corp/v2"]
  capabilities = ["pull", "resolve"]
  ca = ["/etc/rancher/rke2/tls/internal-registry-ca.crt"]
  [host."https://harbor.internal.corp/v2".rewrite]
    "^(.*)" = "dockerhub-proxy/$1"
```

Watch out for five common Layer 1 traps right here:

1. **Wrong directory or missing on agents:** Putting `registries.yaml` in `/etc/rancher/k3s/registries.yaml` instead of `/etc/rancher/rke2/registries.yaml`, or deploying it only on servers while application pods schedule onto agents.
2. **Forgot to restart RKE2:** Containerd reads `hosts.toml` dynamically per pull, but RKE2 only *renders* `hosts.toml` from `registries.yaml` during service startup (`systemctl restart rke2-server` / `rke2-agent`).
3. **Custom template dropped `config_path`:** If `/var/lib/rancher/rke2/agent/etc/containerd/config-v3.toml.tmpl` (or `config.toml.tmpl`) does not include `{{ template "base" . }}` and omits `config_path`, containerd completely ignores `certs.d/` even though `hosts.toml` exists on disk.
4. **Top-level `server = "https://registry-1.docker.io/v2"` still present:** Without `disable-default-registry-endpoint: true` in `/etc/rancher/rke2/config.yaml`, RKE2 keeps `server = "https://registry-1.docker.io/v2"` at the top of `hosts.toml`, meaning any mirror `401`, `404`, or `x509` error silently falls back to Docker Hub!
5. **`docker.io` listed under `configs:` instead of the mirror host:** Auth and TLS settings must be keyed by your mirror's `host[:port]` (`mirror.internal.corp:5000`), never by `docker.io`. Putting `docker.io` under `configs:` leaves your mirror unauthenticated and silently re-enables upstream fallback even when `disable-default-registry-endpoint: true` is set.

---

### Layer 2: Inspect Live Containerd Debug Logs and `ctr --http-dump` During a Fresh Pull

Two gotchas trip up almost every engineer who tries to check `containerd.log`:

1. **The cached-image false positive:** If a pod uses `imagePullPolicy: IfNotPresent` (Kubernetes default for non-`:latest` tags) and `nginx:1.27` is already on the node, kubelet never invokes CRI `PullImage` at all. Even if you run `crictl pull nginx:1.27`, containerd's `FetchHandler` (`core/remotes/handlers.go:129-144`) checks `/var/lib/rancher/rke2/agent/containerd/io.containerd.content.v1.content` and skips every `GET /v2/.../blobs/sha256:...` request when `content.OpenWriter` returns `ErrAlreadyExists`, issuing only a manifest `HEAD` check.
2. **The default `level=info` silence on success:** In `core/remotes/docker/resolver.go` (`v2.3.7-k3s1`), `trying next host` and `fetch failed` log at `level=info` *only when a host fails*. On a **successful** pull, `resolving` (line 320), `Rewrote repository` (line 586), `do request` (line 678), `fetch response received` (line 705), and `resolved` (line 451) all log at **`level=debug`**. At default `level=info`, a healthy mirrored pull only prints the CRI completion line (`Pulled image "docker.io/library/nginx:1.27" ...`) with zero mirror URLs!

You have two clean ways to see the exact HTTP requests containerd sends to your mirror.

#### Method 2A (Zero RKE2 Restart): Trace the Mirror Pull with RKE2's Bundled `ctr`

RKE2 bundles containerd's `ctr` binary at `/var/lib/rancher/rke2/bin/ctr`. In `k3s-io/containerd v2.3.7-k3s1` (`cmd/ctr/commands/images/pull.go` and `cmd/ctr/commands/resolver.go`), `ctr images pull` supports `--hosts-dir`, `--http-dump`, `--http-trace`, and `--local` without touching or restarting `rke2-server` or `rke2-agent`:

```bash
# Optional: remove an already-cached test image first so blobs are fetched fresh
sudo /var/lib/rancher/rke2/bin/crictl \
  --runtime-endpoint unix:///run/k3s/containerd/containerd.sock \
  rmi docker.io/library/busybox:1.37 2>/dev/null || true

# Pull via RKE2's certs.d directory with full HTTP request/response tracing
# Note: pass --local to match RKE2's use_local_image_pull=true resolver path.
# If your mirror requires basic auth from registries.yaml configs:, also pass -u 'user:pass'.
sudo /var/lib/rancher/rke2/bin/ctr \
  --debug \
  --namespace k8s.io \
  --address /run/k3s/containerd/containerd.sock \
  images pull \
  --local \
  --hosts-dir /var/lib/rancher/rke2/agent/etc/containerd/certs.d \
  --http-dump \
  docker.io/library/busybox:1.37 2>&1 | grep -E "loading host directory|resolving|Rewrote repository|do request|HEAD /v2/|GET /v2/|Host:|HTTP/" | head -n 30
```

> **Important auth difference between `ctr` and `crictl`:** `ctr` reads endpoints, TLS CAs, `override_path`, and `rewrite` rules from `--hosts-dir` (`certs.d/*/hosts.toml`), but it does **not** read the CRI-only `[plugins.'io.containerd.cri.v1.images'.registry.configs.'...'.auth]` credentials from `config.toml`. If your mirror requires authentication, either supply `-u 'username:password'` to `ctr`, or use Method 2B / Layer 3 with `crictl` to test the exact CRI credential path end to end.

#### Method 2B (Full CRI Path Including `config.toml` Auth): Enable `CONTAINERD_LOG_LEVEL=debug` Temporarily

Because `rke2-server.service` and `rke2-agent.service` load `EnvironmentFile=-/etc/default/%N` (and `/etc/sysconfig/%N`) and K3s's `pkg/agent/containerd/containerd.go:90-92` translates `CONTAINERD_LOG_LEVEL` directly into `containerd --log-level <value>`, you can turn on containerd debug logging on one canary node without flooding kubelet or kube-apiserver logs:

```bash
# On a single agent (or staging) node: enable containerd debug logging
echo 'CONTAINERD_LOG_LEVEL=debug' | sudo tee -a /etc/default/rke2-agent
sudo systemctl restart rke2-agent

# Evict the test image if already cached, then force a CRI pull
sudo /var/lib/rancher/rke2/bin/crictl \
  --config /var/lib/rancher/rke2/agent/etc/crictl.yaml \
  rmi docker.io/library/busybox:1.37 2>/dev/null || true

sudo /var/lib/rancher/rke2/bin/crictl \
  --config /var/lib/rancher/rke2/agent/etc/crictl.yaml \
  pull docker.io/library/busybox:1.37

# Inspect containerd.log for the exact mirror URL, rewrite, and status
sudo tail -n 120 /var/lib/rancher/rke2/agent/containerd/containerd.log \
  | grep -E "loading host directory|Rewrote repository|resolving|do request|fetch response received|Pulled image"
```

When the mirror handles the pull, `containerd.log` shows the exact sequence from `hosts.go`, `resolver.go`, and `image_pull.go`:

```text
level=debug msg="loading host directory" dir="/var/lib/rancher/rke2/agent/etc/containerd/certs.d/docker.io"
level=debug msg="Rewrote repository for docker.io/library/busybox:1.37: library/busybox => dockerhub-proxy/library/busybox"
level=debug msg="resolving" host="harbor.internal.corp" method=HEAD url="https://harbor.internal.corp/v2/dockerhub-proxy/library/busybox/manifests/1.37?ns=docker.io"
level=debug msg="do request" host="harbor.internal.corp" request.header.user-agent="containerd/v2.3.7-k3s1" request.method=HEAD url="https://harbor.internal.corp/v2/dockerhub-proxy/library/busybox/manifests/1.37?ns=docker.io"
level=debug msg="fetch response received" host="harbor.internal.corp" response.status="200 OK" url="https://harbor.internal.corp/v2/dockerhub-proxy/library/busybox/manifests/1.37?ns=docker.io"
level=info msg="Pulled image \"docker.io/library/busybox:1.37\" with image id \"sha256:...\", repo tag \"docker.io/library/busybox:1.37\", repo digest \"docker.io/library/busybox@sha256:...\", size \"...\" in 412ms"
```

Look at those last two lines side by side: containerd fetched the manifest from `https://harbor.internal.corp/v2/dockerhub-proxy/library/busybox/manifests/1.37?ns=docker.io`, and one millisecond later logged `Pulled image "docker.io/library/busybox:1.37"`.

Remember to revert `CONTAINERD_LOG_LEVEL=debug` and restart the node's service once you capture the evidence so debug HTTP header logs do not fill disk rotation buffers.

---

### Layer 3: The Zero-Doubt Sentinel Tag Positive Control (+ Negative Control)

If you want a **zero-restart, production-safe proof** that even a skeptical security auditor cannot dispute, push a **mirror-only sentinel tag** that does not exist anywhere on Docker Hub.

#### Positive Control: Pull a Tag That Exists Only on Your Private Mirror

From a workstation or build host with push access to your private mirror, re-tag a tiny ~2 MB image under an unmistakably private tag name and push it **only** to your internal mirror (using the same repository path your `registries.yaml` expects, including any `rewrite:` prefix):

```bash
# Example A: direct mirror layout (no rewrite)
docker pull busybox:1.37
docker tag busybox:1.37 mirror.internal.corp:5000/library/busybox:rke2-mirror-canary-2026
docker push mirror.internal.corp:5000/library/busybox:rke2-mirror-canary-2026

# Example B: Harbor rewrite layout ("^(.*)" -> "dockerhub-proxy/$1")
# docker tag busybox:1.37 harbor.internal.corp/dockerhub-proxy/library/busybox:rke2-mirror-canary-2026
# docker push harbor.internal.corp/dockerhub-proxy/library/busybox:rke2-mirror-canary-2026
```

Now SSH onto an RKE2 node and pull that sentinel tag **using its `docker.io` name** via RKE2's CRI socket:

```bash
# Pull the mirror-only sentinel using the docker.io reference
sudo /var/lib/rancher/rke2/bin/crictl \
  --runtime-endpoint unix:///run/k3s/containerd/containerd.sock \
  pull docker.io/library/busybox:rke2-mirror-canary-2026

# Notice what crictl images prints immediately afterward!
sudo /var/lib/rancher/rke2/bin/crictl \
  --runtime-endpoint unix:///run/k3s/containerd/containerd.sock \
  images | grep rke2-mirror-canary-2026
```

Output:

```text
Image is up to date for sha256:6b89401f4c7e9a3d5271f0e2c9f7e1c4a9c6d7e8f0a1b2c3d4e5f6a7b8c9d0e1
docker.io/library/busybox   rke2-mirror-canary-2026   6b89401f4c7e9   2.16MB
```

Think about what just happened:

1. `docker.io/library/busybox:rke2-mirror-canary-2026` **does not exist on public Docker Hub** (Docker Hub would return `404 Not Found` / `manifest unknown`).
2. `crictl pull` exercised the **exact** production kubelet CRI code path, including `config.toml` `config_path`, `certs.d/docker.io/hosts.toml`, mirror TLS CA verification, `config.toml` basic auth credentials, and any `rewrite:` rule.
3. Yet `crictl images` **still** displays `docker.io/library/busybox   rke2-mirror-canary-2026`!

Remove the sentinel image from the node once verified:

```bash
sudo /var/lib/rancher/rke2/bin/crictl \
  --runtime-endpoint unix:///run/k3s/containerd/containerd.sock \
  rmi docker.io/library/busybox:rke2-mirror-canary-2026
```

#### Negative Control: Prove Mirror Misses Do Not Fall Back to Docker Hub

A successful positive pull proves your mirror is used when a tag exists on the mirror. In an air-gapped or compliance-hardened cluster, you should **also** run a negative control to confirm RKE2 does not silently fall back to `registry-1.docker.io` when a tag is missing or when mirror credentials expire:

```bash
sudo /var/lib/rancher/rke2/bin/crictl \
  --runtime-endpoint unix:///run/k3s/containerd/containerd.sock \
  pull docker.io/library/rke2-mirror-negative:does-not-exist || true

sudo tail -n 20 /var/lib/rancher/rke2/agent/containerd/containerd.log \
  | grep -E "trying next host|fetch failed|rke2-mirror-negative"
```

- **Hardened (`disable-default-registry-endpoint: true`):** You see `fetch failed after status: 404 Not Found` with `host="mirror.internal.corp:5000"` and **no** `trying next host` line.
- **Fallback still enabled:** You see `trying next host after status: 404 Not Found` on your mirror, followed by a connection attempt to `host="registry-1.docker.io"`.

For the full air-gap hardening procedure (including wildcard `"*"` traps and `wharfie` bootstrap behavior), see our companion guide on [disabling default registry fallback for mirrored registries in air-gapped RKE2](https://oneuptime.com/blog/post/2026-12-04-disable-default-registry-fallback-mirrored-registries-air-gapped-rke2/view).

---

### Layer 4: Verify on the Wire (`tcpdump`) and in Private Registry Access Logs

Security teams and accreditation reviewers often ask for network-layer and server-side evidence alongside node output. Layer 4 captures both in under 60 seconds.

#### Node-Side Wire Proof with `tcpdump`

Open two terminals on the RKE2 node. In Terminal 1, capture DNS (`port 53`), traffic to your mirror IP/port, and any external HTTPS traffic (`tcp port 443`):

```bash
# Terminal 1: watch DNS, mirror traffic, and any outbound HTTPS outside your mirror
MIRROR_HOST="mirror.internal.corp"
MIRROR_PORT="5000"
MIRROR_IP="$(getent ahosts "${MIRROR_HOST}" | awk 'NR==1 {print $1}')"
echo "Watching mirror ${MIRROR_HOST} (${MIRROR_IP}:${MIRROR_PORT}) and any external :443 / :53"

sudo tcpdump -nn -i any \
  "port 53 or (host ${MIRROR_IP:?Failed to resolve mirror} and tcp port ${MIRROR_PORT}) or (tcp port 443 and not host ${MIRROR_IP})"
```

In Terminal 2, pull an uncached image (or your sentinel tag from Layer 3):

```bash
# Terminal 2: trigger a fresh pull
sudo /var/lib/rancher/rke2/bin/crictl \
  --runtime-endpoint unix:///run/k3s/containerd/containerd.sock \
  pull docker.io/library/busybox:rke2-mirror-canary-2026
```

In Terminal 1, verify two things simultaneously:

1. Active TCP handshake and TLS payload packets flow exclusively between your RKE2 node IP and `${MIRROR_IP}:${MIRROR_PORT}`.
2. **Zero** DNS queries for `registry-1.docker.io` or `auth.docker.io` and **zero** TCP SYN packets to public port 443 IPs leave the host.

#### Server-Side Proof in Your Private Registry Access Logs

Check your registry's HTTP access log for the timestamp of your pull. The unmistakable fingerprint that containerd used your registry specifically as a **mirror for `docker.io`** (rather than a direct `mirror.internal.corp/...` pull) is the `?ns=docker.io` query parameter added by `core/remotes/docker/resolver.go` (`addNamespace`) together with `User-Agent: containerd/...`:

- **Docker Distribution (`registry:2` / `distribution/distribution`):**
  ```text
  time="2026-12-04T17:12:04Z" level=info msg="response completed" go.version=go1.25.4 http.request.host="mirror.internal.corp:5000" http.request.method=HEAD http.request.remoteaddr="10.42.0.14:51982" http.request.uri="/v2/library/busybox/manifests/rke2-mirror-canary-2026?ns=docker.io" http.request.useragent="containerd/v2.3.7-k3s1" http.response.status=200
  time="2026-12-04T17:12:04Z" level=info msg="response completed" go.version=go1.25.4 http.request.host="mirror.internal.corp:5000" http.request.method=GET http.request.remoteaddr="10.42.0.14:51982" http.request.uri="/v2/library/busybox/blobs/sha256:...?ns=docker.io" http.request.useragent="containerd/v2.3.7-k3s1" http.response.status=200
  ```
- **Harbor (`proxy` / nginx reverse-proxy access log with `rewrite:`):**
  ```text
  10.42.0.14 - "HEAD /v2/dockerhub-proxy/library/busybox/manifests/rke2-mirror-canary-2026?ns=docker.io HTTP/1.1" 200 0 "-" "containerd/v2.3.7-k3s1"
  10.42.0.14 - "GET /v2/dockerhub-proxy/library/busybox/blobs/sha256:...?ns=docker.io HTTP/1.1" 200 2261918 "-" "containerd/v2.3.7-k3s1"
  ```
- **Sonatype Nexus / JFrog Artifactory:** Filter `request.log` or `artifactory-request.log` by the RKE2 node IP and `ns=docker.io` to see the matching `HEAD /v2/.../manifests/...` and `GET /v2/.../blobs/sha256:...` entries returning `200` (after the initial `401` bearer-token handshake if authentication is enabled).

---

### Layer 5: Automated Fleet Audit Script and Continuous OneUptime Monitoring

Verifying one node manually after initial installation is not enough. Nodes get replaced by autoscalers, OS hardening playbooks overwrite `/etc/rancher/rke2/config.yaml`, mirror certificates approach expiration, and Harbor robot tokens silently expire.

#### Drop-In Node Audit Script (`verify-rke2-mirror.sh`)

Run this self-contained, air-gap-safe Bash script via Ansible, Salt, or a maintenance DaemonSet across every server and agent node. By default it performs read-only config, TLS, and `/v2/` reachability checks; pass `RUN_PULL=1 SENTINEL_IMAGE=docker.io/library/busybox:rke2-mirror-canary-2026` to also execute an active CRI sentinel pull and clean up afterward.

```bash
#!/usr/bin/env bash
set -euo pipefail

# Audit an RKE2 node to confirm containerd is wired to a private registry mirror.
# Override defaults via environment variables if using a custom data-dir or target registry.
RKE2_DATA_DIR="${RKE2_DATA_DIR:-/var/lib/rancher/rke2}"
REGISTRIES_YAML="${REGISTRIES_YAML:-/etc/rancher/rke2/registries.yaml}"
TARGET_REGISTRY="${TARGET_REGISTRY:-docker.io}"
CRI_ENDPOINT="${CRI_ENDPOINT:-unix:///run/k3s/containerd/containerd.sock}"
CRICTL_BIN="${CRICTL_BIN:-${RKE2_DATA_DIR}/bin/crictl}"
RUN_PULL="${RUN_PULL:-0}"
SENTINEL_IMAGE="${SENTINEL_IMAGE:-}"
CERT_WARN_DAYS="${CERT_WARN_DAYS:-30}"

CONTAINERD_DIR="${RKE2_DATA_DIR}/agent/etc/containerd"
CONFIG_TOML="${CONTAINERD_DIR}/config.toml"
CERTS_DIR="${CONTAINERD_DIR}/certs.d"

fail_count=0
warn_count=0

pass() { printf '[PASS] %s\n' "$1"; }
warn() { printf '[WARN] %s\n' "$1"; warn_count=$((warn_count + 1)); }
fail() { printf '[FAIL] %s\n' "$1"; fail_count=$((fail_count + 1)); }

echo "=== RKE2 Private Mirror Audit (registry: ${TARGET_REGISTRY}) ==="

# 1. Check /etc/rancher/rke2/registries.yaml
escaped_reg="${TARGET_REGISTRY//./\\.}"
if [[ -f "${REGISTRIES_YAML}" ]]; then
  if grep -Eq "^[[:space:]]*['\"]?(${escaped_reg}|\*)['\"]?:" "${REGISTRIES_YAML}"; then
    pass "Found ${REGISTRIES_YAML} with entry for ${TARGET_REGISTRY} (or wildcard '*')"
  else
    fail "${REGISTRIES_YAML} exists but has no '${TARGET_REGISTRY}:' or '\"*\":' entry"
  fi
else
  fail "Missing ${REGISTRIES_YAML} on this node"
fi

# 2. Check rendered containerd config.toml has CRI registry config_path pointing to certs.d
if [[ -f "${CONFIG_TOML}" ]]; then
  rendered_path="$(awk '
    /^[[:space:]]*\[/ {
      in_cri_reg = ($0 ~ /io\.containerd\.(cri\.v1\.images|grpc\.v1\.cri)[^]]*\.registry\]/)
    }
    in_cri_reg && /^[[:space:]]*config_path[[:space:]]*=/ {
      val = $0
      sub(/^[^=]*=/, "", val)
      sub(/[[:space:]]*#.*/, "", val)
      gsub(/^[[:space:]]+|[[:space:]]+$/, "", val)
      if ((val ~ /^".*"$/) || (val ~ /^'"'"'.*'"'"'$/)) {
        val = substr(val, 2, length(val) - 2)
      }
      print val
      exit
    }
  ' "${CONFIG_TOML}")"
  if [[ -n "${rendered_path}" && -d "${rendered_path}" ]]; then
    pass "config.toml sets registry config_path=${rendered_path}"
    CERTS_DIR="${rendered_path}"
  else
    fail "config.toml is missing a valid CRI registry config_path (check custom config-v3.toml.tmpl or config.toml.tmpl)"
  fi
else
  fail "Missing rendered containerd config at ${CONFIG_TOML}"
fi

# 3. Check rendered certs.d/<registry>/hosts.toml (or _default/hosts.toml)
HOSTS_TOML="${CERTS_DIR}/${TARGET_REGISTRY}/hosts.toml"
if [[ ! -f "${HOSTS_TOML}" && -f "${CERTS_DIR}/_default/hosts.toml" ]]; then
  HOSTS_TOML="${CERTS_DIR}/_default/hosts.toml"
  pass "Using wildcard fallback hosts file ${HOSTS_TOML}"
fi

declare -a mirror_urls=()
declare -A host_ca=()
declare -A host_skip=()

if [[ -f "${HOSTS_TOML}" ]]; then
  pass "Found rendered hosts config: ${HOSTS_TOML}"

  if grep -Eq '^[[:space:]]*server[[:space:]]*=' "${HOSTS_TOML}"; then
    server_line="$(grep -E '^[[:space:]]*server[[:space:]]*=' "${HOSTS_TOML}" | head -n 1)"
    warn "Upstream fallback is ENABLED (${server_line}). Set disable-default-registry-endpoint: true for strict air-gap."
  else
    pass "No top-level 'server =' key in ${HOSTS_TOML} (upstream fallback disabled)"
  fi

  while IFS=$'\t' read -r url skip_flag ca_path; do
    [[ -z "${url}" ]] && continue
    mirror_urls+=("${url}")
    host_skip["${url}"]="${skip_flag}"
    host_ca["${url}"]="${ca_path}"
  done < <(awk '
    function emit() {
      if (cur != "") {
        printf "%s\t%d\t%s\n", cur, skip, ca
      }
    }
    /^[[:space:]]*\[host\.["'"'"'][^"'"'"']+["'"'"']\]([[:space:]]*(#.*)?)?$/ {
      emit()
      line = $0
      sub(/^[[:space:]]*\[host\.["'"'"']/, "", line)
      sub(/["'"'"']\]([[:space:]]*(#.*)?)?$/, "", line)
      cur = line
      skip = 0
      ca = ""
      next
    }
    /^[[:space:]]*\[/ {
      if ($0 !~ /^[[:space:]]*\[host\./) {
        emit()
        cur = ""
      }
      next
    }
    cur != "" && /^[[:space:]]*skip_verify[[:space:]]*=[[:space:]]*true([[:space:]]*(#.*)?)?$/ {
      skip = 1
      next
    }
    cur != "" && /^[[:space:]]*ca[[:space:]]*=/ {
      line = $0
      sub(/^[^=]*=/, "", line)
      sub(/[[:space:]]*#.*/, "", line)
      if (match(line, /"[^"]+"/)) {
        ca = substr(line, RSTART + 1, RLENGTH - 2)
      } else if (match(line, /'"'"'[^'"'"']+'"'"'/)) {
        ca = substr(line, RSTART + 1, RLENGTH - 2)
      }
      next
    }
    END { emit() }
  ' "${HOSTS_TOML}")

  if [[ "${#mirror_urls[@]}" -gt 0 ]]; then
    pass "Configured mirror endpoint(s): ${mirror_urls[*]}"
  else
    fail "No [host.\"...\"] mirror endpoints rendered in ${HOSTS_TOML}"
  fi

  for url in "${mirror_urls[@]}"; do
    if [[ "${host_skip[${url}]}" == "1" ]]; then
      warn "skip_verify = true is set for ${url} in ${HOSTS_TOML} (TLS certificate verification disabled)"
    fi
    if [[ -n "${host_ca[${url}]}" ]]; then
      if [[ -r "${host_ca[${url}]}" ]]; then
        pass "Mirror CA file readable for ${url}: ${host_ca[${url}]}"
      else
        fail "Mirror CA file missing or unreadable for ${url}: ${host_ca[${url}]}"
      fi
    fi
  done
else
  fail "Missing rendered ${HOSTS_TOML} (did you restart rke2-server/rke2-agent after editing registries.yaml?)"
fi

# 4. Probe each mirror OCI /v2/ root endpoint and check TLS certificate expiration
for url in "${mirror_urls[@]}"; do
  scheme="${url%%://*}"
  hostport="${url#*://}"
  hostport="${hostport%%/*}"
  probe_url="${scheme}://${hostport}/v2/"

  curl_args=(--silent --show-error --output /dev/null --write-out '%{http_code}' --max-time 5)
  if [[ "${host_skip[${url}]:-0}" == "1" ]]; then
    curl_args+=(-k)
  elif [[ -n "${host_ca[${url}]:-}" && -r "${host_ca[${url}]}" ]]; then
    curl_args+=(--cacert "${host_ca[${url}]}")
  fi

  http_code="$(curl "${curl_args[@]}" "${probe_url}" 2>/dev/null || true)"
  http_code="${http_code:-000}"
  if [[ "${http_code}" == "200" || "${http_code}" == "401" ]]; then
    pass "Mirror OCI endpoint reachable: ${probe_url} (HTTP ${http_code})"
  else
    fail "Mirror OCI endpoint check failed for ${probe_url} (HTTP ${http_code})"
  fi

  if [[ "${scheme}" == "https" ]]; then
    if [[ "${hostport}" == \[* ]]; then
      host="${hostport#\[}"
      host="${host%%\]*}"
      rest="${hostport#*\]}"
      port="${rest#:}"
      [[ -z "${port}" ]] && port="443"
      connect_target="[${host}]:${port}"
    else
      host="${hostport%%:*}"
      port="${hostport##*:}"
      [[ "${host}" == "${port}" ]] && port="443"
      connect_target="${host}:${port}"
    fi

    warn_secs=$((CERT_WARN_DAYS * 86400))
    timeout_cmd=()
    command -v timeout >/dev/null 2>&1 && timeout_cmd=(timeout 5)
    if "${timeout_cmd[@]}" openssl s_client -servername "${host}" -connect "${connect_target}" </dev/null 2>/dev/null \
      | openssl x509 -noout -checkend "${warn_secs}" >/dev/null 2>&1; then
      pass "Mirror TLS certificate on ${connect_target} is valid for at least ${CERT_WARN_DAYS} more days"
    else
      warn "Mirror TLS certificate on ${connect_target} expires within ${CERT_WARN_DAYS} days or could not be inspected"
    fi
  fi
done

# 5. Optional active sentinel pull via RKE2 CRI (proves full CRI auth + mirror + unpack path)
if [[ "${RUN_PULL}" == "1" ]]; then
  if [[ -z "${SENTINEL_IMAGE}" ]]; then
    fail "RUN_PULL=1 requires SENTINEL_IMAGE (e.g. docker.io/library/busybox:rke2-mirror-canary-2026)"
  elif [[ ! -x "${CRICTL_BIN}" ]]; then
    fail "crictl binary not executable at ${CRICTL_BIN}"
  else
    "${CRICTL_BIN}" --runtime-endpoint "${CRI_ENDPOINT}" rmi "${SENTINEL_IMAGE}" >/dev/null 2>&1 || true
    if "${CRICTL_BIN}" --runtime-endpoint "${CRI_ENDPOINT}" pull "${SENTINEL_IMAGE}" >/dev/null; then
      pass "Sentinel pull succeeded via CRI: ${SENTINEL_IMAGE}"
      "${CRICTL_BIN}" --runtime-endpoint "${CRI_ENDPOINT}" rmi "${SENTINEL_IMAGE}" >/dev/null 2>&1 || true
    else
      fail "Sentinel pull failed via CRI: ${SENTINEL_IMAGE}"
    fi
  fi
fi

echo "=== Summary: ${fail_count} failure(s), ${warn_count} warning(s) ==="
exit $((fail_count > 0 ? 1 : 0))
```

Sample output on a properly configured, fallback-hardened RKE2 node:

```text
=== RKE2 Private Mirror Audit (registry: docker.io) ===
[PASS] Found /etc/rancher/rke2/registries.yaml with entry for docker.io (or wildcard '*')
[PASS] config.toml sets registry config_path=/var/lib/rancher/rke2/agent/etc/containerd/certs.d
[PASS] Found rendered hosts config: /var/lib/rancher/rke2/agent/etc/containerd/certs.d/docker.io/hosts.toml
[PASS] No top-level 'server =' key in /var/lib/rancher/rke2/agent/etc/containerd/certs.d/docker.io/hosts.toml (upstream fallback disabled)
[PASS] Configured mirror endpoint(s): https://mirror.internal.corp:5000/v2
[PASS] Mirror CA file readable for https://mirror.internal.corp:5000/v2: /etc/rancher/rke2/tls/internal-registry-ca.crt
[PASS] Mirror OCI endpoint reachable: https://mirror.internal.corp:5000/v2/ (HTTP 401)
[PASS] Mirror TLS certificate on mirror.internal.corp:5000 is valid for at least 30 more days
=== Summary: 0 failure(s), 0 warning(s) ===
```

#### Continuous Mirror Observability with OneUptime

Point-in-time shell audits catch drift during change windows, while continuous observability catches silent mirror regressions before they cascade into cluster-wide `ImagePullBackOff` outages - especially when you run a self-hosted [air-gapped OneUptime installation](https://oneuptime.com/docs/en/installation/air-gapped) inside the same private network:

- **Synthetic OCI endpoint & TLS monitoring:** Point a OneUptime [API Monitor](https://oneuptime.com/docs/en/monitor/api-monitor) at `https://mirror.internal.corp:5000/v2/` expecting HTTP `200` or `401` and response header `Docker-Distribution-Api-Version: registry/2.0`, paired with an [SSL Certificate Monitor](https://oneuptime.com/docs/en/monitor/ssl-certificate-monitor) alerting 30 days ahead of private CA or leaf cert expiration.
- **Containerd mirror-error log alerting:** Forward `/var/lib/rancher/rke2/agent/containerd/containerd.log` from each node via OpenTelemetry Collector (see our guide on [collecting containerd runtime logs and lifecycle metrics](https://oneuptime.com/blog/post/2026-02-06-containerd-runtime-logs-lifecycle-metrics/view)) into a OneUptime [Logs Monitor](https://oneuptime.com/docs/en/monitor/logs-monitor) that alerts immediately on `trying next host`, `x509: certificate`, `401 Unauthorized`, or `fetch failed` spikes.
- **Cluster pull-failure & mirror latency alerts:** Combine a OneUptime [Kubernetes Monitor](https://oneuptime.com/docs/en/monitor/kubernetes-monitor) tracking `ErrImagePull` / `ImagePullBackOff` pod waiting reasons with a [Metrics Monitor](https://oneuptime.com/docs/en/monitor/metrics-monitor) watching Harbor or Distribution 5xx rates and manifest latency. If your central mirror ever goes down completely during an incident, keep our runbook on [restoring air-gapped monitoring when the private registry is down](https://oneuptime.com/blog/post/2026-11-20-restore-air-gapped-monitoring-private-registry-down/view) handy alongside RKE2's embedded Spegel peer mirror.

## Troubleshooting: Why Pulls Still Hit Docker Hub or Fail on Your Mirror

If Layer 1 through Layer 4 reveal that traffic is still bypassing your mirror or failing before reaching it, follow this decision tree to isolate the exact root cause:

```mermaid
flowchart TD
    S["Start: Mirror verification failed or Docker Hub traffic seen"] --> Q1{"Does certs.d/docker.io/hosts.toml exist?"}
    Q1 -- "No" --> F1["Check /etc/rancher/rke2/registries.yaml path, YAML syntax, and restart rke2-server / rke2-agent"]
    Q1 -- "Yes" --> Q2{"Does config.toml set config_path to certs.d?"}
    Q2 -- "No" --> F2["Fix custom config-v3.toml.tmpl / config.toml.tmpl to include base template or config_path"]
    Q2 -- "Yes" --> Q3{"Does containerd.log show x509 or 401 on the mirror host?"}
    Q3 -- "Yes" --> F3["Move tls.ca_file and auth under configs.'mirror-host:port' (not configs.'docker.io')"]
    Q3 -- "No" --> Q4{"Does containerd.log show 404 on the mirror host?"}
    Q4 -- "Yes" --> F4["Check image exists in mirror and verify rewrite regex or Harbor /v2/project path"]
    Q4 -- "No" --> Q5{"Does tcpdump still show registry-1.docker.io on mirror misses?"}
    Q5 -- "Yes" --> F5["Set disable-default-registry-endpoint: true on ALL servers and agents and restart"]
    Q5 -- "No" --> F6["Confirm test image was evicted (crictl rmi) or uses a mirror-only sentinel tag"]
```

Use the diagnostic table below to map exact `hosts.toml` and `containerd.log` signatures to their fixes:

| Symptom | Exact `hosts.toml` or `containerd.log` Signature | Root Cause & Fix |
| :--- | :--- | :--- |
| `crictl images` shows `docker.io/...` after pull succeeds | `hosts.toml` has `[host."https://mirror..."]`; mirror access log shows `200` with `?ns=docker.io` | **Expected behavior**, not a bug. Containerd indexes images under `namedRef`; confirm via Layer 3 sentinel tag or Layer 4 access logs. |
| Pull silently succeeds from Docker Hub instead of mirror | `trying next host` with `x509: certificate signed by unknown authority` on mirror, followed by `Pulled image` | Mirror TLS CA is missing or placed under `configs."docker.io"`. Put `tls.ca_file` under `configs."mirror.internal.corp:5000"` and restart RKE2. |
| Mirror returns `404` on `library/nginx`, then falls back | `trying next host after status: 404 Not Found` on `url="https://harbor.internal.corp/v2/library/nginx/manifests/..."` | Harbor/Nexus stores Docker Hub images under a project prefix. Add `rewrite: {"^(.*)": "dockerhub-proxy/$1"}` (or use `/v2/dockerhub-proxy` endpoint). |
| Mirror returns `401 Unauthorized` despite credentials in `registries.yaml` | `trying next host` / `fetch failed` with `401 Unauthorized` on mirror host | `configs:` key does not match the mirror `host[:port]` exactly (for example missing `:5000`, or keyed under `docker.io`). Match the mirror authority verbatim. |
| `certs.d/docker.io/hosts.toml` is missing completely | `ls /var/lib/rancher/rke2/agent/etc/containerd/certs.d/` has no `docker.io` directory | `registries.yaml` is missing on that node, has a YAML typo, or `rke2-server`/`rke2-agent` was never restarted after editing. |
| `hosts.toml` looks right, yet `tcpdump` shows zero packets to mirror | `config.toml` lacks `config_path = ".../certs.d"` | A custom `config-v3.toml.tmpl` or legacy `config.toml.tmpl` overwrote the default template without `{{ template "base" . }}`. Restore `config_path`. |
| Pod starts or `crictl pull` finishes with zero blob downloads in mirror logs | Pod with `IfNotPresent` shows zero `resolving` / `tcpdump` packets; cached `crictl pull` sends only manifest `HEAD`, no `GET /v2/.../blobs` | Image or layers were already cached on the node (kubelet skipped CRI pull, or `FetchHandler` saw `ErrAlreadyExists`). Evict with `crictl rmi` or test with a mirror-only sentinel tag. |

For deeper setup reference on private registry TLS, Harbor layouts, and offline tarballs, see our related guides on [configuring an RKE2 private registry](https://oneuptime.com/blog/post/2026-03-20-rke2-private-registry/view), [configuring RKE2 registry mirrors](https://oneuptime.com/blog/post/2026-03-20-rke2-registry-mirror/view), and [containerd registry mirrors and credentials](https://oneuptime.com/blog/post/2026-02-09-containerd-registry-mirrors-credentials/view), as well as the official [containerd `hosts.toml` specification](https://github.com/containerd/containerd/blob/v2.3.7/docs/hosts.md) and [Kubernetes image pull concepts](https://kubernetes.io/docs/concepts/containers/images/).

## Verification Checklist Before Signing Off a Cluster

Before marking an RKE2 cluster as mirror-verified in a change ticket or security review:

1. Confirm `/etc/rancher/rke2/registries.yaml` is deployed identically on **every server and agent node** and keyed by the mirror's exact `host[:port]` under `configs:`.
2. Confirm `/var/lib/rancher/rke2/agent/etc/containerd/config.toml` sets `config_path = "/var/lib/rancher/rke2/agent/etc/containerd/certs.d"` and `certs.d/docker.io/hosts.toml` renders your `[host."..."]` mirror URL, CA path, and any `rewrite` table.
3. Run the **Layer 3 sentinel tag pull** (`docker.io/library/busybox:rke2-mirror-canary-2026`) on at least one server and one agent node, and confirm the pull succeeds even though the tag does not exist on Docker Hub.
4. Run the **negative control miss check** with `disable-default-registry-endpoint: true` active (for air-gapped clusters) and verify `containerd.log` stops at `fetch failed after status: 404 Not Found` on your mirror with zero `registry-1.docker.io` packets in `tcpdump`.
5. Capture one private registry access log snippet showing `?ns=docker.io` and `User-Agent: containerd/...` for your audit evidence package.
6. Schedule `verify-rke2-mirror.sh` across the node fleet and configure OneUptime API, SSL certificate, and containerd log monitors so mirror regressions alert before pods fail.
