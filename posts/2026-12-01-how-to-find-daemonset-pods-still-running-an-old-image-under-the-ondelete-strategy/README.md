# How to Find DaemonSet Pods Still Running an Old Image Under the OnDelete Strategy

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, DaemonSet, Troubleshooting

Description: Audit DaemonSet Pod images against the saved template under OnDelete and verify controlled replacements without confusing readiness with version convergence.

---

You change a DaemonSet image, apply the manifest, and all Pods remain Ready. Hours later, one node still emits logs from the old agent version. With `OnDelete`, that can be expected behavior: a template change does not automatically replace existing Pods.

The [DaemonSet documentation](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/#updating-a-daemonset) distinguishes `OnDelete` from `RollingUpdate`. A replacement created after a Pod is deleted uses the current template. Until then, old and new template versions can coexist across nodes.

## Confirm the live strategy and template

Inspect the server's resource, especially when a chart or GitOps controller owns it:

```bash
kubectl -n observability get daemonset node-agent -o json > daemonset-snapshot.json
jq '{uid: .metadata.uid,
     generation: .metadata.generation,
     strategy: .spec.updateStrategy.type,
     containers: .spec.template.spec.containers,
     initContainers: .spec.template.spec.initContainers}' daemonset-snapshot.json
```

Check the relevant container name and expected image. Do not assume the first container is the agent; a sidecar may appear before it. Save this snapshot so the audit refers to a specific template rather than a value that changes halfway through the investigation.

`READY` reports health, not image freshness. `UP-TO-DATE` is useful controller status, but a per-Pod inventory tells you exactly which nodes still need attention.

## Compare owned Pods with the expected image

This example audits the regular container named `agent`. It includes Pod revision labels and runtime image IDs for investigation:

```bash
container=agent
kubectl -n observability get pods -o json > pods-snapshot.json

jq -r --arg container "$container" --slurpfile ds daemonset-snapshot.json '
  $ds[0] as $d |
  ([$d.spec.template.spec.containers[] |
    select(.name == $container) | .image] | first) as $expected |
  if $expected == null then error("container absent from DaemonSet template")
  else
    .items[] |
    select(any(.metadata.ownerReferences[]?;
      .uid == $d.metadata.uid and .controller == true)) |
    ([.spec.containers[] | select(.name == $container) | .image] | first) as $actual |
    ([.status.containerStatuses[]? | select(.name == $container) | .imageID] | first) as $id |
    [.spec.nodeName, .metadata.name,
     (if $actual == $expected then "MATCH" else "MISMATCH" end),
     ($actual // "MISSING"), ($id // "NOT_STARTED"),
     (.metadata.labels["controller-revision-hash"] // "UNKNOWN")] | @tsv
  end
' pods-snapshot.json
```

Columns are node, Pod, image-reference match, requested image, runtime image ID, and template revision hash. Filtering by controller owner UID excludes unrelated Pods that happen to share a label, including Pods left from a deleted and recreated DaemonSet.

A missing agent container is a mismatch, not an empty successful result. A Pod without a runtime image ID may not have started. If the query returns no rows, investigate missing owned Pods; do not interpret the absence of mismatches as complete coverage.

Repeat the comparison for each relevant regular container. For init containers, use `spec.initContainers` and `status.initContainerStatuses`. An agent image match alone does not prove that a changed sidecar, initialization step, configuration, or probe has reached every node.

## Interpret image references and revision hashes correctly

An immutable image digest provides a stable artifact reference. With a mutable tag, identical spec strings can refer to different downloaded contents, depending on registry changes and pull behavior. Kubernetes explains these distinctions in its [container image documentation](https://kubernetes.io/docs/concepts/containers/images/).

The reported `imageID` helps investigate what the runtime actually started, but do not blindly compare it to a multi-platform index digest. Different node architectures can resolve to different platform manifests, and runtimes can format image identifiers differently.

A different `controller-revision-hash` indicates a different recorded template, not necessarily a different image. Configuration or probe changes also create new templates. Correlate the hash with ControllerRevision history when the question is broader than image freshness.

## Replace one identified Pod and verify its successor

When replacement is authorized by your operational procedure, choose a single mismatched Pod by its exact name:

```bash
kubectl -n observability delete pod node-agent-old-example --wait=true --timeout=2m
kubectl -n observability get pods -o wide --watch
```

Deletion creates a node-local availability gap. Check that the new Pod is owned by the same DaemonSet, has a new UID, lands on the expected node, and uses the intended template. Wait for that specific replacement to become Ready, then verify fresh telemetry before proceeding to another node.

Avoid an immediate `kubectl wait` over the entire old label set: it can observe only still-healthy old Pods, or race before the replacement exists. First identify the replacement and then wait for it explicitly. The [delete command documentation](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_delete/) also distinguishes waiting for deletion from waiting for a replacement's readiness.

Finally, fetch a fresh DaemonSet snapshot and repeat the inventory. Reconcile the full expected node list, not just the remaining mismatches. Under `OnDelete`, completion is a deliberate per-node verification process rather than an automatic consequence of applying a new image.
