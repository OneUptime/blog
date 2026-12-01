# ORA-12516 Under Load: How to Distinguish Exhausted `PROCESSES` and `SESSIONS` from Missing Listener Handlers and Connection Leaks

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Oracle Database, Troubleshooting, Connection Pooling, Performance, DBA

Description: Diagnose ORA-12516 by correlating listener handlers, Oracle process and session limits, PDB settings, and application pool ownership before changing capacity.

An application runs normally until traffic increases. New connections start failing with `ORA-12516`, while requests using existing connections continue to work. Raising `PROCESSES` is a tempting response, but the error alone does not establish that this parameter is exhausted.

Oracle describes ORA-12516 as the listener having no available service handler that supports the requested protocol stack. A handler can be unavailable or incorrectly configured; the investigation must establish why. Preserve the complete error, timestamp, destination, service name, and `CONNECTION_ID` when present. [Oracle's ORA-12516 explanation](https://docs.oracle.com/en/error-help/db/ora-12516/)

The examples use Oracle Database 19c and SQL*Plus, with a single-instance CDB and an application using dedicated server connections. Replace `LISTENER_APP`, `APPPDB`, `APP_USER`, and the endpoint with your deployment's values. Run listener commands on its host using the correct Oracle environment. Run administrative SQL through an existing DBA session with access to the diagnostic views and visibility into the relevant containers. A saturated instance might prevent a new diagnostic connection, too.

## Inspect the listener that rejected the connection

First compare the application's actual connection descriptor with the listener endpoint. Record the transport, service, and requested server type, including any `SERVER=DEDICATED` or `SERVER=SHARED` setting. A service visible on a different port or instance does not explain this attempt.

```bash
lsnrctl status LISTENER_APP
lsnrctl services LISTENER_APP
```

Use `status` to confirm the reached address, listening endpoints, and log location. Use `services` to inspect the requested service, its instances, and their handlers. The listener name is a command argument; omitting it can select a different listener. [Listener Control Utility](https://docs.oracle.com/en/database/oracle/oracle-database/19/netrf/listener-control-utility.html)

Read the output at both levels:

| Field | What it tells you |
| --- | --- |
| Instance `status READY` | The instance is advertised as able to accept connections |
| Instance `status BLOCKED` | The instance is advertised as unable to accept connections |
| Instance `status UNKNOWN` | Registration is static, so the listener does not know its status |
| Handler name and address | Whether the appropriate dedicated or dispatcher handler exists |
| Handler `state` | Whether that handler accepts new connections |
| Handler `established` and `refused` | Connection counts to compare across observations |

`established` is not the current number of application sessions. Dispatcher handlers can also show `current` and `max`; those describe connections for that handler, not the instance's `PROCESSES` limit. [Interpreting listener services output](https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/configuring-and-administering-oracle-net-listener.html)

Save another observation during a failure, without restarting the listener between samples. Compare the same service, instance, and handler. A rising refusal count helps locate the failure, but does not identify the resource that caused it. Conversely, a healthy snapshot after the traffic spike cannot reconstruct the earlier state.

## Measure both database limits during the incident

From the DBA SQL*Plus session, collect the instance identity and resource usage together:

```sql
ALTER SESSION SET CONTAINER = CDB$ROOT;

SELECT SYSTIMESTAMP AS sampled_at,
       instance_name, host_name, startup_time
FROM v$instance;

SELECT resource_name,
       current_utilization,
       max_utilization,
       initial_allocation,
       limit_value,
       con_id
FROM v$resource_limit
WHERE resource_name IN ('processes', 'sessions')
ORDER BY resource_name, con_id;

SHOW PARAMETER processes
SHOW PARAMETER sessions
SHOW PARAMETER spfile
```

`CURRENT_UTILIZATION` is the consumption at observation time. `MAX_UTILIZATION` is the highest consumption **since instance startup**, not the peak for the current incident. Keep the startup time with the evidence. `LIMIT_VALUE` and `INITIAL_ALLOCATION` are character columns, and the view supports `UNLIMITED` values; do not blindly cast every resource row to a number in a generic monitoring query. [V$RESOURCE_LIMIT](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-RESOURCE_LIMIT.html), [V$INSTANCE](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-INSTANCE.html)

For example, a hypothetical observation of 497 processes against a limit of 500, with a startup peak of 500, deserves investigation even if session usage remains well below its limit. That is evidence of process pressure, not proof that every ORA-12516 came from it. Correlate the timing with the matching handler's state and database alert log. Look for `ORA-00020` for the process ceiling and `ORA-00018` for the session ceiling. [ORA-00020](https://docs.oracle.com/en/error-help/db/ora-00020/), [ORA-00018](https://docs.oracle.com/en/error-help/db/ora-00018/)

`PROCESSES` and `SESSIONS` are different budgets. Dedicated connections have associated server processes, while shared server connections use dispatchers and shared servers. Background, job queue, and parallel execution processes also need capacity. Counting only application rows in `V$SESSION` therefore does not measure all process consumption. [Oracle process architecture](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/process-architecture.html), [PROCESSES reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/PROCESSES.html)

In RAC, repeat the observation on each affected instance or use `GV$RESOURCE_LIMIT` with `INST_ID`. Preserve instance identity when grouping sessions, too. Spare capacity on another instance does not rule out exhaustion on the one receiving the failed connection. Root queries also depend on the account's container visibility; a restricted view is not a complete CDB inventory. [Dynamic performance views and container visibility](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/about-dynamic-performance-views.html)

### Check the PDB's session setting separately

The root's session budget is not the whole story. In the same DBA session:

```sql
ALTER SESSION SET CONTAINER = APPPDB;
SHOW CON_NAME
SHOW PARAMETER sessions
ALTER SESSION SET CONTAINER = CDB$ROOT;
```

In 19c, the root's `SESSIONS` controls the database total, while a PDB can have its own smaller limit. Exceeding the PDB setting produces ORA-00018 even when the root has room. The PDB setting defaults to the root's value and cannot exceed it. This is a separate limit to check, not a reason to reinterpret every session rejection as ORA-12516. [SESSIONS reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/SESSIONS.html)

The evidence should now narrow the next step:

| Observation | Next investigation |
| --- | --- |
| Requested service or compatible handler is missing | Service state, registration destination, and requested protocol or server type |
| Matching handler becomes blocked while a database resource approaches its ceiling | Capacity demand and which applications or jobs consume it |
| Root has room, but the PDB reaches its session setting with ORA-00018 | That PDB's workload and session budget |
| Matching handler is ready and limits have room during the failure | Exact client route, another instance, listener traces, and accompanying database or OS errors |
| Application reports a pool checkout timeout without attempting a new physical connection | Pool ownership and connection hold time |

## Find the owners before calling it a leak

Group user sessions on the affected instance. This shows which containers, clients, and server types account for the connection population:

```sql
SELECT con_id, username, service_name,
       machine, program, server, status,
       COUNT(*) AS session_count
FROM v$session
WHERE type = 'USER'
GROUP BY con_id, username, service_name,
         machine, program, server, status
ORDER BY session_count DESC;
```

Compare multiple samples with application replica counts, pool configuration, and deployments. A larger population after adding replicas can be expected. A growing population with unchanged traffic and replica count is a lead to investigate, not a diagnosis on its own.

For a suspicious application account, inspect individual sessions:

```sql
SELECT con_id, sid, serial#, status, server,
       logon_time, last_call_et,
       machine, program, module, event, state
FROM v$session
WHERE type = 'USER'
  AND username = 'APP_USER'
ORDER BY last_call_et DESC;
```

`LAST_CALL_ET` measures time since becoming active when `STATUS` is `ACTIVE`, and time since becoming inactive when it is `INACTIVE`. It is not a universal connection age or leak timer. `EVENT` describes the current wait only when the session is waiting; otherwise it describes the most recent wait, so read it with `STATE`. [V$SESSION column definitions](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-SESSION.html)

An inactive database session can be a healthy connection sitting in an application pool. It can also belong to a connection that application code borrowed and never returned. The database's session status cannot distinguish those ownership states.

Collect the pool's borrowed, available, total, and waiting counts alongside checkout and return timings. Trace requests that finish while their connections remain borrowed. Check exception, cancellation, and early-return paths. Long transactions or slow operations can hold every connection without leaking any; compare outstanding work with outstanding checkouts.

For Oracle UCP, closing a borrowed connection returns it to the pool without physically removing the connection. Omitting that close leaves it borrowed and can cause the pool to create additional connections when none are available. At a fixed maximum, the same leak can instead exhaust the application pool before the database reaches its own limit. [Returning borrowed UCP connections](https://docs.oracle.com/en/database/oracle/oracle-database/19/jjucp/returning-borrowed-connections.html), [UCP pool size limits](https://docs.oracle.com/en/database/oracle/oracle-database/19/jjucp/controlling-pool-size.html)

## Choose a repair that matches the evidence

If handler registration is missing while capacity is available, check that the service is active on the intended instance and that its registration reaches this listener. Review `LOCAL_LISTENER`, and `REMOTE_LISTENER` where applicable, plus the client's requested protocol and server type. `ALTER SYSTEM REGISTER` requests registration; it does not create process capacity or start an inactive service. Manage RAC and Oracle Restart services through their owning tools. [Oracle listener and service registration](https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/configuring-and-administering-oracle-net-listener.html)

If the database is full, calculate the demand across the deployment before raising a limit. For example, 12 replicas with two worker processes each and a maximum of 15 physical connections per worker can request 360 connections. A rollout that temporarily doubles those replicas can request 720. Add other services, jobs, administration, and the database's background and parallel work. Treat this arithmetic as a demand estimate for the dedicated connection model, not a sizing formula for shared server or DRCP.

During recovery, bound new work and retries, fix connections that are not returned, and reduce unnecessarily large pools. Coordinate any draining or restart with the owning application so a reconnect surge does not consume the capacity just released. Do not kill every inactive session: normal pooled connections can account for many of them.

When measured demand justifies more database capacity, review memory and operating-system headroom and plan the parameter change with the DBA. In 19c, `PROCESSES` is static and cannot be set per PDB. Persist its change in the appropriate initialization configuration and schedule an instance restart; `SCOPE=BOTH` is not a live resize. Reevaluate derived session and transaction settings when changing it. [PROCESSES reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/PROCESSES.html), [ALTER SYSTEM scope](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ALTER-SYSTEM.html)

`SESSIONS` is also static in the root or a non-CDB, but 19c allows changing it with `ALTER SYSTEM` inside a PDB. Do not apply the root's restart requirement or sizing assumptions indiscriminately to a PDB. Read the effective values again after the intended change takes effect. [SESSIONS reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/SESSIONS.html)

## Verify new connections through the application route

Use the same endpoint, naming method, service, and connection mode as the application. For a deployment using Easy Connect, this SQL*Plus example prompts for the password:

```bash
sqlplus -L app_user@//db01.example.com:1522/app_rw.example.com
```

Use the application's actual alias or descriptor instead when it supplies additional settings. A successful existing pooled session does not test a new physical connection. [Starting SQL*Plus](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqpug/starting-SQL-Plus.html)

In the new session, confirm its destination:

```sql
SELECT SYS_CONTEXT('USERENV', 'CON_NAME') AS container_name,
       SYS_CONTEXT('USERENV', 'SERVICE_NAME') AS service_name,
       SYS_CONTEXT('USERENV', 'INSTANCE_NAME') AS instance_name
FROM dual;
```

These attributes identify the session's container, service, and instance. [SYS_CONTEXT reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/SYS_CONTEXT.html)

Then restore representative traffic gradually while watching physical connection creation, handler refusals, process and session usage, and pool checkout latency. After work completes, borrowed connections should return to the pool's normal baseline; the database session count need not fall to zero. Keep the original failure samples and the recovery samples together so the incident record explains both the rejected connection and the demand that produced it.
