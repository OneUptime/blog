# How to Diagnose Node-Local DaemonSet Service Failures When Other Nodes Still Have Healthy Endpoints

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, DaemonSet, Networking, Troubleshooting

Description: Trace node-specific Service failures through client placement, internalTrafficPolicy, EndpointSlices, and DaemonSet readiness instead of relying on cluster-wide endpoint counts.

---

An application on `worker-a` cannot reach its telemetry agent, while applications on other nodes work. The Service has several healthy endpoints. Restarting DNS or increasing the client timeout seems tempting, but first inspect the Service's internal traffic policy.

With `internalTrafficPolicy: Local`, internal Service traffic is restricted to endpoints on the client's node. Healthy endpoints elsewhere do not provide cross-node fallback. The [official internal traffic policy documentation](https://kubernetes.io/docs/concepts/services-networking/service-traffic-policy/) explicitly describes the no-local-endpoint case.

## Identify the actual client node and Service path

Start from a failing Pod, not a randomly placed debug Pod:

```bash
kubectl -n application get pod checkout-example \
  -o jsonpath='{.spec.nodeName}{"\n"}'
kubectl -n observability get service node-agent -o yaml
```

Record the client node, Service address, port, selector, `internalTrafficPolicy`, and `publishNotReadyAddresses`. This guide concerns ordinary Pod traffic to a Service ClusterIP. Direct Pod IP, host-port, headless-Service, and externally received traffic have different routing paths.

A Service like this requires a local matching endpoint:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: node-agent
  namespace: observability
spec:
  internalTrafficPolicy: Local
  selector:
    app: node-agent
  ports:
    - name: health
      port: 8080
      targetPort: health
```

The selected agent Pods must define a container port named `health` and actually serve the intended HTTP handler there. Adapt the port and protocol to your agent; a generic HTTP GET is not a valid OTLP ingestion test.

## Read every EndpointSlice for that Service

A Service can have multiple slices. Inspect all of them:

```bash
kubectl -n observability get endpointslices.discovery.k8s.io \
  -l kubernetes.io/service-name=node-agent -o json > agent-slices.json

jq -r '.items[] as $slice | $slice.endpoints[]? |
  [$slice.metadata.name, ($slice.addressType // "UNKNOWN"),
   (.nodeName // "UNKNOWN"), (.addresses | join(",")),
   (.conditions.ready | tostring),
   (.conditions.serving | tostring),
   (.conditions.terminating | tostring),
   (.targetRef.name // "-")] | @tsv' agent-slices.json
```

The columns show slice, address family, node, addresses, readiness, serving, termination, and target Pod. Find the failing client's exact node. Do not stop after seeing one ready endpoint on another node.

The [EndpointSlice documentation](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/) explains these conditions. A missing `ready` value is interpreted as true by consumers; `false` must remain visibly false in your diagnostics. `publishNotReadyAddresses` changes the usual readiness handling, so inspect that Service setting before interpreting endpoint eligibility.

During termination, `ready`, `serving`, and `terminating` describe different aspects of state. Consult your Service proxy implementation and Kubernetes version for terminating-endpoint behavior. An endpoint object existing in a slice is not by itself proof that new traffic should reach it.

## Match the local endpoint to the local agent

```bash
kubectl -n observability get pods \
  --field-selector spec.nodeName=worker-a -o wide
kubectl -n observability describe daemonset node-agent
kubectl -n observability describe pod node-agent-worker-a-example
```

Replace the example Pod with the local agent and verify its controller owner UID. Then follow the evidence:

| Local observation | Likely investigation |
| --- | --- |
| No agent Pod | Node selector, affinity, taints, or maintenance exclusion |
| Agent Pending | Resource requests, host-port conflicts, mounts, image access |
| Agent unready | Probe failures, startup, application errors |
| Healthy agent absent from slices | Service selector, namespace, named target port |
| Eligible local endpoint exists but requests fail | Actual listener, network policy, Service proxy/CNI state |

A rolling update with no surge can temporarily leave a node without an available agent. Cluster-wide availability can look healthy while every client on that one node loses its local destination. Correlate the request failures with Pod deletion, replacement, and readiness timestamps.

## Test from the failing network context

If the existing application image contains curl and the agent exposes the example health handler, run a bounded request from that Pod:

```bash
kubectl -n application exec checkout-example -- \
  curl --fail --show-error --connect-timeout 2 --max-time 5 \
  http://node-agent.observability.svc.cluster.local:8080/healthz
```

Use the actual cluster DNS suffix and handler. A debug Pod on another node can succeed while the original problem persists. For images without diagnostic tools, use your approved debugging workflow on the failing Pod or node and record where the test runs.

Distinguish DNS lookup failure, connection failure, and an HTTP error returned by the agent. A direct request to a known local endpoint can help isolate Service translation from application health, but it bypasses the Service path and is not a complete end-to-end test.

## Choose a recovery that preserves the intended contract

Restore the local agent when clients require node-local semantics. If cross-node delivery is acceptable, a separately reviewed Service change to `internalTrafficPolicy: Cluster` can permit remote endpoints. That changes locality, traffic volume, and potentially agent assumptions; it should not be an automatic troubleshooting patch.

Strict Local policy also takes precedence over applicable topology preferences, as described in [Service traffic policies](https://kubernetes.io/docs/reference/networking/virtual-ips/#traffic-policies). A preference for nearby endpoints is not a fallback rule that overrides Local.

Verify recovery from every affected node and confirm actual telemetry delivery. A global ready-endpoint count cannot demonstrate that each client has a usable local destination.
