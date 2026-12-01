# How to Fix HTTP-to-HTTPS Scheme Mismatches in Kubernetes Readiness Probes

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Monitoring, Troubleshooting

Description: Diagnose readiness-probe protocol mismatches by checking the Pod listener, separating Ingress TLS from backend HTTP, and aligning the probe scheme and port.

A public HTTPS URL can work while the application's readiness probe fails with an error such as `server gave HTTP response to HTTPS client`. The public URL and the probe may reach different listeners. Changing timeouts will not make a plaintext listener speak TLS.

Start with the connection the kubelet actually makes, then match the probe to that listener.

## Identify where TLS ends

In a common deployment, the client uses HTTPS to reach an Ingress controller, and the controller forwards HTTP to the application. The standard Ingress TLS model assumes termination at the ingress point, with plaintext traffic toward the Service and Pods. Controllers can support other arrangements, so inspect your actual configuration. [Ingress TLS documentation](https://kubernetes.io/docs/concepts/services-networking/ingress/#tls).

For example, this is a valid arrangement:

```text
Browser -- HTTPS:443 --> Ingress -- HTTP:8080 --> application Pod
Kubelet ------------------------- HTTP:8080 --> application Pod
```

The probe normally connects directly to the Pod IP. It does not inherit the public URL's protocol or pass through the Ingress. `httpGet.scheme` defaults to `HTTP`; setting it to `HTTPS` makes the probe use TLS. [HTTP probe behavior](https://kubernetes.io/docs/concepts/workloads/pods/probes/#http-probes).

Do not infer the protocol from a port number or a port name such as `https`. Confirm the listener's application configuration, startup logs, and actual response.

## Inspect the admitted Pod

Replace these example names with your namespace and failing Pod. Inspect the running object, since generated configuration or admission changes can differ from the manifest you edited:

```bash
kubectl -n payments get pod checkout-7d9b8c5f6-x2abc -o yaml
kubectl -n payments describe pod checkout-7d9b8c5f6-x2abc
```

For the affected container, note the probe's `scheme`, `port`, `path`, and any `host` override. If the port is named, resolve it against that container's declared ports. Check the current failure message and which revision created the Pod. [`kubectl get`](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_get/) supports YAML output for inspecting the stored object.

An HTTPS-client/HTTP-server message suggests TLS was attempted against a plaintext endpoint. A reset, timeout, or handshake error is less specific: retain the full error and inspect the server logs before changing the scheme.

## Compare both protocols at the listener

If the application image includes curl, run the following commands separately. Substitute the actual container name and listener port:

```bash
kubectl -n payments exec checkout-7d9b8c5f6-x2abc -c app -- \
  curl --noproxy '*' --verbose --max-time 3 \
  http://127.0.0.1:8080/readyz

kubectl -n payments exec checkout-7d9b8c5f6-x2abc -c app -- \
  curl --noproxy '*' --verbose --max-time 3 --insecure \
  https://127.0.0.1:8080/readyz
```

The explicit container selection avoids testing the wrong sidecar. [`kubectl exec` reference](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_exec/).

These loopback requests isolate listener behavior; they do not prove node-to-Pod reachability. If curl is absent, use an approved diagnostic container or environment that can reach the Pod IP rather than installing tools into the production image.

The diagnostic `--insecure` skips certificate verification while still requiring a TLS handshake. It cannot turn an HTTP server into an HTTPS server. Do not follow redirects during this comparison: inspect the first status and any `Location` header. `--max-time` bounds each request, and `--noproxy '*'` avoids routing this local test through a configured proxy. [curl options](https://curl.se/docs/manpage.html).

If HTTP returns the expected readiness response while HTTPS fails before an HTTP response arrives, a plaintext listener is likely. If HTTPS reaches the application, inspect its status and body separately; a `503` is an application-readiness result, not a protocol mismatch.

## Change the probe to match the application

For the plaintext backend shown above, use this fragment under the application container in the workload's Pod template:

```yaml
readinessProbe:
  httpGet:
    path: /readyz
    port: 8080
    scheme: HTTP
  periodSeconds: 5
  timeoutSeconds: 2
  failureThreshold: 3
```

If the Pod itself serves TLS on a different listener, match both fields instead:

```yaml
readinessProbe:
  httpGet:
    path: /readyz
    port: 8443
    scheme: HTTPS
  periodSeconds: 5
  timeoutSeconds: 2
  failureThreshold: 3
```

These are alternatives, not instructions to enable a new application listener. Keep your established timing values unless you are separately investigating timing failures. An HTTPS probe skips certificate verification, but the server must still support the TLS connection. [Probe configuration reference](https://kubernetes.io/docs/concepts/workloads/pods/probes/#probe-mechanism-details).

Deploy the corrected template through your normal release process. Watch the rollout, then inspect the new Pod's probe and current readiness:

```bash
kubectl -n payments rollout status deployment/checkout --timeout=120s
kubectl -n payments get pods -l app=checkout
```

[`rollout status`](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_rollout/kubectl_rollout_status/) watches rollout progress. Confirm that new failures have stopped; old events can remain visible. Finally, test the public HTTPS path separately. A corrected readiness probe and a working Ingress route are two checks of different connections.
