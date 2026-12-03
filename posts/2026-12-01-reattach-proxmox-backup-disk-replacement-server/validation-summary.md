# Validation Summary: Reattach a Proxmox Backup Disk to a Replacement Server

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Proxmox Backup Server (PBS 3.3+ / 4.2 removable datastores)
- `proxmox-backup-manager` CLI
- `proxmox-backup-debug` CLI
- `proxmox-backup-client` CLI
- Linux storage inspection utilities (`lsblk`, `findmnt`)

## Sources Consulted
- https://pbs.proxmox.com/wiki/Roadmap#Proxmox_Backup_Server_3.3 - Verified removable datastore support was introduced in PBS 3.3 and PBS 4.2 is a current release line.
- https://pbs.proxmox.com/docs/storage.html#removable-datastores - Verified ext4/XFS recommendation, `/mnt/datastore/<name>` managed mount path, `proxmox-backup-debug inspect device` discovery guidance, and `--reuse-datastore true` / UI "Reuse existing datastore" reuse workflow (PBS 4.2.15 documentation).
- https://pbs.proxmox.com/docs/configuration-files.html#datastore-cfg - Verified `backing-device` expects the partition filesystem UUID, relative `path` for removable datastores, and `maintenance-mode` syntax.
- https://pbs.proxmox.com/docs/proxmox-backup-manager/man1.html - Verified `versions`, `datastore list`, `datastore create <name> <path> --backing-device --reuse-datastore --maintenance-mode`, and `datastore show <name>` CLI signatures.
- https://pbs.proxmox.com/docs/maintenance.html#maintenance-mode - Verified `read-only` maintenance mode permits reads and blocks new PBS write operations at the application layer.
- https://pbs.proxmox.com/docs/backup-client.html#restoring-data - Verified `snapshot list`, root namespace default with `--ns`, `restore` workflow, and mandatory signature verification when an encryption key is configured.
- https://pbs.proxmox.com/docs/backup-client.html#encryption - Verified client-side encryption, default key path (`~/.config/proxmox-backup/encryption-key.json`), and key recovery requirements.
- https://pbs.proxmox.com/docs/proxmox-backup-client/man1.html - Verified `snapshot list`, `snapshot files`, and `restore` positional arguments and `--repository`, `--ns`, `--keyfile`, and `--allow-existing-dirs` options.
- https://git.proxmox.com/?p=proxmox-backup.git;a=blob;f=src/bin/proxmox_backup_debug/inspect.rs;hb=HEAD - Verified `inspect device` mounts the target device without `-o ro`, searches for `.chunks` directories, reports paths with a leading `/` relative to the device root, and can leave temporary mounts if an error occurs before `umount`.
- https://git.proxmox.com/?p=proxmox-backup.git;a=blob;f=src/api2/config/datastore.rs;hb=HEAD - Verified `create_datastore` rejects paths starting with `/` when `backing-device` is set, reuses an existing chunk store when `--reuse-datastore true` is passed, and performs `check_fs_atime_updates` metadata checks during creation.
- https://git.proxmox.com/?p=proxmox-backup.git;a=blob;f=src/api2/admin/datastore.rs;hb=HEAD - Verified `do_mount_device` and `setup_mounted_device` mount via `UUID=<uuid>` (`src/tools/disks/mod.rs`) and bind-mount the on-device directory to `/mnt/datastore/<name>`.
- https://git.proxmox.com/?p=proxmox.git;a=blob;f=pbs-api-types/src/maintenance.rs;hb=HEAD and `pbs-api-types/src/datastore.rs` - Verified `MaintenanceMode` uses `default_key: "type"` (validating `--maintenance-mode read-only`), `DATASTORE_MOUNT_DIR` is `/mnt/datastore`, and `backing-device` uses UUID format.
- https://git.proxmox.com/?p=proxmox-backup.git;a=blob;f=www/window/DataStoreEdit.js;hb=HEAD - Verified the web UI checkbox label is "Reuse existing datastore".
- https://git.proxmox.com/?p=proxmox-backup.git;a=blob;f=pbs-datastore/src/manifest.rs;hb=HEAD and `pbs-client/src/pxar/extract.rs` - Verified key fingerprint and manifest signature checks for encrypted, sign-only, and unsigned backups, and target directory creation on `.pxar` restore.
- https://man7.org/linux/man-pages/man8/lsblk.8.html and https://man7.org/linux/man-pages/man8/findmnt.8.html - Verified `lsblk --output NAME,TYPE,SIZE,FSTYPE,UUID,PARTUUID,MODEL,SERIAL,MOUNTPOINTS` and `findmnt --mountpoint ... --output SOURCE,TARGET,FSTYPE,OPTIONS`.

## Issues Found
No technical issues found.

## Review Notes
- Every CLI command, flag, positional argument, repository URL syntax (`root@pam@localhost:<store>`), and behavioral claim in the post matches PBS 4.2 official documentation and the upstream Rust/ExtJS source code.
- Subtle implementation behaviors called out in the post - `proxmox-backup-debug inspect device` mounting read-write and potentially leaving mounts on error, `datastore create` rejecting leading slashes with `--backing-device`, `--maintenance-mode read-only` being an application-layer control rather than a read-only mount, and manifest signature verification behavior for sign-only and unsigned backups - were all verified directly against PBS source code.
- All 14 links (including fragment anchors) returned HTTP 200 and resolved to valid destinations/headings; no relative internal blog links, em dashes, untagged/unclosed code fences, invalid headings, or invalid Mermaid diagrams were found.
