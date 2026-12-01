# How to Upgrade Self-Hosted Infisical Safely When Schema Migrations Run at Startup

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Infisical, PostgreSQL, Docker, Migration

Description: Plan a self-hosted Infisical upgrade around startup migrations, rehearse against a restored database, control the application rollout, and recover with a matched image and backup.

Starting a newer Infisical image can change your database before the application starts serving requests. An upgrade therefore needs a database recovery plan as well as a container rollout plan.

Infisical's [upgrade guide](https://infisical.com/docs/self-hosting/guides/upgrading-infisical) says schema migrations run automatically during startup for versions from `v0.111.0-postgres` onward. This article uses **v0.167.17** as the source reference and example target, not as a claim that every older installation can upgrade directly to it. Review the release notes and the [upgrade planning tool](https://upgrade.infisical.com/) for your actual starting version.

## Understand the startup boundary

In the [pinned startup entry point](https://github.com/Infisical/infisical/blob/v0.167.17/backend/src/main.ts), Infisical awaits migration handling before constructing the server and opening its listener. A container that has started is not necessarily an application ready to accept traffic.

The migration implementation coordinates instances with a startup lock and heartbeat. Another instance can wait for the migration owner; waiting is not evidence that it should also run the migration manually. In this release, API-enabled processes perform migrations, while worker-only processes skip them. Starting a worker is therefore not a substitute for completing the API migration step.

The lock coordinates migration execution. It does not establish that an old application image can safely read and write the newer schema, or that every migration can be undone as one transaction. The [pinned implementation](https://github.com/Infisical/infisical/blob/v0.167.17/backend/src/auto-start-migrations.ts) explicitly accommodates operations such as concurrent index creation that cannot run inside a transaction.

For the walkthrough below, use a **single-backend Docker Compose deployment with a planned maintenance window**. The service is named `backend`, matching the official Compose example, and PostgreSQL and Redis are already running. Adapt the service name to your installation. A deployment with multiple API replicas, separate workers, audit databases, or other storage needs the equivalent coordinated plan across those components.

## Rehearse the complete version change

Before changing production, record the current application image tag and digest, database version, deployment configuration, and the target image. Pin PostgreSQL and Redis independently; do not turn an application upgrade into an accidental dependency upgrade.

Create a recoverable backup of the current database and its matching encryption and authentication configuration. The [Infisical backup and restore guide](/blog/post/2026-11-29-infisical-postgresql-backup-restore-keys/view) covers why the original keys and a successful application-level recovery test matter. Include additional databases and external state used by your deployment.

Restore that backup into an isolated staging environment, start the recorded old application version, and confirm that it works. Then apply the proposed target image and observe the migration. Restrict outbound integrations so the rehearsal cannot rotate production credentials, send notifications, or synchronize secrets into production systems.

Record the migration duration, database load, errors, and the time needed for a working API. Test a known recovery-probe secret, a representative machine identity, permissions, and a reversible write in a test project. Also rehearse restoring the pre-upgrade database with the old image. A rehearsed recovery gives the maintenance window a usable fallback.

## Pin and validate the application release

Keep your existing Compose file, environment file, volumes, and network settings. Add a release override named `compose.release.yml`:

```yaml
services:
  backend:
    image: "${INFISICAL_IMAGE:?Set the reviewed Infisical image tag or digest}"
```

This override changes only the application image. Keep it as part of the deployment configuration after the upgrade and use it consistently for future operations. Omitting it later could select the older image or an unpinned image from the base file.

From the existing deployment directory, set the reviewed target and validate the merged configuration before pulling it:

```bash
set -euo pipefail
export INFISICAL_IMAGE='infisical/infisical:v0.167.17'

docker compose -f docker-compose.prod.yml -f compose.release.yml config --quiet
docker compose -f docker-compose.prod.yml -f compose.release.yml pull backend
```

Replace the example target with the tag or immutable digest selected for your upgrade. Keep that value available in the deployment environment for subsequent commands.

[`config --quiet`](https://docs.docker.com/reference/cli/docker/compose/config/) validates the resolved model without printing the environment configuration. [`pull backend`](https://docs.docker.com/reference/cli/docker/compose/pull/) downloads the selected application image without starting it. A successful pull has not run any migration or established database compatibility.

## Stop old writers, then take the recovery checkpoint

Enter the maintenance window and block incoming application traffic. Stop or pause any separately deployed workers and integrations that can write to the same database. For this single-backend example:

```bash
docker compose -f docker-compose.prod.yml -f compose.release.yml stop backend
```

Take the final pre-upgrade backup now, while old application writers are stopped. Verify that the backup and matching configuration are accessible and record the recovery checkpoint. Keep PostgreSQL and Redis available; this operation does not require deleting volumes or recreating the whole stack.

If you cannot stop all writers, use a separately rehearsed rollout and recovery strategy that accounts for those concurrent writes. A migration lock alone does not provide that strategy.

## Start the target and observe the migration

Start only the backend using the image already pulled:

```bash
set -euo pipefail
docker compose -f docker-compose.prod.yml -f compose.release.yml \
  up -d --no-deps --pull never backend
docker compose -f docker-compose.prod.yml -f compose.release.yml ps backend
docker compose -f docker-compose.prod.yml -f compose.release.yml \
  logs --follow --tail 100 backend
```

[`--no-deps`](https://docs.docker.com/reference/cli/docker/compose/up/) keeps this command from starting dependencies, and `--pull never` uses the locally available image. Neither flag disables Infisical's startup migrations. Stop following the logs with Ctrl-C when you have enough evidence; the backend was started in detached mode.

Inspect migration completion or failure messages and confirm that the API becomes available. Do not use a single log phrase as the acceptance test: an image may have no pending migrations, and migration completion alone does not verify authentication, decryption, permissions, or integrations.

Use the timing observed in staging when configuring startup allowances in your orchestrator or monitoring. A database migration may take longer than normal process startup. Repeatedly killing the migration owner because it has not yet opened the API port can turn a slow upgrade into a recovery incident.

Before reopening traffic, repeat the functional checks from staging. If there are separate worker services, bring them back on the reviewed compatible release only after the API migration step and checks pass. Resume outbound integrations deliberately and monitor application errors and database load.

## Treat a failed migration as a database incident

If startup reports a migration failure, keep traffic closed and stop the failing backend to prevent repeated attempts through its restart policy. Preserve logs and the exact image reference, then inspect the database error and release-specific guidance. Check connectivity, database permissions, storage capacity, and whether another instance owns an active migration.

Do not delete migration-history or lock rows merely to make startup proceed. Establish whether a migration is still running and what has already changed. Some failures can be corrected and retried; others require restoring the recovery checkpoint. Do not assume the entire attempt rolled back.

Likewise, switching the image tag back is not a database rollback. An older image might even start against a database with newer migration history; that does not prove application compatibility. The official downgrade procedure restores a database snapshot compatible with the old image before starting that image.

For recovery, stop every application writer, restore the pre-upgrade database and associated configuration into the intended recovery destination, and deploy the recorded old image. Verify functionality before routing traffic to it. If production writes were accepted after the checkpoint, account for the data that restoring that checkpoint would discard.

The Compose override and configuration checks here were validated with the native Compose parser. No Infisical containers or migrations were run for this article. Your staged rehearsal establishes whether the particular version transition, data volume, and integration set are ready for production.
