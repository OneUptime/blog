# How to Test What Happens to Existing Connections When a Pod Becomes Unready

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Monitoring, Troubleshooting

Description: Isolate a readiness failure from Pod termination, compare existing and fresh connections, and verify the behavior of your actual Kubernetes traffic path.

An unready Pod can still answer requests on an established connection. Readiness controls endpoint eligibility; it is not an application-level command to close sockets. For example, iptables-based Service routing tracks established TCP flows separately from choosing a new backend. Test your actual path before deciding that continued requests mean the probe is broken. [Kubernetes connection-tracking explanation](https://kubernetes.io/blog/2019/03/29/kube-proxy-subtleties-debugging-an-intermittent-connection-reset/).

The useful experiment changes readiness while leaving the process alive. Deleting the Pod or calling a shutdown endpoint introduces another cause of connection closure. Kubernetes treats readiness failure and Pod termination as different control paths. [Probe behavior](https://kubernetes.io/docs/concepts/workloads/pods/probes/) and [Pod termination](https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/).

## Prepare a reversible test

Use an isolated test Deployment with two healthy replicas and a normal ClusterIP Service. Keep `publishNotReadyAddresses` false. Start without an ingress or mesh, then repeat through the production-equivalent path. A headless Service, direct Pod-IP request, and `kubectl port-forward` are different paths and cannot establish ordinary ClusterIP routing behavior. [Service types](https://kubernetes.io/docs/concepts/services-networking/service/).

Your test application should support HTTP/1.1 keep-alive and expose a small `/whoami` response containing its Pod name. Log a server-side connection identifier too, especially when testing proxies that reuse upstream connections. Ensure server idle timeouts leave enough time to perform the experiment.

For this disposable workload, replace its readiness check with this container-spec fragment:

```yaml
readinessProbe:
  exec:
    command: ["test", "!", "-f", "/tmp/probe-unready"]
  periodSeconds: 2
  timeoutSeconds: 1
  failureThreshold: 1
  successThreshold: 1
```

The image must contain `test`, `touch`, and `rm`, and the container user must be able to write the flag file. This is a test switch, not a production health check. Apply it before opening connections and wait until the resulting rollout finishes. Leave liveness independent and healthy. An exec probe succeeds on exit status zero; failed readiness leaves the container running. [Readiness configuration](https://kubernetes.io/docs/concepts/workloads/pods/probes/#configuration-fields).

## Establish one connection before the failure

Run this as `keepalive.py` from a client that can reach the ClusterIP Service. Pass its DNS name and port, for example `python3 keepalive.py app.probe-lab.svc.cluster.local 8080`. The Service port must match your actual Service.

```python
import http.client
import sys

class ObservedConnection(http.client.HTTPConnection):
    connects = 0

    def connect(self):
        self.connects += 1
        super().connect()

conn = ObservedConnection(sys.argv[1], int(sys.argv[2]), timeout=10)

def request(label):
    conn.request("GET", "/whoami")
    if conn.connects != 1:
        raise RuntimeError("Connection reopened; original-connection test ended")
    response = conn.getresponse()
    body = response.read().decode("utf-8", errors="replace")
    print(label, response.status, body, flush=True)

try:
    request("before")
    input("Make that Pod unready, verify EndpointSlice state, then press Enter: ")
    request("after")
finally:
    conn.close()
```

Reading the entire response permits reuse. Counting `connect()` calls prevents a silently reopened connection from being mistaken for the original one. A disconnect or timeout is a result to investigate; do not add automatic retries to this test. [Python HTTP connection API](https://docs.python.org/3/library/http.client.html#httpconnection-objects).

## Flip only the selected Pod's readiness

In another terminal, set `POD` to the Pod named by the first response. Replace the namespace, container, and Service names with your test workload's values:

```bash
NS=probe-lab
POD=replace-with-response-pod-name
CONTAINER=app
SERVICE=app

kubectl get pod -n "$NS" "$POD" -o yaml > before-pod.yaml
kubectl exec -n "$NS" "$POD" -c "$CONTAINER" -- touch /tmp/probe-unready
kubectl wait -n "$NS" --for=condition=Ready=false "pod/$POD" --timeout=30s
kubectl get endpointslices -n "$NS"   -l "kubernetes.io/service-name=$SERVICE" -o yaml
```

Match the endpoint's `targetRef.uid` to the selected Pod's UID, not just its name. Wait until its `ready` condition is false; the Pod condition and endpoint update are separate observations. Keep the other replica ready. Record the UID, deletion timestamp, and restart counts again to confirm no replacement, termination, or restart occurred. [EndpointSlice conditions](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/#conditions).

Now resume the paused client. In parallel, send fresh requests using separate client processes through the same address. Compare responding Pod names after routing has converged. A fresh connection should avoid the unready endpoint on a normal Service path; the original connection may still reach it.

## Interpret and restore

If the old connection survives while fresh connections avoid the Pod, readiness is influencing selection without closing that connection. If both fail, inspect server logs, proxy health policies, and timeouts. If fresh requests still reach it, check endpoint propagation, Service settings, and whether traffic bypasses the Service.

With an ingress, a new client connection does not necessarily create a new upstream connection. Correlate backend connection IDs. Repeat WebSocket and gRPC tests with their real clients and record reconnects or new streams separately from existing streams.

Restore the flag and verify recovery:

```bash
kubectl exec -n "$NS" "$POD" -c "$CONTAINER" -- rm -f /tmp/probe-unready
kubectl wait -n "$NS" --for=condition=Ready "pod/$POD" --timeout=30s
```

Recheck EndpointSlices and fresh requests. Only after this isolated test should you test graceful shutdown: readiness withdrawal, protocol-level draining, and process exit are separate behaviors that need separate evidence. The command forms above follow the official [kubectl exec](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_exec/) and [kubectl wait](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_wait/) references.
