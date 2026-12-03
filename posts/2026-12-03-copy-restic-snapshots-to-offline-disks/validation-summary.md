# Validation Summary: How to Copy Restic Snapshots to Offline Disks Without Mirroring Deletions

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Restic v0.20.0 (`init --copy-chunker-params`, `copy`, `cat config`, `snapshots`, `check`, `restore`, `forget`, `prune`)
- Linux shell tooling (`bash`, `install`, `mountpoint`, `sync`, `sha256sum`, `curl`, `python3`)
- `rsync` and `rclone` (`rclone sync`, `rclone copy`)
- OneUptime Incoming Request Monitor

## Sources Consulted
- https://github.com/restic/restic/releases/tag/v0.20.0 - Confirmed Restic v0.20.0 release tag exists (HTTP 200).
- https://restic.readthedocs.io/en/v0.20.0/045_working_with_repos.html#copying-snapshots-between-repositories - Verified `restic copy` behavior, `--from-*` flags and `RESTIC_FROM_*` environment variables, snapshot filtering (`--host`, `--path`, `--tag`), resumability (up to 10 minutes of index progress), bandwidth trade-off, `check --read-data` / `--read-data-subset`, and live ReadTheDocs anchor.
- https://restic.readthedocs.io/en/v0.20.0/045_working_with_repos.html#copy-deduplication - Verified `--copy-chunker-params` guidance, immutability of chunker parameters after `init`, and live ReadTheDocs anchor.
- https://restic.readthedocs.io/en/v0.20.0/060_forget.html#security-considerations-in-append-only-mode - Verified `forget` policy flags (`--keep-last`, `--keep-daily`, `--keep-weekly`, `--keep-monthly`, `--keep-yearly`, `--keep-within`, `--dry-run`, `--prune`), append-only `--time` bucket-eviction warning, `--keep-within` mitigation, and live ReadTheDocs anchor.
- https://github.com/restic/restic/blob/v0.20.0/cmd/restic/cmd_copy.go - Verified `openWithReadLock` (respecting `--no-lock`) and `openWithAppendLock` separation, `original` snapshot ID matching and `parent` clearing, all 9 `similarSnapshots` fields (`Time`, `Tree`, `Hostname`, `Username`, `UID`, `GID`, `Paths`, `Tags`, `Excludes`), `StreamTrees` traversal before `enqueue` / `LookupBlobSize`, and verbose output messages.
- https://raw.githubusercontent.com/restic/restic/v0.20.0/cmd/restic/lock.go - Verified `openWithReadLock` and `openWithAppendLock` non-exclusive lock behavior.
- https://raw.githubusercontent.com/restic/restic/v0.20.0/internal/global/secondary_repo.go and https://raw.githubusercontent.com/restic/restic/v0.20.0/internal/global/global.go - Verified `--from-repo`, `--from-password-file`, `--from-password-command`, `--retry-lock`, `--no-lock`, `--no-cache`, and `RESTIC_*` / `RESTIC_FROM_*` environment variables.
- https://raw.githubusercontent.com/restic/restic/v0.20.0/internal/repository/repack.go and https://raw.githubusercontent.com/restic/restic/v0.20.0/internal/repository/repository.go - Verified `CopyBlobs` and `packBlobIterator.Next()` decrypt and authenticate ciphertext (`b.key.Open`), decompress, and verify SHA-256 blob IDs before writing to destination.
- https://raw.githubusercontent.com/restic/restic/v0.20.0/cmd/restic/main.go and https://raw.githubusercontent.com/restic/restic/v0.20.0/internal/repository/key.go - Verified exit code `12` and `wrong password or no key found` error message.
- https://raw.githubusercontent.com/restic/restic/v0.20.0/cmd/restic/cmd_snapshots.go, `cmd_check.go`, `cmd_init.go`, `cmd_restore.go`, `cmd_cat.go`, `cmd_forget.go`, `internal/restic/config.go`, and `doc/design.rst` - Verified JSON output of `snapshots --json` (empty array `[]` when empty), `check` duplicate-pack hint message, `init --copy-chunker-params`, `restore --verify`, `cat config` JSON keys (`version`, `id`, `chunker_polynomial`), and Rabin Fingerprint CDC chunker polynomial design.
- https://oneuptime.com/docs/monitor/incoming-request-monitor (redirects to `/docs/en/monitor/incoming-request-monitor`, HTTP 200) - Verified heartbeat URL format (`https://oneuptime.com/heartbeat/YOUR_SECRET_KEY`), `POST` JSON payload support, Filter Type `Incoming Request`, Filter Condition `Not Recieved In Minutes` (exact UI spelling), **Auto Resolve Incident**, placing silence criteria above the default criteria, 30-second background check interval, and immediate `200` `{}` asynchronous queue response.
- https://rclone.org/commands/rclone_copy/ and https://rclone.org/commands/rclone_sync/ - Verified file-level sync vs copy behavior differences.

## Issues Found
- **Inaccurate tree-blob read order in `How restic copy works under the hood` (line 51 of `README.md`):** The original text stated *"Before reading a tree or data blob, Restic checks the destination index. Only missing blobs are read..."*. In Restic v0.20.0 (`cmd/restic/cmd_copy.go`, `copyTree`), `data.StreamTrees` first reads source tree blobs (or loads them from local cache) to walk the snapshot directory tree and enumerate referenced tree and data blob IDs, and then `enqueue` checks `dstRepo.LookupBlobSize(h)` before copying any tree or data blob via `CopyBlobs`. Updated line 51 to accurately state that Restic walks the source snapshot's trees to list referenced blobs, checks the destination index before copying any tree or data blob, and reads only missing blobs from source packs for re-encryption.

## Review Notes
- Verified all 11 Markdown links (external docs, GitHub source, OneUptime docs, and both sibling OneUptime blog posts exist and use canonical absolute URLs).
- Verified formatting compliance: zero em dashes (`—`), all 17 fenced code blocks have explicit language tags and are properly closed, valid heading hierarchy (`#` -> `##` -> `###`), no invalid `<S>`/`<B>`/`<I>`/`<U>` generics in code, and all 3 Mermaid diagrams use valid syntax with quoted labels.
- Passed all 7 bash code blocks through `bash -n` and `shellcheck -s bash` with zero syntax errors or warnings.
- Confirmed the post's front matter (`# Title`, `Author:`, `Tags:`, `Description:`) was left untouched.
