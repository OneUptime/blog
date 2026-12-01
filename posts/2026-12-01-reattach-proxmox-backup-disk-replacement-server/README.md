# Reattach a Proxmox Backup Disk to a Replacement Server

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Proxmox, Backup, Air-Gapped, Disaster Recovery

Description: Recover access to an offline Proxmox datastore by identifying its filesystem and existing directory, registering it for reuse, and testing restores on a replacement server.

Losing the Proxmox Backup Server operating-system disk does not necessarily mean losing backups on a separate offline disk. The replacement server needs a configuration that points to the existing datastore, plus the credentials and keys required to recover its contents.

The important distinction is between registering existing backup storage and creating fresh storage. Formatting the disk, selecting the wrong directory, or treating a missing catalog view as an empty device can turn a recoverable incident into data loss.

## Prepare a controlled recovery server

This walkthrough targets a filesystem-backed removable datastore on ext4 or XFS using PBS 4.2 documentation. Removable datastore support began in PBS 3.3; check the installed version before applying current options. [Proxmox release history](https://pbs.proxmox.com/wiki/Roadmap#Proxmox_Backup_Server_3.3).

Start with a working replacement PBS installation and administrator access. Keep production backup clients, automatic syncs, pruning, and garbage collection away from the recovered store during initial inspection. Do not reconnect the same disk to a second active PBS instance.

Have the media inventory and any saved datastore configuration available. The useful fields are the filesystem UUID, original directory on that filesystem, media label, expected backup groups, and namespaces. Recover encryption keys separately; a new PBS administrator password cannot replace a lost backup encryption key.

```mermaid
flowchart LR
    D[Offline backup disk] --> I[Confirm filesystem and existing datastore path]
    I --> R[Register existing datastore on replacement PBS]
    R --> L[List expected snapshots]
    K[Recovered keys and access] --> T[Restore into isolated destination]
    L --> T
    T --> V[Validate recovered data]
```

## Identify the filesystem before mounting it

On the replacement PBS server:

```bash
proxmox-backup-manager versions
proxmox-backup-manager datastore list
lsblk --output NAME,TYPE,SIZE,FSTYPE,UUID,PARTUUID,MODEL,SERIAL,MOUNTPOINTS
findmnt --output SOURCE,TARGET,FSTYPE,OPTIONS
```

Match the disk's physical label and serial information to the inventory. Use the **filesystem UUID** from the partition containing the datastore, not `PARTUUID`, the disk serial, or a remembered `/dev/sdb1` name. PBS's `backing-device` option expects that filesystem UUID. [Datastore configuration](https://pbs.proxmox.com/docs/configuration-files.html#datastore-cfg).

Review existing mounts before proceeding. If a desktop automounter, an old `fstab` entry, another datastore, or an inspection session already owns the filesystem, finish that activity and release its mount through the responsible tool. Do not stack competing mount arrangements or force-unmount an active user of the disk. [lsblk inventory](https://man7.org/linux/man-pages/man8/lsblk.8.html), [findmnt mount reporting](https://man7.org/linux/man-pages/man8/findmnt.8.html).

This procedure assumes readable media and a healthy filesystem. Read errors or filesystem damage need a recovery plan before routine mounting; repeatedly attempting datastore creation is not a repair method.

## Find the existing datastore directory

Prefer the original recorded on-device path. If it is unknown, PBS documents this discovery helper; replace the placeholder with the identified filesystem UUID:

```bash
proxmox-backup-debug inspect device \
  /dev/disk/by-uuid/REPLACE_WITH_FILESYSTEM_UUID
```

The helper searches for possible datastore directories. It does **temporarily mount the filesystem**, and its current implementation does not request a read-only mount. It is not a forensic write-blocking tool. Use it only where ordinary recovery mounting is appropriate, and inspect errors or leftover mounts before continuing. [PBS discovery guidance](https://pbs.proxmox.com/docs/storage.html#removable-datastores), [inspection implementation](https://git.proxmox.com/?p=proxmox-backup.git;a=blob;f=src/bin/proxmox_backup_debug/inspect.rs;hb=HEAD).

Suppose the retained datastore lives in `pbs-data`. Keep these paths distinct:

| Value | Meaning |
| --- | --- |
| `/pbs-data` in the inspection result | Directory reported relative to the device's root |
| `pbs-data` in removable datastore configuration | Existing on-device path, without a leading slash |
| `/mnt/datastore/recovered-usb` on the replacement server | Host mount location managed by PBS for the new datastore name |

For that example, pass `pbs-data` when registering the store. Do not pass an old host path such as `/mnt/datastore/usb-a`. PBS rejects absolute paths when `backing-device` is set. Its mounting implementation exposes the selected directory at the datastore's managed host mount location. [Creation validation](https://git.proxmox.com/?p=proxmox-backup.git;a=blob;f=src/api2/config/datastore.rs;hb=HEAD), [mount implementation](https://git.proxmox.com/?p=proxmox-backup.git;a=blob;f=src/api2/admin/datastore.rs;hb=HEAD).

If the disk contains multiple stores, identify the correct directory from the inventory and expected contents. Finding `.chunks` is a discovery clue, not proof that every required snapshot is intact.

## Register the existing store explicitly

Use an unused datastore name on the replacement server. For the confirmed `pbs-data` directory:

```bash
proxmox-backup-manager datastore create recovered-usb pbs-data \
  --backing-device 'REPLACE_WITH_FILESYSTEM_UUID' \
  --reuse-datastore true \
  --maintenance-mode read-only
```

Despite the `create` subcommand name, `--reuse-datastore true` tells PBS to reuse the existing datastore directory. It does not mean “reuse this filesystem to create a new empty datastore.” The UI equivalent is **Reuse existing datastore**, with the same backing device and on-device path. [Datastore CLI options](https://pbs.proxmox.com/docs/proxmox-backup-manager/man1.html).

The read-only maintenance mode permits PBS reads while blocking new PBS write operations. It is an application control, not a read-only filesystem mount: registration and filesystem activity can still update metadata. [Maintenance-mode behavior](https://pbs.proxmox.com/docs/maintenance.html#maintenance-mode).

Wait for the registration task to finish successfully, then inspect:

```bash
proxmox-backup-manager datastore show recovered-usb
findmnt --mountpoint /mnt/datastore/recovered-usb \
  --output SOURCE,TARGET,FSTYPE,OPTIONS
```

Confirm the expected UUID, relative path, and backing filesystem. An error about missing chunks, permissions, or an invalid path is a reason to investigate the selected directory and media. Do not retry without the reuse flag, create replacement chunk directories, or apply recursive ownership changes blindly.

## Prove that the expected backups can be read

Re-establish access on the replacement server. Old users, API tokens, permissions, and client trust settings are not recreated merely by attaching the data disk. Verify the replacement server's certificate identity before accepting a new fingerprint in clients.

For an administrator checking the local server:

```bash
proxmox-backup-client snapshot list \
  --repository root@pam@localhost:recovered-usb
```

This lists the root namespace. For a known namespace, add `--ns` with its actual name. An empty root list does not prove the disk has no backups. Compare group names and source recovery timestamps against the media receipt. [Snapshot listing and namespace behavior](https://pbs.proxmox.com/docs/backup-client.html#restoring-data).

```mermaid
flowchart TD
    A[Expected snapshots visible?] -->|No| B[Check namespace, permissions, UUID and path]
    A -->|Yes| C[Restore a selected backup]
    C --> D{Contents and application checks pass?}
    D -->|No| E[Investigate keys, integrity and dependencies]
    D -->|Yes| F[Record a demonstrated recovery point]
```

For a file backup, first inspect its archive names:

```bash
proxmox-backup-client snapshot files 'REPLACE_WITH_SNAPSHOT_ID' \
  --repository root@pam@localhost:recovered-usb
```

Then restore a selected file archive to a new, isolated directory with sufficient space:

```bash
proxmox-backup-client restore 'REPLACE_WITH_SNAPSHOT_ID' \
  'REPLACE_WITH_ARCHIVE_NAME' /srv/recovery-test/new-directory \
  --repository root@pam@localhost:recovered-usb \
  --keyfile /secure/recovered-backup-key.json
```

Replace both identifiers with observed values. Add the same `--ns` to both commands when needed. Supply the matching key for encrypted or sign-only backups; sign-only data is unencrypted but still needs its key for authenticity checks. For an unsigned, unencrypted backup, omit `--keyfile` when no default key is configured. Preserve signature checks. [Client restore options](https://pbs.proxmox.com/docs/proxmox-backup-client/man1.html), [key recovery requirements](https://pbs.proxmox.com/docs/backup-client.html#encryption).

For VM or container backups, use the corresponding Proxmox VE restore workflow into isolated resources. Validate data and application behavior before enabling production writes. Keep automated jobs disabled until the recovery evidence and intended retention policy have been reviewed.
