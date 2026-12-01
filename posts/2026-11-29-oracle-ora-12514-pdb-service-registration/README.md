# ORA-12514 After a PDB Restart: How to Trace Service Registration with `lsnrctl services`, `LOCAL_LISTENER`, and `ALTER SYSTEM REGISTER`

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Oracle Database, Troubleshooting, Database Networking, DBA

Description: Trace ORA-12514 after a PDB restart by checking the requested service, PDB state, active services, listener registration, and root or PDB LOCAL_LISTENER settings.

An application reconnects after a pluggable database restart and receives `ORA-12514`. The listener process is running, and a local administrator can connect to the database. Those observations do not establish that the application's service is available through its network endpoint.

Oracle defines this error as a listener receiving a request for a service it does not know. The service might still be registering, might be inactive, or might belong to a different listener endpoint. Start by preserving the complete error and connection descriptor, including `CONNECTION_ID` when present. [Oracle's ORA-12514 explanation](https://docs.oracle.com/en/error-help/db/ora-12514/)

The examples below use Oracle Database 19c, SQL*Plus, and a single-instance CDB. They assume an existing application service with internal name `app_rw`, network name `app_rw.example.com`, and PDB `APPPDB`. Replace these names with observed values. Administrative SQL requires a DBA session on the correct CDB; listener commands require the appropriate Oracle software environment on the listener host.

For Oracle Restart, RAC, or Global Data Services, use the observations to locate the failure, then repair services and listener configuration through their owning management tools. The manual changes shown here apply to an unmanaged single-instance deployment.

## Match the client request to the listener

Write down the hostname, port, and service from the failing application configuration. For example:

```text
//db01.example.com:1522/app_rw.example.com
```

Here `1522` is the listener port and `app_rw.example.com` is the requested service. A TNS alias, PDB name, CDB instance SID, and service network name are different identifiers, even when an installation gives them similar values.

On the listener host, select the listener that serves that endpoint:

```bash
lsnrctl status LISTENER_APP
lsnrctl services LISTENER_APP
```

Use the `Connecting to` address and listening endpoints in `status` to confirm which process you inspected. Record its parameter-file and log paths. A successful check of a default listener on port 1521 says little about an application using port 1522.

In `services`, locate the exact requested network name, its instance, and its handlers. `READY` indicates an instance can accept connections. `UNKNOWN` indicates a static registration; it does not demonstrate successful dynamic registration. Save the output before making changes. [Listener Control Utility](https://docs.oracle.com/en/database/oracle/oracle-database/19/netrf/listener-control-utility.html)

If the service is already present and ready, compare timestamps and client destinations before changing database parameters. DNS, a connection descriptor with multiple addresses, a proxy, or a RAC SCAN can lead different attempts to different listeners. Trace the listener that handled the failed attempt.

`tnsping` can help inspect alias resolution and listener reachability, but it does not test a database login. A successful ping cannot prove that the requested PDB service accepts sessions. [Testing Oracle Net connections](https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/testing-connections.html)

## Check the PDB and service separately

Use the database host's configured environment for the intended CDB. A local administrative connection bypasses the failing network service:

```bash
sqlplus / as sysdba
```

In that SQL*Plus session:

```sql
ALTER SESSION SET CONTAINER = CDB$ROOT;
SHOW CON_NAME

SELECT con_id, name, open_mode, restricted
FROM v$pdbs
WHERE name = 'APPPDB';

SELECT name, network_name, pdb, con_id
FROM v$services
WHERE pdb = 'APPPDB'
ORDER BY name;

SELECT name, network_name, con_id, blocked
FROM v$active_services
ORDER BY con_id, name;
```

`V$PDBS` reports the PDB's state on this instance. `MOUNTED` means it is not open; `RESTRICTED = YES` limits who can connect. An application that writes normally needs its PDB open read/write. Investigate an unexpected state before treating the problem as registration. [V$PDBS reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-PDBS.html)

`V$SERVICES` associates a service with its PDB and exposes both `NAME` and `NETWORK_NAME`. Compare the client's requested service against `NETWORK_NAME`, retaining `NAME` for service administration. A service attached to the root is not a replacement for the application's PDB service. [V$SERVICES reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-SERVICES.html)

`V$ACTIVE_SERVICES` establishes which services are active on the instance and whether they are blocked. Match the application's service and container, rather than assuming every listed service belongs to the PDB. In RAC, repeat the investigation on the relevant instances or use the corresponding `GV$` views with `INST_ID`. [V$ACTIVE_SERVICES reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-ACTIVE_SERVICES.html)

These observations determine the next step:

| Observation | Next investigation |
| --- | --- |
| PDB is mounted | Why reopening failed or never happened |
| PDB is open, but expected service is absent from the service inventory | Wrong service name, wrong PDB, or missing configuration |
| Service exists but is absent from active services | Service startup and its management policy |
| Service is active but absent from the reached listener | Registration destination, listener availability, or registration rejection |
| Service is present and ready at that listener | Actual client destination and a fresh authenticated connection |

If an unmanaged PDB is mounted and should be open read/write, the DBA can open that specific PDB from the root:

```sql
ALTER PLUGGABLE DATABASE APPPDB OPEN READ WRITE;
```

Do not apply this to a standby or a PDB intentionally kept closed. Capture any opening error and resolve it before proceeding.

If the PDB is open and the existing **user-defined** service is inactive, start it through its owner. Use SRVCTL for Oracle Restart or Clusterware services. For an unmanaged service only, use its internal `NAME` in the owning PDB:

```sql
ALTER SESSION SET CONTAINER = APPPDB;
BEGIN
  DBMS_SERVICE.START_SERVICE(service_name => 'app_rw');
END;
/
ALTER SESSION SET CONTAINER = CDB$ROOT;
```

Rerun the active-service query. This call starts an existing service; it does not create one or repair an incorrect PDB association. Do not use it for services managed by Restart, Clusterware, or Global Data Services. [DBMS_SERVICE.START_SERVICE](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_SERVICE.html)

Oracle creates a default service for each PDB and recommends user-defined services for applications. Finding the default service does not establish that the application's custom service started. [Managing PDB services](https://docs.oracle.com/en/database/oracle/oracle-database/19/multi/administering-pdbs-with-sql-plus.html)

## Inspect registration addresses in both containers

Once the service is active, inspect where the database is trying to register it:

```sql
ALTER SESSION SET CONTAINER = CDB$ROOT;
SHOW PARAMETER local_listener
SHOW PARAMETER remote_listener
SHOW PARAMETER spfile

ALTER SESSION SET CONTAINER = APPPDB;
SHOW PARAMETER local_listener

ALTER SESSION SET CONTAINER = CDB$ROOT;
```

`LOCAL_LISTENER` describes listeners on the database instance's host. Its default is TCP on that host at port 1521. A blank setting is therefore meaningful; it is not proof of a missing configuration. In this example the intended port is 1522, so that default would need investigation. The parameter is modifiable in a PDB, which is why checking only the root can miss an override. [LOCAL_LISTENER reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/LOCAL_LISTENER.html)

If the setting is an alias, resolve it using the database server's Oracle Net configuration and naming method. An alias that works on a developer laptop proves nothing about server-side registration. Inspect the applicable Oracle home and `TNS_ADMIN`, rather than editing the first `tnsnames.ora` you find.

A registration alias contains a listener address, without an application's `CONNECT_DATA` section. For example, the database server's `tnsnames.ora` could contain:

```text
LISTENER_APP =
  (ADDRESS = (PROTOCOL = TCP)(HOST = db01.example.com)(PORT = 1522))
```

The alias and listener happen to share a name here; matching their names does not connect them automatically. Compare the resolved address with the endpoint observed in `lsnrctl status`. Dynamic registration is performed by LREG. It does not require adding a static PDB entry to `listener.ora`. [Configuring dynamic service registration](https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/configuring-and-administering-oracle-net-listener.html)

For the unmanaged example, suppose the root's destination is wrong and the PDB inherits it. Record the old value, then test the correct local address in memory:

```sql
ALTER SESSION SET CONTAINER = CDB$ROOT;
ALTER SYSTEM SET LOCAL_LISTENER =
  '(ADDRESS=(PROTOCOL=TCP)(HOST=db01.example.com)(PORT=1522))'
  SCOPE=MEMORY;
ALTER SYSTEM REGISTER;
```

Use the listener's real address on the database host, not a client-side NAT address or a remote SCAN endpoint. If the PDB has an explicit override, review and correct that setting in its own container instead; changing the root does not replace a PDB override. Avoid `CONTAINER=ALL` as a troubleshooting shortcut because it changes inheritance across PDBs.

After verifying recovery, persist the intended setting through the deployment's configuration process. For a root using an SPFILE, `SCOPE=BOTH` updates memory and persistent configuration; with a PFILE, update the managed initialization file. A memory-only root change disappears at instance shutdown. A memory-only PDB change can disappear when that PDB closes and reopens. [ALTER SYSTEM parameter scope and inheritance](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ALTER-SYSTEM.html)

## Request registration, then observe the result

If the destination was already correct, request registration from the root without changing it:

```sql
ALTER SESSION SET CONTAINER = CDB$ROOT;
ALTER SYSTEM REGISTER;
```

Oracle documents a default LREG discovery interval of 60 seconds when a listener starts after the instance. `ALTER SYSTEM REGISTER` requests registration immediately. It does not open a PDB, start an inactive service, correct an address, or make a stopped listener available. The documented interval is not a promise that every PDB recovery completes within 60 seconds. [Service registration and LREG timing](https://docs.oracle.com/en/database/oracle/oracle-database/19/rilin/about-service-registration-for-an-oracle-rac-database.html)

Back in a shell on the listener host:

```bash
lsnrctl services LISTENER_APP
```

Compare the result with the saved output. If the service remains absent, collect the database alert log and listener log for the registration attempt. Check server-side address resolution, connectivity to that address, and listener registration restrictions. Use the error's connection ID where available to correlate the client attempt. Avoid repeatedly restarting a shared listener or relaxing registration restrictions before locating the failure.

Changing `SERVICE_NAMES` is not the general repair for a missing PDB application service. Customer use of that parameter is deprecated in 19c; use the appropriate service-management tools. [Oracle listener administration guidance](https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/configuring-and-administering-oracle-net-listener.html)

## Verify through the application path

From the application host or an equivalent network location, establish a new session using the same endpoint and service. SQL*Plus prompts for the password, keeping it out of the command line:

```bash
sqlplus -L app_user@//db01.example.com:1522/app_rw.example.com
```

Use the application's real TNS alias or wallet configuration when applicable. This Easy Connect example assumes that naming method is enabled. [Starting SQL*Plus and connecting](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqpug/starting-SQL-Plus.html)

In the new application-user session:

```sql
SELECT SYS_CONTEXT('USERENV', 'CON_NAME') AS container_name,
       SYS_CONTEXT('USERENV', 'SERVICE_NAME') AS service_name
FROM dual;
```

Confirm the intended PDB and service, then perform an appropriate application read or health check. These context attributes report the session's actual destination. A surviving connection in a pool is not evidence that new connections work. [SYS_CONTEXT reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/SYS_CONTEXT.html)

If the incident followed a **CDB restart** and the PDB remained mounted, review its saved open state. Return to the DBA SQL*Plus session before the next commands. Where automatic reopening is intended, save it only after confirming the desired mode, from the root:

```sql
ALTER SESSION SET CONTAINER = CDB$ROOT;
ALTER PLUGGABLE DATABASE APPPDB SAVE STATE;

SELECT con_name, instance_name, state, restricted
FROM dba_pdb_saved_states
WHERE con_name = 'APPPDB';
```

`SAVE STATE` preserves the PDB's open mode across a CDB restart; it does not replace service startup policy or listener registration. The saved-state view records the instance and mode. [PDB administration](https://docs.oracle.com/en/database/oracle/oracle-database/19/multi/administering-pdbs-with-sql-plus.html), [DBA_PDB_SAVED_STATES](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/DBA_PDB_SAVED_STATES.html)

Keep the original and corrected registration addresses, PDB state, active-service inventory, listener output, and fresh connection result with the incident. Together they show which layer failed and whether the repair will survive the next restart.
