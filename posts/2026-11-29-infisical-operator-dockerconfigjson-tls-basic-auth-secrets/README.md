# How to Render `kubernetes.io/dockerconfigjson`, TLS, and Basic-Auth Secrets with the Infisical Operator

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Infisical, Kubernetes, Secret, Security

Description: Render Docker registry, TLS, and basic-auth Kubernetes Secrets with Infisical templates, correct output keys, explicit encoding, and checks that avoid printing credentials.

Setting a Kubernetes Secret's type does not transform its contents. A registry pull Secret needs a `.dockerconfigjson` entry, a TLS Secret needs `tls.crt` and `tls.key`, and a basic-auth consumer normally needs `username` and `password`. Infisical secret names often follow a different naming convention, so the operator needs an explicit output template.

These examples use **Infisical secrets-operator 0.11.19** and `secrets.infisical.com/v1beta1`, with the `InfisicalStaticSecret` resource. They assume the operator already watches `team-a`, can manage Secrets there, and has a working namespace-local `InfisicalAuth` named `app-auth`. The [namespace-scoped operator guide](/blog/post/2026-11-29-infisical-multiple-namespaces-scoped-operator-rbac/view) covers that setup. Give its Infisical identity read access to the three source folders below before continuing.

## Put the type on the target and the keys in the template

The relevant fields are `spec.targets[].secretType` and `spec.targets[].template`. Use `engineVersion: v1`; Infisical exposes each fetched secret through `.SECRET_NAME.Value`. A template defines the complete output key set: unrelated source keys are not automatically appended. These are the [Infisical template conventions](https://infisical.com/docs/integrations/platforms/kubernetes/infisical-static-secret-crd#templating), rather than the field layout or engine version used by External Secrets Operator.

| Target type | Output keys in this guide | Value format before Kubernetes serialization |
| --- | --- | --- |
| `kubernetes.io/dockerconfigjson` | `.dockerconfigjson` | JSON text containing an `auths` object |
| `kubernetes.io/tls` | `tls.crt`, `tls.key` | PEM certificate chain and matching PEM private key |
| `kubernetes.io/basic-auth` | `username`, `password` | Exact credential strings |

The operator writes the rendered bytes into `Secret.data`; Kubernetes' JSON representation base64-encodes that byte map. **Do not base64-encode an entire template result just because it becomes a Secret.** The registry's inner `auth` field is a separate format requirement and does need base64 encoding. This distinction follows the pinned [render and Secret creation implementation](https://github.com/Infisical/kubernetes-operator/blob/1bad3cd9d906360d69558b21d46d685ab7664891/internal/services/infisicalstaticsecret/reconciler.go).

Use fresh target names that are not managed by another controller. In this release, `secretType` is assigned when the operator creates a Secret; the existing-Secret update path updates data and metadata without assigning a new type. Changing the CR's type field is therefore not a reliable type migration. Create a correctly typed target under a new name, validate it, then update consumers deliberately. `creationPolicy: Owner` also means deleting the owning `InfisicalStaticSecret` can garbage-collect its Secret.

## Render a registry pull Secret

In Infisical's `prod` environment, create `/apps/web/registry` with these keys:

| Infisical key | Stored value |
| --- | --- |
| `REGISTRY_SERVER` | Registry hostname, including its port if needed, such as `registry.example.com` |
| `REGISTRY_USERNAME` | Registry account name |
| `REGISTRY_PASSWORD` | Registry password or supported access token |

For this example, use a hostname without an `https://` prefix that matches the registry in the image reference. Store actual credential strings, not their base64 representations. Use an account with pull permission for the required repositories.

Save this as `registry-pull.yaml`, replacing the project ID:

```yaml
apiVersion: secrets.infisical.com/v1beta1
kind: InfisicalStaticSecret
metadata:
  name: registry-pull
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
      secretPath: /apps/web/registry
      recursive: false
  targets:
    - name: registry-pull
      namespace: team-a
      kind: Secret
      secretType: kubernetes.io/dockerconfigjson
      creationPolicy: Owner
      template:
        engineVersion: v1
        data:
          .dockerconfigjson: |-
            {{- $server := .REGISTRY_SERVER.Value -}}
            {{- $username := .REGISTRY_USERNAME.Value -}}
            {{- $password := .REGISTRY_PASSWORD.Value -}}
            {{- if or (not $server) (not $username) (not $password) -}}
            {{- fail "Registry server, username and password are required" -}}
            {{- end -}}
            {{- $auth := printf "%s:%s" $username $password | b64enc -}}
            {{- dict "auths" (dict $server (dict "username" $username "password" $password "auth" $auth)) | mustToJson -}}
```

`dict` and `mustToJson` construct valid JSON even when a password contains quotes or backslashes. Hand-building JSON with quoted template substitutions can corrupt those values. Only `username:password` passes through `b64enc`. The template's explicit guard rejects missing or empty inputs; do not assume a missing Go-template key automatically produces an error. The pinned [template engine](https://github.com/Infisical/kubernetes-operator/blob/1bad3cd9d906360d69558b21d46d685ab7664891/internal/template/v1/template.go) and [function registration](https://github.com/Infisical/kubernetes-operator/blob/1bad3cd9d906360d69558b21d46d685ab7664891/internal/template/template.go) define this behavior.

If Infisical already stores a complete Docker configuration JSON document, a direct value mapping can replace this construction. Confirm that it contains usable registry credentials; a local Docker configuration that relies on an external credential helper does not embed those credentials automatically.

## Preserve PEM bytes in a TLS Secret

Create `/apps/web/tls` in the same project and environment. Store `TLS_CERT` as the PEM certificate chain and `TLS_KEY` as its matching PEM private key. Preserve actual line breaks. A string containing literal `\n` characters is not equivalent to a multiline PEM value. Prepare and validate the certificate, hostname coverage, expiry, chain, and key pair through your certificate-management process before publishing them.

Save this as `web-tls.yaml`:

```yaml
apiVersion: secrets.infisical.com/v1beta1
kind: InfisicalStaticSecret
metadata:
  name: web-tls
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
      secretPath: /apps/web/tls
      recursive: false
  targets:
    - name: web-tls
      namespace: team-a
      kind: Secret
      secretType: kubernetes.io/tls
      creationPolicy: Owner
      template:
        engineVersion: v1
        data:
          tls.crt: '{{ if not .TLS_CERT.Value }}{{ fail "TLS_CERT is required" }}{{ end }}{{ .TLS_CERT.Value }}'
          tls.key: '{{ if not .TLS_KEY.Value }}{{ fail "TLS_KEY is required" }}{{ end }}{{ .TLS_KEY.Value }}'
```

The surrounding YAML quotes delimit the template; they do not add quotes to the rendered PEM. There is no `b64enc`, JSON conversion, or trimming step. This preserves the fetched PEM value, including its line breaks.

Kubernetes checks that a TLS Secret contains both required keys, but it does not validate that their contents form a usable certificate and key pair. Likewise, this template's nonempty checks are not cryptographic validation. The [Kubernetes TLS Secret documentation](https://kubernetes.io/docs/concepts/configuration/secret/#tls-secrets) describes that boundary. The operator copies certificate material; this configuration does not issue or renew certificates.

## Map basic-auth credentials without adding whitespace

Create `/apps/web/basic-auth` with `BASIC_AUTH_USERNAME` and `BASIC_AUTH_PASSWORD`. Store the exact strings the consumer expects. Avoid adding a newline while preparing either value.

Save this as `backend-basic-auth.yaml`:

```yaml
apiVersion: secrets.infisical.com/v1beta1
kind: InfisicalStaticSecret
metadata:
  name: backend-basic-auth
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
      secretPath: /apps/web/basic-auth
      recursive: false
  targets:
    - name: backend-basic-auth
      namespace: team-a
      kind: Secret
      secretType: kubernetes.io/basic-auth
      creationPolicy: Owner
      template:
        engineVersion: v1
        data:
          username: '{{ if not .BASIC_AUTH_USERNAME.Value }}{{ fail "BASIC_AUTH_USERNAME is required" }}{{ end }}{{ .BASIC_AUTH_USERNAME.Value }}'
          password: '{{ if not .BASIC_AUTH_PASSWORD.Value }}{{ fail "BASIC_AUTH_PASSWORD is required" }}{{ end }}{{ .BASIC_AUTH_PASSWORD.Value }}'
```

These single-line template strings add no trailing newline. They also preserve any whitespace already stored in Infisical, so fix an accidental newline at its source instead of silently trimming every password.

This example requires both values because that is the intended consumer contract. Kubernetes itself accepts a basic-auth Secret with at least one of `username` or `password`; it does not authenticate either value. See the [basic-auth Secret reference](https://kubernetes.io/docs/concepts/configuration/secret/#basic-authentication-secret). This type does not enable HTTP authentication on a service. A consumer expecting an `htpasswd` file needs that different file format and key mapping.

## Apply and verify without displaying values

After replacing every project ID, validate the three manifests against your installed CRDs, then apply them:

```bash
for file in registry-pull.yaml web-tls.yaml backend-basic-auth.yaml; do
  kubectl apply --dry-run=server --validate=strict -f "$file" || exit $?
  kubectl apply -f "$file" || exit $?
done
```

Server dry-run checks the custom resources; it does not fetch Infisical values or execute the templates. Check reconciliation after the operator has processed them:

```bash
set -o pipefail
kubectl -n team-a get infisicalstaticsecret \
  registry-pull web-tls backend-basic-auth -o json |
  jq -e 'all(.items[];
    .status.observedGeneration == .metadata.generation and
    .status.error == false)'
```

Expect `true` and a zero exit status. A false result or missing status means the desired configuration has not been confirmed. Inspect that resource's status and operator logs privately for a missing source key, authentication failure, forbidden target write, or invalid output. A previously created Secret can remain present after a later reconcile fails, so its existence alone is insufficient.

Check the output types and key names without printing the contents:

```bash
kubectl -n team-a get secret \
  registry-pull web-tls backend-basic-auth -o json |
  jq '.items[] | {name: .metadata.name, type, keys: (.data | keys)}'
```

The names, types, and exact key sets should match the table above. For `registry.example.com`, also check the Docker configuration's structure:

```bash
set -o pipefail
kubectl -n team-a get secret registry-pull -o json |
  jq -e '
    try (
      .type == "kubernetes.io/dockerconfigjson" and
      (.data[".dockerconfigjson"] | @base64d | fromjson |
        .auths["registry.example.com"].auth |
        type == "string" and length > 0)
    ) catch false
  ' >/dev/null
```

Replace the registry hostname in that check if yours differs. A passing check proves only the expected JSON field is present. Kubernetes validates the `.dockerconfigjson` key and parseable JSON, not whether a registry will accept the account. Use a controlled workload that must pull a private image to verify the actual permissions. The [image pull Secret documentation](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/) explains the consumer setup.

Reference `registry-pull` through the Pod's `spec.imagePullSecrets` in `team-a`. An Ingress using `web-tls` normally references it through `spec.tls[].secretName` in that same namespace. An application can consume `backend-basic-auth` through named `secretKeyRef` entries or a Secret volume, according to its own configuration contract.

When rotating values, verify both successful reconciliation and the consumer's behavior. An updated Secret does not replace environment variables in an already running process. Mounted-file readers and TLS controllers have their own reload behavior. Keep one controller responsible for each output Secret, and retain the old working target until consumers have switched successfully.

The examples were checked locally against the pinned operator's actual template engine and chart schema, including special-character credentials, multiline PEM preservation, and missing-input failures. Shell syntax and JSON verification checks were also exercised with synthetic data. No live Infisical authentication, Kubernetes reconciliation, image pull, TLS handshake, or application reload was performed.
