# How to Rotate PostgreSQL Credentials with Infisical’s Dual-Phase User Pattern Without Downtime

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Infisical, PostgreSQL, Security, Secrets Management

Description: Rotate PostgreSQL passwords through Infisical's two-user pattern, with equivalent privileges, complete credential delivery, fresh-connection checks, and a measured application cutover.

Two database users can provide an overlap during password rotation. They cannot make an application refresh credentials, repair missing permissions, or replace an old connection pool. An interruption-free rotation needs all of those parts to work together.

Infisical's PostgreSQL rotation uses two existing login roles. It selects one username and password for applications through two mapped secrets. This guide follows **Infisical v0.167.17**, pinned to commit `e486db3cce518503423d77ab990840f0351ac7d7`, and the current [PostgreSQL rotation setup](https://infisical.com/docs/documentation/platform/secret-rotation/postgres-credentials).

## Understand initialization before enrolling users

In the pinned [SQL rotation implementation](https://raw.githubusercontent.com/Infisical/infisical/e486db3cce518503423d77ab990840f0351ac7d7/backend/src/ee/services/secret-rotation-v2/shared/sql-credentials/sql-credentials-rotation-fns.ts), creating a rotation changes **both** users' passwords, validates their connections, and publishes the first user's generated credentials. Disabling automatic rotation does not disable this initial operation.

Create a new pair for enrollment and move the application onto it after verification. Reserve the pair for this rotation; do not reuse either target user in another rotation. Enrolling two users whose old passwords are already serving traffic can break fresh authentication immediately.

Subsequent rotations change the password of the next selected user, validate a connection with it, and then publish that pair. For an illustrative 30-day interval:

| Point | Published pair | Previously published pair |
| --- | --- | --- |
| Initialization | User A, password A0 | Neither pre-enrollment password should be used |
| First rotation | User B, password B1 | A0 still authenticates |
| Second rotation | User A, password A2 | B1 still authenticates; A0 no longer does |
| Third rotation | User B, password B3 | A2 still authenticates; B1 no longer does |

The users themselves are not dropped. “Inactive” describes selection in the rotation, not PostgreSQL `NOLOGIN`. Infisical's [rotation overview](https://infisical.com/docs/documentation/platform/secret-rotation/overview) explains this overlap. Finish moving consumers before the next rotation attempt: its password change can invalidate the prior pair even if a later publication step fails. Manual rotations can shorten that window.

## Give both logins the same application permissions

Keep object ownership with a migration role and give both logins membership in a shared application role. Here, `appdb`, schema `app`, and its object-creating role `app_owner` already exist. Run this once as an authorized database administrator while connected to `appdb`; narrow the table privileges for your workload:

```sql
CREATE ROLE orders_access NOLOGIN;
CREATE ROLE orders_a LOGIN INHERIT;
CREATE ROLE orders_b LOGIN INHERIT;

GRANT orders_access TO orders_a, orders_b;
GRANT CONNECT ON DATABASE appdb TO orders_access;
GRANT USAGE ON SCHEMA app TO orders_access;
GRANT SELECT, INSERT, UPDATE, DELETE
    ON ALL TABLES IN SCHEMA app TO orders_access;
GRANT USAGE, SELECT
    ON ALL SEQUENCES IN SCHEMA app TO orders_access;

ALTER DEFAULT PRIVILEGES FOR ROLE app_owner IN SCHEMA app
    GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO orders_access;
ALTER DEFAULT PRIVILEGES FOR ROLE app_owner IN SCHEMA app
    GRANT USAGE, SELECT ON SEQUENCES TO orders_access;
```

These new logins initially have no password. Infisical will assign their passwords during creation; they are not ready for password authentication beforehand. The application roles do not need `CREATEROLE`, ownership, or superuser access.

The first grants cover existing objects. The default grants apply to future objects created by `app_owner`; repeat the appropriate defaults for other object creators. Defaults are not automatically taken from every role a creator belongs to. See [ALTER DEFAULT PRIVILEGES](https://www.postgresql.org/docs/18/sql-alterdefaultprivileges.html).

Equivalent grants are only part of equivalence. Check role-specific settings, connection limits, schema search paths, function execution permissions, and [row security policies](https://www.postgresql.org/docs/18/ddl-rowsecurity.html). A policy comparing a column with `current_user` can return different rows for `orders_a` and `orders_b` even though both inherit the same grants. Audit code that uses `session_user` or assumes one permanent login name. Do not “fix” this by granting `BYPASSRLS`; establish the intended application identity and test both users.

## Configure the separate rotation connection

Create a PostgreSQL App Connection in Infisical using a dedicated administrative login. This is a third role, separate from `orders_a` and `orders_b`, with a protected initial password. The pinned implementation rejects using the connection username as a rotation target.

The [App Connection documentation](https://infisical.com/docs/integrations/app-connections/postgres) requires permission to change the target passwords. It documents `CREATEROLE` and, where required, membership in each target role with `ADMIN OPTION`. PostgreSQL 18's [ALTER ROLE rules](https://www.postgresql.org/docs/18/sql-alterrole.html) require both for a non-superuser administering these ordinary roles. Older versions differ: PostgreSQL 14's `CREATEROLE` authority is broader. Review the deployed version and managed-service restrictions rather than treating these grants as a two-user-only security boundary.

Keep the administrative connection out of application configuration. Configure the correct host, database, port, CA trust, and certificate verification, and verify network access from Infisical or its selected gateway. A successful connection from your laptop does not establish that path. For self-hosted Infisical connecting to an internal/private IP address, the connection documentation also requires `ALLOW_INTERNAL_IP_CONNECTIONS=true`. Choose the connection's platform-managed-credentials option deliberately: enabling it also changes that connection role's password on creation.

In the target project's environment and folder, choose **Add Secret Rotation → PostgreSQL Credentials**. Configure:

| Setting | Example |
| --- | --- |
| PostgreSQL Connection | The dedicated rotation connection |
| Database Username 1 / 2 | `orders_a` / `orders_b` |
| Username / Password mapping | `ORDERS_DB_USERNAME` / `ORDERS_DB_PASSWORD` |
| Rotation interval | 30 days, adjusted after measuring cutover |
| Auto-Rotation Enabled | Disabled during the initial rehearsal |

Use unused mapping names at that folder and keep the default rotation statement unless your platform requires a reviewed customization. Confirm password-generation requirements fit the database policy. Create the rotation, check its status, and test the published pair before introducing any application traffic. Grant the application's Infisical identity read access to both mapped secrets without granting rotation administration.

## Deliver and activate one complete pair

Treat the two mapped secrets as one application configuration generation. Fetch them together from the same intended project, environment, and folder. Do not independently cache the username for a day and refresh the password every minute.

The pinned [rotation service](https://raw.githubusercontent.com/Infisical/infisical/e486db3cce518503423d77ab990840f0351ac7d7/backend/src/ee/services/secret-rotation-v2/secret-rotation-v2-service.ts) updates its mapped secrets and active index in one database transaction. That does not make two independent API reads, downstream syncs, or local variable assignments atomic. Your delivery layer must produce a coherent snapshot. If it cannot guarantee one, validate the candidate pair with a fresh connection before publishing it locally, and refetch the entire pair on a bounded authentication failure.

For a controlled fresh-login probe, securely supply libpq's host, port, database, username, verified TLS settings, and `PGPASSFILE` from that candidate generation. On Unix, the [password file](https://www.postgresql.org/docs/18/libpq-pgpass.html) must have restrictive permissions such as `0600`. Keep it out of source control and logs. This command starts a new `psql` process and will fail rather than prompt if its password is missing:

```bash
psql -X --no-password --set=ON_ERROR_STOP=1 \
  --command='SELECT current_user, session_user, current_database();'
```

Check the returned identity, then exercise a representative permitted operation using that same candidate in staging. `SELECT 1` alone does not test table, sequence, or row-policy access. Keep the currently working configuration until the candidate passes.

Publish the complete candidate through a synchronized application update. For a pool, create and warm a replacement pool or use its supported atomic credential-update mechanism, direct new work to it, and drain the old pool under the application's transaction policy. Our [connection-pool rotation guide](https://oneuptime.com/blog/post/2026-11-20-rotate-database-credentials-long-lived-pools/view) provides a HikariCP example. A process that only reads environment variables at startup needs a controlled rollout with sufficient healthy capacity.

Bound the complete delay: secret delivery, application refresh, cold workers, candidate validation, and connection transition. Keep that measured worst case plus a margin below the time until the next rotation. A thirty-day example is not evidence that every consumer refreshes within thirty days.

## Rehearse both directions and watch fresh connections

After the initial application migration, trigger one controlled rotation and confirm the new pair reaches every consumer. Include scheduled jobs, poolers with their own authentication configuration, and cold application starts. Measure errors and acquisition latency while transactions are running, then repeat in the opposite direction only after the first transition is complete.

An authorized monitoring connection can inspect remaining sessions:

```sql
SELECT usename, application_name, state, count(*) AS connections
FROM pg_stat_activity
WHERE datname = 'appdb'
  AND usename IN ('orders_a', 'orders_b')
GROUP BY usename, application_name, state
ORDER BY usename, application_name, state;
```

This is a snapshot of database sessions, not proof that dormant consumers refreshed. Password changes do not reauthenticate existing PostgreSQL sessions. An old session can continue successfully while a new connection with the same stale password fails. Track application credential-generation adoption and fresh-login results as well as session counts; never log passwords or credential-bearing connection strings.

## Recover according to the actual failure stage

The target PostgreSQL password change, Infisical's secret publication, and downstream delivery are separate stages. In the pinned implementation, target password changes precede validation and the Infisical transaction. A later failure therefore does not imply the database change was rolled back. Failure after publication can also leave the new mapped pair usable despite an error elsewhere in the workflow.

If rotation fails, stop further manual triggers, pause future automatic rotations, and inspect status, timestamps, the mapped identity, and fresh authentication. Pausing scheduling is not a rollback and does not cancel work already underway. Preserve the working application generation while diagnosing target connectivity, rotation-role authority, login validation, secret publication, or downstream refresh.

Do not restore an old secret value and assume its database password still works. The previous user may still provide a recovery path during overlap, but verify it with a fresh connection before switching. A failed attempt may already have changed that user's password. Avoid deleting and recreating the rotation as a routine repair: initialization resets both users again.

Enable the regular schedule only after both directions succeed and delayed consumers have a tested refresh path. These SQL grants and fresh-authentication checks were exercised on an isolated PostgreSQL 14.17 instance, including continued use of an existing session after its password changed. Infisical behavior was checked against the pinned source; no live Infisical rotation, managed database, TLS deployment, or application-pool integration was exercised. Rehearse those boundaries on your supported PostgreSQL release before relying on the overlap in production.
