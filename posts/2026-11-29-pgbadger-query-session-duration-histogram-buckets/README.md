# Customize Query and Session Duration Buckets in pgBadger

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: PostgreSQL, PgBadger, Performance, Monitoring

Description: Choose pgBadger duration histogram boundaries, verify query and session counts at exact thresholds, and avoid mixing incompatible bucket definitions in saved reports.

A latency histogram is useful only when its boundaries answer your question. A broad bucket can hide the difference between a query that usually takes 20 milliseconds and one that regularly exceeds a 100-millisecond budget. Database sessions need a different scale: a connection can stay open for minutes or hours while executing many short queries.

In **pgBadger 13.3**, use `--histogram-query` and `--histogram-session` to customize these distributions. Both accept comma-separated boundaries in **milliseconds**, even when session durations are displayed as minutes or hours. The [versioned option reference](https://github.com/darold/pgbadger/blob/v13.3/README) lists these options and their defaults.

## Distinguish duration buckets from time intervals

These settings control different dimensions:

| Option | Meaning |
|---|---|
| `--histogram-query '0,10,50,100,1000'` | Group observed query durations by elapsed milliseconds |
| `--histogram-session '0,1000,60000,300000'` | Group completed session durations by elapsed milliseconds |
| `--histo-average 5` | Use five-minute intervals for the relevant activity histograms over time |
| `--average 1` | Use one-minute averaging for the relevant activity graphs |

Changing the interval between points on a timeline does not redefine the duration ranges. Start with the question you need to answer, such as how many observed queries took at least 100 milliseconds or how many completed sessions lasted five minutes or longer.

Supply at least two nonnegative integer boundaries, start at zero, and keep them strictly increasing without duplicates. In the [13.3 option parser](https://github.com/darold/pgbadger/blob/v13.3/pgbadger#L1061-L1081), character checks do not establish that the list is ordered correctly. Decimal boundaries such as `0.5` and unit strings such as `1s` are rejected; use `1000` for one second. Fractional durations in the input log are still supported.

## Check what the input actually measures

Query-duration buckets describe the duration records available to pgBadger. PostgreSQL's [`log_min_duration_statement`](https://www.postgresql.org/docs/19/runtime-config-logging.html#GUC-LOG-MIN-DURATION-STATEMENT) can restrict those records to statements above a threshold. Empty fast buckets in a slow-query log do not prove that no fast queries ran. Record the threshold, sampling policy and report filters when comparing distributions.

The session histogram uses disconnection records containing session duration. PostgreSQL's [`log_disconnections`](https://www.postgresql.org/docs/19/runtime-config-logging.html#GUC-LOG-DISCONNECTIONS) supplies that information. An active connection has no completed lifetime to contribute yet, and a pool's long-lived connection is not the same measurement as an application's transaction or request latency.

Before changing collection settings, inspect the existing log for the duration and disconnection messages you expect. Bucket options cannot recover missing records.

## Generate a report with known boundary values

The following synthetic test needs pgBadger 13.3, Python 3, and Perl's `JSON::XS` module for JSON output. Work in an empty directory and save this as `make_fixture.py`:

```python
from datetime import datetime, timedelta
from pathlib import Path

query_ms = [0, 9.999, 10, 49.999, 50, 99.999, 100, 999.999, 1000, 1500]
session_ms = [0, 999, 1000, 59999, 60000, 299999, 300000, 3600000]
clock = datetime(2026, 11, 29, 12)
lines = []

def add(pid, message):
    global clock
    clock += timedelta(seconds=1)
    stamp = clock.strftime("%Y-%m-%d %H:%M:%S.000 UTC")
    lines.append(f"{stamp} [{pid}]: user=demo,db=demo,app=buckets,"
                 f"client=127.0.0.1 LOG:  {message}\n")

for number, duration in enumerate(query_ms, 1):
    add(101, f"duration: {duration:.3f} ms  statement: SELECT {number};")

for pid, duration in enumerate(session_ms, 201):
    hours, remainder = divmod(duration, 3600000)
    minutes, remainder = divmod(remainder, 60000)
    seconds, milliseconds = divmod(remainder, 1000)
    elapsed = f"{hours}:{minutes:02d}:{seconds:02d}.{milliseconds:03d}"
    add(pid, f"disconnection: session time: {elapsed} "
             "user=demo database=demo host=127.0.0.1 port=54321")

Path("histograms.log").write_text("".join(lines))
```

The disconnect messages deliberately include their durations without corresponding connection-start messages. This isolates the duration histogram behavior; it is not a test of connection tracking or real database performance.

Generate both a report to read and data to inspect:

```bash
pgbadger --version
python3 make_fixture.py

prefix='%m [%p]: user=%u,db=%d,app=%a,client=%h '
for extension in html json; do
  TZ=UTC pgbadger -f stderr -p "$prefix" \
    --histogram-query '0,10,50,100,1000' \
    --histogram-session '0,1000,60000,300000' \
    -o "custom.$extension" histograms.log
done
```

For your own logs, replace the path and prefix with the actual values. Keep the chosen boundaries identical for both output formats.

## Verify boundaries and totals

The [bucket-selection function](https://github.com/darold/pgbadger/blob/v13.3/pgbadger#L2766-L2775) assigns values to ranges that include the lower boundary and exclude the upper boundary. With the query list above:

| Input duration | Actual range |
|---|---|
| 9.999 ms | `0 <= duration < 10` |
| 10 ms | `10 <= duration < 50` |
| 999.999 ms | `100 <= duration < 1000` |
| 1000 ms | `duration >= 1000` |

The final overflow bucket includes equality. In 13.3, its HTML label uses `> 1000ms`, even though an observation of exactly 1000 milliseconds belongs there. Session buckets follow the same rule: exactly 300000 milliseconds enters the final bucket labeled `> 5m`.

Save this as `check_histograms.py`:

```python
import json
from pathlib import Path

report = json.loads(Path("custom.json").read_text())
histogram = report["overall_stat"]["postgres"]["histogram"]
expected = {
    "query": {"0": 2, "10": 2, "50": 2, "100": 2, "-1": 2},
    "session": {"0": 2, "1000": 2, "60000": 2, "-1": 2},
}
for kind, buckets in expected.items():
    actual = histogram[f"{kind}_time"]
    total = histogram[f"{kind}_total"]
    assert actual == buckets, (kind, actual)
    assert sum(actual.values()) == total, (kind, actual, total)
    print(kind, "total=" + str(total), "buckets=" + str(actual))
```

```bash
python3 check_histograms.py
```

Expect ten query observations and eight session observations, with two observations in each configured range. The JSON keys are lower boundaries; `-1` identifies overflow. Here, `postgres` is pgBadger's aggregate key, although the fixture database is named `demo`.

In `custom.html`, open the Table tabs under the query-time and session-time histograms. Each query range should contain 20% of the fixture observations; each session range should contain 25%. These are separate ranges, not cumulative counters. To count queries below 100 milliseconds, add the first three query buckets: six of ten observations.

## Keep one bucket definition across saved reports

Treat the bucket lists as part of the report's configuration. Use the same lists when producing daily binary data, merging reports and regenerating HTML. Record them alongside the pgBadger version and logging policy.

Saved histogram counts are already grouped. Changing the options while reading an old binary does not reconstruct the original observations. In a local test, parsing this fixture with the defaults and then rendering its binary with the custom lists made the displayed query rows account for only five of the original ten observations. The new labels were being applied to incompatible stored bucket keys.

When changing boundaries, reparse retained source logs into a fresh output or incremental-state directory, then verify the totals before publication. Preserve the previous reports for comparisons that use their original bucket definition. Avoid combining old and new binary aggregates as if their ranges were interchangeable.

The checks for this guide exercised synthetic `stderr` input, exact boundary values, JSON counts, generated HTML tables and a binary-schema mismatch using the pinned release. They did not exercise live PostgreSQL logging, production incremental collection or browser chart rendering. Those integrations still need checks against your own logging and publication setup.
