# How to Copy Restic Snapshots to Offline Disks Without Mirroring Deletions

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Restic, Backup, Air-Gapped, Disaster Recovery, Storage

Description: Use restic copy with --copy-chunker-params and separate keys to replicate snapshots onto offline disks without propagating primary-side deletions or corruption.

You plug in your weekly offline backup drive, run your sync script, and see zero errors. Weeks later, a misconfigured `restic forget --prune` job or an attacker on your primary backup server wipes older snapshots from the primary repository. On the next rotation, your `rsync -a --delete` or `rclone sync` script mirrors those deletions straight onto the removable disk. Your offline recovery history disappears in seconds.

Dropping `--delete` from `rsync` or switching to `rclone copy` does not fix the design flaw. File-level sync tools treat an encrypted Restic repository as opaque files: they clone the same encryption keys, stack duplicate index files after every primary `prune`, and overwrite healthy pack files on the offline disk if ransomware or storage corruption modifies files in place.

Restic solves this natively with `restic copy`. It replicates snapshots at the repository protocol level into an independent destination repository with its own password and master key, appends only snapshots not already present, never deletes destination snapshots, and verifies ciphertext authentication on every blob before writing it.

Every command and output below was reproduced locally using [Restic v0.20.0](https://github.com/restic/restic/releases/tag/v0.20.0) and verified against the [Restic v0.20.0 repository docs](https://restic.readthedocs.io/en/v0.20.0/045_working_with_repos.html#copying-snapshots-between-repositories).

```mermaid
flowchart LR
    P["Primary Restic Repo (Key A)"]
    P -->|"rsync --delete or rclone sync"| M["Mirror Disk (Same Key A)"]
    P -->|"restic copy (append-only, MAC verified)"| O["Offline Disk Repo (Key B)"]
    D["Primary forget --prune or tampering"] --> P
    D -.->|"Propagates delete or corrupt packs"| M
    O -->|"Keeps pruned snapshots, blocks corrupt packs"| R["Clean Offline Restore"]
```

## Why file-level syncing breaks offline isolation

File-level sync tools (`rsync`, `rclone sync`, `rclone copy`) are designed to make directory trees match. For an offline backup disk, that breaks four properties you rely on during an incident:

1. **Source deletions propagate with `rsync --delete` and `rclone sync`.** When `forget --prune` removes old snapshots, indexes, and packs on the primary repository, the next mirror run removes them from the offline disk too.
2. **Omitting `--delete` drifts indexes and still spreads corruption.** Every primary `prune` writes new repacked packs and replacement indexes while deleting obsolete ones. Running `rsync -a` without `--delete` keeps both generations stacked together, causing pack bloat and duplicate-pack warnings in `restic check`. Worse, if ransomware or disk corruption overwrites an existing pack or `config` file in place on the primary repo, `rsync -a` still overwrites the healthy copy on the offline disk.
3. **Encryption keys are shared.** File-level copying clones `keys/` and the master key verbatim. Anyone who compromises the primary repository password can decrypt or wipe the offline disk whenever it is attached.
4. **No repository locking.** Copying a live primary repository without Restic locks risks capturing a torn state mid-backup or mid-prune.

| Behavior | `restic copy` | `rsync -a --delete` | `rsync -a` (no `--delete`) | `rclone sync` | `rclone copy` |
| --- | --- | --- | --- | --- | --- |
| Survives primary `forget --prune` | Yes (append-only) | No | Partial (bloats packs/indexes) | No | Partial (bloats packs/indexes) |
| Blocks tampered source packs | Yes (MAC check fails) | No (overwrites) | No (overwrites) | No (overwrites) | No (overwrites) |
| Separate key and password | Yes | No | No | No | No |
| Independent offline retention | Yes | No | No | No | No |
| Respects Restic repo locks | Yes (read + append) | No | No | No | No |
| Transfer overhead | Re-encrypts new blobs | Raw file delta | Raw file delta | Raw file delta | Raw file delta |

## How `restic copy` works under the hood

In Restic v0.20.0 ([`cmd/restic/cmd_copy.go`](https://github.com/restic/restic/blob/v0.20.0/cmd/restic/cmd_copy.go)), `restic copy` enforces append-only replication across four steps:

- **Lock separation:** It opens `--from-repo` with a non-exclusive read lock (or `--no-lock` on read-only storage) and opens `--repo` with an append-only lock. It never requests an exclusive lock on the offline disk and has no delete path against the destination.
- **Persistent snapshot identity:** Each copied snapshot gets a new destination ID, clears `parent` (repo-local), and stores the source snapshot ID in its `original` field (or preserves an existing `original` ID on multi-hop copies). Subsequent runs match destination `original` IDs (and snapshot IDs) plus snapshot metadata (`Time`, `Tree`, `Hostname`, `Username`, `UID`, `GID`, `Paths`, `Tags`, `Excludes`) and skip already-copied snapshots.
- **Blob deduplication and re-encryption:** After walking the source snapshot's trees to list referenced blobs, Restic checks the destination index before copying any tree or data blob. Only blobs missing from the destination are read from source packs, decrypted and verified under the source key, re-encrypted under the destination key, and packed onto the offline disk.
- **Resumability:** Per the [official docs](https://restic.readthedocs.io/en/v0.20.0/045_working_with_repos.html#copying-snapshots-between-repositories), an interrupted copy resumes on rerun, losing at most about 10 minutes of uncommitted index progress.

```mermaid
sequenceDiagram
    participant P as Primary Repo - Key A
    participant C as restic copy v0.20.0
    participant O as Offline Repo - Key B

    Note over P,O: Rotation 1 with Snap1 and Snap2
    C->>P: Read lock, list Snap1 and Snap2
    C->>O: Append lock, load index
    C->>P: Read and verify missing blobs
    C->>O: Re-encrypt with Key B, save Snap1' and Snap2'

    Note over P: Primary deletes file, takes Snap3, runs forget --keep-last 1 --prune

    Note over P,O: Rotation 2 with only Snap3 on primary
    C->>P: Read lock, list Snap3
    C->>O: Append lock, match original IDs and index
    C->>P: Read and verify only delta blobs for Snap3
    C->>O: Append Snap3' while Snap1' and Snap2' remain intact
```

Note the documented bandwidth trade-off: because the two repositories have separate keys, `restic copy` reads and rewrites every new blob rather than doing a server-side copy. On a local primary server writing to an attached USB or SATA disk, that cost is minimal; copying out of cloud object storage will incur egress fees for new blobs.

## Step 1: Initialize the offline repository with `--copy-chunker-params`

When `restic init` creates a repository, it generates a random Rabin chunker polynomial in `config` that defines how large files split into chunks. Because `restic copy` transfers existing chunks without re-chunking, initializing the offline disk with `--copy-chunker-params` guarantees identical chunk boundaries across both repositories.

Matching chunker parameters matter if you ever fail over to direct `restic backup` runs against the offline disk after losing primary storage, or consolidate backups from multiple repositories onto one disk. Chunker parameters cannot be changed after `init`, so configure them upfront with two separate password files:

```bash
install -d -m 700 /etc/restic
install -m 600 /dev/null /etc/restic/primary.pass
install -m 600 /dev/null /etc/restic/offline.pass
# Write a distinct high-entropy passphrase into each file

# Initialize the primary repo (skip if already initialized)
restic -r /srv/restic-primary \
  --password-file /etc/restic/primary.pass \
  init

# Initialize the offline disk with matching chunker params and its own key
restic -r /mnt/offline-disk/restic-repo \
  --password-file /etc/restic/offline.pass \
  init \
  --from-repo /srv/restic-primary \
  --from-password-file /etc/restic/primary.pass \
  --copy-chunker-params
```

Check `restic cat config` on both repositories to verify distinct repository `id` values and an identical `chunker_polynomial`:

```bash
restic -r /srv/restic-primary --password-file /etc/restic/primary.pass cat config
restic -r /mnt/offline-disk/restic-repo --password-file /etc/restic/offline.pass cat config
```

```text
--- Primary repo config ---
{
  "version": 2,
  "id": "a08786949e1e2195aac87ba3acf81b0cc4af239e911a9c97d29e9f603a328322",
  "chunker_polynomial": "38b9ead2a0d3ad"
}
--- Offline repo config ---
{
  "version": 2,
  "id": "2e2fdd43a5059cb8c1a8d35e38d95248317c65e78b1535c14e6986924a4977cd",
  "chunker_polynomial": "38b9ead2a0d3ad"
}
```

### Measured deduplication impact of `--copy-chunker-params`

In a local Restic v0.20.0 test, we backed up an 8 MiB binary dump to a primary repo, copied it to two offline repos (with and without `--copy-chunker-params`), appended 4 KiB to the file, and ran a direct failover `restic backup` against each offline repo:

| Offline repo initialization | Added on direct failover backup | Offline `data/` size |
| --- | --- | --- |
| With `--copy-chunker-params` | `807.915 KiB` (`804.031 KiB` stored, tail chunk only) | `8.8M` |
| Without `--copy-chunker-params` | `8.007 MiB` (`8.003 MiB` stored, full file re-chunked) | `16M` |

Skipping `--copy-chunker-params` nearly doubled storage usage on the modified file, matching the warning in the [Restic deduplication docs](https://restic.readthedocs.io/en/v0.20.0/045_working_with_repos.html#copy-deduplication).

## Step 2: Copy snapshots incrementally to the offline disk

Replicate snapshots to the mounted offline disk with `--verbose` so Restic prints both transferred packs and skipped snapshots:

```bash
restic -r /mnt/offline-disk/restic-repo \
  --password-file /etc/restic/offline.pass \
  copy \
  --from-repo /srv/restic-primary \
  --from-password-file /etc/restic/primary.pass \
  --verbose
```

Output from copying two snapshots (`1e034a07` and `efc8e0e3`, 6.000 MiB dataset):

```text
snapshot efc8e0e3 of [/srv/app-data] at 2026-12-03 12:47:23.180209 +0000 UTC by ops@prod-db-01
  copy started, this may take a while...
  copy 16 blobs with disk size 6.004 MiB in 4 packfiles
[0:00] 100.00%  4 / 4 packs copied

snapshot 1e034a07 of [/srv/app-data] at 2026-12-03 12:47:18.023352 +0000 UTC by ops@prod-db-01
  copy started, this may take a while...
  copy 10 blobs with disk size 2.916 KiB in 2 packfiles
[0:00] 100.00%  2 / 2 packs copied

snapshot 162f485b saved, copied from source snapshot efc8e0e3
snapshot d7acaf8c saved, copied from source snapshot 1e034a07
```

Rerunning the same command skips both snapshots immediately and copies zero packs:

```text
snapshot 1e034a07 of [/srv/app-data] at 2026-12-03 12:47:18.023352 +0000 UTC by ops@prod-db-01
skipping source snapshot 1e034a07, was already copied to snapshot d7acaf8c

snapshot efc8e0e3 of [/srv/app-data] at 2026-12-03 12:47:23.180209 +0000 UTC by ops@prod-db-01
skipping source snapshot efc8e0e3, was already copied to snapshot 162f485b
```

You can scope copies to specific workloads with `--host`, `--path`, `--tag`, or explicit snapshot IDs, and pass credentials via `RESTIC_REPOSITORY`, `RESTIC_PASSWORD_FILE`, `RESTIC_FROM_REPOSITORY`, and `RESTIC_FROM_PASSWORD_FILE` (or `--from-password-command`).

## Step 3: Prove survival against source deletion and tampering

We ran two destructive drills locally against our primary repo and compared `rsync -a --delete`, `rsync -a` (without `--delete`), and `restic copy`.

### Drill 1: Primary `forget --prune` wipes older snapshots

We deleted `ledger/2026-q4.csv` on the host, created Snapshot 3 (`4b3f5d2c`), and wiped the two earlier snapshots on the primary repo:

```bash
restic -r /srv/restic-primary --password-file /etc/restic/primary.pass \
  forget --keep-last 1 --prune
```

After running each replication method against the wiped primary repository:

- **`rsync -a --delete`:** Mirror snapshots dropped to only `4b3f5d2c`. Both historical snapshots vanished.
- **`rsync -a` (no `--delete`):** Old snapshots stayed, but packs grew from 4 to 7 and indexes from 1 to 3, triggering a `restic check` warning:

```text
pack 2507062da5616dbe9c373274a524bb30c6f4aa58af57345f0262777c764e86ad contained in several indexes: {a8223073 b7ab4dd3}
Duplicate packs are non-critical, you can run `restic repair index' to correct this.
```

- **`restic copy`:** Appended only the 7 delta blobs (`2.077 KiB`) of Snapshot 3 as `f8261deb` and kept all three snapshots cleanly on the offline disk:

```text
ID        Time                 Host        Tags        Paths          Size
-------------------------------------------------------------------------------
d7acaf8c  2026-12-03 12:47:18  prod-db-01  daily       /srv/app-data  6.000 MiB
162f485b  2026-12-03 12:47:23  prod-db-01  daily       /srv/app-data  6.000 MiB
f8261deb  2026-12-03 12:47:56  prod-db-01  daily       /srv/app-data  6.000 MiB
-------------------------------------------------------------------------------
3 snapshots
```

### Drill 2: In-place pack tampering on primary

Next, we created Snapshot 4 (`d765a30c`) on primary and overwrote the first 42 bytes of its new pack file in place.

Running `rsync -a` (without `--delete`) copied the damaged pack onto the mirror and broke `restic check --read-data` (`Fatal: repository contains errors`). Running `restic copy` (with `--no-cache` when testing on the same host so Restic does not serve a cached tree pack, or anytime a data pack is damaged) failed fast during decryption verification without writing anything corrupted to the offline disk:

```text
snapshot d765a30c of [/srv/app-data] at 2026-12-03 12:48:09.441695 +0000 UTC by ops@prod-db-01
  copy started, this may take a while...
LoadTree(be273cc2) returned error decrypting blob <tree/be273cc2> from pack 686e7ec9dc029dbd153cd5df14d35454932f87c7b679391d2b4c3a5dc404e144 failed: ciphertext verification failed
```

### Verify offline integrity and byte-for-byte restore

Immediately checking the offline repository and restoring the deleted Snapshot 1 (`d7acaf8c`) proved both data integrity and exact SHA-256 recovery:

```bash
restic -r /mnt/offline-disk/restic-repo --password-file /etc/restic/offline.pass \
  check --read-data

restic -r /mnt/offline-disk/restic-repo --password-file /etc/restic/offline.pass \
  restore d7acaf8c --target /tmp/offline-restore-drill --verify

sha256sum \
  /tmp/offline-restore-drill/srv/app-data/ledger/2026-q4.csv \
  /tmp/offline-restore-drill/srv/app-data/pgdump/app-prod.dump
```

```text
check snapshots, trees and blobs
[0:00] 100.00%  3 / 3 snapshots
read all data
[0:00] 100.00%  3 / 3 packs
no errors were found

Summary: Restored 11 files/dirs (6.000 MiB) in 0:00
finished verifying 3 files in /tmp/offline-restore-drill (took 10ms)

03fed9019a6a259d450ef7d4231d6bc8814ab69913d6bd63ec049c045e8a505e  .../ledger/2026-q4.csv
406c3f96b4760d87e07fe5efa3c3d88f768d7c09ec2be0fdc35e52a2425ce1f2  .../pgdump/app-prod.dump
```

Both digests matched the pre-deletion originals byte for byte.

## Step 4: Manage independent retention on the offline disk

Because the offline disk is a standalone repository, keep a shorter window on the primary repo and longer history offline.

Pay close attention to the warning in [Restic's `forget` documentation](https://restic.readthedocs.io/en/v0.20.0/060_forget.html#security-considerations-in-append-only-mode): if a compromised client adds empty snapshots with crafted timestamps (`restic backup --time`), a count-based policy like `--keep-daily 7 --keep-weekly 4` keeps only the newest snapshot per bucket and can evict good snapshots. Use `--keep-within` for your recent safety window so **all** snapshots inside that period survive until an operator reviews a `--dry-run`:

```bash
restic -r /mnt/offline-disk/restic-repo \
  --password-file /etc/restic/offline.pass \
  forget --dry-run \
  --keep-within 30d \
  --keep-monthly 24 \
  --keep-yearly 5
```

Add `--prune` only after inspecting the dry-run output, run `restic check` afterward, and never store the offline password on automated backup clients.

| Dimension | Primary online repository | Offline removable disk |
| --- | --- | --- |
| Retention policy | `--keep-daily 7 --keep-weekly 4` | `--keep-within 30d --keep-monthly 24 --keep-yearly 5` |
| Prune trigger | Automated nightly/weekly | Manual maintenance only after `--dry-run` |
| Credential custody | Backup host secret store | Separate passphrase held off backup clients |
| Integrity check | `check --read-data-subset=5%` | `check --read-data` or rotating `--read-data-subset=1/4` |

For sizing your drive rotation pool and confirming physical disconnection after unmount, see [Set Offline Backup Rotations from Your Data-Loss Budget](https://oneuptime.com/blog/post/2026-12-01-offline-backup-rotation-data-loss-budget/view) and [Verify That Offline Backups Are Physically Disconnected](https://oneuptime.com/blog/post/2026-12-01-verify-offline-backup-physical-disconnection/view).

## Step 5: Automate copy, verification, and freshness alerts

Offline disk rotations fail silently when nobody plugs in the weekly drive or when `restic copy` exits non-zero on a tampered pack. Pair your rotation script with a [OneUptime Incoming Request Monitor](https://oneuptime.com/docs/monitor/incoming-request-monitor) configured as a dead-man's switch.

Your script sends an outbound `POST` request to `https://oneuptime.com/heartbeat/YOUR_SECRET_KEY` (or your self-hosted OneUptime URL) **only after** both `restic copy` and `restic check` succeed. In OneUptime, add a criteria rule with Filter Type `Incoming Request` and Filter Condition `Not Recieved In Minutes` (spelled that way in the dashboard) matching your rotation SLA (for example, `11520` minutes for an 8-day weekly window), turn on **Auto Resolve Incident**, and drag this criteria **above the default criteria** so it is evaluated before the default online rule. OneUptime evaluates missing heartbeats every 30 seconds in the background, paging on-call if a drive rotation is missed or fails verification.

```mermaid
flowchart TD
    A["Operator attaches and mounts offline disk"] --> B{"Mountpoint active?"}
    B -- No --> F["Exit non-zero (no heartbeat sent)"]
    B -- Yes --> C["restic copy --from-repo primary --verbose"]
    C --> D{"Copy exited 0?"}
    D -- No --> F
    D -- Yes --> E["restic check --read-data"]
    E --> G{"0 errors found?"}
    G -- No --> F
    G -- Yes --> H["Flush buffers with sync"]
    H --> I["POST JSON heartbeat to OneUptime"]
    I --> K["Operator unmounts and physically detaches disk"]
    F --> J["OneUptime silence criteria fires after SLA window (opens incident)"]
```

Store the heartbeat URL in a root-readable secret file (`/etc/restic/oneuptime-heartbeat.url`, mode `600`) because the URL contains the monitor's secret key:

```bash
#!/usr/bin/env bash
set -euo pipefail

PRIMARY_REPO="/srv/restic-primary"
PRIMARY_PASS="/etc/restic/primary.pass"
OFFLINE_MOUNT="/mnt/offline-disk"
OFFLINE_REPO="${OFFLINE_MOUNT}/restic-repo"
OFFLINE_PASS="/etc/restic/offline.pass"
HEARTBEAT_URL_FILE="/etc/restic/oneuptime-heartbeat.url"
DISK_LABEL="${1:-OFFLINE-DISK-A}"

# Refuse to write onto the root filesystem if the disk is not mounted
mountpoint -q "${OFFLINE_MOUNT}"

# Append-only snapshot replication from primary to offline disk
restic -r "${OFFLINE_REPO}" \
  --password-file "${OFFLINE_PASS}" \
  --retry-lock 5m \
  copy \
  --from-repo "${PRIMARY_REPO}" \
  --from-password-file "${PRIMARY_PASS}" \
  --verbose

# Verify repository structure and pack data (use --read-data-subset=10% on multi-TB drives)
restic -r "${OFFLINE_REPO}" \
  --password-file "${OFFLINE_PASS}" \
  check --read-data

SNAP_COUNT=$(restic -r "${OFFLINE_REPO}" \
  --password-file "${OFFLINE_PASS}" \
  snapshots --json | python3 -c 'import sys, json; print(len(json.load(sys.stdin)))')

# Flush filesystem buffers before unmount and physical removal
sync

# Notify OneUptime Incoming Request Monitor only after copy and check both succeed
if [[ -r "${HEARTBEAT_URL_FILE}" ]]; then
  HEARTBEAT_URL="$(tr -d '[:space:]' < "${HEARTBEAT_URL_FILE}")"
  if [[ -n "${HEARTBEAT_URL}" ]]; then
    PAYLOAD="$(python3 -c 'import json, sys; print(json.dumps({"status": "healthy", "disk": sys.argv[1], "snapshots": int(sys.argv[2])}))' "${DISK_LABEL}" "${SNAP_COUNT}")"
    curl -fsS --connect-timeout 10 --max-time 30 -X POST "${HEARTBEAT_URL}" \
      -H "Content-Type: application/json" \
      -d "${PAYLOAD}" \
      > /dev/null
  fi
fi

echo "Verified ${SNAP_COUNT} snapshots on ${DISK_LABEL}. Safe to unmount and disconnect."
```

Per the [OneUptime Incoming Request Monitor docs](https://oneuptime.com/docs/monitor/incoming-request-monitor), the endpoint replies `200` with `{}` immediately and processes requests asynchronously on a queue, so confirm the first test run appears on the monitor's timeline in the OneUptime UI after initial setup.

## Operational verification checklist

| Check | Command or test | Expected result |
| --- | --- | --- |
| Separate repo IDs, shared chunker | `restic cat config` on both repos | Different `id` values, same `chunker_polynomial` |
| Separate encryption keys | Open offline repo with `primary.pass` | Fails with exit code `12` (`Fatal: wrong password or no key found`) |
| Idempotent copy | Run `restic copy --verbose` twice | Second run prints `skipping source snapshot ...`, 0 packs copied |
| Deletion survival | `forget --prune` a test snapshot on primary, rerun `copy` | Deleted snapshot remains on offline disk |
| Pack integrity | `restic check --read-data` on offline disk | `no errors were found`, exit code `0` |
| Restore drill | `restic restore <id> --target /tmp/drill --verify` | Restored files match original SHA-256 digests |
| Rotation alerting | Inspect OneUptime Incoming Request Monitor timeline | Timestamp updates on verified run; silence beyond SLA opens an incident |
