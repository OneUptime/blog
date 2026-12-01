# How to Debug Resource Attribute Precedence Between Operator Environment Variables, Annotations, and Labels

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Kubernetes, Troubleshooting

Description: Trace conflicting OpenTelemetry resource attributes from workload configuration through Operator injection, then verify which value reaches telemetry.

Changing a Kubernetes label does not necessarily change the service identity in your traces. The OpenTelemetry Operator can find the same resource attribute in several places, and a higher-priority value can keep winning after you update the label.

Debug one attribute on one application container first. Keep three views separate: the workload's Pod template, the Pod admitted by Kubernetes, and the resource actually emitted by the SDK. A generated environment variable in the admitted Pod shows the injection result; it does not prove that someone explicitly put that value in the original Deployment.

## Establish the expected winner

The Operator documents this order for each attribute, from highest to lowest priority:

| Source | Example |
| --- | --- |
| Environment configuration | `OTEL_RESOURCE_ATTRIBUTES`, `OTEL_SERVICE_NAME` |
| Pod resource annotation | `resource.opentelemetry.io/service.version` |
| Supported Pod label, when enabled | `app.kubernetes.io/version` |
| Calculated Pod metadata | Namespace, workload, Pod, or container metadata |
| Instrumentation resource defaults | `spec.resource.resourceAttributes` |

This is a per-key decision, not a choice of one source for the entire resource. Label extraction requires `spec.defaults.useLabelsForResourceAttributes: true` on the selected `Instrumentation` object. Check the [Operator resource-attribute documentation](https://github.com/open-telemetry/opentelemetry-operator/blob/main/docs/auto-instrumentation/resource-attributes.md) for the release you run; do not assume documentation on `main` exactly describes an older installation.

There is also an SDK rule within environment configuration: `OTEL_SERVICE_NAME` takes precedence over `service.name` in `OTEL_RESOURCE_ATTRIBUTES`. Check both when diagnosing a service-name disagreement. [SDK environment-variable specification](https://opentelemetry.io/docs/specs/otel/configuration/sdk-environment-variables/).

## Compare the template with the admitted Pod

The following commands assume the `shop` namespace, a Deployment named `checkout`, and an application container named `app`. Replace `CHECKOUT_POD` with a current Pod name and use the actual selected Instrumentation name and namespace:

```bash
kubectl -n shop get deployment checkout -o json > deployment.json
kubectl -n shop get pod CHECKOUT_POD -o json > pod.json
kubectl -n shop get instrumentation checkout -o yaml > instrumentation.yaml
```

These snapshots are local inspection files. `kubectl get` supports JSON and YAML output for examining API objects. [Command reference](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_get/).

Use `jq` to print the relevant inputs from both workload and Pod snapshots:

```bash
jq --arg container app '
  (.spec.template // .) |
  {
    labels: .metadata.labels,
    annotations: .metadata.annotations,
    containers: [
      .spec.containers[] | select(.name == $container) |
      {
        name,
        env: [(.env // [])[] |
          select(.name == "OTEL_SERVICE_NAME" or
                 .name == "OTEL_RESOURCE_ATTRIBUTES")],
        envFrom: (.envFrom // [])
      }
    ]
  }
' deployment.json pod.json
```

Compare the first result with the second. Follow `valueFrom` and `envFrom` references where present; this filter does not resolve ConfigMaps, Secrets, or the running process environment. Also inspect shared and language-specific environment settings in the Instrumentation object. Resolve those inputs before concluding that a label was ignored.

For Deployments, resource annotations and labels must reach the Pod template under `spec.template.metadata`. Setting them only on the Deployment's outer metadata does not put them on its Pods. Confirm that the application container is selected for injection and that the injection annotation resolves to the Instrumentation object you inspected. [Operator injection configuration](https://opentelemetry.io/docs/platforms/kubernetes/operator/automatic/).

## Reproduce a conflict with one attribute

This fragment illustrates conflicting `service.version` sources in an existing Deployment. It is not a complete manifest; preserve the application's image, selectors, injection annotation, and other settings:

```yaml
spec:
  template:
    metadata:
      labels:
        app.kubernetes.io/version: "2.0.0"
      annotations:
        resource.opentelemetry.io/service.version: "3.0.0"
    spec:
      containers:
        - name: app
          env:
            - name: OTEL_RESOURCE_ATTRIBUTES
              value: "service.version=4.0.0"
```

With these explicit inputs, expect `4.0.0`. Removing only that attribute from the environment setting should expose `3.0.0`; removing the annotation too should expose `2.0.0` when label extraction is enabled. Preserve unrelated resource attributes during the edit. If labels are disabled, inspect the documented metadata fallback instead of expecting the label value.

Use a test workload for this sequence. Change the configuration source managed by your deployment system, then inspect a newly created Pod. Updating a Deployment's Pod template triggers a rollout; changing an Instrumentation object alone is not evidence that an already-running process received new environment values. [Deployment update behavior](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#updating-a-deployment).

## Verify the value after injection

Generate one identifiable request from the new Pod and inspect its resource at the SDK export boundary or a controlled Collector debugging endpoint. Compare the same record after any resource, transform, or Kubernetes-attribute processors and finally in the backend. A detailed debug exporter can help inspect received telemetry, but use it briefly and account for the data it writes to logs. [Collector troubleshooting](https://opentelemetry.io/docs/collector/troubleshooting/).

If the admitted configuration is already wrong, investigate injection inputs and the Operator version. If the SDK emits the intended value but the backend shows another, continue downstream. Keep the final attribute in one deliberate configuration source where practical, and remove stale competing values so the next upgrade has fewer hidden assumptions.
