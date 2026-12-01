# How to Use a Local OCI Layout as a Named BuildKit Context for Disconnected Builds

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Docker, BuildKit, Air-Gapped

Description: Supply a transferred OCI image layout to Buildx as a digest-pinned named context, avoiding assumptions about images loaded into a separate Docker image store.

---

A base image can be present on disk and still be unavailable to a BuildKit builder. `docker load` populates a Docker Engine image store; a separate `docker-container` or remote builder does not automatically resolve every `FROM` reference from that store.

Buildx supports a more explicit input: an OCI layout directory supplied through `--build-context`. The named context can be used in `FROM` or `COPY --from`, making the transferred image part of the build invocation.

## Prepare an OCI layout, not a root filesystem export

An OCI image layout contains `oci-layout`, `index.json`, and content-addressed blobs. Those blobs include image manifests, configurations, and filesystem layers. The [OCI layout specification](https://github.com/opencontainers/image-spec/blob/v1.1.1/image-layout.md) defines the structure.

A tar archive from `docker export` is a container filesystem, not this image layout. Likewise, an arbitrary directory of unpacked files is a local file context, not an image source for `FROM`.

On the connected preparation side, one way to create the layout is Skopeo's OCI transport:

```bash
: "${BASE_IMAGE_REF:?Set an approved registry image reference pinned by digest}"

skopeo copy --all \
  "docker://$BASE_IMAGE_REF" \
  oci:./base-layout:approved
```

Use a new output directory for each bundle. The source reference should identify the reviewed base image. `--all` preserves the available platform set rather than silently copying only the preparation machine's platform. Skopeo documents its image-copy behavior in the [copy manual](https://github.com/podman-container-tools/skopeo/blob/main/docs/skopeo-copy.1.md).

Transfer the complete layout through your approved offline process. Record checksums, provenance, platform coverage, and tool versions with it. Copying only `index.json` leaves references to missing blobs.

## Select the image descriptor deliberately

On the build client, inspect the transferred directory:

```bash
jq . base-layout/oci-layout
jq '.manifests[] | {digest, mediaType, annotations, platform}' base-layout/index.json
```

A layout can contain several top-level entries. Do not assume entry zero is the intended image. For the Skopeo example above, select the `approved` reference annotation and require exactly one match:

```bash
set -euo pipefail
layout_dir=$(cd base-layout && pwd)
layout_digest=$(jq -er '
  [.manifests[] |
    select(.annotations["org.opencontainers.image.ref.name"] == "approved")] |
  select(length == 1) | .[0].digest
' "$layout_dir/index.json")
```

The selected descriptor may refer to an image manifest or a multi-platform index. Its digest is the layout identity to use below; do not substitute a layer digest or an image configuration digest.

Verify that the descriptor graph is complete and that each referenced blob matches its digest and size. Hashing present files alone does not detect missing children. A disconnected acceptance build is also valuable, but it is not a replacement for your bundle integrity and provenance checks.

## Bind the layout to a Dockerfile name

Use an existing Buildx builder whose client, frontend, and backend support OCI named contexts. Docker documents the `oci-layout:///absolute/path@sha256:...` syntax in the [Buildx build reference](https://docs.docker.com/reference/cli/docker/buildx/build/#source-oci-layout).

This Dockerfile uses the supplied image as its base:

```dockerfile
FROM offlinebase AS application
COPY app/ /opt/app/
WORKDIR /opt/app
```

The `app/` directory belongs to the ordinary build context. The `offlinebase` name is bound separately:

```bash
docker buildx build --builder airgap-builder \
  --platform linux/amd64 \
  --build-context "offlinebase=oci-layout://$layout_dir@$layout_digest" \
  --progress=plain \
  --output type=oci,dest=application.oci.tar \
  .
```

Because `layout_dir` is absolute, the constructed reference has three slashes after `oci-layout:`. The path must be accessible to the Buildx client supplying the local content. It is not a registry hostname or a request to inspect the Docker Engine image store.

Choose the target platform that the layout actually contains. The example avoids running application commands, so it verifies image consumption and export, not application startup or CPU emulation. The [OCI exporter documentation](https://docs.docker.com/build/exporters/oci-docker/) describes the resulting image archive.

If you omit the `--build-context` binding, `FROM offlinebase` can be interpreted as a normal image reference and trigger registry resolution. Keep the invocation with the Dockerfile in your build definition.

## Control the remaining dependencies

The short Dockerfile uses the builder's bundled frontend. If your production Dockerfile uses an external `# syntax=` frontend, mirror and pin that frontend separately, or provide its approved internal reference through `BUILDKIT_SYNTAX`.

The same applies to other `FROM` stages, external `COPY --from` sources, remote `ADD` inputs, package managers, and output registries. Supplying one base image through an OCI layout does not turn those dependencies into local inputs.

Run the final acceptance build on a fresh disposable builder with public network access blocked. Plain progress logs should identify the named OCI context rather than a public base-image pull. Retain the selected layout digest and exact build command with the result so another disconnected worker can reproduce the same input selection.
