# How to Stop Kubernetes HTTP Liveness Probes from Producing Broken-Pipe Logs on Large Responses

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Monitoring, Troubleshooting

Description: Diagnose broken-pipe errors caused by large HTTP health responses and replace diagnostic payloads with small, bounded liveness endpoints.

A web server logs `BrokenPipeError`, `EPIPE`, or “connection reset by peer” every few seconds, yet its Kubernetes liveness probe appears healthy. Check whether the probe is requesting a large diagnostic response. The server may still be writing after the probe client has received enough data and closed the connection.

This is a hypothesis to verify, not a reason to suppress every broken-pipe exception. User cancellations, proxy timeouts, and network failures can produce similar symptoms.

## Understand the probe's bounded read

In [Kubernetes v1.35.0's HTTP prober](https://github.com/kubernetes/kubernetes/blob/v1.35.0/pkg/probe/http/http.go), the response-body limit is 10 KiB. Reaching that limit is treated as nonfatal truncation, and the response body is closed when the check finishes. A successful HTTP status can therefore produce a passing probe without the client consuming a multi-megabyte body.

The exact implementation is version-specific. Check the source corresponding to the kubelet version on the affected node before relying on the limit during diagnosis. The useful design rule does not depend on the precise number: a liveness endpoint should return a small, bounded response.

```mermaid
sequenceDiagram
    participant K as Kubelet
    participant A as Application
    K->>A: GET /diagnostics
    A-->>K: Success status and response data
    K->>K: Finish bounded response read
    K-->>A: Close connection
    A->>A: Continue writing large response
    Note over A: Write may fail after client closes
```

A socket buffer can absorb some writes, so the exception is not guaranteed on every request. Response size, timing, server buffering, and the network stack influence whether the application observes it.

## Match the error to a probe request

Start with the Pod's live configuration and recent evidence:

```bash
kubectl get pod -n app api-0 \
  -o jsonpath='{.spec.containers[?(@.name=="api")].livenessProbe}{"\n"}'
kubectl describe pod -n app api-0
kubectl logs -n app api-0 -c api --since=10m
```

Correlate timestamps with the health path, response size, and request user agent. Kubernetes normally sends a `kube-probe` user agent; it is useful for correlation but is not an authentication mechanism. Compare the error interval with `periodSeconds` without assuming that every request at that interval is a probe.

Check whether probe failures and container restarts are increasing. Server-side write errors and probe failures are separate observations. The [Kubernetes probe guide](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/) documents the HTTP status and timeout behavior; the [Pod debugging guide](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/) explains where to inspect events and container state.

## Replace the large response with a dedicated endpoint

Do not use a metrics dump, heap report, dependency inventory, or full application page as the liveness response. Keep those diagnostic endpoints available separately with appropriate access controls.

For example, an existing Django application can expose a tiny handler:

```python
# views.py
from django.http import HttpResponse


def live(request):
    # Reaching this handler proves this request path can execute.
    # Add only cheap local state checks that inform restart decisions.
    return HttpResponse("ok\n", content_type="text/plain")
```

Register it in your application's URL configuration:

```python
from django.urls import path
from .views import live

urlpatterns = [
    path("health/live/", live),
    # Keep your existing URL patterns here.
]
```

Then point the container's probe at that route:

```yaml
livenessProbe:
  httpGet:
    path: /health/live/
    port: 8000
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 3
```

The handler is deliberately narrow. It proves that the HTTP execution path responds; it does not prove that a separate background worker is making progress. If that worker's progress determines liveness, include a bounded local freshness check. Use readiness for conditions that should remove a replica from traffic without restarting it.

Django's [`HttpResponse` documentation](https://docs.djangoproject.com/en/5.2/ref/request-response/#httpresponse-objects) describes this small non-streaming response. Adapt the same idea to your framework and preserve any required virtual-host or TLS configuration.

## Verify the result and retain useful diagnostics

Roll out the route and probe change together in a test environment. Confirm the live Pod points to the new path, the endpoint returns a direct success response, and the body remains small under both healthy and unhealthy conditions. Error paths should not dump entire exception objects or upstream responses.

Observe several probe intervals after rollout. The expected result is that the recurring write errors associated with the old large health response disappear while genuine health failures still return a failing status. If errors continue, investigate timeouts, client disconnects, and intermediary behavior using their request paths and timestamps.

Increasing `timeoutSeconds` does not remove a response-read limit. Switching to an exec probe just to download and discard a large payload also adds process and network work. Keep the health contract small, and leave detailed diagnostics to tools designed to retrieve them.
