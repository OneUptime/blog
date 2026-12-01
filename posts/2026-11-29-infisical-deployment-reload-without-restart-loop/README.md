# Reload Deployments After Infisical Changes Without Restart Loops

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Infisical, Kubernetes, Deployment, Troubleshooting

Description: Configure Infisical's native Deployment reloads, verify stable secret versions, and distinguish changing output, competing controllers, and container crashes from a restart loop.

An application that reads a password from its environment needs a new process to use a rotated value. The Infisical operator can trigger that rollout, but polling more often should not mean restarting the application more often. The useful invariant is that unchanged rendered Secret data and unchanged workload version markers should settle without another rollout.

This guide uses **Infisical secrets-operator 0.11.19** with the v1beta1 `InfisicalStaticSecret` API. Its native reload behavior differs from a separately installed reloader controller and from legacy v1alpha1 implementation details. Start in a test environment where one credential change will not disrupt production clients.

## Give one controller responsibility for reloads

The native opt-in belongs on the **Deployment's `metadata.annotations`**:

`secrets.infisical.com/auto-reload: "true"`

Putting it only under `spec.template.metadata.annotations` does not opt the Deployment into this controller. The [automatic redeployment documentation](https://infisical.com/docs/integrations/platforms/kubernetes/infisical-static-secret-crd#automatic-redeployment) shows the workload-level placement.

For Secret targets in this release, the operator looks for references in regular or init containers through `envFrom.secretRef` or `env[].valueFrom.secretKeyRef`, and through direct `volumes[].secret` mounts. Its detection code does not include projected Secret volumes or `imagePullSecrets`. The workload must also be in the target Secret's namespace. These are limits of the pinned [consumer detection implementation](https://github.com/Infisical/kubernetes-operator/blob/1bad3cd9d906360d69558b21d46d685ab7664891/internal/services/infisicalstaticsecret/reconciler.go), not a list of every way Kubernetes can consume a Secret.

Use either Infisical's native reload feature or another controller for this workload. Review existing reloader annotations and controller-wide selection settings before enabling a second mechanism. GitOps should continue managing the application configuration, while preserving the runtime version annotations that the chosen reloader writes.

## Keep the rendered output stable

Assume a working `InfisicalAuth` named `app-auth` exists in `team-a`, the operator watches that namespace, and its identity can read `/apps/web/runtime` in the project's `prod` environment. The [scoped operator setup guide](https://oneuptime.com/blog/post/2026-11-29-infisical-multiple-namespaces-scoped-operator-rbac/view) covers those prerequisites.

Store `DB_PASSWORD` in that Infisical folder. Save the following as `web-reload.yaml`, replacing the project ID and image. The image must be your tested application, accept `DB_PASSWORD`, and expose the readiness endpoint shown here; adjust the port and path to its actual contract. Use names that are not already owned by another sync process.

```yaml
apiVersion: secrets.infisical.com/v1beta1
kind: InfisicalStaticSecret
metadata:
  name: web-runtime
  namespace: team-a
spec:
  infisicalAuthRef:
    name: app-auth
    namespace: team-a
  syncOptions:
    refreshInterval: 1m
    instantUpdates: false
  sources:
    - projectId: REPLACE_WITH_PROJECT_ID
      environmentSlug: prod
      secretPath: /apps/web/runtime
      recursive: false
  targets:
    - name: web-runtime
      namespace: team-a
      kind: Secret
      creationPolicy: Owner
      template:
        engineVersion: v1
        data:
          DB_PASSWORD: '{{ if not .DB_PASSWORD.Value }}{{ fail "DB_PASSWORD is required" }}{{ end }}{{ .DB_PASSWORD.Value }}'
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: team-a
  annotations:
    secrets.infisical.com/auto-reload: "true"
spec:
  replicas: 2
  minReadySeconds: 10
  progressDeadlineSeconds: 300
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: web
          image: registry.example.com/team/web:REPLACE_WITH_TESTED_TAG
          ports:
            - name: http
              containerPort: 8080
          env:
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: web-runtime
                  key: DB_PASSWORD
          readinessProbe:
            httpGet:
              path: /readyz
              port: http
            periodSeconds: 5
```

The template emits only `DB_PASSWORD`. An unrelated source key therefore does not change this target's data. Avoid timestamps, random values, or generated credentials in an output template that is reevaluated on every sync. Those bytes can change even when the stored password does not. See the [typed Secret template guide](https://oneuptime.com/blog/post/2026-11-29-infisical-operator-dockerconfigjson-tls-basic-auth-secrets/view) for Infisical's value access and encoding rules.

`maxUnavailable: 0` and the readiness probe help control rollout progress; they do not guarantee availability if the application rejects the new credential or the cluster cannot schedule the surge Pod. Plan a credential overlap window when the backing service supports one. Also remember that `Owner` permits garbage collection of the target Secret when its `InfisicalStaticSecret` is deleted.

Validate and apply:

```bash
kubectl apply --dry-run=server --validate=strict -f web-reload.yaml || exit $?
kubectl apply -f web-reload.yaml || exit $?
kubectl -n team-a rollout status deployment/web --timeout=5m
```

Server dry-run does not execute the template or authenticate to Infisical. Pods may initially wait for the managed Secret to exist, and initial synchronization may itself cause a rollout. Establish your baseline only after synchronization and the application are healthy.

## Observe data versions and workload versions separately

The beta controller stores a data-derived version in the Secret's `secrets.infisical.com/version` annotation. When a target changes, it propagates that version to an annotation on both the Deployment and its Pod template. The annotation key starts with `secrets.infisical.com/managed-secret.` and has a hashed Secret-name suffix.

The [target sync handler](https://raw.githubusercontent.com/Infisical/kubernetes-operator/1bad3cd9d906360d69558b21d46d685ab7664891/internal/services/infisicalstaticsecret/handler.go) calls propagation only when the target changed. The workload update method then skips its patch if **both** stored markers already match the desired version. A metadata-only Secret update can enter propagation without changing that data version, so Secret `resourceVersion` alone is not evidence that a new rollout is needed. The [drift implementation](https://github.com/Infisical/kubernetes-operator/blob/1bad3cd9d906360d69558b21d46d685ab7664891/internal/util/drift/drift.go) separates those cases.

First confirm that the latest StaticSecret spec has reconciled successfully:

```bash
set -o pipefail
kubectl -n team-a get infisicalstaticsecret web-runtime -o json |
  jq -e '.status.observedGeneration == .metadata.generation and .status.error == false'
```

Use this function to inspect only selected metadata and restart counts:

```bash
set -o pipefail
observe_reload() {
  kubectl -n team-a get secret web-runtime -o json |
    jq '{secret: .metadata.name,
         resourceVersion: .metadata.resourceVersion,
         dataVersion: .metadata.annotations["secrets.infisical.com/version"]}' || return $?

  kubectl -n team-a get deployment web -o json |
    jq 'def versions:
          (. // {}) | with_entries(select(.key | startswith("secrets.infisical.com/managed-secret.")));
        {deployment: .metadata.name,
         generation: .metadata.generation,
         revision: .metadata.annotations["deployment.kubernetes.io/revision"],
         reloadEnabled: .metadata.annotations["secrets.infisical.com/auto-reload"],
         workloadVersions: (.metadata.annotations | versions),
         podTemplateVersions: (.spec.template.metadata.annotations | versions)}' || return $?

  kubectl -n team-a get pods -l app=web -o json |
    jq '[.items[] | {pod: .metadata.name, uid: .metadata.uid,
         templateHash: .metadata.labels["pod-template-hash"],
         restarts: [.status.containerStatuses[]? | {name, restartCount}]}]' || return $?
}
observe_reload
```

For this single-target example, compare the Secret data version with its corresponding marker in both Deployment maps. Treat these markers as diagnostic metadata; do not edit them or commit their current values into the desired manifest.

Run the following controlled sequence:

1. Record a healthy baseline. Initial markers can be absent if the Deployment was created after the last target update.
2. Change the test credential once in Infisical, coordinating the backing service's accepted credential. Do not edit the generated Kubernetes Secret.
3. Repeat `observe_reload` until the Secret data version changes, both workload markers match it, and a new Deployment revision appears. A rollout-status command issued before this change can report the previous rollout as already complete.
4. Wait for the new rollout, confirm application behavior through a non-secret health check, then keep observing through at least two subsequent successful refresh cycles without another source edit.

```bash
kubectl -n team-a rollout status deployment/web --timeout=5m
```

The settled data version, both workload markers, and Deployment revision should remain stable. Multiple concurrent source changes or unrelated Deployment edits can produce additional revisions, so an exact revision count is not a universal rotation guarantee.

## Find what is driving repeated activity

| Observation | What to investigate |
| --- | --- |
| Secret data version changes every cycle | Changing source values, nondeterministic template output, or two sync resources writing the same Secret |
| Secret `resourceVersion` changes but its data version stays stable | Metadata reconciliation or other writes; check workload markers before blaming reloads |
| Pod-template markers disappear or alternate | GitOps, admission mutation, or another controller rewriting the template annotations |
| Data version stays stable but new Deployment revisions appear | Another reloader, manual restart job, image/configuration changes, or GitOps changes to the Pod template |
| The same Pod UID remains while `restartCount` rises | Container crashes, probes, or resource failures; investigate the process rather than treating it as repeated Deployment rollouts |

Kubernetes creates a rollout when the Deployment's Pod template changes. Scaling or unrelated metadata changes are not the same event. Use the [Deployment update semantics](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#updating-a-deployment) when interpreting revision changes.

Check the live workload's managed fields and your GitOps/controller history privately to identify annotation writers. Configure your deployment tool to preserve the specific runtime annotation fields the operator owns, including the Pod-template marker; a broad exclusion for the entire Deployment spec would hide application changes. Do not replace the version mechanism with a timestamp or a checksum of the entire Secret API object, which includes metadata unrelated to credential content.

A missing rollout has a separate failure path. If the Secret changed but patching the workload failed, this pinned handler does not unconditionally retry propagation on an unchanged target at the next poll. Resolve the logged patch/RBAC failure and verify the Secret contains the intended version. Then, if needed, perform one deliberate restart through your normal deployment process. Do not add a periodic `kubectl rollout restart` job as a retry mechanism. The same changed-target limitation applies when enabling auto-reload after the target was already synchronized.

## Stop new native reload patches while repairing a loop

To temporarily disable Infisical's native reload selection for this Deployment:

```bash
kubectl -n team-a annotate deployment web \
  secrets.infisical.com/auto-reload=false --overwrite
```

Make the matching change in GitOps if it owns that annotation. This does not stop Secret synchronization, cancel an already running rollout, or disable another reloader. Fix the changing output or competing writer, establish a healthy application state, then restore the annotation to `"true"` and repeat the controlled rotation check. Do not delete a live credential or its owning custom resource to stop a rollout.

The manifests, template, data-version behavior, shell syntax, and metadata queries were checked locally with synthetic inputs. The reload selection and patch conditions were reviewed against the pinned source. No live Infisical authentication, controller reconciliation, workload patch, image startup, credential rotation, or rolling update was exercised.
