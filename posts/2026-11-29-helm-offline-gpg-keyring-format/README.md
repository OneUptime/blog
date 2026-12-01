# How to Choose a Compatible GPG Keyring Format for Offline Helm Chart Verification

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Helm, Kubernetes, Security

Description: Choose a compatible public-key format for offline Helm verification, with tested Helm 3 and Helm 4 differences and a fingerprint-scoped export workflow.

An offline chart verification failure can start before Helm examines the chart's signature. If Helm cannot parse the keyring, replacing the chart or importing more keys will not fix the underlying format mismatch.

The most portable choice for a mixed Helm 3 and Helm 4 environment is a binary OpenPGP public-key export containing the approved publisher key. Keep that export alongside the original chart archive and its provenance file. Do not confuse it with GnuPG's internal keybox database.

## Check the Helm version before interpreting the error

Keyring support changed between the versions tested here. Using the same locally generated RSA signing key and signed chart, the results were:

| Verification keyring | Helm 3.22.1 | Helm 4.3.2 |
| --- | --- | --- |
| Binary output of `gpg --export` | Passed | Passed |
| ASCII-armored output of `gpg --armor --export` | Keyring parsing failed | Passed |
| File-backed GnuPG `pubring.kbx` | Keyring parsing failed | Passed |

These are version-specific observations, not a claim that every Helm 4 release supports every format. The [Helm 3.22.1 loader](https://github.com/helm/helm/blob/v3.22.1/pkg/provenance/sign.go) reads a binary OpenPGP keyring. The [Helm 4.3.2 loader](https://github.com/helm/helm/blob/v4.3.2/pkg/provenance/sign.go) explicitly detects binary, armored, and file-backed keybox formats.

Record the deployed client version:

```bash
helm version --short
```

A Helm 3 error such as `failed to load keyring` followed by `tag byte does not have MSB set` is consistent with the unsupported-format cases above. It does not establish that the chart was altered. Conversely, a keyring that parses successfully still needs to contain the appropriate signer key.

## Prepare a public-key export without changing your normal keyring

Obtain the publisher's public key and confirm its full fingerprint through your organization's approved distribution channel. A key bundled beside an untrusted archive does not independently establish who published it.

GnuPG's [command reference](https://www.gnupg.org/documentation/manuals/gnupg24/gpg.1.html) describes `--show-keys`, `--import`, and `--export`. Use a separate working home to make the export reproducible and avoid mixing unrelated personal keys into the bundle:

```bash
# Run in a working directory containing publisher.asc.
gpg_home=$(mktemp -d)
chmod 700 "$gpg_home"

gpg --homedir "$gpg_home" --show-keys --with-fingerprint ./publisher.asc
```

Read the displayed full fingerprint and compare it with the approved value before importing. Substitute that approved fingerprint below; the placeholder is deliberately not a usable key identifier.

```bash
publisher_fingerprint='REPLACE_WITH_VERIFIED_FULL_FINGERPRINT'

gpg --homedir "$gpg_home" --batch --import ./publisher.asc
gpg --homedir "$gpg_home" --batch \
  --export "$publisher_fingerprint" > ./trustedkeys.gpg

test -s ./trustedkeys.gpg
gpg --homedir "$gpg_home" --show-keys --with-fingerprint ./trustedkeys.gpg
```

The export command has no `--armor` flag. A `.gpg` extension alone does not convert a file: copying `pubring.kbx` to `trustedkeys.gpg` leaves its contents in keybox format. Export the public key through GnuPG instead.

The final inspection should show the expected primary fingerprint and its associated subkeys. If the export is empty, stop and check the fingerprint and import result. Do not continue with a zero-byte file merely because the export command returned successfully.

This workflow uses public keys only. A verifier does not need the publisher's secret key or the private-key storage directory from their signing workstation.

## Verify the original artifact offline

Transfer these files together through your approved artifact process:

```text
offline-chart/
  demo-0.1.0.tgz
  demo-0.1.0.tgz.prov
  trustedkeys.gpg
```

Preserve the archive's original basename. The provenance file belongs beside it with `.prov` appended. Helm documents the relationship between archive and provenance in [Helm Provenance and Integrity](https://helm.sh/docs/v3/topics/provenance/).

From the receiving directory, run:

```bash
helm verify ./demo-0.1.0.tgz --keyring ./trustedkeys.gpg
```

For a successful check, Helm reports the signer, key fingerprint, and verified chart hash. Compare the signer fingerprint with the approved identity as part of your release process. A dedicated keyring with only approved publishers makes that review less ambiguous.

This command verifies local files; it does not need a Kubernetes cluster or a keyserver lookup. Our compatibility matrix used local Helm 3.22.1 and 4.3.2 binaries, GnuPG 2.5.21, and a disposable RSA key. It does not establish compatibility for every OpenPGP algorithm, smartcard arrangement, or future key format.

## Separate format, identity, and artifact problems

Use the stage of the failure to choose the next check:

| Failure stage | What to inspect next |
| --- | --- |
| Keyring path cannot be opened | File path, permissions, and transfer contents |
| Keyring parsing fails | Actual format and exact Helm version |
| Signer cannot be found | Approved key export, full fingerprint, and signing subkeys |
| Provenance file is missing | Matching original `.tgz.prov` from the publisher |
| Signature or archive hash fails | Artifact/provenance pairing and byte-for-byte integrity |

Changing GnuPG ownertrust settings does not convert a keybox into OpenPGP packets. Renaming a file does not supply a missing signer. Removing verification does not resolve either problem.

After the check passes, retain the approved public-key export and the exact artifact pair as release inputs. Offline environments also need a deliberate process for receiving key rotations and revocations; a previously copied keyring cannot learn about later publisher changes by itself. Keep that lifecycle separate from the immediate format repair so that a successful parse is never mistaken for an authorization decision.
