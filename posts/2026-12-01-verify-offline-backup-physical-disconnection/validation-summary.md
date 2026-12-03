# Validation Summary: Verify That Offline Backups Are Physically Disconnected

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Linux `util-linux` (`lsblk`, `findmnt`)
- Proxmox Backup Server (tape library changers, export slots, and tape backup jobs)
- Windows Safely Remove Hardware and Eject Media workflow
- Physical storage and network isolation (USB, SAS/Fibre Channel, tape libraries, backup appliances)
- Air-gapped backup and ransomware recovery standards (NIST CSRC Glossary / CNSSI 4009-2022, CISA/FBI/NSA/MS-ISAC `#StopRansomware Guide`)

## Sources Consulted
- https://csrc.nist.gov/glossary/term/air_gap - Verified HTTP 200 and exact NIST CSRC Glossary definition (sourced from CNSSI 4009-2022 / IETF RFC 4949 Ver 2) describing two systems that are not connected physically with data transferred across the interface only manually under human control.
- https://support.microsoft.com/en-us/windows/hardware/safely-remove-hardware-in-windows - Verified HTTP 200 and Microsoft Support guidance confirming that Windows separates selecting Eject and receiving the "Safe To Remove Hardware" notification (and device removal from the menu/Settings list) from the subsequent physical disconnection.
- https://pbs.proxmox.com/docs/tape-backup.html#configuration - Verified HTTP 200, `#configuration` anchor, and both subsections (`#tape-changers` documenting `--export-slots` to treat ordinary slots as `'offline'` export slots, and `#tape-backup-jobs` distinguishing `--eject-media` unloading into a free library slot from `--export-media-set` moving tapes into export slots for an operator to move to a vault).
- https://man7.org/linux/man-pages/man8/lsblk.8.html - Verified HTTP 200 and `lsblk(8)` behavior: reads sysfs and udev db, recommends `--output` for stable column selection, and provides `MOUNTPOINTS` (plural) to display all mount points associated with a block device.
- https://man7.org/linux/man-pages/man8/findmnt.8.html - Verified HTTP 200 and `findmnt(8)` behavior: lists mounted filesystems from `/etc/fstab`, `/etc/mtab`, or `/proc/self/mountinfo` (supporting `--output`) rather than proving physical block-device removal.
- https://raw.githubusercontent.com/util-linux/util-linux/master/lsblk-cmd/lsblk.c - Verified exact `lsblk` column identifiers (`NAME`, `TYPE`, `TRAN`, `MODEL`, `SERIAL`, `MOUNTPOINTS`).
- https://raw.githubusercontent.com/util-linux/util-linux/master/misc-utils/findmnt.c - Verified exact `findmnt` column identifiers (`SOURCE`, `TARGET`, `FSTYPE`).
- https://raw.githubusercontent.com/util-linux/util-linux/master/Documentation/releases/v2.37-ReleaseNotes - Verified `MOUNTPOINTS` column availability in `util-linux` since v2.37.
- https://www.ic3.gov/CSA/2023/231019.pdf - Verified HTTP 200 and `#StopRansomware Guide` (Version 3.0, October 2023, developed through the CISA/FBI-co-chaired Joint Ransomware Task Force with CISA, FBI, NSA, and MS-ISAC), recommending offline, encrypted backups and regular testing of backup availability and integrity in disaster recovery scenarios (CPG 2.R, page 5).
- https://www.cisa.gov/resources-tools/resources/stopransomware-guide - Cross-checked latest CISA `#StopRansomware Guide` publication to confirm Version 3.0 (October 2023) remains the current edition.

## Issues Found
No technical issues found.

## Review Notes
- Both read-only Linux inventory commands (`lsblk --output NAME,TYPE,TRAN,MODEL,SERIAL,MOUNTPOINTS` and `findmnt --output SOURCE,TARGET,FSTYPE`) use valid `util-linux` flags and column names, and using plural `MOUNTPOINTS` avoids missing multi-mounted filesystems or bind mounts.
- All external documentation links (including the `#configuration` fragment on `pbs.proxmox.com` and the IC3 PDF) resolve with HTTP 200 and accurately support the claims made in the post. Note that the `#StopRansomware Guide` v3.0 linked on IC3 is co-authored by CISA, FBI, NSA, and MS-ISAC through the CISA/FBI-co-chaired JRTF.
- Formatting checks passed: clean H1/H2 heading hierarchy, no em dashes, all four fenced code blocks (`mermaid`, `bash`, `text`, `mermaid`) properly tagged and closed, valid Mermaid `flowchart LR` syntax, and no relative internal blog links requiring conversion.
