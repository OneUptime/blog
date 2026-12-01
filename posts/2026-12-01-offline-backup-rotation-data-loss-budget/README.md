# Set Offline Backup Rotations from Your Data-Loss Budget

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Backup, Air-Gapped, Disaster Recovery, Backup Planning

Description: Derive an offline backup rotation interval from recovery-point age, transfer and verification delays, missed runs, and the copies that remain protected.

“We rotate a disk every day” does not establish a 24-hour recovery point objective. The new copy may take hours to finish, the operator may disconnect it later, and a missed pickup may leave yesterday's backup as the newest protected copy.

Build the schedule backward from the acceptable data-loss window. Include the delay before each recovery point reaches its required protection state, and decide how many missed rotations the design must tolerate.

## Define the protected recovery point

The [NIST recovery point objective definition](https://csrc.nist.gov/glossary/term/recovery_point_objective) concerns the point in time to which data must be recovered. [AWS recovery guidance](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_planning_for_recovery_objective_defined_recovery.html) expresses the objective as an acceptable time since that point. Use the timestamp of the source state represented by the backup, rather than the time the copy operation finished.

For example, a consistent snapshot taken at 00:00 still represents 00:00 when its copy finishes at 01:40, verification finishes at 02:20, and an operator disconnects the disk at 03:00. At 12:00, that recovery point is 12 hours old. A recent disconnection has not made the data newer.

Use the backup product's documented recovery-point semantics. A file copy spanning hours may not represent one consistent instant. For databases and related services, establish a recoverable, consistent state before assigning a timestamp to the set.

Define when a copy becomes **eligible** for the failure scenario:

| Scenario | Example eligibility condition |
| --- | --- |
| Production-connected systems compromised | Required checks pass and the complete copy is physically disconnected from those systems |
| Primary site lost | Required checks pass and the complete copy reaches a separate location that survives the scenario |
| Backup server lost | Media, catalogs, keys, and compatible recovery software remain available independently |

These conditions can apply together. Off-site arrival and physical disconnection are different events; a connected remote copy is not automatically air-gapped.

```mermaid
flowchart LR
    S[Source recovery point] --> C[Copy finishes]
    C --> V[Required verification passes]
    V --> D[Safe removal and physical disconnection]
    D --> O[Required off-site handoff]
    O --> E[Eligible for the defined scenario]
```

Omit the off-site step only when it is outside the stated scenario. Keep all event timestamps: later milestones establish protection, not a newer source recovery point.

## Turn the objective into a scheduling bound

The following is a planning model, derived from the timeline rather than a guarantee supplied by a backup product.

Let `R` be the maximum acceptable recovery-point age, `I` the fixed interval between planned source recovery points, `L` the maximum delay from a successful source recovery point to eligibility, and `m` the maximum number of consecutive unsuccessful slots the plan allows.

The model assumes that:

- Each successful slot captures the intended source state, and becomes eligible within `L`.
- No more than `m` consecutive slots fail to produce an eligible copy within that bound.
- The newest eligible, usable copy remains protected until a newer source recovery point qualifies.
- Recovery dependencies survive the scenario and timestamps are trustworthy.
- The calculation begins once an initial successful scheduled slot has become eligible. Any earlier startup period must be assessed separately; merely having an older copy does not establish this bound.

Under those assumptions, the oldest the newest eligible recovery point can become is bounded by:

```text
maximum age <= (m + 1) × I + L
choose I <= (R - L) / (m + 1)
```

Why add `L`? Immediately before a new copy qualifies, recovery still depends on an older source point. Missed slots widen that gap by another interval each. Copying an already-old snapshot does not reset the clock; its age must be included in the delay.

If `R <= L`, this model leaves no positive rotation interval. Reduce the delay or redesign the protection mechanism. If failure count or completion delay is unbounded, the schedule provides no finite upper bound on data loss.

## Work through a 24-hour example

Assume a 24-hour objective, source points at 00:00, 08:00, and 16:00 UTC, and at most three hours from source capture through verification and physical disconnection. Plan to tolerate one missed slot.

The calculation gives `(1 + 1) × 8 + 3 = 19 hours`, leaving five hours below the objective. All values here are illustrative assumptions, not measured performance.

| Plan | Interval `I` | Delay `L` | Misses `m` | Age bound |
| --- | ---: | ---: | ---: | ---: |
| Daily, no missed slot | 24 h | 3 h | 0 | 27 h |
| Every eight hours, normal operation | 8 h | 3 h | 0 | 11 h |
| Every eight hours, one missed slot | 8 h | 3 h | 1 | 19 h |
| Every eight hours, two missed slots | 8 h | 3 h | 2 | 27 h |
| One miss, with a five-hour off-site eligibility delay | 8 h | 5 h | 1 | 21 h |

For the one-miss case, the 00:00 point qualifies by 03:00. The 08:00 slot fails. Until the 16:00 point qualifies by 19:00, the protected source state remains 00:00 and approaches 19 hours old.

Staff the actual schedule, including nights, weekends, and holidays. A daytime-only handoff cannot support a three-hour eligibility bound for every eight-hour slot. Include queueing, retries, clock uncertainty, and operator response in a conservative delay budget, or change the model explicitly.

## Rotate media without removing the protection you counted

The formula breaks if the newest protected disk is reconnected before its replacement qualifies. During that connection, it no longer satisfies the offline condition, even if its files remain intact.

An illustrative arrangement keeps one recent set offline, writes the next copy to another set, and retains an older independent generation. Use enough complete sets for the retention policy, transport time, failures, and verification workflow; three sets are an example, not a universal minimum.

```mermaid
flowchart TD
    A[Keep recent set A offline] --> B[Write and verify set B]
    B --> Q{Does B meet eligibility conditions?}
    Q -->|No| F[Keep A protected and resolve failure]
    Q -->|Yes| N[Record B as newest eligible set]
    N --> R[Review oldest set for future reuse]
    F --> B
```

Do not recycle media solely because its calendar slot arrived. Confirm that another suitable copy survives and that retention requirements permit reuse. Keep every full backup, incremental component, chunk, key, and catalog required by retained recovery points.

Recent recovery-point coverage and historical retention solve different problems. If corruption is discovered late, the newest copy may contain it. Retain independent older generations according to the detection and investigation window, and preserve them when an incident is suspected. The simple age bound assumes a usable point; it cannot promise that recent data is clean.

## Monitor the achieved age and exercise recovery

Track the source recovery timestamp, backup identifier, media members, verification result, disconnection observation, and required custody handoff. At each check, calculate age from the newest copy that still satisfies the scenario. Missing evidence is unknown protection, not a successful rotation.

Alert early enough for a replacement to qualify before the objective expires. A failed slot needs an owner immediately, even when one miss fits the model. An alert does not stop the surviving recovery point from aging.

The joint [CISA/FBI ransomware guide](https://www.ic3.gov/CSA/2023/231019.pdf) recommends offline encrypted backups and regular recovery tests. Restore recent and older generations into isolated destinations, including a drill with the original backup server unavailable. Check the recovered source state and application behavior. Update the schedule when measured delays, missing dependencies, or failed restores invalidate its assumptions.
