# How to Diagnose BuildKit Registry Login Failures at a Separate OAuth Token Endpoint

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: BuildKit, Docker, Authentication, Troubleshooting

Description: Trace BuildKit token-fetch failures to the correct client process and authorization hostname, including the registry-keyed TLS configuration used by buildctl.

---

A BuildKit pull fails with `failed to fetch oauth token`, even though the internal registry's certificate is trusted and `docker login` succeeds elsewhere. The failure may be at a separate authorization hostname, reached by a different process from the one pulling image layers.

For this guide, implementation-specific examples use **BuildKit/buildctl v0.26.2**. Verify your client's version before applying its TLS flags. Buildx has a different client configuration path; do not assume every buildctl flag exists there.

## Draw the actual authentication path

A registry can challenge an unauthenticated request with a token-service URL. The client obtains a bearer token there and uses it to retry the registry operation. Docker documents the exchange in [registry authentication](https://docs.docker.com/reference/api/registry/auth/).

In BuildKit's session-based authentication, the client-side auth provider can fetch the token. The daemon's ability to reach the registry does not prove that the CI process running buildctl can reach the authorization service.

```mermaid
sequenceDiagram
    participant D as BuildKit daemon
    participant R as Registry
    participant C as buildctl auth provider
    participant A as Authorization service
    D->>R: Request image manifest
    R-->>D: Bearer challenge with realm
    D->>C: Request token through session
    C->>A: Token request with service and scope
    A-->>C: Token or TLS/authentication error
    C-->>D: Token or error
```

The [v0.26.2 auth-provider implementation](https://github.com/moby/buildkit/blob/v0.26.2/session/auth/authprovider/authprovider.go) makes this separation concrete: `FetchToken` reads registry credentials and sends the token request through the client-side HTTP implementation.

## Capture the advertised authorization endpoint

From an approved diagnostic environment, request a known test image manifest without credentials:

```bash
curl --silent --show-error --connect-timeout 5 --max-time 15 \
  --cacert /protected/registry-root.pem \
  --dump-header - --output /dev/null \
  https://registry.example.internal/v2/team/application/manifests/test
```

An initial 401 can be the expected challenge. Look for a header like:

```text
WWW-Authenticate: Bearer realm="https://auth.example.internal/token",service="registry.example.internal",scope="repository:team/application:pull"
```

`realm` is the authorization URL. `service` is the requested token audience, and `scope` identifies repository access. Preserve those exact values when comparing registry and identity-service configuration.

Check the real error's hostname and phase. A DNS failure for `auth.example.internal`, a TLS failure there, and a rejected username are different problems. An HTML proxy login page is not a registry token response.

## Check the build client's environment

Run connectivity and certificate diagnostics from the same CI container, user, and network path as buildctl. A successful request from the builder host or your laptop is only a comparison point.

Verify that the client can resolve and reach the advertised HTTPS realm. Check its proxy configuration, `NO_PROXY` rules, firewall policy, and trust store. In an isolated environment, the registry's advertised realm must itself be reachable; mirroring registry blobs does not automatically mirror its identity service.

Also verify which Docker configuration directory the client reads and whether its configured credential helper is installed and executable in that environment. Buildctl loads Docker's client credential configuration, as shown in its [build command source](https://github.com/moby/buildkit/blob/v0.26.2/cmd/buildctl/build.go). A login performed as another user or in another CI step's filesystem may not supply usable credentials here.

Do not print `config.json`, tokens, or passwords into job logs to prove that credentials exist.

## Configure token-request trust in buildctl

For v0.26.2, `buildctl build` supports `--registry-auth-tlscontext`. This example assumes a test Dockerfile already pulls from the stated registry and that the daemon's own registry trust is configured separately:

```bash
: "${BUILDKIT_HOST:?Set the address of the intended BuildKit daemon}"

buildctl --addr "$BUILDKIT_HOST" build \
  --frontend dockerfile.v0 \
  --local context=. \
  --local dockerfile=. \
  --registry-auth-tlscontext \
    host=registry.example.internal,ca=/protected/auth-root.pem \
  --progress=plain \
  --output type=oci,dest=auth-smoke.oci.tar
```

The `ca` file is read by the **client process**, so it must exist in the buildctl container or host. Include the approved CA chain needed for the token service and any relevant TLS redirects.

A subtle detail matters here: the v0.26.2 auth provider selects this TLS configuration by the registry request's `Host`, even when the HTTP token URL uses a different realm hostname. Use the registry authority, including a non-default port when present, as the `host=` key. The [TLS-context parser](https://github.com/moby/buildkit/blob/v0.26.2/cmd/buildctl/build/registryauthtlscontext.go) stores that key literally; it does not normalize a URL into a hostname.

The global `buildctl --tlscacert` option secures the connection to `buildkitd`. It is not this registry-authentication CA option. The [buildctl reference](https://github.com/moby/buildkit/blob/v0.26.2/docs/reference/buildctl.md) lists both scopes.

## Verify the full operation

Keep certificate verification enabled and repeat the exact failed pull or push with a controlled uncached artifact. If token retrieval succeeds but the registry denies access, inspect repository scope and authorization policy. A successful login does not grant every action.

Capture the client version, daemon version, registry authority, realm hostname, and failing operation without secret values. That record distinguishes an identity-policy problem from a client networking or trust problem, and prevents repeated daemon-side certificate changes from masking the actual cause.
