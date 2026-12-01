# How to Correct a Readiness Probe That Uses a Service NodePort Instead of the Container Port

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Monitoring, Troubleshooting

Description: Diagnose a readiness probe pointed at a Service NodePort, select the application's actual health-check port, and verify the corrected Pod and Service configuration.

Your application listens on port 8080, its Service exposes port 80, and external clients connect to a node on port 30080. Copying `30080` into the readiness probe looks reasonable, but it sends the check to the wrong socket.

For a normal Pod with an HTTP probe and no custom `host`, the kubelet connects directly to the Pod IP. It does not look up the Service and translate its NodePort into a container port. A probe configured with `port: 30080` therefore requests `PodIP:30080`, even though the application listens on `PodIP:8080`. [HTTP probe behavior](https://kubernetes.io/docs/concepts/workloads/pods/probes/#http-probes).

## Map the ports before changing anything

For this example, the three Service-related values have different jobs:

| Setting | Example | Purpose |
| --- | --- | --- |
| Application listener | `8080` | Socket accepting requests inside the Pod |
| Service `port` | `80` | Port clients use with the Service address |
| Service `targetPort` | `8080` or a container port name | Destination selected for Service traffic |
| Service `nodePort` | `30080` | Node-level entry point for the Service |

The Service mapping is separate from the readiness probe. [Kubernetes Service documentation](https://kubernetes.io/docs/concepts/services-networking/service/).

Do not classify a port as wrong just because its number is large. An application could genuinely listen on 30080. The mistake is selecting the Service's external entry point without checking the health endpoint's actual listener.

## Inspect the admitted Pod and its Service

Replace these values with the affected workload. Inspect the running Pod, since admission components or rendered Helm values can change what was originally authored:

```bash
namespace=app
pod=replace-with-affected-pod
container=api
service=api

kubectl get pod "$pod" -n "$namespace" -o yaml
kubectl get service "$service" -n "$namespace" -o yaml
kubectl describe pod "$pod" -n "$namespace"
```

Compare `readinessProbe.httpGet.port` with the Service's `port`, `targetPort`, and `nodePort`. In the failure events, look at the destination address and port. A connection refusal at the Pod IP on 30080, combined with an application listener on 8080, identifies the mismatch more precisely than the generic `Unhealthy` event reason. [kubectl output options](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_get/).

Check application startup logs or, if the image already includes `ss`, inspect its sockets:

```bash
kubectl exec "$pod" -n "$namespace" -c "$container" -- ss -lnt
```

The container selection matters in a multi-container Pod. If `ss` is unavailable, use existing logs or your approved diagnostic tooling rather than assuming the declared `containerPort` proves that a server is listening. [kubectl exec](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_exec/).

Declaring `containerPort` does not create or reconfigure the application's listener. It provides port metadata, including names that other configuration can reference. [Container ports in the Pod API](https://kubernetes.io/docs/reference/kubernetes-api/core/pod-v1/).

## Point readiness at the health endpoint

Update the owning workload's Pod template through its normal deployment configuration. This fragment belongs inside the existing application container specification:

```yaml
ports:
  - name: http
    containerPort: 8080
readinessProbe:
  httpGet:
    path: /ready
    port: http
  periodSeconds: 5
  timeoutSeconds: 2
```

Here `http` resolves to the container's named port, not a Service port name. A numeric `port: 8080` is also valid. Kubernetes supports named ports for HTTP and TCP probes; native gRPC probes require a numeric port. [Named probe ports](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#use-a-named-port).

The existing NodePort Service can retain its external entry point. For example, its port mapping can remain:

```yaml
spec:
  ports:
    - name: web
      port: 80
      targetPort: http
      nodePort: 30080
```

This is a fragment of the existing Service, not a complete manifest. Preserve its type, selector, and other settings. The Service port name `web` and container port name `http` do not need to match; `targetPort` makes the connection explicit.

If the application serves health checks on a separate management port, use that listener for the probe. Do not blindly copy `targetPort` either. Increasing failure thresholds cannot repair a wrong destination, and pointing the probe at a Service could test another replica rather than the intended Pod.

## Verify the replacement Pod

After deployment, choose the new Pod and inspect its probe again. Then wait for its current Ready condition:

```bash
pod=replace-with-new-pod
kubectl wait -n "$namespace" --for=condition=Ready \
  "pod/$pod" --timeout=120s
```

A timeout means further diagnosis is needed; the command does not change readiness. Check the current events for the corrected destination, then investigate the endpoint path, HTTP scheme, listener address, or application response if failures continue. [kubectl wait](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_wait/).

Finally, test ordinary client requests through the Service and inspect its EndpointSlices if routing still fails. A corrected probe and a working Service are separate checks; selectors and `targetPort` must still select the intended application endpoints. [EndpointSlice inspection](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/).
