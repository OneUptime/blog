# How to Diagnose Helm Provenance Failures After Repacking an Upstream Chart

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Helm, Kubernetes, Security

Description: Diagnose Helm provenance failures after repacking by separating signature validity, archive filenames, compressed bytes, and rendered-resource equivalence.

A chart can render exactly the same Kubernetes resources after repacking and still fail Helm provenance verification. That is expected when the archive bytes have changed: the publisher signed a checksum for a particular package, not an abstract set of equivalent YAML documents.

This distinction matters when preparing offline releases. Extracting a chart to change image registries, rebuilding dependencies, or simply recompressing an archive can produce a new artifact. Copying the upstream `.prov` file next to that new artifact does not give it the upstream publisher's signature.

## Identify what the provenance check binds together

A Helm provenance file contains a signed message with chart metadata and a `files` mapping. An illustrative entry looks like this:

```yaml
files:
  demo-0.1.0.tgz: sha256:EXPECTED_ARCHIVE_DIGEST
```

The filename and digest are inside the signed message. Changing either text invalidates the signature. Helm's [provenance documentation](https://helm.sh/docs/v3/topics/provenance/) describes creating this record when packaging a chart.

The verification code checks the signature, looks up the package filename, and compares its SHA-256 digest. This is visible in both [Helm 3.22.1](https://github.com/helm/helm/blob/v3.22.1/pkg/provenance/sign.go) and [Helm 4.3.2](https://github.com/helm/helm/blob/v4.3.2/pkg/provenance/sign.go).

That gives you three distinct questions:

| Question | Evidence |
| --- | --- |
| Was the provenance message signed by an approved key? | Signature verification and approved fingerprint |
| Does the signed record name this package? | The `files` entry and the archive basename |
| Are these the publisher's package bytes? | The package hash matches the signed digest |

A matching chart name and version in `Chart.yaml` do not answer the third question.

## Establish a known-good original first

Keep the untouched publisher download and the locally produced artifact in separate directories. For this example, both contain a file named `demo-0.1.0.tgz`:

```text
upstream/demo-0.1.0.tgz
upstream/demo-0.1.0.tgz.prov
repacked/demo-0.1.0.tgz
repacked/demo-0.1.0.tgz.prov
trustedkeys.gpg
```

The keyring should contain the public key whose full fingerprint your release process approves. Use a binary public-key export if the workflow must work with Helm 3.22.1 as well as Helm 4.3.2.

Verify the original before examining the repack:

```bash
helm verify ./upstream/demo-0.1.0.tgz --keyring ./trustedkeys.gpg
helm verify ./repacked/demo-0.1.0.tgz --keyring ./trustedkeys.gpg
```

The second command is expected to fail if `repacked/` contains changed bytes and a copy of the original provenance. The [Helm verify command reference](https://helm.sh/docs/v3/helm/helm_verify/) describes the local verification operation; it does not require a cluster.

If the original also fails, investigate that first. Check the keyring, publisher identity, archive/provenance version pairing, and download integrity. A repacking diagnosis needs a valid baseline.

## Compare the bytes without extracting the chart

Use Python's standard library to compare both the compressed packages and the decompressed tar streams:

```python
import gzip
import hashlib
from pathlib import Path

original = Path("upstream/demo-0.1.0.tgz").read_bytes()
repacked = Path("repacked/demo-0.1.0.tgz").read_bytes()

for label, data in [("upstream", original), ("repacked", repacked)]:
    print(label, len(data), hashlib.sha256(data).hexdigest())

print("Same archive bytes:", original == repacked)
print("Same tar stream:", gzip.decompress(original) == gzip.decompress(repacked))
```

If the archive bytes differ while the tar streams match, the compression representation changed. If the tar streams also differ, inspect the contents and archive metadata separately. Either case can change the signed package digest. A tar-stream difference alone does not tell you whether an application configuration changed.

For a behavior comparison, render with identical deployment inputs:

```bash
helm template demo ./upstream/demo-0.1.0.tgz > upstream.yaml
helm template demo ./repacked/demo-0.1.0.tgz > repacked.yaml
diff -u upstream.yaml repacked.yaml
```

Supply the same values, namespace, and capability flags on both commands when they affect your chart. Identical output helps assess configuration changes, but it cannot replace provenance verification.

In local tests, we recompressed a signed chart while retaining exactly the same decompressed tar stream. Both Helm 3.22.1 and 4.3.2 rendered identical ConfigMaps and rejected the changed archive with a SHA-256 mismatch. Restoring the untouched archive made verification pass again.

## Do not stop at a good GPG signature

Running GnuPG directly on the `.prov` file checks the signed message. It does not automatically locate and compare the Helm archive referenced inside that message. GnuPG's [verification command documentation](https://www.gnupg.org/documentation/manuals/gnupg24/gpg.1.html) explains what data its signature check receives.

Our recompression fixture still produced a good GPG signature for the unchanged `.prov` file. Helm failed afterward because the package hash no longer matched. These results are consistent: the signed message remained authentic, but it described different archive bytes.

Use `helm verify` for the combined chart/provenance check. Do not treat a successful standalone GPG invocation as a substitute.

## Preserve the original, or publish a deliberate derivative

If your changes are deployment settings, keep the original package and provide a separate values file where the chart supports those settings. Verify the original package, then render or install it using the selected values. The upstream signature covers the chart package; your values file needs its own review and release controls.

If the chart itself must change, treat the result as an internally maintained derivative. Record its upstream source, review the changes, assign an appropriate internal version, and sign the new package with an approved internal signing identity. The [Helm package reference](https://helm.sh/docs/v3/helm/helm_package/) documents `--sign`, `--key`, and `--keyring`. Internal signing records your organization's publication of the derivative; it does not preserve the original publisher's attestation over changed bytes.

Renaming an otherwise unchanged archive is a separate failure mode. In both tested Helm versions, renaming the package and its `.prov` partner caused a missing-filename checksum error. Preserve the original basename when mirroring. After transfer, verify the exact files that the receiving environment will use, rather than a temporary copy from an earlier build stage.
