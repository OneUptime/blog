# How to Restore Blackbox ICMP Socket Permissions After a Linux Upgrade

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Blackbox Exporter, Linux, ICMP, Synthetic Monitoring, SRE

Description: Restore Prometheus Blackbox Exporter ICMP socket permissions after Linux upgrades using systemd AmbientCapabilities, ping_group_range, and Kubernetes sysctls.

You finish a routine `apt upgrade`, `dnf upgrade`, or kernel reboot on your monitoring host, and two minutes later every ICMP probe from Prometheus Blackbox Exporter drops to `probe_success 0` at the exact same second. HTTP, TCP, and DNS probes on the same host keep passing. Nothing changed in `blackbox.yml`, firewalls did not move, and `ping 8.8.8.8` from your shell still works.

When you query the exporter's debug endpoint, every ICMP probe fails in roughly one millisecond with:

```text
level=ERROR source=icmp.go:180 msg="Error listening to socket" module=icmp_ipv4 target=10.0.1.10 err="listen ip4:icmp 0.0.0.0: socket: operation not permitted"
```

Most teams run `sudo setcap cap_net_raw+ep /usr/bin/prometheus-blackbox-exporter` again, watch graphs turn green, and move on - until the next package upgrade wipes the capability again, or a distro hardening update enables `NoNewPrivileges=yes` and makes `setcap` silently stop working altogether.

This guide traces how `blackbox_exporter` (`v0.30.0`) actually opens ICMP sockets in Go, explains all five Linux and Kubernetes upgrade regressions that break ICMP permissions, gives you a 60-second diagnostic script that reads `/proc/<pid>/status` directly, and walks through permanent, upgrade-safe fixes plus Prometheus alerts that separate exporter permission loss from real network outages.

## How Blackbox Exporter Opens ICMP Sockets (`prober/icmp.go` in `v0.30.0`)

A common misconception is that Blackbox Exporter always tries raw sockets first or checks `geteuid() == 0` upfront. Reading [`prober/icmp.go` in `v0.30.0`](https://github.com/prometheus/blackbox_exporter/blob/v0.30.0/prober/icmp.go) shows the opposite: on Linux and macOS (`runtime.GOOS == "linux" || runtime.GOOS == "darwin"`), `ProbeICMP` tries **unprivileged ICMP datagram sockets first** unless IPv4 `dont_fragment: true` is set, and falls back to **privileged raw sockets** only when unprivileged socket creation fails.

```mermaid
flowchart TD
    A["ProbeICMP starts (prober/icmp.go v0.30.0)"] --> B["chooseProtocol resolves target IP"]
    B -->|DNS error| B_ERR["Return false: probe_ip_protocol=0, setup=0"]
    B -->|Resolved IPv4 or IPv6| C{"Is target IPv4 with dont_fragment: true?"}

    C -->|"Yes: lines 146-166"| D["Skip unprivileged socket: call net.ListenPacket ip4:icmp (SOCK_RAW)"]
    D -->|CAP_NET_RAW present| OK_RAW["ipv4.NewRawConn succeeds: record setup duration and send echo"]
    D -->|EPERM| ERR_DF["Log ERROR: listen ip4:icmp 0.0.0.0: socket: operation not permitted"]

    C -->|"No: default IPv4 or any IPv6"| E["Try unprivileged icmp.ListenPacket udp4 or udp6 (SOCK_DGRAM)"]
    E -->|GID inside net.ipv4.ping_group_range| OK_DGRAM["privileged=false: record setup duration and send echo"]
    E -->|"EACCES: socket permission denied"| F["Log DEBUG: Unable to do unprivileged listen on socket, will attempt privileged"]
    F --> G["Fallback: icmp.ListenPacket ip4:icmp or ip6:ipv6-icmp (SOCK_RAW)"]
    G -->|CAP_NET_RAW present| OK_FALLBACK["privileged=true: record setup duration and send echo"]
    G -->|EPERM| ERR_BOTH["Log ERROR: listen ip4:icmp or ip6:ipv6-icmp: socket: operation not permitted"]

    ERR_DF --> METRIC_ZERO["Return false BEFORE line 224: probe_success=0, probe_ip_protocol>0, setup=0"]
    ERR_BOTH --> METRIC_ZERO
```

Three source-level details matter immediately when debugging an upgrade regression:

1. **Unprivileged ICMP uses `SOCK_DGRAM`, not UDP.** In `golang.org/x/net/icmp`, passing `"udp4"` or `"udp6"` to `icmp.ListenPacket` calls `socket(AF_INET, SOCK_DGRAM, IPPROTO_ICMP)` or `socket(AF_INET6, SOCK_DGRAM, IPPROTO_ICMPV6)`. In Linux `net/ipv4/ping.c` (`ping_init_sock`), the kernel checks whether the process's effective GID or any supplementary GID falls inside `net.ipv4.ping_group_range` - and despite the `ipv4` sysctl name, `ping_init_sock` applies that exact range check to **both IPv4 (`AF_INET`) and IPv6 (`AF_INET6`)** ping sockets. When no GID matches, the kernel returns `-EACCES` (`socket: permission denied`).
2. **Journal logs hide the first failure at default log level.** In `v0.30.0`, the failed unprivileged attempt is logged at `level=DEBUG` (`prober/icmp.go:119` for IPv6, `prober/icmp.go:171` for IPv4), while the failed raw fallback is logged at `level=ERROR` (`prober/icmp.go:128`, `prober/icmp.go:180`). With the default `--log.prober=info`, `journalctl` only shows `listen ip4:icmp 0.0.0.0: socket: operation not permitted`. Hitting `/probe?target=...&module=...&debug=true` exposes both attempts.
3. **Only IPv4 `dont_fragment: true` strictly requires `CAP_NET_RAW`.** Every other ICMP option in [`CONFIGURATION.md` (`v0.30.0`)](https://github.com/prometheus/blackbox_exporter/blob/v0.30.0/CONFIGURATION.md) - including custom `ttl`, `payload_size`, and `source_ip_address` - works over unprivileged `udp4`/`udp6` sockets.

| `blackbox.yml` ICMP option | Default (`v0.30.0`) | Works with `net.ipv4.ping_group_range`? | Requires `CAP_NET_RAW`? | Behavior in `prober/icmp.go` (`v0.30.0`) |
| :--- | :--- | :--- | :--- | :--- |
| `preferred_ip_protocol` | `"ip6"` | Yes (IPv4 and IPv6) | No | Controls `udp6`/`ip6:ipv6-icmp` vs `udp4`/`ip4:icmp` selection |
| `ip_protocol_fallback` | `true` | Yes | No | Falls back between AAAA and A records before socket creation |
| `source_ip_address` | `""` (`0.0.0.0` / `::`) | Yes | No | Passed to `icmp.ListenPacket` bind address for both socket types |
| `payload_size` | `0` (28-byte default string) | Yes | No | Allocates ICMP echo data buffer in userspace |
| `ttl` | `64` (range `0..255`) | Yes | No | Calls `SetTTL(ttl)` / `SetHopLimit(ttl)` on `icmpConn` (both unprivileged and non-DF raw sockets, lines 228-239) |
| `dont_fragment` | `false` | **No** (for IPv4) | **Yes** (for IPv4) | Skips `udp4` completely and opens `net.ListenPacket("ip4:icmp", ...)` + `ipv4.NewRawConn` (lines 146-166) |

## Live Verification: Exact Debug Logs and Metric Signatures

Running the official `blackbox_exporter v0.30.0` binary locally (verified live on `darwin/arm64` without root, where unprivileged `udp4`/`udp6` sockets are permitted by the OS while `dont_fragment: true` forces raw `ip4:icmp` and triggers the exact `EPERM` socket-creation failure) confirms both the `ttl` behavior and the failure metrics.

First, validate the ICMP module definitions:

```yaml
# blackbox.yml
modules:
  icmp_ipv4:
    prober: icmp
    timeout: 5s
    icmp:
      preferred_ip_protocol: "ip4"
      ip_protocol_fallback: false

  icmp_ipv6:
    prober: icmp
    timeout: 5s
    icmp:
      preferred_ip_protocol: "ip6"
      ip_protocol_fallback: false

  icmp_ttl:
    prober: icmp
    timeout: 5s
    icmp:
      preferred_ip_protocol: "ip4"
      ip_protocol_fallback: false
      ttl: 32
      payload_size: 56

  icmp_dont_fragment:
    prober: icmp
    timeout: 5s
    icmp:
      preferred_ip_protocol: "ip4"
      ip_protocol_fallback: false
      dont_fragment: true
      payload_size: 1472
```

```bash
blackbox_exporter --config.file=blackbox.yml --config.check
```

Probing `127.0.0.1` with `module=icmp_ttl&debug=true` confirms that `ttl: 32` and `payload_size: 56` succeed on an unprivileged socket without `CAP_NET_RAW`:

```text
time=2026-12-07T08:29:54.224Z level=DEBUG source=icmp.go:101 msg="Creating socket" module=icmp_ttl target=127.0.0.1
time=2026-12-07T08:29:54.224Z level=DEBUG source=icmp.go:232 msg="Setting TTL (IPv4 unprivileged)" module=icmp_ttl target=127.0.0.1 ttl=32
time=2026-12-07T08:29:54.224Z level=DEBUG source=icmp.go:364 msg="Found matching reply packet" module=icmp_ttl target=127.0.0.1
time=2026-12-07T08:29:54.224Z level=DEBUG source=handler.go:143 msg="Probe succeeded" module=icmp_ttl target=127.0.0.1 duration_seconds=0.000337833
```

Now compare that with probing `127.0.0.1` with `module=icmp_dont_fragment&debug=true` without raw-socket privileges:

```text
Logs for the probe:
time=2026-12-07T08:29:54.235Z level=DEBUG source=utils.go:74 msg="Resolved target address" module=icmp_dont_fragment target=127.0.0.1 ip=127.0.0.1
time=2026-12-07T08:29:54.235Z level=DEBUG source=icmp.go:101 msg="Creating socket" module=icmp_dont_fragment target=127.0.0.1
time=2026-12-07T08:29:54.236Z level=ERROR source=icmp.go:151 msg="Error listening to socket" module=icmp_dont_fragment target=127.0.0.1 err="listen ip4:icmp 0.0.0.0: socket: operation not permitted"
time=2026-12-07T08:29:54.236Z level=ERROR source=handler.go:145 msg="Probe failed" module=icmp_dont_fragment target=127.0.0.1 duration_seconds=0.00165025

Metrics that would have been returned:
probe_dns_lookup_time_seconds 1.3125e-05
probe_duration_seconds 0.00165025
probe_icmp_duration_seconds{phase="resolve"} 1.3125e-05
probe_icmp_duration_seconds{phase="rtt"} 0
probe_icmp_duration_seconds{phase="setup"} 0
probe_ip_addr_hash 3.668918509e+09
probe_ip_protocol 4
probe_success 0
probe_timeout_seconds 5
```

On Linux when **both** `net.ipv4.ping_group_range` and `CAP_NET_RAW` fail for a standard `icmp_ipv4` module (`dont_fragment: false`), `prober/icmp.go` lines 169-182 produce the two-step sequence:

```text
level=DEBUG source=icmp.go:101 msg="Creating socket" module=icmp_ipv4 target=10.0.1.10
level=DEBUG source=icmp.go:171 msg="Unable to do unprivileged listen on socket, will attempt privileged" module=icmp_ipv4 target=10.0.1.10 err="socket: permission denied"
level=ERROR source=icmp.go:180 msg="Error listening to socket" module=icmp_ipv4 target=10.0.1.10 err="listen ip4:icmp 0.0.0.0: socket: operation not permitted"
level=ERROR source=handler.go:145 msg="Probe failed" module=icmp_ipv4 target=10.0.1.10 duration_seconds=0.000412
```

Notice the metric fingerprint across all four ICMP outcomes (verified against live `v0.30.0` probes and `prober/icmp.go` / `prober/utils.go`):

| Probe scenario | `probe_success` | `probe_ip_protocol` | `probe_icmp_duration_seconds{phase="setup"}` | `probe_icmp_duration_seconds{phase="rtt"}` | `probe_icmp_reply_hop_limit` | Typical `probe_duration_seconds` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Healthy ICMP probe | `1` | `4` or `6` | `> 0` | `> 0` | Present (e.g. `64`) | Target RTT |
| **Socket permission failure (`EACCES`/`EPERM`)** | `0` | **`4` or `6`** | **`0` (exact zero)** | `0` | Absent | `< 0.005s` |
| DNS resolution failure | `0` | **`0`** | `0` | `0` | Absent | DNS failure time |
| Real target or firewall timeout | `0` | `4` or `6` | **`> 0`** | `0` | Absent | Near `probe_timeout_seconds` |

Because `ProbeICMP` pre-registers `probe_icmp_duration_seconds{phase="setup"}` at zero (lines 78-80) and returns before recording setup elapsed time (line 224) whenever socket creation fails, the combination `probe_success == 0`, `probe_ip_protocol > 0`, and `probe_icmp_duration_seconds{phase="setup"} == 0` cleanly distinguishes ICMP socket permission failures from both DNS outages and real network timeouts.

## Why Linux Upgrades Break Blackbox ICMP Permissions (5 Root Causes)

An upgrade does not randomly corrupt sockets - one of five concrete OS or runtime mechanisms removes or blocks the permission path you relied on before the upgrade.

| # | Upgrade regression | What actually changed | Host or `/proc/<pid>/status` evidence | Permanent upgrade-safe fix |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **Package or binary upgrade strips `setcap`** | `apt`, `dnf`, `rpm`, or `tar` replaces the executable inode, erasing the `security.capability` xattr. On Debian/Ubuntu, [`prometheus-blackbox-exporter.postinst`](https://salsa.debian.org/go-team/packages/prometheus-blackbox-exporter/-/blob/debian/sid/debian/prometheus-blackbox-exporter.postinst) also runs `setcap cap_net_raw-epi` whenever debconf `want_cap_net_raw` is `false`. | `getcap` returns empty; `CapEff` bit 13 (`0x2000`) is `0`; `CapAmb` is `0`. | Move privileges to a systemd drop-in (`AmbientCapabilities=CAP_NET_RAW`) or `sysctl.d`, instead of manual `setcap`. |
| 2 | **Systemd hardening enables `NoNewPrivileges=yes`** | A distro unit update or security baseline adds `NoNewPrivileges=yes`, `DynamicUser=yes` (which implicitly locks `NoNewPrivileges=yes`), `PrivateUsers=yes`, or drops `CAP_NET_RAW` from `CapabilityBoundingSet=`. | `getcap` STILL shows `cap_net_raw=ep`, yet `NoNewPrivs: 1` and `CapEff: 0000000000000000` (or `CapBnd` lacks `0x2000`, or `PrivateUsers=yes`). | Use `AmbientCapabilities=CAP_NET_RAW` + `CapabilityBoundingSet=CAP_NET_RAW` with `PrivateUsers=no` in a drop-in override. |
| 3 | **Kernel or `sysctl.d` upgrade resets `net.ipv4.ping_group_range`** | Kernel default is `1 0` (unprivileged ping disabled for every group, including root). A distro upgrade can overwrite `/usr/lib/sysctl.d/*.conf`, change precedence, or leave the `prometheus` / `blackbox_exporter` GID outside the range. | `/proc/sys/net/ipv4/ping_group_range` is `1 0`, or process `EGid`/`Groups` do not fall within `[min, max]`. | Persist `net.ipv4.ping_group_range` in `/etc/sysctl.d/99-blackbox-icmp.conf` (highest priority under `sysctl.d(5)`). |
| 4 | **SELinux or AppArmor policy tightens after OS upgrade** | RHEL/Rocky/Alma/Fedora SELinux policy updates deny `icmp_socket` (`SOCK_DGRAM`) or `rawip_socket` (`SOCK_RAW`) creation/bind for the service domain; Ubuntu AppArmor profiles can deny `network raw` or `network inet dgram`. | `ausearch -m AVC` shows `denied { create }` with `tclass=icmp_socket` or `tclass=rawip_socket`, or `dmesg` shows `apparmor="DENIED"`. | Install a minimal scoped SELinux policy module (`.pp`) or AppArmor local override under `/etc/apparmor.d/local/`. |
| 5 | **Container runtime or Kubernetes upgrade enforces Pod Security Standards** | Upgrading containerd/CRI-O/Kubernetes or enabling `restricted` Pod Security Admission enforces `allowPrivilegeEscalation: false` (equivalent to `NoNewPrivs=1`, blocking file caps) and `capabilities.drop: ["ALL"]`; adding `NET_RAW` with `runAsNonRoot: true` also leaves `CapEff` at `0` because Kubernetes does not set ambient capabilities. | Pod fails admission if `NET_RAW` is added under `baseline`/`restricted`, or `CapEff` is `0` inside the container even when `CapBnd` includes `0x2000`. | Use the Kubernetes safe sysctl `net.ipv4.ping_group_range` in `PodSecurityContext` (passes `restricted` PSS) unless `dont_fragment` or `hostNetwork: true` requires `NET_RAW`. |

### Why `setcap` Fails Under `NoNewPrivileges=yes` While `AmbientCapabilities=CAP_NET_RAW` Succeeds

This is the regression that catches experienced Linux engineers off guard. You inspect the binary after an upgrade, see `getcap /usr/bin/prometheus-blackbox-exporter` still reporting `cap_net_raw=ep`, restart the service, and ICMP still fails with `operation not permitted`.

The explanation lives in Linux [`capabilities(7)`](https://man7.org/linux/man-pages/man7/capabilities.7.html) and systemd's execution sequence ([`systemd.exec(5)`](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html)):

```mermaid
flowchart LR
    subgraph Broken["Fragile: manual setcap + hardened systemd unit"]
        direction TB
        B1["Binary on disk: setcap cap_net_raw+ep"] --> B2["Package upgrade replaces inode OR postinst strips xattr"]
        B2 --> B3["Even if xattr remains: systemd calls prctl PR_SET_NO_NEW_PRIVS"]
        B3 --> B4["execve ignores file capability F_permitted under NO_NEW_PRIVS"]
        B4 --> B5["Blackbox starts with CapEff=0000000000000000: ICMP fails"]
    end

    subgraph Fixed["Upgrade-safe: systemd AmbientCapabilities drop-in"]
        direction TB
        F1["/etc/systemd/system/...service.d/icmp.conf"] --> F2["systemd raises CAP_NET_RAW in CapInh and CapAmb BEFORE PR_SET_NO_NEW_PRIVS"]
        F2 --> F3["systemd sets NoNewPrivileges=yes, then calls execve"]
        F3 --> F4["Kernel propagates CapAmb into CapPrm and CapEff across execve"]
        F4 --> F5["Blackbox starts with CapEff=0000000000002000: survives every upgrade"]
    end
```

In systemd's `exec-invoke.c`, `capability_ambient_set_apply()` runs **before** `proc_set_nnp()` (`PR_SET_NO_NEW_PRIVS`) and **before** `execve()`. Under Linux kernel capability transformation rules (`capabilities(7)`), [`PR_SET_NO_NEW_PRIVS`](https://docs.kernel.org/userspace-api/no_new_privs.html) blocks a process from gaining new privileges from file capabilities (`F(permitted)`) during `execve()`, **but it does not strip ambient capabilities (`P(ambient)`) already held by the process**. Those ambient capabilities copy directly into `P'(permitted)` and `P'(effective)` of the new `blackbox_exporter` process.

Watch out for two related systemd traps:

- **`DynamicUser=yes`** implicitly enables `NoNewPrivileges=yes` (and cannot be disabled), which breaks `setcap` on disk, though `AmbientCapabilities=CAP_NET_RAW` still works.
- **`PrivateUsers=yes`** places the service inside a new user namespace. Even with `AmbientCapabilities=CAP_NET_RAW`, a capability inside a private user namespace does **not** grant `CAP_NET_RAW` against the host's initial network namespace (`init_net`), so raw socket creation still returns `EPERM`. Keep `PrivateUsers=no` if you rely on raw ICMP sockets.

## 60-Second Linux Diagnostic Workflow

Before editing configs, pinpoint the exact failing layer in one pass.

```mermaid
flowchart TD
    S["All ICMP probes fail: probe_success=0, probe_ip_protocol>0, setup=0"] --> Q1{"Read /proc/{pid}/status: is CapEff bit 13 (0x2000) set?"}
    Q1 -->|Yes| Q_MAC{"Still getting EACCES or EPERM on /probe?debug=true?"}
    Q_MAC -->|Yes| FIX_MAC["Check PrivateUsers=yes, RestrictAddressFamilies, SELinux AVC, or AppArmor denials"]
    Q_MAC -->|No| DONE["Permissions OK: check routing or firewall"]

    Q1 -->|No| Q2{"Is process EGid or any supplementary GID in net.ipv4.ping_group_range?"}
    Q2 -->|Yes| Q_DF{"Does the failing IPv4 module set dont_fragment: true?"}
    Q_DF -->|Yes| FIX_AMB["dont_fragment requires CAP_NET_RAW: add systemd AmbientCapabilities=CAP_NET_RAW drop-in"]
    Q_DF -->|No| FIX_MAC

    Q2 -->|No| Q3{"Does getcap show cap_net_raw on binary AND NoNewPrivs=1?"}
    Q3 -->|Yes| FIX_NNP["NoNewPrivileges blocked setcap: replace setcap with systemd AmbientCapabilities drop-in"]
    Q3 -->|No| Q4{"Is CapBnd missing bit 13 (0x2000)?"}
    Q4 -->|Yes| FIX_BND["CapabilityBoundingSet or container runtime dropped NET_RAW: re-allow CAP_NET_RAW or use ping_group_range"]
    Q4 -->|No| FIX_CHOOSE["Upgrade wiped setcap and kernel ping_group_range is closed: apply systemd drop-in or /etc/sysctl.d fix"]
```

### Copy-Pasteable Diagnostic Script (`diagnose-blackbox-icmp.sh`)

Run this script on the Linux host running Blackbox Exporter. It inspects `/proc/<pid>/status` directly, decodes bit 13 (`CAP_NET_RAW`, hex mask `0x2000`) without requiring `libcap` helpers, checks both effective and supplementary GIDs against `net.ipv4.ping_group_range`, prints systemd hardening properties, checks SELinux/AppArmor context, and runs a live loopback debug probe.

```bash
#!/usr/bin/env bash
set -euo pipefail

# Usage: sudo ./diagnose-blackbox-icmp.sh [service_name] [blackbox_url] [icmp_module]
SERVICE="${1:-prometheus-blackbox-exporter}"
BB_URL="${2:-http://127.0.0.1:9115}"
MODULE="${3:-icmp}"

has_cap_net_raw() {
  # CAP_NET_RAW is bit 13 (1 << 13 = 0x2000) in include/uapi/linux/capability.h
  local hex="${1:-0}"
  local low4="${hex}"
  if (( ${#hex} > 4 )); then
    low4="${hex: -4}"
  fi
  (( (16#${low4} & 0x2000) != 0 ))
}

read_status_field() {
  local pid="$1"
  local key="$2"
  awk -v k="${key}:" '$1 == k { $1=""; sub(/^[ \t]+/, ""); print; exit }' "/proc/${pid}/status"
}

echo "=== 1. Locate running Blackbox Exporter process ==="
PID=""
if command -v systemctl >/dev/null 2>&1; then
  PID="$(systemctl show -p MainPID --value "${SERVICE}" 2>/dev/null || true)"
fi
if [[ -z "${PID}" || "${PID}" == "0" ]]; then
  PID="$(pgrep -n -f '^([^[:space:]]*/)?(prometheus-)?blackbox[_-]exporter([[:space:]]|$)' || true)"
fi
if [[ -z "${PID}" || ! -r "/proc/${PID}/status" ]]; then
  echo "ERROR: Could not locate a readable /proc/<pid>/status for '${SERVICE}'." >&2
  exit 1
fi

BIN_PATH="$(readlink -f "/proc/${PID}/exe" 2>/dev/null || echo "unknown")"
echo "Service:     ${SERVICE}"
echo "PID:         ${PID}"
echo "Binary:      ${BIN_PATH}"

echo ""
echo "=== 2. Process credentials, capabilities, and NoNewPrivs ==="
UID_LINE="$(read_status_field "${PID}" "Uid")"
GID_LINE="$(read_status_field "${PID}" "Gid")"
GROUPS_LINE="$(read_status_field "${PID}" "Groups")"
NNP="$(read_status_field "${PID}" "NoNewPrivs")"
CAP_INH="$(read_status_field "${PID}" "CapInh")"
CAP_PRM="$(read_status_field "${PID}" "CapPrm")"
CAP_EFF="$(read_status_field "${PID}" "CapEff")"
CAP_BND="$(read_status_field "${PID}" "CapBnd")"
CAP_AMB="$(read_status_field "${PID}" "CapAmb")"

PROC_EUID="$(awk '{print $2}' <<< "${UID_LINE}")"
PROC_EGID="$(awk '{print $2}' <<< "${GID_LINE}")"

printf 'EUid=%s  EGid=%s  Groups=[%s]\n' "${PROC_EUID}" "${PROC_EGID}" "${GROUPS_LINE}"
printf 'NoNewPrivs=%s\n' "${NNP:-unknown}"
printf 'CapInh=%s  CapPrm=%s  CapEff=%s\n' "${CAP_INH}" "${CAP_PRM}" "${CAP_EFF}"
printf 'CapBnd=%s  CapAmb=%s\n' "${CAP_BND}" "${CAP_AMB}"

RAW_CAP_OK=0
if has_cap_net_raw "${CAP_EFF}"; then
  echo "CAP_NET_RAW in CapEff (bit 13 / 0x2000): YES"
  RAW_CAP_OK=1
else
  echo "CAP_NET_RAW in CapEff (bit 13 / 0x2000): NO"
fi

if has_cap_net_raw "${CAP_BND}"; then
  echo "CAP_NET_RAW in CapBnd (bounding set):    YES"
else
  echo "CAP_NET_RAW in CapBnd (bounding set):    NO (dropped by CapabilityBoundingSet or container runtime)"
fi

if has_cap_net_raw "${CAP_AMB}"; then
  echo "CAP_NET_RAW in CapAmb (ambient set):     YES"
else
  echo "CAP_NET_RAW in CapAmb (ambient set):     NO"
fi

echo ""
echo "=== 3. Binary file capabilities (getcap) ==="
FILE_CAPS=""
if command -v getcap >/dev/null 2>&1 && [[ -e "${BIN_PATH}" ]]; then
  FILE_CAPS="$(getcap "${BIN_PATH}" 2>/dev/null || true)"
  if [[ -n "${FILE_CAPS}" ]]; then
    echo "getcap: ${FILE_CAPS}"
  else
    echo "getcap: (none) - security.capability xattr missing or stripped on upgrade"
  fi
else
  echo "getcap not installed or binary path unreadable"
fi

if [[ "${FILE_CAPS}" == *"cap_net_raw"* && "${NNP}" == "1" && "${RAW_CAP_OK}" -eq 0 ]]; then
  echo "DIAGNOSIS: File capability cap_net_raw is set on disk, but NoNewPrivs=1 prevented execve() from granting it."
fi

echo ""
echo "=== 4. Kernel unprivileged ping_group_range check (IPv4 + IPv6) ==="
PING_RANGE_OK=0
if [[ -r /proc/sys/net/ipv4/ping_group_range ]]; then
  read -r PING_MIN PING_MAX < /proc/sys/net/ipv4/ping_group_range
  echo "net.ipv4.ping_group_range = ${PING_MIN} ${PING_MAX}"
  if (( PING_MIN > PING_MAX )); then
    echo "Unprivileged ICMP sockets: DISABLED for all groups (min > max)"
  else
    read -ra ALL_GIDS <<< "${PROC_EGID} ${GROUPS_LINE}"
    for g in "${ALL_GIDS[@]}"; do
      if (( g >= PING_MIN && g <= PING_MAX )); then
        PING_RANGE_OK=1
        echo "Unprivileged ICMP sockets: ALLOWED (process GID ${g} is within [${PING_MIN}, ${PING_MAX}])"
        break
      fi
    done
    if [[ "${PING_RANGE_OK}" -eq 0 ]]; then
      echo "Unprivileged ICMP sockets: BLOCKED (none of process GIDs [${PROC_EGID} ${GROUPS_LINE}] fall within [${PING_MIN}, ${PING_MAX}])"
    fi
  fi
else
  echo "/proc/sys/net/ipv4/ping_group_range is not readable"
fi

echo ""
echo "=== 5. Systemd hardening settings ==="
PRIVATE_USERS=""
if command -v systemctl >/dev/null 2>&1; then
  PRIVATE_USERS="$(systemctl show -p PrivateUsers --value "${SERVICE}" 2>/dev/null || true)"
  systemctl show "${SERVICE}" \
    -p User \
    -p Group \
    -p DynamicUser \
    -p NoNewPrivileges \
    -p AmbientCapabilities \
    -p CapabilityBoundingSet \
    -p PrivateUsers \
    -p RestrictAddressFamilies \
    -p DropInPaths 2>/dev/null || true
fi

echo ""
echo "=== 6. MAC enforcement (SELinux / AppArmor) ==="
if command -v getenforce >/dev/null 2>&1; then
  echo "SELinux mode: $(getenforce)"
fi
if [[ -r "/proc/${PID}/attr/current" ]]; then
  LSM_CTX="$(tr -d '\0' < "/proc/${PID}/attr/current" 2>/dev/null || true)"
  if [[ -n "${LSM_CTX}" ]]; then
    printf 'Process LSM context: %s\n' "${LSM_CTX}"
  fi
fi

echo ""
echo "=== 7. Live loopback ICMP debug probe ==="
if command -v curl >/dev/null 2>&1; then
  curl -sS --max-time 5 "${BB_URL}/probe?target=127.0.0.1&module=${MODULE}&debug=true" \
    | grep -E 'Creating socket|Unable to do unprivileged|Error listening|Probe (succeeded|failed)|probe_success|probe_ip_protocol|probe_icmp_duration_seconds' \
    || true
fi

echo ""
echo "=== Summary ==="
if [[ -n "${PRIVATE_USERS}" && "${PRIVATE_USERS}" != "no" && "${RAW_CAP_OK}" -eq 1 ]]; then
  echo "WARNING: PrivateUsers=${PRIVATE_USERS} confines CAP_NET_RAW to a private user namespace; host raw ICMP sockets will still fail with EPERM."
fi
if [[ "${RAW_CAP_OK}" -eq 1 ]]; then
  echo "RESULT: Process holds effective CAP_NET_RAW (raw sockets and dont_fragment supported unless isolated by PrivateUsers or MAC)."
elif [[ "${PING_RANGE_OK}" -eq 1 ]]; then
  echo "RESULT: Process can open unprivileged ICMP sockets via ping_group_range (note: IPv4 dont_fragment still requires CAP_NET_RAW)."
else
  echo "RESULT: Neither CAP_NET_RAW nor net.ipv4.ping_group_range permits ICMP sockets for PID ${PID}."
  exit 2
fi
```

### Decoding `/proc/<pid>/status` Capability Patterns

| `CapEff` | `CapAmb` | `CapBnd` | `NoNewPrivs` | `getcap` output | Diagnosis |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `0000000000000000` | `0000000000000000` | `...2...` (bit 13 set) | `0` | `(none)` | Package upgrade stripped `setcap` and no systemd ambient capability is configured. |
| `0000000000000000` | `0000000000000000` | `...2...` (bit 13 set) | **`1`** | `cap_net_raw=ep` | `NoNewPrivileges=yes` (or `DynamicUser=yes`) blocked the binary's file capability during `execve()`. |
| `0000000000000000` | `0000000000000000` | `0000000000000000` | `0` or `1` | Any | `CapabilityBoundingSet=` or container `capabilities.drop: ["ALL"]` removed `CAP_NET_RAW` from the bounding set. |
| `0000000000002000` | `0000000000002000` | `0000000000002000` | `1` | `(none)` | **Healthy least-privilege systemd configuration**: `AmbientCapabilities=CAP_NET_RAW` + `CapabilityBoundingSet=CAP_NET_RAW` + `NoNewPrivileges=yes`. |
| `0000000000002000` | `0000000000002000` | `0000000000002000` | `1` | `(none)` + `PrivateUsers=yes` | User namespace mismatch: capability is valid only inside the private user namespace, not on the host network namespace. |

## Permanent, Upgrade-Safe Fixes

Choose the fix that matches your runtime model. Never rely on one-off `setcap` commands against package-managed binaries.

### Fix 1: Systemd Drop-In with `AmbientCapabilities=CAP_NET_RAW` (Recommended for Linux VMs and Bare Metal)

A systemd drop-in under `/etc/systemd/system/` is owned by the administrator, never overwritten by `apt` or `dnf` package upgrades, works alongside `NoNewPrivileges=yes`, and supports every ICMP feature including IPv4 `dont_fragment: true`.

Create the drop-in directory and override file (adjust the unit name if your distro uses `blackbox_exporter.service` instead of `prometheus-blackbox-exporter.service`):

```bash
sudo mkdir -p /etc/systemd/system/prometheus-blackbox-exporter.service.d

sudo tee /etc/systemd/system/prometheus-blackbox-exporter.service.d/icmp.conf >/dev/null <<'EOF'
[Service]
# Reset any vendor-supplied bounding/ambient sets first, then grant ONLY CAP_NET_RAW.
CapabilityBoundingSet=
CapabilityBoundingSet=CAP_NET_RAW
AmbientCapabilities=
AmbientCapabilities=CAP_NET_RAW

# Works cleanly with AmbientCapabilities because systemd raises ambient caps
# before setting PR_SET_NO_NEW_PRIVS.
NoNewPrivileges=yes

# Keep PrivateUsers disabled so CAP_NET_RAW applies to the host network namespace.
PrivateUsers=no

# Reset any base-unit RestrictAddressFamilies= first, then allow IPv4, IPv6,
# local Unix sockets, and AF_NETLINK (used by Go's net package for interface lookups).
RestrictAddressFamilies=
RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6 AF_NETLINK
EOF

sudo systemctl daemon-reload
sudo systemctl restart prometheus-blackbox-exporter
```

Why the empty `CapabilityBoundingSet=`, `AmbientCapabilities=`, and `RestrictAddressFamilies=` reset lines? Per [`systemd.exec(5)`](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html), assigning an empty value clears any restrictive values inherited from the package's vendor unit under `/usr/lib/systemd/system/`, guaranteeing deterministic capabilities and socket families across distro upgrades.

Verify immediately that the running process holds `0000000000002000` in `CapEff`, `CapPrm`, `CapAmb`, and `CapBnd`:

```bash
PID="$(systemctl show -p MainPID --value prometheus-blackbox-exporter)"
grep -E '^(Uid|Gid|NoNewPrivs|Cap(Inh|Prm|Eff|Bnd|Amb)):' "/proc/${PID}/status"
```

Expected output:

```text
Uid:    112     112     112     112
Gid:    118     118     118     118
NoNewPrivs:     1
CapInh: 0000000000002000
CapPrm: 0000000000002000
CapEff: 0000000000002000
CapBnd: 0000000000002000
CapAmb: 0000000000002000
```

### Fix 2: Persistent `net.ipv4.ping_group_range` via `/etc/sysctl.d/` (Zero Capabilities Needed)

If none of your `blackbox.yml` modules use IPv4 `dont_fragment: true`, you do not need `CAP_NET_RAW` at all. You can allow only the `blackbox_exporter` service's GID (or a dedicated `icmp-probers` supplementary group) to open kernel-managed unprivileged ICMP datagram sockets for both IPv4 and IPv6.

Look up the exporter's numeric GID first:

```bash
id -g prometheus
# Example output: 118
```

Pin that exact GID in `/etc/sysctl.d/99-blackbox-icmp.conf` (files in `/etc/sysctl.d/` take precedence over vendor defaults in `/usr/lib/sysctl.d/`, and the `99-` prefix ensures it applies after lower-numbered drop-ins per [`sysctl.d(5)`](https://www.freedesktop.org/software/systemd/man/latest/sysctl.d.html)):

```ini
# /etc/sysctl.d/99-blackbox-icmp.conf
# Allow only the prometheus/blackbox_exporter GID (118) to open unprivileged
# IPv4 ICMP and IPv6 ICMPv6 datagram sockets (see Linux ip-sysctl.rst).
net.ipv4.ping_group_range = 118 118
```

If other non-root users on the host also rely on unprivileged `ping` (for example, Ubuntu/Fedora systems that previously shipped `0 2147483647`), avoid narrowing the range in a way that breaks local users - either keep `0 2147483647` or ensure the range covers both your daemon GID and interactive user GIDs. Apply and verify:

```bash
sudo sysctl --system
sysctl net.ipv4.ping_group_range
```

Because `net.ipv4.ping_group_range` is checked dynamically on each `socket()` call (per [`ip-sysctl.rst`](https://docs.kernel.org/networking/ip-sysctl.html)), you do not even need to restart Blackbox Exporter once `sysctl --system` succeeds.

### Fix 3: Debian and Ubuntu `debconf` Persistence (If You Prefer Distro Package Defaults)

On Debian and Ubuntu, the `prometheus-blackbox-exporter` package stores a `debconf` boolean `prometheus-blackbox-exporter/want_cap_net_raw`. If it is `false`, `apt upgrade` explicitly strips `cap_net_raw` on every upgrade. Even if you switch to a systemd drop-in (recommended), you can also align `debconf` cleanly:

```bash
echo "prometheus-blackbox-exporter prometheus-blackbox-exporter/want_cap_net_raw boolean true" \
  | sudo debconf-set-selections
sudo dpkg-reconfigure -f noninteractive prometheus-blackbox-exporter
getcap /usr/bin/prometheus-blackbox-exporter
```

Remember: `debconf` only controls `setcap` on the file. If your unit has `NoNewPrivileges=yes`, you still need Fix 1 (`AmbientCapabilities=CAP_NET_RAW`) or Fix 2 (`net.ipv4.ping_group_range`).

### Fix 4: SELinux and AppArmor Policy Overrides

If `diagnose-blackbox-icmp.sh` reports `CAP_NET_RAW` in `CapEff` (or GID inside `ping_group_range`) and `/probe?debug=true` still returns `permission denied`, inspect MAC audit logs:

```bash
# RHEL / Rocky / Alma / Fedora (SELinux)
sudo ausearch -m AVC -ts recent | grep -E 'blackbox|icmp_socket|rawip_socket'

# Debian / Ubuntu (AppArmor)
sudo dmesg -T | grep -i 'apparmor="DENIED"' | grep -i blackbox
```

When SELinux blocks unprivileged ping sockets (`tclass=icmp_socket`) or raw sockets (`tclass=rawip_socket`) for a confined service domain, generate, inspect, and load a minimal local policy module rather than disabling enforcing mode:

```bash
sudo ausearch -m AVC -ts recent --raw \
  | grep -E 'blackbox|icmp_socket|rawip_socket' \
  | audit2allow -M blackbox-icmp-local

# Always inspect the generated .te rules before loading
cat blackbox-icmp-local.te
sudo semodule -i blackbox-icmp-local.pp
```

### Fix 5: Kubernetes and Container Runtimes (Pod Security Standards Aware)

Upgrading containerd, CRI-O, or Kubernetes namespaces to enforce [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/) breaks Blackbox ICMP pods in two ways:

1. `allowPrivilegeEscalation: false` sets `NoNewPrivs=1`, neutralizing any `setcap` baked into a custom image.
2. `capabilities.add: ["NET_RAW"]` is **outside both the `Baseline` and `Restricted` capability allowlists**, so admission controllers reject pods requesting `NET_RAW` in hardened namespaces.

The cleanest Kubernetes solution is the safe pod-level sysctl `net.ipv4.ping_group_range`, which Kubernetes explicitly classifies as a [safe sysctl](https://kubernetes.io/docs/tasks/administer-cluster/sysctl-cluster/) allowed under both `Baseline` and `Restricted` Pod Security Standards (provided `hostNetwork` is `false`):

```yaml
# Option A: Passes Kubernetes "restricted" Pod Security Standards (no CAP_NET_RAW needed)
# Supports all ICMP probes except IPv4 dont_fragment: true (and requires hostNetwork: false).
apiVersion: apps/v1
kind: Deployment
metadata:
  name: blackbox-exporter-icmp
  namespace: monitoring
spec:
  replicas: 2
  selector:
    matchLabels:
      app: blackbox-exporter-icmp
  template:
    metadata:
      labels:
        app: blackbox-exporter-icmp
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        runAsGroup: 1000
        fsGroup: 1000
        seccompProfile:
          type: RuntimeDefault
        sysctls:
          - name: net.ipv4.ping_group_range
            value: "1000 1000"
      containers:
        - name: blackbox-exporter
          image: quay.io/prometheus/blackbox-exporter:v0.30.0
          args:
            - "--config.file=/etc/blackbox_exporter/config.yml"
          ports:
            - name: http
              containerPort: 9115
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop:
                - ALL
          volumeMounts:
            - name: config
              mountPath: /etc/blackbox_exporter
              readOnly: true
      volumes:
        - name: config
          configMap:
            name: blackbox-exporter-config
```

Only when you specifically require IPv4 `dont_fragment: true` (PMTU discovery probes) or `hostNetwork: true` (where kubelet rejects pod-scoped `net.*` sysctls) should you deploy a dedicated raw-socket instance in a namespace exempt from `Baseline`/`Restricted` capabilities rules:

```yaml
# Option B: Raw ICMP socket mode (ONLY when dont_fragment: true or hostNetwork: true is required)
# Requires a Privileged namespace because NET_RAW is outside Baseline/Restricted PSS and
# Kubernetes does not configure Linux ambient capabilities for non-root containers.
apiVersion: apps/v1
kind: Deployment
metadata:
  name: blackbox-exporter-icmp-raw
  namespace: monitoring-privileged
spec:
  replicas: 2
  selector:
    matchLabels:
      app: blackbox-exporter-icmp-raw
  template:
    metadata:
      labels:
        app: blackbox-exporter-icmp-raw
    spec:
      securityContext:
        runAsNonRoot: false
        runAsUser: 0
        runAsGroup: 0
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: blackbox-exporter
          image: quay.io/prometheus/blackbox-exporter:v0.30.0
          args:
            - "--config.file=/etc/blackbox_exporter/config.yml"
          ports:
            - name: http
              containerPort: 9115
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop:
                - ALL
              add:
                - NET_RAW
          volumeMounts:
            - name: config
              mountPath: /etc/blackbox_exporter
              readOnly: true
      volumes:
        - name: config
          configMap:
            name: blackbox-exporter-config
```

Why does Option B set `runAsUser: 0` instead of `runAsUser: 1000`? Unlike systemd, Kubernetes does **not** populate Linux ambient capabilities (`CapAmb`). As documented in the official [`prometheus-blackbox-exporter` Helm chart](https://github.com/prometheus-community/helm-charts/tree/main/charts/prometheus-blackbox-exporter#icmp-probes), adding `capabilities.add: ["NET_RAW"]` to a non-root container (`runAsUser: 1000`) places `NET_RAW` only in the bounding set (`CapBnd`) while leaving `CapEff` at `0000000000000000`, so raw sockets still fail with `EPERM`. Running as UID `0` with `capabilities.drop: ["ALL"]`, `capabilities.add: ["NET_RAW"]`, `allowPrivilegeEscalation: false`, and `readOnlyRootFilesystem: true` strips every other root capability before `NO_NEW_PRIVS` and `execve()` while retaining `CapEff=0000000000002000` - which is yet another reason to prefer Option A (`net.ipv4.ping_group_range`) whenever `dont_fragment` and `hostNetwork` are not required.

### Comparing Permanent ICMP Permission Models

| Permission method | Survives OS and package upgrades? | Works with `NoNewPrivileges=yes` / `allowPrivilegeEscalation: false`? | Supports IPv4 `dont_fragment: true`? | Kubernetes Pod Security Standard |
| :--- | :--- | :--- | :--- | :--- |
| Manual `setcap cap_net_raw+ep` | **No** (inode replaced or stripped by `postinst`) | **No** (`execve()` ignores file caps) | Yes (until stripped) | N/A |
| Systemd drop-in `AmbientCapabilities=CAP_NET_RAW` | **Yes** | **Yes** | **Yes** | N/A (host systemd) |
| `/etc/sysctl.d/99-blackbox-icmp.conf` (`ping_group_range`) | **Yes** | **Yes** | No | N/A (host kernel) |
| Kubernetes `PodSecurityContext.sysctls` (`ping_group_range`) | **Yes** | **Yes** | No (and requires `hostNetwork: false`) | **`Restricted`** |
| Kubernetes `runAsUser: 0` + `drop: ["ALL"]`, `add: ["NET_RAW"]` | **Yes** | **Yes** | **Yes** | `Privileged` only |

## Alerting on ICMP Permission Loss Without Paging Network Teams

When a Linux upgrade breaks ICMP socket permissions on one prober host monitoring 200 routers, naive `probe_success == 0` rules fire 200 false target-down pages at network engineers. Using the exact `v0.30.0` metric signature we proved earlier (`probe_ip_protocol > 0` combined with `probe_icmp_duration_seconds{phase="setup"} == 0`), Prometheus can separate an exporter permission outage from real target reachability problems automatically.

```mermaid
flowchart LR
    BB["Blackbox Exporter (probe-eu-1)"] --> PROM["Prometheus Scrape + Rules"]
    PROM -->|"probe_success=0, ip_protocol>0, setup=0 (>=80% targets)"| A1["Alert: BlackboxIcmpSocketPermissionFailure"]
    PROM -->|"probe_success=0, ip_protocol>0, setup>0"| A2["Alert: BlackboxIcmpTargetUnreachable"]
    A1 --> AM["Alertmanager (inhibits target_network on same prober_host and module)"]
    A2 --> AM
    AM -->|"alert_category=exporter_permissions"| OU_SRE["OneUptime Incoming Request Monitor: Platform SRE"]
    AM -->|"alert_category=target_network"| OU_NET["OneUptime Incoming Request Monitor: Network On-Call"]
    OU_PING["OneUptime Managed Ping Monitors (External Probes)"] -.->|"Independent ICMP ground truth"| OU_NET
```

First, attach explicit `module` and `prober_host` labels in your Prometheus scrape configuration (validated with `promtool v3.16.0 check config`):

```yaml
# prometheus.yml
scrape_configs:
  - job_name: blackbox-icmp
    metrics_path: /probe
    params:
      module: [icmp_ipv4]
    static_configs:
      - targets:
          - 10.0.1.10
          - 10.0.1.11
          - 10.0.1.12
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - source_labels: [__param_module]
        target_label: module
      - target_label: prober_host
        replacement: probe-eu-1
      - target_label: __address__
        replacement: 10.0.1.15:9115
```

Next, split host-level socket permission failures from per-target network failures in your alerting rules (validated with `promtool v3.16.0 check rules` and `promtool test rules`). Grouping and matching on `module` keeps vector matching collision-free when the same target is probed over both IPv4 and IPv6 modules, and catches `CAP_NET_RAW` loss on a `dont_fragment` module even when unprivileged `icmp_ipv4` probes keep passing in the same job:

```yaml
# blackbox-icmp-permissions-rules.yml
groups:
  - name: blackbox-icmp-permissions
    interval: 30s
    rules:
      - alert: BlackboxIcmpSocketPermissionFailure
        expr: |
          (
            count by (job, prober_host, module) (
              probe_success{module=~"icmp.*"} == 0
              and on (job, instance, prober_host, module) (probe_ip_protocol > 0)
              and on (job, instance, prober_host, module) (probe_icmp_duration_seconds{phase="setup"} == 0)
            )
            /
            count by (job, prober_host, module) (
              probe_success{module=~"icmp.*"}
            )
          ) >= 0.8
          and
          count by (job, prober_host, module) (
            probe_success{module=~"icmp.*"}
          ) >= 2
        for: 2m
        labels:
          severity: critical
          alert_category: exporter_permissions
        annotations:
          summary: "Blackbox Exporter {{ $labels.prober_host }} cannot open ICMP sockets ({{ $labels.module }})"
          description: >-
            At least 80% of ICMP probes on {{ $labels.prober_host }} (job {{ $labels.job }}, module {{ $labels.module }})
            failed with probe_ip_protocol > 0 and probe_icmp_duration_seconds{phase="setup"} == 0.
            Target resolution succeeded, but socket creation failed before a packet was sent.
            Check CAP_NET_RAW (AmbientCapabilities), NoNewPrivileges, and net.ipv4.ping_group_range.

      - alert: BlackboxIcmpTargetUnreachable
        expr: |
          probe_success{module=~"icmp.*"} == 0
          and on (job, instance, prober_host, module) (probe_ip_protocol > 0)
          and on (job, instance, prober_host, module) (probe_icmp_duration_seconds{phase="setup"} > 0)
        for: 3m
        labels:
          severity: warning
          alert_category: target_network
        annotations:
          summary: "ICMP target {{ $labels.instance }} is unreachable from {{ $labels.prober_host }}"
          description: >-
            Blackbox Exporter {{ $labels.prober_host }} created an ICMP socket
            (setup > 0s) and sent echo requests to {{ $labels.instance }},
            but received no matching echo reply for 3m.
```

Unit-test all four scenarios (upgrade permission loss, single-target outage, DNS resolver outage, and dual-stack / mixed-module probing on the same host) before rolling out:

```yaml
# blackbox-icmp-permissions-tests.yml
rule_files:
  - blackbox-icmp-permissions-rules.yml

evaluation_interval: 1m

tests:
  - name: "Host upgrade strips CAP_NET_RAW and resets ping_group_range (all 3 targets fail at setup=0)"
    interval: 1m
    input_series:
      - series: 'probe_success{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_ipv4", instance="10.0.1.10"}'
        values: '1 0 0 0 0'
      - series: 'probe_success{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_ipv4", instance="10.0.1.11"}'
        values: '1 0 0 0 0'
      - series: 'probe_success{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_ipv4", instance="10.0.1.12"}'
        values: '1 0 0 0 0'
      - series: 'probe_ip_protocol{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_ipv4", instance="10.0.1.10"}'
        values: '4 4 4 4 4'
      - series: 'probe_ip_protocol{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_ipv4", instance="10.0.1.11"}'
        values: '4 4 4 4 4'
      - series: 'probe_ip_protocol{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_ipv4", instance="10.0.1.12"}'
        values: '4 4 4 4 4'
      - series: 'probe_icmp_duration_seconds{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_ipv4", instance="10.0.1.10", phase="setup"}'
        values: '0.0001 0 0 0 0'
      - series: 'probe_icmp_duration_seconds{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_ipv4", instance="10.0.1.11", phase="setup"}'
        values: '0.0001 0 0 0 0'
      - series: 'probe_icmp_duration_seconds{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_ipv4", instance="10.0.1.12", phase="setup"}'
        values: '0.0001 0 0 0 0'
    alert_rule_test:
      - eval_time: 4m
        alertname: BlackboxIcmpSocketPermissionFailure
        exp_alerts:
          - exp_labels:
              severity: critical
              alert_category: exporter_permissions
              job: blackbox-icmp
              prober_host: probe-eu-1
              module: icmp_ipv4
            exp_annotations:
              summary: "Blackbox Exporter probe-eu-1 cannot open ICMP sockets (icmp_ipv4)"
              description: >-
                At least 80% of ICMP probes on probe-eu-1 (job blackbox-icmp, module icmp_ipv4)
                failed with probe_ip_protocol > 0 and probe_icmp_duration_seconds{phase="setup"} == 0.
                Target resolution succeeded, but socket creation failed before a packet was sent.
                Check CAP_NET_RAW (AmbientCapabilities), NoNewPrivileges, and net.ipv4.ping_group_range.
      - eval_time: 4m
        alertname: BlackboxIcmpTargetUnreachable
        exp_alerts: []

  - name: "Single target real outage (setup > 0s) fires TargetUnreachable ONLY"
    interval: 1m
    input_series:
      - series: 'probe_success{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_ipv4", instance="10.0.1.10"}'
        values: '0 0 0 0 0'
      - series: 'probe_success{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_ipv4", instance="10.0.1.11"}'
        values: '1 1 1 1 1'
      - series: 'probe_ip_protocol{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_ipv4", instance="10.0.1.10"}'
        values: '4 4 4 4 4'
      - series: 'probe_ip_protocol{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_ipv4", instance="10.0.1.11"}'
        values: '4 4 4 4 4'
      - series: 'probe_icmp_duration_seconds{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_ipv4", instance="10.0.1.10", phase="setup"}'
        values: '0.00009 0.00009 0.00009 0.00009 0.00009'
      - series: 'probe_icmp_duration_seconds{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_ipv4", instance="10.0.1.11", phase="setup"}'
        values: '0.00009 0.00009 0.00009 0.00009 0.00009'
    alert_rule_test:
      - eval_time: 4m
        alertname: BlackboxIcmpSocketPermissionFailure
        exp_alerts: []
      - eval_time: 4m
        alertname: BlackboxIcmpTargetUnreachable
        exp_alerts:
          - exp_labels:
              severity: warning
              alert_category: target_network
              job: blackbox-icmp
              prober_host: probe-eu-1
              module: icmp_ipv4
              instance: "10.0.1.10"
            exp_annotations:
              summary: "ICMP target 10.0.1.10 is unreachable from probe-eu-1"
              description: >-
                Blackbox Exporter probe-eu-1 created an ICMP socket
                (setup > 0s) and sent echo requests to 10.0.1.10,
                but received no matching echo reply for 3m.

  - name: "DNS resolver outage (probe_ip_protocol == 0, setup == 0) does NOT fire SocketPermissionFailure"
    interval: 1m
    input_series:
      - series: 'probe_success{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_ipv4", instance="router-a.internal"}'
        values: '0 0 0 0 0'
      - series: 'probe_success{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_ipv4", instance="router-b.internal"}'
        values: '0 0 0 0 0'
      - series: 'probe_ip_protocol{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_ipv4", instance="router-a.internal"}'
        values: '0 0 0 0 0'
      - series: 'probe_ip_protocol{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_ipv4", instance="router-b.internal"}'
        values: '0 0 0 0 0'
      - series: 'probe_icmp_duration_seconds{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_ipv4", instance="router-a.internal", phase="setup"}'
        values: '0 0 0 0 0'
      - series: 'probe_icmp_duration_seconds{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_ipv4", instance="router-b.internal", phase="setup"}'
        values: '0 0 0 0 0'
    alert_rule_test:
      - eval_time: 4m
        alertname: BlackboxIcmpSocketPermissionFailure
        exp_alerts: []
      - eval_time: 4m
        alertname: BlackboxIcmpTargetUnreachable
        exp_alerts: []

  - name: "Dual-stack same-instance and mixed-module loss (icmp_dont_fragment fails at setup=0, icmp_ipv6 target down, icmp_ipv4 healthy)"
    interval: 1m
    input_series:
      - series: 'probe_success{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_ipv4", instance="edge-gw.internal"}'
        values: '1 1 1 1 1'
      - series: 'probe_success{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_ipv6", instance="edge-gw.internal"}'
        values: '0 0 0 0 0'
      - series: 'probe_success{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_dont_fragment", instance="edge-gw.internal"}'
        values: '0 0 0 0 0'
      - series: 'probe_success{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_dont_fragment", instance="core-gw.internal"}'
        values: '0 0 0 0 0'
      - series: 'probe_ip_protocol{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_ipv4", instance="edge-gw.internal"}'
        values: '4 4 4 4 4'
      - series: 'probe_ip_protocol{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_ipv6", instance="edge-gw.internal"}'
        values: '6 6 6 6 6'
      - series: 'probe_ip_protocol{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_dont_fragment", instance="edge-gw.internal"}'
        values: '4 4 4 4 4'
      - series: 'probe_ip_protocol{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_dont_fragment", instance="core-gw.internal"}'
        values: '4 4 4 4 4'
      - series: 'probe_icmp_duration_seconds{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_ipv4", instance="edge-gw.internal", phase="setup"}'
        values: '0.0001 0.0001 0.0001 0.0001 0.0001'
      - series: 'probe_icmp_duration_seconds{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_ipv6", instance="edge-gw.internal", phase="setup"}'
        values: '0.0001 0.0001 0.0001 0.0001 0.0001'
      - series: 'probe_icmp_duration_seconds{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_dont_fragment", instance="edge-gw.internal", phase="setup"}'
        values: '0 0 0 0 0'
      - series: 'probe_icmp_duration_seconds{job="blackbox-icmp", prober_host="probe-eu-1", module="icmp_dont_fragment", instance="core-gw.internal", phase="setup"}'
        values: '0 0 0 0 0'
    alert_rule_test:
      - eval_time: 4m
        alertname: BlackboxIcmpSocketPermissionFailure
        exp_alerts:
          - exp_labels:
              severity: critical
              alert_category: exporter_permissions
              job: blackbox-icmp
              prober_host: probe-eu-1
              module: icmp_dont_fragment
            exp_annotations:
              summary: "Blackbox Exporter probe-eu-1 cannot open ICMP sockets (icmp_dont_fragment)"
              description: >-
                At least 80% of ICMP probes on probe-eu-1 (job blackbox-icmp, module icmp_dont_fragment)
                failed with probe_ip_protocol > 0 and probe_icmp_duration_seconds{phase="setup"} == 0.
                Target resolution succeeded, but socket creation failed before a packet was sent.
                Check CAP_NET_RAW (AmbientCapabilities), NoNewPrivileges, and net.ipv4.ping_group_range.
      - eval_time: 4m
        alertname: BlackboxIcmpTargetUnreachable
        exp_alerts:
          - exp_labels:
              severity: warning
              alert_category: target_network
              job: blackbox-icmp
              prober_host: probe-eu-1
              module: icmp_ipv6
              instance: edge-gw.internal
            exp_annotations:
              summary: "ICMP target edge-gw.internal is unreachable from probe-eu-1"
              description: >-
                Blackbox Exporter probe-eu-1 created an ICMP socket
                (setup > 0s) and sent echo requests to edge-gw.internal,
                but received no matching echo reply for 3m.
```

```bash
promtool check rules blackbox-icmp-permissions-rules.yml
promtool test rules blackbox-icmp-permissions-tests.yml
```

### Routing Permission vs Network Alerts into OneUptime

Route `alert_category="exporter_permissions"` to Platform SRE and `alert_category="target_network"` to Network On-Call via [OneUptime's Prometheus Alertmanager integration](https://oneuptime.com/docs/en/integrations/prometheus-alertmanager), with an Alertmanager inhibition rule as a second safety net (validated with `amtool v0.35.1 check-config`):

```yaml
# alertmanager.yml
global:
  resolve_timeout: 5m

route:
  receiver: oneuptime-network
  group_by: ["alertname", "prober_host"]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  routes:
    - matchers:
        - alert_category="exporter_permissions"
      receiver: oneuptime-platform-sre
      group_by: ["alertname", "prober_host", "job"]
      group_wait: 15s
    - matchers:
        - alert_category="target_network"
      receiver: oneuptime-network
      group_by: ["alertname", "instance", "module"]

inhibit_rules:
  - source_matchers:
      - alertname="BlackboxIcmpSocketPermissionFailure"
    target_matchers:
      - alert_category="target_network"
    equal: ["job", "prober_host", "module"]

receivers:
  - name: oneuptime-platform-sre
    webhook_configs:
      - url: "https://oneuptime.com/heartbeat/REPLACE_WITH_PLATFORM_SRE_KEY"
        send_resolved: true
  - name: oneuptime-network
    webhook_configs:
      - url: "https://oneuptime.com/heartbeat/REPLACE_WITH_NETWORK_ONCALL_KEY"
        send_resolved: true
```

For public routers, gateways, and edge POPs, pairing internal Blackbox ICMP probes with managed [OneUptime Ping Monitors](https://oneuptime.com/docs/en/monitor/ping-monitor) gives you independent external ICMP reachability, RTT, jitter, and failure-time path traces even while an internal Linux monitoring host is undergoing kernel upgrades.

## End-to-End Post-Upgrade Verification Checklist

After applying the systemd drop-in, `sysctl.d` file, or Kubernetes manifest, verify the fix survives both service restarts and simulated upgrades:

```bash
# 1. Confirm running process capabilities or ping_group_range match
sudo ./diagnose-blackbox-icmp.sh prometheus-blackbox-exporter http://127.0.0.1:9115 icmp_ipv4

# 2. Verify both IPv4 and IPv6 probes return probe_success 1 and setup > 0
curl -sS "http://127.0.0.1:9115/probe?target=127.0.0.1&module=icmp_ipv4&debug=true" \
  | grep -E 'probe_success|probe_ip_protocol|probe_icmp_duration_seconds|probe_icmp_reply_hop_limit'

curl -sS "http://127.0.0.1:9115/probe?target=::1&module=icmp_ipv6&debug=true" \
  | grep -E 'probe_success|probe_ip_protocol|probe_icmp_duration_seconds|probe_icmp_reply_hop_limit'

# 3. Verify persistence across a simulated package reinstall (Debian/Ubuntu example)
sudo apt-get install --reinstall -y prometheus-blackbox-exporter
sudo systemctl restart prometheus-blackbox-exporter
sudo ./diagnose-blackbox-icmp.sh prometheus-blackbox-exporter http://127.0.0.1:9115 icmp_ipv4
```

If step 3 passes with `probe_success 1`, `probe_icmp_duration_seconds{phase="setup"} > 0`, and `probe_icmp_duration_seconds{phase="rtt"} > 0`, future OS upgrades will no longer break ICMP monitoring.

## Related Reading

- [Alert Separately on Blackbox Scrape Failures and Target Probe Failures](https://oneuptime.com/blog/post/2026-12-04-alert-separately-blackbox-scrape-vs-target-probe-failures/view)
- [Expose Partial Dual-Stack Outages with Separate Blackbox IPv4 and IPv6 Checks](https://oneuptime.com/blog/post/2026-12-04-expose-partial-dual-stack-outages-blackbox-ipv4-ipv6-checks/view)
- [How to Keep Blackbox Exporter TLS Settings Separate from Probe Target mTLS](https://oneuptime.com/blog/post/2026-12-06-keep-blackbox-exporter-tls-separate-from-probe-target-mtls/view)
- [How to Find Which Helm-Configured Targets Actually Reached Blackbox Exporter](https://oneuptime.com/blog/post/2026-12-07-find-which-helm-targets-actually-reached-blackbox-exporter/view)
- [How to Let an HTTP Proxy Resolve Blackbox Probe Targets in a Restricted Network](https://oneuptime.com/blog/post/2026-12-07-let-http-proxy-resolve-blackbox-probe-targets-restricted-network/view)

## Summary

Blackbox Exporter (`v0.30.0`) tries unprivileged ICMP datagram sockets (`net.ipv4.ping_group_range`) first on Linux and falls back to raw sockets (`CAP_NET_RAW`) only when unprivileged sockets fail or when IPv4 `dont_fragment: true` is configured. Manual `setcap` commands break repeatedly because package upgrades replace binary inodes (or run `setcap cap_net_raw-epi`) and systemd `NoNewPrivileges=yes` blocks file capabilities on `execve()`. Move ICMP permissions out of file xattrs into either a persistent systemd drop-in (`AmbientCapabilities=CAP_NET_RAW` + `CapabilityBoundingSet=CAP_NET_RAW`), `/etc/sysctl.d/99-blackbox-icmp.conf`, or the Kubernetes safe sysctl `net.ipv4.ping_group_range`, and alert specifically on `probe_ip_protocol > 0` with `probe_icmp_duration_seconds{phase="setup"} == 0` so host permission regressions never masquerade as network outages.
