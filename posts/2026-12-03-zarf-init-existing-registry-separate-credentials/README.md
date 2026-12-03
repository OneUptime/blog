# Initialize Zarf with an Existing Registry and Separate Pull/Push Credentials

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Zarf, Container Registry, Air-Gapped, Security

Description: Configure Zarf v1.0.1 init against an existing Harbor, Artifactory, Nexus, or ECR registry with separate push and read-only pull credentials, verified offline.

Running `zarf init` against an enterprise Harbor, Artifactory, Nexus, or AWS ECR registry often fails in one of two ways. Either you pass `--registry-url` with only your push credentials and silently copy write-capable secrets into every Zarf-managed namespace's `private-registry` pull secret, or you try to lock down registry accounts and immediately hit `401 unauthorized` or `403 forbidden` while pushing the `zarf-agent` image or pulling its pod into the `zarf` namespace.

Both outcomes stem from how Zarf splits registry responsibilities between cluster initialization, package deployment, and runtime pod pulls. This guide walks through how **Zarf v1.0.1** ([release notes](https://github.com/zarf-dev/zarf/releases/tag/v1.0.1)) handles external registries in its default `zarf.dev/v1beta1` init package, what broke in older releases such as `v0.52.1`, which exact permissions push and pull accounts need across major registries, and how to verify least-privilege credential separation offline before touching a cluster.

> **Verification scope:** All `zarf v1.0.1` CLI help outputs, flag validation errors, `zarf package inspect` results on `oci://ghcr.io/zarf-dev/packages/v1beta1/init:v1.0.1`, and the local RBAC registry push/pull tests (`registry:3.1.1` behind a project-scoped HTTP Basic Auth proxy using `zarf package mirror-resources` and `zarf tools registry`) were executed locally with `KUBECONFIG=/dev/null`. Cluster-side commands (`zarf init`, `zarf tools get-creds`, `zarf tools update-creds registry`, and `zarf-agent` admission mutation) were not run against a live Kubernetes cluster; their behavior is verified directly against the pinned Zarf `v1.0.1` source code (`src/cmd/initialize.go`, `src/cmd/zarf_tools.go`, `src/pkg/state/state.go`, `src/pkg/cluster/secrets.go`, `src/pkg/images/push.go`, `src/pkg/packager/deploy.go`, `src/internal/packager/helm/post-render.go`, and `src/internal/agent/hooks/`) and official [Zarf documentation](https://docs.zarf.dev/ref/init-package/).

## Why external registry initialization fails or over-privileges clusters

When you initialize a cluster without `--registry-url`, Zarf bootstraps an in-cluster Docker Distribution registry (`registry:3.1.1` in `v1.0.1`) and automatically generates two distinct accounts: `zarf-push` and `zarf-pull`. When you bring an existing external registry via `--registry-url`, Zarf skips the `zarf-injector`, `zarf-seed-registry`, and `zarf-registry` components entirely (`src/pkg/packager/deploy.go`) and relies on credentials you supply.

Three operational traps show up repeatedly during external-registry initialization:

1. **Omitting pull credentials copies push credentials everywhere.** In `src/pkg/state/state.go` (`RegistryInfo.FillInEmptyValues`), if `--registry-pull-username` and `--registry-pull-password` are omitted for an external registry, Zarf copies `PushUsername` and `PushPassword` into `PullUsername` and `PullPassword`. Every workload namespace then receives an `imagePullSecret` capable of overwriting production images.
2. **A write-only push account fails immediately on `HEAD` existence checks.** Zarf's ORAS push client (`src/pkg/images/push.go`) calls `Exists()` (`HEAD` on manifests and blobs) and `GET` on the manifest before tagging. An account granted only `push` without `pull`/`read` fails before uploading a single layer.
3. **Unpaired pull flags pass `zarf init` validation silently.** In `v1.0.1`, `validateInitFlags()` (`src/cmd/initialize.go`) checks that `--registry-push-username` and `--registry-push-password` are both set when `--registry-url` is provided, but it does **not** verify that `--registry-pull-username` and `--registry-pull-password` are provided together. If `$PULL_PASSWORD` expands to an empty string, `FillInEmptyValues()` keeps your pull username and silently substitutes your **push password**, causing `ImagePullBackOff` on `zarf-agent`.

## How Zarf v1.0.1 stores and uses push vs pull credentials

Zarf keeps both credential pairs in one cluster-level state Secret, while propagating only the pull credentials to workload namespaces and in-cluster components.

```mermaid
flowchart TB
    subgraph Operator["Air-Gapped Operations Host"]
        CLI["zarf init and zarf package deploy"]
    end

    subgraph Registry["External Registry (harbor.internal/platform)"]
        PushAPI["OCI Push + Read API (HEAD, GET, POST, PUT, PATCH)"]
        PullAPI["OCI Pull API (HEAD, GET only)"]
    end

    subgraph Cluster["Kubernetes Cluster"]
        subgraph ZarfNS["Namespace: zarf (Restrict RBAC)"]
            StateSecret["Secret: zarf-state (push + pull creds)"]
            ZarfPull["Secret: private-registry (pull creds only)"]
            Agent["Deployment: agent-hook (zarf-agent webhook)"]
        end

        subgraph AppNS["Namespace: monitoring or oneuptime"]
            AppPull["Secret: private-registry (pull creds only)"]
            Pods["Workload Pods and Flux OCIRepository"]
        end

        Kubelet["Node Kubelet"]
    end

    CLI -->|"1. Push images (PushUsername + PushPassword)"| PushAPI
    CLI -->|"2. Save/read RegistryInfo"| StateSecret
    CLI -->|"3. Helm post-render creates dockerconfigjson"| ZarfPull
    CLI -->|"4. Helm post-render creates dockerconfigjson"| AppPull
    Agent -->|"Reads address and pull creds"| StateSecret
    Agent -->|"Injects imagePullSecrets: private-registry"| Pods
    Agent -->|"Flux OCIRepository mediaType check (Pull creds)"| PullAPI
    Kubelet -->|"Reads pull-only .dockerconfigjson"| ZarfPull
    Kubelet -->|"Reads pull-only .dockerconfigjson"| AppPull
    Kubelet -->|"5. Pull images (PullUsername + PullPassword)"| PullAPI
```

Inspecting the `v1.0.1` `v1beta1` init package confirms exactly what gets pushed and pulled when you initialize against an external registry:

```bash
KUBECONFIG=/dev/null zarf package inspect images oci://ghcr.io/zarf-dev/packages/v1beta1/init:v1.0.1 -a amd64
```

```text
- docker.io/library/registry:3.1.1
- docker.io/alpine/socat:1.8.0.3
- ghcr.io/zarf-dev/zarf/agent:v1.0.1
- ghcr.io/go-gitea/gitea:1.27.3-rootless
```

Because `zarf-injector`, `zarf-seed-registry`, and `zarf-registry` are skipped when `--registry-url` is set, the `registry:3.1.1` and `alpine/socat:1.8.0.3` images are never pushed. Unless you also enable `--components=git-server`, the only image pushed during `zarf init` is `ghcr.io/zarf-dev/zarf/agent:v1.0.1`.

Here is the exact authentication sequence across `zarf init` and subsequent `zarf package deploy` runs:

```mermaid
sequenceDiagram
    participant Op as Operator CLI (zarf v1.0.1)
    participant API as Kubernetes API
    participant Reg as External Registry
    participant Agent as zarf-agent Webhook
    participant Kub as Node Kubelet

    Op->>API: Create namespace zarf and Secret zarf/zarf-state (push + pull creds)
    Note over Op: Skips zarf-injector, zarf-seed-registry, zarf-registry
    Op->>Reg: Push ghcr.io/zarf-dev/zarf/agent:v1.0.1 (NoChecksum=true, Push creds)
    Op->>API: Helm post-render creates zarf/private-registry (Pull creds only)
    Op->>API: Install agent-hook Deployment (imagePullSecrets: private-registry)
    Kub->>API: Read zarf/private-registry
    Kub->>Reg: Pull harbor.internal/platform/zarf-dev/zarf/agent:v1.0.1 (Pull creds)

    Note over Op,Kub: Subsequent application deployment (zarf package deploy)
    Op->>API: Read push creds from zarf/zarf-state
    Op->>Reg: Push app images with CRC32 tag and plain tag (Push creds)
    Op->>API: Helm post-render creates app-ns/private-registry (Pull creds only)
    Op->>API: Apply app Pods/Charts
    API->>Agent: MutatingAdmissionWebhook for Pod
    Agent-->>API: Rewrite image host + add imagePullSecrets: private-registry
    Kub->>API: Read app-ns/private-registry
    Kub->>Reg: Pull rewritten image (Pull creds)
```

### Exact Secret structures and RBAC boundaries

Understanding the two Kubernetes Secrets Zarf creates is essential for auditing least privilege:

| Secret | Namespace(s) | Secret Type | Credentials Stored | Consumers |
| --- | --- | --- | --- | --- |
| `zarf-state` | `zarf` only | `Opaque` (key `state`, JSON) | `registryInfo.pushUsername`, `pushPassword`, `pullUsername`, `pullPassword`, `address`, `registryMode: "external"` | `zarf package deploy`, `zarf tools get-creds`, `zarf tools update-creds`, `zarf-agent` |
| `private-registry` | `zarf` and every Zarf-deployed namespace | `kubernetes.io/dockerconfigjson` | **Only** `pullUsername` and `pullPassword`, keyed under `registryInfo.address` | Node kubelets (`imagePullSecrets`), Flux `OCIRepository` / `HelmRepository` `secretRef` |

In `src/pkg/cluster/secrets.go` (`GenerateRegistryPullCreds`), Zarf encodes `PullUsername + ":" + PullPassword` as Base64 and writes it into `.dockerconfigjson` keyed by `registryInfo.Address`:

```json
{
  "auths": {
    "harbor.internal/platform": {
      "auth": "<base64(pullUsername:pullPassword)>"
    }
  }
}
```

Kubernetes kubelet evaluates `auths` entries by longest repository-path prefix match. Keying the entry to `harbor.internal/platform` scopes those pull credentials to images under `harbor.internal/platform/...` rather than sending them to unrelated projects on the same Harbor host.

Note one important RBAC detail confirmed in [zarf-dev/zarf#5466](https://github.com/zarf-dev/zarf/issues/5466): because `zarf package deploy` reads push credentials from `zarf/zarf-state` so deployers do not have to re-enter them, **any principal that can read Secrets in the `zarf` namespace can read the registry push password** (including via `zarf tools get-creds`). Keep RBAC on the `zarf` namespace restricted to cluster/release administrators; application developers and workloads in other namespaces only ever see the read-only `private-registry` Secret.

Inside the cluster, `zarf-agent` itself never uses `PushUsername` or `PushPassword`:

- For Pods (`src/internal/agent/hooks/pods.go`), it rewrites image references to `<registry-url>/...` and sets `imagePullSecrets: [{name: private-registry}]`.
- For Flux `OCIRepository` (`src/internal/agent/hooks/common.go` and `flux-ocirepo.go`), it fetches manifest media types using `zarfState.RegistryInfo.PullUsername` and `PullPassword`, and patches `/spec/secretRef` to `private-registry`.
- For Argo CD OCI repository Secrets (`src/internal/agent/hooks/argocd-repository.go`), it writes `registry.PullUsername` and `registry.PullPassword`.

## What changed since Zarf v0.52.1 and issue #3729

If you ran into external-registry `401 unauthorized` errors on older Zarf releases, check your binary version before assuming your registry ACLs are wrong:

| Zarf Version | Relevant Change | Impact on External Registries |
| --- | --- | --- |
| `v0.51.0` (Apr 2025) | Migrated image push/pull from Crane to ORAS ([PR #3559](https://github.com/zarf-dev/zarf/pull/3559)) | Introduced a regression where passing a `--registry-url` containing a subpath (such as `harbor.internal/platform` or `registry.gitlab.example/group`) passed the full string including path to ORAS `auth.StaticCredential`, causing `401 unauthorized` on push |
| `v0.52.1` (Apr 2025) | [Issue #3729](https://github.com/zarf-dev/zarf/issues/3729) reported `401 unauthorized` pushing to an existing Harbor registry with a robot account (worked in `v0.49.0`) | Issue #3729 was eventually closed as stale in Feb 2026 without logs, but the underlying subpath auth bug was tracked and reproduced in [issue #3915](https://github.com/zarf-dev/zarf/issues/3915) |
| `v0.57.0` (Jun 2025) | Merged [PR #3943](https://github.com/zarf-dev/zarf/pull/3943) (`parseRegistryReference` + `registryRef.Host()`) | Fixed `401 unauthorized` for subpath external registries by scoping ORAS `auth.StaticCredential` to `registryRef.Host()` while preserving the repository subpath in image targets |
| `v0.84.0` / `v0.87.0` (Aug-Oct 2026) | Merged [PR #5230](https://github.com/zarf-dev/zarf/pull/5230) and [PR #5398](https://github.com/zarf-dev/zarf/pull/5398) | Properly handled `nodeport`/`proxy`/`external` mode transitions in `zarf tools update-creds registry` and skipped redundant Secret patches when `.dockerconfigjson` is unchanged |
| `v1.0.0` / `v1.0.1` (Nov 2026) | Stable `zarf.dev/v1beta1` init package, strict re-init validation, rollback-safe `update-creds` | `zarf init` blocks mutating existing registry URLs/creds after first init and requires `zarf tools update-creds registry`, which rolls back Secrets and state on failure |

Upgrading to **Zarf `v1.0.1`** resolves the subpath ORAS authentication bug and gives you rollback-safe credential updates.

## Exact `zarf init` flags and validation rules in v1.0.1

Here are the exact registry flags verified against `zarf init --help` (`v1.0.1`) and `src/cmd/viper.go`:

| CLI Flag | `zarf-config.yaml` Key | Environment Variable | External Registry Behavior |
| --- | --- | --- | --- |
| `--registry-url` | `init.registry.url` | `ZARF_INIT_REGISTRY_URL` | Required. Host or `host/project` **without** `http://` or `https://` scheme. Automatically sets `registryMode: external`. |
| `--registry-mode` | (CLI flag only) | (CLI flag only) | Optional (`external` is inferred from `--registry-url`). Setting `nodeport` or `proxy` with `--registry-url` fails validation. |
| `--registry-push-username` | `init.registry.push_username` | `ZARF_INIT_REGISTRY_PUSH_USERNAME` | Required with `--registry-url`. Must have push **and** read (`HEAD`/`GET`) permissions. |
| `--registry-push-password` | `init.registry.push_password` | `ZARF_INIT_REGISTRY_PUSH_PASSWORD` | Required with `--registry-url`. |
| `--registry-pull-username` | `init.registry.pull_username` | `ZARF_INIT_REGISTRY_PULL_USERNAME` | Optional in CLI validation, **required for least privilege**. If omitted, defaults to `push_username`. |
| `--registry-pull-password` | `init.registry.pull_password` | `ZARF_INIT_REGISTRY_PULL_PASSWORD` | Optional in CLI validation, **required alongside pull username**. If omitted, silently copies `push_password`. |
| `--registry-secret` | `init.registry.secret` | `ZARF_INIT_REGISTRY_SECRET` | Mutually exclusive with `--registry-url` (internal registry only). |

Four internal-registry flags are marked mutually exclusive with `--registry-url` in `src/cmd/initialize.go` (`--registry-secret`, `--registry-port`, `--injector-port`, `--injector-image`). Running `zarf v1.0.1` confirms these validation rules immediately offline:

```bash
export KUBECONFIG=/dev/null

# Missing push credentials
zarf init --registry-url=harbor.internal/platform --confirm
# ERR invalid command flags were provided: the 'registry-push-username' and 'registry-push-password' flags must be provided if the 'registry-url' flag is provided

# Mixing external URL with internal-only flags
zarf init --registry-url=harbor.internal/platform \
  --registry-push-username=u --registry-push-password=p \
  --registry-secret=s --confirm
# ERR if any flags in the group [registry-url registry-secret] are set none of the others can be; [registry-secret registry-url] were all set

# Explicit external mode without URL
zarf init --registry-mode=external --confirm
# ERR invalid command flags were provided: --registry-url is required when --registry-mode=external

# Conflicting mode and URL
zarf init --registry-mode=nodeport --registry-url=harbor.internal/platform \
  --registry-push-username=u --registry-push-password=p --confirm
# ERR invalid command flags were provided: --registry-url cannot be used with --registry-mode=nodeport
```

### Safe initialization without leaking passwords in shell history

Never pass raw passwords on the command line where they appear in `ps` output and shell history. Because Zarf binds `init.registry.*` via Viper with the `ZARF_` prefix (`src/cmd/viper.go`), pass credentials through environment variables or a `chmod 600` config file.

Option 1: Environment variables (good for CI/CD and jump hosts):

```bash
# Single-quote Harbor robot usernames because they contain a literal '$'
export ZARF_INIT_REGISTRY_URL='harbor.internal/platform'
export ZARF_INIT_REGISTRY_PUSH_USERNAME='robot$platform+zarf-push'
export ZARF_INIT_REGISTRY_PUSH_PASSWORD='<from-secrets-manager>'
export ZARF_INIT_REGISTRY_PULL_USERNAME='robot$platform+zarf-pull'
export ZARF_INIT_REGISTRY_PULL_PASSWORD='<from-secrets-manager>'

# Guard against an empty pull password silently falling back to push password
: "${ZARF_INIT_REGISTRY_PUSH_USERNAME:?push username required}"
: "${ZARF_INIT_REGISTRY_PUSH_PASSWORD:?push password required}"
: "${ZARF_INIT_REGISTRY_PULL_USERNAME:?pull username required}"
: "${ZARF_INIT_REGISTRY_PULL_PASSWORD:?pull password required}"

zarf init ./zarf-init-amd64-v1.0.1.tar.zst --registry-mode=external --confirm
```

Option 2: Declarative `zarf-config.yaml` (`chmod 600 zarf-config.yaml`, kept outside Git):

```yaml
init:
  registry:
    url: harbor.internal/platform
    push_username: 'robot$platform+zarf-push'
    push_password: '<push-robot-secret>'
    pull_username: 'robot$platform+zarf-pull'
    pull_password: '<pull-robot-secret>'
```

```bash
ZARF_CONFIG=./zarf-config.yaml zarf init ./zarf-init-amd64-v1.0.1.tar.zst --confirm
```

Remember two subtle behaviors if you also use `zarf dev generate-config`: `generate-config` writes a default `init.registry.push_username: zarf-push` (inherited from `package mirror-resources`), whereas `zarf init` itself has no default push username because `newInitCommand` is registered before `newPackageCommand` (`src/cmd/root.go`). Always replace `zarf-push` explicitly in any generated config file.

## Least-privilege permission matrix by registry

Why can't your push account be write-only? To prove what Zarf `v1.0.1` actually sends over the wire, we ran `zarf package mirror-resources` (which invokes the same `images.Push` ORAS function used by `zarf init` and `zarf package deploy`) against a local `registry:3.1.1` instance behind an HTTP Basic Auth RBAC proxy on `127.0.0.1:19300/platform`.

When we tested a strictly write-only user (`POST`/`PUT`/`PATCH` allowed, `HEAD`/`GET` denied), Zarf `v1.0.1` failed immediately on the existence probe:

```text
ERR failed to push images: failed to push image docker.io/library/hello-world:linux: failed to perform "Exists" on destination: HEAD "http://127.0.0.1:19300/v2/platform/library/hello-world/manifests/sha256:d1a8d0a4eeb63aff09f5f34d4d80505e0ba81905f36158cc3970d8e07179e59e": response status code 403: Forbidden
```

With a push account that had both read and write permissions (`HEAD`, `GET`, `POST`, `PUT`, `PATCH`), the proxy audit log recorded the exact sequence Zarf executed to mirror one image into the `/platform` subpath:

```text
ALLOW 404 user=robot$platform+zarf-push method=HEAD path=/v2/platform/library/hello-world/manifests/sha256:d1a8d0a4...
ALLOW 404 user=robot$platform+zarf-push method=HEAD path=/v2/platform/library/hello-world/blobs/sha256:4f55086f...
ALLOW 404 user=robot$platform+zarf-push method=HEAD path=/v2/platform/library/hello-world/blobs/sha256:e2ac70e7...
ALLOW 202 user=robot$platform+zarf-push method=POST path=/v2/platform/library/hello-world/blobs/uploads/
ALLOW 201 user=robot$platform+zarf-push method=PUT  path=/v2/platform/library/hello-world/blobs/uploads/...&digest=sha256:4f55...
ALLOW 201 user=robot$platform+zarf-push method=PUT  path=/v2/platform/library/hello-world/manifests/sha256:d1a8d0a4...
ALLOW 200 user=robot$platform+zarf-push method=GET  path=/v2/platform/library/hello-world/manifests/sha256:d1a8d0a4...
ALLOW 201 user=robot$platform+zarf-push method=PUT  path=/v2/platform/library/hello-world/manifests/linux-zarf-2558488446
ALLOW 200 user=robot$platform+zarf-push method=HEAD path=/v2/platform/library/hello-world/manifests/sha256:d1a8d0a4...
ALLOW 200 user=robot$platform+zarf-push method=GET  path=/v2/platform/library/hello-world/manifests/sha256:d1a8d0a4...
ALLOW 201 user=robot$platform+zarf-push method=PUT  path=/v2/platform/library/hello-world/manifests/linux
```

Notice that Zarf sends `HEAD`, `POST`, `PUT`, and `GET` to push both the CRC32-hashed tag (`linux-zarf-2558488446`) and the plain tag (`linux`). Use the matrix below to configure minimal accounts on each enterprise registry:

| Registry | `--registry-url` Format | Push Account Scope (`--registry-push-*`) | Pull Account Scope (`--registry-pull-*`) | Key Operational Caveats |
| --- | --- | --- | --- | --- |
| **Harbor** | `harbor.internal/<project>` | Project robot account (`robot$<project>+zarf-push`) with `repository: pull` + `repository: push` | Project robot account (`robot$<project>+zarf-pull`) with `repository: pull` (add `artifact: read` if using Flux `OCIRepository` inspection) | Always single-quote `robot$...` in shells so `$<project>` is not expanded. Create the target Harbor project before `zarf init`. |
| **JFrog Artifactory** | `artifactory.internal/<docker-repo>` or `<docker-repo>.artifactory.internal` | Permission Target on the Docker local repo with **Read**, **Deploy/Cache**, and **Delete/Overwrite** (needed when re-pushing mutable non-checksum tags) | Permission Target on the Docker repo with **Read** only | Ensure the Artifactory virtual/local Docker repository layout matches your `--registry-url` (repository path vs subdomain routing). |
| **Sonatype Nexus** | `nexus.internal:<docker-port>` | Role with `nx-repository-view-docker-<repo>-browse`, `-read`, `-add`, `-edit` | Role with `nx-repository-view-docker-<repo>-browse`, `-read` | Enable the **Docker Bearer Token Realm** under Security -> Realms, or OCI clients fail authentication with `401`. |
| **AWS ECR** | `<account>.dkr.ecr.<region>.amazonaws.com` | IAM principal with `ecr:GetAuthorizationToken` (`Resource: "*"`), plus repository-scoped `ecr:BatchCheckLayerAvailability`, `ecr:BatchGetImage`, `ecr:InitiateLayerUpload`, `ecr:UploadLayerPart`, `ecr:CompleteLayerUpload`, `ecr:PutImage` | IAM principal with `ecr:GetAuthorizationToken` (`Resource: "*"`), plus repository-scoped `ecr:BatchCheckLayerAvailability`, `ecr:GetDownloadUrlForLayer`, `ecr:BatchGetImage` | **12-hour token TTL:** `aws ecr get-login-password` tokens expire after 12 hours, and ECR requires pre-creating repositories (or configuring ECR repository creation templates with `CREATE_ON_PUSH`). Automate refreshes via `zarf tools update-creds registry` on a schedule under 12 hours, or pair EKS node IAM / kubelet credential providers for pulls. |

## Verify credential separation offline before `zarf init`

Before running `zarf init` on a production cluster, verify four properties from your operations host using an isolated `DOCKER_CONFIG` directory (so you do not overwrite `~/.docker/config.json`):

1. Push credentials can push a small test image into your exact `--registry-url` subpath.
2. Pull credentials can list tags and resolve digests for both the plain tag and the CRC32-hashed tag.
3. Pull credentials are **rejected** (`401` or `403`) when attempting an OCI blob upload (`POST /v2/.../blobs/uploads/`).
4. Push credentials are **rejected** outside the intended project subpath (if your registry supports project scoping).

Using a minimal `v1beta1` package (`zarf-package-cred-check-amd64-1.0.0.tar.zst` containing `docker.io/library/hello-world:linux`), here is the pre-flight verification sequence for an HTTPS registry with a trusted CA (for an HTTP-only local lab registry, add `--plain-http` to `zarf tools registry ls` and `--insecure` to `zarf tools registry digest`):

```bash
export KUBECONFIG=/dev/null

# 1. Confirm push account succeeds on the exact registry subpath
zarf package mirror-resources ./zarf-package-cred-check-amd64-1.0.0.tar.zst \
  --images \
  --registry-url 'harbor.internal/platform' \
  --registry-push-username 'robot$platform+zarf-push' \
  --registry-push-password "${PUSH_PASS}" \
  --retries 1 --confirm

# 2. Confirm pull-only account CANNOT push (must fail with 401/403)
zarf package mirror-resources ./zarf-package-cred-check-amd64-1.0.0.tar.zst \
  --images \
  --registry-url 'harbor.internal/platform' \
  --registry-push-username 'robot$platform+zarf-pull' \
  --registry-push-password "${PULL_PASS}" \
  --retries 1 --confirm

# 3. Confirm pull-only account CAN list tags and read manifests
export DOCKER_CONFIG=/tmp/zarf-pull-check
mkdir -p "${DOCKER_CONFIG}"
zarf tools registry login harbor.internal \
  -u 'robot$platform+zarf-pull' -p "${PULL_PASS}"

zarf tools registry ls harbor.internal/platform/library/hello-world
zarf tools registry digest harbor.internal/platform/library/hello-world:linux

# 4. Direct OCI negative check (for HTTP Basic Auth registries/proxies; Bearer-token
# registries like Harbor, Nexus, and ECR return 401 to direct Basic requests regardless
# of role, so rely on Step 2 above as the authoritative negative push test there)
curl -sS -o /dev/null -w "HTTP %{http_code}\n" -X POST \
  -u "robot\$platform+zarf-pull:${PULL_PASS}" \
  https://harbor.internal/v2/platform/library/hello-world/blobs/uploads/
```

Expected output from our local `zarf v1.0.1` run (against `127.0.0.1:19300/platform`):

```text
# Step 1 (push account)
INF mirroring images images=1
INF pushing image name=docker.io/library/hello-world:linux count=1/1
INF done pushing images count=1 duration=34s

# Step 2 (pull-only account used for push)
ERR failed to push images: failed to push image docker.io/library/hello-world:linux: failed to perform "Tag" on destination: PUT "http://127.0.0.1:19300/v2/platform/library/hello-world/manifests/linux-zarf-2558488446": response status code 403: denied: requested access to the resource is denied

# Step 3 (pull-only read checks)
linux
linux-zarf-2558488446
sha256:d1a8d0a4eeb63aff09f5f34d4d80505e0ba81905f36158cc3970d8e07179e59e

# Step 4 (negative write check)
HTTP 403
```

Watch one CLI detail when testing HTTP-only lab registries: in `zarf v1.0.1`, `zarf tools registry ls` rejects `--insecure` and expects `--plain-http` (or `--insecure-skip-tls-verify`), while Crane-backed `zarf tools registry digest` uses `--insecure`. For standard HTTPS registries with a CA trusted by your host, neither flag is needed.

## Post-init verification and credential rotation

Once `zarf init` finishes on your cluster, verify that the two accounts did not collapse into one and that `private-registry` holds only the pull identity:

```bash
# Confirm both registry and registry-readonly show distinct usernames
zarf tools get-creds

# Decode the pull secret in the zarf namespace and verify only the pull user is present
kubectl -n zarf get secret private-registry \
  -o jsonpath='{.data.\.dockerconfigjson}' \
  | base64 -d \
  | jq -r '.auths | to_entries[] | "\(.key) -> \(.value.auth | @base64d | split(":")[0])"'
```

Expected decoded identity output:

```text
harbor.internal/platform -> robot$platform+zarf-pull
```

### Rotating credentials or migrating registries after init

In Zarf `v1.0.1`, re-running `zarf init` with a different `--registry-url`, username, or password is rejected by `validateExistingState()` (`src/cmd/initialize.go`):

```text
cannot change registry information after initial init, to update run `zarf tools update-creds registry`
```

Use this lifecycle decision flow when managing an already-initialized cluster:

```mermaid
flowchart TD
    Start["Cluster registry credential change needed"] --> Q1{"Has zarf init already run on this cluster?"}
    Q1 -->|"No (fresh cluster)"| Init["Run zarf init with --registry-url, push creds, and pull creds"]
    Q1 -->|"Yes (existing zarf-state)"| Q2{"Rotating passwords or switching registry URL?"}
    Q2 -->|"Rotate push or pull creds on same external registry"| Rotate["Run zarf tools update-creds registry (pass only rotated flags)"]
    Q2 -->|"Switch from internal registry to external registry"| Switch["Run zarf tools update-creds registry with --registry-url, push, and pull creds"]
    Rotate --> Propagate["Zarf patches private-registry Secrets across namespaces, then saves zarf-state"]
    Switch --> Check{"Are pull flags paired?"}
    Check -->|"Only one pull flag set"| Err["Fails fast: pull username and password must be provided together"]
    Check -->|"Both set (or both omitted)"| Propagate
    Propagate --> Rollback{"Any API write failed?"}
    Rollback -->|"Yes"| Undo["Automatic rollback restores previous private-registry Secrets and zarf-state"]
    Rollback -->|"No"| Done["Rotation complete"]
```

To rotate only the pull password without touching the push account (for example, on a quarterly robot token rotation), run:

```bash
zarf tools update-creds registry \
  --registry-pull-password "${NEW_PULL_PASS}" \
  --confirm
```

As verified in `src/cmd/zarf_tools.go` (`updateRegistryCredsOptions.applyState`) and `src/pkg/state/state.go` (`Merge`), `zarf tools update-creds registry`:

- Preserves any external registry credential fields you omit (it does **not** overwrite `PullUsername`/`PullPassword` with push credentials when rotating on an existing external registry).
- Reconciles `private-registry` Secrets across all Zarf-managed namespaces (`UpdateZarfManagedImageSecrets`), skipping API writes for namespaces whose `.dockerconfigjson` bytes already match.
- Persists `zarf/zarf-state` last, and automatically rolls back the Secrets and state if saving fails.
- Enforces paired `--registry-pull-username` and `--registry-pull-password` when migrating from an internal registry to an external registry.

## Applying this pattern to air-gapped observability and OneUptime

Air-gapped observability platforms amplify the blast radius of over-privileged registry credentials because they run across many namespaces and pull dozens of images. In an [air-gapped OneUptime Kubernetes installation](https://oneuptime.com/docs/en/installation/air-gapped), a single cluster runs OneUptime's core web, API, and ingest services alongside PostgreSQL, ClickHouse, Valkey, internal synthetic probes, and telemetry collectors such as OpenTelemetry Collector.

When you deliver those components with Zarf - for example, bundling Helm charts as shown in [Package a Monitoring Helm Release with Zarf for Disconnected Kubernetes](https://oneuptime.com/blog/post/2026-12-03-package-monitoring-helm-release-with-zarf/view) and auditing dynamic operator images as covered in [Find Operator-Created Images Missing from Zarf Helm Discovery](https://oneuptime.com/blog/post/2026-11-21-zarf-discover-operator-created-images/view) - initializing Zarf with split external registry accounts gives you a clean trust boundary:

- **Release pipeline / jump host:** Uses the scoped push identity (stored only in `zarf/zarf-state`, locked behind cluster-admin RBAC) to mirror OneUptime and monitoring Zarf packages into `harbor.internal/observability`.
- **Runtime namespaces (`oneuptime`, `monitoring`):** Receive only `private-registry` Secrets containing the read-only pull robot account. Even if an exposed ingest endpoint or probe pod is compromised, its namespace pull secret cannot overwrite images in your internal registry.

Because `zarf-agent` automatically injects `imagePullSecrets: [{name: private-registry}]` and rewrites image hosts on every Pod created in Zarf-deployed namespaces, you also avoid manually keeping `imagePullSecrets` and per-chart registry overrides synchronized across OneUptime's database components (PostgreSQL, ClickHouse, Valkey), optional operator subcharts (CloudNativePG, Altinity ClickHouse Operator, KEDA), and companion OpenTelemetry Collector releases on every upgrade.
