# How to Separate HTTPS Certificate Failures from APT Repository Signature Errors

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: APT, Debian, TLS, Troubleshooting

Description: Identify whether an APT refresh failed during HTTPS certificate verification or archive authentication, then repair the correct trust configuration without disabling either check.

An HTTPS repository involves two separate trust decisions. The TLS certificate identifies the server serving a connection. The archive signing key authenticates repository metadata. Replacing a repository's OpenPGP key will not fix an expired HTTPS certificate, and installing a corporate certificate authority will not supply a missing archive key.

This walkthrough targets Debian 13 trixie with APT 3.0.4. Commands assume `openssl`, `curl`, GnuPG, and administrative access are available. Substitute your actual repository host and suite wherever the examples use `packages.example.com` and `trixie`.

## Locate the failing stage

Start with the complete APT output:

```bash
sudo apt-get --error-on=any update
```

Match messages to the specific URI; one run can contain failures from several repositories.

| Observed failure | Investigate first |
| --- | --- |
| Certificate issuer unknown, expired certificate, hostname mismatch | TLS chain, hostname, clock, and CA configuration |
| HTTP 401, 403, or 404 | Credentials, access policy, or repository path |
| Missing signing key, invalid signature, rejected signing algorithm | Selected archive keyring and signed metadata |
| Expired Release metadata | Repository freshness and system clock |

A certificate failure happens before APT can trust that HTTPS connection. A signature failure happens when it evaluates downloaded archive metadata. APT then uses authenticated metadata checksums to validate indexes and package downloads; this is not verification of an individual publisher signature on every `.deb`. [Debian archive authentication model](https://manpages.debian.org/trixie/apt/apt-secure.8.en.html).

## Inspect HTTPS with verification enabled

Check the client clock first:

```bash
date -u
```

Compare it with your organization's time source. A seriously incorrect clock can cause both certificate and metadata-date failures.

For a repository reached directly, inspect the TLS handshake with an explicit server name and hostname check:

```bash
openssl s_client \
  -connect packages.example.com:443 \
  -servername packages.example.com \
  -verify_hostname packages.example.com \
  -verify_return_error \
  -CAfile /etc/ssl/certs/ca-certificates.crt \
  -brief </dev/null
```

The Debian CA bundle path is intentional. Expect successful verification and a zero exit status when the chain, dates, and hostname are accepted. `-servername` selects the virtual host through SNI; `-verify_hostname` checks its identity. `-verify_return_error` matters because this diagnostic client can otherwise continue after verification failures. [OpenSSL s_client documentation](https://docs.openssl.org/3.5/man1/openssl-s_client/).

Also test the actual metadata URL:

```bash
curl --fail --show-error --silent \
  --output /dev/null \
  https://packages.example.com/debian/dists/trixie/InRelease
```

An HTTP authentication error here means the request reached an HTTP server; it does not identify an archive-signature problem. This curl command checks transfer behavior and does not validate the OpenPGP signature.

A successful direct probe does not prove APT takes the same route. Inspect APT's local proxy and CA settings:

```bash
apt-config dump | grep -iE 'Acquire::(http|https)|CAInfo'
```

Keep that output local if it includes proxy credentials. An APT proxy, curl environment variable, or different CA bundle can explain differing results. For an HTTPS proxy, distinguish the proxy's TLS connection from the origin connection as well.

## Repair the TLS trust path

For a public repository, an expired certificate, wrong hostname, or missing intermediate normally needs a server-side repair. Do not trust a replacement CA merely because the failing connection presented it.

For an approved private CA, obtain the PEM certificate through your organization's trusted distribution process. With that verified file saved as `company-root.pem` in your current directory:

```bash
sudo install -d -m 0755 /etc/apt/certs
sudo install -o root -g root -m 0644 company-root.pem \
  /etc/apt/certs/company-root.pem
sudo apt-get --error-on=any \
  -o Acquire::https::packages.example.com::CAInfo=/etc/apt/certs/company-root.pem \
  update
```

This confines the custom CA setting to that hostname, including other repository paths hosted there. If it is the intended permanent configuration, put this line in `/etc/apt/apt.conf.d/80company-ca`:

```text
Acquire::https::packages.example.com::CAInfo "/etc/apt/certs/company-root.pem";
```

The hostname-before-option spelling follows APT 3.0.4's [host-specific option lookup](https://salsa.debian.org/apt-team/apt/-/blob/3.0.4/methods/aptmethod.h) and [TLS implementation](https://salsa.debian.org/apt-team/apt/-/blob/3.0.4/methods/connect.cc). A custom CA file replaces the default CA source for that lookup; include the required trust chain rather than assuming it supplements every system CA. Keep peer and hostname verification enabled. [APT HTTPS transport documentation](https://manpages.debian.org/trixie/apt/apt-transport-https.1.en.html).

## Diagnose archive signatures separately

Once HTTPS succeeds, inspect the matching source entry. A private archive might specify:

```text
Signed-By: /etc/apt/keyrings/vendor-archive-keyring.gpg
```

That file contains OpenPGP public keys, not X.509 CA certificates. Check its accessibility and contents:

```bash
sudo -u _apt test -r /etc/apt/keyrings/vendor-archive-keyring.gpg
gpg --show-keys --with-fingerprint \
  /etc/apt/keyrings/vendor-archive-keyring.gpg
```

Compare the full fingerprint with the archive operator's authenticated record. An expired or replaced signing key requires the operator's current verified public key. An invalid signature may instead indicate altered metadata, an incomplete publication, or a proxy returning the wrong content. Preserve the failing URI and error before replacing anything.

Rerun the strict APT refresh after correcting the identified layer. TLS success and archive-signature success are both necessary, and a later metadata-expiry error remains a separate condition to resolve.

Validation used temporary certificates and a loopback TLS server to check successful verification, an untrusted issuer, and a wrong hostname. APT configuration behavior was reviewed against versioned source and Debian documentation; native APT was not run on the macOS authoring host.
