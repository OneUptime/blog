# How to Externalize Kubernetes ServiceAccount Token Signing Without Distributing the Private Key to Every API Server

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Kubernetes, Kubernetes Security, Authentication

Description: Configure external ServiceAccount JWT signing through a local socket, migrate public-key trust across API servers, and verify issuance without copying private keys.

---

Kubernetes can delegate ServiceAccount token signing to an external signer while keeping TokenRequest and projected-token workflows unchanged for workloads. The `ExternalServiceAccountTokenSigner` feature became stable in Kubernetes 1.36; its gate is enabled and locked on. You still have to configure a signer endpoint. This guide follows the [v1.36.0 feature table](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/features/kube_features.go) and implementation.

The integration is useful when a signing key must remain inside a KMS or HSM. Kubernetes supplies the protocol, not a universal KMS adapter: your distribution or signer provider must supply a compatible service and its backend configuration.

## Put the signing boundary in the right place

The API server connects to a **local Unix-domain socket**, not an HTTPS KMS URL. One possible deployment is a local adapter on each control-plane host that authenticates to a remote signing service:

```mermaid
flowchart LR
    A[API server A] -->|local Unix socket| S1[Signer adapter A]
    B[API server B] -->|local Unix socket| S2[Signer adapter B]
    S1 -->|authenticated backend request| K[KMS or HSM holding private key]
    S2 -->|authenticated backend request| K
    S1 -->|public verification keys| A
    S2 -->|public verification keys| B
```

This topology keeps the token-signing private key off the API-server hosts only if the adapter uses remote signing rather than downloading that key. Restrict socket access to the intended processes and restrict each adapter's backend identity to the required key and operations. Socket access grants a signing capability even when it reveals no private key.

The [v1 ExternalJWTSigner contract](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/staging/src/k8s.io/externaljwt/apis/v1/api.proto) has three RPCs:

| RPC | Required behavior |
| --- | --- |
| `Metadata` | Report the maximum supported token lifetime at API-server startup; it must be at least 600 seconds. |
| `FetchKeys` | Return nonempty public keys as PKIX DER, stable key IDs, an authoritative-data timestamp, and a positive refresh interval. |
| `Sign` | Accept the encoded claims and return an encoded JWT header and signature. The header contains `typ: JWT`, a nonempty `kid`, and a supported `alg`. |

Supported signing algorithms in this version are `RS256`, `ES256`, `ES384`, and `ES512`. A key used for new tokens must be published for OIDC discovery, not marked `exclude_from_oidc_discovery`. That flag is available for verification-only keys, such as legacy-token keys.

## Preserve trust throughout the rollout

Before the canary issues a token under a new key:

1. Add that **public** key to every remaining file-based API server's verification configuration, and restart those servers to load it. Do not copy the new private key there.
2. Configure the external signer's `FetchKeys` response to include the old verification keys with their original key IDs, as well as the new key.
3. Keep old bound-token keys in OIDC discovery while external consumers still need to verify outstanding tokens. Confirm the new key is also discoverable before switching signing to it.

Key IDs must also match during this overlap. File-based API servers derive `kid` as the unpadded base64url encoding of SHA-256 over the PKIX DER public key. Configure the external signer to use that same ID for a new key while those servers must accept its tokens. Merely adding the public key will not make an arbitrary provider-assigned `kid` work with the static verifier. Confirm the ID against each server's JWKS before issuing canary tokens; the [static key lookup implementation](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/serviceaccount/jwt.go) explains the restriction. The same compatibility check applies to a planned rollback.

This creates trust in both directions during a mixed rollout. After each API server is externalized, test tokens issued through it against the other servers. Use backend-specific administrative kubeconfig contexts with valid TLS verification; repeated requests through a load balancer alone do not prove every backend works. The [migration design](https://www.kubernetes.dev/resources/keps/740/) also requires preserving externally issued tokens' public keys when rolling back to file-based signing.

## Configure one API server as a canary

First deploy the compatible signer, configure its backend credentials, and make its socket available before restarting the API server. Avoid a bootstrap dependency where the signer needs a newly issued ServiceAccount token before it can serve token requests.

Merge the following **fragment** into the existing API-server static Pod through the configuration mechanism that owns it. Preserve its other arguments, mounts, certificates, and settings. Keep your existing issuer and accepted audiences; the URLs below are examples, not a reason to change token identity during migration.

```yaml
spec:
  containers:
    - name: kube-apiserver
      command:
        - kube-apiserver
        - --service-account-issuer=https://kubernetes.default.svc.cluster.local
        - --api-audiences=https://kubernetes.default.svc.cluster.local
        - --service-account-signing-endpoint=/var/run/kubernetes/external-signer/signer.sock
        - --service-account-max-token-expiration=1h
        - --service-account-extend-token-expiration=false
      volumeMounts:
        - name: external-signer
          mountPath: /var/run/kubernetes/external-signer
          readOnly: true
  volumes:
    - name: external-signer
      hostPath:
        path: /var/run/kubernetes/external-signer
        type: Directory
```

The signer must create the host directory and socket with permissions usable by the API-server process. Mount the directory so a replaced socket remains visible. This fragment does not install the signer.

Remove both `--service-account-signing-key-file` **and** `--service-account-key-file` from this API server: the endpoint is mutually exclusive with either flag. Verification keys now come from `FetchKeys`, including keys for tokens issued before migration. The [option validation](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/controlplane/apiserver/options/validation.go) enforces the exclusion.

The example deliberately caps tokens at one hour and disables expiration extension; assess that lifetime policy against your clients before adopting it. The signer must advertise at least 3,600 seconds for this configuration. An explicit maximum cannot exceed the signer's maximum; if omitted, the API server adopts the signer's value. Metadata is read at startup, so coordinate API-server restarts when changing that contract. See the [lifetime configuration logic](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/controlplane/apiserver/options/options.go).

## Check issuance and authentication separately

Run this in Bash against the canary context with permission to create a temporary ServiceAccount and request its token. It requires `kubectl`, `jq`, and Python 3. Use an unused probe name. The temporary directory holds credentials with restrictive permissions and is removed when the shell exits.

```bash
set -euo pipefail
umask 077
work=$(mktemp -d)
trap 'rm -rf -- "$work"' EXIT

kubectl -n default create serviceaccount external-signer-probe
kubectl get --raw /.well-known/openid-configuration > "$work/discovery.json"
kubectl get --raw /openid/v1/jwks > "$work/jwks.json"
kubectl -n default create token external-signer-probe --duration=10m > "$work/token.jwt"

python3 - "$work" <<'PY'
import base64
import json
import pathlib
import subprocess
import sys

work = pathlib.Path(sys.argv[1])
token = (work / "token.jwt").read_text().strip()
parts = token.split(".")
assert len(parts) == 3, "expected a JWT"

def decode(segment):
    return json.loads(base64.urlsafe_b64decode(segment + "=" * (-len(segment) % 4)))

header, claims = decode(parts[0]), decode(parts[1])
discovery = json.loads((work / "discovery.json").read_text())
jwks = json.loads((work / "jwks.json").read_text())
assert set(header) == {"alg", "kid", "typ"}
assert header["typ"] == "JWT"
assert header["alg"] in {"RS256", "ES256", "ES384", "ES512"}
assert header["kid"] and any(k.get("kid") == header["kid"] for k in jwks["keys"])
assert claims["iss"] == discovery["issuer"]
assert claims["sub"] == "system:serviceaccount:default:external-signer-probe"
assert 0 < claims["exp"] - claims["iat"] <= 3600
print(json.dumps({"kid": header["kid"], "alg": header["alg"],
                  "issuer": claims["iss"], "audiences": claims["aud"],
                  "lifetime_seconds": claims["exp"] - claims["iat"]}, indent=2))

# Keep the current cluster/TLS settings, but replace all user credentials.
config = json.loads(subprocess.check_output([
    "kubectl", "config", "view", "--raw", "--minify", "--flatten", "-o", "json"
]))
assert len(config["contexts"]) == 1
config["users"] = [{"name": "signer-probe", "user": {"token": token}}]
config["contexts"][0]["context"]["user"] = "signer-probe"
(work / "probe.kubeconfig").write_text(json.dumps(config))
PY

kubectl --kubeconfig="$work/probe.kubeconfig" auth whoami -o json |
  jq -e '.status.userInfo.username == "system:serviceaccount:default:external-signer-probe"'

kubectl -n default delete serviceaccount external-signer-probe
```

Decoding the JWT checks metadata and key publication; it does **not** verify the signature. The separate `auth whoami` request checks that the API server actually accepts the token. Replacing the kubeconfig's entire user section prevents an existing administrator certificate or exec credential from masking a failed token. If the script fails before its final command, delete the probe ServiceAccount after investigating. A deliberately disabled SelfSubjectReview endpoint or changed authorization policy can also prevent `auth whoami`; inspect the returned error rather than treating every failure as a signature problem. See the [kubectl auth whoami reference](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_auth/kubectl_auth_whoami/).

## Rotate keys and plan for signer failure

Publish a new verification key first, allow API servers and external verifiers to refresh, then switch signing to the new `kid`. Keep the previous public key until tokens using it have expired and relevant cache and clock-skew windows are covered. Never reuse a key ID for different key material.

The [v1.36 signer implementation](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/serviceaccount/externaljwt/plugin/plugin.go) returns an issuance error when `Sign` fails; it does not fall back to a local private key. Initial key-fetch failure prevents plugin startup. Later refresh failures retain the cached public keys, so existing-token verification can continue for known keys even while issuance or key rotation fails. Monitor signing errors and latency separately from key-refresh health, as shown by the [key-cache implementation](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/serviceaccount/externaljwt/plugin/keycache.go).

Finally, distinguish this API-server path from legacy Secret tokens. In v1.36, kube-controller-manager's token controller still uses `--service-account-private-key-file`; without a key it is disabled. The external API-server endpoint does not replace that controller's signer. Inventory and migrate legacy-token consumers before removing its key or retiring old verification keys: nonexpiring legacy tokens need a separate revocation or migration plan. The [controller initialization](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/cmd/kube-controller-manager/app/service_accounts.go) is separate from TokenRequest issuance.

The configuration and inspection examples can be checked offline, but a production rollout still needs the actual signer, KMS/HSM permissions, socket security, cross-server authentication, and an outage/rotation exercise. A local protocol fixture cannot establish those deployment properties.
