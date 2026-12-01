# How to Make APT Update Jobs Return a Failure When Any Repository Refresh Fails

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: APT, Debian, Automation, Troubleshooting

Description: Make Debian APT refresh jobs fail on transient repository errors, preserve the exit status through logging, and gate installation or success reporting on the completed refresh.

A scheduled `apt-get update` can print a failed-download warning while the job reports success. Existing package indexes may remain available, so a later installation can proceed using information that was not refreshed. A second trap appears when the job pipes output into `tee`: the shell can report the logger's success instead of APT's failure.

Handle both layers. Tell APT to reject transient update errors, then preserve that outcome through the surrounding shell and scheduler. These examples target Debian 13 trixie with APT 3.0.4.

## Enable strict update errors

Use:

```bash
sudo apt-get --error-on=any update
```

The option makes update fail on errors including transient ones. `apt-get` documents zero for normal completion and decimal `100` for errors. Jobs should generally treat every nonzero exit as failure, since launch problems or signals can produce other statuses. [Debian apt-get manual](https://manpages.debian.org/trixie/apt/apt-get.8.en.html).

APT 3.0.4 defaults to the `persistent` update error mode. Its acquisition code distinguishes transient network errors from other failures; in `any` mode, a transient error also marks the update as failed. This explains why searching only for lines beginning with `E:` is a poor substitute for selecting the right mode. [Versioned update implementation](https://salsa.debian.org/apt-team/apt/-/blob/3.0.4/apt-pkg/update.cc).

The equivalent configuration form is:

```bash
sudo apt-get -o APT::Update::Error-Mode=any update
```

The [command-line implementation](https://salsa.debian.org/apt-team/apt/-/blob/3.0.4/apt-private/private-cmndline.cc) maps `--error-on` to that setting. Prefer the explicit flag in the job so its behavior is visible during review. For an older distribution, verify support in its installed manual and package version; acceptance of an arbitrary `-o` setting alone does not establish that the implementation uses it.

## Keep the wrapper small

If the scheduler already records standard output and standard error, save this as `apt-refresh-strict` in your working directory:

```bash
#!/bin/sh
exec /usr/bin/apt-get --error-on=any \
  -o Acquire::Retries=3 update
```

Install it on the target Debian host:

```bash
sudo install -o root -g root -m 0755 apt-refresh-strict \
  /usr/local/sbin/apt-refresh-strict
sudo /usr/local/sbin/apt-refresh-strict
```

`exec` replaces the wrapper with APT, preserving its exit status without a later `echo` or cleanup command overwriting it. Configure the scheduler to run this executable as root, or use the existing approved privilege mechanism.

`Acquire::Retries=3` permits a bounded number of retries for failed downloads. It does not turn a remaining failure into success. A recovered download can complete normally; a download still reported as failed after acquisition should fail this strict job. See [APT's retry setting](https://manpages.debian.org/trixie/apt/apt.conf.5.en.html).

## Preserve failure when saving a separate log

This common command is insufficient in a shell using default pipeline behavior:

```bash
sudo apt-get --error-on=any update 2>&1 | tee apt-update.log
```

The pipeline can return `tee`'s zero status even when APT returned `100`. Bash's `pipefail` prevents that loss, and `PIPESTATUS` lets you preserve APT's exact status while also detecting a logging failure. These features are described in the [Bash manual](https://manpages.debian.org/trixie/bash/bash.1.en.html).

If a separate file is required, use this Bash version instead of the earlier wrapper and install it under the same path:

```bash
#!/bin/bash
set -u -o pipefail

/usr/bin/apt-get --error-on=any \
  -o Acquire::Retries=3 update 2>&1 | \
  /usr/bin/tee /var/log/apt/strict-update.log
pipeline_status=("${PIPESTATUS[@]}")

if (( pipeline_status[0] != 0 )); then
  exit "${pipeline_status[0]}"
fi
exit "${pipeline_status[1]}"
```

The target Debian host must have `/var/log/apt` available to the root-run job. This example replaces the log on each invocation; arrange retention separately if historical files are required.

Capture `PIPESTATUS` immediately after the pipeline because another command replaces it. The script intentionally handles exits explicitly instead of enabling `set -e` before it has saved those values. Use Bash for this variant; do not invoke it with `sh`.

## Gate the next operation on completion

For an installation job, make successful refresh a dependency:

```bash
sudo /usr/local/sbin/apt-refresh-strict && \
  sudo apt-get install --yes ca-certificates
```

Replace the package with the one your job actually needs. The second command will not run when refresh fails. Avoid appending `|| true`, ignoring the step's result in CI configuration, or recording a success timestamp unconditionally afterward.

Do not use `APT::Update::Post-Invoke-Success` as proof that every repository refreshed. In the reviewed APT 3.0.4 code, that hook runs when at least one acquisition item succeeded, even if another failed. Put whole-job success reporting after the strict process exits zero.

## Verify the scheduler's interpretation

On a disposable Debian test instance, check three outcomes before deploying the wrapper:

| Condition | Expected job outcome |
| --- | --- |
| All required configured sources refresh | Success |
| One source remains unreachable while another succeeds | Nonzero exit; dependent installation skipped |
| APT succeeds but the separate log cannot be written | Nonzero exit from the Bash logging wrapper |

Restore the test source after the failure check. Do not automatically disable an unreachable repository to make the job green. Investigate its DNS, proxy, TLS, signature, or metadata error using the captured output.

A failed refresh is not an atomic rollback. Some repositories may already have updated their indexes while another failed. Stop dependent work, but do not assume the local index set reverted to its previous state.

Strict mode concerns acquisition errors, not every warning, and it only evaluates the enabled sources and requested indexes. A zero exit does not certify that a mirror publishes the newest possible packages.

Validation reviewed the APT 3.0.4 source and exercised shell exit propagation with controlled subprocess statuses, including logging failures. Those shell checks did not simulate APT acquisition; native APT was not executed on the macOS authoring host.
