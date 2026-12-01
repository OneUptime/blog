# How to Generate EXPLAIN Scripts for the Slowest Queries with pgbadger_tools

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: PostgreSQL, PgBadger, Performance, Troubleshooting

Description: Generate reviewable EXPLAIN scripts from pgBadger binary samples, repair a pinned helper's query-limit handling locally, and verify counts before executing SQL.

pgBadger retains examples of slow SQL in its binary analysis. The companion `tools/pgbadger_tools` script can turn those samples into `EXPLAIN` statements, either on standard output or in individual files. This prepares an investigation; it does not recover the execution plan used by the original query.

This guide uses **pgBadger 13.3** and its companion helper, whose source declares version **2.0**. The pinned helper needs a small local correction to export multiple slowest samples reliably. The walkthrough preserves the downloaded original and generates SQL without connecting to PostgreSQL.

## Keep script generation separate from execution

In `pgbadger_tools`, supplying any of `-d`, `-h`, `-p` or `-U` builds a `psql` command and enables automatic execution. These are connection options, not filters for the saved analysis. In particular, `-p` means a database port here, whereas pgBadger itself uses it for the log prefix.

Leave all four options out when generating files for review. Use `--help` for help; `-h` is a host argument. The behavior is defined in the [pinned helper's options and execution path](https://raw.githubusercontent.com/darold/pgbadger/0514893e97296695c77755fa36c59288c3afef3e/tools/pgbadger_tools).

## Prepare a version-specific local helper

In the native test, a pgBadger binary contained three retained samples at 400, 300 and 200 milliseconds. The unmodified helper exported only the 400-millisecond sample. Its loader used an undefined `$end_top`, and its `--top` option lacked the scalar reference needed to update `$top`.

The following repair is **local to this tutorial**, not an upstream release fix. It checks the exact downloaded bytes, corrects those two issues, and rejects invalid options or a nonpositive limit. It does not edit an installed helper.

Run this in a new, empty directory with curl, Python 3 and Perl available:

```bash
set -euo pipefail
umask 077
curl --fail --location --output pgbadger_tools \
  https://raw.githubusercontent.com/darold/pgbadger/0514893e97296695c77755fa36c59288c3afef3e/tools/pgbadger_tools
python3 - <<'PY'
import hashlib
from pathlib import Path

raw = Path('pgbadger_tools').read_bytes()
expected = 'fde04aa117330d35abe8dfaab7d069f41223500214417f9a3126260d7c71d46f'
if hashlib.sha256(raw).hexdigest() != expected:
    raise SystemExit('Unexpected helper version; review instead of applying this repair')
text = raw.decode('utf-8')
old = "'top=i'            => $top,"
new = "'top=i'            => \\$top,"
anchor = ');\n\n# Show help an exit'
if text.count(old) != 1 or text.count(anchor) != 1:
    raise SystemExit('Expected source locations were not found exactly once')
text = text.replace(old, new, 1)
text = text.replace(
    anchor,
    ');\ndie "Invalid --top or command options\\n" if !$result || $top < 1;\n'
    'my $end_top = $top - 1;\n\n# Show help an exit',
    1,
)
Path('pgbadger_tools.local').write_text(text, encoding='utf-8')
PY
perl -c ./pgbadger_tools.local
```

Keep the original file and the hash with your diagnostic evidence. A different release needs its own compatibility check; do not apply this replacement blindly to updated source. The local repair is scoped to the slowest-sample workflow tested below, not a validation of every tool mode.

## Retain the queries before exporting them

Use an ordinary, non-exploded pgBadger binary. The helper expects that combined layout; do not add `--explode` to this example. The producer's `--top` limit controls how many slow execution samples can be retained. A later export cannot recover samples already discarded from the binary. [pgBadger 13.3 binary and command options](https://raw.githubusercontent.com/darold/pgbadger/v13.3/README)

With pgBadger 13.3 installed, create five synthetic log records and retain all five:

```bash
pgbadger --version
python3 - <<'PY'
with open('probe.log', 'w') as log:
    for number, duration in enumerate((100, 300, 200, 50, 400), 1):
        log.write(
            f'2026-11-29 09:00:0{number}.000 UTC [4242]: '
            'user=app,db=shop,app=probe,client=127.0.0.1 '
            f'LOG:  duration: {duration}.000 ms  statement: '
            f'SELECT {number} AS probe_{number};\n'
        )
PY
pgbadger -f stderr \
  -p '%m [%p]: user=%u,db=%d,app=%a,client=%h ' \
  --pid-file probe.pid --dbname shop --top 5 \
  -o slow.bin probe.log
```

For actual analysis, replace the file and prefix with a protected, complete log copy. Here `--dbname shop` belongs to **pgBadger**, so it filters parsing without connecting to a database. Avoid anonymized or truncated samples when you need the original executable SQL.

## Generate a combined script and individual files

Keep using the same shell and directory:

```bash
tools_script="$PWD/pgbadger_tools.local"
binary_file="$PWD/slow.bin"
perl "$tools_script" --explain-slowest --top 3 "$binary_file" > slowest.sql

mkdir per-query
(
  cd per-query
  perl "$tools_script" --explain-slowest --top 3 \
    --file-per-query "$binary_file"
)
```

The repaired helper selects retained execution samples by descending duration. These are individual logged executions, not necessarily three different normalized query groups. The fixture produces:

| File | Logged duration | SQL sample |
|---|---:|---|
| `qry000.sql` | 400 ms | `SELECT 5 AS probe_5;` |
| `qry001.sql` | 300 ms | `SELECT 2 AS probe_2;` |
| `qry002.sql` | 200 ms | `SELECT 3 AS probe_3;` |

Each file contains comments, then `EXPLAIN` and the retained statement. `slowest.sql` contains the same three statements in that order. The helper writes numbered files into its current directory and can overwrite matching names; a fresh directory also prevents leftover files from inflating your count.

The tested helper left the generated log-filename and overall time-range comments blank with this binary format. Its duration, database and user comments, and the SQL text, were present. Keep the input filename, time window, invocation and binary hash separately instead of treating that generated header as complete provenance.

## Interpret the duration filter correctly

`--max-duration` is an upper bound on the **historically logged duration**, in milliseconds:

```bash
perl "$tools_script" --explain-slowest --top 3 \
  --max-duration 300 "$binary_file" > at-most-300ms.sql
```

This exports the 300- and 200-millisecond samples and excludes the 400-millisecond sample. It does not select queries slower than 300 milliseconds, impose a database execution timeout, or refill the selection from samples outside the chosen top three.

Before executing a generated script, inspect statement terminators, literal values, parameters and the required database, role, `search_path` and temporary objects. The helper wraps saved SQL; it does not recreate the original session. Leave `--format-query` off when preserving the original text: this helper uses simple text substitutions rather than a SQL-aware formatter.

The separate `--analyze` option generates `BEGIN`, `EXPLAIN (ANALYZE, VERBOSE, BUFFERS)` and `ROLLBACK`. `EXPLAIN ANALYZE` executes the statement, and rollback does not make arbitrary logged SQL safe to replay. Review and execute only the statements appropriate for your test environment. Plain `EXPLAIN` describes the plan under current schema, statistics and settings, which may differ from the incident. [PostgreSQL EXPLAIN behavior](https://www.postgresql.org/docs/19/sql-explain.html)

Validation used pgBadger 13.3, the exact helper source above, its separately repaired copy and Perl 5.34.1. The checks compared binary contents with generated SQL, verified the repaired top-three and top-one limits, checked the duration boundary and numbered files, and confirmed that generation did not invoke `psql`. They did not execute the generated SQL on a live database or validate the helper's other export modes.
