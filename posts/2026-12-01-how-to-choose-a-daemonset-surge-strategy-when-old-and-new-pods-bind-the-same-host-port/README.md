# How to Choose a DaemonSet Surge Strategy When Old and New Pods Bind the Same Host Port

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, DaemonSet, Troubleshooting

Description: Diagnose host-port conflicts during a DaemonSet surge rollout and choose an update strategy that matches the agent's ability to run twice on one node.

---

An agent update can stall even when the new image is healthy. The old Pod owns TCP port 9100 on a node. Kubernetes creates a replacement on that same node, but the replacement cannot acquire the port. With a surge strategy, the controller waits for that replacement to become available before removing the old Pod.

Increasing the rollout timeout does not resolve this dependency. The update strategy must account for the node resources that both versions need.

## Understand what surge requires

For a DaemonSet, `maxSurge` allows an updated Pod to coexist with an existing available Pod on a node during an update. Once the replacement has been Ready for `minReadySeconds`, the controller can delete the old Pod. This behavior is described in the [Kubernetes v1.35.0 DaemonSet API source](https://github.com/kubernetes/kubernetes/blob/v1.35.0/staging/src/k8s.io/api/apps/v1/types.go).

Coexistence needs more than spare CPU and memory. The versions must also tolerate overlapping listeners, writable directories, Unix sockets, and node-level registrations.

```mermaid
flowchart LR
    A[Old agent owns host port] --> B[New agent waits for port]
    B --> C[New agent cannot become available]
    C --> D[Surge rollout retains old agent]
    D --> A
```

Do not infer safety from a small surge value. `maxSurge: 1` still permits two versions on one node. A single overlap is enough to expose a port conflict.

## Identify where the conflict occurs

Start with the actual Pod spec and events:

```bash
kubectl -n monitoring get daemonset node-agent -o yaml
kubectl -n monitoring get pods -l app=node-agent -o wide
kubectl -n monitoring describe pod node-agent-new-example
```

Replace the example name with the new Pod. Check its owner reference before assuming that a shared label identifies the correct DaemonSet.

With a declared `hostPort`, such as the following container fragment, the scheduler can see the reservation:

```yaml
ports:
  - name: metrics
    containerPort: 9100
    hostPort: 9100
    protocol: TCP
```

A conflicting Pod can remain Pending with a free-ports scheduling message. The [NodePorts scheduler plugin](https://github.com/kubernetes/kubernetes/blob/v1.35.0/pkg/scheduler/framework/plugins/nodeports/node_ports.go) checks the requested host IP, protocol, and port against existing reservations. Changing only the container port while retaining the same host port does not remove that conflict.

With `hostNetwork: true`, the application uses the node's network namespace. If the listener is not represented by a port reservation in the admitted Pod spec, scheduling can succeed and the process can instead fail with an address-in-use error. Inspect application logs in that case:

```bash
kubectl -n monitoring logs node-agent-new-example -c agent
kubectl -n monitoring logs node-agent-new-example -c agent --previous
```

`containerPort` alone on an ordinary Pod does not reserve a node port. Separate Pod network namespaces can normally use the same container port.

## Use replacement without surge for an exclusive listener

For an agent that requires exclusive ownership of a fixed host port, use this fragment in the DaemonSet's `spec`:

```yaml
minReadySeconds: 15
updateStrategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 0
    maxUnavailable: 1
```

The old Pod is removed before its replacement is brought up through the normal rolling-update path. This permits a node-local service gap, so account for agent shutdown, image pulls, startup, and readiness checks. A cluster-wide Service may still have healthy endpoints elsewhere; a node-local client may have none during the transition.

Use meaningful readiness checks and a termination grace period that lets the old agent stop accepting work and release its listener. A longer `minReadySeconds` gives you an observation window after readiness; it cannot make two conflicting listeners coexist.

The [v1.35.0 API validation](https://github.com/kubernetes/kubernetes/blob/v1.35.0/pkg/apis/apps/validation/validation.go) requires exactly one of `maxSurge` and `maxUnavailable` to be nonzero. Set both explicitly when changing strategies, especially if a chart previously configured the other field.

`maxSurge: 0` controls this controller's rolling updates. It is not a global singleton or fencing mechanism across different DaemonSets, force deletion, and node failures. Avoid running another agent controller with the same exclusive listener.

## Enable surge only after removing the shared dependency

Surge can work when both versions use separate Pod networking, distinct host ports supported by clients, or an application-supported listener handoff. It is a design change, not a YAML-only fix.

For a compatible agent, the alternative is:

```yaml
minReadySeconds: 15
updateStrategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

Test that exact overlap on a staging node. Verify both versions can start, readiness reflects actual service, and the old version exits cleanly. Also inspect state files: solving the listener conflict can reveal a shared-storage conflict next.

After applying the chosen strategy, watch the rollout and check node-level telemetry continuity:

```bash
kubectl -n monitoring rollout status daemonset/node-agent --timeout=10m
```

A completed rollout proves controller convergence. Confirming that every node's agent actually serves requests or exports telemetry establishes whether the chosen availability tradeoff worked for your workload.
