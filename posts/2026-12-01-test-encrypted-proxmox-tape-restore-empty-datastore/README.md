# Test an Encrypted Proxmox Tape Restore in an Empty Datastore

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Proxmox, Backup, Air-Gapped, Backup Testing, Encrypted Backups

Description: Test Proxmox tape recovery with recovered encryption keys, explicit datastore mapping, a fresh destination, and a verified restore of usable files.

A successful tape backup does not prove that someone can recover it after losing the original server. The drill needs to exercise the tapes, keys, catalog, destination storage, and final application restore.

An empty destination matters. Proxmox's selected-snapshot restore can skip chunks already present in the destination datastore. Reusing your production datastore can therefore hide a dependency on existing disk data. The [restore implementation](https://git.proxmox.com/?p=proxmox-backup.git;a=blob;f=src/api2/tape/restore.rs;hb=HEAD) explicitly checks for existing chunks before scheduling tape reads.

## Define what the drill will prove

This walkthrough follows PBS 4.2 documentation. Use a separate recovery PBS installation, administrator access, a configured compatible tape drive, and a completed media set. Keep production backup jobs and other tape writers away from the recovery drive. Do not format, relabel, or erase retained tapes.

Select a known client-encrypted file backup in the root namespace for the first exercise. Record its expected contents and a trusted checksum or application acceptance test. A single-snapshot success proves recovery of that selection; it does not validate every backup on the media set.

There are separate credentials to recover:

| Requirement | What it enables | What it does not replace |
| --- | --- | --- |
| PBS account or API token | Authorization to access the recovery server | Either encryption key |
| Tape encryption key and its recovery password | Reading hardware-encrypted tape contents | The client backup key |
| Client backup key and any key-file password | Decrypting client-encrypted archives and authenticating their manifests | PBS login credentials |

PBS tape encryption and client encryption can both apply to the same backup. Restoring the tape encryption key does not remove the client encryption layer. PBS stores a password-protected copy of the tape key on each encrypted medium. [Tape hardware encryption](https://pbs.proxmox.com/docs/tape-backup.html#media-pools).

```mermaid
flowchart LR
    T[Encrypted tape set] --> H[Tape hardware decryption]
    TK[Recovered tape key] --> H
    H --> D[Fresh disk datastore]
    D --> R[Client archive restore]
    CK[Recovered client key] --> R
    R --> F[Usable recovered files]
    F --> V[Content and application checks]
```

## Create a destination that cannot borrow existing chunks

Prepare a dedicated recovery filesystem mounted at `/mnt/tape-recovery`. These commands inspect it; they do not prepare or format a disk:

```bash
proxmox-backup-manager versions
proxmox-backup-manager datastore list
findmnt --mountpoint /mnt/tape-recovery \
  --output SOURCE,TARGET,FSTYPE,OPTIONS
df -h /mnt/tape-recovery
```

Confirm that the mount is the intended recovery filesystem. If it is missing, stop: an ordinary directory under `/mnt` could otherwise send the restore onto the operating-system disk.

Budget space for the selected backup's required chunks, indexes, temporary restore data, and filesystem headroom. Budget the extracted files or VM disks separately; both stages may occupy storage simultaneously. Use measured requirements rather than tape capacity or advertised compression ratios.

Choose an unused datastore name and a directory that does not exist. After those checks:

```bash
test ! -e /mnt/tape-recovery/tape-drill-20261201 &&
  proxmox-backup-manager datastore create tape-drill \
    /mnt/tape-recovery/tape-drill-20261201
```

If the path already exists, choose another unused path; do not empty it. Wait for successful datastore creation. This creates fresh datastore contents at an absolute path on the mounted filesystem. [Datastore CLI](https://pbs.proxmox.com/docs/proxmox-backup-manager/man1.html).

## Recover the tape key independently

Use the recovery server's configured drive name in place of `recovery-drive`. Insert a known encrypted tape from the chosen set into that drive. For a changer, load the selected cartridge through its configured controls first.

```bash
proxmox-tape drive list
proxmox-tape key list
proxmox-tape key restore --drive recovery-drive
proxmox-tape key list
```

Enter the tape key's recovery password at the interactive prompt. Compare the restored key fingerprint with your inventory. This command reads the key configuration from the loaded medium and decrypts it using that password. [Key recovery implementation](https://git.proxmox.com/?p=proxmox-backup.git;a=blob;f=src/api2/tape/drive.rs;hb=HEAD).

Run this on a recovery server where the required key was initially absent. Success on a server already holding the key does not demonstrate that your independent recovery materials work. Do not delete production keys to simulate failure. Keep passwords and key material out of drill logs.

## Locate the snapshot and map its source store

Have every cartridge in the selected media set available. Deduplication can make a snapshot depend on chunks stored on other tapes in that set.

For a standalone drive, catalog each tape in turn, exchanging cartridges only after each operation finishes:

```bash
proxmox-tape catalog --drive recovery-drive
```

For a changer, use its **Inventory** action with **Restore Catalog** selected. Selected-snapshot recovery needs catalog information. A whole-media-set restore can rebuild a missing catalog, but that is a different, larger drill. [Tape restore and catalog procedures](https://pbs.proxmox.com/docs/tape-backup.html#restore-from-tape).

Inspect the catalog:

```bash
proxmox-tape media content --output-format json-pretty
```

Record the `media-set-uuid`, original `store`, and `snapshot`. The media-set UUID is different from a cartridge UUID or barcode. The following example uses `primary` as the original store; replace it and both placeholders with your catalog values:

```bash
proxmox-tape restore 'REPLACE_WITH_MEDIA_SET_UUID' \
  'primary=tape-drill' \
  'primary:REPLACE_WITH_ROOT_NAMESPACE_SNAPSHOT_ID' \
  --drive recovery-drive
```

The mapping is **source=destination**. The snapshot argument keeps the original source-store prefix. An explicit mapping without a default destination maps only that source; a bare destination name would act as the default for other source stores too. [Tape restore CLI syntax](https://pbs.proxmox.com/docs/proxmox-tape/man1.html).

For a namespaced backup, preserve its catalog namespace path and use the documented namespace mapping options deliberately. Do not silently remove the namespace to fit this root-namespace example.

Wait for the restore task to finish. Save its task identifier and log, check for skipped snapshots or errors, and confirm that the selected snapshot actually appears in `tape-drill`.

## Restore usable data and check it

From the recovery PBS host, using an authenticated local administrator session:

```bash
proxmox-backup-client snapshot list \
  --repository root@pam@localhost:tape-drill
proxmox-backup-manager verify tape-drill --ignore-verified false
```

Wait for verification to finish and inspect its result. PBS verification checks stored data, but without the client encryption key it cannot validate encrypted chunks against their plaintext checksum; it checks their CRC-32 instead. [Encrypted-chunk verification limits](https://pbs.proxmox.com/docs/technical-overview.html#verification-of-encrypted-chunks).

List the selected snapshot's archives, then restore a file archive into a new destination on suitably sized recovery storage:

```bash
proxmox-backup-client snapshot files 'REPLACE_WITH_SNAPSHOT_ID' \
  --repository root@pam@localhost:tape-drill

proxmox-backup-client restore 'REPLACE_WITH_SNAPSHOT_ID' \
  'REPLACE_WITH_ARCHIVE_NAME' /srv/recovery-test/new-directory \
  --repository root@pam@localhost:tape-drill \
  --keyfile /secure/recovered-client-key.json
```

Use the independently recovered **client** key, not the tape key. Verify the server certificate identity when establishing client trust. For namespaced backups, supply the correct `--ns` to listing and restore commands. [Client command reference](https://pbs.proxmox.com/docs/proxmox-backup-client/man1.html).

A configured client key also requires a valid manifest signature. Investigate signature failures rather than bypassing that protection. [Client restore authentication](https://pbs.proxmox.com/docs/backup-client.html#restoring-data).

```mermaid
flowchart TD
    A[Tape restore task completed] --> B{Expected snapshot present?}
    B -->|No| X[Investigate mapping and task log]
    B -->|Yes| C[Run datastore verification]
    C --> D[Restore archive using recovered client key]
    D --> E[Compare trusted content and test application]
    E --> F[Record recovery evidence and elapsed time]
```

Check content, permissions, and application behavior against the recorded expectations. For VM or container backups, perform the corresponding Proxmox VE restore into isolated test resources and validate the guest workload.

Retain media identifiers, key fingerprints, selected recovery point, task results, restored dataset, acceptance results, and elapsed time. A completed drill should demonstrate that usable data came from the retained tapes and independently recovered keys into a destination that started empty.
