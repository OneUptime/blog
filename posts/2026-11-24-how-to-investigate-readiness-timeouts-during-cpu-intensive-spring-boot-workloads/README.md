# How to Investigate Readiness Timeouts During CPU-Intensive Spring Boot Workloads

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Spring Boot, Troubleshooting

Description: Diagnose Spring Boot readiness timeouts by separating health-check latency, application-thread saturation, CPU throttling, and JVM pauses under load.

A readiness timeout during report generation does not tell you whether the report exhausted the CPU, occupied the HTTP workers, or exposed a slow health contributor. Increasing the timeout immediately can hide the symptom without explaining it. Capture the probe and application behavior during the same workload, then change the constraint you can demonstrate.

Use a staging replica or a controlled canary with representative CPU-intensive work. Keep the workload, concurrency, image, and resource settings in the investigation record so that a quieter second run does not look like a successful fix.

## Record what Kubernetes actually probes

Replace these example identifiers. Inspect the admitted Pod, including any injected sidecar or probe rewrite, rather than relying only on a Deployment template:

```bash
NS=staging
POD=report-api-7b8c9d-example
CONTAINER=app

kubectl -n "$NS" get pod "$POD" -o json |
  jq --arg name "$CONTAINER" '
    .spec.containers[] | select(.name == $name) |
    {name, resources, readinessProbe, livenessProbe}'

kubectl -n "$NS" describe pod "$POD"
kubectl -n "$NS" logs "$POD" -c "$CONTAINER" \
  --since=10m --timestamps
kubectl -n "$NS" top pod "$POD" --containers
```

Separate an HTTP failure response from a connection error or timeout. Readiness failures make a container unready; they do not themselves restart it. If restart counts rise, investigate liveness failures or another termination reason separately. An omitted probe timeout defaults to one second. [Kubernetes probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/).

`kubectl top` requires the resource metrics pipeline and reports usage, not CPU-throttling counters. Use it as a snapshot, not proof that brief saturation was absent. [kubectl top pod](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_top/kubectl_top_pod/).

## Check the application connector and health contributors

A separate Actuator management port uses different web infrastructure and can remain responsive while the main application cannot accept connections. To expose probe groups on the main port, merge this fragment into the application's configuration:

```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true
        add-additional-paths: true
      logging:
        slow-indicator-threshold: 1s
```

This adds `/readyz` and `/livez` on the main server port. Allow the intended probe path through your existing security configuration; exposing every Actuator endpoint is unnecessary. An example container-spec fragment is:

```yaml
ports:
  - name: http
    containerPort: 8080
readinessProbe:
  httpGet:
    path: /readyz
    port: http
  timeoutSeconds: 2
  periodSeconds: 5
  failureThreshold: 3
```

Use your real listener and measured timing budget; these numbers are illustrative. Changing the path requires deploying the application configuration too.

The slow-indicator threshold controls warning logs, not cancellation or the Kubernetes timeout. A missing warning does not rule out waiting before the health contributor runs. Inspect the configured readiness-group membership: additional dependency indicators are not included by default. [Spring Boot health and probe configuration](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html#actuator.endpoints.kubernetes-probes).

## Correlate CPU limits with the failure window

Kubernetes enforces Linux container CPU limits through throttling. Compare the admitted limit with usage and throttling over the failing interval; a low long-term average is insufficient evidence. [Container resource limits](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/).

If your monitoring already collects cAdvisor counters, inspect a rate such as:

```promql
rate(container_cpu_cfs_throttled_seconds_total{
  namespace="staging",
  pod="report-api-7b8c9d-example",
  container="app"
}[1m])
```

Adapt selectors to your stored labels and choose a window containing enough scrape samples. cAdvisor documents this as accumulated throttled time; this expression is not a percentage of failed requests. Missing series can mean unavailable collection, not zero throttling. Compare with application latency and workload concurrency rather than adopting a universal threshold. [cAdvisor metric definitions](https://github.com/google/cadvisor/blob/master/docs/storage/prometheus.md).

## Capture JVM evidence while requests are slow

If the application image contains matching JDK diagnostic tools, run them as the application's effective user and group. Replace `1` with the actual JVM PID inside that container:

```bash
kubectl -n "$NS" exec "$POD" -c "$CONTAINER" -- \
  jcmd 1 Thread.print -l > threads-during-load.txt

kubectl -n "$NS" exec "$POD" -c "$CONTAINER" -- \
  jcmd 1 JFR.start name=readiness settings=profile \
  duration=60s filename=/tmp/readiness.jfr
```

The thread dump is saved locally; the recording is written inside the container when it stops. Use a writable path with room for the recording. Profiling has overhead, and thread diagnostics depend on the JDK and thread model. [jcmd commands and prerequisites](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jcmd.html).

Compare stacks and recording samples with the timeout timestamps. Busy request workers, blocked dependency calls, hot computation, and GC pauses suggest different fixes; a thread marked runnable alone does not establish CPU consumption.

| Evidence | Change to evaluate |
| --- | --- |
| Slow dependency contributor | Bound its underlying client calls and reconsider whether it belongs in readiness. |
| Throttling coincides with failures | Revisit CPU budget and bound concurrent CPU work. |
| Request processing is saturated | Reduce admitted work or move expensive jobs to a bounded execution path. |
| JVM pauses dominate the interval | Investigate allocation and GC behavior before changing probe thresholds. |

Repeat the same load after one change. Compare business-request latency, readiness latency, throttling, and recovery when the work stops. Finally test a genuine application failure: a probe budget that tolerates normal bursts must still withdraw an unusable replica promptly.
