# Interpret pgBadger Connection Counts and Concurrent Sessions

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: PostgreSQL, PgBadger, Database Monitoring, Troubleshooting

Description: Distinguish pgBadger connection events from concurrent database sessions, reproduce a session-peak limitation, and verify current occupancy with pg_stat_activity.

A report showing 20,000 connections does not mean PostgreSQL had 20,000 sessions open at once. The count accumulates events across the report window. Concurrency describes how many session lifetimes overlap at a particular instant.

That distinction matters when investigating connection churn, pool behavior or capacity. Dividing a connection count by the window length produces an arrival rate; it does not produce the number of open connections. This guide uses **pgBadger 13.3** to demonstrate the difference and check the report against a live database snapshot.

## Identify the quantity before interpreting the graph

| Quantity | What it describes |
|---|---|
| Connection total | Recognized connection events accumulated over the input window |
| Connections per second | The rate of those events, with the report's graph aggregation |
| Completed sessions | Disconnection records with a completed session lifetime |
| Concurrent client sessions | Client connections present at one instant, including idle connections |
| Active backends | Backends currently executing a query, which can include waiting |

In the tested PostgreSQL `stderr` path, pgBadger increments its connection total when it processes a recognized `connection authorized` message. A `connection received` message by itself does not increment that total. See the [versioned connection parser](https://github.com/darold/pgbadger/blob/v13.3/pgbadger#L17126-L17187).

Confirm that the input contains authorization and disconnection records. PostgreSQL's [connection logging documentation](https://www.postgresql.org/docs/19/runtime-config-logging.html#GUC-LOG-CONNECTIONS) distinguishes receipt, authentication and authorization. In PostgreSQL 19, `log_connections = on` remains a supported compatibility setting for those three aspects; `log_disconnections` controls termination records separately. If your deployment uses more granular options, check that the required messages are included.

Keep the report window, database instance, filters and log coverage with your result. Replayed archives can inflate an event total, and missing authorization messages can reduce it. Neither problem can be diagnosed by comparing the total directly with `max_connections`.

## Reproduce identical totals with different overlap

The first test creates three sessions one after another. The second creates three sessions that overlap. A third adds a query inside each overlapping lifetime, exposing a session-tracking limitation in this release.

Use Python 3 and pgBadger 13.3 with Perl's `JSON::XS` module. In an empty directory, save this as `make_connections.py`:

```python
from datetime import datetime, timedelta
from pathlib import Path

base = datetime(2026, 11, 29, 12)
cases = {
    "sequential": ([(0, 1), (2, 3), (4, 5)], False),
    "overlap": ([(0, 10), (2, 12), (4, 14)], False),
    "overlap-queries": ([(0, 10), (2, 12), (4, 14)], True),
}
for name, (lifetimes, add_queries) in cases.items():
    events = []
    for pid, (start, end) in enumerate(lifetimes, 101):
        events.append((start, pid,
                       "connection received: host=127.0.0.1 port=54321"))
        events.append((start + 0.001, pid,
                       "connection authorized: user=demo database=demo "
                       "application_name=fixture"))
        if add_queries:
            events.append((start + 0.010, pid,
                           "duration: 1.000 ms  statement: SELECT 1;"))
        events.append((end, pid,
                       f"disconnection: session time: 0:00:{end-start:06.3f} "
                       "user=demo database=demo host=127.0.0.1 port=54321"))
    lines = []
    for seconds, pid, message in sorted(events):
        timestamp = base + timedelta(seconds=seconds)
        stamp = timestamp.strftime("%Y-%m-%d %H:%M:%S.%f")[:-3]
        lines.append(f"{stamp} UTC [{pid}]: user=demo,db=demo,app=fixture,"
                     f"client=127.0.0.1 LOG:  {message}\n")
    Path(f"{name}.log").write_text("".join(lines))
```

These are synthetic parser inputs with explicit event ordering, not traces from a benchmark. Generate HTML and JSON reports:

```bash
pgbadger --version
python3 make_connections.py
prefix='%m [%p]: user=%u,db=%d,app=%a,client=%h '

for name in sequential overlap overlap-queries; do
  for extension in html json; do
    TZ=UTC pgbadger -f stderr -p "$prefix" \
      -o "$name.$extension" "$name.log"
  done
done
```

Save this as `check_connections.py` to inspect the separate counters:

```python
import json
from pathlib import Path

for name in ("sequential", "overlap", "overlap-queries"):
    report = json.loads(Path(f"{name}.json").read_text())
    connections = report["connection_info"]["postgres"]["count"]
    completed = report["session_info"]["postgres"]["count"]
    peaks = report["overall_stat"]["postgres"]["peak"].values()
    reported_peak = max(point.get("session", 0) for point in peaks)
    assert connections == 3, (name, connections)
    assert completed == 3, (name, completed)
    print(name, "connections=" + str(connections),
          "completed=" + str(completed), "reported_peak=" + str(reported_peak))
```

```bash
python3 check_connections.py
```

The aggregate key is `postgres` even though the fixture database is named `demo`. Our results were:

| Fixture | Connection total | Known maximum overlap | pgBadger 13.3 reported session peak |
|---|---:|---:|---:|
| Sequential lifetimes | 3 | 1 | 0 |
| Overlapping lifetimes | 3 | 3 | 2 |
| Overlapping lifetimes with queries | 3 | 3 | 0 |

All three cases have the same connection total because it measures arrivals. The reported session peak also failed to reproduce the known overlap in these fixtures. In this release's tested path, [line validation clears stored information for the current PID](https://github.com/darold/pgbadger/blob/v13.3/pgbadger#L16660-L16670) before the [session-count sample](https://github.com/darold/pgbadger/blob/v13.3/pgbadger#L17055-L17062). Subsequent messages can therefore change the tracked population even while a session remains open.

These exact peak values describe this version and fixture, not a correction factor to apply to other reports. Recheck after upgrades and treat the Simultaneous sessions section as a log-derived reconstruction that needs independent validation.

## Measure current client connections directly

For present occupancy, query [`pg_stat_activity`](https://www.postgresql.org/docs/19/monitoring-stats.html#MONITORING-PG-STAT-ACTIVITY-VIEW). Run this in autocommit with a monitoring role that can see the required activity details:

```sql
SELECT clock_timestamp() AS sampled_at,
       count(*) AS client_connections,
       count(*) FILTER (WHERE state = 'active') AS active,
       count(*) FILTER (WHERE state = 'idle') AS idle,
       count(*) FILTER (
         WHERE state IN ('idle in transaction', 'idle in transaction (aborted)')
       ) AS idle_in_transaction
FROM pg_stat_activity
WHERE backend_type = 'client backend'
  AND pid <> pg_backend_pid();
```

This counts client backends across databases on that instance and excludes the connection executing the query. It excludes background workers and replication backends. The state columns show selected categories, so they need not sum to the total if other states are present. Restricted visibility can also hide state details; PostgreSQL documents fuller access through roles such as `pg_read_all_stats`.

An `active` backend can be waiting on a lock or another event. That count is not a CPU utilization measurement. A single snapshot can also miss a brief peak, so retain time-stamped samples at an interval suitable for the incident.

We checked this exact query on an isolated PostgreSQL 14.17 instance with one idle connection, one idle transaction and one active `pg_sleep` query. It returned three client connections and one in each category. pgBadger also counted the four authorization events in that test's server log: the three clients plus the monitoring connection. The snapshot excludes itself; the historical log still records its connection event.

## Match the evidence to the operational decision

Use connection totals and rates to investigate churn: frequent reconnects, short-lived jobs or pool reuse. Compare them with authorization failures and application connection metrics over the same window.

Use sampled occupancy, connection limits and backend states when investigating capacity. With a connection pooler, keep its client side and its PostgreSQL server side separate; they can contain different numbers of connections.

For historical reconstruction, retain complete starts and ends, distinguish instances, and account for sessions already open before the window. Missing disconnects, filtered events and reused process identifiers can undermine a reconstructed lifetime. Cross-check the result against the monitoring samples collected during that period.

The local checks covered the pinned pgBadger parser, generated HTML/JSON, synthetic overlap cases and a native PostgreSQL snapshot. They did not validate PostgreSQL 19 logging end to end, pooler behavior, distributed log collection or browser chart rendering. Keep those boundaries with the report when using it to justify a capacity change.
