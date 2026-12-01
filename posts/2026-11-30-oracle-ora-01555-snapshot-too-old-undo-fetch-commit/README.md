# ORA-01555 “Snapshot Too Old”: How to Separate Undersized Undo from Fetch-Across-Commit and Slow-Query Problems

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Oracle Database, Troubleshooting, Performance Tuning, SQL

Description: Diagnose Oracle ORA-01555 by correlating undo pressure, cursor lifetime, query performance, and commit boundaries before changing retention or capacity.

A report reads successfully for twenty minutes, then fails with `ORA-01555`. Increasing `UNDO_RETENTION` might look like the obvious repair. But the report may be holding a cursor open while sending rows to a slow consumer, or a batch may be committing while it continues reading the same changing table.

The error means Oracle could not obtain undo needed for a consistent read because that undo had been overwritten. It identifies the failed reconstruction, not the reason the application needed that history for so long. [Oracle's error reference](https://docs.oracle.com/en/error-help/db/ora-01555/) describes the underlying failure.

This guide uses Oracle 19c with automatic undo management. Run the diagnostic SQL through a DBA account with access to the relevant dictionary and dynamic performance views. The queries are read-only; bind variables must be supplied through your SQL client. Preserve the full error stack, timestamp and time zone, application job, SQL ID if available, and connection service before retrying the workload.

## Understand the history the reader needs

At the usual `READ COMMITTED` isolation level, a query reads a consistent view from when the statement opened. Fetching another batch of rows does not start a new statement snapshot. Serializable and read-only transactions instead use a transaction-level snapshot. Oracle uses undo to reconstruct older block versions when necessary. [Oracle's consistency guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/data-concurrency-and-consistency.html) explains these boundaries.

Undo serving an active transaction must remain available for rollback. After commit, it can still be useful to readers, but becomes subject to retention and reuse. A commit does not immediately erase undo. Conversely, keeping a reader open does not guarantee that all history it may need will survive indefinitely. [The undo administration guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-undo.html) describes committed, unexpired, and expired undo.

Think of the investigation as two related questions: how long did this reader need its old view, and what happened to undo during that window? The same incident can involve both excessive cursor lifetime and insufficient capacity for the workload.

## Establish the instance, container, and undo mode

Capture this identity in the affected application connection when possible:

```sql
SELECT SYS_CONTEXT('USERENV', 'DB_NAME') AS db_name,
       SYS_CONTEXT('USERENV', 'CON_NAME') AS container_name,
       SYS_CONTEXT('USERENV', 'SERVICE_NAME') AS service_name,
       SYS_CONTEXT('USERENV', 'INSTANCE_NAME') AS instance_name
FROM dual;
```

Have the DBA obtain the version from the same affected instance. In RAC, a new connection through the same service can land on another instance, so confirm the instance identity:

```sql
SELECT instance_number, instance_name, version_full
FROM v$instance;
```

[`SYS_CONTEXT`](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/SYS_CONTEXT.html) identifies the connection, and [`V$INSTANCE.VERSION_FULL`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-INSTANCE.html) records the release version needed to interpret the patch-dependent retention rules below.

For a CDB, have the DBA run this next query **in CDB$ROOT**:

```sql
SELECT property_name, property_value
FROM database_properties
WHERE property_name = 'LOCAL_UNDO_ENABLED';
```

`TRUE` means local undo: each container has its own undo tablespace on each instance where it is open. Shared undo uses one active undo tablespace per instance for the CDB. In RAC, a PDB can therefore have different local undo tablespaces on different instances. [Oracle's multitenant administration guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/multi/administering-a-cdb-with-sql-plus.html) documents this query and arrangement.

For local undo, inspect the affected PDB on the affected instance. For shared undo, investigate the instance's shared undo from the root with the DBA. In that diagnostic connection, capture the effective settings:

```sql
SELECT name, value, con_id
FROM v$parameter
WHERE name IN ('undo_management', 'undo_tablespace', 'undo_retention')
ORDER BY name;
```

These are the values visible to the session, not a promise that a root setting controls every PDB. [`V$PARAMETER`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-PARAMETER.html) defines the view. If automatic undo management is not enabled on a non-CDB, this automatic-undo workflow does not apply.

## Read the incident interval, not just the latest retention value

Run this in the scope identified above. The two-hour filter is a starting point; choose an interval covering the cursor's opening through failure:

```sql
SELECT begin_time, end_time, con_id, undotsn,
       undoblks, txncount,
       maxquerylen, maxqueryid, tuned_undoretention,
       ssolderrcnt, nospaceerrcnt,
       unxpstealcnt, unxpblkreucnt,
       activeblks, unexpiredblks, expiredblks
FROM v$undostat
WHERE end_time >= SYSDATE - 2/24
ORDER BY begin_time;
```

`V$UNDOSTAT` holds ten-minute intervals over roughly four days; the newest interval is incomplete. [The undo guide describes this history window](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-undo.html). Keep `CON_ID`: `0` can describe the whole CDB or a non-CDB, `1` the root, and higher IDs individual containers. In RAC, use `GV$UNDOSTAT` with `INST_ID` added to the selection and ordering. Retain the instance/container distinction; root visibility also depends on the account's container-data access. [Oracle documents global dynamic views and their visibility](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/about-dynamic-performance-views.html).

| Field | What it contributes |
| --- | --- |
| `SSOLDERRCNT` | ORA-01555 occurrences in the interval; no per-query attribution. |
| `UNXPSTEALCNT` | Attempts to obtain unexpired extents from other transactions. |
| `UNXPBLKREUCNT` | Unexpired undo blocks actually reused. |
| `NOSPACEERRCNT` | Space requests failed while all undo space was occupied by active transactions. |
| `MAXQUERYLEN`, `MAXQUERYID` | Longest cursor open-to-last-fetch/execute duration and its SQL ID. |
| `TUNED_UNDORETENTION` | The tuned retention in seconds for the recorded interval. |
| `UNDOBLKS` | Undo blocks consumed during the interval. |

These definitions come from the [`V$UNDOSTAT` reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-UNDOSTAT.html). `MAXQUERYLEN` includes time between fetches; it is not simply CPU time or database execution time. `MAXQUERYID` may identify a different query from the one that failed.

Correlate several signals. Errors, unexpired block reuse, and a burst of undo generation during the same fetch window strengthen a capacity-pressure hypothesis. A steal attempt alone does not prove that the failing query lost its history. A zero no-space count does not rule out reuse of committed undo. These are diagnostic inferences from aggregate measurements, not a causal trace of a particular block.

Also, a comparison such as `MAXQUERYLEN > TUNED_UNDORETENTION` is a useful lead, not a test that proves ORA-01555 must occur. The reader may not need overwritten versions, and the interval's longest query may not be the failing one.

## Determine whether undo capacity is the constraint

Inspect the undo tablespaces in the selected container and their file limits:

```sql
SELECT tablespace_name, status, block_size, retention, bigfile
FROM dba_tablespaces
WHERE contents = 'UNDO'
ORDER BY tablespace_name;

SELECT d.tablespace_name, d.file_id, d.file_name, d.online_status,
       ROUND(d.bytes / 1048576, 2) AS current_mib,
       d.autoextensible,
       ROUND(d.maxbytes / 1048576, 2) AS maxsize_mib,
       ROUND(CASE WHEN d.autoextensible = 'YES'
                  THEN GREATEST(d.maxbytes - d.bytes, 0)
                  ELSE 0 END / 1048576, 2) AS configured_growth_mib
FROM dba_data_files d
JOIN dba_tablespaces t ON t.tablespace_name = d.tablespace_name
WHERE t.contents = 'UNDO'
ORDER BY d.tablespace_name, d.file_id;
```

Match the active undo identified earlier; an unused undo tablespace does not supply capacity to the active one automatically. If `UNDO_TABLESPACE` is unset or undo was switched during the incident, have the DBA resolve the actual tablespace before changing capacity. `UNDOTSN` records the last active undo tablespace in an interval, not every switch within it. [`DBA_TABLESPACES`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/DBA_TABLESPACES.html) exposes retention guarantee and block size, while [`DBA_DATA_FILES`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/DBA_DATA_FILES.html) exposes file size and growth settings.

A large `MAXSIZE` is permission to grow, not reserved capacity. Verify space on the database server's actual filesystem or ASM disk group, applicable PDB limits, and errors that prevented extension. A tablespace containing retained undo can look heavily used without being unable to service the workload. Distinguish active, unexpired, and reusable expired undo instead of reacting to a single percentage.

For a closer current view, `DBA_UNDO_EXTENTS` reports those states. Query it on the instance where the undo tablespace is active: Oracle warns that other instances can report differing status information. [The extent reference explains that reporting caveat](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/DBA_UNDO_EXTENTS.html).

Capacity planning should cover representative peaks, required history, and active transactions. A rough history-volume estimate is the observed undo bytes per second multiplied by the required retention window. Obtain bytes using the correct undo block size and actual interval length; allow for bursts and active undo separately. This estimate is planning arithmetic, not a guarantee against failures.

When pressure is supported by the evidence, grow the correct undo tablespace or its bounded file-growth allowance within verified storage capacity. Recheck the same busy workload afterward. A parameter change cannot manufacture storage.

## Interpret retention settings with the actual 19c RU

`UNDO_RETENTION` is a retention threshold; `TUNED_UNDORETENTION` is the dynamically tuned value. Neither setting should be read as unlimited protection against space pressure.

Oracle's [19c parameter reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/UNDO_RETENTION.html) records two relevant changes:

- **RU 19.7 onward:** both fixed-size and autoextensible undo tablespaces honor the threshold when space permits. Earlier 19c fixed-size tablespaces ignore it unless retention guarantee is enabled.
- **RU 19.9 onward:** a root change is not inherited by PDBs. PDB changes must be explicit and require local undo mode.

Use that release-specific reference when older fixed-size guidance differs. Oracle generally recommends leaving the default threshold; increases are chiefly relevant to longer Flashback or standby requirements. Diagnose before changing it.

`RETENTION GUARANTEE` changes the space-pressure tradeoff: unexpired undo is preserved even if new DML fails for lack of undo space. It does not add capacity or restore already overwritten history. Enable it only for a deliberately sized retention requirement with an accepted effect on writers. The reverse setting is `RETENTION NOGUARANTEE`. [Oracle documents the clauses and their tradeoff](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ALTER-TABLESPACE.html).

## Separate slow execution from a slow fetch cycle

Measure the complete application lifecycle: cursor opened, first row returned, batches fetched, last successful fetch, error. Record rows processed and time spent between fetches. A consumer performing network calls or expensive work for every row can keep an otherwise fast query's snapshot alive for a long time.

Use the failing SQL ID from the application or session evidence, not automatically `MAXQUERYID`. In the affected instance and PDB, bind `:sql_id` to that identifier:

```sql
SELECT sql_id, child_number, plan_hash_value, con_id,
       executions, end_of_fetch_count, fetches, rows_processed,
       ROUND(elapsed_time / 1000000, 3) AS cumulative_db_seconds,
       buffer_gets, disk_reads
FROM v$sql
WHERE sql_id = :sql_id
ORDER BY child_number;
```

`V$SQL` statistics accumulate for cached child cursors. `ELAPSED_TIME` includes parsing, execution, and fetching; parallel execution can accumulate time across workers. It is not the wall-clock age of the failed report. `END_OF_FETCH_COUNT` excludes partial executions, including failures or early cursor closure. An absent row can mean the cursor is no longer cached. [Oracle defines these statistics in `V$SQL`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-SQL.html).

Inspect the matching child cursor's cached plan by supplying both binds:

```sql
SELECT *
FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(:sql_id, :child_number, 'TYPICAL'));
```

This requires the package and fixed-view access documented by [`DBMS_XPLAN`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_XPLAN.html). A displayed plan is not proof of actual row counts or execution timing. If runtime plan statistics were collected, they can support deeper analysis; do not enable broad database tracing or change global statistics settings just to obtain this first look.

If execution regressed, investigate changed plans, selectivity, joins, and the amount of data requested. If most time is outside fetch calls, investigate consumer work and suitable fetch batching. Test changes with the actual row volume and concurrency. Increasing storage can buy room, but it will not correct an unexpectedly slow consumer or an inefficient access path.

## Find commits inside the lifetime of an open cursor

Review application code and called procedures for this shape. This is pseudocode describing a risky pattern, not executable SQL:

```text
open cursor over rows to process
while another row can be fetched:
    update rows involved in the job
    commit
    continue fetching from the original cursor
close cursor
```

The original reader still needs its earlier view. Commits make the job's undo eligible for retention-based reuse while subsequent work generates more undo. Updating data the cursor is still reading can therefore make this pattern vulnerable. It does not fail on every run, and committing more frequently is not a dependable ORA-01555 remedy. This follows from the snapshot and undo-lifetime rules above.

Ordinary cursors can remain open across commits. `SELECT ... FOR UPDATE` has a different restriction: after commit releases its row locks, a subsequent fetch can fail with `ORA-01002`. Do not confuse that error with missing undo. [Oracle's PL/SQL guide shows both cases in Examples 6-41 and 6-42](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/transaction-processing-and-control.html).

Choose transaction boundaries from business correctness and restart requirements. If one set-based operation expresses the work, evaluate it first. If bounded transactions are required, design explicit batches: select a bounded work set, finish and close its reader, apply the batch, commit, then open the next reader from a durable checkpoint. Use stable keys and a defined policy for concurrent changes. Preserve idempotency and avoid silently omitting or processing rows twice.

Reopening readers changes the consistency model: batches no longer necessarily describe one database snapshot. If the job requires an exact point-in-time data set, preserve that requirement through an appropriate staging or snapshot design and size its history needs. Replacing an open cursor with arbitrary commits or loading every row into memory is not a complete transaction design.

## Verify the diagnosis under the conditions that failed

Retry only after checking whether the job already committed partial work. Compare the corrected run with the failed run: row volume, concurrent writers, cursor lifetime, commit boundaries, and the relevant instance/container undo intervals. A quiet retry that happens to succeed is weaker evidence than completion under the original pressure.

Watch both readers and writers after a retention or capacity change. For application changes, confirm output correctness and restart behavior as well as elapsed time. Preserve the before-and-after evidence so the next incident does not start with another arbitrary threshold increase.

If these explanations do not fit, keep the investigation open. LOB version retention has separate storage rules; ordinary undo tuning does not automatically cover it. [Oracle's LOB storage guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/adlob/LOB-storage-with-applications.html) distinguishes BasicFiles and SecureFiles retention. On an Active Data Guard standby, [`TUNED_UNDORETENTION` is not meaningful](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-UNDOSTAT.html); evaluate the primary's retained history and standby workload with the DBA. Neither case is resolved by declaring the current primary undo percentage healthy.
