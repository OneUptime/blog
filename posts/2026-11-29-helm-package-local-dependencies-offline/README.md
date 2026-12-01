# How to Package Helm Charts with Local Dependencies and No Repository Lookup

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Helm, Kubernetes, DevOps

Description: Build and package Helm charts with local file dependencies, then verify that the finished archive renders without the original sibling source directories.

A local dependency is useful when an offline chart bundle is assembled from approved source trees. Helm can package the child into the parent without a chart repository, but the source layout still matters during dependency preparation. The finished parent archive should then render without access to the sibling source directory.

This example uses `file://` dependencies and was exercised with Helm 3.22.1 and 4.3.2. It creates only ConfigMaps, so you can test packaging without a cluster or container registry.

## Create a small source layout

Use this directory structure:

```text
bundle-source/
  monitor-stack/
    Chart.yaml
    values.yaml
    templates/parent.yaml
  telemetry-agent/
    Chart.yaml
    values.yaml
    templates/agent.yaml
```

Set `telemetry-agent/Chart.yaml` to:

```yaml
apiVersion: v2
name: telemetry-agent
version: 1.2.3
```

Its `values.yaml` contains `mode: local`. Its template is:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ .Release.Name }}-agent
data:
  mode: {{ .Values.mode | quote }}
```

The parent `Chart.yaml` declares the sibling directory:

```yaml
apiVersion: v2
name: monitor-stack
version: 0.1.0
dependencies:
  - name: telemetry-agent
    version: 1.2.3
    repository: file://../telemetry-agent
```

Set the parent `values.yaml` to `{}` and give `templates/parent.yaml` a simple ConfigMap with a distinct name. The child's declared name and version must match the dependency requirement. The [dependency command reference](https://helm.sh/docs/v3/helm/helm_dependency/) documents local filesystem repositories and name matching.

The relative `file://` path is resolved from the parent chart directory. It is a build input, not a container mount path or a URL that Kubernetes will use.

## Vendor the child before packaging

From `bundle-source`, run:

```bash
helm dependency update ./monitor-stack
helm dependency list ./monitor-stack
mkdir -p output
helm package ./monitor-stack --destination ./output
```

The update writes `Chart.lock` and prepares the child under the parent's `charts/` directory. Commit the parent declaration and lockfile alongside the reviewed child source. The [package command](https://helm.sh/docs/v3/helm/helm_package/) then packages the prepared chart.

Do not add `--dependency-update` to every packaging or rendering command out of habit. Make dependency preparation a separate, visible step. This makes it easier to tell whether a failure concerns the source layout or the final bundle.

A local child can have dependencies of its own. Prepare those child dependencies first, then prepare the parent. Pointing the parent at a local child directory does not establish that all transitive dependencies are present or local.

## Test the final archive independently

Inspect the bundle and render it directly:

```bash
tar -tzf ./output/monitor-stack-0.1.0.tgz
helm template offline ./output/monitor-stack-0.1.0.tgz > rendered.yaml
```

Confirm that the listing includes the child and that `rendered.yaml` contains both the parent and agent ConfigMaps. The child's `mode` should be `local`.

For a stronger check, copy only the archive to an empty test directory and render it there with a fresh Helm configuration and cache. Do not copy the sibling source directory. This verifies the artifact you will transfer, rather than a working tree that can accidentally supply missing inputs.

In the native fixture for this guide, the sibling source was moved aside after packaging. Rendering the archive still succeeded on both tested Helm versions. Rebuilding dependencies from the source parent then failed because its `file://` input was unavailable. Those are the intended, distinct outcomes: a complete package is portable, while a source rebuild still needs its sources.

## Decide how you will distribute source and releases

For release consumers, distribute the parent archive plus its integrity information and tested values profiles. They should not need to reconstruct your source layout merely to render the chart.

For developers or build workers that must regenerate the bundle, distribute the entire source dependency tree at the expected relative paths. A `Chart.lock` file selects dependency metadata; it does not contain the child's template files. Keep the source revision and package checksum with the build record.

Helm also supports manually supplied children in `charts/`, as described in the [chart dependency documentation](https://helm.sh/docs/v3/topics/charts/#managing-dependencies-manually-via-the-charts-directory). Choose one clear ownership model for those files. Mixing hand-edited vendored children with an automatic dependency-update step can overwrite the changes someone expected to ship.

Finally, test the operational resources separately. A chart archive does not include container image layers, external schema documents, credentials, or the Kubernetes APIs its templates require. Inventory images and hooks from the rendered values profiles, preserve any needed CRDs, and run the same archive through your offline deployment rehearsal. The local dependency workflow solves chart acquisition; it does not make every resource the chart describes self-contained.
