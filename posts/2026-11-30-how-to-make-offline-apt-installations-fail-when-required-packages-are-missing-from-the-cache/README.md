# How to Make Offline APT Installations Fail When Required Packages Are Missing from the Cache

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: APT, Debian, Linux, Package Management

Description: Use APT's no-download mode with missing-package recovery disabled to reject incomplete offline installations, preserve failure status, and distinguish a cache check from a simulated dependency plan.

An offline installation should fail when an archive required by its installation plan is unavailable. Otherwise a deployment can report success while leaving part of the intended update unapplied.

For a strict package transaction, use `apt-get --no-download` and explicitly disable `APT::Get::Fix-Missing`. Add `--no-remove` when the change should never remove an installed package. This guide follows Debian trixie's APT 3.0.4 behavior and assumes the target already has current, authenticated indexes and the intended package archives.

## Use a command that rejects missing archives

For an interactive installation of `jq`:

```bash
sudo apt-get --no-download --no-remove \
  -o APT::Get::Fix-Missing=false \
  install jq
```

`--no-download` disables package downloading. `--ignore-missing`, also named `--fix-missing`, asks APT to handle missing packages by holding them back. That is useful for some partial operations, but inappropriate when the complete requested transaction is required. The [apt-get manual](https://manpages.debian.org/trixie/apt/apt-get.8.en.html) documents both behaviors.

The explicit `-o` override protects this invocation from a configuration file that enables missing-package recovery. Command-line settings override configuration directives according to [apt.conf(5)](https://manpages.debian.org/trixie/apt/apt.conf.5.en.html). Do not append another conflicting option later in a wrapper.

This failure behavior is visible in the [APT 3.0.4 installation source](https://salsa.debian.org/apt-team/apt/-/blob/3.0.4/apt-private/private-install.cc): when downloading is disabled, APT detects items that still require retrieval. With `Fix-Missing` false, it returns an archive-fetch error instead of recalculating a reduced plan.

## Review the plan, then check the cache

Before changing the target, review the chosen version and proposed actions:

```bash
apt-cache policy jq
sudo apt-get --simulate --no-remove install jq
```

Inspect upgrades, dependencies, held packages, and removals. A simulation is useful for reviewing resolution, but it does not establish that the eventual installation can read every required `.deb`. Do not make simulated success the acceptance signal for your offline delivery.

If you want a separate acquisition-stage check without unpacking packages, use an actual download-only invocation with downloading disabled:

```bash
sudo apt-get --download-only --no-download --no-remove \
  -o APT::Get::Fix-Missing=false \
  install jq
```

Despite the name, this command cannot fetch missing packages because `--no-download` is also set. In APT 3.0.4, the missing-archive check occurs before the download-only success path. A zero status means the acquisition requirements for this selected transaction passed; it does not mean package configuration or application startup has been tested.

Run the real installation command afterward. Do not clean the cache, refresh indexes, change pinning, or modify installed packages between the check and installation. Any of those can change the inputs. The real command retains the same strict options and checks again.

## Preserve failure in automation

Use a small wrapper for a fixed, reviewed package set. For example, save the following as `install-offline-tools.sh`:

```sh
#!/bin/sh
exec apt-get --assume-yes --no-download --no-remove \
  -o APT::Get::Fix-Missing=false \
  install jq tree
```

Invoke it with `sudo sh install-offline-tools.sh`. `exec` makes the scheduler observe the APT process's status directly. APT documents zero for normal completion and 100 for errors; treat every nonzero status as failure, including other shell or invocation failures. Avoid `|| true` and pipelines that report only the final logging command's result.

Only use automatic confirmation after reviewing the package set and policy. `--no-remove` blocks removals; it does not freeze versions or prevent ordinary upgrades. Explicit `package=version` selections can constrain top-level packages, while [APT preferences](https://manpages.debian.org/trixie/apt/apt_preferences.5.en.html) determine version priorities more broadly.

## Diagnose a missing-cache failure

The default archive cache is `/var/cache/apt/archives/`. Files under its `partial/` directory are not a finished delivery. A package with the right name but the wrong version or architecture does not satisfy the selected plan.

If you used apt-offline, first import the downloaded bundle with `apt-offline install bundle.zip`. That imports APT data; the separate `apt-get install` operation changes installed packages. Generate any replacement request on the disconnected target so its current state drives dependency selection. See the [apt-offline workflow](https://manpages.debian.org/trixie/apt-offline/apt-offline.8.en.html).

Do not respond to a missing-cache error by running `apt-get clean`. It removes the archives you need to preserve. Instead, investigate whether transfer omitted a dependency, the selected candidate changed, or another process removed cached files. Rebuild the bundle against the target's current state.

Cache availability is also distinct from content authenticity. The [APT archive acquisition implementation](https://salsa.debian.org/apt-team/apt/-/blob/3.0.4/apt-pkg/acquire-item.cc) accepts an existing cache file after a size check in this path. A successful preflight is not an independent cryptographic audit of copied archives. Verify transferred files against trusted package metadata through your delivery process.

## Test the failure condition deliberately

Use a disposable Linux target with the same base image, repositories, and policy as production. Prepare a package that is not already installed, import its complete archive set, and exercise these cases:

| Target condition | Expected result |
| --- | --- |
| Every archive needed by the selected plan is cached | Acquisition check succeeds; real installation can proceed |
| One required application or dependency archive is removed | Strict acquisition check and installation fail |
| Requested version is already installed and needs no changes | Success may require no archives |
| A same-size cached archive has been altered | Size-based availability alone is insufficient evidence of integrity |

The no-op case matters: testing an already-installed package proves little about delivery completeness. Likewise, `--no-download` controls APT's archive acquisition, not arbitrary network access by hooks or package maintainer scripts. Enforce network isolation separately when testing that requirement.

These options and control paths were checked against official documentation and pinned source. No native APT transaction was run on the macOS authoring host; the table is an acceptance procedure to run on Linux, not a report of executed installation tests.
