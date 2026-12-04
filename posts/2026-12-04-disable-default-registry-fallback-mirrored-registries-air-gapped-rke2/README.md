# Disable Default Registry Fallback for Mirrored Registries in Air-Gapped RKE2

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, RKE2, Air-Gapped, Containerd, Security

Description: Stop air-gapped RKE2 containerd from falling back to public registries on mirror misses using disable-default-registry-endpoint, hosts.toml checks, and node configs.

You configure `/etc/rancher/rke2/registries.yaml` on every node to mirror `docker.io` and `ghcr.io` to your internal Harbor or OCI registry, cut internet egress, and deploy your workloads. The first time a pod requests a missing tag or your mirror returns an auth or TLS error, two things happen at once: your egress firewall logs blocked DNS lookups and TCP SYN packets to `registry-1.docker.io`, and the image pull stalls retrying the unreachable public endpoint - flooding `containerd.log` with `registry-1.docker.io` errors and potentially timing out or hiding the real `404` or `x509` failure from your private mirror.

This is not a bug in RKE2 ignoring `registries.yaml`. By default, RKE2's embedded K3s containerd template emits a top-level `server = "https://<upstream>/v2"` line in every generated `hosts.toml` file, which instructs containerd to append the upstream public registry as a final fallback host after all configured mirrors fail. As documented in the [RKE2 Private Registry documentation](https://docs.rke2.io/install/private_registry) and tracked in [k3s-io/k3s#8975](https://github.com/k3s-io/k3s/issues/8975) and [rancher/rke2#5298](https://github.com/rancher/rke2/issues/5298), you disable that fallback with `disable-default-registry-endpoint: true` in `/etc/rancher/rke2/config.yaml` on every server and agent node.

> **Verification Scope:** All flag names, generated `hosts.toml` templates, and edge cases in this guide are verified directly against pinned upstream source code for RKE2 `v1.37.3+rke2r1`, its vendored K3s commit `3edc88564a66` (`pkg/agent/containerd/config.go`, `pkg/agent/templates/templates.go`), containerd `v2.3.7-k3s1` (`core/remotes/docker/config/hosts.go`, `core/remotes/docker/resolver.go`), and `rancher/wharfie v0.7.1`. All YAML, TOML, and Bash examples below were syntax-validated locally; no live multi-node RKE2 cluster was booted inside this environment.

## Why Air-Gapped RKE2 Still Contacts Public Registries by Default

RKE2 embeds K3s's agent and containerd management layer. When `rke2-server` or `rke2-agent` starts with the embedded containerd runtime, K3s generates two sets of files under `/var/lib/rancher/rke2/agent/etc/containerd/`:

1. `/var/lib/rancher/rke2/agent/etc/containerd/config.toml` (containerd v3 config format on containerd 2.x), which points the CRI image plugin at the host certificate/mirror directory:
   ```toml
   [plugins.'io.containerd.cri.v1.images'.registry]
     config_path = "/var/lib/rancher/rke2/agent/etc/containerd/certs.d"
   ```
2. One `/var/lib/rancher/rke2/agent/etc/containerd/certs.d/<registry>/hosts.toml` file for each registry configured in `/etc/rancher/rke2/registries.yaml`.

Look at what happens in `k3s-io/k3s/pkg/agent/containerd/config.go` (`getHostConfigs`) and `pkg/agent/templates/templates.go` (`HostsTomlTemplate`) when you define a mirror for `docker.io` without setting `disable-default-registry-endpoint`:

- `defaultHostConfig("docker.io", ...)` initializes `HostConfig.Default` to `https://registry-1.docker.io/v2`.
- `HostsTomlTemplate` renders a top-level `server = "https://registry-1.docker.io/v2"` above the `[host."..."]` mirror table.
- Inside containerd (`core/remotes/docker/config/hosts.go`, `parseHostsFile`), containerd parses each `[host."..."]` section in declaration order, and then checks whether a top-level `server` key exists:

```go
// k3s-io/containerd v2.3.7-k3s1: core/remotes/docker/config/hosts.go
if _, ok := tree["server"]; ok || len(hosts) == 0 {
    parsed, err := parseHostConfig(c.Server, baseDir, c.hostFileConfig)
    if err != nil {
        return nil, err
    }
    hosts = append(hosts, parsed)
}
```

Because `server` is present at the root of `hosts.toml`, containerd always appends the upstream registry to the end of its candidate host list. When your mirror returns `404 Not Found`, `401 Unauthorized`, `403 Forbidden`, `5xx`, or a TLS/TCP error, containerd's resolver loop (`core/remotes/docker/resolver.go`) logs `trying next host` and immediately attempts to pull from `https://registry-1.docker.io/v2`.

```mermaid
flowchart TD
    A["/etc/rancher/rke2/registries.yaml (mirrors.docker.io)"] --> B{"disable-default-registry-endpoint?"}
    B -- "false (default)" --> C["K3s sets Default = https://registry-1.docker.io/v2"]
    C --> D["certs.d/docker.io/hosts.toml includes server = upstream"]
    D --> E["containerd parseHostsFile appends upstream as last host"]
    E --> F["Pull order: Mirror -> Upstream public registry"]

    B -- "true" --> G["K3s sets Default = nil"]
    G --> H["certs.d/docker.io/hosts.toml omits top-level server"]
    H --> I["containerd parseHostsFile skips default host append"]
    I --> J["Pull order: Mirror only (fail fast on miss)"]
```

### What That Fallback Looks Like During an Incident

In a disconnected or STIG-hardened cluster, silent fallback creates two operational headaches:

1. **Compliance and firewall noise:** Every typoed image tag, unmirrored sidecar, or expired pull token emits outbound DNS queries and TCP SYNs to `registry-1.docker.io`, `ghcr.io`, or `quay.io`.
2. **Slow failures and misleading diagnostics:** Even after your internal mirror rejects a pull with `404 Not Found`, `401 Unauthorized`, or an `x509` TLS error, containerd still dials `registry-1.docker.io` as the final host - and because it is the last host in the list, `core/remotes/docker/resolver.go` retries transient transport timeouts up to five times (`maxAttempts = 5`). Every failed pull stalls waiting on the blocked upstream (potentially hitting pull progress timeouts), ends `containerd.log` with `fetch failed` against `registry-1.docker.io`, and if an egress proxy returns an HTTP `403`/`502`/`503` (higher priority than a mirror transport error or `404` in `resolver.go`'s `firstErrPriority` ranking) or on older containerd releases, replaces the mirror's error in `kubectl describe pod`.

```mermaid
sequenceDiagram
    participant K as kubelet / crictl
    participant C as containerd (RKE2)
    participant M as Internal Mirror (registry.internal.corp:5000)
    participant U as Public Upstream (registry-1.docker.io)

    Note over K,U: Default behavior (disable-default-registry-endpoint: false)
    K->>C: Pull docker.io/org/app:v2.1.0 (missing tag)
    C->>M: HEAD /v2/org/app/manifests/v2.1.0?ns=docker.io
    M-->>C: 404 Not Found
    Note right of C: Logs "trying next host after status: 404 Not Found"
    C->>U: DNS lookup + TCP SYN :443 (Blocked by air-gap firewall)
    U--xC: Timeout / Egress firewall alert
    C-->>K: Delayed failure or pull timeout (egress alert + upstream log noise)

    Note over K,U: Hardened behavior (disable-default-registry-endpoint: true)
    K->>C: Pull docker.io/org/app:v2.1.0 (missing tag)
    C->>M: HEAD /v2/org/app/manifests/v2.1.0?ns=docker.io
    M-->>C: 404 Not Found
    Note right of C: Logs "fetch failed after status: 404 Not Found"
    C-->>K: Immediate ErrNotFound (zero outbound packets)
```

## Exact Scope of `disable-default-registry-endpoint`

Support for `--disable-default-registry-endpoint` landed in RKE2 `v1.26.13+rke2r1`, `v1.27.10+rke2r1`, `v1.28.6+rke2r1`, and `v1.29.1+rke2r1` and remains available in all modern releases including `v1.37.3+rke2r1`.

Before flipping the flag, understand its exact boundary in `k3s-io/k3s/pkg/agent/containerd/config.go`:

- **It only affects registries explicitly listed under `mirrors:` in `/etc/rancher/rke2/registries.yaml`.**
- If a pod pulls from `quay.io/prometheus/node-exporter:v1.9.0` and neither `quay.io` nor `"*"` is present under `mirrors:`, RKE2 creates no `certs.d/quay.io/hosts.toml` and no `certs.d/_default/hosts.toml`. Containerd's `HostDirFromRoot` returns `ErrNotFound`, leaving `hosts == nil` in `ConfigureHosts`, so containerd still defaults directly to `https://quay.io/v2`.
- Conversely, if you want **every** unconfigured registry to be trapped by your mirror with zero upstream fallback, you combine `disable-default-registry-endpoint: true` with a quoted `"*"` wildcard entry under `mirrors:`.

| Scenario in `registries.yaml` | `disable-default-registry-endpoint: false` (Default) | `disable-default-registry-endpoint: true` | Generated `hosts.toml` Root `server` Key |
| :--- | :--- | :--- | :--- |
| Explicit mirror (`mirrors.docker.io`) | Tries mirror, then falls back to `https://registry-1.docker.io/v2` | Tries mirror only; fails fast if mirror errors or misses | Omitted when `true`; `server = "https://registry-1.docker.io/v2"` when `false` |
| Wildcard mirror (`mirrors."*"`) | Generates `_default/hosts.toml` with `server = ""`; containerd fills in original upstream as fallback | Generates `_default/hosts.toml` without `server`; containerd tries mirror only for all unmatched registries | Omitted when `true`; `server = ""` when `false` |
| Unconfigured registry (not in `mirrors:`, no `"*"`) | Connects directly to `https://<registry>/v2` | Still connects directly to `https://<registry>/v2` | No `hosts.toml` generated |
| Explicit mirror + embedded Spegel (`embedded-registry: true`) | Tries Spegel peer (`127.0.0.1:9345`), then mirror, then upstream | Tries Spegel peer (`127.0.0.1:9345`), then mirror; never upstream | Omitted when `true` |
| Upstream registry ALSO listed under `configs:` (misconfiguration trap) | Falls back to upstream | **Still falls back to upstream!** (See Trap 1 below) | `server = "https://<upstream>/v2"` kept even when `true` |
| Bootstrap pull of `rancher/rke2-runtime` (no local tarball, no `system-default-registry`) | `wharfie` tries mirror, then falls back to `docker.io` | **`wharfie` still falls back to `docker.io`!** (See Trap 2 below) | Not governed by `hosts.toml` |

Notice the wildcard row in the table above. When `"*"` is configured in `mirrors:` without `disable-default-registry-endpoint: true`, K3s sets `c.Default = &templates.RegistryEndpoint{URL: &url.URL{}}`, which renders `server = ""` into `certs.d/_default/hosts.toml`. Containerd treats the mere presence of the `server` key as a directive to append an empty host entry, and `ConfigureHosts` (`core/remotes/docker/config/hosts.go`) fills that empty host with the image's original upstream hostname (`registry-1.docker.io`, `ghcr.io`, etc.). Setting `disable-default-registry-endpoint: true` sets `c.Default = nil`, removing `server = ""` and stopping fallback for `_default` as well.

## Step-by-Step Configuration on Servers and Agents

You can apply the configuration in either **explicit-mirror mode** (recommended when you also pull directly from multiple internal registries) or **strict wildcard catch-all mode** (recommended when every image in the cluster must route through a single central mirror).

```mermaid
flowchart LR
    S["Start: Air-Gapped RKE2 Cluster"] --> Q1{"Pull directly from multiple internal registries without mirroring them?"}
    Q1 -- "Yes" --> M1["Use explicit mirrors: docker.io, ghcr.io, quay.io, registry.k8s.io"]
    Q1 -- "No (single central mirror)" --> M2["Use wildcard mirrors: '*' (plus explicit overrides if needed)"]
    M1 --> F["Set disable-default-registry-endpoint: true on ALL servers and agents"]
    M2 --> F
    F --> Q2{"Stage rke2-images tarballs on every node?"}
    Q2 -- "Yes" --> B1["Place tarballs in /var/lib/rancher/rke2/agent/images/"]
    Q2 -- "No (pull system images from private registry)" --> B2["Set system-default-registry on servers only"]
    B1 --> V["Restart rke2-server / rke2-agent and verify certs.d/*/hosts.toml"]
    B2 --> V
```

### Step 1: Configure `/etc/rancher/rke2/registries.yaml` on Every Node

Place your mirror definitions and mirror credentials/TLS settings in `/etc/rancher/rke2/registries.yaml` on **every server and every agent node**. Server nodes in RKE2 are schedulable by default and run static control-plane pods (`etcd`, `kube-apiserver`, `kube-controller-manager`, `kube-scheduler`, `kube-proxy`), so they need the exact same `registries.yaml` as workers.

#### Option A: Explicit Mirrors for Public Registries (Recommended)

This configuration intercepts `docker.io`, `ghcr.io`, `quay.io`, and `registry.k8s.io` via an internal Harbor or OCI mirror while letting pods pull directly from internal registries such as `harbor.internal.corp` without extra mirror rules:

```yaml
# /etc/rancher/rke2/registries.yaml
mirrors:
  docker.io:
    endpoint:
      - "https://registry.internal.corp:5000"
  ghcr.io:
    endpoint:
      - "https://registry.internal.corp:5000"
    rewrite:
      "^(.*)": "ghcr-mirror/$1"
  quay.io:
    endpoint:
      - "https://registry.internal.corp:5000"
    rewrite:
      "^(.*)": "quay-mirror/$1"
  registry.k8s.io:
    endpoint:
      - "https://registry.internal.corp:5000"
    rewrite:
      "^(.*)": "k8s-mirror/$1"

configs:
  "registry.internal.corp:5000":
    auth:
      username: "rke2-puller"
      password: "replace-with-robot-token"
    tls:
      ca_file: "/etc/rancher/rke2/tls/internal-registry-ca.crt"
```

If your mirror is Harbor using per-registry proxy-cache projects on a custom URL path (for example `https://harbor.internal.corp/v2/dockerhub-proxy`), K3s's `normalizeEndpointAddress()` detects any path other than `""`, `"/"`, or `"/v2"` and automatically writes `override_path = true` into the generated `hosts.toml`.

#### Option B: Wildcard Catch-All Mirror (`"*"`)

If compliance policy mandates that **no unconfigured public registry can ever be dialed** even if a developer deploys a chart referencing `gcr.io` or `public.ecr.aws`, add the quoted `"*"` wildcard key:

```yaml
# /etc/rancher/rke2/registries.yaml
mirrors:
  docker.io:
    endpoint:
      - "https://registry.internal.corp:5000"
  "*":
    endpoint:
      - "https://registry.internal.corp:5000"

configs:
  "registry.internal.corp:5000":
    auth:
      username: "rke2-puller"
      password: "replace-with-robot-token"
    tls:
      ca_file: "/etc/rancher/rke2/tls/internal-registry-ca.crt"
```

Remember that `"*"` applies to every registry that lacks its own `certs.d/<host>` directory (containerd falls back to `certs.d/_default/hosts.toml` only when no exact host directory exists). If you also pull directly from a separate internal registry such as `artifacts.internal.corp`, exempt it by adding either a `configs."artifacts.internal.corp"` block with non-empty `tls:` or `auth:` settings, or a `mirrors."artifacts.internal.corp"` block with an explicit `endpoint: ["https://artifacts.internal.corp"]`. Do not leave the exemption empty: `getHostConfigs` prunes any host entry with zero mirror endpoints and no TLS/auth config (`if len(config.Endpoints) == 0 && !endpointHasConfig(config.Default)`), so an empty entry creates no `hosts.toml` and `_default` still hijacks it.

For deeper coverage of TLS certificates, authentication tokens, and Harbor proxy-cache layouts, see our sibling guides on [configuring an RKE2 private registry](https://oneuptime.com/blog/post/2026-03-20-rke2-private-registry/view) and [configuring RKE2 registry mirrors](https://oneuptime.com/blog/post/2026-03-20-rke2-registry-mirror/view).

### Step 2: Enable `disable-default-registry-endpoint: true` on Every Node

RKE2 reads `/etc/rancher/rke2/config.yaml` and `/etc/rancher/rke2/config.yaml.d/*.yaml` in alphabetical order. Using a dedicated drop-in file under `/etc/rancher/rke2/config.yaml.d/` keeps registry hardening isolated from node-specific tokens, TLS SANs, and join URLs managed by automation tools like Ansible.

Unlike `system-default-registry` (which is a server-only flag propagated to joining agents), **`disable-default-registry-endpoint` is a local node/containerd setting**. You must configure it on **every server node and every agent node**.

#### Server Node Configuration

```yaml
# /etc/rancher/rke2/config.yaml (server node)
token: "replace-with-cluster-secret"
tls-san:
  - "rke2-api.internal.corp"
system-default-registry: "registry.internal.corp:5000"
disable-default-registry-endpoint: true
```

#### Agent Node Configuration

```yaml
# /etc/rancher/rke2/config.yaml (agent node)
server: "https://rke2-api.internal.corp:9345"
token: "replace-with-cluster-secret"
disable-default-registry-endpoint: true
```

Notice that `system-default-registry` is intentionally omitted on the agent node. In `rancher/rke2/pkg/cli/cmds/agent.go`, `system-default-registry` is deprecated and hidden on agents because agents inherit it from the server during bootstrap (`pkg/executor/staticpod/staticpod.go`).

| Setting | Configured on `rke2-server`? | Configured on `rke2-agent`? | Propagated Server -> Agent? | Requires Service Restart? |
| :--- | :--- | :--- | :--- | :--- |
| `disable-default-registry-endpoint: true` | **Yes (required)** | **Yes (required)** | No (node-local containerd setting) | Yes (`rke2-server` / `rke2-agent`) |
| `/etc/rancher/rke2/registries.yaml` | **Yes (required)** | **Yes (required)** | No (must exist on every node) | Yes (`rke2-server` / `rke2-agent`) |
| `system-default-registry` | **Yes (server only)** | No (deprecated/hidden on agents) | Yes (agents fetch during bootstrap) | Yes |
| `embedded-registry: true` (Spegel) | **Yes (server only)** | No (cluster-wide setting) | Yes (requires `mirrors:` on each node) | Yes |

### Step 3: Restart RKE2 Services to Regenerate `hosts.toml`

RKE2 only renders `/var/lib/rancher/rke2/agent/etc/containerd/certs.d/*/hosts.toml` during startup (`SetupContainerdConfig`). Apply the change with a rolling restart, one node at a time, starting with servers and then agents:

```bash
# On each server node (one at a time, verifying etcd and node readiness between nodes):
sudo systemctl restart rke2-server

# On each agent node:
sudo systemctl restart rke2-agent
```

Wait until each node returns `Ready` before moving to the next host. Note that RKE2's `cleanContainerdHosts()` automatically removes stale `certs.d/*` subdirectories whose `hosts.toml` starts with `# File generated by rke2. DO NOT EDIT.` while leaving unmanaged manual directories untouched.

## Three Subtle Traps Verified in the RKE2 and K3s Source Code

Even experienced RKE2 operators get burned by three behaviors that are only obvious once you read the underlying Go code.

### Trap 1: Listing the Upstream Registry Under `configs:` Silently Re-Enables Fallback

Never put `docker.io`, `ghcr.io`, or `quay.io` under `configs:` when trying to attach TLS or credentials to your mirror. Always put the **mirror's own hostname and port** (`registry.internal.corp:5000`) under `configs:`.

Why does putting `docker.io` under `configs:` break `disable-default-registry-endpoint: true`? Look at `k3s-io/k3s/pkg/agent/containerd/config.go` (`getHostConfigs`):

```go
// k3s-io/k3s@3edc88564a66: pkg/agent/containerd/config.go (getHostConfigs, excerpt)
// 1. First loop: populates hosts[host] for every entry in configs:
for host, config := range registry.Configs {
    if c, err := defaultHostConfig(host, mirrorAddr, config); err != nil {
        logrus.Errorf("Failed to generate config for registry %s: %v", host, err)
    } else {
        if host == "*" {
            host = "_default"
        }
        hosts[host] = *c // Sets Default.URL = https://registry-1.docker.io/v2
    }
}

// 2. Second loop: processes mirrors:
for host, mirror := range registry.Mirrors {
    config, ok := hosts[host]
    if !ok {
        // noDefaultEndpoint ONLY runs inside this !ok branch!
        c, err := defaultHostConfig(host, mirrorAddr, configForHost(registry.Configs, host))
        if err != nil {
            logrus.Errorf("Failed to generate config for registry %s: %v", host, err)
            continue
        }
        if noDefaultEndpoint {
            c.Default = nil
        } else if host == "*" {
            c.Default = &templates.RegistryEndpoint{URL: &url.URL{}}
        }
        config = *c
    }
    ...
}
```

If `docker.io` appears under `configs:`, the first loop creates `hosts["docker.io"]` with `Default.URL = "https://registry-1.docker.io/v2"`. In the second loop, `ok` is `true`, so the entire `if !ok` block containing `if noDefaultEndpoint { c.Default = nil }` is **skipped**. The result is doubly broken:

1. Your mirror endpoint (`registry.internal.corp:5000`) looks up credentials under `configs["registry.internal.corp:5000"]`, so it never receives the TLS/auth you put under `configs["docker.io"]`.
2. `certs.d/docker.io/hosts.toml` still gets `server = "https://registry-1.docker.io/v2"`, quietly re-enabling upstream fallback despite `disable-default-registry-endpoint: true`.

### Trap 2: RKE2 Bootstrap (`rke2-runtime`) Uses `wharfie`, Not Containerd

Before embedded containerd even starts, RKE2's bootstrap stage (`rancher/rke2/pkg/bootstrap/bootstrap.go`, `Stage()`) extracts `kubelet`, `containerd`, `crictl`, and bundled Helm charts from `rancher/rke2-runtime:<version>`.

1. First, RKE2 checks `/var/lib/rancher/rke2/agent/images/` for a preloaded air-gap tarball (for example `rke2-images.linux-amd64.tar.zst`).
2. If no tarball contains the runtime image, RKE2 pulls it over the network using `github.com/rancher/wharfie` (`v0.7.1`), **not** containerd.
3. In `rancher/wharfie/pkg/registries/registries.go` (`getEndpoints`), `wharfie` **unconditionally appends the default upstream endpoint** for the image reference's registry even when `disable-default-registry-endpoint: true` is set:

```go
// rancher/wharfie v0.7.1: pkg/registries/registries.go
// always add the default endpoint
defaultURL, err := normalizeEndpointAddress(registry)
if err != nil {
    return nil, fmt.Errorf("failed to construct default endpoint for registry %s: %w", registry, err)
}
endpoints = append(endpoints, r.makeEndpoint(defaultURL, ref))
return endpoints, nil
```

To guarantee zero public egress during node bootstrap and upgrades as well as runtime pod pulls, always combine `disable-default-registry-endpoint: true` with at least one of:

- **`system-default-registry: "registry.internal.corp:5000"`** on RKE2 servers (so the runtime image reference itself resolves to `registry.internal.corp:5000/rancher/rke2-runtime:...`, making your internal registry the default endpoint for `wharfie`), and/or
- **Pre-staged air-gap image tarballs** in `/var/lib/rancher/rke2/agent/images/` (covered in our [RKE2 air-gapped installation guide](https://oneuptime.com/blog/post/2026-03-20-rke2-air-gapped-install/view)).

### Trap 3: External Container Runtimes Ignore `registries.yaml` and the Flag

If you pass `container-runtime-endpoint:` to run an external containerd or CRI-O daemon instead of RKE2's embedded containerd, K3s skips `containerd.SetupContainerdConfig()` completely (`pkg/agent/run.go`). In that architecture, neither `/etc/rancher/rke2/registries.yaml` nor `disable-default-registry-endpoint: true` has any effect; you must manage `/etc/containerd/certs.d/<registry>/hosts.toml` (omitting `server = ...`) directly on the host.

## Verifying Zero Upstream Fallback on Every Node

Do not assume the configuration worked just because existing cached pods are running. Verify three concrete artifacts on both a server node and an agent node.

### 1. Inspect Generated `hosts.toml` Files

Check every generated file under `/var/lib/rancher/rke2/agent/etc/containerd/certs.d/`:

```bash
sudo find /var/lib/rancher/rke2/agent/etc/containerd/certs.d -name 'hosts.toml' -print -exec cat {} \;
```

Compare what you want to see versus the unhardened default.

**Before (`disable-default-registry-endpoint: false`) - BAD for air-gap:**

```toml
# File generated by rke2. DO NOT EDIT.
server = "https://registry-1.docker.io/v2"
capabilities = ["pull", "resolve", "push"]

[host]

[host."https://registry.internal.corp:5000/v2"]
  capabilities = ["pull", "resolve"]
  ca = ["/etc/rancher/rke2/tls/internal-registry-ca.crt"]
```

**After (`disable-default-registry-endpoint: true`) - GOOD for air-gap:**

```toml
# File generated by rke2. DO NOT EDIT.

[host]

[host."https://registry.internal.corp:5000/v2"]
  capabilities = ["pull", "resolve"]
  ca = ["/etc/rancher/rke2/tls/internal-registry-ca.crt"]
```

For a mirrored registry with a rewrite rule (`ghcr.io`), confirm the `rewrite` subtable is present and there is still no top-level `server = ...` line:

```toml
# File generated by rke2. DO NOT EDIT.

[host]

[host."https://registry.internal.corp:5000/v2"]
  capabilities = ["pull", "resolve"]
  ca = ["/etc/rancher/rke2/tls/internal-registry-ca.crt"]
  [host."https://registry.internal.corp:5000/v2".rewrite]
    "^(.*)" = "ghcr-mirror/$1"
```

If you used the `"*"` wildcard catch-all mirror (Option B), inspect `/var/lib/rancher/rke2/agent/etc/containerd/certs.d/_default/hosts.toml`. Without `disable-default-registry-endpoint: true`, RKE2 writes `server = ""` at the top (which triggers containerd's automatic fallback to the original upstream host). With `disable-default-registry-endpoint: true`, `server = ""` disappears:

```toml
# File generated by rke2. DO NOT EDIT.

[host]

[host."https://registry.internal.corp:5000/v2"]
  capabilities = ["pull", "resolve"]
  ca = ["/etc/rancher/rke2/tls/internal-registry-ca.crt"]
```

Run a quick audit one-liner across a node to flag any mirrored registry (excluding your internal registry's own host directory) that still contains a top-level `server =` line:

```bash
sudo grep -rn '^server =' /var/lib/rancher/rke2/agent/etc/containerd/certs.d/ || echo "OK: no server = entries found"
```

Expected output when `registry.internal.corp:5000` is in `configs:`: you should **only** see `server = "https://registry.internal.corp:5000/v2"` inside `certs.d/registry.internal.corp:5000/hosts.toml` (which is your private registry itself), and **zero** `server =` lines inside `docker.io`, `ghcr.io`, `quay.io`, `registry.k8s.io`, or `_default`.

### 2. Trigger a Deliberate Mirror Miss and Prove Zero Outbound Traffic

Open two terminals on the node. In Terminal 1, watch for any outbound DNS queries or TCP packets to public registries:

```bash
# Terminal 1: capture DNS (UDP/TCP 53) and outbound HTTPS (TCP 443) excluding your internal mirror IP
MIRROR_IP="$(getent ahosts registry.internal.corp | awk 'NR==1 {print $1}')"
sudo tcpdump -nn -i any "(port 53 or (tcp port 443 and not host ${MIRROR_IP:?Failed to resolve registry.internal.corp}))"
```

In Terminal 2, pull a deliberately non-existent image tag from `docker.io` using RKE2's bundled `crictl` against RKE2's containerd socket (`/run/k3s/containerd/containerd.sock`). Passing `--runtime-endpoint` directly avoids needing `sudo -E`, which is often blocked on STIG-hardened hosts (alternatively, pass `--config /var/lib/rancher/rke2/agent/etc/crictl.yaml`):

```bash
# Terminal 2: force a mirror miss on docker.io
sudo /var/lib/rancher/rke2/bin/crictl \
  --runtime-endpoint unix:///run/k3s/containerd/containerd.sock \
  pull docker.io/library/airgap-fallback-check:missing-tag
```

What you should observe:

- `crictl pull` fails **immediately** (sub-second, not after a 30-second DNS/TCP timeout) with a `NotFound` error rather than an i/o timeout against `registry-1.docker.io`.
- Terminal 1 (`tcpdump`) shows **zero** DNS queries for `registry-1.docker.io` and **zero** TCP SYN packets to any external IP.

### 3. Inspect `/var/lib/rancher/rke2/agent/containerd/containerd.log`

Check containerd's log immediately after the negative pull test:

```bash
sudo tail -n 30 /var/lib/rancher/rke2/agent/containerd/containerd.log | grep -E "trying next host|fetch failed|airgap-fallback-check"
```

Compare the log wording from `core/remotes/docker/resolver.go`:

- **With fallback still enabled (broken):**
  ```text
  level=info msg="trying next host after status: 404 Not Found" host="registry.internal.corp:5000" method=HEAD url="https://registry.internal.corp:5000/v2/library/airgap-fallback-check/manifests/missing-tag?ns=docker.io"
  level=info msg="fetch failed" error="failed to do request: Head \"https://registry-1.docker.io/v2/library/airgap-fallback-check/manifests/missing-tag\": dial tcp: lookup registry-1.docker.io: i/o timeout" host="registry-1.docker.io" method=HEAD url="https://registry-1.docker.io/v2/library/airgap-fallback-check/manifests/missing-tag"
  ```
- **With fallback disabled (verified):**
  ```text
  level=info msg="fetch failed after status: 404 Not Found" host="registry.internal.corp:5000" method=HEAD url="https://registry.internal.corp:5000/v2/library/airgap-fallback-check/manifests/missing-tag?ns=docker.io"
  ```

Seeing `fetch failed after status: 404 Not Found` directly on `host="registry.internal.corp:5000"` - with no `trying next host` line and no `registry-1.docker.io` entry - proves containerd stopped at your mirror.

### Opt-In Exception: Allowing Fallback for a Single Registry

Because `disable-default-registry-endpoint: true` clears `c.Default` globally for mirrored registries, what if a semi-connected staging cluster wants strict no-fallback on `docker.io` and `ghcr.io`, while allowing fallback on one specific registry? Verified in K3s's unit tests (`pkg/agent/containerd/config_test.go`), you can explicitly append that upstream registry as the last item in its `endpoint:` list:

```yaml
# Semi-connected exception only (do NOT use in strict air-gap)
mirrors:
  docker.io:
    endpoint:
      - "https://registry.internal.corp:5000"
  quay.io:
    endpoint:
      - "https://registry.internal.corp:5000"
      - "https://quay.io"
```

When `disable-default-registry-endpoint: true` is active, K3s emits `https://quay.io/v2` as a second `[host."..."]` entry for `quay.io` only, while keeping `docker.io` strictly mirror-only.

## Troubleshooting Common Failure Modes

| Symptom | Root Cause | Fix & Verification |
| :--- | :--- | :--- |
| `docker.io/hosts.toml` still has `server = "https://registry-1.docker.io/v2"` even with flag set | Either `rke2-server` / `rke2-agent` was not restarted, flag was only set on servers and not agents, or `docker.io` was mistakenly listed under `configs:` | Move TLS/auth under `configs."registry.internal.corp:5000"`, ensure `disable-default-registry-endpoint: true` is on all nodes, restart RKE2, re-check `hosts.toml` |
| Unlisted registry (e.g., `gcr.io`) still triggers outbound firewall alerts | `disable-default-registry-endpoint: true` only covers registries listed in `mirrors:`; `gcr.io` has no mirror entry and no `"*"` wildcard | Add `gcr.io` explicitly under `mirrors:` or add `"*"` catch-all mirror, then restart RKE2 |
| Pulls to a second internal registry (`artifactory.internal.corp`) fail with `404` after adding `"*"` wildcard | `certs.d/_default/hosts.toml` catches every registry lacking its own directory and routes it to your mirror | Add either a non-empty `configs."artifactory.internal.corp"` (`tls:`/`auth:`) or `mirrors."artifactory.internal.corp"` with `endpoint: ["https://artifactory.internal.corp"]` so K3s generates a dedicated `certs.d/artifactory.internal.corp/hosts.toml` (empty entries are pruned) |
| Node fails to bootstrap during offline upgrade and logs `docker.io` timeout | `wharfie` pulled `rancher/rke2-runtime` before containerd started and fell back to `docker.io` | Set `system-default-registry` on servers and/or pre-stage `rke2-images*.tar.zst` in `/var/lib/rancher/rke2/agent/images/` |
| Mirror pulls fail with `x509: certificate signed by unknown authority` immediately after enabling the flag | Mirror TLS was always broken, but previously containerd silently succeeded via public upstream (in connected staging) or stalled retrying the blocked upstream | Inspect `containerd.log` for the exact TLS error; set `ca_file` under `configs."<mirror-host:port>".tls` |
| `crictl pull` works on servers but falls back on worker nodes | `disable-default-registry-endpoint: true` or `registries.yaml` missing on agent nodes | Deploy identical `registries.yaml` and `disable-default-registry-endpoint: true` drop-in to every agent and restart `rke2-agent` |

## Why This Matters for Air-Gapped Observability and Self-Hosted OneUptime

Air-gapped RKE2 clusters typically run mission-critical observability stacks - including self-hosted [OneUptime](https://oneuptime.com/docs/en/installation/air-gapped), which bundles its application services alongside PostgreSQL, ClickHouse, and Valkey via `air-gap.sh` into your internal OCI registry. When your monitoring stack itself depends on deterministic image pulls during a node replacement or registry incident:

- **Fail-fast diagnostics shorten MTTR:** If an upgrade misses a single ClickHouse or OpenTelemetry Collector tag in your internal registry, `disable-default-registry-endpoint: true` surfaces the `404 Not Found` from `registry.internal.corp:5000` in under a second instead of stalling behind blocked DNS/TCP retries to `docker.io`.
- **Clean security telemetry:** Your egress monitors and IDS dashboards stay free of false-positive public-registry connection alerts during routine pod restarts or Helm upgrades.
- **Resilient recovery:** Pair strict mirror-only pulling with an offline registry recovery runbook (see [Restore Air-Gapped Monitoring When the Private Registry Is Down](https://oneuptime.com/blog/post/2026-11-20-restore-air-gapped-monitoring-private-registry-down/view)) and optional cluster-wide `embedded-registry: true` (Spegel) peer sharing so nodes can still pull already-present images from healthy cluster peers even if your central registry goes offline temporarily. If you are designing multi-node offline cluster bootstraps on the K3s side of the stack as well, see our guide on [bootstrapping multi-node air-gapped K3s before Zarf init](https://oneuptime.com/blog/post/2026-12-04-bootstrap-multi-node-air-gapped-k3s-before-zarf-init/view).

## Production Rollout Checklist

Before signing off on an air-gapped RKE2 cluster for security accreditation or production workloads:

1. Confirm `/etc/rancher/rke2/registries.yaml` lists every required upstream registry (or `"*"`) under `mirrors:` and puts credentials/TLS **only** under the mirror's `host[:port]` key in `configs:`.
2. Confirm `disable-default-registry-endpoint: true` is present in `/etc/rancher/rke2/config.yaml` (or `/etc/rancher/rke2/config.yaml.d/`) on **all** server and agent nodes.
3. Confirm `system-default-registry` is set on server nodes (and/or `rke2-images*.tar.zst` tarballs are staged in `/var/lib/rancher/rke2/agent/images/`) so `wharfie` bootstrap never falls back to `docker.io`.
4. Restart `rke2-server` and `rke2-agent` one node at a time and verify zero upstream `server =` lines exist in `/var/lib/rancher/rke2/agent/etc/containerd/certs.d/*/hosts.toml`.
5. Run a negative `crictl pull` test while watching `tcpdump` and `/var/lib/rancher/rke2/agent/containerd/containerd.log` to prove zero outbound DNS/TCP packets leave the node.
