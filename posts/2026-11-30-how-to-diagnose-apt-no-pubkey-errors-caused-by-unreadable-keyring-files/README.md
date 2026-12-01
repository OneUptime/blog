# How to Diagnose APT NO_PUBKEY Errors Caused by Unreadable Keyring Files

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: APT, Debian, Linux, Troubleshooting

Description: Trace an APT missing-public-key error through the selected source, keyring permissions, parent directories, and file format before downloading or replacing any keys.

You can open a repository keyring as root, see the correct fingerprint, and still have APT report that the public key is unavailable. A common cause is a file created with mode `0600`, or a readable file stored below a directory that the `_apt` account cannot traverse.

This guide covers Debian 12 bookworm with APT 2.6 and Debian 13 trixie with APT 3.0. The literal `NO_PUBKEY` diagnostic is associated with the GnuPG verification path; newer verification backends can describe the same inaccessible-key problem differently. Diagnose the selected file and its accessibility rather than depending on one exact error string.

## Capture the complete failure

Run the refresh without filtering away preceding warnings:

```bash
sudo apt-get --error-on=any update
```

Record the failing repository URI and suite. Look for references to an ignored keyring, a permission error, or an unsupported file type before the final signature failure.

APT 2.6.1's [keyring handling source](https://salsa.debian.org/apt-team/apt/-/blob/2.6.1/cmdline/apt-key.in) checks file readability and can exclude inaccessible keyrings. Its [signature verification method](https://salsa.debian.org/apt-team/apt/-/blob/2.6.1/methods/gpgv.cc) separately handles missing-public-key results. These are reasons to investigate permissions, not proof that every `NO_PUBKEY` error is a permission problem.

## Identify the keyring APT actually selects

Suppose the failing repository is `packages.example.com`. Find its configuration:

```bash
sudo grep -RIn 'packages.example.com' \
  /etc/apt/sources.list /etc/apt/sources.list.d 2>/dev/null
```

Open the matching file and read its entire entry. In a deb822 `.sources` file, the relevant field might be:

```text
Signed-By: /etc/apt/keyrings/vendor-archive-keyring.gpg
```

In a `.list` file, inspect `signed-by=` inside the option brackets. Check for duplicate definitions, spelling differences, and symlinks. A key in your personal `~/.gnupg` directory does not satisfy an explicit reference to another keyring.

The [bookworm source-list documentation](https://manpages.debian.org/bookworm/apt/sources.list.5.en.html) requires an absolute keyring path accessible to `_apt`. If `Signed-By` additionally names fingerprints, confirm that the expected signing key is allowed by that selection.

## Test access as the relevant account

On the affected Debian host, test both readability and an actual open:

```bash
keyring=/etc/apt/keyrings/vendor-archive-keyring.gpg
sudo -u _apt test -r "$keyring"
printf 'Readability check exit status: %s\n' "$?"
sudo -u _apt cat "$keyring" >/dev/null
```

The first check should exit zero; the second should finish silently. A successful root-owned `cat` or `gpg --show-keys` is not the same test. Confirm the account exists with `getent passwd _apt` if `sudo` reports an unknown user; do not invent a replacement account to hide a damaged base installation.

Inspect every path component:

```bash
namei -l "$keyring"
```

`namei -l` displays ownership and permission bits along the resolved path, including symlink targets. A file with mode `0644` below `/root/` can remain inaccessible because the parent directory lacks traversal permission. The [namei manual](https://manpages.debian.org/trixie/util-linux/namei.1.en.html) describes this path inspection.

If ordinary mode bits look correct but the actual read fails, investigate ACLs with `getfacl` when installed, filesystem mounts, and local confinement policies. Apply a correction to the identified cause rather than recursively changing permissions across `/etc`.

## Repair the public-key location

For a real public keyring already in the intended directory, a conventional repair is:

```bash
sudo chown root:root /etc/apt/keyrings/vendor-archive-keyring.gpg
sudo chmod 0644 /etc/apt/keyrings/vendor-archive-keyring.gpg
sudo chmod 0755 /etc/apt/keyrings
```

First confirm that the file contains public keys and the directory is dedicated to them. Never apply these permissions to a private signing key or a repository credential file.

If the public keyring currently lives in a private home directory, copy it to `/etc/apt/keyrings/` and update `Signed-By` instead of opening up that home directory. For example, with a verified public export named `vendor-public.gpg` in your working directory:

```bash
sudo install -d -m 0755 /etc/apt/keyrings
sudo install -o root -g root -m 0644 vendor-public.gpg \
  /etc/apt/keyrings/vendor-archive-keyring.gpg
```

Explicit installation modes also prevent recurrence when a provisioning script runs under `umask 077`.

## Separate permissions from contents

Once `_apt` can read the file, inspect it with GnuPG:

```bash
gpg --show-keys --with-fingerprint --with-subkey-fingerprint \
  /etc/apt/keyrings/vendor-archive-keyring.gpg
```

Compare the full primary and signing-subkey fingerprints with the repository operator's authenticated publication. A missing key, omitted signing subkey, or obsolete export needs a verified replacement. Merely downloading a key whose short ID matches the error is not a trust decision.

Check the encoding too. An armored public-key file should have an `.asc` extension; an exported binary OpenPGP keyring should have `.gpg`. A GnuPG keybox database renamed to `.gpg`, an empty download, or an HTML error page is not a usable archive keyring. [APT's key-format guidance](https://manpages.debian.org/trixie/apt/apt-secure.8.en.html).

Repeat the `_apt` read test and strict update after the repair. If access succeeds but signature verification still fails, keep the permission fix and investigate the newly isolated cause. Do not add `trusted=yes`, disable authentication, or import the key globally as a workaround.

Local checks covered temporary-file permissions and real GnuPG inspection of valid, empty, and malformed key files. APT's account-specific behavior was checked in official documentation and versioned source; no native Debian APT run was performed on the macOS authoring host.
