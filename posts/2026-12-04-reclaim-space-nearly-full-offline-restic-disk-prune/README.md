# Reclaim Space on a Nearly Full Offline Restic Disk When Prune Needs Room

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Restic, Backup, Air-Gapped, Disaster Recovery, Reliability

Description: Break the Restic prune ENOSPC deadlock on nearly full offline backup disks with staged zero-repack pruning, safe headroom recovery, and pre-flight guards.

Your rotating offline USB backup disk hits 96% capacity right before the weekly vault swap. You run `restic forget --keep-last 4` to drop three months of older snapshots. `forget` succeeds in two seconds and deletes dozens of snapshot entries, yet `df -h` barely moves by a few kilobytes because `forget` only removes tiny snapshot metadata files. So you run `restic prune` to reclaim hundreds of gigabytes of dead data packs - and Restic aborts with `write ...: no space left on device`, leaving the disk just as full as before.

This is a well-known operational trap for fixed-capacity offline drives, documented across the Restic community (including [Restic forum thread #4461](https://forum.restic.net/t/my-backup-hdd-is-completely-full-now-how-to-prune/4461), where a 4 TB USB HDD with 3 MB free failed during index rebuilding despite 50 GiB of prunable data). It happens by design: Restic writes new repacked pack files and new index files *before* deleting obsolete ones so a power loss or USB disconnect can never corrupt your repository.

In [How to Copy Restic Snapshots to Offline Disks Without Mirroring Deletions](https://oneuptime.com/blog/post/2026-12-03-copy-restic-snapshots-to-offline-disks/view), we built independent offline repositories with `restic copy`. This guide solves what happens when one of those fixed-size disks fills up: why `prune` deadlocks at three distinct fill thresholds, how to break the deadlock cleanly with staged zero-repack pruning, what to do at 99.9% or 100.0% full without corrupting `data/`, and a zero-dependency Bash guard that stops unconstrained `prune` runs before they fail.

Every command, error message, flag behavior, and recovery run below was verified against [Restic v0.20.0](https://github.com/restic/restic/releases/tag/v0.20.0) running live on real size-capped Linux `tmpfs` mounts in Docker (`restic/restic:0.20.0`), cross-checked against the [official Restic v0.20.0 forget and prune documentation](https://restic.readthedocs.io/en/v0.20.0/060_forget.html) and pinned `v0.20.0` Go source files.

## Why `restic prune` hits `ENOSPC` before freeing a single pack

To understand how to free space safely, look at the exact execution order inside `PrunePlan.Execute` in [`internal/repository/prune.go`](https://github.com/restic/restic/blob/v0.20.0/internal/repository/prune.go) (lines 597-693) and `MasterIndex.Rewrite` in [`internal/repository/index/master_index.go`](https://github.com/restic/restic/blob/v0.20.0/internal/repository/index/master_index.go) (lines 377-565):

1. **Acquire an exclusive lock (`cmd/restic/cmd_prune.go:179`):** Restic writes a small encrypted lock file under `locks/` (~150-300 bytes). Both `forget` (`cmd/restic/cmd_forget.go:190`) and `prune` (`cmd/restic/cmd_prune.go:174`) explicitly forbid `--no-lock` unless `--dry-run` is set.
2. **Delete unreferenced orphan packs (`internal/repository/prune.go:614`):** Any pack file on disk that is *not* listed in any index (for instance, left behind by an interrupted `backup` or interrupted `prune`) is deleted first.
3. **Repack partly-used packs (`internal/repository/prune.go:625`):** Restic reads surviving blobs out of partly-used, small, or mixed packs and writes **brand-new** pack files under `data/`. The old packs are merged into `removePacks` (line 636), **not** deleted yet.
4. **Rewrite index files (`internal/repository/prune.go:666` -> `master_index.go:541-559`):** `MasterIndex.Rewrite` saves **all** new index files for modified indexes first, waits for every save goroutine to complete (`wg.Wait()` at line 548), and only then deletes the obsolete old `index/` files (line 559).
5. **Delete obsolete indexed packs (`internal/repository/prune.go:672`):** Only after every new pack and new index is safely on disk does Restic finally delete the 100%-unused packs and the old copies of repacked packs.

```mermaid
flowchart TD
    A["1. Acquire exclusive lock in locks/ (~150-300 B)"] -->|"Wall 1: 100.0% full (0 B free)"| E1["ENOSPC: unable to create lock in backend"]
    A --> B["2. Delete unindexed orphan packs (removePacksFirst)"]
    B --> C["3. Repack partly-used packs -> write NEW packs to data/"]
    C -->|"Wall 2: 95%-99.9% full (repack bytes > free space)"| E2["ENOSPC: Save data/...-tmp-... no space left on device"]
    C --> D["4. Rewrite index/ -> save ALL new index files, then delete old indexes"]
    D -->|"Wall 3: 99.9% full (new index bytes > free space)"| E3["ENOSPC: Save index/... no space left on device"]
    D --> F["5. Delete 100%-unused packs and old repacked packs (FIRST indexed space freed)"]
    F --> G["6. Release exclusive lock and finish"]
```

That ordering guarantees repository consistency if power fails at any millisecond, but it creates three separate `ENOSPC` walls depending on how full the disk is:

| Disk Fill Level | Free Headroom Example (4 TB Disk) | First Failure Point | Safe Recovery Strategy |
| --- | --- | --- | --- |
| Below 85% | Greater than 600 GiB | None under typical retention | Run standard `restic forget` + `restic prune` |
| 85% - 95% | 200 GiB - 600 GiB | Large multi-pack repack burst | Run `restic prune --dry-run --json` first; cap chunks with `--max-repack-size` |
| 95% - 99.9% | 100 MiB - 200 GiB | Phase 3 (`repacking packs`) | Run `forget` without `--prune`, then Stage 1 `prune --max-repack-size 0`, then chunked Stage 2 |
| 99.9%+ | 1 MiB - 100 MiB | Phase 4 (`rebuilding index`) | Free external headroom (`tune2fs -m 1`, ballast file, ZFS/Btrfs snapshots); only as last resort use `--unsafe-recover-no-free-space` |
| 100.0% (0 B free) | 0 bytes (or 0 free inodes) | Phase 1 (`locks/` file creation) | Must free at least a few KiB-MiB outside `data/` first; `forget --no-lock` is blocked by Restic |
| Any tight fill with 0 unused packs | Varies | Stage 1 deletes 0 packs | Forget more older snapshots, unlock headroom for small `--max-repack-size` passes, or `restic copy` to a larger disk |

## Live reproduction: hitting real `ENOSPC` and breaking it in stages

To observe every phase verbatim, we ran `restic/restic:0.20.0` against a real size-capped Linux `tmpfs` mount (`--tmpfs /repo:rw,size=23m`), using `--pack-size 4` (`MinPackSize` in [`internal/repository/repository.go:27`](https://github.com/restic/restic/blob/v0.20.0/internal/repository/repository.go)) and incompressible `/dev/urandom` payloads so deduplication could not shrink the test set:

- Snapshots 1 and 2 wrote 6 MiB each of unique data (which become 100%-unused packs once forgotten).
- Snapshot 3 wrote six 1.5 MiB files (9 MiB total) packed across shared packfiles.
- Snapshot 4 kept three of Snapshot 3's files (4.5 MiB) and added 1 MiB of new data, leaving Snapshot 3's packs partly used (~50% live, ~50% dead).

After Snapshot 4 completed, `/repo` stood at **96% full** (`22.1M` used, `948.0K` available).

### Step 1: `forget` succeeds but frees almost nothing

Always separate `forget` from `prune` on a tight disk (never pass `--prune` to `forget` when headroom is questionable):

```bash
restic forget --keep-last 1
df -h /repo
```

```text
Applying Policy: keep 1 latest snapshots
keep 1 snapshots:
ID        Time                 Host          Tags        Reasons        Paths      Size
--------------------------------------------------------------------------------------------
08fbfa63  2026-12-04 21:37:45  247a63a8cb6c  batch4      last snapshot  /src/data  5.500 MiB
--------------------------------------------------------------------------------------------
1 snapshots

remove 3 snapshots:
ID        Time                 Host          Tags        Paths      Size
-----------------------------------------------------------------------------
afc3e823  2026-12-04 21:37:42  247a63a8cb6c  batch1      /src/data  6.000 MiB
b6d191a2  2026-12-04 21:37:43  247a63a8cb6c  batch2      /src/data  6.000 MiB
f3e2ab73  2026-12-04 21:37:44  247a63a8cb6c  batch3      /src/data  9.000 MiB
-----------------------------------------------------------------------------
3 snapshots

[0:00] 100.00%  3 / 3 files deleted
Filesystem                Size      Used Available Use% Mounted on
tmpfs                    23.0M     22.1M    960.0K  96% /repo
```

Removing three snapshots freed only 12 KiB. The filesystem is still 96% full.

### Step 2: Compare dry-run plans before touching disk

Running `--dry-run -v` shows why a default `prune` is doomed and why `--max-repack-size 0` breaks the deadlock:

```bash
# Default prune plan (safe read-only dry-run)
restic prune --no-lock --dry-run -v

# Zero-repack prune plan
restic prune --no-lock --max-repack-size 0 --dry-run -v
```

Default plan excerpt:

```text
to repack:            11 blobs / 7.501 MiB
this removes:          4 blobs / 3.000 MiB
to delete:            24 blobs / 13.504 MiB
total prune:          28 blobs / 16.504 MiB
remaining:            11 blobs / 5.501 MiB
unused size after prune: 0 B (0.00% of remaining size)

totally used packs:          2
partly used packs:           2
unused packs:                8

to keep:               2 packs
to repack:             2 packs
to delete:             8 packs
```

Notice the trap in those numbers: `to repack` is `7.501 MiB` and `this removes` is `3.000 MiB`, meaning Restic must write **4.501 MiB of new repacked data** into `data/` *before* it will touch any of the 8 completely unused packs (`13.504 MiB`). With only `960.0K` free, standard `restic prune -v` hits Linux kernel `ENOSPC` immediately during Phase 3:

```text
repacking packs
[0:00] 100.00%  2 / 2 packs repacked
Save(<data/aff5e0e261>) failed: write /repo/restic-repo/data/af/aff5e0e2616911fde2563f238c14e1c206482ddb2cec55d0cb246e8919d1ce3e-tmp-365975299: no space left on device
Fatal: error flushing repository: write /repo/restic-repo/data/af/aff5e0e2616911fde2563f238c14e1c206482ddb2cec55d0cb246e8919d1ce3e-tmp-365975299: no space left on device
standard_prune_exit=1
```

Now look at the zero-repack dry-run (`--max-repack-size 0`):

```text
to repack:             0 blobs / 0 B
this removes:          0 blobs / 0 B
to delete:            24 blobs / 13.504 MiB
total prune:          24 blobs / 13.504 MiB
remaining:            15 blobs / 8.502 MiB
unused size after prune: 3.000 MiB (35.29% of remaining size)

to keep:               4 packs
to repack:             0 packs
to delete:             8 packs
```

### Step 3: Execute staged recovery (zero-repack -> chunked repack -> check)

```bash
# Stage 1: Reclaim 100%-unused packs with zero repacking
restic prune --max-repack-size 0 -v
df -h /repo

# Stage 2: Compact partly-used packs in bounded chunks
restic prune --max-repack-size 6M -v
df -h /repo

# Stage 3: Final compaction once generous headroom exists
restic prune --max-unused 0 -v
df -h /repo

# Stage 4: Full data readback integrity verification
restic check --read-data --no-cache
```

Verbatim Stage 1 output:

```text
rebuilding index
[0:00] 100.00%  4 / 4 indexes processed
[0:00] 100.00%  4 / 4 old indexes deleted
removing 8 old packs
[0:00] 100.00%  8 / 8 files deleted
done
stage1_exit=0
Filesystem                Size      Used Available Use% Mounted on
tmpfs                    23.0M      8.5M     14.5M  37% /repo
```

In one second, Stage 1 dropped disk usage from **96% to 37%**, creating 14.5 MiB of clean headroom. Stage 2 (`--max-repack-size 6M`) compacted the first partly-used pack (dropping usage to 31%), Stage 3 (`--max-unused 0`) compacted the second (dropping usage to 24% with `0 B` unused), and `restic check --read-data --no-cache` finished with `no errors were found` (`exit=0`).

| Stage | Command (`restic v0.20.0`) | Used / Available After | Fill % | Packs Changed | Exit |
| --- | --- | --- | --- | --- | --- |
| Baseline | After 4 backups on 23 MiB `tmpfs` | `22.1M` / `948.0K` | 96% | 12 packs total | 0 |
| Forget | `restic forget --keep-last 1` | `22.1M` / `960.0K` | 96% | 3 snapshot JSONs deleted | 0 |
| Deadlock | `restic prune -v` (unconstrained) | `22.1M` / `960.0K` | 96% | 0 deleted (aborted on `ENOSPC`) | 1 |
| Stage 1 | `restic prune --max-repack-size 0 -v` | `8.5M` / `14.5M` | 37% | 8 unused packs deleted, 0 repacked | 0 |
| Stage 2 | `restic prune --max-repack-size 6M -v` | `7.0M` / `16.0M` | 31% | 1 partly-used pack repacked | 0 |
| Stage 3 | `restic prune --max-unused 0 -v` | `5.5M` / `17.5M` | 24% | 1 remaining partly-used pack repacked | 0 |
| Verify | `restic check --read-data --no-cache` | `5.5M` / `17.5M` | 24% | 4 / 4 packs read and MAC-verified | 0 |

```mermaid
flowchart LR
    subgraph Standard["Standard restic prune (deadlocks at 96% full)"]
        S1["96% full (960 KiB free)"] --> S2["Repack 2 packs (needs 4.5 MiB new writes)"]
        S2 --> S3["ENOSPC abort (0 packs freed)"]
    end

    subgraph Staged["Staged zero-repack recovery (succeeds at 96% full)"]
        T1["96% full (960 KiB free)"] --> T2["Stage 1: prune --max-repack-size 0 (writes tiny index only)"]
        T2 --> T3["Deletes 8 unused packs -> 37% full (14.5 MiB free)"]
        T3 --> T4["Stage 2: bounded --max-repack-size passes -> 24% full"]
        T4 --> T5["Verify: restic check --read-data -> exit 0"]
    end
```

## Why `--max-repack-size 0` works when `--max-unused unlimited` still fails

A common mistake is running `restic prune --max-unused unlimited` assuming it disables all repacking. Reading `decidePackAction` in [`internal/repository/prune.go`](https://github.com/restic/restic/blob/v0.20.0/internal/repository/prune.go) (lines 548-569) proves why that assumption breaks on tight disks:

```go
for _, p := range repackCandidates {
	remainingUnusedSize := stats.Size.Duplicate + stats.Size.Unused - stats.Size.Remove - stats.Size.Repackrm
	reachedUnusedSizeAfter := remainingUnusedSize < maxUnusedSizeAfter
	reachedRepackSize := stats.Size.Repack+p.unusedSize+p.usedSize >= opts.MaxRepackBytes
	packIsLargeEnough := p.unusedSize+p.usedSize >= uint64(targetPackSize)

	switch {
	case reachedRepackSize:
		stats.Packs.Keep++

	case p.tpe != restic.DataBlob, p.mustCompress:
		// repacking non-data packs / uncompressed-trees is only limited by repackSize
		repack(p.ID, p.packInfo)

	case reachedUnusedSizeAfter && packIsLargeEnough:
		// for all other packs stop repacking if tolerated unused size is reached.
		stats.Packs.Keep++

	default:
		repack(p.ID, p.packInfo)
	}
}
```

Look at the case ordering:

1. With `--max-unused unlimited`, `reachedUnusedSizeAfter` is true, **but** tree/metadata packs (`p.tpe != restic.DataBlob`) and uncompressed tree packs match the second `case` *before* `reachedUnusedSizeAfter` is evaluated. On repositories with millions of small files, metadata tree packs can still require gigabytes of repack scratch space. Small packs below `targetPackSize` also fall through to `default: repack(...)` (immediately for partly-used small packs, and for 100%-used small packs once 10 or more exist at `prune.go:503`).
2. With `--max-repack-size 0`, `opts.MaxRepackBytes` is `0`, so `reachedRepackSize` (`stats.Size.Repack + packSize >= 0`) matches the **first** `case` for every single candidate pack - skipping 100% of repacking for data, trees, small packs, and uncompressed packs alike.

We verified this live in `restic/restic:0.20.0` on a two-snapshot repo sharing one subdirectory tree blob:

```text
# restic prune --max-unused unlimited --dry-run -v
to repack:             4 blobs / 1.303 KiB
to delete:             2 blobs / 2.000 MiB
to repack:             1 packs

# restic prune --max-repack-size 0 --dry-run -v
to repack:             0 blobs / 0 B
to delete:             2 blobs / 2.000 MiB
to repack:             0 packs
```

Two additional source-level behaviors matter when sizing Stage 2 chunks:

- **Highest-waste packs repack first (`prune.go:517-531`):** After tree and undersized packs, Restic sorts `repackCandidates` by descending `unused / used` ratio. That creates a compounding snowball during iterative Stage 2 passes: each bounded `--max-repack-size` pass removes more dead bytes than it temporarily writes, growing your available headroom for the next pass.
- **The single-pack floor (`prune.go:551`):** Because `reachedRepackSize` checks `stats.Size.Repack + packSize >= opts.MaxRepackBytes`, setting `--max-repack-size` smaller than the smallest candidate packfile causes Restic to skip every pack and reclaim zero bytes. Restic v0.20.0 uses `DefaultPackSize = 16 MiB` (`MinPackSize = 4 MiB`, `MaxPackSize = 128 MiB` in [`internal/repository/repository.go:27-29`](https://github.com/restic/restic/blob/v0.20.0/internal/repository/repository.go)), and packs can slightly exceed target size when a large blob finishes a pack. Always keep Stage 2 chunk budgets well above 2x your repository's `--pack-size` (at least `64M` to `512M` on default 16 MiB packs).

### Restic `v0.20.0` prune flags reference for tight disks

| Flag | Default | Exact Behavior (`v0.20.0`) | Tight-Disk Guidance |
| --- | --- | --- | --- |
| `--max-repack-size <size>` | Unlimited (`MaxUint64`) | Caps total candidate pack bytes repacked; `0` skips **all** repacking (`prune.go:555`) | Primary recovery lever: start with `0`, then ramp `256M` -> `1G` -> `2G` |
| `--max-unused <limit>` | `5%` | Tolerates up to `<limit>` unused data (`0`, `10%`, `200M`, `unlimited`) | Does **not** stop tree/small-pack repacking; pair with `--max-repack-size` |
| `--repack-cacheable-only` | `false` | Skips repacking pure data packs (`prune.go:446`); still repacks metadata trees | Fast metadata cleanup once headroom exists, not a zero-space tool |
| `--repack-smaller-than <size>` | Auto (3rd percentile heuristic) | Forces compaction of packs smaller than `<size>` (`cmd_prune.go:86`; replaces deprecated `--repack-small`) | Avoid on tight disks; increases repack scratch demand |
| `--repack-uncompressed` | `false` | Forces repacking uncompressed packs into compressed v2 packs | Avoid until disk has ample headroom |
| `--unsafe-recover-no-free-space <repo-id>` | Disabled | Sets `MaxRepackBytes = 0`, deletes `index/` and 100%-unused packs **before** writing new indexes via `SaveFallback` | Last resort only when Phase 4 (`rebuilding index`) hits `ENOSPC` |
| `--dry-run` (`-n`) | `false` | Simulates plan and prints stats without modifying the repo | Combine with `--no-lock --json` for zero-write pre-flight sizing |
| `--no-lock` | `false` | Omits creating a file in `locks/` | **Rejected** on `forget` and `prune` unless `--dry-run` is also passed |

## Breaking out of a 99.9% or 100.0%-full offline disk safely

When a disk has almost zero free bytes left, even Stage 1 (`--max-repack-size 0`) can fail at Phase 1 (creating the lock) or Phase 4 (rewriting indexes). Follow this decision tree strictly from safest to riskiest.

```mermaid
flowchart TD
    A["Offline disk >= 95% full"] --> B{"Can restic acquire lock? (free >= 1 MiB)"}
    B -- No --> C["STOP: NEVER rm files inside data/"]
    C --> D["Free external headroom: move cache, delete ballast file, check ZFS/Btrfs snapshots, or ext4 tune2fs -m 1"]
    D --> B2{"Can restic acquire lock now?"}
    B2 -- No --> N["Migrate surviving snapshots via restic --no-lock copy onto larger replacement disk"]
    B2 -- Yes --> F["Run restic forget (without --prune) + prune --no-lock --dry-run -v"]
    B -- Yes --> F
    F --> G{"Unused + unreferenced packs > 0?"}
    G -- No --> H["Zero unused packs (heavy dedup): forget older snapshots, or unlock headroom for small --max-repack-size, or restic copy to larger disk"]
    G -- Yes --> E{"Free space now >= 2x index/ size?"}
    E -- Yes --> I["Stage 1: restic prune --max-repack-size 0"]
    I --> J["Stage 2: iterative bounded --max-repack-size passes"]
    J --> K["Verify: restic check --read-data"]
    E -- No --> L{"Stable local disk + index rebuild ENOSPC?"}
    L -- Yes --> M["Last resort: restic prune --unsafe-recover-no-free-space REPO_ID"]
    M --> K
    L -- No --> N
```

### Step 0A: Never delete files inside `data/` (and why `--no-lock` will not save you)

Never try to "make room" by running `rm` on files inside `restic-repo/data/`. Pack files hold deduplicated blobs shared across dozens of snapshots; deleting even one referenced pack triggers `ErrPacksMissing` (`The index references N needed pack files which are missing from the repository`, `internal/repository/prune.go:489`) and permanently destroys every file referencing those blobs.

Do not count on `--no-lock` to sneak `forget` or `prune` onto a 0-byte disk either. We reproduced a literally 100.0%-full (`0` bytes available) `tmpfs` in `restic/restic:0.20.0`:

```text
Filesystem           1-blocks       Used Available Use% Mounted on
tmpfs                 16777216  16777216         0 100% /repo

# restic forget --keep-last 1
Save(<lock/5916bf185a>) failed: write /repo/restic-repo/locks/5916bf185a...-tmp-2237086110: no space left on device
unable to create lock in backend: write /repo/restic-repo/locks/5916bf185a...-tmp-2237086110: no space left on device
forget_0bytes_exit=1

# restic forget --no-lock --keep-last 1
Fatal: --no-lock is only applicable in combination with --dry-run for forget command
forget_nolock_exit=1

# restic prune --no-lock --max-repack-size 0
Fatal: --no-lock is only applicable in combination with --dry-run for prune command
prune_nolock_exit=1
```

At literally 0 free bytes (or 0 free inodes, check `df -i`), you **must** reclaim external headroom on that filesystem before Restic can mutate anything.

### Step 0B: Five safe, non-destructive ways to create initial headroom

Check these in order before reaching for any unsafe recovery flag:

1. **Move `RESTIC_CACHE_DIR` off the backup disk:** Restic caches indexes and tree packs locally (by default under `$XDG_CACHE_HOME/restic` or `~/.cache/restic`). If a backup script mistakenly pointed `RESTIC_CACHE_DIR` onto the USB disk itself, move it back to the host SSD (`export RESTIC_CACHE_DIR=/var/cache/restic-offline`) and remove the cache directory from the USB mount. (Avoid `--no-cache` unless host storage is also tight; keeping cache on the host SSD speeds up `prune` drastically without touching the backup disk.)
2. **Delete a pre-allocated emergency ballast file (or stray non-repo files):** If you follow the ballast pattern from [forum thread #4461](https://forum.restic.net/t/my-backup-hdd-is-completely-full-now-how-to-prune/4461), delete `/mnt/offline-disk/.restic-emergency-ballast` to instantly release 10-20 GiB of working room, then recreate it after pruning finishes. Also check for stray ISO images, old log bundles, or `.Trash-*` directories outside the repository folder.
3. **Check ZFS and Btrfs copy-on-write snapshots:** On a ZFS dataset or Btrfs subvolume, **deleting pack files inside Restic reclaims zero bytes** if a filesystem snapshot still pins the deleted blocks. Inspect and prune stale filesystem snapshots first:

```bash
# ZFS: list snapshots pinning blocks on the backup pool
zfs list -t snapshot -o name,used,referenced,creation -s creation backup-pool/restic

# Btrfs: list snapshots on the offline mount
sudo btrfs subvolume list -s /mnt/offline-disk
sudo btrfs filesystem usage /mnt/offline-disk
```

4. **Temporarily lower ext4 root reserved blocks (`tune2fs`):** Most Linux ext4 partitions reserve 5% of total blocks for `root` by default (~200 GiB on a 4 TB drive!). While the backup drive is mounted (ext4 supports live `-m` changes, or unmount first if you prefer), dropping reserved blocks from 5% to 1% frees ~160 GiB immediately for non-root backup users, or even to `0` temporarily for emergency maintenance:

```bash
# Inspect current reserved block count and percentage
sudo tune2fs -l /dev/disk/by-id/usb-OFFLINE-DISK-part1 | grep -E 'Block count|Reserved block count|Free blocks'

# Temporarily lower reserved blocks to 1% (frees ~4% of total drive capacity)
sudo tune2fs -m 1 /dev/disk/by-id/usb-OFFLINE-DISK-part1

# ... run restic forget, staged prune, and check ...

# Restore standard 5% reservation after recovery
sudo tune2fs -m 5 /dev/disk/by-id/usb-OFFLINE-DISK-part1
```

5. **Check open-but-deleted file descriptors (`lsof +L1`):** If a previous backup tool or log writer crashed while holding a deleted file open on `/mnt/offline-disk`, Linux keeps those blocks allocated until the process exits. Run `sudo lsof +L1 /mnt/offline-disk` to spot any orphaned handles.

### Step 0C: Last resort for Phase 4 (`rebuilding index`) `ENOSPC`: `--unsafe-recover-no-free-space`

If the disk holds *only* the Restic repository, has enough space for the ~150-300-byte lock file (for example, 3 MB free on a 4 TB drive), `forget` already succeeded, and `restic prune --max-repack-size 0` still fails during `rebuilding index` because writing the new `index/` files exceeds remaining free space, Restic v0.20.0 includes `--unsafe-recover-no-free-space` (implemented via [PR #3481](https://github.com/restic/restic/pull/3481)).

Look at [`internal/repository/prune.go:658-686`](https://github.com/restic/restic/blob/v0.20.0/internal/repository/prune.go): when `UnsafeRecovery` is active, Restic forces `MaxRepackBytes = 0` and **inverts** Phases 4 and 5:

1. Deletes all existing files in `index/` **first** (`prune.go:659-664`).
2. Deletes all 100%-unused packs in `data/` (`prune.go:672-676`), freeing gigabytes on disk.
3. Writes the new index files from memory via `MasterIndex.SaveFallback` (`prune.go:682` -> `master_index.go:572`).

Because there is a brief window where `index/` is empty on disk, Restic requires you to pass the full 64-character repository ID to confirm intent. We reproduced both the safety prompt and the inverted execution live in `restic/restic:0.20.0`:

```bash
# 1. Passing a placeholder prints the exact repository ID required
restic prune --unsafe-recover-no-free-space SOME-ID
```

```text
Fatal: must pass id '7541527c41f105d2779adbc5cd1274ada4727059c2d731784b7ca92a576c26ec' to --unsafe-recover-no-free-space
```

```bash
# 2. Run on a stable, UPS-backed local disk connection
restic prune --unsafe-recover-no-free-space 7541527c41f105d2779adbc5cd1274ada4727059c2d731784b7ca92a576c26ec -v
```

```text
to repack:             0 blobs / 0 B
to delete:            12 blobs / 8.002 MiB
to keep:               3 packs
to repack:             0 packs
to delete:             6 packs
deleting index files
[0:00] 100.00%  3 / 3 files deleted
removing 6 old packs
[0:00] 100.00%  6 / 6 files deleted
[0:00] 100.00%  3 / 3 packs processed
done
```

Notice `deleting index files` and `removing 6 old packs` ran *before* `3 / 3 packs processed` (`SaveFallback`). If a power failure interrupts this command before `done`, the [official documentation](https://restic.readthedocs.io/en/v0.20.0/060_forget.html) specifies the exact recovery: delete any remaining partial files in `index/` (never `data/`) and run `restic repair index` to reconstruct the index from the intact pack headers.

### Step 0D: Recovering after an aborted `ENOSPC` prune (and handling zero unused packs)

If an unconstrained `prune` already aborted mid-run with `ENOSPC`, your repository is still intact:

1. Check `restic list locks`. A clean `ENOSPC` error removes its own lock via `defer unlock()`, as we saw in our live test. Only if the host hard-crashed or lost power should you run `restic unlock` after verifying no other Restic process is attached to the disk.
2. Run `restic prune --max-repack-size 0 -v`. Any partially-completed pack files that were finished and renamed before a later pack hit `ENOSPC` are unindexed, so Phase 2 (`deleting unreferenced packs`, `prune.go:614`) automatically deletes them **before** rebuilding the index.
3. **What if `--max-repack-size 0 --dry-run -v` reports `unused packs: 0`?** That happens under heavy cross-snapshot deduplication when every pack still contains at least one blob referenced by a retained snapshot. Neither `--max-repack-size 0` nor `--unsafe-recover-no-free-space` can delete a single pack in that state. You have three safe exits:
   - Forget additional older snapshots until whole packs become 100% unreferenced.
   - Free enough external headroom (e.g., via `tune2fs -m 1` or deleting your ballast file) for at least `256M` of scratch space and run iterative `restic prune --max-repack-size 128M` passes so Restic compacts the highest-waste packs first.
   - Attach a larger replacement offline disk, run `restic -r /mnt/new-disk/restic-repo init --from-repo /mnt/full-disk/restic-repo --copy-chunker-params`, and copy surviving snapshots across with `restic --no-lock -r /mnt/new-disk/restic-repo copy --from-repo /mnt/full-disk/restic-repo` (verified in `v0.20.0`: `--no-lock` skips locking the read-only/full source repo while still locking the new destination repo).

### Dangerous shortcuts to avoid vs safe equivalents

| Dangerous Shortcut | Why It Breaks Your Backup | Safe Equivalent |
| --- | --- | --- |
| `rm` random files inside `data/` | Corrupts deduplicated blobs across retained snapshots (`ErrPacksMissing`) | Delete ballast/stray files *outside* repo, lower ext4 `-m`, or use `--max-repack-size 0` |
| `restic forget --prune` on a >90% full disk | Triggers unconstrained `prune` immediately after `forget`, hitting `ENOSPC` | Run `forget` alone, inspect `prune --no-lock --dry-run --json`, then stage `prune` |
| `restic prune --max-unused unlimited` | Still repacks metadata tree packs and small packs (`prune.go:558`) | Use `restic prune --max-repack-size 0` for guaranteed zero repacking |
| Manually clearing `index/` on a 100%-full disk | Leaves no room for `restic repair index` to write new indexes | Free external space first, or use `--unsafe-recover-no-free-space <repo-id>` |
| Pointing `RESTIC_CACHE_DIR` onto the USB disk | Cache competes with repository packs for the same bytes and inodes | Put `RESTIC_CACHE_DIR` on the host's local SSD and verify via `stat -c '%d'` |
| Nuking and re-initializing the repo on impulse | Destroys point-in-time history and leaves zero offline copy during re-seed | Only re-init if a verified secondary offline copy already exists elsewhere |

## Automate pre-flight headroom protection with `restic-safe-offline-prune.sh`

Instead of discovering `ENOSPC` by hand during a vault rotation, wrap every offline prune job in a pre-flight headroom guard. The script below has **zero external JSON dependencies** (standard Bash, GNU `df`, `du`, `stat`, `awk`, `restic v0.20.0+`, and optional `curl`, `flock`, and `mountpoint`) and enforces five guardrails:

1. Verifies `MOUNT_POINT` is an active mount point (`mountpoint -q`), prevents overlapping runs via `flock`, and verifies `RESTIC_CACHE_DIR` lives on a different filesystem (`stat -c '%d'`) from `MOUNT_POINT`.
2. Refuses to start (`exit 3`) if free bytes are below the minimum lock + index safety floor.
3. Parses `restic prune --no-lock --dry-run --json` with zero writes to the offline disk and blocks unconstrained `prune` whenever free headroom is below `MIN_HEADROOM_PCT` (10%) or `REPACK_SAFETY_FACTOR` (2x estimated repack writes + index size).
4. Runs Stage 1 (`--max-repack-size 0`), loops bounded Stage 2 passes (checking that each pass budget is larger than at least one candidate packfile, verifying monotonic progress, and automatically upgrading to final unconstrained `prune` once freed headroom crosses the safety threshold), and verifies with `restic check --no-cache`.
5. Escapes all JSON strings and Prometheus labels safely in pure Bash, writes a structured receipt and `.prom` textfile (`restic_offline_disk_used_bytes`, `restic_offline_disk_free_bytes`, `restic_offline_disk_used_percent`, `restic_offline_prune_reclaimed_bytes`, and `restic_offline_prune_success`), and optionally POSTs compact JSON telemetry to OneUptime.

```mermaid
sequenceDiagram
    participant Ops as systemd / Operator
    participant Guard as restic-safe-offline-prune.sh
    participant Disk as Offline Disk Mount
    participant Restic as restic v0.20.0
    participant Mon as Prometheus / OneUptime

    Ops->>Guard: Invoke after restic forget
    Guard->>Disk: Check mountpoint, flock, stat dev ID, df -B1, du -sb index/
    alt Free bytes below lock + index floor
        Guard->>Mon: Emit blocked_no_space critical alert + JSON receipt
        Guard-->>Ops: Exit 3 (refuse to touch repo)
    else Enough headroom for Stage 1
        Guard->>Restic: prune --no-lock --dry-run --json (zero writes)
        Restic-->>Guard: repack_bytes, repack_remove, unused_packs, unref_packs
        alt Headroom < 10% or < 2x repack estimate
            Guard->>Restic: Stage 1: prune --max-repack-size 0
            Restic->>Disk: Delete orphan packs, rewrite index, delete 100%-unused packs
            loop Up to STAGE2_MAX_PASSES while repack_bytes > 0
                Guard->>Disk: Re-read df -B1 free bytes and index/ size
                alt Headroom now >= 10% and >= 2x remaining writes
                    Guard->>Restic: Stage 3: final unconstrained restic prune
                else Still tight
                    Guard->>Restic: Dry-run check capped chunk >= 1 pack
                    Guard->>Restic: Stage 2: prune --max-repack-size CHUNK_BYTES
                end
            end
        else Ample headroom
            Guard->>Restic: Standard restic prune
        end
        Guard->>Restic: Verify: restic check --no-cache
        Guard->>Mon: Write receipt JSON, .prom textfile, POST OneUptime status
        Guard-->>Ops: Exit 0
    end
```

Save this script as `/usr/local/sbin/restic-safe-offline-prune.sh` (`chmod 0750`):

```bash
#!/usr/bin/env bash
set -euo pipefail

# restic-safe-offline-prune.sh
# Pre-flight headroom guard and staged prune runner for offline Restic backup disks.
# Zero external JSON dependencies: uses bash, df, du, stat, awk, restic (v0.20.0+), and optional curl/flock/mountpoint.

DISK_ID="${DISK_ID:-offline-disk-a}"
MOUNT_POINT="${MOUNT_POINT:-/mnt/offline-disk}"
RESTIC_REPOSITORY="${RESTIC_REPOSITORY:-${MOUNT_POINT}/restic-repo}"
RESTIC_CACHE_DIR="${RESTIC_CACHE_DIR:-/var/cache/restic-offline}"
RECEIPT_DIR="${RECEIPT_DIR:-/var/lib/offline-backup/prune-receipts}"
PROM_TEXTFILE="${PROM_TEXTFILE:-}"
ONEUPTIME_MONITOR_URL="${ONEUPTIME_MONITOR_URL:-}"
ONEUPTIME_ALERT_USED_PCT="${ONEUPTIME_ALERT_USED_PCT:-80}"
REQUIRE_MOUNTPOINT="${REQUIRE_MOUNTPOINT:-1}"

MIN_LOCK_BYTES="${MIN_LOCK_BYTES:-1048576}"                    # 1 MiB floor for lock + small index
MIN_HEADROOM_PCT="${MIN_HEADROOM_PCT:-10}"                     # Require >=10% free for unconstrained prune
REPACK_SAFETY_FACTOR="${REPACK_SAFETY_FACTOR:-2}"              # Require 2x (repack writes + index size)
STAGE2_REPACK_FRACTION_PCT="${STAGE2_REPACK_FRACTION_PCT:-40}" # Use at most 40% of free bytes per pass
STAGE2_MAX_CHUNK_BYTES="${STAGE2_MAX_CHUNK_BYTES:-2147483648}" # 2 GiB cap per staged pass
STAGE2_MAX_PASSES="${STAGE2_MAX_PASSES:-4}"
STAGE2_MIN_CHUNK_BYTES="${STAGE2_MIN_CHUNK_BYTES:-1048576}"
RUN_CHECK="${RUN_CHECK:-1}"

export RESTIC_REPOSITORY
export RESTIC_CACHE_DIR

safe_disk_id="${DISK_ID//[^A-Za-z0-9._-]/_}"
if [[ -z "${safe_disk_id}" ]]; then
  safe_disk_id="offline-disk"
fi

log() {
  printf '[%s] [%s] %s\n' "$(date -u +%Y-%m-%dT%H:%M:%SZ)" "${DISK_ID}" "$*" >&2
}

json_escape() {
  local s="$1"
  s="${s//\\/\\\\}"
  s="${s//\"/\\\"}"
  s="${s//$'\t'/\\t}"
  s="${s//$'\r'/\\r}"
  s="${s//$'\n'/\\n}"
  printf '%s' "${s}"
}

prom_escape() {
  local s="$1"
  s="${s//\\/\\\\}"
  s="${s//\"/\\\"}"
  s="${s//$'\n'/\\n}"
  printf '%s' "${s}"
}

read_disk_bytes() {
  df -B1 -P "${MOUNT_POINT}" | awk 'NR==2 {print $2, $3, $4}'
}

read_index_bytes() {
  local bytes
  bytes="$(du -sb "${RESTIC_REPOSITORY}/index" 2>/dev/null | awk '{print $1}')"
  printf '%s' "${bytes:-0}"
}

# Extract an integer field from a flat sub-object ("bytes" or "packfiles")
# in Restic prune --dry-run --json summary output.
json_sub_int() {
  local json="$1"
  local section="$2"
  local key="$3"
  awk -v sec="\"${section}\":{" -v k="\"${key}\":" '
    {
      s = index($0, sec)
      if (s == 0) { print 0; exit }
      rest = substr($0, s + length(sec))
      e = index(rest, "}")
      if (e > 0) rest = substr(rest, 1, e - 1)
      kp = index(rest, k)
      if (kp == 0) { print 0; exit }
      val = substr(rest, kp + length(k))
      sub(/[^0-9].*/, "", val)
      print (val == "" ? 0 : val)
    }
  ' <<< "${json}"
}

# Run restic prune --no-lock --dry-run --json safely under set -euo pipefail.
# Populates DRY_RUN_SUMMARY on success or DRY_RUN_ERR on failure.
run_dry_run_summary() {
  local raw rc
  DRY_RUN_SUMMARY=""
  DRY_RUN_ERR=""
  if raw="$(restic prune --no-lock --dry-run --json "$@" 2>&1)"; then
    DRY_RUN_SUMMARY="$(awk '/"message_type":"summary"/ {line=$0} END {print line}' <<< "${raw}")"
    if [[ -z "${DRY_RUN_SUMMARY}" ]]; then
      DRY_RUN_ERR="No JSON summary line returned by restic prune --dry-run --json"
      return 1
    fi
    return 0
  else
    rc=$?
    DRY_RUN_ERR="restic prune --dry-run failed (exit ${rc}): $(tr '\n' ' ' <<< "${raw}" | sed 's/[[:space:]]*$//' | head -c 300)"
    return 1
  fi
}

emit_outputs() {
  local status="$1"
  local message="$2"
  local stages="$3"
  local pre_free="$4"
  local post_free="$5"
  local total="$6"
  local post_used="$7"
  local post_used_pct="$8"
  local repack_est="$9"
  local ts
  ts="$(date -u +%Y-%m-%dT%H:%M:%SZ)"

  local reclaimed=$(( post_free - pre_free ))
  mkdir -p "${RECEIPT_DIR}"
  local receipt_file="${RECEIPT_DIR}/${safe_disk_id}-$(date -u +%Y%m%dT%H%M%SZ).json"

  local j_disk_id j_mount j_repo j_status j_msg j_stages
  j_disk_id="$(json_escape "${DISK_ID}")"
  j_mount="$(json_escape "${MOUNT_POINT}")"
  j_repo="$(json_escape "${RESTIC_REPOSITORY}")"
  j_status="$(json_escape "${status}")"
  j_msg="$(json_escape "${message}")"
  j_stages="$(json_escape "${stages}")"

  cat > "${receipt_file}" <<EOF
{
  "timestamp": "${ts}",
  "disk_id": "${j_disk_id}",
  "mount_point": "${j_mount}",
  "repository": "${j_repo}",
  "status": "${j_status}",
  "message": "${j_msg}",
  "stages_executed": "${j_stages}",
  "total_bytes": ${total},
  "pre_free_bytes": ${pre_free},
  "post_free_bytes": ${post_free},
  "post_used_bytes": ${post_used},
  "post_used_pct": ${post_used_pct},
  "reclaimed_bytes": ${reclaimed},
  "initial_repack_write_estimate_bytes": ${repack_est}
}
EOF
  log "Wrote receipt: ${receipt_file}"

  if [[ -n "${PROM_TEXTFILE}" ]]; then
    local prom_dir tmp_prom ok_val p_disk_id
    prom_dir="$(dirname "${PROM_TEXTFILE}")"
    mkdir -p "${prom_dir}"
    tmp_prom="$(mktemp "${PROM_TEXTFILE}.XXXXXX")"
    ok_val=0
    if [[ "${status}" == "ok" ]]; then
      ok_val=1
    fi
    p_disk_id="$(prom_escape "${DISK_ID}")"
    cat > "${tmp_prom}" <<EOF
# HELP restic_offline_prune_success Last safe prune status (1=ok, 0=failed or blocked)
# TYPE restic_offline_prune_success gauge
restic_offline_prune_success{disk_id="${p_disk_id}"} ${ok_val}
# HELP restic_offline_disk_free_bytes Free bytes remaining on offline backup mount
# TYPE restic_offline_disk_free_bytes gauge
restic_offline_disk_free_bytes{disk_id="${p_disk_id}"} ${post_free}
# HELP restic_offline_disk_used_bytes Used bytes on offline backup mount
# TYPE restic_offline_disk_used_bytes gauge
restic_offline_disk_used_bytes{disk_id="${p_disk_id}"} ${post_used}
# HELP restic_offline_disk_used_percent Used percentage on offline backup mount
# TYPE restic_offline_disk_used_percent gauge
restic_offline_disk_used_percent{disk_id="${p_disk_id}"} ${post_used_pct}
# HELP restic_offline_prune_reclaimed_bytes Net bytes reclaimed in last prune run
# TYPE restic_offline_prune_reclaimed_bytes gauge
restic_offline_prune_reclaimed_bytes{disk_id="${p_disk_id}"} ${reclaimed}
EOF
    chmod 0644 "${tmp_prom}"
    mv -f "${tmp_prom}" "${PROM_TEXTFILE}"
  fi

  if [[ -n "${ONEUPTIME_MONITOR_URL}" ]] && command -v curl >/dev/null 2>&1; then
    local severity="ok"
    if [[ "${status}" != "ok" ]]; then
      severity="critical"
    elif (( post_used_pct >= ONEUPTIME_ALERT_USED_PCT )); then
      severity="warning"
    fi
    local payload
    payload="{\"disk_id\":\"${j_disk_id}\",\"status\":\"${severity}\",\"prune_status\":\"${j_status}\",\"post_used_pct\":${post_used_pct},\"post_used_bytes\":${post_used},\"post_free_bytes\":${post_free},\"reclaimed_bytes\":${reclaimed},\"stages\":\"${j_stages}\",\"message\":\"${j_msg}\"}"
    curl -fsS --max-time 10 -X POST \
      -H "Content-Type: application/json" \
      --data-raw "${payload}" \
      "${ONEUPTIME_MONITOR_URL}" >/dev/null || log "WARNING: Failed to POST telemetry to OneUptime"
  fi
}

# 1. Pre-flight verification and concurrency lock
command -v restic >/dev/null 2>&1 || { log "ERROR: restic not found in PATH"; exit 1; }
[[ -d "${MOUNT_POINT}" ]] || { log "ERROR: Mount point ${MOUNT_POINT} does not exist"; exit 1; }
if [[ "${REQUIRE_MOUNTPOINT}" == "1" ]] && command -v mountpoint >/dev/null 2>&1; then
  mountpoint -q "${MOUNT_POINT}" || { log "ERROR: ${MOUNT_POINT} is not an active mount point"; exit 1; }
fi
[[ -f "${RESTIC_REPOSITORY}/config" ]] || { log "ERROR: ${RESTIC_REPOSITORY}/config missing"; exit 1; }

mkdir -p "${RECEIPT_DIR}"
if command -v flock >/dev/null 2>&1; then
  exec 9>"${RECEIPT_DIR}/.${safe_disk_id}.lock"
  if ! flock -n 9; then
    log "ERROR: Another prune guard is already running for ${DISK_ID}"
    exit 5
  fi
fi

mkdir -p "${RESTIC_CACHE_DIR}"
repo_dev="$(stat -c '%d' "${MOUNT_POINT}")"
cache_dev="$(stat -c '%d' "${RESTIC_CACHE_DIR}")"
if [[ "${repo_dev}" == "${cache_dev}" ]]; then
  log "ERROR: RESTIC_CACHE_DIR (${RESTIC_CACHE_DIR}) is on the same filesystem (dev=${repo_dev}) as MOUNT_POINT (${MOUNT_POINT}). Move cache off the backup disk."
  exit 2
fi

read -r total_bytes used_bytes free_bytes <<< "$(read_disk_bytes)"
if (( total_bytes <= 0 )); then
  log "ERROR: Unable to read filesystem capacity for ${MOUNT_POINT}"
  exit 1
fi
used_pct=$(( used_bytes * 100 / total_bytes ))
free_pct=$(( free_bytes * 100 / total_bytes ))
index_bytes="$(read_index_bytes)"

log "Pre-flight disk state: total=${total_bytes}B used=${used_bytes}B (${used_pct}%) free=${free_bytes}B (${free_pct}%) index=${index_bytes}B"

# Refuse immediately if disk cannot hold a lock file + rewritten index
min_stage1_bytes=$(( index_bytes + 65536 ))
if (( min_stage1_bytes < MIN_LOCK_BYTES )); then
  min_stage1_bytes="${MIN_LOCK_BYTES}"
fi

if (( free_bytes < min_stage1_bytes )); then
  msg="Refusing prune: free_bytes=${free_bytes} below minimum safe index/lock floor (${min_stage1_bytes}B). Free external space (ballast file, ext4 tune2fs -m, or ZFS/Btrfs snapshots) or use --unsafe-recover-no-free-space only as last resort."
  log "CRITICAL: ${msg}"
  emit_outputs "blocked_no_space" "${msg}" "none" "${free_bytes}" "${free_bytes}" "${total_bytes}" "${used_bytes}" "${used_pct}" 0
  exit 3
fi

# 2. Read-only dry-run plan (uses --no-lock so zero writes touch the tight disk)
if ! run_dry_run_summary; then
  log "ERROR: ${DRY_RUN_ERR}"
  emit_outputs "dry_run_failed" "${DRY_RUN_ERR}" "none" "${free_bytes}" "${free_bytes}" "${total_bytes}" "${used_bytes}" "${used_pct}" 0
  exit 1
fi
plan_json="${DRY_RUN_SUMMARY}"

repack_bytes="$(json_sub_int "${plan_json}" bytes repack)"
repack_remove_bytes="$(json_sub_int "${plan_json}" bytes repack_remove)"
remove_bytes="$(json_sub_int "${plan_json}" bytes remove)"
unref_bytes="$(json_sub_int "${plan_json}" bytes unreferenced)"
unused_packs="$(json_sub_int "${plan_json}" packfiles unused)"
unref_packs="$(json_sub_int "${plan_json}" packfiles unreferenced)"

repack_write_est=$(( repack_bytes - repack_remove_bytes ))
if (( repack_write_est < 0 )); then
  repack_write_est=0
fi
required_unconstrained=$(( (repack_write_est + index_bytes) * REPACK_SAFETY_FACTOR ))

log "Dry-run plan: repack_write_est=${repack_write_est}B immediate_delete=$(( remove_bytes + unref_bytes ))B unused_packs=${unused_packs} unref_packs=${unref_packs} required_unconstrained=${required_unconstrained}B"

stages_run=""
pre_free="${free_bytes}"

# 3. Execute unconstrained prune (ample headroom) or staged recovery
if (( free_pct >= MIN_HEADROOM_PCT && free_bytes >= required_unconstrained )); then
  log "Headroom sufficient (${free_pct}% free >= ${MIN_HEADROOM_PCT}%, ${free_bytes}B >= ${required_unconstrained}B). Running standard prune."
  if ! restic prune; then
    read -r total_bytes used_bytes free_bytes <<< "$(read_disk_bytes)"
    emit_outputs "prune_failed" "Standard restic prune failed" "standard_prune" "${pre_free}" "${free_bytes}" "${total_bytes}" "${used_bytes}" "$(( used_bytes * 100 / total_bytes ))" "${repack_write_est}"
    exit 1
  fi
  stages_run="standard_prune"
else
  log "Tight-disk mode engaged (${free_pct}% free, ${free_bytes}B available vs ${required_unconstrained}B required). Blocking unconstrained prune."

  # Stage 1: Zero-repack deletion of 100%-unused and unreferenced orphan packs
  if (( unused_packs + unref_packs > 0 )); then
    log "Stage 1: Running restic prune --max-repack-size 0 (deletes ${unused_packs} unused + ${unref_packs} unreferenced packs without repacking)"
    if ! restic prune --max-repack-size 0; then
      read -r total_bytes used_bytes free_bytes <<< "$(read_disk_bytes)"
      emit_outputs "stage1_failed" "Stage 1 zero-repack prune failed" "stage1_zero_repack" "${pre_free}" "${free_bytes}" "${total_bytes}" "${used_bytes}" "$(( used_bytes * 100 / total_bytes ))" "${repack_write_est}"
      exit 1
    fi
    stages_run="stage1_zero_repack"
    read -r total_bytes used_bytes free_bytes <<< "$(read_disk_bytes)"
    used_pct=$(( used_bytes * 100 / total_bytes ))
    free_pct=$(( free_bytes * 100 / total_bytes ))
    log "After Stage 1: used=${used_bytes}B (${used_pct}%) free=${free_bytes}B (${free_pct}%)"
  else
    log "Stage 1 skipped: 0 completely unused or unreferenced packs exist (all packs contain referenced blobs)."
  fi

  # Stage 2: Iterative bounded repack passes (upgrades to unconstrained once headroom is safe)
  pass=1
  prev_rem_repack=0
  while (( pass <= STAGE2_MAX_PASSES )); do
    if ! run_dry_run_summary; then
      read -r total_bytes used_bytes free_bytes <<< "$(read_disk_bytes)"
      log "ERROR: ${DRY_RUN_ERR}"
      emit_outputs "dry_run_failed" "${DRY_RUN_ERR}" "${stages_run:-none}" "${pre_free}" "${free_bytes}" "${total_bytes}" "${used_bytes}" "$(( used_bytes * 100 / total_bytes ))" "${repack_write_est}"
      exit 1
    fi
    plan_json="${DRY_RUN_SUMMARY}"
    rem_repack="$(json_sub_int "${plan_json}" bytes repack)"
    rem_repack_rm="$(json_sub_int "${plan_json}" bytes repack_remove)"
    if (( rem_repack == 0 )); then
      log "Stage 2 complete: no further repacking needed."
      break
    fi

    if (( prev_rem_repack > 0 && rem_repack >= prev_rem_repack )); then
      read -r total_bytes used_bytes free_bytes <<< "$(read_disk_bytes)"
      msg="Stage 2 halted on pass ${pass}: remaining repack bytes (${rem_repack}B) did not decrease from previous pass (${prev_rem_repack}B)."
      log "WARNING: ${msg}"
      emit_outputs "stage2_no_progress" "${msg}" "${stages_run:-none}" "${pre_free}" "${free_bytes}" "${total_bytes}" "${used_bytes}" "$(( used_bytes * 100 / total_bytes ))" "${repack_write_est}"
      exit 4
    fi
    prev_rem_repack="${rem_repack}"

    read -r total_bytes used_bytes free_bytes <<< "$(read_disk_bytes)"
    used_pct=$(( used_bytes * 100 / total_bytes ))
    free_pct=$(( free_bytes * 100 / total_bytes ))
    index_bytes="$(read_index_bytes)"

    rem_write_est=$(( rem_repack - rem_repack_rm ))
    if (( rem_write_est < 0 )); then
      rem_write_est=0
    fi
    rem_required=$(( (rem_write_est + index_bytes) * REPACK_SAFETY_FACTOR ))
    if (( free_pct >= MIN_HEADROOM_PCT && free_bytes >= rem_required )); then
      log "Stage 2 pass ${pass}: headroom now sufficient (${free_pct}% free, ${free_bytes}B >= ${rem_required}B). Running final unconstrained prune."
      if ! restic prune; then
        read -r total_bytes used_bytes free_bytes <<< "$(read_disk_bytes)"
        emit_outputs "stage3_failed" "Final unconstrained prune failed after Stage 1" "${stages_run:-none}" "${pre_free}" "${free_bytes}" "${total_bytes}" "${used_bytes}" "$(( used_bytes * 100 / total_bytes ))" "${repack_write_est}"
        exit 1
      fi
      stages_run="${stages_run:+${stages_run},}stage3_final_prune"
      break
    fi

    avail_for_repack=$(( free_bytes - index_bytes * 2 ))
    if (( avail_for_repack <= 0 )); then
      msg="Stage 2 halted on pass ${pass}: insufficient free space (${free_bytes}B) after Stage 1. Forget older snapshots or migrate via restic copy to a larger disk."
      log "CRITICAL: ${msg}"
      emit_outputs "insufficient_headroom_after_stage1" "${msg}" "${stages_run:-none}" "${pre_free}" "${free_bytes}" "${total_bytes}" "${used_bytes}" "${used_pct}" "${repack_write_est}"
      exit 4
    fi

    chunk_bytes=$(( avail_for_repack * STAGE2_REPACK_FRACTION_PCT / 100 ))
    if (( chunk_bytes > STAGE2_MAX_CHUNK_BYTES )); then
      chunk_bytes="${STAGE2_MAX_CHUNK_BYTES}"
    fi
    if (( chunk_bytes < STAGE2_MIN_CHUNK_BYTES )); then
      msg="Stage 2 halted on pass ${pass}: computed safe repack chunk (${chunk_bytes}B) below minimum (${STAGE2_MIN_CHUNK_BYTES}B). Forget older snapshots or use a larger disk."
      log "CRITICAL: ${msg}"
      emit_outputs "chunk_too_small" "${msg}" "${stages_run:-none}" "${pre_free}" "${free_bytes}" "${total_bytes}" "${used_bytes}" "${used_pct}" "${repack_write_est}"
      exit 4
    fi

    log "Stage 2 pass ${pass}/${STAGE2_MAX_PASSES}: repacking with --max-repack-size ${chunk_bytes} (remaining candidate repack=${rem_repack}B, removable=${rem_repack_rm}B)"
    if ! run_dry_run_summary --max-repack-size "${chunk_bytes}"; then
      log "ERROR: ${DRY_RUN_ERR}"
      emit_outputs "dry_run_failed" "${DRY_RUN_ERR}" "${stages_run:-none}" "${pre_free}" "${free_bytes}" "${total_bytes}" "${used_bytes}" "${used_pct}" "${repack_write_est}"
      exit 1
    fi
    capped_packs="$(json_sub_int "${DRY_RUN_SUMMARY}" packfiles repack)"
    if (( capped_packs == 0 )); then
      msg="Stage 2 halted on pass ${pass}: --max-repack-size ${chunk_bytes}B is smaller than every remaining partly-used packfile. Free more headroom, forget additional snapshots, or migrate via restic copy."
      log "WARNING: ${msg}"
      emit_outputs "repack_chunk_below_pack_size" "${msg}" "${stages_run:-none}" "${pre_free}" "${free_bytes}" "${total_bytes}" "${used_bytes}" "${used_pct}" "${repack_write_est}"
      exit 4
    fi

    if ! restic prune --max-repack-size "${chunk_bytes}"; then
      read -r total_bytes used_bytes free_bytes <<< "$(read_disk_bytes)"
      emit_outputs "stage2_failed" "Stage 2 pass ${pass} failed" "${stages_run:-none}" "${pre_free}" "${free_bytes}" "${total_bytes}" "${used_bytes}" "$(( used_bytes * 100 / total_bytes ))" "${repack_write_est}"
      exit 1
    fi
    stages_run="${stages_run:+${stages_run},}stage2_pass${pass}"
    pass=$(( pass + 1 ))
  done
  if (( pass > STAGE2_MAX_PASSES )); then
    log "Reached STAGE2_MAX_PASSES (${STAGE2_MAX_PASSES}); any remaining partly-used packs will compact on the next run."
  fi
fi

# 4. Post-prune structural verification
if [[ "${RUN_CHECK}" == "1" ]]; then
  log "Running post-prune verification: restic check --no-cache"
  if ! restic check --no-cache; then
    read -r total_bytes used_bytes free_bytes <<< "$(read_disk_bytes)"
    emit_outputs "check_failed" "Post-prune restic check failed" "${stages_run:-none}" "${pre_free}" "${free_bytes}" "${total_bytes}" "${used_bytes}" "$(( used_bytes * 100 / total_bytes ))" "${repack_write_est}"
    exit 1
  fi
  stages_run="${stages_run:+${stages_run},}check"
fi

read -r total_bytes used_bytes free_bytes <<< "$(read_disk_bytes)"
used_pct=$(( used_bytes * 100 / total_bytes ))
log "Completed successfully: used=${used_bytes}B (${used_pct}%) free=${free_bytes}B reclaimed=$(( free_bytes - pre_free ))B"

emit_outputs "ok" "Safe offline prune completed" "${stages_run:-none}" "${pre_free}" "${free_bytes}" "${total_bytes}" "${used_bytes}" "${used_pct}" "${repack_write_est}"
```

### Live verification output from `restic-safe-offline-prune.sh`

Running this exact script with default environment settings (`MIN_LOCK_BYTES=1048576`) against a 96%-full 40 MiB `tmpfs` (`1,396,736` bytes free) containing 9 completely unused packs, 5 partly-used packs, and 1 simulated unreferenced orphan pack from an interrupted backup produced:

```text
[2026-12-04T21:56:25Z] [offline-usb-a] Pre-flight disk state: total=41943040B used=40546304B (96%) free=1396736B (3%) index=5100B
[2026-12-04T21:56:25Z] [offline-usb-a] Dry-run plan: repack_write_est=7866258B immediate_delete=13180242B unused_packs=9 unref_packs=1 required_unconstrained=15742716B
[2026-12-04T21:56:25Z] [offline-usb-a] Tight-disk mode engaged (3% free, 1396736B available vs 15742716B required). Blocking unconstrained prune.
[2026-12-04T21:56:25Z] [offline-usb-a] Stage 1: Running restic prune --max-repack-size 0 (deletes 9 unused + 1 unreferenced packs without repacking)
deleting unreferenced packs
[0:00] 100.00%  1 / 1 files deleted
rebuilding index
[0:00] 100.00%  8 / 8 indexes processed
[0:00] 100.00%  8 / 8 old indexes deleted
removing 9 old packs
[0:00] 100.00%  9 / 9 files deleted
done
[2026-12-04T21:56:26Z] [offline-usb-a] After Stage 1: used=27308032B (65%) free=14635008B (34%)
[2026-12-04T21:56:26Z] [offline-usb-a] Stage 2 pass 1/4: repacking with --max-repack-size 5852312 (remaining candidate repack=23596123B, removable=15729865B)
repacking packs
[0:00] 100.00%  1 / 1 packs repacked
rebuilding index
[0:00] 100.00%  2 / 2 indexes processed
[0:00] 100.00%  2 / 2 old indexes deleted
removing 1 old packs
[0:00] 100.00%  1 / 1 files deleted
done
[2026-12-04T21:56:28Z] [offline-usb-a] Stage 2 pass 2: headroom now sufficient (42% free, 17780736B >= 12590160B). Running final unconstrained prune.
repacking packs
[0:00] 100.00%  4 / 4 packs repacked
rebuilding index
[0:00] 100.00%  2 / 2 indexes processed
[0:00] 100.00%  2 / 2 old indexes deleted
removing 4 old packs
[0:00] 100.00%  4 / 4 files deleted
done
[2026-12-04T21:56:28Z] [offline-usb-a] Running post-prune verification: restic check --no-cache
no errors were found
[2026-12-04T21:56:29Z] [offline-usb-a] Completed successfully: used=11567104B (27%) free=30375936B reclaimed=28979200B
```

Notice the exact recovery curve: Stage 1 deleted the unreferenced orphan pack *first*, then freed 9 unused packs (bringing free space from 3% to 34%), which was still below the `15,742,716`-byte unconstrained safety threshold. Stage 2 pass 1 safely repacked a single 4.5 MiB pack under `--max-repack-size 5852312`, pushing free headroom to 42% (`17,780,736` bytes >= `12,590,160` bytes required), so pass 2 automatically upgraded to the final unconstrained prune and compacted the remaining 4 packs to `0 B` unused. The resulting structured receipt:

```json
{
  "timestamp": "2026-12-04T21:56:29Z",
  "disk_id": "offline-usb-a",
  "mount_point": "/mnt/offline-disk",
  "repository": "/mnt/offline-disk/restic-repo",
  "status": "ok",
  "message": "Safe offline prune completed",
  "stages_executed": "stage1_zero_repack,stage2_pass1,stage3_final_prune,check",
  "total_bytes": 41943040,
  "pre_free_bytes": 1396736,
  "post_free_bytes": 30375936,
  "post_used_bytes": 11567104,
  "post_used_pct": 27,
  "reclaimed_bytes": 28979200,
  "initial_repack_write_estimate_bytes": 7866258
}
```

And when tested against a literally 100%-full (`free_bytes=0`) disk, the guard refused cleanly with `exit 3` before touching the repository and wrote `"status": "blocked_no_space"` to the receipt so alerting triggers immediately.

## Prevent the deadlock proactively: ballast files and OneUptime headroom alerts

Emergency recovery works, but two cheap preventive habits keep offline disks from ever crossing 95% in the first place.

### Reserve a 20 GiB emergency ballast file on every offline drive

Right after formatting a new offline backup disk (outside the Restic repository directory), pre-allocate a dedicated ballast file using `fallocate` (note: on CoW filesystems like Btrfs or ZFS, write non-zero or incompressible blocks with `dd` so compression/thin-provisioning does not shrink it to zero):

```bash
# On ext4 or XFS: pre-allocate a 20 GiB emergency scratch reserve outside restic-repo/
sudo fallocate -l 20G /mnt/offline-disk/.restic-emergency-ballast
sudo chmod 0400 /mnt/offline-disk/.restic-emergency-ballast

# On ZFS or Btrfs (or whenever compression is enabled): write random bytes instead
# sudo dd if=/dev/urandom of=/mnt/offline-disk/.restic-emergency-ballast bs=1M count=20480 status=progress
```

If an unexpected backup growth spike ever drives the disk to 100% full, deleting `.restic-emergency-ballast` guarantees instant headroom for locks, index rewrites, and bounded repacking - and you simply recreate it once pruning completes.

### Alert weeks before 95% with OneUptime

Offline backup disks only surface when docked at the staging host, which means traditional always-on host disk alerts miss gradual capacity creep until the day a rotation fails. Wire `restic-safe-offline-prune.sh` into your internal or air-gapped OneUptime instance in two complementary ways:

1. **Event-driven receipts via [OneUptime Incoming Request Monitor](https://oneuptime.com/docs/en/monitor/incoming-request-monitor):** Set `ONEUPTIME_MONITOR_URL` on the backup staging host. Replace the monitor's default bare `error` substring rule with compact-JSON **Request Body -> Contains** criteria matching `"status":"critical"` (offline/critical alert when `prune_status` is `blocked_no_space`, `insufficient_headroom_after_stage1`, `repack_chunk_below_pack_size`, `dry_run_failed`, or `prune_failed`) and `"status":"warning"` (degraded/warning when `post_used_pct >= 80`), or use **JavaScript Expression** criteria (`requestBody.prune_status !== "ok"` and `requestBody.post_used_pct >= 80`).
2. **Capacity trends via Prometheus and [OneUptime Metrics Monitor](https://oneuptime.com/docs/en/monitor/metrics-monitor):** Export `PROM_TEXTFILE=/var/lib/node_exporter/textfile_collector/restic_offline_prune.prom`. Alert in Prometheus (`restic_offline_disk_used_percent{disk_id=~".+"} > 80` or `restic_offline_prune_success == 0`), or scrape `node_exporter` through an OpenTelemetry Collector into a OneUptime Metrics Monitor grouped by `disk_id` with matching thresholds (`> 80` / `== 0`). Tracking `restic_offline_disk_used_bytes` across weekly dockings lets you project exact exhaustion dates before a disk ever needs emergency recovery.

Once pruning finishes and headroom is back in the safe zone, run cold physical readback verification before unmounting and locking the drive back in the vault - see [Schedule Restic Data Readback Checks Before Returning Offline Backup Disks](https://oneuptime.com/blog/post/2026-12-04-schedule-restic-data-readback-checks-offline-backup-disks/view) for the deterministic `N/M` slice workflow.

## Incident runbook checklist

When an offline backup disk comes in at 95%-100% full:

1. **Do not delete anything inside `restic-repo/data/`** and do not run `restic forget --prune`.
2. **Confirm cache isolation:** Verify `RESTIC_CACHE_DIR` points to the host's local SSD (`stat -c '%d'`), not the full backup mount.
3. **Unlock breathing room if under 2x `index/` size:** Delete `.restic-emergency-ballast`, destroy stale ZFS/Btrfs snapshots pinning freed blocks, or temporarily run `sudo tune2fs -m 1 /dev/sdX1` on ext4.
4. **Forget without pruning, then inspect:** Run `restic forget <policy>` followed by `restic prune --no-lock --max-repack-size 0 --dry-run -v` to confirm how many completely unused packs can be removed immediately.
5. **Reclaim in stages:** Run `restic prune --max-repack-size 0 -v` first, then ramp bounded `--max-repack-size` passes (`256M` -> `1G` -> unconstrained) as headroom snowballs. Only use `--unsafe-recover-no-free-space <repo-id>` if Phase 4 (`rebuilding index`) still hits `ENOSPC` on a stable local connection.
6. **Verify and restore safeguards:** Run `restic check --read-data-subset=... --no-cache`, restore `tune2fs -m 5` if lowered, recreate your `.restic-emergency-ballast` reserve, and verify the updated headroom receipt reaches OneUptime.
