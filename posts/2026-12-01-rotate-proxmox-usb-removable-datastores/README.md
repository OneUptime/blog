# Rotate Proxmox USB Backups with Separate Removable Datastores

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Proxmox, Backup, Air-Gapped, Disaster Recovery

Description: Rotate USB backups in Proxmox Backup Server using distinct filesystem UUIDs, separate removable datastores, explicit sync jobs, verification, and safe unmounting.

Treat each rotating USB disk as its own Proxmox Backup Server datastore. Give it a stable filesystem identity, a separate datastore name, and a job that targets that name. When disk B replaces disk A, PBS should see B's datastore become available while A's remains offline.

This makes the rotation auditable: you can tell which physical disk received which recovery points without changing one datastore's backing directory between devices.

## Check the supported workflow

Removable datastores arrived in PBS 3.3. This walkthrough uses the current PBS 4.2 documentation and CLI, rather than treating every later option as available in 3.3. Check your installed packages and their matching documentation. [Proxmox release history](https://pbs.proxmox.com/wiki/Roadmap#Proxmox_Backup_Server_3.3).

Run on the PBS server as an administrator:

```bash
proxmox-backup-manager versions
proxmox-backup-manager datastore list
lsblk --output NAME,TYPE,SIZE,FSTYPE,UUID,MODEL,SERIAL,MOUNTPOINTS
```

The example assumes an existing local source datastore named `primary` and two dedicated, correctly formatted ext4 or XFS partitions. Replace `primary` if your source has another name. Disk partitioning and formatting are outside this procedure; do not use an initialization wizard on disks containing backups you need to retain.

## Record each disk's identity

PBS's `backing-device` field identifies the **filesystem partition UUID**. It is not the disk serial, partition UUID (`PARTUUID`), filesystem label, or a changing device name such as `/dev/sdb1`. The datastore's configured path is relative to that filesystem. [Datastore configuration fields](https://pbs.proxmox.com/docs/configuration-files.html#datastore-cfg).

Build an inventory before creating anything:

| Physical label | Filesystem UUID | PBS datastore | Directory on that filesystem |
| --- | --- | --- | --- |
| USB-A | Observed UUID for A | `usb-a` | `pbs-data` |
| USB-B | Observed UUID for B | `usb-b` | `pbs-data` |

Match the physical label, available serial information, and filesystem UUID. The directory name can be identical because it lives on different filesystems. The UUIDs and datastore names must remain distinct in this design. Do not duplicate UUIDs to make two disks impersonate one removable datastore.

```mermaid
flowchart LR
    P[Primary datastore] --> JA[Sync job primary-to-usb-a]
    P --> JB[Sync job primary-to-usb-b]
    JA --> A[Datastore usb-a]
    JB --> B[Datastore usb-b]
    A --> UA[Filesystem UUID A on disk A]
    B --> UB[Filesystem UUID B on disk B]
```

Each disk needs enough capacity for its own retained backup set. Also keep source snapshots long enough for a disk to return and receive them; a copy job cannot fetch a recovery point already removed from the source.

## Register the stores once

For new datastores, use a new, unused `pbs-data` directory on each prepared filesystem. Connect and identify A, replace the placeholder with its observed filesystem UUID, and create its datastore:

```bash
proxmox-backup-manager datastore create usb-a pbs-data \
  --backing-device 'REPLACE_WITH_DISK_A_FILESYSTEM_UUID'
```

After safely unmounting and disconnecting A as described below, connect and identify B. Register B with its own UUID:

```bash
proxmox-backup-manager datastore create usb-b pbs-data \
  --backing-device 'REPLACE_WITH_DISK_B_FILESYSTEM_UUID'
```

Review both configurations:

```bash
proxmox-backup-manager datastore show usb-a
proxmox-backup-manager datastore show usb-b
```

These are one-time registration operations, not commands to repeat at each rotation. If a disk already contains a PBS datastore, preserve its existing on-device path and use the documented **Reuse existing datastore** workflow instead. This also matters when attaching it to a replacement PBS server. [Removable datastore documentation](https://pbs.proxmox.com/docs/storage.html#removable-datastores).

For this one-datastore-per-device layout, PBS documents automatic mounting when the device is attached. If the expected store is not mounted, investigate its UUID and task logs before trying the explicit mount command:

```bash
proxmox-backup-manager datastore mount usb-a
```

Confirm that the mounted store corresponds to the intended disk. An entry in the configuration list alone does not establish that its media is present.

## Give each disk its own copy job

Create two local pull sync jobs. With `--remote` omitted, `--remote-store primary` selects the source datastore on this PBS instance; `--store` selects the destination. This local-source behavior is also visible in the [PBS pull implementation](https://git.proxmox.com/?p=proxmox-backup.git;a=blob;f=src/server/pull.rs;hb=HEAD).

```bash
proxmox-backup-manager sync-job create primary-to-usb-a \
  --remote-store primary --store usb-a --sync-direction pull \
  --remove-vanished false --run-on-mount false

proxmox-backup-manager sync-job create primary-to-usb-b \
  --remote-store primary --store usb-b --sync-direction pull \
  --remove-vanished false --run-on-mount false
```

The examples use manual execution without a calendar schedule. Leaving `remove-vanished` false avoids using source-side deletions to remove destination snapshots during sync. It does not prevent a separate prune job or an administrator from deleting them. Review retention independently for each disk.

The sync identity's access, namespace selection, and group filters determine what is copied. Review the expected scope before calling a disk complete. [PBS sync-job behavior and permissions](https://pbs.proxmox.com/docs/managing-remotes.html#sync-jobs).

## Complete one rotation before moving to the next

With A mounted and the other retained media disconnected, start A's copy:

```bash
proxmox-backup-manager sync-job run primary-to-usb-a
```

Inspect the completed task, copied groups, and expected snapshot timestamps. A successful job with no new data might be correct, but it is not proof that today's required backup exists.

Then verify A:

```bash
proxmox-backup-manager verify usb-a --ignore-verified false
```

Here, `--ignore-verified false` requests rechecking previously verified backups too. Budget for the readback time. Confirm the verification task succeeded and inspect failures before accepting the rotation. Periodic restores should separately test decryption keys and application recovery. [PBS verification guidance](https://pbs.proxmox.com/docs/maintenance.html#verification).

After the required work succeeds, request the supported unmount:

```bash
proxmox-backup-manager datastore unmount usb-a
```

PBS waits for active datastore operations before unmounting. Check the task's final result. If unmounting fails, inspect the logged reason and resolve it; do not pull the cable or clear maintenance state merely to bypass the failure. [Removable datastore unmounting](https://pbs.proxmox.com/docs/storage.html#removable-datastores).

```mermaid
flowchart LR
    C[Identify and mount disk] --> S[Sync its named datastore]
    S --> V[Verify required backups]
    V --> U[Successful PBS unmount]
    U --> D[Physically disconnect and store]
    D --> R[Record recovery points and custody]
```

Unmounting is not physical isolation. Disconnect the disk, record its location and newest accepted source recovery point, and retain another suitable copy throughout rotation. Repeat the same sequence with `usb-b` and `primary-to-usb-b` next time.

## Account for jobs while media is absent

PBS skips scheduled verification, pruning, and garbage collection when a removable datastore is unmounted; scheduled sync attempts fail visibly. Plan maintenance during actual connected windows rather than assuming an overnight schedule serviced an unplugged disk. [Disconnected datastore job behavior](https://pbs.proxmox.com/docs/storage.html#removable-datastores).

Optional `run-on-mount` automation starts relevant sync jobs on mounting. `unmount-on-done` applies to that mode and can detach the filesystem after syncing; it does not schedule the separate verification step above. Review that sequence before enabling either option. [Mount-triggered syncs](https://pbs.proxmox.com/docs/managing-remotes.html#sync-jobs).

Keep a receipt per physical disk: UUID, datastore, source recovery points, sync and verification results, successful unmount, and physical handoff. That record tells the next operator what survived the rotation and which copy is still due.
