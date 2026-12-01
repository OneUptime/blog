# Infisical Is Stuck on “Boot up migration failed”: Check Database Privileges, Locks, and Version Jumps

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Infisical, PostgreSQL, Troubleshooting, Migration

Description: Diagnose Infisical startup migration failures with read-only checks for database identity, schema privileges, object ownership, PostgreSQL blockers, migration locks, and image history.

`Boot up migration failed` is a wrapper message, not a diagnosis. In Infisical **v0.167.17**, the startup migration handler logs the underlying error with that message and exits. The useful evidence is the database error, failed migration name, or version-history explanation immediately around it.

This guide focuses on collecting that evidence. It does not clear locks, change ownership, or rewrite migration history. For a planned rollout or recovery to a previous release, use the [startup-migration upgrade guide](/blog/post/2026-11-29-infisical-startup-schema-migration-upgrade/view).

## Capture the underlying error first

For the standard Compose deployment, inspect the existing backend logs:

```bash
docker compose -f docker-compose.prod.yml logs --no-color --tail 200 backend
```

Use your actual Compose project and service name. Record the application image tag and digest, the last working version, when the failure began, and whether another instance is upgrading the same database. Keep the relevant logs before repeatedly restarting the process.

Start with the error category:

| Underlying evidence | First investigation |
| --- | --- |
| Authentication, connection, or certificate error | Database endpoint, credentials, TLS, and network path |
| Permission denied for a schema or relation | Effective role, schema privileges, and object ownership |
| Lock timeout or startup lock unavailable | Active migration owner and PostgreSQL blockers |
| Migration history does not match the image | Actual image versions and applied versus bundled migrations |
| Disk, resource, or SQL error | The named database condition or migration, rather than a generic unlock |

If a restart policy is creating a loop, capture the error and stop the failing instance while investigating. Do not stop a different instance merely because it might be the healthy migration owner.

## Connect as the application role

Configure `PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER`, and the appropriate TLS settings for the same database used by Infisical. Supply credentials through a protected password file rather than placing the connection password in shell history. An administrator connection can hide the permissions problem you are trying to reproduce.

Open a psql session without loading local startup customizations:

```bash
psql -X -v ON_ERROR_STOP=1
```

Check the connection identity and whether writes are possible at this endpoint:

```sql
SELECT current_database() AS database_name,
       session_user,
       current_user,
       current_schema() AS current_schema,
       current_setting('search_path') AS search_path,
       current_setting('transaction_read_only') AS transaction_read_only,
       pg_is_in_recovery() AS on_standby;
```

`current_user` is the role used for permission checks. A standby endpoint or a read-only session cannot perform normal schema migrations. A successful connection from your laptop also does not establish that the application host has the same network and TLS access.

The remaining schema-qualified examples assume Infisical's tables are in `public`. Replace that schema if your deployment uses another one; check the actual application connection settings as well as this diagnostic session's search path.

## Separate schema privileges from object ownership

Check database access and the two distinct schema permissions:

```sql
SELECT has_database_privilege(current_user, current_database(), 'CONNECT') AS can_connect,
       has_schema_privilege(current_user, 'public', 'USAGE') AS schema_usage,
       has_schema_privilege(current_user, 'public', 'CREATE') AS schema_create;
```

These checks answer different questions. Being able to connect does not grant permission to create a table. Schema `USAGE` does not imply schema `CREATE`. PostgreSQL documents these as separate [privilege inquiry functions](https://www.postgresql.org/docs/18/functions-info.html).

If the error names an existing table or sequence, inspect ownership:

```sql
SELECT n.nspname AS schema_name,
       c.relname AS object_name,
       c.relkind AS object_kind,
       pg_get_userbyid(c.relowner) AS owner
FROM pg_class AS c
JOIN pg_namespace AS n ON n.oid = c.relnamespace
WHERE n.nspname = 'public'
  AND c.relkind IN ('r', 'p', 'S')
ORDER BY c.relname;
```

A database restored by an administrator may contain objects owned by a different role. Ordinary table grants do not automatically confer ownership rights needed for operations such as `ALTER TABLE`. Membership in an owning role can matter, so a different owner is evidence to review, not automatic proof of failure. See PostgreSQL's [ownership rules](https://www.postgresql.org/docs/18/ddl-priv.html).

Have the database administrator correct the specific schema privilege, ownership, or role-membership mismatch against your intended deployment model. Making the application a superuser or applying a blanket database grant is not a substitute for identifying the failed operation. These queries are triage checks, not a complete audit of every privilege a particular migration might need.

## Look for PostgreSQL blockers

Inspect sessions in the affected database without selecting their SQL text:

```sql
SELECT pid,
       usename,
       application_name,
       state,
       wait_event_type,
       wait_event,
       clock_timestamp() - xact_start AS transaction_age,
       pg_blocking_pids(pid) AS blocking_pids
FROM pg_stat_activity
WHERE datname = current_database()
  AND pid <> pg_backend_pid()
ORDER BY xact_start NULLS LAST, pid;
```

A nonempty `blocking_pids` array identifies sessions blocking that process from acquiring a PostgreSQL lock. Match those PIDs to the corresponding rows and application owners before deciding whether a transaction should finish or be canceled. An old transaction can hold locks even when its client is idle.

Ordinary users have limited visibility into other users' activity. Null fields can reflect that restriction, rather than an idle or harmless session. Ask a DBA or an authorized monitoring role to inspect the full picture; PostgreSQL describes the [statistics visibility rules](https://www.postgresql.org/docs/18/monitoring-stats.html).

An empty blocker array does not rule out Infisical's application-level startup-lock coordination. An instance can be waiting between attempts to acquire that lock rather than blocked inside a PostgreSQL statement.

## Inspect migration-lock records without changing them

In the pinned release, Infisical uses `infisical_migrations`, Knex's `infisical_migrations_lock`, and a separate `infisical_migrations_startup_lock`. First discover whether they exist:

```sql
SELECT to_regclass('public.infisical_migrations') AS migration_history,
       to_regclass('public.infisical_migrations_lock') AS knex_lock,
       to_regclass('public.infisical_migrations_startup_lock') AS startup_lock;
```

A null result means that qualified relation was not found. It can indicate the wrong database or schema, or failure before initialization completed. Do not manufacture the missing tables manually.

If the tables exist and your role can read them, inspect their state:

```sql
SELECT is_locked,
       node,
       session_id,
       heartbeat_updated_at,
       clock_timestamp() - heartbeat_updated_at AS heartbeat_age
FROM public.infisical_migrations_startup_lock;

SELECT is_locked
FROM public.infisical_migrations_lock;
```

The [startup-lock implementation](https://github.com/Infisical/infisical/blob/v0.167.17/backend/src/auto-start-migrations.ts) records an owner and updates a heartbeat while migrations run. Compare observations with the named instance's logs and process state. A heartbeat that advances supports the presence of a live owner; one old timestamp alone does not authorize deleting a lock.

The startup lock and Knex lock are separate records with separate handling. Do not equate `is_locked = 1` with a stale lock or clear both records as a generic fix. The pinned startup code already contains stale-heartbeat handling. If the migration owner crashed, establish that no instance is still migrating and follow the release-specific recovery procedure with your DBA or Infisical support.

## Check image history before changing versions again

When the history table exists, collect the most recently recorded names:

```sql
SELECT id, name
FROM public.infisical_migrations
ORDER BY id DESC
LIMIT 20;
```

This is a diagnostic excerpt, not a complete comparison with the image. Use the error's migration lists and the exact deployed image to investigate further.

The [v0.167.17 history helper](https://github.com/Infisical/infisical/blob/v0.167.17/backend/src/auto-start-migrations-fns.ts) distinguishes a database containing migrations the image does not bundle from an image that also has migrations pending. Having both is treated as divergent history and rejected. If the image's bundled migrations are simply a subset of those already applied, startup can skip migration handling and continue. Therefore, an older image starting successfully is not proof that a downgrade is supported.

Check every API instance for an accidental mixed image, a mutable tag, or a rollback against an already upgraded database. For a large version jump, review the [official upgrade guidance](https://infisical.com/docs/self-hosting/guides/upgrading-infisical) and release-specific requirements. Do not rename applied migrations, delete history rows, or select an arbitrary newer release solely because a migration filename contains a later date.

Once the cause is understood, retry the reviewed target or recover the matched application and database checkpoint described in the upgrade guide. A retry should follow a specific correction and verification, not another blind restart.

The SQL examples were exercised against an isolated PostgreSQL database, including restricted roles and a real blocking transaction. Migration-table rows were synthetic query fixtures; no Infisical migration, heartbeat process, or production recovery was executed. Validate the same evidence against your installed release before making a change.
