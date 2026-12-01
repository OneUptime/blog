# How to Cache Vendored Helm Dependencies Using Chart.lock and the Helm Version

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Helm, Kubernetes, DevOps

Description: Key vendored Helm dependency caches by declaration, lockfile, and Helm version, then distinguish exact reuse from rebuilds and offline release artifacts.

Caching repository indexes does not necessarily avoid downloading dependency archives. If a job restores `charts/` and then unconditionally runs `helm dependency build`, the downloader can still contact repositories. Cache the prepared dependency directory as a distinct artifact, and decide explicitly when a restored copy is acceptable to reuse.

This guide uses an exact cache key containing `Chart.yaml`, `Chart.lock`, and the Helm version. It is intended for charts with immutable remote dependencies. Local `file://` dependencies need additional source-content inputs, described below.

## Choose what the cache represents

Keep these artifacts separate:

| Artifact | Purpose |
| --- | --- |
| Repository index cache | Helps resolve available chart versions and download locations |
| Parent `charts/` directory | Contains the prepared child charts used during rendering |
| Packaged parent chart | A release artifact suitable for transfer and deployment |

Use [`helm env`](https://helm.sh/docs/v3/helm/helm_env/) to inspect the client's configured cache paths. Do not assume that copying one platform's default directory captures every dependency byte.

The [dependency build documentation](https://helm.sh/docs/v3/helm/helm_dependency_build/) explains that build reconstructs the locked dependency selection. `--skip-refresh` only skips refreshing repository metadata; it is not an offline switch or a guarantee that archive downloads are skipped.

## Calculate an exact key

Save this as `dependency-key.py` and run it from the repository root. It deliberately fails if either declaration file is absent:

```python
import hashlib
import json
import pathlib
import subprocess
import sys

chart = pathlib.Path(sys.argv[1])
version = subprocess.check_output(
    ["helm", "version", "--short"], text=True
).strip()
inputs = {
    "recipe": "vendored-dependencies-v1",
    "helm": version,
    "chart_yaml": (chart / "Chart.yaml").read_text(),
    "chart_lock": (chart / "Chart.lock").read_text(),
}
print(hashlib.sha256(
    json.dumps(inputs, sort_keys=True).encode("utf-8")
).hexdigest())
```

Including `Chart.yaml` catches a changed declaration paired with an unchanged lockfile. Including the executable's version prevents treating a cache built by another Helm release as the same preparation result. The recipe marker lets you invalidate entries when your preparation procedure changes.

Do not substitute an empty string when `Chart.lock` is missing. A missing lock should make this reproducible preparation path fail; initialize and review the lock in a separate dependency-update workflow.

## Restore only an exact matching entry

In a clean disposable checkout, with no existing parent `charts/` directory, use the key to locate the prepared archive:

```bash
set -eu
chart_dir=./monitor-stack
cache_root="$PWD/.cache/helm-vendored"
key="$(python3 dependency-key.py "$chart_dir")"
entry="$cache_root/$key"
test ! -e "$chart_dir/charts"

if [ -f "$entry/charts.tgz" ] && [ -f "$entry/charts.sha256" ]; then
  (cd "$entry" && shasum -a 256 -c charts.sha256)
  tar -xzf "$entry/charts.tgz" -C "$chart_dir"
else
  helm dependency build "$chart_dir"
  mkdir -p "$entry"
  tar -czf "$entry/charts.tgz" -C "$chart_dir" charts
  (cd "$entry" && shasum -a 256 charts.tgz > charts.sha256)
fi

helm dependency list "$chart_dir"
helm template cache-check "$chart_dir" > rendered.yaml
```

The miss path needs repository access and credentials. The hit path restores the reviewed dependency set and renders it without another dependency build. The checksum detects accidental corruption; it does not authenticate a cache written by an untrusted producer. Use access-controlled cache storage and avoid sharing writable entries across trust boundaries.

For a shared CI cache, publish entries atomically or use the platform's immutable cache mechanism so concurrent workers do not read half-written files. The shell example shows the lifecycle for a single worker. On Linux, replace `shasum` with `sha256sum` if needed.

## Verify invalidation and reuse

Test four cases: a cold miss, an exact hit, a declaration or lock change, and a Helm version change. The exact hit should preserve the child archive checksum and the expected rendered resources. Each changed input should produce a different key.

The native fixtures for this guide exercised Helm 3.22.1 and 4.3.2. They restored a cached dependency directory after removing the local dependency source, then successfully rendered the parent. Key tests changed the lock, declaration, and Helm version independently and confirmed different hashes. This demonstrates reuse and key sensitivity, not the behavior of a hosted CI cache service.

If your CI system offers prefix restore keys, treat a partial match as a warm starting point requiring reconstruction while connected. It is not proof that the restored artifacts match the current lock. GitHub's [cache matching reference](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching) distinguishes exact hits from fallback matches.

## Add inputs that the lock cannot capture

A `file://` child can change its templates without changing its chart version. Include the full relevant child source content or an immutable source revision in the key; include transitive local dependencies too. Likewise, a remote repository that republishes bytes under the same version undermines a metadata-only key. Prefer immutable repositories and retain approved artifact digests.

Keep credentials out of the cached archive. Store only the prepared chart artifacts and verification metadata, not Helm repository configuration files containing authentication material.

Finally, promote a verified packaged parent chart as the offline release artifact. A build cache is disposable acceleration: it can expire, be evicted, or miss. Your disconnected deployment should consume a retained bundle whose availability does not depend on a cache hit.
