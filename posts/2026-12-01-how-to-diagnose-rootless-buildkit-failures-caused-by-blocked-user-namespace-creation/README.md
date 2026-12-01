# How to Diagnose Rootless BuildKit Failures Caused by Blocked User-Namespace Creation

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: BuildKit, Linux, Troubleshooting, Security

Description: Locate rootless BuildKit startup failures at the namespace, UID mapping, or container policy layer before changing snapshotters or host security settings.

---

A rootless BuildKit job can fail before it reads a Dockerfile. Messages such as `fork/exec /proc/self/exe: operation not permitted` often send teams toward registry settings, cache permissions, or a different snapshotter. Those changes cannot repair a denied namespace operation during RootlessKit startup.

The useful first question is where startup stopped. RootlessKit creates user and mount namespaces and arranges UID/GID mappings before launching the workload. Its [README](https://github.com/rootless-containers/rootlesskit/blob/v2.3.5/README.md) documents these requirements. The examples below use the deployment model described by **BuildKit v0.26.2** and **RootlessKit v2.3.5**; collect your actual versions alongside the error.

## Capture the failing execution environment

Run diagnostics as the same account and within the same runner container or Pod as the failed process. A successful SSH test on the node does not prove a Pod's security policy permits the operation.

```bash
id
uname -r
rootlesskit --version
buildkitd --version
cat /proc/self/uid_map
cat /proc/self/gid_map
awk '/^(NoNewPrivs|Seccomp):/ {print}' /proc/self/status
```

Save the complete first error and its timestamp. Later messages about a missing BuildKit socket are often consequences of the daemon never starting.

A nonzero `Seccomp` field tells you filtering is active, not which syscall was denied. Likewise, `NoNewPrivs: 1` is context for investigating privileged UID-mapping helpers; it is not proof that every user-namespace operation must fail.

## Read the relevant limits without changing them

These controls differ by kernel and distribution. Report missing files explicitly instead of assuming every Linux host exposes them:

```bash
for key in \
  user/max_user_namespaces \
  kernel/unprivileged_userns_clone \
  kernel/apparmor_restrict_unprivileged_userns
do
  path="/proc/sys/$key"
  if [ -r "$path" ]; then
    printf '%s=' "$key"
    cat "$path"
  else
    printf '%s: unavailable in this environment\n' "$key"
  fi
done
```

`user.max_user_namespaces` limits how many user namespaces can be created per user in the applicable namespace. A positive value is necessary in many deployments but does not establish that capacity remains or that other security checks allow creation. See the [kernel sysctl documentation](https://docs.kernel.org/6.8/admin-guide/sysctl/user.html).

BuildKit documents a startup `no space left on device` error associated with a zero namespace limit. In this context, check namespace capacity before assuming the filesystem is full. Keep the complete error because ENOSPC can have other causes elsewhere in a build.

On Ubuntu, AppArmor can separately restrict unprivileged namespace use. The [Ubuntu 24.04 release notes](https://documentation.ubuntu.com/release-notes/24.04/) explain that an unconfined application can create a namespace yet be denied capabilities within it. Therefore, a successful minimal namespace test does not prove the complete RootlessKit startup sequence will succeed.

## Test the smallest relevant operation

Where your runner policy permits diagnostic commands, try:

```bash
unshare --user --map-root-user id
```

Expected success includes UID 0 **inside the newly created namespace**, not host root privileges. This tests a small self-mapping operation, not a complete subordinate-ID allocation or BuildKit execution environment.

Then exercise RootlessKit itself:

```bash
rootlesskit --debug true
```

This temporary command asks RootlessKit to establish its environment and run `true`; it does not start a persistent builder. Compare its first error with the failed job. A successful minimal command narrows the problem, but the real service may still have different arguments, mounts, networks, or confinement.

| Observation | Next investigation |
| --- | --- |
| `unshare` fails immediately | Namespace support, applicable limits, seccomp, AppArmor, service restrictions |
| RootlessKit reports `newuidmap` or `newgidmap` failure | Helper installation, privileges, subordinate ranges, effective UID |
| RootlessKit succeeds but BuildKit reports an overlay mount failure | Worker storage and snapshotter requirements |
| BuildKit starts but a Dockerfile `RUN` cannot mount `/proc` | Executor process sandbox and outer-container configuration |

## Check mappings independently

For the account that actually starts the daemon:

```bash
command -v newuidmap
command -v newgidmap
account=$(id -un)
account_uid=$(id -u)
awk -F: -v name="$account" -v uid="$account_uid" \
  '$1 == name || $1 == uid {print FILENAME ":" $0}' \
  /etc/subuid /etc/subgid
```

The [subordinate-ID guide](https://rootlesscontaine.rs/getting-started/common/subuid/) describes the required ranges. Missing output needs investigation; it is not permission to append an arbitrary range that might overlap another account. For containerized runners, inspect the files and helper behavior in the relevant environment rather than assuming host account configuration is automatically available inside the container.

## Repair the layer identified by the evidence

Give the platform owner the runner image, node kernel, effective account, exact executable path, policy settings, and timestamped failure. Ask them to correlate AppArmor or seccomp denials with that attempt. Ubuntu documents [application profiles for namespace permission](https://documentation.ubuntu.com/security/security-features/privilege-restriction/apparmor/); a managed runner may instead need a supported build service or an approved runner profile.

Avoid treating `--oci-worker-no-process-sandbox` as a namespace-creation fix. That option changes executor PID isolation later in startup and has documented consequences. Similarly, changing to the native snapshotter addresses storage behavior, not an earlier denied user namespace. The [BuildKit rootless troubleshooting guide](https://github.com/moby/buildkit/blob/v0.26.2/docs/rootless.md) separates these failure classes.

After the targeted correction, repeat the small tests in the same execution context, then start BuildKit and run a minimal build. Record both results so the next investigation begins with evidence of which layer actually works.
