# Prevent Unqualified CRI-O Image Volumes from Pulling Unexpected Registries

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: CRI-O, Kubernetes, Air-Gapped, Security, Storage

Description: Stop unqualified Kubernetes OCI image-volume references in CRI-O from pulling from unexpected registries with ValidatingAdmissionPolicy, registries.conf drop-ins, and alias masking.

You deploy a Pod that mounts an OCI image as a read-only volume using `spec.volumes[].image.reference`, omit the registry hostname (for example `rhuss/caikit-flan-t5-small` or `config-bundle:v1`), and expect it to pull from Docker Hub or your internal mirror. Instead, `kubectl describe pod` reports an error against a completely different registry such as `quay.io` - or worse, CRI-O silently pulls an attacker-controlled or wrong-environment image from an unintended public registry.

This exact failure mode surfaced in [cri-o/cri-o#8780](https://github.com/cri-o/cri-o/issues/8780): a Pod mounted `reference: rhuss/caikit-flan-t5-small` without a registry prefix and failed with:

```text
Warning  Failed     6s (x2 over 19s)  kubelet
Failed to pull image "rhuss/caikit-flan-t5-small":
initializing source docker://quay.io/rhuss/caikit-flan-t5-small:latest:
reading manifest latest in quay.io/rhuss/caikit-flan-t5-small: unauthorized: access to the requested resource is not authorized
```

The cluster's `/etc/containers/registries.conf` looked empty, yet a drop-in file at `/etc/containers/registries.conf.d/crio.conf` had set `unqualified-search-registries = ["docker.io", "quay.io"]`. When the pull from `docker.io` failed (an `amd64`-only image on an `arm64` node), CRI-O silently fell through to `quay.io` and surfaced only the last error.

With Kubernetes OCI Image Volumes (KEP-4639) graduating from Alpha in `v1.31` to Beta in `v1.33`, default-enabled Beta in `v1.35`, and **GA (permanently locked on)** in `v1.36` (verified in Kubernetes `v1.37.3` `pkg/features/kube_features.go`), any Pod can now pull OCI images or artifacts through `spec.volumes[].image.reference`. Most legacy admission policies only inspect `spec.containers[].image`, leaving `spec.volumes[].image.reference` wide open.

```mermaid
flowchart TD
    A["Pod submits volumes[].image.reference: 'org/bundle:v1'"] --> B["Legacy Admission Policy (checks only containers[].image)"]
    B -->|"Bypassed - volumes[].image ignored"| C["Kubelet getImageVolumes() + applyDefaultImageTag()"]
    C -->|"Passes raw short name (no docker.io prefix)"| D["CRI-O PullImage -> shortnames.Resolve()"]
    D --> E{"Matches [aliases] in 000-shortnames.conf or cache?"}
    E -->|"Yes"| F["Resolves immediately to public registry alias"]
    E -->|"No"| G["Reads unqualified-search-registries from registries.conf + drop-ins"]
    G --> H{"short_name_mode and candidate count"}
    H -->|"Single USR (even if enforcing)"| I1["Silently resolves to that single registry"]
    H -->|"2+ USRs with permissive or disabled"| I2["Tries registry #1 -> on failure falls through to registry #2"]
    I1 --> J["Pulls from unexpected registry or surfaces only lastErr"]
    I2 --> J
```

This guide explains the exact code path across Kubernetes `v1.37.3`, CRI-O `v1.37.5`, and `go.podman.io/image/v5 v5.40.0`, exposes four non-obvious configuration traps that defeat naive fixes, and implements a three-layer defense using Kubernetes `ValidatingAdmissionPolicy`, hardened `registries.conf` drop-ins with alias masking, and automated node auditing plus OneUptime monitoring.

## Why Unqualified Image-Volume References Hit Unexpected Registries in CRI-O

Understanding why CRI-O resolves unqualified image volumes differently from Docker Engine or containerd requires tracing both kubelet and CRI-O's shared `containers/image` library (`go.podman.io/image/v5`, pinned at `v5.40.0` in CRI-O `v1.37.5`).

### Kubelet Deliberately Passes Raw Short Names to CRI-O

In Kubernetes `v1.37.3`, kubelet's `getImageVolumes()` (`pkg/kubelet/kuberuntime/kuberuntime_manager.go`) iterates `pod.Spec.Volumes` and calls `EnsureImageExists()` with `volume.Image.Reference`. Inside `pkg/kubelet/images/image_manager.go`, `applyDefaultImageTag()` appends `:latest` if neither a tag nor a digest is present, while explicitly avoiding `dockerref.WithTag()` so it does **not** prepend `docker.io/`:

- Input: `rhuss/caikit-flan-t5-small`
- Sent to CRI-O `ImageStatus` and `PullImage`: `rhuss/caikit-flan-t5-small:latest` (still unqualified)

Because kubelet leaves registry resolution entirely to the container runtime, CRI-O hands the string to `CandidatesForPotentiallyShortImageName()` (`internal/storage/image.go`), which calls `shortnames.Resolve()` from `go.podman.io/image/v5/pkg/shortnames`.

### How CRI-O Resolves Short Names (Step by Step)

In `go.podman.io/image/v5/pkg/shortnames/shortnames.go`, `parseUnnormalizedShortName()` checks the first slash-delimited component (`reference.Domain(named)`). A reference is treated as **fully qualified** only if that first component contains `.` or `:`, or equals `localhost`. Everything else is a short name and passes through the following resolution pipeline:

| Priority | Source Inspected by CRI-O | Behavior on Match | Security Risk |
| :--- | :--- | :--- | :--- |
| 1 | `/var/cache/containers/short-name-aliases.conf` | Resolves immediately to the cached target; skips `short_name_mode` and search registries | Stale manual `podman pull` prompts run as root silently pin public registries for CRI-O |
| 2 | `[aliases]` in `registries.conf` and drop-ins (for example `/usr/share/containers/registries.conf.d/000-shortnames.conf`) | Resolves immediately to the aliased public image (tags and digests are re-appended) | Distro `containers-common` packages ship 135+ public aliases (`alpine`, `centos`, `fedora`, `otel/opentelemetry-collector`) that bypass `unqualified-search-registries = []` |
| 3 | `unqualified-search-registries` (merged across main config + drop-ins) | Builds one pull candidate per registry in order; fails immediately only if the list is empty | A single remaining registry is allowed even in `enforcing` mode; multiple registries allow fallthrough when `short_name_mode = "disabled"` or on CRI-O `< v1.34` |
| 4 | `short_name_mode` (`crio.conf` vs `registries.conf`) | In non-TTY daemon mode, `enforcing` rejects only when 2+ candidates exist; `permissive` and `disabled` try all candidates | In `server/image_pull.go`, CRI-O loops through all candidates and returns only `lastErr`, hiding earlier registry failures |

### Four Traps That Defeat Naive CRI-O Fixes

Live verification against `go.podman.io/image/v5 v5.40.0` (the exact library pinned in CRI-O `v1.37.5`) and `quay.io/skopeo/stable` (`skopeo 1.25.1`) reveals four traps that repeatedly break node hardening in production:

#### Trap 1: Vendor Drop-Ins Under `/usr/share/containers/` Stay Active Even When `/etc/containers/` Looks Empty

In Fedora- and RHEL-derived distributions (`containers-common`), `/etc/containers/registries.conf` may be empty or absent while `/usr/share/containers/registries.conf.d/` silently ships two active files:

- `/usr/share/containers/registries.conf.d/00-vendor.conf` setting `unqualified-search-registries = ["registry.fedoraproject.org", "registry.access.redhat.com", "docker.io"]`
- `/usr/share/containers/registries.conf.d/000-shortnames.conf` defining 135 `[aliases]` pointing to `docker.io`, `quay.io`, `registry.fedoraproject.org`, `registry.opensuse.org`, and `public.ecr.aws`

Worse, because drop-in files are parsed **after** `/etc/containers/registries.conf`, writing `unqualified-search-registries = []` into `/etc/containers/registries.conf` alone gets overwritten right back by `00-vendor.conf`.

#### Trap 2: `99-disable-unqualified.conf` Sorts BEFORE `crio.conf` in ASCII Order

According to [containers-registries.conf(5)](https://github.com/containers/container-libs/blob/image/v5.40.0/image/docs/containers-registries.conf.5.md), all `.conf` drop-ins across rootful directories are deduplicated by basename and sorted alphanumerically in ASCII byte order. Because ASCII `'9'` (`0x39`, decimal 57) sorts **before** lowercase `'c'` (`0x63`, decimal 99), a file named `99-disable-unqualified.conf` loads **before** a package-shipped `crio.conf` (the exact filename from `cri-o#8780`):

```text
Load order:
  1. 000-shortnames.conf
  2. 99-disable-unqualified.conf   <- sets unqualified-search-registries = []
  3. crio.conf                     <- OVERWRITES it back to ["docker.io", "quay.io"]!
```

To guarantee your override loads last across all alphabetic package drop-ins, prefix it with `zzz-` (for example `zzz-99-disable-unqualified.conf`) and remove or mask `crio.conf`.

#### Trap 3: CRI-O `v1.34+` Ignores `short-name-mode` in `registries.conf` and Still Allows a Single Search Registry

Starting in CRI-O `v1.34.0` ([PR #9401](https://github.com/cri-o/cri-o/pull/9401), unchanged in `v1.37.5`), CRI-O introduced `[crio.image] short_name_mode` (default `"enforcing"`) and unconditionally populates `SystemContext.ShortNameMode` in `pkg/config/config.go` (`SetSystemContext()`). Because `sysregistriesv2.GetShortNameMode()` returns `*ctx.ShortNameMode` whenever non-nil, **`short-name-mode` in `/etc/containers/registries.conf` has no effect on CRI-O `v1.34+`** (though it still controls Podman, Buildah, and Skopeo).

Even with `short_name_mode = "enforcing"`, `shortnames.Resolve()` only rejects short names when **two or more** search registries exist:

```go
// go.podman.io/image/v5/pkg/shortnames/shortnames.go
// If we have only one candidate, there's no ambiguity.
if len(resolved.PullCandidates) == 1 {
    return resolved, nil
}
```

If a single entry such as `unqualified-search-registries = ["docker.io"]` remains configured, `enforcing` mode silently permits every unqualified image volume to pull from `docker.io`.

#### Trap 4: Digest-Pinned Short Names and OCI Artifacts Still Traverse Short-Name Resolution

Adding `@sha256:...` without a registry hostname (for example `rhuss/crio-mount-test@sha256:ea065f31...`) does **not** make a reference fully qualified: `parseUnnormalizedShortName()` sees domain `rhuss` (no `.`, no `:`, not `localhost`) and still routes it through `unqualified-search-registries`. Similarly, although CRI-O [PR #9639](https://github.com/cri-o/cri-o/pull/9639) dropped `unqualified-search-registries` for direct OCI artifact store lookups, a Kubernetes `PullImage` RPC calls `CandidatesForPotentiallyShortImageName()` **before** falling back to `artifactStore.Pull()` (`internal/storage/image.go`), so an unqualified OCI artifact volume reference still expands through aliases or search registries on pull.

```mermaid
flowchart TD
    S["shortnames.Resolve(ctx, imageRef)"] --> Q{"First path segment has '.', ':', or == 'localhost'?"}
    Q -->|"Yes (fully qualified)"| FQ["Use exact registry (subject to [[registry]] blocked/mirrors)"]
    Q -->|"No (short name)"| AL{"Alias in cache or [aliases]?"}
    AL -->|"Yes"| ALRES["Resolved immediately to alias target (bypasses enforcing and USRs)"]
    AL -->|"No"| USR{"Count of unqualified-search-registries"}
    USR -->|"0 (empty [])"| ERR0["ERROR: did not resolve to an alias and no unqualified-search registries defined"]
    USR -->|"1 registry"| ONE["ALLOWED even in enforcing mode (unambiguous single candidate)"]
    USR -->|"2+ registries"| MODE{"Effective short_name_mode (no TTY)"}
    MODE -->|"enforcing (CRI-O v1.34+ default)"| ERR2["ERROR: short name mode is enforcing, but image name returns ambiguous list"]
    MODE -->|"permissive or disabled"| FALL["Tries each registry in order; falls through on failure; returns only lastErr"]
```

The matrix below summarizes the exact outcomes verified live against `go.podman.io/image/v5 v5.40.0`:

| Effective `short_name_mode` | `unqualified-search-registries` | `000-shortnames.conf` Active? | Unqualified `org/vol:v1` Result | Aliased `alpine:3.21` Result |
| :--- | :--- | :--- | :--- | :--- |
| `disabled` or `permissive` (CRI-O `< v1.34`) | `["docker.io", "quay.io"]` | Yes | Tries `docker.io`, falls through to `quay.io` on error | Pulls `docker.io/library/alpine:3.21` via alias |
| `enforcing` (CRI-O `>= v1.34` default) | `["docker.io", "quay.io"]` | Yes | Rejected (`returns ambiguous list`) | **Still pulls `docker.io/library/alpine:3.21` via alias** |
| `enforcing` | `["docker.io"]` (single entry) | Yes | **Still pulls `docker.io/org/vol:v1` (unambiguous)** | **Still pulls `docker.io/library/alpine:3.21` via alias** |
| `enforcing` | `[]` (via `zzz-99-*.conf`) | Yes | Rejected (`no unqualified-search registries are defined`) | **Still pulls `docker.io/library/alpine:3.21` via alias** |
| `enforcing` | `[]` (via `zzz-99-*.conf`) | **Masked (empty)** | Rejected cleanly | Rejected cleanly |

## Three-Layer Defense-in-Depth Architecture

Relying on a single layer leaves blind spots: node-only configuration fails late at Pod scheduling time (producing `ErrImagePull` loops), while cluster admission alone cannot catch static Pods or nodes whose runtime config drifted after OS package updates. Combining all three layers closes every bypass path:

```mermaid
flowchart LR
    subgraph L1["Layer 1: Kubernetes API Server"]
        VAP["ValidatingAdmissionPolicy (CEL)"]
        VAP -->|"Inspects containers + initContainers + ephemeralContainers + volumes[].image.reference"| ADM["Rejects short names and non-approved registries before scheduling"]
    end
    subgraph L2["Layer 2: CRI-O Worker Nodes"]
        MASK["Mask 000-shortnames.conf + clear alias cache"]
        DROP["zzz-99-disable-unqualified.conf: USR=[] + blocked=true"]
        CRIO["crio.conf.d/99-short-name-mode.conf: enforcing + auto_reload"]
    end
    subgraph L3["Layer 3: Continuous Audit and OneUptime"]
        AUD["audit-crio-shortnames.sh (DaemonSet or Ansible check)"]
        OBS["OneUptime K8s + Logs Monitor (kubelet + CRI-O metrics and logs)"]
    end
    L1 --> L2 --> L3
```

Notice how each control covers gaps left by legacy container-only enforcement:

| Attack / Misconfiguration Vector | Container-Only Admission Policy | Layer 1: Image-Volume CEL Policy | Layer 2: Hardened CRI-O + `registries.conf` | Layer 3: Audit + OneUptime |
| :--- | :--- | :--- | :--- | :--- |
| Unqualified `volumes[].image.reference: "org/model:v1"` | Missed (bypass) | Blocked at API admission | Blocked (`no unqualified-search registries`) | Alerts on admission denial / pull error |
| Distro alias `volumes[].image.reference: "alpine:3.21"` | Missed (bypass) | Blocked at API admission | Blocked (`000-shortnames.conf` masked) | Detects unmasked vendor alias files |
| Digest without registry (`org/model@sha256:...`) | Missed (bypass) | Blocked at API admission | Blocked (`parseUnnormalizedShortName`) | Alerts on pull failure |
| Explicit public registry (`docker.io/...`, `quay.io/...`) | Only catches containers | Blocked by private registry allowlist | Blocked by `[[registry]] blocked = true` | Detects blocked-registry pull attempts |
| Static Pods bypassing API admission | N/A | Bypassed (kubelet local) | Blocked at CRI-O runtime | Caught by CRI-O failure metrics and logs |

## Layer 1: Reject Unqualified Image Volumes at Admission with ValidatingAdmissionPolicy

Kubernetes native `ValidatingAdmissionPolicy` (`admissionregistration.k8s.io/v1`, GA since Kubernetes `v1.30`) runs inside `kube-apiserver` with zero external webhook latency or availability risk. Using CEL `variables`, a single policy can inspect `containers`, `initContainers`, `ephemeralContainers`, **and** `volumes[].image.reference` simultaneously.

### Policy 1: Require Fully-Qualified Registry Hostnames on All Containers and Image Volumes

This policy enforces the same qualified-domain requirement used by `go.podman.io/image/v5/pkg/shortnames` while also rejecting malformed leading/trailing dots or colons: every image reference must include `/` and begin with a valid registry hostname (with optional `:port`) or `localhost`.

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: require-qualified-images-and-volumes
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
      - apiGroups: [""]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["pods", "pods/ephemeralcontainers"]
  variables:
    - name: allContainerImages
      expression: >-
        object.spec.containers.map(c, has(c.image) ? c.image : '') +
        (has(object.spec.initContainers) ? object.spec.initContainers.map(c, has(c.image) ? c.image : '') : []) +
        (has(object.spec.ephemeralContainers) ? object.spec.ephemeralContainers.map(c, has(c.image) ? c.image : '') : [])
    - name: allImageVolumeRefs
      expression: >-
        has(object.spec.volumes)
          ? object.spec.volumes
              .filter(v, has(v.image) && has(v.image.reference))
              .map(v, v.image.reference)
          : []
    - name: allImageRefs
      expression: "variables.allContainerImages + variables.allImageVolumeRefs"
  validations:
    - expression: >-
        variables.allImageRefs.all(ref,
          ref.contains('/') &&
          ref.split('/')[0].matches('^([a-zA-Z0-9]([a-zA-Z0-9-]*[a-zA-Z0-9])?(\\.[a-zA-Z0-9]([a-zA-Z0-9-]*[a-zA-Z0-9])?)+(:[0-9]+)?|localhost(:[0-9]+)?|[a-zA-Z0-9]([a-zA-Z0-9-]*[a-zA-Z0-9])?:[0-9]+)$')
        )
      message: >-
        All container images and OCI image-volume references (spec.volumes[].image.reference)
        must include an explicit registry hostname (for example registry.internal.corp/org/name:tag).
      reason: Invalid
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: require-qualified-images-and-volumes-binding
spec:
  policyName: require-qualified-images-and-volumes
  validationActions: ["Deny"]
  matchResources:
    namespaceSelector:
      matchExpressions:
        - key: kubernetes.io/metadata.name
          operator: NotIn
          values: ["kube-system"]
```

### Policy 2: Restrict Image Volumes to Approved Private Registries (With Optional Digest Pinning)

In regulated or air-gapped clusters, requiring a qualified hostname alone is not enough because a manifest could still write `docker.io/attacker/bundle:v1`. Add a second policy that restricts every container image and image-volume reference to your private registry allowlist (requiring the trailing `/` so `registry.internal.corp.evil.com/...` cannot spoof the prefix) and enforces immutable `@sha256:` digests on image volumes (accepting both `@sha256:...` and `:tag@sha256:...` syntax):

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: restrict-image-volumes-private-registry
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
      - apiGroups: [""]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["pods", "pods/ephemeralcontainers"]
  variables:
    - name: allowedPrefixes
      expression: "['registry.internal.corp/']"
    - name: allImageRefs
      expression: >-
        object.spec.containers.map(c, has(c.image) ? c.image : '') +
        (has(object.spec.initContainers) ? object.spec.initContainers.map(c, has(c.image) ? c.image : '') : []) +
        (has(object.spec.ephemeralContainers) ? object.spec.ephemeralContainers.map(c, has(c.image) ? c.image : '') : []) +
        (has(object.spec.volumes)
          ? object.spec.volumes
              .filter(v, has(v.image) && has(v.image.reference))
              .map(v, v.image.reference)
          : [])
  validations:
    - expression: >-
        variables.allImageRefs.all(ref,
          variables.allowedPrefixes.exists(prefix, ref.startsWith(prefix))
        )
      message: >-
        Every container image and spec.volumes[].image.reference must pull from an approved
        private registry prefix (registry.internal.corp/).
      reason: Forbidden
    - expression: >-
        !has(object.spec.volumes) ||
        object.spec.volumes
          .filter(v, has(v.image) && has(v.image.reference))
          .all(v, v.image.reference.matches('^registry\\.internal\\.corp/[a-z0-9]+(([.]|_|__|-+)[a-z0-9]+)*(/[a-z0-9]+(([.]|_|__|-+)[a-z0-9]+)*)*(:[A-Za-z0-9_][A-Za-z0-9._-]{0,127})?@sha256:[0-9a-f]{64}$'))
      message: >-
        OCI image volumes must be pinned to an immutable @sha256 digest in registry.internal.corp/.
      reason: Invalid
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: restrict-image-volumes-private-registry-binding
spec:
  policyName: restrict-image-volumes-private-registry
  validationActions: ["Deny"]
  matchResources:
    namespaceSelector:
      matchExpressions:
        - key: kubernetes.io/metadata.name
          operator: NotIn
          values: ["kube-system"]
```

> **Rollout tip:** Start with `validationActions: ["Warn", "Audit"]` for 48 hours to discover legacy charts still using short names before switching to `["Deny"]`. The CEL expressions above were validated live against `github.com/google/cel-go v0.25.0` across 22 Pod fixtures, including Pods with no `volumes` field, non-image `emptyDir`/`configMap` volumes, tag+digest references (`:v1@sha256:...`), digest-only short names (`rhuss/crio-mount-test@sha256:...`), dotted repository short names (`myorg/app.v1:1.0`), prefix-spoofing domains (`registry.internal.corp.evil.com/...`), malformed leading dots/colons or path-traversal segments (`./evil:latest`, `:5000/evil`, `../`), and unqualified `initContainers` and `ephemeralContainers`.

### Test Admission Enforcement with Server-Side Dry Run

Verify that an unqualified image-volume reference is rejected immediately by the API server while a fully qualified, digest-pinned reference succeeds:

```bash
# Expected: DENIED by ValidatingAdmissionPolicy before scheduling
kubectl apply --dry-run=server -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: unqualified-image-volume-test
  namespace: default
spec:
  containers:
    - name: app
      image: registry.internal.corp/apps/api:v1.2.0
      volumeMounts:
        - name: model-volume
          mountPath: /mnt/models
  volumes:
    - name: model-volume
      image:
        reference: rhuss/caikit-flan-t5-small
        pullPolicy: IfNotPresent
EOF

# Expected: ALLOWED (configured dry run)
kubectl apply --dry-run=server -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: qualified-image-volume-test
  namespace: default
spec:
  containers:
    - name: app
      image: registry.internal.corp/apps/api:v1.2.0
      volumeMounts:
        - name: model-volume
          mountPath: /mnt/models
  volumes:
    - name: model-volume
      image:
        reference: registry.internal.corp/models/flan-t5@sha256:ea065f31450a3f06173bd023c5debd007e00d512b18d34d9ce39fee4bf9ced25
        pullPolicy: IfNotPresent
EOF
```

## Layer 2: Harden CRI-O and `containers-registries.conf` on Every Worker Node

Cluster admission protects API-managed Pods, but worker-node hardening guarantees that static Pods, excluded system namespaces (`kube-system`), and direct `crictl pull` operations cannot resolve unqualified names to public registries either.

### Step 1: Mask Vendor Short-Name Aliases and Clear the Root Alias Cache

For root (UID 0, which CRI-O runs as), `containers-registries.conf(5)` searches drop-in directories in this exact precedence order: `/root/.config/containers/registries.conf.d/` (when `$HOME=/root`), `/etc/containers/registries.rootful.conf.d/`, `/etc/containers/registries.conf.d/`, `/usr/share/containers/registries.rootful.conf.d/`, and `/usr/share/containers/registries.conf.d/`. Placing an empty file (or a symlink to `/dev/null`) with the same basename in `/etc/containers/registries.rootful.conf.d/` **masks** the vendor file cleanly across `dnf`/`apt` package upgrades.

First inspect all existing main configs, drop-in files, and alias caches on a node:

```bash
ls -la \
  /root/.config/containers/registries.conf \
  /root/.config/containers/registries.conf.d \
  /etc/containers/registries.conf \
  /etc/containers/registries.rootful.conf.d \
  /etc/containers/registries.conf.d \
  /usr/share/containers/registries.rootful.conf.d \
  /usr/share/containers/registries.conf.d \
  /var/cache/containers/short-name-aliases.conf 2>/dev/null || true
```

Mask `000-shortnames.conf` (and any other vendor alias drop-in such as `001-rhel-shortnames.conf`) in `/etc/containers/registries.rootful.conf.d/`, and clear any machine-generated root alias cache:

```bash
sudo install -d -m 0755 /etc/containers/registries.rootful.conf.d

# Mask /etc/containers/registries.conf.d/000-shortnames.conf AND
# /usr/share/containers/registries.conf.d/000-shortnames.conf for rootful CRI-O
sudo tee /etc/containers/registries.rootful.conf.d/000-shortnames.conf >/dev/null <<'EOF'
# Intentionally empty to mask vendor-shipped short-name aliases for CRI-O
EOF

# If your distro also ships RHEL or custom alias files, mask them with the exact same basename:
# sudo tee /etc/containers/registries.rootful.conf.d/001-rhel-shortnames.conf >/dev/null <<< "# Masked"

# Remove any cached root aliases created by interactive podman/buildah pulls
sudo rm -f /var/cache/containers/short-name-aliases.conf
```

### Step 2: Disable `unqualified-search-registries` with a `zzz-` Drop-In and Block Public Registries

Create `/etc/containers/registries.conf.d/zzz-99-disable-unqualified.conf` so it sorts **after** both numeric drop-ins (`00-vendor.conf`) and lowercase alphabetic drop-ins (`crio.conf`):

```toml
# /etc/containers/registries.conf.d/zzz-99-disable-unqualified.conf
# Disable all unqualified registry fallback for CRI-O, Podman, and Skopeo.
unqualified-search-registries = []
short-name-mode = "enforcing"

# Air-gapped defense-in-depth: explicitly block public registries even if referenced by FQDN.
[[registry]]
location = "docker.io"
blocked = true

[[registry]]
location = "quay.io"
blocked = true

[[registry]]
location = "registry.fedoraproject.org"
blocked = true

[[registry]]
location = "registry.access.redhat.com"
blocked = true

[[registry]]
location = "ghcr.io"
blocked = true

[[registry]]
location = "gcr.io"
blocked = true

[[registry]]
location = "registry.k8s.io"
blocked = true
```

If your cluster still runs legacy manifests that have not yet migrated to fully-qualified names, avoid multi-registry search lists. As a **temporary** transition step only, set a single deterministic internal registry instead of an empty list:

```toml
# Temporary migration fallback ONLY - prefer unqualified-search-registries = []
unqualified-search-registries = ["registry.internal.corp"]
short-name-mode = "enforcing"
```

When `blocked = true` is configured, even an explicit fully-qualified pull to a blocked registry fails immediately before touching the network (verified live with `skopeo 1.25.1` using the same `containers/image` configuration parser):

```text
Error: parsing image name "docker://quay.io/rhuss/caikit-flan-t5-small:latest": registry quay.io is blocked in one of ["/root/.config/containers/registries.conf" "/etc/containers/registries.conf" "/usr/share/containers/registries.conf" ...]
```

For completely disconnected clusters where you load tarballs directly into CRI-O's local store without a registry, see [How to Import Offline Image Archives into CRI-O Image Store](https://oneuptime.com/blog/post/2026-12-04-import-offline-image-archives-cri-o-image-store/view). If you also operate RKE2 clusters with `containerd`, the companion mirror-fallback controls are covered in [How to Disable Default Registry Fallback for Mirrored Registries in Air-Gapped RKE2](https://oneuptime.com/blog/post/2026-12-04-disable-default-registry-fallback-mirrored-registries-air-gapped-rke2/view) and [How to Verify RKE2 Uses Your Private Mirror Instead of docker.io](https://oneuptime.com/blog/post/2026-12-04-verify-rke2-uses-private-mirror-image-names-docker-io/view).

### Step 3: Enforce `short_name_mode` and Auto-Reload in CRI-O Configuration

Add a drop-in under `/etc/crio/crio.conf.d/` to lock CRI-O's own `short_name_mode` to `"enforcing"` (preventing any node config drift back to `"disabled"`) and enable automatic registry reload when `.conf` drop-ins change under `/etc/containers/registries.conf.d/`:

```toml
# /etc/crio/crio.conf.d/99-short-name-mode.conf
[crio.image]
# Valid values in CRI-O v1.34+ (including v1.37.5): "enforcing" or "disabled"
short_name_mode = "enforcing"
auto_reload_registries = true
```

Restart CRI-O so both `short_name_mode` and `auto_reload_registries` take effect (in CRI-O `v1.37.5`, `systemctl reload crio` / `SIGHUP` reloads `registries.conf` via `ReloadRegistries()` in `pkg/config/reload.go`, but does **not** reload `short_name_mode` or start the `auto_reload_registries` watcher; similarly, `auto_reload_registries` watches `/etc/containers/registries.conf.d/` for `.conf` changes, so later edits under `/etc/containers/registries.rootful.conf.d/` require `systemctl reload crio` or a restart). Then verify the active runtime settings using `crio status config`:

```bash
sudo systemctl restart crio

# Confirm effective CRI-O image configuration
sudo crio status config | grep -E "short_name_mode|auto_reload_registries|oci_artifact_mount_support"

# Negative test: confirm an unqualified pull fails immediately without contacting any public registry
sudo crictl pull rhuss/caikit-flan-t5-small || true
sudo crictl pull alpine:3.21 || true
```

With both `zzz-99-disable-unqualified.conf` and the masked `000-shortnames.conf` active, CRI-O rejects both `rhuss/caikit-flan-t5-small` and `alpine:3.21` locally with:

```text
short-name "alpine:3.21" did not resolve to an alias and no unqualified-search registries are defined in "/etc/containers/registries.conf.d/zzz-99-disable-unqualified.conf"
```

## Layer 3: Audit Every CRI-O Node and Monitor Rejections in OneUptime

OS upgrades and Ansible playbooks frequently reintroduce drop-in files under `/etc/containers/registries.conf.d/` or `/usr/share/containers/registries.conf.d/`. Running an automated audit across every worker node catches configuration drift before a workload pulls from an unintended registry.

### Automated Node Audit Script (`audit-crio-shortnames.sh`)

Unlike a naive `grep`, the script below mirrors the exact rootful drop-in precedence, basename masking, ASCII sort order, alias cache lookup, and CRI-O `crio.conf.d` override rules from `containers/image` and CRI-O `v1.37.5` (requires Python 3.11+ for standard-library `tomllib`):

```bash
#!/usr/bin/env bash
set -euo pipefail

# Audit effective CRI-O and containers-registries.conf(5) short-name settings
# on a Kubernetes worker node (respecting rootful drop-in precedence and ASCII sort order).
# Optional argument: root directory prefix for offline/mock testing (default: /).
ROOT_PREFIX="${1:-}"
ROOT_PREFIX="${ROOT_PREFIX%/}"

python3 - "$ROOT_PREFIX" <<'PY'
import os
import sys
import tomllib

root = sys.argv[1]

def p(path: str) -> str:
    return root + path if root else path

def is_readable_file(path: str) -> bool:
    # Matches Go configfile.Read (!entry.IsDir()): accepts regular files and /dev/null symlinks.
    return os.path.exists(path) and not os.path.isdir(path)

issues = []

# 1. Main registries.conf (first existing wins, per containers-registries.conf(5))
main_candidates = [
    p("/root/.config/containers/registries.conf"),
    p("/etc/containers/registries.conf"),
    p("/usr/share/containers/registries.conf"),
]
load_order = []
for cand in main_candidates:
    if is_readable_file(cand):
        load_order.append(cand)
        break

# 2. Rootful drop-in directories in exact containers/image precedence order
dropin_dirs = [
    p("/root/.config/containers/registries.conf.d"),
    p("/etc/containers/registries.rootful.conf.d"),
    p("/etc/containers/registries.conf.d"),
    p("/usr/share/containers/registries.rootful.conf.d"),
    p("/usr/share/containers/registries.conf.d"),
]

seen_basenames = {}
for d in dropin_dirs:
    if not os.path.isdir(d):
        continue
    for entry in os.listdir(d):
        if not entry.endswith(".conf"):
            continue
        full = os.path.join(d, entry)
        if is_readable_file(full) and entry not in seen_basenames:
            seen_basenames[entry] = full

# Sort drop-ins by ASCII basename (same byte order as Go's configfile.Read)
for base in sorted(seen_basenames.keys()):
    load_order.append(seen_basenames[base])

effective_usrs = []
usr_origin = "(none)"
effective_reg_mode = "permissive (default)"
aliases = {}
registries_by_prefix = {}

print("=== Effective containers-registries.conf(5) Load Order ===")
for cfg_path in load_order:
    print(f"  -> {cfg_path}")
    with open(cfg_path, "rb") as f:
        data = tomllib.load(f)

    if "unqualified-search-registries" in data:
        effective_usrs = list(data["unqualified-search-registries"])
        usr_origin = cfg_path
    elif "registries" in data and isinstance(data["registries"], dict):
        search_tbl = data["registries"].get("search", {})
        if isinstance(search_tbl, dict) and "registries" in search_tbl:
            effective_usrs = list(search_tbl["registries"])
            usr_origin = cfg_path

    if "short-name-mode" in data and data["short-name-mode"]:
        effective_reg_mode = f"{data['short-name-mode']} ({cfg_path})"

    for alias_name, target in data.get("aliases", {}).items():
        if target == "":
            aliases.pop(alias_name, None)
        else:
            aliases[alias_name] = (target, cfg_path)

    for reg in data.get("registry", []):
        loc = reg.get("prefix") or reg.get("location")
        if loc:
            registries_by_prefix[loc] = reg

blocked_registries = sorted(
    loc for loc, reg in registries_by_prefix.items() if reg.get("blocked") is True
)

# 3. Check machine-generated root alias cache (/var/cache/containers/short-name-aliases.conf)
cache_path = p("/var/cache/containers/short-name-aliases.conf")
if is_readable_file(cache_path):
    with open(cache_path, "rb") as f:
        cache_data = tomllib.load(f)
    for alias_name, target in cache_data.get("aliases", {}).items():
        if target == "":
            aliases.pop(alias_name, None)
        else:
            aliases[alias_name] = (target, cache_path)

# 4. Check CRI-O [crio.image] short_name_mode (overrides registries.conf in CRI-O >= v1.34)
crio_files = []
crio_main = p("/etc/crio/crio.conf")
if is_readable_file(crio_main):
    crio_files.append(crio_main)
crio_dropin = p("/etc/crio/crio.conf.d")
if os.path.isdir(crio_dropin):
    for dirpath, _, filenames in os.walk(crio_dropin):
        for entry in filenames:
            full = os.path.join(dirpath, entry)
            if is_readable_file(full):
                crio_files.append(full)
    crio_files[1 if is_readable_file(crio_main) else 0:] = sorted(
        crio_files[1 if is_readable_file(crio_main) else 0:]
    )

effective_crio_mode = "enforcing (CRI-O v1.34+ default)"
for cf in crio_files:
    with open(cf, "rb") as f:
        cdata = tomllib.load(f)
    img_cfg = cdata.get("crio", {}).get("image", {})
    if "short_name_mode" in img_cfg:
        mode_val = img_cfg["short_name_mode"] or "enforcing"
        effective_crio_mode = f"{mode_val} ({cf})"

print("\n=== Effective Resolution Summary ===")
print(f"  unqualified-search-registries : {effective_usrs} (from {usr_origin})")
print(f"  registries.conf short-name-mode: {effective_reg_mode}")
print(f"  CRI-O crio.image.short_name_mode: {effective_crio_mode}")
print(f"  Active [aliases] count        : {len(aliases)}")
print(f"  Blocked [[registry]] entries  : {blocked_registries}")

if effective_usrs:
    issues.append(
        f"unqualified-search-registries is non-empty ({effective_usrs}) via {usr_origin}"
    )
if effective_crio_mode.startswith("disabled"):
    issues.append(f"CRI-O short_name_mode is disabled ({effective_crio_mode})")
if aliases:
    sample = list(aliases.items())[:5]
    sample_str = ", ".join(f"{k}->{v[0]} ({v[1]})" for k, v in sample)
    issues.append(
        f"{len(aliases)} active short-name alias(es) can bypass unqualified-search-registries (e.g. {sample_str})"
    )

print("\n=== Audit Verdict ===")
if issues:
    print(f"FAIL: {len(issues)} issue(s) found:")
    for idx, msg in enumerate(issues, 1):
        print(f"  {idx}. {msg}")
    sys.exit(1)

print("PASS: Unqualified image-volume short names cannot silently resolve to unexpected registries.")
PY
```

Running `audit-crio-shortnames.sh` on a misconfigured node immediately exposes the `99-` vs `crio.conf` ASCII sorting trap, disabled CRI-O short-name enforcement, and unmasked vendor aliases:

```text
=== Effective containers-registries.conf(5) Load Order ===
  -> /usr/share/containers/registries.conf.d/000-shortnames.conf
  -> /etc/containers/registries.conf.d/99-disable-unqualified.conf
  -> /etc/containers/registries.conf.d/crio.conf

=== Effective Resolution Summary ===
  unqualified-search-registries : ['docker.io', 'quay.io'] (from /etc/containers/registries.conf.d/crio.conf)
  registries.conf short-name-mode: permissive (default)
  CRI-O crio.image.short_name_mode: disabled (/etc/crio/crio.conf.d/99-custom.conf)
  Active [aliases] count        : 2
  Blocked [[registry]] entries  : []

=== Audit Verdict ===
FAIL: 3 issue(s) found:
  1. unqualified-search-registries is non-empty (['docker.io', 'quay.io']) via /etc/containers/registries.conf.d/crio.conf
  2. CRI-O short_name_mode is disabled (disabled (/etc/crio/crio.conf.d/99-custom.conf))
  3. 2 active short-name alias(es) can bypass unqualified-search-registries (...)
```

After applying Layer 2 (`zzz-99-disable-unqualified.conf`, masked `000-shortnames.conf`, and `crio.conf.d/99-short-name-mode.conf`), the audit exits `0`:

```text
=== Effective Resolution Summary ===
  unqualified-search-registries : [] (from /etc/containers/registries.conf.d/zzz-99-disable-unqualified.conf)
  registries.conf short-name-mode: enforcing (/etc/containers/registries.conf.d/zzz-99-disable-unqualified.conf)
  CRI-O crio.image.short_name_mode: enforcing (/etc/crio/crio.conf.d/99-short-name-mode.conf)
  Active [aliases] count        : 0
  Blocked [[registry]] entries  : ['docker.io', 'gcr.io', 'ghcr.io', 'quay.io', 'registry.access.redhat.com', 'registry.fedoraproject.org', 'registry.k8s.io']

=== Audit Verdict ===
PASS: Unqualified image-volume short names cannot silently resolve to unexpected registries.
```

### Monitoring Image-Volume Pulls and Policy Rejections in OneUptime

Once enforcement is enabled, you want immediate visibility whenever a deployment attempts to use an unqualified image volume or a node drifts into fallback resolution. Both kubelet (`v1.37.3`) and CRI-O (`v1.37.5`) expose concrete signals you can collect into a self-hosted or [air-gapped OneUptime deployment](https://oneuptime.com/docs/en/installation/air-gapped):

1. **Kubernetes & CRI-O Metrics via [OneUptime Kubernetes Monitor](https://oneuptime.com/docs/en/monitor/kubernetes-monitor):**
   - **Short-name rejections at `ImageStatus` / `PullImage`:** In CRI-O `v1.37.5` (`server/image_pull.go` and `server/image_status.go`), `CandidatesForPotentiallyShortImageName()` returns before `pullImageCandidate()` runs, so short-name rejections increment CRI-O's `container_runtime_crio_operations_errors_total{operation=~"PullImage|ImageStatus"}` (via `internal/log/interceptors/interceptors.go`) and kubelet's `kubelet_runtime_operations_errors_total{operation_type=~"pull_image|image_status"}`.
   - **Blocked public-registry and upstream pull errors:** Track CRI-O's `container_runtime_crio_image_pulls_failure_total` (labeled by `error`) alongside `container_runtime_crio_image_pulls_success_total` to catch explicit pulls hitting `blocked = true` registries (`error="UNKNOWN"`) as well as registry auth or 404 failures.
   - **Image-volume mount failures:** Track kubelet's native ImageVolume mount counters (`kubelet_image_volume_mounted_errors_total` compared to `kubelet_image_volume_requested_total` and `kubelet_image_volume_mounted_succeed_total` in `pkg/kubelet/metrics/metrics.go`) to catch container-creation mount errors (`ErrImageVolumeMountFailed`) after an image volume has been pulled.
2. **CRI-O Journal Logs via [OneUptime Logs Monitor](https://oneuptime.com/docs/en/monitor/logs-monitor):**
   - Forward `crio` systemd journal logs (via OpenTelemetry Collector `journald` receiver) into OneUptime and create alerts on these exact CRI-O / `containers/image` log messages:
     - **Unexpected fallback still happening (drift alert):** `using unqualified-search registries` or `Resolved "` + `as an alias` (if either string appears in production logs after hardening, a node still has an active search registry or unmasked alias file!).
     - **Blocked short-name or registry attempts (security / rollout alert):** `did not resolve to an alias and no unqualified-search registries are defined`, `short name mode is enforcing`, or `is blocked in one of`.

```promql
# Alert when CRI-O rejects unqualified short names during ImageStatus or PullImage RPCs
# (assumes standard Prometheus/OTel node relabeling adds the `node` label)
sum by (node, operation) (increase(container_runtime_crio_operations_errors_total{operation=~"PullImage|ImageStatus"}[10m])) > 0

# Alert when resolved image pulls fail (including explicit pulls to blocked=true registries)
sum by (node, error) (increase(container_runtime_crio_image_pulls_failure_total[10m])) > 0

# Alert when OCI image-volume mount errors spike on any CRI-O node
sum by (node) (rate(kubelet_image_volume_mounted_errors_total[5m])) > 0
```

## Troubleshooting Common Image-Volume Resolution Errors

When migrating existing workloads onto hardened CRI-O nodes, use the decision tree and error lookup table below to isolate whether a rejection originated at Kubernetes admission, CRI-O short-name resolution, or blocked-registry enforcement.

```mermaid
flowchart TD
    E["Pod fails with admission error or ErrImagePull on image volume"] --> T1{"Rejected before Pod creation (kubectl / controller error)?"}
    T1 -->|"Yes"| F1["Layer 1 ValidatingAdmissionPolicy rejected short name or non-private registry -> qualify reference and pin @sha256"]
    T1 -->|"No (Pod scheduled, ErrImagePull)"| T2{"Check kubectl describe pod and journalctl -u crio"}
    T2 -->|"short name mode is enforcing ... ambiguous list"| F2["CRI-O v1.34+ enforcing with 2+ search registries -> qualify Pod ref and set USR=[]"]
    T2 -->|"did not resolve to an alias and no USRs"| F3["Hardened node rejected short name -> update Pod volumes[].image.reference to FQDN"]
    T2 -->|"registry X is blocked"| F4["Explicit public registry blocked by [[registry]] rule -> mirror artifact to private registry"]
    T2 -->|"unauthorized / manifest unknown on unexpected registry"| F5["Node still has multi-registry fallback or alias -> run audit-crio-shortnames.sh and apply Layer 2"]
```

| Exact Error Message | Where It Comes From | Root Cause & Exact Fix |
| :--- | :--- | :--- |
| `All container images and OCI image-volume references ... must include an explicit registry hostname` | Kubernetes API server (`ValidatingAdmissionPolicy`) | `spec.volumes[].image.reference` omitted a registry domain. Rewrite to `registry.internal.corp/org/name:tag` (or `@sha256:...`). |
| `short name mode is enforcing, but image name <ref> returns ambiguous list` | CRI-O `v1.34+` (`internal/storage/image.go`) | Node still has 2+ entries in `unqualified-search-registries` and CRI-O `short_name_mode = "enforcing"`. Qualify the Pod reference and deploy `zzz-99-disable-unqualified.conf` with `unqualified-search-registries = []`. |
| `short-name "<ref>" did not resolve to an alias and no unqualified-search registries are defined in "<path>"` | `go.podman.io/image/v5` (`shortnames.go`) | Hardened node working as intended: an unqualified reference (including `org/repo@sha256:...` without a registry) was rejected. Add the private registry hostname to `spec.volumes[].image.reference`. |
| `registry <host> is blocked in one of [...]` | `go.podman.io/image/v5` (`sysregistriesv2`) | A Pod explicitly referenced a blocked public registry (such as `docker.io` or `quay.io`). Mirror the OCI image or artifact to your internal registry and update the manifest. |
| `initializing source docker://quay.io/...: unauthorized` (when expecting `docker.io` or private mirror) | CRI-O `< v1.34` or `short_name_mode = "disabled"` (`server/image_pull.go`) | First search registry failed (for example architecture mismatch, 404, or rate limit) and CRI-O silently fell through to the next entry in `unqualified-search-registries`, surfacing only `lastErr`. Run `audit-crio-shortnames.sh` and apply Layer 2. |

## Rollout Checklist

Before enforcing strict short-name rejection cluster-wide:

1. Deploy `require-qualified-images-and-volumes` and `restrict-image-volumes-private-registry` in `["Warn", "Audit"]` mode first, and scan all existing manifests and Helm charts for `volumes[].image.reference`.
2. Run `audit-crio-shortnames.sh` across every CRI-O worker node to identify hidden `/usr/share/containers/registries.conf.d/` vendor files, lowercase drop-ins like `crio.conf`, and stale `/var/cache/containers/short-name-aliases.conf` entries.
3. Mask `000-shortnames.conf` in `/etc/containers/registries.rootful.conf.d/`, clear `/var/cache/containers/short-name-aliases.conf`, and deploy `/etc/containers/registries.conf.d/zzz-99-disable-unqualified.conf` with `unqualified-search-registries = []` and public `[[registry]] blocked = true` blocks.
4. Lock `[crio.image]` `short_name_mode = "enforcing"` and `auto_reload_registries = true` in `/etc/crio/crio.conf.d/99-short-name-mode.conf`, restart `crio`, and verify via `crio status config`.
5. Switch both `ValidatingAdmissionPolicyBinding` objects to `validationActions: ["Deny"]`.
6. Configure OneUptime alerts on `container_runtime_crio_operations_errors_total{operation=~"PullImage|ImageStatus"}`, `container_runtime_crio_image_pulls_failure_total`, `kubelet_image_volume_mounted_errors_total`, and CRI-O `unqualified-search registries` / `as an alias` journal log patterns so any future node drift is caught immediately.

## References

- [CRI-O Issue #8780: Default registry when using image volumes](https://github.com/cri-o/cri-o/issues/8780)
- [CRI-O PR #9401: Enable shortname enforcement by default (CRI-O v1.34+)](https://github.com/cri-o/cri-o/pull/9401)
- [CRI-O PR #9639: Drop unqualified-search-registries support for artifacts](https://github.com/cri-o/cri-o/pull/9639)
- [containers-registries.conf(5) Specification (containers/container-libs image/v5.40.0)](https://github.com/containers/container-libs/blob/image/v5.40.0/image/docs/containers-registries.conf.5.md)
- [containers/image shortnames.go Implementation (image/v5.40.0)](https://github.com/containers/container-libs/blob/image/v5.40.0/image/pkg/shortnames/shortnames.go)
- [Upstream Vendor Short-Name Alias Table (containers/shortnames)](https://github.com/containers/shortnames/blob/main/shortnames.conf)
- [Kubernetes Documentation: Use an Image Volume With a Pod](https://kubernetes.io/docs/tasks/configure-pod-container/image-volumes/)
- [Kubernetes Documentation: Validating Admission Policy](https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/)
