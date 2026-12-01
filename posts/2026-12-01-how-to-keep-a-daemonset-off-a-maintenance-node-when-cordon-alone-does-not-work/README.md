# How to Keep a DaemonSet Off a Maintenance Node When Cordon Alone Does Not Work

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, DaemonSet, Node Maintenance

Description: Use explicit node eligibility to keep an optional DaemonSet off a maintenance node, verify removal, and restore the agent without relying on cordon.

---

You cordon a node, delete its log-agent Pod, and watch the Pod return. The node is still marked `SchedulingDisabled`, so why did Kubernetes schedule another agent?

DaemonSet Pods automatically tolerate `node.kubernetes.io/unschedulable`. Cordon prevents ordinary new scheduling, but it is not an exclusion policy for a DaemonSet. The [DaemonSet tolerations documentation](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/#taints-and-tolerations) describes this behavior.

To keep an optional agent off a node, change whether that node is eligible for that particular DaemonSet. Plan this separately from draining application workloads.

## Establish the scope of maintenance

Identify the agent and its controller before removing anything:

```bash
kubectl -n observability get daemonset node-agent -o yaml
kubectl get pods --all-namespaces \
  --field-selector spec.nodeName=worker-a -o wide
```

Check whether the component provides networking, storage attachment, security enforcement, or telemetry only. Removing a network or storage DaemonSet while workloads are terminating can break the maintenance process itself. Follow the component's maintenance documentation for essential infrastructure.

The example below is for an optional agent whose temporary absence is an accepted maintenance condition.

## Use an explicit enablement label

A useful placement rule is a positive label that means the node should run the agent. In the DaemonSet Pod template:

```yaml
spec:
  template:
    spec:
      nodeSelector:
        kubernetes.io/os: linux
        observability.example.com/agent-enabled: "true"
```

Only nodes carrying both labels are eligible. The `observability.example.com` key is an example; use a label namespace and ownership process appropriate for your cluster.

If this selector is new, introduce it as a planned deployment change before maintenance. First label every intended node, review the resulting eligible set, and then deploy the selector. Editing a DaemonSet Pod template can trigger a fleet-wide rollout under `RollingUpdate`; adding the gate is not inherently a node-local operation.

For an example three-node eligible set:

```bash
kubectl label nodes worker-a worker-b worker-c \
  observability.example.com/agent-enabled=true --overwrite
kubectl get nodes -l 'observability.example.com/agent-enabled=true' -o wide
```

Use your complete intended inventory, not these example node names. Keep the same rule in the chart or GitOps source, and ensure node provisioning assigns the label to new eligible nodes.

## Exclude the maintenance node

Once the DaemonSet already uses the enablement selector, remove the label from just the maintenance node:

```bash
kubectl cordon worker-a
kubectl label node worker-a observability.example.com/agent-enabled-
```

Cordon handles ordinary scheduling. Removing the label changes this DaemonSet's eligibility. The [DaemonSet update documentation](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/#updating-a-daemonset) explains that changing node labels causes the controller to add Pods on newly matching nodes and remove Pods from nodes that no longer match.

This node-label reconciliation also matters with `OnDelete`: that strategy controls template updates, not a promise to preserve a Pod after its node stops matching the DaemonSet.

Do not delete the whole DaemonSet or alter its Pod label selector. The Pod selector identifies controller ownership and is immutable; it is different from the Pod template's node selector.

## Verify that the agent actually left

Capture the controller UID and list its Pods on the target node:

```bash
ds_uid=$(kubectl -n observability get daemonset node-agent -o jsonpath='{.metadata.uid}')
kubectl -n observability get pods \
  --field-selector spec.nodeName=worker-a -o json |
  jq -r --arg uid "$ds_uid" '.items[] |
    select(any(.metadata.ownerReferences[]?;
      .uid == $uid and .controller == true)) |
    [.metadata.name, .metadata.uid, (.metadata.deletionTimestamp // "ACTIVE")] | @tsv'
```

Repeat the read until no owned Pods remain. If a Pod is terminating, allow its graceful shutdown and investigate any finalizer or node connectivity issue. Do not assume that a changed desired count proves the process has stopped, particularly on an unreachable node.

Check other nodes as well: their agents should remain available. Reconcile the expected eligible node list with actual owned Pods rather than accepting equal aggregate counts without inspecting placement.

## Why a custom taint is not always enough

A custom `NoSchedule` taint can prevent new Pods that lack a matching toleration, but it does not evict an existing Pod. A broad toleration in the agent chart can make that taint ineffective anyway. `NoExecute` has eviction semantics and may affect other workloads, so it is a substantially different maintenance action. See [taints and tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/).

A dedicated eligibility label makes the intended scope visible. Ensure no automation immediately restores it during maintenance.

## Restore and verify

After the node work is complete, restore the enablement label:

```bash
kubectl label node worker-a observability.example.com/agent-enabled=true --overwrite
```

The DaemonSet can recreate its Pod while the node remains cordoned. Identify the new owned Pod, wait for readiness, and confirm the agent's actual function, such as fresh telemetry. Then uncordon the node according to the broader maintenance procedure.

Record both removal and restoration in your maintenance automation. A forgotten exclusion label can leave a healthy node permanently without its observability agent.
