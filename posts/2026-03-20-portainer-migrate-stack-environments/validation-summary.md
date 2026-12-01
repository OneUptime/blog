# Validation Summary: How to Migrate a Stack Between Environments in Portainer - A Practical Guide

## Status
validated

## Post Type
Guide / Tutorial

## Technologies Covered
- Portainer
- Docker Compose
- Docker volumes
- SSH, `scp`, and `rsync`
- PostgreSQL

## Sources Consulted
- Portainer Docs: Migrate, duplicate or rename a stack - https://docs.portainer.io/user/docker/stacks/migrate
- Portainer Docs: Inspect or edit a stack - https://docs.portainer.io/sts/user/docker/stacks/edit
- Portainer Docs: Add a new stack - https://docs.portainer.io/user/docker/stacks/add
- Docker Docs: `docker compose config` - https://docs.docker.com/reference/cli/docker/compose/config/
- Docker Docs: `docker compose ps` - https://docs.docker.com/reference/cli/docker/compose/ps/
- Docker Docs: `docker compose exec` - https://docs.docker.com/reference/cli/docker/compose/exec/
- Docker Docs: `docker compose stop` - https://docs.docker.com/reference/cli/docker/compose/stop/
- Docker Docs: Volumes / Back up, restore, or migrate data volumes - https://docs.docker.com/engine/storage/volumes/
- Docker Docs: Compose volume external and name attributes - https://docs.docker.com/reference/compose-file/volumes/
- Docker Docs: Specify a project name - https://docs.docker.com/compose/how-tos/project-name/
- Docker Docs: Create a volume - https://docs.docker.com/reference/cli/docker/volume/create/
- Docker Docs: List containers / volume filter - https://docs.docker.com/reference/cli/docker/container/ls/#volume
- Docker Docs: Deploy a stack to a swarm - https://docs.docker.com/engine/swarm/stack-deploy/
- PostgreSQL Docs: `pg_dump` - https://www.postgresql.org/docs/current/app-pgdump.html
- PostgreSQL Docs: File System Level Backup - https://www.postgresql.org/docs/current/backup-file.html

## Issues Found
- The introduction incorrectly stated that Portainer does not have a built-in "move stack" feature. I corrected this to reflect Portainer's documented stack migration action and clarified that persistent volume contents are not moved automatically.
- Step 1 implied that the Compose YAML can always be copied from Portainer's editor. I corrected this to distinguish between stacks deployed from the web editor/upload and stacks deployed from Git, and noted that detaching from Git only stores the main Compose file in Portainer.
- Step 2 showed raw volume backups for a PostgreSQL volume without warning about backup consistency. I added guidance to stop services for file-level backups or use an application-native backup such as `pg_dump`, changed the volume-discovery command to `docker compose ps -aq` so it still works when services are stopped, and added an optional `docker compose start` to bring the source stack back online.
- Step 6 used a hardcoded container name with `docker exec` (`myapp_postgres_1`), which is brittle and not a good fit for current Compose workflows. I replaced it with `docker compose exec -T postgres ...` from the Compose project directory so the verification step targets the service through Compose rather than assuming a specific container name.

## Review Notes
- The post is technically sound after the above corrections.
- Manual export and redeploy is still a valid workflow even though Portainer now has a built-in stack migration action, because Portainer's migration does not copy persistent volume data.
- For PostgreSQL specifically, raw file-level volume backups are more version-sensitive than logical backups. `pg_dump` is the safer choice when moving between differing PostgreSQL versions or machine architectures.
- During the original April review, Docker CLI was not installed in the workspace, so command validation was performed against official documentation.

## Issue 182 Follow-up - 2026-12-01

- Confirmed that changing the Compose project name changes automatically generated volume names, which could leave the restored data unused by the deployed application.
- Added target configuration inspection before restoration, explicit external-volume mappings, and checks that destination volumes are empty and have no writers. The guide explains that volume creation can reuse an existing volume.
- Updated deployment verification to use the target project name, inspect actual volume names and mount destinations, and compare recovered database and upload data before switching traffic.
- Scoped the commands to Docker Standalone with local named volumes, and clarified that source writes must remain stopped for final cutover or be synchronized after a rehearsal.
- Rechecked the affected guidance against official Docker and Portainer documentation. An independent review found no material issues in the revised workflow.
- Reproduced the naming behavior with Docker Compose v5.1.4 using `docker compose config --format json` and temporary two-service fixtures. Default mappings changed from `myapp_postgres_data` / `myapp_app_uploads` to `myapp-new_postgres_data` / `myapp-new_app_uploads` when the project changed. Explicit `external: true` plus `name` preserved both original names under either project, with service references retaining their logical keys.
- These checks rendered Compose configuration only. They did not deploy Portainer, restore a database, or verify live container mounts; those operational checks remain part of the documented migration procedure.
