# How to Bootstrap a Buildx Builder from a Mirrored BuildKit Image Without Docker Hub Access

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Docker, BuildKit, Air-Gapped

Description: Start a Buildx docker-container builder from a pinned internal BuildKit image and separate bootstrap registry trust from the registry configuration used by builds.

---

An offline build can fail before BuildKit starts. With Buildx's `docker-container` driver, Docker Engine must first obtain the image used to run the BuildKit daemon. If the default image resolves through Docker Hub, an isolated worker cannot bootstrap even when every application image has already been mirrored.

The driver supports an `image` option. Point it at a reviewed BuildKit image in your internal registry, then verify bootstrap independently from the real application build.

## Know which process pulls which image

```mermaid
flowchart LR
    C[Buildx client] --> E[Docker Engine]
    E --> R[Internal registry: BuildKit daemon image]
    E --> B[Running BuildKit container]
    B --> F[Internal registry: frontend and base images]
```

The first registry connection is made through the Docker Engine hosting the builder. Later frontend and base-image operations belong to the BuildKit build path. A `buildkitd.toml` registry mirror cannot fix a failure to download the daemon that would read that file.

Docker's [container-driver documentation](https://docs.docker.com/build/builders/drivers/docker-container/) lists the `image` driver option and explains the dedicated BuildKit container and persistent state volume.

## Prepare the daemon image and hosting context

Mirror an approved `moby/buildkit` release through your normal artifact-promotion process. Retain its verified digest and all platform variants needed by the machines hosting builders. The daemon image's platform is the builder host platform; that is separate from the output platforms the builder will produce.

These examples assume an existing Docker context named `ci-engine` and a mirrored image at `registry.example.internal/build-tools/buildkit`. Replace both with your environment's values.

```bash
docker context inspect ci-engine
docker --context ci-engine info

: "${BUILDKIT_IMAGE_DIGEST:?Set the approved internal sha256 digest}"
docker --context ci-engine pull \
  "registry.example.internal/build-tools/buildkit@$BUILDKIT_IMAGE_DIGEST"
```

The explicit pull checks the correct Engine's ability to reach the internal registry, authenticate, and validate its certificate. A successful pull against a different Docker context does not prove this host is ready.

For an internal CA, configure trust in the Docker Engine's environment. Docker documents registry-specific certificate directories in [repository client certificates](https://docs.docker.com/engine/security/certificates/). Docker Desktop and remote hosts have different administration paths, so apply the trust change to the actual Engine rather than only your shell's CA store.

## Create the builder with the explicit image

```bash
docker buildx create \
  --name airgap-builder \
  --driver docker-container \
  --driver-opt "image=registry.example.internal/build-tools/buildkit@$BUILDKIT_IMAGE_DIGEST" \
  ci-engine

docker buildx inspect airgap-builder --bootstrap
```

Use a new builder name for this test instead of modifying a shared production builder. The final positional argument selects the Docker context where the builder is created. `inspect --bootstrap` starts the builder and waits for it to become available.

Read the resulting status, BuildKit version, and platforms. Confirm that the version matches the approved daemon image. Keep the Buildx client version alongside it in the build-tool inventory.

If your real builds need registry CA or mirror settings inside BuildKit, supply those when creating the builder:

```bash
docker buildx create \
  --name airgap-builder-configured \
  --driver docker-container \
  --driver-opt "image=registry.example.internal/build-tools/buildkit@$BUILDKIT_IMAGE_DIGEST" \
  --buildkitd-config ./buildkitd.toml \
  ci-engine
```

This is an alternative builder definition, not a required second builder. The [Buildx create reference](https://docs.docker.com/reference/cli/docker/buildx/create/) describes the configuration option, and [BuildKit configuration](https://docs.docker.com/build/buildkit/configure/) explains how container-driver registry certificates are copied into the builder.

## Run a bootstrap-only smoke build

Create a small context containing `marker.txt` and this Dockerfile:

```dockerfile
FROM scratch
COPY marker.txt /marker.txt
```

It intentionally uses the bundled frontend and no external base image. From that context directory:

```bash
docker buildx build --builder airgap-builder \
  --progress=plain --output type=local,dest=./smoke-output .
```

The exported directory should contain `marker.txt`. Run the acceptance test with public egress blocked and a fresh test builder so cached images do not conceal an unwanted public dependency.

This test establishes that the selected daemon starts and can process a local build. It does not establish that an application's external Dockerfile frontend, base images, package downloads, or registry exports are available offline. Test those next with their own mirrored references and trust configuration.

## Classify bootstrap failures by phase

| Failure phase | What to check |
| --- | --- |
| Pulling the daemon image | Docker context, Engine DNS, registry credentials and Engine CA trust |
| Starting the container | Host architecture, Engine permissions, resource and runtime errors |
| Connecting to BuildKit | Builder container health and logs |
| Resolving a frontend or base image | BuildKit registry configuration and mirrored references |

Inspect the container actually associated with the named builder before reading its logs; do not assume another builder's container is relevant. Avoid deleting state volumes or pruning a shared Engine as a bootstrap troubleshooting step.

Once the smoke test and real offline build pass, keep the explicit image digest in the builder provisioning configuration. Recreating the builder should reproduce the reviewed toolchain without silently falling back to Docker Hub.
