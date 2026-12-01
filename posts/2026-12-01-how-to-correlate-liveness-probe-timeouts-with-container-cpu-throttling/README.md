# How to Correlate Liveness Probe Timeouts with Container CPU Throttling

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Prometheus, Performance, Troubleshooting

Description: Compare probe failure timelines with container CPU quota metrics and controlled load tests to determine whether throttling contributes to liveness timeouts.

An application can be alive but unable to answer a health request before its deadline. Under CPU quota pressure, the application handler or an exec-probe process may wait for CPU while the kubelet's timeout keeps advancing. Restarting the container can make matters worse by adding initialization work during the same traffic burst.

CPU throttling is one possible contributor, not a diagnosis by itself. Build a timeline that connects the failed check to the specific container's CPU behavior, then test a change that isolates the mechanism.

## Capture the exact failure and resource configuration

```bash
kubectl describe pod -n app api-0
kubectl get pod -n app api-0 -o json > api-pod.json
jq '.spec.containers[] | select(.name == "api") | {
  resources, livenessProbe, readinessProbe, startupProbe
}' api-pod.json
```

Record the Pod UID and node as well. Distinguish a timeout from an HTTP failure status, connection refusal, or command-not-found error. Those failures can have different causes even if they occur during the same incident.

[Kubernetes resource management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) describes CPU limits as a throttling mechanism on Linux. Requests influence scheduling and resource allocation; increasing a request does not automatically raise an unchanged CPU limit.

An exec check competes within the container's resource constraints. An HTTP check is initiated by the kubelet, but the application still needs CPU to serve it. Changing probe type does not remove the application's CPU requirement.

## Plot throttled periods and CPU usage together

These examples assume the kubelet's cAdvisor metrics are collected with `namespace`, `pod`, and `container` labels. Add your cluster and scrape-job filters when multiple clusters or duplicate scrape paths are present.

```promql
sum by (namespace, pod, container) (
  rate(container_cpu_cfs_throttled_periods_total{
    namespace="app",pod="api-0",container="api"
  }[5m])
)
/
sum by (namespace, pod, container) (
  rate(container_cpu_cfs_periods_total{
    namespace="app",pod="api-0",container="api"
  }[5m])
)
```

This is the fraction of enforcement periods that experienced throttling. It is not the percentage of CPU capacity denied or the percentage of wall-clock time lost. A missing metric or zero denominator is not evidence that throttling is absent.

Compare CPU consumption over the same interval:

```promql
sum by (namespace, pod, container) (
  rate(container_cpu_usage_seconds_total{
    namespace="app",pod="api-0",container="api"
  }[5m])
)
```

The second expression reports average CPU cores consumed. A low five-minute average can hide short bursts that exhaust quota. The [cAdvisor metric reference](https://github.com/google/cadvisor/blob/v0.52.1/docs/storage/prometheus.md) defines these counters; [Prometheus `rate()`](https://prometheus.io/docs/prometheus/latest/querying/functions/#rate) handles counter resets and estimates the per-second rate.

Use a shorter window only when your scrape interval leaves enough samples. A dashboard cannot reconstruct subsecond scheduling from minute-spaced data.

## Align the probe timeline

If you scrape kubelet probe metrics, inspect the actual label values and use the failure counter:

```promql
increase(prober_probe_total{
  namespace="app",pod="api-0",container="api",
  probe_type="Liveness",result="failed"
}[5m])
```

These label values match the [Kubernetes v1.35.0 prober implementation](https://github.com/kubernetes/kubernetes/blob/v1.35.0/pkg/kubelet/prober/prober_manager.go). Filter by `pod_uid` when names can be reused, and confirm that your distribution exposes this metric before adopting the query.

The counter includes liveness failures generally, so use events to identify which were timeouts. Plot it with throttled periods, CPU consumption, request latency, queue depth, and restart counts. Align timezones and evaluation windows. A five-minute rate is a smoothed signal, not an exact timestamp for a particular failed request.

Look for the same pattern across repeated bursts: quota pressure rises, health latency crosses the deadline, and liveness failures follow. A restart that precedes the CPU spike may mean initialization is causing the pressure instead.

## Test one change at a time

In staging or a controlled canary, replay comparable traffic while keeping the application version, node class, and probe contract fixed. Raise the CPU limit to a measured value that the node can support, then compare throttling, health latency, and useful throughput.

If throttling and probe timeouts both fall, quota pressure is supported as a contributor. If timeouts persist, inspect node contention, runtime pauses, lock contention, slow I/O, and the health endpoint's dependencies. More quota cannot create free CPU on an overloaded node.

Also test whether excessive worker concurrency spends the quota in short bursts. Reducing contention inside the process can improve health responsiveness without merely allocating more CPU.

## Fix the health contract as well as the resource budget

Keep liveness cheap and local. A check that queries several remote systems can time out for reasons that restarting this container will not repair. Readiness can withdraw a slow replica from traffic, while a startup probe can protect legitimate initialization work.

Choose `timeoutSeconds` and failure thresholds from observed healthy behavior under expected load. Increasing them blindly can hide a deadlock; leaving them below normal scheduling delays can create a restart loop. Record the before-and-after evidence so the final change addresses the demonstrated cause instead of only making the alert quieter.
