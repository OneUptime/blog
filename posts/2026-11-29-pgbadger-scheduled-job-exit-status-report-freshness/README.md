# How to Check pgBadger Exit Status and Report Freshness in Scheduled Jobs

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: PostgreSQL, PgBadger, Monitoring, Logging, Troubleshooting

Description: Capture pgBadger's actual exit status, require a report from the current run, and monitor the age of the last successful generation without mistaking old HTML for success.

A scheduled pgBadger command can fail while yesterday's HTML remains readable. It can also exit successfully without refreshing every report you expected. Checking that a file exists answers neither question.

Use three checks: the analyzer's return code, the output produced by that invocation, and the time since the last accepted generation. Run the freshness check independently of the generation job so it can detect a scheduler that stopped running altogether.

## Define what the exit status proves

The **pgBadger 13.3** help documents these statuses:

| Status | Documented meaning |
|---|---|
| 0 | Success |
| 1 | Error |
| 2 | Interrupted, for example by Ctrl+C |
| 3 | PID file exists or cannot be created |
| 4 | No input log was supplied on the command line |

Capture the status of pgBadger itself before another command replaces it. Preserve stderr too. If a shell pipeline feeds the analyzer, its producer's failure needs separate handling; this example invokes pgBadger directly. The [pinned implementation](https://raw.githubusercontent.com/darold/pgbadger/0514893e97296695c77755fa36c59288c3afef3e/pgbadger) contains both the status definitions and an incremental path that reaches exit zero when there are no new entries.

A successful no-change incremental run may be legitimate. Decide whether that is healthy for the workload; do not touch old HTML merely to make its modification time look recent.

## Record success only after a new report exists

The following wrapper builds a standalone HTML report from one closed PostgreSQL stderr log. It requires Python 3 and an installed pgBadger 13.3 executable. Adjust the prefix to the actual input. Allow one writer per output directory through your scheduler's concurrency controls.

Save this as `report_job.py`:

```python
import json
import os
from pathlib import Path
import subprocess
import sys
import tempfile
import time
import uuid

if len(sys.argv) != 4:
    raise SystemExit('usage: report_job.py PGBADGER INPUT_LOG OUTPUT_DIR')

os.umask(0o077)
executable, input_log, directory = sys.argv[1:]
output = Path(directory).resolve()
output.mkdir(parents=True, exist_ok=True)
run_id = uuid.uuid4().hex
prefix = '%m [%p]: user=%u,db=%d,app=%a,client=%h '

with tempfile.TemporaryDirectory(prefix='.pending-', dir=output) as temporary:
    staging = Path(temporary)
    candidate = staging / 'report.html'
    command = [
        executable, '-f', 'stderr', '-p', prefix,
        '--pid-file', str(staging / 'pgbadger.pid'),
        '-o', str(candidate), str(Path(input_log).resolve()),
    ]
    with (output / 'job.log').open('a', encoding='utf-8') as log:
        print(f'run={run_id} started={time.time()}', file=log, flush=True)
        result = subprocess.run(command, stdout=log, stderr=subprocess.STDOUT)
        print(f'run={run_id} pgbadger_returncode={result.returncode}',
              file=log, flush=True)

    if result.returncode != 0:
        print(f'pgBadger failed: returncode={result.returncode}', file=sys.stderr)
        raise SystemExit(result.returncode if result.returncode > 0
                         else 128 - result.returncode)
    if not candidate.is_file() or candidate.stat().st_size == 0:
        raise SystemExit('pgBadger returned zero but produced no nonempty report')

    report = output / f'report-{run_id}.html'
    os.replace(candidate, report)
    stat = report.stat()
    success = {
        'completed_at': time.time(),
        'report': report.name,
        'size': stat.st_size,
        'mtime_ns': stat.st_mtime_ns,
    }
    pending_state = staging / 'last-success.json'
    pending_state.write_text(json.dumps(success) + '\n', encoding='utf-8')
    os.replace(pending_state, output / 'last-success.json')
    print(f'Generated {report}')
```

The temporary output path starts empty on every invocation, so yesterday's report cannot pass the new-output check. `subprocess.run` waits for the analyzer and exposes its return code without a shell pipeline. On POSIX, a negative return code indicates termination by a signal; the wrapper converts that to a nonzero shell status while keeping the original value in the log. [Python subprocess behavior](https://docs.python.org/3.11/library/subprocess.html)

Each accepted report gets its own filename. The success record points to that exact artifact, and changes only after generation and the nonempty-file check. A failed run preserves the previous success record. Failure while writing the record can leave an unreferenced report, but it does not advance the last recorded success.

The staging directory is inside the output directory, keeping the final replacements on the same filesystem. Each replacement is atomic when successful; the report and success record are not one filesystem transaction. Retain the report named by the success record when applying your normal retention policy to older files. [Temporary directories](https://docs.python.org/3.11/library/tempfile.html#tempfile.TemporaryDirectory), [file replacement](https://docs.python.org/3.11/library/os.html#os.replace)

## Monitor the last success independently

Save this as `check_report.py`. Its second argument is the maximum allowed generation age in seconds:

```python
import json
import math
from pathlib import Path
import sys
import time

if len(sys.argv) != 3:
    raise SystemExit('usage: check_report.py OUTPUT_DIR MAX_AGE_SECONDS')

try:
    output = Path(sys.argv[1])
    maximum_age = float(sys.argv[2])
    if not math.isfinite(maximum_age) or maximum_age <= 0:
        raise ValueError('maximum age must be a positive finite number')
    success = json.loads((output / 'last-success.json').read_text())
    completed = float(success['completed_at'])
    age = time.time() - completed
    if not math.isfinite(age) or age < 0 or age > maximum_age:
        raise ValueError(f'last successful generation age is {age:.0f} seconds')
    name = success['report']
    if Path(name).name != name:
        raise ValueError('unexpected report filename in success record')
    report = output / name
    stat = report.stat()
    if not report.is_file() or stat.st_size <= 0:
        raise ValueError('recorded report is missing or empty')
    if stat.st_size != success['size'] or stat.st_mtime_ns != success['mtime_ns']:
        raise ValueError('recorded report has changed since successful generation')
except (OSError, ValueError, KeyError, TypeError) as error:
    print(f'CRITICAL: {error}', file=sys.stderr)
    raise SystemExit(1)

print(f'OK: last successful generation {age:.0f}s ago; report={report}')
```

This checks both the recorded completion time and the named artifact. Missing or invalid state, an overdue success, a missing report, or changed file metadata returns nonzero. Touching an old file does not refresh the recorded generation time. Size and modification time are consistency checks, not a content checksum.

For a daily job, a 25-hour deadline is one possible policy: 24 hours between runs plus one hour of allowed delay. Choose the interval from your actual schedule and completion budget. Have monitoring run the checker separately, for example every five minutes, and route its nonzero result to an alert. A generator cannot report its own absence when it never starts.

## Rehearse the exact scheduled command

With both Python scripts in the current directory and pgBadger on `PATH`, this synthetic fixture exercises the successful path:

```bash
umask 077
cat > probe.log <<'LOG'
2026-11-28 12:00:00.000 UTC [4242]: user=app,db=shop,app=probe,client=127.0.0.1 LOG:  duration: 12.000 ms  statement: SELECT 42 AS freshness_probe;
LOG
python3 report_job.py "$(command -v pgbadger)" probe.log ./reports
python3 check_report.py ./reports 90000
```

Inspect `reports/job.log` and the HTML named by `reports/last-success.json`. The fixture should contain one logged query and `freshness_probe`. For scheduling, use absolute paths to Python, the scripts, the analyzer, the closed input and the output directory. Use the same account and environment as the job, and let the scheduler retain wrapper failures as well as the analyzer log.

The local checks used pgBadger 13.3, Perl 5.34.1 and Python 3.9.6. They covered the native successful run, analyzer failure, success without an output file, missing output, and an overdue recorded success. The no-output case used a controlled analyzer substitute. No live scheduler, alert delivery or web server was exercised.

Fresh generation is still different from fresh data. Reanalyzing last month's log today produces a new file. A nonempty report can also contain zero recognized queries. Define acceptance checks for the intended source interval, known events and expected workload separately, then place those checks before recording success if publication depends on them. For incremental archives, preserve their progress state and check the pages expected to change; do not recreate that state just to reuse this standalone wrapper.
