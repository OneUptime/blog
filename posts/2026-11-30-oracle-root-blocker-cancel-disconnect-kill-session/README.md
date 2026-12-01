# Find Oracle Root Blockers and Choose Cancel, Disconnect, or Kill

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Oracle Database, Troubleshooting, Database Administration, SQL

Description: Trace Oracle blocking chains across RAC instances, identify the transaction owner, and choose a session action with explicit rollback, replay, and recovery checks.

Requests are piling up, and an Oracle session has spent minutes waiting for another transaction. The session with the longest wait is usually the victim. Ending that session may remove one queued request while the transaction holding the needed lock continues to block everyone else.

Find the owner at the end of the waiting chain, establish what its transaction contains, and then choose the smallest action that restores service. Cancelling a statement, waiting for a transaction to finish, and terminating a session have different consequences.

This guide targets Oracle Database 19c and ordinary application sessions in a non-CDB or a CDB/PDB, including RAC. The SQL has been reviewed against Oracle's documentation; it has not been executed against an Oracle database here. Bind variables such as `:target_inst` must be supplied through your SQL client. Numeric identifiers and SQL IDs in action examples are illustrative and must be replaced with fresh observations.

## Establish the database and container you can see

Use an administrative connection with access to the diagnostic views. In a CDB, investigate from the root when you need visibility across PDBs, using an account whose `CONTAINER_DATA` visibility includes the affected containers. A PDB connection or restricted root account cannot establish that the entire CDB has no blockers. `GV$` views add `INST_ID` to distinguish RAC instances. [Dynamic performance views](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/about-dynamic-performance-views.html)

Record the diagnostic connection's destination:

```sql
SELECT SYSTIMESTAMP AS sampled_at,
       SYS_CONTEXT('USERENV', 'DB_NAME') AS database_name,
       SYS_CONTEXT('USERENV', 'INSTANCE') AS instance_id,
       SYS_CONTEXT('USERENV', 'INSTANCE_NAME') AS instance_name,
       SYS_CONTEXT('USERENV', 'CON_ID') AS container_id,
       SYS_CONTEXT('USERENV', 'CON_NAME') AS container_name,
       SYS_CONTEXT('USERENV', 'SERVICE_NAME') AS service_name
FROM dual;
```

These values describe your connection, not the application session you will inspect. Match them against the application's actual service and incident route. [SYS_CONTEXT](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/SYS_CONTEXT.html)

Reading views and issuing session actions require separate privileges. The actions below require `ALTER SYSTEM`. For a PDB-scoped action, connect to that PDB with the privilege granted locally or commonly; changing the CDB as a whole requires a root connection and a common grant. Have the DBA use the appropriate scope instead of assuming that visibility of a session grants authority over it. [ALTER SYSTEM prerequisites](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ALTER-SYSTEM.html)

## Follow the wait to its final blocker

Start with user sessions that are currently waiting and have a valid direct blocker. Keep both the direct blocker and the final blocker in the result:

```sql
SELECT SYSTIMESTAMP AS sampled_at,
       w.inst_id AS waiter_inst,
       w.con_id AS waiter_con,
       w.sid AS waiter_sid,
       w.serial# AS waiter_serial,
       w.event,
       ROUND(w.wait_time_micro / 1000000, 1) AS current_wait_seconds,
       w.blocking_instance AS direct_inst,
       w.blocking_session AS direct_sid,
       b.con_id AS direct_con,
       b.serial# AS direct_serial,
       w.final_blocking_session_status AS final_status,
       w.final_blocking_instance AS final_inst,
       w.final_blocking_session AS final_sid,
       r.con_id AS final_con,
       r.serial# AS final_serial,
       r.username AS final_username,
       r.status AS final_session_status,
       r.module AS final_module
FROM gv$session w
LEFT JOIN gv$session b
  ON b.inst_id = w.blocking_instance
 AND b.sid = w.blocking_session
LEFT JOIN gv$session r
  ON w.final_blocking_session_status = 'VALID'
 AND r.inst_id = w.final_blocking_instance
 AND r.sid = w.final_blocking_session
WHERE w.type = 'USER'
  AND w.state = 'WAITING'
  AND w.blocking_session_status = 'VALID'
ORDER BY current_wait_seconds DESC;
```

For a chain where A waits for B and B waits for C, C is the final blocker. B can be both a victim and a blocker. Do not filter the blocker joins to `STATUS = 'ACTIVE'`: an inactive session can own an unfinished transaction.

Only interpret the final identifiers when `FINAL_STATUS` is `VALID`. Oracle follows the wait chain to obtain them; for a cycle, it selects one member as the final blocker. That is not evidence of a uniquely responsible session. `UNKNOWN`, missing joined rows, or changing results require another observation and a broader DBA investigation, not a guessed session action. The `STATE` filter also prevents interpreting a previous wait as a current one. [V$SESSION blocking and wait columns](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-SESSION.html)

Save two samples a short interval apart, together with affected request IDs and error timestamps. This query is a live observation rather than an atomic history of the incident. In particular, a SID can be reused between observations. Do not generate termination commands directly from its output.

Oracle does not guarantee read consistency for dynamic performance views and recommends copying each view to a table before sorting or joining its contents. The joined queries here illustrate the relationships to inspect. For supported multi-view analysis, have the DBA capture the required view columns into diagnostic tables and run these joins against those copies. Record each capture time: copying separate views still does not make the capture atomic. Use fresh session observations again before an action. [Dynamic performance view restrictions](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/about-dynamic-performance-views.html)

## Inspect the owner's transaction and application context

Choose one candidate from the chain. Supply its observed instance, container, SID, and serial number to this query:

```sql
SELECT SYSTIMESTAMP AS sampled_at,
       s.inst_id, s.con_id, s.sid, s.serial#,
       s.username, s.type, s.status, s.server,
       s.service_name, s.machine, s.program,
       s.module, s.action, s.client_identifier,
       s.logon_time, s.last_call_et,
       s.sql_id, s.sql_child_number,
       s.sql_exec_start, s.sql_exec_id,
       s.prev_sql_id, s.prev_child_number,
       s.event, s.state,
       t.xidusn, t.xidslot, t.xidsqn,
       t.start_time AS transaction_started,
       t.used_ublk, t.used_urec
FROM gv$session s
LEFT JOIN gv$transaction t
  ON t.inst_id = s.inst_id
 AND t.con_id = s.con_id
 AND t.ses_addr = s.saddr
WHERE s.inst_id = :target_inst
  AND s.con_id = :target_con
  AND s.sid = :target_sid
  AND s.serial# = :target_serial;
```

The join preserves the session even if no transaction row is visible. `SES_ADDR` and `SADDR` identify the session object on that instance. Record the transaction's `XIDUSN`, `XIDSLOT`, and `XIDSQN` before intervention so you can follow the same transaction afterward. Undo block and record counts indicate work associated with it; they are not a rollback completion time. [V$TRANSACTION](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-TRANSACTION.html)

Use `SQL_ID` for the current statement and `PREV_SQL_ID` as a lead to the previous statement. Neither reconstructs every statement in the transaction or proves which statement acquired a particular lock. For an idle connection, the application may have updated a row several calls ago and then waited on an external service. `LAST_CALL_ET` is time since becoming active or inactive, not transaction age. [V$SESSION statement and activity columns](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-SESSION.html)

To inspect either captured statement, supply its SQL ID and corresponding child number:

```sql
SELECT inst_id, con_id, sql_id, child_number, sql_text
FROM gv$sql
WHERE inst_id = :target_inst
  AND con_id = :target_con
  AND sql_id = :observed_sql_id
  AND child_number = :observed_child_number;
```

`SQL_TEXT` contains the first 1,000 characters; use `SQL_FULLTEXT` in a client that can display a CLOB when you need the full text. The cursor may already have left the shared pool. A missing row is not proof that the work never happened. [V$SQL](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-SQL.html)

Ask the application owner what the request was doing and where its transaction ends. A payroll batch nearly finished, an abandoned connection holding a row lock, and a worker waiting indefinitely on an HTTP call need different recovery decisions. Check whether the session is a parallel execution worker or belongs to a distributed transaction before treating it as an ordinary independent foreground session; involve the DBA for those cases.

## Choose an action from the transaction's intended outcome

| Situation | Candidate action | Decision to resolve first |
| --- | --- | --- |
| The owner can still handle the request | Let that session commit or roll back through the application's normal path | Whether the business operation is complete and correct |
| One active SQL operation should stop, but the session can recover | `CANCEL SQL` with the observed SQL ID | How the application will handle remaining transaction work |
| The transaction can finish safely before retiring its connection | `DISCONNECT SESSION ... POST_TRANSACTION` | Whether waiting for completion fits the incident's time budget |
| The whole session must end and its outstanding work must be abandoned | Immediate disconnect on the target instance, or session termination | Rollback cost, application error handling, and replay policy |

A DBA cannot commit another session's transaction by running `COMMIT` in the DBA connection. The owner must resolve it, or termination must roll back its outstanding work. Transaction control operates on the transaction in the issuing session. [Oracle transaction control](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/transactions.html)

Before **each** action, rerun the chain and owner queries. Confirm the same `INST_ID`, `CON_ID`, `SID`, `SERIAL#`, username, service, application owner, and transaction identity. For cancellation, also compare current `SQL_ID`, `SQL_EXEC_START`, and `SQL_EXEC_ID`. Stop if the session disappeared, changed identity, ceased to block, or moved on to different work. Exclude your diagnostic session and background sessions.

`SERIAL#` protects against applying a session command to a new session that reused the SID, but the query and action are still separate operations. A current application can start more work between them. Coordinate its worker or request lifecycle before intervention. [Session identity](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-SESSION.html)

### Cancel a specific active SQL statement

For an illustrative session on RAC instance 2:

```sql
ALTER SYSTEM CANCEL SQL '428,19342,@2,7m2q9k6c1h4ab';
```

The values are SID, serial number, instance ID, and SQL ID. Omitting the instance selects the issuing connection's instance. Including the SQL ID guards against cancelling a different statement after the session changes activity. Without it, an idle target can have its next statement cancelled. [Cancellation syntax](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/img_text/cancel_sql_clause.html), [CANCEL SQL behavior](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ALTER-SYSTEM.html)

The SQL ID identifies a statement, not a particular execution of that statement. The same SQL can run again, so the fresh execution check and coordination still matter.

Cancelling DML rolls back that statement. It does not establish that all earlier work in the transaction has been rolled back or that its locks have been released. [Cancelling a SQL statement](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-processes.html)

For example, suppose a request updates an order and then runs a long update of order lines without committing. Cancelling the second update leaves the first update's transaction work unresolved. The application must decide whether to roll back the request or complete its intended unit of work. Retrying the second statement automatically, or committing whatever remains, can produce a business result the user never intended. [Statement-level atomicity](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/transactions.html)

An idle blocker with earlier uncommitted DML generally needs transaction resolution. There may be no active statement whose cancellation could release the relevant locks.

### Disconnect after the transaction, or disconnect immediately

For these two examples, connect to the **target instance and target PDB**, then repeat the connection identity and target-session checks. In a non-CDB, use its database connection. The examples use the two-identifier `DISCONNECT SESSION` form documented by the 19c SQL Language Reference; do not copy the RAC `@instance` argument from a different clause. [End-session syntax](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/img_text/end_session_clauses.html)

To retire the connection after its ongoing transaction completes:

```sql
ALTER SYSTEM DISCONNECT SESSION '428,19342' POST_TRANSACTION;
```

This allows the transaction to finish. It does not make an abandoned transaction commit or roll back, so it may leave the production wait unresolved. Adding `IMMEDIATE` alongside `POST_TRANSACTION` does not override that wait while a transaction is ongoing. [DISCONNECT SESSION semantics](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ALTER-SYSTEM.html)

To abandon the session without waiting for its transaction to finish normally:

```sql
ALTER SYSTEM DISCONNECT SESSION '428,19342' IMMEDIATE;
```

Disconnect destroys the dedicated server process or shared-server virtual circuit. The immediate form recovers session state and rolls back outstanding work; it is a decision to end the whole session, with consequences for its client and connection pool. It does not erase the cost of undoing a large transaction. [DISCONNECT SESSION semantics](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ALTER-SYSTEM.html)

### Terminate a session, including one on another RAC instance

The documented RAC termination form explicitly accepts the target instance:

```sql
ALTER SYSTEM KILL SESSION '428,19342,@2' IMMEDIATE;
```

Without `@2`, the target is on the issuing session's instance. Termination rolls back outstanding transactions; `IMMEDIATE` requests full session recovery and returns control without waiting for the client to make another call. [RAC session termination](https://docs.oracle.com/en/database/oracle/oracle-database/19/racad/administering-database-instances-and-cluster-databases.html)

A successful command response is not the recovery test. Oracle may have work that cannot be interrupted, and an ordinary kill can return `ORA-00031` after marking a session for termination. Conversely, a `KILLED` row can remain until the client next uses the session even after termination. Inspect the transaction and waiters rather than repeatedly killing the same row. [Active and inactive session termination](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-processes.html)

If Application Continuity is enabled, termination can trigger replay. When the incident decision requires suppressing that replay, the documented alternative is:

```sql
ALTER SYSTEM KILL SESSION '428,19342,@2' NOREPLAY;
```

This is an alternative action, not a second command to run after the previous example. The 19c syntax lists `IMMEDIATE` and `NOREPLAY` as alternatives. `NOREPLAY` addresses Application Continuity; it does not disable a custom retry loop, queue redelivery, or a pool reconnecting. Coordinate those separately with the application owner. [Application Continuity and session termination](https://docs.oracle.com/en/database/oracle/oracle-database/19/racad/ensuring-application-continuity.html), [19c end-session grammar](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/img_text/end_session_clauses.html)

## Verify rollback, lock release, and request recovery

Keep observing the saved transaction independently of whether the session remains visible:

```sql
SELECT SYSTIMESTAMP AS sampled_at,
       inst_id, con_id, xidusn, xidslot, xidsqn,
       status, start_time, used_ublk, used_urec
FROM gv$transaction
WHERE inst_id = :target_inst
  AND con_id = :target_con
  AND xidusn = :saved_xidusn
  AND xidslot = :saved_xidslot
  AND xidsqn = :saved_xidsqn;
```

Compare samples rather than deriving a completion deadline from one undo count. The absence of a row is one observation; pair it with the original waiters' progress and application evidence. [V$TRANSACTION](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-TRANSACTION.html)

When parallel transaction recovery is involved, the DBA can also inspect its progress:

```sql
SELECT inst_id, con_id, usn, slt, seq, state,
       undoblocksdone, undoblockstotal
FROM gv$fast_start_transactions
WHERE inst_id = :target_inst
  AND con_id = :target_con
  AND usn = :saved_xidusn
  AND slt = :saved_xidslot
  AND seq = :saved_xidsqn;
```

This view covers transactions recovered in parallel; serial recovery does not appear. No row therefore does not establish that rollback is complete. [V$FAST_START_TRANSACTIONS](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-FAST_START_TRANSACTIONS.html)

Rerun the waiting-chain query. Confirm that the original sessions have passed the contested operation, rather than simply timed out or disconnected. With the application owner, perform a controlled operation against the previously blocked data through the normal service route. That checks useful lock release and recovery more directly than counting `KILLED` rows. If blockers remain or a new root appears, capture the new chain before choosing another action.

Treat cancellation and disconnection errors as transaction-boundary events in the application. Resolve or discard the affected connection according to its driver and pool behavior, establish the business operation's committed outcome, and retry only an operation designed to be safe to repeat. A database rollback cannot undo an email, external API call, or earlier committed batch. Restore traffic gradually and watch for the same transaction pattern returning.

For prevention, keep transactions short without splitting an operation that must remain atomic, avoid holding locks while waiting for user input or network services, and make rollback paths explicit on exceptions and cancellation. Record module, action, and request identifiers so the next blocker can be traced to an owner quickly. The durable fix belongs at the transaction boundary that allowed the blocking work to outlive its purpose.
