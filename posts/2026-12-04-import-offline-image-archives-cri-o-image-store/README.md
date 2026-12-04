# How to Import Offline Image Archives into the Image Store Used by CRI-O

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: CRI-O, Kubernetes, Air-Gapped, Skopeo, Podman

Description: Import offline image tarballs and OCI layouts into CRI-O using Podman, Skopeo, or read-only additionalimagestores while aligning storage paths and digests.

You copy an image tarball onto an air-gapped Kubernetes worker node running CRI-O and try to load it before scheduling pods. Coming from Docker or containerd, you look for `crictl load` or `crictl images import` - and neither command exists. You install Podman, run `podman load -i app.tar`, and watch it print `Loaded image: ...`. Then you run `sudo crictl images` and the image is nowhere to be found, or your pod still fails with `ImagePullBackOff` or `ErrImageNeverPull`.

This happens for two concrete architectural reasons. First, `crictl` only speaks the Kubernetes Container Runtime Interface (CRI), whose `ImageService` protobuf defines no image-import RPC. Second, CRI-O, Podman, and Skopeo share the `containers/storage` library directly on disk rather than over a daemon socket, so any mismatch in UID (rootless vs root), `graphroot`, `runroot`, `imagestore`, storage driver, or manifest digest leaves CRI-O unable to see or match the image you imported.

> **Verification Scope:** Configuration keys, default values, and image-lookup behavior in this guide are verified against pinned upstream source code for CRI-O `v1.37.5` (`pkg/config/config.go`, `internal/criocli/criocli.go`, `internal/criocli/status.go`, `server/inspect.go`, `server/image_status.go`, `internal/storage/image.go`), `go.podman.io/image/v5 v5.40.0`, `go.podman.io/storage v1.63.0`, and `k8s.io/cri-api v0.37.0`, alongside [cri-o/cri-o#5696](https://github.com/cri-o/cri-o/issues/5696) and [CRI-O transfer.md](https://github.com/cri-o/cri-o/blob/main/transfer.md). All `skopeo` and `podman` export, import, digest-preservation, `policy.json`, `imagestore`, and read-only `additionalimagestores` commands and outputs were executed live in privileged containers using `quay.io/skopeo/stable` (`skopeo 1.25.1`) and `quay.io/podman/stable` (`podman 6.2.1`) over `overlay` storage with `registry.k8s.io/pause:3.10.2` and `docker.io/library/alpine:3.21`. A live CRI-O + kubelet node was not booted in this environment, so `crio` and `crictl` daemon interactions are grounded directly in `v1.37.5` source code and `cri-tools` documentation.

## Why crictl Cannot Import Image Archives

Unlike `docker load` (talking to `dockerd`) or `ctr -n k8s.io images import` (talking directly to containerd's internal gRPC API), `crictl` is strictly a client for the Kubernetes CRI specification. In `k8s.io/cri-api` (`pkg/apis/runtime/v1/api.proto`), `service ImageService` exposes only six RPCs: `ListImages`, `StreamImages`, `ImageStatus`, `PullImage`, `RemoveImage`, and `ImageFsInfo` - there is no `LoadImage` or `ImportImage` method.

As CRI-O maintainers explain in [cri-o/cri-o#5696](https://github.com/cri-o/cri-o/issues/5696) and [transfer.md](https://github.com/cri-o/cri-o/blob/main/transfer.md), you do **not** point Podman or Skopeo at `/var/run/crio/crio.sock`. Instead, CRI-O, root Podman, and Skopeo all link the same `containers/storage` library and read/write the same on-disk store (by default `/var/lib/containers/storage` with runtime state in `/run/containers/storage` and the `overlay` driver). Note the boundary documented in `transfer.md`: **images** can be shared via `containers/storage`, while **running CRI-O containers** cannot be managed through Podman and must still be inspected or exec'd via `crictl` or `kubectl`.

The number one reason offline imports appear to vanish is **store divergence**:

- Running `podman load` without `sudo` imports into the user's rootless store (`$HOME/.local/share/containers/storage` and `/run/user/$UID/run`), which root-owned `crio` never reads.
- Configuring a custom `root`, `runroot`, `imagestore`, or `storage_driver` in `/etc/crio/crio.conf` or `/etc/crio/crio.conf.d/*.conf` moves CRI-O away from `/etc/containers/storage.conf`, so plain `sudo podman load` writes into `/var/lib/containers/storage` while CRI-O looks elsewhere.

```mermaid
flowchart LR
    Kubelet["kubelet (Node Agent)"] -->|"CRI gRPC over crio.sock"| CRIO["CRI-O Daemon (root)"]
    Crictl["crictl (CLI)"] -->|"CRI gRPC (No load RPC)"| CRIO

    subgraph SharedStore["CRI-O Active containers/storage"]
        RootDir["graphroot: /var/lib/containers/storage (or custom root)"]
        RunDir["runroot: /run/containers/storage"]
        ImgDir["Optional imagestore (split partition)"]
        ROStore["Optional read-only additionalimagestores"]
    end

    CRIO -->|"Reads images and layers"| SharedStore
    Skopeo["sudo skopeo copy (aligned containers-storage:)"] -->|"Writes directly on disk"| SharedStore
    RootPodman["sudo podman load (aligned --root/--runroot/--storage-driver)"] -->|"Writes directly on disk"| SharedStore

    subgraph WrongStore["Isolated Store (Invisible to CRI-O)"]
        UserStore["~/.local/share/containers/storage (rootless user)"]
        DefaultMismatch["Default /var/lib/containers/storage when CRI-O uses custom root"]
    end

    BadPodman["podman load (non-root or mismatched flags)"] -.->|"Writes here - crictl images shows nothing"| WrongStore
```

## Step 1: Inspect the Exact Image Store CRI-O Uses

Before importing a single tarball, confirm the exact storage parameters the running CRI-O daemon actually loaded. In CRI-O `v1.37.5` (`pkg/config/config.go`, `DefaultConfig()`), CRI-O seeds its defaults from `storage.DefaultStoreOptions()` (which reads `/etc/containers/storage.conf` and its drop-in directories), then overlays `/etc/crio/crio.conf`, `/etc/crio/crio.conf.d/*.conf`, and any command-line flags from the systemd unit.

Query the live daemon directly over its Unix socket first:

```bash
# 1. Inspect the active storage driver, graph root, and separate imagestore (if set)
sudo crio status info

# 2. Dump the full effective TOML config from the running CRI-O daemon
#    (BurntSushi/toml indents keys inside [crio] and [crio.image], so match leading whitespace)
sudo crio status config | grep -E '^[[:space:]]*(root|runroot|imagestore|storage_driver|storage_option|signature_policy|short_name_mode|pinned_images|pause_image|internal_wipe)[[:space:]]*='
```

A default system reports output similar to this from `crio status info` (verified against `internal/criocli/status.go` and `server/inspect.go`):

```text
cgroup driver: systemd
storage driver: overlay
storage graph root: /var/lib/containers/storage
storage image:
```

If `storage image:` is empty, CRI-O stores both images and writable container layers under `storage graph root`. If `storage image:` shows a separate path (for example `/mnt/images`), newly loaded images must go into that `imagestore` path.

Next, inspect `/etc/containers/storage.conf` and every drop-in directory that `containers/storage` reads. During our live container testing with `podman 6.2.1`, we confirmed that modern distributions ship vendor and rootful drop-ins that override `/etc/containers/storage.conf`:

```bash
# Inspect system storage.conf and all override drop-ins
for f in \
  /usr/share/containers/storage.conf \
  /usr/share/containers/storage.conf.d/*.conf \
  /usr/share/containers/storage.rootful.conf.d/*.conf \
  /etc/containers/storage.conf \
  /etc/containers/storage.conf.d/*.conf \
  /etc/containers/storage.rootful.conf.d/*.conf; do
  [ -f "$f" ] && echo "=== $f ===" && cat "$f"
done

# Inspect CRI-O drop-ins and systemd ExecStart flags
ls -la /etc/crio/crio.conf /etc/crio/crio.conf.d/ 2>/dev/null
systemctl cat crio | grep -E 'ExecStart|--root|--runroot|--imagestore|--storage'
```

Also check two air-gap retention settings in `crio status config`:

- `pinned_images` (under `[crio.image]`): Images matching these patterns are excluded from kubelet garbage collection (by default CRI-O includes `pause_image`, which defaults to `registry.k8s.io/pause:3.10.2` in `v1.37.5`). In an offline cluster where re-pulling evicted images is impossible, pin critical infrastructure and observability images here.
- `internal_wipe` (under `[crio]`): Deprecated in `v1.37.5` (`docs/crio.conf.5.md`), default `true`, which wipes containers on reboot and images on CRI-O upgrade if `version_file_persist` indicates an upgrade. Keep your offline archives or read-only store available across CRI-O upgrades.

Use this alignment matrix to translate CRI-O's active settings to `podman` and `skopeo`:

| Storage Setting | `crio.conf` (`[crio]`) | `storage.conf` (`[storage]` / `[storage.options]`) | `podman` Global Flag | `skopeo` `containers-storage:` Specifier |
| :--- | :--- | :--- | :--- | :--- |
| Graph root | `root = "/var/lib/containers/storage"` | `graphroot = "/var/lib/containers/storage"` | `--root=/var/lib/containers/storage` | `[overlay@/var/lib/containers/storage...]` |
| Run root | `runroot = "/var/run/containers/storage"` | `runroot = "/run/containers/storage"` | `--runroot=/run/containers/storage` | `[...+runroot]` (e.g. `+/run/containers/storage`) |
| Storage driver | `storage_driver = "overlay"` | `driver = "overlay"` | `--storage-driver=overlay` | `[overlay@...]` |
| Driver options | `storage_option = ["overlay.mountopt=nodev"]` | `[storage.options.overlay]` `mountopt = "nodev"` | `--storage-opt=overlay.mountopt=nodev` | `[...:overlay.mountopt=nodev]` (comma-separated) |
| Separate image store | `imagestore = "/mnt/images"` | `imagestore = "/mnt/images"` | `--imagestore=/mnt/images` | Omit `[...]` bracket prefix so Skopeo inherits `storage.conf` |
| Read-only extra stores | `storage_option = ["overlay.imagestore=/mnt/ro"]` | `[storage.options]` `additionalimagestores = ["/mnt/ro"]` | `--storage-opt=overlay.imagestore=/mnt/ro` | `[...:overlay.imagestore=/mnt/ro]` |

Two important caveats from upstream documentation and source:

1. Per `podman(1)`, passing `--root` or `--storage-driver` causes Podman to **ignore** `storage.options.<driver>` from `storage.conf` and `STORAGE_OPTS`. If CRI-O sets custom `storage_option` values (such as `overlay.mountopt=nodev,metacopy=on`), pass them explicitly via `--storage-opt` as well.
2. In `containers/image` (`storage/storage_transport.go`), the `[driver@root+runroot:options]` bracket syntax does not have a dedicated field for a writable split `imagestore`. If CRI-O uses a separate `imagestore`, configure `/etc/containers/storage.conf` to match CRI-O and omit the `[...]` prefix in Skopeo (`containers-storage:registry/repo:tag`) - or use `sudo podman --imagestore=... load`.

## Choosing the Right Offline Import Method and Format

Not every archive format behaves identically once imported into CRI-O. Use this decision flow to pick the right archive format and import path before transferring gigabytes across your air gap:

```mermaid
flowchart TD
    Start["Need offline images in CRI-O"] --> Q1{"Sharing immutable bundle across many nodes or low root-disk space?"}
    Q1 -->|Yes| M3["Method 3: Mount read-only additionalimagestores (ISO/squashfs/NFS/golden image)"]
    Q1 -->|No| Q2{"Are Pod specs digest-pinned (@sha256:...) or multi-image bundles?"}
    Q2 -->|Yes| Q3{"Do you want multi-arch index + platform digests preserved?"}
    Q3 -->|Yes| OCIDir["Export oci: layout dir with skopeo --all --preserve-digests"]
    Q3 -->|No| OCIArch["Export single-arch oci-archive or oci: dir with --override-arch --preserve-digests"]
    OCIDir --> M2["Method 2: skopeo copy --preserve-digests into containers-storage:"]
    OCIArch --> M2
    Q2 -->|No| Q4{"Is Podman already installed on the node and archives are single docker/oci tarballs?"}
    Q4 -->|Yes| M1["Method 1: sudo podman load (aligned --root/--runroot/--storage-driver)"]
    Q4 -->|No| M2
```

Here is how the four offline transport options compare in practice:

| Format / Approach | Export Tool | Multi-Image Support | Preserves Registry Manifest Digest (`@sha256:...`) | Preserves Multi-Arch Index Digest in `RepoDigests` | Copies Bytes to Node Root Disk | Best Use Case |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `docker-archive` (`.tar`) | `docker save`, `podman save`, `skopeo copy` | Yes (`podman save -m` / `docker save img1 img2`) | **No** (stores uncompressed layers and synthesizes a new manifest digest) | **No** | Yes | Legacy tarballs from Docker workflows with tag-only Pod specs |
| `oci-archive` (`.tar`) | `skopeo copy` (digest-preserving), `podman save --format oci-archive` (tag-only) | Single image per archive (standard usage) | **Yes** when exported with `skopeo copy --preserve-digests` (**No** with `podman save`, which rebuilds layers from local storage) | Only single-arch manifest unless exported as OCI index | Yes | Single-image offline drops with digest-pinned specs |
| `oci:` layout directory | `skopeo copy ... oci:/dir:ref` (digest-preserving), `podman save --format oci-dir` (tag-only) | **Yes** (multiple refs in `index.json` + deduplicated `blobs/sha256/`) | **Yes** (with `skopeo copy --preserve-digests`) | **Yes** (when exported with `skopeo copy --all --preserve-digests` from OCI-index images) | Yes (only host arch imported per node) | Multi-image release bundles for heterogeneous or digest-pinned clusters |
| Read-only `additionalimagestores` | Pre-populated `containers/storage` directory via `skopeo copy` | **Yes** (full store) | **Yes** (whatever was written when building the store) | **Yes** | **No** (mounted read-only; zero copy) | Golden node images, squashfs/ISO/NFS bundles, immutable edge nodes |

## Method 1: Import Archives with Root podman load

If Podman is installed on the node and you are importing tarballs created by `docker save` or `podman save`, `podman load` writes directly into `containers/storage` without needing a daemon or registry. For a broader Podman-focused walkthrough of `podman load` flags, see [How to Load an Image from a Tar File with Podman](https://oneuptime.com/blog/post/2026-03-16-load-image-tar-file-podman/view).

### Export with Fully-Qualified Names and OCI Format When Possible

On the connected staging host, prefer `--format oci-archive` and always include the full registry hostname in the image name:

```bash
# Recommended: OCI archive with a fully-qualified reference
podman pull registry.k8s.io/pause:3.10.2
podman save --format oci-archive -o pause-3.10.2-oci.tar registry.k8s.io/pause:3.10.2

# If exporting multiple images into one docker-archive tarball
podman save --format docker-archive --multi-image-archive \
  -o platform-bundle.tar \
  registry.k8s.io/pause:3.10.2 \
  ghcr.io/open-telemetry/opentelemetry-collector-releases/opentelemetry-collector-contrib:0.120.0
```

> **Digest-preservation note:** Because `podman save` re-packs unpacked layers from local `containers/storage`, even `podman save --format oci-archive` synthesizes a new manifest digest (confirmed live on `podman 6.2.1` for both `pause:3.10.2` and native OCI `alpine:3.21`). If your Kubernetes manifests pin images by `@sha256:...` digest, export directly from the registry with `skopeo copy --preserve-digests` (Method 2) - you can still load a `skopeo`-exported `oci-archive` with `sudo podman load` and preserve its digest on a clean store.

### Load as Root into CRI-O's Exact Store

On the air-gapped node, run `podman load` as `root`. If CRI-O uses default storage paths that match `/etc/containers/storage.conf`, `sudo podman load -i <archive>` is enough. Whenever CRI-O customizes `root`, `runroot`, `imagestore`, `storage_driver`, or `storage_option`, pass them explicitly before `load`:

```bash
# Default CRI-O storage aligned with /etc/containers/storage.conf
sudo podman load -i /var/lib/airgap-imports/pause-3.10.2-oci.tar

# Custom CRI-O storage paths (matching crio status info / crio status config)
sudo podman \
  --root /data/crio/storage \
  --runroot /run/containers/storage \
  --storage-driver overlay \
  --storage-opt overlay.mountopt=nodev \
  load -i /var/lib/airgap-imports/pause-3.10.2-oci.tar
```

If CRI-O uses a separate `imagestore` (reported under `storage image:` in `crio status info`), include `--imagestore`:

```bash
sudo podman \
  --root /var/lib/containers/storage \
  --imagestore /mnt/crio-images \
  --runroot /run/containers/storage \
  --storage-driver overlay \
  load -i /var/lib/airgap-imports/pause-3.10.2-oci.tar
```

### Fix the localhost/ Short-Name Prefix Trap Immediately

If someone ran `docker save pause:3.10.2 -o pause.tar` or `podman save pause:3.10.2` without a registry domain, `podman load` attaches the `localhost/` prefix. In our live test with `podman 6.2.1`, loading a short-named `pause:3.10.2` archive produced:

```text
Loaded image: localhost/pause:3.10.2
REPOSITORY       TAG         DIGEST                                                                   IMAGE ID      CREATED       SIZE
localhost/pause  3.10.2      sha256:43dd087d981ca391ea4aeb9d0d411dfc6e13647d17701d9aac84154aaa06a886  4a83b15d3ecf  9 months ago  740 kB
```

CRI-O will **not** match `localhost/pause:3.10.2` when a Pod or `crio.conf` asks for `registry.k8s.io/pause:3.10.2` (or `docker.io/library/...`). Re-tag the loaded image to the exact fully-qualified reference kubelet requests:

```bash
sudo podman tag localhost/pause:3.10.2 registry.k8s.io/pause:3.10.2
sudo podman rmi localhost/pause:3.10.2
```

Also note a subtle state-merge behavior we observed live during testing: if you previously loaded an image from a `docker-archive` tarball (creating an image record with a mutated digest) and later run `podman load` with a `skopeo`-exported `oci-archive` of the exact same `IMAGE ID`, `containers/storage` reuses the existing image record - `podman images --digests` continues displaying the stale `docker-archive` digest while appending the real manifest digest to `RepoDigests`. Remove the stale `docker-archive` copy first (`sudo crictl rmi <image>` or `sudo podman rmi <image>`) before loading the `oci-archive` replacement so both table output and `RepoDigests` stay clean.

## Method 2: Import Directly with skopeo copy into containers-storage:

For minimal air-gapped nodes - or automated Ansible/packer/image-builder pipelines - **Skopeo** is the cleanest tool in the `containers` stack. It needs no background daemon, accepts `docker-archive:`, `oci-archive:`, `oci:`, and `dir:` inputs, verifies and preserves manifest digests with `--preserve-digests`, and targets CRI-O's exact `containers/storage` location directly.

From [containers-transports(5)](https://github.com/containers/container-libs/blob/main/image/docs/containers-transports.5.md), the `containers-storage:` destination syntax is:

```text
containers-storage:[<driver>@<graphroot>+<runroot>:<opt1>,<opt2>]<registry>/<repo>:<tag>
```

Every part inside `[...]` maps directly to `storage.StoreOptions`:

- `<driver>@` - optional storage driver (e.g. `overlay@`)
- `<graphroot>` - absolute path to CRI-O's `root` (e.g. `/var/lib/containers/storage`)
- `+<runroot>` - optional absolute path to CRI-O's `runroot` (e.g. `+/run/containers/storage`)
- `:<opt1>,<opt2>` - optional comma-separated driver options (e.g. `:overlay.mountopt=nodev`)

### Single-Image Import from oci-archive or docker-archive

On a connected staging machine, export using `oci-archive:` with `--preserve-digests` and explicit target platform flags so the archive matches your worker nodes' architecture:

```bash
# Connected staging host: export single-arch OCI archive while preserving manifest digest
skopeo copy \
  --override-os linux \
  --override-arch amd64 \
  --preserve-digests \
  docker://registry.k8s.io/pause:3.10.2 \
  oci-archive:/staging/pause-3.10.2-oci.tar:registry.k8s.io/pause:3.10.2
```

On the air-gapped CRI-O node, copy the archive straight into CRI-O's storage (always quote the `containers-storage:[...]` argument so your shell does not treat `[...]` as a glob pattern):

```bash
# Air-gapped CRI-O node: import OCI archive preserving the exact upstream manifest digest
sudo skopeo copy --preserve-digests \
  oci-archive:/var/lib/airgap-imports/pause-3.10.2-oci.tar \
  "containers-storage:[overlay@/var/lib/containers/storage+/run/containers/storage]registry.k8s.io/pause:3.10.2"
```

If you only have a legacy `docker-archive` tarball (produced by `docker save`), omit `--preserve-digests` if you plan to re-reference by tag and supply the exact fully-qualified destination tag:

```bash
# Legacy docker-archive import (note: manifest digest will differ from registry)
sudo skopeo copy \
  docker-archive:/var/lib/airgap-imports/app-docker.tar \
  "containers-storage:[overlay@/var/lib/containers/storage+/run/containers/storage]registry.example.internal/platform/app:1.4.2"
```

If a `docker-archive` tarball contains multiple images, `containers-transports(5)` lets you address individual images by reference (`docker-archive:/path/bundle.tar:repo/app:1.4.2`) or zero-based archive index (`docker-archive:/path/bundle.tar:@0`).

### Multi-Image OCI Layout Directory Bundle (Deduplicated + Digest-Preserving)

For real clusters with dozens of workload and observability images, shipping one `oci:` directory (tarred for transport across the air gap) is dramatically better than dozens of separate tarballs: shared base layers are deduplicated under `blobs/sha256/`, `index.json` tracks every image reference via the `org.opencontainers.image.ref.name` annotation, and multi-arch OCI image indexes remain intact.

Build the bundle on your connected staging host:

```bash
mkdir -p /staging/airgap-oci

# 1. Native OCI Image Index image (e.g., alpine:3.21) - --all --preserve-digests keeps the full index
skopeo copy --all --preserve-digests \
  docker://docker.io/library/alpine:3.21 \
  oci:/staging/airgap-oci:docker.io/library/alpine:3.21

# 2. Docker v2 manifest-list image (e.g., pause:3.10.2) - select the target arch with --preserve-digests
skopeo copy --override-os linux --override-arch amd64 --preserve-digests \
  docker://registry.k8s.io/pause:3.10.2 \
  oci:/staging/airgap-oci:registry.k8s.io/pause:3.10.2

# Pack the deduplicated OCI layout directory for air-gap transfer
tar -C /staging -cf airgap-oci-bundle.tar airgap-oci
```

Why did we omit `--all` on `registry.k8s.io/pause:3.10.2` above? When we tested `skopeo copy --all --preserve-digests docker://registry.k8s.io/pause:3.10.2 oci:...` live on `skopeo 1.25.1`, Skopeo refused with:

```text
Error: Manifest list must be converted to type "application/vnd.oci.image.index.v1+json" to be written to destination, but we cannot modify it: Instructed to preserve digests
```

Because `registry.k8s.io/pause:3.10.2` uses Docker's `application/vnd.docker.distribution.manifest.list.v2+json` rather than `application/vnd.oci.image.index.v1+json`, writing a multi-arch list into an OCI layout would require converting its top-level list media type (changing the list digest). Selecting `--override-os linux --override-arch amd64 --preserve-digests` stores the exact `linux/amd64` Docker v2 manifest blob untouched inside `index.json` while keeping its per-arch digest verbatim.

On each air-gapped CRI-O node, extract the bundle and import every reference listed in `index.json`. Note that you must **not** pass `--all` when the destination is `containers-storage:` - live testing confirms Skopeo fails with `Error: copying multiple images: destination transport "containers-storage" does not support copying multiple images as a group`. Without `--all`, Skopeo automatically selects the node's matching OS/architecture from any multi-arch index **and** records both the top-level index digest and the platform manifest digest in `containers/storage`:

```bash
tar -C /var/lib/airgap-imports -xf airgap-oci-bundle.tar

STORAGE_SPEC="[overlay@/var/lib/containers/storage+/run/containers/storage]"
OCI_DIR="/var/lib/airgap-imports/airgap-oci"

# Extract every org.opencontainers.image.ref.name from index.json and import into CRI-O
for ref in $(jq -r '.manifests[].annotations["org.opencontainers.image.ref.name"] // empty' "${OCI_DIR}/index.json"); do
  echo "Importing ${ref}..."
  sudo skopeo copy --preserve-digests \
    "oci:${OCI_DIR}:${ref}" \
    "containers-storage:${STORAGE_SPEC}${ref}"
done
```

> **Scaling beyond a handful of nodes:** Per-node archive imports work well for edge clusters, bootstrap nodes, and initial control-plane staging. Once you run dozens of nodes or frequent deployments, run an internal OCI registry mirror inside the air-gapped perimeter and sync your OCI bundle into it instead. See [How to Mirror Container Images for Offline Kubernetes Clusters](https://oneuptime.com/blog/post/2026-01-19-kubernetes-mirror-images-offline/view) and [Disable Default Registry Fallback for Mirrored Registries in Air-Gapped RKE2](https://oneuptime.com/blog/post/2026-12-04-disable-default-registry-fallback-mirrored-registries-air-gapped-rke2/view) for mirror architecture and registry fallback lockdown.

## Method 3: Mount a Read-Only additionalimagestores Volume

Copying multi-gigabyte image bundles onto every node's `/var/lib/containers/storage` consumes root disk capacity and stretches node provisioning times. Because `containers/storage` supports read-only lower image stores via `additionalimagestores`, CRI-O can run containers directly from an immutable pre-populated image store mounted from a squashfs image, ISO, USB drive, read-only NFS export, or baked golden VM disk - with **zero bytes copied** into `/var/lib/containers/storage`.

### 1. Pre-Populate an Immutable Store on a Staging Host

The pre-populated store must use the same storage driver (`overlay`) and target node CPU architecture as your CRI-O nodes:

```bash
mkdir -p /staging/airgap-store /run/airgap-store

# Populate the standalone containers/storage directory via Skopeo
sudo skopeo copy --preserve-digests \
  oci:/staging/airgap-oci:docker.io/library/alpine:3.21 \
  "containers-storage:[overlay@/staging/airgap-store+/run/airgap-store]docker.io/library/alpine:3.21"

sudo skopeo copy --preserve-digests \
  oci:/staging/airgap-oci:registry.k8s.io/pause:3.10.2 \
  "containers-storage:[overlay@/staging/airgap-store+/run/airgap-store]registry.k8s.io/pause:3.10.2"

# Optional: pack into a compressed read-only squashfs image for transport
mksquashfs /staging/airgap-store /staging/airgap-store.sqsh -comp zstd
```

### 2. Mount Read-Only and Register in storage.conf

On the air-gapped CRI-O node, mount the store read-only (for example at `/mnt/airgap-store`):

```bash
sudo mkdir -p /mnt/airgap-store
sudo mount -t squashfs -o ro,loop /var/lib/airgap-imports/airgap-store.sqsh /mnt/airgap-store
```

If you copy a read-only store onto a local filesystem on an SELinux-enforcing host (RHEL, Rocky, AlmaLinux, Fedora) before remounting it read-only, apply the `containers/storage` equivalence label documented in [containers-storage.conf(5)](https://github.com/containers/container-libs/blob/main/storage/docs/containers-storage.conf.5.md):

```bash
sudo semanage fcontext -a -e /var/lib/containers/storage /mnt/airgap-store
sudo restorecon -R -v /mnt/airgap-store
```

Next, register `/mnt/airgap-store` in `containers/storage`. Remember the drop-in precedence rule we confirmed live earlier: if your OS ships `/etc/containers/storage.rootful.conf.d/*.conf` or `/etc/containers/storage.conf.d/*.conf` files that already define `additionalimagestores`, editing only `/etc/containers/storage.conf` can be silently overridden by those drop-ins. Place a high-numbered drop-in (or include any existing distro paths in the array):

```toml
# /etc/containers/storage.rootful.conf.d/99-airgap.conf
# (Or /etc/containers/storage.conf if no storage.conf.d / storage.rootful.conf.d files exist)
[storage]
driver = "overlay"
runroot = "/run/containers/storage"
graphroot = "/var/lib/containers/storage"

[storage.options]
additionalimagestores = [
  "/mnt/airgap-store"
]
```

Internally, `containers/storage` (`storage/types/options.go`) translates each entry in `additionalimagestores` into a driver option `imagestore=/mnt/airgap-store`, which the `overlay` driver accepts as either `imagestore=` or `overlay.imagestore=` (`drivers/overlay/overlay.go`). In CRI-O `v1.37.5`, `storage_option = [...]` entries in `/etc/crio/crio.conf` and `/etc/crio/crio.conf.d/*.conf` **merge** with the options loaded from `storage.conf` (`pkg/config/config.go`, `UpdateFromDropInFile`). However, passing `--storage-opt` on the `crio` command line (or setting `CONTAINER_STORAGE_OPT` / `STORAGE_OPTS` in the systemd unit) **replaces** the options from `storage.conf` (`internal/criocli/criocli.go`), so check `systemctl cat crio` and include `overlay.imagestore=/mnt/airgap-store` there if CLI overrides are in use. Alternatively, if you want to attach the read-only store **only to CRI-O** without modifying system-wide `storage.conf`, add a CRI-O drop-in under `[crio]`:

```toml
# Optional: attach the read-only store only in CRI-O
# (/etc/crio/crio.conf.d/20-airgap-store.conf)
[crio]
storage_driver = "overlay"
storage_option = [
  "overlay.imagestore=/mnt/airgap-store"
]
```

Restart CRI-O so it re-opens the `containers/storage` store with the additional read-only lower store:

```bash
sudo systemctl restart crio
sudo crictl images --digests
```

In our live verification with `podman 6.2.1` mounted against a read-only bind mount (`/mnt/airgap-store`, `8.4 MB`) while `/work/primary-root` stayed nearly empty (`152 KB`), the image appeared immediately with `R/O = true` and could not be deleted by image garbage collection:

```text
REPOSITORY                TAG         DIGEST                                                                   IMAGE ID      CREATED      SIZE        R/O
docker.io/library/alpine  3.21        sha256:bc21487101ae47172509130ee1092cc273a831968d64b617776d1f69c81e42ab  e50d940e9d2c  4 weeks ago  8.09 MB     true
```

Attempting `rmi` on a read-only store image returns `Error: cannot remove read-only image "..."` - a major operational win on air-gapped nodes because kubelet disk-pressure image GC cannot accidentally purge your offline base images.

## Four Post-Import Gotchas That Still Cause ImagePullBackOff

Even when `sudo crictl images` clearly shows your imported image, four common pitfalls still break offline Pod startup.

```mermaid
sequenceDiagram
    participant Kubelet as kubelet
    participant CRIO as CRI-O (v1.37.5)
    participant Store as containers/storage
    participant Reg as Offline / Unreachable Registry

    Note over Kubelet,Reg: Failure Case A: imagePullPolicy: Always (default for :latest)
    Kubelet->>CRIO: PullImage(repo/app:latest)
    CRIO->>Reg: GET /v2/repo/app/manifests/latest
    Reg--xCRIO: dial tcp timeout / DNS failure
    CRIO-->>Kubelet: Error: ImagePullBackOff (local copy ignored!)

    Note over Kubelet,Reg: Failure Case B: Digest-pinned Pod after docker-archive import
    Kubelet->>CRIO: ImageStatus(registry.k8s.io/pause@sha256:412c4a72...)
    CRIO->>Store: ResolveReference(pause@sha256:412c4a72...)
    Store-->>CRIO: ErrNoSuchImage (only mutated sha256:43dd087d... exists)
    CRIO-->>Kubelet: Image: nil (stops with ErrImageNeverPull if policy=Never)
    Kubelet->>CRIO: PullImage(registry.k8s.io/pause@sha256:412c4a72...) [if policy=IfNotPresent]
    CRIO->>Reg: GET /v2/pause/manifests/sha256:412c4a72...
    Reg--xCRIO: Unreachable
    CRIO-->>Kubelet: Error: ImagePullBackOff
```

### 1. imagePullPolicy: Always and the Implicit :latest Default

In Kubernetes, if a container omits `imagePullPolicy`, kubelet defaults to `Always` whenever the image tag is `:latest` or omitted, and defaults to `IfNotPresent` when a non-`:latest` tag or a digest is specified. With `imagePullPolicy: Always`, kubelet skips `ImageStatus` and calls `PullImage` unconditionally, forcing CRI-O to contact the registry to verify the manifest digest. Offline, that fails every time even though the image is sitting in `/var/lib/containers/storage`.

Fix: Pin immutable release tags (never `:latest`) and set `imagePullPolicy: IfNotPresent` - or `imagePullPolicy: Never` for strict air-gapped verification pods so kubelet fails fast with `ErrImageNeverPull` instead of waiting on DNS or TCP timeouts.

### 2. Digest-Pinned Pod Specs (@sha256:...) vs docker-archive Digest Mutation

Kubernetes operators, Helm charts, and security policies frequently pin images by digest (`image: registry.k8s.io/pause@sha256:...`). When CRI-O handles `ImageStatus` (`server/image_status.go` -> `internal/storage/image.go`, `ImageStatusByName`), it resolves the exact `name@digest` against `containers/storage` (`RepoDigests`, constructed from `img.Digest` and `img.Digests`).

Our live container experiments proved why `docker-archive` breaks digest-pinned pods while `oci-archive` and `oci:` preserve them:

| Image & Source | Upstream Multi-Arch Index Digest | Upstream `linux/amd64` Manifest Digest | Digest After `docker-archive` Import | Digest(s) Recorded in `RepoDigests` After `oci-archive` / `oci:` + `--preserve-digests` |
| :--- | :--- | :--- | :--- | :--- |
| `registry.k8s.io/pause:3.10.2` (Docker manifest list v2) | `sha256:f548e0e8...` | `sha256:412c4a72...` | `sha256:43dd087d...` (mutated - matches neither!) | `sha256:412c4a72...` (exact `linux/amd64` manifest digest preserved) |
| `docker.io/library/alpine:3.21` (OCI image index v1) | `sha256:bc214871...` | `sha256:2d8a1104...` | Mutated (uncompressed tar layers) | **Both** `sha256:bc214871...` **and** `sha256:2d8a1104...` recorded in `RepoDigests`! |

Inspecting `overlay-images/images.json` after importing `docker.io/library/alpine:3.21` from our multi-arch `oci:` directory confirmed why both digests match: `containers/storage` saved both `manifest-sha256:bc214871...` (the multi-arch OCI index) and `manifest-sha256:2d8a1104...` (the `linux/amd64` manifest) in `big-data-digests`. As a result, a Pod pinning **either** the multi-arch index digest or the architecture-specific manifest digest resolves locally with zero network traffic.

### 3. Signature Trust Policy Rejections in /etc/containers/policy.json

Hardened air-gapped hosts often ship `/etc/containers/policy.json` with a strict `"default": [{ "type": "reject" }]` policy. Because both Skopeo and Podman enforce `policy.json` on the **source** transport during offline imports, importing an archive under a default-reject policy fails immediately.

In our live tests with a default-reject policy:

- `skopeo copy oci-archive:... containers-storage:...` exited with:
  ```text
  Error: Source image rejected: Running image oci-archive:/work/archives/pause-oci.tar: is rejected by policy.
  ```
- `podman load -i pause-oci.tar` failed with a misleading wrapper error (`payload does not match any of the supported image formats`) burying the actual reason on the `oci-archive` line:
  ```text
  * oci-archive: unable to perform copy: unable to copy from source oci-archive:/work/archives/pause-oci.tar:: Source image rejected: Running image oci-archive:/work/archives/pause-oci.tar: is rejected by policy.
  ```

Instead of weakening your global default (or blindly using `skopeo --insecure-policy` in scripts), scope an explicit transport rule in `/etc/containers/policy.json` to a root-owned staging directory (per [containers-policy.json(5)](https://github.com/containers/container-libs/blob/main/image/docs/containers-policy.json.5.md), directory scopes for `oci:` and `oci-archive:` must be absolute paths with no symlinks, and `"/"` is forbidden; `docker-archive:` only supports the `""` transport default scope):

```json
{
  "default": [
    {
      "type": "reject"
    }
  ],
  "transports": {
    "oci-archive": {
      "/var/lib/airgap-imports": [
        {
          "type": "insecureAcceptAnything"
        }
      ]
    },
    "oci": {
      "/var/lib/airgap-imports": [
        {
          "type": "insecureAcceptAnything"
        }
      ]
    }
  }
}
```

If you enforce cryptographic signature verification on air-gapped releases, verify detached Cosign/GPG signatures or OCI bundle checksums on the staging host and before moving files into `/var/lib/airgap-imports` (or pass a dedicated `--policy /etc/crio/policies/airgap-import.json` to `skopeo`).

### 4. SELinux Contexts, short_name_mode, and Multi-Node Drift

- **SELinux relabeling:** Moving `graphroot` or `imagestore` away from `/var/lib/containers/storage` without running `semanage fcontext -a -e /var/lib/containers/storage <new-path>` and `restorecon -R -v <new-path>` causes containers to fail at start with permission-denied errors on overlay mounts even though `crictl images` lists the image.
- **CRI-O `short_name_mode = "enforcing"`:** CRI-O `v1.37.5` defaults `short_name_mode` to `"enforcing"`. Always use fully-qualified references (`registry.k8s.io/...`, `docker.io/library/...`, `ghcr.io/...`) both in Pod specs and when importing archives so CRI-O never hits ambiguous short-name resolution errors.
- **Wrong architecture or missing node coverage:** Importing an `amd64` archive onto an `arm64` node (or forgetting one worker node before a drain) surfaces as `exec format error` or `ImagePullBackOff` during rescheduling. For a node-by-node pre-drain audit pattern, see [Verify Air-Gap Image Coverage Before Rescheduling K3s Pods](https://oneuptime.com/blog/post/2026-11-28-k3s-airgap-image-coverage-before-rescheduling/view) (adapt the runtime check to `sudo crictl images --digests` on CRI-O nodes).

### Post-Import Troubleshooting Reference

| Symptom / Error | Root Cause | Diagnostic Command | Fix |
| :--- | :--- | :--- | :--- |
| `podman load` succeeds, `sudo crictl images` is empty | Ran `podman` non-root, or CRI-O uses custom `root` / `runroot` / `imagestore` / `storage_driver` | `sudo crio status info` and `sudo crio status config` | Re-import as `root` with matching `--root`, `--runroot`, `--imagestore`, `--storage-driver`, or matching `skopeo` `[driver@root+runroot]` |
| Image shows as `localhost/<name>:<tag>` in `crictl images` | Archive saved with short name (missing registry domain) | `sudo crictl images --digests` | Re-tag with `sudo podman tag` or re-import with `skopeo copy` specifying full `registry/repo:tag` |
| Pod with `:latest` enters `ImagePullBackOff` despite local image | Kubelet defaults `:latest` to `imagePullPolicy: Always` | `kubectl describe pod <pod>` | Pin an immutable version tag and set `imagePullPolicy: IfNotPresent` or `Never` |
| Pod with `@sha256:...` enters `ImagePullBackOff` / `ErrImageNeverPull` | Image imported from `docker-archive` (mutated digest) or stale `docker-archive` image ID remained in store | `sudo crictl inspecti <ref> \| jq '.status.repoDigests'` | Delete stale image, re-export as `oci:` / `oci-archive:` with `--preserve-digests`, re-import with `skopeo copy --preserve-digests` |
| `Source image rejected: ... is rejected by policy` | `/etc/containers/policy.json` has `default: reject` with no rule for `oci-archive:` / `oci:` / `docker-archive:` | `cat /etc/containers/policy.json` | Add a scoped `transports` rule for `/var/lib/airgap-imports` (no symlinks) or pass `--policy` |
| `additionalimagestores` configured in `/etc/containers/storage.conf` shows no images | Overridden by `/etc/containers/storage.rootful.conf.d/*.conf`, or replaced by `--storage-opt` / `CONTAINER_STORAGE_OPT` / `STORAGE_OPTS` in CRI-O's systemd unit | `sudo podman --log-level debug info 2>&1 \| grep -iE 'Read config\|imagestore'` and `systemctl cat crio` | Put `additionalimagestores` in `/etc/containers/storage.rootful.conf.d/99-airgap.conf`, and include `overlay.imagestore=` if CRI-O passes `--storage-opt` on its CLI |

## Verify Imported Images End-to-End

After importing your archives or mounting a read-only store, verify through CRI-O itself (not just `podman images`) that CRI-O resolves both the tag and the exact digest:

```bash
# 1. Confirm CRI-O sees the fully-qualified image name and digest
sudo crictl images --digests

# 2. Inspect exact repoTags, repoDigests, OS, and architecture reported by CRI-O
sudo crictl inspecti docker.io/library/alpine:3.21 | jq '{
  id: .status.id,
  repoTags: .status.repoTags,
  repoDigests: .status.repoDigests,
  os: .info.imageSpec.os,
  arch: .info.imageSpec.architecture
}'
```

Then run a quick offline smoke-test Pod with `imagePullPolicy: Never` targeted at the node you staged. If the Pod starts cleanly, you have proof that kubelet and CRI-O resolved the image strictly from local storage without touching DNS or any external registry:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: crio-offline-smoke
  namespace: default
spec:
  restartPolicy: Never
  nodeName: worker-airgap-01
  containers:
    - name: verify
      image: docker.io/library/alpine@sha256:bc21487101ae47172509130ee1092cc273a831968d64b617776d1f69c81e42ab
      imagePullPolicy: Never
      command: ["sh", "-c", "uname -m && echo offline-import-ok"]
```

```bash
kubectl apply -f crio-offline-smoke.yaml
kubectl wait --for=jsonpath='{.status.phase}'=Succeeded pod/crio-offline-smoke --timeout=30s
kubectl logs crio-offline-smoke
kubectl delete pod crio-offline-smoke
```

### Applying This Workflow to Air-Gapped Observability Stacks

Monitoring and incident-response tooling is almost always the first workload you bootstrap inside an air-gapped Kubernetes cluster - if your collectors, probes, or alerting services stall in `ImagePullBackOff`, the cluster runs blind during bring-up. When deploying self-hosted observability stacks such as OpenTelemetry Collectors and [OneUptime in air-gapped environments](https://oneuptime.com/docs/en/installation/air-gapped):

1. Export the full image list (including init containers and `registry.k8s.io/pause`) into a single deduplicated `oci:` layout directory using `skopeo copy --preserve-digests` so shared base layers transfer once and digest-pinned Helm manifests stay intact.
2. Import into every eligible CRI-O node via `skopeo copy` (or mount a read-only `additionalimagestores` squashfs volume across worker nodes) and add your core collector and agent image patterns to `pinned_images` under `[crio.image]` in `/etc/crio/crio.conf.d/20-airgap-pinned.conf` so kubelet image GC never evicts them under disk pressure.
3. Verify `sudo crictl images --digests` across all target nodes before applying your monitoring Helm release so every pod schedules with `imagePullPolicy: IfNotPresent` and starts cleanly on the first attempt.
