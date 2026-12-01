# How to Produce pgBadger HTML and JSON Reports from One Saved Binary Analysis

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: PostgreSQL, PgBadger, Observability, Data Pipeline

Description: Save one pgBadger analysis, render HTML and JSON from that binary, and verify output paths, retained totals and unchanged source data.

An incident review may need an HTML report for people and JSON for a downstream tool. Saving the analysis first gives both consumers the same captured workload without parsing the original PostgreSQL logs again each time.

With **pgBadger 13.3**, use two stages: create one `.bin` file, then load that file to generate the presentation formats. Keep an explicit output directory and write JSON before HTML. The examples below exercise both details, including a version-specific output-order difference.

## Capture the analysis once

Use Bash, pgBadger 13.3, Python 3 and the `shasum` utility. JSON output also requires Perl's `JSON::XS` module. Start in an empty working directory; these commands create a small synthetic log with three executions and 30 ms of total duration:

```bash
set -euo pipefail
umask 077
pgbadger --version
perl -MJSON::XS -e 'print "JSON::XS available\n"'

cat > fixture.log <<'LOG'
2026-11-29 12:00:00.000 UTC [4242]: user=demo,db=shop,app=fixture,client=127.0.0.1 LOG:  duration: 2.500 ms  statement: SELECT total FROM orders WHERE id = 1;
2026-11-29 12:00:01.000 UTC [4242]: user=demo,db=shop,app=fixture,client=127.0.0.1 LOG:  duration: 7.500 ms  statement: SELECT total FROM orders WHERE id = 2;
2026-11-29 12:00:02.000 UTC [4242]: user=demo,db=shop,app=fixture,client=127.0.0.1 LOG:  duration: 20.000 ms  statement: SELECT sum(total) FROM orders;
LOG

pgbadger -f stderr \
  -p '%m [%p]: user=%u,db=%d,app=%a,client=%h ' \
  -o analysis.bin fixture.log
shasum -a 256 analysis.bin > analysis.sha256
```

The `.bin` output suffix selects binary analysis. For a real capture, substitute a closed log and its actual prefix, then record the database instance, collection window, logging policy, parser version and options alongside the saved file. The [official binary-format documentation](https://github.com/darold/pgbadger/blob/v13.3/README) describes saving analysis and subsequently rendering reports from it.

This is a standalone snapshot. Incremental calendars and their checkpoints are a separate workflow, covered by the [incremental reporting guide](https://oneuptime.com/blog/post/2026-11-25-pgbadger-daily-weekly-incremental-reports-rotation/view).

Only load binaries from your trusted reporting process. pgBadger uses Perl Storable serialization, whose [security documentation](https://metacpan.org/pod/Storable#SECURITY-WARNING) warns against loading untrusted data. The saved analysis can also contain original SQL samples and database identifiers.

## Render both formats into a known directory

Create new destination and scratch directories, then pass only the saved binary as input:

```bash
mkdir rendered scratch
scratch_dir="$(pwd)/scratch"

pgbadger --tempdir "$scratch_dir" -O rendered \
  -o report.json -o report.html analysis.bin

test -s rendered/report.json
test -s rendered/report.html
shasum -a 256 -c analysis.sha256
```

The checksum check should print `analysis.bin: OK`. It detects a changed binary; it does not establish that the original capture was complete. Retain the raw logs according to your normal policy, even though this rendering step does not need them.

Repeated `-o` options request multiple formats, inferred here from the filenames. `-O` selects their destination, while `--tempdir` provides scratch space. The [option reference](https://raw.githubusercontent.com/darold/pgbadger/v13.3/README) documents these switches and the JSON dependency.

Use the explicit `-O` even with simple relative output names. In our first 13.3 test, omitting it placed the reports under Perl's temporary directory rather than the working directory. The [multiple-output setup](https://github.com/darold/pgbadger/blob/0514893e97296695c77755fa36c59288c3afef3e/pgbadger#L819-L889) creates a temporary binary filename before deriving the default output directory. Check the actual destination files instead of accepting a successful exit as sufficient evidence.

Keep JSON first in this tested command. HTML generation can modify in-memory report data: our HTML-first run added derived fields and empty buckets to the subsequent JSON, and some nested application/user counts became strings. With JSON first, the exported object matched a separate JSON-only render of the same binary. Core counts and durations agreed in both orders, but the JSON structures were not identical. Pin the order and validate the fields your consumer needs.

Do not add `-o another.bin` to the multi-format rendering command. This release explicitly rejects combining binary output with other output formats. Save the binary in the first stage, as above; the [format guard](https://github.com/darold/pgbadger/blob/0514893e97296695c77755fa36c59288c3afef3e/pgbadger#L741-L750) enforces that boundary.

## Check the workload represented by both reports

Save this as `check_report.py`:

```python
import json
from pathlib import Path

report = json.loads(Path("rendered/report.json").read_text())
groups = report["normalyzed_info"]["postgres"]
executions = sum(group["count"] for group in groups.values())
duration_ms = sum(group["duration"] for group in groups.values())

assert report["overall_stat"]["queries_number"] == 3
assert executions == 3
assert len(groups) == 2
assert duration_ms == 30
print(f"{executions} executions, {len(groups)} groups, {duration_ms} ms")
```

```bash
python3 check_report.py
```

`normalyzed_info` is the actual spelling in this release's JSON. Its combined-report bucket is `postgres`, although the fixture database is `shop`. Two statements differ only by their ID literal, so they form one normalized group; the aggregate query forms the other.

Open `rendered/report.html` and compare its **Number of queries**, **Number of unique normalized queries** and **Total query duration** figures with 3, 2 and 30 ms. Inspect the original SQL samples too. For a real report, replace these fixture assertions with expectations from the capture manifest and known statements.

The local checks used pgBadger 13.3 and Perl 5.34.1. Both formats retained the fixture's totals and samples, and the binary hash stayed unchanged. Rendering also succeeded after the synthetic raw log was moved out of its original location. HTML figures and SQL were checked in the generated file; browser chart rendering was not tested.

## Preserve what makes the snapshot interpretable

A saved binary contains the analysis retained by its producing run. Rendering cannot recover discarded SQL, omitted events or distinctions already merged during normalization. Keep capture and rendering versions together, and carry forward configuration that affects stored statistics, such as histogram boundaries. Reparse complete raw logs when those analytical choices need to change.

Treat JSON as a versioned data interface rather than assuming every field and type is stable across upgrades. Keep a fixture like this one with the downstream consumer. Use the [export guide](https://oneuptime.com/blog/post/2026-11-25-pgbadger-export-json-csv-query-fingerprints/view) when defining an ingestion schema or replay identity.

Publish only the reviewed outputs through your existing process, keeping the binary private. Generating two files describes the same captured workload twice; importing the same JSON again should not create additional database activity in the destination.
