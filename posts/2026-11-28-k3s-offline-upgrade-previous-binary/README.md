# How to Diagnose an Offline K3s Upgrade That Still Starts the Previous Binary

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: k3s, Kubernetes, Upgrade, Linux, Troubleshooting

Description: Compare the staged K3s executable, systemd ExecStart path, and running process to find why an offline upgrade still reports the previous version.

You copied a new K3s binary, ran the offline installer, and restarted the service, but the node still reports the old release. Before repeating the upgrade, identify which executable each observation describes. Your shell, systemd, and an already-running process can refer to different files.

This procedure assumes Linux and systemd with a conventional binary installation. For package-managed or immutable hosts, use the platform's supported deployment mechanism after identifying the mismatch. Examples use the server service `k3s`; substitute `k3s-agent` or a custom unit name as appropriate.

## Compare the downloaded and installed files

On the affected node, start with explicit paths:

```bash
type -a k3s
command -v k3s
sudo /var/tmp/k3s-new --version
sudo /usr/local/bin/k3s --version
sudo sha256sum /var/tmp/k3s-new /usr/local/bin/k3s
```

Here `/var/tmp/k3s-new` is the verified target binary for this node's architecture. Compare its checksum with the release checksum acquired through your artifact process. A filename or transfer directory named after the new version does not establish which bytes it contains.

The default path is only a hypothesis. A second binary under `/usr/bin`, a symlink, or a custom installation directory can explain why `k3s --version` disagrees with the service. The [installer source](https://github.com/k3s-io/k3s/blob/main/install.sh) exposes `INSTALL_K3S_BIN_DIR` and normally installs under `/usr/local/bin`.

## Inspect the unit systemd actually loaded

Read both the unit files and loaded properties:

```bash
service=k3s
sudo systemctl cat "$service"
sudo systemctl show "$service" \
  -p FragmentPath -p DropInPaths -p ExecStart -p MainPID
```

`systemctl cat` shows the backing unit and drop-ins; `systemctl show` exposes manager properties. The [systemctl documentation](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html) distinguishes these views. After editing a unit, a missing daemon reload can leave the manager using its previous definition.

Follow the executable path shown in `ExecStart`, including any wrapper script or symlink. Compare that file with your staged binary. Preserve the existing server/agent arguments, environment file, and K3s configuration. Redact tokens before sharing unit output.

Setting `INSTALL_K3S_VERSION` while also setting `INSTALL_K3S_SKIP_DOWNLOAD=true` does not fetch or replace the local executable with that release. Skip-download deliberately uses the binary already installed. Likewise, copying a new file to `/var/tmp` does not change `ExecStart`.

## Inspect the running executable

Read the service's main PID, then compare its executable with the active path:

```bash
set -euo pipefail
service=k3s
pid=$(sudo systemctl show "$service" -p MainPID --value)
test "$pid" -gt 0
sudo readlink "/proc/$pid/exe"
sudo sha256sum "/proc/$pid/exe" /usr/local/bin/k3s
sudo journalctl -u "$service" --since '30 minutes ago' --no-pager
```

Replace `/usr/local/bin/k3s` with the path established in the previous step. Linux exposes the process executable through `/proc/PID/exe`, as documented in the [proc filesystem reference](https://docs.kernel.org/filesystems/proc.html). Replacing a pathname does not itself restart an existing process. A deleted executable annotation or different hashes can reveal an old process still using the previous file.

If the unit uses a wrapper, inspect the K3s child process as well; the main PID may describe the wrapper. If the process exits while collecting evidence, reread the PID rather than treating a vanished `/proc` path as an image corruption problem.

Use the journal's startup version and the node's reported kubelet version to corroborate the process evidence. A local CLI invocation reports the file it executes, not the already-running cluster service.

## Correct the identified path during maintenance

The [manual upgrade documentation](https://docs.k3s.io/upgrades/manual) requires servers first, one at a time, then agents. Confirm backups, an allowed version-skew path, and workload evacuation needs. Stage the target release's system images before the new binary starts.

For a conventional installation where you have confirmed the active path is `/usr/local/bin/k3s`, the binary replacement step can be:

```bash
set -euo pipefail
service=k3s
sudo systemctl stop "$service"
sudo install -o root -g root -m 0755 /var/tmp/k3s-new /usr/local/bin/k3s
sudo /usr/local/bin/k3s --version
sudo systemctl start "$service"
```

Use the confirmed path, not this default blindly. Restore the appropriate SELinux file context when required by the host policy. If a command fails after stopping the service, fix the cause and deliberately restore service operation; do not proceed to other nodes.

A binary-only replacement does not require changing the unit. If you corrected unit files or drop-ins, run `sudo systemctl daemon-reload` before starting the service. Re-running the installer is another option, but the [configuration guide](https://docs.k3s.io/installation/configuration) requires preserving the original installation arguments and environment settings.

Finally, repeat the explicit-path and process checks, then inspect node readiness and system Pods. If the new process version is correct but workloads fail to pull images, continue with image staging diagnosis. If the service still launches the old file, revisit the loaded unit, wrapper, symlink target, or external configuration manager that may be restoring it.
