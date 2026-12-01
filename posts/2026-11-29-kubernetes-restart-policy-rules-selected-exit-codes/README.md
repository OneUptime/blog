# How to Restart Only Selected Container Exit Codes with Kubernetes `restartPolicyRules`

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Container, Reliability

Description: Use container-level restart rules with a Never fallback to retry selected exit codes, verify the actual termination state, and keep container retries separate from workload retries.

A worker can fail because a dependency is temporarily unavailable or because its configuration is invalid. Restarting both failures forever hides a useful distinction. Kubernetes `restartPolicyRules` lets an application container restart for an explicit set of exit codes while stopping for other outcomes.

The essential combination is **container-level `restartPolicy: Never` plus a matching `Restart` rule**. Setting the fallback to `OnFailure` would still restart every unmatched nonzero exit, defeating an allowlist.

## Check feature support on the control plane and nodes

This guide uses Kubernetes 1.36. `ContainerRestartRules` became beta and enabled by default in 1.35, after being alpha and disabled by default in 1.34. The [pinned feature definitions](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/features/kube_features.go) record those defaults.

Check the cluster version and API schema:

```bash
kubectl version
kubectl explain pod.spec.containers.restartPolicyRules
```

Also verify that the feature is enabled on the API server and the kubelets that can run the workload. An API schema alone does not establish that every worker node supports the behavior, especially during an upgrade.

The rules apply to ordinary application containers and regular init containers. This example uses an application container. Native sidecars have their own `Always` lifecycle; the separate `RestartAllContainers` action resets the whole Pod and is a different recovery policy.

## Give the application a clear exit-code contract

For this example, define two retryable outcomes:

| Exit code | Application meaning in this example | Desired result |
| --- | --- | --- |
| `0` | Work completed | Stop |
| `1` | An unclassified or permanent failure | Stop |
| `42` | A known transient dependency failure | Restart this container |
| `75` | Another explicitly retryable failure | Restart this container |

These meanings are your application's contract, not meanings assigned by Kubernetes. Kubernetes matches the integer exit status. Preserve that status through shell wrappers; a final successful `echo` or `exit 0` can accidentally hide a failed command. Use `exec` when a wrapper's final action is to launch the real worker.

Rules are evaluated in order, and the first matching rule wins. If nothing matches, Kubernetes uses the container's explicit fallback policy. The [1.36 rule evaluator](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/api/v1/pod/util.go) implements this ordering and fallback. `In` matches listed codes; `NotIn` matches codes outside a list. Use `In` for a small allowlist so new, unexpected failures do not become retryable automatically.

## Run a worker that fails once, then succeeds

Save this as `restart-selected.yaml`. It is a test Pod that writes a marker into an `emptyDir`, exits with `42` on the first invocation, then exits successfully on the next invocation:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: restart-selected
  namespace: default
spec:
  restartPolicy: Never
  containers:
  - name: worker
    image: busybox:1.37.0
    restartPolicy: Never
    restartPolicyRules:
    - action: Restart
      exitCodes:
        operator: In
        values: [42, 75]
    env:
    - name: STATE_DIR
      value: /state
    - name: FIRST_EXIT
      value: "42"
    command: ["sh", "-c"]
    args:
    - |
      set -eu
      if [ ! -e "$STATE_DIR/attempted" ]; then
        : > "$STATE_DIR/attempted"
        echo "First attempt exits with $FIRST_EXIT"
        exit "$FIRST_EXIT"
      fi
      echo "Second attempt completed"
      exit 0
    volumeMounts:
    - name: state
      mountPath: /state
  volumes:
  - name: state
    emptyDir: {}
```

Both policies are explicit for different reasons. The Pod policy supplies the ordinary default; the container policy is the fallback for this container's rules. Kubernetes requires the container-level policy whenever rules are present, even if it equals the Pod policy. A rule is nested under the container, not directly under `spec`. These requirements are checked in the [Pod API validation](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/apis/core/validation/validation.go).

The volume is what makes the second invocation behave differently. Files in an `emptyDir` survive a container restart, but are removed with the Pod. A marker in the container's writable filesystem would not provide the same restart persistence. See the [volume lifecycle documentation](https://kubernetes.io/docs/concepts/storage/volumes/).

Preview the admitted manifest, confirm that both container fields remain present, then create the Pod:

```bash
kubectl create --dry-run=server -f restart-selected.yaml -o yaml
kubectl create -f restart-selected.yaml
kubectl get pod restart-selected -n default --watch
```

In a normal uninterrupted run, the first exit matches `42`, the container restarts within the same Pod, and the second exit of `0` falls back to `Never`. The single-container Pod can then finish successfully. Stop the watch with Ctrl-C after observing the result.

## Inspect both the current and previous termination

Capture the Pod and check its stored policies:

```bash
kubectl get pod restart-selected -n default -o json > pod.json
jq '{
  podPolicy: .spec.restartPolicy,
  containers: [.spec.containers[]
    | {name, restartPolicy, restartPolicyRules}]
}' pod.json
```

Then inspect the worker's state:

```bash
jq '{
  uid: .metadata.uid,
  phase: .status.phase,
  worker: [.status.containerStatuses[]?
    | select(.name == "worker")
    | {restartCount, state, lastState}]
}' pod.json
```

After the expected two invocations, look for `restartCount: 1`, a current termination with exit code `0`, and the previous termination with exit code `42`. During backoff or startup, the current state may instead be waiting or running. An empty `worker` array means this snapshot has no worker status yet.

Read the logs and events when the result differs:

```bash
kubectl logs restart-selected -n default -c worker
kubectl logs restart-selected -n default -c worker --previous
kubectl describe pod restart-selected -n default
```

`--previous` reads the preceding container instance when its logs are still available. The Pod UID helps distinguish an in-place container restart from a controller creating a replacement Pod. The [container status API](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/staging/src/k8s.io/api/core/v1/types.go) defines the state, previous state, and restart count fields.

## Test the exits that must stay stopped

A successful retry is only half the test. Make copies of the manifest with distinct Pod names and change `FIRST_EXIT` for each run. A fresh Pod gives each variation a fresh marker volume.

| `FIRST_EXIT` | Expected ordinary execution |
| --- | --- |
| `42` or `75` | First invocation terminates, one restart occurs, second invocation exits `0` |
| `1` | The first invocation fails and stays stopped; no rule matches |
| `0` | The first invocation succeeds and stays stopped; no rule matches |

Do not set the container fallback to `OnFailure` when testing the `1` case: that would deliberately permit the restart. Likewise, including `0` in the `In` list would make a successful exit restartable. The application needs to return a code outside the list when retrying is no longer useful.

## Keep retry scope and limits explicit

`Restart` restarts the selected container; it does not rerun every container or reschedule the Pod onto another node. Restarts remain subject to kubelet backoff. A matching exit can therefore appear as `CrashLoopBackOff` while the next attempt waits, and timing depends on the cluster's backoff configuration. The [Pod lifecycle documentation](https://v1-36.docs.kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#individual-container-restart-policy-and-rules) describes these behaviors.

The rule has no maximum-attempt counter. If a worker keeps returning `42`, it can keep requesting another attempt. Put a retry budget or deadline in the application's recovery design, and review the owning controller's retry policy separately. A Job may create another Pod after a non-retryable container failure; this allowlist does not disable Job-level retry behavior.

Finally, `Never` is not an exactly-once execution guarantee. Kubelet or runtime state loss can cause a container to run again; the [restart helper](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/kubelet/container/helpers.go) explicitly handles missing and unknown container state separately from ordinary terminated-state rules. Use idempotent operations or durable checkpoints when repeating work would be harmful. The demo's Pod-local marker illustrates restart persistence, not durable business completion.
