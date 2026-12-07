# Validate a Zarf Package Signature Inside an Air-Gapped Network

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Zarf, Air-Gapped, Kubernetes, Supply Chain Security, Cosign, Security

Description: Validate Zarf v1.1.0 package signatures and checksums offline after air-gap transfer, avoid if-possible verification gaps, and automate high-side gating.

You carry a freshly built `.tar.zst` Zarf package across optical media or a unidirectional data diode into an air-gapped enclave and run `zarf package deploy my-app.tar.zst --confirm`. The deployment succeeds, and buried at the very top of your scrollback is a single warning line you almost missed:

```text
WRN package signature not verified; continuing reason=package was signed with a key; provide --key to verify: no verification material available
```

Zarf did not validate the signature at all. Worse, if someone between your connected build pipeline and your disconnected bastion stripped the signature, flipped `build.signed: false`, modified a Kubernetes manifest or Helm chart, and recomputed `checksums.txt` and `aggregateChecksum`, the default `zarf package deploy` command logs a similar warning and deploys the tampered payload straight into your cluster.

This guide walks through how Zarf `v1.1.0` cryptographically chains signatures and checksums together, why offline verification silently skips or fails inside disconnected networks, how to enforce mandatory verification with `zarf-config.yaml` and a high-side ingestion gate script, and how to test every tampering scenario completely offline before deploying critical workloads like [OneUptime](https://oneuptime.com/docs/en/installation/air-gapped) into your cluster.

## How Zarf v1.1.0 Cryptographically Protects a Package

Before fixing high-side verification, it helps to inspect what Zarf actually signs and checks under the hood. All behavior below was verified directly against the [`zarf-dev/zarf` `v1.1.0` source tree](https://github.com/zarf-dev/zarf/releases/tag/v1.1.0) and tested live with the official `zarf v1.1.0` binary.

A Zarf package archive (`zarf-package-*.tar.zst`) does not have an external detached signature wrapped around the outer `.tar.zst` bytes. Instead, Zarf builds a three-layer internal chain of trust rooted in `zarf.yaml` (implemented in [`src/pkg/packager/layout/package.go`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/pkg/packager/layout/package.go) and [`src/pkg/packager/layout/layout.go`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/pkg/packager/layout/layout.go)):

```mermaid
flowchart TD
    A["Pinned Public Key (cosign.pub) or Sigstore TrustedRoot"] --> B["Verify zarf.bundle.sig (Sigstore v0.3 Bundle)"]
    B --> C["Authenticate zarf.yaml (build.signed: true, build.aggregateChecksum)"]
    C --> D["Verify SHA-256 of checksums.txt matches aggregateChecksum"]
    D --> E["Verify SHA-256 of every listed component tar, chart, manifest, and OCI image blob"]
    D --> F["Reject missing files and reject any extra unrecorded files in the archive"]
```

Look closely at what happens inside a signed `zarf.dev/v1beta1` package created with Zarf `v1.1.0` (if the `zstd` CLI is not installed on your jump host for `tar --zstd`, Zarf itself decompresses packages in pure Go via `zarf tools archiver decompress`):

```bash
tar --zstd -tf zarf-package-oneuptime-airgap-config-arm64-1.0.0.tar.zst
```

```text
checksums.txt
components
components/otlp-config.tar
zarf.bundle.sig
zarf.yaml
```

Notice four critical implementation details in Zarf `v1.1.0`:

1. **Sigstore bundle format (`zarf.bundle.sig`) replaced legacy `zarf.yaml.sig`**: As documented in [`layout.go`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/pkg/packager/layout/layout.go), Zarf introduced the [Sigstore bundle format](https://docs.sigstore.dev/about/bundle/) (`zarf.bundle.sig`) in `v0.71.0` and stopped producing legacy `zarf.yaml.sig` files in `v0.81.0`. Zarf `v1.1.0` still verifies legacy `zarf.yaml.sig` files for backwards compatibility with older archives, logging a deprecation warning when it falls back.
2. **`zarf.bundle.sig` signs the exact bytes of `zarf.yaml`**: Inspecting `zarf.bundle.sig` shows a standard Sigstore v0.3 JSON bundle whose `messageSignature.messageDigest.digest` is the base64-encoded SHA-256 digest of `zarf.yaml`:

```json
{
  "mediaType": "application/vnd.dev.sigstore.bundle.v0.3+json",
  "verificationMaterial": {
    "publicKey": {
      "hint": "++Ow1u9mo4z5u1GWdAc8tVNXj5YUhI1xdU7al3X+IQo="
    }
  },
  "messageSignature": {
    "messageDigest": {
      "algorithm": "SHA2_256",
      "digest": "n9PoQVsTAtzHl0n/WYpG1YQFpxew9KRWXNdD7MupGMw="
    },
    "signature": "MEUCIDnC+oTAufwTxiQJSMywriDk1jcur5vJag0nm5/BBCOZAiEA4UWYFscnArhFuzbeZGAlfB3ILImFRuZwPxVxxdVnIkg="
  }
}
```

3. **Signing records provenance inside `zarf.yaml` without changing `checksums.txt`**: When you run `zarf package sign` (or `zarf package create --signing-key`), Zarf writes `build.signed: true`, adds `zarf.bundle.sig` to `build.provenanceFiles`, and adds a minimum version requirement (`v0.71.0`) to `zarf.yaml` before signing `zarf.yaml`. For `v1beta1` packages, Zarf emits a multi-document `zarf.yaml` containing both a `v1alpha1` compatibility document (`metadata.aggregateChecksum`) and the `v1beta1` document (`build.aggregateChecksum`). In both documents, `aggregateChecksum` equals the exact SHA-256 of `checksums.txt`:

```yaml
apiVersion: zarf.dev/v1beta1
kind: ZarfPackageConfig
metadata:
  name: oneuptime-airgap-config
  description: Air-gapped OneUptime OTLP configuration bundle
  version: 1.0.0
  architecture: arm64
build:
  timestamp: Mon, 07 Dec 2026 04:34:09 +0000
  architecture: arm64
  version: v1.1.0
  signed: true
  versionRequirements:
  - version: v0.71.0
    reason: This package contains a bundle format signature which requires Zarf v0.71.0 or later
  provenanceFiles:
  - checksums.txt
  - zarf.bundle.sig
  aggregateChecksum: b9dcb0aa8a2e0c533fa7ec6bca53648848f8a733bfe133932c86ddb1c9e5f3d3
components:
- name: otlp-config
  manifests:
  - name: oneuptime-otlp-config
    namespace: observability
    files:
    - manifests/oneuptime-otlp-config.yaml
```

4. **Strict extra-file rejection in `validatePackageIntegrity`**: When loading a tarball, `LoadFromDir` validates `aggregateChecksum` against `checksums.txt`, verifies the SHA-256 digest of every file listed in `checksums.txt`, excludes only `zarf.yaml`, `checksums.txt`, signature files, and declared `build.provenanceFiles` (when the package is signed), and fails if any unexpected extra file was smuggled into the archive.

## Why Offline Verification Fails or Silently Skips After Transfer

Once a signed package crosses into an air-gapped network, four subtle mechanics regularly break verification or cause it to silently fail open.

### 1. Default `--verify=if-possible` Fails Open When `--key` Is Omitted

In Zarf `v1.1.0`, commands that load packages (such as `zarf package deploy`, `zarf package mirror-resources`, `zarf package pull`, `zarf package publish`, `zarf package remove`, and `zarf package inspect` subcommands other than `digest`) use a tri-state `--verify` flag (`always`, `if-possible`, or `never`) defined in [`src/cmd/package.go`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/cmd/package.go). The default mode is `if-possible`.

Look at how `LoadFromDir` in [`src/pkg/packager/layout/package.go`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/pkg/packager/layout/package.go) handles `VerifyIfPossible`:

- If you pass `--key cosign.pub` (even with the default `--verify=if-possible`), Zarf treats verification material as an explicit expectation of a signature. If the package is unsigned, tampered, or signed by a different key, Zarf aborts.
- If you **omit** `--key` and leave `--verify` at its default `if-possible`, `VerifyPackageSignature` returns `ErrNoVerificationMaterial` for signed packages, unsigned packages, and even packages where an attacker deleted `zarf.bundle.sig` without updating `zarf.yaml`. Because `VerifyIfPossible` tolerates `ErrNoVerificationMaterial`, Zarf prints a `WRN` log and continues straight into `deploy`.
- Passing `--verify` (which sets `--verify=always`) closes that gap: even if an operator or wrapper script forgets to supply `--key` or an environment variable resolves to empty, Zarf hard-fails instead of degrading to a warning.
- Passing `--verify=never` skips `VerifyPackageSignature` altogether, even if `--key` is provided (internal `checksums.txt` integrity checks still run).

```mermaid
sequenceDiagram
    participant Op as High-Side Operator
    participant Zarf as Zarf CLI v1.1.0
    participant Pkg as Tampered Unsigned Archive
    participant K8s as Air-Gapped Kubernetes

    Note over Op,K8s: Unsafe Path - Default --verify=if-possible without --key
    Op->>Zarf: zarf package deploy pkg.tar.zst --confirm
    Zarf->>Pkg: Validate aggregateChecksum and checksums.txt (recomputed by attacker)
    Pkg-->>Zarf: Checksums match forged zarf.yaml
    Zarf->>Pkg: Check build.signed (false) and verification material (none)
    Zarf-->>Op: WRN package signature not verified - continuing
    Zarf->>K8s: Deploy unverified manifests and container images

    Note over Op,K8s: Safe Path - Enforced --key and --verify=always
    Op->>Zarf: zarf package deploy pkg.tar.zst --key cosign.pub --verify --confirm
    Zarf->>Pkg: Check build.signed (false) with --key supplied
    Pkg-->>Zarf: Unsigned package
    Zarf-->>Op: ERR verification material was provided but the package is not signed
    Note over K8s: Cluster never contacted
```

Here is the full behavior matrix verified live offline on `zarf v1.1.0`:

| Package State | `deploy` (default, no `--key`) | `deploy --key cosign.pub` | `deploy --verify` (no `--key`) | `deploy --key cosign.pub --verify` | `deploy --key wrong.pub --verify=never` | `zarf package verify --key cosign.pub` |
| --- | --- | --- | --- | --- | --- | --- |
| Valid signed (`cosign.key`) | **WARN and deploys** | **Verifies OK and deploys** | Fails (`provide --key`) | **Verifies OK and deploys** | **Skips sig check and deploys** | **PASS (exit 0)** |
| Signed with wrong key (`other.key`) | **WARN and deploys** | Fails (`invalid signature`) | Fails (`provide --key`) | Fails (`invalid signature`) | **Skips sig check and deploys** | Fails (exit 1) |
| Naive strip (`zarf.bundle.sig` deleted, `signed: true`) | **WARN and deploys** | Fails (`signature not found`) | Fails (`no verification material`) | Fails (`signature not found`) | **Skips sig check and deploys** | Fails (exit 1) |
| Full downgrade (`zarf.bundle.sig` deleted, `signed: false`, checksums recomputed) | **WARN and deploys** | Fails (`package is not signed`) | Fails (`package is not signed`) | Fails (`package is not signed`) | **Skips sig check and deploys** | Fails (exit 1) |
| Tampered payload (1 byte changed in component `.tar`) | Fails (`expected sha256`) | Fails (`expected sha256`) | Fails (`expected sha256`) | Fails (`expected sha256`) | Fails (`expected sha256`) | Fails (exit 1) |
| Extra unrecorded file injected (`evil.sh`) | Fails (`additional files`) | Fails (`additional files`) | Fails (`additional files`) | Fails (`additional files`) | Fails (`additional files`) | Fails (exit 1) |
| Tampered `zarf.yaml` (recomputed checksums, original `zarf.bundle.sig`) | **WARN and deploys** | Fails (`invalid signature`) | Fails (`provide --key`) | Fails (`invalid signature`) | **Skips sig check and deploys** | Fails (exit 1) |

One subtle detail in `zarf v1.1.0` worth noting: `zarf package verify` hard-codes `VerificationStrategy: layout.VerifyAlways` inside `src/cmd/package.go`. Even though its built-in `--help` examples still show an "unsigned package (checksums only)" snippet, running `zarf package verify` without `--key` on an unsigned archive exits non-zero with `package is not signed - verification cannot be performed`. That is actually the right fail-closed behavior for an air-gap gate.

### 2. Cloud KMS Key URIs Cannot Be Reached Offline

Teams frequently sign packages on the connected CI side with an asymmetric Cloud KMS key (`awskms://`, `gcpkms://`, `azurekms://`, or `hashivault://`) so private key material never touches a build runner. That works cleanly during build, but passing `--key awskms:///alias/zarf-release` inside an air-gapped network fails immediately because the bastion cannot reach the cloud KMS API.

The fix is straightforward: export the static SPKI PEM public key (`-----BEGIN PUBLIC KEY-----`) once on the connected side and transfer it out-of-band to the high side. Cosign verifies against the exported PEM entirely offline with zero network calls.

Also watch out for the private-key PEM format trap on the build side: if you try to sign with a raw OpenSSL PKCS#8 private key (`-----BEGIN PRIVATE KEY-----`), Zarf `v1.1.0` rejects it:

```text
ERR failed to sign package: failed to sign package: getting keypair and token: getting signer: reading key: unsupported pem type: PRIVATE KEY
```

Zarf's vendored Cosign v3 loader requires either a Cosign/Sigstore encrypted private key generated via `zarf tools gen-key` (or `cosign import-key-pair`), a Cloud KMS URI, or keyless Sigstore OIDC. For **offline verification**, however, Zarf accepts any standard PEM public key (`-----BEGIN PUBLIC KEY-----`) for ECDSA, RSA, or Ed25519 keys.

### 3. Keyless Sigstore Verification Works Offline, Unless TrustedRoot Rotates

A common misconception is that keyless Sigstore signing (`zarf package sign --keyless`) cannot be verified inside an air-gapped network. In Zarf `v1.1.0`, **keyless verification works offline by default** for packages signed with Fulcio and Rekor:

- The package's `zarf.bundle.sig` embeds the Fulcio signing certificate and the Rekor transparency-log inclusion proof (or an RFC 3161 TSA signed timestamp if signed with `--tsa-server-url --tlog-upload=false`).
- The `zarf` binary itself embeds Sigstore's public TrustedRoot JSON ([`src/pkg/signing/trustedroot.go`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/pkg/signing/trustedroot.go)), so verification needs no outbound TUF or Rekor calls.
- When you pass `--certificate-identity` (or `--certificate-identity-regexp`) and `--certificate-oidc-issuer`, Zarf automatically sets `IgnoreTlog = false` so the embedded Rekor proof is verified against the Fulcio certificate validity window.

Keyless offline verification only fails in two scenarios:

1. Your high-side `zarf` binary is older than a recent Sigstore root key rotation (or you run a private Sigstore instance). In that case, export a fresh TrustedRoot on the connected side with [`zarf tools trusted-root create --with-default-services --out trusted-root.json`](https://docs.zarf.dev/commands/zarf_tools_trusted-root_create/), transfer it out-of-band, and verify with `--trusted-root /etc/zarf/trusted-root.json`.
2. The package was signed with `--keyless --tlog-upload=false` and **without** `--tsa-server-url`. Once the roughly 10-minute Fulcio certificate expires, offline verification fails permanently. If you disable Rekor, always pair it with an RFC 3161 TSA (`--tsa-server-url`) and verify with `--insecure-ignore-tlog --use-signed-timestamps` (Zarf `v1.1.0` auto-enables signed-timestamp verification when a bundle embeds TSA data, and passing `--use-signed-timestamps` explicitly requires it).

| Signing Method (Connected Side) | What Travels Inside `zarf.bundle.sig` | Offline High-Side Material Required | Offline Verification Flags (`deploy`/`pull`/`publish`; omit `--verify` on `zarf package verify`) |
| --- | --- | --- | --- |
| Local Cosign key (`zarf tools gen-key`) | Key hint + ECDSA signature over `zarf.yaml` | Out-of-band `cosign.pub` | `--key /etc/zarf/keys/cosign.pub --verify` |
| Cloud KMS (`awskms://`, `gcpkms://`, `azurekms://`, `hashivault://`) | Key hint + KMS asymmetric signature | Exported static PEM `kms-release.pub` (transferred out-of-band) | `--key /etc/zarf/keys/kms-release.pub --verify` |
| Keyless Fulcio + Rekor (`--keyless --confirm`) | Fulcio X.509 cert + Rekor inclusion proof + signature | Embedded TrustedRoot in `zarf` binary (or out-of-band `trusted-root.json`) | `--certificate-identity-regexp ... --certificate-oidc-issuer ... --verify` |
| Keyless Fulcio + RFC 3161 TSA (`--keyless --tlog-upload=false --tsa-server-url ...`) | Fulcio X.509 cert + signed RFC 3161 timestamp + signature | Out-of-band `trusted-root.json` containing the TSA chain | `--certificate-identity ... --certificate-oidc-issuer ... --insecure-ignore-tlog --use-signed-timestamps --trusted-root ... --verify` |
| Legacy pre-`v0.81.0` (`zarf.yaml.sig`) | Raw base64 signature only (no bundle) | Out-of-band `cosign.pub` (keyless not supported) | `--key /etc/zarf/keys/cosign.pub --verify` (emits deprecation warning) |

### 4. OCI-Hosted Packages vs Local Tarballs Inside the Enclave

If your high-side workflow pushes transferred packages into an internal Harbor, Zot, or GitLab OCI registry, note two important behaviors verified in `src/cmd/package.go` and `src/pkg/zoci/pull.go`:

- **`zarf package publish pkg.tar.zst oci://registry.internal/apps --key /etc/zarf/keys/release.pub --verify`** verifies both the signature and every file checksum of the local tarball before pushing `zarf.yaml`, `checksums.txt`, `zarf.bundle.sig`, component tarballs, and image blobs as OCI layers.
- **`zarf package publish oci://staging.internal/apps/pkg:1.0.0 oci://prod.internal/apps`** performs a direct registry-to-registry copy (`PublishFromOCI` -> `zoci.CopyPackage`). It preserves the `zarf.bundle.sig` layer intact, **but does not run signature verification during the copy**. Always gate promotions with `zarf package verify`.
- **`zarf package verify oci://registry.internal/apps/pkg:1.0.0 --key /etc/zarf/keys/release.pub`** pulls only the metadata layers (`zarf.yaml`, `checksums.txt`, `zarf.bundle.sig`, `values.yaml`, `values.schema.json`) to verify the signature and `aggregateChecksum` quickly without downloading gigabytes of image layers. When you subsequently run `zarf package deploy oci://... --key /etc/zarf/keys/release.pub --verify`, Zarf verifies every pulled component and image layer against `checksums.txt` before deploying.

## Separate the Public Key from the Package Across the Air Gap

Cryptographic verification is meaningless if an attacker who can tamper with the transfer media can also swap `cosign.pub` on that same media. Never bundle `cosign.pub` or `trusted-root.json` into the same removable drive, optical disc, or data-diode drop as the Zarf package archive.

```mermaid
flowchart LR
    subgraph LowSide["Connected Build Enclave"]
        B1["Build Zarf Package (zarf package create)"] --> B2["Sign with KMS or Encrypted Cosign Key"]
        B2 --> B3["Generate Outer Archive SHA-256 Receipt"]
        K1["Export Static Public Key (release.pub)"] --> K2["Compute Out-of-Band Key Fingerprint"]
    end

    subgraph Transfer["Air-Gap Boundary"]
        T1["Data Diode or Optical Media (Package Tarball + Outer SHA-256)"]
        T2["Separate Out-of-Band Approval Channel (release.pub + Pinned SHA-256)"]
    end

    subgraph HighSide["Air-Gapped Production Enclave"]
        H1["Ingestion Gate (verify-airgap-zarf.sh)"] --> H2["Pinned zarf-config.yaml Policy (verify: always)"]
        H2 --> H3["Internal OCI Registry or zarf package deploy (OneUptime and Workloads)"]
    end

    B3 --> T1
    K2 --> T2
    T1 --> H1
    T2 --> H1
```

### Connected-Side Signing and Export Commands

On the connected build side, choose either a local encrypted Cosign keypair or a Cloud KMS asymmetric signing key. For local keys:

```bash
# Generate an encrypted Sigstore private key (cosign.key) and SPKI public key (cosign.pub)
zarf tools gen-key

# Build and sign the package in one step (or sign an existing tarball with `zarf package sign`)
zarf package create ./oneuptime-airgap-package \
  --architecture amd64 \
  --signing-key ./cosign.key \
  --signing-key-pass "$ZARF_SIGNING_KEY_PASS" \
  --output ./dist \
  --confirm
```

If you sign with AWS KMS (or GCP KMS / Azure Key Vault / HashiCorp Vault), export the static public key once for offline transfer:

```bash
# Sign an existing package using an asymmetric AWS KMS key
zarf package sign ./dist/zarf-package-oneuptime-amd64-1.0.0.tar.zst \
  --signing-key awskms:///alias/zarf-release-signing

# Export the static PEM public key for out-of-band transfer to the air-gapped enclave
cosign public-key --key awskms:///alias/zarf-release-signing > release.pub

# Record the out-of-band public key fingerprint and the outer transport SHA-256
sha256sum release.pub > release.pub.sha256
sha256sum ./dist/zarf-package-oneuptime-amd64-1.0.0.tar.zst > ./dist/zarf-package-oneuptime-amd64-1.0.0.tar.zst.sha256
```

Before sealing the transfer media, you should also confirm that your package did not miss any operator-spawned or sidecar container images; see [Verify a Zarf Package Contains Every Required Image Before the Air Gap](https://oneuptime.com/blog/post/2026-12-06-verify-zarf-package-contains-every-required-image-air-gap/view).

## Lock Down High-Side Defaults with `zarf-config.yaml`

Relying on operators to remember `--key /etc/zarf/keys/release.pub --verify` on every high-side command is fragile. Zarf `v1.1.0` supports global verification policy through `zarf-config.yaml` (loaded from `$ZARF_CONFIG`, the current working directory, or `$HOME/.zarf/zarf-config.yaml`) and matching `ZARF_*` environment variables, as defined in [`src/cmd/viper.go`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/cmd/viper.go).

Place the out-of-band public key in a root-owned read-only path on your high-side deployment host and create `/etc/zarf/zarf-config.yaml`:

```bash
sudo install -d -m 0755 /etc/zarf/keys
sudo install -m 0444 ./release.pub /etc/zarf/keys/release.pub
```

```yaml
# /etc/zarf/zarf-config.yaml
package:
  verify: always
  public_key: /etc/zarf/keys/release.pub
```

For keyless Sigstore verification on the high side, configure identity constraints and your out-of-band TrustedRoot instead:

```yaml
# /etc/zarf/zarf-config.yaml (keyless GitHub Actions example)
package:
  verify: always
  certificate_identity_regexp: "^https://github\\.com/my-org/airgap-releases/\\.github/workflows/release\\.yml@refs/tags/v"
  certificate_oidc_issuer: "https://token.actions.githubusercontent.com"
  trusted_root: /etc/zarf/keys/trusted-root.json
```

Export `ZARF_CONFIG=/etc/zarf/zarf-config.yaml` in `/etc/profile.d/zarf.sh` (or set `ZARF_PACKAGE_VERIFY=always` and `ZARF_PACKAGE_PUBLIC_KEY=/etc/zarf/keys/release.pub` directly in your automation runner):

```bash
export ZARF_CONFIG=/etc/zarf/zarf-config.yaml
```

Now even a bare `zarf package deploy` with no `--key` or `--verify` flags enforces strict signature validation automatically. Testing this live offline against our downgraded unsigned archive immediately blocks deployment before Zarf ever attempts to contact Kubernetes:

```bash
ZARF_CONFIG=/etc/zarf/zarf-config.yaml \
  zarf package deploy downgraded-unsigned.tar.zst --confirm --no-color
```

```text
2026-12-07 04:36:24 INF using config file location=/etc/zarf/zarf-config.yaml
2026-12-07 04:36:24 ERR unable to load package: signature verification failed: verification material was provided but the package is not signed
```

## Automate High-Side Package Gating with `verify-airgap-zarf.sh`

On a high-side staging bastion, run a single deterministic ingestion gate before promoting a transferred package into your internal OCI registry or deploying it to Kubernetes. The script below is portable across Linux and macOS (Bash 3.2+, auto-selecting `sha256sum` or `shasum -a 256`, with no hard dependency on the external `zstd` CLI) and performs five checks in order:

1. Verifies the SHA-256 fingerprint of the local public key file against an out-of-band pinned digest (blocking local key substitution).
2. Verifies the outer archive SHA-256 (catching optical-media bit-rot or truncated diode transfers before decompressing multi-gigabyte archives).
3. Runs `zarf package verify --key` (which enforces `VerifyAlways` and validates `zarf.bundle.sig` plus every file listed in `checksums.txt` for local archives, or metadata layers and `aggregateChecksum` for `oci://` sources).
4. Confirms the package uses a modern Sigstore bundle (`zarf.bundle.sig`) and flags deprecated `zarf.yaml.sig` packages.
5. Emits a change-control receipt containing the outer SHA-256 and Zarf's deterministic OCI manifest digest (`zarf package inspect digest`).

```bash
#!/usr/bin/env bash
set -euo pipefail

# High-side air-gapped ingestion gate for Zarf packages (Zarf v1.1.0+).
# Portable across Linux and macOS (Bash 3.2+, sha256sum or shasum, no hard zstd dependency).
# Verifies:
#   1. Out-of-band pinned SHA-256 of the trusted public key (prevents key substitution)
#   2. Optional outer archive SHA-256 checksum (detects transfer media bit-rot early)
#   3. Full cryptographic signature + internal checksums.txt via `zarf package verify`
#   4. Signature format check (Sigstore bundle zarf.bundle.sig vs legacy zarf.yaml.sig)
#   5. Auditable receipt output (outer SHA-256 + Zarf package OCI digest)

usage() {
  cat <<'EOF'
Usage:
  verify-airgap-zarf.sh --package <path.tar.zst|oci://...> \
                        --key <cosign.pub> \
                        --key-sha256 <64-hex-chars> \
                        [--archive-sha256 <64-hex-chars>] \
                        [--zarf-bin <path-to-zarf>]
EOF
}

sha256_file() {
  local target="$1"
  if command -v sha256sum >/dev/null 2>&1; then
    sha256sum "$target" | awk '{print $1}'
  elif command -v shasum >/dev/null 2>&1; then
    shasum -a 256 "$target" | awk '{print $1}'
  else
    echo "ERROR: neither sha256sum nor shasum found in PATH" >&2
    return 1
  fi
}

normalize_sha256() {
  local raw="$1"
  local label="$2"
  local normalized
  normalized="$(printf '%s' "$raw" | tr '[:upper:]' '[:lower:]')"
  if [[ ! "$normalized" =~ ^[0-9a-f]{64}$ ]]; then
    echo "ERROR: $label must be 64 hexadecimal SHA-256 characters (got: $raw)" >&2
    return 1
  fi
  printf '%s' "$normalized"
}

PACKAGE=""
PUBKEY=""
EXPECTED_KEY_SHA256=""
EXPECTED_ARCHIVE_SHA256=""
ZARF_BIN="${ZARF_BIN:-zarf}"

while [[ $# -gt 0 ]]; do
  case "$1" in
    --package)
      PACKAGE="${2:?--package requires a value}"
      shift 2
      ;;
    --key)
      PUBKEY="${2:?--key requires a value}"
      shift 2
      ;;
    --key-sha256)
      EXPECTED_KEY_SHA256="${2:?--key-sha256 requires a value}"
      shift 2
      ;;
    --archive-sha256)
      EXPECTED_ARCHIVE_SHA256="${2:?--archive-sha256 requires a value}"
      shift 2
      ;;
    --zarf-bin)
      ZARF_BIN="${2:?--zarf-bin requires a value}"
      shift 2
      ;;
    -h|--help)
      usage
      exit 0
      ;;
    *)
      echo "ERROR: unknown argument: $1" >&2
      usage >&2
      exit 2
      ;;
  esac
done

if [[ -z "$PACKAGE" || -z "$PUBKEY" || -z "$EXPECTED_KEY_SHA256" ]]; then
  echo "ERROR: --package, --key, and --key-sha256 are required." >&2
  usage >&2
  exit 2
fi

EXPECTED_KEY_SHA256="$(normalize_sha256 "$EXPECTED_KEY_SHA256" "--key-sha256")"
if [[ -n "$EXPECTED_ARCHIVE_SHA256" ]]; then
  EXPECTED_ARCHIVE_SHA256="$(normalize_sha256 "$EXPECTED_ARCHIVE_SHA256" "--archive-sha256")"
fi

if [[ ! -r "$PUBKEY" ]]; then
  echo "ERROR: public key not readable: $PUBKEY" >&2
  exit 1
fi

if ! command -v "$ZARF_BIN" >/dev/null 2>&1; then
  echo "ERROR: zarf binary not found: $ZARF_BIN" >&2
  exit 1
fi

# 1. Verify pinned SHA-256 of the out-of-band public key before trusting it.
ACTUAL_KEY_SHA256="$(sha256_file "$PUBKEY")"
if [[ "$ACTUAL_KEY_SHA256" != "$EXPECTED_KEY_SHA256" ]]; then
  echo "ERROR: public key fingerprint mismatch!" >&2
  echo "  expected: $EXPECTED_KEY_SHA256" >&2
  echo "  actual:   $ACTUAL_KEY_SHA256" >&2
  exit 1
fi
echo "[PASS] Public key SHA-256 matches pinned fingerprint: $ACTUAL_KEY_SHA256"

# 2. For local archives, validate file readability and optional outer transport SHA-256.
OUTER_SHA256="n/a (oci source)"
if [[ "$PACKAGE" != oci://* ]]; then
  if [[ ! -r "$PACKAGE" ]]; then
    echo "ERROR: package archive not readable: $PACKAGE" >&2
    exit 1
  fi
  OUTER_SHA256="$(sha256_file "$PACKAGE")"
  if [[ -n "$EXPECTED_ARCHIVE_SHA256" && "$OUTER_SHA256" != "$EXPECTED_ARCHIVE_SHA256" ]]; then
    echo "ERROR: outer archive SHA-256 mismatch (transfer corruption or substitution)!" >&2
    echo "  expected: $EXPECTED_ARCHIVE_SHA256" >&2
    echo "  actual:   $OUTER_SHA256" >&2
    exit 1
  fi
  echo "[PASS] Outer archive SHA-256: $OUTER_SHA256"
fi

# 3. Enforce strict offline signature and checksum verification with Zarf.
#    Note: `zarf package verify` enforces VerifyAlways (never falls back to if-possible).
VERIFY_OUTPUT=""
if ! VERIFY_OUTPUT="$("$ZARF_BIN" package verify "$PACKAGE" --key "$PUBKEY" --no-color 2>&1)"; then
  printf '%s\n' "$VERIFY_OUTPUT" >&2
  exit 1
fi
printf '%s\n' "$VERIFY_OUTPUT"
echo "[PASS] Zarf cryptographic signature and internal checksums verified"

# 4. Identify signature format (inspect tarball when supported; otherwise use Zarf's verification log).
ARCHIVE_LIST=""
if [[ "$PACKAGE" == *.tar.zst ]] && command -v zstd >/dev/null 2>&1; then
  ARCHIVE_LIST="$(tar --zstd -tf "$PACKAGE")"
elif [[ "$PACKAGE" == *.tar ]]; then
  ARCHIVE_LIST="$(tar -tf "$PACKAGE")"
fi

if [[ -n "$ARCHIVE_LIST" ]]; then
  if grep -Eqx '(\./)?zarf\.bundle\.sig' <<<"$ARCHIVE_LIST"; then
    SIG_FORMAT="sigstore-bundle (zarf.bundle.sig)"
  elif grep -Eqx '(\./)?zarf\.yaml\.sig' <<<"$ARCHIVE_LIST"; then
    SIG_FORMAT="legacy-cosign (zarf.yaml.sig - deprecated)"
    echo "[WARN] Package uses legacy zarf.yaml.sig; re-sign with Zarf v0.81.0+ bundle format" >&2
  else
    echo "ERROR: no signature artifact found inside archive" >&2
    exit 1
  fi
elif grep -Fq "legacy signature is being deprecated" <<<"$VERIFY_OUTPUT"; then
  SIG_FORMAT="legacy-cosign (zarf.yaml.sig - deprecated)"
  echo "[WARN] Package uses legacy zarf.yaml.sig; re-sign with Zarf v0.81.0+ bundle format" >&2
elif [[ "$PACKAGE" == oci://* ]]; then
  SIG_FORMAT="sigstore-bundle (oci-verified)"
else
  SIG_FORMAT="sigstore-bundle (zarf.bundle.sig, verified via zarf)"
fi

# 5. Compute deterministic Zarf package OCI digest for change-control records.
PKG_DIGEST="$("$ZARF_BIN" package inspect digest "$PACKAGE" --no-color 2>/dev/null | tail -n 1)"

echo ""
echo "=== AIR-GAP VERIFICATION RECEIPT ==="
echo "Timestamp (UTC):  $(date -u '+%Y-%m-%dT%H:%M:%SZ')"
echo "Zarf CLI Version: $("$ZARF_BIN" version)"
echo "Package Source:   $PACKAGE"
echo "Outer SHA-256:    $OUTER_SHA256"
echo "Zarf OCI Digest:  $PKG_DIGEST"
echo "Signature Format: $SIG_FORMAT"
echo "Public Key Pin:   $ACTUAL_KEY_SHA256"
echo "Status:           APPROVED FOR HIGH-SIDE DEPLOY"
```

### Example High-Side Verification and Deployment Flow

Once the package lands on your air-gapped jump host, run the ingestion gate first and only proceed to `zarf package publish` or `zarf package deploy` if the gate exits `0`:

```bash
./verify-airgap-zarf.sh \
  --package /mnt/transfer/zarf-package-oneuptime-airgap-config-arm64-1.0.0.tar.zst \
  --key /etc/zarf/keys/release.pub \
  --key-sha256 "7347e3bfb6fa5ddce3c1961070047a7e61be295152470990a1fa1c18e50b7d98" \
  --archive-sha256 "09c8f2781c97bbb8cd073f0d48841efe93c3b631fabd3940f71eaaa5edb86efa"
```

Verified output from `zarf v1.1.0` with zero network access:

```text
[PASS] Public key SHA-256 matches pinned fingerprint: 7347e3bfb6fa5ddce3c1961070047a7e61be295152470990a1fa1c18e50b7d98
[PASS] Outer archive SHA-256: 09c8f2781c97bbb8cd073f0d48841efe93c3b631fabd3940f71eaaa5edb86efa
2026-12-07 04:37:19 INF verifying package source=/mnt/transfer/zarf-package-oneuptime-airgap-config-arm64-1.0.0.tar.zst
Verified OK
2026-12-07 04:37:19 INF checksum verification status=PASSED
2026-12-07 04:37:19 INF signature verification status=PASSED
2026-12-07 04:37:19 INF verification complete status=SUCCESS
[PASS] Zarf cryptographic signature and internal checksums verified

=== AIR-GAP VERIFICATION RECEIPT ===
Timestamp (UTC):  2026-12-07T04:37:19Z
Zarf CLI Version: v1.1.0
Package Source:   /mnt/transfer/zarf-package-oneuptime-airgap-config-arm64-1.0.0.tar.zst
Outer SHA-256:    09c8f2781c97bbb8cd073f0d48841efe93c3b631fabd3940f71eaaa5edb86efa
Zarf OCI Digest:  sha256:400111fa193046b23ecec33a9b556eae3ffc0d18988e127c49f5c17e0af562fc
Signature Format: sigstore-bundle (zarf.bundle.sig)
Public Key Pin:   7347e3bfb6fa5ddce3c1961070047a7e61be295152470990a1fa1c18e50b7d98
Status:           APPROVED FOR HIGH-SIDE DEPLOY
```

After the gate approves the artifact, promote it to your internal registry or deploy it directly with `--verify` enforced:

```bash
# Option A: Deploy directly from verified tarball
zarf package deploy /mnt/transfer/zarf-package-oneuptime-airgap-config-arm64-1.0.0.tar.zst \
  --key /etc/zarf/keys/release.pub \
  --verify \
  --confirm

# Option B: Publish into your internal OCI registry, then verify and deploy from OCI
zarf package publish /mnt/transfer/zarf-package-oneuptime-airgap-config-arm64-1.0.0.tar.zst \
  oci://registry.internal.corp/observability \
  --key /etc/zarf/keys/release.pub \
  --verify

zarf package deploy oci://registry.internal.corp/observability/oneuptime-airgap-config:1.0.0 \
  --key /etc/zarf/keys/release.pub \
  --verify \
  --confirm
```

This exact workflow fits directly in front of high-side observability deployments such as [installing OneUptime in air-gapped Kubernetes](https://oneuptime.com/blog/post/2026-11-20-install-oneuptime-air-gapped-kubernetes-offline-bundle/view) or [packaging a monitoring Helm release with Zarf](https://oneuptime.com/blog/post/2026-12-03-package-monitoring-helm-release-with-zarf/view): your monitoring stack, OpenTelemetry Collectors, and alert pipelines never run unverified manifests or substituted images.

## End-to-End Offline Verification Test Matrix

Do not wait for an incident to find out whether your ingestion gate catches tampering. You can test every attack scenario on a staging host completely offline by setting `KUBECONFIG=/dev/null` and poisoning `HTTP_PROXY`/`HTTPS_PROXY` so any accidental network call fails immediately:

```bash
export KUBECONFIG=/dev/null
export HTTP_PROXY=http://127.0.0.1:1
export HTTPS_PROXY=http://127.0.0.1:1
export NO_PROXY=""
```

When we ran our `verify-airgap-zarf.sh` gate offline against six failure cases on `zarf v1.1.0`, every single negative test exited `1` with an unambiguous error:

1. **Wrong public key**:

```text
ERR package verification failed: signature verification failed: failed to verify signature: could not verify message: invalid signature when validating ASN.1 encoded signature
```

2. **Naive signature strip (`zarf.bundle.sig` deleted while `build.signed: true` remains)**:

```text
ERR package verification failed: signature verification failed: signature not found: neither bundle nor legacy signature exists
```

3. **Full downgrade-to-unsigned (`zarf.bundle.sig` deleted, `build.signed: false`, payload modified, `checksums.txt` and `aggregateChecksum` recomputed)**:

```text
ERR package verification failed: signature verification failed: verification material was provided but the package is not signed
```

4. **Tampered payload (1 byte appended to `components/otlp-config.tar` without touching `zarf.yaml` or `zarf.bundle.sig`)**:

```text
ERR package verification failed: expected sha256 of .../components/otlp-config.tar to be 8172803b44770ee67f78a0a965124cd32f096caccad3832d1fd64be9bc84bdcd, found 3d4475b3be7ef9f642d6486798589f1b502173c944edbb49d8426fe068031993
```

5. **Extra file smuggled into the archive (`evil.sh` added alongside valid signed files)**:

```text
ERR package verification failed: package contains additional files not present in the checksum .../evil.sh
```

6. **Tampered `zarf.yaml` (attacker modified payload and updated both `checksums.txt` and `aggregateChecksum`, keeping the original `zarf.bundle.sig`)**:

```text
ERR package verification failed: signature verification failed: failed to verify signature: could not verify message: invalid signature when validating ASN.1 encoded signature
```

## Troubleshooting Offline Zarf Signature Errors

When a transferred package fails verification inside an air-gapped enclave, use this decision flow to isolate media corruption, key mismatch, version skew, or tampering:

```mermaid
flowchart TD
    S["High-Side Verification Failed"] --> Q1{"Outer .tar.zst SHA-256 matches build receipt?"}
    Q1 -- "No" --> F1["Transfer media corruption or incomplete diode copy - Re-transfer archive"]
    Q1 -- "Yes" --> Q2{"Error says expected sha256 or additional files?"}
    Q2 -- "Yes" --> F2["Internal archive tampered or repacked after build - Quarantine package"]
    Q2 -- "No" --> Q3{"Error says package is not signed or signature not found?"}
    Q3 -- "Yes" --> F3["Unsigned build or downgrade attack - Verify connected build signed package"]
    Q3 -- "No" --> Q4{"Error says invalid signature ASN.1?"}
    Q4 -- "Yes" --> F4["Wrong public key or tampered zarf.yaml - Confirm out-of-band key SHA-256 pin"]
    Q4 -- "No" --> Q5{"Keyless certificate or TrustedRoot error?"}
    Q5 -- "Yes" --> F5["Check OIDC identity/issuer flags, TSA flags, or refresh out-of-band trusted-root.json"]
    Q5 -- "No" --> F6["Check Zarf CLI version >= v0.71.0 for zarf.bundle.sig support"]
```

Use the table below to map exact `zarf v1.1.0` error messages to their root cause and remediation:

| Exact Zarf `v1.1.0` Error / Warning | Root Cause | Remediation |
| --- | --- | --- |
| `WRN package signature not verified; continuing` | Command ran with default `--verify=if-possible` and no `--key` or keyless identity flags. | Set `package.verify: always` and `package.public_key` in `zarf-config.yaml`, or pass `--key` and `--verify`. |
| `invalid signature when validating ASN.1 encoded signature` | Public key does not match the private/KMS key that signed the package, or `zarf.yaml` was modified after signing. | Check `sha256sum release.pub` against your out-of-band key pin; if the key pin matches, treat the archive as tampered and quarantine it. |
| `verification material was provided but the package is not signed` | `--key` or keyless identity flags were supplied, but `build.signed` is `false` (unsigned build or downgrade attack). | Confirm the connected CI job ran `zarf package sign` or `zarf package create --signing-key`; never bypass with `--verify=never`. |
| `signature not found: neither bundle nor legacy signature exists` | `zarf.yaml` declares `build.signed: true`, but both `zarf.bundle.sig` and `zarf.yaml.sig` are missing from the archive. | Reject and re-transfer from the signed build artifact; inspect whether a custom repacking tool stripped `zarf.bundle.sig`. |
| `expected sha256 of ... to be ..., found ...` | A component tarball, chart, or OCI blob inside the package does not match `checksums.txt` (or `checksums.txt` does not match `aggregateChecksum`). | Reject the archive; compare outer tarball SHA-256 against the transfer manifest to distinguish bit-rot from tampering. |
| `package contains additional files not present in the checksum` | An unrecorded file was inserted into the package tarball (or a repacking tool added metadata files like macOS AppleDouble `._*` files). | Repack only through `zarf package create` / `zarf package sign`, or quarantine if unexpected files appeared after transfer. |
| `keyless verification requires bundle-format signatures, but this package has only a legacy .sig` | Keyless flags (`--certificate-identity`) were used against an older package containing only `zarf.yaml.sig`. | Verify with `--key` if it was key-signed, or re-sign the package using Zarf `v0.81.0+` bundle format. |
| `unsupported pem type: PRIVATE KEY` (during signing) | Connected CI passed a raw OpenSSL PKCS#8 key instead of a Cosign/Sigstore encrypted key or KMS URI. | Generate keys with `zarf tools gen-key`, import via `cosign import-key-pair`, or sign directly with Cloud KMS and export the static PEM public key for offline verification. |

## Summary

Validating Zarf packages inside an air-gapped network comes down to closing four operational gaps:

1. **Understand the trust chain**: Zarf `v1.1.0` signs `zarf.yaml` inside `zarf.bundle.sig`, locks `checksums.txt` to `build.aggregateChecksum`, and rejects both altered payloads and extra injected files.
2. **Never rely on `--verify=if-possible`**: Configure `package.verify: always` and `package.public_key` (or keyless OIDC constraints plus `trusted_root`) globally in `/etc/zarf/zarf-config.yaml` so no deploy command can silently fail open.
3. **Keep trust anchors out-of-band**: Export static PEM public keys from your Cloud KMS or `zarf tools gen-key`, transfer them separately from the `.tar.zst` package, and pin their SHA-256 fingerprints on the high side.
4. **Gate every transfer**: Run `verify-airgap-zarf.sh` before promoting packages into your internal OCI registry or running `zarf package deploy` for production workloads and air-gapped observability platforms like [OneUptime](https://oneuptime.com/docs/en/installation/air-gapped).

### References

- [Zarf Documentation: Package Signing and Verification Tutorial](https://docs.zarf.dev/tutorials/5-package-signing-and-verification/)
- [Zarf Documentation: Package Signing Reference](https://docs.zarf.dev/ref/package-signing/)
- [Zarf CLI Reference: `zarf package verify`](https://docs.zarf.dev/commands/zarf_package_verify/)
- [Zarf CLI Reference: `zarf package sign`](https://docs.zarf.dev/commands/zarf_package_sign/)
- [Zarf CLI Reference: `zarf package deploy`](https://docs.zarf.dev/commands/zarf_package_deploy/)
- [Zarf `v1.1.0` Source: `src/pkg/packager/layout/package.go`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/pkg/packager/layout/package.go)
- [Zarf `v1.1.0` Source: `src/cmd/package.go`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/cmd/package.go)
- [Zarf `v1.1.0` Source: `src/pkg/signing/cosign.go`](https://github.com/zarf-dev/zarf/blob/v1.1.0/src/pkg/signing/cosign.go)
- [Sigstore Bundle Specification Overview](https://docs.sigstore.dev/about/bundle/)
- [OneUptime Air-Gapped Installation Documentation](https://oneuptime.com/docs/en/installation/air-gapped)
