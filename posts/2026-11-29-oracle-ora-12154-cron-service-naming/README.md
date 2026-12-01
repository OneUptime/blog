# ORA-12154 Works in SQL Developer but Fails in Cron or a Service: How to Trace `TNS_ADMIN`, Oracle Home, and Naming Resolution

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Oracle Database, Troubleshooting, Linux, TNS, Cron

Description: Diagnose ORA-12154 across SQL Developer, cron, and services by comparing client binaries, TNS_ADMIN, naming files, JDBC settings, and the actual execution environment.

A report connects from SQL Developer but fails overnight with `ORA-12154`. Copying another `tnsnames.ora` onto the server might appear to help, but the useful question is which connect identifier the failing process is resolving, with which client and configuration.

Oracle defines ORA-12154 as a connect identifier that could not be resolved through the configured naming methods. For local naming, investigate the alias, accessible configuration files, and naming policy before changing the listener. Preserve the original error text; newer clients can include the alias and repository location. [Oracle's ORA-12154 reference](https://docs.oracle.com/en/error-help/db/ora-12154/)

The native examples below target Oracle Client 19c on Linux. SQL Developer references use its 24.3 documentation. Replace the sample installation paths and database identifiers with your deployment's values. JDBC Thin and Instant Client have separate configuration considerations, described below.

## Establish what SQL Developer actually used

Open the working connection's properties and record its connection type:

| Working connection | What to compare with the job |
| --- | --- |
| Basic | Host, port, and whether the connection selects a SID or a service name |
| TNS | Network alias, connect identifier, and the selected Tnsnames Directory |
| Custom JDBC URL | The actual URL, including whether it contains an alias or a full descriptor |
| LDAP, SSH, or Cloud Wallet | The directory, tunnel, or wallet configuration that the job must also have |

A connection named `REPORTS_APP` in the GUI is not necessarily a TNS alias named `REPORTS_APP`. A Basic connection supplies its endpoint directly, so its success does not test the job's local alias. SQL Developer exposes these distinct connection types in its connection dialog. [SQL Developer connection properties](https://docs.oracle.com/en/database/oracle/sql-developer/24.3/rptug/sql-developer-dialogs.html)

Also check **Database: Advanced → Tnsnames Directory** and whether **Use OCI/Thick driver** is enabled, including the connection's Advanced settings. SQL Developer can select a naming directory independently and can use JDBC Thin instead of an installed native client. A successful desktop connection is therefore evidence about that configuration, not the cron host's Oracle home. [SQL Developer connections and preferences](https://docs.oracle.com/en/database/oracle/sql-developer/24.3/rptug/sql-developer-concepts-usage.html)

## Capture the failing execution context

Add a temporary diagnostic block immediately before the connection attempt in the existing job launcher. Send it to the job's protected log, and run it through the failing scheduler or service. The following shell commands print selected settings without dumping the entire environment:

```sh
{
  id
  pwd
  command -v sqlplus || :
  command -v tnsping || :
  printf 'PATH=%s\n' "${PATH-<unset>}"
  printf 'ORACLE_HOME=%s\n' "${ORACLE_HOME-<unset>}"
  printf 'TNS_ADMIN=%s\n' "${TNS_ADMIN-<unset>}"
  printf 'TWO_TASK=%s\n' "${TWO_TASK-<unset>}"
  printf 'LD_LIBRARY_PATH=%s\n' "${LD_LIBRARY_PATH-<unset>}"
} >&2
```

Compare this with the interactive run. Look for a different OS account, executable, working directory, or missing export. If the launcher uses an absolute executable path, record that path too: `command -v` only reports what a command searched through that shell would select.

Cronie runs user crontab commands under their owner and defaults to `/bin/sh`; its environment is not a copy of your interactive terminal. Inspect the actual crontab, wrapper, and service configuration instead of assuming that a login profile ran. [Cronie's crontab specification](https://raw.githubusercontent.com/cronie-crond/cronie/master/man/crontab.5)

`TWO_TASK` can supply a default Oracle connect identifier on UNIX when the command omits one. Check the final connection arguments as well as the environment, with credentials redacted. An explicit `@REPORTS_APP` makes this investigation easier. [Oracle connection identifiers and TWO_TASK](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqpug/SQL-Plus-instant-client.html)

## Select one native client and locate its naming files

For a full Oracle Client installation, make the test environment explicit under the same OS account as the job:

```sh
export ORACLE_HOME=/opt/oracle/product/19c/client_1
export TNS_ADMIN=/etc/oracle/reporting
export PATH="$ORACLE_HOME/bin:/usr/bin:/bin"
"$ORACLE_HOME/bin/sqlplus" -V
```

`TNS_ADMIN` names the **directory containing** the configuration files, not the `tnsnames.ora` file itself. The selected executable and its native libraries must belong to the intended installation; an unrelated Oracle directory in the library search path deserves investigation too.

Oracle's 19c reference checks `TNS_ADMIN` first for `tnsnames.ora`. If the variable is unset or that file is missing there, documented fallback locations include `ORACLE_HOME/network/admin`; a read-only Oracle home uses `ORACLE_BASE_HOME/network/admin` before falling back to the Oracle home. Setting `TNS_ADMIN` is not proof that a file in it was loaded. [Oracle Net configuration locations](https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/managing-network-address-information.html)

Platform documentation also describes system directories and user-level `.tnsnames.ora` or `.sqlnet.ora` files. Check the rules for the installed client and OS, especially when changing the execution account. Do not assume every client uses one universal search list. [Linux and UNIX Oracle Net configuration](https://docs.oracle.com/en/database/oracle/oracle-database/19/unxar/configuring-oracle-net-services.html)

For the explicit directory above, test accessibility as the job's account:

```sh
for file in "$TNS_ADMIN/tnsnames.ora" "$TNS_ADMIN/sqlnet.ora"; do
  if test -r "$file"; then
    printf 'readable: %s\n' "$file"
  else
    printf 'missing or unreadable: %s\n' "$file"
  fi
done
```

A missing `sqlnet.ora` can mean defaults apply; it is not automatically an error. An unreadable file can result from directory traversal permissions, file permissions, or a service's filesystem restrictions. Inspect the files from the service's filesystem view if it uses a container or sandbox.

Instant Client does not require `ORACLE_HOME` or `ORACLE_SID`. Use its actual executable and matching libraries, and configure `TNS_ADMIN` for local naming. Do not paste a full-client Oracle home into an Instant Client deployment as a generic fix. [SQL*Plus Instant Client configuration](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqpug/SQL-Plus-instant-client.html)

## Check the alias and naming policy together

Suppose `/etc/oracle/reporting/tnsnames.ora` should contain:

```text
REPORTS_APP =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = db01.example.com)(PORT = 1521))
    (CONNECT_DATA = (SERVICE_NAME = reports.example.com))
  )
```

`REPORTS_APP` is the client-side alias. `reports.example.com` is the database service requested after the descriptor is resolved. Neither must equal the SID or the name displayed in SQL Developer. Inspect the complete file for malformed entries, unmatched parentheses, and any included files; finding the alias with a text search does not validate Oracle Net syntax. [Local naming and descriptor syntax](https://docs.oracle.com/en/database/oracle/oracle-database/19/netrf/local-naming-parameters-in-tns-ora-file.html)

In the selected `sqlnet.ora`, check `NAMES.DIRECTORY_PATH`. For a deployment intentionally using local naming followed by Easy Connect, the relevant setting is:

```text
NAMES.DIRECTORY_PATH = (TNSNAMES, EZCONNECT)
```

Review an existing setting rather than replacing the whole file. Preserve required LDAP methods, wallet settings, encryption, and authentication options. `TNSNAMES` enables local alias lookup; `EZCONNECT` enables the direct host/port/service test below.

Check `NAMES.DEFAULT_DOMAIN` too. If it is `corp.example`, an unqualified `REPORTS_APP` is searched as `REPORTS_APP.corp.example`. The naming entry must match that qualified name, or the naming policy must be corrected deliberately. This domain expansion affects the lookup name; changing the descriptor's `SERVICE_NAME` does not repair a missing alias. [Oracle naming-method and default-domain parameters](https://docs.oracle.com/en/database/oracle/oracle-database/19/netrf/parameters-for-the-sqlnet.ora.html)

## Observe resolution before testing a login

Run the selected client's utility in the same environment:

```sh
"$ORACLE_HOME/bin/tnsping" REPORTS_APP
```

Read the parameter-file information, the naming adapter used, and the resolved descriptor. Compare its host, port, and service with the working GUI connection. `TNS-03505` indicates that this utility failed to resolve the name. An `OK` result checks listener reachability; it does not authenticate or establish that the requested database service accepts sessions. The output is also not a guaranteed inventory of every `tnsnames.ora` file consulted. [Oracle's TNSPING examples and limits](https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/testing-connections.html)

If file selection is still unclear, Linux `strace` can record the filenames the process actually accesses. With tracing permitted and `/var/log/reporting` already private and writable by the job account, run:

```sh
(
  umask 077
  strace -f -e trace=%file -o /var/log/reporting/oracle-files.log \
    "$ORACLE_HOME/bin/tnsping" REPORTS_APP
)
```

Inspect attempts to open `tnsnames.ora`, `sqlnet.ora`, and included files, including `ENOENT` and `EACCES` results. A failed lookup of one candidate can be normal if another candidate is opened successfully. This traces the native utility; it does not prove which files a separate Java process reads. Keep the trace private and remove it after the investigation. [strace's file-system-call filter and output options](https://raw.githubusercontent.com/strace/strace/master/doc/strace.1.in)

Now make an interactive SQL*Plus connection with the same native client and environment:

```sh
"$ORACLE_HOME/bin/sqlplus" -L app_user@REPORTS_APP
```

Enter the password at the prompt. `-L` prevents repeated login prompts after an unsuccessful initial connection; it is not a connection timeout. To compare a simple TCP service connection without the local alias, exit SQL*Plus and run:

```sh
"$ORACLE_HOME/bin/sqlplus" -L app_user@//db01.example.com:1521/reports.example.com
```

Use the real endpoint and enabled Easy Connect method. A TCPS, wallet, multi-address, or tunneled connection needs its equivalent descriptor and security settings; replacing it with this TCP example would change the test. [SQL*Plus connection syntax](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqpug/starting-SQL-Plus.html)

If the direct connection succeeds while the alias fails, investigate local naming. If the result becomes `ORA-12514`, resolution has progressed to a listener that does not recognize the requested service; follow that service-registration problem separately. [Oracle's ORA-12514 reference](https://docs.oracle.com/en/error-help/db/ora-12514/)

After a successful login, verify the destination:

```sql
SELECT SYS_CONTEXT('USERENV', 'CON_NAME') AS container_name,
       SYS_CONTEXT('USERENV', 'SERVICE_NAME') AS service_name
FROM dual;
```

Compare those values with the intended application PDB and service. A successful connection to another database is not recovery. [SYS_CONTEXT session attributes](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/SYS_CONTEXT.html)

## Apply the configuration to the process that launches the job

For an existing SQL*Plus report, an explicit launcher can remove dependence on an interactive shell profile. This example assumes a **previously configured secure external password store** accessible to the job account, with a credential entry matching `REPORTS_APP`. The selected `sqlnet.ora` must retain its wallet configuration. [Oracle secure external password store](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/managing-secure-external-password-store-password-credentials.html)

Save the following as the deployment-managed executable `/opt/reporting/bin/run-report`:

```sh
#!/bin/sh
set -eu
export ORACLE_HOME=/opt/oracle/product/19c/client_1
export TNS_ADMIN=/etc/oracle/reporting
export PATH="$ORACLE_HOME/bin:/usr/bin:/bin"
cd /opt/reporting
exec "$ORACLE_HOME/bin/sqlplus" -L /@REPORTS_APP @/opt/reporting/report.sql
```

The report script must already handle SQL failures and terminate the session appropriately. `/@REPORTS_APP` is not a substitute for configuring authentication. Keep the deployment's established noninteractive credential mechanism if it uses something else.

A user crontab entry can then invoke that exact launcher:

```cron
0 2 * * * /opt/reporting/bin/run-report
```

For a service, set the environment at its actual launch boundary. In systemd, the relevant portion of an existing unit or drop-in can look like this:

```ini
[Service]
Environment="ORACLE_HOME=/opt/oracle/product/19c/client_1"
Environment="TNS_ADMIN=/etc/oracle/reporting"
Environment="PATH=/opt/oracle/product/19c/client_1/bin:/usr/bin:/bin"
WorkingDirectory=/opt/reporting
```

Confirm `User=` and the real `ExecStart=` separately. Environment settings cannot correct an `ExecStart` that explicitly invokes the wrong client or a wrapper that overwrites them. Apply the unit change through the normal service deployment process and start a new process. An export in your terminal does not update an already-running service. [systemd execution environment](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html)

On Windows, inspect the service account, Oracle client installation, and the process's environment. Oracle also documents registry-based `TNS_ADMIN` lookup when the process environment does not supply it. Changing one user's interactive settings is not proof that the service received them. [Oracle's Windows naming configuration notes](https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/managing-network-address-information.html)

## Handle JDBC Thin as its own client

A Java service using `jdbc:oracle:thin:@REPORTS_APP` needs the naming directory visible to its JDBC driver. For the documented system-property approach, put the option on the service's real Java invocation, before the application arguments:

```sh
java -Doracle.net.tns_admin=/etc/oracle/reporting -jar /opt/reporting/report-job.jar
```

This is an example launcher for an existing application whose JDBC URL uses the alias; the flag does not supply the URL or credentials. Oracle documents `oracle.net.tns_admin` as a directory for Thin-driver TNS alias resolution. [JDBC TNSNames alias configuration](https://docs.oracle.com/en/database/oracle/oracle-database/19/jjdbc/data-sources-and-URLs.html)

Inspect the driver's exact version and effective connection/DataSource properties too. In its discussion of default `ojdbc.properties` discovery, Oracle's JDBC API reference describes connection-property precedence over system and environment settings. That is a configuration-file discovery rule; verify TNS alias lookup against your installed driver's documentation. Native `sqlnet.ora` assumptions do not establish what JDBC Thin will load. [Oracle JDBC connection properties](https://docs.oracle.com/en/database/oracle/oracle-database/19/jajdb/oracle/jdbc/OracleConnection.html)

Finish by running the report through cron or the service and opening a fresh database connection. Preserve the effective client path, naming directory, resolved descriptor, actual service/PDB, and job result. Those observations show both why the desktop succeeded and why the unattended process now reaches the intended database.
