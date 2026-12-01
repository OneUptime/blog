# How to Put a CI Timeout Around a DaemonSet Rollout That Has No Deployment Progress Deadline

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, DaemonSet, CI/CD

Description: Bound DaemonSet rollout waits in CI, retain diagnostic evidence on failure, and avoid treating a client timeout as a stopped or rolled-back update.

---

A DaemonSet update can wait indefinitely when a replacement agent never becomes Ready. A CI job that runs `kubectl rollout status` without a timeout can wait with it.

Deployments have a `progressDeadlineSeconds` field. DaemonSets do not expose that field in their [API specification](https://github.com/kubernetes/kubernetes/blob/v1.35.0/staging/src/k8s.io/api/apps/v1/types.go). Adding a Deployment setting to a DaemonSet manifest does not create the same behavior. Put the timeout in the client workflow and decide separately how to recover the workload.

## Set two time limits

Use a bounded rollout watch:

```bash
kubectl -n observability rollout status daemonset/node-agent --timeout=8m
```

The [kubectl reference](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_rollout/kubectl_rollout_status/) defines `--timeout` as the watch timeout; zero means no timeout. A failed watch returns a nonzero exit status, which CI must preserve.

Also set a job-level timeout in your CI system. That larger bound covers apply operations, authentication, API calls, evidence collection, and a hung client process. For example, an eight-minute rollout allowance inside a fifteen-minute job leaves time to collect diagnostics. Choose durations from measured image-pull, startup, readiness, and `minReadySeconds` behavior across your node count.

A per-request timeout is useful for ordinary reads and writes, but is not a substitute for a rollout watch or whole-job deadline.

## Preserve the original failure

The following Bash example assumes `daemonset.yaml` contains exactly one DaemonSet named `node-agent` in `observability`, and that Bash, jq, and kubectl are available. Serialize CI jobs that modify this resource. Adapt the output directory to your CI artifact mechanism.

```bash
#!/usr/bin/env bash
set -euo pipefail

namespace=observability
daemonset=node-agent
artifacts=rollout-artifacts
mkdir -p "$artifacts"

collect_diagnostics() {
  kubectl --request-timeout=20s -n "$namespace" \
    get daemonset "$daemonset" -o yaml \
    > "$artifacts/daemonset.yaml" 2>&1 || true
  kubectl --request-timeout=20s -n "$namespace" \
    get pods -o json > "$artifacts/pods.json" 2>&1 || true
  kubectl --request-timeout=20s -n "$namespace" \
    get events --sort-by=.metadata.creationTimestamp \
    > "$artifacts/events.txt" 2>&1 || true
}

kubectl --request-timeout=30s -n "$namespace" \
  apply -f daemonset.yaml -o json > "$artifacts/applied.json"
expected_uid=$(jq -er '.metadata.uid' "$artifacts/applied.json")
expected_generation=$(jq -er '.metadata.generation' "$artifacts/applied.json")

if kubectl -n "$namespace" rollout status "daemonset/$daemonset" --timeout=8m; then
  kubectl --request-timeout=20s -n "$namespace" \
    get daemonset "$daemonset" -o json > "$artifacts/completed.json"
else
  rollout_rc=$?
  collect_diagnostics
  exit "$rollout_rc"
fi

if ! jq -e --arg uid "$expected_uid" --argjson gen "$expected_generation" '
  .metadata.uid == $uid and
  .metadata.generation == $gen and
  (.status.observedGeneration // 0) >= $gen and
  (.status.desiredNumberScheduled // 0) > 0 and
  .status.updatedNumberScheduled == .status.desiredNumberScheduled and
  .status.numberAvailable == .status.desiredNumberScheduled
' "$artifacts/completed.json"; then
  collect_diagnostics
  echo "DaemonSet changed concurrently or failed the final coverage gate" >&2
  exit 1
fi
```

Diagnostic commands are best effort so a failed event read cannot overwrite the original rollout failure. The status is captured immediately in the `else` branch. Avoid capturing `$?` after an `echo`, or using `if ! command` and expecting its status to remain the command's original failure code.

Publish the artifacts even when the job fails, with access controls appropriate for workload specs and events. The script intentionally collects no Secret objects, but configuration and diagnostic text can still contain sensitive operational details.

## Check what success actually means

In [kubectl v1.35.0's DaemonSet status viewer](https://github.com/kubernetes/kubernetes/blob/v1.35.0/staging/src/k8s.io/kubectl/pkg/polymorphichelpers/rollout_status.go), completion checks controller observation, updated nodes, and available nodes. It supports `RollingUpdate`; an `OnDelete` rollout needs a different, explicit replacement workflow.

The final check above also rejects a changed resource UID, a concurrent spec generation, and a zero-node rollout. It is still not a complete inventory audit. If CI knows that twelve specific nodes should run the agent, compare those node names with Pods owned by this DaemonSet and verify their availability. Equal counts can hide the wrong eligible set, and status can lag node-label changes.

Do not rely on `--revision` to pin a DaemonSet status watch with kubectl v1.35.0: that implementation does not enforce the revision argument for DaemonSets. Serialize updates and verify the captured identity and generation instead. Add an agent-specific smoke check, such as receiving a fresh telemetry record from each expected node.

## Treat timeout as a failed observation

When the client times out, Kubernetes continues reconciling. The timeout does not pause the DaemonSet, delete the new Pods, or revert its image. A Deployment progress deadline also should not be mistaken for automatic rollback.

Inspect the saved events and Pods to distinguish scheduling failures, image pulls, readiness failures, and application crashes. Then correct the manifest or deliberately roll back a verified revision. Blindly retrying CI can change the resource while an earlier rollout is still active, making the evidence harder to interpret.
