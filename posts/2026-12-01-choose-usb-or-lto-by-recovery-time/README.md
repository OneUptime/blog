# Choose USB Disks or LTO Tape by Tested Recovery Time

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Backup, Air-Gapped, Disaster Recovery, Backup Testing

Description: Compare offline USB and LTO backups using retrieval, compatible hardware, catalog recovery, data restoration, and application verification time.

A tape drive can read data quickly and still leave your application unavailable for hours. The cartridges might be off-site, the replacement server might lack a compatible reader, or the backup software might need to rebuild a disk repository before application recovery can begin.

Choose the medium against a complete recovery exercise. Measure when the required service becomes usable, then decide whether the result meets your deadline with enough margin for realistic delays.

## Define the recovery you need to complete

The recovery time objective, or RTO, is the acceptable interval between service interruption and service restoration. It is a requirement to meet, not a speed quoted by a storage vendor. [AWS recovery-objective guidance](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_planning_for_recovery_objective_defined_recovery.html) also distinguishes RTO from the recovery point objective, which concerns acceptable data loss.

Write down the service, recovery point, minimum required dataset, dependencies, and acceptance test. Restoring one database and starting a critical API is a different exercise from reconstructing every VM in a cluster. Measure both if both have deadlines.

Specify the failure scenario too. Can you use the original backup server, or did the incident destroy it? Are the media, reader, credentials, and recovery environment available outside the failed site? Starting a stopwatch after someone retrieves all those items measures only part of recovery.

```mermaid
flowchart LR
    I[Service interrupted] --> D[Decide and authorize recovery]
    D --> M[Retrieve complete media set]
    D --> H[Prepare reader, software and keys]
    M --> R[Restore required data]
    H --> R
    R --> V[Verify application behavior]
    V --> S[Required service available]
```

Record each phase and the total elapsed interval. Preparation and retrieval may overlap; adding their durations would double-count that overlap. The dependency path that finishes last determines when restoration can start.

## Compare the recovery paths, not the connectors

For USB disks, test the exact disk, enclosure, cable, filesystem, encryption method, and backup application you plan to use. A familiar connector does not guarantee that a replacement operating system can read the filesystem or unlock the repository. Include external power supplies and adapters in the recovery kit.

USB interface bandwidth is not sustained restore speed. [Seagate's performance guidance](https://www.seagate.com/support/kb/how-fast-should-an-external-drive-be-172213en/) distinguishes interface limits from real transfers and identifies the source, destination, bus, and system configuration as constraints. Use an actual repository restore to measure the relevant path, including destination writes and file creation.

For tape, confirm the exact cartridge and drive combination. The [LTO Program's compatibility guidance](https://www.lto.org/faqs-about-lto/) says LTO-9 drives read LTO-8 and LTO-9 media, while LTO-10 drives read LTO-10 media only. A newer replacement drive therefore does not automatically solve recovery of older cartridges. Verify the drive interface, host adapter, drivers, backup format, and keys as well as the media generation.

Some recovery paths have an extra storage stage. Proxmox Backup Server restores tape contents into a disk datastore before clients use those backups for application recovery. A USB disk holding a usable repository may avoid that stage if the backup product supports opening it directly. This is software-specific; do not assume every tape product requires the same workflow. [Proxmox tape recovery documentation](https://pbs.proxmox.com/docs/tape-backup.html#restore-from-tape).

```mermaid
flowchart LR
    U[Offline USB repository] --> B[Compatible host and backup software]
    B --> A[Restore application data]
    T[Offline tape set] --> P[Compatible tape drive and PBS]
    P --> C[Restore disk datastore]
    C --> A
    A --> V[Validate required service]
```

For Proxmox, deduplicated chunks can be distributed across a media set, so even one VM may require several cartridges. Include catalog recovery in a lost-server drill. Catalogs help locate selected data; a complete media-set restore can proceed without an existing catalog and recreate it. Single-snapshot recovery can also traverse tape more than once. Test the requested recovery scope rather than estimating from that VM's logical size alone. [Proxmox media sets and restore behavior](https://pbs.proxmox.com/docs/tape-backup.html#media-pools).

Provision the staging and final destination capacity required by your product. If both occupy the same storage pool, account for their simultaneous use. A recovery that stops for more disk space has missed its estimate regardless of reader performance.

## Build a timing model with explicit assumptions

Here is an illustrative comparison, not a benchmark. Assume a nearby USB repository and off-site tapes, an available compatible reader, and a 2 TiB transfer in each listed media-reading phase. All phases below run serially. The tape workflow stages a repository and then performs a separate application restore.

For these calculations, 1 TiB equals 1,048,576 MiB:

```text
USB restore phase = (2 × 1,048,576 MiB) / 160 MiB/s / 3,600 = 3.64 h
Tape staging phase = (2 × 1,048,576 MiB) / 300 MiB/s / 3,600 = 1.94 h
```

The assumed USB rate covers restoring from the repository into the destination. The assumed tape rate covers only tape-to-datastore staging. Neither number is a claimed device capability. In a real test, use the bytes and effective rate for that specific phase; compressed repository bytes and expanded application bytes may differ.

| Serial phase | Nearby USB example | Off-site tape example |
| --- | ---: | ---: |
| Decision, retrieval, and setup | 0.50 h | 2.50 h |
| USB application restore or tape staging | 3.64 h | 1.94 h |
| Application restore from staged repository | Included above | 1.00 h |
| Verification and controlled service return | 0.75 h | 0.75 h |
| Total elapsed time | 4.89 h | 6.19 h |

Against a hypothetical six-hour deadline, only the USB scenario fits. The faster tape-reading phase does not compensate for the other phases. Different retrieval arrangements, datasets, or hardware could reverse the result. If stages overlap in your implementation, measure the actual timeline instead of summing this serial model.

## Rehearse the parts that fail during an incident

Use an isolated recovery environment and a fresh destination. Keep production writers away from it until the restore has passed its acceptance checks. Do not format or initialize retained backup media to prepare a test.

Run a targeted recovery and a representative full recovery for each candidate. Include an older retained generation, and repeat with the original backup server unavailable. Time access to catalogs, decryption keys, compatible software, and any required licensing or authentication service. A test that silently uses production credentials or cached catalogs has not exercised their recovery.

Record the media identifiers, source recovery point, logical dataset size, bytes read per stage, software versions, destination capacity, cache conditions, elapsed phases, and final acceptance result. Keep failed attempts and operator delays in the evidence. Checksums help establish content integrity; application startup, permissions, and representative transactions establish whether users can work.

Repeat after changes to hardware, backup layout, encryption, or recovery software. A single successful best-case run is weak evidence for a deadline. Use several realistic drills and retain operating margin for the delays you observe.

## Make the choice from the results

Choose USB disks when the tested repository access and recovery workflow meets the required deadline and your team can reliably rotate and store the necessary copies. Choose LTO when its tested retrieval, reader availability, media-set handling, and restoration workflow meets that deadline at the retention scale you need.

A mixed design can assign a smaller recovery set to disks and longer retention to tape. Test each promised outcome separately, including loss of the disk copy. For either medium, physical disconnection and verified recovery remain separate requirements: a fast restore test does not prove that the stored backup stays isolated between uses.
