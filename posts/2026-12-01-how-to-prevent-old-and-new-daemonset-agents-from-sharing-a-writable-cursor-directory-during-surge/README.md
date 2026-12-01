# How to Prevent Old and New DaemonSet Agents from Sharing a Writable Cursor Directory During Surge

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, DaemonSet, Logging

Description: Prevent concurrent writes to node-local log cursors during DaemonSet updates, and understand the replay and continuity tradeoffs of isolated state directories.

---

A log agent's cursor directory records how far it has read each source. Persisting it on the node lets a replacement agent continue after a Pod disappears. That useful property becomes a hazard when a surge update starts the replacement before the old agent stops: both processes may open the same writable state.

The fix depends on whether the agent supports concurrent ownership. Kubernetes does not add locking or cursor migration to a `hostPath` mount.

## Trace the actual host directory

A container path is only one part of the mapping. Inspect both versions' volume mounts and their backing volumes:

```bash
kubectl -n logging get pod log-agent-old-example -o json |
  jq '{node: .spec.nodeName,
       containers: [.spec.containers[] | {name, volumeMounts}],
       volumes: .spec.volumes}'

kubectl -n logging get pod log-agent-new-example -o json |
  jq '{node: .spec.nodeName,
       containers: [.spec.containers[] | {name, volumeMounts}],
       volumes: .spec.volumes}'
```

Replace the Pod names and verify their DaemonSet owner references. If both Pods run on the same node and mount `/var/lib/log-agent` from the host, using `/data` in one container and `/state` in the other does not isolate the files. Neither does putting the Pods in separate namespaces. The [Kubernetes volume documentation](https://kubernetes.io/docs/concepts/storage/volumes/#hostpath) describes `hostPath` as a path from the node filesystem.

Also inspect agent arguments and configuration. A writable mount is harmless to cursors if the agent actually stores them elsewhere; a second hidden state directory can defeat an otherwise correct migration.

## Decide who owns the cursor

| State design | Suitable update approach | Main tradeoff |
| --- | --- | --- |
| One persistent cursor per node, single writer | Replace without surge | Temporary collection gap |
| Separate state per concurrent instance | Surge may be possible | Replay or skipped history depends on startup policy |
| Vendor-supported shared state and ownership transfer | Follow that agent's protocol | Requires more than Kubernetes readiness |

This is an application contract. For example, [Filebeat requires distinct data paths for multiple instances on one host](https://www.elastic.co/docs/reference/beats/filebeat/configuration-path). Edge Delta's [second-agent installation guide](https://docs.edgedelta.com/second-agent-same-cluster/) explicitly calls for a separate persistent cursor path to avoid conflicting cursor writes. Do not assume every collector has the same file format or locking behavior.

## Preserve one persistent cursor by avoiding overlap

For an ordinary single-writer agent, put this fragment under the DaemonSet's `spec`:

```yaml
updateStrategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 0
    maxUnavailable: 1
minReadySeconds: 10
```

Normal rolling updates now remove the old Pod before replacing it. Keep the stable node directory so the replacement can load the previous checkpoint. Configure graceful shutdown and verify that the application flushes its cursor before exiting.

This setting governs one DaemonSet's update controller. It is not fencing against a second DaemonSet, a force-deleted process that is still alive, or an application that launches multiple writers itself. Keep any application locking enabled.

If an old healthy agent holds a lock and the new agent waits for it before becoming Ready, surge can deadlock: Kubernetes retains the old agent while waiting for the new one. Making the waiting agent report Ready merely to break that cycle hides the real ownership problem.

The [DaemonSet API](https://github.com/kubernetes/kubernetes/blob/v1.35.0/staging/src/k8s.io/api/apps/v1/types.go) documents the surge availability sequence. It does not promise an application-level checkpoint handoff.

## Isolate concurrent instances deliberately

Separate directories can prevent file collisions when you intentionally run a canary or parallel agent. For Edge Delta, the documented Helm values for a second release include:

```yaml
persistingCursorProps:
  hostMountPath: /var/lib/edgedelta-canary
  containerMountPath: /var/lib/edgedelta-canary
```

Use the corresponding options for your pinned chart version and inspect the rendered Pod spec. A separate release path isolates that release from production; old and new Pods **within the canary release** still share its path during surge.

Per-Pod isolation can use a downward API UID and `subPathExpr`. This illustrative container fragment mounts a different subdirectory for each Pod:

```yaml
env:
  - name: POD_UID
    valueFrom:
      fieldRef:
        fieldPath: metadata.uid
volumeMounts:
  - name: cursor-root
    mountPath: /var/lib/agent
    subPathExpr: $(POD_UID)
```

Pair it with a properly permissioned `cursor-root` volume and configure the agent to use that mount. Kubernetes documents [environment expansion for subpaths](https://kubernetes.io/docs/concepts/storage/volumes/#using-subpath-with-expanded-environment-variables). A container restart in the same Pod retains the UID; a replacement Pod gets a new one.

That new directory starts without the old cursor. Depending on the agent, it may reread retained logs or begin at the end and miss unread records. It also leaves old directories to manage. Use this approach only with an explicit ingestion and cleanup policy; it is not a transparent upgrade of persistent single-writer state.

## Verify continuity, not just readiness

On a staging node, write records with known sequence numbers before, during, and after an update. Confirm the expected cursor directory, absence of ownership errors, and downstream sequence coverage. Count duplicates separately from missing records.

Never copy or delete an active agent's cursor files as a quick repair. Stop the relevant writer and use the agent's documented migration procedure. The successful outcome is a supported ownership transition with understood replay behavior, not merely two green Pods.
