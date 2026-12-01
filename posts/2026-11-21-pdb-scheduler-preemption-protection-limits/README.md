# Why a PodDisruptionBudget Did Not Protect a Pod from Scheduler Preemption—and What Protection Actually Works

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Monitoring, High Availability

Description: Explain why scheduler preemption can violate a PodDisruptionBudget, identify the disruption path, and choose priority, capacity, and placement controls that address the cause.

A PodDisruptionBudget can report zero allowed disruptions and still lose a Pod to scheduler preemption. Kubernetes explicitly treats PDB protection during preemption as best effort. The scheduler prefers victims whose removal respects budgets, but it can remove lower-priority Pods when no suitable alternative avoids a violation.

That behavior is different from a normal eviction request rejected because the budget is exhausted. Before making the PDB stricter, establish which component initiated the disruption and what scheduling constraint it was trying to resolve. [Pod priority and preemption](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/).

## Understand the boundary the budget controls

Assume an existing application has three replicas labeled `app: payments`. Its budget is:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: payments
  namespace: production
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: payments
```

With three healthy replicas, the budget normally permits one additional voluntary eviction. If one replica is already unavailable, the remaining availability margin is gone. The selector and readiness state determine which Pods count; the object does not reserve CPU or memory for replacements. [Configuring a PDB](https://kubernetes.io/docs/tasks/run-application/configure-pdb/).

Tools using the Eviction API ask the API server to admit an eviction. That path checks applicable budgets and can reject a request until conditions improve. Direct deletion and other disruption mechanisms are not universally governed by that admission check. [API-initiated eviction](https://kubernetes.io/docs/concepts/scheduling-eviction/api-eviction/).

This explains why increasing `minAvailable` to three is not a universal repair. It can block cooperating maintenance operations while leaving the scheduler-preemption exposure in place.

## Capture evidence before the victim disappears

Inspect the affected Pod while it still exists, replacing the example name:

```bash
kubectl -n production get pod payments-7d8d6f-example -o json |
  jq '{name:.metadata.name,
       node:.spec.nodeName,
       priority:.spec.priority,
       priorityClass:.spec.priorityClassName,
       deletionTimestamp:.metadata.deletionTimestamp,
       disruption:[.status.conditions[]? |
         select(.type == "DisruptionTarget")]}'

kubectl -n production get events \
  --field-selector involvedObject.name=payments-7d8d6f-example \
  --sort-by=.metadata.creationTimestamp
```

On Kubernetes versions exposing the stable disruption condition, `DisruptionTarget` with reason `PreemptionByScheduler` identifies scheduler-initiated preemption. Other reasons point to different paths, such as the Eviction API or taint manager. The condition indicates an intended disruption; an interrupted disruption may not ultimately delete the Pod. Preserve Events and logs because their availability is limited. [Pod disruption conditions](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/).

Inspect the budget alongside that timeline:

```bash
kubectl -n production get pdb payments -o json |
  jq '{generation:.metadata.generation,
       observedGeneration:.status.observedGeneration,
       currentHealthy:.status.currentHealthy,
       desiredHealthy:.status.desiredHealthy,
       disruptionsAllowed:.status.disruptionsAllowed}'
```

A current zero allowance confirms that ordinary voluntary eviction capacity is exhausted. It does not prove that the scheduler is forbidden from choosing a victim.

## Change the policy that caused displacement

If an incoming batch workload should wait for space rather than remove running workloads, give that incoming workload a non-preempting PriorityClass:

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: important-batch-wait
value: 1000
globalDefault: false
preemptionPolicy: Never
description: Prefer this batch work in the queue without preempting other Pods.
```

Reference it with `priorityClassName: important-batch-wait` in the batch workload's Pod template. The value is an example that must fit your platform's hierarchy. `Never` controls whether this Pod may preempt others; setting it on the protected application does **not** make that application immune to higher-priority Pods. [Non-preempting PriorityClasses](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/#non-preempting-priorityclass).

For a critical serving path, review the relative priority of the service and its dependencies together. Making an API more important than the database proxy it needs can move the failure rather than prevent it. Bound who may use high-priority classes and how much capacity those workloads may request.

## Make replacement capacity and placement deliberate

Priority does not create an eligible node. Keep enough capacity for expected high-priority growth and the minimum healthy application footprint. Include resource requests, rollout overlap, node affinity, storage requirements, and failure-domain constraints in that calculation.

Dedicated capacity can reduce contention when enforced correctly. A toleration permits access to a tainted pool but does not force placement there; combine the relevant taints, tolerations, and node affinity when a workload truly requires that pool. A broad toleration on competing workloads can defeat the isolation you expected. [Taints and tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/).

Spread replicas across appropriate failure domains so a single node's loss does not remove every useful replica. Topology spread constraints control placement, not immunity from preemption, and overly strict constraints can leave replacements Pending. [Topology spread constraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/).

Rehearse the actual contention scenario in staging. Record victim selection, remaining ready replicas, replacement scheduling delay, and application errors. Keep the PDB for maintenance protection, but use evidence from the preemption path to decide whether the repair belongs in priority policy, admission limits, capacity, or placement.

## References

- [Kubernetes preemption and PDB limitations](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/)
- [Disruption conditions](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/)
- [Eviction API behavior](https://kubernetes.io/docs/concepts/scheduling-eviction/api-eviction/)
