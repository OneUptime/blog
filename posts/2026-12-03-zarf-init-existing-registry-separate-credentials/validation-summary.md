# Validation Summary: Initialize Zarf with an Existing Registry and Separate Pull/Push Credentials

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Zarf (`v1.0.1`, `zarf.dev/v1beta1` init package, ORAS push client, `zarf-agent` mutating admission webhook)
- Kubernetes (`imagePullSecrets`, `kubernetes.io/dockerconfigjson`, kubelet `BasicDockerKeyring` prefix matching)
- Enterprise OCI Registries: Harbor, JFrog Artifactory, Sonatype Nexus Repository, AWS ECR
- Flux (`OCIRepository`, `HelmRepository`) and Argo CD OCI repository Secrets
- OneUptime air-gapped Kubernetes deployment

## Sources Consulted
- `https://raw.githubusercontent.com/zarf-dev/zarf/v1.0.1/src/cmd/initialize.go` - Verified `zarf init` flags, `--registry-mode` CLI-only binding, mutually exclusive internal registry flags (`--registry-secret`, `--registry-port`, `--injector-port`, `--injector-image`), `validateInitFlags()`, `validateExistingState()`, and `getInitPackageURL()` for `v1beta1`.
- `https://raw.githubusercontent.com/zarf-dev/zarf/v1.0.1/src/cmd/viper.go` - Verified Viper `ZARF_` env prefix, `ZARF_CONFIG`, and `init.registry.*` config keys.
- `https://raw.githubusercontent.com/zarf-dev/zarf/v1.0.1/src/cmd/root.go`, `src/cmd/package.go`, and `src/cmd/dev.go` - Verified `newInitCommand` vs `newPackageCommand` registration order, `package mirror-resources` flags (`--images`, `--retries`, `--registry-url`, `--registry-push-*`, `--confirm`), and `v.SetDefault(VInitRegistryPushUser, "zarf-push")` behavior with `zarf dev generate-config`.
- `https://raw.githubusercontent.com/zarf-dev/zarf/v1.0.1/src/pkg/state/state.go` and `src/pkg/cluster/cluster.go` - Verified `zarf/zarf-state` Opaque Secret schema (`state` key JSON), `RegistryInfo.FillInEmptyValues()` push-to-pull fallback for external registries, and `state.Merge()` behavior.
- `https://raw.githubusercontent.com/zarf-dev/zarf/v1.0.1/src/cmd/zarf_tools.go` and `src/pkg/cluster/secrets.go` - Verified `zarf tools get-creds` (`registry`, `registry-readonly`), `zarf tools update-creds registry` (`resolveRegistryUpdate`, `applyState`, `runWithRollback`), `GenerateRegistryPullCreds` `.dockerconfigjson` format, and `UpdateZarfManagedImageSecrets` unchanged-secret skip.
- `https://raw.githubusercontent.com/zarf-dev/zarf/v1.0.1/src/pkg/images/push.go`, `src/pkg/transform/image.go`, and `src/pkg/packager/deploy.go` - Verified ORAS `auth.StaticCredential(registryRef.Host(), ...)`, dual CRC32 + plain tagging, `NoChecksum=true` for `zarf-agent`, and skipping `zarf-injector`/`zarf-seed-registry`/`zarf-registry` when `--registry-url` is provided.
- `https://raw.githubusercontent.com/zarf-dev/zarf/v1.0.1/src/internal/packager/helm/post-render.go` and `src/internal/agent/hooks/{pods,common,flux-ocirepo,flux-helmrepo,argocd-repository}.go` - Verified Helm post-render `private-registry` Secret propagation and `zarf-agent` pull-only credential usage across Pods, Flux, and Argo CD hooks.
- `https://raw.githubusercontent.com/zarf-dev/zarf/v1.0.1/src/cmd/crane.go` and `src/cmd/registry_list.go` - Verified `zarf tools registry ls` rejecting `--insecure` in favor of `--plain-http`/`--insecure-skip-tls-verify`, while Crane-backed `digest` uses `--insecure`.
- `https://raw.githubusercontent.com/zarf-dev/zarf/v1.0.1/packages/init/v1beta1/{zarf.tpl.yaml,template-values.yaml,agent/zarf.tpl.yaml,agent/agent-state-values.yaml}` and `packages/init/v1alpha1/zarf-agent/chart/{values.yaml,templates/deployment.yaml}` - Verified `v1beta1` init images (`registry:3.1.1`, `socat:1.8.0.3`, `agent:v1.0.1`, `gitea:1.27.3-rootless`), optional `git-server`, and `agent-hook` Deployment with `private-registry` pull secret.
- `https://raw.githubusercontent.com/zarf-dev/zarf/v1.0.1/src/config/config.go` and `src/config/lang/english.go` - Verified `ZarfImagePullSecretName` (`private-registry`), init archive naming (`zarf-init-amd64-v1.0.1.tar.zst`), and exact CLI validation error strings.
- `https://docs.zarf.dev/ref/init-package/` - Verified official Zarf `v1.0.1` `init` package documentation.
- Zarf GitHub releases (`v0.51.0`, `v0.52.1`, `v0.57.0`, `v0.84.0`, `v0.87.0`, `v1.0.0`, `v1.0.1`), PRs (`#3559`, `#3943`, `#5230`, `#5398`), and issues (`#3729`, `#3915`, `#5466`) - Verified release dates, PR diffs/commits, and issue timelines.
- `https://raw.githubusercontent.com/kubernetes/kubernetes/master/pkg/credentialprovider/keyring.go` - Verified kubelet `BasicDockerKeyring` reverse-sorted repository-path prefix matching for `.dockerconfigjson` `auths`.
- Official registry documentation for Harbor robot accounts (`repository: pull`/`push`, `artifact: read`, `robot$<project>+<name>`), JFrog Artifactory Docker Permission Targets (`Read`, `Deploy/Cache`, `Delete/Overwrite`), Sonatype Nexus (`Docker Bearer Token Realm`, `nx-repository-view-docker-<repo>-*`), and AWS ECR (IAM push/pull actions, 12-hour `get-login-password` TTL, `CREATE_ON_PUSH` repository creation templates).
- `https://oneuptime.com/docs/en/installation/air-gapped` and referenced OneUptime blog posts (`2026-12-03-package-monitoring-helm-release-with-zarf`, `2026-11-21-zarf-discover-operator-created-images`) - Verified HTTP 200 status, exact post titles, and air-gapped component alignment.

## Issues Found
No technical issues found.

## Review Notes
- Every CLI flag, Viper key, environment variable, validation error string, Secret schema, admission hook behavior, init package image list, and historical release/PR/issue claim matches pinned `zarf-dev/zarf` `v1.0.1` source code and GitHub history verbatim.
- All 13 external and internal Markdown links resolve with HTTP 200; internal OneUptime blog links already use absolute `https://oneuptime.com/blog/post/<slug>/view` URLs matching the live post titles.
- Verified formatting and syntax checks: no em dashes, valid heading hierarchy (H1 -> H2 -> H3), all 18 fenced code blocks properly closed with explicit language tags, no `<S>`/`<B>`/`<I>`/`<U>` generics in code, valid JSON, valid YAML, all 7 Bash snippets pass `bash -n`, `jq` Secret decoding pipeline tested cleanly with `robot$platform+zarf-pull`, CRC32 checksum of `docker.io/library/hello-world` independently verified as `2558488446`, and all 3 Mermaid diagrams pass syntax inspection.
- No edits to `README.md` were required.
