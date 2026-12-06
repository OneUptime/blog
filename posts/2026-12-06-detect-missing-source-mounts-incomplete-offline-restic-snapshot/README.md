# Detect Missing Source Mounts Before an Incomplete Offline Restic Snapshot

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Restic, Backup, Air-Gapped, Disaster Recovery, Linux

Description: Prevent silent empty or partial offline Restic snapshots from unmounted source volumes using immutable mountpoints, systemd guards, findmnt, sentinels, and drop-ratio checks.

Your backup server reboots after a kernel patch, an NFS export times out, or a LUKS data volume waits for a manual passphrase unlock. At 02:00, your nightly backup runs `restic backup /mnt/pgdata`, finishes in under a second, prints `snapshot 49285e6e saved`, and exits **`0`**. Your monitoring stays green. Over the next week, seven more zero-byte snapshots pile on top, `restic forget --keep-last 7 --prune` evicts your last populated snapshots, and on Sunday you ship an offline rotation disk back to the vault holding nothing but an empty directory.

Nothing crashed inside Restic. On Linux and macOS, when an external drive, LVM volume, NFS share, LUKS device, or Kubernetes hostPath volume is unmounted, the mountpoint directory `/mnt/pgdata` still exists on the parent root filesystem as a valid, readable, empty directory. As confirmed in [Restic forum thread #2041](https://forum.restic.net/t/behavior-with-mounted-unmounted-external-drives/2041), Restic treats an empty mountpoint as a legitimate backup of an empty directory, saves a valid snapshot, and returns exit code `0`.

In an online backup setup, you might catch that weeks later. In an air-gapped or removable-disk backup pipeline, once an empty or partial snapshot enters the primary repository, it can push good snapshots out of retention during `forget --prune` and propagate straight onto your cold vault disks during `restic copy`.

Every Restic command, JSON summary, exit code, and wrapper gate in this guide was reproduced live against [Restic v0.20.0](https://github.com/restic/restic/releases/tag/v0.20.0) and cross-checked against the [official Restic backup docs](https://restic.readthedocs.io/en/stable/040_backup.html), [scripting reference](https://restic.readthedocs.io/en/stable/075_scripting.html), pinned `v0.20.0` Go source code, and the `systemd.unit(5)` and `findmnt(8)` manuals.

```mermaid
flowchart TD
    A["Reboot, NFS drop, or locked LUKS volume leaves /mnt/pgdata unmounted"] --> B["/mnt/pgdata still exists on / as an empty directory"]
    B --> C["Scheduled restic backup /mnt/pgdata runs"]
    C --> D["fs.Lstat succeeds on empty dir - restic exits 0"]
    D --> E["Empty snapshot (0 files, 0 B) becomes latest in host,paths group"]
    E --> F["Repeated runs trigger restic forget --keep-last N --prune"]
    F --> G["Last valid populated snapshots are evicted and pruned"]
    E --> H["Weekly restic copy replicates empty snapshots onto offline vault disk"]
    G --> I["Silent data loss discovered only during restore"]
    H --> I
```

## Under the hood: why Restic silently accepts unmounted sources

Tracing [`cmd/restic/cmd_backup.go`](https://github.com/restic/restic/blob/v0.20.0/cmd/restic/cmd_backup.go) and [`cmd/restic/main.go`](https://github.com/restic/restic/blob/v0.20.0/cmd/restic/main.go) in Restic `v0.20.0` explains the exact three failure paths that catch operators off guard.

### 1. Empty mountpoint directory: exit `0` and retention eviction

Before scanning or opening the repository, `collectTargets` calls `filterExisting` (`cmd/restic/cmd_backup.go`, lines 185-207), which runs `fs.Lstat(item)` on every target path:

- If `/mnt/pgdata` is unmounted, `fs.Lstat("/mnt/pgdata")` still succeeds against the underlying empty directory inode on `/`.
- `filterExisting` returns `err == nil`, Restic walks zero files, writes a valid snapshot pointing to an empty directory tree, and returns exit code **`0`**.
- Because the target path list (`["/mnt/pgdata"]`) is unchanged, `findParentSnapshot` matches the exact same `host,paths` snapshot group. The new empty snapshot becomes `latest`, directly competing for retention slots against your last healthy snapshots when `restic forget --keep-last N --prune` runs.
- Even if `forget --prune` does not wipe the older snapshots, the next healthy backup after remounting uses the empty snapshot as its parent. As noted in [forum thread #2041](https://forum.restic.net/t/behavior-with-mounted-unmounted-external-drives/2041), Restic loses its inode/mtime/ctime metadata fast path and must re-read and re-hash every file on the remounted volume (turning a 2-minute incremental into a multi-hour full disk scan).

### 2. Exit code `3` vs exit code `1`: missing subpaths create partial snapshots

When your backup targets a path *inside* a mountpoint (for example `/mnt/pgdata/base`) rather than the mountpoint itself, `fs.Lstat` fails with `ENOENT` while the volume is unmounted. What Restic does next depends on whether any *other* target path still exists:

- **All targets missing** (`restic backup /mnt/pgdata/base` alone): `filterExisting` returns `ErrNoSourceData` (`all source directories/files do not exist`). Restic aborts with exit code **`1`** and creates **no snapshot**.
- **Some targets missing, at least one exists** (`restic backup /etc /mnt/pgdata/base`): `filterExisting` prints a warning, drops the missing path from `targets`, returns `ErrInvalidSourceData`, sets `success = false`, and **continues running the backup anyway**. It writes an **incomplete snapshot** containing only `/etc` and exits **`3`** (`cmd/restic/main.go`, lines 224-225).

Watch the second hidden side effect of exit code `3`: because `targets` shrunk from `["/etc", "/mnt/pgdata/base"]` to `["/etc"]`, default `--group-by host,paths` splits the incomplete snapshot into a new snapshot group with `parent: null`. If a wrapper script swallows non-zero exit codes or only alerts on exit code `1`, partial snapshots silently accumulate and get replicated to offline disks.

| Restic `backup` exit code | Trigger condition in `v0.20.0` | Snapshot created? | Risk to offline pipeline |
| --- | --- | --- | --- |
| `0` | All target paths exist and were readable (including an empty unmounted mountpoint) | Yes | Empty mountpoint snapshot replaces `latest` and can evict good snapshots on `forget --prune` |
| `1` | Fatal error, or all specified source paths do not exist (`ErrNoSourceData`) | No | No bad snapshot written, but backup window missed |
| `2` | Go runtime error (panic / OOM) | No | Incomplete run; investigate memory or host stability |
| `3` | Some source paths did not exist or files could not be read (`ErrInvalidSourceData`) | **Yes (incomplete)** | Partial snapshot sits in repo and gets copied to offline disk unless explicitly discarded or excluded |
| `10` | Repository does not exist (`>= v0.17.0`) | No | Offline/target repo itself is unmounted or uninitialized |
| `11` | Repository is already locked (`>= v0.17.0`) | No | Overlapping backup/prune job or stale lock |
| `12` | Wrong repository password (`>= v0.17.1`) | No | Misconfigured `RESTIC_PASSWORD_FILE` |
| `130` | Interrupted by `SIGINT` / `SIGTERM` | No | Operator abort or `TimeoutStartSec` expiration |

### 3. Four common Restic flags that do NOT stop empty mountpoint snapshots

Teams frequently try to fix unmounted sources using Restic flags alone. Reading the `v0.20.0` implementation shows why none of these flags solve the root problem:

| Flag or tactic | What operators expect | Actual behavior in Restic `v0.20.0` |
| --- | --- | --- |
| `--skip-if-unchanged` | Skip saving a snapshot when the mount is empty | Compares `rootTreeID` to parent snapshot (`internal/archiver/archiver.go:946-952`). Going from populated to empty **is** a change, so the first unmounted run still saves an empty snapshot with exit `0`. Only the *second* consecutive unmounted run is skipped (and not at all if any other changing directory is included in the same run). |
| `--one-file-system` (`-x`) | Refuse to back up if the drive is unmounted | Records `st_dev` of each explicitly passed target (`newDeviceMap`, `internal/archiver/exclude.go:189-215`). If `/mnt/pgdata` is unmounted, `deviceMap` happily records rootfs's `st_dev` and backs up the empty dir. Worse: if you back up a parent dir like `/srv` with `-x`, `RejectByDevice` explicitly keeps `/srv/pgdata` as an **empty directory node** and excludes all files inside the mounted sub-filesystem (`exclude.go:269-299`). |
| `--exclude-if-present .unmounted` | Abort the backup if a marker file sits on the underlying unmounted dir | Excludes directory contents *except* the tagfile itself (`isExcludedByFile`, `internal/archiver/exclude.go:123-125`). It still saves a snapshot containing `.unmounted` and exits `0`. |
| Targeting a deep subdir (`/mnt/pgdata/base`) | Always fail when `/mnt/pgdata` is unmounted | Works only if it is the **sole** target (exit `1`). As soon as a second existing path is added to the command or `--files-from` list, Restic drops the missing subdir, saves an incomplete snapshot, and exits `3`. |

## Live reproduction on Restic v0.20.0

To verify every trap above without guessing, we ran a local reproduction on `restic 0.20.0` with a populated 17-file `3.50 MiB` dataset at `/tmp/restic-verify/mnt/pgdata`, then moved the dataset aside and left an empty `/tmp/restic-verify/mnt/pgdata` directory behind (simulating an unmounted volume).

### Trap 1: Unmounted mountpoint exits `0` even with `--skip-if-unchanged`, and `forget` evicts the good snapshot

```bash
# 1. Healthy baseline snapshot while volume is mounted
restic backup --quiet --json /tmp/restic-verify/mnt/pgdata
echo "exit=$?"

# 2. Simulate unmounted volume (empty directory at exact same mountpoint)
mv /tmp/restic-verify/mnt/pgdata /tmp/restic-verify/mnt/pgdata.mounted
mkdir -p /tmp/restic-verify/mnt/pgdata

# Even with --skip-if-unchanged, Restic writes an empty snapshot and exits 0
restic backup --quiet --json --skip-if-unchanged /tmp/restic-verify/mnt/pgdata
echo "exit=$?"
```

Real output from Restic `v0.20.0`:

```text
# Healthy snapshot 4db43ab6:
exit=0
{"message_type":"summary","files_new":17,"files_changed":0,"files_unmodified":0,"dirs_new":6,"dirs_changed":0,"dirs_unmodified":0,"data_blobs":17,"tree_blobs":7,"data_added":3680488,"data_added_packed":3675067,"total_files_processed":17,"total_bytes_processed":3670041,"total_duration":0.729545334,"backup_start":"2026-12-06T22:53:21.243487Z","backup_end":"2026-12-06T22:53:21.973038Z","snapshot_id":"4db43ab692ed397b2ab40df31d47d0dcda562df657ca20baffb5a19de9006263"}

# Unmounted empty mountpoint snapshot 49285e6e:
exit=0
{"message_type":"summary","files_new":0,"files_changed":0,"files_unmodified":0,"dirs_new":0,"dirs_changed":4,"dirs_unmodified":0,"data_blobs":0,"tree_blobs":5,"data_added":1805,"data_added_packed":1540,"total_files_processed":0,"total_bytes_processed":0,"total_duration":0.717281541,"backup_start":"2026-12-06T22:53:22.098926Z","backup_end":"2026-12-06T22:53:22.816213Z","snapshot_id":"49285e6e335d6f2b7da61ab8c88f1d6742d19a1261a78e4c5c21d71ea63093eb"}
```

Running `restic diff 4db43ab6 49285e6e` shows every file treated as deleted, and running `restic forget --keep-last 1 --dry-run` proves how retention evicts the populated snapshot:

```text
$ restic diff 4db43ab6 49285e6e
comparing snapshot 4db43ab6 to 49285e6e:
-    /tmp/restic-verify/mnt/pgdata/.backup-sentinel
-    /tmp/restic-verify/mnt/pgdata/base/
-    /tmp/restic-verify/mnt/pgdata/base/rel_01.dat
...
Files:           0 new,    17 removed,     0 changed
Dirs:            0 new,     2 removed
  Added:   1.763 KiB
  Removed: 3.510 MiB

$ restic forget --keep-last 1 --dry-run
Applying Policy: keep 1 latest snapshots
keep 1 snapshots:
ID        Time                 Host                      Tags        Reasons        Paths                          Size
-----------------------------------------------------------------------------------------------------------------------
49285e6e  2026-12-06 22:53:22  Nawazs-MacBook-Pro.local              last snapshot  /tmp/restic-verify/mnt/pgdata  0 B

remove 1 snapshots:
ID        Time                 Host                      Tags        Paths                          Size
-------------------------------------------------------------------------------------------------------------
4db43ab6  2026-12-06 22:53:21  Nawazs-MacBook-Pro.local              /tmp/restic-verify/mnt/pgdata  3.500 MiB

Would have removed the following snapshots:
{4db43ab6}
```

### Trap 2: Missing path beside an existing path exits `3` and still writes an incomplete snapshot

```bash
restic backup --quiet --json \
  /tmp/restic-verify/etc-sample \
  /tmp/restic-verify/mnt/pgdata/base
echo "exit=$?"
```

```text
# stderr:
/tmp/restic-verify/mnt/pgdata/base does not exist, skipping
{"message_type":"exit_error","code":3,"message":"Warning: at least one source file could not be read"}

# stdout:
{"message_type":"summary","files_new":1,"files_changed":0,"files_unmodified":0,"dirs_new":3,"dirs_changed":0,"dirs_unmodified":0,"data_blobs":1,"tree_blobs":4,"data_added":1826,"data_added_packed":1555,"total_files_processed":1,"total_bytes_processed":24,"total_duration":0.729065208,"backup_start":"2026-12-06T22:53:25.184424Z","backup_end":"2026-12-06T22:53:25.913495Z","snapshot_id":"10875d61d84940fa6b32cafea30482df8b874440b7a6c6ff0d71dea12f23d2d3"}

exit=3
```

Notice that snapshot `10875d61` was still committed to the repository even though `/mnt/pgdata/base` was skipped. And when we later remounted `/mnt/pgdata` after the empty snapshot `49285e6e` (and an `--exclude-if-present` test snapshot `1005d8c1` that also exited `0` with `files_new: 1`), the recovery snapshot `33a6077f` reported `"files_new":17,"files_unmodified":0,"data_blobs":0` - confirming Restic had to re-read and re-hash all 17 files because the empty snapshot had replaced the parent.

## Diagnostic decision tree when a snapshot shrinks or exits non-zero

Before modifying your repository or running `forget --prune`, walk through this decision tree to classify what happened:

```mermaid
flowchart TD
    S["Inspect restic backup exit code and summary JSON"] --> C1{"Exit code == 0?"}
    C1 -- "No: exit 1" --> E1["No snapshot created - check stderr for missing paths or fatal I/O error"]
    C1 -- "No: exit 10, 11, or 12" --> E10["Target repo missing, locked, or wrong password - verify offline disk mount and key"]
    C1 -- "No: exit 3" --> E3["Incomplete snapshot created - inspect stderr for skipped paths and unreadable files"]
    E3 --> E3B["Run restic forget SNAP_ID (no --prune) so incomplete snapshot never becomes latest"]
    C1 -- "Yes: exit 0" --> C2{"total_files_processed == 0 or >20% drop vs previous snapshot?"}
    C2 -- "No" --> OK["Snapshot healthy - safe for forget --prune and restic copy"]
    C2 -- "Yes" --> D1["Run findmnt --mountpoint PATH and check sentinel file"]
    D1 --> D2{"Volume mounted and sentinel matches?"}
    D2 -- "No" --> FIX1["Unmounted or wrong volume - discard bad snapshot with restic forget SNAP_ID, fix mount, re-run"]
    D2 -- "Yes" --> D3["Run restic diff PREV_ID NEW_ID to see which subtree vanished"]
    D3 --> D4{"Nested sub-mount missing or -x excluded a sub-mount?"}
    D4 -- "Yes" --> FIX2["Add sub-mount explicitly to sources.conf, discard bad snapshot, re-run"]
    D4 -- "No" --> FIX3["Legitimate data deletion or incident - hold forget --prune until operator confirms"]
```

## Four layers of mount-presence defense

No single check catches every failure mode (unmounted local disk, hung NFS server, wrong USB disk swapped into the same mountpoint, or an unmounted nested sub-volume). Layer four lightweight, complementary defenses so each catches what the others miss.

| Layer | Mechanism | What it blocks | What it cannot catch alone |
| --- | --- | --- | --- |
| **Layer 1: Underlying mountpoint** | `chattr +i /mnt/pgdata` while unmounted ([`chattr(1)`](https://man7.org/linux/man-pages/man1/chattr.1.html)) | Services writing files into `/` when unmounted; accidental creation of a fake sentinel on `/` | `restic backup` can still *read* an immutable empty directory |
| **Layer 2: Service manager** | `systemd` `RequiresMountsFor=` + `ExecStartPre=` + `OnFailure=` | Attempts to mount `/etc/fstab` entries before start; marks unit `failed` and triggers `OnFailure=` if pre-flight fails | `RequiresMountsFor=` falls back to `/` for mounts not in `/etc/fstab`; `ConditionPathIsMountPoint=` silently skips without failing |
| **Layer 3: Pre-flight script** | `findmnt --mountpoint` (`-M`), `FSTYPE` allowlist, `timeout` sentinel read, min-file floor | Unmounted paths, wrong filesystem type (`rootfs`/`tmpfs`), hung NFS/FUSE (`ESTALE`), wrong disk/UUID, freshly wiped volume | An unmounted nested sub-mount under a healthy parent mountpoint |
| **Layer 4: Post-backup guard** | Strict `exit 0` check + JSON summary drop-ratio check (`total_files_processed` & `total_bytes_processed`) before `forget --prune` or `restic copy` | Unmounted nested sub-mounts, silent `--one-file-system` exclusion mistakes, exit-code-3 partial snapshots, sudden mass deletions | Requires at least one verified baseline snapshot for relative ratio comparison (non-empty `files > 0` still applies on run 1) |

```mermaid
sequenceDiagram
    participant T as systemd timer
    participant W as offline-restic-backup.sh
    participant FS as Source Mount
    participant R as Primary Restic Repo
    participant O as Offline Disk and Alerts

    T->>W: Start restic-offline-backup.service
    W->>FS: Gate 1 - findmnt --mountpoint + FSTYPE allowlist
    alt Mount missing or wrong FSTYPE
        W->>O: Emit success=0 metric + OneUptime error alert (exit 20)
        Note over R: Zero snapshots created
    else Mounted with valid FSTYPE
        W->>FS: Gate 2 - timeout 10s read .backup-sentinel + min-files floor
        alt Sentinel mismatch, hung NFS, or empty volume
            W->>O: Emit success=0 metric + OneUptime error alert (exit 21/22)
            Note over R: Zero snapshots created
        else Sentinel and floor OK
            W->>R: Query previous verified-source snapshot summary
            W->>R: Gate 3 - restic backup --quiet --json --one-file-system
            alt Exit code != 0 (including exit 3)
                W->>R: Discard incomplete snapshot via restic forget SNAP_ID
                W->>O: Emit success=0 metric + OneUptime error alert
            else Exit code == 0
                W->>W: Gate 4 - Check files > 0 and >= 80% of prior files and bytes
                alt Drop-ratio guard tripped
                    W->>R: Save restic diff log, then restic forget SNAP_ID
                    W->>O: Emit drop_guard_tripped=1 + OneUptime alert (exit 23)
                    Note over O: forget --prune and restic copy BLOCKED
                else Verified healthy
                    W->>O: Emit success=1 metric + OneUptime healthy heartbeat
                    Note over O: Safe to run forget --prune and restic copy
                end
            end
        end
    end
```

### Layer 1: Lock the unmounted mountpoint immutable with `chattr +i`

When a volume is unmounted, make the empty mountpoint directory immutable on `ext4`/`xfs`:

```bash
# Run ONLY while /mnt/pgdata is unmounted!
sudo findmnt --mountpoint /mnt/pgdata && { echo "ERROR: unmount /mnt/pgdata first"; exit 1; }
sudo rm -rf /mnt/pgdata/* /mnt/pgdata/.[!.]* /mnt/pgdata/..?* 2>/dev/null || true
sudo chattr +i /mnt/pgdata
sudo lsattr -d /mnt/pgdata
```

```text
----i---------e------- /mnt/pgdata
```

Once the real block device or NFS share is mounted over `/mnt/pgdata`, the kernel shadows the underlying rootfs directory inode with the mounted filesystem's root inode, so normal writes inside the mounted filesystem work normally. While unmounted, however, neither a runaway database nor a mistyped setup command can drop files - or a decoy `.backup-sentinel` - onto the root filesystem.

Now mount the real volume and create its unique sentinel file inside the mounted filesystem (mode `0444`, owned by `root:root`):

```bash
sudo mount /mnt/pgdata
sudo findmnt --mountpoint /mnt/pgdata
printf 'volume-id=pgdata-prod-01\n' | sudo tee /mnt/pgdata/.backup-sentinel >/dev/null
sudo chmod 0444 /mnt/pgdata/.backup-sentinel
```

### Layer 2: Watch the `systemd` mount directive traps

`systemd` offers several mount-related directives, and picking the wrong one turns a missing source mount into a silent skip instead of a loud alert. Verified directly against [`systemd.unit(5)`](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html) and [`systemd.service(5)`](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html):

| `systemd` directive | Behavior when `/mnt/pgdata` is NOT mounted | Enters `failed` state? | Fires `OnFailure=`? | Verdict for backups |
| --- | --- | --- | --- | --- |
| `RequiresMountsFor=/mnt/pgdata` | Pulls in mount units for `/mnt/pgdata` (including `noauto` entries in `/etc/fstab`). **Trap:** if `/mnt/pgdata` is not in `/etc/fstab`, resolves to parent `/` and starts the backup anyway | Only if a matching `.mount` unit fails | Only if `.mount` fails | Useful for auto-mounting `/etc/fstab` entries, but never rely on it alone |
| `ConditionPathIsMountPoint=/mnt/pgdata` | Silently skips running the service (`Condition check resulted in ... being skipped`) | **No** | **No** | Dangerous alone - missing mounts go unnoticed unless monitored externally |
| `AssertPathIsMountPoint=/mnt/pgdata` | Fails the queued start job and logs loudly, **but** per `systemd.unit(5)`, does *not* put the unit into `failed` state | **No** | **No** | Better logs than `Condition*=`, still skips `OnFailure=` |
| `ExecCondition=...` | Exit codes `1-254` skip cleanly without failing; only `255` or signal marks unit failed | Only on `255`/signal | Only on `255`/signal | Designed for optional skip logic, not hard backup failure |
| `ExecStartPre=...` (or wrapper pre-flight) | Any non-zero exit aborts `ExecStart=` and marks the unit `failed` | **Yes** | **Yes** | **Best choice** - guarantees `systemctl --failed`, `OnFailure=`, metrics, and alerts fire |

For production backups, combine `RequiresMountsFor=` (for volumes managed in `/etc/fstab`) with pre-flight checks inside the backup script itself (or `ExecStartPre=`) so that **every** mount failure enters the `failed` state, writes failure metrics to Prometheus, and pushes an immediate error event to OneUptime.

### Layer 3: Never confuse `findmnt --target` with `findmnt --mountpoint`

Two subtle [`findmnt(8)`](https://man7.org/linux/man-pages/man8/findmnt.8.html) behaviors break many shell wrappers:

- `findmnt -T /mnt/pgdata` (`--target`) walks **up** parent directories when `/mnt/pgdata` is unmounted, matches `/`, and exits **`0`**!
- Bare `findmnt /mnt/pgdata` (without `-M`, `-T`, or `-S`) follows `mount(8)` swap behavior and can match `/mnt/pgdata` as either a mountpoint or a source device rather than strictly as a mountpoint.
- `findmnt --mountpoint /mnt/pgdata` (`-M`) strictly checks `/proc/self/mountinfo` for an exact mount at `/mnt/pgdata` and exits **`1`** when unmounted (matching [`mountpoint -q /mnt/pgdata`](https://man7.org/linux/man-pages/man1/mountpoint.1.html) strictness, while also returning `FSTYPE` so you can reject `rootfs`, `tmpfs`, or `autofs` stubs). Taking the final line (`tail -n 1`) handles stacked mounts such as `systemd.automount` (`autofs` underneath, active `nfs4` on top).

Always follow `findmnt --mountpoint` with a `timeout`-bounded read of your sentinel file: a hung NFS share or crashed FUSE daemon still appears in `/proc/self/mountinfo` (passing `findmnt --mountpoint` with exit `0`), whereas `timeout -k 5 10 cat /mnt/pgdata/.backup-sentinel` catches both `ESTALE`/`ENOTCONN` errors and stalls within seconds (note that Linux `hard` NFS mounts in uninterruptible kernel sleep can delay signal delivery until the NFS server recovers, so pair `timeout` with `soft` or bounded `timeo`/`retrans` where appropriate, and keep `TimeoutStartSec=` on the `systemd` unit).

### Layer 4: Gate on `restic backup --json` summary fields before `forget --prune` or `restic copy`

In Restic `v0.17.0` and newer (including `v0.20.0`), Restic embeds a `summary` object directly on every snapshot in `restic snapshots --json` and emits a final `"message_type":"summary"` JSON line from `restic backup --quiet --json` ([official scripting docs](https://restic.readthedocs.io/en/stable/075_scripting.html)):

| JSON summary field | Healthy incremental run | Unmounted empty mountpoint | Partial / missing sub-mount | Gate rule |
| --- | --- | --- | --- | --- |
| `snapshot_id` | 64-char hex ID | 64-char hex ID | 64-char hex ID (even on exit `3`!) | Must be non-empty on exit `0`; if present on exit `3`, discard with `restic forget` |
| `total_files_processed` | Matches or grows vs baseline | `0` | Sharp drop vs previous snapshot | Must be `> 0` and `>= MIN_RETAIN_PCT%` (e.g., `80%`) of prior snapshot |
| `total_bytes_processed` | Matches or grows vs baseline | `0` | Sharp drop vs previous snapshot | Must be `>= MIN_RETAIN_PCT%` of prior snapshot (overflow-safe `awk` check) |
| `files_unmodified` | High (`~100%` on quiet volumes) | `0` | Drops sharply | Dropping to `0` while `files_new` spikes signals fast-path loss from a broken parent |
| `data_added_packed` | Small delta | Tiny tree-only payload (`~1-2 KiB`) | Small delta | Useful for capacity monitoring alongside `total_bytes_processed` |

## Complete production implementation

### Step 1: Configure explicit source mounts (`/etc/restic/sources.conf`)

List **every** mounted source filesystem explicitly - one line per mountpoint - so `--one-file-system` never silently skips a nested mountpoint. Use comma-separated filesystem types matching `findmnt --types`:

```bash
sudo install -d -m 700 /etc/restic
sudo tee /etc/restic/sources.conf >/dev/null <<'EOF'
# Format: mountpoint|allowed_fstypes|sentinel_relpath|expected_token|min_files
/mnt/pgdata|ext4,xfs|.backup-sentinel|volume-id=pgdata-prod-01|10
/mnt/app-uploads|nfs4,ext4,xfs|.backup-sentinel|volume-id=app-uploads-01|5
EOF
sudo chmod 600 /etc/restic/sources.conf
```

Create `/etc/restic/backup.env` (mode `600`) with plain `KEY="VALUE"` lines (no `export ` prefix, so both `systemd` `EnvironmentFile=` and Bash `set -a; source` load it without warnings):

```bash
sudo tee /etc/restic/backup.env >/dev/null <<'EOF'
RESTIC_REPOSITORY="/srv/restic-primary"
RESTIC_PASSWORD_FILE="/etc/restic/primary.pass"
RESTIC_CACHE_DIR="/var/cache/restic"

BACKUP_HOST="db-backup-01.internal.corp"
BACKUP_TAG="verified-source"
MIN_RETAIN_PCT=80
ONE_FILE_SYSTEM=1
SENTINEL_TIMEOUT_SEC=10
PROM_TEXTFILE_DIR="/var/lib/node_exporter/textfile_collector"
LOG_DIR="/var/log/restic-backup"
HEARTBEAT_URL_FILE="/etc/restic/oneuptime-backup-heartbeat.url"
WEBHOOK_SECRET_FILE="/etc/restic/oneuptime-webhook.secret"
EOF
sudo chmod 600 /etc/restic/backup.env
```

### Step 2: Install `/usr/local/sbin/offline-restic-backup.sh`

This hardened wrapper enforces all four gates, matches baseline snapshots by exact sorted path group, avoids `SIGPIPE` failures under `set -euo pipefail`, saves a forensic `restic diff` before discarding rejected or exit-code-3 snapshots, writes atomic Prometheus textfile metrics (preserving `last_success_timestamp` on failure), and sends optional HMAC-signed JSON alerts to an air-gapped OneUptime monitor:

```bash
#!/usr/bin/env bash
set -euo pipefail

# Hardened pre-flight & post-flight wrapper for offline/air-gapped Restic backups.
# Blocks unmounted sources, stale NFS/FUSE mounts, wrong volumes, exit-code-3
# partial snapshots, and sudden snapshot shrinkage BEFORE forget --prune or restic copy.

ENV_FILE="${ENV_FILE:-/etc/restic/backup.env}"
if [[ -r "$ENV_FILE" ]]; then
  set -a
  # shellcheck disable=SC1090
  source "$ENV_FILE"
  set +a
fi

RESTIC_BIN="${RESTIC_BIN:-restic}"
SOURCES_CONF="${SOURCES_CONF:-/etc/restic/sources.conf}"
BACKUP_HOST="${BACKUP_HOST:-$(hostname -f 2>/dev/null || hostname)}"
BACKUP_TAG="${BACKUP_TAG:-verified-source}"
MIN_RETAIN_PCT="${MIN_RETAIN_PCT:-80}"
ALLOW_SHRINK="${ALLOW_SHRINK:-0}"
ONE_FILE_SYSTEM="${ONE_FILE_SYSTEM:-1}"
SENTINEL_TIMEOUT_SEC="${SENTINEL_TIMEOUT_SEC:-10}"
PROM_TEXTFILE_DIR="${PROM_TEXTFILE_DIR:-/var/lib/node_exporter/textfile_collector}"
PROM_FILE="${PROM_TEXTFILE_DIR}/restic_offline_backup.prom"
LOG_DIR="${LOG_DIR:-/var/log/restic-backup}"
HEARTBEAT_URL_FILE="${HEARTBEAT_URL_FILE:-}"
WEBHOOK_SECRET_FILE="${WEBHOOK_SECRET_FILE:-}"

mkdir -p "$LOG_DIR"

TMP_DIR="$(mktemp -d)"
trap 'rm -rf "$TMP_DIR"' EXIT

NOW_EPOCH="$(date +%s)"
RUN_ID="$(date -u +%Y%m%dT%H%M%SZ)"

log() {
  printf '%s [%s] %s\n' "$(date -u +%Y-%m-%dT%H:%M:%SZ)" "$1" "$2" >&2
}

read_prev_last_success_ts() {
  if [[ -r "$PROM_FILE" ]]; then
    awk '/^restic_offline_backup_last_success_timestamp\{/ { print $NF; exit }' "$PROM_FILE" 2>/dev/null || echo "0"
  else
    echo "0"
  fi
}

write_prom_metrics() {
  local success="$1"
  local preflight_ok="$2"
  local drop_tripped="$3"
  local exit_code="$4"
  local files_processed="$5"
  local bytes_processed="$6"
  local last_success_ts

  if [[ "$success" -eq 1 ]]; then
    last_success_ts="$NOW_EPOCH"
  else
    last_success_ts="$(read_prev_last_success_ts)"
    last_success_ts="${last_success_ts:-0}"
  fi

  if [[ ! -d "$PROM_TEXTFILE_DIR" ]]; then
    return 0
  fi

  local tmp_prom="${PROM_FILE}.tmp.$$"
  cat <<PROM > "$tmp_prom"
# HELP restic_offline_backup_success 1 if the latest guarded backup passed all gates, 0 otherwise.
# TYPE restic_offline_backup_success gauge
restic_offline_backup_success{host="${BACKUP_HOST}"} ${success}
# HELP restic_offline_backup_preflight_ok 1 if all source mounts and sentinels passed pre-flight checks.
# TYPE restic_offline_backup_preflight_ok gauge
restic_offline_backup_preflight_ok{host="${BACKUP_HOST}"} ${preflight_ok}
# HELP restic_offline_backup_drop_guard_tripped 1 if the post-backup drop-ratio guard rejected the snapshot.
# TYPE restic_offline_backup_drop_guard_tripped gauge
restic_offline_backup_drop_guard_tripped{host="${BACKUP_HOST}"} ${drop_tripped}
# HELP restic_offline_backup_exit_code Exit code from the latest guarded backup run.
# TYPE restic_offline_backup_exit_code gauge
restic_offline_backup_exit_code{host="${BACKUP_HOST}"} ${exit_code}
# HELP restic_offline_backup_files_processed Total files processed in the latest backup run.
# TYPE restic_offline_backup_files_processed gauge
restic_offline_backup_files_processed{host="${BACKUP_HOST}"} ${files_processed}
# HELP restic_offline_backup_bytes_processed Total bytes processed in the latest backup run.
# TYPE restic_offline_backup_bytes_processed gauge
restic_offline_backup_bytes_processed{host="${BACKUP_HOST}"} ${bytes_processed}
# HELP restic_offline_backup_last_run_timestamp Unix timestamp of the latest backup attempt.
# TYPE restic_offline_backup_last_run_timestamp gauge
restic_offline_backup_last_run_timestamp{host="${BACKUP_HOST}"} ${NOW_EPOCH}
# HELP restic_offline_backup_last_success_timestamp Unix timestamp of the last verified healthy backup.
# TYPE restic_offline_backup_last_success_timestamp gauge
restic_offline_backup_last_success_timestamp{host="${BACKUP_HOST}"} ${last_success_ts}
PROM
  chmod 0644 "$tmp_prom"
  mv -f "$tmp_prom" "$PROM_FILE"
}

notify_oneuptime() {
  local status="$1"
  local reason="$2"
  local exit_code="$3"
  local snapshot_id="$4"
  local files_processed="$5"
  local bytes_processed="$6"

  if [[ -z "$HEARTBEAT_URL_FILE" || ! -r "$HEARTBEAT_URL_FILE" ]]; then
    return 0
  fi

  local url payload ts sig
  url="$(tr -d '[:space:]' < "$HEARTBEAT_URL_FILE")"
  [[ -n "$url" ]] || return 0

  payload="$(jq -cn \
    --arg status "$status" \
    --arg host "$BACKUP_HOST" \
    --arg reason "$reason" \
    --arg snapshot_id "$snapshot_id" \
    --arg run_id "$RUN_ID" \
    --argjson exit_code "$exit_code" \
    --argjson files_processed "$files_processed" \
    --argjson bytes_processed "$bytes_processed" \
    '{status:$status,host:$host,reason:$reason,snapshot_id:$snapshot_id,run_id:$run_id,exit_code:$exit_code,files_processed:$files_processed,bytes_processed:$bytes_processed}')"

  local curl_args=(-fsS --max-time 15 -H "Content-Type: application/json" -d "$payload")
  if [[ -n "$WEBHOOK_SECRET_FILE" && -r "$WEBHOOK_SECRET_FILE" ]]; then
    local secret
    secret="$(tr -d '\r\n' < "$WEBHOOK_SECRET_FILE")"
    if [[ -n "$secret" ]]; then
      ts="$(date +%s)"
      sig="$(printf '%s.%s' "$ts" "$payload" | openssl dgst -sha256 -hmac "$secret" | awk '{print $NF}')"
      curl_args+=(-H "X-OneUptime-Signature: t=${ts},v1=${sig}")
    fi
  fi

  if ! curl "${curl_args[@]}" "$url" >/dev/null 2>&1; then
    log "WARN" "Failed to deliver OneUptime heartbeat notification to ${url}"
  fi
}

fail_and_exit() {
  local code="$1"
  local preflight_ok="$2"
  local drop_tripped="$3"
  local reason="$4"
  local snap_id="${5:-none}"
  local files="${6:-0}"
  local bytes="${7:-0}"

  log "ERROR" "${reason} (exit=${code})"
  write_prom_metrics 0 "$preflight_ok" "$drop_tripped" "$code" "$files" "$bytes"
  notify_oneuptime "error" "$reason" "$code" "$snap_id" "$files" "$bytes"
  exit "$code"
}

for bin in "$RESTIC_BIN" jq findmnt timeout; do
  if ! command -v "$bin" >/dev/null 2>&1; then
    log "ERROR" "Required dependency not found in PATH: ${bin}"
    write_prom_metrics 0 0 0 18 0 0
    exit 18
  fi
done

if [[ ! -r "$SOURCES_CONF" ]]; then
  fail_and_exit 19 0 0 "sources_conf_unreadable:${SOURCES_CONF}"
fi

# ---------------------------------------------------------------------------
# GATE 1 & GATE 2: Pre-flight mountpoint, filesystem type, sentinel, min-files
# ---------------------------------------------------------------------------
TARGETS=()

while IFS= read -r raw_line || [[ -n "$raw_line" ]]; do
  line="${raw_line%%#*}"
  line="$(printf '%s' "$line" | sed 's/^[[:space:]]*//;s/[[:space:]]*$//')"
  [[ -n "$line" ]] || continue

  IFS='|' read -r mp allowed_fstypes sentinel_rel expected_token min_files <<< "$line"
  [[ "$mp" != "/" ]] && mp="${mp%/}"

  if [[ -z "$mp" || ! -d "$mp" ]]; then
    fail_and_exit 20 0 0 "mountpoint_dir_missing:${mp}"
  fi

  # Gate 1: Strict mountpoint check (--mountpoint / -M, NEVER --target / -T).
  # Taking the last line handles stacked mounts (e.g., systemd.automount autofs + nfs4).
  if ! fstype_out="$(findmnt --mountpoint "$mp" --noheadings --raw --output FSTYPE 2>/dev/null)"; then
    fail_and_exit 20 0 0 "mount_not_mounted:${mp}"
  fi
  fstype="$(printf '%s\n' "$fstype_out" | tail -n 1)"
  if [[ -z "$fstype" ]]; then
    fail_and_exit 20 0 0 "mount_not_mounted:${mp}"
  fi

  if [[ -n "$allowed_fstypes" && ",${allowed_fstypes}," != *",${fstype},"* ]]; then
    fail_and_exit 20 0 0 "mount_wrong_fstype:${mp}:got=${fstype}:allowed=${allowed_fstypes}"
  fi

  # Gate 2: Sentinel read under bounded timeout (catches hung NFS/FUSE + wrong volume)
  sentinel_path="${mp%/}/${sentinel_rel}"
  if ! token_read="$(timeout -k 5 "${SENTINEL_TIMEOUT_SEC}" cat "$sentinel_path" 2>/dev/null)"; then
    fail_and_exit 21 0 0 "sentinel_unreadable_or_timeout:${sentinel_path}"
  fi
  token_read="$(printf '%s' "$token_read" | tr -d '\r\n')"
  if [[ "$token_read" != "$expected_token" ]]; then
    fail_and_exit 21 0 0 "sentinel_token_mismatch:${sentinel_path}"
  fi

  # Gate 2b: Minimum file count floor (stay on same filesystem, bounded timeout, no SIGPIPE)
  min_files="${min_files:-1}"
  file_sample_count="$( { timeout -k 5 "${SENTINEL_TIMEOUT_SEC}" find "$mp" -maxdepth 3 -xdev -type f 2>/dev/null || true; } | head -n "$min_files" | wc -l | tr -d ' ' )"
  if [[ "$file_sample_count" -lt "$min_files" ]]; then
    fail_and_exit 22 0 0 "min_files_below_floor:${mp}:found=${file_sample_count}:min=${min_files}"
  fi

  log "INFO" "Pre-flight OK: ${mp} (fstype=${fstype}, sentinel=matched, sample_files>=${file_sample_count})"
  TARGETS+=("$mp")
done < "$SOURCES_CONF"

if [[ "${#TARGETS[@]}" -eq 0 ]]; then
  fail_and_exit 19 0 0 "no_sources_configured"
fi

# ---------------------------------------------------------------------------
# BASELINE: Fetch latest prior verified snapshot summary for exact path group
# ---------------------------------------------------------------------------
PATH_FILTER_ARGS=()
for t in "${TARGETS[@]}"; do
  PATH_FILTER_ARGS+=(--path "$t")
done

WANT_PATHS_JSON="$(printf '%s\n' "${TARGETS[@]}" | jq -R . | jq -sc 'sort')"
PREV_JSON="$("$RESTIC_BIN" snapshots --json --host "$BACKUP_HOST" --tag "$BACKUP_TAG" "${PATH_FILTER_ARGS[@]}" 2>/dev/null || echo '[]')"
PREV_ENTRY="$(printf '%s' "$PREV_JSON" | jq -c --argjson want "$WANT_PATHS_JSON" '(. // []) | map(select((.paths | sort) == $want)) | sort_by(.time) | last // empty')"
PREV_SNAP_ID="$(printf '%s' "$PREV_ENTRY" | jq -r '.id // empty')"
PREV_FILES=0
PREV_BYTES=0

if [[ -n "$PREV_SNAP_ID" ]]; then
  PREV_FILES="$(printf '%s' "$PREV_ENTRY" | jq -r '.summary.total_files_processed // -1')"
  PREV_BYTES="$(printf '%s' "$PREV_ENTRY" | jq -r '.summary.total_bytes_processed // -1')"
  if [[ "$PREV_FILES" -lt 0 || "$PREV_BYTES" -lt 0 ]]; then
    # Fallback for snapshots created before Restic 0.17 snapshot summaries
    STATS_JSON="$("$RESTIC_BIN" stats --json "$PREV_SNAP_ID")"
    PREV_FILES="$(printf '%s' "$STATS_JSON" | jq -r '.total_file_count // 0')"
    PREV_BYTES="$(printf '%s' "$STATS_JSON" | jq -r '.total_size // 0')"
  fi
  log "INFO" "Baseline snapshot ${PREV_SNAP_ID:0:8}: files=${PREV_FILES}, bytes=${PREV_BYTES}"
else
  log "INFO" "No prior ${BACKUP_TAG} snapshot found for this host/path group; establishing baseline."
fi

# ---------------------------------------------------------------------------
# GATE 3: Execute restic backup --quiet --json and enforce strict exit code 0
# ---------------------------------------------------------------------------
BACKUP_ARGS=(backup --quiet --json --host "$BACKUP_HOST" --tag "$BACKUP_TAG")
if [[ "$ONE_FILE_SYSTEM" -eq 1 ]]; then
  BACKUP_ARGS+=(--one-file-system)
fi
BACKUP_ARGS+=("${TARGETS[@]}")

STDOUT_LOG="${TMP_DIR}/restic.stdout"
STDERR_LOG="${TMP_DIR}/restic.stderr"

set +e
"$RESTIC_BIN" "${BACKUP_ARGS[@]}" >"$STDOUT_LOG" 2>"$STDERR_LOG"
RESTIC_RC=$?
set -e

SUMMARY_LINE="$(jq -c 'select(.message_type == "summary")' "$STDOUT_LOG" 2>/dev/null | tail -n 1 || true)"
NEW_SNAP_ID="$(printf '%s' "$SUMMARY_LINE" | jq -r '.snapshot_id // empty' 2>/dev/null || true)"
NEW_FILES="$(printf '%s' "$SUMMARY_LINE" | jq -r '.total_files_processed // 0' 2>/dev/null || echo 0)"
NEW_BYTES="$(printf '%s' "$SUMMARY_LINE" | jq -r '.total_bytes_processed // 0' 2>/dev/null || echo 0)"
NEW_FILES="${NEW_FILES:-0}"
NEW_BYTES="${NEW_BYTES:-0}"

if [[ "$RESTIC_RC" -ne 0 ]]; then
  if [[ "$RESTIC_RC" -eq 3 && -n "$NEW_SNAP_ID" ]]; then
    log "WARN" "Restic exited 3 (incomplete snapshot ${NEW_SNAP_ID:0:8}); discarding incomplete snapshot."
    cat "$STDERR_LOG" >&2 || true
    if "$RESTIC_BIN" forget --quiet "$NEW_SNAP_ID" >/dev/null 2>&1; then
      fail_and_exit 3 1 0 "incomplete_snapshot_discarded:${NEW_SNAP_ID:0:8}" "$NEW_SNAP_ID" "$NEW_FILES" "$NEW_BYTES"
    else
      log "ERROR" "Failed to discard incomplete snapshot ${NEW_SNAP_ID:0:8}; remove manually before forget --prune or restic copy."
      fail_and_exit 3 1 0 "incomplete_snapshot_discard_failed:${NEW_SNAP_ID:0:8}" "$NEW_SNAP_ID" "$NEW_FILES" "$NEW_BYTES"
    fi
  fi
  cat "$STDERR_LOG" >&2 || true
  fail_and_exit "$RESTIC_RC" 1 0 "restic_backup_failed:rc=${RESTIC_RC}" "${NEW_SNAP_ID:-none}" "$NEW_FILES" "$NEW_BYTES"
fi

if [[ -z "$NEW_SNAP_ID" ]]; then
  fail_and_exit 24 1 0 "missing_snapshot_id_in_summary" "none" "$NEW_FILES" "$NEW_BYTES"
fi

# ---------------------------------------------------------------------------
# GATE 4: Post-backup non-empty & drop-ratio guard (BEFORE forget --prune/copy)
# ---------------------------------------------------------------------------
DROP_REASON=""
if [[ "$NEW_FILES" -eq 0 ]]; then
  DROP_REASON="empty_snapshot:files=0"
elif [[ "$ALLOW_SHRINK" -ne 1 && "$PREV_FILES" -gt 0 ]]; then
  if awk -v prev="$PREV_FILES" -v cur="$NEW_FILES" -v pct="$MIN_RETAIN_PCT" 'BEGIN { exit !(cur * 100 < prev * pct) }'; then
    DROP_REASON="file_count_drop:prev=${PREV_FILES}:new=${NEW_FILES}:min_pct=${MIN_RETAIN_PCT}"
  elif awk -v prev="$PREV_BYTES" -v cur="$NEW_BYTES" -v pct="$MIN_RETAIN_PCT" 'BEGIN { exit !(prev > 0 && cur * 100 < prev * pct) }'; then
    DROP_REASON="byte_size_drop:prev=${PREV_BYTES}:new=${NEW_BYTES}:min_pct=${MIN_RETAIN_PCT}"
  fi
fi

if [[ -n "$DROP_REASON" ]]; then
  DIFF_LOG="${LOG_DIR}/anomaly-${RUN_ID}-${NEW_SNAP_ID:0:8}.diff"
  if [[ -n "$PREV_SNAP_ID" ]]; then
    "$RESTIC_BIN" diff "$PREV_SNAP_ID" "$NEW_SNAP_ID" >"$DIFF_LOG" 2>&1 || true
    log "ERROR" "Drop-ratio guard tripped (${DROP_REASON}). Forensic diff saved to ${DIFF_LOG}."
  fi
  # Remove suspect snapshot (without --prune) so latest stays on the last healthy snapshot
  # and downstream restic forget --prune or restic copy never propagates an empty/truncated tree.
  # Any newly uploaded blobs remain unreferenced until the next healthy scheduled prune.
  if "$RESTIC_BIN" forget --quiet "$NEW_SNAP_ID" >/dev/null 2>&1; then
    discard_note="discarded=${NEW_SNAP_ID:0:8}"
  else
    log "ERROR" "Failed to discard suspect snapshot ${NEW_SNAP_ID:0:8}; remove manually before forget --prune or restic copy."
    discard_note="discard_failed=${NEW_SNAP_ID:0:8}"
  fi
  fail_and_exit 23 1 1 "drop_guard_rejected:${DROP_REASON}:${discard_note}" "$NEW_SNAP_ID" "$NEW_FILES" "$NEW_BYTES"
fi

log "INFO" "Verified snapshot ${NEW_SNAP_ID:0:8} saved (files=${NEW_FILES}, bytes=${NEW_BYTES}). Safe for forget --prune and restic copy."
write_prom_metrics 1 1 0 0 "$NEW_FILES" "$NEW_BYTES"
notify_oneuptime "healthy" "backup_verified" 0 "$NEW_SNAP_ID" "$NEW_FILES" "$NEW_BYTES"
exit 0
```

Make it executable and restrict ownership:

```bash
sudo chmod 750 /usr/local/sbin/offline-restic-backup.sh
sudo chown root:root /usr/local/sbin/offline-restic-backup.sh
```

When you legitimately delete more than 20% of a dataset (for example, after an archive migration), run a single intentional override so the new smaller baseline is accepted explicitly:

```bash
sudo ALLOW_SHRINK=1 /usr/local/sbin/offline-restic-backup.sh
```

### Step 3: Gate `restic forget --prune` and `restic copy` strictly on verified snapshots

Never run `restic forget --prune` inside a cron line joined by `;` after `restic backup`. Chain retention and offline replication strictly on exit `0` of `offline-restic-backup.sh` and filter on `--tag verified-source`:

```bash
# Export RESTIC_* variables from backup.env, then run retention ONLY after exit 0
set -a
# shellcheck source=/dev/null
source /etc/restic/backup.env
set +a
/usr/local/sbin/offline-restic-backup.sh && \
  restic forget --tag verified-source --keep-daily 14 --keep-weekly 8 --prune

# When the offline rotation disk is docked, replicate only verified snapshots
restic -r /mnt/offline-disk/restic-repo \
  --password-file /etc/restic/offline.pass \
  copy \
  --from-repo /srv/restic-primary \
  --from-password-file /etc/restic/primary.pass \
  --tag verified-source
```

For the full append-only offline replication, cold readback verification, and tight-disk pruning workflow around this step, pair this script with [How to Copy Restic Snapshots to Offline Disks Without Mirroring Deletions](https://oneuptime.com/blog/post/2026-12-03-copy-restic-snapshots-to-offline-disks/view), [Schedule Restic Data Readback Checks Before Returning Offline Backup Disks](https://oneuptime.com/blog/post/2026-12-04-schedule-restic-data-readback-checks-offline-backup-disks/view), and [Reclaim Space on a Nearly Full Offline Restic Disk When Prune Needs Room](https://oneuptime.com/blog/post/2026-12-04-reclaim-space-nearly-full-offline-restic-disk-prune/view).

### Step 4: Wire `systemd` units without silent condition skips

```mermaid
flowchart LR
    M["Immutable mountpoint (chattr +i on /)"] --> S["systemd restic-offline-backup.service"]
    S -->|"RequiresMountsFor + ExecStart"| W["offline-restic-backup.sh (4 gates)"]
    W -->|"Exit 0"| R["Primary Repo -> restic forget --prune -> restic copy"]
    W -->|"Exit 20, 21, 22, 23, or 3"| F["Unit enters failed state -> OnFailure="]
    W --> P["node_exporter textfile (.prom) -> Air-Gapped Prometheus"]
    W --> O["HMAC JSON POST -> Air-Gapped OneUptime Monitor"]
    P --> O
```

Create `/etc/systemd/system/restic-offline-backup.service`:

```ini
[Unit]
Description=Guarded offline-staged Restic backup with mount and drop-ratio checks
After=local-fs.target remote-fs.target
# Pulls in fstab mount units for /mnt/pgdata and /mnt/app-uploads if defined.
# Do NOT replace the wrapper pre-flight with ConditionPathIsMountPoint=,
# because failed conditions silently skip the unit and never trigger OnFailure=.
RequiresMountsFor=/mnt/pgdata /mnt/app-uploads /srv/restic-primary
# Optional: create a systemd OnFailure template unit (or remove if relying solely on Prometheus + OneUptime)
OnFailure=restic-backup-failure-notify@%n.service

[Service]
Type=oneshot
EnvironmentFile=/etc/restic/backup.env
# Fast fail into OnFailure= if /srv/restic-primary is a dedicated backup mount (omit if stored on /,
# or check inside the wrapper if you want immediate .prom + webhook alerts when the repo mount is missing)
ExecStartPre=/usr/bin/findmnt --mountpoint /srv/restic-primary --noheadings
ExecStart=/usr/local/sbin/offline-restic-backup.sh
Nice=10
IOSchedulingClass=best-effort
IOSchedulingPriority=4
TimeoutStartSec=4h
StandardOutput=journal
StandardError=journal
```

Create `/etc/systemd/system/restic-offline-backup.timer`:

```ini
[Unit]
Description=Nightly guarded Restic backup timer

[Timer]
OnCalendar=*-*-* 02:00:00
RandomizedDelaySec=5m
Persistent=true

[Install]
WantedBy=timers.target
```

Reload and enable the timer:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now restic-offline-backup.timer
```

## Alerting in an air-gapped Prometheus and OneUptime environment

In an isolated network running [air-gapped OneUptime](https://oneuptime.com/enterprise/air-gapped) (deployed via the [air-gapped installation guide](https://oneuptime.com/docs/en/installation/air-gapped)), missing source mounts must wake an engineer before the next vault disk rotation. You get two independent alerting paths out of the box:

### 1. Prometheus alert rules on the `node_exporter` textfile collector

Ensure `node_exporter` is started with `--collector.textfile.directory=/var/lib/node_exporter/textfile_collector`, then add these rules to your internal Prometheus server:

```yaml
groups:
  - name: restic-offline-source-guards
    rules:
      - alert: ResticSourceMountMissing
        expr: restic_offline_backup_preflight_ok == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Restic pre-flight blocked backup on {{ $labels.host }}"
          description: "Source mount, filesystem type, sentinel, or min-file floor failed on {{ $labels.host }}. Inspect restic_offline_backup_exit_code and journalctl -u restic-offline-backup.service. No snapshot was created."

      - alert: ResticBackupDropGuardTripped
        expr: restic_offline_backup_drop_guard_tripped == 1
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Restic drop-ratio guard rejected truncated snapshot on {{ $labels.host }}"
          description: "Snapshot shrank beyond threshold and was discarded before prune/copy. Inspect /var/log/restic-backup/anomaly-*.diff."

      - alert: ResticVerifiedBackupStale
        expr: (time() - restic_offline_backup_last_success_timestamp) > 93600
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "No verified Restic backup on {{ $labels.host }} in over 26 hours"
          description: "Last healthy snapshot timestamp has not advanced. Check systemctl status restic-offline-backup.service."

      - alert: ResticBackupMetricsAbsent
        expr: absent(restic_offline_backup_last_success_timestamp{host="db-backup-01.internal.corp"})
        for: 15m
        labels:
          severity: warning
        annotations:
          summary: "Restic backup textfile metrics missing for db-backup-01.internal.corp"
          description: "node_exporter stopped reporting restic_offline_backup_last_success_timestamp. Check host availability, node_exporter textfile permissions, and backup timer."
```

Notice why the wrapper preserves `restic_offline_backup_last_success_timestamp` on failure instead of overwriting it: if a mount stays unmounted across two nightly windows or the `systemd` timer is disabled while `node_exporter` keeps scraping, `ResticVerifiedBackupStale` fires reliably. If the backup host itself stops reporting to Prometheus (making the series go stale and disappear), `ResticBackupMetricsAbsent` (plus the OneUptime dead-man's switch below) catches the silence.

### 2. Direct dead-man's switch and failure push to a OneUptime Incoming Request Monitor

Point `/etc/restic/oneuptime-backup-heartbeat.url` (mode `600`) at an internal [OneUptime Incoming Request Monitor](https://oneuptime.com/docs/en/monitor/incoming-request-monitor), and optionally place your inbound webhook signing secret in `/etc/restic/oneuptime-webhook.secret` (mode `600`) so the script signs each JSON payload with `X-OneUptime-Signature: t=<epoch>,v1=<hmac-sha256>`.

Configure three criteria top-to-bottom on the Incoming Request Monitor:

1. **Silence / dead-man's switch (top rule):** `Incoming Request` -> `Not Recieved In Minutes` (exact UI label) set to `1560` (26 hours for a nightly job) -> mark **Offline** and open an incident. Catches hosts that froze, powered off, or had their timer disabled.
2. **Immediate failure rule:** `Request Body` `Contains` compact JSON `"status":"error"` (avoid matching the bare word `error` against JSON key names) -> mark **Offline** and open a high-severity incident immediately on exit `20`, `21`, `22`, `23`, or `3`.
3. **Healthy / auto-resolve rule:** `Request Body` `Contains` `"status":"healthy"` -> mark **Online** and auto-resolve prior incidents once the mount is restored and a verified snapshot passes all four gates.

For routing alerts cleanly to on-premises chat, SMTP, or paging relays without cloud egress, see [Air-Gapped Alerting: Deliver Incident Notifications Without Cloud Services](https://oneuptime.com/blog/post/2026-11-20-air-gapped-alerting-incident-notifications-without-cloud/view).

## End-to-end verification results

We ran `offline-restic-backup.sh` live against `restic 0.20.0` (using a `findmnt` mock table on macOS to simulate Linux `/proc/self/mountinfo` state transitions cleanly while running the exact unmodified wrapper script and verifying HMAC-SHA256 webhook delivery against a local HTTP endpoint) across all five scenarios:

```text
=== TEST 1: Healthy Mounted Source (Baseline Snapshot 1) ===
2026-12-06T22:56:34Z [INFO] Pre-flight OK: /tmp/restic-verify/mnt/pgdata (fstype=xfs, sentinel=matched, sample_files>=5)
2026-12-06T22:56:35Z [INFO] No prior verified-source snapshot found for this host/path group; establishing baseline.
2026-12-06T22:56:35Z [INFO] Verified snapshot 20b324a5 saved (files=17, bytes=3670041). Safe for forget --prune and restic copy.
TEST1_EXIT=0
Snapshot count: 1

=== TEST 2: Unmounted Source Mountpoint (Gate 1 blocks, 0 snapshots created) ===
2026-12-06T22:56:36Z [ERROR] mount_not_mounted:/tmp/restic-verify/mnt/pgdata (exit=20)
TEST2_EXIT=20
restic_offline_backup_success{host="backup-node-01"} 0
restic_offline_backup_preflight_ok{host="backup-node-01"} 0
restic_offline_backup_last_success_timestamp{host="backup-node-01"} 1796597794
Snapshot count: 1

=== TEST 3: Wrong Disk Mounted (Passes Gate 1, Gate 2 Sentinel rejects, 0 snapshots) ===
2026-12-06T22:56:37Z [ERROR] sentinel_token_mismatch:/tmp/restic-verify/mnt/pgdata/.backup-sentinel (exit=21)
TEST3_EXIT=21
Snapshot count: 1

=== TEST 4: Partial Sub-Mount Missing / >20% Drop (Gate 4 catches, logs diff, discards snap) ===
2026-12-06T22:56:38Z [INFO] Pre-flight OK: /tmp/restic-verify/mnt/pgdata (fstype=xfs, sentinel=matched, sample_files>=5)
2026-12-06T22:56:39Z [INFO] Baseline snapshot 20b324a5: files=17, bytes=3670041
2026-12-06T22:56:40Z [ERROR] Drop-ratio guard tripped (file_count_drop:prev=17:new=5:min_pct=80). Forensic diff saved to /tmp/restic-verify/logs/anomaly-20261206T225638Z-cf2a5f02.diff.
2026-12-06T22:56:41Z [ERROR] drop_guard_rejected:file_count_drop:prev=17:new=5:min_pct=80:discarded=cf2a5f02 (exit=23)
TEST4_EXIT=23
restic_offline_backup_drop_guard_tripped{host="backup-node-01"} 1
Snapshot count after Gate 4 discard: 1

=== TEST 5: Restored Healthy Source (Incremental fast-path preserved) ===
2026-12-06T22:56:43Z [INFO] Verified snapshot 73e446b8 saved (files=17, bytes=3670041). Safe for forget --prune and restic copy.
TEST5_EXIT=0
{"id":"20b324a5","tags":["verified-source"],"files":17,"new":17,"unmod":0,"bytes":3670041}
{"id":"73e446b8","tags":["verified-source"],"files":17,"new":0,"unmod":17,"bytes":3670041}
```

Look closely at the final two lines of Test 5: snapshot `73e446b8` recorded `"new":0,"unmod":17`. Because Gate 1 blocked the unmounted run, Gate 2 blocked the wrong-disk run, and Gate 4 saved the forensic `restic diff` and discarded the truncated snapshot `cf2a5f02` before it could become `latest`, both your retention history and Restic's incremental metadata fast path stayed intact.

## Summary

- **Never treat `restic backup` exit `0` as proof that source volumes were mounted.** An unmounted Linux mountpoint is still a readable empty directory on `/`, so Restic exits `0`, saves a zero-byte snapshot, and lets `restic forget --keep-last N --prune` evict good snapshots.
- **Treat exit code `3` as an incomplete snapshot that must be discarded or quarantined**, not a harmless warning.
- **Combine four layers of protection:** `chattr +i` on the unmounted mountpoint directory, `systemd` units that actually fail on missing mounts (`ExecStartPre=` + `OnFailure=`, not `ConditionPathIsMountPoint=` alone), strict `findmnt --mountpoint` + `timeout`-wrapped sentinel checks before Restic runs, and a post-backup JSON drop-ratio guard before `restic forget --prune` or `restic copy` ever touches your offline vault disks.
- **Monitor both failure pushes and silence** via Prometheus `node_exporter` textfile metrics and an internal air-gapped OneUptime Incoming Request Monitor so an unmounted source volume pages your team immediately rather than weeks later during a restore.
