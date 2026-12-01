# InfisicalSecret Reports “Unknown Field”: Repair Stale CRDs and Duplicate Operator Installations

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Infisical, Kubernetes, Helm, Troubleshooting

Description: Diagnose InfisicalSecret unknown-field errors by comparing the installed CRD schema, API generation, Helm ownership, and operator watch scopes before repairing the owning release.

An `unknown field "spec.syncConfig"` error can appear even when the operator Pod is running the image you expected. Kubernetes validates a custom resource against the installed CRD schema; replacing the controller image does not itself replace that schema. A misspelled field or a manifest copied from a different API generation can produce a similar symptom.

This guide uses **Infisical secrets-operator chart 0.11.19**, whose default controller image is `infisical/kubernetes-operator:v0.11.19`. Treat it as a pinned comparison target, not an instruction to jump every old installation directly to that version. Check the operator's [supported Kubernetes versions and release guidance](https://infisical.com/docs/integrations/platforms/kubernetes/overview) for your environment.

## Identify the resource and the rejected field

Start with the exact manifest that failed. A server-side dry run tests the cluster's current schema without storing the resource:

```bash
kubectl apply --dry-run=server --validate=strict -f infisical-secret.yaml
kubectl explain infisicalsecrets.spec.syncConfig \
  --api-version=secrets.infisical.com/v1alpha1
```

Replace the field passed to `explain` with the one in your error. Strict validation can reject unknown fields; disabling validation can allow an unknown field to be pruned instead. A successful command with validation disabled does not mean the operator received the setting. See [Kubernetes field validation](https://kubernetes.io/docs/reference/using-api/api-concepts/#field-validation).

Check the `apiVersion` and `kind` together:

| Resource | Configuration shape |
| --- | --- |
| `secrets.infisical.com/v1alpha1`, `InfisicalSecret` | Inline `authentication`, `hostAPI`, and `managedKubeSecretReferences` |
| `secrets.infisical.com/v1beta1`, `InfisicalStaticSecret` | References separate authentication and connection resources; uses `targets` |

The second row is a different kind, not another served version of `InfisicalSecret`. Do not change only the version string or paste `targets` into the old kind. The [official migration guide](https://infisical.com/docs/integrations/platforms/kubernetes/overview#migrating-from-v1alpha1-to-v1beta1) describes that migration; it is separate from repairing the existing CRD.

## Inspect the schema Kubernetes actually has

Save the live schema and custom resources before changing the installation. Keep these files private because resource templates or release values may contain sensitive configuration.

```bash
umask 077
kubectl get crd infisicalsecrets.secrets.infisical.com --show-managed-fields -o json > live-crd.json
kubectl get infisicalsecrets.secrets.infisical.com -A -o yaml > resources.before.yaml

jq '.spec.versions[] | {
  name, served, storage,
  hasSyncConfig: (.schema.openAPIV3Schema.properties.spec.properties | has("syncConfig"))
}' live-crd.json
```

For this example, `hasSyncConfig: false` in the served `v1alpha1` schema explains why Kubernetes cannot accept `spec.syncConfig`. It does not yet establish which release should change it. If the property exists, inspect its children and the manifest's indentation, spelling, and value types before upgrading anything.

In chart 0.11.19, the following is a valid **fragment inside an existing `InfisicalSecret` manifest**, not a complete resource:

```yaml
spec:
  syncConfig:
    resyncInterval: 60s
```

Here the nested interval is a duration string. The older top-level `spec.resyncInterval` has a different type. The [pinned API types](https://github.com/Infisical/kubernetes-operator/blob/1bad3cd9d906360d69558b21d46d685ab7664891/api/v1alpha1/infisicalsecret_types.go) and rendered CRD provide a more reliable comparison than an example from a different operator generation.

## Find the CRD owner and overlapping controllers

CRDs are cluster-wide definitions. Installing an operator in another namespace does not give it a separate copy of `infisicalsecrets.secrets.infisical.com`.

```bash
helm list --all-namespaces --all -o json | jq '
  .[] | select(.chart | startswith("secrets-operator-")) |
  {name, namespace, chart, app_version, status}'

jq '{
  managedBy: .metadata.labels["app.kubernetes.io/managed-by"],
  release: .metadata.annotations["meta.helm.sh/release-name"],
  releaseNamespace: .metadata.annotations["meta.helm.sh/release-namespace"],
  fieldManagers: [.metadata.managedFields[]?.manager],
  storedVersions: .status.storedVersions
}' live-crd.json

kubectl get deployments -A -o json | jq '
  .items[] |
  select(any(.spec.template.spec.containers[];
    .image | contains("infisical/kubernetes-operator"))) |
  {namespace: .metadata.namespace, name: .metadata.name,
   replicas: .spec.replicas,
   containers: [.spec.template.spec.containers[] | {name, image, args}]}'
```

The Deployment filter finds the default image repository. Check your deployment inventory separately for mirrored or renamed images and operators installed outside Helm. Cross-check the CRD's ownership metadata with the release manifest and GitOps source; annotations alone are not proof that the installation is healthy or authoritative.

Compare the live controller arguments. In chart 0.11.19, `scopedNamespaces` limits watching only when `scopedRBAC` is also true; that combination adds `--namespaces=...`. Without a namespace restriction, the controller watches across namespaces. Its Deployment namespace does not define its watch scope. `--namespace-isolation` restricts certain v1beta1 references; it is not a substitute for watch scoping. These behaviors are visible in the [pinned Deployment template](https://github.com/Infisical/kubernetes-operator/blob/1bad3cd9d906360d69558b21d46d685ab7664891/helm-charts/secrets-operator/templates/deployment.yaml).

Multiple installations can be intentional when their watch scopes serve different teams. Multiple running Pods can also belong to one leader-elected installation. Investigate overlapping watches, image versions, release ownership and controller logs before deciding that an installation is redundant.

## Repair through the existing owner

An important detail of this chart is that CRDs live under **`templates/`**, guarded by `installCRDs`. They are not files in Helm's special `crds/` directory. Helm's usual rule that it skips CRD upgrades applies to that special directory, not these templates. Likewise, `--skip-crds` does not disable this chart's templated CRDs. See [Helm's CRD lifecycle documentation](https://helm.sh/docs/chart_best_practices/custom_resource_definitions/) and the [pinned InfisicalSecret template](https://github.com/Infisical/kubernetes-operator/blob/1bad3cd9d906360d69558b21d46d685ab7664891/helm-charts/secrets-operator/templates/infisicalsecret-crd.yaml).

For a confirmed Helm-owned installation, set the existing release and namespace below. Coordinate with its GitOps controller before applying a change manually. If ownership is unresolved, resolve it first rather than using force or ownership-takeover flags.

```bash
RELEASE=infisical-operator
OPERATOR_NS=infisical-operator-system
CHART_VERSION=0.11.19

helm get values "$RELEASE" -n "$OPERATOR_NS" --all -o yaml > values.before.yaml
helm get manifest "$RELEASE" -n "$OPERATOR_NS" > release.before.yaml
helm pull secrets-operator \
  --repo https://dl.cloudsmith.io/public/infisical/helm-charts/helm/charts/ \
  --version "$CHART_VERSION"
CHART="./secrets-operator-${CHART_VERSION}.tgz"
helm show values "$CHART" > values.target.yaml
```

Inspect `release.before.yaml` to confirm that this release manages the CRD. Prepare `values.reviewed.yaml` from your maintained configuration and the target defaults. Retain required credentials references, watch scopes and overrides; do not feed all old defaults into the new chart blindly. For the existing CRD-owning release, keep `installCRDs: true`.

Render the intended change and the specific schema for review:

```bash
helm template "$RELEASE" "$CHART" -n "$OPERATOR_NS" \
  -f values.reviewed.yaml > rendered.reviewed.yaml
helm template "$RELEASE" "$CHART" -n "$OPERATOR_NS" \
  -f values.reviewed.yaml \
  --show-only templates/infisicalsecret-crd.yaml > target-crd.yaml
kubectl diff -f target-crd.yaml
```

`kubectl diff` exits 1 when it finds differences; that is distinct from an execution error. Review the complete rendered release as well as the CRD diff. Check the rejected field, served/storage versions, controller image, RBAC and watch arguments. A CRD update may affect every namespace that uses it, including intentional secondary operator installations.

After compatibility and ownership are confirmed, upgrade that existing release through its normal delivery process. For a manually managed Helm release:

```bash
helm upgrade "$RELEASE" "$CHART" -n "$OPERATOR_NS" \
  -f values.reviewed.yaml --wait --timeout 5m
```

Do not uninstall a release merely to clear an ownership error. This pinned chart's CRD template has no `helm.sh/resource-policy: keep` annotation. Removing the owning release, or changing its `installCRDs` from true to false, can remove the rendered CRD from the release and delete it. Deleting a CRD deletes its custom resources, and dependent resources may then be garbage-collected according to their ownership. Preserve the CRD and review any ownership migration separately.

## Pause only a confirmed redundant controller

If a second controller watches the same resources unnecessarily, first verify that the retained installation covers those namespaces and is reconciling successfully. Record the second Deployment's replica count and coordinate its GitOps or Helm desired state so it will not immediately return. You can then temporarily stop just its controller:

```bash
DUPLICATE_NS=old-operators
DUPLICATE_DEPLOYMENT=old-controller-manager
kubectl get deployment "$DUPLICATE_DEPLOYMENT" -n "$DUPLICATE_NS" \
  -o jsonpath='{.spec.replicas}{"\n"}'
kubectl scale deployment "$DUPLICATE_DEPLOYMENT" -n "$DUPLICATE_NS" --replicas=0
```

Replace both names with the verified redundant Deployment. Scaling stops its reconciliation but leaves its Helm release and CRDs in place. Observe the retained controller and restore the recorded replica count if the pause exposes a coverage gap. Do not toggle `installCRDs` on the old owner as a shortcut to retiring that release.

## Verify schema acceptance and reconciliation separately

```bash
kubectl explain infisicalsecrets.spec.syncConfig \
  --api-version=secrets.infisical.com/v1alpha1
kubectl apply --dry-run=server --validate=strict -f infisical-secret.yaml
kubectl apply --validate=strict -f infisical-secret.yaml
kubectl get infisicalsecrets.secrets.infisical.com my-app-secrets -n default -o yaml
```

Use your resource's real name and namespace. Inspect the stored field and `.status.conditions`, then check the retained operator's logs and the intended managed Secret without dumping secret values. Passing schema validation proves Kubernetes accepts the shape; it does not prove Infisical authentication, project permissions, reconciliation or secret delivery.

The pinned chart was rendered locally with Helm, and its schema and the diagnostic queries were checked with isolated fixtures. No cluster upgrade, CRD deletion, controller pause, or Infisical synchronization was performed. Those deployment checks remain part of your controlled repair.
