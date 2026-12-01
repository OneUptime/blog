# How to Keep Fluent Bit Tailing a File After an Oversized Log Line

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Fluent Bit, Logging, Troubleshooting

Description: Configure Fluent Bit Tail to skip oversized physical lines, preserve collection of later records, and verify the behavior with a controlled file fixture.

One oversized application log line can explain why a healthy Fluent Bit process stops collecting a particular file. The process can keep forwarding other inputs while the affected file disappears from Tail's monitored set.

The relevant setting is `skip_long_lines`. Enable it when your policy allows discarding a record that exceeds the per-file read buffer. Increasing a queue limit or restarting the process does not establish that policy.

## Confirm the failure is a physical line

Look in Fluent Bit's own logs for a message that says a file requires a larger buffer and is being skipped. The [Fluent Bit 5.1.4 Tail implementation](https://github.com/fluent/fluent-bit/blob/v5.1.4/plugins/in_tail/tail_file.c) produces that error when the buffer reaches its maximum and long-line skipping is disabled.

Preserve the affected file for investigation. Identify whether the large payload is one newline-delimited record, a stack trace spread across many lines, or a runtime-fragmented container message. Those cases use different buffering boundaries. This guide tests a single physical line without multiline processing.

For a quick size inspection of a saved sample, read it in binary mode so the measurement is in bytes:

```python
from pathlib import Path

with Path("sample.log").open("rb") as source:
    for number, line in enumerate(source, 1):
        if len(line) > 64 * 1024:
            print(number, len(line))
```

This includes the line ending and loads one line at a time. Run it on a bounded sample rather than an untrusted, potentially enormous live file. Avoid printing the payload when only its size is needed.

## Set the per-file policy explicitly

Tail starts with `buffer_chunk_size` and grows its read buffer up to `buffer_max_size`. These buffers belong to individual monitored files. With `skip_long_lines: true`, an oversized line is discarded and Tail continues with subsequent lines. The [Tail reference](https://docs.fluentbit.io/manual/data-pipeline/inputs/tail) documents these controls and the default stop-monitoring behavior.

A production input might use:

```yaml
pipeline:
  inputs:
    - name: tail
      tag: application.logs
      path: /var/log/application/current.log
      db: /var/lib/fluent-bit/application-tail.db
      buffer_chunk_size: 32k
      buffer_max_size: 256k
      skip_long_lines: true
      read_from_head: false
```

Merge this input into your existing YAML configuration and retain its real routing and parser settings. The database directory must exist and be writable. Fluent Bit uses decimal unit suffixes, so `256k` means 256,000 bytes (256 kB); see its [unit-size reference](https://docs.fluentbit.io/manual/administration/configuring-fluent-bit#unit-sizes). Choose that size only if it matches the accepted line-size policy for this application; it is an example, not a universal recommendation.

Skipping loses the oversized record. If that record must be retained, bound log size at the producer or increase the maximum after evaluating memory use and downstream limits. Newer releases also expose a separate `truncate_long_lines` option; do not combine policies casually or assume that a truncated JSON record remains parseable. The versioned [Tail configuration source](https://github.com/fluent/fluent-bit/blob/v5.1.4/plugins/in_tail/tail.c) is useful when checking the exact options in an installed release.

## Verify the records after the oversized line

Build a fresh test directory and a file containing three physical lines. The second line is deliberately much larger than the test buffer:

```bash
export TAIL_CASE_DIR="$(mktemp -d)"
python3 - <<'PY'
import os
from pathlib import Path

root = Path(os.environ["TAIL_CASE_DIR"])
with (root / "input.log").open("wb") as output:
    output.write(b"BEFORE_OVERSIZED\n")
    output.write(b"X" * (200 * 1024) + b"\n")
    output.write(b"AFTER_OVERSIZED\n")
print(root)
PY
```

Save the following as `fluent-bit.yaml` in your test working directory:

```yaml
service:
  flush: 1
  log_level: info

pipeline:
  inputs:
    - name: tail
      tag: oversized.check
      path: ${TAIL_CASE_DIR}/input.log
      db: ${TAIL_CASE_DIR}/tail.db
      read_from_head: true
      buffer_chunk_size: 32k
      buffer_max_size: 64k
      skip_long_lines: true
  outputs:
    - name: stdout
      match: oversized.check
      format: json_lines
```

Fluent Bit supports [environment-variable substitution](https://docs.fluentbit.io/manual/administration/configuring-fluent-bit/yaml/environment-variables-section) in YAML. Start the installed binary from the shell where you exported the variable:

```bash
fluent-bit -c fluent-bit.yaml
```

Expect the `BEFORE_OVERSIZED` and `AFTER_OVERSIZED` markers in the [standard output plugin's](https://docs.fluentbit.io/manual/data-pipeline/outputs/standard-output) JSON records, with no 200 KiB payload. Then append another short marker to that same test file and confirm it arrives too. That last observation checks that Tail remains active after the boundary condition.

For a comparison run with skipping disabled, use another freshly generated directory and database. Reusing saved offsets can bypass the problematic line and make a broken configuration appear fixed. Do not delete a production offset database to repeat this experiment.

## Keep memory limits and delivery checks separate

`mem_buf_limit` limits buffered input data and can pause an input under backpressure. It does not replace the per-file line-size controls. Filesystem buffering protects queued records through a different mechanism; see the [buffering documentation](https://docs.fluentbit.io/manual/administration/buffering-and-storage).

After rolling out the setting, monitor Fluent Bit's own warnings and verify fresh markers in the real destination. A successful local fixture confirms the intended Tail behavior for that binary and configuration. Destination delivery still depends on filtering, output retries, and backend acceptance. Track how often oversize records occur so continuing collection does not hide a growing loss of useful log data.
