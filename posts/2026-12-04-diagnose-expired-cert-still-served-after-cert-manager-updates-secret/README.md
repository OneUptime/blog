# Diagnose Expired Certs Still Served After cert-manager Updates the Secret

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Cert-Manager, TLS, Security, Observability

Description: Pinpoint why clients still see expired TLS certificates after cert-manager renews the Secret across edge proxies, Ingress, subPath mounts, and app caches.

Browsers show `ERR_CERT_DATE_INVALID`, API clients fail with `x509: certificate has expired`, and your status page is turning red. You run `kubectl get certificate -n prod api-tls`, and `cert-manager` calmly reports `READY: True` with an expiry date nearly 90 days away. You decode the target `Secret`, check `tls.crt` with `openssl`, and confirm the new certificate is sitting right there in etcd.

Nothing in `cert-manager` is broken. `cert-manager` finished its job the moment it wrote the renewed X.509 certificate and key into the Kubernetes `Secret`. Between that `Secret` and a client's TLS handshake sit **five propagation and caching layers**, and any one of them can keep serving the expired certificate indefinitely.

This guide walks through a 60-second, four-checkpoint fingerprint workflow to isolate the exact culprit layer, shows the root cause and fix for each of the five failure modes (verified against `cert-manager` `v1.21.3`, Kubernetes `v1.37.3`, `ingress-nginx` `controller-v1.15.1`, `Envoy Gateway` `v1.10.0`, `Traefik` `v3.8.0`, and `Stakater Reloader` `v1.4.25`), and explains how to close the Prometheus blind spot that lets your `cert-manager` alerts stay green while users hit expired certificates.

## Where Renewed Certificates Get Trapped

When a client connects over HTTPS, the certificate it receives is NOT read directly from the Kubernetes API. It travels through a chain of controllers, filesystems, process memory caches, and external load balancers:

```mermaid
flowchart LR
    Client["Client / Browser"] --> L5["Layer 5: Existing TLS Session / Client Cache"]
    L5 --> CP1(["Checkpoint 1: External Wire"])
    CP1 --> L1["Layer 1: External CDN / Cloud LB"]
    L1 --> CP2(["Checkpoint 2: In-Cluster Wire"])
    CP2 --> L2["Layer 2: Ingress / Gateway Controller"]
    L2 --> L4["Layer 4: Pod Process Memory Cache"]
    L4 --> CP3(["Checkpoint 3: Mounted File in Pod"])
    CP3 --> L3["Layer 3: Pod Volume / subPath / kubelet"]
    L3 --> CP4(["Checkpoint 4: Kubernetes Secret"])
    L2 -. "API Watch / xDS" .-> CP4
    CM["cert-manager Controller"] -- "Writes tls.crt + tls.key" --> CP4
```

Notice the two paths out of the `Secret`:

1. **API-watched TLS terminators** (Ingress controllers and Gateway API controllers like NGINX Ingress, Envoy Gateway, or Traefik) watch the Kubernetes `Secret` via the API server and push updates into their proxy configuration.
2. **Volume-mounted workloads** (pods terminating TLS or mTLS directly) rely on `kubelet` projecting the `Secret` onto the container filesystem and the application reloading the new files from disk.

If a stale certificate is still on the wire, guessing and deleting the `Certificate` or `Secret` rarely helps (and can trigger ACME rate limits or drop a working fallback). Instead, compare the exact X.509 certificate SHA-256 fingerprint across all four checkpoints first.

## Step 1: Isolate the Failing Layer in 60 Seconds

Do not compare only `NotAfter` timestamps. Two different certificates can share similar dates, and an Ingress fallback certificate can have a valid future date while failing trust validation. Always compare the **SHA-256 fingerprint**, **Serial**, **NotAfter**, **Issuer**, and **SANs** at each checkpoint.

### The Four Manual Inspection Commands

Run these four commands (tested with OpenSSL 3.0.13) against your affected hostname (`api.example.com`), namespace (`prod`), pod (`api-7d9f4-x2k8m`), and `Secret` (`api-tls`):

```bash
# Checkpoint 1: External wire (what real clients receive through DNS / CDN / Cloud LB)
openssl s_client -servername api.example.com -connect api.example.com:443 </dev/null 2>/dev/null \
  | openssl x509 -noout -fingerprint -sha256 -serial -dates -subject -issuer -ext subjectAltName

# Checkpoint 2: In-cluster wire (bypass external LB/CDN via port-forward to Ingress, Gateway, or Service)
# Terminal A: kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8443:443
# (Or port-forward directly to the TLS-terminating Pod/Service if Pods terminate TLS)
openssl s_client -servername api.example.com -connect 127.0.0.1:8443 </dev/null 2>/dev/null \
  | openssl x509 -noout -fingerprint -sha256 -serial -dates -subject -issuer -ext subjectAltName

# Checkpoint 3: Mounted file inside the Pod (only when a Pod mounts the Secret directly)
kubectl exec -n prod api-7d9f4-x2k8m -- cat /etc/tls/tls.crt \
  | openssl x509 -noout -fingerprint -sha256 -serial -dates -subject -issuer -ext subjectAltName

# Checkpoint 4: Kubernetes Secret (cert-manager output)
kubectl get secret -n prod api-tls -o jsonpath='{.data.tls\.crt}' \
  | base64 -d \
  | openssl x509 -noout -fingerprint -sha256 -serial -dates -subject -issuer -ext subjectAltName
```

Always pass `-servername <host>` to `openssl s_client`. Without SNI, Ingress and Gateway controllers cannot match the virtual host and will return their default fallback certificate, sending you down the wrong path.

### 4-Point Fingerprint Comparison Matrix

Match the fingerprints from those four checkpoints against this table to pinpoint the failing layer immediately:

| Checkpoint 1: External Wire | Checkpoint 2: In-Cluster Wire | Checkpoint 3: Mounted File | Checkpoint 4: K8s Secret | Culprit Layer | Root Cause & First Action |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Expired | Expired | Expired (or N/A) | **Expired** | **cert-manager** | Renewal never completed. Inspect `Certificate`, `CertificateRequest`, `Order`, and `Challenge` events. |
| **Old / Different** | Fresh | Fresh (or N/A) | Fresh | **Layer 1: Edge / CDN / Cloud LB** | External proxy or cloud LB terminates TLS with its own stale cert (ACM, Cloudflare, GCP LB, F5). |
| **Old / Fake** | **Old / Fake** | N/A (Ingress terminates) | Fresh | **Layer 2: Ingress / Gateway** | Wrong `secretName` or namespace, missing `ReferenceGrant` or RBAC, SNI mismatch, or cert/key parse error keeping old cert cached. |
| **Old** | **Old** | **Old** | Fresh | **Layer 3: `subPath` / `kubelet` Sync** | Container mounted `subPath: tls.crt` (frozen inode) or `kubelet` sync loop (up to ~60s) has not projected the update yet. |
| **Old** | **Old** | **Fresh** | Fresh | **Layer 4: Process Memory Cache** | `kubelet` updated disk, but app loaded TLS once at boot or its `fsnotify` watcher died after a previous symlink swap. |
| **Fresh** | **Fresh** | **Fresh** | Fresh | **Layer 5: Session / Client Cache** | New handshakes get the fresh cert; failing client is reusing a pre-rotation HTTP/2 or gRPC connection, or has local cache/clock skew. |

### Diagnostic Decision Tree

```mermaid
flowchart TD
    Start["Client reports expired TLS cert"] --> Q4{"Is Checkpoint 4 Secret valid and fresh?"}
    Q4 -- "No" --> FixCM["Debug cert-manager Certificate, CertificateRequest, Order, Challenge"]
    Q4 -- "Yes" --> Q2{"Does Checkpoint 2 In-Cluster Wire match Secret?"}
    Q2 -- "Yes" --> Q1{"Does Checkpoint 1 External Wire match Secret?"}
    Q1 -- "No" --> FixL1["Layer 1: External CDN, WAF, or Cloud LB terminates TLS"]
    Q1 -- "Yes" --> FixL5["Layer 5: Long-lived HTTP/2 or gRPC session, TLS session cache, or client clock"]
    Q2 -- "No" --> QPod{"Does a Pod mount this Secret directly?"}
    QPod -- "No" --> FixL2["Layer 2: Ingress or Gateway controller config, RBAC, SNI, or key mismatch"]
    QPod -- "Yes" --> Q3{"Does Checkpoint 3 Mounted File match Secret?"}
    Q3 -- "No" --> FixL3["Layer 3: volumeMounts subPath frozen inode or kubelet sync delay"]
    Q3 -- "Yes" --> FixL4["Layer 4: Process startup-only TLS cache or broken file watcher"]
```

### Automated 4-Layer Comparison Script

During an outage, typing four `openssl` pipelines and eyeballing 64-character SHA-256 hashes invites mistakes. Save the script below as `compare-cert-layers.sh`. It requires only `bash`, `openssl`, `base64`, and `kubectl`, handles OpenSSL 1.1.1 and OpenSSL 3.x output casing differences (`SHA256 Fingerprint=` vs `sha256 Fingerprint=`) by splitting on `=`, and exits `0` only when all inspected checkpoints match a valid Secret.

```bash
#!/usr/bin/env bash
set -euo pipefail

# Compare X.509 certificate metadata across up to 4 checkpoints:
#   1. External wire endpoint (CDN / Cloud LB / public DNS)
#   2. In-cluster TLS endpoint (kubectl port-forward to Ingress/Gateway/Pod)
#   3. Mounted file inside Pod (/etc/tls/tls.crt)
#   4. Kubernetes TLS Secret (cert-manager output)

HOST=""
EXTERNAL_ADDR=""
CLUSTER_ADDR=""
NAMESPACE="default"
POD=""
CONTAINER=""
CERT_PATH="/etc/tls/tls.crt"
SECRET=""

usage() {
  cat <<'EOF'
Usage: compare-cert-layers.sh --host <fqdn> --secret <name> [options]

Required:
  --host <fqdn>           SNI hostname (e.g. api.example.com)
  --secret <name>         Kubernetes TLS Secret name managed by cert-manager

Optional:
  --external <host:port>  External TLS endpoint (default: <host>:443)
  --cluster <host:port>   In-cluster TLS endpoint (e.g. 127.0.0.1:8443 via port-forward)
  -n, --namespace <ns>    Kubernetes namespace (default: default)
  --pod <name>            Pod name to inspect mounted certificate file
  --container <name>      Container name inside --pod (optional)
  --cert-path <path>      Mounted cert path inside --pod (default: /etc/tls/tls.crt)
EOF
  exit 2
}

while [[ $# -gt 0 ]]; do
  case "$1" in
    --host) [[ $# -ge 2 ]] || usage; HOST="$2"; shift 2 ;;
    --external) [[ $# -ge 2 ]] || usage; EXTERNAL_ADDR="$2"; shift 2 ;;
    --cluster) [[ $# -ge 2 ]] || usage; CLUSTER_ADDR="$2"; shift 2 ;;
    -n|--namespace) [[ $# -ge 2 ]] || usage; NAMESPACE="$2"; shift 2 ;;
    --pod) [[ $# -ge 2 ]] || usage; POD="$2"; shift 2 ;;
    --container) [[ $# -ge 2 ]] || usage; CONTAINER="$2"; shift 2 ;;
    --cert-path) [[ $# -ge 2 ]] || usage; CERT_PATH="$2"; shift 2 ;;
    --secret) [[ $# -ge 2 ]] || usage; SECRET="$2"; shift 2 ;;
    -h|--help) usage ;;
    *) echo "Unknown argument: $1" >&2; usage ;;
  esac
done

[[ -n "$HOST" && -n "$SECRET" ]] || usage
[[ -n "$EXTERNAL_ADDR" ]] || EXTERNAL_ADDR="${HOST}:443"

extract_meta() {
  local pem="$1"
  local fp serial not_before not_after subject issuer sans status
  if [[ -z "$pem" ]]; then
    echo "ERROR|||||||"
    return 0
  fi
  fp=$(printf '%s\n' "$pem" | openssl x509 -noout -fingerprint -sha256 2>/dev/null | cut -d= -f2-)
  if [[ -z "$fp" ]]; then
    echo "ERROR|||||||"
    return 0
  fi
  serial=$(printf '%s\n' "$pem" | openssl x509 -noout -serial 2>/dev/null | cut -d= -f2-)
  not_before=$(printf '%s\n' "$pem" | openssl x509 -noout -startdate 2>/dev/null | cut -d= -f2-)
  not_after=$(printf '%s\n' "$pem" | openssl x509 -noout -enddate 2>/dev/null | cut -d= -f2-)
  subject=$(printf '%s\n' "$pem" | openssl x509 -noout -subject -nameopt RFC2253 2>/dev/null | cut -d= -f2-)
  issuer=$(printf '%s\n' "$pem" | openssl x509 -noout -issuer -nameopt RFC2253 2>/dev/null | cut -d= -f2-)
  sans=$(printf '%s\n' "$pem" | openssl x509 -noout -ext subjectAltName 2>/dev/null | tail -n +2 | tr -d ' ' | paste -sd ',' -)
  if printf '%s\n' "$pem" | openssl x509 -noout -checkend 0 >/dev/null 2>&1; then
    status="VALID"
  else
    status="EXPIRED"
  fi
  printf '%s|%s|%s|%s|%s|%s|%s|%s\n' "$status" "$fp" "$serial" "$not_before" "$not_after" "$subject" "$issuer" "$sans"
}

fetch_wire_pem() {
  local addr="$1"
  local cmd=(openssl s_client -servername "$HOST" -connect "$addr")
  if command -v timeout >/dev/null 2>&1; then
    cmd=(timeout 10 "${cmd[@]}")
  fi
  "${cmd[@]}" </dev/null 2>/dev/null \
    | awk '/-----BEGIN CERTIFICATE-----/{flag=1} flag{print} /-----END CERTIFICATE-----/{exit}'
}

print_checkpoint() {
  local label="$1" meta="$2"
  IFS='|' read -r status fp serial nb na subj iss sans <<< "$meta"
  printf '\n[%s]\n' "$label"
  if [[ "$status" == "ERROR" ]]; then
    printf '  Status:      UNREACHABLE / PARSE ERROR\n'
    return
  fi
  printf '  Status:      %s\n' "$status"
  printf '  SHA-256:     %s\n' "$fp"
  printf '  Serial:      %s\n' "$serial"
  printf '  NotBefore:   %s\n' "$nb"
  printf '  NotAfter:    %s\n' "$na"
  printf '  Subject:     %s\n' "$subj"
  printf '  Issuer:      %s\n' "$iss"
  printf '  SANs:        %s\n' "${sans:-none}"
}

EXT_PEM=$(fetch_wire_pem "$EXTERNAL_ADDR" || true)
EXT_META=$(extract_meta "$EXT_PEM")
print_checkpoint "1. External Wire ($EXTERNAL_ADDR, SNI=$HOST)" "$EXT_META"

CLUSTER_META=""
if [[ -n "$CLUSTER_ADDR" ]]; then
  CLUSTER_PEM=$(fetch_wire_pem "$CLUSTER_ADDR" || true)
  CLUSTER_META=$(extract_meta "$CLUSTER_PEM")
  print_checkpoint "2. In-Cluster Wire ($CLUSTER_ADDR, SNI=$HOST)" "$CLUSTER_META"
fi

POD_META=""
if [[ -n "$POD" ]]; then
  exec_args=(-n "$NAMESPACE" "$POD")
  [[ -n "$CONTAINER" ]] && exec_args+=(-c "$CONTAINER")
  POD_PEM=$(kubectl exec "${exec_args[@]}" -- cat "$CERT_PATH" 2>/dev/null || true)
  POD_META=$(extract_meta "$POD_PEM")
  print_checkpoint "3. Pod Mounted File ($NAMESPACE/$POD:$CERT_PATH)" "$POD_META"
fi

SECRET_PEM=$(kubectl get secret "$SECRET" -n "$NAMESPACE" -o jsonpath='{.data.tls\.crt}' 2>/dev/null | base64 -d 2>/dev/null || true)
SECRET_META=$(extract_meta "$SECRET_PEM")
print_checkpoint "4. Kubernetes Secret ($NAMESPACE/$SECRET)" "$SECRET_META"

IFS='|' read -r EXT_ST EXT_FP _ <<< "$EXT_META"
IFS='|' read -r SEC_ST SEC_FP _ <<< "$SECRET_META"
CLU_ST=""; CLU_FP=""
[[ -n "$CLUSTER_META" ]] && IFS='|' read -r CLU_ST CLU_FP _ <<< "$CLUSTER_META"
POD_ST=""; POD_FP=""
[[ -n "$POD_META" ]] && IFS='|' read -r POD_ST POD_FP _ <<< "$POD_META"

echo ""
echo "=== DIAGNOSIS ==="
if [[ "$SEC_ST" == "ERROR" ]]; then
  echo "FAIL: Could not read or parse Secret $NAMESPACE/$SECRET."
  exit 1
fi
if [[ "$SEC_ST" == "EXPIRED" ]]; then
  echo "CERT-MANAGER ISSUE: Secret $NAMESPACE/$SECRET itself contains an expired certificate. Check Certificate, CertificateRequest, Order, and Challenge status."
  exit 1
fi
if [[ "$EXT_ST" == "ERROR" ]]; then
  echo "FAIL: Could not fetch TLS certificate from external endpoint $EXTERNAL_ADDR."
  exit 1
fi
if [[ "$CLU_ST" == "ERROR" ]]; then
  echo "FAIL: Could not fetch TLS certificate from in-cluster endpoint $CLUSTER_ADDR. Verify kubectl port-forward is running."
  exit 1
fi
if [[ "$POD_ST" == "ERROR" ]]; then
  echo "FAIL: Could not read or parse $CERT_PATH in Pod $NAMESPACE/$POD. Verify Pod/container name, file path, and exec permissions."
  exit 1
fi

if [[ -n "$CLUSTER_META" && "$EXT_FP" != "$CLU_FP" && "$CLU_FP" == "$SEC_FP" ]]; then
  echo "LAYER 1 (External Edge / CDN / Cloud LB): In-cluster TLS already serves the renewed Secret, but external endpoint $EXTERNAL_ADDR serves a different certificate."
  exit 1
fi

if [[ -n "$POD_META" ]]; then
  if [[ "$POD_FP" != "$SEC_FP" ]]; then
    echo "LAYER 3 (Pod Volume Mount / subPath / kubelet Sync): Secret is fresh, but mounted file $CERT_PATH in $POD still has a different certificate. Check for volumeMounts[].subPath or kubelet sync lag."
    exit 1
  fi
  if [[ -n "$CLU_FP" && "$CLU_FP" != "$SEC_FP" ]]; then
    echo "LAYER 4 (Process Startup-Only TLS Cache): kubelet updated $CERT_PATH on disk, but the running workload still serves the old certificate from memory. Enable hot-reload or trigger a rolling restart."
    exit 1
  fi
  if [[ -z "$CLU_FP" && "$EXT_FP" != "$SEC_FP" ]]; then
    echo "LAYER 4 (or Layer 1): kubelet updated $CERT_PATH on disk, but $EXTERNAL_ADDR still serves an old certificate. Re-run with --cluster to distinguish Pod memory cache (Layer 4) from an external edge proxy (Layer 1)."
    exit 1
  fi
fi

if [[ -n "$CLUSTER_META" && "$CLU_FP" != "$SEC_FP" ]]; then
  echo "LAYER 2 (Ingress / Gateway Controller): Secret is fresh, but in-cluster TLS terminator $CLUSTER_ADDR serves a different certificate. Check Ingress/Gateway secretName, namespace, RBAC, SNI host match, or controller logs for cert/key errors."
  exit 1
fi

if [[ "$EXT_FP" != "$SEC_FP" ]]; then
  echo "MISMATCH (External != Secret): Re-run with --cluster (and --pod if Pod terminates TLS) to isolate Layer 1 vs Layer 2 vs Layer 3/4."
  exit 1
fi

echo "OK: All checked layers serve the same valid certificate (SHA-256: $SEC_FP). If one client still fails, check Layer 5 (long-lived HTTP/2 or gRPC connection, TLS session resumption, or client cache)."
exit 0
```

Here is live output from running `compare-cert-layers.sh` against a local test fixture with a real expired certificate (`serial=1001`) served on the wire while the Pod's mounted file and Kubernetes `Secret` already contain the renewed certificate (`serial=1002`):

```text
[1. External Wire (127.0.0.1:18443, SNI=api.example.com)]
  Status:      EXPIRED
  SHA-256:     61:DA:92:FB:76:5C:EA:35:59:48:C7:60:84:EF:21:CD:01:8D:68:56:DD:73:10:FE:79:55:B7:DD:2B:1E:CD:02
  Serial:      1001
  NotBefore:   Sep  1 00:00:00 2026 GMT
  NotAfter:    Nov 30 00:00:00 2026 GMT
  Subject:     CN=api.example.com
  Issuer:      CN=Demo Internal CA
  SANs:        DNS:api.example.com

[2. In-Cluster Wire (127.0.0.1:18443, SNI=api.example.com)]
  Status:      EXPIRED
  SHA-256:     61:DA:92:FB:76:5C:EA:35:59:48:C7:60:84:EF:21:CD:01:8D:68:56:DD:73:10:FE:79:55:B7:DD:2B:1E:CD:02
  Serial:      1001
  NotBefore:   Sep  1 00:00:00 2026 GMT
  NotAfter:    Nov 30 00:00:00 2026 GMT
  Subject:     CN=api.example.com
  Issuer:      CN=Demo Internal CA
  SANs:        DNS:api.example.com

[3. Pod Mounted File (prod/api-7d9f4-x2k8m:/etc/tls/tls.crt)]
  Status:      VALID
  SHA-256:     11:C7:C7:02:83:76:1D:0A:C9:6B:E8:9B:2D:28:29:F7:FF:5B:AC:16:00:22:7B:15:05:F4:13:08:CE:78:1E:F8
  Serial:      1002
  NotBefore:   Dec  4 00:00:00 2026 GMT
  NotAfter:    Mar  4 00:00:00 2027 GMT
  Subject:     CN=api.example.com
  Issuer:      CN=Demo Internal CA
  SANs:        DNS:api.example.com

[4. Kubernetes Secret (prod/api-tls)]
  Status:      VALID
  SHA-256:     11:C7:C7:02:83:76:1D:0A:C9:6B:E8:9B:2D:28:29:F7:FF:5B:AC:16:00:22:7B:15:05:F4:13:08:CE:78:1E:F8
  Serial:      1002
  NotBefore:   Dec  4 00:00:00 2026 GMT
  NotAfter:    Mar  4 00:00:00 2027 GMT
  Subject:     CN=api.example.com
  Issuer:      CN=Demo Internal CA
  SANs:        DNS:api.example.com

=== DIAGNOSIS ===
LAYER 4 (Process Startup-Only TLS Cache): kubelet updated /etc/tls/tls.crt on disk, but the running workload still serves the old certificate from memory. Enable hot-reload or trigger a rolling restart.
```

Once the script tells you which layer is stuck, jump straight to that section below.

## Layer 1: External Edge, CDN, or Cloud Load Balancer Termination

**Fingerprint signature:** Checkpoint 2 (in-cluster wire) matches Checkpoint 4 (Secret), but Checkpoint 1 (external wire) returns an expired certificate, often signed by a completely different Issuer.

### Why It Happens

In many Kubernetes clusters, external TLS never reaches the Ingress or Gateway controller. Traffic terminates first at Cloudflare (orange-cloud proxy), AWS ALB or TLS-terminating NLB (using AWS Certificate Manager or an imported IAM certificate), GCP Cloud Load Balancing, Azure Application Gateway, or an on-prem F5 / HAProxy appliance. `cert-manager` dutifully renews a `Secret` inside the cluster, while external users keep hitting an expired manually uploaded certificate at the edge.

### Verify and Fix

Check where DNS points and compare the external Issuer against your Kubernetes `Secret`:

```bash
# Check DNS target (CDN or Cloud LB CNAME / IP)
dig +short api.example.com

# Check if a LoadBalancer Service is terminating TLS via cloud annotations
kubectl get svc -A -o jsonpath='{range .items[?(@.spec.type=="LoadBalancer")]}{.metadata.namespace}{"/"}{.metadata.name}{"\t"}{.metadata.annotations}{"\n"}{end}'
```

Choose one clear TLS ownership model:

1. **Terminate TLS at the edge:** Let ACM, Cloudflare Universal SSL, or GCP Google-managed certificates own the public certificate, and remove the unused public `cert-manager` `Certificate` (or use `cert-manager` strictly for origin-to-LB mTLS/HTTPS).
2. **Terminate TLS in Kubernetes:** Configure the external load balancer for Layer 4 TCP / TLS passthrough (for example, an AWS NLB with a TCP:443 listener forwarding to the Gateway/Ingress controller) so external clients negotiate TLS directly with the cluster's `cert-manager`-backed certificate.

## Layer 2: Ingress or Gateway Controller Cache, Mismatch, or Default Fallback

**Fingerprint signature:** Checkpoint 1 and Checkpoint 2 both serve an expired certificate or a self-signed fallback certificate, while Checkpoint 4 (`Secret`) holds a fresh certificate, and TLS terminates at the Ingress or Gateway controller.

### Why It Happens (Verified in Controller Source Code)

Three subtle failure modes cause controllers to serve stale or fallback certificates even when `kubectl get secret` looks healthy:

1. **Silent stale cache on parse or cert/key mismatch (`ingress-nginx`):** Note that `ingress-nginx` reached [retirement after March 2026](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/), though many clusters still run existing deployments (such as `controller-v1.15.1`). In `internal/ingress/controller/store/backend_ssl.go`, `k8sStore.syncSecret()` parses the updated `Secret` via `getPemCertificate()`. If parsing fails (for example, mismatched `tls.crt` and `tls.key`, truncated PEM, or an invalid `ca.crt` key in the same `Secret`), `syncSecret()` logs `Error obtaining X.509 certificate` and **returns early without touching `s.sslStore`**. Because the previous certificate remains in `s.sslStore`, NGINX silently keeps serving the old, now-expired certificate.
2. **Silent fallback to the default or fake certificate:** In `ingress-nginx` `internal/ingress/controller/controller.go` (`getServers`), if `spec.tls[].secretName` is empty, does not exist in the Ingress's namespace, cannot be read due to RBAC, or does not contain a matching SAN/CN for the requested hostname, the controller logs a warning and falls back to `getDefaultSSLCertificate()` (your `--default-ssl-certificate` or the built-in self-signed `Kubernetes Ingress Controller Fake Certificate`).
3. **Gateway API and Traefik permission or cross-namespace gaps:** Modern Gateway API controllers like [Envoy Gateway](https://gateway.envoyproxy.io/docs/tasks/security/tls-cert-manager/) (`v1.10.0`) watch referenced `kubernetes.io/tls` Secrets and push updates to Envoy via xDS `SdsSecretConfig`, while [Traefik](https://doc.traefik.io/traefik/reference/routing-configuration/http/tls/tls-certificates/) (`v3.8.0`) watches Secrets dynamically (with a default `2s` `providers.providersThrottleDuration`; the per-provider Kubernetes `throttleDuration` defaults to `0s`). Updates silently fail if a `Gateway` in namespace `gateway-system` references a `Secret` in namespace `prod` without a `ReferenceGrant`, if controller RBAC lacks `get`/`list`/`watch` on `secrets`, or if a Traefik `TLSStore` lives outside watched namespaces.

Also watch out for an important `cert-manager` behavior change: starting in `cert-manager >= v1.18.0` (verified in `v1.21.3` `pkg/apis/certmanager/v1/types_certificate.go`), `spec.privateKey.rotationPolicy` defaults to `Always` instead of `Never`. Every renewal now rotates both `tls.crt` and `tls.key`. Any custom script or external syncer that updates only `tls.crt` will immediately break key matching and trigger controller rejection.

### Verify and Fix

Verify that `tls.crt` and `tls.key` inside the `Secret` belong to the exact same key pair. Use SubjectPublicKeyInfo (SPKI) hashing instead of `openssl rsa -modulus`, because SPKI works universally for RSA, ECDSA, and Ed25519 keys:

```bash
# Universal cert/key match check (works for RSA, ECDSA, and Ed25519)
CRT_SPKI=$(kubectl get secret -n prod api-tls -o jsonpath='{.data.tls\.crt}' \
  | base64 -d | openssl x509 -pubkey -noout | openssl pkey -pubin -outform DER | openssl dgst -sha256 | awk '{print $NF}')
KEY_SPKI=$(kubectl get secret -n prod api-tls -o jsonpath='{.data.tls\.key}' \
  | base64 -d | openssl pkey -pubout -outform DER | openssl dgst -sha256 | awk '{print $NF}')

echo "cert SPKI: $CRT_SPKI"
echo "key  SPKI: $KEY_SPKI"
[[ "$CRT_SPKI" == "$KEY_SPKI" ]] && echo "MATCH" || echo "MISMATCH"
```

Then inspect controller logs, `Ingress` or `Gateway` references, and RBAC:

```bash
# Check Ingress TLS block and secretName
kubectl get ingress -n prod -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.tls}{"\n"}{end}'

# Check Gateway listeners and status conditions (Gateway API)
kubectl describe gateway -n gateway-system prod-gateway

# Check controller logs for Secret sync or validation failures
kubectl logs -n ingress-nginx -l app.kubernetes.io/name=ingress-nginx --tail=100 \
  | grep -iE 'Error obtaining X\.509|Using default certificate|expired|secret'

# Verify controller ServiceAccount can watch Secrets in the target namespace
kubectl auth can-i watch secrets -n prod \
  --as=system:serviceaccount:envoy-gateway-system:envoy-gateway
```

If you are using Gateway API across namespaces, add a `ReferenceGrant` in the `Secret`'s namespace (`prod`) allowing the `Gateway` in `gateway-system` to read `Secret/api-tls`:

```yaml
apiVersion: gateway.networking.k8s.io/v1beta1
kind: ReferenceGrant
metadata:
  name: allow-gateway-read-api-tls
  namespace: prod
spec:
  from:
    - group: gateway.networking.k8s.io
      kind: Gateway
      namespace: gateway-system
  to:
    - group: ""
      kind: Secret
      name: api-tls
```

For application-level protection against partial or mismatched cert/key updates during reload, see [How to Reject Mismatched Certificate and Private-Key Updates During a TLS Reload](https://oneuptime.com/blog/post/2026-11-30-how-to-reject-mismatched-certificate-and-private-key-updates-during-a-tls-reload/view).

## Layer 3: `volumeMounts[].subPath` Frozen Bind Mounts

**Fingerprint signature:** Checkpoint 4 (`Secret`) is fresh, but Checkpoint 3 (mounted file inside the Pod) still contains the expired certificate long after `kubelet`'s sync window has passed.

### Why It Happens (How `kubelet` `AtomicWriter` Actually Works)

In Kubernetes `v1.37.3` (`pkg/volume/util/atomic_writer.go`), `kubelet` projects a `Secret` volume using an atomic symlink swap rather than editing files in place:

1. `kubelet` writes every key in the `Secret` into a hidden timestamped directory (for example, `..2026_12_04_18_05_00.22222222/tls.crt` and `tls.key`).
2. It creates a temporary symlink `..data_tmp -> ..2026_12_04_18_05_00.22222222`.
3. On Linux, it atomically runs `os.Rename("..data_tmp", "..data")`, swapping the `..data` symlink in one syscall.
4. User-visible paths like `/etc/tls/tls.crt` are symlinks pointing to `..data/tls.crt`, so they flip atomically to the new timestamped directory.
5. `kubelet` deletes the old timestamped directory.

When you mount a single key with `volumeMounts[].subPath: tls.crt`, Linux resolves that path at container startup and creates a **file bind-mount pointing directly to the old inode** inside the initial timestamped directory. As explicitly documented in [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/) (see also [Kubernetes Volumes: Using subPath](https://kubernetes.io/docs/concepts/storage/volumes/)), **a container using a `Secret` as a `subPath` volume mount does not receive automated `Secret` updates**. When `kubelet` atomically swaps `..data` and unlinks the old directory, the container's bind-mount stays pinned to the deleted old inode until the Pod is recreated.

```mermaid
flowchart TD
    subgraph DirMount["Directory Mount: mountPath /etc/tls (Updates Automatically)"]
        D1["/etc/tls/tls.crt symlink"] --> D2["/etc/tls/..data symlink"]
        D2 -- "Atomic os.Rename swap" --> D3["..2026_12_04_18_05_00/tls.crt (New Inode, Valid Cert)"]
        D2 -. "Previously pointed to (unlinked)" .-> D4["..2026_12_04_18_00_00/tls.crt (Removed)"]
    end

    subgraph SubPathMount["subPath Mount: subPath tls.crt (Frozen Forever)"]
        S1["/etc/nginx/tls.crt bind-mount"] -- "Pinned at container start" --> S2["Unlinked Old Inode (Expired Cert)"]
    end
```

### Verify and Fix

Inspect the Pod's `volumeMounts` and check whether `/etc/tls` contains Kubernetes's `..data` symlink:

```bash
# 1. Check for any non-empty subPath on TLS mounts
kubectl get pod -n prod api-7d9f4-x2k8m \
  -o jsonpath='{range .spec.containers[*].volumeMounts[*]}{.name}{"\t"}{.mountPath}{"\t"}{"subPath="}{.subPath}{"\n"}{end}'

# 2. Check symlinks inside the container
kubectl exec -n prod api-7d9f4-x2k8m -- ls -la /etc/tls
```

A healthy directory mount looks like this:

```text
lrwxrwxrwx 1 root root 31 Dec  4 18:05 ..data -> ..2026_12_04_18_05_00.22222222
lrwxrwxrwx 1 root root 14 Dec  4 18:00 tls.crt -> ..data/tls.crt
lrwxrwxrwx 1 root root 14 Dec  4 18:00 tls.key -> ..data/tls.key
```

If `ls -la` shows `-rw-r--r--` with no `..data` symlink and a timestamp matching when the Pod started weeks ago, you hit `subPath`.

**Fix:** Remove `subPath` and mount the entire `Secret` into its own read-only directory. Replace this broken `subPath` pattern:

```yaml
# Broken: subPath pins the initial inode and never receives cert-manager renewals
volumeMounts:
  - name: tls-certs
    mountPath: /etc/app/tls.crt
    subPath: tls.crt
    readOnly: true
  - name: tls-certs
    mountPath: /etc/app/tls.key
    subPath: tls.key
    readOnly: true
```

with a directory mount:

```yaml
# Fixed: directory mount receives kubelet's atomic ..data symlink updates
volumeMounts:
  - name: tls-certs
    mountPath: /etc/tls
    readOnly: true
```

Update your application's certificate paths to `/etc/tls/tls.crt` and `/etc/tls/tls.key` and roll out the Deployment.

## Layer 4: Process Startup-Only TLS Cache and the `fsnotify` Symlink Trap

**Fingerprint signature:** Checkpoint 3 (mounted file inside the Pod) already matches Checkpoint 4 (`Secret`), yet Checkpoint 2 (in-cluster wire) still serves the expired certificate.

### Why It Happens

`kubelet` updated `/etc/tls/tls.crt` on disk, but the running process read the certificate into memory once during startup and never checked disk again.

Even worse, many teams write a custom file watcher targeting `/etc/tls/tls.crt` directly, test one rotation in staging, see it succeed, and get paged 60 days later on the **second** rotation. Here is why (live-reproduced on Linux with Node.js `v26.13.1` simulating `kubelet`'s `AtomicWriter` swap twice):

```text
Swap #1 (v1 -> v2):
  fs.watch(tls.crt): [ 'change:tls.crt', 'rename:tls.crt', 'rename:tls.crt' ]
  fs.watch(dir):     [ 'rename:..data_tmp', 'rename:..data_tmp', 'rename:..data' ]
Swap #2 (v2 -> v3):
  fs.watch(tls.crt): []
  fs.watch(dir):     [ 'rename:..data_tmp', 'rename:..data_tmp', 'rename:..data' ]
```

On Linux, `inotify_add_watch` follows the `tls.crt` symlink to the resolved target inode inside the first timestamped directory (`..2026_12_04_18_00_00/tls.crt`). On Swap #1, `kubelet` deletes that old timestamped directory, firing one final event before the kernel drops the watch (`IN_IGNORED`). On Swap #2, **zero events ever arrive** unless your code watches the parent directory for `..data` (or polls periodically).

### Reload Behavior by Component

| Component | Default Behavior on Secret Update | Why It Can Stay Stale | Recommended Fix |
| :--- | :--- | :--- | :--- |
| **Ingress NGINX** (`controller-v1.15.1`) | Dynamic reload via API watch | Stale cache on cert/key parse error; default cert fallback on missing/invalid Secret | Fix Secret key match, RBAC, or migrate to Gateway API |
| **Envoy Gateway** (`v1.10.0`) | Dynamic reload via xDS `SdsSecretConfig` | Missing `ReferenceGrant` (cross-namespace) or Secret RBAC | Add `ReferenceGrant` and verify Gateway status |
| **Traefik** (`v3.8.0`) | Dynamic reload via API watch (`2s` global throttle) | Namespace filter or RBAC blocks Secret watch | Verify RBAC and `TLSStore` namespace scope |
| **Go `net/http`** (`ListenAndServeTLS`) | **Startup-only** | Reads cert/key files once at boot | Use `tls.Config.GetCertificate` + `certwatcher` |
| **Node.js `https.createServer`** | **Startup-only** | Caches `SecureContext` at boot | Watch directory for `..data` and call `server.setSecureContext()` |
| **OpenTelemetry Collector** (`configtls`) | **Startup-only** (`reload_interval` defaults to `0`) | `certReloader` only reloads when `reload_interval != 0` | Set `reload_interval: 1h` in `tls:` config |
| **NGINX container** (standalone Pod) | **Startup-only** | Workers keep initial cert in memory | Run `nginx -s reload` via sidecar or use Stakater Reloader |
| **Java / Spring Boot** (JKS / PKCS12) | **Startup-only** | `SSLContext` loads keystore once at JVM boot | Use Spring Boot SSL Bundles (`reload-on-update: true`) or Stakater Reloader |

### Fix 4A: Emergency Mitigation Right Now

If production is down right now and the mounted file is already updated (or after removing `subPath`), trigger a zero-downtime rolling restart so new Pods boot with the fresh certificate:

```bash
kubectl rollout restart deployment/api -n prod
kubectl rollout status deployment/api -n prod
```

### Fix 4B: In-Process Hot Reload (Zero Pod Restarts)

**Go servers:** Use `sigs.k8s.io/controller-runtime/pkg/certwatcher` (`v0.25.3`). In `pkg/certwatcher/certwatcher.go`, it pairs `fsnotify` with a 10-second periodic ticker (`defaultWatchInterval`) and caches parsed pairs atomically behind `GetCertificate`, so it survives repeated Kubernetes `..data` symlink swaps:

```go
package main

import (
	"context"
	"crypto/tls"
	"log"
	"net/http"
	"os/signal"
	"syscall"
	"time"

	"sigs.k8s.io/controller-runtime/pkg/certwatcher"
)

func main() {
	ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGTERM, syscall.SIGINT)
	defer stop()

	cw, err := certwatcher.New("/etc/tls/tls.crt", "/etc/tls/tls.key")
	if err != nil {
		log.Fatalf("init certwatcher: %v", err)
	}
	go func() {
		if err := cw.Start(ctx); err != nil {
			log.Printf("certwatcher stopped: %v", err)
		}
	}()

	srv := &http.Server{
		Addr:              ":8443",
		ReadHeaderTimeout: 10 * time.Second,
		TLSConfig: &tls.Config{
			MinVersion:     tls.VersionTLS12,
			GetCertificate: cw.GetCertificate,
		},
	}

	// Empty cert/key paths tell ListenAndServeTLS to call TLSConfig.GetCertificate per handshake.
	log.Fatal(srv.ListenAndServeTLS("", ""))
}
```

For deeper Go implementation details, see [Keep Certificate Watchers Working After Kubernetes Secret Symlink Changes](https://oneuptime.com/blog/post/2026-11-30-how-to-keep-certificate-file-watchers-working-after-kubernetes-secret-symlinks-change/view) and [Reload Go HTTPS Certificates with GetCertificate and a Synchronized Cache](https://oneuptime.com/blog/post/2026-11-30-how-to-reload-go-https-server-certificates-with-getcertificate-and-a-synchronized-cache/view).

**Node.js servers:** Watch the **directory** (`/etc/tls`) for `..data` rename events (plus a periodic fallback timer) and call `server.setSecureContext({ cert, key })`:

```javascript
import fs from "node:fs";
import https from "node:https";
import path from "node:path";

const tlsDir = "/etc/tls";
const certPath = path.join(tlsDir, "tls.crt");
const keyPath = path.join(tlsDir, "tls.key");

const loadPair = () => ({
  cert: fs.readFileSync(certPath),
  key: fs.readFileSync(keyPath),
});

const server = https.createServer(loadPair(), (_req, res) => {
  res.writeHead(200);
  res.end("ok\n");
});

const reload = () => {
  try {
    server.setSecureContext(loadPair());
    console.log("Reloaded TLS context from", tlsDir);
  } catch (err) {
    // Keep serving the previous valid context if a transient read error occurs.
    console.error("TLS reload failed, keeping previous context:", err.message);
  }
};

// Watch the mounted directory for kubelet's atomic ..data rename, not tls.crt directly.
fs.watch(tlsDir, (_eventType, filename) => {
  if (filename === "..data") reload();
});

// Defensive periodic reconciliation in case filesystem events are missed.
setInterval(reload, 5 * 60 * 1000).unref();

server.listen(8443);
```

**OpenTelemetry Collector:** In `open-telemetry/opentelemetry-collector` `v0.166.0` (`config/configtls/generated_config.go` and `config/configtls/configtls.go`), `reload_interval` defaults to unset (`0`), which disables reloading completely. Set it explicitly on receivers and exporters that use `cert-manager` Secrets:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
        tls:
          cert_file: /etc/tls/tls.crt
          key_file: /etc/tls/tls.key
          reload_interval: 1h
```

### Fix 4C: Automated Rolling Restarts with Stakater Reloader

For third-party binaries or legacy workloads that cannot hot-reload TLS certificates in process, deploy [Stakater Reloader](https://github.com/stakater/Reloader) (`v1.4.25`, Helm chart `chart-v2.2.21`). When `cert-manager` updates a `Secret`, Reloader patches the workload's Pod template so Kubernetes performs a clean rolling restart.

Add one of the official Reloader annotations to your `Deployment`, `StatefulSet`, or `DaemonSet`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: prod
  annotations:
    # Reload only when the specific cert-manager TLS Secret changes:
    secret.reloader.stakater.com/reload: "api-tls"
    # Or use reloader.stakater.com/auto: "true" to watch all referenced Secrets/ConfigMaps
spec:
  replicas: 3
  # ...
```

If you manage workloads with GitOps tools like Argo CD or Flux and want Reloader to trigger rollouts via a pod template annotation (`reloader.stakater.com/last-reloaded-from`) instead of injecting an environment variable, start the Reloader controller with `--reload-strategy=annotations` (default `env-vars`). Note that the `reloader.stakater.com/rollout-strategy` annotation applies only to Argo Rollouts and is ignored on standard Kubernetes `Deployments`, `StatefulSets`, and `DaemonSets`.

### Fix Strategy Trade-Off Matrix

| Strategy | Zero Pod Restarts | Works with Third-Party Binaries | Works with `subPath` | Best Fit |
| :--- | :--- | :--- | :--- | :--- |
| **Directory mount + In-process hot reload** | Yes | Only if supported (Go, Node, OTel, Spring Boot) | No | Custom services and high-connection APIs |
| **Stakater Reloader** (`secret.reloader.stakater.com/reload`) | No (rolling restart) | Yes | Yes (recreates Pods) | Legacy apps, JKS/PKCS12 keystores, third-party containers |
| **Terminate TLS at Gateway API / Envoy SDS** | Yes | Yes (backends stay plain HTTP or mesh mTLS) | N/A | Public HTTPS endpoints replacing legacy Ingress |
| **Sidecar reloader** (e.g., `nginx -s reload`) | Yes | Yes (for SIGHUP-capable proxies) | No | Standalone NGINX / HAProxy Pods |

## Layer 5: `kubelet` Propagation Lag and Long-Lived TLS Connections

**Fingerprint signature:** All four checkpoints already match the renewed `Secret`, or the expired certificate only appeared briefly right after renewal, or *only one* long-running client still complains while `openssl s_client` shows the fresh cert.

### Why It Happens

1. **`kubelet` sync delay:** In Kubernetes `v1.37.3` (`pkg/kubelet/apis/config/v1beta1/defaults.go` and `pkg/kubelet/secret/secret_manager.go`), `kubelet`'s `syncFrequency` defaults to **`1m`**. While `configMapAndSecretChangeDetectionStrategy` defaults to `Watch`, clusters overridden to `Cache` add another `defaultTTL` of `1m`. Expect up to 60 seconds (or 120 seconds under `Cache`) between `cert-manager` writing the `Secret` and `kubelet` swapping `..data` on every node.
2. **Existing HTTP/2, gRPC, or Keep-Alive connections do not re-handshake:** TLS negotiates the server certificate once when the TCP connection opens. Even when a server hot-reloads its TLS context cleanly (verified live in Node.js with `server.setSecureContext()`), an already-established socket continues reporting the original certificate (`serial=1001`) while brand-new connections immediately receive the renewed certificate (`serial=1002`). Long-lived gRPC channels or pooled reverse-proxy connections will only pick up the new certificate when they reconnect (for example, by configuring gRPC server `max_connection_age` or draining connections).
3. **Client-side pooling or clock skew:** Browsers keep HTTP/2 connections open across tabs, and an inaccurate local clock on a client laptop can reject a valid renewed certificate whose `NotBefore` is a few minutes ahead. Always validate with a fresh `openssl s_client` connection from a time-synced host.

## Closing the Observability Blind Spot

The reason this failure mode catches mature SRE teams off guard is a structural blind spot in `cert-manager`'s built-in Prometheus metrics.

In `cert-manager` `v1.21.3`:

- `pkg/controller/certificates/readiness/readiness_controller.go` decodes `Secret.Data["tls.crt"]` from the Kubernetes API and writes `NotAfter` onto `Certificate.status.notAfter`.
- `internal/collectors/certificate_collector.go` iterates the Kubernetes `CertificateLister` and exports `certmanager_certificate_expiration_timestamp_seconds` directly from `cert.Status.NotAfter.Unix()`.

`cert-manager` never opens a TLS socket to your Ingress, Gateway, Cloud LB, or Pods. The second `cert-manager` renews the `Secret`, `certmanager_certificate_expiration_timestamp_seconds` jumps 90 days into the future and your control-plane alerts stay completely green, even if every customer is hitting an expired certificate on Layer 1, 2, 3, or 4.

```mermaid
flowchart LR
    subgraph ControlPlane["Control Plane Check (cert-manager :9402/metrics)"]
        CM["cert-manager"] --> Secret["Kubernetes Secret"]
        CM --> PromCM["certmanager_certificate_expiration_timestamp_seconds"]
    end

    subgraph DataPlane["Data Plane Wire Check (What Clients Actually See)"]
        Edge["External LB / Ingress / Pod"] --> OU["OneUptime SSL Certificate Monitor"]
        Edge --> BB["Prometheus blackbox_exporter"]
        BB --> PromWire["probe_ssl_earliest_cert_expiry"]
    end

    PromCM --> Diff["Secret vs Wire Drift Alert"]
    PromWire --> Diff
    OU --> Incident["On-Call Alert 14+ Days Before Expiry"]
    Diff --> Incident
```

### TLS Monitoring Coverage Matrix

| Signal | What It Inspects | Catches `cert-manager` Renewal Failure? | Catches Stale Edge / Ingress / `subPath` / Memory Cache? | Catches Chain, Hostname & OCSP/CRL Revocation? |
| :--- | :--- | :--- | :--- | :--- |
| **`cert-manager` Prometheus metrics** (`:9402/metrics`) | `Certificate.status.notAfter` in K8s API | Yes | **No** | No |
| **Kubernetes HTTPS `livenessProbe`** | Local Pod HTTP 200 (skips TLS verify) | No | **No** | No |
| **Prometheus `blackbox_exporter`** (`v0.29.1`) | Live TLS handshake (`probe_ssl_earliest_cert_expiry`) | Indirectly (at expiry threshold) | **Yes** | Chain & expiry (opt-in CRL via `check_revoked`; no OCSP) |
| **OneUptime SSL Certificate Monitor** | Browser-equivalent external or private-probe TLS check | Indirectly (at expiry threshold) | **Yes** | **Yes** (expiry, chain, SAN, self-signed, OCSP & CRL revocation) |

Note why Kubernetes HTTPS probes are not a safety net either: `kubelet` skips certificate verification on HTTPS probes, as covered in [How to Monitor Certificate Expiry When an HTTPS Liveness Probe Still Passes](https://oneuptime.com/blog/post/2026-12-01-how-to-monitor-certificate-expiry-when-an-https-liveness-probe-still-passes/view).

### Pair External Wire Checks with a Secret-vs-Wire Drift Alert

1. **Add an external wire monitor with [OneUptime SSL Certificate Monitor](https://oneuptime.com/docs/en/monitor/ssl-certificate-monitor):** Point it at every public HTTPS hostname (and deploy a private probe for internal cluster endpoints). Out of the box, OneUptime performs a browser-equivalent TLS handshake on port `443` (or a custom port), checks certificate chain trust, hostname SANs, and OCSP/CRL revocation, alerts by default when expiry is **14 days or less** away, and declares an offline incident immediately if an invalid, self-signed, revoked, or expired certificate appears on the wire. See [Monitor SSL Certificate with OneUptime](https://oneuptime.com/blog/post/2025-09-23-ssl-certificate-monitoring-with-oneuptime/view) for a complete walkthrough.
2. **Add a Prometheus Secret-vs-Wire drift alert** (if you also run Prometheus + `blackbox_exporter` `v0.29.1`): instead of waiting until 14 days before expiry, alert the same day `cert-manager` renews a `Secret` if the wire certificate stops advancing with it:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: tls-secret-vs-wire-drift
  namespace: monitoring
spec:
  groups:
    - name: tls-propagation
      rules:
        - alert: TlsServedCertificateLagsBehindSecret
          expr: |
            (
              max by (instance) (
                label_replace(
                  certmanager_certificate_expiration_timestamp_seconds{namespace="prod", name="api-tls"},
                  "instance", "https://api.example.com", "", ""
                )
              )
              -
              min by (instance) (
                probe_ssl_earliest_cert_expiry{instance="https://api.example.com"}
              )
            ) > 86400
          for: 30m
          labels:
            severity: warning
          annotations:
            summary: "Served TLS cert on {{ $labels.instance }} did not pick up cert-manager Secret renewal"
            description: "The Kubernetes Secret expires more than 24h later than the live certificate on the wire. Check Layer 1 (Edge LB), Layer 2 (Ingress/Gateway), Layer 3 (subPath mount), or Layer 4 (process reload)."

        - alert: TlsWireCertificateExpiringSoon
          expr: (probe_ssl_earliest_cert_expiry - time()) < 14 * 86400
          for: 15m
          labels:
            severity: critical
          annotations:
            summary: "Live TLS certificate on {{ $labels.instance }} expires in under 14 days"
```

Because `cert-manager` renews certificates by default at two-thirds of their lifetime (30 days before expiry on a 90-day Let's Encrypt certificate), a Secret-vs-Wire drift alert pages you **30 days early**, giving you weeks to remove a `subPath` mount or fix a broken reload handler during business hours instead of during an outage.

## Incident Runbook Summary

1. **Run `compare-cert-layers.sh`** across External Wire (`#1`), In-Cluster Wire (`#2`), Pod Mounted File (`#3`), and Kubernetes `Secret` (`#4`).
2. **Do not blindly delete the `Certificate` or `Secret`** if Checkpoint `#4` already shows a valid, renewed certificate.
3. **If `#2 == #4` but `#1 != #4`:** Fix external CDN, WAF, or Cloud LB TLS termination (Layer 1).
4. **If `#1 == #2 != #4` (Ingress/Gateway termination):** Run the universal SPKI cert/key match check, inspect controller logs, and verify `secretName`, SANs, RBAC, and Gateway API `ReferenceGrant` (Layer 2).
5. **If `#3 != #4`:** Check `volumeMounts[].subPath` and `ls -la` for Kubernetes's `..data` symlink; convert to a directory mount (Layer 3).
6. **If `#3 == #4` but `#2 != #4`:** Run `kubectl rollout restart` to recover immediately, then enable in-process directory-level hot reload or Stakater Reloader (Layer 4).
7. **Close the monitoring gap:** Pair `cert-manager` control-plane metrics with OneUptime SSL Certificate Monitors so you always monitor the certificate real users receive on the wire.

## References

- [cert-manager Certificate Usage Documentation](https://cert-manager.io/docs/usage/certificate/)
- [cert-manager FAQ](https://cert-manager.io/docs/faq/)
- [cert-manager Prometheus Metrics](https://cert-manager.io/docs/devops-tips/prometheus-metrics/)
- [Kubernetes Secrets: Mounted Secrets Are Updated Automatically](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Kubernetes Volumes: Using subPath](https://kubernetes.io/docs/concepts/storage/volumes/)
- [Envoy Gateway: Using cert-manager for TLS Termination](https://gateway.envoyproxy.io/docs/tasks/security/tls-cert-manager/)
- [Traefik TLS Certificates Documentation](https://doc.traefik.io/traefik/reference/routing-configuration/http/tls/tls-certificates/)
- [Stakater Reloader](https://github.com/stakater/Reloader)
- [OneUptime SSL Certificate Monitor Documentation](https://oneuptime.com/docs/en/monitor/ssl-certificate-monitor)
