# How to Inspect DaemonSet ControllerRevisions Before Rolling Back a Broken Agent Image

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, DaemonSet, Troubleshooting

Description: Identify the correct DaemonSet ControllerRevision, inspect its saved Pod template, and verify the scope and result of an agent rollback.

---

Rolling back to the previous revision is convenient only when the previous revision is the one you want. During a failed agent deployment, someone may have changed a probe, an environment variable, and the image in separate updates. The immediately preceding revision can still contain the broken image.

Inspect the saved templates before choosing a rollback target. Kubernetes stores DaemonSet history in `ControllerRevision` objects, which represent more than an image tag.

## Save the current state and list history

First coordinate with the deployment or GitOps process so it does not immediately reapply the broken template. Save evidence in an appropriately protected local directory:

```bash
kubectl -n observability get daemonset node-agent -o yaml > node-agent-before.yaml
kubectl -n observability rollout history daemonset/node-agent
```

The history listing gives revision numbers and any recorded change-cause annotations. An annotation is a human description, not proof of the image or configuration inside the revision.

Inspect a candidate with the supported history interface:

```bash
kubectl -n observability rollout history daemonset/node-agent --revision=7
```

Here `7` is an example. Select an actual revision shown by your cluster. The [official rollback task](https://kubernetes.io/docs/tasks/manage-daemon/rollback-daemon-set/) documents these commands and the relationship to ControllerRevisions.

## Filter ControllerRevisions by owner UID

Revision numbers are meaningful within a controller's history. Names and label selectors alone can include unrelated objects or resources from an earlier DaemonSet with the same name.

```bash
ds_uid=$(kubectl -n observability get daemonset node-agent -o jsonpath='{.metadata.uid}')

kubectl -n observability get controllerrevisions.apps -o json |
  jq -r --arg uid "$ds_uid" '
    [.items[] |
      select(any(.metadata.ownerReferences[]?;
        .uid == $uid and .controller == true))] |
    sort_by(.revision)[] |
    [.metadata.name, (.revision | tostring),
     ([.data.spec.template.spec.containers[]? |
       (.name + "=" + .image)] | join(","))] | @tsv'
```

The output maps each retained revision to its saved container images. This also makes sidecar image changes visible. Review init-container images separately when they affect startup.

For the selected object, inspect the complete stored template:

```bash
kubectl -n observability get controllerrevision.apps node-agent-examplehash \
  -o json | jq '.data.spec.template'
```

Replace `node-agent-examplehash` with a name from the UID-filtered list. Check images, arguments, probes, security context, service account, volume definitions, and ConfigMap or Secret references. A revision that restores the desired image may also restore an obsolete node selector or mount.

The stored data is a strategic merge patch; seeing a `$patch` directive is expected. Avoid manually editing the ControllerRevision or applying its raw data as if it were a complete DaemonSet manifest.

## Understand what rollback can restore

The [kubectl v1.35.0 rollback implementation](https://github.com/kubernetes/kubernetes/blob/v1.35.0/staging/src/k8s.io/kubectl/pkg/polymorphichelpers/rollback.go) restores the recorded Pod template. It does not rewind every part of the environment.

| Item | What to verify |
| --- | --- |
| Container image reference | The registry still serves the intended artifact; use immutable digests |
| ConfigMap or Secret reference | The referenced object's contents may have changed independently |
| Host-mounted cursor or database | State may have been migrated by the failed version |
| Update strategy and availability settings | These are outside the saved Pod template |

A mutable tag can resolve to a different image today. A previously working binary can also fail against a newer cursor format. Check those dependencies before replacing healthy old Pods that remain.

History retention is finite. `revisionHistoryLimit` controls how much old history is kept, so an absent revision cannot be recovered by guessing its number. Use your version-controlled manifest and artifact records if the needed history has been removed.

## Preview, then roll back the chosen revision

A client-side dry run previews the template selected by kubectl:

```bash
kubectl -n observability rollout undo daemonset/node-agent \
  --to-revision=7 --dry-run=client
```

It reads cluster history but does not validate that the resulting workload will run. Once the template and its dependencies are verified, perform the actual rollback:

```bash
kubectl -n observability rollout undo daemonset/node-agent --to-revision=7
kubectl -n observability rollout status daemonset/node-agent --timeout=10m
```

The second command applies to `RollingUpdate`. With `OnDelete`, restoring the template does not automatically replace existing Pods; plan explicit, controlled replacements and verify each node before continuing.

## Verify the recovered agent

Check the current template and the Pods owned by the DaemonSet. Inspect both their requested image references and reported `imageID` values, accounting for platform-specific image digests on mixed-architecture clusters. Confirm readiness, fresh telemetry from every expected node, and compatibility with persisted state.

Finally, update the deployment source so the next reconciliation preserves the recovery. A successful `rollout undo` response confirms that a template change was requested. The per-node application checks establish that the agent has actually recovered.
