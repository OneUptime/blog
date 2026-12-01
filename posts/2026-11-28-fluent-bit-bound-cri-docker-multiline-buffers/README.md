# How to Bound CRI and Docker Multiline Buffers in Fluent Bit 5.1.4 and Later

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Fluent Bit, Kubernetes, Logging, Troubleshooting

Description: Bound Fluent Bit CRI and Docker message assembly with multiline_buffer_limit, verify truncation metadata, and size the collector for concurrent buffers.

A container runtime can split one application message into many small records. Every physical line may fit comfortably inside Tail's read buffer while the reassembled message grows much larger. This is why lowering `buffer_max_size` alone does not solve every multiline memory problem.

Fluent Bit 5.1.4 fixes enforcement of `multiline_buffer_limit` for the built-in CRI and Docker multiline parsers. It also fixes metadata preservation during truncation. The setting already existed; 5.1.4 extends correct enforcement beyond the regex-parser path. Both changes are identified in the [5.1.4 release notes](https://fluentbit.io/announcements/v5.1.4/) and [multiline documentation](https://docs.fluentbit.io/manual/data-pipeline/parsers/multiline-parsing).

## Put the limit in the service section

For a collector running 5.1.4 or later, configure a bound on assembled message content:

```yaml
service:
  flush: 1
  log_level: info
  multiline_buffer_limit: 1048576

pipeline:
  inputs:
    - name: tail
      tag: kube.*
      path: /var/log/containers/*.log
      db: /var/lib/fluent-bit/container-tail.db
      multiline.parser: docker, cri
      buffer_chunk_size: 32000
      buffer_max_size: 256000
      skip_long_lines: true
  outputs:
    - name: stdout
      match: kube.*
```

The output is for inspection; retain your normal output routing when adapting the input. Ensure the database directory exists and persists appropriately for your deployment.

`1048576` is exactly 1 MiB. This setting is unusual: its size parser interprets supported suffixes as binary units, while Tail's ordinary `buffer_max_size` uses decimal suffixes. Integer byte values avoid that ambiguity. The [versioned multiline initialization code](https://github.com/fluent/fluent-bit/blob/v5.1.4/src/multiline/flb_ml.c) explicitly uses the binary-size parser.

The limit belongs under `service`, not inside a `multiline_parsers` definition. A value of zero disables it. Choose the value from the largest useful application message and the collector's measured resource budget.

## Understand what is actually bounded

The implementation bounds the content buffer for each multiline stream group. On an append that would exceed the available space, it retains the portion that fits, marks the group as truncated, and flushes the partial event. The [group buffer implementation](https://github.com/fluent/fluent-bit/blob/v5.1.4/src/multiline/flb_ml_group.c) shows this boundary.

This is not a collector-wide RSS limit. Multiple files and streams can have active accumulators, alongside Tail read buffers, record metadata, chunks, filters, and output buffers. For example, 200 simultaneously full 1 MiB accumulators represent 200 MiB of content before those other costs. That arithmetic is a capacity scenario, not a predicted steady-state footprint.

`buffer_max_size` and `skip_long_lines` concern physical input lines. `multiline_buffer_limit` concerns concatenated content. Input queue limits and filesystem storage govern still other stages. Keep all three boundaries visible when sizing the container.

## Test runtime fragments that exceed the bound

Use a disposable directory and build both CRI and Docker fixtures:

```python
import json
from pathlib import Path

root = Path("multiline-limit-fixtures")
root.mkdir(exist_ok=False)
timestamp = "2026-11-28T12:00:00.000000000Z"
fragments = ["x" * 16000] * 10

with (root / "cri.log").open("w") as output:
    for fragment in fragments:
        output.write(f"{timestamp} stdout P {fragment}\n")
    output.write(f"{timestamp} stdout F END\n")
    output.write(f"{timestamp} stdout F AFTER_LIMIT\n")

with (root / "docker.log").open("w") as output:
    for fragment in fragments + ["END\n", "AFTER_LIMIT\n"]:
        output.write(json.dumps({
            "log": fragment, "stream": "stdout", "time": timestamp
        }) + "\n")
```

The CRI parser uses the `F` flag to finish a message; the Docker parser uses a newline at the end of the decoded `log` value. These behaviors are defined in the [CRI parser source](https://github.com/fluent/fluent-bit/blob/v5.1.4/src/multiline/flb_ml_parser_cri.c) and [Docker parser source](https://github.com/fluent/fluent-bit/blob/v5.1.4/src/multiline/flb_ml_parser_docker.c).

For the isolated test, lower the service limit to 65,536 bytes and select one fixture at a time:

```yaml
service:
  flush: 1
  log_level: info
  multiline_buffer_limit: 65536

pipeline:
  inputs:
    - name: tail
      tag: limit.check
      path: /absolute/path/multiline-limit-fixtures/cri.log
      read_from_head: true
      buffer_chunk_size: 32000
      buffer_max_size: 32000
      multiline.parser: cri
  outputs:
    - name: stdout
      match: limit.check
      format: msgpack
```

Use the real absolute fixture path. For Docker, change the path and parser together. Each physical fixture line stays below 32,000 bytes, while the assembled payload exceeds 65,536 bytes. That isolates the multiline boundary from Tail's line-size boundary. Use a fresh process for each case; the test intentionally has no offset database.

## Verify truncation and continued collection

Inspect the emitted event envelope for `multiline_truncated: true` in its metadata. It is not automatically a field in the application body. The [flush implementation](https://github.com/fluent/fluent-bit/blob/v5.1.4/src/multiline/flb_ml.c) appends the boolean to record metadata before encoding the event.

Also verify that `AFTER_LIMIT` arrives intact. Do not assume the rest of an oversized logical message becomes one intact replacement record: truncation flushes partial content, and subsequent fragments continue through parser processing. Repeat with a short message that fits below the bound and confirm it remains complete.

Finally, check the real output and destination. A format or transformation that drops event metadata can hide the truncation flag, even when the bound works. Track that signal where your pipeline preserves it, and treat repeated truncation as a prompt to fix oversized producer logs or revise the accepted message policy. A bounded accumulator helps control memory; it deliberately sacrifices message completeness at the configured boundary.
