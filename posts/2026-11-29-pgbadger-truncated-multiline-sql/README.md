# How to Troubleshoot Truncated Multiline SQL in pgBadger Reports

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: PostgreSQL, PgBadger, Troubleshooting, Logging

Description: Distinguish lost SQL continuation lines from query-length clipping in pgBadger, verify retained samples, and rebuild reports from complete raw logs.

pgBadger can count a query and retain its duration while losing the last lines of its SQL. A report with the expected execution count can therefore omit the predicate, join or final expression you need to understand that query.

Two different stages can remove text: collecting physical continuation lines and applying a maximum query length afterward. Increasing the length limit cannot restore lines that were never collected. This guide demonstrates that distinction with **pgBadger 13.3**, using ordinary PostgreSQL `stderr` records containing `duration: ... statement:`.

## Establish where the statement ends

Choose a recognizable statement and locate its final SQL expression in the exact file passed to pgBadger. Compare that file with the original server log. Keep the whole record, including lines without a timestamp or `duration:` prefix; a line filter can retain the first line while dropping the rest.

If the final text is already absent from the parser input, repair collection first. The existing [RDS and CloudWatch collection guide](https://oneuptime.com/blog/post/2026-11-25-pgbadger-gap-free-rds-cloudwatch-rotated-logs/view) covers that branch. For structured JSON input, preserve its envelope and escaped newlines as described in the [JSON log guide](https://oneuptime.com/blog/post/2026-11-25-pgbadger-jsonlog-cloudnativepg-cloud-sql/view); do not apply a stderr line-reconstruction experiment to a different representation.

Next, inspect an original retained query sample in the report. A normalized heading replaces literals and is unsuitable for checking a literal end marker. Counts, durations and a successful exit status also cannot establish that the SQL body survived.

## Separate collection from clipping

Read the actual scheduled command, including wrapper arguments. These options differ by case:

| Option | Relevant behavior in this release |
|---|---|
| `-M`, `--no-multiline` | Disables collection of ordinary SQL continuation lines |
| `-m N`, `--maxlength N` | Limits retained query length; the default limit is 100000 |
| `-m 0` | Disables this length clipping; it does not override `-M` |

The [13.3 option documentation](https://raw.githubusercontent.com/darold/pgbadger/v13.3/README) defines the two switches separately. In the pinned source, the [ordinary continuation append](https://github.com/darold/pgbadger/blob/0514893e97296695c77755fa36c59288c3afef3e/pgbadger#L5433-L5457) checks the multiline setting before the later [query-length truncation](https://github.com/darold/pgbadger/blob/0514893e97296695c77755fa36c59288c3afef3e/pgbadger#L18118-L18148). The [clipping function](https://github.com/darold/pgbadger/blob/0514893e97296695c77755fa36c59288c3afef3e/pgbadger#L20412-L20421) appends `[...]` when it cuts text.

That suffix is a useful clue, but its absence does not prove completeness. Missing continuation lines in the following experiment have no such suffix. These claims concern the tested ordinary statement path; prepared statements, parameters, error details, lock records and other formats have additional handling.

## Reproduce the two causes independently

Use an empty working directory, Python 3 and pgBadger 13.3 with Perl's `JSON::XS` module for JSON output. Save this as `make_logs.py`:

```python
from pathlib import Path

header = (
    "2026-11-29 12:00:00.000 UTC [4242]: "
    "user=demo,db=demo,app=fixture,client=127.0.0.1 "
    "LOG:  duration: 12.000 ms  statement: "
)
multiline = (
    "SELECT 'BEGIN_MARKER' AS first_piece,\n"
    "       'MIDDLE_MARKER' AS middle_piece,\n"
    "       'MULTILINE_END' AS last_piece;"
)
long_query = "SELECT '" + "x" * 320 + "' AS padding, 'LENGTH_END' AS last_piece;"

Path("multiline.log").write_text(header + multiline + "\n")
Path("long.log").write_text(header + long_query + "\n")
```

The first query spans three physical lines and fits comfortably below the default length limit. The second occupies one line and exceeds the deliberately small limit used below. This keeps the two causes separate. Both files contain synthetic SQL and a synthetic 12 ms duration.

Run this in Bash. Every invocation reads the raw log again, runs serially and writes a separate report:

```bash
set -euo pipefail
umask 077
pgbadger --version
python3 make_logs.py
prefix='%m [%p]: user=%u,db=%d,app=%a,client=%h '

report() {
  local name="$1" input="$2" extension
  shift 2
  for extension in json html; do
    TZ=UTC pgbadger -f stderr -p "$prefix" -j 1 -J 1 \
      -o "$name.$extension" "$@" "$input"
  done
}

report multiline-full multiline.log
report multiline-disabled multiline.log -M
report multiline-disabled-unlimited multiline.log -M -m 0
report length-clipped long.log -m 128
report length-raised long.log -m 512
report length-unlimited long.log -m 0
```

The prefix matches these fixtures. Replace it when using real logs; PostgreSQL defines the prefix fields in its [logging reference](https://www.postgresql.org/docs/19/runtime-config-logging.html#GUC-LOG-LINE-PREFIX). Do not add incremental options or reuse a last-parsed checkpoint during this controlled comparison.

Save this as `check_samples.py`. It checks retained sample text, rather than merely finding a marker somewhere in the report:

```python
import json
from pathlib import Path

cases = [
    ("multiline-full", "MULTILINE_END", True, False),
    ("multiline-disabled", "MULTILINE_END", False, False),
    ("multiline-disabled-unlimited", "MULTILINE_END", False, False),
    ("length-clipped", "LENGTH_END", False, True),
    ("length-raised", "LENGTH_END", True, False),
    ("length-unlimited", "LENGTH_END", True, False),
]
for name, marker, expected_end, expected_clip in cases:
    data = json.loads(Path(name + ".json").read_text())
    groups = data["normalyzed_info"]["postgres"]
    samples = [sample["query"] for group in groups.values()
               for sample in group["samples"].values()]
    assert len(samples) == 1, (name, samples)
    query = samples[0]
    count = data["overall_stat"]["queries_number"]
    assert count == 1, (name, count)
    assert (marker in query) == expected_end, (name, query)
    assert ("[...]" in query) == expected_clip, (name, query)
    print(name, "count=", count, "end=", marker in query,
          "clipped=", "[...]" in query)
```

```bash
python3 check_samples.py
```

`normalyzed_info` is the spelling used in this version's JSON output; `postgres` is its aggregate key, although the fixture database is named `demo`. The checker deliberately expects one sample because each fixture contains one execution. Adapt that selection before applying it to a production report with many samples.

The local runs produced these results:

| Input and options | Query count | Final marker retained | Clipping suffix |
|---|---:|---|---|
| Multiline, default collection | 1 | Yes | No |
| Multiline, `-M` | 1 | No | No |
| Multiline, `-M -m 0` | 1 | No | No |
| One-line long query, `-m 128` | 1 | No | Yes |
| One-line long query, `-m 512` | 1 | Yes | No |
| One-line long query, `-m 0` | 1 | Yes | No |

Every case also retained the same 12 ms duration. With `-M`, the sample stopped after the first expression; unlimited length did not bring the continuation lines back. With `-m 128`, the one-line query was collected but then clipped. Increasing that limit to 512 retained its final marker without disabling the length bound entirely.

## Repair the affected stage and rebuild

If complete ordinary stderr records lose their continuation lines only with `-M`, remove that option from the command responsible for the report and reparse the preserved raw input. Multiline collection is enabled by default in this release. Keep the format, prefix and other conditions fixed while confirming the correction.

If clipping is the cause, choose a sufficient length limit and verify representative long statements. The fixture's 512 limit is a demonstration, not a production recommendation. Disabling clipping with `-m 0` can help isolate the cause on a bounded sample, but retaining large SQL has resource costs and can affect grouping. The [memory and query-length guide](https://oneuptime.com/blog/post/2026-11-25-pgbadger-memory-busy-postgresql-logs/view) explains that tradeoff.

Write the diagnostic result to a separate output location using a fresh raw-log parse. Previously generated binary or incremental aggregates cannot reconstruct SQL text discarded during their creation. Preserve scheduled state while diagnosing the problem; after verification, rebuild the affected report interval from its complete source logs.

If the serial result is complete but a parallel result is not, follow the [parallel parsing comparison](https://oneuptime.com/blog/post/2026-11-25-pgbadger-j-jobs-parallel-large-many-logs/view). If serial parsing still loses text with ordinary collection and a sufficient length limit, retain a minimal reproducer, the exact command and installed version before investigating another parser path.

The checks here ran with pgBadger 13.3 and Perl 5.34.1, inspecting retained JSON samples and generated HTML. A real multiline statement logged by an isolated PostgreSQL 14.17 instance reproduced the collection difference; that older server was only a local fixture. The checks do not establish behavior for every log format, deployed collector, prepared-statement path or browser rendering issue. Confirm the final SQL expression in the actual retained sample before accepting the repaired report.
