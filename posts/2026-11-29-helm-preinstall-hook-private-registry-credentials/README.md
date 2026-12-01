# How to Give Helm Pre-Install Hook Pods Registry Credentials Before Other Resources Exist

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Helm, Kubernetes, DevOps

Description: Make private-registry credentials available before Helm pre-install hooks run, with a pre-existing Secret, explicit Job references, and lifecycle-aware debugging.

A pre-install Job can fail with `ImagePullBackOff` even though the chart contains a perfectly valid registry Secret. The timing is the problem: Helm runs pre-install hooks before creating the chart's ordinary resources. A Secret rendered by the same chart may not exist when the hook's Pod needs it.

For private registries and offline deployments, provision the pull credential before starting Helm and reference it explicitly from the hook's Pod template. This also makes the credential's lifetime independent of a hook Job's cleanup policy.

## Understand the dependency order

Helm renders templates, executes pre-install hooks, and then creates ordinary release resources. A Job hook must complete successfully for that stage to finish. The [Helm hook lifecycle](https://helm.sh/docs/v3/topics/charts_hooks/) documents this ordering.

```mermaid
flowchart LR
    N[Namespace exists] --> S[Registry Secret exists]
    S --> H[Helm pre-install Job]
    H --> P[Pod pulls private image]
    P --> C[Hook completes]
    C --> R[Ordinary chart resources created]
```

Giving an ordinary Secret a smaller filename or placing it before the Job in rendered YAML does not move it into the hook phase. Likewise, a hook weight only orders hooks; it does not make an ordinary resource available earlier.

A pre-upgrade hook may appear to work because a previous release already created the Secret. That does not prove the first-install path is correct. Test both lifecycle paths.

## Create the credential before installing the release

Assume your platform team supplies a restricted `registry-config.json` containing usable authentication for `registry.example.internal`. A Docker configuration containing only a credential-helper reference is not a portable credential file for a node. Kubernetes documents the required `.dockerconfigjson` key and Secret type in its [private registry guide](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/).

Create the namespace and Secret as a bootstrap step:

```bash
kubectl create namespace observability --dry-run=client -o yaml \
  | kubectl apply -f -

kubectl -n observability create secret generic registry-pull \
  --type=kubernetes.io/dockerconfigjson \
  --from-file=.dockerconfigjson=./registry-config.json \
  --dry-run=client -o yaml \
  | kubectl apply -f -
```

The `create` side constructs the object locally; the `apply` side writes it to the selected cluster. Confirm your kubeconfig context before running the bootstrap step. The generated Secret contains credentials, so keep the file and pipeline output out of build logs and source control. The flags are documented in [kubectl create secret generic](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_create/kubectl_create_secret_generic/).

The Secret must exist in the same namespace as the hook Pod. A credential in `default` does not satisfy a reference from `observability`. It must also authorize the actual registry host and repository used by the hook image. [Kubernetes image pull secrets](https://kubernetes.io/docs/concepts/containers/images/#specifying-imagepullsecrets-on-a-pod) describes these constraints.

## Reference the existing Secret from the Job

Use values that name an already mirrored image and the pre-existing Secret:

```yaml
# values.yaml
hook:
  image: registry.example.internal/platform/bootstrap:1.2.3
  pullSecret: registry-pull
```

Replace the illustrative image with one your registry serves and that contains `/bin/sh`. This example only proves the hook image can start; it does not perform application migrations or depend on a Service that the release has yet to create.

```yaml
# templates/hooks/registry-check.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ printf "%s-registry-check" .Release.Name | quote }}
  namespace: {{ .Release.Namespace | quote }}
  annotations:
    "helm.sh/hook": pre-install,pre-upgrade
    "helm.sh/hook-weight": "-10"
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
spec:
  backoffLimit: 0
  activeDeadlineSeconds: 120
  template:
    spec:
      restartPolicy: Never
      automountServiceAccountToken: false
      imagePullSecrets:
        - name: {{ required "hook.pullSecret must name an existing Secret" .Values.hook.pullSecret | quote }}
      containers:
        - name: registry-check
          image: {{ required "hook.image is required" .Values.hook.image | quote }}
          imagePullPolicy: Always
          command:
            - /bin/sh
            - -c
            - "printf 'Hook image started successfully\\n'"
```

For a Job, `imagePullSecrets` belongs under `spec.template.spec`. Setting it on an application Deployment does not copy it to this Job. Init containers in the same Pod use the Pod's pull-secret configuration too.

This Job does not call the Kubernetes API, so it disables automatic ServiceAccount-token mounting. If your real hook requires a custom ServiceAccount, ensure that account and any required RBAC also exist before the hook runs. A ServiceAccount created as an ordinary resource in the same chart has the same ordering problem. Kubernetes documents ServiceAccount token mounting and pull-secret inheritance in [Configure Service Accounts for Pods](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/).

## Inspect the rendered hook before trying the installation

Render the complete chart with the values you will deploy:

```bash
helm template demo ./chart --namespace observability > rendered.yaml
```

Check the Job's namespace, image, hook annotations, and `spec.template.spec.imagePullSecrets`. Ensure the Secret name agrees with the bootstrap step. An empty value should cause the `required` expression to fail instead of generating an empty reference.

We rendered this template with Helm 3.22.1 and 4.3.2, checked the parsed Job fields, and verified that missing image or Secret values fail rendering. We also checked client-side Secret generation using synthetic credentials. These checks do not prove a node can authenticate to your registry: `helm template` does not execute hooks, retrieve Secrets, or pull images.

After installing in your test environment, inspect a failed hook through its Job and Pod events:

```bash
kubectl -n observability get job demo-registry-check
kubectl -n observability get pods -l job-name=demo-registry-check
kubectl -n observability describe pod HOOK_POD_NAME
```

Replace `HOOK_POD_NAME` with the actual Pod name. Missing pull-secret events point toward name or namespace problems. Registry authorization errors point toward credential scope or expiry. DNS, TLS, missing image tags, and unsupported image platforms are separate causes of pull failure. Increasing Helm's timeout does not repair these conditions.

## Keep credential lifetime explicit

The example deletes successful hook Jobs and retains failures for inspection until the next hook run. It leaves the externally managed registry Secret in place. Review credential rotation and cleanup with the component that owns that Secret.

Creating a Secret as an earlier hook is another design, but it needs deliberate weights and deletion policies. In Helm 3.22.1 and 4.3.2, successful-hook cleanup occurs after the hooks for that event finish. A pull Secret deleted at that point can be unavailable to the ordinary workloads created afterward. Do not copy a Job's cleanup annotations onto a credential that those workloads also need. Review the [Helm 3 hook execution code](https://github.com/helm/helm/blob/v3.22.1/pkg/action/hooks.go) and [Helm 4 equivalent](https://github.com/helm/helm/blob/v4.3.2/pkg/action/hooks.go) when designing that lifecycle.

For most installations, a pre-existing namespace-scoped pull Secret and an explicit Job reference give you a simpler sequence to operate: credentials first, hook second, ordinary release resources afterward.
