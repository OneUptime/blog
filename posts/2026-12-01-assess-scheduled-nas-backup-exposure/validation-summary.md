# Validation Summary: Assess the Exposure Window of a Scheduled Backup NAS

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Network-Attached Storage (NAS) power scheduling and Wake on LAN (Synology DSM, QNAP QTS 5.2)
- Backup security, immutability, and ransomware resilience
- Network reachability probing, interval duration estimation, and monitoring
- Disaster recovery metrics (Recovery Point Objective / RPO) and isolated restore testing
- Mermaid flowcharts

## Sources Consulted
- https://csrc.nist.gov/glossary/term/air_gap - Verified the NIST CSRC Glossary air-gap definition (sourced from CNSSI 4009-2022 / IETF RFC 4949 Ver 2): physical separation with no automated logical transfer (manual transfer under human control).
- https://kb.synology.com/en-global/DSM/tutorial/Which_Synology_DiskStation_supports_WOL_Wake_on_LAN - Verified Synology Wake on LAN requirements (requires orderly shutdown while power remains connected, varies by model/port, and does not work if power is cut externally) and confirmed `/en-global/` returns HTTP 200 with region-neutral English content.
- https://www.ic3.gov/CSA/2023/231019.pdf - Verified the #StopRansomware Guide (Version 3.0, October 2023): confirmed co-authorship by CISA, MS-ISAC, NSA, and FBI via the Joint Ransomware Task Force (p. 3), and verified guidance on attackers targeting accessible backups, stored credentials, and unpatched backup systems as well as recommendations for offline encrypted backups and regular disaster recovery testing (p. 5).
- https://www.cisa.gov/resources-tools/resources/stopransomware-guide - Confirmed Version 3.0 (October 2023) remains the published edition of the #StopRansomware Guide.
- https://docs.qnap.com/operating-system/qts/5.2.x/en-us/power-506BFE6B.html - Verified QNAP QTS 5.2 Power Schedule documentation includes the optional setting "Postpone scheduled restart/shutdown when a replication job is in progress".
- https://csrc.nist.gov/glossary/term/recovery_point_objective - Verified the NIST CSRC Glossary RPO definition (sourced from NIST SP 800-34 Rev. 1): "The point in time to which data must be recovered after an outage."

## Issues Found
- **Region-specific Synology Knowledge Center URL (`README.md`, line 26):** The Synology Wake on LAN link used the Romania English locale path (`/en-ro/`). Replaced `/en-ro/` with the region-neutral `/en-global/` URL (`https://kb.synology.com/en-global/DSM/tutorial/Which_Synology_DiskStation_supports_WOL_Wake_on_LAN`), verified HTTP 200 with identical content.
- **Incomplete agency attribution for the StopRansomware guide (`README.md`, line 46):** Referenced the linked `#StopRansomware Guide` (Version 3.0, October 2023) as "CISA/FBI", omitting co-authoring organizations NSA and MS-ISAC listed on page 3 of the document. Updated to "CISA, FBI, NSA, and MS-ISAC StopRansomware guide".

## Review Notes
- Verified all external URLs return HTTP 200 and match the technical claims made in the post.
- Verified probe interval calculations: 1-minute probes failing at `02:03` and `03:06` UTC with first/last success at `02:04` and `03:05` UTC bracket a single continuous reachable interval between 61 and 63 minutes, with a 62-minute midpoint representing `62 / 1440 = 4.31%` (~4.3%) of a 24-hour day (complement 95.7%).
- Verified RPO age calculation: a `01:50 UTC` source snapshot is 10 hours 10 minutes old at `12:00 UTC` regardless of later copy (`02:48`) or verification (`02:58`) completion times.
- Checked formatting rules: zero em dashes, valid heading hierarchy (`#` followed by `##`), all fenced code blocks closed with valid language tags (`mermaid`, `text`), no `<S>`/`<B>`/`<I>`/`<U>` tags, no relative internal links, and valid Mermaid `flowchart LR` syntax in both diagrams.
- Preserved front matter (`# Title`, `Author:`, `Tags:`, `Description:`) unchanged.
