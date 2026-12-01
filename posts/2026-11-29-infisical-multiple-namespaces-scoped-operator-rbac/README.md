# How to Sync Infisical Secrets Across Kubernetes Namespaces with Least-Privilege Operator RBAC

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Infisical, Kubernetes, Helm, Security

Description: Sync Infisical secrets into two Kubernetes namespaces with explicit operator watch scopes, namespace-local authentication resources, and verified RBAC boundaries.

A shared application configuration may need to appear as a Kubernetes Secret in several namespaces. Giving the Infisical operator cluster-wide access is convenient, but it also lets that controller read credentials and change Secrets far beyond those applications.

This guide uses **Infisical secrets-operator chart 0.11.19**, with its default operator image `v0.11.19`, to sync one Infisical folder into `team-a` and `team-b`. One controller runs in `infisical-system`; each application namespace has its own authentication resources and target Secret. The two namespaces belong to the same trusted administrative boundary.

Here, least privilege means reducing the operator's namespace reach. The stock chart still grants substantial permissions within each selected namespace and retains some cluster-level review permissions. It is not a policy limited to changing one named Secret.

## Keep watch scope, RBAC, and references aligned

Three settings solve different problems:

| Setting | What it controls in chart 0.11.19 |
| --- | --- |
| `scopedNamespaces` together with `scopedRBAC: true` | The controller's `--namespaces` watch list and a manager Role/RoleBinding in each selected namespace |
| `namespaceIsolation: true` | Controller validation that v1beta1 references and sync targets stay in the custom resource's namespace |
| `enableUserRBAC: false` | Avoids creating the chart's additional aggregated user roles |

Setting only the namespace list does not activate the chart's scoped mode. Installing a Deployment in `infisical-system` also does not restrict what it watches. These distinctions follow the pinned [Deployment template](https://github.com/Infisical/kubernetes-operator/blob/1bad3cd9d906360d69558b21d46d685ab7664891/helm-charts/secrets-operator/templates/deployment.yaml) and [manager RBAC template](https://github.com/Infisical/kubernetes-operator/blob/1bad3cd9d906360d69558b21d46d685ab7664891/helm-charts/secrets-operator/templates/manager-rbac.yaml).

Namespace isolation is a reconciliation check, not a cross-namespace admission policy. A manifest can pass server dry-run and later report an isolation error. It applies to the v1beta1 resources used here; legacy v1alpha1 resources are excluded. The [operator setup documentation](https://infisical.com/docs/integrations/platforms/kubernetes/overview) describes that boundary.

## Install one scoped controller

Use the following commands for a **fresh, first operator installation**. If an operator already owns the CRDs, review that release and its watch scope first. This chart renders CRDs as Helm templates: changing an existing owner's `installCRDs` to false or uninstalling it can remove CRDs and their custom resources. Follow the [CRD and duplicate-operator diagnostic guide](/blog/post/2026-11-29-infisicalsecret-unknown-field-stale-crd-operators/view) before changing ownership.

Create the two application namespaces if they do not already exist:

```bash
set -o pipefail
for ns in team-a team-b; do
  kubectl create namespace "$ns" --dry-run=client -o yaml |
    kubectl apply -f - || exit $?
done
```

Save this as `operator-values.yaml`:

```yaml
scopedRBAC: true
scopedNamespaces:
  - team-a
  - team-b
namespaceIsolation: true
enableUserRBAC: false
installCRDs: true

controllerManager:
  serviceAccount:
    create: true
    name: infisical-sync

defaultInfisicalConnection:
  enabled: false
defaultInfisicalAuth:
  enabled: false
```

Download the pinned chart and render it before installation:

```bash
helm pull secrets-operator --version 0.11.19 \
  --repo https://dl.cloudsmith.io/public/infisical/helm-charts/helm/charts/
helm template infisical-sync ./secrets-operator-0.11.19.tgz \
  --namespace infisical-system -f operator-values.yaml \
  > rendered-operator.yaml
```

Inspect `rendered-operator.yaml`. The manager must have `--namespaces=team-a,team-b`, `--namespace-isolation`, and `serviceAccountName: infisical-sync`. Its manager Roles and RoleBindings must be in `team-a` and `team-b`, with the bindings naming that ServiceAccount in `infisical-system`.

The namespace manager Roles include read/write access to **all Secrets and ConfigMaps** in those namespaces, ServiceAccount token creation, workload updates, and Infisical custom-resource permissions. With the plural namespace setting shown here, the chart also creates a bound metrics-auth ClusterRole allowing TokenReview and SubjectAccessReview creation. Its separate `/metrics` reader ClusterRole is not bound by the chart. Inspect these [metrics authorization templates](https://github.com/Infisical/kubernetes-operator/blob/1bad3cd9d906360d69558b21d46d685ab7664891/helm-charts/secrets-operator/templates/metrics-auth-rbac.yaml) rather than assuming scoped mode means no cluster permissions.

After reviewing the rendered resources, install:

```bash
helm install infisical-sync ./secrets-operator-0.11.19.tgz \
  --namespace infisical-system --create-namespace \
  -f operator-values.yaml --wait --timeout 5m
```

Choose a Kubernetes version supported by your operator release. The local validation versions mentioned at the end of this guide are not an operator compatibility certification.

## Give each namespace its own Infisical identity

Create two Infisical machine identities, one for each application namespace. Enable Universal Auth for each and give each identity only the project, environment, and folder access it needs. In this example both intentionally read the same `prod` folder, `/shared/runtime`, in one project. Avoid giving them project-administrator access merely to make the first sync succeed. Project permissions are separate from the identity's organization role. See the [Universal Auth setup](https://infisical.com/docs/documentation/platform/identities/universal-auth).

Bootstrap a Kubernetes Secret named `infisical-credentials` in **each** application namespace through your existing secure credential-delivery process. It must contain keys named `clientId` and `clientSecret`, with that namespace's identity credentials. Keep those values out of Helm values and committed YAML. Using the same Secret name in two namespaces does not make it the same Secret.

This example deliberately uses Universal Auth to focus on namespace permissions; it does store machine credentials in Kubernetes. An installation using Kubernetes Auth needs its own identity and token-review configuration.

Save the following as `app-secrets.template.yaml`. Replace the Infisical base address and project ID. The `__NAMESPACE__` token is replaced by the next command; it is not a valid namespace to apply literally.

```yaml
apiVersion: secrets.infisical.com/v1beta1
kind: InfisicalConnection
metadata:
  name: infisical
  namespace: __NAMESPACE__
spec:
  address: https://secrets.example.com
---
apiVersion: secrets.infisical.com/v1beta1
kind: InfisicalAuth
metadata:
  name: app-auth
  namespace: __NAMESPACE__
spec:
  infisicalConnectionRef:
    name: infisical
    namespace: __NAMESPACE__
  method: universal
  universal:
    clientIdRef:
      name: infisical-credentials
      namespace: __NAMESPACE__
      key: clientId
    clientSecretRef:
      name: infisical-credentials
      namespace: __NAMESPACE__
      key: clientSecret
---
apiVersion: secrets.infisical.com/v1beta1
kind: InfisicalStaticSecret
metadata:
  name: app-config
  namespace: __NAMESPACE__
spec:
  infisicalAuthRef:
    name: app-auth
    namespace: __NAMESPACE__
  syncOptions:
    refreshInterval: 1m
    instantUpdates: false
  sources:
    - projectId: REPLACE_WITH_PROJECT_ID
      environmentSlug: prod
      secretPath: /shared/runtime
      recursive: false
  targets:
    - name: app-config
      namespace: __NAMESPACE__
      kind: Secret
      creationPolicy: Owner
```

All references are explicit. Omitting an Auth or Connection reference can select a default resource in the operator namespace, which conflicts with isolation when the requesting resource is in `team-a` or `team-b`. The pinned [session resolver](https://github.com/Infisical/kubernetes-operator/blob/1bad3cd9d906360d69558b21d46d685ab7664891/internal/services/infisicalsession/session.go) enforces this, including references to credential Secrets and a custom CA Secret when configured.

The target uses `Owner`, so a newly created target Secret receives an owner reference to its `InfisicalStaticSecret`; deleting that custom resource can garbage-collect the Secret. Use a new target name that is not already owned by another sync process. No output template is configured, so the target contains all fetched keys, including any imported secrets returned for that source. Review the folder and its imports before syncing. The [StaticSecret reference](https://infisical.com/docs/integrations/platforms/kubernetes/infisical-static-secret-crd) documents targets, templates, and ownership.

Render both namespace-local graphs, then validate and apply them:

```bash
for ns in team-a team-b; do
  sed "s/__NAMESPACE__/$ns/g" app-secrets.template.yaml > "app-secrets-$ns.yaml" || exit $?
  kubectl apply --dry-run=server --validate=strict -f "app-secrets-$ns.yaml" || exit $?
  kubectl apply -f "app-secrets-$ns.yaml" || exit $?
done
```

The connection endpoint must be reachable from the operator and trusted by its TLS configuration. If a private CA is required, configure a namespace-local CA Secret through the Connection's TLS settings; do not disable certificate verification.

## Check effective permissions, including other grants

Run these checks as an administrator permitted to impersonate both the ServiceAccount and its groups. Including the groups matters because existing group bindings can grant access beyond this chart.

```bash
as_operator() {
  kubectl auth can-i "$@" \
    --as=system:serviceaccount:infisical-system:infisical-sync \
    --as-group=system:serviceaccounts \
    --as-group=system:serviceaccounts:infisical-system \
    --as-group=system:authenticated
}

as_operator get secrets -n team-a
as_operator create secrets -n team-b
as_operator get secrets -n default
as_operator list secrets --all-namespaces
as_operator create tokenreviews.authentication.k8s.io
```

For this chart alone, expect `yes`, `yes`, `no`, `no`, and `yes`, respectively. The last result comes from the metrics-auth binding; a cluster-scoped resource listed inside a namespaced Role would not itself grant cluster-wide permission. A `no` exits nonzero, so run the checks individually in a shell that will not stop after the expected denial. An impersonation error is not a successful negative permission test.

[Kubernetes RBAC is additive](https://kubernetes.io/docs/reference/access-authn-authz/rbac/). Scoped settings do not revoke permissions from earlier releases or group bindings, and disabling the chart's aggregated user roles does not remove existing administrator access. Investigate an unexpected `yes` outside the selected namespaces before relying on this boundary.

## Verify reconciliation without printing secret values

Inspect the Connection, Auth, and StaticSecret status in each namespace:

```bash
for ns in team-a team-b; do
  kubectl get infisicalconnections,infisicalauths,infisicalstaticsecrets -n "$ns" || exit $?
  kubectl get secret app-config -n "$ns" || exit $?
done
```

For `InfisicalStaticSecret`, an old successful status is insufficient after a spec edit. Check that the operator has reconciled the current generation and reports no error:

```bash
set -o pipefail
for ns in team-a team-b; do
  kubectl get infisicalstaticsecret app-config -n "$ns" -o json |
    jq -e '.status.observedGeneration == .metadata.generation and .status.error == false' || exit $?
done
```

This should return `true` for both resources. If it fails, inspect the failing resource's status conditions and operator logs: a Connection failure points toward the address or TLS, an Auth failure toward credentials or its references, and a StaticSecret failure toward source permissions, isolation, or target writes. A successful server dry-run cannot establish any of those runtime outcomes.

Use `app-config` from a workload in the same namespace. Confirm a harmless test key reaches both Secrets and then the application through your normal verification process. Updating a Kubernetes Secret does not automatically refresh environment variables in an already running container; plan an application reload or rollout separately.

Keep permission to edit these custom resources, Connections, credential Secrets, and workloads with trusted administrators. One operator ServiceAccount can access both selected namespaces, and namespace isolation excludes legacy alpha resources. For mutually untrusted teams, use separate operator identities and namespace deployments with an independently reviewed permission boundary.

The exact chart values were rendered with Helm 3.22.1. Both namespace manifests were checked against the chart's v1beta1 schemas using Kubernetes libraries v0.37.0; rendered RBAC, watch arguments, and the status query were checked locally. No live cluster, Infisical authentication, secret sync, or application reload was exercised.
