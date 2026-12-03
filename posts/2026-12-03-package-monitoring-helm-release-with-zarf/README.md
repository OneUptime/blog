# Package a Monitoring Helm Release with Zarf for Disconnected Kubernetes

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Helm, Air-Gapped, Monitoring, OpenTelemetry

Description: Bundle OpenTelemetry Collector and kube-state-metrics Helm charts, manifests, and digest-pinned images into a single Zarf v1beta1 package for disconnected Kubernetes clusters.

Shipping a monitoring Helm release into an air-gapped Kubernetes cluster with ad-hoc scripts almost always fails mid-rollout. You pull the chart tarball, mirror the obvious container images into an internal registry, and run `helm install`. Then a pod stalls in `ImagePullBackOff` because one subchart reads `image.registry` while another reads `global.imageRegistry`, an image pull secret is missing in the `monitoring` namespace, or a second disconnected site needs a different OTLP destination and forces you to rebuild another custom bundle.

[Zarf](https://docs.zarf.dev/ref/packages/) eliminates that fragile glue code. On a connected build host, you declare your Helm charts, Kubernetes manifests, deploy-time value defaults, and container images in a single `zarf.yaml` file. Zarf compiles everything into one compressed `.tar.zst` archive (along with per-image SBOMs). On the disconnected cluster, `zarf package deploy` pushes the bundled images into the cluster's Zarf-managed or external private registry, renders site-specific values, installs the Helm releases, and relies on the `zarf-agent` mutating admission webhook to rewrite pod image paths transparently.

This walkthrough uses **Zarf v1.0.1** ([release notes](https://github.com/zarf-dev/zarf/releases/tag/v1.0.1)) and its current **`zarf.dev/v1beta1`** package schema to package a concrete Kubernetes monitoring stack:

- **Required component (`otel-collector`)**: [opentelemetry-collector Helm chart `0.184.1`](https://github.com/open-telemetry/opentelemetry-helm-charts/releases/tag/opentelemetry-collector-0.184.1) running `otel/opentelemetry-collector-k8s` `0.166.0` (collecting OTLP telemetry, Kubernetes cluster metrics, and cluster events, and exporting to an internal OneUptime OTLP endpoint), paired with a templated `NetworkPolicy` manifest.
- **Optional component (`kube-state-metrics`)**: [kube-state-metrics Helm chart `9.1.1`](https://github.com/prometheus-community/helm-charts/releases/tag/kube-state-metrics-9.1.1) running `kube-state-metrics` `v2.20.0`, which disconnected operators can opt into or skip at deploy time.

> **Verification scope:** All build-side commands shown here (`zarf dev find-images`, `zarf dev generate-schema`, `zarf dev lint`, `zarf tools registry digest`, `zarf package create`, and `zarf package inspect`) were executed locally with Zarf `v1.0.1` on macOS (`darwin/arm64`) targeting `linux/amd64`, and the rendered Collector `ConfigMap` was validated with `otel/opentelemetry-collector-k8s` `0.166.0` (`otelcol-k8s validate`). Cluster-side commands (`zarf init` and `zarf package deploy`) were not run against a live disconnected Kubernetes cluster in this session; their flags and behavior are verified directly against Zarf `v1.0.1` CLI help, official reference docs, and `v1.0.1` source code.

## Why manual air-gapped Helm packaging breaks

Manual offline Helm workflows fail because Helm charts assume an internet-connected control plane and consistent registry overrides across every dependency. Monitoring stacks amplify that problem: they combine multiple upstream registries (`docker.io`, `registry.k8s.io`, `quay.io`), RBAC and network policies that vary by site, and telemetry destinations that cannot be hardcoded at build time.

| Operational concern | Manual scripts (`helm pull` + `crane`/`docker save`) | Zarf `v1beta1` package |
| --- | --- | --- |
| Registry URL rewriting | Must patch every chart and subchart's bespoke registry keys | `zarf-agent` mutating webhook rewrites Pod image paths automatically |
| Image pull secrets | Must create and wire `imagePullSecrets` per chart and namespace | Zarf's Helm post-render hook provisions the registry pull secret in each namespace and `zarf-agent` injects `imagePullSecrets` into Pods automatically |
| Per-site configuration | Separate values overrides or rebuilt bundles per site | Single `.tar.zst` archive parameterized with Package Values (`-v` / `--set-values`) and JSON Schema validation |
| Optional monitoring add-ons | Multiple release scripts or manual `helm` invocations | Single archive with `optional: true` components selected via `--components` |
| Supply chain inventory | Separate SBOM and checksum scripts | Built-in Syft JSON SBOMs, archive checksums, and optional Cosign signing |

Here is how the connected build phase and the disconnected deployment phase connect across the air gap:

```mermaid
flowchart LR
    subgraph Build["Connected Build Host"]
        A["zarf.yaml, values, and manifests"] --> B["zarf dev find-images and lint"]
        B --> C["zarf package create -a amd64"]
        C --> D["zarf-package-monitoring-stack-amd64-1.0.0.tar.zst"]
    end

    D -->|"Verified offline transfer"| E["Disconnected Operations Host"]
    E --> F["zarf package deploy -v site-b-values.yaml"]

    subgraph AirGap["Disconnected Kubernetes Cluster"]
        G["Zarf Registry (internal or external)"] --> J["otel-collector and kube-state-metrics Pods"]
        H["Helm Go SDK install or upgrade"] --> I["zarf-agent mutating webhook"]
        I -.->|"Rewrites image refs"| J
    end

    F --> G
    F --> H
    J -->|"OTLP HTTP with internal CA"| K["Self-hosted OneUptime"]
```

## Understand Zarf v1beta1 before writing zarf.yaml

Zarf `v1.0.0` deprecated the legacy `v1alpha1` package schema and made `zarf.dev/v1beta1` the standard schema (and the default for `zarf init`). Many older tutorials still show `v1alpha1` fields that fail validation or behave differently on Zarf `v1.0.x`.

| Concept | Legacy `v1alpha1` (deprecated) | Current `v1beta1` (Zarf `v1.0.1`) |
| --- | --- | --- |
| API version | Omitted or `zarf.dev/v1alpha1` | Explicit `apiVersion: zarf.dev/v1beta1` |
| Chart sources | Flat `url` / `localPath` / `version` fields | Structured `helmRepository`, `oci`, `git`, or `local` blocks |
| Container images | List of strings (`- repo:tag`) | List of objects (`- name: repo:tag`, optional `id` and `source`) |
| Deploy-time config | `variables` / `constants` with `###ZARF_VAR_*###` | Package Values (`values.files`, `values.schema`) with Go templates (`{{ .Values.* }}`) and chart `values` mappings |
| Templated Helm values | Separate `templatedValuesFiles` key | `valuesFiles` entries with `enableTemplating: true` |
| Component selection | `required: true` to mark mandatory components | Required by default; set `optional: true` to make a component opt-in |
| Skip readiness wait | `noWait: true` | `skipWait: true` |

See the official [Zarf Components reference](https://docs.zarf.dev/ref/components/) and [Package Values reference](https://docs.zarf.dev/ref/package-values/) for the complete `v1beta1` field specification.

## Lay out the monitoring package directory

Create a dedicated workspace directory on your connected build machine. Keeping defaults, Helm values, manifests, and the generated JSON schema in separate files keeps `zarf.yaml` readable and makes diffs reviewable during upgrades.

```text
monitoring-pkg/
├── zarf.yaml
├── package-values.yaml
├── values-schema.json
├── values/
│   ├── otel-collector-values.yaml
│   └── kube-state-metrics-values.yaml
└── manifests/
    └── monitoring-network-policy.yaml
```

### 1. Define deploy-time Package Values

Save defaults in `package-values.yaml`. Every key referenced in a template or chart value mapping must exist either here or in a deploy-time values file, or Zarf blocks deployment. Keep secrets out of this file: reference the Kubernetes Secret and ConfigMap names that cluster operators provision out of band instead of baking API tokens or private keys into the Zarf archive.

```yaml
# package-values.yaml
cluster:
  name: airgap-prod-01
collector:
  replicas: 2
export:
  otlpEndpoint: https://oneuptime.internal.example/otlp
  caConfigMap: oneuptime-ca
  authSecret: oneuptime-ingestion
network:
  egressCIDR: 10.20.0.0/16
  apiServerCIDR: 10.96.0.1/32
  apiServerPort: 443
kubeStateMetrics:
  replicas: 1
```

### 2. Write the Helm chart values and NetworkPolicy manifest

Create `values/otel-collector-values.yaml`. Notice two important details:

1. In `opentelemetry-collector` chart `0.184.1`, `image.repository` and `mode` default to empty strings and must be explicitly set. We use `otel/opentelemetry-collector-k8s` (`otelcol-k8s`), which compiles the Kubernetes receivers (`k8s_cluster`, `k8s_objects`, also accepted under its legacy alias `k8sobjects` emitted by the chart's `kubernetesEvents` preset), `prometheus` receiver, `memory_limiter` / `batch` / `resource` processors, `health_check` extension, and `otlp_http` exporter (in Collector `v0.166.0`, `otlp_http` is the canonical component type replacing deprecated `otlphttp`).
2. Because this file will be marked `enableTemplating: true` in `zarf.yaml`, Zarf evaluates Go templates (`{{ .Values.* }}`) at deploy time without colliding with the Collector's own `${env:...}` runtime environment variable syntax.

```yaml
# values/otel-collector-values.yaml
mode: deployment
fullnameOverride: otel-collector

image:
  repository: otel/opentelemetry-collector-k8s
  tag: "0.166.0"

command:
  name: otelcol-k8s

serviceAccount:
  create: true
  automountServiceAccountToken: true

presets:
  clusterMetrics:
    enabled: true
  kubernetesEvents:
    enabled: true

resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    memory: 512Mi

extraEnvs:
  - name: ONEUPTIME_INGESTION_KEY
    valueFrom:
      secretKeyRef:
        name: {{ .Values.export.authSecret | quote }}
        key: token

extraVolumes:
  - name: export-ca
    configMap:
      name: {{ .Values.export.caConfigMap | quote }}

extraVolumeMounts:
  - name: export-ca
    mountPath: /etc/otel/export-ca
    readOnly: true

ports:
  jaeger-compact:
    enabled: false
  jaeger-thrift:
    enabled: false
  jaeger-grpc:
    enabled: false
  zipkin:
    enabled: false

config:
  receivers:
    jaeger: null
    zipkin: null
    otlp:
      protocols:
        grpc:
          endpoint: ${env:MY_POD_IP}:4317
        http:
          endpoint: ${env:MY_POD_IP}:4318
  processors:
    memory_limiter:
      check_interval: 1s
      limit_mib: 400
      spike_limit_mib: 100
      limit_percentage: null
      spike_limit_percentage: null
    resource/cluster:
      attributes:
        - key: k8s.cluster.name
          value: {{ .Values.cluster.name | quote }}
          action: upsert
    batch:
      send_batch_size: 256
      send_batch_max_size: 512
  exporters:
    debug: null
    otlp_http/oneuptime:
      endpoint: {{ .Values.export.otlpEndpoint | quote }}
      headers:
        x-oneuptime-token: ${env:ONEUPTIME_INGESTION_KEY}
      tls:
        ca_file: /etc/otel/export-ca/ca.pem
  extensions:
    health_check:
      endpoint: ${env:MY_POD_IP}:13133
  service:
    extensions: [health_check]
    pipelines:
      logs:
        receivers: [otlp]
        processors: [memory_limiter, resource/cluster, batch]
        exporters: [otlp_http/oneuptime]
      metrics:
        receivers: [otlp, prometheus]
        processors: [memory_limiter, resource/cluster, batch]
        exporters: [otlp_http/oneuptime]
      traces:
        receivers: [otlp]
        processors: [memory_limiter, resource/cluster, batch]
        exporters: [otlp_http/oneuptime]
```

Next, create `values/kube-state-metrics-values.yaml` for the optional exporter component:

```yaml
# values/kube-state-metrics-values.yaml
prometheusScrape: true
resources:
  requests:
    cpu: 50m
    memory: 64Mi
  limits:
    memory: 256Mi
```

Finally, create `manifests/monitoring-network-policy.yaml`. Including a raw Kubernetes manifest alongside the Helm chart lets you package site-specific guardrails (here allowing OTLP ingress on `4317`/`4318`, DNS, Kubernetes API server access for `clusterMetrics` and `kubernetesEvents`, and HTTPS egress to the internal observability subnet) in the same atomic deployment. Note that Zarf internally wraps each `manifests` entry into a dynamically generated Helm release, and if your CNI evaluates egress `ipBlock` rules after Service DNAT, override `network.apiServerCIDR` and `network.apiServerPort` in your site values file to match your control-plane node CIDR and port (such as `6443`).

```yaml
# manifests/monitoring-network-policy.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: otel-collector-egress
  namespace: monitoring
  labels:
    app.kubernetes.io/part-of: monitoring-stack
    monitoring.internal/cluster: {{ .Values.cluster.name | quote }}
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: opentelemetry-collector
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - ports:
        - protocol: TCP
          port: 4317
        - protocol: TCP
          port: 4318
  egress:
    - ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
    - to:
        - ipBlock:
            cidr: {{ .Values.network.apiServerCIDR | quote }}
      ports:
        - protocol: TCP
          port: {{ .Values.network.apiServerPort }}
    - to:
        - ipBlock:
            cidr: {{ .Values.network.egressCIDR | quote }}
      ports:
        - protocol: TCP
          port: 443
```

### 3. Write the initial zarf.yaml (before image discovery)

Start with both components defined and omit `images` for a moment so Zarf can discover them from the rendered charts:

```yaml
# zarf.yaml
apiVersion: zarf.dev/v1beta1
kind: ZarfPackageConfig
metadata:
  name: monitoring-stack
  description: Air-gapped Kubernetes monitoring stack with OpenTelemetry Collector and optional kube-state-metrics
  version: 1.0.0

values:
  files:
    - package-values.yaml

components:
  - name: otel-collector
    description: OpenTelemetry Collector gateway and cluster metrics collector
    charts:
      - name: otel-collector
        releaseName: otel-collector
        namespace: monitoring
        helmRepository:
          url: https://open-telemetry.github.io/opentelemetry-helm-charts
          name: opentelemetry-collector
          version: 0.184.1
        valuesFiles:
          - path: values/otel-collector-values.yaml
            enableTemplating: true
        values:
          - sourcePath: ".collector.replicas"
            targetPath: ".replicaCount"
    manifests:
      - name: monitoring-network-policy
        namespace: monitoring
        enableTemplating: true
        files:
          - manifests/monitoring-network-policy.yaml

  - name: kube-state-metrics
    description: Optional Kubernetes object state metrics exporter
    optional: true
    charts:
      - name: kube-state-metrics
        releaseName: kube-state-metrics
        namespace: monitoring
        helmRepository:
          url: https://prometheus-community.github.io/helm-charts
          name: kube-state-metrics
          version: 9.1.1
        valuesFiles:
          - path: values/kube-state-metrics-values.yaml
        values:
          - sourcePath: ".kubeStateMetrics.replicas"
            targetPath: ".replicas"
```

Notice how `values` (`sourcePath` -> `targetPath`) maps structured Package Values directly onto Helm chart keys (`.collector.replicas` -> `.replicaCount`, and `.kubeStateMetrics.replicas` -> `.replicas`), while `valuesFiles[].enableTemplating: true` handles templated strings deeper inside the Collector config.

## Discover images and pin digests without breaking zarf-agent

In Zarf `v1.0.1`, image discovery lives under [`zarf dev find-images`](https://docs.zarf.dev/commands/zarf_dev_find-images/) (not `zarf tools`). Pass `--kube-version` matching your target disconnected cluster so Helm evaluates `Capabilities.KubeVersion` accurately:

```bash
zarf dev find-images ./monitoring-pkg --kube-version 1.32.0
```

Running this on our package yields:

```text
2026-12-03 12:19:42 INF pulling Helm chart from repository name=otel-collector source=https://open-telemetry.github.io/opentelemetry-helm-charts chart=opentelemetry-collector version=0.184.1
2026-12-03 12:20:11 INF looking for images in component name=otel-collector resourcesCount=7
2026-12-03 12:20:15 INF looking up cosign artifacts for discovered images count=1
2026-12-03 12:20:20 INF pulling Helm chart from repository name=kube-state-metrics source=https://prometheus-community.github.io/helm-charts chart=kube-state-metrics version=9.1.1
2026-12-03 12:21:48 INF looking for images in component name=kube-state-metrics resourcesCount=5
2026-12-03 12:21:48 INF looking up cosign artifacts for discovered images count=1

components:
  - name: otel-collector
    images:
      - name: docker.io/otel/opentelemetry-collector-k8s:0.166.0
  - name: kube-state-metrics
    images:
      - name: registry.k8s.io/kube-state-metrics/kube-state-metrics:v2.20.0
    # Cosign artifacts for images - kube-state-metrics
      - name: registry.k8s.io/kube-state-metrics/kube-state-metrics:sha256-42cfe3723a5f058171c627537fb57a3ea0f26e4380fa18555a95cb1a1b4cfc5b.sig
```

Notice two helpful behaviors in that output:

- Zarf automatically looked up upstream Cosign signature artifacts and found the `.sig` artifact for `kube-state-metrics:v2.20.0` (useful if your air-gapped cluster runs Kyverno or Sigstore Policy Controller). Pass `--skip-cosign` if you want to skip that registry lookup.
- If you add those tag-only image references to `zarf.yaml` and run [`zarf dev lint`](https://docs.zarf.dev/commands/zarf_dev_lint/), Zarf warns you that the tags are mutable:

```text
     Type    | Path                       | Message
     Warning | .components.[0].images.[0] | Image not pinned with digest - docker.io/otel/opentelemetry-collector-k8s:0.166.0
     Warning | .components.[1].images.[0] | Image not pinned with digest - registry.k8s.io/kube-state-metrics/kube-state-metrics:v2.20.0
```

### Avoid the digest-pinning mismatch trap

Before pasting `@sha256:...` into `zarf.yaml` to silence that lint warning, understand how Zarf transforms image references in `src/pkg/transform/image.go` and `src/pkg/images/pull.go`:

1. **Tag-only vs digest-pinned rewriting:** For a tag-only reference (`repo:tag`), Zarf pushes a CRC32-suffixed tag (`repo:tag-zarf-<crc32>`) alongside the plain tag, and `zarf-agent` rewrites tag-only Pod specs to `repo:tag-zarf-<crc32>`. For a digest-pinned reference (`repo@sha256:...` or `repo:tag@sha256:...`), `zarf-agent` rewrites the Pod spec to `<local-registry>/<path>@sha256:...` with no `-zarf-<crc32>` suffix.
2. **Never pin a digest only in `zarf.yaml`:** If you pin `@sha256:...` in `zarf.yaml` while leaving your Helm chart values tag-only, `zarf package deploy` pushes the image by digest without creating the `-zarf-<crc32>` tag, while `zarf-agent` mutates the tag-only Pod spec to look for `:tag-zarf-<crc32>`, resulting in `ImagePullBackOff`.
3. **Platform digest vs multi-arch index digest:** If you pin the multi-architecture OCI index digest, Zarf preserves every architecture in that index inside the archive so the index SHA256 stays valid. If you only run `linux/amd64` nodes and want a smaller archive, pin the `linux/amd64` manifest digest instead.

```mermaid
flowchart TD
    A["Reference style in Helm chart vs zarf.yaml"] --> B{"Do Helm Pod spec and zarf.yaml match?"}
    B -->|"Yes: both tag-only"| C["Zarf pulls target arch only; pushes :tag-zarf-crc32; agent rewrites to :tag-zarf-crc32"]
    B -->|"Yes: both pin linux/amd64 digest"| D["Zarf pulls linux/amd64 only; pushes @sha256; agent rewrites to @sha256; zero lint warnings"]
    B -->|"Yes: both pin multi-arch index digest"| E["Zarf bundles all platforms in index; pushes index @sha256; larger archive"]
    B -->|"No: digest in zarf.yaml, tag-only in chart"| F["Mismatch: registry lacks :tag-zarf-crc32, causing ImagePullBackOff"]
```

Resolve the `linux/amd64` manifest digests directly with Zarf's embedded registry tool:

```bash
zarf tools registry digest --platform linux/amd64 \
  docker.io/otel/opentelemetry-collector-k8s:0.166.0

zarf tools registry digest --platform linux/amd64 \
  registry.k8s.io/kube-state-metrics/kube-state-metrics:v2.20.0
```

Expected output:

```text
sha256:d06d1a26c43e1a4f3ed72e02c653966ff17e64f6f424968dd8de1a117fa4e757
sha256:01171220c7c059afc85034ffe687bfe7249e41c0cc46fbe9a5128503ceee3016
```

Pin those exact digests in both Helm values files (`image.digest` in `values/otel-collector-values.yaml`, and `image.sha` in `values/kube-state-metrics-values.yaml`):

```yaml
# Inside values/otel-collector-values.yaml
image:
  repository: otel/opentelemetry-collector-k8s
  tag: "0.166.0"
  digest: "sha256:d06d1a26c43e1a4f3ed72e02c653966ff17e64f6f424968dd8de1a117fa4e757"
```

```yaml
# values/kube-state-metrics-values.yaml
prometheusScrape: true
image:
  sha: "sha256:01171220c7c059afc85034ffe687bfe7249e41c0cc46fbe9a5128503ceee3016"
resources:
  requests:
    cpu: 50m
    memory: 64Mi
  limits:
    memory: 256Mi
```

> **Note on Operator-based monitoring charts:** Charts like `kube-prometheus-stack` install an Operator whose controller creates Prometheus, Alertmanager, and config-reloader Pods *after* reconciling Custom Resources. `zarf dev find-images` inspects rendered templates and `helm.sh/images` annotations (and excludes Helm test hooks), so it cannot see images created dynamically by an Operator. If you are packaging `kube-prometheus-stack` or another Operator-managed monitoring stack, follow [Find Operator-Created Images Missing from Zarf Helm Discovery](https://oneuptime.com/blog/post/2026-11-21-zarf-discover-operator-created-images/view) to build the complete image inventory before creating the archive.

## Generate a values schema and finalize zarf.yaml

Add the `schema: values-schema.json` entry and the digest-pinned `images` lists to `zarf.yaml`:

```yaml
# zarf.yaml
apiVersion: zarf.dev/v1beta1
kind: ZarfPackageConfig
metadata:
  name: monitoring-stack
  description: Air-gapped Kubernetes monitoring stack with OpenTelemetry Collector and optional kube-state-metrics
  version: 1.0.0

values:
  files:
    - package-values.yaml
  schema: values-schema.json

components:
  - name: otel-collector
    description: OpenTelemetry Collector gateway and cluster metrics collector
    charts:
      - name: otel-collector
        releaseName: otel-collector
        namespace: monitoring
        helmRepository:
          url: https://open-telemetry.github.io/opentelemetry-helm-charts
          name: opentelemetry-collector
          version: 0.184.1
        valuesFiles:
          - path: values/otel-collector-values.yaml
            enableTemplating: true
        values:
          - sourcePath: ".collector.replicas"
            targetPath: ".replicaCount"
    manifests:
      - name: monitoring-network-policy
        namespace: monitoring
        enableTemplating: true
        files:
          - manifests/monitoring-network-policy.yaml
    images:
      - name: docker.io/otel/opentelemetry-collector-k8s@sha256:d06d1a26c43e1a4f3ed72e02c653966ff17e64f6f424968dd8de1a117fa4e757

  - name: kube-state-metrics
    description: Optional Kubernetes object state metrics exporter
    optional: true
    charts:
      - name: kube-state-metrics
        releaseName: kube-state-metrics
        namespace: monitoring
        helmRepository:
          url: https://prometheus-community.github.io/helm-charts
          name: kube-state-metrics
          version: 9.1.1
        valuesFiles:
          - path: values/kube-state-metrics-values.yaml
        values:
          - sourcePath: ".kubeStateMetrics.replicas"
            targetPath: ".replicas"
    images:
      - name: registry.k8s.io/kube-state-metrics/kube-state-metrics:v2.20.0@sha256:01171220c7c059afc85034ffe687bfe7249e41c0cc46fbe9a5128503ceee3016
```

Generate `values-schema.json` using [`zarf dev generate-schema`](https://docs.zarf.dev/commands/zarf_dev_generate-schema/), then confirm that `zarf dev lint` and `zarf dev find-images` both come back clean:

```bash
echo '{}' > ./monitoring-pkg/values-schema.json
zarf dev generate-schema ./monitoring-pkg --update
zarf dev lint ./monitoring-pkg
zarf dev find-images ./monitoring-pkg --kube-version 1.32.0 --skip-cosign
```

`zarf dev lint` exits `0` with zero warnings, and `zarf dev find-images` confirms that the rendered charts emit the exact digest references declared in `zarf.yaml`:

```text
components:
  - name: otel-collector
    images:
      - name: docker.io/otel/opentelemetry-collector-k8s@sha256:d06d1a26c43e1a4f3ed72e02c653966ff17e64f6f424968dd8de1a117fa4e757
  - name: kube-state-metrics
    images:
      - name: registry.k8s.io/kube-state-metrics/kube-state-metrics:v2.20.0@sha256:01171220c7c059afc85034ffe687bfe7249e41c0cc46fbe9a5128503ceee3016
```

## Build the offline archive with zarf package create

Run [`zarf package create`](https://docs.zarf.dev/commands/zarf_package_create/) on the connected build host, explicitly specifying `--architecture amd64` to match your target cluster nodes (Zarf pulls OCI layers directly from registries, so you can build an `amd64` package cleanly from an `arm64` workstation):

```bash
mkdir -p ./dist
zarf package create ./monitoring-pkg \
  --architecture amd64 \
  --output ./dist \
  --confirm
```

Real output from Zarf `v1.0.1`:

```text
2026-12-03 12:24:35 INF assembling package path=./monitoring-pkg
2026-12-03 12:24:35 INF pulling Helm chart from repository name=otel-collector source=https://open-telemetry.github.io/opentelemetry-helm-charts chart=opentelemetry-collector version=0.184.1
2026-12-03 12:24:36 INF pulling Helm chart from repository name=kube-state-metrics source=https://prometheus-community.github.io/helm-charts chart=kube-state-metrics version=9.1.1
2026-12-03 12:24:42 INF fetching info for images count=2 destination=.../images
2026-12-03 12:24:45 INF pulling images count=2
2026-12-03 12:24:45 INF saving image name=registry.k8s.io/kube-state-metrics/kube-state-metrics:v2.20.0@sha256:01171220c7c059afc85034ffe687bfe7249e41c0cc46fbe9a5128503ceee3016 size=19.27 MBs count=1/2
2026-12-03 12:24:46 INF saving image name=docker.io/otel/opentelemetry-collector-k8s@sha256:d06d1a26c43e1a4f3ed72e02c653966ff17e64f6f424968dd8de1a117fa4e757 size=52.81 MBs count=2/2
2026-12-03 12:24:48 INF done pulling images count=2 duration=6.5s
2026-12-03 12:24:48 INF composed components successfully
2026-12-03 12:24:48 INF generating SBOM
2026-12-03 12:24:48 INF creating image SBOM reference=registry.k8s.io/kube-state-metrics/kube-state-metrics:v2.20.0@sha256:01171220c7c059afc85034ffe687bfe7249e41c0cc46fbe9a5128503ceee3016 count=1/2
2026-12-03 12:24:57 INF creating image SBOM reference=docker.io/otel/opentelemetry-collector-k8s@sha256:d06d1a26c43e1a4f3ed72e02c653966ff17e64f6f424968dd8de1a117fa4e757 count=2/2
2026-12-03 12:25:10 INF writing package to disk path=./dist/zarf-package-monitoring-stack-amd64-1.0.0.tar.zst
```

The resulting archive is **69 MB** and contains both Helm charts, the templated NetworkPolicy manifest, both `linux/amd64` container images, `package-values.yaml`, `values-schema.json`, and Syft JSON SBOMs.

Useful build flags for larger monitoring stacks (see [Create a Package](https://docs.zarf.dev/ref/create/)):

- `--signing-key ./cosign.key`: Signs the package using a Cosign private key generated via `zarf tools gen-key` so air-gapped operators can enforce `--verify=always --key ./cosign.pub` at deploy time (note the `=` syntax, since `--verify` defaults to `always` when passed without an argument and rejects a space-separated value).
- `--differential ./prev/zarf-package-monitoring-stack-amd64-1.0.0.tar.zst`: Excludes unchanged images when shipping point updates across slow links.
- `--max-package-size 4000`: Splits archives larger than the specified size in megabytes into `.part000`, `.part001`, ... chunks for physical media limits.
- `--skip-sbom`: Skips SBOM generation during rapid local iteration (keep SBOMs enabled for release builds).

## Inspect and verify the archive before crossing the air gap

Never wait until you are on the disconnected network to discover a templating typo or missing image. Run [`zarf package inspect`](https://docs.zarf.dev/commands/zarf_package_inspect/) on the built `.tar.zst` archive first, including a dry-run override file for a second site (`site-b-values.yaml`):

```yaml
# site-b-values.yaml
cluster:
  name: airgap-site-b
collector:
  replicas: 3
export:
  otlpEndpoint: https://oneuptime.site-b.internal/otlp
network:
  egressCIDR: 10.42.0.0/16
```

Run the inspection suite:

```bash
PKG=./dist/zarf-package-monitoring-stack-amd64-1.0.0.tar.zst

# 1. Verify bundled images
zarf package inspect images "$PKG"

# 2. Preview rendered Helm values with site-specific overrides
zarf package inspect values-files "$PKG" \
  -v site-b-values.yaml \
  --components otel-collector

# 3. Render every Kubernetes manifest and check key fields
zarf package inspect manifests "$PKG" \
  -v site-b-values.yaml \
  --kube-version 1.32.0 > rendered-site-b.yaml

# 4. Extract Syft JSON SBOMs for security review
zarf package inspect sbom "$PKG" --output ./sbom-review

# 5. Record the transfer checksum
shasum -a 256 "$PKG" > monitoring-stack.sha256
```

`zarf package inspect images` confirms the exact digest-pinned inventory inside the archive:

```text
- docker.io/otel/opentelemetry-collector-k8s@sha256:d06d1a26c43e1a4f3ed72e02c653966ff17e64f6f424968dd8de1a117fa4e757
- registry.k8s.io/kube-state-metrics/kube-state-metrics:v2.20.0@sha256:01171220c7c059afc85034ffe687bfe7249e41c0cc46fbe9a5128503ceee3016
```

Inspecting `rendered-site-b.yaml` confirms that the Collector `ConfigMap`, `Deployment`, and `NetworkPolicy` all pick up the Site B overrides without touching the archive:

```text
kind: ConfigMap        -> endpoint: https://oneuptime.site-b.internal/otlp
                       -> k8s.cluster.name: airgap-site-b
                       -> k8s_leader_elector/k8s_cluster enabled automatically
kind: Deployment       -> replicas: 3
                       -> image: "otel/opentelemetry-collector-k8s@sha256:d06d1a26c43e1a4f3ed72e02c653966ff17e64f6f424968dd8de1a117fa4e757"
kind: NetworkPolicy    -> cidr: "10.96.0.1/32" (port 443), cidr: "10.42.0.0/16" (port 443)
kind: Deployment (KSM) -> replicas: 1
                       -> image: registry.k8s.io/kube-state-metrics/kube-state-metrics:v2.20.0@sha256:01171220c7c059afc85034ffe687bfe7249e41c0cc46fbe9a5128503ceee3016
```

And if an operator makes a type mistake in `--set-values`, Zarf catches it immediately against `values-schema.json`:

```bash
zarf package inspect manifests "$PKG" --set-values="collector.replicas=three"
```

```text
ERR inspect values validation failed: schema validation failed for .../values.schema.json:
collector.replicas: Invalid type. Expected: integer, given: string
```

`zarf package inspect sbom` extracts two Syft JSON files (`schema-16.1.10.json`) under `./sbom-review/monitoring-stack/images/` (527 software artifacts for `otel/opentelemetry-collector-k8s` and 109 for `kube-state-metrics`), ready for offline vulnerability scanning (for example with Grype).

## Deploy inside the disconnected cluster

Carry four artifacts across the air gap (verifying SHA256 checksums on the disconnected side):

1. The `zarf` `v1.0.1` binary for your disconnected operations host.
2. The `zarf-init-amd64-v1.0.1.tar.zst` init package (downloaded once on the connected host via `zarf tools download-init -a amd64`).
3. `zarf-package-monitoring-stack-amd64-1.0.0.tar.zst` (plus `cosign.pub` if signed).
4. Each site's override file (`site-b-values.yaml`).

```mermaid
sequenceDiagram
    participant Op as Disconnected Operator
    participant Zarf as zarf CLI v1.0.1
    participant Reg as Zarf Registry
    participant API as Kubernetes API and zarf-agent
    participant Mon as Monitoring Pods
    participant OU as Internal OneUptime

    Op->>Zarf: zarf package deploy pkg.tar.zst -v site-b-values.yaml
    Zarf->>Zarf: Verify archive checksums, signature, values-schema.json
    Zarf->>Reg: Push digest-pinned Collector and KSM images
    Zarf->>API: Helm install or upgrade charts and NetworkPolicy
    Note over Zarf,API: Post-render hook ensures registry imagePullSecrets
    API->>API: zarf-agent rewrites Pod image hosts to local registry
    Mon->>Reg: Pull images locally with zero internet egress
    Mon->>OU: Export OTLP logs, metrics, and traces over HTTPS
```

### 1. Initialize the cluster once with zarf init

If the target cluster is not yet Zarf-initialized, run `zarf init` ([init package reference](https://docs.zarf.dev/ref/init-package/)). You have two registry options:

```bash
# Option A: Let Zarf seed and manage an in-cluster registry + zarf-agent webhook
zarf init --confirm

# Option B: Wire Zarf into an existing internal enterprise registry (for example Harbor)
zarf init \
  --registry-url registry.internal.example \
  --registry-push-username zarf-pusher \
  --registry-push-password "$REGISTRY_PUSH_PASSWORD" \
  --registry-pull-username zarf-puller \
  --registry-pull-password "$REGISTRY_PULL_PASSWORD" \
  --confirm
```

### 2. Provision credentials and CA trust out of band

Before deploying the monitoring package, create the `monitoring` namespace and provision the two site-local objects referenced by `otel-collector-values.yaml` so the Collector Pods can mount them on first startup:

```bash
kubectl create namespace monitoring --dry-run=client -o yaml | kubectl apply -f -

# IMPORTANT: If the namespace existed before zarf init, zarf init labeled it
# zarf.dev/agent: ignore. Ensure Zarf can mutate Pods in this namespace.
kubectl label namespace monitoring zarf.dev/agent=mutate --overwrite

kubectl -n monitoring create secret generic oneuptime-ingestion \
  --from-literal=token="$ONEUPTIME_INGESTION_TOKEN" \
  --dry-run=client -o yaml | kubectl apply -f -

kubectl -n monitoring create configmap oneuptime-ca \
  --from-file=ca.pem=./internal-ca.pem \
  --dry-run=client -o yaml | kubectl apply -f -
```

Watch out for that `zarf.dev/agent=mutate` label. During `zarf init`, Zarf labels all pre-existing namespaces with `zarf.dev/agent: ignore` so it will not break workloads whose images are not in the Zarf registry. If `monitoring` already existed before `zarf init`, Pods deployed into it will try to pull from public registries unless you label the namespace `zarf.dev/agent=mutate` (or pass `--take-ownership` if adopting existing resources).

### 3. Deploy the monitoring package

Deploy the required `otel-collector` component alone, or opt into `kube-state-metrics` with `--components`:

```bash
# Required component only (otel-collector + NetworkPolicy)
zarf package deploy zarf-package-monitoring-stack-amd64-1.0.0.tar.zst \
  -v site-b-values.yaml \
  --confirm

# Required component plus optional kube-state-metrics
zarf package deploy zarf-package-monitoring-stack-amd64-1.0.0.tar.zst \
  -v site-b-values.yaml \
  --components kube-state-metrics \
  --confirm
```

If you signed the package during creation, add `--verify=always --key ./cosign.pub`. Zarf uses Helm's Go SDK to install new releases (or upgrade existing ones on subsequent runs) and waits up to 15 minutes (configurable via `--timeout`) using `kstatus` until every Deployment reconciles.

## Verification checklist

Use this checklist across build, transfer, and disconnected rollout:

| Stage | Command | What it confirms |
| --- | --- | --- |
| Build lint | `zarf dev lint ./monitoring-pkg` | Schema compliance (`v1beta1`) and digest-pinned image references |
| Image audit | `zarf package inspect images "$PKG"` | Exact container images bundled inside the `.tar.zst` archive |
| Site dry run | `zarf package inspect manifests "$PKG" -v site-b-values.yaml` | Rendered Collector config, replicas, image digests, and `NetworkPolicy` CIDRs pass schema validation |
| Transfer integrity | `shasum -a 256 -c monitoring-stack.sha256` | Archive arrived intact across the air gap |
| Disconnected rollout | `kubectl -n monitoring get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[0].image}{"\n"}{end}'` | `zarf-agent` rewrote every container image to the internal registry and Pods are `Running` |
| Telemetry pipeline | `kubectl -n monitoring logs deploy/otel-collector --tail=50` | Zero OTLP export TLS or auth errors; telemetry reaches your self-hosted OneUptime instance |

Once Pods are running and sending OTLP metrics, logs, and Kubernetes events to your internal OneUptime deployment, you can monitor cluster health, pod restarts, and node pressure completely offline without relying on external SaaS endpoints.

## References

- [Zarf v1.0.1 Release](https://github.com/zarf-dev/zarf/releases/tag/v1.0.1)
- [Zarf Create a Package Reference](https://docs.zarf.dev/ref/create/)
- [Zarf Components Reference](https://docs.zarf.dev/ref/components/)
- [Zarf Package Values Reference](https://docs.zarf.dev/ref/package-values/)
- [Zarf Deploy a Package Reference](https://docs.zarf.dev/ref/deploy/)
- [Zarf Init Package Reference](https://docs.zarf.dev/ref/init-package/)
- [Find Operator-Created Images Missing from Zarf Helm Discovery](https://oneuptime.com/blog/post/2026-11-21-zarf-discover-operator-created-images/view)
- [OpenTelemetry Collector Helm Chart 0.184.1](https://github.com/open-telemetry/opentelemetry-helm-charts/releases/tag/opentelemetry-collector-0.184.1)
- [kube-state-metrics Helm Chart 9.1.1](https://github.com/prometheus-community/helm-charts/releases/tag/kube-state-metrics-9.1.1)
