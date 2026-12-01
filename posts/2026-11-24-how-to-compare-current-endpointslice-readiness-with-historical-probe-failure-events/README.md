# How to Compare Current EndpointSlice Readiness with Historical Probe Failure Events

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Monitoring, Troubleshooting

Description: Compare Pod and EndpointSlice state with probe Event timestamps and object UIDs to distinguish an active readiness failure from an earlier incident.

A Pod can be running and ready while `kubectl describe` still shows a readiness-probe failure. The warning records an earlier observation; it is not a live readiness indicator. Conversely, finding the Pod IP in an EndpointSlice does not prove that the endpoint is ready for ordinary Service traffic.

Investigate both questions separately: what is Kubernetes reporting now, and what happened before? The workflow below assumes a Service whose selector targets Pods managed by the standard EndpointSlice controller. It requires `kubectl`, `jq`, and permission to read Pods, Services, EndpointSlices, and Events.

## Capture the current Pod identity and state

Use the actual namespace, Pod name, and Service name. Run these commands in a scratch directory because they save diagnostic snapshots:

```bash
namespace=production
pod=checkout-7d9f9c9c8b-abcde
service=checkout

date -u '+%Y-%m-%dT%H:%M:%SZ'
kubectl get pod "$pod" -n "$namespace" -o json > pod.json
kubectl get service "$service" -n "$namespace" -o json > service.json
pod_uid=$(jq -r '.metadata.uid' pod.json)

jq '{uid: .metadata.uid, phase: .status.phase,
     deleting: .metadata.deletionTimestamp,
     conditions: [.status.conditions[]? |
       select(.type == "Ready" or .type == "ContainersReady") |
       {type, status, lastTransitionTime, reason, message}]}' pod.json
```

Read the `Ready` condition, not just the phase or the `Running` text in a table. Readiness failures do not themselves restart the container, and readiness checks continue so that the Pod can recover. [Probe behavior](https://kubernetes.io/docs/concepts/workloads/pods/probes/).

A warning can also describe a failure that never reached the configured consecutive-failure threshold. Inspect `.spec.containers[].readinessProbe` in `pod.json` before assuming that every warning caused a readiness transition.

Keep the UID with your investigation. A replacement Pod can reuse a name, particularly with a StatefulSet, but it has a different UID. Comparing by name alone can mix an old object's incident with its replacement's state. [Object identities](https://kubernetes.io/docs/concepts/overview/working-with-objects/names/#uids).

## Inspect the matching endpoint conditions

Fetch all slices associated with the Service, then select references to this exact Pod:

```bash
kubectl get endpointslices.discovery.k8s.io -n "$namespace" \
  -l "kubernetes.io/service-name=$service" -o json > slices.json

jq --arg uid "$pod_uid" '
  [.items[] as $slice | $slice.endpoints[]? |
   select(.targetRef.uid == $uid) |
   {slice: $slice.metadata.name, addresses, conditions,
    pod: .targetRef.name, uid: .targetRef.uid}]
' slices.json

jq '{selector: .spec.selector,
     publishNotReadyAddresses: .spec.publishNotReadyAddresses}' service.json
```

An endpoint can remain listed with `ready: false`. Do not equate address membership with readiness, or inspect only the first slice. Multiple slices can exist for one Service. The Service label and endpoint references provide the association. [EndpointSlice API](https://kubernetes.io/docs/reference/kubernetes-api/discovery/endpoint-slice-v1/).

Interpret the raw conditions together. For Pod-backed endpoints, `serving` follows Pod readiness, while `terminating` records termination. Normally, `ready` combines serving with not terminating. A Service with `publishNotReadyAddresses: true` is an important exception: its endpoint `ready` condition is forced true. [EndpointSlice conditions](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/#conditions).

The filter deliberately prints the condition object unchanged. Preserve `false`, missing fields, and `null` while diagnosing; a convenience fallback can hide the difference. If no endpoint matches, check the Service selector, Pod labels, and slice ownership. For manually managed endpoints without Pod references, this UID-based filter is not applicable.

## Put the warning on a timeline

Read core/v1 Events explicitly and filter by the same UID:

```bash
kubectl get --raw "/api/v1/namespaces/$namespace/events" > events.json

jq --arg uid "$pod_uid" '
  [.items[] | select(.involvedObject.uid == $uid) |
   {reason, message,
    firstObserved: (.eventTime // .firstTimestamp),
    lastObserved: (.series.lastObservedTime // .lastTimestamp // .eventTime),
    count: (.series.count // .count)}]
' events.json
```

`--raw` uses the configured Kubernetes transport; it is not an unauthenticated API request. [kubectl get reference](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_get/).

Read the message to distinguish readiness, liveness, and startup failures. An aggregated Event can have several occurrences: its first timestamp does not tell you when the most recent failure happened. The filter prefers a series' last observation when present, then the legacy last timestamp. Events are retained for a limited time and are best-effort evidence, so an empty result does not prove that no failure occurred. [Event fields and guarantees](https://kubernetes.io/docs/reference/kubernetes-api/core/event-v1/).

## Resolve the apparent contradiction

Use the snapshots to choose the next investigation:

| Observation | Next step |
| --- | --- |
| Old failure, current Pod ready, matching endpoint ready | Check application logs around the old timestamp; the Pod may have recovered. |
| New failures and Pod not ready | Inspect the configured readiness check and its failing dependency. |
| Pod not ready but endpoint ready | Check `publishNotReadyAddresses`, object identity, termination, and slice management. |
| Pod ready but endpoint not ready | Check deletion state and re-read the objects before diagnosing controller lag. |

These API reads are separate observations, not an atomic snapshot. Repeat them if the workload is changing, noting collection times and confirming the UID again. A condition's `lastTransitionTime` describes its latest state transition, not every individual probe attempt. [Pod condition fields](https://kubernetes.io/docs/reference/kubernetes-api/core/pod-v1/).

Finally, verify the real request path if traffic still fails. EndpointSlice state describes control-plane intent; it does not prove that every proxy has applied an update or that an application request succeeds. Preserve the original snapshots before changing probes, restarting Pods, or dismissing the warning as stale. They let you explain both the earlier failure and the current state without treating either as the whole story.
