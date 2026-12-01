# How to Load Internal Registry CA Certificates from the Correct Rootless BuildKit Configuration

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: BuildKit, Docker, Security, Troubleshooting

Description: Locate the configuration read by a rootless BuildKit daemon, make registry CA files visible to that process, and verify trust through the actual build path.

---

You add an internal registry CA to `/etc/buildkit/buildkitd.toml`, restart a builder, and still get `x509: certificate signed by unknown authority`. The certificate may be correct. The daemon may simply be reading another file, running as another user, or unable to see the referenced CA path.

Start by identifying the BuildKit process and its configuration boundary. Rootless BuildKit is not the same configuration target as rootful Docker Engine.

## Identify the daemon that handles the build

Record the client, selected builder or `buildctl` address, daemon version, operating-system user, and launch command. A local client can be talking to a daemon inside a container or on a remote machine.

For a standalone rootless daemon, inspect the service definition or process arguments that actually start `buildkitd`. Look for an explicit `--config` argument. If present, that path takes precedence over the default location.

The [BuildKit v0.26.2 configuration documentation](https://github.com/moby/buildkit/blob/v0.26.2/docs/buildkitd.toml.md) lists `/etc/buildkit/buildkitd.toml` for rootful mode and `~/.config/buildkit/buildkitd.toml` for rootless mode. The home directory is the daemon user's home, not necessarily the administrator's shell home.

To remove ambiguity in a managed service, pass an explicit absolute configuration path. Keep that choice in the service or container configuration rather than relying on an interactive shell's environment.

## Configure the registry authority and CA file

For a standalone daemon running as `builder`, an example configuration is:

```toml
[registry."registry.example.internal:5000"]
  ca = ["/home/builder/.config/buildkit/registry-ca.pem"]
```

Use the registry's exact host and non-default port. Do not use a repository path such as `/team/application` as the table key, or prepend `https://`. The file should contain the PEM-encoded trust certificate or approved CA bundle used to validate that registry's certificate chain.

Copy it into a path the daemon user can read and traverse. For example, while logged in as that user:

```bash
config_dir="$HOME/.config/buildkit"
mkdir -p "$config_dir"
install -m 0644 internal-registry-ca.pem "$config_dir/registry-ca.pem"
```

Adapt the TOML's absolute path to the actual user home. A `.pem` filename does not prove the file is a valid CA bundle; inspect its certificate identity and fingerprint through your certificate-management process.

Keep TLS verification enabled. `http = true` selects plaintext HTTP, while `insecure = true` relaxes HTTPS certificate verification. Neither is the appropriate replacement for loading the intended CA.

## Apply the file to the correct process

For a newly started standalone rootless daemon, the explicit form is:

```bash
rootlesskit buildkitd --config "$HOME/.config/buildkit/buildkitd.toml"
```

The [rootless BuildKit documentation](https://github.com/moby/buildkit/blob/v0.26.2/docs/rootless.md) describes launching through RootlessKit. For an existing service, update its launch configuration and perform a controlled restart; do not start a second daemon against the same state directory or socket.

A containerized daemon has another filesystem boundary. A CA file on the host is not visible inside the container unless it is included in the image or mounted at the referenced container path. The same applies to the TOML file itself. Inspect mounts, ownership, and the daemon's effective home inside that container.

Buildx's `docker-container` driver has its own provisioning path:

```bash
docker buildx create --name ca-test-builder \
  --driver docker-container \
  --buildkitd-config ./buildkitd.toml
```

Docker's [BuildKit configuration guide](https://docs.docker.com/build/buildkit/configure/) documents copying configured registry certificates into such builders and adjusting their paths. This is a different workflow from manually placing a rootless standalone config file. Also, downloading the BuildKit daemon image itself uses the hosting Docker Engine's trust configuration before the daemon starts.

## Verify through an uncached registry operation

A successful `curl` from your laptop proves only that curl's process trusts the endpoint. A successful daemon health query proves only that the daemon is reachable. Neither demonstrates that BuildKit loaded this registry CA.

Use a disposable test builder and a small build based on an approved internal image reference. Keep the test frontend local or already mirrored so the failing connection is easy to identify. Capture plain progress and daemon logs, then confirm that the registry manifest and required blobs are retrieved successfully.

Avoid relying solely on a fully cached build. Record the exact hostname in the TLS error: it may be a registry mirror, redirect target, or separate authentication service rather than the original registry authority.

| Error after the change | Next check |
| --- | --- |
| Unknown authority for registry | Correct config file, readable CA, presented chain |
| Certificate valid for another name | Registry hostname and certificate subject alternative names |
| Permission denied opening CA file | Daemon user, directory traversal, container mount permissions |
| Unknown authority for token service | Client-side token-provider trust |

BuildKit's configuration documentation specifically notes that `buildctl` can obtain authentication tokens directly and therefore also needs to trust the token provider. Fixing daemon-side registry trust does not automatically repair that separate client TLS connection.

Keep the daemon configuration path, registry authority, and CA fingerprint in your operational record. Those three facts make future certificate rotation and rootless service changes much easier to diagnose.
