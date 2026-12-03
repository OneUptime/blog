# Validation Summary: Package a Monitoring Helm Release with Zarf for Disconnected Kubernetes

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Zarf `v1.0.1` (`zarf.dev/v1beta1` package schema, Package Values, JSON Schema validation, `zarf-agent` mutating admission webhook, Helm Go SDK post-renderer, Syft SBOMs)
- Kubernetes (`NetworkPolicy`, namespaces, Secrets, ConfigMaps, `kubectl`)
- Helm (`opentelemetry-collector` chart `0.184.1`, `kube-state-metrics` chart `9.1.1`)
- OpenTelemetry Collector (`otel/opentelemetry-collector-k8s` `0.166.0` / `otelcol-k8s`, `otlp_http`, `k8s_cluster`, `k8s_objects`/`k8sobjects`, `k8s_leader_elector`, `memory_limiter`, `resource`, `batch`, `health_check`)
- kube-state-metrics (`v2.20.0`)
- OneUptime OTLP HTTP ingestion (`/otlp` endpoint and `x-oneuptime-token` header)

## Sources Consulted
- https://docs.zarf.dev/ref/packages/ - Verified Zarf package overview and `v1beta1` documentation structure.
- https://docs.zarf.dev/ref/components/ - Verified `v1beta1` component fields, default required vs `optional: true`, charts, manifests, and images.
- https://docs.zarf.dev/ref/package-values/ - Verified Package Values (`values.files`, `values.schema`), Go template evaluation, missing-key blocking behavior, and `zarf dev generate-schema`.
- https://docs.zarf.dev/ref/init-package/ - Verified `zarf init` v1beta1 defaults, `zarf.dev/agent: ignore` labeling of pre-existing namespaces, `zarf.dev/agent: mutate`, `--take-ownership`, and `--agent-mutation-policy`.
- https://docs.zarf.dev/ref/deploy/ - Verified `zarf package deploy` lifecycle and offline execution flow.
- https://docs.zarf.dev/ref/create/ - Verified `zarf package create` build options.
- https://docs.zarf.dev/commands/zarf_init/ - Verified `zarf init` external registry flags (`--registry-url`, `--registry-push-username`, `--registry-push-password`, `--registry-pull-username`, `--registry-pull-password`, `--confirm`).
- https://docs.zarf.dev/commands/zarf_package_create/ - Verified `zarf package create` flags (`--architecture`, `--output`, `--confirm`, `--signing-key`, `--differential`, `--max-package-size`, `--skip-sbom`).
- https://docs.zarf.dev/commands/zarf_package_deploy/ - Verified `zarf package deploy` flags (`-v`/`--values`, `--set-values`, `--components`, `--verify=always`, `--key`, `--timeout`, `--confirm`, `--take-ownership`).
- https://docs.zarf.dev/commands/zarf_package_inspect/ - Verified `zarf package inspect` subcommands (`images`, `values-files`, `manifests`, `sbom`).
- https://docs.zarf.dev/commands/zarf_dev_find-images/, https://docs.zarf.dev/commands/zarf_dev_lint/, https://docs.zarf.dev/commands/zarf_dev_generate-schema/ - Verified `zarf dev` subcommand flags (`--kube-version`, `--skip-cosign`, `--update`).
- https://raw.githubusercontent.com/zarf-dev/zarf/v1.0.1/src/api/v1beta1/package.go and https://raw.githubusercontent.com/zarf-dev/zarf/v1.0.1/src/api/v1beta1/component.go - Verified `zarf.dev/v1beta1` schema fields (`helmRepository`/`oci`/`git`/`local`, `valuesFiles[].enableTemplating`, `values[].sourcePath`/`targetPath`, `skipWait`, `optional`, `images[].name`/`id`/`source`, manifest-as-Helm-chart behavior).
- https://raw.githubusercontent.com/zarf-dev/zarf/v1.0.1/src/api/v1alpha1/package.go and https://raw.githubusercontent.com/zarf-dev/zarf/v1.0.1/src/api/v1alpha1/component.go - Verified deprecated `v1alpha1` schema comparison (`variables`/`constants`, `templatedValuesFiles`, `required`, `noWait`, flat `localPath`, string `images`).
- https://raw.githubusercontent.com/zarf-dev/zarf/v1.0.1/src/pkg/transform/image.go, https://raw.githubusercontent.com/zarf-dev/zarf/v1.0.1/src/pkg/images/pull.go, https://raw.githubusercontent.com/zarf-dev/zarf/v1.0.1/src/pkg/images/push.go, and https://raw.githubusercontent.com/zarf-dev/zarf/v1.0.1/src/internal/agent/hooks/pods.go - Verified CRC32 tag rewriting (`:tag-zarf-<crc32>`), digest-pinned rewriting (`@sha256:...`), multi-arch OCI index retention (`isIndexSha`), `imagePullSecrets` pod injection, and digest-pinning mismatch behavior.
- https://raw.githubusercontent.com/zarf-dev/zarf/v1.0.1/src/internal/packager/helm/post-render.go, https://raw.githubusercontent.com/zarf-dev/zarf/v1.0.1/src/internal/packager/helm/chart.go, https://raw.githubusercontent.com/zarf-dev/zarf/v1.0.1/src/internal/healthchecks/healthchecks.go, https://raw.githubusercontent.com/zarf-dev/zarf/v1.0.1/src/pkg/cluster/cluster.go, https://raw.githubusercontent.com/zarf-dev/zarf/v1.0.1/src/pkg/cluster/namespace.go, https://raw.githubusercontent.com/zarf-dev/zarf/v1.0.1/src/pkg/packager/filters/deploy.go, https://raw.githubusercontent.com/zarf-dev/zarf/v1.0.1/src/pkg/packager/find_images.go, https://raw.githubusercontent.com/zarf-dev/zarf/v1.0.1/src/cmd/package.go, and https://raw.githubusercontent.com/zarf-dev/zarf/v1.0.1/src/config/config.go - Verified Helm post-render pull-secret provisioning per namespace, `kstatus` readiness checks, 15-minute default timeout, `zarf-init-<arch>-<version>.tar.zst` naming, `--verify` `NoOptDefVal` requiring `=` syntax, `--components` keeping required components mandatory, pre-existing namespace `zarf.dev/agent: ignore` labeling, and `find-images` excluding `helm.sh/hook: test` while scanning `helm.sh/images` annotations.
- https://github.com/open-telemetry/opentelemetry-helm-charts/releases/tag/opentelemetry-collector-0.184.1 and pulled chart `opentelemetry-collector` `0.184.1` - Verified `appVersion: 0.166.0`, empty default `mode` and `image.repository`, `image.digest`, `replicaCount`, `presets.clusterMetrics`, `presets.kubernetesEvents`, and `app.kubernetes.io/name: opentelemetry-collector` pod selector labels matching the `NetworkPolicy`.
- https://github.com/prometheus-community/helm-charts/releases/tag/kube-state-metrics-9.1.1 and pulled chart `kube-state-metrics` `9.1.1` - Verified `appVersion: 2.20.0`, `prometheusScrape`, `image.sha`, and `replicas`.
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector-releases/v0.166.0/distributions/otelcol-k8s/manifest.yaml, https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector-contrib/v0.166.0/receiver/k8sobjectsreceiver/metadata.yaml, and https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector/v0.166.0/exporter/otlphttpexporter/metadata.yaml - Verified every component compiled into `otelcol-k8s` `0.166.0`, canonical `k8s_objects` with `deprecated_type: k8sobjects`, and canonical `otlp_http` with `deprecated_type: otlphttp`.
- https://oneuptime.com/docs (via web search) - Verified self-hosted OneUptime OTLP HTTP base endpoint (`/otlp`) and `x-oneuptime-token` header.

## Issues Found
No technical issues found.

## Review Notes
- Verified all 16 unique URLs in `README.md` return HTTP 200, including the internal OneUptime blog link (`https://oneuptime.com/blog/post/2026-11-21-zarf-discover-operator-created-images/view`, also present in `posts/`).
- Checked all formatting rules: zero em dashes, all fenced code blocks include language tags and close properly, valid heading hierarchy, no `<S>`/`<B>`/`<I>`/`<U>` generics, and valid Mermaid syntax across all three diagrams (`flowchart LR`, `flowchart TD`, and `sequenceDiagram`).
- Independently reproduced the build and inspection workflow locally on macOS `arm64` targeting `linux/amd64` with Zarf `v1.0.1` (`KUBECONFIG=/dev/null`): `zarf dev find-images`, `zarf tools registry digest --platform linux/amd64`, `zarf dev generate-schema --update`, `zarf dev lint` (zero warnings when pinned; exact two warnings when tag-only), `zarf package create --architecture amd64` (69 MB archive with 19.27 MB and 52.81 MB images), `zarf package inspect images/values-files/manifests/sbom` (Syft `schema-16.1.10.json` with 527 and 109 artifacts), and schema validation failure on `--set-values="collector.replicas=three"`.
- Verified the rendered `otel-collector` `ConfigMap` (`relay`), `Deployment`, and `NetworkPolicy` against the `otelcol-k8s` `v0.166.0` distribution manifest and component metadata (`Docker` daemon was not running locally during this verification pass, so `otelcol-k8s validate` was not re-run in a container).
- Live cluster commands (`zarf init`, `kubectl`, `zarf package deploy`) were not executed against a Kubernetes cluster (`KUBECONFIG=/dev/null`); all flags and runtime behaviors were verified against Zarf `v1.0.1` CLI help, official documentation, and pinned `v1.0.1` source code.
