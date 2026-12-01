# How to Resolve Perl 5.42 Precedence Errors When Running pgBadger

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: PostgreSQL, PgBadger, Perl, Troubleshooting

Description: Diagnose pgBadger startup failures after a Perl 5.42 upgrade, identify the fixed upstream releases, and verify the actual interpreter and reporting executable.

If pgBadger stops with `Possible precedence problem between ! and string eq` after a Perl upgrade, update pgBadger to a build containing its upstream precedence fixes. Then test that exact script with the interpreter used by the reporting job.

This is a startup compilation failure in affected pgBadger code. It can prevent even `--version` from running, before pgBadger reads a PostgreSQL log. The [upstream report](https://github.com/darold/pgbadger/issues/856) identifies the same diagnostic after an upgrade to Perl 5.42.

## Confirm which interpreter and script are running

Run these Bash commands in the reporting job's environment. They assume `pgbadger` resolves to the Perl script itself. If your command is a shell wrapper, inspect its target first.

```bash
pgbadger_bin="$(command -v pgbadger)"
perl_bin="$(command -v perl)"

printf 'pgBadger path: %s\nPerl path: %s\n' "$pgbadger_bin" "$perl_bin"
head -n 1 "$pgbadger_bin"
"$perl_bin" -e 'print "$^X $^V\n"'
"$perl_bin" -c "$pgbadger_bin"
```

For the upstream `#!/usr/bin/env perl` shebang, `PATH` selects Perl. If your installed script has a fixed interpreter path, or the job invokes an explicit Perl executable, set `perl_bin` to that path instead. A successful check in an interactive shell is insufficient when cron, a service or a container uses another installation.

Perl's [`-c` option](https://perldoc.perl.org/5.42.0/perlrun#-c) checks compilation. A fixed script should report `syntax OK` and exit successfully. On the unpatched pgBadger 13.1 source tested here, Perl 5.42.0 instead exited with status 2 and the precedence diagnostic. Preserve stderr as well as the exit status when diagnosing a scheduled job.

## Understand why this warning stops startup

Perl 5.42 introduced a warning for expressions where logical negation is combined ambiguously with comparison or matching operators. In an expression such as `!$next_token eq '('`, the negation applies to the token before the string comparison. It does not mean that the token differs from an opening parenthesis. The [Perl 5.42 release notes](https://perldoc.perl.org/5.42.0/perl5420delta#New-Warnings) explain the distinction and the use of explicit negated comparisons or parentheses.

Affected pgBadger code includes an embedded pgFormatter package that enables fatal warnings. That turns the new precedence warning into a compilation failure. Perl documents this behavior in its [fatal warnings reference](https://perldoc.perl.org/5.42.0/warnings#Fatal-Warnings); the declarations are also present in the [pgBadger 13.1 source](https://github.com/darold/pgbadger/blob/v13.1/pgbadger#L19964-L19968).

The [upstream correction](https://github.com/darold/pgbadger/commit/6c388d02d2ac48fbcef742e417dd490308250595) changes two affected comparisons to `$next_token ne '('`. It fixes the comparison's meaning while retaining warning checks.

Disabling SQL prettification does not bypass compilation of the embedded code. In the local test, the old script failed even when invoked with `--no-prettify --version`. Likewise, redirecting stderr would hide the useful diagnostic while leaving the job unsuccessful.

## Install a fixed pgBadger build

Use your normal package or container-image update process to install a maintained pgBadger build containing the fixes. The [13.2 release notes](https://github.com/darold/pgbadger/releases/tag/v13.2) explicitly list fixes for both the string-comparison diagnostic and related precedence reports. This guide uses upstream 13.3 as its fixed reporting executable.

A distribution may backport the correction without changing the upstream version number. Inspect its package revision or changelog and compile the actual installed script. Conversely, finding one corrected line is not proof that an arbitrary older copy has no other Perl 5.42 problems. If you maintain a backport, review the upstream changes in context and validate the complete candidate.

After updating, refresh Bash's command lookup and select the updated script. Keep `perl_bin` set to the interpreter verified above. If the job uses an explicit script path, retain that path instead of selecting it through `command -v`:

```bash
hash -r
pgbadger_bin="$(command -v pgbadger)"

head -n 1 "$pgbadger_bin"
"$perl_bin" -c "$pgbadger_bin"
"$perl_bin" "$pgbadger_bin" --version
```

Recheck the interpreter selection if the package's shebang or the job definition changed. Check the paths again when an older copy under `/usr/local/bin`, a wrapper or a cached container image keeps taking precedence over the updated executable.

Our native compilation checks produced this matrix:

| pgBadger source | Perl interpreter | Result |
|---|---|---|
| Unpatched upstream 13.1 | 5.34.1 | Compiles |
| Unpatched upstream 13.1 | 5.42.0 | Precedence diagnostic, exit 2 |
| Upstream 13.2 | 5.42.0 | Compiles |
| Upstream 13.3 | 5.42.0 | Compiles; `--version` succeeds |

The older interpreter is a comparison showing when the diagnostic appears. These results do not establish compatibility for every packaged build or future version.

## Generate a small report before resuming collection

Compilation is the first check. Exercise parsing and HTML generation too, using the corrected executable and a new working directory. Keep the `perl_bin` and `pgbadger_bin` variables from the successful check above:

```bash
set -euo pipefail
umask 077

cat > smoke.log <<'LOG'
2026-11-29 12:00:00.000 UTC [4242]: user=demo,db=shop,app=precedence_probe,client=127.0.0.1 LOG:  duration: 12.000 ms  statement: SELECT sum(amount) FROM orders WHERE id = 42;
LOG

"$perl_bin" "$pgbadger_bin" -f stderr \
  -p '%m [%p]: user=%u,db=%d,app=%a,client=%h ' \
  --pid-file "$PWD/smoke.pid" -o smoke.html smoke.log
test -s smoke.html
```

This is synthetic log data; it executes no SQL against a database. The generated report should show one query, one normalized group and 12 ms of total query duration. Inspect the original `sum(amount)` statement in the HTML as well as the counts, so the check covers the formatter that contained the affected code.

Once this succeeds, rehearse the real command on a bounded, protected log copy using its actual format and prefix. Use a separate output destination while investigating; keep scheduled collection checkpoints intact. Then run the updated job through its normal service or scheduler and confirm that it produces a fresh report.

The tests here used an isolated native Perl 5.42.0 build, the complete upstream pgBadger scripts listed above, and a pgBadger 13.3 HTML smoke report. They checked generated HTML content, not browser chart rendering. Package installation, container rebuilding and production scheduling remain deployment-specific steps; preserve the successful interpreter path, script version and diagnostic output with the rollout record.
