# How to Investigate Helm OCI Provenance Failures When Repository and Chart Names Differ

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Helm, Kubernetes, Security

Description: Investigate OCI chart provenance failures caused by repository-derived filenames, preserve original bytes, and require successful verification under the signed package name.

A signed Helm chart copied into an OCI repository with a different final path segment can fail `helm pull --verify` even when the chart bytes and provenance are unchanged. The error often names a file derived from the repository, while the signed provenance names the original chart package.

This is a filename lookup problem worth investigating, not permission to skip verification. In local tests with Helm 3.22.1 and 4.3.2, a chart named `demo` verified from `team/demo` and failed from `team/mirror-name`, despite both references serving the same OCI manifest digest.

## Separate the names involved

For a chart packaged as `demo-0.1.0.tgz`, there are several related identifiers:

| Identifier | Example | Role |
| --- | --- | --- |
| Chart metadata name | `demo` | Packaged identity in `Chart.yaml` |
| Chart metadata version | `0.1.0` | Packaged chart version |
| Signed package filename | `demo-0.1.0.tgz` | Key in the provenance `files` mapping |
| OCI repository | `team/mirror-name` | Registry location used to find the artifact |
| OCI tag | `0.1.0` | Reference resolved by the registry |
| Local downloaded filename | `mirror-name-0.1.0.tgz` | Name used by the tested downloader |

Helm's documented publishing convention keeps these aligned: `helm push` receives a parent repository path and appends the chart name and version itself. See the [OCI registry documentation](https://helm.sh/docs/v3/topics/registries/). An external registry copy tool can create a repository layout outside that convention without modifying the chart layer.

The resulting verification failure is documented in [Helm issue 32546](https://github.com/helm/helm/issues/32546), whose original reproduction used Helm 4.2.3. The behavior below was independently reproduced with the two newer clients named above, rather than inferred solely from that historical report.

## Reproduce the failure without involving a cluster

Use your approved public-key keyring and record the Helm client version. This example expects the mirror repository to contain the signed `demo` chart:

```bash
helm version --short
mkdir -p ./mirror-check
helm pull oci://registry.example.internal/team/mirror-name \
  --version 0.1.0 \
  --verify --keyring ./trustedkeys.gpg \
  --destination ./mirror-check
```

The relevant error is:

```text
provenance does not contain a SHA for a file named "mirror-name-0.1.0.tgz"
```

That wording differs from a bad signature, an unknown signer, or a SHA-256 mismatch. It says the verifier could not find the requested filename in the signed checksum mapping.

In the tested versions, the downloader constructs the local filename from the OCI reference. The provenance verifier then performs its filename lookup. Inspect the versioned [Helm 3 downloader](https://github.com/helm/helm/blob/v3.22.1/pkg/downloader/chart_downloader.go) and [Helm 4 downloader](https://github.com/helm/helm/blob/v4.3.2/pkg/downloader/chart_downloader.go) when comparing behavior across clients.

## Retrieve evidence into a staging directory

If necessary, download the archive and provenance separately from the verification decision:

```bash
mkdir -p ./staged
helm pull oci://registry.example.internal/team/mirror-name \
  --version 0.1.0 --prov --destination ./staged
```

The `--prov` option retrieves provenance; it does not verify it. The [Helm pull reference](https://helm.sh/docs/v3/helm/helm_pull/) distinguishes this from `--verify`. Treat the staged files as unverified until the later check succeeds.

Inspect the chart identity and the provenance's filename entry:

```bash
helm show chart ./staged/mirror-name-0.1.0.tgz
sed -n '/^files:/,/^-----BEGIN PGP SIGNATURE-----/p' \
  ./staged/mirror-name-0.1.0.tgz.prov
```

For this example, the metadata should say `name: demo` and `version: 0.1.0`, while the provenance should name `demo-0.1.0.tgz`. These observations identify the candidate mismatch. They do not authenticate either file by themselves.

If the provenance layer is absent, first repair or repeat the mirror transfer so it includes the original chart and provenance. A filename adjustment cannot supply a missing signature.

## Restore the signed basename without changing the bytes

After checking that the expected publisher/package identity is `demo` version `0.1.0`, copy the staged files into a fresh directory under the signed basename:

```bash
mkdir ./canonical
cp ./staged/mirror-name-0.1.0.tgz ./canonical/demo-0.1.0.tgz
cp ./staged/mirror-name-0.1.0.tgz.prov ./canonical/demo-0.1.0.tgz.prov

helm verify ./canonical/demo-0.1.0.tgz --keyring ./trustedkeys.gpg
```

Require this final command to succeed, and check its signer fingerprint against your approved publisher identity. Do not install from the staging directory simply because the copy commands worked.

This preserves the verification requirement: Helm still checks the signature and compares the actual package digest with the signed checksum. We are restoring a filename expected by the signed record, not changing the record or accepting arbitrary checksum entries. The checks are implemented in [Helm's provenance verifier](https://github.com/helm/helm/blob/v3.22.1/pkg/provenance/sign.go).

In our local fixture, copying the original chart and provenance under their signed basename made verification pass on both clients. Changing the archive bytes afterward still failed verification. The fixture used a disposable RSA key and an owned local HTTP endpoint; it did not exercise production authentication, TLS, or a registry's copy implementation.

## Compare the right digests

The digest printed by an OCI pull identifies the manifest returned by the registry. The checksum inside `.prov` identifies the chart archive. They describe different byte sequences and are not expected to match each other. An OCI manifest references config and layer descriptors, as defined by the [OCI manifest specification](https://github.com/opencontainers/image-spec/blob/v1.1.1/manifest.md).

For a mirror investigation, record both the source and destination manifest digests and compare the chart/provenance layer bytes. Matching digests are useful integrity evidence, but publisher authorization still depends on your approved key and successful provenance verification.

## Fix the publication layout for repeatable deployments

Prefer a chart repository basename that matches the packaged chart name. A normal Helm push of the original `demo-0.1.0.tgz` into the `team` namespace produces a `team/demo:0.1.0` reference; the parent namespace can change without renaming the chart.

Keep the original archive and provenance together, and test a verified pull from the final destination as part of mirror acceptance. If another tool requires the alternate repository name, retain an explicit staging-and-verification step until your chosen client behavior is confirmed. Never edit the signed `files` mapping or repackage the chart just to satisfy a transport-derived name: either operation changes the artifact relationship you are trying to verify.
