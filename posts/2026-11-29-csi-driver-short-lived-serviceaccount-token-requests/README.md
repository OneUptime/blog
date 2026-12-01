# How to Give a CSI Driver Short-Lived ServiceAccount Tokens with `CSIDriver.spec.tokenRequests`

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, CSI, Storage

Description: Configure kubelet to pass Pod-bound ServiceAccount tokens to a supported CSI driver, choose the audience and lifetime, and verify token renewal without exposing credentials.

A CSI driver sometimes needs to authenticate to a storage or secrets service as the workload mounting a volume. `CSIDriver.spec.tokenRequests` lets kubelet obtain short-lived tokens for that workload and include them in `NodePublishVolume` requests. The driver can then present or exchange the token according to its backend's authentication protocol.

This authenticates the workload's ServiceAccount. It does not use the ServiceAccount of the CSI driver Pod, create a long-lived token Secret, or automatically grant access to the backend.

## Start with a driver that supports the handoff

This guide targets Kubernetes 1.36. The basic CSI TokenRequest integration is stable; the separate `CSIServiceAccountTokenSecrets` feature is also stable in 1.36. The latter permits delivery through the CSI request's secrets map, but **the driver must opt in** with `serviceAccountTokenInSecrets: true`. Leaving that field unset retains the older volume-context transport. Check the [versioned feature definitions](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/features/kube_features.go) and your driver's supported versions.

Before changing the object, confirm that your installed driver understands the reserved token key, supports periodic republishing if it needs refreshed credentials, and accepts the audience configured for your backend. Configure the backend's trust and permissions for the workload ServiceAccount separately.

Find the existing cluster-scoped driver object and save its current configuration:

```bash
kubectl get csidrivers
DRIVER=csi.storage.example.com
kubectl get csidriver "$DRIVER" -o yaml > csidriver-before.yaml
```

Replace `csi.storage.example.com` with the actual registered driver name. Creating a CSIDriver object with an invented name does not install a CSI implementation. If Helm or an operator manages this object, make the equivalent change through that system so reconciliation preserves it.

## Add an audience, requested lifetime, and renewal delivery

For a driver that supports secrets-map delivery, save this merge patch as `csi-token-policy.yaml`:

```yaml
spec:
  tokenRequests:
  - audience: https://storage.example.com
    expirationSeconds: 3600
  requiresRepublish: true
  serviceAccountTokenInSecrets: true
```

Replace the audience with the exact identifier expected by the token recipient. It is a token claim, not a URL that kubelet calls. An empty audience requests the API server's default audiences, which is generally not what an external storage service expects. Audiences must be distinct if you request more than one token. The [CSI Token Requests documentation](https://kubernetes-csi.github.io/docs/token-requests.html) describes this interface.

`expirationSeconds: 3600` requests a one-hour token. It does not promise that the issuer returns exactly that lifetime: the driver must use the returned `expirationTimestamp`. Kubernetes 1.36 validates explicitly requested durations from 600 through 2^32 seconds, inclusive. Choose a duration compatible with your backend and renewal behavior rather than treating the maximum as a recommended value. See the [storage validation](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/apis/storage/validation/validation.go) and [TokenRequest response contract](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/staging/src/k8s.io/api/authentication/v1/types.go).

This patch replaces the entire `tokenRequests` list. Include any existing audiences the driver still needs. It leaves unrelated driver settings, such as attachment and volume lifecycle modes, in place. Preview the result against the API server, inspect it, then apply the same patch:

```bash
kubectl patch csidriver "$DRIVER" --type=merge \
  --patch-file=csi-token-policy.yaml --dry-run=server -o yaml
kubectl patch csidriver "$DRIVER" --type=merge \
  --patch-file=csi-token-policy.yaml
```

These options use [kubectl's JSON merge patch support](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_patch/). A successful dry run verifies admission, not the driver's ability to consume or renew credentials.

For a supported older driver that reads tokens only from `VolumeContext`, use `serviceAccountTokenInSecrets: false` until the driver is upgraded. In 1.36, enabling the feature does not automatically enable this field. Roll out a secrets-capable driver to all relevant nodes before setting it to `true`; otherwise some nodes may stop finding the token.

## Choose the workload identity explicitly

The following test workload uses an existing PVC backed by the configured CSI driver. Replace the image and claim name with your own test application and compatible, available PVC in the `default` namespace. Save it as `storage-client.yaml`:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: storage-client
  namespace: default
---
apiVersion: v1
kind: Pod
metadata:
  name: storage-client-test
  namespace: default
spec:
  serviceAccountName: storage-client
  automountServiceAccountToken: false
  restartPolicy: Never
  containers:
  - name: app
    image: registry.example.com/apps/storage-reader:1.0
    volumeMounts:
    - name: data
      mountPath: /data
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: existing-data-claim
```

Here the token represents `system:serviceaccount:default:storage-client`. Kubelet requests it in the workload's namespace and binds it to that Pod's name and UID. Setting `automountServiceAccountToken: false` disables the usual application-container token mount; it does not disable this separate CSI request path. Likewise, `podInfoOnMount` controls additional Pod metadata and is not a prerequisite for requesting the token. The [CSI mounter implementation](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/volume/csi/csi_mounter.go) constructs the request directly from the Pod.

Apply the workload after configuring backend authorization for that identity:

```bash
kubectl apply -f storage-client.yaml
kubectl describe pod storage-client-test -n default
```

A missing PVC, an unavailable storage node, or an image pull failure still prevents a useful test. Establish that ordinary volume provisioning and driver registration work before attributing every mount failure to token authentication.

## Understand the driver's received payload

The reserved key is `csi.storage.k8s.io/serviceAccount.tokens`. Its value is a **JSON-encoded string**, keyed by the requested audience. After decoding that string, the driver sees an object shaped like this illustrative, redacted example:

```json
{
  "https://storage.example.com": {
    "token": "REDACTED",
    "expirationTimestamp": "2026-11-29T12:00:00Z"
  }
}
```

With `serviceAccountTokenInSecrets: true`, kubelet puts that string in `NodePublishVolumeRequest.secrets`. Otherwise it puts the string in `NodePublishVolumeRequest.volume_context`. It does not put the token into both fields. The secrets map here is a CSI RPC field, not a Kubernetes Secret object. The [CSIDriver API](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/staging/src/k8s.io/api/storage/v1/types.go) describes this opt-in behavior.

A driver reads the map entry, decodes the JSON, selects the expected audience, and passes the token to its authentication implementation. Decoding a token or this JSON envelope does not validate identity. The receiving system must validate the token and authorize the workload. Avoid logging the envelope or bearer token; audience, expiry time, and success/error classifications are sufficient for routine diagnostics.

Pod binding also does not make every external verifier notice Pod deletion immediately. Offline JWT validation cannot check whether the bound Pod still exists. Systems needing that check use Kubernetes TokenReview; external exchanges have their own resulting credential lifetimes. The [ServiceAccount administration documentation](https://kubernetes.io/docs/reference/access-authn-authz/service-accounts-admin/) explains these validation boundaries.

## Verify renewal, not only the first mount

`requiresRepublish: true` asks kubelet to call `NodePublishVolume` periodically after the initial publish. The driver must handle those calls idempotently and update its credentials or volume contents as needed. This is not a request to create a new mount each time; a running container will not see a replacement mount point merely because the driver created one.

Kubelet caches tokens, so repeated publish calls do not necessarily contain a different token. In the pinned 1.36 implementation, its token manager refreshes around 80% of the lifetime recorded in the returned TokenRequest, or after 24 hours, with jitter. If refresh fails, it may return the old token while that token remains valid; an expired cached token with a failed refresh produces an error. See the [kubelet token manager](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/kubelet/token/token_manager.go). Do not rely on a precise republish interval as your expiration handling policy.

Confirm the stored policy without reading credentials:

```bash
kubectl get csidriver "$DRIVER" -o json > csidriver.json
jq '{
  name: .metadata.name,
  tokenRequests: .spec.tokenRequests,
  requiresRepublish: (.spec.requiresRepublish // false),
  serviceAccountTokenInSecrets: (.spec.serviceAccountTokenInSecrets // false)
}' csidriver.json
```

Then observe a test workload across the first token's issued expiry. Use the driver's supported metrics or redacted logs to confirm later publish calls and a newer expiration timestamp. Check that backend access continues and that the application still reads its volume correctly. If the driver exchanges tokens for other credentials, verify renewal of those credentials too.

| Failure | Where to investigate |
| --- | --- |
| Patch rejected | Duplicate audiences, duration below 600 seconds, unsupported API version, or secrets transport set without token requests |
| Driver receives no token | Driver name, stored policy, node version, and whether the driver reads the configured RPC field |
| Backend rejects a received token | Trusted issuer, exact audience, workload ServiceAccount identity, expiry, and backend permissions |
| Initial mount works but later access fails | Republish support, token refresh errors, driver credential replacement, and backend session expiry |

The operational proof is a successful mount followed by successful authenticated access after renewal. A valid CSIDriver object alone establishes only that the requested policy was accepted.
