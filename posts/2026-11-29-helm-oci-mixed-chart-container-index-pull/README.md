# How to Diagnose Helm OCI Pull Errors from Mixed Chart and Container Image Indexes

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Helm, Kubernetes, DevOps

Description: Inspect OCI indexes and chart media types to diagnose Helm pull errors, with current-version tests separating mixed indexes from image-only artifacts.

An OCI tag can identify an index containing several artifacts, including container images and a Helm chart. A registry UI may display the tag successfully while Helm reports that it cannot find a chart config or chart layer. The useful question is what the tag resolves to, and which child manifest actually describes the chart.

Do not assume mixed indexes are broken in every Helm release. [Helm issue 31775](https://github.com/helm/helm/issues/31775) reported an index-pulling regression and included a reproduction using Helm 4.1.0. The corresponding [fix was merged in PR 31776](https://github.com/helm/helm/pull/31776). Local tests for this guide successfully pulled a mixed index with both Helm 3.22.1 and Helm 4.3.2.

## Distinguish the index from its children

The [OCI index specification](https://github.com/opencontainers/image-spec/blob/v1.1.1/image-index.md) defines an index as a list of child descriptors. Each descriptor identifies another manifest by digest. The index itself does not contain the chart archive as a layer.

```mermaid
flowchart TD
    T[Release tag] --> I[OCI index]
    I --> C[Container image manifest]
    I --> H[Helm chart manifest]
    C --> CC[Container config and image layers]
    H --> HC[Helm config]
    H --> HT[Chart archive layer]
    H --> HP[Optional provenance layer]
```

Both a container manifest and a Helm chart manifest can have the outer media type `application/vnd.oci.image.manifest.v1+json`. Inspecting that outer type alone does not distinguish them. The [OCI manifest specification](https://github.com/opencontainers/image-spec/blob/v1.1.1/manifest.md) describes the separate config and layer descriptors.

For a standard Helm artifact, look for these types:

| Descriptor | Expected media type |
| --- | --- |
| Config | `application/vnd.cncf.helm.config.v1+json` |
| Chart layer | `application/vnd.cncf.helm.chart.content.v1.tar+gzip` |
| Optional provenance | `application/vnd.cncf.helm.chart.provenance.v1.prov` |

Helm documents this layout in its [OCI registry guide](https://helm.sh/docs/v3/topics/registries/). A container-image config plus filesystem layers is not a Helm chart just because the tag resembles a chart version.

## Capture the client version and resolved object

Start with the exact client and reference used by your deployment pipeline:

```bash
helm version --short
mkdir -p ./chart-download
helm pull oci://registry.example.internal/team/demo \
  --version 0.1.0 --destination ./chart-download
```

Record the error and, when available, the resolved digest. Keep authentication failures, missing tags, and chart-content failures separate. A `401` requires an authentication investigation; a missing Helm config after the registry returned content requires inspecting that content.

To inspect the raw object, the following read-only request uses the registry's manifest endpoint. It assumes `registry-auth.header` already contains an approved read-only authorization header. Omit that header option for an anonymous repository; do not paste tokens into the command line.

```bash
registry='https://registry.example.internal'
repository='team/demo'
accept='application/vnd.oci.image.index.v1+json, application/vnd.oci.image.manifest.v1+json'

curl --fail --silent --show-error \
  --header @registry-auth.header \
  --header "Accept: $accept" \
  --dump-header root.headers \
  --output root.json \
  "$registry/v2/$repository/manifests/0.1.0"
```

Review the HTTP status and response `Content-Type`. This command requests OCI representations; if your registry responds with a Docker manifest list, inspect it according to that format as well. The endpoint and content negotiation are defined in the [OCI Distribution specification](https://github.com/opencontainers/distribution-spec/blob/v1.1.1/spec.md#pulling-manifests).

List the children without guessing that the first entry is the chart:

```python
import json

with open("root.json") as source:
    root = json.load(source)
print("Root media type:", root.get("mediaType"))
for child in root.get("manifests", []):
    print(child["digest"], child["mediaType"], child.get("platform", {}))
```

An empty child listing may mean you fetched a direct manifest. Inspect its `config` and `layers` instead. If a child is another index, continue following its descriptors; do not treat it as a chart manifest prematurely.

## Inspect candidate child manifests by digest

For each relevant child, substitute its full digest from the saved index:

```bash
child_digest='sha256:REPLACE_WITH_CHILD_MANIFEST_DIGEST'
curl --fail --silent --show-error \
  --header @registry-auth.header \
  --header "Accept: $accept" \
  --output child.json \
  "$registry/v2/$repository/manifests/$child_digest"
```

Summarize its config and layers:

```python
import json

with open("child.json") as source:
    child = json.load(source)
print("Config:", child.get("config", {}).get("mediaType"))
for layer in child.get("layers", []):
    print("Layer:", layer.get("mediaType"), layer.get("digest"))
```

A useful chart candidate has the Helm config type and chart-content layer together. Platform fields on index descriptors are hints for image selection, not a replacement for inspecting the child's actual artifact types. If several chart candidates exist, match the intended chart name and version using the config/package metadata before selecting one.

As a focused diagnostic, pull the identified chart manifest directly:

```bash
mkdir -p ./chart-by-digest
helm pull "oci://registry.example.internal/team/demo@$child_digest" \
  --destination ./chart-by-digest
```

Here `$child_digest` must identify the chart manifest, not its `.tgz` blob, an image manifest, or an unrelated index. Inspect the produced filename: digest-based pulls can use a digest-derived filename rather than `demo-0.1.0.tgz`. A direct pull that succeeds while the original index pull fails narrows the investigation to index traversal or client compatibility.

## Interpret a small, controlled comparison

Our local HTTP registry fixture exposed a direct chart manifest, an index with a container manifest followed by that chart, and an image-only index. The results were identical for Helm 3.22.1 and 4.3.2:

| Fixture | Result |
| --- | --- |
| Direct Helm manifest | Pulled the original chart bytes |
| Mixed image/chart index | Pulled the original chart bytes |
| Chart child addressed by digest | Pulled the original chart bytes |
| Image-only index | Rejected because the Helm config was absent |

These tests exercised real Helm clients against an owned local fixture. They did not test registry authentication, production TLS, every possible index graph, or the historical failing releases.

Current source also filters the media types used in chart pulls; see [Helm 3.22.1's registry client](https://github.com/helm/helm/blob/v3.22.1/pkg/registry/client.go) and [Helm 4.3.2's registry client](https://github.com/helm/helm/blob/v4.3.2/pkg/registry/client.go). Use a supported client whose behavior you have checked against the exact saved digest. Avoid a blanket downgrade based on an old issue title.

For publishing, a dedicated chart reference makes consumers easier to configure and investigate. If a mixed index is intentional, retain the root and selected child digests in your release evidence. Correct a missing or wrong chart artifact at publication time; changing registry permissions cannot turn a container image into a Helm chart.
