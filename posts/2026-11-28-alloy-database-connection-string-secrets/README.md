# How to Load Database Connection Strings as Secrets in Grafana Alloy

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Grafana Alloy, PostgreSQL, Secrets Management, Monitoring

Description: Load a PostgreSQL exporter DSN from a protected file, preserve Alloy's secret type, and validate file access, formatting, and credential rotation separately.

Putting a database connection string in an Alloy configuration also puts its password into every place that configuration travels: source control, deployment diffs, backups, and debugging output. A practical alternative is to provision the complete connection string as a protected file and reference it through `local.file`.

Keep the distinction clear: marking a value secret controls Alloy's handling and display of that value. It does not encrypt the file or grant the service permission to read it.

## Provision a complete connection string

Have your secret manager or deployment system create a file such as:

```text
/etc/alloy/secrets/postgres-dsn
```

Its content should be the DSN itself, without shell syntax, surrounding quotes, JSON, or an extra newline. A schematic URI is:

```text
postgresql://metrics:ENCODED_PASSWORD@db.internal:5432/app?sslmode=verify-full&sslrootcert=/etc/alloy/certs/db-ca.pem
```

Replace the placeholder through secret provisioning, not by committing a real password into the configuration. URI-reserved characters inside a password must be percent-encoded: a literal `@` in the password is `%40`, for example. Alternatively, use the driver's supported keyword connection-string format and its escaping rules. The [PostgreSQL connection-string documentation](https://www.postgresql.org/docs/current/libpq-connect.html#LIBPQ-CONNSTRING) describes both forms.

The CA path must be available to Alloy, and the database hostname must match the certificate when using `verify-full`. Configure a dedicated monitoring role with privileges appropriate to the selected collectors; do not solve authentication or query-permission failures by making it a superuser. The [upstream exporter instructions](https://github.com/prometheus-community/postgres_exporter) describe monitoring-role setup.

On a Linux package installation, an example ownership policy is a root-owned file readable by the `alloy` group, mode `0640`, inside a directory that the service can traverse. Adapt it to the actual service account. Check access without displaying the secret:

```bash
sudo -u alloy test -r /etc/alloy/secrets/postgres-dsn
```

In a container, mount the secret read-only at that path and check permissions using the container's effective UID and groups.

## Wire the secret directly to the exporter

```alloy
local.file "postgres_dsn" {
  filename       = "/etc/alloy/secrets/postgres-dsn"
  is_secret      = true
  detector       = "poll"
  poll_frequency = "30s"
}

prometheus.exporter.postgres "database" {
  data_source_names = [local.file.postgres_dsn.content]
}

prometheus.scrape "database" {
  targets         = prometheus.exporter.postgres.database.targets
  job_name        = "postgres"
  scrape_interval = "30s"
  forward_to      = [prometheus.remote_write.central.receiver]
}

prometheus.remote_write "central" {
  endpoint {
    url = "https://metrics.example.com/api/v1/write"
  }
}
```

Configure the metrics receiver's authentication separately. `local.file` exports `content` as a secret when `is_secret=true`; `prometheus.exporter.postgres.data_source_names` accepts a list of secrets. No conversion to a plain string is required. See the [file component](https://grafana.com/docs/alloy/latest/reference/components/local/local.file/) and [PostgreSQL exporter](https://grafana.com/docs/alloy/latest/reference/components/prometheus/prometheus.exporter.postgres/) references.

The file contains one DSN. The list brackets belong to the Alloy configuration, not the secret file. If you manage several databases, use separate secret files and exporter components when independent ownership, rotation, or collector configuration is useful.

Do not apply `convert.nonsensitive` merely to make string formatting convenient. It intentionally removes secret classification. Provision the complete correctly encoded DSN instead. Alloy's [types documentation](https://grafana.com/docs/alloy/latest/get-started/expressions/types_and_values/) explains the distinction between secret and ordinary string values.

## Catch formatting mistakes without printing credentials

For a URI file intended to contain a single line, run a small check under an identity authorized to read it:

```python
from pathlib import Path
import sys

value = Path(sys.argv[1]).read_bytes()
if not value:
    raise SystemExit("DSN file is empty")
if value.startswith(b"\xef\xbb\xbf"):
    raise SystemExit("DSN file has a UTF-8 BOM")
if b"\n" in value or b"\r" in value:
    raise SystemExit("DSN file must contain one line without a line ending")
value.decode("utf-8")
print("DSN file passed basic byte-format checks")
```

This checks the file contract, not password correctness, URI validity, TLS trust, or database privileges. Avoid displaying the DSN while troubleshooting. Check the file component, exporter errors, scrape results, and expected database metrics as separate layers. A successful scrape of an exporter endpoint alone does not establish that every database collector succeeded.

## Rotate credentials and verify actual use

The example polls every 30 seconds so it can observe file replacement without relying only on filesystem notifications. Provision replacements atomically through your secret mechanism, preserve permissions, and allow enough overlap for dependent component updates and a successful database scrape before revoking the old credential.

A file read failure does not clear a previously loaded value: `local.file` becomes unhealthy and keeps its last healthy export. Therefore deleting the file is not a reliable way to revoke the credential already loaded into a running process. Revoke access in the database when required and monitor the file component's health independently.

Test rotation with a nonproduction database, including an unreadable replacement and an invalid credential. Confirm that the new credential is actually used and expected metrics continue arriving. Configuration validation verifies component wiring; it cannot prove that a database accepts the secret or that an external secret mount refreshes on schedule.
