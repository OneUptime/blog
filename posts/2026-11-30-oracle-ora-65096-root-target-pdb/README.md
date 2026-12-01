# ORA-65096 When Creating an Oracle User: Are You in `CDB$ROOT` Instead of the Target PDB?

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Oracle Database, Troubleshooting, User Management, PDB, DBA

Description: Diagnose ORA-65096 by checking the current Oracle container, choosing a local or common user deliberately, and creating a minimally privileged account in the target PDB.

You connect as an administrator, run `CREATE USER app_user ...`, and receive `ORA-65096: invalid common user or role name`. Before adding `C##` to the username, check where that session is connected. An application account intended for one pluggable database may be getting created in `CDB$ROOT`.

Oracle's error describes an invalid **common** account name. Its documentation also shows a newer message that explicitly names the required prefix. The useful question is whether you intended to create a common user at all. [Oracle's ORA-65096 explanation](https://docs.oracle.com/en/error-help/db/ora-65096/)

This guide follows Oracle Database 19c documentation and uses SQL*Plus examples. `APPPDB`, `pdb_admin`, `app_user`, and `app_rw.example.com` are illustrative names. The main workflow assumes an ordinary application PDB, an existing service for it, and an administrator authorized to create users and grant the required privileges there.

## Establish the session's container

Run this in the same session that produced the error:

```sql
SHOW CON_NAME

SELECT SYS_CONTEXT('USERENV', 'SESSION_USER') AS session_user,
       SYS_CONTEXT('USERENV', 'CON_NAME') AS container_name,
       SYS_CONTEXT('USERENV', 'SERVICE_NAME') AS service_name
FROM dual;
```

`SHOW CON_NAME` is a SQL*Plus command. The query also works in clients that execute ordinary SQL. `CON_NAME` identifies the current container; `SERVICE_NAME` reports the session's service. Check the returned values rather than inferring them from a saved connection's display name. [SHOW reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqpug/SHOW.html), [SYS_CONTEXT reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/SYS_CONTEXT.html)

Connecting as `SYSTEM` does not tell you whether you reached the root or a PDB. Neither does selecting an application schema in a tool. `ALTER SESSION SET CURRENT_SCHEMA` changes how unqualified object names resolve; it does not select another container or give the session additional privileges. [ALTER SESSION reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ALTER-SESSION.html)

## Choose the account scope before the name

Oracle separates account identity from the privileges granted to that account:

| Intended account | Create it in | Scope |
| --- | --- | --- |
| Local application user | The target PDB | One independent account and schema in that PDB |
| CDB common user | `CDB$ROOT` | One identity across the CDB root and its PDBs; privileges still determine access |
| Application common user | An application root | An identity shared within that application container |

Two different PDBs can each contain a local `APP_USER`. Those are independent accounts. A CDB common user has a shared identity, but does not automatically receive permission to log in or query application data everywhere. [Oracle account scope](https://docs.oracle.com/en/database/oracle/oracle-database/19/multi/overview-of-the-multitenant-architecture.html), [Local user account rules](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/creating-user-accounts.html)

For `CREATE USER`, root context defaults to `CONTAINER=ALL`; ordinary PDB context defaults to `CONTAINER=CURRENT`. Adding `CONTAINER=CURRENT` while staying in `CDB$ROOT` cannot create a root-local application user. You must first connect or switch to the intended PDB. [CREATE USER container rules](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/CREATE-USER.html)

That is why simply renaming `app_user` to `c##app_user` can make the statement succeed while leaving the original deployment mistake unresolved. If the application belongs in one PDB, create its local account there.

## Check the naming rule without changing it

In the administrator's session, inspect the effective prefix:

```sql
SHOW PARAMETER common_user_prefix
```

For a CDB root, the default is `C##`. Common-user names must start with the configured prefix, compared without regard to case. Local-user names must not start with that reserved prefix; they also cannot start with `C##`, even if the configured prefix differs.

An application root has a different default: its prefix is an empty string. Do not assume that every container other than `CDB$ROOT` follows the ordinary PDB workflow. If your installation uses application containers, confirm whether you are in an application root or one of its application PDBs. [COMMON_USER_PREFIX reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/COMMON_USER_PREFIX.html)

Keep prefix changes out of this repair. Oracle cautions that removing prefix separation can create naming conflicts when PDBs move between CDBs or reopen. Unsupported hidden-parameter workarounds also leave the intended account scope unresolved. Use the documented account type and container instead.

## Find the target PDB and its service

If you do not know the service, have a DBA inspect the intended CDB from the root with appropriate access to these views:

```sql
SELECT con_id, name, open_mode, restricted, application_root
FROM v$pdbs
WHERE name = 'APPPDB';

SELECT name, network_name, pdb
FROM v$services
WHERE pdb = 'APPPDB'
ORDER BY name;
```

Confirm that `APPPDB` is the intended ordinary PDB and is available for read/write provisioning. `V$PDBS` distinguishes its open mode, restricted access, and application-root status. If it is mounted or intentionally read-only, have its owner resolve the state before provisioning. Do not substitute `PDB$SEED` for an application PDB. [V$PDBS reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-PDBS.html)

`V$SERVICES.PDB` associates a service with its PDB, and `NETWORK_NAME` gives the network name used to connect. A PDB name, instance SID, TNS alias, and service name are not interchangeable identifiers. The inventory shows the association; a fresh connection will establish whether the service is reachable. Oracle recommends user-defined services for applications. [V$SERVICES reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-SERVICES.html), [PDB service administration](https://docs.oracle.com/en/database/oracle/oracle-database/19/multi/administering-pdbs-with-sql-plus.html)

Start a fresh administrative connection through the verified service:

```bash
sqlplus -L pdb_admin@//db01.example.com:1521/app_rw.example.com
```

SQL*Plus prompts for the password because it is absent from the command line. This Easy Connect example assumes that naming method is enabled. Use your actual TNS alias or wallet configuration where required, and retain the deployment's encryption settings. [Starting SQL*Plus](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqpug/starting-SQL-Plus.html)

Rerun the context query. Stop if `CON_NAME` is not `APPPDB`.

An authorized common administrator can alternatively switch an existing session:

```sql
ALTER SESSION SET CONTAINER = APPPDB;
SHOW CON_NAME
```

This requires a common user with `SET CONTAINER` granted commonly or locally in the destination. It is not a way for a local application user to jump between PDBs. A switch uses the destination's default service unless a different service is specified, so it does not verify the application's network connection path. [Switching containers](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ALTER-SESSION.html)

## Create a local account with only the required access

In the confirmed PDB session, check whether the account already exists before retrying provisioning:

```sql
SELECT username, common, account_status
FROM dba_users
WHERE username = 'APP_USER';
```

The example uses an unquoted username, which Oracle stores in uppercase. `COMMON = NO` identifies a local account. An existing row should trigger review of that account's owner and configuration, not an automatic drop and recreate. Access to `DBA_USERS` belongs in the provisioning session; the application does not need it. [DBA_USERS reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/DBA_USERS.html), [Username rules](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/creating-user-accounts.html)

For an absent account, the following is a template. Replace `<generated-password>` with a unique generated password that satisfies the site's password policy. Keep the surrounding double quotes; the password itself cannot contain a double quote or a return character. Supply it through your approved provisioning process; keep the rendered statement out of source control, tickets, terminal recordings, and SQL spools. The SQL*Plus setting prevents an ampersand in a literal password from triggering substitution; it does not conceal the statement. [CREATE USER password rules](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/CREATE-USER.html), [SQL*Plus DEFINE behavior](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqpug/SET-system-variable-summary.html)

```sql
SET DEFINE OFF

CREATE USER app_user
  IDENTIFIED BY "<generated-password>"
  CONTAINER = CURRENT;

GRANT CREATE SESSION TO app_user CONTAINER = CURRENT;
```

The administrator needs `CREATE USER` in this PDB and authority to grant `CREATE SESSION`. User creation and login permission are separate: creating the account does not itself let it connect. `CREATE SESSION` allows login, but does not grant access to application tables. [Creating an account with minimum privileges](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/creating-user-accounts.html)

For example, if this account only reads an existing `APP_OWNER.ORDERS` table, its owner or another authorized grantor can grant that specific access in the same PDB:

```sql
GRANT SELECT ON app_owner.orders TO app_user;
```

Replace the object and privilege with the application's actual requirements. The grantor must own the object, hold that privilege with grant option, or possess the applicable administrative grant authority. Avoid adding `DBA`, broad `ANY` privileges, or `UNLIMITED TABLESPACE` just to get past user creation. [GRANT prerequisites and scope](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/GRANT.html)

If this account also owns tables, plan that separately: it needs the appropriate creation privilege and a quota on an existing application tablespace. Merely assigning a default tablespace does not allocate a quota. A runtime account that only accesses another schema's tables does not need table-creation privileges for that job. [Tablespace quota rules](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/creating-user-accounts.html)

## Verify using a fresh application-user session

Repeat the `DBA_USERS` query from the administrator session and confirm the intended local account. Then connect as that account through the same service the application will use:

```bash
sqlplus -L app_user@//db01.example.com:1521/app_rw.example.com
```

Rerun the initial context query. Expect the application username and `APPPDB`, then run an authorized application read or health check. If you granted the example table access, a minimal access check is:

```sql
SELECT 1 AS access_check
FROM app_owner.orders
WHERE 1 = 0;
```

This deliberately returns no table rows. Successful execution checks that the statement can resolve and access the example object; it does not prove that the application's complete workload or write paths work. A table-access failure is a grant or object-resolution investigation, not a reason to change the user into a common account. [SELECT requirements](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/SELECT.html)

Update the application's connection configuration if it still targets the root. Creating a local user in `APPPDB` does not make the root service a valid destination for that account.

## When a common user really is intended

Some administration tasks legitimately need a shared identity across containers. In that case, create a CDB common user from `CDB$ROOT`, using the observed prefix and a valid name, with `CONTAINER=ALL`. That requires the commonly granted `CREATE USER` privilege. Application common users instead belong in their application root and follow its account rules. [Common-user creation requirements](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/creating-user-accounts.html)

Review grants independently. Unlike `CREATE USER` in the root, `GRANT` defaults to `CONTAINER=CURRENT`. A root-only `CREATE SESSION` grant does not authorize login to every PDB. Conversely, a common grant with `CONTAINER=ALL` extends its scope and should be deliberate. [GRANT container semantics](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/GRANT.html), [Multitenant privilege behavior](https://docs.oracle.com/en/database/oracle/oracle-database/19/multi/managing-security-for-a-multitenant-environment.html)

Keep the repair evidence small: the failed statement with its password removed, the original container, the intended PDB service, the resulting account type, and the fresh login result. Those observations establish whether you fixed the deployment destination or intentionally provisioned a common account.
