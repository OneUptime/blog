# Align Log Timestamps and JavaScript Chart Time Zones in pgBadger

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: PostgreSQL, PgBadger, Troubleshooting, Logging

Description: Separate PostgreSQL log time, pgBadger timestamp conversion, and browser display time, then verify chart alignment with a reproducible offset fixture.

A query appears at 15:30 in the PostgreSQL log, 10:00 in a monitoring dashboard, and 05:00 when a colleague opens the pgBadger report. Those times can describe the same event. Before changing an offset, identify which clock each view uses.

This guide tests **pgBadger 13.3** with ordinary PostgreSQL `stderr` records. Its two time-zone options act at different stages. The examples use a fixed UTC+05:30 source and a UTC report-generation process so the result does not depend on the machine running the command.

## Establish the source timestamp

On the database instance that produced the log, inspect:

```sql
SHOW log_timezone;
SHOW TimeZone;
SHOW log_line_prefix;
```

PostgreSQL's [`log_timezone`](https://www.postgresql.org/docs/19/runtime-config-logging.html#GUC-LOG-TIMEZONE) controls server-log timestamps across the cluster. The session's [`TimeZone`](https://www.postgresql.org/docs/19/runtime-config-client.html#GUC-TIMEZONE) controls SQL timestamp display and interpretation. Changing a session to UTC does not establish that the server log is UTC.

Keep a complete original log line, including its date, milliseconds and zone suffix. Also record the database instance and the report generator's environment. A syslog collector or exported cloud-log wrapper can introduce another timestamp; the examples below do not cover those formats.

## Choose where the conversion belongs

The [pgBadger option reference](https://pgbadger.darold.net/documentation.html) distinguishes log conversion from JavaScript graph adjustment:

| Setting | What it affects | Example for a UTC+05:30 source |
|---|---|---|
| `--log-timezone +5.5` | Parsed activity timestamps and their aggregation buckets | 15:30 becomes 10:00 before aggregation |
| `--timezone +5.5`, or `-Z +5.5` | Epoch timestamps written for time-series charts | A 15:30 bucket is encoded as 10:00 UTC |
| Browser time zone | Local rendering of a JavaScript date | 10:00 UTC appears as 05:00 in New York on this date |

In the [13.3 implementation](https://github.com/darold/pgbadger/blob/v13.3/pgbadger#L20394-L20409), a positive option subtracts that many hours. These are numeric offsets, including fractions; they are not IANA zone names such as `Asia/Kolkata`.

Use the chart option when parsed timestamps should retain the source's wall-clock values. Use the log option when the activity itself should be grouped on a converted timeline. In the second case, keep the chart correction at zero in a UTC generator environment. Supplying `+5.5` to both options would apply the same correction twice.

## Reproduce the difference with three queries

Use pgBadger 13.3, Python 3, and Perl's `JSON::XS` module for the JSON output. Confirm the executable before comparing results:

```bash
pgbadger --version
```

In an empty working directory, create a small synthetic log. No database connection is needed for this part:

```bash
cat > offset.log <<'LOG'
2026-11-29 15:30:00.000 +0530 [101]: user=demo,db=demo,app=tzcheck,client=127.0.0.1 LOG:  duration: 100.000 ms  statement: SELECT 1;
2026-11-29 15:31:00.000 +0530 [101]: user=demo,db=demo,app=tzcheck,client=127.0.0.1 LOG:  duration: 100.000 ms  statement: SELECT 2;
2026-11-29 15:35:00.000 +0530 [101]: user=demo,db=demo,app=tzcheck,client=127.0.0.1 LOG:  duration: 100.000 ms  statement: SELECT 3;
LOG

prefix='%m [%p]: user=%u,db=%d,app=%a,client=%h '

for extension in html json; do
  TZ=UTC pgbadger -f stderr -p "$prefix" \
    --timezone +5.5 \
    -o "chart-only.$extension" offset.log

  TZ=UTC pgbadger -f stderr -p "$prefix" \
    --log-timezone +5.5 --timezone 0 \
    -o "normalized.$extension" offset.log
done
```

For this fixture, the numeric suffix is not enough to make pgBadger convert the activity automatically. The explicit options produce these results:

| Report | First parsed query | First nonzero maximum-rate chart point, in UTC | Query count |
|---|---|---|---|
| `chart-only` | 2026-11-29 15:30:00 | 2026-11-29 10:00:00 | 3 |
| `normalized` | 2026-11-29 10:00:00 | 2026-11-29 10:00:00 | 3 |

The chart uses five-minute aggregation by default. The first fixture query falls exactly on a bucket boundary, making the comparison unambiguous.

Save the following as `check_times.py`. It checks the generated artifacts rather than guessing from a screenshot:

```python
import json
import re
from datetime import datetime, timezone
from pathlib import Path

expected = {
    "chart-only": "2026-11-29 15:30:00",
    "normalized": "2026-11-29 10:00:00",
}
for name, first_query in expected.items():
    report = json.loads(Path(f"{name}.json").read_text())
    stats = report["overall_stat"]["postgres"]
    assert stats["queries_number"] == 3, stats
    assert stats["first_query_ts"] == first_query, stats

    html = Path(f"{name}.html").read_text()
    match = re.search(
        r"var queriespersecond_graph_\d+_d1\s*=\s*(\[.*?\]);", html
    )
    assert match, "Maximum query-rate series not found"
    points = json.loads(match.group(1))
    first_ms = min(timestamp for timestamp, value in points if value > 0)
    instant = datetime.fromtimestamp(first_ms / 1000, timezone.utc)
    assert instant.isoformat() == "2026-11-29T10:00:00+00:00", instant
    print(name, "queries=3", "first_query=" + first_query,
          "first_chart=" + instant.isoformat())
```

```bash
python3 check_times.py
```

`postgres` is the aggregate key in this fixture's JSON, even though its database is named `demo`. The checker intentionally targets this release's output structure. It is not a general validator for every report type.

Also distinguish `first_query_ts` from `first_log_ts`: in this test, the latter retains the original 15:30 log timestamp even in the normalized JSON. A raw log boundary is not evidence that the activity conversion failed.

## Check the browser separately

The [bundled chart code](https://github.com/darold/pgbadger/blob/v13.3/resources/pgbadger.js#L70-L119) constructs a JavaScript `Date` for line-chart tooltips. Local date rendering depends on the reader's environment; `--timezone` does not lock every reader's browser to a named zone.

Run this in the report page's browser console:

```javascript
const sample = new Date("2026-11-29T10:00:00Z");
console.log({
  utc: sample.toISOString(),
  local: sample.toString(),
  offsetMinutes: sample.getTimezoneOffset()
});
```

The UTC value stays fixed. On this date, New York gives a local time of 05:00 and an offset of 300 minutes; Kolkata gives 15:30 and -330. JavaScript's [`getTimezoneOffset()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/getTimezoneOffset) uses the opposite sign from the source-offset notation above.

Open the actual report, hover over the relevant time-series point, and compare its local display with this known instant. A static table containing 15:30 and a localized chart containing 05:00 need not indicate missing queries. Record the zone alongside screenshots used in an incident review.

## Make repeated reports consistent

There is a subtle zero-offset behavior in 13.3: when the internal chart offset is zero and the input was not detected as UTC, pgBadger falls back to the generator's current local offset. Therefore, `--timezone 0` alone is not a reliable way to force zero for every input. The `TZ=UTC` environment in the example makes that fallback zero too. Forcing `-f stderr` also bypasses the format-autodetection path that recognizes a literal UTC suffix. Our UTC control log behaved differently with and without that flag on a New York generator; inspect the [autodetection code](https://github.com/darold/pgbadger/blob/v13.3/pgbadger#L18849-L18874) when checking another input path.

For future collection, an agreed UTC log policy reduces ambiguity. For existing logs, preserve the originals and test any conversion in a fresh output location. A fixed offset cannot represent both sides of a daylight-saving transition or a mixture of source zones. Split such inputs by their known offsets or normalize them with a format-aware process before combining results.

Changing the parsed timeline can move activity across midnight. Check daily boundaries as well as a midday point. In the tested `stderr` path, begin/end filtering examines original log timestamps before the log-timezone shift, so verify filter bounds against the raw records. Rebuilding HTML alone cannot move already-stored aggregation buckets onto another timeline; reconstruct those aggregates from the retained logs in a separate state directory.

The local checks for this guide exercised pgBadger's generated HTML and JSON, offset arithmetic, a midnight crossing, and JavaScript date formatting under several process time zones. They did not exercise a live PostgreSQL deployment or browser chart rendering. Complete that final browser check through the same serving path your readers use before publishing a corrected report.
