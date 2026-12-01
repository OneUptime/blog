# How to Use Infisical Kubernetes Auth Without Storing a Machine-Identity Client Secret in the Cluster

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Infisical, Kubernetes, Security, DevOps

Description: Authenticate a Kubernetes workload to Infisical with a projected ServiceAccount token, scoped TokenReview permissions, and explicit identity restrictions instead of a stored Client Secret.

Kubernetes Auth lets a Pod exchange its ServiceAccount JWT for an Infisical access token. You can use that JWT as the credential Infisical presents to the Kubernetes TokenReview API too. This removes both the machine identity's Universal Auth Client Secret and a separate long-lived reviewer token from this workload's configuration. The projected JWT and returned access token are still credentials.

This guide uses the direct API, client-as-reviewer mode in **Infisical v0.167.17**, **Infisical CLI v0.45.15**, and Kubernetes **v1.37** manifests. It is a short authentication check, with explicit prerequisites for the real cluster and application image.

## Establish both network paths

The Pod must reach Infisical over HTTPS. Infisical must reach your Kubernetes API server and trust its serving certificate. These are separate connections: a working connection from your laptop proves neither.

Use an API endpoint reachable from the Infisical server, its correct CA certificate in PEM format, and certificate verification enabled. In the pinned release, configuring direct Kubernetes Auth also makes an unauthenticated `GET /version` connectivity probe. Network or TLS failures and server or proxy 5xx responses can prevent configuration. The probe accepts responses below 500, so it does not prove TokenReview permission.

For a self-hosted instance connecting to a private API address, network routing alone is insufficient. Infisical's direct outbound request policy rejects private addresses by default. The instance-wide `ALLOW_INTERNAL_IP_CONNECTIONS` setting can permit them, but changes the protection for other outbound integrations too. Have the instance administrator decide that policy and constrain egress to intended destinations. Do not turn off certificate verification to solve a private-address rejection. See the [pinned connectivity validator](https://github.com/Infisical/infisical/blob/v0.167.17/backend/src/services/identity-kubernetes-auth/identity-kubernetes-auth-validators.ts) and [outbound request policy](https://github.com/Infisical/infisical/blob/v0.167.17/backend/src/lib/validator/safe-request.ts).

## Give one ServiceAccount TokenReview permission

Save this as `identity-rbac.yaml`. Apply it using an administrative context authorized to create and bind the role.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: team-a
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: infisical-reader
  namespace: team-a
automountServiceAccountToken: false
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: infisical-token-reviewer
rules:
  - apiGroups: ["authentication.k8s.io"]
    resources: ["tokenreviews"]
    verbs: ["create"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: infisical-reader-token-reviewer
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: infisical-token-reviewer
subjects:
  - kind: ServiceAccount
    name: infisical-reader
    namespace: team-a
```

```bash
kubectl apply -f identity-rbac.yaml
```

Infisical's general documentation uses `system:auth-delegator`. The narrower role above follows the pinned direct login implementation, which creates a TokenReview and does not perform a SubjectAccessReview. TokenReview is cluster scoped, so this requires a ClusterRoleBinding even though the ServiceAccount belongs to one namespace. This grant does not allow reading Kubernetes Secrets or accessing an Infisical project. It does allow this ServiceAccount to submit tokens for review; it is not restricted to reviewing only its own token. See the [login implementation](https://github.com/Infisical/infisical/blob/v0.167.17/backend/src/services/identity-kubernetes-auth/identity-kubernetes-auth-service.ts) and [TokenReview API](https://kubernetes.io/docs/reference/kubernetes-api/definitions/token-review-v1-authentication/).

## Configure the Infisical machine identity

Create a machine identity for this workload and configure its Kubernetes Auth method. Use these settings for the example:

| Setting | Value |
| --- | --- |
| Review mode | Direct Kubernetes API |
| Kubernetes Host | Your reachable, policy-permitted HTTPS API endpoint |
| Token Reviewer JWT | Empty; remove an existing stored reviewer if changing modes |
| Allowed Service Account Names | `infisical-reader` |
| Allowed Namespaces | `team-a` |
| Allowed Audience | Empty for this API-default audience workflow |
| Verify TLS Certificate | Enabled, with the cluster's API CA certificate |

With an empty reviewer field, Infisical uses the incoming Pod JWT as the HTTP bearer credential for TokenReview. It checks the verified ServiceAccount name and namespace before issuing its own token. Use exact allowlists rather than `*`. Control who can create Pods using this ServiceAccount: another Pod using the same allowed account can authenticate as this identity. The [Kubernetes Auth guide](https://infisical.com/docs/documentation/platform/identities/kubernetes-auth) describes this client-as-reviewer mode.

Add the machine identity to the required Infisical project with a role that can read the chosen environment and folder. Its organization role alone does not grant project access. For the check below, create a harmless, nonempty secret named `K8S_AUTH_CHECK` in environment `dev`, folder `/kubernetes-check`. Keep only values appropriate for the test workload in that folder; the command fetches the folder, not just the marker.

## Project the token and run a nonprinting check

Prepare a container image with `/bin/sh`, trusted HTTPS CA certificates, and the checksum-verified [CLI v0.45.15 binary](https://github.com/Infisical/cli/releases/tag/v0.45.15) for its platform. Replace the illustrative image name below with that image, and replace the domain, identity ID and project ID. These three configuration values are not a Client Secret.

Save this as `auth-check.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: infisical-auth-check
  namespace: team-a
spec:
  serviceAccountName: infisical-reader
  automountServiceAccountToken: false
  restartPolicy: Never
  containers:
    - name: check
      image: registry.example.com/platform/infisical-cli:0.45.15
      env:
        - name: INFISICAL_DOMAIN
          value: https://secrets.example.com
        - name: INFISICAL_MACHINE_IDENTITY_ID
          value: replace-with-machine-identity-id
        - name: INFISICAL_PROJECT_ID
          value: replace-with-project-id
        - name: INFISICAL_KUBERNETES_SERVICE_ACCOUNT_TOKEN_PATH
          value: /var/run/infisical/token
      command: ["/bin/sh", "-ec"]
      args:
        - |
          set +x
          unset INFISICAL_TOKEN INFISICAL_UNIVERSAL_AUTH_ACCESS_TOKEN K8S_AUTH_CHECK
          INFISICAL_TOKEN="$(infisical login \
            --method=kubernetes \
            --machine-identity-id="$INFISICAL_MACHINE_IDENTITY_ID" \
            --service-account-token-path="$INFISICAL_KUBERNETES_SERVICE_ACCOUNT_TOKEN_PATH" \
            --domain="$INFISICAL_DOMAIN" \
            --plain --silent --log-level=error)"
          [ -n "$INFISICAL_TOKEN" ] || exit 1
          export INFISICAL_TOKEN
          infisical secrets-manager run \
            --domain="$INFISICAL_DOMAIN" \
            --projectId="$INFISICAL_PROJECT_ID" \
            --env=dev --path=/kubernetes-check \
            --include-imports=false --expand=false --recursive=false \
            --silent --log-level=error \
            -- sh -euc '
              [ -n "${K8S_AUTH_CHECK:-}" ] || {
                printf "%s\n" "K8S_AUTH_CHECK is missing" >&2
                exit 1
              }
              printf "%s\n" "Infisical Kubernetes access verified"
            '
      volumeMounts:
        - name: identity-token
          mountPath: /var/run/infisical
          readOnly: true
  volumes:
    - name: identity-token
      projected:
        sources:
          - serviceAccountToken:
              path: token
              expirationSeconds: 3600
```

The image is a placeholder, not a published image to pull unchanged. No Kubernetes Secret or Universal Auth Client Secret is referenced. The default automatic mount is disabled; the explicit projection supplies the token at the path passed to the CLI.

The projection deliberately omits `audience`. Kubernetes then uses its API server audience, whose value is cluster specific. This matters because the same JWT must authenticate the TokenReview HTTP request. A token issued only for an arbitrary `infisical` audience can fail that step, even if you put that audience in Infisical's Allowed Audience field. With that field empty, the pinned implementation omits TokenReview `spec.audiences`, which also defaults to the API server audience. See [ServiceAccount token projection](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/) and the [TokenReview audience contract](https://kubernetes.io/docs/reference/kubernetes-api/definitions/token-review-v1-authentication/).

The shell captures the access token without printing it, clears a higher-priority stale token variable, and fails if login or the secret read fails. Clearing an inherited marker prevents a false success. Explicit error-level logging avoids ambient debug configuration printing injected values.

```bash
kubectl apply -f auth-check.yaml
kubectl logs -n team-a infisical-auth-check -c check
kubectl get pod -n team-a infisical-auth-check
```

After the container finishes, expect the verification message and a successful Pod completion. If logs are requested before the container starts, retry after checking the Pod's state. Do not print the projected JWT or enable shell tracing to debug it.

## Diagnose the failing boundary

| Observation | What to check |
| --- | --- |
| Image pull or container startup fails | Replace the image placeholder; check Pod events, image architecture, shell and CLI availability |
| Kubernetes Auth configuration rejects the host | Infisical-to-API routing, outbound address policy, CA/hostname verification, and access to `/version` |
| Login fails during TokenReview | Actual Pod ServiceAccount, ClusterRoleBinding, token expiry and API-accepted audience; inspect the server error without logging the token |
| TokenReview succeeds but identity login is denied | Exact allowed namespace/account, optional audience restriction, and the selected Infisical identity |
| Login succeeds but secret retrieval fails | Project membership, role, environment, path, and access-token lifetime |
| Secret retrieval succeeds but the marker is missing | Marker name, nonempty value, and the selected folder; imports are deliberately disabled |

These are different boundaries, not a universal mapping from one HTTP status to one cause. Fix the observed boundary before broadening either Kubernetes or Infisical permissions.

## Keep rotation and renewal separate

Kubelet refreshes the projected ServiceAccount token file. Mount the directory as above, without `subPath`, and have a long-running client reopen the file when authenticating again. `expirationSeconds: 3600` requests a lifetime; it does not establish the exact lifetime granted by the API server.

The Infisical access token has its own configured lifetime. This one-shot CLI example logs in once and exits; Kubernetes token-file rotation does not renew the captured Infisical token. A long-running workload needs a deliberate reauthentication or supported client renewal strategy. Removing the old Client Secret from a Deployment is complete only after the workload actually uses this path and no longer depends on that credential.

The manifests were strictly decoded with Kubernetes v0.37.0 API types. The exact shell was checked with the native CLI against private recording endpoints, including failure handling and rereading a changed token file. Those checks do not exercise a live Kubernetes TokenReview, Infisical authorization, image startup, TLS deployment, or kubelet rotation; verify those in your cluster before rolling the pattern into a long-running workload.
