# How to Build an Offline APT Dependency Bundle Without Relying on the Download Host's Installed Packages

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: APT, Debian, Linux, Package Management

Description: Generate an apt-offline package request from the disconnected target so dependency selection reflects that server's installed packages, architecture, repositories, and policy rather than the download laptop.

An administrator runs `apt-get --download-only install` on a connected workstation, copies the resulting archives to a disconnected server, and discovers a missing library. The workstation already had that dependency installed. Its installation plan never needed to fetch it.

The reliable division of work is straightforward: let the target decide what it needs, and let the connected machine fetch those exact requests. This guide uses apt-offline 1.8.6 with the apt-get backend. Both machines need the tool installed before starting; the target also needs current package indexes and its approved repository keys.

## Define the target baseline

A useful bundle is complete relative to a specific starting system. An existing server, a minimal base image, and a freshly installed workstation can require different archives for the same application.

Record the target's state in a new working directory. These commands query the disconnected target:

```bash
mkdir -p "$HOME/offline-tools-request"
cd "$HOME/offline-tools-request"

dpkg --print-architecture > architecture.txt
dpkg --print-foreign-architectures > foreign-architectures.txt
dpkg-query -W -f='${binary:Package}\t${Version}\t${db:Status-Abbrev}\n' \
  > package-state.tsv
apt-mark showhold > held-packages.txt
apt-cache policy jq tree > candidates.txt
```

The [dpkg-query format](https://manpages.debian.org/trixie/dpkg/dpkg-query.1.en.html) includes package identity, version, and status so residual configuration entries are not mistaken for installed software. [Held packages](https://manpages.debian.org/trixie/apt/apt-mark.8.en.html) also matter when reviewing the plan.

Keep a record of the base image, source configuration, and package policy alongside those files. Review any exported configuration for credentials before transferring it. [APT preferences](https://manpages.debian.org/trixie/apt/apt_preferences.5.en.html) influence selected versions; changing them between request and installation can invalidate your prepared set.

If indexes are stale, first complete a separate `apt-offline set indexes.sig --update`, connected `get`, and target `install` exchange. A combined update-and-package request cannot resolve against indexes that have not arrived yet. The [apt-offline manual](https://manpages.debian.org/trixie/apt-offline/apt-offline.8.en.html) documents this two-stage workflow.

## Resolve on the disconnected target

Here the desired tools are `jq` and `tree`. Replace both consistently with your application packages.

```bash
# Disconnected target
cd "$HOME/offline-tools-request"
sudo apt-get --simulate install jq tree > install-plan.txt
cat install-plan.txt

sudo apt-offline set tools.sig --apt-backend apt-get \
  --install-packages jq tree
test -s tools.sig
```

Review the plan for unexpected removals, version changes, and dependency providers. Use the same APT policy throughout request generation and installation. For example, adding `--no-install-recommends` only to the final installation would make it a different transaction from the one requested.

The `.sig` suffix identifies apt-offline's request format, not a signed attestation. In the [pinned apt-offline source](https://github.com/rickysarraf/apt-offline/blob/v1.8.6/apt_offline_core/AptOfflineCoreLib.py), the apt-get backend generates package requests through `apt-get --print-uris install`. The downloader subsequently consumes that manifest instead of solving dependencies against its own installed-package database.

An empty request can be legitimate if the requested versions and needed dependencies are already installed or available locally. Investigate it against the plan rather than treating `test -s` as a completeness test.

## Download the requested archives

Copy `tools.sig` to a fresh directory on the connected machine and run:

```bash
# Connected machine
apt-offline get tools.sig --bundle tools.zip
```

Run this as an ordinary user in a writable directory. Check both its status and download diagnostics before accepting the bundle. You do not need to install `jq` or `tree` on this machine, and changing its installed libraries should not change the target-generated request.

Avoid creating another request on the connected host. Also avoid replacing the workflow with `apt-get download jq tree`: that command downloads the named binary packages, whereas `install` calculates the requested installation and its dependencies. These distinct operations are described in [apt-get(8)](https://manpages.debian.org/trixie/apt/apt-get.8.en.html).

Keep the manifest with its bundle. Give each collection a fresh directory or unique name so old archives cannot accidentally be mistaken for the current output.

## Import and install against the recorded baseline

Copy the successful bundle to the target's working directory:

```bash
# Disconnected target
cd "$HOME/offline-tools-request"
sudo apt-offline install tools.zip
sudo apt-get --no-download install jq tree
dpkg-query -W -f='${binary:Package}\t${Version}\n' jq tree
jq --version
tree --version
```

The apt-offline import populates APT's data/cache; `apt-get` performs installation. `--no-download` prevents missing archives from being fetched, and omitting `--ignore-missing` avoids deliberately accepting a reduced transaction. A simulation alone is not evidence that all required archive files are present.

Preserve the target's existing archive cache between generating the request and installing. APT can omit archives it already has. Its [APT 3.0.4 acquisition code](https://salsa.debian.org/apt-team/apt/-/blob/3.0.4/apt-pkg/acquire-item.cc) checks existing cache files before queuing downloads. Cleaning that cache after request generation can therefore remove an input the request assumed would remain available.

## Make reuse explicit

This bundle is not automatically a universal installer for every machine running Debian. Installed dependencies are part of its baseline even when their `.deb` files are absent from the ZIP.

For repeatable fleet delivery, generate and test the request from a disposable instance of the exact approved base image. Start that instance with an empty archive cache if the delivered bundle must not depend on pre-cached archives. Keep its installed package baseline intact; uninstalling libraries to force a larger download changes the target you are trying to reproduce.

If installation reports missing archives, compare the current target state with the recorded baseline, regenerate the request from the actual state, and fetch the new set. Native installation is the acceptance step. This article's commands and behavior were reviewed against official manuals and versioned source; no native APT transaction was run on the macOS authoring host.
