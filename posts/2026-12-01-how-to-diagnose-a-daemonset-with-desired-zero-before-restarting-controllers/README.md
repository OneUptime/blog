# How to Diagnose a DaemonSet with DESIRED Zero Before Restarting Controllers

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, DaemonSet, Troubleshooting

Description: Separate node eligibility, stale controller status, and Pod creation failures when a Kubernetes DaemonSet reports DESIRED zero.

---

A DaemonSet showing `DESIRED 0` is not necessarily broken. It may correctly select no nodes. Restarting the controller manager will not fix a misspelled node label, an obsolete node name, or a taint the agent does not tolerate.

The useful first question is whether zero describes the current placement rules or an old status observation. Then distinguish nodes the controller considers eligible from Pods that exist but cannot start.

## Capture the object and its generation

Use the namespace and cluster context where the agent is supposed to run:

```bash
kubectl config current-context
kubectl -n observability get daemonset node-agent -o json |
  jq '{uid: .metadata.uid,
       generation: .metadata.generation,
       observedGeneration: .status.observedGeneration,
       desired: .status.desiredNumberScheduled,
       current: .status.currentNumberScheduled,
       available: .status.numberAvailable,
       nodeName: .spec.template.spec.nodeName,
       nodeSelector: .spec.template.spec.nodeSelector,
       affinity: .spec.template.spec.affinity,
       tolerations: .spec.template.spec.tolerations}'
kubectl get nodes -o wide
```

A newly created object can briefly have absent or old status. If `observedGeneration` trails `generation`, the controller has not reported observation of the latest spec. Recheck after allowing reconciliation time. Equal generations are useful evidence, but do not prove that a node-label change has been observed: node changes do not increment the DaemonSet's generation.

Save the object and timestamps before intervening. A delete-and-recreate operation changes its UID and can erase useful evidence about the original controller relationship.

## Calculate eligibility from the saved template

The [Kubernetes v1.35.0 controller implementation](https://github.com/kubernetes/kubernetes/blob/v1.35.0/pkg/controller/daemon/daemon_controller.go) calculates desired nodes with `NodeShouldRunDaemonPod`. It checks the template's explicit node name, required node affinity and selector, and relevant untolerated taints, including the DaemonSet's automatically added tolerations.

Check these in order:

1. Does the cluster contain the expected nodes? An empty cluster legitimately has zero desired Pods.
2. Does `spec.template.spec.nodeName` contain a retired or misspelled node name?
3. Do the template's node selector and required node affinity match any nodes?
4. Do remaining nodes have `NoSchedule` or `NoExecute` taints that the effective Pod does not tolerate?

For example, a template fragment might require:

```yaml
nodeSelector:
  kubernetes.io/os: linux
  observability.example.com/agent-enabled: "true"
```

Query the same conjunction:

```bash
kubectl get nodes \
  -l 'kubernetes.io/os=linux,observability.example.com/agent-enabled=true' \
  --show-labels
```

An empty result explains zero unless another constraint or stale observation is also involved. Compare the label keys and values exactly with the rendered resource, not just the Helm values you intended to apply.

Required affinity can add restrictions beyond that selector. Kubernetes combines a node selector with required affinity using AND. Within required affinity, selector terms are OR alternatives, while expressions inside a term must all match. Preferred affinity influences placement preference; it is not a requirement that excludes every node. See [assigning Pods to nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/).

## Inspect taints without broadening access blindly

```bash
kubectl get nodes -o json |
  jq -r '.items[] | [.metadata.name, ((.spec.taints // []) | tojson)] | @tsv'
```

A small cluster containing only tainted control-plane nodes may have no eligible node for an ordinary agent. Add a specific toleration only when that agent is intended to run there. A blanket `operator: Exists` changes placement policy far beyond the immediate symptom.

DaemonSets automatically tolerate several node conditions, including unschedulable nodes, as documented in the [DaemonSet tolerations table](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/#taints-and-tolerations). Cordon alone therefore does not explain why a typical DaemonSet has no eligible nodes. Inspect the actual custom taints and tolerations.

## Distinguish zero desired from failed Pods

| Observation | Next investigation |
| --- | --- |
| Fresh desired count is zero and no node matches | Correct the intended eligibility rule |
| Desired is positive, but no Pods are created | DaemonSet events, admission, quota, controller errors |
| Pods exist and are Pending | Pod scheduling events, resources, volumes, ports |
| Pods are Running but unavailable | Readiness, restarts, application health |

Insufficient CPU can keep a created Pod Pending. It does not belong to the controller eligibility checks above, so it is a poor first explanation for a reconciled desired count of zero.

```bash
kubectl -n observability describe daemonset node-agent
kubectl -n observability get events --sort-by=.metadata.creationTimestamp
```

Correlate events with the resource UID and timestamps; an old event for the same name may concern a previous object. Pod-creation failures may appear as DaemonSet events even when there is no Pod to describe.

## Escalate with evidence

If expected nodes satisfy the rules but status remains inconsistent after reconciliation, inspect controller-manager health and logs through your platform's supported access path. On managed Kubernetes, that may mean control-plane logs or provider support. Look for watch, authorization, API connectivity, or reconciliation errors affecting this resource and other DaemonSets.

After fixing placement, verify the expected node inventory against owned Pods and confirm positive desired, updated, and available counts. Equality at zero does not demonstrate agent coverage. A controller restart becomes a targeted recovery action only after the evidence points to a controller problem.
