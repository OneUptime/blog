# How to Account for Readiness initialDelaySeconds After a Startup Probe Succeeds

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Monitoring, Troubleshooting

Description: Diagnose readiness timing after startup success by separating the container-start clock, startup gate, probe execution, and reported readiness.

A startup endpoint returns success, but the Pod remains unready. Adding the startup duration to `readinessProbe.initialDelaySeconds` seems like an easy explanation. That calculation can be wrong: you need to know which clock the kubelet uses, whether readiness has actually run, and whether its checks passed.

Use the running node's kubelet version and a timeline from one container instance. A Pod's creation timestamp includes scheduling and image-pull time, so it is the wrong starting point for this investigation.

## Separate the two gates

The [rolling probe documentation](https://kubernetes.io/docs/concepts/workloads/pods/probes/#configuration-fields) describes readiness delays as beginning after startup success. However, the [upstream v1.35.0 probe worker](https://github.com/kubernetes/kubernetes/blob/v1.35.0/pkg/kubelet/prober/worker.go#L287-L303) checks elapsed time since `state.running.startedAt`, then separately checks whether the container has passed its startup gate. It does not start a new initial-delay timer when startup succeeds.

For that implementation, readiness becomes eligible only after **both** conditions hold. With a container starting at time zero:

| Readiness initial delay | Startup gate clears | Earliest eligibility |
| --- | --- | --- |
| 45 seconds | 12 seconds | 45 seconds |
| 45 seconds | 70 seconds | 70 seconds |

These are eligibility bounds, not promised request times. Worker scheduling and status propagation still matter. This is a source-based explanation for the pinned build, not a claim that every vendor release behaves identically. When documentation and an observed timeline differ, inspect the implementation matching the node rather than treating the prose as a stopwatch.

## Inspect the admitted Pod and its node

Replace these example identifiers with a scheduled, running Pod and its application container. The commands require `kubectl`, `jq`, and read access to the Pod and node:

```bash
NS=default
POD=checkout-7c9d6f8b5f-example
CONTAINER=app

kubectl get pod "$POD" -n "$NS" -o json > probe-pod.json

jq --arg name "$CONTAINER" '{
  uid: .metadata.uid,
  node: .spec.nodeName,
  probes: [.spec.containers[] | select(.name == $name) |
    {startupProbe, readinessProbe}],
  status: [.status.containerStatuses[]? | select(.name == $name) |
    {containerID, restartCount, started, ready,
     runningSince: .state.running.startedAt}]
}' probe-pod.json

NODE=$(jq -r '.spec.nodeName' probe-pod.json)
kubectl get node "$NODE" \
  -o jsonpath='{.status.nodeInfo.kubeletVersion}{"\n"}'
```

Inspect the admitted Pod, because an injector or chart may have supplied settings absent from the manifest you remember editing. Select the application container by name, particularly when sidecars have their own probes.

The Pod API distinguishes the running state's `startedAt` timestamp from the Boolean `started` status. Keep `containerID` and `restartCount` with the snapshot: a restart gives you a different container-start clock. [Pod API reference](https://kubernetes.io/docs/reference/kubernetes-api/core/pod-v1/).

## Observe startup and readiness separately

During a staging rollout, watch the selected container:

```bash
kubectl get pod "$POD" -n "$NS" -w -o json |
  jq --unbuffered --arg name "$CONTAINER" '{
    observedAt: (now | todateiso8601),
    uid: .metadata.uid,
    status: [.status.containerStatuses[]? | select(.name == $name) |
      {containerID, restartCount, started, ready,
       runningSince: .state.running.startedAt}]
  }'
```

`observedAt` is the client's observation time, not an exact kubelet transition timestamp. The command preserves `false` and missing values instead of turning them into a success-looking default. Stop the watch with Ctrl-C. [kubectl get](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_get/) and [jq streaming options](https://jqlang.org/manual/).

In another terminal, collect application output:

```bash
kubectl logs "$POD" -n "$NS" -c "$CONTAINER" \
  --timestamps --since=10m
```

Before the test, configure the application to record startup completion and requests to its startup/readiness endpoints, including response status. `kubectl logs` displays existing container logs; it does not automatically create access logs for probes. Keep clocks aligned and use request paths to distinguish the two checks. [kubectl logs](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/).

Now distinguish three cases: readiness has not been attempted; readiness requests are failing; or successful requests have not yet produced the readiness status you observed. In v1.35.0, the [probe manager](https://github.com/kubernetes/kubernetes/blob/v1.35.0/pkg/kubelet/prober/prober_manager.go#L309-L350) uses cached results to update container readiness and can trigger an additional readiness attempt. API observations are therefore not a perfect execution trace.

## Remove an unnecessary delay, not a required readiness condition

If the startup probe already covers initialization, this **container-spec fragment** removes a redundant readiness delay:

```yaml
startupProbe:
  httpGet:
    path: /startup
    port: 8080
  periodSeconds: 5
  failureThreshold: 60
readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 0
  periodSeconds: 5
  timeoutSeconds: 2
  successThreshold: 1
  failureThreshold: 3
```

The application must implement both endpoints. Setting the delay to zero permits checks after the startup gate; it does not make a failing readiness endpoint succeed. If the service needs warm-up after initialization, represent that state in `/ready` rather than assuming a fixed post-startup pause. Kubernetes continues readiness checks after failures and may probe more frequently while a container is unready. [Probe configuration and results](https://kubernetes.io/docs/concepts/workloads/pods/probes/).

Roll out the changed workload template in staging and repeat the timeline capture. Keep the old configuration available for rollback. Compare the first readiness request, its first success, and the observed Ready state—not just the time when the startup endpoint first returned 200.
