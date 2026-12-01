# ORA-00257 Archiver Error: How to Recover a Full Fast Recovery Area Without Deleting Archive Logs Behind RMAN’s Back

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Oracle Database, Troubleshooting, Backup And Recovery, DBA

Description: Diagnose ORA-00257, distinguish FRA quota from storage exhaustion, and restore archiving with capacity changes or carefully scoped RMAN cleanup that preserves recovery requirements.

An application starts rejecting connections with `ORA-00257`. Someone finds a directory full of archive logs and suggests deleting the oldest files. That may free filesystem space, but it also removes recovery material without updating RMAN's inventory.

Start with the archiver's actual error. Oracle identifies exhausted destination storage and failure of a `MANDATORY` destination as possible causes; ORA-00257 alone does not prove that the fast recovery area (FRA) is full. Unresolved archiving failures can eventually stop transactions. [Oracle's ORA-00257 explanation](https://docs.oracle.com/en/error-help/db/ora-00257/)

The examples below target a self-managed Oracle Database 19c primary. Use the database owner's established Oracle environment and administrative access. In a CDB, perform these database-wide checks from `CDB$ROOT`; managed services require their supported administration procedures. The commands are alternatives with prerequisites, not a script to paste from top to bottom.

## Identify the destination that cannot archive

On the database host, after selecting the correct Oracle home and SID, connect through local OS authentication:

```bash
sqlplus / as sysdba
```

Confirm the database identity and inspect destinations across instances:

```sql
SHOW CON_NAME

SELECT instance_name, host_name FROM v$instance;

SELECT name, db_unique_name, database_role, log_mode
FROM v$database;

SHOW PARAMETER db_recovery_file_dest
SHOW PARAMETER spfile

SELECT inst_id, dest_id, status, destination, error
FROM gv$archive_dest_status
WHERE status <> 'INACTIVE'
ORDER BY inst_id, dest_id;
```

`ERROR` contains the destination's current error text. Read the affected instance's alert log and archiver trace around the incident time as well. An FRA limit error such as ORA-19809/ORA-19804 supports the full-FRA diagnosis. A missing mount, permission failure, I/O error, or failed remote destination calls for repairing that particular dependency. Freeing local FRA space will not repair a remote transport failure. [Archive destination status](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-ARCHIVE_DEST_STATUS.html), [ORA-19809](https://docs.oracle.com/en/error-help/db/ora-19809/), [ORA-19804](https://docs.oracle.com/en/error-help/db/ora-19804/)

Do not disable a required archive destination just to make its error disappear. First establish the protection requirements that made it mandatory.

## Separate the FRA quota from physical capacity

Inspect Oracle's accounting:

```sql
SELECT name,
       space_limit / 1024 / 1024 / 1024 AS limit_gib,
       space_used / 1024 / 1024 / 1024 AS used_gib,
       space_reclaimable / 1024 / 1024 / 1024 AS reclaimable_gib,
       number_of_files
FROM v$recovery_file_dest;

SELECT file_type, percent_space_used,
       percent_space_reclaimable, number_of_files
FROM v$recovery_area_usage
ORDER BY percent_space_used DESC;
```

`SPACE_LIMIT` is the configured FRA quota. `SPACE_RECLAIMABLE` estimates space Oracle can reclaim; it is not already-free disk space. `SPACE_USED` can include files in previous FRA locations, so changing the destination does not reset usage to zero. The second query identifies whether archived logs, backup pieces, or flashback logs dominate. [FRA totals](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-RECOVERY_FILE_DEST.html), [Usage by file type](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-RECOVERY_AREA_USAGE.html)

Check the storage underneath the reported location separately. For a filesystem, inspect the actual mounted filesystem, available blocks, inodes, quotas, and write access. For ASM, ask the storage owner to check usable capacity with redundancy and required reserve accounted for; raw `FREE_MB` alone is insufficient. [ASM capacity columns](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-ASM_DISKGROUP.html)

| Observation | Useful next action |
| --- | --- |
| FRA quota exhausted, backing storage has approved spare capacity | Increase the quota to an agreed size. |
| Backing filesystem or ASM capacity exhausted | Add capacity or move eligible recovery material to independent storage through RMAN. |
| FRA has headroom, destination reports another error | Repair that destination's storage, permissions, or transport problem. |
| Flashback logs dominate and little is reclaimable | Inspect guaranteed restore points and recovery commitments before choosing cleanup. |

## Establish what must remain recoverable

Open RMAN interactively against the same database. Use the normal recovery catalog connection too if your backup operation uses one; the local example below does not add a catalog connection:

```bash
rman target /
```

At the RMAN prompt:

```text
SHOW ALL;
LIST BACKUP SUMMARY;
REPORT OBSOLETE;
```

Check the configured retention policy, archive deletion policy, channels, backup optimization, and actual backup history. `REPORT OBSOLETE` is a report, not authorization to delete its output. A recovery window does not mean that every archive log older than that window can be removed: recovery may depend on an older base backup and its redo chain. [RMAN SHOW](https://docs.oracle.com/en/database/oracle/oracle-database/19/rcmrf/SHOW.html), [RMAN REPORT](https://docs.oracle.com/en/database/oracle/oracle-database/19/rcmrf/REPORT.html)

Review three separate protections:

- **Backups:** Verify the required backup count and device type, where the pieces actually reside, and how the retained database backups and redo satisfy recovery objectives. A disk backup on the same full filesystem does not provide independent storage.
- **Standbys:** Confirm shipping and apply state, including cascading and optional destinations that the business requires. `APPLIED ON STANDBY` and `SHIPPED TO STANDBY` mean different things; `ALL` changes which destinations are included. `NONE` is the default archive deletion policy, not a promise to retain every log. [Archive deletion policy semantics](https://docs.oracle.com/en/database/oracle/oracle-database/19/rcmrf/CONFIGURE.html)
- **Capture consumers:** Check required checkpoints and lag with the GoldenGate, XStream, or other CDC owner. Do not assume a backup or a healthy standby proves every consumer has finished reading a log. Oracle documents capture-specific deletion behavior, including additional risks under FRA space pressure. [XStream and RMAN](https://docs.oracle.com/en/database/oracle/oracle-database/19/xstrm/xstream-out-concepts.html)

In SQL*Plus, inspect restore points as well:

```sql
SELECT con_id, name, time, guarantee_flashback_database,
       storage_size / 1024 / 1024 / 1024 AS storage_gib
FROM v$restore_point
ORDER BY time;
```

`STORAGE_SIZE` is an estimate; do not sum the rows as guaranteed savings. A guaranteed restore point can retain flashback logs until the FRA fills. If a restore point is no longer required, its owner can approve retiring that exact rollback commitment. Do not remove flashback files at the OS level or switch off Flashback Database as routine archive cleanup. Flashback logs cannot be backed up to an external destination. [Restore point accounting](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-RESTORE_POINT.html), [Flashback and guaranteed restore points](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/using-flasback-database-restore-points.html), [Maintaining FRA space](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/maintaining-rman-backups.html)

## Restore headroom with the smallest justified change

### Increase the quota when storage is available

Adding capacity is often the quickest way to preserve all existing recovery options. Suppose the current quota is 100 GiB and the storage owner has approved a 200 GiB quota with sufficient physical space, overhead, and allowance for other databases. On an SPFILE-based database, the corresponding SQL*Plus change is:

```sql
ALTER SYSTEM SET db_recovery_file_dest_size=200G SCOPE=BOTH SID='*';
```

Use the approved value for your system. Oracle requires extra physical space for file overhead, and all RAC instances must use the same parameter value. Check for conflicting instance-specific settings and verify the effective value on every instance. A PFILE-based database needs the appropriate memory change and persistent initialization-file update instead of blindly using `SCOPE=BOTH`. [FRA size parameter](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/DB_RECOVERY_FILE_DEST_SIZE.html), [ALTER SYSTEM scope](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ALTER-SYSTEM.html)

Increasing this number does not expand a filesystem or ASM disk group.

### Back up a reviewed archive range to separate storage

Use this path only after the backup owner has confirmed the recovery chain, consumer requirements, and a suitable existing archive deletion policy. If the policy is `NONE` or does not encode the necessary protections, resolve that policy gap before deleting; capacity expansion buys time.

The following example uses thread 1, sequences 1200 through 1204. Replace them with a small, verified range from the affected database. Confirm the database incarnation and inspect every returned file path:

```text
LIST ARCHIVELOG FROM SEQUENCE 1200 UNTIL SEQUENCE 1204 THREAD 1;
```

These boundaries are inclusive. A range request does not prove that every required log exists: reconcile the listed sequences with the recovery and consumer requirements. Specifying `UNTIL` also prevents this archive backup from first forcing a current-log archive while the FRA is still blocked. [Archive selection rules](https://docs.oracle.com/en/database/oracle/oracle-database/19/rcmrf/archivelogRecordSpecifier.html)

Arrange a writable, adequately sized backup destination outside the FRA and outside the exhausted storage. The path below is an example on the database server, not the RMAN client's laptop. Ensure every participating channel can reach it. Then back up the selected logs:

```text
BACKUP DEVICE TYPE DISK
  ARCHIVELOG FROM SEQUENCE 1200 UNTIL SEQUENCE 1204 THREAD 1
  FORMAT '/backup/oracle/fra_relief_%U.bkp'
  TAG 'FRA_RELIEF_20261130';

LIST BACKUP OF ARCHIVELOG
  FROM SEQUENCE 1200 UNTIL SEQUENCE 1204 THREAD 1;
```

Inspect the job output and backup-piece locations. Optimization or a configured backup-count policy can skip already-backed-up logs, so a successful command does not necessarily mean a new copy was created at the requested path. Stop if any selected log lacks the required verified backup at the approved independent destination. `%U` generates unique backup names. [BACKUP behavior](https://docs.oracle.com/en/database/oracle/oracle-database/19/rcmrf/BACKUP.html), [Backup filename formats](https://docs.oracle.com/en/database/oracle/oracle-database/19/rcmrf/formatSpec.html)

From the detailed `LIST` output, select the backup-set keys that protect every log in the range. For example, if 9876 is one of those real keys:

```text
VALIDATE BACKUPSET 9876;
```

Repeat for all required sets using the correct channels. This example assumes one copy per selected set; with duplexed backups, confirm which copy validation examines before counting it as verified. This checks the selected backup set's blocks; it does not demonstrate that the complete database recovery chain has been rehearsed. Keep those validated backups available for the required recovery period. [VALIDATE BACKUPSET](https://docs.oracle.com/en/database/oracle/oracle-database/19/rcmrf/VALIDATE.html)

If the backups are verified, every consumer requirement is satisfied, and the reviewed deletion policy permits removal, issue this **at the interactive RMAN prompt**:

```text
DELETE ARCHIVELOG
  FROM SEQUENCE 1200 UNTIL SEQUENCE 1204 THREAD 1;
```

Review the proposed objects before confirming. This selection can include archive copies outside the FRA too; decline if any listed path must remain. Do not run it from a command file, where RMAN does not provide the interactive confirmation. Do not add `FORCE` or `NOPROMPT`. [RMAN DELETE](https://docs.oracle.com/en/database/oracle/oracle-database/19/rcmrf/DELETE.html)

Also avoid adding `BACKED UP n TIMES` as an apparent extra safeguard: Oracle documents that this qualifier overrides the configured archive deletion policy for `DELETE ARCHIVELOG`. Use the reviewed policy and independently verified backups. [Maintenance qualifier semantics](https://docs.oracle.com/en/database/oracle/oracle-database/19/rcmrf/maintQualifier.html)

## Understand expired files before changing the repository

`EXPIRED` and `OBSOLETE` answer different questions. An expired record means a crosscheck could not find or access the file. Obsolete means it is no longer needed under the applicable backup retention policy. `DELETE OBSOLETE` determines obsolescence from that retention policy; it is not a substitute for reviewing archive deletion requirements. [DELETE semantics](https://docs.oracle.com/en/database/oracle/oracle-database/19/rcmrf/DELETE.html)

If someone already removed files, first restore missing mounts and correct access problems. Then crosscheck only the affected scope and inspect the expired records. `DELETE EXPIRED` reconciles records for missing files; it does not free bytes occupied by present archive logs or recreate lost redo. `CROSSCHECK` is not a full backup integrity test. [CROSSCHECK behavior](https://docs.oracle.com/en/database/oracle/oracle-database/19/rcmrf/CROSSCHECK.html)

For RAC, configure channels so the relevant files are visible from at least one participating node. Otherwise a healthy file on another node can appear expired. For Data Guard, respect the database association of backups when performing maintenance. [RAC crosschecks](https://docs.oracle.com/en/database/oracle/oracle-database/19/racad/configuring-recovery-manager-and-archiving.html), [Data Guard maintenance ownership](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/maintaining-rman-backups.html)

## Prove archiving has resumed

After restoring headroom and fixing the destination, recheck the alert log, destination errors, and FRA usage. On an open primary, an approved verification can explicitly archive the current redo:

```sql
ALTER SYSTEM ARCHIVE LOG CURRENT;
```

This performs real work; do it after capacity is available. In RAC, the command without a thread clause can archive current logs across enabled threads, so coordinate it with the database owner. [ARCHIVE LOG CURRENT](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ALTER-SYSTEM.html)

Check that new archive records appeared at the intended FRA destination:

```sql
SELECT thread#, sequence#, resetlogs_change#, dest_id,
       completion_time, name
FROM v$archived_log
WHERE completion_time > SYSDATE - 1/24
  AND archived = 'YES'
  AND deleted = 'NO'
  AND status = 'A'
  AND is_recovery_dest_file = 'YES'
ORDER BY completion_time DESC
FETCH FIRST 20 ROWS ONLY;
```

Compare with the pre-change time and sequences; old successful rows alone do not prove recovery. This view records archive history and can contain multiple records for a log. Pair it with current destination status and the alert log. Separately verify standby apply and capture progress. [Archive log records](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-ARCHIVED_LOG.html)

Finally, reconnect through the application's normal service and run its approved transaction check. Close the incident only after backup/offload jobs are healthy and there is enough headroom for the next peak. Monitor quota usage, reclaimable space, physical capacity, backup failures, consumer lag, and restore-point age so the next archive surge is visible before connections fail.
