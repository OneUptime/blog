# How to Capture Failed Exec-Probe Output When It Is Missing from kubectl logs

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Logging, Troubleshooting

Description: Find exec-probe diagnostics in Pod events, reproduce the probe with its exit code intact, and keep bounded failure evidence without assuming it appears in application logs.

An exec liveness probe prints an error and exits nonzero, but `kubectl logs` shows nothing about it. That is possible because the probe runs as a separate command whose output is captured by the kubelet's probe path. It is not automatically appended to the application's ordinary container log stream.

The [Kubernetes logging architecture](https://kubernetes.io/docs/concepts/cluster-administration/logging/) describes how container stdout and stderr become logs. An interactive `kubectl exec` session and an exec health check have their own output handling. Look at probe events before adding more application log verbosity.

## Start with the current Pod's events

```bash
kubectl describe pod -n app worker-0
pod_uid=$(kubectl get pod -n app worker-0 -o jsonpath='{.metadata.uid}')
kubectl get events -n app \
  --field-selector "involvedObject.uid=${pod_uid}" \
  --sort-by=.metadata.creationTimestamp
```

Use the UID because a StatefulSet can recreate a Pod with the same name. Events from an older Pod object can otherwise confuse the timeline.

Look for `Unhealthy` events and the container name. In the [Kubernetes v1.35.0 kubelet prober](https://github.com/kubernetes/kubernetes/blob/v1.35.0/pkg/kubelet/prober/prober.go), a failed probe result is recorded with its captured output. Errors starting or running the probe have a different error path, so a timeout or missing executable may produce runtime diagnostics instead of the script's message.

Events are operational evidence, not a durable transcript of every execution. Repeated events can be aggregated, and retention is limited by the cluster's configuration. Capture relevant events promptly during an incident.

## Keep the diagnostic short and preserve failure

A probe should print a concise reason that is useful even when truncated:

```sh
#!/bin/sh
# /app/bin/probe-live
if /app/bin/check-worker-progress; then
    exit 0
else
    status=$?
    printf 'worker progress check failed; status=%s\n' "$status" >&2
    exit "$status"
fi
```

The underlying check must itself avoid dumping tokens, request bodies, or environment variables. Event viewers may have access to these diagnostics. Print the most useful explanation first, such as “heartbeat older than 30 seconds,” instead of a long configuration dump.

The [v1.35.0 exec probe implementation](https://github.com/kubernetes/kubernetes/blob/v1.35.0/pkg/probe/exec/exec.go) combines stdout and stderr into a bounded buffer. Its limit is 10 KiB; other layers can impose additional limits. Do not use probe output as a high-volume logging channel or assume the same internal limit on every Kubernetes version.

A final `echo` after the failing command can overwrite its exit status. The explicit branch above captures the status before printing. A debug wrapper that accidentally returns zero can make the event disappear by turning the failure into a successful probe.

## Reproduce the configured command directly

Inspect the live probe rather than copying an older manifest:

```bash
kubectl get pod -n app worker-0 \
  -o jsonpath='{.spec.containers[?(@.name=="worker")].livenessProbe}{"\n"}'
```

Then run its exact executable and arguments in the same container:

```bash
kubectl exec -n app worker-0 -c worker -- /app/bin/probe-live
probe_status=$?
printf 'remote command status: %s\n' "$probe_status"
```

Do not add `-t` for this comparison: a terminal can change buffering and formatting. Do not add a shell unless the configured probe uses one. If the probe calls `/bin/sh -c`, reproduce that same command string and its quoting.

This manual execution exposes output directly, but it is not a complete kubelet simulation. It runs at a different time, does not apply the probe's failure threshold, and does not automatically use the configured kubelet timeout. A result that changes between runs may indicate a timing-dependent failure rather than a logging problem.

## Retain evidence deliberately when events are insufficient

If you need a local artifact, have the health component write a bounded last-failure record to an explicitly writable diagnostic directory. Overwrite or rotate it; do not append on every probe forever. Keep the original failure status even if recording the diagnostic fails.

A file in the container's writable layer can disappear when the container is recreated. An `emptyDir` volume survives container restarts within the same Pod, but not deletion of that Pod. A central event or log collector is the better place for evidence that must survive replacement.

Avoid blindly redirecting probe output into `/proc/1/fd/1`. Permissions, process namespaces, entrypoints, and log collection differ across images. Prefer a health component that emits a structured application log when its state changes, while the lightweight probe reads that state and returns a status.

## Separate current, previous, and probe output

[`kubectl logs --previous`](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/) retrieves logs for a previous instance of the selected container when available. It is useful for crashes and application shutdown messages, but does not retroactively turn exec-probe output into application logs.

Use all three evidence sources for their own purpose: Pod events for kubelet probe failures, application logs for what the process was doing, and a direct execution for the probe's current output and status. Correlate them by Pod UID, container name, and timestamp before changing the probe or restarting the workload.
