# How to Reduce Oversized Helm Release Secrets by Finding Accidentally Bundled Files

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Helm, Kubernetes, DevOps

Description: Find accidental chart payloads behind oversized Helm release Secrets, measure the correct data bytes, and verify that packaging cleanup preserves rendered resources.

A Helm install can fail with a Secret size error even though its rendered Deployment looks small. The unexpected payload may be a diagnostic capture, an image bundle, or an old chart archive sitting inside the chart directory. Helm can package those files even when no template references them.

Start by finding the exact object named in the error. A Secret named like `sh.helm.release.v1.demo.v1` is Helm's release record. A Secret named by your application template is a different object and needs its own investigation. The workflow below concerns Helm's Secret storage driver.

## Understand which size matters

Kubernetes limits individual Secrets to 1 MiB. Its validation sums the bytes in the Secret's decoded `data` values; counting characters in the JSON response includes an extra serialization layer. See the [Secret size limit](https://kubernetes.io/docs/concepts/configuration/secret/#size-limit) and [Kubernetes' Secret validation implementation](https://github.com/kubernetes/kubernetes/blob/v1.35.0/pkg/apis/core/validation/validation.go).

Helm's stored release contains the chart, supplied configuration, rendered manifests, and hook information. It is more than the `.tgz` downloaded from your registry. [Helm's release structure](https://github.com/helm/helm/blob/v3.22.1/pkg/release/release.go) identifies those fields.

For Helm 3.22.1 and 4.3.2, the storage encoding follows this sequence:

```mermaid
flowchart LR
    A[Release JSON] --> B[Gzip]
    B --> C[Helm base64 encoding]
    C --> D[Secret data.release bytes]
    D --> E[Base64 in Kubernetes JSON response]
```

The final JSON representation is not what Kubernetes counts for the Secret data limit. The intermediate Helm base64 text is. Both the [Helm 3 encoder](https://github.com/helm/helm/blob/v3.22.1/pkg/storage/driver/util.go) and [Helm 4 encoder](https://github.com/helm/helm/blob/v4.3.2/pkg/storage/driver/util.go) implement this sequence.

Consequently, an archive below 1 MiB does not guarantee that the resulting release record fits. Compression also means that equal-sized source files can have very different effects. Repetitive text and already compressed binary data behave differently.

## Inspect the artifact you actually install

Package into a directory outside the chart. Otherwise, a previous output archive can become input to a later package operation.

```bash
mkdir -p ./artifacts/before
helm package ./charts/demo --destination ./artifacts/before
```

Assume the chart version is `0.1.0`. List the largest regular files without extracting the archive:

```python
# Save as chart_sizes.py; run with Python 3.
import pathlib
import sys
import tarfile

archive = pathlib.Path(sys.argv[1])
with tarfile.open(archive, "r:gz") as bundle:
    entries = sorted(
        ((entry.size, entry.name) for entry in bundle if entry.isfile()),
        reverse=True,
    )

print(f"Compressed archive: {archive.stat().st_size:,} bytes")
print(f"Regular file total: {sum(size for size, _ in entries):,} bytes")
for size, name in entries[:20]:
    print(f"{size:12,d}  {name}")
```

```bash
python3 chart_sizes.py ./artifacts/before/demo-0.1.0.tgz
```

Look for content that has no role in installing the chart: test captures, generated reports, vendored tooling, database dumps, or offline container-image bundles. Keep image-transfer bundles beside the chart artifact, outside its source tree.

Do not remove every large file automatically. A file under `files/` may supply a ConfigMap through `.Files.Get`. Dependency archives under `charts/` may be required. [Helm's file access documentation](https://helm.sh/docs/v3/chart_template_guide/accessing_files/) explains that additional files are bundled and can be consumed by templates.

## Exclude the accidental payload and compare results

For an accidental root-level `test-output/` directory, add this to the chart's `.helmignore`:

```text
/test-output/
```

Use a specific rule backed by the archive inventory. A blanket `*.tgz` exclusion can also remove packaged dependencies that the chart needs. Helm's ignore syntax has its own rules; consult the [`.helmignore` documentation](https://helm.sh/docs/v3/chart_template_guide/helm_ignore_file/) instead of assuming every Git ignore pattern works.

Repackage, then render both artifacts with the same release name and inputs:

```bash
mkdir -p ./artifacts/after
helm package ./charts/demo --destination ./artifacts/after
python3 chart_sizes.py ./artifacts/after/demo-0.1.0.tgz

helm template demo ./artifacts/before/demo-0.1.0.tgz > before.yaml
helm template demo ./artifacts/after/demo-0.1.0.tgz > after.yaml
diff -u before.yaml after.yaml
```

For a real deployment, repeat the same namespace, values files, Kubernetes version, and API capability flags on both render commands. Charts using random values or time functions can produce unrelated differences; review those separately.

In local tests with Helm 3.22.1 and 4.3.2, removing an unused 900,000-byte binary capture reduced packages of 900,749 and 904,026 bytes, respectively, to below 2 KB, with identical rendered ConfigMaps. This verifies packaging and rendering behavior; it does not test a Kubernetes API write.

## Measure an existing release record carefully

If a previous revision exists, it can show where its stored bytes went. First list the release's Secrets and select an exact revision:

```bash
kubectl -n observability get secrets -l owner=helm,name=demo

umask 077
kubectl -n observability get secret sh.helm.release.v1.demo.v1 \
  -o json > release-secret.json
```

The capture can contain supplied credentials and rendered Secret manifests. Keep it in a restricted local working directory and avoid attaching it to an issue. The commands above read a chosen existing object; they cannot retrieve a first-install record that the API rejected before storing it.

This script prints byte counts without dumping the decoded release contents:

```python
import base64
import gzip
import json

with open("release-secret.json") as source:
    secret = json.load(source)

values = {
    key: base64.b64decode(value, validate=True)
    for key, value in secret["data"].items()
}
print("Total Secret data bytes:", sum(map(len, values.values())))
print("Helm release data bytes:", len(values["release"]))

compressed = base64.b64decode(values["release"], validate=True)
release = json.loads(gzip.decompress(compressed))
files = release.get("chart", {}).get("files", [])
for entry in sorted(
    files,
    key=lambda item: len(base64.b64decode(item["data"])),
    reverse=True,
)[:20]:
    print(len(base64.b64decode(entry["data"])), entry["name"])
```

This decoder targets the gzip-encoded release format described above. The file listing covers the top-level chart's ordinary files; it is not a complete attribution of templates, dependency charts, values, or manifests. An old revision also cannot establish the size of a new revision with different inputs.

## Keep the fix tied to the payload

Deleting old release revisions does not reduce the bytes in the next revision. If accidental files are the cause, correct the package contents and rebuild the artifact. If the chart legitimately renders or stores substantial configuration, investigate those values and manifests instead. Moving a blob out of `.Files` while embedding the same blob in values may leave the release just as large.

Add an archive inventory and a project-specific size budget to your packaging checks. Treat that budget as an early regression signal, with room for values and rendered output, rather than proof that every deployment will fit. The useful result is a smaller, understood artifact whose required resources still render correctly.
