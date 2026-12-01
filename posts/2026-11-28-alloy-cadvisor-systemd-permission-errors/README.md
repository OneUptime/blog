# How to Diagnose cAdvisor Permission Errors in Grafana Alloy Running as a systemd Service

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Grafana Alloy, Docker, Linux, Troubleshooting

Description: Trace Alloy cAdvisor failures through service identity, Docker socket access, storage metadata permissions, and systemd restrictions on Linux.

Docker logs can flow through Alloy while container metrics remain missing. That is not contradictory: the log source can read through Docker's API, while cAdvisor also needs host information that the API connection alone does not provide.

A reported `permission denied` on Docker's `layerdb/.../mount-id` is a filesystem failure. Adding the service account to a socket-access group may leave it unchanged. Start with the exact failed operation and path.

## Capture the failure and service identity

Run these inspection commands on the Linux host running Alloy:

```bash
alloy --version
systemctl show alloy -p User -p Group -p SupplementaryGroups -p MainPID
systemctl cat alloy
journalctl -u alloy --since '15 minutes ago' --no-pager
```

Record the full cAdvisor error, component ID, container ID, runtime version, and timestamp. The [Alloy cAdvisor reference](https://grafana.com/docs/alloy/latest/reference/components/prometheus/prometheus.exporter.cadvisor/) explicitly limits this exporter to Linux. A configuration that validates on macOS or Windows does not demonstrate working container collection.

[Issue 4068](https://github.com/grafana/alloy/issues/4068) provides an example of storage-layer metadata being inaccessible despite Docker group membership. Treat that report as a diagnostic pattern, not proof that every current installation has a product defect.

Check the running process as well as the account database. Existing processes keep their credentials; changing group membership does not update a running Alloy service until it restarts.

## Test Docker connectivity separately

For a rootful daemon using the conventional socket, make a read request under the Alloy account:

```bash
sudo -u alloy curl --fail --silent --show-error \
  --unix-socket /var/run/docker.sock http://localhost/_ping
```

An `OK` response establishes access to that daemon's ping endpoint. It does not establish access to files below `/var/lib/docker`, every cgroup, or the service's sandboxed filesystem view.

Use an explicit endpoint when inspecting daemon information so a personal Docker context cannot silently select another host:

```bash
docker --host unix:///var/run/docker.sock info \
  --format 'Root={{.DockerRootDir}} Driver={{.Driver}}'
```

Compare the data root with the denied path. Rootless Docker and custom storage layouts need their actual socket and data directory; copying the defaults can diagnose the wrong daemon.

Docker documents that membership in the [docker group grants root-level authority](https://docs.docker.com/engine/install/linux-postinstall/). Do not describe it as read-only metrics access. If this is your approved service model, apply group membership through your host configuration and restart Alloy; otherwise, choose an alternative collection arrangement.

## Inspect the exact storage path

Copy the denied path from the error into these commands, replacing the illustrative path:

```bash
namei -l /actual/denied/path/mount-id
getfacl -p /actual/denied/path/mount-id
sudo -u alloy test -r /actual/denied/path/mount-id
```

Check each parent directory for search permission. `test -r` succeeds silently when the account can read the file in the test process's environment. A readable leaf does not bypass an inaccessible parent.

For a confirmed discretionary-permission failure, use the narrowly scoped ACL approach described in Grafana's [Linux permissions guide](https://grafana.com/docs/alloy/latest/access_permissions/linux/). Grant only the required traversal and reads after reviewing what else that path exposes. Do not change Docker's ownership or make its entire data directory world-readable.

A one-time ACL on an existing container's metadata is not a lifecycle solution. New containers and recreated storage paths need verification too. Default ACLs can be restricted by creation modes, and moved objects retain their existing ACLs. Document a maintained permission policy or use a separately managed exporter if the necessary host access cannot fit the Alloy service policy.

## Compare the service's filesystem view

If the account-level test works but Alloy still reports a denial, inspect restrictions such as:

```bash
systemctl show alloy \
  -p ProtectHome -p InaccessiblePaths -p ReadOnlyPaths \
  -p ReadWritePaths -p PrivateDevices -p ProtectControlGroups
```

The [systemd execution reference](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html) distinguishes permissions from filesystem isolation. A read-only path is ordinarily compatible with reads; an inaccessible path is not. `ReadWritePaths` does not grant the account Unix permissions. A home-directory restriction can matter for a rootless Docker data root.

Also correlate SELinux or AppArmor denial records with the failed process and path. Changing Unix modes does not override mandatory access policy. Make one reviewed change at a time and repeat the same observation rather than disabling all hardening at once.

## Verify collection beyond exporter health

Keep the configuration small while testing on Linux:

```alloy
prometheus.exporter.cadvisor "containers" {
  docker_host = "unix:///var/run/docker.sock"
  docker_only = true
}

prometheus.scrape "containers" {
  targets    = prometheus.exporter.cadvisor.containers.targets
  forward_to = [prometheus.remote_write.metrics.receiver]
}

prometheus.remote_write "metrics" {
  endpoint {
    url = "https://metrics.example.com/api/v1/write"
  }
}
```

Replace the destination and configure authentication. Keep this node-local scrape unclustered. Inspect the target shown by Alloy, its scrape errors, and CPU/memory series for a known container. A successful scrape can still contain incomplete container data.

Finally, create or recreate a staging container and restart Alloy. Confirm that discovery, the original denied operation, and the required metric families still work. That test distinguishes a durable service configuration from permissions accidentally sufficient for yesterday's containers.
