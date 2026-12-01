# How to Tell Whether a Liveness Failure Restarted a Container or Recreated Its Pod

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Troubleshooting, Monitoring

Description: Use Pod UIDs, container IDs, restart counts, and events to distinguish a liveness-triggered container restart from replacement of the entire Pod.

“The Pod restarted” can describe two different events. A kubelet can stop and start a container inside an existing Pod, or a controller can create a replacement Pod object. The distinction matters when investigating lost temporary files, changed IP addresses, repeated initialization, and unexpected rescheduling.

For a typical long-running workload with restart policy `Always`, repeated liveness failures restart the affected container within its existing Pod. They do not normally ask the scheduler to create a new Pod. Confirm what happened using identity and event evidence instead of the Pod name alone.

## Capture the Pod and container identities

Save a snapshot before reproducing the problem in a controlled environment:

```bash
kubectl get pod -n app payments-0 -o json > pod-before.json
jq '{
  name: .metadata.name,
  uid: .metadata.uid,
  created: .metadata.creationTimestamp,
  node: .spec.nodeName,
  podIP: .status.podIP,
  owners: .metadata.ownerReferences,
  containers: [.status.containerStatuses[]? | {
    name, containerID, restartCount, state, lastState
  }]
}' pod-before.json
```

Run the same collection after the incident, saving it as `pod-after.json`. The commands require `jq` locally. Include `.status.initContainerStatuses` too when investigating restartable init sidecars; regular container status alone does not cover those entries.

The [Kubernetes Pod lifecycle documentation](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-lifetime) identifies a Pod by its UID. A replacement can reuse a name, especially in a StatefulSet, but it receives a new UID.

## Classify the change before assigning a cause

| Evidence | Interpretation |
| --- | --- |
| Same Pod UID, new container ID, higher restart count | Container restarted within the existing Pod |
| New Pod UID, even with the same name | A replacement Pod object was created |
| Same UID and container ID, readiness changed | State changed without proving a restart |
| Pod no longer exists | Use historical events, audit records, and controller history to find the replacement or deletion |

A new container ID is stronger evidence than a display string changing from `Running` to `CrashLoopBackOff`. The latter describes a waiting/backoff condition, not a new Pod identity. Restart counts are useful operational counters but should not be treated as a permanent audit log across runtime or node state loss.

A Pod is bound to a node once. If a workload appears on another node, it is normally running in a different Pod object. Compare UIDs rather than inferring identity from a reused name or IP address.

## Establish whether liveness caused the container restart

Read events for the original UID:

```bash
old_uid=$(jq -r '.metadata.uid' pod-before.json)
kubectl get events -n app \
  --field-selector "involvedObject.uid=${old_uid}" \
  --sort-by=.metadata.creationTimestamp
```

Look for a sequence of liveness failures followed by a kubelet termination/restart message. Check the affected container name, failure threshold, and timestamps. The [probe configuration guide](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/) explains how repeated liveness failure triggers container recovery under the applicable restart policy.

Then inspect the previous container instance's application logs when available:

```bash
kubectl logs -n app payments-0 -c payments --previous --timestamps
```

A termination exit code by itself does not prove the cause. For example, exit 137 is consistent with a process receiving `SIGKILL`, but it does not uniquely identify an out-of-memory kill. Correlate the termination reason, kubelet events, resource evidence, and application shutdown logs.

A liveness failure can also occur shortly before an independent rollout or eviction. Temporal proximity alone does not establish that the probe created the new Pod.

## Investigate the controller when the UID changed

Inspect the Pod's owner reference. A Deployment typically owns a ReplicaSet that owns its Pods; a StatefulSet directly manages its named members. Compare the workload template and revision history, and check for rollout actions, scaling, node maintenance, eviction, or manual deletion.

If an operator manages the workload, inspect its events and supported status conditions too. Do not assume the kubelet caused replacement merely because the old Pod had failing probes. Audit logs, when enabled and retained, can identify the actor that issued a deletion or workload update.

For a StatefulSet, `payments-0` before and after replacement can look deceptively unchanged in a short `kubectl get pods` listing. Its new UID and creation timestamp distinguish the two objects even when the ordinal and attached persistent storage stay the same.

## Explain what data survives

An [`emptyDir` volume](https://kubernetes.io/docs/concepts/storage/volumes/#emptydir) survives a container crash within its Pod. It is removed when that Pod is removed from its node. This is one reason a container restart and a Pod replacement can have very different application effects.

A persistent volume has its own lifecycle and retention configuration. Do not infer deletion or preservation of persistent data solely from a changed Pod UID. Check the actual volume type and the owning controller's policies.

For monitoring, retain Pod UID, container name, container ID, restart count, and relevant events alongside application logs. Those fields let you answer two separate questions during the next incident: which runtime object changed, and what evidence explains why it changed.
