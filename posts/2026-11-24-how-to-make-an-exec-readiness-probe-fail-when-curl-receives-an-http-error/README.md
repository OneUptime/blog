# How to Make an Exec Readiness Probe Fail When curl Receives an HTTP Error

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Monitoring, Troubleshooting

Description: Make curl-based exec readiness probes report HTTP errors as failures, preserve the command exit status, and verify the resulting container readiness.

Your readiness endpoint returns HTTP 500, but Kubernetes still reports the container as ready. If the probe runs `curl` through `exec`, inspect the command's exit status before changing the failure threshold. An exec probe evaluates whether the command exits with zero; it does not interpret the response body or HTTP status itself. [Kubernetes probe mechanisms](https://kubernetes.io/docs/concepts/workloads/pods/probes/).

By default, receiving an HTTP error response can still be a successful curl transfer. The server replied, and curl downloaded that reply. Add an HTTP failure policy to the command, then test both the healthy and unhealthy paths. [curl HTTP responses](https://everything.curl.dev/http/response.html).

## Inspect the command Kubernetes actually runs

Use a real namespace, Pod, and container name in these commands:

```bash
kubectl get pod -n apps app-pod -o yaml
kubectl exec -n apps app-pod -c app -- curl --version
```

Read that container's `readinessProbe.exec.command`, including any wrapper script. Check the admitted Pod as well as the Deployment template: the running probe might differ from the configuration you intended to deploy. Confirm that curl exists in this application image; a successful command in a separate debugging container does not establish that.

For an endpoint deliberately returning 500 or 503 in a staging test, compare these commands inside the application container:

```bash
kubectl exec -n apps app-pod -c app -- \
  curl --silent --show-error --output /dev/null \
  --write-out 'HTTP %{http_code}\n' --max-time 2 \
  --noproxy 127.0.0.1 http://127.0.0.1:8080/ready

kubectl exec -n apps app-pod -c app -- \
  curl --fail --silent --show-error --output /dev/null \
  --write-out 'HTTP %{http_code}\n' --max-time 2 \
  --noproxy 127.0.0.1 http://127.0.0.1:8080/ready
```

The first can report HTTP 500 and still succeed. The second should report a failed remote command: curl uses exit code 22 for an HTTP failure detected by `--fail`. A kubectl authorization or connection error is a different failure, so read the diagnostic rather than treating every nonzero result as proof that the endpoint was tested.

## Pass curl's status directly to the probe

Place this fragment under the application container in your workload's Pod template. Adjust the URL and timing to match its readiness contract:

```yaml
readinessProbe:
  exec:
    command:
      - curl
      - --fail
      - --silent
      - --show-error
      - --output
      - /dev/null
      - --connect-timeout
      - "1"
      - --max-time
      - "2"
      - --noproxy
      - 127.0.0.1
      - http://127.0.0.1:8080/ready
  timeoutSeconds: 3
  periodSeconds: 5
  failureThreshold: 2
  successThreshold: 1
```

Here curl's own two-second limit leaves a little room before the probe's three-second timeout. The values are an example, not a latency recommendation for every service. `--noproxy` keeps this loopback check from using an HTTP proxy configured in the container environment. The [curl option reference](https://curl.se/docs/manpage.html) documents these controls.

No shell is needed for this command array. Kubernetes executes the command directly; shell operators only work when you explicitly invoke a shell. Keeping curl as the executed process also avoids accidentally replacing its result with a successful `echo`, `true`, or later command. If an existing script is required, make it return the health check's failure status. [ExecAction API](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.35/#execaction-v1-core).

## Decide which HTTP results mean ready

`--fail` is not a strict “only 200” policy. In particular, redirects are not rejected merely because they are 3xx. The curl manual also documents authentication-related exceptions to `--fail`. For an endpoint whose contract requires exactly 200, inspect the response code explicitly and fail on transport errors first. This is a standalone shell-script fragment:

```sh
status=$(curl --silent --show-error --output /dev/null \
  --write-out '%{http_code}' --max-time 2 \
  --noproxy 127.0.0.1 http://127.0.0.1:8080/ready) || exit 1

test "$status" = 200
```

Keep that final test's exit status as the script result. Do not append an unconditional success message after it. This stricter version intentionally rejects 204 as well as redirects; choose the contract your application actually implements.

If no container-local command is needed and the endpoint is reachable on the Pod IP, a native `httpGet` probe can remove the curl dependency. It considers HTTP responses from 200 through 399 successful, so it is not equivalent to the exact-200 script. [HTTP probe behavior](https://kubernetes.io/docs/concepts/workloads/pods/probes/).

## Verify the readiness transition

Roll out the workload change through your normal deployment process. In a staging instance, make the readiness endpoint alternate between its documented healthy and unhealthy responses. Confirm that the command succeeds for the healthy response and fails for the unhealthy response, then inspect the new Pod:

```bash
kubectl get pod -n apps app-pod --watch
kubectl describe pod -n apps app-pod
```

Allow for the configured consecutive-failure threshold rather than expecting an immediate transition after one failed request. A readiness failure marks the container unready; it does not by itself restart the container. Check recovery as well, and retain liveness settings appropriate to actual process failure. [Readiness configuration](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/).
