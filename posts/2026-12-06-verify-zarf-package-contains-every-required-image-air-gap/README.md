# Verify a Zarf Package Contains Every Required Image Before the Air Gap

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Zarf, Kubernetes, Air-Gapped, Helm, OCI

Description: Build a pre-transfer verification gate for Zarf packages that audits Helm hooks, CRDs, optional components, and OCI image CPU architectures before crossing the air gap.

You burn a 9 GB `zarf-package-*.tar.zst` to optical media, carry it through the transfer airlock, and run `zarf package deploy` on your disconnected Kubernetes cluster. The first three components push their images and go green. Then the main Helm release hangs for 15 minutes until `--timeout 15m0s` aborts the rollout, or worse, `zarf package deploy` exits 0 and a nightly backup `CronJob` or upgrade-only migration `Job` wakes up two days later and enters `ImagePullBackOff`:

```text
Failed to pull image "127.0.0.1:31999/e2e-test-images/agnhost:2.52-zarf-2324254250":
  rpc error: code = NotFound desc = failed to pull and unpack image
  "127.0.0.1:31999/e2e-test-images/agnhost:2.52-zarf-2324254250":
  failed to resolve reference: not found: manifest unknown
```

Or even sneakier: every single image pulls cleanly from the Zarf registry, the pods start, and then crash immediately with `exec format error` because one vendor image in your `amd64` Zarf package was actually a single-platform `arm64` manifest.

Every time that happens on the high side, you do not just run `kubectl edit` - you repeat an entire transfer approval cycle. The fix is to stop trusting `zarf dev find-images` and `zarf package inspect images` as complete proof, and instead run a deterministic **pre-transfer verification gate** against the built `.tar.zst` archive before it ever crosses the air gap.

```mermaid
flowchart LR
    A["Build Zarf Package (zarf package create)"] --> B["Pre-Transfer Gate (Connected / Staging)"]
    B --> C{"All Required Images + Target Arch Present?"}
    C -- "No (Exit 1)" --> D["Fix zarf.yaml / Values / Image Pin in Minutes"]
    D --> A
    C -- "Yes (Exit 0)" --> E["Sign & Transfer Across Air Gap (Media / Data Diode)"]
    E --> F["Air-Gapped Deploy (zarf package deploy)"]
    F --> G["Zero Manifest Unknown or Exec Format Surprises"]
```

All Zarf behaviors and outputs in this guide were verified against **Zarf `v1.1.0`** source code and real locally built `zarf-package-*.tar.zst` archives.

---

## Why Missing Images Slip Past Standard Zarf Workflows

To build a reliable verification gate, you first need to understand what Zarf actually does under the hood during package creation, inspection, and deployment.

### 1. `zarf package create` Never Auto-Discovers Images

Zarf does **not** scan Helm charts or Kubernetes manifests during `zarf package create`. It pulls and bundles **only** the container images explicitly declared under `components[*].images` (or `imageArchives`) in `zarf.yaml`. Anything referenced by a Helm chart, Kustomize overlay, or operator CRD that is missing from `images:` is silently omitted from the archive.

### 2. What `zarf-agent` Does When an Unbundled Image Is Scheduled

During `zarf package deploy` (see the official [Zarf Deploy Reference](https://docs.zarf.dev/ref/deploy/)), Zarf executes [`images.Push`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/pkg/images/push.go) for each **selected** component. For every tagged image in that component, Zarf computes a deterministic CRC32 tag suffix in [`transform.ImageTransformHost`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/pkg/transform/image.go) (`<tag>-zarf-<crc32(canonicalName)>`, whereas digest-pinned `@sha256:...` images omit the CRC32 suffix) and pushes the image to the cluster's Zarf registry (default `127.0.0.1:31999`, or your external registry).

When Kubernetes later creates any Pod in a namespace not labeled `zarf.dev/agent: ignore`, the `zarf-agent` mutating admission webhook ([`mutatePod` in `src/internal/agent/hooks/pods.go`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/internal/agent/hooks/pods.go)) intercepts `CREATE` and `UPDATE` requests and rewrites every `initContainers[*].image`, `containers[*].image`, `ephemeralContainers[*].image`, and `volumes[*].image.reference` using that exact same `ImageTransformHost` formula - **even if the image was never pushed to the registry**.

```mermaid
sequenceDiagram
    participant K8s as Kubernetes API Server
    participant Agent as zarf-agent Mutating Webhook
    participant Kubelet as Node Kubelet
    participant Reg as Zarf Registry (127.0.0.1:31999)

    K8s->>Agent: AdmissionReview (Pod with unbundled image)
    Note over Agent: ImageTransformHost rewrites agnhost:2.52 to 127.0.0.1:31999/e2e-test-images/agnhost:2.52-zarf-2324254250
    Agent-->>K8s: Patched PodSpec + imagePullSecrets: private-registry
    K8s->>Kubelet: Schedule mutated Pod
    Kubelet->>Reg: GET /v2/e2e-test-images/agnhost/manifests/2.52-zarf-2324254250
    Reg-->>Kubelet: 404 Not Found (manifest unknown)
    Kubelet-->>K8s: ErrImagePull -> ImagePullBackOff
```

### 3. The Six Concrete Blind Spots in Zarf's Built-In Discovery and Inspection

Inspecting Zarf `v1.1.0`'s source reveals six specific gaps where a package can pass `zarf dev find-images`, `zarf package create`, and `zarf package inspect images` yet still fail inside the air gap:

| Failure Mode | Exact Root Cause in Zarf `v1.1.0` Source | Why Standard Commands Miss It | How Our Gate Catches It |
| :--- | :--- | :--- | :--- |
| **Upgrade-only Helm hooks and jobs** | [`helm.TemplateChart`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/internal/packager/helm/template.go) uses `action.NewInstall` (`IsInstall=true`, `IsUpgrade=false`). | Both `zarf dev find-images` and `zarf package inspect manifests` skip any template behind `{{- if .Release.IsUpgrade }}`. | Re-renders every packaged `.tgz` chart with `helm template --is-upgrade --include-crds`. |
| **Environment-gated features and `initContainers`** | Values files applied on the high side (e.g., `migrations.enabled: true`) are off by default at create time. | `zarf dev find-images` renders default chart values unless every deploy override is passed. | Renders charts with your production `--helm-values` / `--zarf-values` and target `--kube-version`. |
| **CRD and operator image fields** | [`processUnstructuredImages`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/pkg/packager/find_images.go) parses standard workload kinds, then falls back to regexes (`imageCheck` allows at most one `/` so 3-segment refs fail; `imageFuzzyCheck` drops refs if `crane.Head` fails on private/rate-limited registries). Split `repository:` + `tag:` blocks are missed. | Tracked in [Zarf Discussion #2061](https://github.com/zarf-dev/zarf/discussions/2061). `find-images` misses split CRD fields, custom keys like `sidecarImage` / `package`, and operator-hardcoded images. | Recursively inspects CRD string keys, split `{registry, repository, tag/digest}` blocks, `args`/`env` flags, and supports `--extra-required-images`. |
| **Helm `test` hooks** | `isHelmTestResource` in `find_images.go` deletes resources annotated `helm.sh/hook: test`. | Excluded from `zarf dev find-images` by design. | Configurable via `--include-helm-tests` when teams run `helm test` inside the air gap. |
| **Images stranded in unselected optional components** | [`newPackageInspectImagesCommand`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/cmd/package.go) loads the package with `filters.Empty()` and prints images from **all** components. | `zarf package inspect images` shows the image exists in the tarball even though `zarf package deploy` will not push images from unselected optional components. | Checks image ownership strictly against your **selected** component list (`required` + `--components`). |
| **Single-arch CPU mismatch (`arm64` in `amd64` package)** | [`images.Pull`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/pkg/images/pull.go) only sets `TargetPlatform` when the upstream ref is an OCI index; single-platform manifests bypass platform filtering. At deploy time, [`verifyClusterCompatibility`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/pkg/packager/deploy.go) only checks `metadata.architecture`, not individual image configs. | `zarf package create --architecture amd64` succeeds with zero warnings and `images/index.json` omits the `platform` key completely for single-arch manifests. | Walks `images/index.json` -> manifest blob -> **image config blob** and verifies `os` and `architecture` for every bundled image. |

Wait - notice how `zarf dev find-images` *does* inspect `initContainers`, `containers`, `ephemeralContainers`, Kubernetes OCI `volumes[*].image.reference`, Flux `OCIRepository`, and Helm HIP-15 `helm.sh/images` annotations ([`src/internal/packager/helm/images.go`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/internal/packager/helm/images.go)) when those resources are actually rendered. It is a great authoring helper, not a release gate.

```mermaid
flowchart TD
    A["zarf.yaml + Helm Charts + Manifests"] --> B["Standard Zarf Commands"]
    A --> C["Full Pre-Transfer Verification Gate"]

    B --> B1["zarf dev find-images"]
    B --> B2["zarf package inspect images"]
    B1 --> X1["Misses .Release.IsUpgrade, Split CRD Fields, Private Fuzzy Matches"]
    B2 --> X2["Reads zarf.yaml Only: Ignores Optional Selection & Real Config Arch"]

    C --> C1["Extract & Verify checksums.txt"]
    C --> C2["Render Install Manifests (zarf package inspect manifests)"]
    C --> C3["Render Upgrade & Values-Gated Charts (helm template --is-upgrade)"]
    C --> C4["Walk OCI Layout (images/index.json -> Manifest -> Config Blob)"]
    C1 & C2 & C3 & C4 --> D["Normalize Refs + Component Ownership + Platform Diff"]
    D --> E["Deterministic PASS (Exit 0) or FAIL (Exit 1)"]
```

---

## Comparing Zarf's Built-In Inspection Commands

Before writing automation, know what each built-in Zarf command actually reads and where it stops:

| Command / Method | Reads From | Filters Optional Components? | Renders `.Release.IsUpgrade`? | Verifies Actual OCI Blobs & CPU Arch? | Official Docs |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `zarf dev find-images` | Source `zarf.yaml` + local/remote charts | By `--flavor` / `--architecture` only | No (install only) | No (metadata/registry HEAD only) | [`zarf dev find-images`](https://docs.zarf.dev/commands/zarf_dev_find-images/) |
| `zarf package inspect images` | Built package's `zarf.yaml` metadata | No (lists all components) | N/A | No | [`zarf package inspect images`](https://docs.zarf.dev/commands/zarf_package_inspect_images/) |
| `zarf package inspect manifests` | Built package's charts & manifests | Yes (`--components`) | No (`action.NewInstall`) | N/A | [`zarf package inspect manifests`](https://docs.zarf.dev/commands/zarf_package_inspect_manifests/) |
| `zarf package inspect definition` | Built package's `zarf.yaml` | No | N/A | No | [`zarf package inspect definition`](https://docs.zarf.dev/commands/zarf_package_inspect_definition/) |
| `zarf package inspect sbom` | Pre-generated Syft SBOMs in tarball | `--keys` (`v1beta1` only) | N/A | No (optional via `--skip-sbom`) | [`zarf package inspect sbom`](https://docs.zarf.dev/commands/zarf_package_inspect_sbom/) |
| **Direct OCI layout audit** | `images/index.json` + `images/blobs/sha256/*` | Cross-checked against `zarf.yaml` | Combined with `helm template --is-upgrade` | **Yes** (manifest, layers, config `os`/`architecture`) | [Zarf Packages Reference](https://docs.zarf.dev/ref/packages/) |

---

## Inside a Built `zarf-package-*.tar.zst` Archive

If you extract a real Zarf package with `tar --zstd -tf zarf-package-demo-app-amd64-1.0.0.tar.zst`, you get a clean, predictable directory layout:

| Archive Path | Contents | What the Verification Gate Checks |
| :--- | :--- | :--- |
| `zarf.yaml` | Resolved package definition (note: Zarf `v1.x` writes a **dual-document** YAML file with both `zarf.dev/v1alpha1` and `zarf.dev/v1beta1` docs for `v1beta1` packages). | Parses the `v1beta1` document when present, resolves required vs optional components, and maps declared `images:` per component. |
| `checksums.txt` | SHA-256 digest of every file packed into the archive. | Recomputes SHA-256 hashes to catch corrupted downloads or truncated tarballs before verification. |
| `components/<name>.tar` | Per-component tarball holding packaged Helm charts (`<name>/charts/*.tgz`), bundled values (`<name>/values/*`), and manifests. | Extracts `.tgz` charts so `helm template --is-upgrade` can render upgrade-only hooks and production overrides. |
| `images/oci-layout` | OCI layout marker (`{"imageLayoutVersion":"1.0.0"}`). | Confirms valid OCI Image Layout directory. |
| `images/index.json` | Top-level OCI Image Index listing every bundled image with `org.opencontainers.image.ref.name` and `org.opencontainers.image.base.name` annotations. | Maps canonical image refs to their exact bundled manifest or nested index digest. |
| `images/blobs/sha256/<hex>` | Content-addressed manifest JSON, image config JSON (`os`, `architecture`, `variant`), and compressed filesystem layers. | Verifies every manifest, config, and layer blob exists on disk and inspects each image config's real `os` and `architecture`. |

### Quick Manual Inspection of Bundled OCI Architectures

You can inspect the real CPU architecture of every image inside a Zarf tarball right from a shell using `tar`, `zstd`, and `jq`. Notice how walking through `config.digest` catches single-arch images whose `images/index.json` descriptor has **no** `platform` field at all:

```bash
PKG="zarf-package-demo-app-amd64-1.0.0.tar.zst"
TMPDIR="$(mktemp -d)"
trap 'rm -rf "$TMPDIR"' EXIT

tar --zstd -xf "$PKG" -C "$TMPDIR"

jq -r '.manifests[] | select(.annotations["org.opencontainers.image.ref.name"] != null) | [.annotations["org.opencontainers.image.ref.name"], .mediaType, .digest] | @tsv' \
  "$TMPDIR/images/index.json" | while IFS=$'\t' read -r ref mtype digest; do
  manifest="$TMPDIR/images/blobs/sha256/${digest#sha256:}"
  cfg_digest="$(jq -r '.config.digest // empty' "$manifest")"
  if [ -n "$cfg_digest" ]; then
    cfg="$TMPDIR/images/blobs/sha256/${cfg_digest#sha256:}"
    platform="$(jq -r '"\(.os)/\(.architecture)"' "$cfg")"
    printf "%-65s %s\n" "$ref" "$platform"
  else
    # Multi-arch OCI index (e.g., digest-pinned index SHA): inspect child manifests
    platforms="$(jq -r '.manifests[] | select((.platform.architecture // "unknown") != "unknown") | "\(.platform.os)/\(.platform.architecture)"' "$manifest" | paste -sd, -)"
    printf "%-65s %s\n" "$ref" "index[$platforms]"
  fi
done
```

When we intentionally pinned an `arm64` manifest digest (`registry.k8s.io/pause@sha256:e50b7059b633caf3c1449b8da680d11845cda4506b513ee7a2de00725f0a34a7`) inside an `amd64` Zarf `v1.1.0` package (`zarf package create --architecture amd64`), `zarf package create` exited `0`, `zarf package inspect images` listed the image normally, and `images/index.json` had no `platform` block - yet reading the image config blob immediately printed:

```text
registry.k8s.io/pause@sha256:e50b7059b633caf3c1449b8da680d11845cda4506b513ee7a2de00725f0a34a7 linux/arm64
```

---

## Reproducing the Blind Spots on a Real Zarf Package

Consider a minimal `zarf.dev/v1beta1` package (`zarf.yaml`, recommended for Zarf `v1.0+` per the [v1alpha1 to v1beta1 migration guide](https://docs.zarf.dev/best-practices/v1alpha1-to-v1beta1/)) wrapping a Helm chart that has four real-world image sources:

1. A `Deployment` container (`registry.k8s.io/pause:3.10`).
2. A production-gated `initContainer` enabled only when `migrations.enabled=true` (`registry.k8s.io/e2e-test-images/busybox:1.36.1-1`), accidentally listed only in an `optional: true` debug component.
3. A Helm `pre-upgrade` hook `Job` guarded by `{{- if .Release.IsUpgrade }}` (`registry.k8s.io/pause:3.8`).
4. A custom resource (`kind: CollectorCluster`) specifying a sidecar via split `spec.sidecar.repository` and `spec.sidecar.tag` fields (`registry.k8s.io/pause:3.9`).

If you run `zarf dev find-images . --skip-cosign` against that source directory with default values, Zarf reports only **one** of the four images (`registry.k8s.io/pause:3.10`):

```text
INF packaging local Helm chart name=demo-app source=./charts/demo-app
INF looking for images in component name=core-app resourcesCount=2

components:
  - name: core-app
    images:
      - name: registry.k8s.io/pause:3.10
```

Once you declare every required image explicitly in the required component (using `zarf.dev/v1beta1` syntax), your `zarf.yaml` looks like this:

```yaml
apiVersion: zarf.dev/v1beta1
kind: ZarfPackageConfig
metadata:
  name: demo-app
  version: 1.0.0
  description: Air-gap package with complete explicit image inventory

components:
  - name: core-app
    charts:
      - name: demo-app
        namespace: demo-app
        local:
          path: ./charts/demo-app
    images:
      - name: registry.k8s.io/pause:3.10
      - name: registry.k8s.io/e2e-test-images/busybox:1.36.1-1
      - name: registry.k8s.io/pause:3.8
      - name: registry.k8s.io/pause:3.9

  - name: optional-debug
    optional: true
    images:
      - name: registry.k8s.io/e2e-test-images/busybox:1.36.1-1
```

Now let us automate the verification gate so that nobody can accidentally drop an image, move one into an optional component, ship a single-arch mismatch, or break a differential upgrade package.

---

## Building the Automated Pre-Transfer Verification Gate

Save the following script as `scripts/verify_zarf_images.py`. It requires Python 3.10+, `PyYAML` (`pip install pyyaml`), `zarf`, `helm`, and `zstd` for `.tar.zst` archives (Python 3.14+ also falls back to stdlib `compression.zstd`, and uncompressed `.tar` Zarf packages work with zero external decompression tools).

What it enforces on every run:

1. **Archive integrity**: validates every entry in `checksums.txt` using streaming SHA-256 (safe for multi-gigabyte OCI layers) across both `.tar.zst` and uncompressed `.tar` Zarf packages.
2. **Dual-schema `zarf.yaml` parsing**: handles both legacy `v1alpha1` single-document files and Zarf `v1.x` dual-document `v1alpha1` + `v1beta1` `zarf.yaml` streams, including images declared under `images:` or `imageArchives:`.
3. **Component-scoped ownership**: separates images declared in **selected** components (required + `--components`) from images stranded in **unselected optional** components.
4. **Install + Upgrade manifest rendering**: runs both `zarf package inspect manifests` and `helm template --is-upgrade --include-crds` against the packaged `.tgz` charts (matching Zarf's exact chart and values archive naming) using your target `--kube-version` and environment `--helm-values`.
5. **Deep image extraction**: inspects `containers`, `initContainers`, `ephemeralContainers`, OCI `volumes[*].image.reference` (including untagged refs and `:tag@sha256:...` pins), container `args`/`command` image flags, `*_IMAGE` env vars, CRD image keys (`image`, `baseImage`, `sidecarImage`, `package`), split `{registry, repository, tag/digest}` blocks, plus optional `--extra-required-images` for operator-hardcoded images.
6. **Canonical OCI normalization & Zarf CRC32 diagnostics**: normalizes short names (`nginx:1.27` -> `docker.io/library/nginx:1.27`), matches Zarf's digest-overrides-tag semantics, and prints the exact `127.0.0.1:31999/...-zarf-<crc32>` reference that `zarf-agent` would fail on.
7. **Full OCI layout & CPU architecture audit**: walks `images/index.json` -> manifest blob -> layer existence -> **image config blob** `os`/`architecture`, including `--base-package` support for `--differential` builds.

```python
#!/usr/bin/env python3
"""
Pre-transfer air-gap verification gate for Zarf packages (.tar.zst / .tar).

Verifies that every container image required by selected components (across
install AND upgrade Helm renders, initContainers, Helm hooks, CRDs, and
optional operator image manifests) is:
  1. Declared in a selected component (not stranded in an unselected optional
     component),
  2. Physically present with valid manifest, config, and layer blobs in the
     package's OCI layout (images/index.json + images/blobs/sha256/*) or an
     explicit --base-package for differential builds, and
  3. Built for the target OS/CPU architecture (e.g., linux/amd64), catching
     single-arch mismatches that zarf package create and inspect images miss.
"""

from __future__ import annotations

import argparse
import hashlib
import json
import re
import shutil
import subprocess
import sys
import tarfile
import tempfile
import zlib
from dataclasses import dataclass, field
from pathlib import Path
from typing import Any

import yaml

ZSTD_MAGIC = b"\x28\xb5\x2f\xfd"
INDEX_MEDIA_TYPES = {
    "application/vnd.oci.image.index.v1+json",
    "application/vnd.docker.distribution.manifest.list.v2+json",
}
MANIFEST_MEDIA_TYPES = {
    "application/vnd.oci.image.manifest.v1+json",
    "application/vnd.docker.distribution.manifest.v2+json",
}
COSIGN_SUFFIXES = (".sig", ".att", ".sbom")
IMAGE_KEY_NAMES = {
    "image",
    "baseimage",
    "sidecarimage",
    "initimage",
    "imageref",
    "package",
}
IMAGE_FLAG_RE = re.compile(
    r"(?:^|(?i:--[a-z0-9._-]*image=|--[a-z0-9._-]*reloader=))"
    r"([a-z0-9][a-z0-9._-]*(?::[0-9]+)?/[a-z0-9._/-]+"
    r"(?::[A-Za-z0-9._-]+(?:@sha256:[a-f0-9]{64})?|@sha256:[a-f0-9]{64}))$"
)
STRICT_REF_RE = re.compile(
    r"^(?:[a-z0-9][a-z0-9._-]*(?::[0-9]+)?/)?[a-z0-9._/-]+"
    r"(?::[A-Za-z0-9._-]+(?:@sha256:[a-f0-9]{64})?|@sha256:[a-f0-9]{64})$"
)
EXPLICIT_REF_RE = re.compile(
    r"^(?:[a-z0-9][a-z0-9._-]*(?::[0-9]+)?/)?[a-z0-9._/-]+"
    r"(?::[A-Za-z0-9._-]+)?(?:@sha256:[a-f0-9]{64})?$"
)
CONTAINER_ITEM_PATH_RE = re.compile(
    r"(?:^|\.)(?:containers|initContainers|ephemeralContainers)\[\d+\]$"
)


@dataclass
class CanonicalRef:
    raw: str
    host: str
    path: str
    tag: str
    digest: str

    @property
    def name(self) -> str:
        return f"{self.host}/{self.path}"

    @property
    def key(self) -> str:
        # Matches Zarf's transform.ImageTransformHost semantics: when a digest
        # is present, the tag is ignored and the pull happens by digest.
        if self.digest:
            return f"{self.name}@{self.digest}"
        return f"{self.name}:{self.tag}"

    def zarf_rewritten(self, registry_host: str = "127.0.0.1:31999") -> str:
        if self.digest:
            return f"{registry_host}/{self.path}@{self.digest}"
        crc = zlib.crc32(self.name.encode("utf-8")) & 0xFFFFFFFF
        return f"{registry_host}/{self.path}:{self.tag}-zarf-{crc}"


@dataclass
class BundledImage:
    ref: CanonicalRef
    digest: str
    platforms: set[tuple[str, str]] = field(default_factory=set)
    missing_blobs: list[str] = field(default_factory=list)
    is_cosign_artifact: bool = False


def canonicalize_ref(raw: str) -> CanonicalRef:
    ref = raw.strip()
    if ref.startswith("oci://"):
        ref = ref[len("oci://") :]

    digest = ""
    if "@" in ref:
        ref, digest = ref.split("@", 1)

    # Split tag carefully (do not split registry host:port)
    last_slash = ref.rfind("/")
    last_colon = ref.rfind(":")
    tag = ""
    if last_colon > last_slash:
        tag = ref[last_colon + 1 :]
        ref = ref[:last_colon]

    if not tag and not digest:
        tag = "latest"

    parts = ref.split("/")
    if len(parts) == 1:
        host = "docker.io"
        path = f"library/{parts[0]}"
    elif "." in parts[0] or ":" in parts[0] or parts[0] == "localhost":
        host = "docker.io" if parts[0] == "index.docker.io" else parts[0]
        path = "/".join(parts[1:])
        if host == "docker.io" and "/" not in path:
            path = f"library/{path}"
    else:
        host = "docker.io"
        path = ref

    return CanonicalRef(raw=raw, host=host, path=path, tag=tag, digest=digest)


def run_cmd(cmd: list[str], allow_fail: bool = False) -> subprocess.CompletedProcess[str]:
    proc = subprocess.run(cmd, capture_output=True, text=True)
    if proc.returncode != 0 and not allow_fail:
        raise RuntimeError(
            f"Command failed ({proc.returncode}): {' '.join(cmd)}\n{proc.stderr.strip()}"
        )
    return proc


def safe_extract_tar(tf: tarfile.TarFile, dest_dir: Path) -> None:
    if hasattr(tarfile, "data_filter"):
        tf.extractall(dest_dir, filter="data")
    else:
        tf.extractall(dest_dir)


def extract_package_archive(archive_path: Path, dest_dir: Path) -> None:
    if not archive_path.exists():
        raise RuntimeError(f"Package archive not found: {archive_path}")

    with archive_path.open("rb") as fh:
        magic = fh.read(4)

    # Uncompressed .tar (metadata.uncompressed: true) or standard tar compression
    if magic != ZSTD_MAGIC:
        with tarfile.open(archive_path, "r:*") as tf:
            safe_extract_tar(tf, dest_dir)
        return

    # Zstd-compressed .tar.zst archive
    if shutil.which("zstd"):
        with subprocess.Popen(
            ["zstd", "-dc", str(archive_path)],
            stdout=subprocess.PIPE,
            stderr=subprocess.PIPE,
        ) as zproc:
            assert zproc.stdout is not None and zproc.stderr is not None
            try:
                with tarfile.open(fileobj=zproc.stdout, mode="r|*") as tf:
                    safe_extract_tar(tf, dest_dir)
            finally:
                zproc.stdout.close()
            stderr_text = zproc.stderr.read().decode("utf-8", errors="replace").strip()
            if zproc.wait() != 0:
                raise RuntimeError(
                    f"zstd failed to decompress {archive_path}: {stderr_text}"
                )
        return

    # Fallback: Python 3.14+ stdlib compression.zstd
    try:
        from compression import zstd as py_zstd  # type: ignore[import-not-found]
    except ImportError:
        py_zstd = None
    if py_zstd is not None:
        with py_zstd.open(archive_path, "rb") as zf:
            with tarfile.open(fileobj=zf, mode="r|*") as tf:
                safe_extract_tar(tf, dest_dir)
        return

    proc = run_cmd(
        ["tar", "--zstd", "-xf", str(archive_path), "-C", str(dest_dir)],
        allow_fail=True,
    )
    if proc.returncode != 0:
        raise RuntimeError(
            f"Unable to extract zstd archive {archive_path}. "
            f"Install the 'zstd' CLI (e.g., 'brew install zstd' or 'apt-get install zstd').\n"
            f"{proc.stderr.strip()}"
        )


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as fh:
        while chunk := fh.read(1024 * 1024):
            h.update(chunk)
    return h.hexdigest()


def verify_checksums(pkg_dir: Path) -> list[str]:
    errors: list[str] = []
    checksums_file = pkg_dir / "checksums.txt"
    if not checksums_file.exists():
        return ["checksums.txt missing from package archive"]

    for line in checksums_file.read_text().splitlines():
        line = line.strip()
        if not line:
            continue
        expected_hash, rel_path = line.split(None, 1)
        rel_path = rel_path.lstrip("*")
        target = pkg_dir / rel_path
        if not target.exists():
            errors.append(f"checksums.txt references missing file: {rel_path}")
            continue
        actual_hash = sha256_file(target)
        if actual_hash != expected_hash:
            errors.append(
                f"checksum mismatch for {rel_path}: expected {expected_hash}, got {actual_hash}"
            )
    return errors


def parse_component_images(component: dict[str, Any]) -> list[str]:
    result: list[str] = []
    for entry in component.get("images") or []:
        if isinstance(entry, str):
            result.append(entry)
        elif isinstance(entry, dict) and entry.get("name"):
            result.append(str(entry["name"]))
    for archive in component.get("imageArchives") or []:
        if not isinstance(archive, dict):
            continue
        for entry in archive.get("images") or []:
            if isinstance(entry, str):
                result.append(entry)
            elif isinstance(entry, dict) and entry.get("name"):
                result.append(str(entry["name"]))
    return result


def is_component_required(component: dict[str, Any], api_version: str) -> bool:
    if api_version == "zarf.dev/v1beta1":
        return not bool(component.get("optional", False))
    return bool(component.get("required", False))


def select_components(
    zarf_def: dict[str, Any], requested: list[str] | None
) -> tuple[list[dict[str, Any]], list[dict[str, Any]]]:
    api_version = str(zarf_def.get("apiVersion", "zarf.dev/v1alpha1"))
    requested_set = {c.strip() for c in (requested or []) if c.strip()}
    selected: list[dict[str, Any]] = []
    unselected: list[dict[str, Any]] = []

    for comp in zarf_def.get("components") or []:
        name = comp.get("name", "")
        required = is_component_required(comp, api_version)
        if required or (requested_set and name in requested_set):
            selected.append(comp)
        else:
            unselected.append(comp)
    return selected, unselected


def inspect_oci_layout(pkg_dir: Path) -> dict[str, BundledImage]:
    """Walk images/index.json -> manifest -> config blobs to verify real platforms."""
    bundled: dict[str, BundledImage] = {}
    images_dir = pkg_dir / "images"
    index_path = images_dir / "index.json"
    if not index_path.exists():
        return bundled

    index_data = json.loads(index_path.read_text())
    blobs_dir = images_dir / "blobs" / "sha256"

    def read_blob_json(digest_str: str, missing: list[str]) -> dict[str, Any] | None:
        if not digest_str.startswith("sha256:"):
            return None
        hex_digest = digest_str.split(":", 1)[1]
        blob_path = blobs_dir / hex_digest
        if not blob_path.exists():
            missing.append(digest_str)
            return None
        return json.loads(blob_path.read_text())

    def collect_platforms(
        desc: dict[str, Any], platforms: set[tuple[str, str]], missing: list[str]
    ) -> None:
        media_type = desc.get("mediaType", "")
        digest_str = desc.get("digest", "")
        blob = read_blob_json(digest_str, missing)
        if blob is None:
            return

        if media_type in INDEX_MEDIA_TYPES or "manifests" in blob:
            for child in blob.get("manifests") or []:
                child_plat = child.get("platform") or {}
                if child_plat.get("os") == "unknown" and child_plat.get("architecture") == "unknown":
                    # Skip BuildKit attestation / provenance descriptors
                    continue
                collect_platforms(child, platforms, missing)
        elif media_type in MANIFEST_MEDIA_TYPES or "config" in blob:
            # Verify every referenced layer blob is physically present
            for layer in blob.get("layers") or []:
                ldig = layer.get("digest", "")
                if ldig.startswith("sha256:"):
                    if not (blobs_dir / ldig.split(":", 1)[1]).exists():
                        missing.append(ldig)
            cfg_desc = blob.get("config") or {}
            cfg_digest = cfg_desc.get("digest", "")
            cfg_blob = read_blob_json(cfg_digest, missing) if cfg_digest else None
            if cfg_blob and (cfg_blob.get("os") or cfg_blob.get("architecture")):
                platforms.add(
                    (
                        str(cfg_blob.get("os", "")),
                        str(cfg_blob.get("architecture", "")),
                    )
                )

    for desc in index_data.get("manifests") or []:
        annotations = desc.get("annotations") or {}
        ref_name = annotations.get("org.opencontainers.image.ref.name") or annotations.get(
            "org.opencontainers.image.base.name"
        )
        if not ref_name:
            continue
        cref = canonicalize_ref(ref_name)
        platforms: set[tuple[str, str]] = set()
        missing: list[str] = []
        collect_platforms(desc, platforms, missing)
        is_cosign = cref.tag.endswith(COSIGN_SUFFIXES)
        bundled[cref.key] = BundledImage(
            ref=cref,
            digest=desc.get("digest", ""),
            platforms=platforms,
            missing_blobs=missing,
            is_cosign_artifact=is_cosign,
        )
    return bundled


def extract_images_from_docs(
    docs: list[dict[str, Any]],
    render_mode: str,
    include_helm_tests: bool,
) -> dict[str, set[str]]:
    """Extract canonical_ref -> set of provenance descriptions from K8s YAML."""
    required: dict[str, set[str]] = {}

    def record(raw_image: str, provenance: str, allow_untagged: bool = False) -> None:
        raw_image = raw_image.strip()
        if not raw_image or "://" in raw_image or " " in raw_image:
            return
        pattern = EXPLICIT_REF_RE if allow_untagged else STRICT_REF_RE
        if not pattern.match(raw_image):
            return
        cref = canonicalize_ref(raw_image)
        required.setdefault(cref.key, set()).add(provenance)

    def join_path(base: str, leaf: str) -> str:
        return f"{base}.{leaf}" if base else leaf

    def walk(node: Any, res_label: str, path: str) -> None:
        if isinstance(node, dict):
            # 1. Standard PodSpec container lists
            for list_key in ("containers", "initContainers", "ephemeralContainers"):
                items = node.get(list_key)
                if isinstance(items, list):
                    for idx, container in enumerate(items):
                        if not isinstance(container, dict):
                            continue
                        item_path = f"{join_path(path, list_key)}[{idx}]"
                        img = container.get("image")
                        if isinstance(img, str):
                            record(
                                img,
                                f"{render_mode}:{res_label}:{item_path}.image",
                                allow_untagged=True,
                            )
                        # Check args / command flags (e.g., --prometheus-config-reloader=...)
                        for arg_key in ("args", "command"):
                            for arg in container.get(arg_key) or []:
                                if isinstance(arg, str):
                                    m = IMAGE_FLAG_RE.match(arg)
                                    if m:
                                        record(
                                            m.group(1),
                                            f"{render_mode}:{res_label}:{item_path}.{arg_key}",
                                        )
                        # Check RELATED_IMAGE_* or *_IMAGE env vars
                        for env in container.get("env") or []:
                            if isinstance(env, dict):
                                ename = str(env.get("name", ""))
                                eval_ = env.get("value")
                                if (
                                    isinstance(eval_, str)
                                    and ("IMAGE" in ename.upper())
                                    and ("/" in eval_ or ":" in eval_)
                                ):
                                    record(
                                        eval_,
                                        f"{render_mode}:{res_label}:{item_path}.env[{ename}]",
                                    )

            # 2. Kubernetes OCI Image Volumes (volumes[*].image.reference)
            if isinstance(node.get("volumes"), list):
                for idx, vol in enumerate(node["volumes"]):
                    if isinstance(vol, dict) and isinstance(vol.get("image"), dict):
                        ref = vol["image"].get("reference")
                        if isinstance(ref, str):
                            vol_path = f"{join_path(path, 'volumes')}[{idx}].image.reference"
                            record(ref, f"{render_mode}:{res_label}:{vol_path}", allow_untagged=True)

            # 3. Split CRD image blocks: {registry?, repository, tag|digest}
            repo = node.get("repository")
            tag = node.get("tag")
            digest = node.get("digest")
            valid_tag = isinstance(tag, (str, int, float)) and not isinstance(tag, bool)
            if isinstance(repo, str) and (valid_tag or isinstance(digest, str)):
                prefix = (
                    f"{node['registry'].rstrip('/')}/"
                    if isinstance(node.get("registry"), str) and node["registry"]
                    else ""
                )
                if isinstance(digest, str) and digest.startswith("sha256:"):
                    record(
                        f"{prefix}{repo}@{digest}",
                        f"{render_mode}:{res_label}:{join_path(path, 'repository+digest')}",
                    )
                elif valid_tag and str(tag) != "":
                    record(
                        f"{prefix}{repo}:{tag}",
                        f"{render_mode}:{res_label}:{join_path(path, 'repository+tag')}",
                    )

            # 4. Direct CRD string image keys (image, baseImage, sidecarImage, package, ...)
            for k, v in node.items():
                if isinstance(v, str) and k.lower() in IMAGE_KEY_NAMES:
                    if not (k.lower() == "image" and CONTAINER_ITEM_PATH_RE.search(path)):
                        record(v, f"{render_mode}:{res_label}:{join_path(path, k)}")
                elif isinstance(v, (dict, list)):
                    walk(v, res_label, join_path(path, str(k)))
        elif isinstance(node, list):
            for idx, item in enumerate(node):
                walk(item, res_label, f"{path}[{idx}]")

    for doc in docs:
        if not isinstance(doc, dict) or not doc.get("kind"):
            continue
        meta = doc.get("metadata") or {}
        annotations = meta.get("annotations") or {}
        hook = str(annotations.get("helm.sh/hook", ""))
        if not include_helm_tests and "test" in {h.strip() for h in hook.split(",")}:
            continue
        kind = doc.get("kind", "Unknown")
        ns = meta.get("namespace", "default")
        name = meta.get("name", "unnamed")
        walk(doc, f"{kind}/{ns}/{name}", "")

    return required


def parse_yaml_stream(raw_yaml: str) -> list[dict[str, Any]]:
    docs: list[dict[str, Any]] = []
    for doc in yaml.safe_load_all(raw_yaml):
        if isinstance(doc, dict):
            docs.append(doc)
    return docs


def render_install_manifests(
    zarf_bin: str,
    pkg_path: Path,
    selected_components: list[dict[str, Any]],
    kube_version: str | None,
    zarf_values: list[str],
    set_values: list[str],
    set_variables: list[str],
) -> list[dict[str, Any]]:
    selected_names = [c["name"] for c in selected_components]
    has_k8s_resources = any(
        (c.get("charts") or c.get("manifests")) for c in selected_components
    )
    if not selected_names or not has_k8s_resources:
        return []

    cmd = [
        zarf_bin,
        "package",
        "inspect",
        "manifests",
        str(pkg_path),
        "--no-color",
        "--log-level",
        "error",
        "--components",
        ",".join(selected_names),
    ]
    if kube_version:
        cmd.extend(["--kube-version", kube_version])
    for vf in zarf_values:
        cmd.extend(["--values", vf])
    for sv in set_values:
        cmd.extend(["--set-values", sv])
    for svar in set_variables:
        cmd.extend(["--set-variables", svar])

    proc = run_cmd(cmd, allow_fail=True)
    if proc.returncode != 0:
        if "0 manifests found" in proc.stderr:
            return []
        raise RuntimeError(
            f"Command failed ({proc.returncode}): {' '.join(cmd)}\n{proc.stderr.strip()}"
        )
    return parse_yaml_stream(proc.stdout)


def render_helm_chart_manifests(
    helm_bin: str,
    pkg_dir: Path,
    selected_components: list[dict[str, Any]],
    api_version: str,
    kube_version: str | None,
    helm_values: list[str],
) -> tuple[list[dict[str, Any]], list[dict[str, Any]]]:
    """
    Re-render every bundled Helm chart inside selected components for BOTH
    install and --is-upgrade passes with caller-supplied --helm-values so
    upgrade-only hooks and values-gated initContainers are verified too.
    """
    install_docs: list[dict[str, Any]] = []
    upgrade_docs: list[dict[str, Any]] = []
    with tempfile.TemporaryDirectory(prefix="zarf-charts-") as comp_tmp:
        comp_tmp_path = Path(comp_tmp)
        for comp in selected_components:
            cname = comp.get("name", "")
            charts = comp.get("charts") or []
            if not charts:
                continue
            comp_tar = pkg_dir / "components" / f"{cname}.tar"
            if not comp_tar.exists():
                continue
            with tarfile.open(comp_tar, "r:*") as tf:
                safe_extract_tar(tf, comp_tmp_path)

            charts_dir = comp_tmp_path / cname / "charts"
            values_dir = comp_tmp_path / cname / "values"
            if not charts_dir.exists():
                continue

            for chart_def in charts:
                chart_name = str(chart_def.get("name", ""))
                release_name = str(chart_def.get("releaseName") or chart_name)
                namespace = str(chart_def.get("namespace") or "default")
                # Matches Zarf v1.1.0 layout.chartStem: v1beta1 archives are
                # versionless (<name>.tgz); v1alpha1 uses <name>-<version>.tgz.
                chart_version = (
                    ""
                    if api_version == "zarf.dev/v1beta1"
                    else str(chart_def.get("version") or "")
                )
                stem = f"{chart_name}-{chart_version}" if chart_version else chart_name
                chart_tgz = charts_dir / f"{stem}.tgz"
                if not chart_tgz.exists():
                    fallback = charts_dir / f"{chart_name}.tgz"
                    if fallback.exists():
                        chart_tgz = fallback
                        stem = chart_name
                    else:
                        continue

                base_cmd = [
                    helm_bin,
                    "template",
                    release_name,
                    str(chart_tgz),
                    "--namespace",
                    namespace,
                    "--include-crds",
                ]
                if kube_version:
                    base_cmd.extend(["--kube-version", kube_version])
                if values_dir.exists():
                    idx = 0
                    while (vf := values_dir / f"{stem}-{idx}").exists():
                        base_cmd.extend(["-f", str(vf)])
                        idx += 1
                for hv in helm_values:
                    base_cmd.extend(["-f", hv])

                if helm_values:
                    install_docs.extend(parse_yaml_stream(run_cmd(base_cmd).stdout))
                upgrade_docs.extend(
                    parse_yaml_stream(run_cmd(base_cmd + ["--is-upgrade"]).stdout)
                )
    return install_docs, upgrade_docs


def load_package_inventory(
    pkg_path: Path,
    requested_components: list[str] | None,
    work_dir: Path,
) -> tuple[dict[str, Any], list[dict[str, Any]], list[dict[str, Any]], dict[str, BundledImage], list[str]]:
    extract_package_archive(pkg_path, work_dir)
    checksum_errors = verify_checksums(work_dir)
    zarf_docs = [d for d in yaml.safe_load_all((work_dir / "zarf.yaml").read_text()) if isinstance(d, dict)]
    if not zarf_docs:
        raise RuntimeError(f"zarf.yaml inside {pkg_path} is empty")
    # Zarf v1.x writes dual-document zarf.yaml (v1alpha1 + v1beta1) for v1beta1 packages;
    # prefer v1beta1 when present, otherwise use the first document.
    zarf_def = next((d for d in zarf_docs if d.get("apiVersion") == "zarf.dev/v1beta1"), zarf_docs[0])
    selected, unselected = select_components(zarf_def, requested_components)
    bundled = inspect_oci_layout(work_dir)
    return zarf_def, selected, unselected, bundled, checksum_errors


def main() -> int:
    parser = argparse.ArgumentParser(
        description="Verify a Zarf package contains every required image and target CPU architecture before crossing the air gap."
    )
    parser.add_argument("package", type=Path, help="Path to zarf-package-*.tar.zst (or .tar)")
    parser.add_argument("--components", default="", help="Comma-separated optional components to deploy (required components are always included)")
    parser.add_argument("--architecture", default="", help="Expected CPU architecture (defaults to package metadata.architecture)")
    parser.add_argument("--os", dest="target_os", default="linux", help="Expected container OS (default: linux)")
    parser.add_argument("--kube-version", default="", help="Target air-gapped Kubernetes version for Helm templating (e.g., 1.31.0)")
    parser.add_argument("--helm-values", action="append", default=[], help="Helm values file(s) passed to install and --is-upgrade renders (repeatable)")
    parser.add_argument("--zarf-values", action="append", default=[], help="Zarf package values file(s) passed to zarf package inspect manifests")
    parser.add_argument("--set-values", action="append", default=[], help="Zarf --set-values entries (key.path=value)")
    parser.add_argument("--set-variables", action="append", default=[], help="Zarf --set-variables entries (KEY=value)")
    parser.add_argument("--base-package", type=Path, action="append", default=[], help="Base package(s) already deployed in the air gap (for --differential packages)")
    parser.add_argument("--extra-required-images", type=Path, default=None, help="Text file with one extra image ref per line (e.g., operator-hardcoded images)")
    parser.add_argument("--include-helm-tests", action="store_true", help="Also verify images referenced by helm.sh/hook: test Pods")
    parser.add_argument("--zarf-bin", default="zarf", help="Path to zarf CLI binary")
    parser.add_argument("--helm-bin", default="helm", help="Path to helm CLI binary")
    args = parser.parse_args()

    requested_comps = [c.strip() for c in args.components.split(",") if c.strip()]

    try:
        with tempfile.TemporaryDirectory(prefix="zarf-gate-") as tmp:
            tmp_path = Path(tmp)
            pkg_dir = tmp_path / "target"
            pkg_dir.mkdir()

            zarf_def, selected, unselected, bundled, checksum_errors = load_package_inventory(
                args.package, requested_comps, pkg_dir
            )
            api_version = str(zarf_def.get("apiVersion", "zarf.dev/v1alpha1"))
            target_arch = args.architecture or str((zarf_def.get("metadata") or {}).get("architecture", "amd64"))
            selected_names = [c["name"] for c in selected]

            # Track which canonical images are declared by SELECTED vs UNSELECTED components
            selected_declared: dict[str, str] = {}
            unselected_declared: dict[str, str] = {}
            for comp in selected:
                for raw in parse_component_images(comp):
                    selected_declared[canonicalize_ref(raw).key] = comp["name"]
            for comp in unselected:
                for raw in parse_component_images(comp):
                    k = canonicalize_ref(raw).key
                    if k not in selected_declared:
                        unselected_declared[k] = comp["name"]

            # Load any base packages (for --differential Zarf builds)
            base_bundled: dict[str, BundledImage] = {}
            base_selected_declared: dict[str, str] = {}
            for idx, base_path in enumerate(args.base_package):
                bdir = tmp_path / f"base-{idx}"
                bdir.mkdir()
                _, bsel, _, bbund, berr = load_package_inventory(base_path, requested_comps, bdir)
                checksum_errors.extend([f"base[{base_path.name}]: {e}" for e in berr])
                base_bundled.update(bbund)
                for comp in bsel:
                    for raw in parse_component_images(comp):
                        base_selected_declared[canonicalize_ref(raw).key] = f"{base_path.name}:{comp['name']}"

            # Render install manifests via Zarf + install/upgrade manifests via Helm
            install_docs = render_install_manifests(
                args.zarf_bin,
                args.package,
                selected,
                args.kube_version or None,
                args.zarf_values,
                args.set_values,
                args.set_variables,
            )
            helm_install_docs, upgrade_docs = render_helm_chart_manifests(
                args.helm_bin,
                pkg_dir,
                selected,
                api_version,
                args.kube_version or None,
                args.helm_values,
            )

            required: dict[str, set[str]] = {}
            for mode, docs in (
                ("install", install_docs + helm_install_docs),
                ("upgrade", upgrade_docs),
            ):
                extracted = extract_images_from_docs(docs, mode, args.include_helm_tests)
                for k, sources in extracted.items():
                    required.setdefault(k, set()).update(sources)

            if args.extra_required_images is not None:
                if not args.extra_required_images.exists():
                    raise RuntimeError(
                        f"--extra-required-images file not found: {args.extra_required_images}"
                    )
                for line in args.extra_required_images.read_text().splitlines():
                    line = line.strip()
                    if line and not line.startswith("#"):
                        required.setdefault(canonicalize_ref(line).key, set()).add(
                            f"extra-list:{args.extra_required_images.name}"
                        )

            # Evaluate coverage, component ownership, blob completeness, and architecture
            missing_images: list[tuple[str, set[str]]] = []
            unselected_only: list[tuple[str, str, set[str]]] = []
            arch_mismatches: list[tuple[str, set[tuple[str, str]]]] = []
            blob_errors: list[tuple[str, list[str]]] = []
            verified_ok: list[tuple[str, str, set[tuple[str, str]]]] = []

            for req_key in sorted(required):
                sources = required[req_key]
                in_target = req_key in selected_declared and req_key in bundled
                in_base = req_key in base_selected_declared and req_key in base_bundled

                if in_target:
                    bimg = bundled[req_key]
                    origin = f"component:{selected_declared[req_key]}"
                elif in_base:
                    bimg = base_bundled[req_key]
                    origin = f"base:{base_selected_declared[req_key]}"
                elif req_key in unselected_declared:
                    unselected_only.append((req_key, unselected_declared[req_key], sources))
                    continue
                else:
                    missing_images.append((req_key, sources))
                    continue

                if bimg.missing_blobs:
                    blob_errors.append((req_key, bimg.missing_blobs))
                if not bimg.is_cosign_artifact and (args.target_os, target_arch) not in bimg.platforms:
                    arch_mismatches.append((req_key, bimg.platforms))
                else:
                    verified_ok.append((req_key, origin, bimg.platforms))

            # Also validate architecture of EVERY selected bundled image (even if not
            # referenced in static YAML, e.g. operator-spawned images declared explicitly)
            for decl_key in sorted(selected_declared):
                if decl_key in required:
                    continue
                bimg = bundled.get(decl_key)
                if not bimg:
                    if decl_key not in base_bundled:
                        blob_errors.append((decl_key, ["missing from images/index.json"]))
                    continue
                if bimg.missing_blobs:
                    blob_errors.append((decl_key, bimg.missing_blobs))
                if not bimg.is_cosign_artifact and (args.target_os, target_arch) not in bimg.platforms:
                    arch_mismatches.append((decl_key, bimg.platforms))

            # Print human-readable verification report
            print(f"Package      : {args.package.name}")
            print(f"Target Arch  : {args.target_os}/{target_arch}")
            print(f"Components   : {', '.join(selected_names) or '(none)'}")
            print(f"Required Refs: {len(required)}")
            print(f"Bundled OCI  : {len(bundled)} (base: {len(base_bundled)})")
            print("-" * 72)

            if verified_ok:
                print(f"[OK] Verified required images ({len(verified_ok)}):")
                for ref_key, origin, plats in verified_ok:
                    plat_str = ", ".join(f"{o}/{a}" for o, a in sorted(plats)) or "artifact"
                    print(f"  + {ref_key}  [{origin}]  platforms={plat_str}")

            if unselected_only:
                print(f"\n[FAIL] Required images trapped in UNSELECTED optional components ({len(unselected_only)}):")
                for ref_key, comp_name, sources in unselected_only:
                    print(f"  ! {ref_key} (declared only in optional component '{comp_name}')")
                    for s in sorted(sources):
                        print(f"      needed by: {s}")

            if missing_images:
                print(f"\n[FAIL] Missing required images ({len(missing_images)}):")
                for ref_key, sources in missing_images:
                    rewritten = canonicalize_ref(ref_key).zarf_rewritten()
                    print(f"  ! {ref_key}")
                    print(f"      zarf-agent would rewrite to: {rewritten}")
                    for s in sorted(sources):
                        print(f"      needed by: {s}")

            if arch_mismatches:
                print(f"\n[FAIL] CPU architecture mismatches (expected {args.target_os}/{target_arch}):")
                for ref_key, plats in arch_mismatches:
                    plat_str = ", ".join(f"{o}/{a}" for o, a in sorted(plats)) or "(none)"
                    print(f"  ! {ref_key} -> bundled platforms: [{plat_str}]")

            if blob_errors:
                print(f"\n[FAIL] Missing OCI blobs ({len(blob_errors)}):")
                for ref_key, blobs in blob_errors:
                    print(f"  ! {ref_key} -> missing: {', '.join(blobs)}")

            if checksum_errors:
                print(f"\n[FAIL] Archive checksum errors ({len(checksum_errors)}):")
                for err in checksum_errors:
                    print(f"  ! {err}")

            failed = bool(
                missing_images or unselected_only or arch_mismatches or blob_errors or checksum_errors
            )
            print("-" * 72)
            print("GATE RESULT: FAIL" if failed else "GATE RESULT: PASS")
            return 1 if failed else 0
    except RuntimeError as exc:
        print(f"[ERROR] {exc}", file=sys.stderr)
        return 2


if __name__ == "__main__":
    sys.exit(main())
```

---

## Live Verification Results Across Four Real Scenarios

Running `verify_zarf_images.py` against real Zarf `v1.1.0` packages demonstrates every failure class before anything leaves the connected build runner.

### Scenario 1: Incomplete Package (Optional Component Trap + Upgrade Hook + CRD)

```bash
python3 scripts/verify_zarf_images.py \
  dist/zarf-package-demo-app-amd64-1.0.0.tar.zst \
  --kube-version 1.31.0 \
  --helm-values deploy/prod-values.yaml
```

```text
Package      : zarf-package-demo-app-amd64-1.0.0.tar.zst
Target Arch  : linux/amd64
Components   : core-app
Required Refs: 4
Bundled OCI  : 2 (base: 0)
------------------------------------------------------------------------
[OK] Verified required images (1):
  + registry.k8s.io/pause:3.10  [component:core-app]  platforms=linux/amd64

[FAIL] Required images trapped in UNSELECTED optional components (1):
  ! registry.k8s.io/e2e-test-images/busybox:1.36.1-1 (declared only in optional component 'optional-debug')
      needed by: install:Deployment/demo-app/demo-app-web:spec.template.spec.initContainers[0].image
      needed by: upgrade:Deployment/demo-app/demo-app-web:spec.template.spec.initContainers[0].image

[FAIL] Missing required images (2):
  ! registry.k8s.io/pause:3.8
      zarf-agent would rewrite to: 127.0.0.1:31999/pause:3.8-zarf-3787916693
      needed by: upgrade:Job/demo-app/demo-app-db-migrate:spec.template.spec.containers[0].image
  ! registry.k8s.io/pause:3.9
      zarf-agent would rewrite to: 127.0.0.1:31999/pause:3.9-zarf-3787916693
      needed by: install:CollectorCluster/demo-app/demo-app-collector:spec.sidecar.repository+tag
      needed by: upgrade:CollectorCluster/demo-app/demo-app-collector:spec.sidecar.repository+tag
------------------------------------------------------------------------
GATE RESULT: FAIL
```

All three blind spots that passed `zarf dev find-images` and `zarf package inspect images` are caught immediately with exact resource provenance and the CRC32 tag `zarf-agent` would have requested from `127.0.0.1:31999`.

### Scenario 2: Single-Platform `arm64` Image Smuggled Into an `amd64` Package

When an upstream digest or local Docker-daemon fallback image resolves to a single-platform `linux/arm64` manifest inside an `amd64` build:

```text
[FAIL] CPU architecture mismatches (expected linux/amd64):
  ! registry.k8s.io/pause@sha256:e50b7059b633caf3c1449b8da680d11845cda4506b513ee7a2de00725f0a34a7 -> bundled platforms: [linux/arm64]
------------------------------------------------------------------------
GATE RESULT: FAIL
```

### Scenario 3: Fixed `v1beta1` Package Passing the Gate

After adding all four multi-arch images to `core-app` and rebuilding with `zarf package create --architecture amd64`:

```text
Package      : zarf-package-demo-app-amd64-1.0.0.tar.zst
Target Arch  : linux/amd64
Components   : core-app
Required Refs: 4
Bundled OCI  : 4 (base: 0)
------------------------------------------------------------------------
[OK] Verified required images (4):
  + registry.k8s.io/e2e-test-images/busybox:1.36.1-1  [component:core-app]  platforms=linux/amd64
  + registry.k8s.io/pause:3.10  [component:core-app]  platforms=linux/amd64
  + registry.k8s.io/pause:3.8  [component:core-app]  platforms=linux/amd64
  + registry.k8s.io/pause:3.9  [component:core-app]  platforms=linux/amd64
------------------------------------------------------------------------
GATE RESULT: PASS
```

### Scenario 4: Handling `--differential` Zarf Packages

When creating incremental releases with `zarf package create --differential zarf-package-demo-app-amd64-1.0.0.tar.zst`, Zarf's [`applyDifferentialResources`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/pkg/packager/assemble/differential.go) omits any image whose exact string existed in the base package (except mutable tags `:latest`, `:stable`, and `:nightly`).

Watch out for a subtle differential trap: if an image existed only in an *unselected optional* component of `1.0.0`, Zarf still strips it from the `1.1.0` differential archive because `differentialResources` indexes all components in the previous package. Passing `--base-package` to our verifier checks `selected_components(target) union selected_components(base)` and catches that exact gap. In this `1.1.0` release (which bumps the upgrade-hook image from `pause:3.8` to `pause:3.7`), only `pause:3.7` is bundled in the differential tarball while the other three images are verified from `1.0.0`'s selected `core-app` component:

```bash
python3 scripts/verify_zarf_images.py \
  dist/zarf-package-demo-app-amd64-1.0.0-differential-1.1.0.tar.zst \
  --base-package releases/zarf-package-demo-app-amd64-1.0.0.tar.zst \
  --kube-version 1.31.0 \
  --helm-values deploy/prod-values.yaml
```

```text
Package      : zarf-package-demo-app-amd64-1.0.0-differential-1.1.0.tar.zst
Target Arch  : linux/amd64
Components   : core-app
Required Refs: 4
Bundled OCI  : 1 (base: 4)
------------------------------------------------------------------------
[OK] Verified required images (4):
  + registry.k8s.io/e2e-test-images/busybox:1.36.1-1  [base:zarf-package-demo-app-amd64-1.0.0.tar.zst:core-app]  platforms=linux/amd64
  + registry.k8s.io/pause:3.10  [base:zarf-package-demo-app-amd64-1.0.0.tar.zst:core-app]  platforms=linux/amd64
  + registry.k8s.io/pause:3.7  [component:core-app]  platforms=linux/amd64
  + registry.k8s.io/pause:3.9  [base:zarf-package-demo-app-amd64-1.0.0.tar.zst:core-app]  platforms=linux/amd64
------------------------------------------------------------------------
GATE RESULT: PASS
```

---

## Diagnostic Decision Tree When the Gate Fails

When `verify_zarf_images.py` exits `1`, use this workflow to resolve the failure cleanly before burning transfer media:

```mermaid
flowchart TD
    F["Gate Exits 1"] --> Q1{"What Failed?"}

    Q1 -- "Missing Required Image" --> M1{"Static Manifest or Operator Binary?"}
    M1 -- "Helm Hook / InitContainer / CRD" --> M2["Add Canonical Image Ref to Selected Component in zarf.yaml"]
    M1 -- "Hardcoded Inside Operator Go Binary" --> M3["Capture via Throwaway Kind Cluster + Add to zarf.yaml & extra-required-images.txt"]

    Q1 -- "Trapped in Unselected Optional Component" --> O1{"Will Operators Pass --components at Deploy Time?"}
    O1 -- "No" --> O2["Move Image Ref Into the Required Component That Uses It"]
    O1 -- "Yes" --> O3["Pass Matching --components Flag to Both Gate and Deploy Runbook"]

    Q1 -- "CPU Architecture Mismatch" --> A1["Check Upstream Ref with crane manifest / docker buildx imagetools inspect"]
    A1 --> A2["Replace Single-Arch Digest or Local Daemon Image With Multi-Arch Tag / Target Arch Digest"]

    Q1 -- "Differential Base Missing Image" --> D1["Confirm Base Package Was Actually Deployed With Matching --components"]
    D1 --> D2["Pass --base-package to Gate, or Rebuild Full Package If Base Component Was Skipped"]
```

For images that are compiled directly into operator binaries and never appear in any static YAML manifest (such as cluster-provisioned sidecars or database backup agents), combine static verification with a throwaway connected Kind or K3s smoke deploy, capture every `status.containerStatuses[*].image` and `initContainerStatuses[*].image`, and commit the resulting `operator-images.txt` for `--extra-required-images`. See our dedicated walkthrough on [finding operator-created images missing from Zarf Helm discovery](https://oneuptime.com/blog/post/2026-11-21-zarf-discover-operator-created-images/view) and [inventorying Helm hook and init-container images before an offline upgrade](https://oneuptime.com/blog/post/2026-12-06-inventory-helm-hook-init-container-images-offline-upgrade/view).

---

## Wiring the Gate Into Your CI Release Pipeline

Run the gate right after `zarf package create` and **before** `zarf package sign` or uploading artifacts for high-side transfer. Signing only packages that pass the gate guarantees every signed `.tar.zst` entering your airlock has been verified end to end:

```yaml
name: Build and Verify Air-Gap Zarf Package

on:
  push:
    tags:
      - "v*"

jobs:
  build-and-verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install Zarf, zstd, and PyYAML
        run: |
          sudo apt-get update && sudo apt-get install -y zstd
          curl -fsSL "https://github.com/zarf-dev/zarf/releases/download/v1.1.0/zarf_v1.1.0_Linux_amd64" -o /usr/local/bin/zarf
          chmod +x /usr/local/bin/zarf
          python3 -m pip install pyyaml

      - name: Build Zarf Package (amd64)
        run: |
          mkdir -p dist
          zarf package create . \
            --architecture amd64 \
            --confirm \
            --output dist

      - name: Pre-Transfer Air-Gap Image & Architecture Gate
        run: |
          pkgs=(dist/zarf-package-*-amd64-*.tar.zst)
          PKG="${pkgs[0]}"
          python3 scripts/verify_zarf_images.py "$PKG" \
            --architecture amd64 \
            --kube-version 1.31.0 \
            --helm-values deploy/airgap-prod-values.yaml \
            --extra-required-images deploy/operator-images.txt

      - name: Sign Verified Package
        if: success()
        env:
          # Local key file path or Cosign KMS URI (e.g., awskms://alias/zarf-release)
          ZARF_SIGNING_KEY: ${{ secrets.ZARF_SIGNING_KEY_URI }}
        run: |
          pkgs=(dist/zarf-package-*-amd64-*.tar.zst)
          PKG="${pkgs[0]}"
          zarf package sign "$PKG" --signing-key "$ZARF_SIGNING_KEY"
```

If you run mixed `amd64` and `arm64` clusters inside your air gap, execute the create-and-verify pair once per architecture (`--architecture amd64` and `--architecture arm64`) so neither node pool hits `exec format error`. For mixed-architecture Zarf registry troubleshooting, see [Diagnose Zarf Registry CrashLoopBackOff on Mixed AMD64 and ARM64 Clusters](https://oneuptime.com/blog/post/2026-12-03-zarf-registry-crashloopbackoff-amd64-arm64/view).

---

## Applying This Gate to Air-Gapped Observability Stacks

Monitoring and observability platforms are among the easiest workloads to break during an air-gapped transfer because a single release spans stateful databases, ingestion pipelines, worker queues, schema migration jobs, and node agents.

When packaging [OneUptime for air-gapped Kubernetes](https://oneuptime.com/docs/en/installation/air-gapped) using the [OneUptime Kubernetes Helm chart](https://oneuptime.com/docs/en/installation/kubernetes) alongside the [OneUptime Kubernetes Agent](https://oneuptime.com/docs/en/monitor/kubernetes-agent), a typical deployment bundles PostgreSQL, ClickHouse, Valkey, application microservices, migration init-containers, and optional synthetic probe images. Running `verify_zarf_images.py` against your OneUptime Zarf package with your exact high-side Helm values (for example, internal SAML/OIDC settings, storage overrides, and enabled probe replicas) ensures every migration container, agent DaemonSet image, and stateful database image matches your cluster CPU architecture before the archive enters the airlock. For a complete offline installation walkthrough, see [Install OneUptime in Air-Gapped Kubernetes with an Offline Bundle](https://oneuptime.com/blog/post/2026-11-20-install-oneuptime-air-gapped-kubernetes-offline-bundle/view) and [Supply Environment-Specific Helm Config Through Zarf Package Values](https://oneuptime.com/blog/post/2026-12-04-supply-environment-specific-helm-config-zarf-package-values/view).

---

## Summary

- **`zarf package inspect images` is not a completeness check**: it prints the `images:` list from `zarf.yaml` across all components without checking component selection, rendered upgrade hooks, CRD fields, or real OCI image config architectures.
- **Render both install and upgrade paths**: because Zarf's internal Helm templating uses `action.NewInstall`, always pair `zarf package inspect manifests` with `helm template --is-upgrade --include-crds` and your real high-side values files and `--kube-version`.
- **Inspect OCI config blobs, not just `images/index.json`**: single-platform manifests bypass Zarf's `TargetPlatform` selector and omit `platform` in `index.json`, so reading `images/blobs/sha256/<config.digest>` is the only reliable way to catch `arm64`/`amd64` mismatches before crossing the air gap.
- **Gate differential packages with `--base-package`**: verify `selected(target) union selected(base)` so images stripped from incremental packages are guaranteed to exist in the air-gapped registry from the selected components of the base release.
