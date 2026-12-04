# Opt In to Kubernetes Label Resource Attributes with OpenTelemetry Operator

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Kubernetes, Resource Attributes, Auto-Instrumentation, Observability

Description: Enable spec.defaults.useLabelsForResourceAttributes in the OpenTelemetry Operator to derive service.name and service.version from Kubernetes Pod labels safely.

Your Helm charts already stamp `app.kubernetes.io/name` and `app.kubernetes.io/version` onto every Pod template, yet traces and metrics emitted through the OpenTelemetry Operator still report `service.name` as the Kubernetes Deployment name (such as `payments-api-blue`) and `service.version` as a raw container image tag or digest (such as `2.4.1@sha256:...`).

That happens because the OpenTelemetry Operator disables Kubernetes label-based resource attribute extraction by default. In `open-telemetry/opentelemetry-operator` (`v0.165.0`, feature introduced in `v0.110.0`), reading well-known `app.kubernetes.io/*` labels requires an explicit per-`Instrumentation` opt-in under `spec.defaults.useLabelsForResourceAttributes: true`. There is no cluster-wide Operator CLI flag or `--feature-gates` switch for it.

This guide covers why the Operator keeps label extraction off by default, the exact labels mapped in the `v0.165.0` Go implementation, how to roll out the opt-in without renaming unrelated services, where it differs from the Collector's `k8s_attributes` processor, and how to verify the mutated Pod environment before telemetry hits your backend.

## Why the Operator Disables Label-Based Resource Attributes by Default

The [OpenTelemetry Semantic Conventions for Kubernetes attributes](https://opentelemetry.io/docs/specs/semconv/non-normative/k8s-attributes/) explicitly advise tooling that reads well-known Kubernetes labels to hide that behavior behind an opt-in switch:

> Tools offering this functionality should provide an opt-in flag for the use of well-known labels, since users may not be aware that their labels are being used for this purpose.

In real clusters, automatically turning Pod labels into service identity breaks dashboards and alerting in three common ways:

1. **Helm release names override chart names.** Many standard Helm charts set `app.kubernetes.io/instance` to the release name (for example, `eu-west-checkout`) and `app.kubernetes.io/name` to the application name (`checkout`). Since Operator `v0.122.0` ([#3797](https://github.com/open-telemetry/opentelemetry-operator/pull/3797)), `app.kubernetes.io/instance` has higher priority than `app.kubernetes.io/name`, and both map to `service.name`. Enabling label extraction globally can silently rename services overnight and split historical SLOs across two names.
2. **Multi-container Pods share one Pod label map.** Labels live on `pod.metadata.labels`, not on individual containers. When a Pod runs two instrumented containers, enabling label extraction gives both containers the same `OTEL_SERVICE_NAME` and `service.version` unless each container sets its own override (the issue tracked in [#3495](https://github.com/open-telemetry/opentelemetry-operator/issues/3495)).
3. **Existing workloads rely on Deployment-name stability.** Teams migrating from manual `OTEL_SERVICE_NAME` configs or older Operator versions expect `k8s.deployment.name` as the fallback until they explicitly audit their Pod labels.

Keeping `spec.defaults.useLabelsForResourceAttributes` set to `false` by default lets you opt in one `Instrumentation` custom resource (and therefore one workload slice or namespace) at a time.

## Exact Label Mapping in OpenTelemetry Operator v0.165.0

When you set `spec.defaults.useLabelsForResourceAttributes: true`, the Operator does **not** copy arbitrary Pod labels (such as `team: billing` or `tier: frontend`) into `OTEL_RESOURCE_ATTRIBUTES`. In `v0.165.0`, the label lists are hardcoded in [`pkg/constants/env.go`](https://github.com/open-telemetry/opentelemetry-operator/blob/v0.165.0/pkg/constants/env.go#L60-L66) and consumed by `chooseServiceName` and `chooseServiceVersion` in [`internal/instrumentation/sdk.go`](https://github.com/open-telemetry/opentelemetry-operator/blob/v0.165.0/internal/instrumentation/sdk.go#L619-L678):

| Resource Attribute | Injected Env Var | Pod Annotation (Highest Metadata Priority) | Pod Labels Used When Opted In (First Match Wins) | Fallback When Label Missing or Disabled |
| --- | --- | --- | --- | --- |
| `service.name` | `OTEL_SERVICE_NAME` | `resource.opentelemetry.io/service.name` | 1. `app.kubernetes.io/instance`, then 2. `app.kubernetes.io/name` | `k8s.deployment.name` -> `k8s.replicaset.name` -> `k8s.statefulset.name` -> `k8s.daemonset.name` -> `k8s.cronjob.name` -> `k8s.job.name` -> `k8s.pod.name` -> `k8s.container.name` |
| `service.version` | `OTEL_RESOURCE_ATTRIBUTES` | `resource.opentelemetry.io/service.version` | 1. `app.kubernetes.io/version` | Parsed container image `<tag>@<digest>`, `<digest>`, or `<tag>` |
| `service.namespace` | `OTEL_RESOURCE_ATTRIBUTES` | `resource.opentelemetry.io/service.namespace` | None (label mapping removed in `v0.122.0`) | `k8s.namespace.name` |
| `service.instance.id` | `OTEL_RESOURCE_ATTRIBUTES` | `resource.opentelemetry.io/service.instance.id` | None (label mapping removed in `v0.115.0`, `#3497`) | `<k8s.namespace.name>.$(OTEL_RESOURCE_ATTRIBUTES_POD_NAME).<k8s.container.name>` |

Two version-history details trip up engineers who read older blog posts or even the example YAML in the upstream [`docs/auto-instrumentation/resource-attributes.md`](https://github.com/open-telemetry/opentelemetry-operator/blob/v0.165.0/docs/auto-instrumentation/resource-attributes.md):

- **`app.kubernetes.io/part-of` is not mapped to `service.namespace` in `v0.122.0`+.** Although the upstream doc's example Pod still displays `app.kubernetes.io/part-of: "shop"`, PR [#3797](https://github.com/open-telemetry/opentelemetry-operator/pull/3797) removed that mapping in `v0.122.0` to align with semantic conventions. In `v0.165.0`, `chooseServiceNamespace` passes `nil` for `labelKeys` (`sdk.go:683`), so `service.namespace` comes only from `resource.opentelemetry.io/service.namespace` or falls back to `k8s.namespace.name`.
- **`app.kubernetes.io/instance` maps to `service.name`, not `service.instance.id`.** In `v0.110.0`, `app.kubernetes.io/instance` originally populated `service.instance.id`, which broke uniqueness across containers inside a multi-container Pod. PR [#3497](https://github.com/open-telemetry/opentelemetry-operator/pull/3497) removed label mapping for `service.instance.id` in `v0.115.0`, and PR [#3797](https://github.com/open-telemetry/opentelemetry-operator/pull/3797) moved `app.kubernetes.io/instance` ahead of `app.kubernetes.io/name` for `service.name` in `v0.122.0`.

The diagram below traces the exact admission-time decision path executed by `sdkInjector.injectCommonSDKConfig` in `internal/instrumentation/sdk.go`:

```mermaid
flowchart TD
    A["Pod Admission Webhook"] --> B{"Container already sets OTEL_SERVICE_NAME?"}
    B -- "Yes" --> C["Keep container OTEL_SERVICE_NAME"]
    B -- "No" --> D{"Pod has resource.opentelemetry.io/service.name?"}
    D -- "Yes" --> E["Use annotation value"]
    D -- "No" --> F{"spec.defaults.useLabelsForResourceAttributes == true?"}
    F -- "Yes" --> G{"app.kubernetes.io/instance set on Pod?"}
    G -- "Yes" --> H["Use app.kubernetes.io/instance"]
    G -- "No" --> I{"app.kubernetes.io/name set on Pod?"}
    I -- "Yes" --> J["Use app.kubernetes.io/name"]
    I -- "No" --> K["Fallback: Deployment -> ReplicaSet -> StatefulSet -> DaemonSet -> CronJob -> Job -> Pod -> Container"]
    F -- "No" --> K

    C --> L["Resolve service.version"]
    E --> L
    H --> L
    J --> L
    K --> L

    L --> M{"OTEL_RESOURCE_ATTRIBUTES already contains service.version?"}
    M -- "Yes" --> N["Keep existing service.version"]
    M -- "No" --> O{"Pod has resource.opentelemetry.io/service.version?"}
    O -- "Yes" --> P["Use annotation value"]
    O -- "No" --> Q{"useLabelsForResourceAttributes == true AND app.kubernetes.io/version set?"}
    Q -- "Yes" --> R["Use app.kubernetes.io/version"]
    Q -- "No" --> S["Parse container image tag or digest"]
```

This decision logic runs across every injector supported by the Operator: Java, Node.js, Python, .NET, Go, PHP, Ruby, Apache HTTPD, Nginx, and SDK-only (`instrumentation.opentelemetry.io/inject-sdk`), which injects environment variables and resource attributes without adding an auto-instrumentation agent init container.

## How to Opt In Safely

Never flip `useLabelsForResourceAttributes: true` on a shared namespace-default `Instrumentation` resource without checking what labels your Deployments already carry. Follow these four steps for a zero-surprise rollout.

### Step 1: Audit Existing Pod Template Labels Before Enabling

Run this audit query against a target namespace (`payments` in the example) to see every Deployment's effective `service.name` candidate before you change any `Instrumentation` CR. Watch specifically for workloads where `app.kubernetes.io/instance` differs from `app.kubernetes.io/name` or where a Pod runs multiple containers:

```bash
kubectl -n payments get deployments -o json | jq -r '
  ["DEPLOYMENT", "CONTAINERS", "INSTANCE_LABEL", "NAME_LABEL", "VERSION_LABEL", "SVC_NAME_ANNOTATION"],
  (.items[] | [
    .metadata.name,
    ([.spec.template.spec.containers[].name] | join("+")),
    (.spec.template.metadata.labels["app.kubernetes.io/instance"] // "-"),
    (.spec.template.metadata.labels["app.kubernetes.io/name"] // "-"),
    (.spec.template.metadata.labels["app.kubernetes.io/version"] // "-"),
    (.spec.template.metadata.annotations["resource.opentelemetry.io/service.name"] // "-")
  ]) | @tsv
' | column -t
```

Example audit output:

```text
DEPLOYMENT            CONTAINERS   INSTANCE_LABEL       NAME_LABEL     VERSION_LABEL  SVC_NAME_ANNOTATION
checkout-api          app          -                    checkout-api   2.4.1          -
billing-worker        app+sidecar  prod-eu-billing      billing-worker 1.9.0          -
legacy-ledger         app          legacy-helm-release  ledger         3.1.2          ledger-service
```

Reading that table immediately surfaces two actions before rollout:

- `checkout-api` has no `app.kubernetes.io/instance` label and only one container, so opting in cleanly produces `service.name=checkout-api` and `service.version=2.4.1`.
- `billing-worker` has `app.kubernetes.io/instance=prod-eu-billing` and two containers (`app` and `sidecar`), so pin `resource.opentelemetry.io/service.name: "billing-worker"` if only one container is instrumented, or assign container-specific `OTEL_SERVICE_NAME` values if both containers are instrumented.
- `legacy-ledger` already declares `resource.opentelemetry.io/service.name: "ledger-service"`, which beats both `app.kubernetes.io/instance` and `app.kubernetes.io/name`.

### Step 2: Create a Scoped Instrumentation Custom Resource

In `opentelemetry-operator` `v0.165.0`, `opentelemetry.io/v1alpha1` is the served and stored CRD version for `Instrumentation` (although an unserved `apis/v1beta1` schema marked `+kubebuilder:skipversion` is under development, `v0.165.0` serves and stores only `v1alpha1`). Neither the Operator binary nor the Helm chart's `manager.featureGatesMap` exposes a global flag for `useLabelsForResourceAttributes`; you configure it on each `Instrumentation` object.

To roll out incrementally, create a dedicated named `Instrumentation` CR (for example, `label-aware`) instead of immediately editing a namespace's sole default `Instrumentation`:

```yaml
apiVersion: opentelemetry.io/v1alpha1
kind: Instrumentation
metadata:
  name: label-aware
  namespace: payments
spec:
  exporter:
    endpoint: http://otel-collector.observability.svc.cluster.local:4318
  propagators:
    - tracecontext
    - baggage
  sampler:
    type: parentbased_traceidratio
    argument: "0.25"
  defaults:
    useLabelsForResourceAttributes: true
  resource:
    addK8sUIDAttributes: true
    resourceAttributes:
      deployment.environment.name: production
```

Notice the two separate top-level blocks under `spec`:

- `spec.defaults.useLabelsForResourceAttributes: true` enables Pod label extraction for `service.name` and `service.version`.
- `spec.resource` controls static default attributes (`resourceAttributes`, lowest precedence) and Kubernetes UID attributes (`addK8sUIDAttributes: true`, adding `k8s.pod.uid`, `k8s.replicaset.uid`, and `k8s.deployment.uid` for Deployment-managed Pods).

If your workloads export directly to [OneUptime](https://oneuptime.com/docs/en/telemetry/open-telemetry) over OTLP/HTTP without an in-cluster Collector, point `spec.exporter.endpoint` to `https://oneuptime.com/otlp` and pass your project token via `spec.env` (`OTEL_EXPORTER_OTLP_HEADERS` with `x-oneuptime-token=<token>` sourced from a Kubernetes Secret). Leaving `spec.exporter.tls` unset for a public HTTPS endpoint prints a non-blocking webhook warning (`exporter is using https:// but exporter.tls is unset`), while the workload uses its system CA bundle.

### Step 3: Put Labels on the Pod Template, Not Only on the Deployment

The Operator mutating webhook inspects `pod.metadata.labels` and `pod.metadata.annotations` when a Pod is created. Labels placed only on the Deployment's outer `metadata.labels` do not propagate to Pods automatically. Put both the `app.kubernetes.io/*` labels and the instrumentation annotation under `spec.template.metadata`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: checkout-api-blue
  namespace: payments
spec:
  replicas: 2
  selector:
    matchLabels:
      app.kubernetes.io/name: checkout-api
  template:
    metadata:
      labels:
        app.kubernetes.io/name: checkout-api
        app.kubernetes.io/version: "2.4.1"
      annotations:
        instrumentation.opentelemetry.io/inject-sdk: "label-aware"
        resource.opentelemetry.io/service.namespace: "commerce"
    spec:
      containers:
        - name: app
          image: ghcr.io/example/checkout-api:2.4.1@sha256:4b825dc642cb6eb9a060e54bf8d69288fbee49041234567890abcdef12345678
          ports:
            - containerPort: 8080
```

Look closely at what this Deployment achieves:

- Setting `instrumentation.opentelemetry.io/inject-sdk: "label-aware"` explicitly targets the opted-in `Instrumentation` resource by name (use `inject-java`, `inject-python`, `inject-nodejs`, `inject-dotnet`, or `inject-go` if you want language auto-instrumentation injected alongside SDK config).
- Even though the Deployment is named `checkout-api-blue` and the image includes a full SHA256 digest, the Operator sets `OTEL_SERVICE_NAME=checkout-api` and `service.version=2.4.1`.
- Because `app.kubernetes.io/part-of` is no longer read in `v0.122.0`+, `resource.opentelemetry.io/service.namespace: "commerce"` explicitly sets `service.namespace=commerce` (otherwise it would default to `k8s.namespace.name=payments`).

Here is the end-to-end admission and export flow from `kubectl apply` to telemetry ingestion:

```mermaid
sequenceDiagram
    participant Dev as Developer / Helm
    participant API as Kubernetes API Server
    participant Webhook as OTel Operator Webhook
    participant Kubelet as Kubelet Runtime
    participant Backend as OTel Collector / OneUptime

    Dev->>API: Apply Instrumentation (useLabelsForResourceAttributes: true) and Deployment
    API->>Webhook: AdmissionReview (CREATE Pod from ReplicaSet)
    Webhook->>API: Fetch Instrumentation CR and ReplicaSet OwnerReferences
    Webhook->>Webhook: Read pod.metadata.annotations and app.kubernetes.io/* labels
    Webhook-->>API: Mutated Pod (OTEL_SERVICE_NAME + Downward API env vars + OTEL_RESOURCE_ATTRIBUTES at end)
    API->>Kubelet: Schedule mutated Pod
    Kubelet->>Kubelet: Expand $(OTEL_RESOURCE_ATTRIBUTES_POD_NAME) and $(OTEL_RESOURCE_ATTRIBUTES_NODE_NAME)
    Kubelet->>Backend: Export OTLP traces, metrics, and logs with resolved service.name and service.version
```

### Step 4: Restart Existing Pods After Enabling

The Operator only mutates Pods during admission (`CREATE`). Updating `spec.defaults.useLabelsForResourceAttributes` on an existing `Instrumentation` object - or running `kubectl label pod` on a running Pod - never updates environment variables inside already-running containers. Trigger a rollout after updating the `Instrumentation` CR:

```bash
kubectl -n payments apply -f instrumentation-label-aware.yaml
kubectl -n payments apply -f deployment-checkout-api.yaml
kubectl -n payments rollout restart deployment/checkout-api-blue
kubectl -n payments rollout status deployment/checkout-api-blue
```

## Interaction with Environment Variables, Annotations, and Multi-Container Pods

The Operator applies per-key precedence across environment variables, Pod annotations, Pod labels, calculated Kubernetes metadata, and `Instrumentation` CRD defaults. For a full walkthrough of diagnosing per-key conflicts across all five layers, see [Debug OTel Operator Resource Attributes from Environment and Metadata](https://oneuptime.com/blog/post/2026-11-24-how-to-debug-resource-attribute-precedence-between-operator-environment-variables-annotations-and-labels/view). If any annotation or `OTEL_RESOURCE_ATTRIBUTES` value contains commas or equals signs, make sure values are percent-encoded as detailed in [How to Percent-Encode Commas and Equals Signs in OTel Resource Attributes](https://oneuptime.com/blog/post/2026-11-24-how-to-percent-encode-commas-and-equals-signs-in-otel-resource-attributes/view).

When opting into Pod labels specifically, watch for three edge cases verified in `internal/instrumentation/sdk.go`:

1. **`OTEL_SERVICE_NAME` overrides `service.name` inside `OTEL_RESOURCE_ATTRIBUTES`.** In `sdk.go:509-515`, the Operator checks only whether `OTEL_SERVICE_NAME` is already defined on the container; it does not check whether `OTEL_RESOURCE_ATTRIBUTES` already contains `service.name=...`. If a Deployment sets `OTEL_RESOURCE_ATTRIBUTES="service.name=custom-api"` without setting `OTEL_SERVICE_NAME`, the Operator still injects `OTEL_SERVICE_NAME` from the Pod label, and OpenTelemetry SDKs give `OTEL_SERVICE_NAME` precedence over `OTEL_RESOURCE_ATTRIBUTES`. Always override via `OTEL_SERVICE_NAME` or `resource.opentelemetry.io/service.name`.
2. **Downward API ordering matters.** The Operator injects `OTEL_RESOURCE_ATTRIBUTES_POD_NAME` (`metadata.name`), `OTEL_RESOURCE_ATTRIBUTES_NODE_NAME` (`spec.nodeName`), and optionally `OTEL_RESOURCE_ATTRIBUTES_POD_UID` (`metadata.uid`), then calls `moveEnvToListEnd` (`sdk.go:610-612`) so `OTEL_RESOURCE_ATTRIBUTES` sits last in `container.env`. Kubernetes only expands `$(VAR_NAME)` references to variables defined earlier in the container's `env` list.
3. **Multi-container Pods need per-container overrides.** If a Pod runs two instrumented containers (`api` and `worker`), both inherit the same Pod `app.kubernetes.io/name` label. Add an explicit container-level `OTEL_SERVICE_NAME` on each secondary container while keeping `service.instance.id` automatic (because the Operator builds `service.instance.id` from `<namespace>.$(OTEL_RESOURCE_ATTRIBUTES_POD_NAME).<container>`, it remains unique per container).

## Operator Label Opt-In vs Collector `k8s_attributes` Processor

Choosing between the OpenTelemetry Operator's admission-time label opt-in and the OpenTelemetry Collector's `k8s_attributes` processor comes down to which labels you need, whether you run an in-cluster Collector, and whether labels change after Pod creation.

```mermaid
flowchart LR
    Q1{"Only need app.kubernetes.io/instance, name, version for service.name and service.version?"}
    Q1 -- "Yes" --> Q2{"Workloads export directly to backend or want zero Collector K8s watch load?"}
    Q2 -- "Yes" --> A1["Use Operator spec.defaults.useLabelsForResourceAttributes: true"]
    Q2 -- "No" --> Q3{"Need Pod labels updated without Pod restarts?"}
    Q3 -- "No" --> A1
    Q3 -- "Yes" --> A3["Use Collector k8s_attributes processor for dynamic updates or custom Pod, Namespace, and Node labels"]
    Q1 -- "No" --> Q4{"Need static custom attributes on a few Pods without running a Collector?"}
    Q4 -- "Yes" --> A2["Use resource.opentelemetry.io/* Pod annotations via Operator"]
    Q4 -- "No" --> A3
```

| Dimension | Operator `useLabelsForResourceAttributes: true` | Collector `k8s_attributes` Processor |
| --- | --- | --- |
| **Where enrichment runs** | Pod admission webhook (`CREATE` time) | Live Collector pipeline (traces, metrics, logs) |
| **Labels supported** | Only `app.kubernetes.io/instance`, `app.kubernetes.io/name`, `app.kubernetes.io/version` | Well-known service labels plus arbitrary Pod, Namespace, Deployment, Job, and Node labels via exact keys or regexes |
| **Post-creation label updates** | Requires Pod restart / rollout | Picked up dynamically via Kubernetes API informer watch |
| **Cluster RBAC and memory overhead** | Minimal (Operator reads owner ReplicaSet/Job once at admission) | Collector pods require `get/list/watch` RBAC and cache Pod metadata in memory |
| **Direct OTLP export (no Collector)** | Works directly to backends like OneUptime | Requires routing telemetry through an in-cluster Collector |
| **Overwriting non-empty `service.name`** | Operator injects `OTEL_SERVICE_NAME` before app startup | `k8s_attributes` (`setResourceAttribute`) fills only missing or empty attributes; it will not overwrite a non-empty `service.name` |

### Combining Both and Watching Out for `opentelemetry-collector-contrib#47534`

Many production clusters use both mechanisms together with clean separation of duties:

- The **Operator** (`useLabelsForResourceAttributes: true`) sets `service.name`, `service.version`, `k8s.pod.name`, `k8s.pod.uid`, and `service.instance.id` directly on the workload before any telemetry leaves the container.
- The **Collector's `k8s_attributes` processor** adds custom organizational Pod labels (like `team` or `app.kubernetes.io/part-of`) and Node topology labels (`topology.kubernetes.io/region`, `topology.kubernetes.io/zone`) that the Operator does not map.

If you rely on `k8s_attributes` with `extract.otel_annotations: true` to compute `service.name` for un-instrumented or non-Operator workloads, verify your Collector version against upstream issue [`open-telemetry/opentelemetry-collector-contrib#47534`](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/47534). In Collector `v0.146.0`, a refactor in `processor/k8sattributesprocessor` swapped label and annotation processing inside `extractPodAttributes`, causing `app.kubernetes.io/name` to overwrite `resource.opentelemetry.io/service.name`. PR [#47536](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/47536) restored the documented annotation-over-label precedence in `v0.151.0` (verified intact in `v0.166.0` at [`client.go:1417-1437`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/k8sattributesprocessor/internal/kube/client.go#L1417-L1437)). For diagnosing Collector-side service-name regressions after an upgrade, see [How to Investigate service.name Changing After a k8sattributes Processor Upgrade](https://oneuptime.com/blog/post/2026-11-24-how-to-investigate-service-name-changing-after-a-k8sattributes-processor-upgrade/view).

Below is a minimal Collector configuration (validated with `otel/opentelemetry-collector-contrib:0.166.0 validate`) that pairs Operator-injected `k8s.pod.uid` association with `k8s_attributes` custom Pod and Node label extraction and exports OTLP/HTTP telemetry to OneUptime:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  k8s_attributes:
    auth_type: serviceAccount
    passthrough: false
    extract:
      otel_annotations: true
      metadata:
        - k8s.pod.name
        - k8s.pod.uid
        - k8s.namespace.name
        - k8s.deployment.name
        - k8s.node.name
        - service.name
        - service.version
        - service.namespace
      labels:
        - from: pod
          key: app.kubernetes.io/part-of
          tag_name: k8s.pod.label.app.kubernetes.io/part-of
        - from: pod
          key: team
          tag_name: service.owner
        - from: node
          key: topology.kubernetes.io/region
          tag_name: cloud.region
        - from: node
          key: topology.kubernetes.io/zone
          tag_name: cloud.availability_zone
    pod_association:
      - sources:
          - from: resource_attribute
            name: k8s.pod.uid
      - sources:
          - from: connection
  batch: {}

exporters:
  otlp_http/oneuptime:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: ${env:ONEUPTIME_TOKEN}

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [k8s_attributes, batch]
      exporters: [otlp_http/oneuptime]
    metrics:
      receivers: [otlp]
      processors: [k8s_attributes, batch]
      exporters: [otlp_http/oneuptime]
    logs:
      receivers: [otlp]
      processors: [k8s_attributes, batch]
      exporters: [otlp_http/oneuptime]
```

Because the Operator injects `k8s.pod.uid` when `spec.resource.addK8sUIDAttributes: true` is set, the `pod_association` rule matches Pods accurately even when telemetry traverses a Kubernetes Service or gateway Collector hop where the original Pod source IP is lost.

## Verification and Troubleshooting

After rolling out your Deployment, confirm the setting at three layers: the `Instrumentation` object, the admitted Pod spec, and the live process environment inside the container.

### 1. Confirm the Instrumentation CR Stores the Opt-In Field

```bash
kubectl -n payments get instrumentation label-aware \
  -o jsonpath='{.spec.defaults.useLabelsForResourceAttributes}{"\n"}'
```

Expected output:

```text
true
```

If this prints an empty line, check whether you accidentally nested `useLabelsForResourceAttributes` under `spec.resource` instead of `spec.defaults` (`kubectl apply` may drop unknown fields if server-side schema pruning runs, or reject the manifest under strict validation).

### 2. Inspect the Admitted Pod Environment Variables

Pick a newly created Pod from the rollout and inspect all injected `OTEL_*` variables:

```bash
POD=$(kubectl -n payments get pods -l app.kubernetes.io/name=checkout-api \
  --sort-by=.metadata.creationTimestamp -o jsonpath='{.items[-1].metadata.name}')

kubectl -n payments get pod "$POD" -o json | jq '
  .spec.containers[] | select(.name == "app") | {
    container: .name,
    otel_env: [(.env // [])[] | select(.name | startswith("OTEL_"))]
  }
'
```

For the `checkout-api-blue` Deployment above, the mutated container spec matches the exact variable order built by `sdkInjector.injectCommonSDKConfig`:

```json
{
  "container": "app",
  "otel_env": [
    {
      "name": "OTEL_NODE_IP",
      "valueFrom": { "fieldRef": { "apiVersion": "v1", "fieldPath": "status.hostIP" } }
    },
    {
      "name": "OTEL_POD_IP",
      "valueFrom": { "fieldRef": { "apiVersion": "v1", "fieldPath": "status.podIP" } }
    },
    {
      "name": "OTEL_SERVICE_NAME",
      "value": "checkout-api"
    },
    {
      "name": "OTEL_EXPORTER_OTLP_ENDPOINT",
      "value": "http://otel-collector.observability.svc.cluster.local:4318"
    },
    {
      "name": "OTEL_RESOURCE_ATTRIBUTES_POD_NAME",
      "valueFrom": { "fieldRef": { "apiVersion": "v1", "fieldPath": "metadata.name" } }
    },
    {
      "name": "OTEL_RESOURCE_ATTRIBUTES_POD_UID",
      "valueFrom": { "fieldRef": { "apiVersion": "v1", "fieldPath": "metadata.uid" } }
    },
    {
      "name": "OTEL_RESOURCE_ATTRIBUTES_NODE_NAME",
      "valueFrom": { "fieldRef": { "apiVersion": "v1", "fieldPath": "spec.nodeName" } }
    },
    {
      "name": "OTEL_PROPAGATORS",
      "value": "tracecontext,baggage"
    },
    {
      "name": "OTEL_TRACES_SAMPLER",
      "value": "parentbased_traceidratio"
    },
    {
      "name": "OTEL_TRACES_SAMPLER_ARG",
      "value": "0.25"
    },
    {
      "name": "OTEL_RESOURCE_ATTRIBUTES",
      "value": "deployment.environment.name=production,k8s.container.name=app,k8s.deployment.name=checkout-api-blue,k8s.deployment.uid=...,k8s.namespace.name=payments,k8s.node.name=$(OTEL_RESOURCE_ATTRIBUTES_NODE_NAME),k8s.pod.name=$(OTEL_RESOURCE_ATTRIBUTES_POD_NAME),k8s.pod.uid=$(OTEL_RESOURCE_ATTRIBUTES_POD_UID),k8s.replicaset.name=checkout-api-blue-...,k8s.replicaset.uid=...,service.instance.id=payments.$(OTEL_RESOURCE_ATTRIBUTES_POD_NAME).app,service.namespace=commerce,service.version=2.4.1"
    }
  ]
}
```

### 3. Verify Runtime Downward API Expansion and Webhook Logs

Inspect the resolved process environment inside the container to verify `$(OTEL_RESOURCE_ATTRIBUTES_POD_NAME)` and `$(OTEL_RESOURCE_ATTRIBUTES_NODE_NAME)` expanded cleanly instead of staying literal strings, and check Operator webhook logs if no `OTEL_*` variables were injected at all:

```bash
# Confirm Downward API substitution inside the running container
kubectl -n payments exec "$POD" -c app -- env | grep '^OTEL_' | sort

# Check Pod events and Operator manager webhook logs if injection was skipped
kubectl -n payments describe pod "$POD" | tail -n 25
kubectl -n opentelemetry-operator-system logs deploy/opentelemetry-operator-controller-manager \
  --since=15m | grep -iE 'instrumentation|inject|webhook|error' | tail -n 30
```

If Pod creation fails or skips mutation due to webhook TLS errors on clusters with a private certificate authority, see [Configure OpenTelemetry Operator Webhook Certificates with an Internal CA](https://oneuptime.com/blog/post/2026-11-20-opentelemetry-operator-webhook-certificates-internal-ca/view). Once spans and metrics flow into [OneUptime](https://oneuptime.com/docs/en/telemetry/open-telemetry), confirm that `service.name`, `service.version`, `service.namespace`, and `service.instance.id` appear under the resource attributes of a test trace - and if you also forward custom labels, follow [Verify Backend Support for Custom OpenTelemetry Resource Attributes](https://oneuptime.com/blog/post/2026-11-24-how-to-verify-that-a-telemetry-backend-preserves-custom-opentelemetry-resource-attributes/view) to validate end-to-end search and filtering.

### Troubleshooting Matrix

| Symptom | Likely Cause | Fix |
| --- | --- | --- |
| `OTEL_SERVICE_NAME` still equals the Deployment name | `useLabelsForResourceAttributes` is `false`, Pod was created before updating the CR, labels were placed on outer Deployment metadata instead of `spec.template.metadata.labels`, or the Pod selected a different `Instrumentation` CR | Confirm `spec.defaults.useLabelsForResourceAttributes: true` on the selected CR, verify labels on `spec.template.metadata.labels`, and run `kubectl rollout restart` |
| `OTEL_SERVICE_NAME` switched to the Helm release name | Pod carries both `app.kubernetes.io/instance` and `app.kubernetes.io/name`; `instance` wins in `v0.122.0`+ | Add `resource.opentelemetry.io/service.name` to the Pod template annotations or omit `app.kubernetes.io/instance` where undesired |
| `app.kubernetes.io/part-of` did not populate `service.namespace` | Label mapping for `app.kubernetes.io/part-of` was removed in Operator `v0.122.0` (`#3797`) | Set `resource.opentelemetry.io/service.namespace` Pod annotation or extract `app.kubernetes.io/part-of` via Collector `k8s_attributes` |
| Custom labels like `team: billing` are missing from `OTEL_RESOURCE_ATTRIBUTES` | Operator label opt-in only reads `app.kubernetes.io/instance`, `app.kubernetes.io/name`, and `app.kubernetes.io/version` | Use `resource.opentelemetry.io/<key>` Pod annotations or add `extract.labels` rules in Collector `k8s_attributes` |
| Label value overwrote `service.name=...` in `OTEL_RESOURCE_ATTRIBUTES` | Operator injects `OTEL_SERVICE_NAME` whenever `OTEL_SERVICE_NAME` itself is absent from `container.env`, and `OTEL_SERVICE_NAME` outranks `OTEL_RESOURCE_ATTRIBUTES` | Set `OTEL_SERVICE_NAME` directly on the container or use `resource.opentelemetry.io/service.name` |
| Two containers in one Pod share the same `service.name` | Pod labels apply identically to every instrumented container in the Pod | Set container-level `OTEL_SERVICE_NAME` (and `OTEL_RESOURCE_ATTRIBUTES` for `service.version`) on each secondary container |

## Verification Scope

All Operator fields, precedence paths, and label mappings in this guide were verified directly against pinned upstream `open-telemetry/opentelemetry-operator` `v0.165.0` Go source (`apis/v1alpha1/instrumentation_types.go`, `pkg/constants/env.go`, `internal/instrumentation/sdk.go`, `pkg/featuregate/featuregate.go`) and validated against the `v0.165.0` `opentelemetry.io_instrumentations.yaml` CRD OpenAPI schema. The Collector pipeline example was verified with `otel/opentelemetry-collector-contrib:0.166.0 validate` and cross-checked against `processor/k8sattributesprocessor` `v0.166.0` (`client.go` and `processor.go`). The `kubectl` inspection commands and expected mutated Pod JSON reflect the `v0.165.0` `sdkInjector` unit and Chainsaw e2e assertions rather than execution against a live cluster.
