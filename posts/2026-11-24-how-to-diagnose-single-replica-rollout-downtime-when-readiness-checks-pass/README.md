# How to Diagnose Single-Replica Rollout Downtime When Readiness Checks Pass

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Monitoring, Troubleshooting

Description: Diagnose request failures during single-replica Kubernetes rollouts by comparing rollout budgets, readiness, EndpointSlice changes, and application shutdown.

A green readiness check does not prove that every client request survives a rollout. With one desired replica, the handoff from the old Pod to its replacement is especially visible: there may be no other established instance to absorb a mistake in startup, routing, or shutdown.

Investigate a normal Deployment and its selector-based Service by building a timeline. First establish whether Kubernetes allowed an availability gap, then check whether the supposedly ready application actually served the failing request path.

## Inspect the deployed strategy

Use the live object, since chart defaults and overlays can differ from the manifest being reviewed. Replace these names and install `jq` if necessary:

```bash
ns=staging
deployment=checkout
service=checkout

kubectl -n "$ns" get deployment "$deployment" -o json |
  jq '{replicas: .spec.replicas,
       strategy: .spec.strategy,
       minReadySeconds: (.spec.minReadySeconds // 0),
       ready: (.status.readyReplicas // 0),
       available: (.status.availableReplicas // 0)}'
```

For one replica, `maxUnavailable: 1` permits the available count to fall to zero. The default `25%` rounds down to zero, while the default `maxSurge: 25%` rounds up to one. Do not diagnose a gap merely from seeing percentages. Also check for `Recreate`, which removes old Pods before creating replacements. [Deployment strategies](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#strategy).

If the application supports overlapping instances, an explicit strategy fragment makes the intent clear:

```yaml
# Merge into the existing Deployment spec, preserving its other fields.
spec:
  replicas: 1
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  minReadySeconds: 10
```

This needs room to schedule a replacement while the old Pod remains. Check pending-Pod events for resource, affinity, or volume-attachment constraints. An application that cannot run two instances concurrently needs a different deployment design or an accepted interruption.

`minReadySeconds` delays when the Deployment counts a new Pod as available. It does not postpone Service routing to an already Ready Pod. Ten seconds is an example observation window, not a universal warm-up setting. [Availability calculation](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#min-ready-seconds).

## Observe the handoff while requests run

In separate terminals, watch the application's Pods and every EndpointSlice for its Service. Replace the Pod selector with the Deployment's actual selector, and set the variables in each terminal:

```bash
kubectl -n "$ns" get pods -l app=checkout -o wide --watch
```

```bash
kubectl -n "$ns" get endpointslices \
  -l "kubernetes.io/service-name=$service" -o yaml --watch
```

The watch prints existing objects and subsequent changes. Record old and new Pod names, IPs, and the time client failures begin; retain the detailed output during a staging reproduction. These are observations from different components, not one atomic snapshot. [kubectl get](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_get/).

In EndpointSlices, inspect addresses, `targetRef`, and `conditions`. A terminating Pod can remain listed with `ready: false`; disappearance is not the only evidence that it is leaving regular traffic. Check `serving` and `terminating` too, and inspect `publishNotReadyAddresses` on the Service before treating `ready` as an application-health result. [EndpointSlice conditions](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/#conditions).

Run a small request sample through the same ingress or load-balancer path that users take. Choose a safe, read-only operation and add the deployment's authentication options:

```bash
url=https://checkout.example.com/api/catalog
while true; do
  printf '%s ' "$(date -u +%Y-%m-%dT%H:%M:%SZ)"
  curl --silent --show-error --max-time 3 --output /dev/null \
    --write-out 'http=%{http_code} seconds=%{time_total}\n' "$url"
  sleep 0.5
done
```

Stop with Ctrl-C. Preserve stderr: transport errors differ from HTTP 5xx responses. This sample uses fresh curl processes and does not exercise long-lived client connections; test those separately if your application depends on them. [curl options](https://curl.se/docs/manpage.html).

## Follow the evidence to the failing stage

| Observation during the failure | Next check |
| --- | --- |
| No usable replacement before old Pod removal | Rollout budget, replacement scheduling, and readiness transitions |
| New Pod is Ready but its normal requests fail | Whether the readiness endpoint checks required initialization and dependencies |
| Only the external path fails | Ingress or load-balancer target state and routing configuration |
| Requests fail as the old process exits | In-flight requests, stop-signal handling, and connection draining |

A readiness endpoint that only confirms a listening socket can pass before caches, connections, or application initialization are ready. Make its contract reflect the work required to accept ordinary traffic; test it alongside representative requests. [Readiness probe purpose](https://kubernetes.io/docs/concepts/workloads/pods/probes/#readiness-probe).

For shutdown failures, collect the old Pod's logs before deletion, or use retained application logs afterward. Replace the Pod and container names:

```bash
kubectl -n "$ns" logs checkout-old-pod -c app --timestamps --since=10m
```

`--previous` retrieves an earlier container instance in an existing Pod, not logs from an already deleted Pod. [kubectl logs](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/).

Endpoint updates and local shutdown proceed concurrently. A `preStop` delay can provide propagation time, but it is not an acknowledgment from every proxy. The application must finish appropriate in-flight work, and the hook plus shutdown must fit the termination grace period. Measure that behavior before choosing a delay. [Pod termination flow](https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/#pod-termination-flow).

Repeat the same staging rollout after the targeted fix. Compare client errors, replacement readiness, and old-Pod exit together. A completed rollout or green probe alone is not the acceptance test for uninterrupted requests.
