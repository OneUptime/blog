# Schedule Restic Data Readback Checks Before Returning Offline Backup Disks

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Restic, Backup, Air-Gapped, Disaster Recovery, Reliability

Description: Schedule deterministic cold-disk Restic data readback checks with N/M slices, receipts, and OneUptime alerts before returning offline backup disks to storage.

Your weekly offline backup disk finishes `restic copy`, your verification script runs `restic check`, prints `no errors were found`, and exits `0`. You unmount the drive and lock it in the vault. Six months later, during an actual restore, Restic aborts mid-recovery with `ciphertext verification failed` on a corrupted data pack that has been sitting damaged on that platter for months.

Two separate blind spots cause this failure in production:

1. **Plain `restic check` never reads data pack payloads.** It verifies indexes, snapshots, tree metadata, pack existence, and pack file sizes, then stops. A flipped bit inside a data pack that preserves file size sails past plain `restic check` with exit code `0`.
2. **Running `restic check --read-data` right after `restic copy` or `restic backup` can read straight from Linux RAM page cache.** Even with `--no-cache`, Restic reads local pack files through buffered POSIX `os.Open` calls. On a server with tens of gigabytes of free RAM, newly written packs stay hot in page cache, so a bad USB bridge or silent write drop looks healthy until the disk is plugged in elsewhere.

In [How to Copy Restic Snapshots to Offline Disks Without Mirroring Deletions](https://oneuptime.com/blog/post/2026-12-03-copy-restic-snapshots-to-offline-disks/view), we replicated snapshots onto independent offline repositories with `restic copy`. This guide builds the next gate before any disk returns to offline storage: cold physical readback verification, deterministic `N/M` slice scheduling that guarantees 100% pack coverage across dock rotations, per-disk state tracking, receipts, Prometheus metrics, and alerts to an internal air-gapped OneUptime monitor.

Every command, error message, exit code, and slice count below was reproduced live against [Restic v0.20.0](https://github.com/restic/restic/releases/tag/v0.20.0) in Docker (`restic/restic:0.20.0`) and cross-checked against the [official Restic repository integrity documentation](https://restic.readthedocs.io/en/v0.20.0/045_working_with_repos.html#checking-integrity-and-consistency), the [Restic forum discussion on `--read-data` scheduling](https://forum.restic.net/t/do-you-use-check-read-data/8930/13), and the pinned `v0.20.0` Go source code.

```mermaid
flowchart TD
    A["Dock offline disk (disk-A) and finish restic copy"] --> B["Flush dirty buffers: sync -f /mnt/offline-disk"]
    B --> C["Evict OS page cache: umount + blockdev --flushbufs"]
    C --> D["Remount read-only: mount -o ro /dev/disk /mnt/offline-disk"]
    D --> E["Read per-disk cursor: /var/lib/offline-backup/disk-A.slice"]
    E --> F["Run restic --no-lock --no-cache check --read-data-subset=N/M --json"]
    F --> G{"Exit code == 0?"}
    G -- Yes --> H["Advance disk-A.slice cursor and write checksummed receipt"]
    H --> I["Update consolidated Prometheus textfile + POST healthy to OneUptime"]
    I --> J["Unmount disk-A and release to offline vault"]
    G -- No --> K["Keep disk-A.slice cursor unchanged and write failure receipt"]
    K --> L["Set success=0 metric + POST error to OneUptime immediately"]
    L --> M["Hold disk-A for SMART diagnostics and repair (DO NOT VAULT)"]
```

## Why plain `restic check` misses silent bit rot

Tracing [`cmd/restic/cmd_check.go`](https://github.com/restic/restic/blob/v0.20.0/cmd/restic/cmd_check.go), [`internal/checker/checker.go`](https://github.com/restic/restic/blob/v0.20.0/internal/checker/checker.go), and [`internal/repository/checker.go`](https://github.com/restic/restic/blob/v0.20.0/internal/repository/checker.go) in Restic v0.20.0 shows exactly what each phase of `restic check` reads from disk:

1. **`LoadIndex` (`internal/repository/checker.go:108`):** Downloads, decrypts, and parses every file in `index/`, checking for duplicate or incomplete pack index entries.
2. **`Packs` (`internal/repository/checker.go:188`):** Lists files under `data/` and checks only **existence and byte length** (`size != reposize`, line 228) against the index. It never opens or reads data pack contents.
3. **`Structure` (`internal/checker/checker.go:150`):** Loads snapshot files, decrypts and traverses every **tree** blob, and verifies that each referenced file's data blob ID is present in the index (`LookupBlobSize`, line 229). It never reads data packs.
4. **`ReadPacks` (`internal/repository/checker.go:248`):** Runs **only** when `--read-data` or `--read-data-subset` is passed. It streams each selected pack file through a SHA-256 `hashing.NewReader`, decrypts and MAC-verifies every blob, decompresses compressed blobs, checks the full pack SHA-256 against the pack filename ID (`!hash.Equal(id)`, line 469), and validates the encrypted pack header against the index.

There is also a useful hardware-diagnostics detail inside `checkPack` (`internal/repository/checker.go:352`): if a pack fails verification on the first pass, Restic automatically drops any cached entry and reads the pack a second time. If the retry succeeds, Restic still fails the check with `check successful on second attempt, original error ...` so transient USB controller or cabling faults do not slip past silently.

### Live proof: a single flipped bit fools plain `restic check`

In a local `restic/restic:0.20.0` lab repository with 10 snapshots and 20 packs (`10` data packs and `10` tree packs), we selected data pack `08fd35de08010f480220ee9e0409993564d7b7deb25e6e5cefdfdf476f34bcf3` and flipped **one single bit** (`0xbe` to `0xbf`) at byte offset `4096` without changing the file size (`524418` bytes before and after):

```bash
# 1. Plain structural check after flipping 1 bit inside a data pack
restic -r /mnt/offline-disk/restic-repo --password-file /etc/restic/offline.pass \
  check --no-cache
echo "exit=$?"
```

```text
create exclusive lock for repository
load indexes
check all packs
check snapshots, trees and blobs
[0:00] 100.00%  10 / 10 snapshots
no errors were found
exit=0
```

Plain `restic check` exited `0` with `no errors were found`. Running the same command with `--read-data` caught the single flipped bit immediately and exited `1`:

```bash
# 2. Full data readback check against the same 1-bit corruption
restic -r /mnt/offline-disk/restic-repo --password-file /etc/restic/offline.pass \
  check --no-cache --read-data
echo "exit=$?"
```

```text
create exclusive lock for repository
load indexes
check all packs
check snapshots, trees and blobs
[0:00] 100.00%  10 / 10 snapshots
read all data
pack 08fd35de08010f480220ee9e0409993564d7b7deb25e6e5cefdfdf476f34bcf3 contains 2 errors: [blob 192a829edc6653929b7fff5fce4508f445b190a9c34c2aab53fd7d91bbf971d5: decrypting blob <data/192a829e> from pack 08fd35de08010f480220ee9e0409993564d7b7deb25e6e5cefdfdf476f34bcf3 failed: ciphertext verification failed unexpected pack id 888ebabf9c14130538a159c88cdaed5ee04171a1bd1a28e09a5e2719645ea135]
[0:00] 100.00%  20 / 20 packs

The repository contains damaged pack files. These damaged files must be removed to repair the repository. This can be done using the following commands. Please read the troubleshooting guide at https://restic.readthedocs.io/en/stable/077_troubleshooting.html first.

restic repair packs 08fd35de08010f480220ee9e0409993564d7b7deb25e6e5cefdfdf476f34bcf3
restic repair snapshots --forget

Damaged pack files can be caused by backend problems, hardware problems or bugs in restic. Please open an issue at https://github.com/restic/restic/issues/new/choose for further troubleshooting!
Fatal: repository contains errors
exit=1
```

Notice that Restic caught both layers of integrity failure simultaneously: Poly1305 authenticated decryption failed on the individual blob (`ciphertext verification failed`) and the full-file SHA-256 no longer matched the pack filename (`unexpected pack id 888ebabf...`). Everything happens in memory and is discarded without writing restored files to disk, as also noted in the [Restic forum thread on `--read-data`](https://forum.restic.net/t/do-you-use-check-read-data/8930/13).

## Two caching traps that break offline verification

When you verify an offline backup disk immediately after writing to it, two independent cache layers can fool your check into reporting a healthy repository without actually reading damaged bytes off the disk.

### Trap 1: Restic's `--with-cache` masks corrupted metadata even with `--read-data`

In [`cmd/restic/cmd_check.go:182`](https://github.com/restic/restic/blob/v0.20.0/cmd/restic/cmd_check.go#L182-L227) (`prepareCheckCache`), `restic check` behaves differently depending on cache flags:

- **Default (no cache flag):** Creates an empty temporary cache directory (`restic-check-cache-*`), populates it from the repository during the check, and deletes it on exit.
- **`--no-cache`:** Disables Restic's local cache completely so no temporary cache files are written to `/tmp` or `~/.cache/restic`.
- **`--with-cache`:** Reuses your host's persistent `~/.cache/restic` directory.

Per [`internal/backend/cache/backend.go:49`](https://github.com/restic/restic/blob/v0.20.0/internal/backend/cache/backend.go#L49-L57), Restic automatically caches `index/`, `snapshots/`, and metadata (tree) pack files (`h.IsMetadata == true`), while delegating non-metadata data packs to the backend. However, `cacheBackend.Load` (`backend.go:165`) checks the local cache *before* touching the backend for every handle.

We tested this live in Docker (`restic/restic:0.20.0`) by warming `/cache`, flipping 1 bit (`0x12` to `0x13`) at offset 64 inside tree pack `01076680816b4ae45b4dd590f0522b615924a04a9b2947fe91472f63ce86ad6d`, and running `check`:

```text
# With --with-cache --read-data (corrupted tree pack on offline disk!)
read all data
[0:00] 100.00%  20 / 20 packs
no errors were found
exit=0

# With --no-cache (caught immediately!)
error for tree 9f82f4d9:
  decrypting blob <tree/9f82f4d9> from pack 01076680816b... failed: ciphertext verification failed
Fatal: repository contains errors
exit=1
```

Even with `--read-data`, `--with-cache` served the clean cached tree pack from the host's SSD and exited `0` while the offline disk held a corrupted tree pack. **Never pass `--with-cache` when verifying an offline backup disk.** Always pass `--no-cache`.

### Trap 2: The Linux kernel page-cache illusion

Disabling Restic's cache (`--no-cache`) is necessary, but it is **not sufficient** to guarantee physical disk reads.

Look at [`internal/backend/local/local.go:212`](https://github.com/restic/restic/blob/v0.20.0/internal/backend/local/local.go#L212): the local backend opens pack files with standard buffered `os.Open(b.Filename(h))` (not `O_DIRECT`). When `restic copy` or `restic backup` writes new packs via `Local.Save` (`local.go:170`), `f.Sync()` flushes dirty pages to the block device, **but leaves the clean pages resident in Linux RAM page cache**.

If you run `restic check --no-cache --read-data` right after `restic copy`, Linux satisfies `read()` syscalls for every recently written pack directly from RAM at gigabytes per second without reading a single sector back from the USB or SATA disk.

```mermaid
sequenceDiagram
    participant C as Backup Host (restic)
    participant P as Linux Page Cache (RAM)
    participant D as Offline USB/SATA Disk

    Note over C,D: Broken workflow: immediate check without evicting page cache
    C->>P: restic copy writes new pack files
    P->>D: fsync writes sectors (silent write drop or bad sector on disk)
    C->>P: restic check --no-cache --read-data
    P-->>C: Serves clean RAM copy (0 physical reads from disk!)
    Note over C: False positive exit 0; corrupted disk goes to vault

    Note over C,D: Cold-readback workflow: unmount, flush block buffers, remount ro
    C->>D: sync -f /mnt/offline-disk
    C->>P: umount /mnt/offline-disk (drops filesystem page cache)
    C->>P: blockdev --flushbufs /dev/disk (drops block buffer cache)
    C->>D: mount -o ro /dev/disk /mnt/offline-disk
    C->>D: restic --no-lock --no-cache check --read-data-subset=N/M
    D-->>C: Physical sector read returns corrupted bytes
    Note over C: Exit 1: ciphertext verification failed -> disk held for repair
```

There are three ways to defeat the Linux page-cache illusion, and one clear winner for removable backup disks:

1. **`sync` + `umount` + `blockdev --flushbufs` + `mount -o ro` (Recommended):** Unmounting drops every page-cache page tied to that filesystem's inodes without touching caches for databases or other services on the host. `blockdev --flushbufs` invalidates the block device's buffer cache, and remounting read-only (`mount -o ro`) both validates that the filesystem superblock and journal mount cleanly and prevents the verification step from mutating any file on the disk.
2. **`sync && echo 3 > /proc/sys/vm/drop_caches` (Dedicated backup appliance only):** Evicts clean page cache, dentries, and inodes across the entire kernel. Avoid this on multi-purpose hosts because it causes sudden I/O latency spikes for unrelated workloads.
3. **Per-file `posix_fadvise(..., POSIX_FADV_DONTNEED)` (Unprivileged fallback):** Tools like `vmtouch -e /mnt/offline-disk/restic-repo` or Python's `os.posix_fadvise(fd, 0, 0, os.POSIX_FADV_DONTNEED)` evict clean pages after `sync` without root privileges, though they do not test a clean unmount/remount cycle or enforce read-only protection.

One physical caveat is worth keeping in mind: `sync` and `umount` flush host buffers and issue storage flush commands (SCSI `SYNCHRONIZE CACHE` / ATA `FLUSH CACHE`) on barrier-enabled filesystems (`ext4`, `xfs`), but a drive's internal volatile DRAM cache is only guaranteed empty after a power cycle or USB detach/re-attach. For maximum-assurance quarterly audits, power-cycle the dock between copy and readback.

### Watch out for the read-only mount `--no-lock` retry trap

Because `restic check` acquires an exclusive lock under `locks/` by default (`cmd_check.go:245`), forgetting `--no-lock` on a read-only mount does **not** fail fast. In [`internal/backend/local/local.go:115`](https://github.com/restic/restic/blob/v0.20.0/internal/backend/local/local.go#L115), Restic marks `ENOSPC` and permission errors as permanent, but not `EROFS` (`read-only file system`). When we tested a `:ro` mount without `--no-lock` in Docker, Restic entered multi-minute exponential backoff retries:

```text
create exclusive lock for repository
Save(<lock/ff60475f44>) returned error, retrying after 1.306553371s: open /repo/locks/ff60475f44...-tmp-...: read-only file system
Save(<lock/ff60475f44>) returned error, retrying after 19.520760214s: open /repo/locks/ff60475f44...-tmp-...: read-only file system
Save(<lock/ff60475f44>) returned error, retrying after 39.281869894s: open /repo/locks/ff60475f44...-tmp-...: read-only file system
```

Adding `--no-lock` is completely safe on an offline disk that you just remounted `ro` (nothing else can write to it), and it runs immediately:

```bash
restic -r /mnt/offline-disk/restic-repo \
  --password-file /etc/restic/offline.pass \
  --no-lock --no-cache -o local.connections=1 \
  check --read-data-subset=1/4
```

Passing `-o local.connections=1` overrides the local backend default of `2` concurrent readers ([`internal/backend/local/config.go:20`](https://github.com/restic/restic/blob/v0.20.0/internal/backend/local/config.go#L20)) so spinning external USB HDDs read packs cleanly instead of seeking between two competing streams. On USB/NVMe SSDs, keeping the default (`2`) or raising it to `4` speeds up decryption and hashing.

## Deterministic `N/M` slices vs random `%` subsets

Full `--read-data` on every dock rotation is ideal when the repository fits comfortably inside your dock window (for example, under 1 TB on a 140 MB/s USB 3.0 HDD finishes in under 2 hours). On a 4 TB to 16 TB archive disk, reading every pack on every rotation pushes your dock window past your [offline rotation data-loss budget](https://oneuptime.com/blog/post/2026-12-01-offline-backup-rotation-data-loss-budget/view).

Restic offers three `--read-data-subset` modes in [`cmd/restic/cmd_check.go:450-538`](https://github.com/restic/restic/blob/v0.20.0/cmd/restic/cmd_check.go#L450-L538):

1. **`--read-data-subset=n/t` (Deterministic hash-bucket slices):** Partitions all packs into `t` disjoint groups (`1 <= n <= t <= 256`, capped by `const totalBucketsMax = 256` on line 142) using the first byte of the SHA-256 pack ID:

   ```go
   // cmd/restic/cmd_check.go:497-507 (Restic v0.20.0)
   if (uint(pack[0]) % totalBuckets) == (bucket - 1) {
       packs[pack] = size
   }
   ```

   Because pack IDs are SHA-256 digests (`data/<hex(pack[0])>/<pack-id>`), `pack[0]` is uniformly distributed over `0..255`. Every pack maps to **exactly one** slice. Choosing `t` as a power of two (`2, 4, 8, 16, 32, 64, 128, 256`) divides the 256 `data/xx/` prefix directories evenly across every slice.

2. **`--read-data-subset=x%` (Random percentage):** Calls `selectRandomPacksByPercentage` (line 510), seeding a fresh permutation with `time.Now().UnixNano()` every run. It has no memory of which packs were checked on earlier rotations.
3. **`--read-data-subset=nS` (Random byte budget, e.g., `500M` or `20G`):** Converts `nS` into a percentage of total repository bytes (`selectRandomPacksByFileSize`, line 534) and delegates to the same random selector.

```mermaid
flowchart LR
    subgraph M1["Plain restic check"]
        A1["Indexes + Trees + Pack sizes"] --> R1["0% data payload readback"]
    end

    subgraph M2["Random --read-data-subset=25% (4 runs)"]
        A2["Fresh random draw each run"] --> R2["68.36% checked, 31.64% NEVER read"]
    end

    subgraph M3["Deterministic --read-data-subset=1/4..4/4 (4 runs)"]
        A3["Bucket = (pack[0] mod 4) + 1"] --> R3["100.00% packs read, 0% blind spots"]
    end
```

### The coverage math: why random subsets leave large blind spots

With a random subset of fraction `p = 1/M`, each run checks any given pack with probability `p` and misses it with probability `1 - p`. Across `k` independent runs, the probability a pack has been checked at least once is:

```text
P(checked at least once in k runs) = 1 - (1 - p)^k
P(still never checked after k runs) = (1 - p)^k
```

Compare equal total disk I/O (`k = M` runs, reading 100% of the repository's byte volume once):

| Slices `M` | Fraction per run (`p`) | Deterministic `1/M..M/M` after `M` runs | Random `p` after `M` runs | Packs STILL unchecked after `M` random runs | Random runs needed for 99% per-pack coverage | Random I/O overhead vs deterministic |
| --- | --- | --- | --- | --- | --- | --- |
| `4` | `25.00%` | `100.00%` | `68.36%` | `31.64%` | `17` runs | `4.25x` |
| `8` | `12.50%` | `100.00%` | `65.64%` | `34.36%` | `35` runs | `4.38x` |
| `10` | `10.00%` | `100.00%` | `65.13%` | `34.87%` | `44` runs | `4.40x` |
| `16` | `6.25%` | `100.00%` | `64.39%` | `35.61%` | `72` runs | `4.50x` |
| `32` | `3.12%` | `100.00%` | `63.79%` | `36.21%` | `146` runs | `4.56x` |
| `100` | `1.00%` | `100.00%` | `63.40%` | `36.60%` | `459` runs | `4.59x` |

Even running `--read-data-subset=1%` every single day for a full year (`365` runs, `3.65x` total repository read volume) only reaches `97.45%` per-pack coverage (`1 - 0.99^365`), leaving roughly `2.55%` of packs untouched after an entire year. On a 100,000-pack repository, over 2,500 packs never get read once. Deterministic `1/M` through `M/M` covers 100% of packs in exactly `M` runs with zero duplicate reads.

### Live proof: deterministic `1/4..4/4` catches corruption on the exact predicted slice

Returning to our 20-pack lab repo with the 1-bit flip inside pack `08fd35de...`: its first byte is `0x08` (`8` in decimal). Applying Restic's bucket formula `(8 % 4) + 1 = 1` predicts that slice **`1/4`** must catch the corruption while `2/4`, `3/4`, and `4/4` pass. Running all four slices live in `restic/restic:0.20.0` confirmed the exact partitioning:

```bash
for s in 1 2 3 4; do
  echo "=== Slice ${s}/4 ==="
  restic -r /mnt/offline-disk/restic-repo --password-file /etc/restic/offline.pass \
    --no-lock --no-cache check --read-data-subset="${s}/4"
  echo "exit=$?"
done
```

```text
=== Slice 1/4 ===
read group #1 of 6 data packs (out of total 20 packs in 4 groups
pack 08fd35de08010f480220ee9e0409993564d7b7deb25e6e5cefdfdf476f34bcf3 contains 2 errors: [blob 192a829e...: ciphertext verification failed unexpected pack id 888ebabf...]
[0:00] 100.00%  6 / 6 packs
Fatal: repository contains errors
exit=1

=== Slice 2/4 ===
read group #2 of 6 data packs (out of total 20 packs in 4 groups
[0:00] 100.00%  6 / 6 packs
no errors were found
exit=0

=== Slice 3/4 ===
read group #3 of 4 data packs (out of total 20 packs in 4 groups
[0:00] 100.00%  4 / 4 packs
no errors were found
exit=0

=== Slice 4/4 ===
read group #4 of 4 data packs (out of total 20 packs in 4 groups
[0:00] 100.00%  4 / 4 packs
no errors were found
exit=0
```

Sum the pack counts read across the four runs: `6 + 6 + 4 + 4 = 20 / 20` packs. Every single pack in the repository (both data and tree packs) was verified exactly once with zero gaps. (The unclosed parenthesis in `in 4 groups` is verbatim from Restic v0.20.0's `cmd_check.go:458`.)

### Comparing every Restic readback mode

| Command variant | Reads data packs? | Bypasses Restic metadata cache? | Full coverage guarantee | Best production use |
| --- | --- | --- | --- | --- |
| `check --no-cache` | No (size/existence only) | Yes | Metadata only | Fast post-prune sanity check, never sufficient alone |
| `check --with-cache --read-data` | Yes, but cached trees/indexes stay cached | **No (masks tree corruption!)** | Compromised on metadata packs | **Avoid on offline disks** |
| `check --no-lock --no-cache --read-data` | 100% of packs | Yes | 100% in 1 run | Repos <= 1 TB, brand-new disks, quarterly full audits |
| `check --no-lock --no-cache --read-data-subset=N/M` | `1/M` of packs (`M <= 256`) | Yes | 100% in `M` runs (0 blind spots) | Default dock-to-vault verification on multi-TB disks |
| `check --no-lock --no-cache --read-data-subset=X%` | Random `X%` of packs | Yes | Probabilistic only (`(1-p)^k` missed) | Quick ad-hoc spot checks only |
| `check --no-lock --no-cache --read-data-subset=nS` | Random byte budget (`200M`, `10G`) | Yes | Probabilistic only (converted to `%`) | Strict per-run cloud egress caps (not offline disks) |
| `check --no-lock --no-cache --read-data --tag pg-prod latest` | All packs referenced by matching snapshot | Yes | 100% of that snapshot | Immediate readback of a small high-value DB snapshot after copy |

One practical nuance of `N/M` slicing: newly copied packs whose `pack[0]` falls in a slice you already checked wait until their bucket comes around again in the rotation. If you replicate a small critical dataset (for instance, a 20 GiB database dump tagged `pg-prod`), you can pair your rotating full-repo slice with a targeted snapshot check (`restic check --no-lock --no-cache --read-data --tag pg-prod latest`), which we verified in Restic v0.20.0 reads only the packs referenced by that filtered snapshot (`read all filtered data`).

## Sizing `M` from disk throughput, repo size, and dock window

Derive your slice count `M` from measured sequential disk read speed, repository size, and the time budget remaining in your dock window after `restic copy` finishes:

```text
full_read_hours = (repo_size_TB * 1,000,000 MB) / (sustained_read_MBps * 3600)
min_M           = ceil(full_read_hours / dock_verify_window_hours)
recommended_M   = smallest power of 2 >= min_M (max 256)
```

Use realistic sustained read throughput rather than interface marketing numbers (an outer-to-inner-track 3.5-inch USB HDD averages roughly `140-180 MB/s`, while a USB 3.2 Gen 2 SSD sustains around `450 MB/s` including AES-256 + Poly1305 + SHA-256 verification on a modern CPU with AES-NI):

| Offline repo size | Drive & enclosure | Sustained read speed | Full `--read-data` time | Dock verify window | Min `M` | Recommended `M` (power of 2) | Time per dock session | Full-disk scrub cycle (weekly dock) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `0.5 TB` | USB 3.0 3.5-in HDD | `140 MB/s` | `0.99 h` | `2 h` | `1` | `1` (`--read-data`) | `59.5 min` | Every dock (1 week) |
| `2 TB` | USB 3.0 3.5-in HDD | `140 MB/s` | `3.97 h` | `2 h` | `2` | `2` (`1/2..2/2`) | `119.0 min` | Every 2 docks (2 weeks) |
| `4 TB` | USB 3.2 3.5-in HDD | `150 MB/s` | `7.41 h` | `2 h` | `4` | `4` (`1/4..4/4`) | `111.1 min` | Every 4 docks (4 weeks) |
| `8 TB` | SATA dock 3.5-in HDD | `160 MB/s` | `13.89 h` | `2 h` | `7` | `8` (`1/8..8/8`) | `104.2 min` | Every 8 docks (8 weeks) |
| `16 TB` | SATA/SAS dock 3.5-in HDD | `180 MB/s` | `24.69 h` | `4 h` | `7` | `8` (`1/8..8/8`) | `185.2 min` | Every 8 docks (8 weeks) |
| `4 TB` | USB 3.2 Gen 2 NVMe/SATA SSD | `450 MB/s` | `2.47 h` | `2 h` | `2` | `2` (`1/2..2/2`) | `74.1 min` | Every 2 docks (2 weeks) |

### Why slice state must be tracked per physical disk

Never keep a single global slice counter on the backup server when rotating multiple disks (`disk-A`, `disk-B`, `disk-C`). With a 3-disk rotation and `M = 4`, a single global counter checks `1/4` on `disk-A`, `2/4` on `disk-B`, `3/4` on `disk-C`, `4/4` on `disk-A`, and so on. If you instead rotate 4 disks with `M = 4`, a global counter gets phase-locked so `disk-A` **only ever checks slice `1/4`** forever and never reads 75% of its packs.

Store one cursor file per physical disk (`/var/lib/offline-backup/<disk-id>.slice`), and advance it **only when `restic check` exits `0`**. If slice `2/4` fails or gets cancelled mid-run, the cursor stays at `1` so the next attempt re-verifies `2/4` instead of skipping over damaged packs.

## Production dock-to-vault verification script

The script below enforces the full pre-vault gate:

- Flushes dirty buffers (`sync -f`), unmounts the disk, invalidates block-device buffers (`blockdev --flushbufs`), and remounts **read-only** (`mount -o ro`) to defeat the Linux page-cache illusion without disturbing host workloads.
- Runs `restic --no-lock --no-cache -o local.connections=1 check --json` with either deterministic `--read-data-subset="${NEXT_SLICE}/${TOTAL_SLICES}"` or `--full` (`--read-data`) for brand-new disks and quarterly audits.
- Advances `/var/lib/offline-backup/${DISK_ID}.slice` atomically **only on exit code `0`**.
- Writes a timestamped JSON receipt + `.sha256` digest under `/var/lib/offline-backup/receipts/`.
- Regenerates a **single consolidated** Prometheus `node_exporter` textfile (`/var/lib/node_exporter/textfile_collector/restic_offline_readback.prom`) from all disks' status files (writing one `.prom` file per disk with identical metric names causes duplicate-metric scrape errors in `node_exporter`).
- Sends an optionally HMAC-signed JSON payload to an internal or air-gapped [OneUptime Incoming Request Monitor](https://oneuptime.com/docs/en/monitor/incoming-request-monitor).
- Unmounts and releases the disk **only when `restic check` exits `0`**.

Install this script at `/usr/local/sbin/restic-offline-readback-verify.sh` (`chmod 750`):

```bash
#!/usr/bin/env bash
set -euo pipefail

# Verify an attached offline Restic repository with cold physical disk readback,
# deterministic N/M slice rotation, SHA-256 checksummed receipt, Prometheus
# metrics, and OneUptime Incoming Request Monitor reporting.
#
# Usage:
#   restic-offline-readback-verify.sh <disk-id> [--full]

DISK_ID="${1:?Usage: $0 <disk-id> [--full]}"
shift

if [[ ! "${DISK_ID}" =~ ^[A-Za-z0-9][A-Za-z0-9._-]*$ ]]; then
  echo "ERROR: invalid disk-id '${DISK_ID}' (must start with alphanumeric; allowed: A-Za-z0-9._-)" >&2
  exit 2
fi

FULL_CHECK=false
for arg in "$@"; do
  case "${arg}" in
    --full) FULL_CHECK=true ;;
    *)
      echo "ERROR: unknown argument '${arg}'" >&2
      exit 2
      ;;
  esac
done

OFFLINE_MOUNT="${OFFLINE_MOUNT:-/mnt/offline-disk}"
OFFLINE_REPO="${OFFLINE_REPO:-${OFFLINE_MOUNT}/restic-repo}"
OFFLINE_PASS="${OFFLINE_PASS:-/etc/restic/offline.pass}"
TOTAL_SLICES="${TOTAL_SLICES:-4}"
LOCAL_CONNECTIONS="${LOCAL_CONNECTIONS:-1}"
RESTIC_BIN="${RESTIC_BIN:-restic}"

STATE_DIR="${STATE_DIR:-/var/lib/offline-backup}"
STATUS_DIR="${STATE_DIR}/status"
RECEIPT_DIR="${STATE_DIR}/receipts"
PROM_DIR="${PROM_DIR:-/var/lib/node_exporter/textfile_collector}"
HEARTBEAT_URL_FILE="${HEARTBEAT_URL_FILE:-/etc/restic/oneuptime-readback-heartbeat.url}"
WEBHOOK_SECRET_FILE="${WEBHOOK_SECRET_FILE:-/etc/restic/oneuptime-webhook.secret}"

if ! [[ "${TOTAL_SLICES}" =~ ^[0-9]+$ ]] || (( 10#${TOTAL_SLICES} < 1 || 10#${TOTAL_SLICES} > 256 )); then
  echo "ERROR: TOTAL_SLICES must be an integer between 1 and 256 (got '${TOTAL_SLICES}')" >&2
  exit 2
fi
TOTAL_SLICES=$(( 10#${TOTAL_SLICES} ))

if ! mountpoint -q "${OFFLINE_MOUNT}"; then
  echo "ERROR: ${OFFLINE_MOUNT} is not mounted" >&2
  exit 10
fi

install -d -m 750 "${STATE_DIR}" "${STATUS_DIR}" "${RECEIPT_DIR}"

# Prevent overlapping timer and manual runs from racing on unmount/remount or state files
exec 9>"${STATE_DIR}/.verify.lock"
if ! flock -n 9; then
  echo "ERROR: another offline readback verification is already running" >&2
  exit 11
fi

SLICE_FILE="${STATE_DIR}/${DISK_ID}.slice"
LAST_SLICE=0
if [[ -f "${SLICE_FILE}" ]]; then
  RAW_SLICE="$(tr -d '[:space:]' < "${SLICE_FILE}")"
  if [[ "${RAW_SLICE}" =~ ^[0-9]+$ ]]; then
    LAST_SLICE=$(( 10#${RAW_SLICE} ))
  fi
fi
NEXT_SLICE=$(( (LAST_SLICE % TOTAL_SLICES) + 1 ))

# 1. Flush dirty writes and defeat the Linux kernel page-cache illusion
BLOCK_DEV="$(findmnt -n -o SOURCE --mountpoint "${OFFLINE_MOUNT}")"
echo "Flushing buffers and remounting ${BLOCK_DEV} read-only at ${OFFLINE_MOUNT} for cold readback..."
sync -f "${OFFLINE_MOUNT}"
umount "${OFFLINE_MOUNT}"
blockdev --flushbufs "${BLOCK_DEV}"
mount -o ro "${BLOCK_DEV}" "${OFFLINE_MOUNT}"

# 2. Run restic check with --no-lock (read-only mount) and --no-cache (no host metadata cache)
CHECK_ARGS=(--no-lock --no-cache -o "local.connections=${LOCAL_CONNECTIONS}" check --json)
if [[ "${FULL_CHECK}" == "true" ]]; then
  CHECK_MODE="full"
  RUN_LABEL="full (100%)"
  CHECK_ARGS+=(--read-data)
else
  CHECK_MODE="subset"
  RUN_LABEL="slice ${NEXT_SLICE}/${TOTAL_SLICES}"
  CHECK_ARGS+=(--read-data-subset "${NEXT_SLICE}/${TOTAL_SLICES}")
fi

TMP_DIR="$(mktemp -d)"
trap 'rm -rf "${TMP_DIR}"' EXIT
STDOUT_LOG="${TMP_DIR}/check.stdout"
STDERR_LOG="${TMP_DIR}/check.stderr"

START_EPOCH="$(date -u +%s)"
CHECK_RC=0
"${RESTIC_BIN}" -r "${OFFLINE_REPO}" --password-file "${OFFLINE_PASS}" "${CHECK_ARGS[@]}" \
  >"${STDOUT_LOG}" 2>"${STDERR_LOG}" || CHECK_RC=$?
END_EPOCH="$(date -u +%s)"
DURATION_SEC=$(( END_EPOCH - START_EPOCH ))
TS_UTC="$(date -u -d "@${END_EPOCH}" +%Y-%m-%dT%H:%M:%SZ)"
TS_COMPACT="$(date -u -d "@${END_EPOCH}" +%Y%m%dT%H%M%SZ)"

# 3. Advance per-disk slice cursor ONLY on exit code 0 in subset mode
COMPLETED_SLICE="${LAST_SLICE}"
if [[ "${CHECK_RC}" -eq 0 && "${CHECK_MODE}" == "subset" ]]; then
  printf '%d\n' "${NEXT_SLICE}" > "${SLICE_FILE}.tmp"
  mv "${SLICE_FILE}.tmp" "${SLICE_FILE}"
  COMPLETED_SLICE="${NEXT_SLICE}"
fi

# 4. Write structured verification receipt + per-disk status JSON
RECEIPT_FILE="${RECEIPT_DIR}/${DISK_ID}-${TS_COMPACT}.json"
STATUS_FILE="${STATUS_DIR}/${DISK_ID}.json"

python3 - "${DISK_ID}" "${BLOCK_DEV}" "${TS_UTC}" "${END_EPOCH}" "${CHECK_MODE}" \
  "${NEXT_SLICE}" "${COMPLETED_SLICE}" "${TOTAL_SLICES}" "${CHECK_RC}" \
  "${DURATION_SEC}" "${STDOUT_LOG}" "${STDERR_LOG}" \
  "${RECEIPT_FILE}" "${STATUS_FILE}" <<'PYEOF'
import json, os, sys

(
    disk_id, block_dev, ts_utc, end_epoch, mode,
    target_slice, completed_slice, total_slices, exit_code,
    duration_sec, stdout_path, stderr_path,
    receipt_path, status_path
) = sys.argv[1:15]

end_epoch = int(end_epoch)
target_slice = None if mode == "full" else int(target_slice)
completed_slice = int(completed_slice)
total_slices = int(total_slices)
exit_code = int(exit_code)
duration_sec = int(duration_sec)

summary = {}
with open(stdout_path, "r", encoding="utf-8", errors="replace") as f:
    for line in f:
        line = line.strip()
        if not line:
            continue
        try:
            obj = json.loads(line)
            if obj.get("message_type") == "summary":
                summary = obj
        except json.JSONDecodeError:
            pass

error_messages = []
with open(stderr_path, "r", encoding="utf-8", errors="replace") as f:
    for line in f:
        line = line.strip()
        if not line:
            continue
        try:
            obj = json.loads(line)
            if "message" in obj:
                error_messages.append(obj["message"].strip())
        except json.JSONDecodeError:
            error_messages.append(line)

broken_packs = summary.get("broken_packs") or []
num_errors = int(summary.get("num_errors") or (1 if exit_code != 0 else 0))

prev_success_ts = 0
if os.path.exists(status_path):
    try:
        with open(status_path, "r", encoding="utf-8") as f:
            prev_success_ts = int(json.load(f).get("last_success_timestamp", 0))
    except Exception:
        prev_success_ts = 0

receipt = {
    "disk_id": disk_id,
    "block_device": block_dev,
    "timestamp_utc": ts_utc,
    "timestamp_epoch": end_epoch,
    "last_success_timestamp": end_epoch if exit_code == 0 else prev_success_ts,
    "status": "healthy" if exit_code == 0 else "error",
    "mode": mode,
    "target_slice": target_slice,
    "completed_slice": completed_slice,
    "total_slices": total_slices,
    "cold_readback": True,
    "exit_code": exit_code,
    "duration_seconds": duration_sec,
    "num_errors": num_errors,
    "broken_packs": broken_packs,
    "suggest_repair_index": bool(summary.get("suggest_repair_index", False)),
    "suggest_prune": bool(summary.get("suggest_prune", False)),
    "errors": error_messages[:10],
}

for path in (receipt_path, status_path):
    tmp = f"{path}.tmp"
    with open(tmp, "w", encoding="utf-8") as f:
        json.dump(receipt, f, indent=2, sort_keys=True)
        f.write("\n")
    os.replace(tmp, path)
PYEOF

sha256sum "${RECEIPT_FILE}" > "${RECEIPT_FILE}.sha256"

# 5. Regenerate one consolidated Prometheus textfile for all disks in rotation
if [[ -d "${PROM_DIR}" ]]; then
  PROM_FILE="${PROM_DIR}/restic_offline_readback.prom"
  PROM_TMP="${PROM_FILE}.tmp.$$"
  python3 - "${STATUS_DIR}" "${PROM_TMP}" <<'PYEOF'
import glob, json, os, sys

status_dir, prom_tmp = sys.argv[1], sys.argv[2]
records = []
for path in sorted(glob.glob(os.path.join(status_dir, "*.json"))):
    try:
        with open(path, "r", encoding="utf-8") as f:
            records.append(json.load(f))
    except Exception:
        continue

lines = [
    "# HELP restic_offline_readback_success Whether the last cold readback check succeeded (1=ok, 0=failed).",
    "# TYPE restic_offline_readback_success gauge",
]
for r in records:
    d = r["disk_id"]
    val = 1 if r.get("exit_code") == 0 else 0
    lines.append(f'restic_offline_readback_success{{disk="{d}"}} {val}')

lines += [
    "# HELP restic_offline_readback_last_timestamp Unix epoch of the last successful readback verification.",
    "# TYPE restic_offline_readback_last_timestamp gauge",
]
for r in records:
    d = r["disk_id"]
    lines.append(f'restic_offline_readback_last_timestamp{{disk="{d}"}} {int(r.get("last_success_timestamp", 0))}')

lines += [
    "# HELP restic_offline_readback_slice Most recently verified deterministic slice index for this disk.",
    "# TYPE restic_offline_readback_slice gauge",
]
for r in records:
    d = r["disk_id"]
    lines.append(f'restic_offline_readback_slice{{disk="{d}"}} {int(r.get("completed_slice", 0))}')

lines += [
    "# HELP restic_offline_readback_total_slices Total deterministic slices configured for this disk.",
    "# TYPE restic_offline_readback_total_slices gauge",
]
for r in records:
    d = r["disk_id"]
    lines.append(f'restic_offline_readback_total_slices{{disk="{d}"}} {int(r.get("total_slices", 0))}')

lines += [
    "# HELP restic_offline_readback_broken_packs Number of broken packs detected on the last readback check.",
    "# TYPE restic_offline_readback_broken_packs gauge",
]
for r in records:
    d = r["disk_id"]
    lines.append(f'restic_offline_readback_broken_packs{{disk="{d}"}} {len(r.get("broken_packs") or [])}')

lines += [
    "# HELP restic_offline_readback_duration_seconds Duration of the last readback check in seconds.",
    "# TYPE restic_offline_readback_duration_seconds gauge",
]
for r in records:
    d = r["disk_id"]
    lines.append(f'restic_offline_readback_duration_seconds{{disk="{d}"}} {int(r.get("duration_seconds", 0))}')

with open(prom_tmp, "w", encoding="utf-8") as f:
    f.write("\n".join(lines) + "\n")
PYEOF
  chmod 0644 "${PROM_TMP}"
  mv "${PROM_TMP}" "${PROM_FILE}"
fi

# 6. Report pass or failure to internal/air-gapped OneUptime Incoming Request Monitor
if [[ -r "${HEARTBEAT_URL_FILE}" ]]; then
  HEARTBEAT_URL="$(tr -d '[:space:]' < "${HEARTBEAT_URL_FILE}")"
  if [[ -n "${HEARTBEAT_URL}" ]]; then
    PAYLOAD="$(python3 -c 'import json, sys; print(json.dumps(json.load(open(sys.argv[1], encoding="utf-8")), separators=(",", ":"), sort_keys=True))' "${STATUS_FILE}")"
    CURL_HEADERS=(-H "Content-Type: application/json")
    if [[ -r "${WEBHOOK_SECRET_FILE}" ]]; then
      WEBHOOK_SECRET="$(tr -d '[:space:]' < "${WEBHOOK_SECRET_FILE}")"
      if [[ -n "${WEBHOOK_SECRET}" ]]; then
        SIG_TS="$(date -u +%s)"
        SIG_HEX="$(printf '%s.%s' "${SIG_TS}" "${PAYLOAD}" \
          | openssl dgst -sha256 -hmac "${WEBHOOK_SECRET}" \
          | sed 's/^.* //')"
        CURL_HEADERS+=(-H "X-OneUptime-Signature: t=${SIG_TS},v1=${SIG_HEX}")
      fi
    fi
    if ! curl -fsS --connect-timeout 10 --max-time 30 -X POST "${HEARTBEAT_URL}" \
      "${CURL_HEADERS[@]}" --data-raw "${PAYLOAD}" >/dev/null; then
      echo "WARNING: failed to deliver status payload to OneUptime monitor" >&2
    fi
  fi
fi

# 7. Gate physical unmount and vault release strictly on exit code 0
if [[ "${CHECK_RC}" -ne 0 ]]; then
  echo "FAILED: restic readback check exited ${CHECK_RC} on ${DISK_ID} (${RUN_LABEL})." >&2
  echo "DO NOT return ${DISK_ID} to offline vault. Inspect ${RECEIPT_FILE} and run SMART diagnostics." >&2
  exit "${CHECK_RC}"
fi

umount "${OFFLINE_MOUNT}"
echo "VERIFIED: ${DISK_ID} passed cold readback (${RUN_LABEL}) in ${DURATION_SEC}s."
echo "Receipt: ${RECEIPT_FILE}"
echo "Safe to power down and return ${DISK_ID} to offline storage."
```

### Observed receipt and Prometheus metrics from live testing

Running the slice cursor, JSON receipt, and Prometheus exporter pipeline against our `restic/restic:0.20.0` lab across 5 consecutive runs of `disk-A` (`1/4 -> 2/4 -> 3/4 -> 4/4 -> 1/4`), 1 run of `disk-B`, and 1 corrupted run of `disk-C` (with our 1-bit flip in slice `1/4`) confirmed that `disk-C.slice` stayed unadvanced and produced the exact Prometheus textfile below:

```text
# HELP restic_offline_readback_success Whether the last cold readback check succeeded (1=ok, 0=failed).
# TYPE restic_offline_readback_success gauge
restic_offline_readback_success{disk="disk-A"} 1
restic_offline_readback_success{disk="disk-B"} 1
restic_offline_readback_success{disk="disk-C"} 0
# HELP restic_offline_readback_last_timestamp Unix epoch of the last successful readback verification.
# TYPE restic_offline_readback_last_timestamp gauge
restic_offline_readback_last_timestamp{disk="disk-A"} 1796385905
restic_offline_readback_last_timestamp{disk="disk-B"} 1796385907
restic_offline_readback_last_timestamp{disk="disk-C"} 0
# HELP restic_offline_readback_slice Most recently verified deterministic slice index for this disk.
# TYPE restic_offline_readback_slice gauge
restic_offline_readback_slice{disk="disk-A"} 1
restic_offline_readback_slice{disk="disk-B"} 1
restic_offline_readback_slice{disk="disk-C"} 0
# HELP restic_offline_readback_total_slices Total deterministic slices configured for this disk.
# TYPE restic_offline_readback_total_slices gauge
restic_offline_readback_total_slices{disk="disk-A"} 4
restic_offline_readback_total_slices{disk="disk-B"} 4
restic_offline_readback_total_slices{disk="disk-C"} 4
# HELP restic_offline_readback_broken_packs Number of broken packs detected on the last readback check.
# TYPE restic_offline_readback_broken_packs gauge
restic_offline_readback_broken_packs{disk="disk-A"} 0
restic_offline_readback_broken_packs{disk="disk-B"} 0
restic_offline_readback_broken_packs{disk="disk-C"} 1
# HELP restic_offline_readback_duration_seconds Duration of the last readback check in seconds.
# TYPE restic_offline_readback_duration_seconds gauge
restic_offline_readback_duration_seconds{disk="disk-A"} 1
restic_offline_readback_duration_seconds{disk="disk-B"} 1
restic_offline_readback_duration_seconds{disk="disk-C"} 1
```

And the saved JSON receipt for `disk-C` records the exact damaged pack ID and error details for rapid triage (`cold_readback` is `true` whenever the host remount gate runs):

```json
{
  "block_device": "/dev/disk/by-id/usb-Offline_Disk_C-part1",
  "broken_packs": [
    "08fd35de08010f480220ee9e0409993564d7b7deb25e6e5cefdfdf476f34bcf3"
  ],
  "cold_readback": true,
  "completed_slice": 0,
  "disk_id": "disk-C",
  "duration_seconds": 1,
  "errors": [
    "pack 08fd35de08010f480220ee9e0409993564d7b7deb25e6e5cefdfdf476f34bcf3 contains 2 errors: [blob 192a829edc6653929b7fff5fce4508f445b190a9c34c2aab53fd7d91bbf971d5: decrypting blob <data/192a829e> from pack 08fd35de08010f480220ee9e0409993564d7b7deb25e6e5cefdfdf476f34bcf3 failed: ciphertext verification failed unexpected pack id 888ebabf9c14130538a159c88cdaed5ee04171a1bd1a28e09a5e2719645ea135]",
    "The repository contains damaged pack files. These damaged files must be removed to repair the repository. This can be done using the following commands. Please read the troubleshooting guide at https://restic.readthedocs.io/en/stable/077_troubleshooting.html first.",
    "restic repair packs 08fd35de08010f480220ee9e0409993564d7b7deb25e6e5cefdfdf476f34bcf3\nrestic repair snapshots --forget",
    "Damaged pack files can be caused by backend problems, hardware problems or bugs in restic. Please open an issue at https://github.com/restic/restic/issues/new/choose for further troubleshooting!",
    "Fatal: repository contains errors"
  ],
  "exit_code": 1,
  "last_success_timestamp": 0,
  "mode": "subset",
  "num_errors": 1,
  "status": "error",
  "suggest_prune": false,
  "suggest_repair_index": false,
  "target_slice": 1,
  "timestamp_epoch": 1796385909,
  "timestamp_utc": "2026-12-04T12:05:09Z",
  "total_slices": 4
}
```

## Schedule readback checks with `systemd`

Chain readback verification directly onto your dock window with a template `systemd` service and a matching timer. Keeping per-disk overrides in `/etc/restic/disks/<disk-id>.env` lets you tune `TOTAL_SLICES` or `LOCAL_CONNECTIONS` per drive without editing unit files.

Create `/etc/systemd/system/restic-offline-readback@.service`:

```ini
[Unit]
Description=Cold Restic data readback verification for offline disk %i
After=local-fs.target

[Service]
Type=oneshot
EnvironmentFile=-/etc/restic/disks/%i.env
ExecStart=/usr/local/sbin/restic-offline-readback-verify.sh %i
Nice=10
IOSchedulingClass=best-effort
IOSchedulingPriority=4
TimeoutStartSec=4h
StandardOutput=journal
StandardError=journal
```

Create `/etc/systemd/system/restic-offline-readback@.timer` for scheduled dock windows (for example, Sunday at `03:00` right after the `01:00` `restic copy` job finishes):

```ini
[Unit]
Description=Scheduled cold Restic readback window for offline disk %i

[Timer]
OnCalendar=Sun *-*-* 03:00:00
# Do NOT catch up after a reboot when the offline disk is physically vaulted
Persistent=false
AccuracySec=1min

[Install]
WantedBy=timers.target
```

Setting `Persistent=false` is important on removable media timers: if `Persistent=true` is left on, rebooting the backup server mid-week while the disk is sitting in the vault immediately fires the timer and raises a false exit-code-10 alert.

For operator-driven rotations where disks are docked manually rather than on a fixed wall-clock hour, skip the timer and invoke the unit directly after `restic copy` completes:

```bash
# Regular dock cycle: verify the next deterministic N/M slice and unmount on pass
sudo systemctl start restic-offline-readback@disk-A.service

# Quarterly full audit or brand-new disk burn-in: verify 100% of packs
sudo /usr/local/sbin/restic-offline-readback-verify.sh disk-A --full
```

After the script reports `Safe to power down and return disk-A to offline storage`, power off the bay cleanly (`udisksctl power-off -b /dev/sdX` or hardware bay switch) and confirm physical disconnection using the checks in [Verify That Offline Backups Are Physically Disconnected](https://oneuptime.com/blog/post/2026-12-01-verify-offline-backup-physical-disconnection/view).

## Alert on readback failures and missed rotations in air-gapped OneUptime

In an isolated environment running a self-hosted [air-gapped OneUptime installation](https://oneuptime.com/docs/en/installation/air-gapped), point `HEARTBEAT_URL_FILE` (`/etc/restic/oneuptime-readback-heartbeat.url`, mode `600`) at an internal [OneUptime Incoming Request Monitor](https://oneuptime.com/docs/en/monitor/incoming-request-monitor):

```text
https://oneuptime.internal.corp/heartbeat/YOUR_SECRET_KEY
```

Optionally enable **Require a secret on every request** in OneUptime (`Monitors -> Settings -> Inbound Webhook Secrets`) and place the generated secret in `/etc/restic/oneuptime-webhook.secret` (mode `600`). The script signs every JSON body with `X-OneUptime-Signature: t=<epoch>,v1=<hmac-sha256>` so no plaintext secret traverses the wire and captured payloads cannot be replayed past the 5-minute window.

Configure three criteria on the Incoming Request Monitor in top-to-bottom order (first match wins):

1. **Dead-man's switch criteria (drag to the top, above the Online/Offline body rules):** `Incoming Request` -> `Not Recieved In Minutes` (spelled `Recieved` in the OneUptime dashboard) set to your rotation SLA (for example, `11520` minutes for an 8-day weekly window, or `31680` minutes for a 22-day 3-disk rotation cycle per disk) -> set status **Offline** and open an incident with **Auto Resolve Incident** enabled. OneUptime evaluates silence criteria every 30 seconds in the background, catching skipped rotations even if the backup host is powered off.
2. **Immediate failure criteria (edit the default Offline rule):** Change the default `Request Body` `Contains` value from `error` to compact JSON `"status":"error"` (no space after the colon) -> set status **Offline** and open a high-severity incident. **Do not leave the bare substring `error` in place:** OneUptime evaluates `Request Body` filters as case-sensitive substring matches against compact JSON *including key names*, so bare `error` would false-trigger on `"num_errors":0` and `"errors":[]` even on healthy runs.
3. **Healthy / auto-resolve criteria (edit the default Online rule):** Change the default `Request Body` rule from `Not Contains` `error` to `Contains` `"status":"healthy"` (or `Not Contains` `"status":"error"`) -> set status **Online**. Updating this rule ensures a healthy receipt flips the monitor back to **Online** and auto-resolves prior incidents despite the `"num_errors"` and `"errors"` keys.

Remember one documented behavior of the Incoming Request Monitor endpoint: OneUptime replies `200` with `{}` immediately and evaluates criteria asynchronously on a queue, so always verify your first test run appears in the monitor's timeline in the UI.

If you also scrape `node_exporter` in your air-gapped Prometheus stack, add two complementary alert rules on the textfile metrics:

```yaml
groups:
  - name: restic-offline-readback
    rules:
      - alert: ResticOfflineReadbackFailed
        expr: restic_offline_readback_success == 0 or restic_offline_readback_broken_packs > 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Offline Restic readback failed on {{ $labels.disk }}"
          description: "Hold {{ $labels.disk }} out of vault storage and inspect /var/lib/offline-backup/receipts/."

      - alert: ResticOfflineReadbackStale
        expr: (time() - restic_offline_readback_last_timestamp) > (22 * 86400)
        for: 15m
        labels:
          severity: warning
        annotations:
          summary: "Offline disk {{ $labels.disk }} missed its cold readback window"
          description: "No successful cold readback recorded for {{ $labels.disk }} in over 22 days."
```

For broader end-to-end restore drills and checksum auditing across non-Restic backup archives, pair these checks with [How to Implement Backup Integrity Checks](https://oneuptime.com/blog/post/2026-01-30-backup-integrity-checks/view).

## Exit codes and troubleshooting reference

Verified directly against [`cmd/restic/cmd_check.go:43-50`](https://github.com/restic/restic/blob/v0.20.0/cmd/restic/cmd_check.go#L43-L50), [`cmd/restic/main.go:220-238`](https://github.com/restic/restic/blob/v0.20.0/cmd/restic/main.go#L220-L238), and live Docker runs on `restic v0.20.0`:

| Exit code | Meaning in Restic v0.20.0 | What happened | Operator action |
| --- | --- | --- | --- |
| `0` | Success | All indexes, trees, and selected data packs passed cryptographic verification | Script advances `.slice`, writes receipt, unmounts, safe to vault |
| `1` | Verification or fatal error | Corrupted pack/blob (`ciphertext verification failed` / `unexpected pack id`), read I/O error, or invalid `--read-data-subset` flag (`t > 256` or combined with `--read-data`) | **Do not vault.** Keep slice cursor unchanged, inspect receipt `broken_packs`, check `dmesg -T` and `smartctl -x`, replace failing drive or follow Restic's troubleshooting guide before repairing |
| `2` | Go runtime error | Panic or out-of-memory failure during check | Check `journalctl` for OOM killer; add swap or verify `--no-cache` is set |
| `10` | Repository does not exist (`>= v0.17.0`) | Disk not mounted, wrong mountpoint, or missing `config` file | Check `lsblk` / `findmnt` and verify UUID mapping in `/etc/restic/disks/<disk>.env` |
| `11` | Repository already locked (`>= v0.17.0`) | Another Restic process (such as `restic copy`) holds an exclusive lock, or stale lock left behind (only when `--no-lock` is omitted) | Confirm `restic copy` finished, or run readback on a read-only mount with `--no-lock` |
| `12` | Wrong password (`>= v0.17.1`) | Passphrase does not unlock any key in `keys/` (commonly caused by passing primary repo password instead of offline disk password) | Verify `OFFLINE_PASS` points to this disk's dedicated passphrase file |
| `130` | Command cancelled (`SIGINT`/`SIGTERM`) | Operator aborted check or `TimeoutStartSec` expired before slice finished | Keep slice cursor unchanged; increase `TOTAL_SLICES` (next power of 2) or `TimeoutStartSec`, then re-run |
| Hangs retrying `EROFS` | Read-only mount without `--no-lock` | Local backend retries `read-only file system` lock writes with exponential backoff | Always pass `--no-lock` when checking a `mount -o ro` offline disk |

## Pre-vault verification checklist

Before trusting this workflow on your production backup rotation pool, verify every gate end to end:

1. **Confirm `--no-cache` and cold remount:** Watch `iostat -x 2` or `/proc/diskstats` during a test slice run to confirm physical read throughput matches your disk's real speed (e.g., `140-180 MB/s` on USB HDD, not multi-GB/s RAM speed).
2. **Prove single-bit detection on a scratch repo:** Flip one byte in a test data pack without changing its size, confirm plain `restic check` exits `0`, and confirm your wrapper script catches it on the exact `(0x<first-byte> % M) + 1` slice with exit code `1` and leaves `<disk>.slice` unchanged.
3. **Test full slice wrap-around:** Run `M + 1` healthy slices against a test disk ID and confirm `.slice` progresses `1 -> 2 -> ... -> M -> 1`.
4. **Verify OneUptime timeline:** Confirm both a healthy JSON receipt (`status: "healthy"`) and a simulated failure receipt (`status: "error"`) land on your air-gapped Incoming Request Monitor timeline and trigger/auto-resolve as configured.
5. **Confirm physical removal:** After `umount` succeeds, power off the drive bay and confirm the block device disappears from `lsblk` before placing the disk back in offline storage.
