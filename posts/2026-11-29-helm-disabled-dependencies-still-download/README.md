# How to Prepare Disabled Helm Dependencies When Dependency Build Still Downloads Them

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Helm, Kubernetes, DevOps

Description: Prepare disabled Helm dependencies before offline deployment and distinguish chart acquisition from conditional rendering.

Setting `database.enabled: false` can stop a database subchart from rendering while `helm dependency build` still fetches its archive. Those operations happen at different stages: dependency preparation obtains the chart artifacts; conditions decide which prepared charts participate in a release.

For an air-gapped workflow, prepare the complete declared dependency set before crossing the boundary, or maintain a deliberately smaller chart variant. Do not rely on a runtime values file to trim dependency downloads.

## Separate acquisition from rendering

Consider this parent `Chart.yaml`:

```yaml
apiVersion: v2
name: monitor-stack
version: 0.1.0
dependencies:
  - name: database
    version: 1.2.3
    repository: https://charts.internal.example/approved
    condition: database.enabled
```

And these defaults in `values.yaml`:

```yaml
database:
  enabled: false
```

The condition belongs to Helm's [dependency enablement rules](https://helm.sh/docs/v3/topics/charts/#tags-and-condition-fields-in-dependencies). It controls whether the child is enabled while values are processed. It is not an instruction to the downloader to skip the dependency.

```mermaid
flowchart LR
    A[Chart.yaml and Chart.lock] --> B[Acquire dependency archives]
    B --> C[Load parent and children]
    C --> D[Apply values and conditions]
    D --> E[Render enabled resources]
```

The [dependency manager implementation](https://github.com/helm/helm/blob/v3.22.1/pkg/downloader/manager.go) reconstructs dependencies from the lockfile and downloads their artifacts. The [values dependency processing](https://github.com/helm/helm/blob/v3.22.1/pkg/chartutil/dependencies.go) handles conditions later.

## Prepare the complete artifact set

On a machine that can reach the approved repository, initialize or intentionally update dependencies:

```bash
helm repo add approved https://charts.internal.example/approved
helm dependency update ./monitor-stack
helm dependency list ./monitor-stack
```

Review the resulting `Chart.lock` and the archives under `monitor-stack/charts/`. Commit the lockfile with the parent chart. For subsequent preparation runs with the same declaration, use:

```bash
helm dependency build ./monitor-stack
```

The [build command reference](https://helm.sh/docs/v3/helm/helm_dependency_build/) says that a lockfile fixes the dependency selection. Without one, build behaves like update. Neither form is a promise that the needed archive bytes are already local.

`--skip-refresh` skips refreshing repository metadata. It does not mean “never download a chart.” If the workflow invokes dependency build inside the disconnected environment, it still needs all inputs that operation requires, including accessible artifact locations or a deliberately local dependency layout.

## Package once, then render the package

After preparation, package the parent with its vendored children:

```bash
mkdir -p bundle
helm package ./monitor-stack --destination ./bundle
helm template monitor ./bundle/monitor-stack-0.1.0.tgz \
  --set database.enabled=false > rendered.yaml
```

This uses the prepared archive directly. Avoid adding `--dependency-update` to an offline rendering command: that option can initiate dependency acquisition if dependencies are missing.

Inspect `rendered.yaml` for the expected parent resources and the absence of the database resources. Also render with the dependency enabled, using appropriate test values, and confirm that its expected resources appear. This pair proves that the archive contains the child while the condition controls its participation.

A native fixture for this guide served a synthetic dependency through a local HTTP chart repository. Both Helm 3.22.1 and 4.3.2 fetched the dependency despite the false default; a later build with `--skip-refresh` fetched its archive too. Rendering the packaged chart succeeded after the local repository stopped, and toggling the condition changed the child output. No Kubernetes cluster was involved.

## Choose a smaller chart deliberately

If a dependency must never enter the disconnected bundle, remove its declaration from a maintained chart variant and regenerate that variant's lockfile while connected. Also update values, schema constraints, templates, and documentation that assume the child exists.

Deleting only the archive while leaving the dependency declaration creates an incomplete package. Deleting or editing only the lockfile can also cause a later build to resolve a different set of versions. Treat the smaller variant as a release artifact with its own review and tests.

For GitOps, inspect the controller's actual preparation behavior. A source that triggers dependency build has different network needs from a source containing a complete packaged chart. A successful local `helm template` does not establish that the controller will follow the same path.

Finally, separate chart acquisition from image acquisition. A disabled subchart's templates may not render images in one values profile, but another profile can enable them. Inventory images for every supported offline deployment profile and keep the corresponding chart and image bundle versions aligned.
