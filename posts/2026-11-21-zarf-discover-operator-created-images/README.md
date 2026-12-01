# How to Find Operator-Created Images That Zarf Cannot Discover by Rendering Helm Charts

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Helm, Air-Gapped

Description: Build a complete Zarf image inventory by combining rendered-chart discovery with Operator configuration, observed Pods, lifecycle tests, and offline verification.

A Helm chart can install an Operator without containing the Pod templates that Operator will create later. The chart might render a controller Deployment and a custom resource. Only after reconciliation does the controller create the actual database, telemetry collector, backup Job, or helper container.

This creates an important air-gap failure mode: the Operator starts successfully, but its first managed workload cannot pull an image missing from the offline package. Chart rendering is useful evidence, but it is not execution of the Operator's reconciliation logic. [Kubernetes Operator pattern](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/).

## Establish what discovery actually covers

From the directory containing your package definition, run:

```bash
zarf version
zarf dev find-images .
```

The current command inspects images specified by component charts and manifests. Its documentation explicitly excludes Helm test-hook images and includes images declared through a chart's `helm.sh/images` annotation. Those annotations can describe images hidden from ordinary rendering, but their completeness depends on the chart author. [Zarf image discovery](https://docs.zarf.dev/commands/zarf_dev_find-images/).

Use the same chart version, values, package flavor, and Kubernetes rendering assumptions as the intended release. Changing a feature flag can enable a different sidecar or Job. Save the discovery output as a candidate inventory and review it; do not treat a successful command as proof that every runtime image was found.

```mermaid
flowchart LR
  A[Chart and package rendering] --> D[Reviewed image inventory]
  B[Operator defaults and custom resources] --> D
  C[Observed lifecycle workloads] --> D
  D --> E[Zarf package]
  E --> F[Disconnected cold-start test]
```

## Inspect the Operator's image contract

For the pinned Operator release, inspect its official configuration and release documentation. Look for image fields in custom resources, controller command-line flags, environment variables, default image tables, and supported version mappings.

For example, Prometheus Operator's API exposes image configuration on managed resources, while its controller also has its own operational configuration. An image visible in the controller chart is not sufficient evidence of the image used by every managed Prometheus instance. Inspect the resource and controller configuration together. [Prometheus Operator API](https://prometheus-operator.dev/docs/api-reference/api/).

Record why each image is needed: primary workload, initialization, configuration reload, backup, restore, migration, admission hook, or optional feature. Also record the supported architecture and the configuration that selects it. This makes later upgrades reviewable: a new image should have an explained lifecycle purpose rather than simply appearing in a larger archive.

## Observe the workloads in a connected rehearsal

Deploy the pinned release into an isolated test cluster with representative custom resources. Exercise the lifecycle paths you intend to support. A steady-state installation will not reveal a restore Job that has never been created.

Capture Pod specifications in every relevant namespace. This example covers one namespace and requires `kubectl` and `jq`:

```bash
kubectl -n monitoring get pods -o json > pods.json
jq -r '.items[] | .spec |
  (.initContainers[]?, .containers[]?, .ephemeralContainers[]?) |
  .image' pods.json | sort -u > observed-images.txt
```

The filter includes init containers and temporary debugging containers as well as regular containers. Review debugging images separately: observing one during investigation does not automatically make it a required application dependency. Conversely, a short-lived completed Job may already have been deleted before this snapshot, so capture its manifest or audit evidence when it runs.

The Pod image reference tells you what was requested. Container status can provide runtime image IDs, but those IDs and a multi-platform index digest are not interchangeable without inspecting the registry objects. Kubernetes distinguishes tagged references and digest-pinned references in its [container image documentation](https://kubernetes.io/docs/concepts/containers/images/).

## Add the missing images explicitly

Merge the reviewed runtime dependencies into the component image inventory. The following is a **component fragment** for Zarf's documented `v1beta1` format, to place under `components`. Replace the example references with the exact approved images:

```yaml
- name: monitoring-runtime-images
  images:
    - name: registry.example.internal/platform/collector:reviewed-release
    - name: registry.example.internal/platform/backup-helper:reviewed-release
```

Current `v1beta1` examples use image objects with a `name` field. Older `v1alpha1` definitions use a different shape; follow the schema for your installed Zarf release rather than mixing examples from both formats. Zarf's component reference explicitly calls out images buried in Operator definitions as a discovery limitation. [Zarf components and container images](https://docs.zarf.dev/ref/components/).

Where possible, approve immutable digests and retain a mapping back to the Operator's configured image references. Packaging an image and configuring the workload to request the mirrored image are separate responsibilities. Verify the actual reference after your deployment's rewriting or registry-override mechanism has acted.

## Verify the built package and the offline lifecycle

Create the package on the connected build machine using the reviewed definition:

```bash
zarf package create .
```

Then inspect the resulting archive, substituting its actual filename:

```bash
zarf package inspect images ./zarf-package-monitoring-amd64-release.tar.zst
```

The inspection command lists images in the package. Compare that inventory with the reviewed dependency list before transfer. [Package creation](https://docs.zarf.dev/ref/create/), [package image inspection](https://docs.zarf.dev/commands/zarf_package_inspect_images/).

Finally, rehearse deployment with external registry access blocked and clean nodes that do not already cache the images. Exercise creation, restart, scale-out, backup, restore, and upgrade paths that your operational plan promises. Investigate every attempted external pull. A warm-cache success can conceal an incomplete package; a repeatable disconnected lifecycle test is the evidence you need before relying on the bundle during an outage.

## References

- [Zarf find-images scope](https://docs.zarf.dev/commands/zarf_dev_find-images/)
- [Zarf component image lists](https://docs.zarf.dev/ref/components/)
- [Kubernetes Operator lifecycle](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/)
