# How to Back Up and Restore Self-Hosted Infisical: PostgreSQL, `ENCRYPTION_KEY`, and `AUTH_SECRET`

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Infisical, PostgreSQL, Backup, Security

Description: Build a recoverable Infisical backup by preserving PostgreSQL data, the original encryption and authentication keys, deployment settings, and a tested restore procedure.

A successful PostgreSQL restore does not prove that Infisical can decrypt your secrets. You also need the encryption configuration that belongs to that database backup. Reinstalling Infisical with freshly generated keys can leave the database intact while the application cannot use its encrypted contents.

This guide covers an existing self-hosted deployment that explicitly configures `ENCRYPTION_KEY` and `AUTH_SECRET`. Configuration names were checked against Infisical **v0.167.17**. Recover your own deployment with its recorded application version and configuration first; upgrading is a separate operation.

## Capture a recovery set

Keep these pieces associated with the same backup identifier:

| Item | What to preserve |
| --- | --- |
| PostgreSQL | Database contents and schema, backup time, server major version, and restore instructions |
| Encryption configuration | The exact existing `ENCRYPTION_KEY`, plus any additional root-key or external KMS configuration your deployment uses |
| Authentication configuration | The exact existing `AUTH_SECRET` and other explicitly configured signing or identity-provider settings |
| Deployment configuration | Image tag and digest, Compose or Helm configuration, environment settings, certificates, and required external credentials |
| Other state | A separate recovery plan for Redis and any feature-specific external storage |

Do not generate replacement keys as part of an ordinary restore. Infisical's [self-hosting documentation](https://infisical.com/docs/self-hosting/deployment-options/aws-native) explicitly warns that a database restore cannot recover encrypted secrets without the encryption key. Store recoverable key material outside the Infisical instance it unlocks, with restricted access and encryption at rest. Keep older key versions for as long as you retain backups that require them, labeled so you can match each snapshot to its key. The [key-rotation guide](https://infisical.com/docs/self-hosting/guides/rotating-the-encryption-key) explicitly distinguishes retiring a live key from preserving it for older backups.

`AUTH_SECRET` is separate from the data-encryption key. In the [pinned login service](https://github.com/Infisical/infisical/blob/v0.167.17/backend/src/services/auth/auth-login-service.ts), it signs user access and refresh tokens. Preserve it as part of authentication continuity; changing it during recovery adds another variable to diagnose. Exact effects on credentials depend on their type and the application version. Also preserve an explicit `COOKIE_SECRET_SIGN_KEY` if you use it: the [pinned configuration reference](https://github.com/Infisical/infisical/blob/v0.167.17/docs/self-hosting/configuration/envars.mdx) documents that setting separately.

If keys are supplied by Kubernetes Secrets, a cloud secret store, or mounted files, backing up a local `.env` file alone does not capture them. Record the secret versions and the process for retrieving them during an outage. For external KMS, include access policy and key availability in the recovery drill.

## Take a PostgreSQL logical backup

Use a `pg_dump` client compatible with the source server; using the same major version avoids unnecessary compatibility differences. An older-major client cannot dump a newer-major server. Restore into the same PostgreSQL major version for the initial recovery unless you have separately tested a database upgrade.

On the backup host, configure `PGHOST`, `PGPORT`, `PGUSER`, and `PGDATABASE` for the **source** database. The database user must be able to dump all required objects. Supply its password through a protected [PostgreSQL password file](https://www.postgresql.org/docs/18/libpq-pgpass.html), using `PGPASSFILE` if needed. On Unix, that file must have mode `0600`; avoid embedding passwords in commands or logs.

For a deployment whose authoritative settings are in a protected environment file, set `INFISICAL_ENV_FILE` to that file's path. Run this in Bash:

```bash
set -euo pipefail
umask 077
: "${PGHOST:?Set the source database host}"
: "${PGDATABASE:?Set the source database name}"
: "${INFISICAL_ENV_FILE:?Set the existing environment file path}"

backup_dir="./infisical-backup-$(date -u +%Y%m%dT%H%M%SZ)"
mkdir "$backup_dir"

pg_dump --format=custom --file="$backup_dir/infisical.dump" "$PGDATABASE"
pg_restore --list "$backup_dir/infisical.dump" > "$backup_dir/archive.list"
install -m 600 "$INFISICAL_ENV_FILE" "$backup_dir/infisical.env"
printf 'Backup staged in %s\n' "$backup_dir"
```

This copies existing configuration without printing its values. Record the deployed image digest and configuration revision alongside the backup. If the effective keys come from another source, capture those through your approved secret-backup process as well.

The custom-format archive includes schema and data and is restored with `pg_restore`. The table-of-contents listing catches some obvious archive problems; it does **not** verify every data block or prove recoverability. `pg_dump` exports one database, not global roles or tablespaces. Recreate required database roles, extensions, and infrastructure separately. These distinctions are described in the [PostgreSQL backup command reference](https://www.postgresql.org/docs/18/app-pgdump.html).

`pg_dump` takes a consistent database snapshot while writers are active. It does not coordinate that snapshot with Redis, external systems, or a concurrent key rotation. Keep key configuration stable during backup and define a maintenance or quiescing procedure when the wider deployment needs a coordinated recovery point. For tighter recovery-point objectives, use your database service's tested continuous-backup or point-in-time recovery workflow in addition to logical exports.

The staged directory is sensitive: the environment file contains keys, and the database contains confidential metadata as well as encrypted data. Move the completed recovery set into your encrypted, access-controlled backup repository and verify that it can be retrieved. File permissions alone are not backup encryption.

## Restore into an isolated destination

Prepare a separate database and isolated application deployment. Keep Infisical and its background workers stopped until the database and required configuration are ready. A drill must not send mail, run secret rotations, or synchronize restored settings into production systems; restrict outbound access before starting it.

Set PostgreSQL connection variables and the password file for the **restore destination**. Confirm the destination host, port, and administrative user before running the next block. Set `backup_dir` to the retrieved backup directory.

This example creates a new database named `infisical_restore`. It assumes a pre-created application role named `infisical`, an administrator allowed to create a database owned by that role, and credentials for both users. Use the actual role from your deployment.

```bash
set -euo pipefail
: "${PGHOST:?Set the isolated destination database host}"
: "${backup_dir:?Set the retrieved backup directory}"

createdb --template=template0 --owner=infisical infisical_restore
pg_restore --username=infisical --dbname=infisical_restore \
  --no-owner --no-acl --exit-on-error --single-transaction \
  "$backup_dir/infisical.dump"
```

This is a single-application-owner restore: `--no-owner` makes restored objects belong to the connecting `infisical` role, and `--no-acl` skips historical grants. If your deployment relies on additional roles, custom ownership, or grants, restore that security model deliberately rather than assuming this simplified mapping preserves it.

The fresh database comes from `template0`. The script stops if it already exists. The restore uses a single transaction, so a failed restore does not leave a partially loaded schema; database creation itself is a separate operation. Large installations may need a different tested restore strategy because one transaction has resource costs. See the [pg_restore options](https://www.postgresql.org/docs/18/app-pgrestore.html).

Next, configure the isolated Infisical application to use `infisical_restore` and its own Redis endpoint. Restore the original encryption and authentication values through the deployment's normal secret-injection mechanism. Adjust destination-specific settings such as `DB_CONNECTION_URI`, `REDIS_URL`, and the test `SITE_URL`; do not blindly apply a production environment file to the drill.

Start the recorded application image, pinned to the backup's version or digest. Infisical can run database migrations at startup, so starting an arbitrary newer image changes what you are testing. Follow the [official upgrade procedure](https://infisical.com/docs/self-hosting/guides/upgrading-infisical) only after establishing a working recovery.

Redis is used for [job queues as well as caching](https://infisical.com/docs/self-hosting/deployment-options/docker-compose). Do not treat replacing it with an empty instance as automatically equivalent to recovering the deployment. Follow the [Redis recovery procedure](https://infisical.com/docs/self-hosting/reference-architectures/on-prem-k8s-ha) for your installed configuration, and reconcile pending work before enabling production activity.

## Prove that the recovered application works

A health endpoint or a working login page is only an initial check. In the isolated deployment:

1. Sign in using the intended recovery account and confirm the expected organization, projects, environments, and permissions.
2. Read a prearranged, non-production recovery-probe secret and compare its value without writing secret contents to logs. This exercises decryption through Infisical, rather than merely reading database rows.
3. Authenticate a representative machine identity and verify its allowed secret access and denied operations.
4. Check startup and application logs for migration, database, encryption, authentication, and Redis errors. Reconcile integrations and queued work before lifting isolation.

If a probe cannot be decrypted, confirm the database snapshot and key configuration belong together before attempting any key rotation. If authentication fails, check the preserved signing configuration, destination URL, and identity-provider configuration independently of database import success.

The backup and restore commands here were exercised against an isolated PostgreSQL database with synthetic data; no live Infisical instance was restored. A successful drill with your actual version, keys, identity providers, and integrations is the recovery test that matters. Record its duration and repeat it after deployment or key-management changes.
