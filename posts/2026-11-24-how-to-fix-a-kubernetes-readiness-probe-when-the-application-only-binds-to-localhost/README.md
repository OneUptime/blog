# How to Fix a Kubernetes Readiness Probe When the Application Only Binds to localhost

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Monitoring, Troubleshooting

Description: Diagnose a loopback-only application listener, bind it to the Pod network, and verify that Kubernetes readiness checks can reach the intended endpoint.

A readiness probe reports `connection refused`, but running `curl http://127.0.0.1:8080/ready` inside the container succeeds. Before increasing probe delays, compare the address that works with the address Kubernetes actually probes.

For a normal Pod using its own network namespace, an HTTP probe goes from the kubelet to the Pod IP by default. An application listening only on `127.0.0.1` does not accept connections addressed to that Pod IP. This guide uses an IPv4 HTTP endpoint on port 8080; substitute your actual port and path. [Kubernetes HTTP probe behavior](https://kubernetes.io/docs/concepts/workloads/pods/probes/#http-probes).

## Confirm the destination and listener

Set these values to the affected workload, then inspect the admitted Pod rather than relying only on a local manifest:

```bash
namespace=app
pod=replace-with-affected-pod
container=api

kubectl get pod "$pod" -n "$namespace" -o yaml
kubectl describe pod "$pod" -n "$namespace"
kubectl logs "$pod" -n "$namespace" -c "$container" --tail=100
```

Find the failing readiness probe, its resolved port, and the address in the event message. Check startup logs for the listener address. If the image includes `ss`, inspect listening TCP sockets:

```bash
kubectl exec "$pod" -n "$namespace" -c "$container" -- ss -lnt
```

A listener such as `127.0.0.1:8080` is the clue. A declared `containerPort: 8080` does not start a listener or change the address chosen by the server. The actual process configuration controls that. [Pod container-port API](https://kubernetes.io/docs/reference/kubernetes-api/core/pod-v1/).

Do not install troubleshooting packages into a production container just to obtain `ss`. Use its startup logs or an approved diagnostic container in the Pod's network namespace. Containers in a Pod share networking, including loopback; a separate debug Pod does not share that loopback address. [Pod networking](https://kubernetes.io/docs/concepts/workloads/pods/#pod-networking).

## Compare loopback with the Pod IP

If the application container includes curl, run both requests from that same container:

```bash
pod_ip=$(kubectl get pod "$pod" -n "$namespace" \
  -o jsonpath='{.status.podIP}')

kubectl exec "$pod" -n "$namespace" -c "$container" -- \
  curl --noproxy '*' --fail --silent --show-error --max-time 3 \
  http://127.0.0.1:8080/ready

kubectl exec "$pod" -n "$namespace" -c "$container" -- \
  curl --noproxy '*' --fail --silent --show-error --max-time 3 \
  "http://${pod_ip}:8080/ready"
```

`--noproxy '*'` prevents proxy environment settings from changing this direct comparison. The timeout bounds the diagnostic request, and `--fail` makes HTTP error responses visible through the exit status. [curl options](https://curl.se/docs/manpage.html).

Loopback success plus Pod-IP refusal, together with a loopback-only socket, strongly identifies the binding problem. If both fail, investigate the process, port, and endpoint first. If both succeed, investigate the node-to-Pod path and any probe rewriting instead. A request originating inside the Pod does not reproduce every part of the kubelet's network path.

## Change the server's bind address

For example, Uvicorn defaults to `127.0.0.1`. An existing ASGI application named `app` in `main.py` can listen on all IPv4 interfaces with:

```bash
uvicorn main:app --host 0.0.0.0 --port 8080
```

Uvicorn also supports `UVICORN_HOST`, but command-line arguments take precedence. Inspect the actual container command before assuming that changing an environment variable fixed the listener. [Uvicorn socket-binding and configuration documentation](https://github.com/Kludex/uvicorn/blob/main/docs/settings.md).

Keep the readiness probe pointed at the application port. This is a fragment for the existing container specification, not a complete Deployment:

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

Leave `httpGet.host` unset. Setting it to `127.0.0.1` does not direct the kubelet into an ordinary Pod's loopback namespace. Kubernetes documents a separate exception for Pods deliberately using `hostNetwork: true`; enabling host networking is not necessary for this fix. Likewise, switching to an exec probe that curls loopback can hide a listener that still cannot receive normal Pod-IP traffic.

For an IPv6 listener, choose an appropriate IPv6 bind address, such as Uvicorn's supported `::`, and use bracketed IPv6 addresses in manual HTTP URLs. Verify the listener and Pod address family rather than assuming an IPv4 wildcard covers both.

## Verify the replacement Pod

Apply the listener change through your normal workload deployment process. Select the replacement Pod, repeat the socket and Pod-IP checks, then wait for its current Ready condition:

```bash
pod=replace-with-new-pod
kubectl wait -n "$namespace" --for=condition=Ready \
  "pod/$pod" --timeout=120s
```

The wait command observes the Pod condition; it does not repair a failed probe. If it times out, inspect each container and the new events. [kubectl wait reference](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_wait/).

Finally, test the application's normal Service path. A reachable readiness endpoint confirms one part of recovery; the intended requests still need to reach the correct application listener and receive valid responses.
