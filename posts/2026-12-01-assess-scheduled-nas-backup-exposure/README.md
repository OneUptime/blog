# Assess the Exposure Window of a Scheduled Backup NAS

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Backup, NAS, Ransomware Protection, Disaster Recovery, Monitoring

Description: Measure when a scheduled backup NAS is reachable, assess who can change recovery data, and distinguish exposure duration from backup freshness and restore readiness.

A backup NAS that powers on for a nightly copy spends less time serving network requests. That can be useful, but the power schedule answers only part of the security question. You also need to know which systems can reach it while it runs, what their credentials permit, and whether an older usable recovery point survives a compromised source.

Assess the design with three separate measurements: service reachability, authority over backup data, and the age of recoverable data. Combining them into a single “offline backup” status hides important failure modes.

## Name the state you actually have

The [NIST-hosted air-gap definition](https://csrc.nist.gov/glossary/term/air_gap) describes physical separation with any transfer across the interface performed manually under human control. A NAS that automatically boots and reconnects for copies has recurring connected periods.

| State | What it establishes | What still needs checking |
| --- | --- | --- |
| Shut down, cables attached | Ordinary NAS services stop when shutdown completes | Wake features, scheduled starts, power recovery, separate management interfaces |
| Disks sleeping or system on standby | Reduced activity or power consumption | Which network services remain available and what wakes the device |
| Running during a copy | A transfer path is available | Other reachable services and effective permissions |
| Physically disconnected from production | The inspected physical paths are absent | Every interface, wireless link, management path, and later reconnection procedure |

A failed ping or TCP connection cannot establish physical disconnection. It can also mean filtering, a stopped service, a routing problem, or a failed monitoring agent.

Check the exact model and firmware. For example, [Synology documents Wake on LAN](https://kb.synology.com/en-global/DSM/tutorial/Which_Synology_DiskStation_supports_WOL_Wake_on_LAN) for supported models after an orderly shutdown while power remains connected. That behavior should be included in the assessment when enabled; it is not a claim about every NAS.

## Map reachability and authority separately

Draw the actual data and administration paths. This example describes a proposed separation of responsibilities; verify that the deployed permissions enforce it:

```mermaid
flowchart LR
    P[Production data] --> B[Transfer host]
    B -->|Backup ingestion identity| N[Scheduled backup NAS]
    A[Separate recovery administrator] -->|Retention and recovery administration| N
    N -->|Selected recovery point| R[Isolated restore environment]
```

For the transfer host, a production workstation, and the administration network, record which NAS addresses and services are reachable. Include backup protocols, file shares, management HTTPS, SSH if enabled, and any remote-access or management service. Check IPv4 and IPv6 paths that exist in your deployment.

Then examine each identity's effective authority: create a backup, read old backups, overwrite data, delete versions, shorten retention, change the schedule, or recover an administrator account. Network reachability and permission to erase a repository are different findings. A successful TCP connection proves neither authentication nor write access.

Separate routine ingestion from retention administration where the product supports it. Verify that any append-only or immutable setting covers the relevant objects and cannot be bypassed by the routine backup identity. Test permission boundaries with disposable data, not the only recovery copy.

The joint [CISA, FBI, NSA, and MS-ISAC StopRansomware guide](https://www.ic3.gov/CSA/2023/231019.pdf) explains why this matters: attackers target accessible backups, stored credentials, and unpatched backup systems. A short connection window does not remove those access paths while the NAS is running.

## Measure the complete operating cycle

Start the clock when the relevant service becomes reachable, not when file copying begins. Stop it when that service actually becomes unreachable, not when the job reports completion.

```mermaid
flowchart LR
    O[Shut down] --> B[Boot and start services]
    B --> C[Copy data]
    C --> V[Verify and finish maintenance]
    V --> S[Orderly shutdown]
    S --> O
    C -->|Retry or slow transfer| C
```

Collect synchronized UTC timestamps from the scheduler, backup application, NAS system logs, and monitoring outside the NAS. Record startup, first successful service checks, copy completion, verification completion, shutdown request, and the observed end of service availability. Keep unexpected restarts and maintenance sessions in the record too.

A scheduled stop is not always a hard deadline. [QNAP QTS 5.2 documentation](https://docs.qnap.com/operating-system/qts/5.2.x/en-us/power-506BFE6B.html) includes an option to postpone scheduled restart or shutdown while a replication job is running. Inspect the actual setting and observe its behavior on your device. Do not shorten the window by cutting power during writes.

Use representative cycles, including a large incremental backup and a retry. Check the same endpoint from each relevant network location. A service blocked from workstations but reachable from the transfer host has different exposure from a service available everywhere.

## Report duration without inventing a compromise probability

Consider this illustrative one-minute probe sequence for one NAS endpoint:

```text
02:03 UTC  connection fails
02:04 UTC  first successful connection
03:05 UTC  last successful connection
03:06 UTC  connection fails
```

Assuming one continuous reachable period and reliable probes, the transitions bracket its duration between roughly 61 and 63 minutes. A midpoint estimate of 62 minutes is about 4.3% of a 24-hour day. Keep the sampling uncertainty visible; monitoring gaps are unknown time, not evidence of isolation.

That percentage describes observed availability from that probe location. It is not a 4.3% probability of compromise or a 95.7% risk reduction. An attacker already controlling the transfer host could wait for the scheduled connection. A NAS compromised during one cycle may also remain compromised when it next starts.

For each endpoint and observation location, report total reachable time, the longest continuous period, unexpected availability, and missing monitoring coverage. Merge overlapping intervals before calculating a total. Keep management-service exposure separate from backup-protocol exposure.

## Measure backup freshness from the recovered data

Exposure duration and recovery freshness run on different clocks. [NIST's recovery point objective](https://csrc.nist.gov/glossary/term/recovery_point_objective) concerns the point in time to which data must be recovered after an outage.

Suppose the source snapshot represents 01:50 UTC, the copy finishes at 02:48, and verification finishes at 02:58. At 12:00, the backed-up source state is 10 hours 10 minutes old. The recent copy and verification timestamps do not move its recovery point forward.

Track the newest successfully retained recovery point, its source timestamp, its backup identifier, and the checks performed. A failed nightly copy leaves the previous recovery point aging even if the NAS powers off exactly on time. Conversely, a long online window can produce a fresh backup while leaving excessive access available.

Retain enough independent generations to investigate delayed discovery of corruption or ransomware. A newly completed copy may faithfully contain damaged source data; transfer success alone cannot identify a clean recovery point.

## Turn the assessment into operating checks

Monitor three outcomes independently: the NAS becomes available for the approved transfer, a new acceptable recovery point is retained, and the expected access paths close afterward. Alert on unexpected availability, an overdue recovery point, an unfinished verification, and missing monitoring data. Give overruns an owner and an orderly shutdown or isolation procedure.

Finally, restore selected recent and older generations into an isolated destination. Exercise access to the backup catalog, decryption keys, required software, and recovery credentials without relying entirely on the production systems being recovered. Verify application-level data and measure the time until useful service is available. The [StopRansomware guide](https://www.ic3.gov/CSA/2023/231019.pdf) recommends offline encrypted backups and regular recovery testing.

Keep these findings together: measured reachable intervals, effective destructive privileges, recovery-point age, and the last successful restore exercise. They make the benefit and remaining limits of the scheduled NAS concrete enough to review.
