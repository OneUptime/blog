# How to Fix Malformed HTTP POST Arguments in a Kubernetes Exec Liveness Probe

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Monitoring, Troubleshooting

Description: Fix curl argument grouping in Kubernetes exec probes, send the intended JSON POST request, and verify that HTTP failures produce a failing probe exit code.

A health request works in your terminal, but the same text fails in a Kubernetes liveness probe with an invalid URL, missing header, or unexpected request body. Before changing timeouts, compare the arguments passed to the process. A terminal parses a command through a shell; an exec probe normally starts the executable directly.

This guide assumes your application already exposes a lightweight POST health endpoint. Prefer a simple GET endpoint when you control the application: Kubernetes has a built-in HTTP probe, and an exec probe requires the HTTP client to be present in the application container.

## Keep each argument in its own YAML entry

Consider this broken fragment:

```yaml
livenessProbe:
  exec:
    command:
      - curl
      - '-H Content-Type: application/json'
      - '--data-binary {"check":"local"}'
      - http://127.0.0.1:8080/health/live
```

Each list item is one argument. The spaces inside an item do not make Kubernetes split it into an option and a value. Conversely, splitting `Content-Type: application/json` into two items would separate the header name from its value.

The [Pod API reference](https://kubernetes.io/docs/reference/kubernetes-api/core/pod-v1/) specifies that exec commands are not run through a shell. Give curl the same argument boundaries that a shell would produce:

```yaml
# Container-level fragment; the application image must contain curl.
livenessProbe:
  exec:
    command:
      - curl
      - --silent
      - --show-error
      - --fail
      - --output
      - /dev/null
      - --connect-timeout
      - "1"
      - --max-time
      - "2"
      - --header
      - "Content-Type: application/json"
      - --data-binary
      - '{"check":"local"}'
      - http://127.0.0.1:8080/health/live
  timeoutSeconds: 3
  periodSeconds: 10
  failureThreshold: 3
```

The quotes around the JSON are YAML syntax. The value passed to curl is `{"check":"local"}`, without those outer single quotes. The two timeout values are quoted because `command` is a list of strings.

The [curl manual](https://curl.se/docs/manpage.html) documents `--data-binary` as a POST operation; a separate `--request POST` is unnecessary here. It preserves the supplied body, and the explicit header tells the application how to interpret it. There is no need for a shell when all values are literal.

## Make HTTP errors fail the probe

A successful TCP connection and completed HTTP exchange do not imply a healthy application. Without `--fail`, curl can exit successfully after receiving a 500 response. In this example, an ordinary 400-or-higher response produces a nonzero exit status, while network and timeout errors also fail.

Do not treat this as a strict “200 only” policy. Redirects are below 400, and authentication behavior needs testing against the actual endpoint. Use a dedicated endpoint that returns a direct success or failure response. If your contract requires exactly one status code or a particular JSON field, implement that explicit check in an application health command.

Kubernetes evaluates the exit code and the configured failure threshold. A failing invocation is evidence of a failed check; it does not necessarily trigger an immediate restart. See the [probe configuration guide](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/) for startup gating and failure thresholds.

The curl deadline is shorter than `timeoutSeconds` so the client normally reports its own failure before the kubelet stops the probe. Leave room for process startup and scheduling; these example values are a starting point, not a latency budget for every application.

## Reproduce the exact request inside the container

Use the application container, not a separate debugging image with a different curl installation:

```bash
kubectl exec -n app payments-0 -c payments -- \
  curl --silent --show-error --fail --output /dev/null \
  --connect-timeout 1 --max-time 2 \
  --header 'Content-Type: application/json' \
  --data-binary '{"check":"local"}' \
  http://127.0.0.1:8080/health/live
probe_status=$?
printf 'probe exit status: %s\n' "$probe_status"
```

Replace the namespace, Pod, and container names. In this command, your local shell handles the quoting before `kubectl` passes the resulting arguments into the container. Check the exit code immediately; another successful command would overwrite it.

In a test environment, exercise both the healthy response and an intentional unhealthy response. Check application request logs for the method, content type, and decoded body. Avoid logging authorization headers or a real credential-bearing payload. A healthy-only test cannot establish that failures will be detected.

If the executable cannot be found, rebuild the application image with an appropriate health client or add an application-native health command. Installing curl interactively in a running Pod does not fix the next replacement Pod.

## Keep the check safe to repeat

A liveness probe runs repeatedly. Its POST handler must not create orders, enqueue work, rotate tokens, or mutate business data. Check a local condition for which restarting this container is a useful recovery action. An unavailable shared database should not automatically cause every application replica to restart.

For curl 7.82.0 and later, [`--json`](https://everything.curl.dev/http/post/json.html) can replace the JSON body and headers, but it does not validate JSON. Keep the explicit options above when you need compatibility with an older bundled curl. Finally, update the owning workload template and verify the live Pod specification: fixing a local manifest alone does not change the probe that the kubelet is running.
