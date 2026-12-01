# How to Analyze PgBouncer Pool Activity Alongside PostgreSQL Queries with pgBadger

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: PostgreSQL, PgBadger, PgBouncer, Database Monitoring, Logging

Description: Combine PgBouncer statistics and PostgreSQL query logs in one pgBadger report, verify both input formats, and distinguish pool waiting from query execution.

A request can spend time waiting for a pooled connection before PostgreSQL starts executing its query. Looking only at PostgreSQL's logged statement duration can therefore miss part of the delay. A combined pgBadger report puts the pooler's historical activity beside the SQL evidence.

This walkthrough uses **pgBadger 13.3** and two separate text files: PostgreSQL stderr records and PgBouncer records with a **bracketed process ID**, such as `[1234]`. Its executable fixture is synthetic; it tests the analyzer, not a live pool or an application's end-to-end latency.

## Collect both sides of the incident

Keep closed log copies from one PgBouncer instance and the PostgreSQL instance it serves. Record their time zones and the incident interval. If the pooler routes to several servers, retain that mapping; a combined graph does not identify which backend handled each client request.

On an existing PgBouncer deployment, review these settings in the configuration managed by your service:

```ini
[pgbouncer]
log_stats = 1
stats_period = 60
log_connections = 1
log_disconnections = 1
log_pooler_errors = 1
```

`log_stats` enables periodic aggregate records, and `stats_period` controls their interval in seconds. The other controls retain login, disconnect and pooler-error evidence. Apply changes through the service's normal configuration and reload process, then inspect the actual log destination. These are additions to an existing configuration, not a complete pooler configuration. [PgBouncer configuration reference](https://www.pgbouncer.org/config.html#log_stats)

PostgreSQL must separately log the SQL and durations you want to investigate. Follow the [query logging guide](https://oneuptime.com/blog/post/2026-11-25-pgbadger-duration-statement-logging-report-accuracy/view) for that policy. A slow-query threshold means the SQL report describes only captured statements, while PgBouncer's statistics can describe a wider workload.

Preserve the two input files separately. Their record formats differ, and their timestamps need a common interpretation. pgBadger exposes separate `--log-timezone` and `--timezone` controls for log timestamps and chart display; check their [documented meanings](https://raw.githubusercontent.com/darold/pgbadger/v13.3/README) before applying offsets.

## Create a small parser acceptance fixture

Run this in a new, empty directory with Python 3 installed. It writes `postgresql.log` and `pgbouncer.log`; use different filenames when working with real incident evidence.

```bash
umask 077
python3 - <<'PY'
with open('postgresql.log', 'w') as pg, open('pgbouncer.log', 'w') as pool:
    for minute in range(12):
        stamp = f'2026-11-29 09:{minute:02d}:00.000 UTC'
        pg.write(
            f'{stamp} [4242]: user=app,db=shop,app=checkout,client=127.0.0.1 '
            'LOG:  duration: 12.000 ms  statement: SELECT 42 AS incident_probe;\n'
        )
        wait = 2000 if minute < 6 else 120000
        pool.write(
            f'{stamp} [1234] LOG stats: 10 xacts/s, 50 queries/s, '
            '0 client parses/s, 0 server parses/s, 0 binds/s, '
            'in 1000 B/s, out 2000 B/s, xact 15000 us, '
            f'query 12000 us, wait {wait} us\n'
        )
PY
```

The independent fixture values make the two streams easy to distinguish. They do not simulate a complete workload or claim that the twelve SQL samples account for the pooler's stated rate. Each file has one record per minute.

The statistics fields and lowercase `stats:` label follow the shape emitted by the inspected [PgBouncer 1.24.1 statistics implementation](https://github.com/pgbouncer/pgbouncer/blob/pgbouncer_1_24_1/src/stats.c#L356-L400). That implementation aggregates pool statistics before logging them. It does not emit a separate SQL statement for every query in this record.

## Build a combined report with explicit formats

With pgBadger 13.3 installed, run this in the fixture directory:

```bash
pgbadger --version
TZ=UTC pgbadger -v \
  --pid-file incident.pid \
  -f pgbouncer3 \
  -p '%m [%p]: user=%u,db=%d,app=%a,client=%h ' \
  --begin '2026-11-29 08:59:59' \
  --end '2026-11-29 09:12:01' \
  -o incident.html \
  postgresql.log:stderr pgbouncer.log
```

The `:stderr` suffix is a pgBadger input-format annotation; the file on disk remains `postgresql.log`. In this release, an input suffix is checked before the global `-f` value. PostgreSQL therefore uses its stderr parser and the supplied prefix, while the other file uses `pgbouncer3`, the parser for bracketed PgBouncer process IDs. This numbered variant is present in the [pinned 13.3 implementation](https://github.com/darold/pgbadger/blob/0514893e97296695c77755fa36c59288c3afef3e/pgbadger#L2823-L2834), although the general help lists `pgbouncer` without enumerating the variants.

Use this command only for the demonstrated layouts. An unbracketed process ID or a syslog wrapper needs the matching parser. Replace the dates, input paths and PostgreSQL prefix with the values used by your actual logs. Keep all PostgreSQL input arguments explicitly annotated when using this global pooler format.

Format verification matters here. In the local 13.3 test, automatically detecting the fixture files with the same PostgreSQL prefix exited successfully but retained **zero PgBouncer statistics records**. The explicit command retained both streams. The [format-selection code](https://github.com/darold/pgbadger/blob/0514893e97296695c77755fa36c59288c3afef3e/pgbadger#L18865-L18962) and its PgBouncer detection rules explain why an apparently successful run needs a content check.

Keep the regular PostgreSQL and PgBouncer sections available for comparison. The documented `--pgbouncer-only` option limits the report to PgBouncer-related presentation; it is unnecessary for this combined report. [pgBadger 13.3 options](https://github.com/darold/pgbadger/blob/v13.3/README)

## Verify separate counts and units

Open `incident.html` and check both the SQL information and the PgBouncer section. The fixture produced these results:

| Evidence | Expected result |
|---|---|
| PostgreSQL query count | 12 |
| Normalized SQL groups | 1, containing `incident_probe` |
| PgBouncer request peak | 50 queries/second |
| PgBouncer average query-duration peak | 12 ms |
| PgBouncer average waiting-time peak | 120 ms |

The PgBouncer waiting values change from 2 ms to 120 ms at 09:06. The SQL samples remain at 12 ms. That gives you a visible distinction between the two measurements without asserting that one particular SQL execution experienced a particular wait.

For a matching JSON analysis, the tested release stored twelve PgBouncer statistics samples. Its internal `pgb_overall_stat.queries_number` field counts those records, not SQL executions. The PostgreSQL query count belongs to a separate structure. Do not add the two counts together.

There are also precision limits. The 13.3 parser converts PgBouncer's microsecond query/wait averages into integer milliseconds and assigns the statistics to minute buckets. Multiple samples within one minute can overwrite that minute's values; a shorter logging interval does not establish finer report resolution. The one-record-per-minute fixture avoids that ambiguity. [Statistics parsing and storage](https://github.com/darold/pgbadger/blob/0514893e97296695c77755fa36c59288c3afef3e/pgbadger#L17730-L17751)

## Use the comparison to choose the next check

Rising pool wait with stable captured SQL timings is a reason to investigate connection availability, long-held transactions and workload changes. Rising SQL durations suggest investigating database execution too. Neither pattern proves a root cause, and differently filtered populations cannot be treated as matching samples.

For a live incident, an authorized account on PgBouncer's admin database can inspect `SHOW POOLS` and `SHOW STATS`. `cl_waiting` identifies clients that have submitted queries but lack a server connection; `maxwait` describes the oldest queued client's wait. Those current observations complement historical logs. PgBouncer's query-time and server-assignment wait averages also have different denominators, so adding them is not a measured request percentile. [PgBouncer administration and statistics](https://www.pgbouncer.org/usage.html#show-pools)

The checks for this guide ran pgBadger 13.3 with Perl 5.34.1, parsed the exact fixture, inspected JSON values, and checked the generated HTML for both sections and the retained SQL. They did not run a live PgBouncer service, apply the configuration to a deployment, or render the charts in a browser. Before using a real report, require a known PostgreSQL statement and a matching raw PgBouncer statistics record to survive the actual collection and analysis path.
