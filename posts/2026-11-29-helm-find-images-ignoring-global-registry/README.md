# How to Find Subchart Images That Ignore a Helm Global Registry Override

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Helm, Kubernetes, DevOps

Description: Inventory rendered Helm workload images, trace ignored global registry settings to subcharts, and verify explicit overrides for application and init containers.

Setting `global.imageRegistry` in a Helm values file does not guarantee that every rendered image uses that registry. A subchart must actually read the value when building its image references. An umbrella chart can therefore render successfully while an init container, hook Job, or dependency still points outside an air-gapped environment.

The practical check is to render the exact configuration you intend to deploy, inventory its container images, and trace each unexpected reference back to its owning chart. The global value is an input; the rendered manifest is the evidence.

## Understand what the global setting controls

Helm makes values under `global` available to subcharts. It does not assign special image-rewriting behavior to a key named `imageRegistry`. The [subcharts and globals guide](https://helm.sh/docs/v3/chart_template_guide/subcharts_and_globals/#global-chart-values) demonstrates that templates must use the shared value.

Consider a dependency named `worker`, with this values fragment:

```yaml
image:
  repository: docker.io/example/worker
  tag: "1.2.3"
initImage:
  repository: docker.io/example/setup
  tag: "1.2.3"
```

Its Pod template might contain:

```gotemplate
initContainers:
  - name: setup
    image: "{{ .Values.initImage.repository }}:{{ .Values.initImage.tag }}"
containers:
  - name: worker
    image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
```

Neither expression reads a global. Adding the following to the parent cannot change those two images:

```yaml
global:
  imageRegistry: registry.internal.example
```

These are fictional image names for a rendering exercise. Use your chart's documented values and mirrored image names for a real deployment.

## Render the configuration that matters

Prepare the approved dependencies first. Then render the local chart using the same namespace, values files, and capability options as the intended deployment:

```bash
helm template audit ./platform \
  --namespace monitoring \
  -f values-airgap.yaml > rendered.yaml
```

Keep hook and test manifests in the output while building your image inventory. Avoid `--skip-tests`, `--no-hooks`, and `--show-only` for this pass because those options narrow the output. Check additional feature combinations separately if they enable other workloads. The [template command reference](https://helm.sh/docs/v3/helm/helm_template/) describes these options and the limits of local rendering.

For an upgrade-specific branch, also render with `--is-upgrade`. A single render cannot enumerate every conditional template path or workloads that an operator will create later.

## Extract container images with their owners

A text search is useful for a quick look, but it can include examples embedded in ConfigMaps and lose the owning workload. Save this as `inventory-images.py` and run it in a Python environment with PyYAML installed:

```python
import sys
import yaml

controllers = {
    "Deployment", "StatefulSet", "DaemonSet", "ReplicaSet",
    "ReplicationController", "Job"
}

def resources(document):
    if not isinstance(document, dict):
        return
    if document.get("kind") == "List":
        for item in document.get("items", []):
            yield from resources(item)
    else:
        yield document

with open(sys.argv[1], encoding="utf-8") as stream:
    for document in yaml.safe_load_all(stream):
        for resource in resources(document):
            kind = resource.get("kind")
            spec = resource.get("spec", {})
            if kind == "Pod":
                pod = spec
            elif kind in controllers:
                pod = spec.get("template", {}).get("spec", {})
            elif kind == "CronJob":
                pod = spec.get("jobTemplate", {}).get("spec", {}).get(
                    "template", {}).get("spec", {})
            else:
                continue
            metadata = resource.get("metadata", {})
            owner = "/".join([kind, metadata.get("namespace", "<release>"),
                              metadata.get("name", "<unnamed>")])
            for field in ("containers", "initContainers", "ephemeralContainers"):
                for container in pod.get(field, []):
                    image = container.get("image")
                    if image:
                        print(owner, field + "/" + container.get("name", "?"),
                              image, sep="\t")
```

```bash
python3 inventory-images.py rendered.yaml > images.tsv
cat images.tsv
```

PyYAML's [`safe_load_all`](https://pyyaml.org/wiki/PyYAMLDocumentation) parses a stream of YAML documents without constructing arbitrary Python objects. The script inspects common built-in workload shapes, including hook Jobs and Pods, rather than every key named `image`.

Review any custom resources separately. Their image fields and controller defaults are product-specific. The inventory also cannot see containers injected later by an admission webhook. A missing namespace is printed as `<release>` to signal that the deployment namespace supplies context.

## Follow each unexpected image back to its values

Find the image in `rendered.yaml` and inspect the preceding `# Source:` comment. Open that template and any image helper it calls in the exact packaged dependency version. If the dependency is archived, unpack a copy into a scratch directory for inspection.

For the example above, a parent override looks like this:

```yaml
global:
  imageRegistry: registry.internal.example
worker:
  image:
    repository: registry.internal.example/mirror/worker
    tag: "1.2.3"
  initImage:
    repository: registry.internal.example/mirror/setup
    tag: "1.2.3"
```

If `Chart.yaml` gives the dependency an alias such as `ingest`, use `ingest` instead of `worker`. An override under the original chart name does not configure that aliased instance. Helm documents dependency naming in its [alias reference](https://helm.sh/docs/v3/topics/charts/#alias-field-in-dependencies).

Regenerate `rendered.yaml` and `images.tsv`. Compare the complete inventory, including the setup image. If a reference is hardcoded, update the chart or use a carefully scoped rendering customization, then repeat the inventory. Do not assume the main application image covers every workload.

This workflow was checked with Helm 3.22.1 and 4.3.2: the global-only override left both example images unchanged, while explicit subchart overrides changed both. The parser was also exercised against Pods, controller templates, CronJobs, hook Jobs, and List documents.

Finally, confirm that each mirrored image actually exists with the required architecture and content. A correct manifest does not prove registry connectivity, credentials, or image availability. Kubernetes uses the resulting image reference when pulling; its [image documentation](https://kubernetes.io/docs/concepts/containers/images/) explains registry names, tags, digests, and pull authentication.
