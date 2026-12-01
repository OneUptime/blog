# How to Mirror and Pin the Dockerfile Frontend Used by an Air-Gapped BuildKit Builder

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Docker, BuildKit, Air-Gapped

Description: Mirror the Dockerfile frontend as an explicit build dependency, pin its internal registry digest, and verify that disconnected builds do not resolve syntax from Docker Hub.

---

A Dockerfile can fail before its first `FROM` image is loaded. The first line may contain `# syntax=docker/dockerfile:1`, which asks BuildKit to obtain a Dockerfile frontend image from Docker Hub. Mirroring the application base image does not satisfy that separate dependency.

The frontend translates Dockerfile instructions into BuildKit's build graph. Treat it as a versioned build tool in the offline artifact inventory.

## Separate three image dependencies

| Dependency | Example purpose | Who needs it |
| --- | --- | --- |
| BuildKit daemon image | Starts a container-driver builder | Docker Engine hosting the builder |
| Dockerfile frontend image | Parses the Dockerfile | BuildKit's frontend resolution path |
| Base images | Supply build and runtime filesystems | BuildKit's image resolution path |

Docker documents external frontends and the `syntax` directive in [custom Dockerfile syntax](https://docs.docker.com/build/buildkit/frontend/). A frontend image can come from a private registry and can be addressed by digest.

A loaded image in your laptop's Docker image store is not automatically present in a separate BuildKit builder's content store. Verify the actual builder and registry path instead of assuming a previous `docker pull` covers it.

## Select and copy an approved frontend

Choose a frontend release compatible with the Dockerfile features you use, then record its reviewed source digest. Include every platform your builder hosts require. For example, copying only an ARM variant from a developer laptop can leave an AMD64 builder unable to execute the frontend.

On a connected promotion host with access to the destination mirror, this Skopeo example copies a reviewed image by digest:

```bash
: "${FRONTEND_SOURCE_DIGEST:?Set the approved sha256 digest}"

skopeo copy --all --preserve-digests \
  "docker://docker.io/docker/dockerfile@$FRONTEND_SOURCE_DIGEST" \
  docker://registry.example.internal/build-tools/dockerfile:approved
```

Configure authentication and certificate trust for both registries through your normal tooling. `--all` copies the multi-platform list and referenced images; `--preserve-digests` fails if the copy cannot preserve the required digests. These behaviors are described in the [Skopeo copy manual](https://github.com/podman-container-tools/skopeo/blob/main/docs/skopeo-copy.1.md).

If the isolated registry cannot be reached from the promotion host, use your approved offline transport and import process between those steps. Transfer the referenced manifests and blobs, not merely the tag name or an index JSON file. Verify the imported object at the destination before publishing its reference to builds.

Keep the source digest, destination digest, frontend release, copied platforms, and verification evidence with the bundle. A digest establishes identity; approval and provenance establish why that identity is trusted.

## Pin the internal reference

Use the verified destination digest in the first line of the Dockerfile. Replace the placeholder below with the complete 64-hex-character digest:

```dockerfile
# syntax=registry.example.internal/build-tools/dockerfile@sha256:REPLACE_WITH_VERIFIED_DIGEST

FROM scratch
COPY marker.txt /marker.txt
```

The placeholder is intentionally not a runnable digest. Do not copy it into production unchanged. The [Dockerfile parser-directive rules](https://docs.docker.com/reference/dockerfile/#parser-directives) matter: put the syntax directive at the top, before an ordinary comment or instruction causes directive parsing to stop.

If the source Dockerfile is shared with connected environments, a build argument can select the internal frontend instead:

```bash
: "${FRONTEND_DEST_DIGEST:?Set the verified destination sha256 digest}"

docker buildx build --builder airgap-builder \
  --build-arg "BUILDKIT_SYNTAX=registry.example.internal/build-tools/dockerfile@$FRONTEND_DEST_DIGEST" \
  --progress=plain --load -t frontend-smoke:local .
```

`BUILDKIT_SYNTAX` is a predefined argument documented by Docker; it selects the frontend without adding a normal `ARG` instruction to the Dockerfile. Record this input in CI because the effective build tool now depends on the invocation as well as the file.

## Verify from a clean offline builder

Use a disposable test builder that has the intended BuildKit version and internal registry trust. Keep public egress blocked during acceptance. The tiny `FROM scratch` example above, with a local `marker.txt`, isolates frontend resolution from base-image and package-manager downloads.

Inspect plain progress output for the frontend image reference. A successful build should resolve the approved internal reference, and registry access logs can confirm where it was fetched. An empty or newly provisioned builder matters: a warm content store can conceal missing mirror artifacts.

Do not use `--no-cache` as proof that all remote content was fetched again; it controls build-result reuse, not a complete purge of every image and frontend blob. Likewise, `--network=none` limits networking for build execution steps, not all frontend or image resolution.

## Keep the mirror complete as Dockerfiles change

Removing the syntax directive can select BuildKit's bundled frontend, but that changes the build-tool version and potentially available features. Use it only as an intentional, tested choice.

After the frontend smoke test, run the real build under the same blocked-egress conditions. Inventory base images, remote contexts, external `COPY --from` images, package sources, and any exporter dependencies. Pinning the frontend closes one often-missed gap; the full disconnected build succeeds only when every required artifact has an approved reachable source.
