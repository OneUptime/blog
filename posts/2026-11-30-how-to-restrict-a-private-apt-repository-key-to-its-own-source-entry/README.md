# How to Restrict a Private APT Repository Key to Its Own Source Entry

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: APT, Debian, Linux, Security

Description: Bind a private Debian repository to a dedicated public keyring, remove leftover global trust, and verify the resulting Signed-By configuration without weakening archive authentication.

A private repository key often starts life in `/etc/apt/trusted.gpg.d/`. Packages install successfully, but that key can also authenticate other sources that use APT's default trusted keyrings. Giving the file a vendor-specific name does not create a vendor-specific trust boundary.

The migration has two parts: reference a dedicated keyring from the private source, then remove that key from any global trust files. This walkthrough targets Debian 13 trixie with APT 3.0.4. You need administrative access, GnuPG, the repository's public signing key, and its independently confirmed full fingerprint.

## Understand the direction of the restriction

`Signed-By` tells a source which keys may authenticate its metadata. It does not mark a key as globally usable only for that source. Another source can explicitly reference the same key, and a leftover global copy can still authorize sources without a restricted signer configuration.

A dedicated keyring outside the default trust directories, referenced only by the intended source, provides the desired configuration boundary. Debian documents `/etc/apt/keyrings/` for operator-managed keys and `/usr/share/keyrings/` for package-managed keys. The file must be readable by `_apt`. [Debian sources.list documentation](https://manpages.debian.org/trixie/apt/sources.list.5.en.html).

## Prepare the public key

Obtain `vendor-signing-key.asc` through your repository administrator's authenticated distribution process and put it in your current directory. Confirm its full fingerprint against a separate trusted record, such as your organization's approved repository configuration. A matching email address or short key ID is insufficient.

```bash
gpg --show-keys --with-fingerprint vendor-signing-key.asc
```

Set `EXPECTED_FPR` to that verified fingerprint, without spaces. Then use a temporary GnuPG home to export only the intended public key:

```bash
# Replace this illustrative fingerprint with the verified value.
EXPECTED_FPR=0123456789ABCDEF0123456789ABCDEF01234567
keyhome=$(mktemp -d)
chmod 0700 "$keyhome"
gpg --homedir "$keyhome" --batch --import vendor-signing-key.asc
gpg --homedir "$keyhome" --batch --export-options export-minimal \
  --export "$EXPECTED_FPR" > vendor-archive-keyring.gpg

test -s vendor-archive-keyring.gpg || exit 1
gpg --show-keys --with-fingerprint vendor-archive-keyring.gpg
```

Check the exported fingerprint again before installation. GnuPG's export operation produces a public OpenPGP keyring; copying its internal `pubring.kbx` database is not equivalent. Use `.gpg` for binary exports and `.asc` for armored exports. [APT key-format requirements](https://manpages.debian.org/trixie/apt/apt-secure.8.en.html), [GnuPG export options](https://www.gnupg.org/documentation/manuals/gnupg/GPG-Input-and-Output.html).

```bash
sudo install -d -m 0755 /etc/apt/keyrings
sudo install -o root -g root -m 0644 vendor-archive-keyring.gpg \
  /etc/apt/keyrings/vendor-archive-keyring.gpg
rm -rf -- "$keyhome"
```

The installed file contains public material. Repository credentials and private signing keys belong elsewhere.

## Bind one source to that keyring

Edit the existing private repository definition. For example, `/etc/apt/sources.list.d/vendor.sources` could contain:

```text
Types: deb
URIs: https://packages.example.com/debian
Suites: trixie
Components: main
Signed-By: /etc/apt/keyrings/vendor-archive-keyring.gpg
```

Replace the example URI, suite, and components with values actually published by your repository. Do not add this alongside an older definition of the same URI and suite. Search both source formats and reconcile duplicates:

```bash
sudo grep -RInE 'packages\.example\.com|vendor-archive-keyring' \
  /etc/apt/sources.list /etc/apt/sources.list.d 2>/dev/null
```

Read the matching files, including surrounding deb822 stanzas. A conflicting `Signed-By` value can stop source parsing before any download occurs. The [APT 3.0.4 source](https://salsa.debian.org/apt-team/apt/-/blob/3.0.4/apt-pkg/deb/debmetaindex.cc) explicitly rejects conflicting signer settings for the same repository.

For a keyring containing several intentionally distributed keys, you can additionally restrict selection by appending a full fingerprint:

```text
Signed-By: /etc/apt/keyrings/vendor-archive-keyring.gpg 0123456789ABCDEF0123456789ABCDEF01234567
```

Use the actual fingerprint. This also accepts that primary key's signing subkeys by default. A trailing `!` narrows selection to that exact key, so adding it casually can break repositories signed with a subkey.

## Remove the residual global trust

Inventory the legacy locations before changing them:

```bash
for keyring in /etc/apt/trusted.gpg /etc/apt/trusted.gpg.d/*.gpg \
  /etc/apt/trusted.gpg.d/*.asc; do
  [ -f "$keyring" ] || continue
  printf '\n%s\n' "$keyring"
  gpg --show-keys --with-fingerprint "$keyring"
done
```

If `/etc/apt/trusted.gpg.d/vendor.gpg` contains only the verified vendor key, first migrate every intended consumer to an explicit `Signed-By`. Then archive that particular file outside APT's directories:

```bash
sudo install -d -m 0700 /root/apt-keyring-backup
sudo mv /etc/apt/trusted.gpg.d/vendor.gpg /root/apt-keyring-backup/
```

Treat the filename as an example; inspect its contents first. A shared keyring needs selective key removal, not removal of the entire file. Also update configuration management so it does not recreate the global copy on its next run.

## Check the result and plan rotation

```bash
sudo -u _apt test -r /etc/apt/keyrings/vendor-archive-keyring.gpg
sudo apt-get --error-on=any update
```

Expect the private source to refresh without signature errors. Recheck the source inventory and global keyrings: a successful update alone cannot prove that excess trust has been removed.

Keep key rotation explicit. Distribute the next verified public key before the repository changes signers, then remove the retired key when the transition ends. Remember that signer restriction is not package-name isolation: a trusted private repository can still publish overlapping package names. Review package selection separately with `apt-cache policy`.

The key inspection and export commands were checked locally with temporary GnuPG keys. APT behavior was reviewed against the trixie documentation and versioned source; this article does not claim a native APT execution test on the macOS authoring host.
