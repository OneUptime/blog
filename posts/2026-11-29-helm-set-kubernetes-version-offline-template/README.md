# How to Set the Intended Kubernetes Version for Offline Helm Template Checks

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Helm, Kubernetes, DevOps

Description: Set explicit Kubernetes capabilities for offline Helm rendering and test chart version constraints without mistaking local output for server validation.

An offline `helm template` command does not discover your target cluster's Kubernetes version. It uses local capabilities unless you supply them. That can make a chart reject an otherwise suitable deployment target, or render a branch selected for a different Kubernetes release.

Pass the intended version explicitly and keep it with the chart, values, and Helm executable used for the check. This guide was exercised with Helm 3.22.1 and 4.3.2; it requires no running cluster.

## Observe what the renderer sees

In a small test chart, add `templates/capabilities.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ .Release.Name }}-capabilities
data:
  kubernetes-version: {{ .Capabilities.KubeVersion.Version | quote }}
  major: {{ .Capabilities.KubeVersion.Major | quote }}
  minor: {{ .Capabilities.KubeVersion.Minor | quote }}
  custom-api: {{ .Capabilities.APIVersions.Has "monitoring.coreos.com/v1/ServiceMonitor" | quote }}
```

These are [built-in Helm capabilities](https://helm.sh/docs/v3/chart_template_guide/builtin_objects/). The ConfigMap is a diagnostic fixture, not a resource that needs to be deployed.

Render it twice:

```bash
helm version --short
helm template target-check ./version-check
helm template target-check ./version-check --kube-version 1.37.3
```

The explicit render should report `v1.37.3`, major `1`, and minor `37`. Record the default render too, but do not make its value part of your deployment contract. The official binaries used for this guide both reported `v1.37.0` without the flag; another Helm build can supply a different default.

Helm 3's [capabilities source](https://github.com/helm/helm/blob/v3.22.1/pkg/chartutil/capabilities.go) permits build-time version settings. Helm 4's [implementation](https://github.com/helm/helm/blob/v4.3.2/pkg/chart/common/capabilities.go) derives its default from its Kubernetes client dependency. Reading one source-level constant or remembering an older default is therefore less reliable than inspecting the binary and setting the target explicitly.

## Check the chart's compatibility constraint

A chart can declare a Kubernetes version range in `Chart.yaml`:

```yaml
apiVersion: v2
name: version-check
version: 0.1.0
kubeVersion: ">=1.36.0 <1.38.0"
```

Run a supported and an intentionally unsupported case:

```bash
helm template target-check ./version-check --kube-version 1.37.3
helm template target-check ./version-check --kube-version 1.35.0
```

The first should render. The second should fail the chart's constraint. Helm's [chart metadata reference](https://helm.sh/docs/v3/topics/charts/#the-kubeversion-field) documents this semantic-version range.

Do not remove the constraint merely to get a successful render. First determine whether the chart's declared support is correct and whether the actual deployment target meets it. A typo in the command, the wrong chart archive, or a stale pipeline variable can look like a compatibility problem.

The local fixtures also checked an invalid version string and required an error. A test that silently falls back to another version would not establish that the intended target was exercised.

## Keep Kubernetes version and API discovery separate

`--kube-version` changes `Capabilities.KubeVersion`. It does not install APIs or create a faithful snapshot of every resource served by that Kubernetes release. In particular, it does not imply that an optional operator's CRDs are present.

The `custom-api` field in the example remains false after changing the Kubernetes version. If a template tests an optional API, model that capability separately with the documented `--api-versions` option, using the exact string the template checks. Keep the negative case too: a chart may need to render usefully when the operator is absent.

Likewise, local capability selection does not make `lookup` retrieve real objects. Server-connected rendering, authorization checks, admission behavior, and actual API schema validation are separate concerns. The [template command reference](https://helm.sh/docs/v3/helm/helm_template/) explicitly describes the limits of local rendering.

## Make the offline check reproducible

Save the target version in your release preparation inputs, then use the same value for every relevant render:

```bash
kube_target=1.37.3
helm template monitoring ./monitor-stack \
  --namespace monitoring \
  --kube-version "$kube_target" \
  -f values-airgap.yaml > rendered.yaml
```

Use your real target version and approved packaged chart. Include the release name and namespace, ordered values files, Helm version, and any explicit API capabilities in the test record. If you support several Kubernetes versions, render a small matrix around the chart's meaningful compatibility boundaries instead of assuming one successful render covers all of them.

For vendor-specific version strings, retain the actual server version in your inventory and test how your selected Helm release interprets it. Do not strip suffixes casually and assume every template comparison has the same behavior across Helm versions.

Finally, inspect the rendered resources and run the appropriate deployment checks in a representative cluster before promotion. The offline result establishes which template inputs were used and whether rendering succeeded; it does not establish that the cluster will accept or successfully run those resources.
