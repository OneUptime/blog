# ORA-01653 or ORA-01654 “Unable to Extend”: How to Check Autoextend, `MAXSIZE`, Free Extents, and User Quotas

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Oracle Database, Troubleshooting, DBA, Storage Management

Description: Diagnose Oracle extent allocation failures by checking the correct PDB and segment, per-file free extents, autoextend limits, backing storage, and the segment owner's quota before applying a bounded repair.

An insert can fail even when a dashboard says the tablespace has free space. Oracle needs space suitable for the next extent, and the file that could supply it may have reached its growth limit.

In Oracle 19c, `ORA-01653` identifies a failed extent allocation for a table; `ORA-01654` identifies one for an index. The tablespace and object in the error are the starting point. An index maintained by an insert can live in a different tablespace from its table. [Oracle documents the table error](https://docs.oracle.com/en/error-help/db/ora-01653/) and [the index error](https://docs.oracle.com/en/error-help/db/ora-01654/) separately.

This guide uses Oracle 19c dictionary views and SQL. The read queries require access to the relevant `DBA_*` views; have a DBA run them if your application account lacks that access. The repair examples require the corresponding administrative privileges. They are examples to adapt after diagnosis, not a script to run from top to bottom.

## Start with the connection and the actual segment

Save the complete error stack, failing SQL or job name, timestamp, and application connection service. Run this in the affected application connection, then compare it with the DBA connection used for diagnosis:

```sql
SELECT SYS_CONTEXT('USERENV', 'DB_NAME') AS db_name,
       SYS_CONTEXT('USERENV', 'CON_NAME') AS container_name,
       SYS_CONTEXT('USERENV', 'SERVICE_NAME') AS service_name,
       SYS_CONTEXT('USERENV', 'SESSION_USER') AS session_user,
       SYS_CONTEXT('USERENV', 'CURRENT_SCHEMA') AS current_schema
FROM dual;
```

For a multitenant database, reconnect the DBA session to the affected PDB before running the remaining queries or repairs. A tablespace name can recur in different PDBs. Reading a root-container view and changing a similarly named tablespace there would address the wrong container. `SESSION_USER` and `CURRENT_SCHEMA` also need not identify the owner of the failing segment. [Oracle's `SYS_CONTEXT` reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/SYS_CONTEXT.html) defines these connection attributes.

The examples below use owner `APP`, table `ORDERS`, index `ORDERS_PK`, and tablespace `APP_DATA`. Replace these with the exact dictionary names from your incident; unquoted identifiers are normally stored in uppercase, while quoted names retain their case.

Look up the segment named in the error. For `ORA-01654`, replace `ORDERS` with the reported index name:

```sql
SELECT owner, segment_name, partition_name, segment_type,
       tablespace_name, bytes, extents, next_extent
FROM dba_segments
WHERE owner = 'APP'
  AND segment_name = 'ORDERS'
  AND tablespace_name = 'APP_DATA'
ORDER BY partition_name;
```

`PARTITION_NAME` and `SEGMENT_TYPE` help you distinguish a whole object from its individual allocated segments. If there is no matching row, recheck the object, tablespace, container, and complete error stack before changing storage. [The `DBA_SEGMENTS` reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/DBA_SEGMENTS.html) describes these fields.

For an index, this additional query identifies its table:

```sql
SELECT owner, index_name, table_owner, table_name,
       tablespace_name, partitioned
FROM dba_indexes
WHERE owner = 'APP'
  AND index_name = 'ORDERS_PK';
```

For partitioned indexes, use the actual segment rows and the tablespace in the error to locate the allocation problem. Do not assume the table's tablespace is the index partition's tablespace. [Oracle's index dictionary documentation](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/ALL_INDEXES.html) covers both `ALL_INDEXES` and `DBA_INDEXES`.

## Check the tablespace type and block size

```sql
SELECT tablespace_name, status, contents, bigfile, block_size,
       extent_management, allocation_type
FROM dba_tablespaces
WHERE tablespace_name = 'APP_DATA';
```

This workflow concerns permanent table and index storage. If the error stack instead identifies temporary or undo allocation, investigate that specific error and tablespace. Resolve unexpected offline or read-only state before treating a space report as usable capacity.

The 19c wording “by” a number in these errors means a number of Oracle blocks. Multiply it by this tablespace's `BLOCK_SIZE` to get the attempted extent size in bytes. Do not assume every tablespace uses 8 KiB blocks. For illustration, 128 blocks at 8,192 bytes per block is 1 MiB; that is arithmetic, not a captured failure. Newer releases can use different error wording and units, so read the actual message. [`DBA_TABLESPACES`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/DBA_TABLESPACES.html) supplies the block size and `BIGFILE` flag.

## Inspect free extents and growth separately, per datafile

An extent occupies logically contiguous blocks within one datafile. Several small free extents, or free space spread across files, cannot simply be added together to satisfy one larger extent. [Oracle's logical storage guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/logical-storage-structures.html) explains the allocation hierarchy.

This query aggregates free extents before joining them to datafiles, so each file's size appears once:

```sql
WITH free_by_file AS (
  SELECT tablespace_name, file_id,
         COUNT(*) AS free_extent_count,
         SUM(bytes) AS free_bytes,
         MAX(blocks) AS largest_free_blocks
  FROM dba_free_space
  WHERE tablespace_name = 'APP_DATA'
  GROUP BY tablespace_name, file_id
)
SELECT d.file_id, d.file_name, d.online_status,
       ROUND(d.bytes / 1048576, 2) AS current_mib,
       d.autoextensible,
       ROUND(d.increment_by * t.block_size / 1048576, 2) AS next_mib,
       ROUND(d.maxbytes / 1048576, 2) AS maxsize_mib,
       ROUND(CASE WHEN d.autoextensible = 'YES'
                  THEN GREATEST(d.maxbytes - d.bytes, 0)
                  ELSE 0 END / 1048576, 2) AS configured_growth_mib,
       NVL(f.free_extent_count, 0) AS free_extent_count,
       NVL(f.free_bytes, 0) AS free_bytes,
       NVL(f.largest_free_blocks, 0) AS largest_free_blocks
FROM dba_data_files d
JOIN dba_tablespaces t
  ON t.tablespace_name = d.tablespace_name
LEFT JOIN free_by_file f
  ON f.tablespace_name = d.tablespace_name
 AND f.file_id = d.file_id
WHERE d.tablespace_name = 'APP_DATA'
ORDER BY d.file_id;
```

Read the results in this order:

- **Availability:** inspect `ONLINE_STATUS`. `DBA_DATA_FILES.STATUS = 'AVAILABLE'` is a different field and does not establish that a file is online.
- **Existing allocation space:** compare the requested block count with `LARGEST_FREE_BLOCKS` in individual usable files. `FREE_BYTES` describes currently free extents, not future growth.
- **Growth permission:** `AUTOEXTENSIBLE = 'NO'` means Oracle will not automatically enlarge that file. A positive difference between two size fields alone does not enable growth.
- **Growth ceiling:** for an autoextensible file, `CONFIGURED_GROWTH_MIB` reports remaining configured headroom. It does not reserve or prove storage capacity.
- **Growth increment:** `INCREMENT_BY` is measured in blocks, so the query multiplies it by the tablespace block size. `NEXT` controls the minimum growth increment, rather than the exact size of every allocation.

[`DBA_DATA_FILES`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/DBA_DATA_FILES.html) defines the file fields, and [Oracle's datafile administration guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-data-files-and-temp-files.html) explains growth increments.

There is an important visibility caveat: `DBA_FREE_SPACE` has no row for a file with no free extents, and offline locally managed files can also lack extent information. The zeroes produced by `NVL` mean “no free-extent row was returned”; interpret them only after checking availability. Do not turn a failed dictionary query into a zero-space measurement. [Oracle documents these missing-row cases](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/DBA_FREE_SPACE.html).

Avoid a capacity report built from `SUM(MAXBYTES)` alone. Autoextend can be disabled, its settings can be zeroed when disabled, and storage can run out before the configured ceilings are reached. Several files may compete for the same backing space. [The file specification reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/file_specification.html) describes the behavior of `AUTOEXTEND`, `NEXT`, and `MAXSIZE`.

## Confirm that the backing storage can grow

Use the returned `FILE_NAME` values to identify the actual filesystem, volume, or ASM disk group. Check available capacity there, account for other consumers, and inspect the database alert log and operating-system errors around the failure time. A filesystem check on the SQL client's laptop says nothing about a database server's datafiles.

For ASM, ask the ASM administrator to assess usable capacity and redundancy requirements; raw `FREE_MB` is not the same as safely allocatable file space. Oracle documents `USABLE_FILE_MB` and `REQUIRED_MIRROR_FREE_MB` in [`V$ASM_DISKGROUP`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-ASM_DISKGROUP.html).

Also check file-size and file-count limits, the `DB_FILES` limit before adding a file, and any PDB storage limit. The datafile's `MAXSIZE` is only one constraint. A PDB can have a separate `STORAGE (MAXSIZE ...)` limit, and `MAXSIZE UNLIMITED` on a file does not remove physical or database limits. [Oracle documents datafile limits](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/DB_FILES.html) and [PDB storage restrictions](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ALTER-PLUGGABLE-DATABASE.html).

## Check the segment owner's quota

Quota failure is a separate diagnosis. `ORA-01536` reports a tablespace quota exceeded; `ORA-01950` reports insufficient quota privileges. Do not reinterpret every `ORA-01653` or `ORA-01654` as a quota problem. Read the full stack and check quota alongside capacity when tracing why the owner cannot allocate space. [Oracle distinguishes allocation failures from quota failures](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-space-for-schema-objects.html), and documents [`ORA-01950`](https://docs.oracle.com/en/error-help/db/ora-01950/).

Use the segment owner from the error or dictionary, which may differ from the user running the insert:

```sql
SELECT username, tablespace_name, bytes, max_bytes,
       CASE WHEN max_bytes = -1 THEN NULL
            ELSE GREATEST(max_bytes - bytes, 0)
       END AS quota_remaining_bytes
FROM dba_ts_quotas
WHERE username = 'APP'
  AND tablespace_name = 'APP_DATA';

SELECT grantee, privilege
FROM dba_sys_privs
WHERE grantee = 'APP'
  AND privilege = 'UNLIMITED TABLESPACE';
```

`MAX_BYTES = -1` means unlimited quota on that tablespace; the query deliberately leaves remaining bytes null for that case. A missing quota row is not evidence of unlimited quota. Check the second query: `UNLIMITED TABLESPACE` overrides explicit quotas and is granted to users, not roles. If neither a quota nor that privilege exists, the owner has no allocation allowance on this tablespace. [`DBA_TS_QUOTAS`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/DBA_TS_QUOTAS.html), [`DBA_SYS_PRIVS`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/DBA_SYS_PRIVS.html), and [Oracle's user-management guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/creating-user-accounts.html) describe these rules.

## Apply the repair that matches the constraint

Choose one appropriate capacity change after confirming the target PDB, tablespace, file, permissions, and available storage. The paths and sizes below are illustrative. Replace paths with verified database-server paths, and choose sizes above the current file size but within the approved storage budget and platform limits. Managed database services may require their provider's administrative procedures.

### Smallfile tablespace: permit bounded growth

If the existing file is below 16 GiB and enough backing capacity is available, this example enables growth in increments of at least 128 MiB, up to a total file size of 16 GiB:

```sql
ALTER DATABASE DATAFILE '/u02/oradata/APP_PDB/app_data01.dbf'
  AUTOEXTEND ON NEXT 128M MAXSIZE 16G;
```

This can address disabled autoextend or a ceiling that is too low. It does not immediately add 16 GiB of space. Use the exact file from the diagnostic report, and execute through an appropriately privileged connection to its container. [Oracle documents this `ALTER DATABASE` datafile operation](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ALTER-DATABASE.html).

If the policy calls for explicit growth instead, and the file is currently smaller than 12 GiB, a bounded manual resize is an alternative:

```sql
ALTER DATABASE DATAFILE '/u02/oradata/APP_PDB/app_data01.dbf'
  RESIZE 12G;
```

`12G` is the desired total size, not an increment. Do not use a smaller target while responding to an allocation failure. A successful resize supplies space without promising future automatic growth.

When another datafile is the appropriate choice, this filesystem example adds one to a **smallfile** tablespace. Confirm that the new path does not already exist, that its directory is usable by the database, and that file-count limits permit it:

```sql
ALTER TABLESPACE app_data
  ADD DATAFILE '/u02/oradata/APP_PDB/app_data02.dbf'
  SIZE 2G AUTOEXTEND ON NEXT 128M MAXSIZE 8G;
```

For ASM or Oracle Managed Files, follow that database's established file naming and destination configuration instead of copying this filesystem path. [Oracle documents adding and resizing datafiles](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-data-files-and-temp-files.html).

### Bigfile tablespace: change its single file through the tablespace

A bigfile tablespace has one datafile; adding another is not an option. With the same capacity checks and an appropriate ceiling, use:

```sql
ALTER TABLESPACE app_data
  AUTOEXTEND ON NEXT 128M MAXSIZE 16G;
```

For planned manual growth, the corresponding form is `ALTER TABLESPACE app_data RESIZE 12G`, again only when the current file is smaller than that total. [The `ALTER TABLESPACE` reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ALTER-TABLESPACE.html) documents these bigfile operations.

### Quota exhausted: change the owner's allowance

If quota is the confirmed constraint, the following example sets `APP`'s total allowance on `APP_DATA` to 12 GiB:

```sql
ALTER USER app QUOTA 12G ON app_data;
```

Choose an allowance that covers existing usage and the planned growth of all that owner's segments in the tablespace. This changes permission to allocate; it creates no physical capacity. A tablespace-specific quota is sufficient for this repair, without granting database-wide `UNLIMITED TABLESPACE`. [Oracle documents the `ALTER USER` quota clause](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ALTER-USER.html).

Do not start by rebuilding indexes, moving tables, or deleting rows. Those operations have their own space and application consequences. Also, `COALESCE` is unnecessary for locally managed tablespaces; Oracle manages their free extents. [The tablespace administration guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-tablespaces.html) explains that distinction.

## Verify recovery with the failed workload

Rerun the connection, tablespace, per-file, and quota queries that established the problem. Confirm the intended setting changed in the intended PDB, and verify remaining backing-storage capacity. Enabling autoextend alone may leave the current file size unchanged until more space is needed.

Then retry the failed operation only after checking its transaction and job state. If resumable space allocation is enabled, the original operation may be suspended and resume when the error condition is corrected; check that state before launching a duplicate job. [Oracle's resumable allocation documentation](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-space-for-schema-objects.html) describes that behavior.

Successful execution of the affected workload, with no new allocation errors in the relevant interval, is the useful recovery check. A successful metadata query alone does not prove that the application can allocate its next extent.

For prevention, monitor currently free extents, remaining configured file growth, actual storage availability, and finite owner quotas separately. Record the growth rate and the time needed to provision capacity. That makes an approaching limit actionable before the next insert discovers it.
