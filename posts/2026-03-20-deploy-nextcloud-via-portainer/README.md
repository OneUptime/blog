# How to Deploy Nextcloud via Portainer

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Portainer, Nextcloud, Self-Hosting, Docker, Cloud Storage, Docker Compose

Description: Learn how to deploy Nextcloud, the open-source cloud storage platform, using Portainer's stack deployment feature with a production-ready Docker Compose configuration.

---

Nextcloud is a self-hosted alternative to Google Drive and Dropbox. Running it via Portainer gives you a visual dashboard to manage the container, inspect logs, and control restarts without touching the command line.

## Prerequisites

- Portainer installed and running
- At least 2GB RAM and 20GB disk space
- A domain or local hostname for Nextcloud

## Stack Deployment

In Portainer, navigate to **Stacks > Add Stack**, give it a name like `nextcloud`, and paste the following Compose definition.

The stack uses a MariaDB database backend and stores both database files and Nextcloud data in named Docker volumes so data persists across container restarts:

```yaml
# docker-compose.yml for Nextcloud

services:
  db:
    image: mariadb:10.11
    restart: always
    command: --transaction-isolation=READ-COMMITTED  # Required for Nextcloud on MariaDB
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword   # Change this
      MYSQL_DATABASE: nextcloud
      MYSQL_USER: nextcloud
      MYSQL_PASSWORD: nextcloudpass       # Change this
    volumes:
      - db_data:/var/lib/mysql
    healthcheck:
      # Ready only once MariaDB accepts connections and InnoDB is initialized
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 30s

  nextcloud:
    image: nextcloud:33
    restart: always
    ports:
      - "8080:80"          # Access Nextcloud on host port 8080
    depends_on:
      db:
        condition: service_healthy  # Wait until MariaDB is ready, not just started
    environment:
      MYSQL_HOST: db
      MYSQL_DATABASE: nextcloud
      MYSQL_USER: nextcloud
      MYSQL_PASSWORD: nextcloudpass       # Must match db service
      NEXTCLOUD_ADMIN_USER: admin
      NEXTCLOUD_ADMIN_PASSWORD: adminpass # Change this
    volumes:
      - nextcloud_data:/var/www/html      # Main Nextcloud volume
      - nextcloud_config:/var/www/html/config  # Local configuration

volumes:
  db_data:
  nextcloud_data:
  nextcloud_config:
```

## Deploying the Stack

1. Open Portainer and go to **Stacks > Add Stack**.
2. Set the stack name to `nextcloud`.
3. Paste the Compose YAML above into the web editor.
4. Click **Deploy the stack**.

Portainer will pull both images, create the volumes, and start the containers in dependency order. The `healthcheck` on the `db` service combined with `condition: service_healthy` makes Nextcloud wait until MariaDB is actually accepting connections, so the automatic installation does not race the database initialization.

> **Set your passwords before the first deploy.** MariaDB only reads `MYSQL_ROOT_PASSWORD`, `MYSQL_USER`, and `MYSQL_PASSWORD` the first time it initializes an empty `db_data` volume. Changing them in the stack later does not change the passwords stored in the database.

## Post-Installation

Once running, open `http://<host>:8080` in a browser. The first load may take 30–60 seconds for database initialization.

To enable HTTPS, place Nextcloud behind a reverse proxy such as Nginx or Traefik. Configure trusted domains and, if needed, reverse-proxy overwrite settings in Nextcloud's `config.php` or via environment variables:

```yaml
# Add to nextcloud service environment
environment:
  NEXTCLOUD_TRUSTED_DOMAINS: nextcloud.example.com
  OVERWRITEPROTOCOL: https
  OVERWRITECLIURL: https://nextcloud.example.com
```

## Troubleshooting: "Access denied for user 'nextcloud'"

If the first login page shows an error like this:

```text
Error while trying to create admin account: An exception occurred in the driver:
SQLSTATE[HY000] [1045] Access denied for user 'nextcloud'@'172.29.4.3' (using password: YES)
```

MariaDB is reachable, but it rejected the password Nextcloud sent. Almost always this means the `db_data` volume was created by an earlier deployment (a previous attempt, or another stack with the same name) with different credentials. Because MariaDB ignores the `MYSQL_*` variables once the volume is initialized, the old password is still in effect.

**Option 1: Start fresh (new installs with no data).** In Portainer, delete the stack, then go to **Volumes** and remove the volumes it created. Portainer prefixes them with the stack name, for example `nextcloud_db_data`, `nextcloud_nextcloud_data`, and `nextcloud_nextcloud_config`. Remove the Nextcloud volumes too, because a failed install can leave a partial `config.php` behind. Then redeploy the stack.

```bash
# Equivalent from the command line on the Docker host
docker volume ls | grep nextcloud
docker volume rm nextcloud_db_data nextcloud_nextcloud_data nextcloud_nextcloud_config
```

**Option 2: Keep the database and reset the password.** Open a console on the `db` container from Portainer (or use `docker exec`) and set the password to match the stack. You need the root password that was in effect when the volume was first created:

```bash
docker exec -it nextcloud-db-1 mariadb -uroot -p \
  -e "ALTER USER 'nextcloud'@'%' IDENTIFIED BY 'nextcloudpass'; FLUSH PRIVILEGES;"
```

Then restart the `nextcloud` container. If the installer already wrote a `config.php` with the wrong password, remove the `nextcloud_config` volume (or fix `dbpassword` in `config.php`) before retrying.

Also make sure `MYSQL_PASSWORD` is exactly the same in both services. If a password contains `$`, escape it as `$$` in the Compose file, because Compose treats `$` as variable interpolation.

## Monitoring with OneUptime

After deployment, add an API monitor in OneUptime pointing to `http://<host>:8080/status.php`. This endpoint returns a JSON status object with fields such as `installed`, `maintenance`, and `needsDbUpgrade`. Set an alert if the response code is not 200, if the response body does not contain `"installed":true`, if it contains `"maintenance":true`, or if it contains `"needsDbUpgrade":true`.

## Updating Nextcloud

In Portainer, navigate to the stack, click **Editor**, update the image tag one major version at a time, and redeploy. Portainer will pull the new image, stop the old container, and start the updated one while leaving volumes intact. If the new container logs warn that image-specific files in `/var/www/html/config` are outdated, compare or copy the updated files from `/usr/src/nextcloud/config` as documented by the official Nextcloud image.
