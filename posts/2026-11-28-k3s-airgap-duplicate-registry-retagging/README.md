# How to Diagnose K3s Air-Gap Import Errors Caused by Duplicate Registry Retagging

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: k3s, Kubernetes, Air-Gapped, Troubleshooting

Description: Trace K3s air-gap already-exists errors to registry retagging, inspect archived references, and distinguish a historical collision from registry pull failures.

An `already exists` message during an air-gap import can originate after the archive has been read successfully. K3s may add aliases for imported images, and an affected release can generate the same destination reference more than once. The failure then occurs while creating image records, rather than while downloading or decompressing the archive.

This guide assumes the embedded containerd runtime on Linux. Use your actual K3s data directory and service name; examples use the defaults and the server service `k3s`.

## Locate the failing import stage

Capture the version and complete error chain:

```bash
sudo k3s --version
sudo journalctl -u k3s -b --no-pager
sudo k3s ctr --namespace k8s.io images list
sudo k3s crictl images
```

Use `k3s-agent` for a worker. Look for `failed to retag images`, `failed to tag after deleting existing image`, and the exact image reference preceding `already exists`. Keep the surrounding `Imported` and `Tagged` lines. An archive may import its content and then fail in a later stage, leaving some images visible.

The [K3s import implementation](https://github.com/k3s-io/k3s/blob/main/pkg/agent/containerd/containerd.go) separates reading the archive, labeling images, creating additional tags, and labeling content. That order explains why visible image content alone cannot establish that the whole operation succeeded.

A certificate error or unauthorized response during a CRI pull belongs to a different branch of the investigation. Changing registry credentials cannot repair duplicate names produced locally after an offline import.

## Compare registry configuration with archived names

Inspect the effective configuration, including command-line arguments and configuration drop-ins. Record registry settings without sharing tokens or credentials. Relevant inputs include `system-default-registry` on the server and `airgap-extra-registry` for import aliases. The latter is an internal/hidden CLI setting in the [agent flag source](https://github.com/k3s-io/k3s/blob/main/pkg/cli/cmds/agent.go); do not assume it appears in normal help output.

Consider an archive that already contains:

```text
registry.example.com/library/nginx:1.29.4
```

If the configured extra registry is also `registry.example.com`, the original reference and generated references overlap. A registry prefix containing a project path adds another risk: repeatedly prepending that project can produce names such as `registry.example.com/project/project/...` in affected implementations.

For an uncompressed archive produced by `docker save`, inspect `manifest.json` without loading images or extracting files:

```python
import json
import tarfile

archive = "/var/tmp/workload-images.tar"
with tarfile.open(archive, "r:") as bundle:
    member = bundle.extractfile("manifest.json")
    if member is None:
        raise SystemExit("No Docker save manifest found")
    for image in json.load(member):
        for tag in image.get("RepoTags") or []:
            print(tag)
```

This deliberately handles Docker save format only. OCI archives use an index and annotations instead; obtain their reference inventory using OCI-aware tooling. Decompress a `.zst` bundle to a scratch location first if you need this particular inspector. Preserve the original archive and its checksum.

Build a small comparison table before changing configuration:

| Input | Example | Check |
|---|---|---|
| Archived reference | `registry.example.com/library/nginx:1.29.4` | Already uses destination registry |
| Extra registry | `registry.example.com` | Same host, optional port, and project prefix |
| Failed destination | `registry.example.com/library/nginx@sha256:...` | Repeated digest alias in logs |
| Workload reference | Exact Pod image field | Must remain available after the repair |

## Check the deployed release before selecting a fix

Upstream [issue 14482](https://github.com/k3s-io/k3s/issues/14482) describes this collision on v1.36.0+k3s1. It is a historical report, not a reason to assume all current versions are affected. The current implementation has an `imageTagNames` helper that deduplicates extra registries and skips prefixes already hosting the image. Its tag-creation helper also handles an already-exists race after replacement.

Compare those functions with the source for your installed release and its patch notes. Prefer a supported patch containing the relevant fix when available, using the normal server-before-agent upgrade process. Do not select a release solely because a main-branch change has merged; verify that the release actually includes it.

If you must change the bundle or configuration, choose one consistent naming scheme and test it on a maintenance node. Removing an unnecessary extra-registry entry can eliminate an overlap, but removing `system-default-registry` can also change the references used by packaged components. Inventory those references first. Avoid deleting the whole containerd store to force a retry.

## Prove recovery using the final references

Reprocess the corrected archive using K3s's normal import mechanism. If conditional imports are enabled, reset the cache during a planned service stop or otherwise use the documented reimport procedure. An unchanged cached archive may never exercise your correction.

Inspect the resulting tag and digest aliases, completion logs, and the replacement Pod's events. The [private registry documentation](https://docs.k3s.io/installation/private-registry) also distinguishes mirror routing from image identity: mirror pulls retain the original image name. A mirror endpoint and an import-time registry alias are separate mechanisms, so validate the exact references your workloads request on every destination node.
