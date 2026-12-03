# Validation Summary: Rotate Proxmox USB Backups with Separate Removable Datastores

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Proxmox Backup Server (PBS 3.3 through 4.2)
- PBS Removable Datastores (`proxmox-backup-manager datastore`, `datastore.cfg`)
- PBS Local Pull Sync Jobs (`proxmox-backup-manager sync-job`, `sync.cfg`, `run-on-mount`, `unmount-on-done`)
- PBS Backup Verification (`proxmox-backup-manager verify`)
- Linux Block Device Inspection (`lsblk` / `/dev/disk/by-uuid`)

## Sources Consulted
- https://pbs.proxmox.com/wiki/Roadmap#Proxmox_Backup_Server_3.3 - Verified PBS release history: removable datastores arrived in PBS 3.3 (Nov 2024), `run-on-mount` in PBS 4.0, `unmount-on-done` in PBS 4.1, and PBS 4.2 (Apr 2026; docs 4.2.15-1) is the current release.
- https://pbs.proxmox.com/docs/configuration-files.html#datastore-cfg - Verified `backing-device` ("The UUID of the filesystem partition for removable datastores") and `path` (relative on-device path for removable datastores).
- https://pbs.proxmox.com/docs/configuration-files.html#sync-cfg - Verified `sync.cfg` properties including `remote-store`, `store`, `remote` (optional), `sync-direction`, `remove-vanished`, `run-on-mount`, and `unmount-on-done`.
- https://pbs.proxmox.com/docs/storage.html#removable-datastores - Verified ext4/XFS recommendation, auto-mount behavior for single-datastore devices, "Reuse existing datastore" workflow, unmount waiting for active tasks and leaving maintenance mode `unmounting` on failure, and disconnected scheduled job behavior (verify/prune/GC skipped; sync fails visibly).
- https://pbs.proxmox.com/docs/managing-remotes.html#sync-jobs - Verified sync-job permissions, scope controls (namespaces, group filters, owner), `run-on-mount`, and `unmount-on-done` behavior.
- https://pbs.proxmox.com/docs/maintenance.html#verification - Verified `proxmox-backup-manager verify <datastore> --ignore-verified false` syntax and re-verification semantics.
- https://pbs.proxmox.com/docs/command-syntax.html#proxmox-backup-manager - Verified exact CLI signatures and flags for `versions`, `datastore list|create|show|mount|unmount`, `sync-job create|run`, and `verify`.
- https://git.proxmox.com/?p=proxmox-backup.git;a=blob;f=src/server/pull.rs;hb=HEAD - Verified that omitting `--remote` in a pull sync job constructs a `LocalSource` from `remote_store` into `store`.
- https://git.proxmox.com/?p=proxmox-backup.git;a=blob;f=src/api2/config/datastore.rs;hb=HEAD - Verified that `datastore create` with `--backing-device` requires a relative `path` (no leading `/`), mounts the backing device, creates the chunk store, and leaves it mounted upon success.
- https://git.proxmox.com/?p=proxmox-backup.git;a=blob;f=src/api2/config/sync.rs;hb=HEAD - Verified `create_sync_job` validation and local pull sync permission checks without requiring target removable datastores to be mounted at creation time.
- https://git.proxmox.com/?p=proxmox-backup.git;a=blob;f=src/api2/admin/datastore.rs;hb=HEAD - Verified `mount` (`run-on-mount` / `unmount-on-done` dispatch without scheduling verification) and `do_unmount` (`MaintenanceType::Unmount` handling).
- https://git.proxmox.com/?p=proxmox-backup.git;a=blob;f=pbs-datastore/src/datastore.rs;hb=HEAD - Verified that `backing-device` resolves against `/dev/disk/by-uuid/<uuid>` (filesystem UUID).

## Issues Found
No technical issues found.

## Review Notes
- Every `proxmox-backup-manager` subcommand, positional argument, and option (`versions`, `datastore list/create/show/mount/unmount`, `sync-job create/run`, `verify --ignore-verified false`) matches the PBS 4.2 CLI reference and Rust source implementation.
- The post accurately frames PBS 3.3 as the introduction of removable datastores while targeting the current PBS 4.2 CLI/docs (where `run-on-mount` and `unmount-on-done` from PBS 4.0/4.1 exist).
- `lsblk --output NAME,TYPE,SIZE,FSTYPE,UUID,MODEL,SERIAL,MOUNTPOINTS` uses valid util-linux columns supported on Debian Bookworm (PBS 3.x) and Trixie (PBS 4.x).
- All 10 links in the post returned HTTP 200 and every URL fragment anchor (`#Proxmox_Backup_Server_3.3`, `#datastore-cfg`, `#removable-datastores`, `#sync-jobs`, `#verification`) matched an existing element ID on the target page.
- Formatting checks passed with zero em dashes, language tags on all fenced code blocks (`bash`, `mermaid`), valid heading hierarchy (`H1` followed by `H2`), closed code fences, and valid Mermaid `flowchart LR` diagrams.
