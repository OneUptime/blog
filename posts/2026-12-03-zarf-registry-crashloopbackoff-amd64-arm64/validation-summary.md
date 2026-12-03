# Validation Summary: Diagnose Zarf Registry CrashLoopBackOff on Mixed AMD64 and ARM64 Clusters

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Zarf `v1.0.1` (`v1beta1` and legacy `v1alpha1` init packages, Helm values and schema validation, `zarf-injector` `v0.3.0`)
- Kubernetes (`kube-scheduler`, `nodeSelector`, `nodeAffinity`, `podAffinity`, `kubectl`, mixed AMD64/ARM64 clusters)
- OCI Container Images & Distribution Registry (`docker.io/library/registry:3.1.1`, `docker.io/alpine/socat:1.8.0.3`, `ghcr.io/zarf-dev/zarf/agent:v1.0.1`, `ghcr.io/go-gitea/gitea:1.27.3-rootless`, `containerd`/`runc`)
- OneUptime Air-Gapped Installation & Kubernetes Agent

## Sources Consulted
- `https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/packager/deploy.go` - Verified `verifyClusterCompatibility`, `HasImageIndex()`, `values validation failed:` error prefix, silent ignoring of `--values` on `v1alpha1`, and skipping of `zarf-injector`, `zarf-seed-registry`, and `zarf-registry` when an external registry is configured.
- `https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/images/pull.go` - Verified single-platform resolution for tagged image references without an index digest and multi-platform OCI index preservation for digest-pinned (`@sha256:...`) references.
- `https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/cluster/injector.go` and `https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/utils/image.go` - Verified `StartInjection`, `StopInjection`, `getInjectorImageAndNode` node architecture filtering and `spec.nodeName` pinning, loss of node pinning when `--injector-image` is set, and `createPayloadConfigMaps` calling `utils.LoadOCIImage` (`layoutPath.Image(manifest.Digest)`).
- `https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/value/value.go` - Verified `Path.Segments()` uses `strings.Split(s, ".")` without `\.` unescaping.
- `https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/feature/feature.go`, `src/cmd/initialize.go`, `src/cmd/package.go`, `src/cmd/zarf_tools.go`, and `src/cmd/root.go` - Verified `values` and `v1beta1` feature flags default to enabled in `v1.0.1`, `zarf tools download-init` defaults to `--api-version=v1beta1` (`oci://ghcr.io/zarf-dev/packages/v1beta1/init:v1.0.1`), and all CLI flags (`--values`, `--set-values`, `--set-variables`, `--no-color`, `--registry-*`, `--registry-mode`, `--injector-image`, `-a`).
- `https://github.com/zarf-dev/zarf/blob/v1.0.1/packages/init/v1beta1/registry/registry-values.yaml`, `values.schema.json`, `MIGRATION.md`, `agent/agent-values.yaml`, `git-server/git-server-values.yaml`, `injector/amd64.tpl.yaml`, and `template-values.yaml` - Verified default values (`nodeSelector: {}`, `affinity.custom: {}`, `opentelemetry.exporter: none`), schema typing (`additionalProperties: string` for `nodeSelector`), `zarf-injector` `v0.3.0`, and `v1alpha1` variable mappings.
- `https://github.com/zarf-dev/zarf/blob/v1.0.1/packages/init/v1alpha1/zarf-registry/chart/templates/deployment.yaml`, `injector-daemonset.yaml`, `proxy-daemonset.yaml`, and `packages/init/v1alpha1/zarf-agent/chart/templates/deployment.yaml` - Verified `nodeSelector` omission in registry vs empty `{}` rendering in `agent-hook`, `affinity.custom` replacing default `podAffinity`, `OTEL_TRACES_EXPORTER`, pod label `app=docker-registry`, and DaemonSets omitting `nodeSelector`.
- `https://github.com/zarf-dev/zarf/blob/v1.0.1/.github/workflows/release.yml` and `publish-v1beta1-init-package.yml` - Verified GitHub Release tarballs are `v1alpha1` while `v1beta1` init packages are published to `ghcr.io/zarf-dev/packages/v1beta1`.
- `https://docs.zarf.dev/ref/init-package/`, `https://docs.zarf.dev/ref/deploy/`, and `https://docs.zarf.dev/commands/zarf_init/` - Verified official Zarf documentation pages and CLI flag references.
- `https://github.com/zarf-dev/zarf/discussions/3759`, `https://github.com/zarf-dev/zarf/issues/3817`, and `https://github.com/zarf-dev/zarf/pull/4565` - Verified Discussion #3759 title, Issue #3817 remains open, and PR #4565 is merged.
- `https://oneuptime.com/docs/en/installation/air-gapped`, `https://oneuptime.com/docs/en/monitor/kubernetes-agent`, and `https://oneuptime.com/blog/post/2026-11-21-zarf-discover-operator-created-images/view` - Verified all OneUptime docs and internal blog links resolve cleanly and match referenced details.

## Issues Found
- **Reference link title mismatch for GitHub Discussion #3759 (`README.md` line 419):** The reference listed `GitHub Discussion #3759: \`zarf init\` on mixed ARM and AMD cluster`, whereas the actual GitHub Discussion title is `zarf init into existing multi-architecture cluster`. Updated the reference label in `README.md` to match the real title for consistency with the Issue #3817 and PR #4565 reference entries.

## Review Notes
- Independently reproduced all offline CLI commands using the official `zarf` `v1.0.1` binary (`KUBECONFIG=/dev/null`) against both the `v1beta1` OCI init package (`zarf tools download-init -a amd64`) and the GitHub Release `v1alpha1` tarball (`zarf-init-amd64-v1.0.1.tar.zst`).
- Confirmed verbatim match for image lists (both `v1beta1` and `v1alpha1` prefixes), `images/index.json` single-platform manifest digest (`sha256:3d527cee870ddd0fc8a31f99b2fdfb6451801a8dd4f5a92c1ec36dae24c14274`), `yq` ANSI escape parse error without `--no-color`, `--set-values` schema failures for both `kubernetes.io/arch` and `kubernetes\.io/arch`, rendered Deployments with default values, `init-values.yaml`, `affinity.custom`, `agent-values.yaml`, and `v1alpha1` `--set-variables` vs silently ignored `--values`.
- Verified formatting compliance: no em dashes, all fenced code blocks have language tags, valid heading hierarchy, valid Mermaid syntax across all three diagrams, and all 20 external links return HTTP 200.
- Live cluster initialization on a mixed AMD64/ARM64 Kubernetes cluster was not executed; `kubectl` snippets are clearly labeled as representative in the post's verification scope note.
