# How to Stop Unexpected Linux Group Membership with `supplementalGroupsPolicy: Strict`

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Security, Linux, Pod Security

Description: Stop image-defined Linux groups from being merged into container identities, verify node support for Strict policy, and inspect the resulting process groups.

You set a Pod's UID, primary GID, and supplemental groups, then run `id` inside the container and find an extra group. That group may come from the container image's `/etc/group`, even though it appears nowhere in the Pod manifest. This can give the process access to files through a group you did not intend to grant.

Set `spec.securityContext.supplementalGroupsPolicy: Strict` to stop that implicit image-group merge. The policy concerns how the initial container identity is assembled; it does not remove explicit group grants or act as a permanent restriction on every later identity change.

## Understand where the extra group comes from

The [Kubernetes API](https://github.com/kubernetes/kubernetes/blob/v1.36.0/staging/src/k8s.io/api/core/v1/types.go) defines two policies:

| Policy | Image-defined membership |
| --- | --- |
| `Merge`, the default when omitted | Merge the primary user's image-defined groups with the groups supplied for the container |
| `Strict` | Use the supplied groups without merging memberships from the image |

`runAsUser` selects the UID. `runAsGroup` sets the primary GID. `supplementalGroups` supplies additional GIDs, and `fsGroup`, when configured, also contributes a group. Setting `supplementalGroups: []` alone does not select `Strict`; the default merge behavior can still add groups from the image.

For a concrete example, the [official security-context walkthrough](https://v1-36.docs.kubernetes.io/docs/tasks/configure-pod-container/security-context/#implicit-group-memberships-defined-in-etc-group-in-the-container-image) uses an image where UID 1000 belongs to GID 50000. With the default policy, that membership can appear alongside explicitly configured groups. Merely changing `runAsGroup` does not disable the merge.

## Check the nodes before changing the workload

This guide targets Kubernetes 1.36 on Linux. The [1.36 feature-gate definitions](https://github.com/kubernetes/kubernetes/blob/v1.36.0/pkg/features/kube_features.go) mark `SupplementalGroupsPolicy` stable and locked on since 1.35. The container runtime must still support it.

Inspect what each node reports:

```bash
kubectl get nodes -o json |
  jq -r '.items[] |
    [.metadata.name,
     .status.nodeInfo.containerRuntimeVersion,
     (if .status.features.supplementalGroupsPolicy == null
      then "not-reported"
      else (.status.features.supplementalGroupsPolicy | tostring)
      end)] | @tsv'
```

The columns are node, runtime version, and reported support. Require `true` on the nodes that will run this workload; neither `false` nor a missing field establishes support. In a mixed node pool, use your cluster's maintained labels and scheduling rules to select supported nodes. An API server accepting the Pod is not a runtime capability check.

In Kubernetes 1.33 and later, kubelet rejects a `Strict` Pod when the node cannot support the policy, with the reason `SupplementalGroupsPolicyNotSupported`. The older 1.31–1.32 alpha behavior could silently fall back to `Merge`, so do not use that behavior as the basis for an enforcement expectation. See the [documented runtime support and rejection behavior](https://v1-36.docs.kubernetes.io/docs/tasks/configure-pod-container/security-context/#implementations).

## Create a small Strict-policy Pod

Save this as `groups-strict.yaml`. It uses the image from the Kubernetes example and deliberately mounts no persistent volumes, keeping the comparison focused on image membership.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: groups-strict
  namespace: default
spec:
  automountServiceAccountToken: false
  os:
    name: linux
  nodeSelector:
    kubernetes.io/os: linux
  restartPolicy: Never
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 3000
    supplementalGroups: [4000]
    supplementalGroupsPolicy: Strict
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: identity
      image: registry.k8s.io/e2e-test-images/agnhost:2.45
      command: ["sh", "-c", "id && exec sleep 3600"]
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
```

The policy belongs under the **Pod's** `spec.securityContext`. It is not a container-level `securityContext` field. Explicit UID and GID settings also avoid depending on the image's default user.

Check server-side acceptance and that the response retains `Strict`:

```bash
kubectl apply --dry-run=server -f groups-strict.yaml -o json |
  jq -e '.spec.securityContext.supplementalGroupsPolicy == "Strict"'
```

Then create the Pod and check the stored policy and identity:

```bash
kubectl apply -f groups-strict.yaml
kubectl get pod groups-strict -n default -o json |
  jq -e '.spec.securityContext.supplementalGroupsPolicy == "Strict"'
kubectl wait -n default --for=condition=Ready pod/groups-strict --timeout=90s
kubectl logs -n default groups-strict -c identity
kubectl exec -n default groups-strict -c identity -- id
```

For this no-volume example, the expected identity is UID 1000, primary GID 3000, and groups 3000 and 4000, without the image's GID 50000. Group ordering and whether names accompany numbers can vary. The log captures the identity inherited by the startup `id` command; the exec command checks a newly executed process.

If the Pod does not start, inspect the assigned node and events:

```bash
kubectl get pod groups-strict -n default -o wide
kubectl describe pod groups-strict -n default
```

For `SupplementalGroupsPolicyNotSupported`, fix the runtime or select a supported node. Removing `Strict` would restore the merge behavior you were trying to eliminate.

## Compare with Merge without editing a running Pod

Create a separate comparison object from the same manifest, changing only its name and policy:

```bash
kubectl create --dry-run=client -f groups-strict.yaml -o json |
  jq '.metadata.name = "groups-merge"
    | .spec.securityContext.supplementalGroupsPolicy = "Merge"' > groups-merge.json
kubectl apply -f groups-merge.json
kubectl wait -n default --for=condition=Ready pod/groups-merge --timeout=90s
kubectl exec -n default groups-merge -c identity -- id
kubectl exec -n default groups-merge -c identity -- cat /etc/passwd /etc/group
```

The documented example image has a group entry associating `user-defined-in-image` with GID 50000. The comparison should show that membership under `Merge` and its absence under `Strict`. When testing your own image, inspect its user and group files first: if it defines no additional memberships for the selected UID, both policies may produce the same visible groups.

Keep this comparison isolated from application storage. Testing permissive membership on a Pod with sensitive mounts could grant exactly the access you are investigating.

## Read the status without treating it as a live identity monitor

Kubernetes can report the identity initially attached to the first container process:

```bash
kubectl get pod groups-strict -n default -o json |
  jq '.status.containerStatuses[]? |
    {container: .name,
     uid: .user.linux.uid,
     gid: .user.linux.gid,
     supplementalGroups: .user.linux.supplementalGroups}'
```

The [status API definitions](https://github.com/kubernetes/kubernetes/blob/v1.36.0/staging/src/k8s.io/api/core/v1/types.go) describe this as the initial identity. Missing status or `null` values do not prove that no groups were attached. A sufficiently privileged process can later change its identity, so this status is not a continuous audit of every process. For a live main-process check, inspect the `Uid`, `Gid`, and `Groups` entries in `/proc/1/status` in this ordinary container PID namespace.

The example drops capabilities and disables privilege escalation as separate controls. `Strict` itself does not enforce those controls, and it does not authorize which explicit GIDs a workload may request.

## Roll the change into the application deliberately

Set the policy in the workload's Pod template, such as `Deployment.spec.template.spec.securityContext`, and roll out replacement Pods. Verify the admitted configuration, selected node support, and application file access on those new Pods.

If the application loses access to a directory, inspect its numeric ownership and permissions. Add a required GID explicitly only after confirming why it is needed; a previously implicit image membership may have been hiding an undeclared dependency. `Strict` does not change file ownership or replace storage-specific `fsGroup` handling.

Also investigate unexpected groups beyond `/etc/group`. For workloads with persistent volumes, [kubelet can supply additional group IDs associated with those volumes](https://github.com/kubernetes/kubernetes/blob/v1.36.0/pkg/kubelet/kubelet_getters.go). `Strict` suppresses the image merge; it does not establish a universal invariant that every observed group must appear literally in the original manifest.

After the isolated comparison, remove its Pods:

```bash
kubectl delete pod -n default groups-strict groups-merge
```
