# How to Inventory Helm Hook and Init-Container Images Before an Offline Upgrade

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Helm, Kubernetes, Air-Gapped, Container Registry, DevOps, Troubleshooting

Description: Render Helm upgrade hooks, initContainers, CronJobs, and CR image fields offline, audit private pull secrets, and mirror every container image before upgrading.

You mirrored every image listed in `values.yaml`, double-checked `helm template`, moved the bundle across the air gap, and kicked off `helm upgrade --atomic`. Five minutes later, the upgrade aborts without touching a single application `Deployment`:

```text
Error: UPGRADE FAILED: pre-upgrade hooks failed: timed out waiting for the condition
```

When you check the namespace, either a hook pod is stuck in `Init:ImagePullBackOff` - trying to pull a public `kubectl` or `busybox` tag from Docker Hub that never appeared in your inventory - or the pod has already vanished because `helm.sh/hook-delete-policy: hook-failed` cleaned it up the moment Helm timed out.

These exact failure modes hit real production clusters regularly:

- In [JupyterHub Discourse #9706](https://discourse.jupyter.org/t/helm-chart-wont-pull-private-image/9706), `helm upgrade --install` failed with `pre-upgrade hooks failed: timed out waiting for the condition` because the `hook-image-puller` `initContainer` hit `Init:ImagePullBackOff` when private registry credentials were not propagated to the hook pod.
- In [Bitnami Charts Issue #36357](https://github.com/bitnami/charts/issues/36357), the `bitnami/velero` chart's CRD hook Job dynamically computed `docker.io/bitnami/kubectl:<minor>` from `.Capabilities.KubeVersion`, causing an `initContainer` pull failure (`docker.io/bitnami/kubectl:1.34` not found) on Kubernetes v1.34 clusters even though local `helm template` rendered a completely different minor version tag.

In an air-gapped environment, missing even one hook or `initContainer` image can stall a maintenance window. This guide explains why naive Helm image extraction misses these containers, shows where images actually hide in rendered charts, and gives you a tested multi-profile rendering and Python auditing pipeline to inventory and verify every image before you cross the air gap.

## Why Offline Helm Upgrades Fail on Hooks and Init-Containers

During a live `helm upgrade`, Helm executes `pre-upgrade` [chart hooks](https://helm.sh/docs/topics/charts_hooks/) before applying any regular workload manifests. In [`pkg/action/upgrade.go`](https://github.com/helm/helm/blob/v3.22.1/pkg/action/upgrade.go) and [`pkg/action/hooks.go`](https://github.com/helm/helm/blob/v3.22.1/pkg/action/hooks.go) (Helm `v3.22.1`), `execHook` creates each hook resource in weight order and blocks on `WatchUntilReady(resources, timeout)`.

If a hook Job's `initContainer` or main container hits `ImagePullBackOff` or `ErrImagePull`, Kubernetes retries with exponential backoff while Helm waits until `--timeout` expires (default `5m0s`). Once the timer fires, Helm marks the hook failed, optionally deletes the pod if `hook-failed` is in `helm.sh/hook-delete-policy`, and rolls back the release.

```mermaid
sequenceDiagram
    participant SRE as Operator / CI
    participant Helm as Helm CLI (execHook)
    participant API as Kubernetes API Server
    participant Kubelet as Air-Gapped Node (kubelet)
    participant Reg as Internal Registry

    SRE->>Helm: helm upgrade --atomic --timeout 5m
    Helm->>API: Create pre-upgrade Job (hook-weight -5)
    API->>Kubelet: Schedule hook Pod (initContainer + container)
    Kubelet->>Reg: Pull unmirrored or unauthenticated initContainer image
    Reg-->>Kubelet: 404 Not Found or 401 Unauthorized
    Note over Kubelet: Pod enters Init:ImagePullBackOff
    Helm->>API: WatchUntilReady (polls until --timeout)
    Note over Helm: 5m0s timeout expires
    Helm->>API: Delete hook Pod if hook-delete-policy includes hook-failed
    Helm-->>SRE: Error: UPGRADE FAILED: pre-upgrade hooks failed
```

### Six Blind Spots That Break Naive `helm template` Inventories

Many engineers assume `helm template my-release ./chart | grep 'image:'` gives a complete image list. Reading Helm's actual rendering code shows six distinct blind spots where hook and helper images slip past that check:

1. **`.Release.IsUpgrade` is `false` by default in `helm template`.**
   As documented in [`helm template`](https://helm.sh/docs/helm/helm_template/) and implemented in [`cmd/helm/template.go`](https://github.com/helm/helm/blob/v3.22.1/cmd/helm/template.go), `helm template` renders hooks by default unless `--no-hooks` is passed (and skips `test` hooks only if `--skip-tests` is passed). However, in [`pkg/action/install.go`](https://github.com/helm/helm/blob/v3.22.1/pkg/action/install.go), `helm template` always sets `IsInstall: true, IsUpgrade: false` unless you explicitly pass `--is-upgrade`. Any `pre-upgrade` or `post-upgrade` migration Job wrapped in `{{- if .Release.IsUpgrade }}` is omitted completely from a plain `helm template` run.

2. **`.Capabilities.KubeVersion` defaults to your local Helm binary, not your target cluster.**
   In Helm v3 ([`pkg/chartutil/capabilities.go`](https://github.com/helm/helm/blob/v3.22.1/pkg/chartutil/capabilities.go)), `DefaultCapabilities.KubeVersion` defaults to `v1.20.0` in source (typically overridden at release build time via LDFLAGS to the Kubernetes minor version current when that Helm binary was compiled - for example, `1.27` in Helm `v3.12.3`). In Helm v4 ([`pkg/chart/common/capabilities.go`](https://github.com/helm/helm/blob/v4.3.2/pkg/chart/common/capabilities.go)), the default is derived from the linked `k8s.io/client-go` module version. If a chart computes a hook image tag from `.Capabilities.KubeVersion.Major` and `.Capabilities.KubeVersion.Minor` - exactly like `bitnami/velero` in [bitnami/charts#36357](https://github.com/bitnami/charts/issues/36357) - running `helm template` without `--kube-version` renders the wrong image tag locally.

3. **`.Capabilities.APIVersions.Has` hides conditional hooks and CRs.**
   Charts frequently guard CRD hooks, `ServiceMonitor` sync jobs, or operator resources with `{{- if .Capabilities.APIVersions.Has "monitoring.coreos.com/v1" }}`. Because `helm template` runs offline without cluster discovery, any API group beyond core Kubernetes built-ins evaluates to `false` unless supplied via `--api-versions`.

4. **Helm v3 `--post-renderer` never touches Helm hooks.**
   This catches many teams off guard. In Helm v3 [`pkg/action/action.go`](https://github.com/helm/helm/blob/v3.22.1/pkg/action/action.go), `renderResources` calls `releaseutil.SortManifests` to separate hooks (`hs`) from standard manifests (`manifests`) *before* executing `pr.Run(b)` on standard manifests only. Hooks bypass your Kustomize or script post-renderer completely on Helm v3. (Helm v4 addressed this in [`pkg/action/action.go`](https://github.com/helm/helm/blob/v4.3.2/pkg/action/action.go) by introducing post-render strategies `combined`, `separate`, and `nohooks`, with `combined` as the default.)

5. **Templates gated by `lookup` never render under `helm template`.**
   In client-only mode (`helm template` without `--validate`), Helm wires a fake cluster client (`kubefake.PrintingKubeClient`), so `lookup` always returns an empty dictionary. Upgrade hooks that only render when `lookup` finds an existing live object - such as a PVC volume-expansion Job or a live-state migration guard - will not appear in `helm template` output at all.

6. **Hook Pods frequently miss `imagePullSecrets`.**
   Even if an image is mirrored into your private registry, a hook Job or `helm test` Pod that does not inherit chart-level `imagePullSecrets` (or runs under a dedicated `ServiceAccount` without `imagePullSecrets`) fails with `401 Unauthorized` / `Init:ImagePullBackOff`, as seen in [JupyterHub Discourse #9706](https://discourse.jupyter.org/t/helm-chart-wont-pull-private-image/9706).

## Where Container Images Actually Hide in a Helm Release

A naive query such as `yq '.spec.template.spec.containers[].image'` only inspects one YAML path. In real production charts, container images live across at least eight distinct locations:

```mermaid
flowchart TD
    Chart["Helm Chart + Subcharts + values.yaml"] --> Render["Multi-Profile Render (Install + Upgrade + Caps)"]
    Render --> Workloads["Standard Workloads (Deployment / StatefulSet / DaemonSet / Job)"]
    Render --> Cron["CronJob (spec.jobTemplate.spec.template.spec)"]
    Render --> Hooks["Helm Hooks (pre-upgrade / post-upgrade / pre-install / test)"]
    Render --> CRs["Custom Resources (CNPG Cluster / Prometheus / OTel)"]
    Render --> Config["ConfigMaps, CLI args, and env vars"]

    Workloads --> W1["spec.template.spec.containers[].image"]
    Workloads --> W2["spec.template.spec.initContainers[].image"]
    Workloads --> W3["spec.template.spec.ephemeralContainers[].image"]

    Cron --> C1["...jobTemplate...containers[].image"]
    Cron --> C2["...jobTemplate...initContainers[].image"]

    Hooks --> H1["Job hooks: spec.template.spec.(init)containers[].image"]
    Hooks --> H2["Bare Pod hooks (helm.sh/hook: test): spec.(init)containers[].image"]

    CRs --> CR1["Custom fields: spec.imageName / spec.image / spec.baseImage"]
    Config --> CF1["Operator flags: --config-reloader-image=... / OTEL_*_IMAGE"]
    Config --> CF2["Embedded YAML/JSON inside ConfigMap.data"]
```

### Resource Shape and Extraction Path Reference

| Resource Shape | Exact YAML Path(s) | Common Real-World Examples | Why Naive Extractors Miss It |
| --- | --- | --- | --- |
| `Deployment`, `StatefulSet`, `DaemonSet`, `Job` | `spec.template.spec.containers[].image`, `spec.template.spec.initContainers[].image`, `spec.template.spec.ephemeralContainers[].image` | Application containers, Bitnami `volumePermissions` init containers, wait-for-DB init containers | Hardcoded queries for `.containers[]` skip `initContainers` and `ephemeralContainers` |
| `CronJob` | `spec.jobTemplate.spec.template.spec.containers[].image`, `spec.jobTemplate.spec.template.spec.initContainers[].image` | Scheduled cleanup jobs, backup jobs, certificate rotation | Extra `jobTemplate.spec` nesting breaks `.spec.template.spec` queries |
| Bare `Pod` (`helm.sh/hook: test`) | `spec.containers[].image`, `spec.initContainers[].image` | `helm test` smoke-test pods (`curlimages/curl`, custom test runners) | No `.template` wrapper; skipped entirely by `--skip-tests` |
| Lifecycle Hooks (`pre-upgrade`, `post-upgrade`, `pre-rollback`) | Same paths as `Job` or `Pod`, marked by `metadata.annotations["helm.sh/hook"]` | DB schema migration Jobs, CRD upgrade Jobs (`kubectl`), hook image pullers | Omitted when gated by `.Release.IsUpgrade`, `.Capabilities.APIVersions`, or `--no-hooks` |
| Operator Custom Resources | `spec.imageName`, `spec.image`, `spec.baseImage`, `spec.version` | CloudNativePG `Cluster` (`spec.imageName`), Prometheus Operator `Prometheus` | Not a PodSpec; key name is often `imageName` rather than `image` |
| Container `args` and `env` | `...containers[].args[]`, `...containers[].env[].value` | Prometheus Operator `--prometheus-config-reloader=...`, OpenTelemetry Operator `RELATED_IMAGE_*` / auto-instrumentation images | Image reference is embedded inside a flag or env var, not a YAML `image:` key |
| `ConfigMap` payloads | `data.*` (nested YAML/JSON/INI strings) | Grafana image renderer config, JupyterHub singleuser profiles, CI runner templates | Serialized inside a multiline string value |

### `helm template` Flags That Change Which Images Appear

Before you parse any YAML, you must pass the right flags to `helm template`. Every flag below directly alters which manifests or image tags are emitted:

| Flag | Default Behavior | Impact on Offline Image Inventory |
| --- | --- | --- |
| `--is-upgrade` | `false` (`Release.IsInstall=true`) | Required to render hooks and migrations guarded by `{{- if .Release.IsUpgrade }}` |
| `--kube-version` | Compiled Helm binary default (e.g., `v1.20.0` in Helm v3 source, build-time minor in releases) | Required so templates computing image tags or API branches from `.Capabilities.KubeVersion` match the target cluster |
| `--api-versions` (`-a`) | Core Kubernetes scheme versions only | Required so hooks and CRs gated by `Capabilities.APIVersions.Has` render locally |
| `--include-crds` | `false` | Emits files from `crds/` alongside templates so CRD manifests and webhook schemas are audited too |
| `--no-hooks` | `false` (hooks included by default) | **Never pass this** when inventorying images; it strips all `helm.sh/hook` manifests |
| `--skip-tests` | `false` (`test` hooks included) | **Avoid passing this** if operators run `helm test` after an air-gapped upgrade |
| `-f` / `--values` & `--set` | Chart `values.yaml` defaults | Always supply the exact production air-gap values files so feature-gated subcharts and hooks render |
| `--post-renderer` | None | On Helm v3, skips hooks entirely; on Helm v4, applies to hooks under the default `combined` strategy |

## Step-by-Step Pre-Upgrade Inventory Pipeline

A reliable air-gapped upgrade treats image discovery as a deterministic CI step rather than a manual grep. The full workflow runs on a connected build host using a tiny capability snapshot exported from the air-gapped cluster:

```mermaid
flowchart LR
    A["1. Export Cluster Caps (KubeVersion + APIVersions)"] --> B["2. Multi-Profile helm template (Install + Upgrade + CRDs)"]
    B --> C["3. Recursive Python Audit (Hooks + Inits + CRs + PullSecrets)"]
    C --> D{"Policy Gate Pass?"}
    D -- "Violations Found" --> E["Fix values-airgap.yaml / Pin Tags / Mirror Missing Images"]
    E --> B
    D -- "Clean Pass (Exit 0)" --> F["4. Verify & Mirror Images (crane / skopeo)"]
    F --> G["5. Transfer Bundle & Run helm upgrade --atomic"]
```

### Step 1: Capture Target Cluster Capabilities Once

From a jump host connected to the air-gapped cluster, capture the exact Kubernetes server version and registered API versions into a plain text file (`cluster-caps.env`) that you bring back to your build environment:

```bash
#!/usr/bin/env bash
set -euo pipefail

KUBE_VER=$(kubectl version -o json | jq -r '.serverVersion.gitVersion' | sed 's/^v//')
API_VERSIONS=$(kubectl api-versions | sort -u | paste -sd, -)

cat <<EOF > cluster-caps.env
TARGET_KUBE_VERSION="${KUBE_VER}"
TARGET_API_VERSIONS="${API_VERSIONS}"
EOF

echo "Captured Kubernetes ${KUBE_VER} with $(kubectl api-versions | wc -l | tr -d ' ') API versions."
```

Saving `cluster-caps.env` eliminates version drift between your laptop's Helm binary and the disconnected cluster. If you want a deeper dive into `.Capabilities.KubeVersion` behavior during offline validation, see [How to Set the Intended Kubernetes Version for Offline Helm Template Checks](https://oneuptime.com/blog/post/2026-11-29-helm-set-kubernetes-version-offline-template/view).

### Step 2: Render Both Install and Upgrade Lifecycle Profiles

Never rely on a single `helm template` invocation. Render **both** the install profile and the upgrade profile (`--is-upgrade`) with your production values, `--kube-version`, `--api-versions`, and `--include-crds`. Also run a quick static check across the unpacked chart for any `lookup` calls, because `lookup`-gated hooks will not appear in offline renders:

```bash
#!/usr/bin/env bash
set -euo pipefail

RELEASE_NAME="${1:?usage: $0 <release> <chart-dir> <values-file>}"
CHART_DIR="${2:?missing chart directory}"
VALUES_FILE="${3:?missing values file}"

source ./cluster-caps.env

OUT_DIR="./rendered-profiles"
mkdir -p "${OUT_DIR}"

COMMON_FLAGS=(
  --namespace production
  --values "${VALUES_FILE}"
  --kube-version "${TARGET_KUBE_VERSION}"
  --api-versions "${TARGET_API_VERSIONS}"
  --include-crds
)

# 1. Install profile (catches post-install / pre-install hooks and Release.IsInstall branches)
helm template "${RELEASE_NAME}" "${CHART_DIR}" "${COMMON_FLAGS[@]}" \
  > "${OUT_DIR}/install.yaml"

# 2. Upgrade profile (catches pre-upgrade / post-upgrade hooks and Release.IsUpgrade branches)
helm template "${RELEASE_NAME}" "${CHART_DIR}" "${COMMON_FLAGS[@]}" \
  --is-upgrade \
  > "${OUT_DIR}/upgrade.yaml"

# 3. Flag templates using lookup(), which always returns empty under helm template
echo "Checking chart templates for lookup() calls (manual review or --dry-run=server needed):"
grep -rnE '\blookup\b' "${CHART_DIR}/templates" "${CHART_DIR}/charts" 2>/dev/null || echo "  None found."
```

### Step 3: Run a Recursive Manifest Image and Pull-Secret Auditor

The Python script below (`inventory_helm_images.py`, requiring `PyYAML`) walks every YAML document across all rendered profiles, classifies each image by resource shape and Helm hook phase, normalizes implicit Docker Hub names (for example, `alpine:3.20` to `docker.io/library/alpine:3.20`), flags mutable `:latest` tags, flags external registries outside `--allowed-registry`, and audits `imagePullSecrets` on every PodSpec including hooks.

Save this as `inventory_helm_images.py`:

```python
#!/usr/bin/env python3
"""Inventory container images across rendered Helm manifests (workloads, hooks,
initContainers, CronJobs, CRs, env/args, and ConfigMaps) before an offline upgrade.
"""

from __future__ import annotations

import argparse
import json
import re
import sys
from dataclasses import asdict, dataclass
from pathlib import Path
from typing import Any, Iterable, Optional

import yaml

# Matches container image references with a registry host and tag/digest inside
# free-form args, env vars, and ConfigMap strings (avoids false positives on URLs/timestamps).
IMAGE_REF_RE = re.compile(
    r"""(?<![A-Za-z0-9_./:-])
    (
        (?:[a-z0-9](?:[a-z0-9-]*[a-z0-9])?(?:\.[a-z0-9](?:[a-z0-9-]*[a-z0-9])?)+(?::\d+)?
         |[a-z][a-z0-9-]*:\d+)
        (?:/[a-z0-9]+(?:(?:[._]|__|[-]+)[a-z0-9]+)*)+
        (?::[A-Za-z0-9_][A-Za-z0-9._-]{0,127})?
        (?:@sha256:[a-fA-F0-9]{64})?
    )
    (?![A-Za-z0-9_./:-])""",
    re.VERBOSE,
)

# Matches single-segment implicit Docker Hub refs like alpine:3.20 or postgres@sha256:...
IMPLICIT_IMAGE_RE = re.compile(
    r"^[a-z0-9]+(?:(?:[._]|__|[-]+)[a-z0-9]+)*(?::[A-Za-z0-9_][A-Za-z0-9._-]{0,127}|@sha256:[a-fA-F0-9]{64})$"
)

# Common Custom Resource keys that hold container images outside a PodSpec.
CR_IMAGE_KEYS = {
    "image",
    "imagename",
    "baseimage",
    "repositoryimage",
    "initimage",
    "sidecarimage",
    "exporterimage",
    "reloaderimage",
}

URL_SCHEMES = ("http://", "https://", "grpc://", "tcp://", "udp://", "s3://", "gs://")


@dataclass(frozen=True)
class ImageFinding:
    image: str
    normalized: str
    registry: str
    tag_or_digest: str
    category: str
    resource_kind: str
    resource_name: str
    api_version: str
    hooks: str
    hook_delete_policy: str
    container_name: str
    field_path: str
    source_template: str
    has_pull_secrets: Optional[bool]
    service_account: str


def normalize_image(raw: str) -> tuple[str, str, str]:
    """Normalize an OCI image reference to (canonical_ref, registry, tag_or_digest)."""
    ref = raw.strip()
    digest = ""
    if "@sha256:" in ref:
        ref_no_digest, digest = ref.split("@", 1)
    else:
        ref_no_digest = ref

    parts = ref_no_digest.split("/")
    if len(parts) == 1:
        registry = "docker.io"
        repo_and_tag = f"library/{parts[0]}"
    elif "." in parts[0] or ":" in parts[0] or parts[0] == "localhost":
        registry = parts[0]
        repo_and_tag = "/".join(parts[1:])
    else:
        registry = "docker.io"
        repo_and_tag = "/".join(parts)

    if registry in ("index.docker.io", "registry-1.docker.io"):
        registry = "docker.io"
    if registry == "docker.io" and "/" not in repo_and_tag:
        repo_and_tag = f"library/{repo_and_tag}"

    if ":" in repo_and_tag:
        repo, tag = repo_and_tag.rsplit(":", 1)
    else:
        repo, tag = repo_and_tag, "latest"

    if digest:
        canonical = f"{registry}/{repo}@{digest}"
        version_id = digest
    else:
        canonical = f"{registry}/{repo}:{tag}"
        version_id = tag

    return canonical, registry, version_id


def looks_like_image_ref(value: str) -> bool:
    s = value.strip()
    if not s or s.startswith("/") or any(s.startswith(p) for p in URL_SCHEMES):
        return False
    if " " in s or "\n" in s or "\t" in s:
        return False
    if "/" in s:
        return (":" in s) or ("@sha256:" in s) or ("." in s.split("/", 1)[0])
    return bool(IMPLICIT_IMAGE_RE.match(s))


def extract_freeform_images(text: str) -> list[str]:
    found: list[str] = []
    for match in IMAGE_REF_RE.finditer(text):
        candidate = match.group(1)
        start = match.start(1)
        prefix = text[max(0, start - 3) : start]
        if prefix.endswith("://"):
            continue
        if ":" not in candidate.split("/")[-1] and "@sha256:" not in candidate:
            continue
        found.append(candidate)
    return found


def split_documents_with_sources(raw_yaml: str) -> list[tuple[str, dict[str, Any]]]:
    """Split a multi-document Helm stream while preserving '# Source:' headers."""
    docs: list[tuple[str, dict[str, Any]]] = []
    chunks = re.split(r"(?m)^---\s*$", raw_yaml)
    for chunk in chunks:
        if not chunk.strip():
            continue
        src_match = re.search(r"(?m)^#\s*Source:\s*(.+)$", chunk)
        source_path = src_match.group(1).strip() if src_match else "<unknown>"
        for parsed in yaml.safe_load_all(chunk):
            if not isinstance(parsed, dict):
                continue
            if parsed.get("kind") == "List" and isinstance(parsed.get("items"), list):
                for item in parsed["items"]:
                    if isinstance(item, dict):
                        docs.append((source_path, item))
            else:
                docs.append((source_path, parsed))
    return docs


def inspect_pod_spec(
    pod_spec: dict[str, Any],
    base_path: str,
    kind: str,
    name: str,
    api_version: str,
    hooks: str,
    hook_delete_policy: str,
    source_template: str,
    findings: list[ImageFinding],
) -> None:
    pull_secrets = pod_spec.get("imagePullSecrets") or []
    has_pull_secrets = len(pull_secrets) > 0
    service_account = str(
        pod_spec.get("serviceAccountName") or pod_spec.get("serviceAccount") or "default"
    )
    is_hook = bool(hooks)
    is_cron = kind == "CronJob"

    container_groups = [
        ("initContainers", "init-container"),
        ("containers", "container"),
        ("ephemeralContainers", "ephemeral-container"),
    ]

    for field, role in container_groups:
        containers = pod_spec.get(field)
        if not isinstance(containers, list):
            continue
        for idx, container in enumerate(containers):
            if not isinstance(container, dict):
                continue
            c_name = str(container.get("name", f"{field}[{idx}]"))
            image = container.get("image")
            if isinstance(image, str) and image.strip():
                if is_hook:
                    category = f"hook-{role}"
                elif is_cron:
                    category = f"cronjob-{role}"
                else:
                    category = f"workload-{role}"
                canonical, registry, version_id = normalize_image(image)
                findings.append(
                    ImageFinding(
                        image=image.strip(),
                        normalized=canonical,
                        registry=registry,
                        tag_or_digest=version_id,
                        category=category,
                        resource_kind=kind,
                        resource_name=name,
                        api_version=api_version,
                        hooks=hooks,
                        hook_delete_policy=hook_delete_policy,
                        container_name=c_name,
                        field_path=f"{base_path}.{field}[{idx}].image",
                        source_template=source_template,
                        has_pull_secrets=has_pull_secrets,
                        service_account=service_account,
                    )
                )

            # Inspect command and args for operator/sidecar image flags
            for arg_field in ("args", "command"):
                values = container.get(arg_field)
                if not isinstance(values, list):
                    continue
                for a_idx, val in enumerate(values):
                    if not isinstance(val, str):
                        continue
                    for found_img in extract_freeform_images(val):
                        canonical, registry, version_id = normalize_image(found_img)
                        findings.append(
                            ImageFinding(
                                image=found_img,
                                normalized=canonical,
                                registry=registry,
                                tag_or_digest=version_id,
                                category="arg-embedded-image",
                                resource_kind=kind,
                                resource_name=name,
                                api_version=api_version,
                                hooks=hooks,
                                hook_delete_policy=hook_delete_policy,
                                container_name=c_name,
                                field_path=f"{base_path}.{field}[{idx}].{arg_field}[{a_idx}]",
                                source_template=source_template,
                                has_pull_secrets=None,
                                service_account=service_account,
                            )
                        )

            # Inspect env variables for operator/auto-instrumentation image references
            env_list = container.get("env")
            if isinstance(env_list, list):
                for e_idx, env_item in enumerate(env_list):
                    if not isinstance(env_item, dict):
                        continue
                    e_val = env_item.get("value")
                    if not isinstance(e_val, str):
                        continue
                    for found_img in extract_freeform_images(e_val):
                        canonical, registry, version_id = normalize_image(found_img)
                        findings.append(
                            ImageFinding(
                                image=found_img,
                                normalized=canonical,
                                registry=registry,
                                tag_or_digest=version_id,
                                category="env-embedded-image",
                                resource_kind=kind,
                                resource_name=name,
                                api_version=api_version,
                                hooks=hooks,
                                hook_delete_policy=hook_delete_policy,
                                container_name=c_name,
                                field_path=f"{base_path}.{field}[{idx}].env[{e_idx}]({env_item.get('name', '')})",
                                source_template=source_template,
                                has_pull_secrets=None,
                                service_account=service_account,
                            )
                        )


def inspect_custom_fields(
    node: Any,
    path: str,
    kind: str,
    name: str,
    api_version: str,
    hooks: str,
    hook_delete_policy: str,
    source_template: str,
    findings: list[ImageFinding],
    visited_pod_specs: set[int],
) -> None:
    """Recursively scan non-PodSpec fields (CRs and ConfigMaps) for image references."""
    if isinstance(node, dict):
        if id(node) in visited_pod_specs:
            return
        container_keys = ("containers", "initContainers", "ephemeralContainers")
        has_nested_containers = any(
            isinstance(node.get(k), list) and any(isinstance(i, dict) for i in node[k])
            for k in container_keys
        )
        if has_nested_containers:
            inspect_pod_spec(
                node,
                path or "spec",
                kind,
                name,
                api_version,
                hooks,
                hook_delete_policy,
                source_template,
                findings,
            )
            visited_pod_specs.add(id(node))
        for key, val in node.items():
            if path == "" and key == "metadata":
                continue
            if has_nested_containers and key in container_keys:
                continue
            child_path = f"{path}.{key}" if path else str(key)
            key_lower = str(key).lower()
            if isinstance(val, str):
                if kind == "ConfigMap" and path.startswith("data"):
                    for found_img in extract_freeform_images(val):
                        canonical, registry, version_id = normalize_image(found_img)
                        findings.append(
                            ImageFinding(
                                image=found_img,
                                normalized=canonical,
                                registry=registry,
                                tag_or_digest=version_id,
                                category="configmap-embedded-image",
                                resource_kind=kind,
                                resource_name=name,
                                api_version=api_version,
                                hooks=hooks,
                                hook_delete_policy=hook_delete_policy,
                                container_name="-",
                                field_path=child_path,
                                source_template=source_template,
                                has_pull_secrets=None,
                                service_account="-",
                            )
                        )
                elif key_lower in CR_IMAGE_KEYS and looks_like_image_ref(val):
                    canonical, registry, version_id = normalize_image(val)
                    findings.append(
                        ImageFinding(
                            image=val.strip(),
                            normalized=canonical,
                            registry=registry,
                            tag_or_digest=version_id,
                            category="cr-image-field",
                            resource_kind=kind,
                            resource_name=name,
                            api_version=api_version,
                            hooks=hooks,
                            hook_delete_policy=hook_delete_policy,
                            container_name="-",
                            field_path=child_path,
                            source_template=source_template,
                            has_pull_secrets=None,
                            service_account="-",
                        )
                    )
            else:
                inspect_custom_fields(
                    val,
                    child_path,
                    kind,
                    name,
                    api_version,
                    hooks,
                    hook_delete_policy,
                    source_template,
                    findings,
                    visited_pod_specs,
                )
    elif isinstance(node, list):
        for idx, item in enumerate(node):
            inspect_custom_fields(
                item,
                f"{path}[{idx}]",
                kind,
                name,
                api_version,
                hooks,
                hook_delete_policy,
                source_template,
                findings,
                visited_pod_specs,
            )


def analyze_document(source_template: str, doc: dict[str, Any]) -> list[ImageFinding]:
    findings: list[ImageFinding] = []
    visited_pod_specs: set[int] = set()
    kind = str(doc.get("kind", "Unknown"))
    api_version = str(doc.get("apiVersion", "unknown"))
    metadata = doc.get("metadata") or {}
    name = str(metadata.get("name") or metadata.get("generateName") or "<unnamed>")
    annotations = metadata.get("annotations") or {}
    hooks = str(annotations.get("helm.sh/hook", ""))
    hook_delete_policy = str(annotations.get("helm.sh/hook-delete-policy", ""))
    spec = doc.get("spec")

    if isinstance(spec, dict):
        if kind == "Pod":
            visited_pod_specs.add(id(spec))
            inspect_pod_spec(
                spec, "spec", kind, name, api_version, hooks, hook_delete_policy, source_template, findings
            )
        elif kind == "CronJob":
            pod_spec = (
                spec.get("jobTemplate", {})
                .get("spec", {})
                .get("template", {})
                .get("spec", {})
            )
            if isinstance(pod_spec, dict) and pod_spec:
                visited_pod_specs.add(id(pod_spec))
                inspect_pod_spec(
                    pod_spec,
                    "spec.jobTemplate.spec.template.spec",
                    kind,
                    name,
                    api_version,
                    hooks,
                    hook_delete_policy,
                    source_template,
                    findings,
                )
        elif isinstance(spec.get("template"), dict) and isinstance(
            spec["template"].get("spec"), dict
        ):
            visited_pod_specs.add(id(spec["template"]["spec"]))
            inspect_pod_spec(
                spec["template"]["spec"],
                "spec.template.spec",
                kind,
                name,
                api_version,
                hooks,
                hook_delete_policy,
                source_template,
                findings,
            )

    inspect_custom_fields(
        doc, "", kind, name, api_version, hooks, hook_delete_policy, source_template, findings, visited_pod_specs
    )
    return findings


def load_inputs(paths: Iterable[str]) -> list[tuple[str, dict[str, Any]]]:
    docs: list[tuple[str, dict[str, Any]]] = []
    if not paths:
        docs.extend(split_documents_with_sources(sys.stdin.read()))
        return docs
    for raw_path in paths:
        content = sys.stdin.read() if raw_path == "-" else Path(raw_path).read_text(encoding="utf-8")
        docs.extend(split_documents_with_sources(content))
    return docs


def main() -> int:
    parser = argparse.ArgumentParser(
        description="Inventory all container images across Helm hooks, initContainers, workloads, CRs, and ConfigMaps."
    )
    parser.add_argument("files", nargs="*", help="Rendered YAML files (default: stdin)")
    parser.add_argument(
        "--allowed-registry",
        action="append",
        default=[],
        help="Allowed internal registry host (can be repeated, e.g. registry.internal)",
    )
    parser.add_argument(
        "--require-pull-secrets",
        action="store_true",
        help="Flag any PodSpec (including hooks) without imagePullSecrets",
    )
    parser.add_argument(
        "--json",
        action="store_true",
        dest="as_json",
        help="Output structured JSON report",
    )
    parser.add_argument(
        "--write-list",
        help="Write deduplicated canonical image list to file (for skopeo/crane mirroring)",
    )
    args = parser.parse_args()

    docs = load_inputs(args.files)
    all_findings: list[ImageFinding] = []
    seen: set[tuple[str, str, str, str, str]] = set()
    for src, doc in docs:
        for f in analyze_document(src, doc):
            key = (f.normalized, f.resource_kind, f.resource_name, f.hooks, f.field_path)
            if key not in seen:
                seen.add(key)
                all_findings.append(f)

    violations: list[str] = []
    allowed = set(args.allowed_registry)

    for f in all_findings:
        if allowed and f.registry not in allowed:
            violations.append(
                f"UNMIRRORED REGISTRY: {f.normalized} "
                f"({f.category} in {f.resource_kind}/{f.resource_name} at {f.field_path})"
            )
        if f.tag_or_digest == "latest":
            violations.append(
                f"MUTABLE TAG :latest: {f.normalized} "
                f"({f.category} in {f.resource_kind}/{f.resource_name})"
            )
        if args.require_pull_secrets and f.has_pull_secrets is False:
            violations.append(
                f"MISSING imagePullSecrets: {f.resource_kind}/{f.resource_name} "
                f"(hooks={f.hooks or 'none'}, sa={f.service_account}) pulls {f.normalized}"
            )

    unique_images = sorted({f.normalized for f in all_findings})

    if args.write_list:
        out_text = ("\n".join(unique_images) + "\n") if unique_images else ""
        Path(args.write_list).write_text(out_text, encoding="utf-8")

    if args.as_json:
        payload = {
            "total_references": len(all_findings),
            "unique_images": unique_images,
            "findings": [asdict(f) for f in all_findings],
            "violations": violations,
        }
        print(json.dumps(payload, indent=2))
    else:
        print(f"Discovered {len(unique_images)} unique images across {len(all_findings)} references:\n")
        header = f"{'CATEGORY':<26} {'HOOK':<14} {'RESOURCE':<34} {'IMAGE (CANONICAL)'}"
        print(header)
        print("-" * len(header) + "-" * 30)
        for f in sorted(all_findings, key=lambda x: (x.category, x.resource_name, x.normalized)):
            hook_col = f.hooks or "-"
            res_col = f"{f.resource_kind}/{f.resource_name}"
            print(f"{f.category:<26} {hook_col:<14} {res_col:<34} {f.normalized}")

        if violations:
            print(f"\nAUDIT VIOLATIONS ({len(violations)}):")
            for v in violations:
                print(f"  [FAIL] {v}")

    return 1 if violations else 0


if __name__ == "__main__":
    sys.exit(main())
```

Note one deliberate trade-off in `IMAGE_REF_RE`: for free-form strings inside `args`, `env`, and `ConfigMap.data`, the regex requires an explicit registry hostname (such as `quay.io/...` or `docker.io/...`) to avoid false positives on timestamps, URLs, or file paths. For standard `containers`, `initContainers`, `ephemeralContainers`, and CR image fields, implicit Docker Hub names like `alpine:3.20` are caught and normalized unconditionally.

### Step 4: Naive Extraction vs. Multi-Profile Audit in Action

Running this pipeline against a sample chart containing a `Deployment` (with an `initContainer`, CLI arg reloader image, and OTel env image), a `CronJob` (with an `alpine:3.20` `initContainer`), a `.Release.IsUpgrade`-gated `pre-upgrade` Job (whose `initContainer` computes `docker.io/bitnami/kubectl:<KubeVersion>` and omits `imagePullSecrets`), a `monitoring.coreos.com/v1`-gated `post-upgrade` Job, a `test` Pod, a CloudNativePG `Cluster` CR, and a `ConfigMap` shows how much a naive grep misses.

First, plain `helm template payments ./chart | grep -E '^\s+image:'` finds only **6** images and misses every upgrade hook, CR image, and embedded flag:

```text
image: alpine:3.20
image: curlimages/curl:8.11.0
image: docker.io/grafana/grafana-image-renderer:3.11.5
image: registry.internal/app/api:2.4.0
image: registry.internal/app/cleanup:2.4.0
image: registry.internal/library/busybox:1.36.1
```

Even adding `--is-upgrade` without `--kube-version` produces the wrong `kubectl` tag on a workstation running Helm `v3.12.3` (whose compiled default minor version is `1.27`):

```bash
# Without --kube-version: renders Helm binary's built-in default (1.27)
helm template payments ./chart --is-upgrade | grep -A 2 'name: verify-crds'
#         - name: verify-crds
#           image: docker.io/bitnami/kubectl:1.27

# With --kube-version 1.34.1: matches the real air-gapped target cluster (1.34)
helm template payments ./chart --is-upgrade --kube-version 1.34.1 | grep -A 2 'name: verify-crds'
#         - name: verify-crds
#           image: docker.io/bitnami/kubectl:1.34
```

Now run `inventory_helm_images.py` across the multi-profile render (`install.yaml` + `upgrade.yaml` rendered with `--kube-version 1.34.1`, `--api-versions monitoring.coreos.com/v1`, and `--include-crds`):

```bash
python3 ./inventory_helm_images.py rendered-profiles/install.yaml rendered-profiles/upgrade.yaml \
  --allowed-registry registry.internal \
  --require-pull-secrets \
  --write-list discovered-images.txt
```

```text
Discovered 12 unique images across 12 references:

CATEGORY                   HOOK           RESOURCE                           IMAGE (CANONICAL)
----------------------------------------------------------------------------------------------------------------------------
arg-embedded-image         -              Deployment/payments-api            quay.io/prometheus-operator/prometheus-config-reloader:v0.78.2
configmap-embedded-image   -              ConfigMap/payments-plugin-config   docker.io/grafana/grafana-image-renderer:3.11.5
cr-image-field             -              Cluster/payments-pg                ghcr.io/cloudnative-pg/postgresql:17.2
cronjob-container          -              CronJob/payments-ledger-cleanup    registry.internal/app/cleanup:2.4.0
cronjob-init-container     -              CronJob/payments-ledger-cleanup    docker.io/library/alpine:3.20
env-embedded-image         -              Deployment/payments-api            ghcr.io/open-telemetry/opentelemetry-operator/autoinstrumentation-nodejs:0.53.0
hook-container             post-upgrade   Job/payments-post-upgrade-rules    registry.k8s.io/kubectl:v1.34.1
hook-container             pre-upgrade    Job/payments-pre-upgrade-migrate   registry.internal/app/db-migrate:2.4.0
hook-container             test           Pod/payments-test-connection       docker.io/curlimages/curl:8.11.0
hook-init-container        pre-upgrade    Job/payments-pre-upgrade-migrate   docker.io/bitnami/kubectl:1.34
workload-container         -              Deployment/payments-api            registry.internal/app/api:2.4.0
workload-init-container    -              Deployment/payments-api            registry.internal/library/busybox:1.36.1

AUDIT VIOLATIONS (11):
  [FAIL] UNMIRRORED REGISTRY: docker.io/grafana/grafana-image-renderer:3.11.5 (configmap-embedded-image in ConfigMap/payments-plugin-config at data.plugins.yaml)
  [FAIL] UNMIRRORED REGISTRY: quay.io/prometheus-operator/prometheus-config-reloader:v0.78.2 (arg-embedded-image in Deployment/payments-api at spec.template.spec.containers[0].args[0])
  [FAIL] UNMIRRORED REGISTRY: ghcr.io/open-telemetry/opentelemetry-operator/autoinstrumentation-nodejs:0.53.0 (env-embedded-image in Deployment/payments-api at spec.template.spec.containers[0].env[0](OTEL_AUTOINSTRUMENTATION_IMAGE))
  [FAIL] UNMIRRORED REGISTRY: docker.io/library/alpine:3.20 (cronjob-init-container in CronJob/payments-ledger-cleanup at spec.jobTemplate.spec.template.spec.initContainers[0].image)
  [FAIL] UNMIRRORED REGISTRY: ghcr.io/cloudnative-pg/postgresql:17.2 (cr-image-field in Cluster/payments-pg at spec.imageName)
  [FAIL] UNMIRRORED REGISTRY: docker.io/curlimages/curl:8.11.0 (hook-container in Pod/payments-test-connection at spec.containers[0].image)
  [FAIL] MISSING imagePullSecrets: Pod/payments-test-connection (hooks=test, sa=default) pulls docker.io/curlimages/curl:8.11.0
  [FAIL] UNMIRRORED REGISTRY: registry.k8s.io/kubectl:v1.34.1 (hook-container in Job/payments-post-upgrade-rules at spec.template.spec.containers[0].image)
  [FAIL] UNMIRRORED REGISTRY: docker.io/bitnami/kubectl:1.34 (hook-init-container in Job/payments-pre-upgrade-migrate at spec.template.spec.initContainers[0].image)
  [FAIL] MISSING imagePullSecrets: Job/payments-pre-upgrade-migrate (hooks=pre-upgrade, sa=default) pulls docker.io/bitnami/kubectl:1.34
  [FAIL] MISSING imagePullSecrets: Job/payments-pre-upgrade-migrate (hooks=pre-upgrade, sa=default) pulls registry.internal/app/db-migrate:2.4.0
```

All 12 images and all 11 air-gap blockers are surfaced before anyone touches the production cluster - and the script exits with code `1` so CI blocks the release bundle automatically.

## Fixing Hook Image References and Pull Secrets

Once the audit identifies external images or missing pull secrets on hooks and `initContainers`, fix them cleanly depending on what the chart exposes.

### 1. Override Hook, Init-Container, and CR Images in `values-airgap.yaml`

Whenever the chart exposes parameters for hook images (such as `kubectl.image`), CR images (`cnpg.imageName`), or hook pull secrets, pin every one of them in a version-controlled `values-airgap.yaml` file. Never leave dynamic `.Capabilities.KubeVersion` tags unpinned on air-gapped clusters:

```yaml
global:
  imageRegistry: registry.internal

imagePullSecrets:
  - name: internal-regcred

hookImagePullSecrets:
  - name: internal-regcred

# Pin the hook kubectl image explicitly instead of relying on dynamic minor tags
kubectl:
  image: registry.internal/kubernetes/kubectl:v1.34.1

cnpg:
  enabled: true
  imageName: registry.internal/cloudnative-pg/postgresql:17.2

helpers:
  alpineImage: registry.internal/library/alpine:3.20
  curlImage: registry.internal/curlimages/curl:8.11.0
  reloaderImage: registry.internal/prometheus-operator/prometheus-config-reloader:v0.78.2
  otelNodeImage: registry.internal/open-telemetry/opentelemetry-operator/autoinstrumentation-nodejs:0.53.0
  rendererImage: registry.internal/grafana/grafana-image-renderer:3.11.5
```

After updating `values-airgap.yaml`, re-rendering both profiles, and re-running `inventory_helm_images.py` to write `verified-airgap-images.txt`, the audit returns `0` violations and exits `0`:

```bash
python3 ./inventory_helm_images.py rendered-profiles/install.yaml rendered-profiles/upgrade.yaml \
  --allowed-registry registry.internal \
  --require-pull-secrets \
  --write-list verified-airgap-images.txt
```

```text
Discovered 11 unique images across 12 references:

CATEGORY                   HOOK           RESOURCE                           IMAGE (CANONICAL)
----------------------------------------------------------------------------------------------------------------------------
arg-embedded-image         -              Deployment/payments-api            registry.internal/prometheus-operator/prometheus-config-reloader:v0.78.2
configmap-embedded-image   -              ConfigMap/payments-plugin-config   registry.internal/grafana/grafana-image-renderer:3.11.5
cr-image-field             -              Cluster/payments-pg                registry.internal/cloudnative-pg/postgresql:17.2
cronjob-container          -              CronJob/payments-ledger-cleanup    registry.internal/app/cleanup:2.4.0
cronjob-init-container     -              CronJob/payments-ledger-cleanup    registry.internal/library/alpine:3.20
env-embedded-image         -              Deployment/payments-api            registry.internal/open-telemetry/opentelemetry-operator/autoinstrumentation-nodejs:0.53.0
hook-container             post-upgrade   Job/payments-post-upgrade-rules    registry.internal/kubernetes/kubectl:v1.34.1
hook-container             pre-upgrade    Job/payments-pre-upgrade-migrate   registry.internal/app/db-migrate:2.4.0
hook-container             test           Pod/payments-test-connection       registry.internal/curlimages/curl:8.11.0
hook-init-container        pre-upgrade    Job/payments-pre-upgrade-migrate   registry.internal/kubernetes/kubectl:v1.34.1
workload-container         -              Deployment/payments-api            registry.internal/app/api:2.4.0
workload-init-container    -              Deployment/payments-api            registry.internal/library/busybox:1.36.1
```

If subchart images still ignore `global.imageRegistry`, see [How to Find Subchart Images That Ignore a Helm Global Registry Override](https://oneuptime.com/blog/post/2026-11-29-helm-find-images-ignoring-global-registry/view) for a targeted subchart override workflow.

### 2. Attach `imagePullSecrets` When a Hook Omits Them

If an upstream hook runs as the namespace `default` ServiceAccount (as flagged in our audit output: `sa=default`) and the chart does not expose `hookImagePullSecrets`, patch the namespace's `default` ServiceAccount before running `helm upgrade`:

```bash
kubectl -n production patch serviceaccount default \
  -p '{"imagePullSecrets":[{"name":"internal-regcred"}]}'
```

If the hook creates its own dedicated `ServiceAccount` inside the same `pre-upgrade` hook without `imagePullSecrets`, patching `default` will not help because the hook's Pod references its own ServiceAccount. In that case, either vendor the chart and add `imagePullSecrets` to the hook template, or configure node-level registry credentials / mirrors. For detailed hook-credential patterns, see [Give Helm Pre-Install Hooks Private Registry Credentials](https://oneuptime.com/blog/post/2026-11-29-helm-preinstall-hook-private-registry-credentials/view).

### 3. When Upstream Charts Hardcode Hook Images (Helm v3 vs. Helm v4)

If a third-party chart hardcodes an upstream image in a hook template without exposing a `values.yaml` override, **do not assume a Helm v3 `--post-renderer` will rewrite it**. As confirmed in [`v3.22.1/pkg/action/action.go`](https://github.com/helm/helm/blob/v3.22.1/pkg/action/action.go), Helm v3 passes only regular manifests to `--post-renderer` and leaves `rel.Hooks` untouched.

You have three reliable options for hardcoded hook images:

- **Configure containerd registry mirrors (`hosts.toml`) on every air-gapped node** so pulls to `docker.io`, `quay.io`, `ghcr.io`, and `registry.k8s.io` transparently resolve against your internal mirror (you still need the inventory script above to guarantee every exact tag is mirrored before upgrading).
- **Vendor and patch the chart tarball** before packaging your offline bundle.
- **Upgrade to Helm v4**, where [`v4.3.2/pkg/action/action.go`](https://github.com/helm/helm/blob/v4.3.2/pkg/action/action.go) sends hooks through `--post-renderer` under the default `combined` post-render strategy.

### 4. Verify Every Discovered Image in Your Internal Mirror Before Upgrading

Before starting the upgrade window, verify that every single image in `verified-airgap-images.txt` exists in your internal registry for the exact CPU architecture(s) of your air-gapped nodes.

Use `crane` or `skopeo` on the connected side to mirror multi-arch manifests cleanly:

```bash
# Mirror from upstream to internal registry (preserves multi-arch manifest lists)
skopeo copy --all \
  docker://registry.k8s.io/kubectl:v1.34.1 \
  docker://registry.internal/kubernetes/kubectl:v1.34.1
```

Then run a pre-flight registry check against `verified-airgap-images.txt` inside the air-gapped network right before executing `helm upgrade`:

```bash
#!/usr/bin/env bash
set -euo pipefail

MISSING=0
while IFS= read -r img; do
  [[ -z "${img}" ]] && continue
  if crane digest --platform linux/amd64 "${img}" >/dev/null 2>&1; then
    echo "[OK]      ${img}"
  else
    echo "[MISSING] ${img}"
    MISSING=$((MISSING + 1))
  fi
done < verified-airgap-images.txt

if [[ "${MISSING}" -gt 0 ]]; then
  echo "Aborting upgrade: ${MISSING} required image(s) missing from internal registry."
  exit 1
fi
```

If your chart uses `lookup`-gated hooks (flagged in Step 2), run one final server-side dry run against the target or staging cluster (`helm upgrade --dry-run=server`, supported in Helm `v3.13+`) and pipe its manifest output through `inventory_helm_images.py` so live-state hooks are audited too:

```bash
helm upgrade payments ./chart \
  --namespace production \
  --values values-airgap.yaml \
  --dry-run=server \
  | awk '/^HOOKS:/{p=1; next} /^MANIFEST:/{p=1; next} /^NOTES:/{p=0} p' \
  | python3 ./inventory_helm_images.py --allowed-registry registry.internal --require-pull-secrets
```

## Triage Decision Tree When an Offline Upgrade Still Stalls

If an offline `helm upgrade` still stalls on a hook, use this decision tree to identify the failing container before `hook-delete-policy` erases the evidence:

```mermaid
flowchart TD
    Fail["helm upgrade fails or hangs on hook"] --> Visible{"Does the hook Pod still exist?"}
    Visible -- "No (deleted by hook-failed policy)" --> Events["Check namespace Events (kubectl get events --sort-by=.lastTimestamp)"]
    Events --> Prev["Or inspect rendered hook YAML via helm template --is-upgrade --kube-version"]
    Visible -- "Yes" --> Status{"Pod phase?"}
    Status -- "Init:ImagePullBackOff" --> InitDesc["kubectl describe pod: inspect initContainers image + pull error"]
    Status -- "ImagePullBackOff / ErrImagePull" --> MainDesc["kubectl describe pod: inspect containers image + pull error"]
    InitDesc --> ErrType{"Error message?"}
    MainDesc --> ErrType
    ErrType -- "not found / manifest unknown" --> Fix1["Tag missing in mirror or computed from wrong KubeVersion: pin tag and mirror"]
    ErrType -- "unauthorized / pull access denied" --> Fix2["Hook Pod or ServiceAccount missing imagePullSecrets: add secret and retry"]
    ErrType -- "dial tcp / i/o timeout / no such host" --> Fix3["Unrewritten public registry (docker.io / ghcr.io / quay.io): override value or add mirror"]
```

### Offline Upgrade Failure Symptom Matrix

| Symptom | Root Cause | Fast Diagnostic Command | Permanent Prevention |
| --- | --- | --- | --- |
| `Init:ImagePullBackOff` with `manifest not found` on `kubectl:<minor>` | Hook computes tag from `.Capabilities.KubeVersion`, which differed locally vs. in-cluster ([bitnami/charts#36357](https://github.com/bitnami/charts/issues/36357)) | `kubectl -n <ns> describe pod <hook-pod> \| grep -A 6 'Init Containers:'` | Always pass `--kube-version` to `helm template` and pin explicit tags in `values-airgap.yaml` |
| `Init:ImagePullBackOff` with `pull access denied` on private image | Hook Pod or hook `ServiceAccount` lacks `imagePullSecrets` ([JupyterHub #9706](https://discourse.jupyter.org/t/helm-chart-wont-pull-private-image/9706)) | `kubectl -n <ns> get pod <hook-pod> -o jsonpath='{.spec.serviceAccountName} {.spec.imagePullSecrets}'` | Run `inventory_helm_images.py --require-pull-secrets` in CI and bind pull secrets to hook SAs |
| `UPGRADE FAILED: pre-upgrade hooks failed`, but no hook Pod exists | `helm.sh/hook-delete-policy` includes `hook-failed`, deleting the Pod on timeout | `kubectl -n <ns> get events --sort-by='.lastTimestamp' \| tail -n 30` | Inspect events immediately; audit hooks before upgrading with `--is-upgrade` |
| Upgrade succeeds, then `helm test` hangs in `ImagePullBackOff` | Test hook is a bare `Pod` (`spec.containers`), skipped by `--skip-tests` or `.spec.template.spec` queries | `kubectl -n <ns> describe pod <release>-test` | Never pass `--skip-tests` during inventory; parse bare `Pod` specs explicitly |
| Upgrade succeeds, then operator-managed DB/collector pods fail to pull | Image lives in a Custom Resource field (`spec.imageName`) or controller `env`/`args` | `kubectl -n <ns> get pods --field-selector=status.phase!=Running` | Audit CR fields, `args`, `env`, and `ConfigMap` strings alongside PodSpecs |

## Applying This Workflow to Air-Gapped OneUptime Upgrades

If you run [OneUptime in an air-gapped Kubernetes cluster](https://oneuptime.com/enterprise/air-gapped), its own Helm chart ([`OneUptime/oneuptime` `18.3.0`](https://github.com/OneUptime/oneuptime/blob/18.3.0/HelmChart/Public/oneuptime/values.yaml)) illustrates almost every pattern covered in this guide:

- **`global.imageRegistry` scope:** Setting `global.imageRegistry` redirects OneUptime's core application images and bundled databases, while any repository containing an explicit registry host (such as `ghcr.io/...`), entries under `image.overrides` or `global.azure.images`, and optional subchart operators (`keda`, `cloudnative-pg`, `altinity-clickhouse-operator`) take their registry from their own values.
- **Lifecycle-dependent migration hook with `initContainers`:** [`templates/migrate-job.yaml`](https://github.com/OneUptime/oneuptime/blob/18.3.0/HelmChart/Public/oneuptime/templates/migrate-job.yaml) switches its annotation via `ternary "post-install" "pre-upgrade" .Release.IsInstall` when `migrate.hook: true` is enabled, and runs `wait-for-postgres` (and optionally `wait-for-clickhouse`) `initContainers` before migrating. Rendering both install and `--is-upgrade` profiles ensures you verify the exact `pre-upgrade` Job definition and its `initContainers` before upgrading.
- **Bare `Pod` test hook:** [`templates/tests/test.yaml`](https://github.com/OneUptime/oneuptime/blob/18.3.0/HelmChart/Public/oneuptime/templates/tests/test.yaml) is a bare `kind: Pod` with `"helm.sh/hook": test` that inherits `imagePullSecrets` when configured.
- **Operator CR image fields and `CronJob` helpers:** [`templates/postgresql-cnpg-cluster.yaml`](https://github.com/OneUptime/oneuptime/blob/18.3.0/HelmChart/Public/oneuptime/templates/postgresql-cnpg-cluster.yaml) sets `spec.imageName` (defaulting to `ghcr.io/cloudnative-pg/postgresql:17`) on a `postgresql.cnpg.io/v1` `Cluster` CR, while [`templates/cleanup-cron-job.yaml`](https://github.com/OneUptime/oneuptime/blob/18.3.0/HelmChart/Public/oneuptime/templates/cleanup-cron-job.yaml) defines `CronJob` workloads whose default `bitnami/kubectl:latest` image should be redirected via `global.imageRegistry` or pinned via `image.overrides.kubectl` before an air-gapped upgrade.

Running the multi-profile render (`install.yaml` + `upgrade.yaml`) with your target cluster's `--kube-version` and `--api-versions` and passing both streams through `inventory_helm_images.py` validates every OneUptime service, hook, `test` pod, and database CR image in one shot before you move the upgrade bundle into your disconnected network. For the full upgrade runbook, see [How to Upgrade OneUptime in an Air-Gapped Kubernetes Cluster](https://oneuptime.com/blog/post/2026-11-20-upgrade-oneuptime-air-gapped-kubernetes/view).

## Pre-Upgrade Air-Gap Checklist

Before starting any offline Helm upgrade, confirm all six items pass in CI:

1. **Snapshot cluster capabilities:** Export exact `--kube-version` and `--api-versions` from the target cluster instead of using local Helm defaults.
2. **Render both lifecycle modes:** Run `helm template` twice - once as install and once with `--is-upgrade` - always with `--include-crds`, and never with `--no-hooks` or `--skip-tests`.
3. **Walk every resource shape:** Inspect `containers`, `initContainers`, `ephemeralContainers`, `CronJob` specs, bare `Pod` test hooks, CR image fields (`spec.imageName`), `args`/`env`, and `ConfigMap` data.
4. **Audit hook credentials:** Verify every hook PodSpec (or its `serviceAccountName`) carries your private registry `imagePullSecrets`.
5. **Account for Helm v3 post-renderers and `lookup`:** Do not rely on Helm v3 `--post-renderer` to rewrite hook images, and check `lookup`-gated hooks with `helm upgrade --dry-run=server`.
6. **Verify every tag in the mirror:** Run `crane digest` or `skopeo inspect` against the deduplicated canonical image list inside the air-gapped network before executing `helm upgrade`.
