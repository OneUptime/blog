# Validation Summary: Set Offline Backup Rotations from Your Data-Loss Budget

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Offline and air-gapped backup rotation planning
- Recovery Point Objective (RPO) scheduling and data-loss budgeting
- Disaster recovery eligibility workflows and media rotation lifecycles
- Mermaid flowchart diagrams

## Sources Consulted
- https://csrc.nist.gov/glossary/term/recovery_point_objective - Verified NIST CSRC Glossary definition of Recovery Point Objective (from NIST SP 800-34 Rev. 1): "The point in time to which data must be recovered after an outage."
- https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_planning_for_recovery_objective_defined_recovery.html - Verified original AWS link is marked "for historical reference only and will be deprecated in the future."
- https://docs.aws.amazon.com/wellarchitected/latest/framework/rel13-bp01.html - Verified active AWS Well-Architected Framework REL13-BP01 page defining RPO as "the maximum acceptable data loss, measured as the time between the last recoverable data point and the failure."
- https://www.ic3.gov/CSA/2023/231019.pdf - Verified HTTP 200 and full PDF content of the Joint Ransomware Task Force (co-chaired by CISA and FBI; authored with NSA and MS-ISAC) `#StopRansomware Guide` (Version 3.0, October 2023), specifically confirming the recommendation to "Maintain offline, encrypted backups of critical data, and regularly test the availability and integrity of backups in a disaster recovery scenario [CPG 2.R]."
- https://raw.githubusercontent.com/mermaid-js/mermaid/develop/packages/mermaid/src/docs/syntax/flowchart.md - Verified Mermaid `flowchart LR` and `flowchart TD` node and rhombus decision syntax used in both diagrams.

## Issues Found
- **Deprecated AWS Well-Architected Reliability Pillar link (line 15):** Replaced `https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_planning_for_recovery_objective_defined_recovery.html` (which displays an AWS banner stating it is for historical reference only and will be deprecated in the future) with the active AWS Well-Architected Framework replacement `https://docs.aws.amazon.com/wellarchitected/latest/framework/rel13-bp01.html`. The surrounding prose accurately matches the updated page's RPO definition.

## Review Notes
- Verified the mathematical planning bound `maximum age <= (m + 1) × I + L` and its interval rearrangement `I <= (R - L) / (m + 1)` across all stated assumptions (including startup eligibility and cases where `L >= I` or `R <= L`).
- Verified every numeric calculation in the 24-hour worked example and comparison table (`27 h`, `11 h`, `19 h`, `27 h`, `21 h`) as well as the `00:00`/`08:00`/`16:00 UTC` timeline walk-through.
- Verified formatting compliance: no em dashes, all code fences closed with language tags (`mermaid`, `text`), valid heading hierarchy (`#` and `##`), valid Markdown tables, no relative internal blog links, and no `<S>`/`<B>`/`<I>`/`<U>` generics in code.
- Front matter (`# Title`, `Author:`, `Tags:`, `Description:`) was left untouched.
