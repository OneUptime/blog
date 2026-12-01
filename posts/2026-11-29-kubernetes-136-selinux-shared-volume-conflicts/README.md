# Kubernetes 1.36 SELinux Volume Mounts: Preventing Label Conflicts When Pods Share a Volume

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Kubernetes, SELinux, Security, Storage, Troubleshooting

Description: Audit shared-volume SELinux conflicts in Kubernetes 1.36, distinguish mount-label feature gates, and coordinate Recursive policy changes across workload templates.

---

Mount-time SELinux labeling avoids walking every file on a large volume. It also imposes a constraint: Pods sharing an eligible volume concurrently on the same node must agree on its mount label. A second Pod with a conflicting label can remain in `ContainerCreating` before the application starts.

Kubernetes 1.36 gives administrators tools to find those conflicts before enabling broader mount labeling. Use that preflight to review the actual volume consumers and their owning workloads.

## Establish the exact 1.36 behavior

The [Kubernetes 1.36.0 feature table](https://github.com/kubernetes/kubernetes/blob/v1.36.0/pkg/features/kube_features.go) separates three controls:

| Control | Kubernetes 1.36 state | Purpose |
| --- | --- | --- |
| `SELinuxMountReadWriteOncePod` | Stable, enabled and locked on | Mount labeling for eligible `ReadWriteOncePod` volumes |
| `SELinuxChangePolicy` | Stable, enabled and locked on | Pod policy field and support for the warning controller |
| `SELinuxMount` | Beta, disabled by default | Extends mount labeling to other eligible volume access modes |

Check the effective configuration of your distribution. A 1.36 upgrade alone does not enable the broad `SELinuxMount` gate.

Eligibility also depends on SELinux support, configured Pod/container SELinux options, and the volume implementation. For CSI volumes, the driver must advertise `spec.seLinuxMount: true` in its `CSIDriver` object. Inspect that capability; do not set it yourself to force an unsupported driver into this path.

An unset `seLinuxChangePolicy` is contextual: with broad `SELinuxMount` disabled, eligible `ReadWriteOncePod` volumes use mount labeling while other access modes retain recursive relabeling. Explicit `MountOption` requires that broad gate. These defaults are documented in the [1.36 PodSecurityContext API source](https://github.com/kubernetes/kubernetes/blob/v1.36.0/staging/src/k8s.io/api/core/v1/types.go).

## Audit conflicts before changing the gate

The SELinux warning controller is opt-in even though its supporting feature is stable. Through your control-plane configuration mechanism, enable it in kube-controller-manager. The documented flag for a configuration using the default controller set is:

```text
--controllers=*,selinux-warning-controller
```

Preserve any existing explicit controller selections and exclusions. Managed clusters may require the provider to make this change. Confirm the controller is running and its metrics are scraped; see the [SELinux warning-controller instructions](https://v1-36.docs.kubernetes.io/docs/tasks/configure-pod-container/security-context/#selinuxwarningcontroller).

Query kube-controller-manager metrics in Prometheus, adding your cluster or job selector:

```promql
selinux_warning_controller_selinux_volume_conflict > 0
```

This is a gauge describing current conflicts, not a counter to pass through `rate()`. Its `property` label distinguishes `SELinuxLabel` from `SELinuxChangePolicy`; the other labels identify both Pods, namespaces, and conflicting values. The [controller metric implementation](https://github.com/kubernetes/kubernetes/blob/v1.36.0/pkg/controller/volume/selinuxwarning/metrics.go) exposes these details to administrators, so control access to the metrics endpoint.

The controller can warn about Pods on different nodes because a later scheduling decision could place them together. Its events may conceal another namespace's Pod identity. An empty query result is meaningful only after checking controller and scrape health; it does not prove a disabled controller found no conflicts.

## Inspect the actual sharers

Use a reported Pod to find the PVC and its consumers. For one PVC in one namespace:

```bash
NAMESPACE=team-a
CLAIM=shared-data
kubectl get pods -n "$NAMESPACE" -o json > pods.json
jq --arg claim "$CLAIM" '
  .items[]? |
  [.spec.volumes[]? | select(.persistentVolumeClaim.claimName == $claim) | .name] as $names |
  select($names | length > 0) |
  {pod: .metadata.name, node: .spec.nodeName,
   podSELinux: .spec.securityContext.seLinuxOptions,
   changePolicy: .spec.securityContext.seLinuxChangePolicy,
   consumers: [(.spec.initContainers[]?, .spec.containers[]?, .spec.ephemeralContainers[]?) |
     [.volumeMounts[]? | select(.name as $name | $names | index($name))] as $mounts |
     select($mounts | length > 0) |
     {container: .name, privileged: (.securityContext.privileged // false),
      containerSELinux: .securityContext.seLinuxOptions, mounts: $mounts}]}' pods.json
```

Keep `null` policies and label overrides visible; this inventory does not calculate the runtime's final label. It includes init and ephemeral containers that mount the claim, and preserves `subPath` information. It inventories this PVC reference, not every possible alias of the underlying storage.

Different `subPath` directories do not create independent mount contexts for one shared volume. Also review privileged/unprivileged combinations and the policy used by every consumer. The [upstream migration discussion](https://kubernetes.io/blog/2026/04/22/breaking-changes-in-selinux-volume-labeling/) explains why arrangements that worked with per-file relabeling can conflict with one mount-wide context.

Inspect the reported Pod's events and the CSI capability:

```bash
kubectl describe pod -n "$NAMESPACE" writer-0
kubectl get csidriver -o json |
  jq '.items[] | {driver: .metadata.name, seLinuxMount: .spec.seLinuxMount}'
```

Replace `writer-0` with the actual Pod. A mount conflict differs from an application reaching a mounted directory and receiving a file-access denial; use events to establish which stage failed.

## Coordinate the workload policy

If all consumers intentionally share one security domain, compatible labels and one consistent mount policy may be appropriate. Otherwise, separate the storage or retain recursive relabeling for the arrangement that requires it.

`Recursive` changes the labeling mechanism. It does not grant new access, make arbitrary labels compatible on the same files, or remove the need for suitable SELinux and filesystem permissions. It can also increase startup time on large volumes.

For a Deployment, save this merge patch as `selinux-recursive.patch.json`:

```json
{
  "spec": {
    "template": {
      "spec": {
        "securityContext": {
          "seLinuxChangePolicy": "Recursive"
        }
      }
    }
  }
}
```

Preview it against an affected workload:

```bash
kubectl patch deployment writer -n "$NAMESPACE" --type=merge \
  --patch-file selinux-recursive.patch.json --dry-run=server -o yaml
```

Update the source of truth for **every** workload sharing the volume. For this example, assume `writer` and `reader` are both Deployments. Arrange a maintenance cutover that stops their old consumers and allows their mounts to be released before starting replacements with the new policy. Mixing old mount-option consumers and new recursive consumers can itself block startup.

During that coordinated change, apply the equivalent template updates:

```bash
kubectl patch deployment writer -n "$NAMESPACE" --type=merge \
  --patch-file selinux-recursive.patch.json
kubectl patch deployment reader -n "$NAMESPACE" --type=merge \
  --patch-file selinux-recursive.patch.json
```

Recreate Pods through their workload controllers; editing a template does not change existing Pod security contexts. Adapt the template path and lifecycle for Jobs, CronJobs, StatefulSets, or other owners. Preserve the current labels unless your security design explicitly calls for changing them.

## Verify before broad enablement

Rerun the PVC inventory against the replacement Pods and confirm the expected policy on every consumer. Check startup events, application access, and the conflict gauge with a healthy controller scrape. A running Pod alone does not establish that a later co-location will work.

Test the intended sharing arrangement on an SELinux-enabled staging node with your real CSI driver before enabling broad `SELinuxMount`. Keep the version-specific gate check in the upgrade plan; a forecast in an older release article is not a substitute for the target release's configuration.

The inventory, metric query, and merge patch were checked locally with synthetic data, promtool 3.16.0, and Kubernetes v0.36.0 Go API types. These checks do not execute an API-server dry run, controller rollout, CSI mount, or SELinux enforcement test.
