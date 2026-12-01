# How to Verify That a Changed Liveness Probe Reached Every StatefulSet Pod

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, StatefulSet, Troubleshooting

Description: Compare StatefulSet templates, revision labels, and live Pod probe fields to find replicas that still use an older liveness configuration.

You increased a StatefulSet's liveness timeout, but one replica still restarts with the old timing. A successful manifest apply proves that the API accepted a change. It does not prove that every existing Pod now contains that probe configuration.

Treat this as a three-part comparison: the intended configuration, the StatefulSet template stored by the API, and the individual Pod specifications. Revision labels help explain the rollout, but the actual probe fields are the final evidence.

## Inspect the stored template and update policy

The following examples use a StatefulSet named `cache` in namespace `app` and a container named `cache`. They require `jq` locally.

```bash
kubectl get statefulset cache -n app -o json > statefulset.json
jq '{
  generation: .metadata.generation,
  observedGeneration: .status.observedGeneration,
  updateStrategy: .spec.updateStrategy,
  currentRevision: .status.currentRevision,
  updateRevision: .status.updateRevision,
  desiredReplicas: .spec.replicas,
  updatedReplicas: .status.updatedReplicas,
  readyReplicas: .status.readyReplicas,
  probe: [.spec.template.spec.containers[]
    | select(.name == "cache") | .livenessProbe]
}' statefulset.json
```

Verify the endpoint or command, timeout, period, failure threshold, and any startup probe that gates liveness. If the template still contains the old values, investigate your Helm values, rendered manifests, GitOps revision, or operator configuration before touching Pods.

A lagging `observedGeneration` indicates that the controller has not yet reported observing the current specification. A matching value still does not prove every Pod was replaced.

## Inventory only Pods owned by this StatefulSet

Labels can be shared with other resources, so filter owner references by the StatefulSet UID:

```bash
sts_uid=$(jq -r '.metadata.uid' statefulset.json)
kubectl get pods -n app -o json > pods.json
jq --arg uid "$sts_uid" '
  .items[]
  | select(any(.metadata.ownerReferences[]?;
      .uid == $uid and .controller == true))
  | {
      pod: .metadata.name,
      uid: .metadata.uid,
      revision: .metadata.labels["controller-revision-hash"],
      deleting: .metadata.deletionTimestamp,
      probe: [.spec.containers[]
        | select(.name == "cache") | .livenessProbe]
    }
' pods.json
```

An empty `probe` array means that the named container was not found. A `null` entry means the container exists without a liveness probe. Neither should silently count as a successful comparison.

Compare each result with the stored template. API defaulting can add fields that were absent from your source YAML, so compare the API-returned objects and the settings you intended to change. Admission webhooks can also mutate Pod configuration; investigate differences even when revision labels match.

Check that the inventory contains the expected number of owned Pods and that none remains stuck terminating. A query returning no mismatches is not useful if it returned no Pods at all.

## Explain mixed probe configurations

The [StatefulSet update documentation](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#update-strategies) describes two common reasons for an incomplete rollout:

- With `OnDelete`, changing the template does not automatically replace existing Pods. Follow the application's documented replacement procedure.
- With a partitioned `RollingUpdate`, only ordinals at or above the partition receive the new template. Lower ordinals intentionally retain the earlier revision, including its probe.

For an ordinary ordered rolling update, an unhealthy replacement can block progress to the next Pod. Inspect the first blocked replica's events, startup behavior, and readiness instead of assuming the liveness change was ignored.

A partition is an ordinal boundary, not a count of Pods to update. Check `.spec.ordinals.start` if your StatefulSet uses nonzero starting ordinals. Deleting a Pod below the partition can recreate it with the old revision, so deletion alone may not apply your intended probe.

## Use rollout status as supporting evidence

For a rolling update, wait with a bounded deadline:

```bash
kubectl rollout status statefulset/cache -n app --timeout=5m
```

The [`kubectl rollout status` reference](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_rollout/kubectl_rollout_status/) documents the timeout. A timeout stops this client from waiting; it does not roll back the StatefulSet or cancel controller work.

A completed partitioned rollout can still leave lower ordinals on the old template by design. Always repeat the per-Pod probe inventory after the rollout command, especially when the requirement is “every replica has the new timeout.”

## Apply the correction through the owning configuration

If the partition was intentional, advance it only after the canary's application checks pass. If the workload uses `OnDelete`, replace members one at a time in the order required by its database or application runbook. Preserve quorum, storage identity, and replication safety.

Do not attempt to patch an existing Pod's probe as a substitute for updating its owner. Kubernetes restricts [in-place Pod specification changes](https://kubernetes.io/docs/concepts/workloads/pods/#pod-update-and-replacement); a replacement is normally needed for this configuration.

Finally, observe restart counts and probe events after all intended replicas match. The new configuration may be present while the underlying application still fails the check. Separate deployment verification from the next question: whether the revised liveness contract correctly identifies a condition that restarting the container can fix.
