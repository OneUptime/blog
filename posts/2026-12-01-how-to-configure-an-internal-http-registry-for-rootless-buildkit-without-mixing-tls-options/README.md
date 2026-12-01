# How to Configure an Internal HTTP Registry for Rootless BuildKit Without Mixing TLS Options

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: BuildKit, Docker, Troubleshooting

Description: Configure an explicitly approved HTTP registry in rootless BuildKit, distinguish http from insecure, and verify that the intended daemon uses the registry setting.

---

Your internal registry answers on port 5000 over plain HTTP, but a rootless BuildKit build fails with `server gave HTTP response to HTTPS client`. Adding a CA certificate does not solve a protocol mismatch. Neither does changing Docker Engine settings when a separate BuildKit daemon performs the pull.

Start by deciding which service you actually have: an intentionally configured HTTP registry, or an HTTPS registry whose certificate needs proper trust. This guide covers the first case, using **BuildKit v0.26.2** for implementation details. HTTP sends registry traffic without TLS protection, so this configuration belongs only on a network where that behavior has been explicitly accepted.

## Choose one protocol configuration

For a registry addressed as `registry.example.internal:5000`, merge this fragment into the configuration used by the BuildKit daemon:

```toml
[registry."registry.example.internal:5000"]
  http = true
```

Use the exact hostname and port from your image reference. Do not include `http://`, `/v2`, or a repository path in this table name. Do not duplicate an existing table with the same name; edit its settings instead.

The options solve different problems:

| Setting | Purpose |
| --- | --- |
| `http = true` | Select plain HTTP for this registry |
| `insecure = true` | Allow HTTPS without normal server certificate verification |
| `ca = ["/path/root.pem"]` | Add trust roots for a TLS connection |

The [BuildKit configuration reference](https://github.com/moby/buildkit/blob/v0.26.2/docs/buildkitd.toml.md) explicitly advises against combining `http` and `insecure`. Leave `insecure` unset for this HTTP example. Remove irrelevant CA or client-certificate settings from this registry entry after confirming they are not needed for another configured endpoint.

In the [v0.26.2 resolver implementation](https://github.com/moby/buildkit/blob/v0.26.2/util/resolver/resolver.go), enabling both enters a different path: HTTPS with verification disabled and an HTTP fallback. That is not equivalent to explicitly selecting HTTP from the start. The resolver also loads configured TLS files before choosing the protocol, so an obsolete CA path can produce a file error even when you intended an HTTP pull.

## Put the fragment where the daemon reads it

The documented default for rootless BuildKit is `~/.config/buildkit/buildkitd.toml`, with the home directory belonging to the user running **buildkitd**. Your interactive shell and a CI service may run under different accounts.

For a standalone daemon you administer, an explicit configuration argument makes the path easier to audit:

```bash
rootlesskit buildkitd \
  --config /home/builduser/.config/buildkit/buildkitd.toml
```

This is a daemon startup example, not a command to launch a second daemon alongside an existing service. Apply the corresponding argument through your service manager and restart that service at an appropriate time. Preserve its other required arguments. BuildKit's [rootless guide](https://github.com/moby/buildkit/blob/v0.26.2/docs/rootless.md) describes the RootlessKit launch model.

For containerized daemons, the configuration path must exist inside the daemon container. If Buildx manages the daemon, use its supported `--buildkitd-config` configuration flow rather than assuming a file in your shell's home directory is mounted automatically. See [Buildx create](https://docs.docker.com/reference/cli/docker/buildx/create/#buildkitd-config).

Record the daemon endpoint used by the failing job before testing. A successful build against another builder does not validate this change.

## Separate a protocol check from a pull check

From the relevant network environment, an unauthenticated request can establish whether the endpoint speaks HTTP:

```bash
curl --silent --show-error --max-time 10 \
  --dump-header - --output /dev/null \
  http://registry.example.internal:5000/v2/
```

A `200` response or an authentication challenge can be useful evidence. A `401` does not, by itself, mean the protocol is wrong. It also does not prove your build identity can pull the required repository. Registry authentication may involve a separate token service; the [registry authentication documentation](https://docs.docker.com/reference/api/registry/auth/) explains the challenge exchange.

Then use the actual builder and an approved image digest. Create a small, separate build directory containing `marker.txt` and this Dockerfile:

```dockerfile
ARG BASE
FROM ${BASE}
COPY marker.txt /buildkit-http-check.txt
```

There is no external Dockerfile syntax directive and no `RUN` command, keeping this test focused on image access and export. Set `BASE_IMAGE` to a real internal image reference including its `sha256` digest, then run:

```bash
: "${BUILDKIT_HOST:?Set the intended BuildKit daemon endpoint}"
: "${BASE_IMAGE:?Set registry.example.internal:5000/repository@sha256:digest}"
buildctl --addr "$BUILDKIT_HOST" build \
  --frontend dockerfile.v0 \
  --local context=. \
  --local dockerfile=. \
  --opt "build-arg:BASE=$BASE_IMAGE" \
  --progress plain \
  --output type=oci,dest=http-registry-check.tar
```

Use an approved test builder without the image already cached when you need evidence of network access. `--no-cache` alone does not erase downloaded image blobs. Correlate the build with registry access logs rather than treating a fast cached build as proof.

If HTTPS errors remain, inspect the hostname in the error. A different mirror or HTTPS token endpoint needs its own configuration and trust. If the original registry still receives HTTPS, check the daemon identity, configuration path, restart, and exact registry key before adding more TLS flags.
