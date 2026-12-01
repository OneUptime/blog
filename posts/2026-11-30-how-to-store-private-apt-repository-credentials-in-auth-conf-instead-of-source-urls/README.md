# How to Store Private APT Repository Credentials in auth.conf Instead of Source URLs

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: APT, Debian, Linux, Security

Description: Move private repository login details into a restricted APT auth.conf file, scope credentials to the intended HTTPS endpoint, and diagnose matching failures without printing secrets.

A private repository URL containing `username:password@host` is easy to copy into a source file and just as easy to leak through configuration exports, support tickets, or shell history. Repository definitions often need to be readable by ordinary users querying package metadata. Credentials need a different permission boundary.

APT supports `/etc/apt/auth.conf` and `.conf` fragments under `/etc/apt/auth.conf.d/`. Store the secret there and keep the source URI free of login information. This guide uses the Debian trixie documentation and APT 3.0.4 source; all repository names and tokens below are placeholders.

## Keep repository configuration readable

Suppose the approved repository base is `https://packages.example.com/team-a/`. Edit its existing source entry to remove embedded credentials. A deb822 file such as `/etc/apt/sources.list.d/vendor.sources` can contain:

```text
Types: deb
URIs: https://packages.example.com/team-a/
Suites: trixie
Components: main
Signed-By: /etc/apt/keyrings/vendor-archive-keyring.gpg
```

Use your actual suite, components, and previously verified signing key. Update the existing definition rather than leaving a second credential-bearing entry enabled elsewhere. The fields and `.sources` format are documented in [sources.list(5)](https://manpages.debian.org/trixie/apt/sources.list.5.en.html).

Keep the source file readable, typically mode `0644`. The public signing key also needs to be readable by APT's `_apt` user. That key verifies repository metadata; it is not the repository login secret. HTTPS access authentication and [APT archive signature verification](https://manpages.debian.org/trixie/apt/apt-secure.8.en.html) solve separate problems.

## Create a restricted credential file

On the Linux client, prepare the file before adding its contents:

```bash
sudo install -d -o root -g root -m 0755 /etc/apt/auth.conf.d
sudo touch /etc/apt/auth.conf.d/vendor.conf
sudo chown root:root /etc/apt/auth.conf.d/vendor.conf
sudo chmod 0600 /etc/apt/auth.conf.d/vendor.conf
sudoedit /etc/apt/auth.conf.d/vendor.conf
```

`touch` preserves an existing file's contents, so inspect any existing entry instead of replacing unrelated credentials. Add the appropriate login and token through the editor:

```text
machine https://packages.example.com/team-a/
login apt-reader
password REPLACE_WITH_REPOSITORY_TOKEN
```

Do not leave the placeholder in place. Use a repository account that has the required read access, and keep the real token out of shell command arguments and checked-in templates. For configuration management, deliver this file through your existing secret mechanism with root ownership and mode `0600`.

The [auth.conf manual](https://manpages.debian.org/trixie/apt/apt_auth.conf.5.en.html) describes a token-based, netrc-like format. Spaces, tabs, and newlines separate tokens. Use a credential representable as a single token; do not assume shell-style quoting permits a password containing whitespace. The three lines above can also be written as one line without changing their meaning.

## Match the actual request address

A `machine` value can include a protocol, hostname, port, and path prefix. For a predictable configuration, mirror the source URI's scheme and authority, then scope it to the repository's base path. In this example, the trailing slash prevents the prefix from also matching a neighboring path such as `/team-audit/`.

For an endpoint using an explicit port, include that port in both files:

```text
URIs: https://packages.example.com:8443/team-a/
```

```text
machine https://packages.example.com:8443/team-a/
login apt-reader
password REPLACE_WITH_REPOSITORY_TOKEN
```

Do not add `:443` to the credential entry merely because HTTPS normally uses port 443. The documented matching examples distinguish a URI with no written port from one with an explicit port. Path-scoped matching in the [APT 3.0.4 parser](https://salsa.debian.org/apt-team/apt/-/blob/3.0.4/apt-pkg/contrib/netrc.cc) compares against the request's host, explicit port when present, and path. Keeping the spellings aligned avoids an unexpected mismatch.

Without a protocol in the `machine` entry, credentials are eligible only for `https` and `tor+https`. The explicit `https://` used here keeps the intended transport clear.

For the first example's credential entry, these requests illustrate the boundary:

| Request | Expected match |
| --- | --- |
| `https://packages.example.com/team-a/dists/trixie/InRelease` | Yes |
| `https://packages.example.com/team-a/pool/main/a/app.deb` | Yes |
| `https://packages.example.com/team-b/dists/trixie/InRelease` | No |
| `http://packages.example.com/team-a/dists/trixie/InRelease` | No |
| `https://packages.example.com:8443/team-a/dists/trixie/InRelease` | No; configure the explicit port |

Avoid overlapping broad and narrow entries for the same host. Use disjoint repository paths when separate accounts are needed. If the repository redirects downloads, inspect the intended destination and configure credentials for that destination only when it is an approved endpoint. The auth.conf documentation explicitly supports redirect-destination entries.

## Verify without exposing the token

Check ownership and mode without printing contents:

```bash
sudo stat -c '%a %U:%G %n' /etc/apt/auth.conf.d/vendor.conf
sudo apt-get --error-on=any update
```

Expect `600 root:root` for the credential file. The strict update flag makes repository refresh errors fail the command; it is documented in [apt-get(8)](https://manpages.debian.org/trixie/apt/apt-get.8.en.html).

For an authentication failure, compare the requested host, explicit port, and path with the credential entry. Check the account's access and token validity with the repository administrator. Inspect any redirect destination separately. For a TLS or archive-signature error, investigate that layer rather than changing the password.

Ensure embedded credentials were actually removed: the pinned parser returns without applying auth.conf when the URI already supplies a username or password. Also avoid enabling `Debug::Acquire::netrc` around real secrets; its matching diagnostics in APT 3.0.4 include the credential values. Use sanitized request paths and server-side authentication results instead.

If the old URL or token was shared, rotate that token. Moving it into a restricted file does not revoke copies in historical logs or configuration history.

The matching rules and debug behavior were checked against official documentation and pinned source. Shell examples were syntax-checked; native APT authentication was not executed on the macOS authoring host. Verify the configured endpoint on your Linux client before removing the previous credential from your secret-management workflow.
