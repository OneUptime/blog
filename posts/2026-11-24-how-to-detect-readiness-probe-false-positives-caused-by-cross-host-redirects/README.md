# How to Detect Readiness Probe False Positives Caused by Cross-Host Redirects

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Monitoring, Troubleshooting

Description: Detect HTTP readiness probes that pass after a cross-host redirect, inspect the first response, and verify a direct readiness endpoint that fails correctly.

A Pod can appear ready even though its readiness URL redirects to a login page or canonical website. The kubelet does not follow HTTP probe redirects to a different hostname. Instead, it treats that probe as successful and records a `ProbeWarning` event. A green readiness result therefore does not prove that the destination page was reachable or that your application's readiness logic ran. [Kubernetes redirect handling](https://kubernetes.io/docs/concepts/workloads/pods/probes/#redirect-handling).

This guide concerns native `httpGet` readiness probes. An exec probe running curl has a different decision path: Kubernetes evaluates the command's exit status.

## Inspect the admitted probe and its warnings

Replace the namespace and Pod name with your application's values:

```bash
kubectl get pod -n apps app-pod -o yaml
kubectl events -n apps --for pod/app-pod --types=Warning
```

Read the affected container's `readinessProbe.httpGet`, not only the Deployment template. Record its path, scheme, port, optional connection host, and headers. Also check whether a sidecar or admission webhook rewrote the probe. The admitted Pod is the configuration to investigate.

Look for `ProbeWarning` and a message containing `Probe terminated redirects`. The [kubectl events reference](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_events/) documents filtering events by resource and type. Event text is a clue, not enough to identify the redirect destination; inspect the actual response next.

The distinction between a warning and failure is intentional. In the [Kubernetes v1.35 kubelet implementation](https://github.com/kubernetes/kubernetes/blob/v1.35.0/pkg/kubelet/prober/prober.go), the warning branch records an event and returns a successful probe result. Other readiness conditions can still keep the Pod unready, so interpret the warning alongside the current Pod state.

## Capture the first response without following it

Run the following example from an approved diagnostic environment that can reach the Pod IP. Replace the example IPv4 address, port, path, and Host header with the admitted probe's values; omit the custom header if the probe does not set one:

```bash
curl -q --silent --show-error --noproxy '*' \
  --max-time 3 --dump-header - --output /dev/null \
  --header 'Host: app.example.internal' \
  http://10.244.2.17:8080/ready
```

This sends a GET and displays the first response headers. It deliberately omits `--location`; `-q` is first so a curl configuration file cannot silently add redirect-following behavior. `--noproxy '*'` avoids an environment-configured proxy changing the request path. These options are documented in the [curl manual](https://curl.se/docs/manpage.html).

A response such as this reveals the problem before any DNS lookup of the destination:

```text
HTTP/1.1 302 Found
Location: https://login.example.internal/sign-in
```

Do not substitute `curl -I`: that sends HEAD, and the application might route it differently. Copy other configured headers too. If routing depends on the User-Agent, reproduce the kubelet's value. This inspection isolates HTTP routing; a request from a diagnostic Pod does not reproduce every aspect of the node-to-Pod network path.

## Compare URL hosts, not just Host headers

With no `httpGet.host` override, the request URL uses the Pod IP. Setting `httpHeaders: Host` changes the HTTP header used for virtual-host routing, while the connection still targets that IP. The [request construction source](https://github.com/kubernetes/kubernetes/blob/v1.35.0/pkg/probe/http/request.go) keeps those values separate.

Consequently, a response that redirects from `http://10.244.2.17:8080/ready` to `https://app.example.internal/ready` changes the URL hostname even when the original request carried `Host: app.example.internal`. Resolving that name to the same address does not make the URL hostnames equal. The [HTTP probe redirect checker](https://github.com/kubernetes/kubernetes/blob/v1.35.0/pkg/probe/http/http.go) compares URL hostnames, rather than resolving and comparing addresses.

Same-host redirects follow a different path and can be followed by the kubelet. Avoid using a generic “all redirects pass” explanation when diagnosing the response you actually observed.

## Make readiness return a direct local result

Give the readiness route a direct response from this application instance: for example, 200 when ready and 503 when unable to accept its intended traffic. Keep that route out of canonical-host and interactive-login redirect middleware. Do not merely change the probe to the public website; that could test another replica or an ingress instead.

This fragment belongs under the application container in the workload's Pod template. Adjust its port and timing for the real application:

```yaml
readinessProbe:
  httpGet:
    path: /readyz
    port: 8080
    scheme: HTTP
    httpHeaders:
      - name: Host
        value: app.example.internal
  timeoutSeconds: 2
  periodSeconds: 5
  failureThreshold: 2
  successThreshold: 1
```

Changing the path in YAML does not create the handler. Implement and test it first, and remove the Host header if virtual-host routing does not require it.

## Verify both readiness outcomes

Roll out the change through your normal deployment process. In staging, inspect the first response when the instance is ready, then deliberately put its readiness logic into an unready state while leaving the HTTP server running. Confirm direct 200 and 503 responses, with no redirect in either case.

Watch the replacement Pod and its events:

```bash
kubectl get pod -n apps replacement-pod --watch
kubectl events -n apps --for pod/replacement-pod --types=Warning
```

Run the second command in another terminal, or stop the watch first. Allow for the configured consecutive-failure threshold, then verify recovery. Readiness failure should make the container unready without itself restarting it. This checks the application's failure signal as well as the success path. [Readiness probe configuration](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/).
