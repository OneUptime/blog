# Infisical Operator Stops Syncing at Access-Token Max TTL: Diagnose Reauthentication and Version Support

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Infisical, Kubernetes, Authentication, Troubleshooting

Description: Diagnose Infisical operator sync failures around token expiry by checking the installed API generation, credential cache, fresh login prerequisites, and successful reconciliation after reauthentication.

A Secret that synchronizes after an operator restart and stops updating hours later suggests an authentication lifecycle problem. The elapsed time alone does not prove that Access Token Max TTL is the cause. A failed fresh login, a revoked credential, or a permission change can look similar from the application.

This guide traces **secrets-operator 0.11.19**, pinned to commit `1bad3cd9d906360d69558b21d46d685ab7664891`, using the v1beta1 `InfisicalStaticSecret`, `InfisicalAuth`, and `InfisicalConnection` resources. Its shared authentication cache is a specific implementation; do not assume legacy v1alpha1 `InfisicalSecret` installations use the same lifecycle.

## Identify the code actually running

Run these commands in the same Bash session with `kubectl` and `jq`. Adjust the operator namespace. The projections show image and resource metadata without dumping container environment variables or Secret data.

```bash
set -o pipefail
OP_NS=infisical-system

kubectl get deployments -n "$OP_NS" -o json |
  jq '.items[] | {
    deployment: .metadata.name,
    serviceAccount: .spec.template.spec.serviceAccountName,
    containers: [.spec.template.spec.containers[] | {name, image}]
  }'

kubectl get pods -n "$OP_NS" -o json |
  jq '.items[] | {
    pod: .metadata.name,
    containers: [(.status.containerStatuses // [])[] |
      {name, image, imageID, restartCount}]
  }'
```

Record the running image digest as well as its tag. A chart version, an overridden operator image, the Infisical server version, and a locally installed CLI version describe different components. Check the owning Helm or GitOps release against the running image and installed CRDs. The [CRD and operator ownership guide](/blog/post/2026-11-29-infisicalsecret-unknown-field-stale-crd-operators/view) covers mismatched installations.

For the examples below, replace `team-a` and `web-runtime` with the namespace and name of the failing beta resource:

```bash
SYNC_NS=team-a
SYNC_NAME=web-runtime

kubectl get infisicalstaticsecret "$SYNC_NAME" -n "$SYNC_NS" -o json |
  jq '{apiVersion, kind,
    name: .metadata.name,
    generation: .metadata.generation,
    authRef: .spec.infisicalAuthRef,
    syncOptions: .spec.syncOptions,
    targets: [.spec.targets[] | {kind, name, namespace}],
    observedGeneration: .status.observedGeneration,
    error: .status.error,
    conditions: [(.status.conditions // [])[] |
      {type, status, reason, observedGeneration, lastTransitionTime}]
  }'
```

If that kind is unavailable and your manifest uses `InfisicalSecret`, investigate the installed release's legacy authentication path. Changing only `apiVersion` is not a migration. The version pin here establishes behavior that can be inspected; it does not establish the first release that fixed a historical expiry bug or guarantee compatibility with every server version.

## Separate the credential lifetimes

The [Universal Auth documentation](https://infisical.com/docs/documentation/platform/identities/universal-auth) distinguishes these settings:

| Setting | What to establish during diagnosis |
| --- | --- |
| Access Token TTL | The lifetime reported for an issued token; inspect actual configuration and login metadata. |
| Access Token Max TTL | The maximum lifetime of that token across renewals. A new login obtains another token. |
| Access Token Period | When enabled, periodic-token rules replace TTL and Max TTL; the client must implement the required lifecycle. |
| Client Secret TTL and maximum uses | Whether the bootstrap credential can still perform another login. These limits are separate from access-token expiry. |

Also record token use limits and the times of credential revocation or policy changes. A one-use Client Secret can successfully bootstrap a workload and then fail when that workload tries to log in again. Increasing the access-token lifetime only delays discovering such a failure.

## Follow the beta operator's cache path

The [Auth CRD documentation](https://infisical.com/docs/integrations/platforms/kubernetes/infisical-auth-crd) describes a cache shared by resources referencing the same `InfisicalAuth`. In the pinned [authentication resolver](https://github.com/Infisical/kubernetes-operator/blob/1bad3cd9d906360d69558b21d46d685ab7664891/internal/auth/strategy_resolver.go), a successful login is cached under the Auth resource's namespace and name for approximately **70% of the returned `expiresIn`**.

On a cache miss, the resolver calls the authentication provider again. Cache expiry does not itself schedule a login: a later reconciliation must reach authentication. The sync interval therefore affects when you observe that next login. Access Token Max TTL is neither this cache deadline nor a separate reauthentication timer.

For [Universal Auth in this release](https://github.com/Infisical/kubernetes-operator/blob/1bad3cd9d906360d69558b21d46d685ab7664891/internal/auth/universal.go), the provider rereads the referenced Kubernetes credentials, disables the SDK's automatic token refresh, and calls `UniversalAuthLogin`. Successful long-running operation therefore requires credentials that remain usable for fresh logins. Do not apply a generic periodic-token recipe that discards the Client Secret after startup and assume this provider will keep renewing its original token.

There are prerequisites before that path: the [session resolver](https://github.com/Infisical/kubernetes-operator/blob/1bad3cd9d906360d69558b21d46d685ab7664891/internal/services/infisicalsession/session.go) requires a ready Auth and Connection, enforces namespace isolation, and validates referenced credentials. A blocked dependency can prevent a fresh login from being attempted at all.

## Inspect dependencies without printing credentials

Use the Auth reference from the previous output, then its Connection reference. These example names assume explicit references in `team-a`; replace them with the actual names and namespaces. If a reference is omitted, the beta resolver uses its default resource in the operator namespace, subject to namespace isolation.

```bash
AUTH_NS=team-a
AUTH_NAME=app-auth
CONNECTION_NS=team-a
CONNECTION_NAME=infisical-cloud

kubectl get infisicalauth "$AUTH_NAME" -n "$AUTH_NS" -o json |
  jq '{name: .metadata.name, generation: .metadata.generation,
    method: .spec.method,
    connectionRef: .spec.infisicalConnectionRef,
    clientIdRef: .spec.universal.clientIdRef,
    clientSecretRef: .spec.universal.clientSecretRef,
    serviceAccountRef: .spec.kubernetes.serviceAccountRef,
    conditions: [(.status.conditions // [])[] |
      {type, status, reason, observedGeneration, lastTransitionTime}]
  }'

kubectl get infisicalconnection "$CONNECTION_NAME" -n "$CONNECTION_NS" -o json |
  jq '{name: .metadata.name, generation: .metadata.generation,
    conditions: [(.status.conditions // [])[] |
      {type, status, reason, observedGeneration, lastTransitionTime}]
  }'
```

Look for `secrets.infisical.com/IsReady` on Auth and Connection. Compare condition generations with the current object generation. For the StaticSecret, check `status.observedGeneration`, `status.error`, and its reconciliation conditions. A previous success is useful history, but is not evidence of a new login or a new successful secret fetch.

For Universal Auth, inspect each referenced Secret's name, namespace, and key names. If client ID and Client Secret are stored separately, check both objects. Substitute the reference shown above:

```bash
CREDENTIAL_NS=team-a
CREDENTIAL_SECRET=universal-auth-credentials

kubectl get secret "$CREDENTIAL_SECRET" -n "$CREDENTIAL_NS" -o json |
  jq '{name: .metadata.name,
    namespace: .metadata.namespace,
    resourceVersion: .metadata.resourceVersion,
    keys: ((.data // {}) | keys)
  }'
```

Key presence does not prove the values are current or accepted. In Infisical, check that the referenced credential is still usable and that the identity retains access to the intended project, environment, and path. For Kubernetes Auth, investigate the configured ServiceAccount, token creation permissions, TokenReview setup, and identity restrictions instead of searching for a Universal Auth Client Secret.

One rotation detail matters: in the pinned [Auth controller](https://github.com/Infisical/kubernetes-operator/blob/1bad3cd9d906360d69558b21d46d685ab7664891/internal/controller/v1beta1/infisicalauth_controller.go), an Auth spec change or referenced Connection update clears the cache. A referenced Kubernetes Secret update queues the Auth for reconciliation, but that watcher does not explicitly clear cached credentials. Updating the credential Secret is therefore not proof that the replacement has already passed a fresh login. Verify a later cache miss and authentication success.

## Capture the failed operation, not just the elapsed time

Select the operator Pod and container from the inventory. Capture the relevant time window into a private file; repeat for other operator Pods if needed to locate the active reconciler. Keep raw logs and condition messages private because upstream error bodies can be included. Review and redact them before sharing.

```bash
OP_POD=REPLACE_WITH_OPERATOR_POD
OP_CONTAINER=REPLACE_WITH_OPERATOR_CONTAINER
umask 077
LOG_DIR=$(mktemp -d "${TMPDIR:-/tmp}/infisical-auth.XXXXXX") || exit $?

kubectl logs -n "$OP_NS" "$OP_POD" -c "$OP_CONTAINER" \
  --since=2h --timestamps > "$LOG_DIR/operator-auth.log" || exit $?
printf 'Private log file: %s\n' "$LOG_DIR/operator-auth.log"
```

Search that file locally for the relevant resource and the resolver messages `Reusing cached authentication`, `Auth not found in cache`, and `successful authentication`. Build a short timeline of the last successful sync, cache reuse, next login attempt, and first failure. Retain the operation and HTTP status in a redacted incident note.

| Observation | Next investigation |
| --- | --- |
| No login attempt; Auth or Connection is not ready | Resolve the dependency error, namespace reference, watch scope, RBAC, or connection failure first. |
| Cache miss followed by failed authentication | Check bootstrap credentials and the authentication method's prerequisites. A cache miss is normal; the login failure needs its own cause. |
| Login succeeds but secret fetch fails | Check project membership, permissions, environment/path, and the response status. Authentication success does not establish secret-read authorization. |
| Secret fetch and sync succeed but the app uses the old value | Investigate application reload behavior and how the Secret is consumed. |

In this release, the API error wrapper classifies **both HTTP 401 and 403** as `ErrUnauthorized`; the secret-fetch path then invalidates cached credentials when it sees that error. Repeated fresh logins after a forbidden secret read can therefore indicate an authorization problem. Keep the original HTTP status and failed operation instead of translating every cache invalidation into “token expired.” See the pinned [API error handling](https://github.com/Infisical/kubernetes-operator/blob/1bad3cd9d906360d69558b21d46d685ab7664891/internal/api/errors.go).

## Verify recovery across a fresh login

Reproduce with a dedicated test identity, non-production folder, and harmless marker. Preserve production authentication limits while investigating. Choose test lifetimes long enough for normal reconciliation and observation; very short lifetimes can bypass caching because this release has a minimum cache-duration threshold.

1. Record the operator image, resource generation, authentication settings, and first successful login time.
2. Observe cached reuse, then a later cache miss and successful fresh login. Do not restart the operator between them.
3. Continue beyond the original token's configured maximum lifetime when testing non-periodic tokens. Confirm another successful reconciliation and a newly changed marker after that boundary.
4. Verify the marker in the target Secret without printing its value. Ensure the target template actually includes `REAUTH_CHECK`, and replace the expected value with your harmless test marker.

```bash
set -o pipefail
TARGET_NS=team-a
TARGET_SECRET=web-runtime

kubectl get secret "$TARGET_SECRET" -n "$TARGET_NS" -o json |
  jq -e --arg expected 'reauth-check-02' '
    try ((.data.REAUTH_CHECK | @base64d) == $expected) catch false
  ' >/dev/null
```

The final command exits successfully only for the expected marker. It does not prove which token fetched it, so correlate it with the authentication timeline. A metadata-only update is weaker evidence than a marker change fetched after fresh authentication.

If a restart restores synchronization, record that result as a clue that fresh process state and login helped. It does not validate the long-running lifecycle. For an older or custom image, inspect that exact release's authentication implementation and release notes before selecting an upgrade; upgrade the controller and CRDs through their existing owner. Do not claim a particular historical fix version from the behavior of this pin alone.

The commands above were checked for Bash syntax and their JSON projections and marker predicate were tested with synthetic objects. The lifecycle explanation follows the pinned upstream source. No live cluster, token-expiry sequence, or server compatibility matrix was exercised; the controlled test is the deployment-specific evidence needed to confirm recovery.
