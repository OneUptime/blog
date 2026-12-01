# How to Refresh Offline APT Indexes Before Requesting Newly Available Packages

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: APT, Debian, Linux, Package Management

Description: Refresh package metadata on a disconnected Debian system in one apt-offline round trip, then generate a second request for packages that the refreshed indexes make available.

A connected laptop can download a package that your disconnected server has never heard of. That does not mean the server can resolve its dependencies. Its APT indexes might predate the package, describe an older version, or contain no network repository metadata at all.

Use two separate exchanges: bring current indexes back to the target, then let that target resolve the installation. These examples follow apt-offline 1.8.6 and the Debian trixie APT documentation. They assume `apt-offline` is already installed on both machines and that the disconnected server has its approved repository configuration and archive keys.

## Understand which state needs refreshing

APT maintains package metadata separately from downloaded `.deb` archives. `apt-cache` queries local metadata and works offline; its answer is only as current as the last successful refresh. A package missing from those indexes cannot become a candidate merely because another machine can download it. See the [apt-cache documentation](https://manpages.debian.org/trixie/apt/apt-cache.8.en.html).

Choose a real package from your approved repositories. The following examples use `jq`; substitute your newly published package throughout. On the disconnected target, record the starting point:

```bash
apt-offline --version
apt-get --version
dpkg --print-architecture
apt-cache policy jq
```

For an unknown package, `policy` might show no entry; for a known package with no selectable version, it may show `Candidate: (none)`. Keep this output to compare with the result after importing indexes.

Review `/etc/apt/sources.list` and the `.list` or `.sources` files under `/etc/apt/sources.list.d/`. A DVD-only installation may still point exclusively at installation media. Configure the network repositories appropriate for this target's distribution, suite, components, and architecture before creating the request. The download laptop's repositories do not substitute for these settings. Source formats and architecture selection are documented in [sources.list(5)](https://manpages.debian.org/trixie/apt/sources.list.5.en.html).

## Exchange one: refresh the target's indexes

Create a working directory on the disconnected target. The `.sig` file is apt-offline's request manifest; its filename does not make it a cryptographic signature.

```bash
# Disconnected target
mkdir -p "$HOME/offline-jq"
cd "$HOME/offline-jq"
sudo apt-offline set indexes.sig --update
test -s indexes.sig
```

Transfer `indexes.sig` to a working directory on the connected machine using your approved removable-media process. Then run:

```bash
# Connected machine, in the directory containing indexes.sig
apt-offline get indexes.sig --bundle indexes.zip
```

Check the command's exit status and output before moving `indexes.zip` back. A ZIP file existing on disk does not establish that every requested download succeeded.

Import that bundle on the disconnected target:

```bash
# Disconnected target, after copying indexes.zip here
cd "$HOME/offline-jq"
sudo apt-offline install indexes.zip
apt-cache policy jq
```

Stop if the import reports authentication, file, or repository errors. Inspect the candidate version and its origin before proceeding. The [apt-offline manual](https://manpages.debian.org/trixie/apt-offline/apt-offline.8.en.html) explicitly separates the index refresh from the later upgrade exchange and calls out empty databases on fresh offline installations.

## Exchange two: resolve and fetch the installation

Only now generate the package request:

```bash
# Disconnected target
cd "$HOME/offline-jq"
sudo apt-get --simulate install jq
sudo apt-offline set packages.sig --install-packages jq
test -s packages.sig
```

Review the simulated plan for unexpected removals, upgrades, or dependency choices. Simulation reviews dependency resolution; it does not prove that package archives are already cached. If `jq` is already installed at the selected version, there may be nothing to request, so an empty request deserves investigation rather than automatic transfer.

Move `packages.sig` to the connected machine:

```bash
# Connected machine
apt-offline get packages.sig --bundle packages.zip
```

Bring the successful bundle back and finish the transaction:

```bash
# Disconnected target
cd "$HOME/offline-jq"
sudo apt-offline install packages.zip
sudo apt-get --no-download install jq
dpkg-query -W -f='${Package} ${Version}\n' jq
```

The import makes downloaded data available to APT. The subsequent `apt-get` invocation performs the package installation. Its `--no-download` flag prevents APT from fetching missing archives; leave out `--ignore-missing` so an incomplete cache is surfaced as a failure. These options are described in [apt-get(8)](https://manpages.debian.org/trixie/apt/apt-get.8.en.html).

## Why combining the requests fails

Adding `--update --install-packages jq` to one `set` command does not fetch indexes before resolving `jq`. In the [version 1.8.6 implementation](https://github.com/rickysarraf/apt-offline/blob/v1.8.6/apt_offline_core/AptOfflineCoreLib.py), the apt-get backend asks APT to print update URIs and installation URIs. The newly requested index files have not yet been downloaded or imported. Resolution still sees the target's existing metadata.

Keep the request, downloaded bundle, and target identity together for each exchange. Regenerate the package request if the target's installed packages, pinning, architectures, or repository indexes change. Do not reuse a months-old request after the repository has removed the versions it names.

If the package remains unavailable after refresh, investigate its suite, component, architecture, and pinning instead of repeatedly downloading the same bundle. If metadata authentication fails, repair the archive key or repository configuration. APT's [archive authentication model](https://manpages.debian.org/trixie/apt/apt-secure.8.en.html) still matters when transport is removable media.

The commands and sequencing here were checked against official documentation and pinned upstream source. No native APT installation was executed on the macOS authoring host; run the final installation on your intended Linux target or an equivalent disposable test system before adopting the procedure operationally.
