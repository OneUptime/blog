# Verify That Offline Backups Are Physically Disconnected

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Backup, Air-Gapped, Disaster Recovery, Security

Description: Verify physical backup separation by tracing storage and network paths, confirming safe media removal, and recording evidence that expires on reconnection.

Your backup dashboard says “offline.” That might mean the disk is unmounted, a job is disabled, or a tape is excluded from scheduling. None of those states proves that production systems have lost their physical path to the backup.

Verify a specific copy at a specific time. Identify the media, trace every connection that could expose it, safely remove those connections, and record what an operator actually observed. Keep recovery validation separate: disconnected media can still hold incomplete or unusable data.

## Define the claim before gathering evidence

Start with a statement such as: “Media set WEEKLY-B, containing recovery point RP-184, was removed from all production-connected equipment at 10:20 UTC and placed in storage location VAULT-2.” The identifiers and time are illustrative.

That statement identifies a physical object and an observation. “Our backups are air-gapped” leaves too much unspecified. The [NIST-hosted air-gap definition](https://csrc.nist.gov/glossary/term/air_gap) describes physically separated systems with any transfer across the interface performed manually under human control.

Define the boundary explicitly: production, its management systems, and any other connected systems included in the assessment. A backup appliance can retain an internal LAN that is physically separate from that boundary. Verify the absence of direct and indirect digital paths across it; internal cables do not all need removal.

For a multi-disk or multi-tape backup, inventory every required member. Removing one cartridge does not establish that the complete recovery set is in offline custody. Record the catalog or backup identifier that links the physical media to the selected recovery point.

## Trace indirect paths, not just the obvious cable

A USB disk has no Ethernet socket, but a production-connected backup host can provide a path to it. A storage appliance may have separate data and management connections. Map the equipment between production and the copy:

```mermaid
flowchart LR
    P[Production network] --> H[Backup host]
    M[Management network] --> H
    H -->|USB or storage cable| D[External backup disk]
    H -->|Storage connection| L[Tape library]
    L -->|Robot can load media| T[Cartridge in ordinary slot]
```

Walk the physical installation with the inventory. Include spare network ports, bonded interfaces, Fibre Channel or SAS paths, USB docks, and attached machines that can access the storage. For appliances, account for Wi-Fi, cellular connectivity, and remote-management interfaces where supported.

A VLAN, blocked firewall rule, administratively disabled switch port, or disconnected network share can provide useful logical isolation. Those observations alone do not show physical separation. Likewise, inspecting one unplugged cable is insufficient when a second connection remains.

| Observation | What it establishes | What it does not establish |
| --- | --- | --- |
| Backup job disabled | That job will not run under its current configuration | The repository cannot be accessed another way |
| Filesystem unmounted | That mount is absent | The underlying device is physically removed |
| Ping or connection fails | That particular probe did not succeed | The device has no other reachable interface |
| NAS shut down | Ordinary services stop after shutdown | Its data and management connections are absent |
| Tape marked offline | The software treats it as unavailable for some operations | The cartridge has left the library |
| Identified media physically removed and stored | The inspected media is no longer attached to that equipment | Its contents are complete, clean, or restorable |

## Finish the transfer before removing media

Use the backup product's supported completion and removal procedure. Confirm that backup, verification, retention, and other operations using the media have finished. A completed copy job does not necessarily mean every background writer has stopped.

For removable disks, identify the correct device, request safe removal through the operating system or appliance, wait for completion, and then disconnect it physically. [Microsoft's Windows guidance](https://support.microsoft.com/en-us/windows/hardware/safely-remove-hardware-in-windows) explicitly separates the safe-removal notification from the subsequent physical removal.

If removal is blocked, resolve the outstanding operation through the product's documented process. Do not force-unmount or pull power merely to obtain an “offline” status. This procedure should preserve the recovery copy while closing its access paths.

## Verify the physical state for the media type

**External disk:** Match its physical asset label and available serial information to the inventory. Trace the data cable through any dock or hub, then verify that the disk is detached from every production-connected host. A disk still plugged into a disconnected laptop can be exposed again when that laptop reconnects. Store the disk in the designated protected location and record its handoff.

**Tape:** Follow the library's export procedure, retrieve the cartridges, and match their labels to the required set. The [Proxmox tape documentation](https://pbs.proxmox.com/docs/tape-backup.html#configuration) explains that even ordinary slots can be configured as export slots and treated as offline by software. It also distinguishes unloading a tape into a library slot from exporting media for an operator to move to a vault. Media that a connected library's robot can still load remains physically accessible through that library. Physical pickup is an additional step; an export status alone is insufficient evidence.

**Backup appliance:** Inspect all data and management interfaces against the physical diagram. A powered appliance on a genuinely separate network can be disconnected from production; a powered-off appliance with production cables attached still has those physical connections. If wireless connectivity exists, account for it explicitly using the hardware's documented capabilities. A disabled Wi-Fi setting is configuration evidence, not physical removal of a path. An unverified radio or management path leaves the claim unresolved.

## Use software inventory as corroboration

On a Linux backup host with util-linux installed, these read-only commands help compare attached block devices with mounted filesystems:

```bash
lsblk --output NAME,TYPE,TRAN,MODEL,SERIAL,MOUNTPOINTS
findmnt --output SOURCE,TARGET,FSTYPE
```

The [lsblk manual](https://man7.org/linux/man-pages/man8/lsblk.8.html) describes block-device inventory and mountpoint reporting. [findmnt](https://man7.org/linux/man-pages/man8/findmnt.8.html) reports filesystems, rather than proving device removal. An empty mountpoint field therefore does not mean an attached disk is offline.

Compare inventory before and after removal on the relevant host. Match multiple identifiers when possible: an enclosure may expose incomplete or ambiguous serial information. Missing software inventory is supporting evidence only; drivers, permissions, device failures, and an untrusted host can make that view incomplete.

For network appliances, correlate the physical inspection with interface and switch-port records. Connection checks from relevant networks can reveal a missed path. Failed checks cannot replace the inspection. Do not reconnect the backup to production merely to demonstrate that a probe would work.

## Record evidence that expires on reconnection

Keep a concise receipt outside the detached media so another operator can locate it without connecting it. For example:

```text
Recovery point: RP-184
Media members: DISK-B-01
Safe removal completed: 2026-12-01T10:18:00Z
Physical removal observed: 2026-12-01T10:20:00Z
Storage location: VAULT-2
Observed by: assigned operator
Outstanding paths or exceptions: none identified in recorded inspection
Reconnection status: not connected since the recorded handoff
```

These are example fields, not evidence from a performed inspection. Protect the receipt and associated inventory; do not include passwords or decryption keys in it.

```mermaid
flowchart LR
    C[Connected for approved work] --> Q[Jobs finished and safe removal complete]
    Q --> P[Physical removal verified]
    P --> V[Stored with custody record]
    V -->|Authorized restore or next rotation| C
```

Any reconnection starts a new connected period and requires a new removal check afterward. If custody is uncertain, report the state as unknown until inspected again. Keep another retained generation disconnected while rotating media when your recovery design requires a surviving offline copy.

The joint [CISA/FBI StopRansomware guide](https://www.ic3.gov/CSA/2023/231019.pdf) recommends offline encrypted backups and regular recovery testing. Exercise restores on a clean, isolated recovery system, including access to catalogs, keys, and required software. Physical separation addresses an access path; the restore exercise establishes whether the retained data can bring the application back.
