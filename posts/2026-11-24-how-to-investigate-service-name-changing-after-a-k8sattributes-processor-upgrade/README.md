# How to Investigate service.name Changing After a k8sattributes Processor Upgrade

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Kubernetes, Troubleshooting

Description: Locate unexpected service-name changes across Kubernetes metadata extraction, check the annotation-precedence regression, and verify a Collector upgrade with controlled telemetry.

After a Collector upgrade, a service can suddenly appear under its Kubernetes application label instead of its intended OpenTelemetry name. Before changing every dashboard, find the boundary where the identity changed. An SDK resource, an injected environment variable, Kubernetes metadata extraction, and a later transformation can all contribute to the final result.

There is also a specific historical regression worth checking. Upstream issue [47534](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/47534) reports that version 0.146.0 reversed annotation-versus-label precedence when extracting `service.name`. The fix is listed in the [0.151.0 release notes](https://github.com/open-telemetry/opentelemetry-collector-contrib/releases/tag/v0.151.0). That is a diagnostic version boundary, not a recommendation to deploy an old release today.

## Capture the input before changing configuration

Record the old and new Collector image digests, mounted configuration, startup arguments, and relevant feature gates. A Helm chart upgrade can change both the binary and generated configuration, so comparing chart versions alone leaves an important variable uncontrolled.

Send one identifiable test span and inspect its resource before Kubernetes enrichment. A temporary isolated pipeline with a detailed debug exporter is useful for controlled test data. Keep the trace ID so you can compare the same span after processing. Detailed output can contain application data; use synthetic requests and remove the diagnostic output afterward. [Collector troubleshooting](https://opentelemetry.io/docs/collector/troubleshooting/).

Check whether the incoming resource already contains a nonempty `service.name`. In the processor's implementation, extracted values fill missing or empty resource attributes; they do not replace an existing nonempty value. Even `unknown_service:...` is a nonempty value. If the input already carries the unexpected name, investigate the SDK, Operator injection, or an earlier processor first. [Resource enrichment implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.151.0/processor/k8sattributesprocessor/processor.go).

## Inspect the Pod that actually produced the telemetry

Use the running Pod, not only the Deployment's metadata. Replace these example names; the command requires `kubectl` and `jq`:

```bash
kubectl get pod checkout-7c8b9d6f5f-abcde -n staging -o json |
  jq '.metadata | {
    uid,
    annotation: .annotations["resource.opentelemetry.io/service.name"],
    instance: .labels["app.kubernetes.io/instance"],
    name: .labels["app.kubernetes.io/name"]
  }'
```

For example, an annotation of `checkout-api` and a name label of `checkout-chart` intentionally give the test two distinguishable candidates. Check the instance label too: the semantic-convention recommendation puts it ahead of the name label. The annotation comes before both; workload and Pod identities provide later fallback candidates. These are recommendations for deriving service identity, not a promise that every SDK reads Kubernetes labels. [Kubernetes attribute recommendations](https://opentelemetry.io/docs/specs/semconv/non-normative/k8s-attributes/).

Compare the Pod UID with the resource's `k8s.pod.uid`. If association points to the wrong Pod, fixing precedence will still produce the wrong service. Connection-based association needs the original Pod connection context; a gateway behind another Collector may instead need an explicitly supplied Pod UID or IP. [Kubernetes attributes processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.151.0/processor/k8sattributesprocessor/README.md).

## Isolate extraction from the rest of the pipeline

This configuration fragment uses the `k8s_attributes` component name documented for 0.151.0. Merge it into a staging Collector that already has an OTLP receiver, debug exporter, and Kubernetes API permissions:

```yaml
processors:
  k8s_attributes/identity:
    auth_type: serviceAccount
    passthrough: false
    extract:
      otel_annotations: true
      metadata:
        - k8s.pod.uid
        - k8s.pod.name
        - service.name
    pod_association:
      - sources:
          - from: resource_attribute
            name: k8s.pod.uid

service:
  pipelines:
    traces/identity:
      receivers: [otlp]
      processors: [k8s_attributes/identity]
      exporters: [debug]
```

The test resource must carry the real workload Pod UID. A missing UID will not fall back to connection matching in this deliberately narrow configuration. Confirm the component name supported by each tested distribution; older configurations commonly use `k8sattributes`. The versioned [factory](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.151.0/processor/k8sattributesprocessor/factory.go) registers the deprecated alias as well.

Run the same synthetic input through the previous binary and the proposed replacement, preserving metadata and extraction settings. Use three cases:

| Input resource | Pod metadata | Expected check |
| --- | --- | --- |
| No `service.name` | Different annotation and label values | Annotation wins in the corrected implementation |
| Empty `service.name` | Same metadata | Annotation supplies the name |
| Explicit `service.name: sdk-checkout` | Same metadata | Existing SDK identity remains |

Do not remove service names from production telemetry merely to reproduce the first case. Construct a separate test payload. Upstream's [fix](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/47536) restores the order in which labels and annotations populate the cached Pod attributes; it does not turn enrichment into unconditional resource replacement.

## Verify the complete route

Once the isolated result is correct, restore the normal processors one at a time and compare the resource again. A later resource or transform processor can still rename it. Verify traces, logs, and metrics through their own pipelines, then check backend grouping and queries for the expected identity.

Keep the controlled cases as upgrade acceptance checks. If a proposed release fails them, retain the evidence and choose a release containing the verified correction. Historical data under the old name remains historical data; confirm the forward path before deciding how dashboards should bridge the transition.
