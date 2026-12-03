# Validation Summary: Choose USB Disks or LTO Tape by Tested Recovery Time

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- LTO Ultrium Tape (LTO-8, LTO-9, LTO-10 backward compatibility)
- External USB Disk Storage (interface vs. sustained transfer bottlenecks)
- Proxmox Backup Server (tape media pools, media sets, datastore staging, catalog recovery, single-snapshot restore)
- Disaster Recovery Planning (AWS Well-Architected RTO/RPO objectives and serial recovery timing models)
- Mermaid Flowchart Diagrams

## Sources Consulted
- https://docs.aws.amazon.com/wellarchitected/latest/framework/rel13-bp01.html - Verified the active, non-deprecated AWS Well-Architected Framework REL13-BP01 definitions of Recovery Time Objective (RTO) and Recovery Point Objective (RPO) (and confirmed the previously linked standalone reliability-pillar whitepaper URL carries an AWS historical/deprecation notice).
- https://www.seagate.com/support/kb/how-fast-should-an-external-drive-be-172213en/ - Verified Seagate KB guidance distinguishing burst/interface transfer limits from real sustained transfer rates and identifying source disk, destination disk, bus/interface, and system configuration as constraints.
- https://www.lto.org/faqs-about-lto/ - Verified LTO Program backward-compatibility specifications confirming LTO-9 drives read/write LTO-9 and LTO-8 media, while LTO-10 drives read/write LTO-10 media only.
- https://pbs.proxmox.com/docs/tape-backup.html - Verified Proxmox Backup Server tape backup behavior across `#media-pools`, `#restore-from-tape`, `#single-snapshot-restore`, `#restore-catalog`, and `#disaster-recovery`: tape restores target a disk datastore before client access, deduplicated chunks are distributed across a media set so restoring a single VM may require all tapes in the set, full media-set restore works without an existing catalog and recreates it automatically, and single-snapshot restore must traverse tape more than once.
- https://raw.githubusercontent.com/mermaid-js/mermaid/develop/packages/mermaid/src/diagrams/flowchart/parser/flow.jison - Verified that both `flowchart LR` Mermaid diagrams use valid lexer and grammar syntax.

## Issues Found
- **Historical/deprecating AWS Well-Architected link (line 15)**: Replaced `https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_planning_for_recovery_objective_defined_recovery.html` (which displays an AWS banner stating the standalone pillar whitepaper is for historical reference only and will be deprecated) with the active canonical AWS Well-Architected Framework URL `https://docs.aws.amazon.com/wellarchitected/latest/framework/rel13-bp01.html`.

## Review Notes
- Verified all arithmetic in the illustrative 2 TiB recovery timing model (`1 TiB = 1,048,576 MiB`; USB restore `2,097,152 / 160 / 3,600 = 3.64 h`; tape staging `2,097,152 / 300 / 3,600 = 1.94 h`; serial totals `4.89 h` and `6.19 h`).
- Confirmed all external links and anchors (`#restore-from-tape`, `#media-pools`) resolve with HTTP 200 and match the post's claims.
- Confirmed markdown formatting compliance: no em dashes, valid heading hierarchy, language tags on all fenced code blocks (`mermaid`, `text`), no unclosed code fences, no problematic HTML-like generic tags, and front matter preserved unchanged.
