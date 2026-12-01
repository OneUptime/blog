# How to Migrate a Stack Between Environments in Portainer - A Practical Guide

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Portainer, Docker, Stack, Migration, DevOps

Description: Learn how to migrate Docker Compose stacks from one environment to another in Portainer, including volume data migration and configuration transfer.

## Introduction

Moving a stack between environments - from development to staging, staging to production, or from one Docker host to another - requires migrating both the stack configuration and any persistent data in volumes. Portainer does have a built-in stack migration action, but it does not relocate the content of persistent volumes, so you still need to transfer the data separately. This guide covers a practical export, backup, and redeploy workflow.

## Prerequisites

- Portainer managing both source and target environments
- SSH access or shared storage between hosts
- Docker CLI access on both hosts

The commands below target Docker Standalone environments using Compose and local named volumes. Docker Swarm needs a separate migration plan for service placement and storage on the nodes that run each task; restoring a local volume on one node does not make its data available on other nodes.

## Migration Overview

```bash
Source Environment          Target Environment
────────────────────        ────────────────────
1. Export stack config  →   3. Import config
2. Backup volumes       →   4. Restore volumes
                            5. Deploy stack
                            6. Verify & test
```

## Step 1: Export the Stack Configuration

In Portainer (source environment), if the stack was deployed using the web editor or an uploaded Compose file:

1. Navigate to **Stacks** → click the stack name.
2. Open the **Editor** tab and copy the complete Compose YAML.
3. Note the environment variables (expand the Environment variables section).
4. Save locally as `myapp-stack.yml`.

For stacks deployed from Git, use the Compose file from the repository instead. If you detach the stack from Git, Portainer stores the main Compose file, but not any additional Compose files or `.env` files from the repository.

Or via CLI on the source host:

```bash
# Export using docker compose config (shows resolved variables):

cd /opt/stacks/myapp/
docker compose config > myapp-stack-resolved.yml

# The raw file (with variable placeholders):
cp docker-compose.yml myapp-stack.yml
```

## Step 2: Backup Volumes from the Source

If the stack contains a live database or other write-heavy service, stop the stack first for a file-level backup, or use an application-native backup tool instead. For PostgreSQL, prefer `pg_dump` for a consistent logical backup while the database is running.

```bash
# Stop all services writing to these volumes before a file-level backup:
docker compose stop

# List volumes used by the stack:
docker compose ps -aq | xargs docker inspect \
  --format '{{range .Mounts}}{{.Name}} {{end}}' | tr ' ' '\n' | grep -v '^$' | sort -u

# Backup each volume as a tar archive:
docker run --rm \
  -v myapp_postgres_data:/source:ro \
  -v /backup:/backup \
  alpine tar czf /backup/postgres_data_$(date +%Y%m%d).tar.gz -C /source .

docker run --rm \
  -v myapp_app_uploads:/source:ro \
  -v /backup:/backup \
  alpine tar czf /backup/app_uploads_$(date +%Y%m%d).tar.gz -C /source .

# Verify backups were created:
ls -lh /backup/
```

For the final cutover, keep source writes stopped until the target has been verified and traffic has switched. You can restart the source with `docker compose start` after a rehearsal backup, but any later writes require a fresh consistent backup and restore, or an application-specific synchronization procedure, before cutover.

## Step 3: Transfer Files to Target Host

```bash
# Transfer the stack config and volume backups:
scp myapp-stack.yml user@target-host:/opt/stacks/myapp/docker-compose.yml
scp /backup/postgres_data_*.tar.gz user@target-host:/backup/
scp /backup/app_uploads_*.tar.gz user@target-host:/backup/

# Or use rsync for large datasets:
rsync -avz --progress /backup/ user@target-host:/backup/
```

## Step 4: Restore Volumes on the Target Host

Before restoring, choose the target stack/project name and identify the actual Docker volume names that the target Compose configuration will use. By default, Compose prefixes a logical volume key with the project name: `postgres_data` becomes `myapp_postgres_data` for project `myapp`, but `myapp-new_postgres_data` for project `myapp-new`. Restoring into the former does not populate the latter.

The examples below retain `myapp_postgres_data` and `myapp_app_uploads` on the target host. Apply the explicit mappings in Step 5 to your target YAML **before restoring**, then render it with the project name and environment variables you will use in Portainer:

```bash
cd /opt/stacks/myapp/
TARGET_PROJECT=myapp-new # Replace with the target stack's Compose project name.
docker compose -p "$TARGET_PROJECT" -f docker-compose.yml config
```

Check the resolved `volumes` entries and each service's volume references. Replace the example names throughout the restore commands and mappings if your application uses different volumes. See Docker's [project name rules](https://docs.docker.com/compose/how-tos/project-name/) and [`docker compose config` reference](https://docs.docker.com/reference/cli/docker/compose/config/).

On the target host, create the selected volumes and inspect them before writing anything:

```bash
docker volume create myapp_postgres_data
docker volume create myapp_app_uploads

# Inspect the volumes, their container consumers, and their existing contents:
for volume in myapp_postgres_data myapp_app_uploads; do
  docker volume inspect "$volume"
  docker ps -a --filter "volume=$volume"
  docker run --rm \
    --mount "type=volume,source=$volume,target=/target,readonly,volume-nocopy" \
    alpine ls -la /target
done
```

[`docker volume create`](https://docs.docker.com/reference/cli/docker/volume/create/) can reuse an existing volume, so success does not mean the volume is empty. Confirm the Docker host, names, drivers, and contents are correct. Proceed only when both are the intended empty destination volumes, with no target service writing to them. Stop any consumers and prevent restarts during restoration. If a volume already contains data, investigate or choose a new empty volume and update the mapping; do not extract an archive over it.

```bash
# Restore only after the checks above; replace filenames with your backup files:
docker run --rm \
  -v myapp_postgres_data:/target \
  -v /backup:/backup:ro \
  alpine tar xzf /backup/postgres_data_20240101.tar.gz -C /target

docker run --rm \
  -v myapp_app_uploads:/target \
  -v /backup:/backup:ro \
  alpine tar xzf /backup/app_uploads_20240101.tar.gz -C /target

# Verify both restored volumes:
docker run --rm -v myapp_postgres_data:/vol alpine ls -la /vol
docker run --rm -v myapp_app_uploads:/vol alpine ls -la /vol
```

## Step 5: Deploy the Stack in Portainer (Target)

1. In Portainer, select the target environment.
2. Navigate to **Stacks** → **Add stack** and enter the target stack name chosen in Step 4.
3. Paste the target Compose YAML, including the volume mappings checked before restoration. For the pre-created volumes in this example, merge these entries into its existing top-level `volumes` section:

```yaml
volumes:
  postgres_data:
    external: true
    name: myapp_postgres_data
  app_uploads:
    external: true
    name: myapp_app_uploads
```

The keys `postgres_data` and `app_uploads` must match the logical volume keys used by your services; keep their existing container mount paths. The `name` values must match the actual volumes restored in Step 4. Explicit names are independent of the project name. With `external: true`, Compose requires the named volumes to exist and fails if they are missing. Remove other attributes such as `driver`, `driver_opts`, or `labels` from these external entries; provision those settings when creating the volumes instead. See Docker's [`external` and `name` rules](https://docs.docker.com/reference/compose-file/volumes/).

4. Configure environment variables for the target environment:

```text
# Source (staging) values:
DB_PASSWORD=staging_password
API_URL=https://staging-api.example.com

# Target (production) values:
DB_PASSWORD=production_password
API_URL=https://api.example.com
```

5. Confirm the YAML and environment values match the configuration checked in Step 4, then click **Deploy the stack**.

## Step 6: Verify the Migration

On the target host, use the deployed stack's actual Compose project name and the same target YAML and environment values. Check every named mount, including both its Docker volume name and container destination, against the volumes restored in Step 4:

```bash
cd /opt/stacks/myapp/
TARGET_PROJECT=myapp-new # Replace with the deployed target project name.
docker compose -p "$TARGET_PROJECT" -f docker-compose.yml ps -a

docker compose -p "$TARGET_PROJECT" -f docker-compose.yml ps -aq | \
  xargs docker inspect --format \
  '{{.Name}}{{range .Mounts}}{{if eq .Type "volume"}}{{printf "\n  %s -> %s" .Name .Destination}}{{end}}{{end}}'

# Check the database contains migrated data:
docker compose -p "$TARGET_PROJECT" -f docker-compose.yml exec -T postgres \
  psql -U appuser -d myapp -c "SELECT count(*) FROM users;"

# Test the target directly before changing production routing:
curl https://target-api.example.com/health
```

Use your target's test address and your application's service, database, and table names. If no containers are listed, confirm the environment and project name before continuing. The PostgreSQL data mount must use `myapp_postgres_data`, and the application's uploads mount must use `myapp_app_uploads` in this example. A healthy container alone does not prove that recovered data is present. Compare database counts and representative records, plus uploaded files or checksums, against the source at the backup/cutover point. Switch traffic only after both the mounted volumes and recovered application data have been verified.

## Step 7: Environment-Specific Configuration Changes

Update configurations that differ between environments:

```yaml
# docker-compose.yml - use variables for environment-specific values
services:
  nginx:
    image: nginx:alpine
    environment:
      - DOMAIN=${DOMAIN}           # staging.example.com vs example.com

  api:
    image: myorg/api:${IMAGE_TAG}
    environment:
      - LOG_LEVEL=${LOG_LEVEL}     # debug on staging, warn on production
      - SENTRY_DSN=${SENTRY_DSN}   # different DSN per environment
      - CORS_ORIGIN=${CORS_ORIGIN} # different origins per environment
```

Set correct values in Portainer's environment variables for each stack.

## Conclusion

Migrating a stack between Portainer environments requires three components: the Compose YAML configuration, environment-specific variable values, and consistent volume data backups. Identify the target volume names before restoring, map the services to those volumes, and verify their actual mounts and recovered data before switching traffic. For stacks deployed from Git, commit any target-specific volume mappings to the Compose configuration used for deployment as well as transferring the data and environment settings.
