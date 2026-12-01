# How to Fix Django ALLOWED_HOSTS Errors in Kubernetes Liveness Probes

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Django, Kubernetes, Troubleshooting

Description: Fix Django DisallowedHost failures from Kubernetes HTTP probes by separating the Pod IP connection target from the accepted HTTP Host header.

Your Django application works through its public hostname, but Kubernetes keeps reporting a failed liveness probe with HTTP 400. Application logs show `DisallowedHost` and a Pod IP in the rejected host. The application and probe are reaching the same server through different HTTP hostnames.

A Kubernetes HTTP probe normally connects directly to the Pod IP. Django may receive a `Host` value such as `10.42.3.17:8000`, while `ALLOWED_HOSTS` contains only `app.example.com`. Replacing Pods changes their IPs, so maintaining an allowlist of individual Pod addresses is usually the wrong fix.

## Confirm the rejected hostname

Inspect the failing Pod and the application container:

```bash
kubectl describe pod -n app django-0
kubectl logs -n app django-0 -c django --since=10m
kubectl get pod -n app django-0 \
  -o jsonpath='{.status.podIP}{"\n"}{.spec.containers[?(@.name=="django")].livenessProbe}{"\n"}'
```

Replace the example names. Match the probe's path, port, and failure timestamps to the application log. A 400 response alone does not prove an `ALLOWED_HOSTS` issue; middleware, request parsing, or an upstream server can also reject a request.

[Django's settings reference](https://docs.djangoproject.com/en/5.2/ref/settings/#allowed-hosts) explains that host matching excludes the port. Add hostnames without `http://`, a path, or `:8000`. Keep `DEBUG=False` in the deployed configuration; debug mode is not a host-validation workaround.

## Set the HTTP Host header explicitly

Use a stable hostname already accepted by this application, or add a dedicated internal probe hostname to its allowlist:

```python
# settings.py; retain the real names used by your application.
ALLOWED_HOSTS = [
    "app.example.com",
    "health.app.internal",
]
```

Configure the header under `httpHeaders` in the workload's container template:

```yaml
# Container-level fragment.
livenessProbe:
  httpGet:
    path: /health/live/
    port: 8000
    httpHeaders:
      - name: Host
        value: health.app.internal
  timeoutSeconds: 2
  periodSeconds: 10
  failureThreshold: 3
```

Leave `httpGet.host` unset. That field changes where the kubelet connects; it is not the preferred way to choose a virtual-host header. The [Kubernetes HTTP probe documentation](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#http-probes) recommends `httpHeaders` for this use case.

The connection still goes to the Pod IP on port 8000. The internal name is an HTTP header value and does not need DNS resolution for this request. This preserves the important property that the probe checks the particular Pod, rather than accidentally probing a Service that could send traffic to a different healthy replica.

## Reproduce the two requests

From a permitted diagnostic location that can reach the Pod network, compare the default and explicit Host values:

```bash
pod_ip=$(kubectl get pod -n app django-0 -o jsonpath='{.status.podIP}')
curl --noproxy '*' --silent --show-error --max-time 3 \
  --output /dev/null --write-out '%{http_code}\n' \
  "http://${pod_ip}:8000/health/live/"
curl --noproxy '*' --silent --show-error --max-time 3 \
  --output /dev/null --write-out '%{http_code}\n' \
  --header 'Host: health.app.internal' \
  "http://${pod_ip}:8000/health/live/"
```

This command assumes an IPv4 Pod address. For IPv6, place brackets around the address in the URL. A workstation that cannot route to Pod addresses cannot run this comparison directly; use an approved in-cluster diagnostic Pod instead.

For the reported failure, expect the first request to reproduce the 400 and the second to reach the intended health handler. Check for a direct success response. A redirect to HTTPS, a login page, or a different hostname can hide a configuration error: built-in HTTP probes treat status codes from 200 through 399 as successful, with documented redirect handling.

## Check middleware and proxy behavior

If the explicit header still fails, inspect the active settings in the deployed release. An environment variable named `ALLOWED_HOSTS` has no effect unless your settings code reads it. Restart or roll out processes when changing settings that are loaded at startup.

When `USE_X_FORWARDED_HOST=True`, Django's [`get_host()`](https://docs.djangoproject.com/en/5.2/ref/request-response/#django.http.HttpRequest.get_host) may use `X-Forwarded-Host` instead. Check whether a sidecar or reverse proxy adds that header. Keep the trusted-proxy configuration consistent; adding extra headers indiscriminately makes the actual request path harder to understand.

Also ensure that the health endpoint is exempt from application login redirects and follows your intended HTTP/TLS policy. A dedicated minimal endpoint is easier to reason about than probing a full HTML page with tenant routing and authentication middleware.

## Verify the rollout without widening the allowlist

Update both the application settings and the owning workload manifest, then inspect the live Pods after rollout. Confirm that each container has the expected Host header, receives successful health requests, and stops accumulating probe-related restarts.

Do not use `ALLOWED_HOSTS = ["*"]` merely to silence the failure. That delegates host validation to your own code and changes the application's protection beyond this health request. A stable, explicitly allowed hostname fixes the probe while preserving normal hostname validation for user traffic.
