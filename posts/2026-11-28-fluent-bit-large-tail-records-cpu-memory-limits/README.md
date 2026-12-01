# How to Diagnose Fluent Bit CPU Spikes from Very Large Tail Records Under Tight Memory Limits

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Fluent Bit, Performance, Troubleshooting, Kubernetes

Description: Separate large-record processing, Tail backpressure, memory reclaim, and CPU throttling when Fluent Bit consumes CPU but stops making progress.

A Fluent Bit container near its CPU limit is not enough evidence to diagnose a Tail bug. A large line can increase processing work, a blocked output can accumulate data, and the operating system can reclaim memory while the collector struggles to advance.

Start with progress: are new input records being accepted, are queued records draining, and are recent markers reaching the destination? Preserve the input sample, image digest, effective configuration, and resource limits before restarting anything.

## Measure pressure and progress together

Enable the local monitoring endpoint on a test collector or use the endpoint already configured in production:

```yaml
service:
  http_server: true
  http_listen: 127.0.0.1
  http_port: 2020
```

Take repeated snapshots from the collector's network namespace:

```bash
curl -fsS http://127.0.0.1:2020/api/v1/metrics/prometheus
```

Compare changes in `fluentbit_input_records_total`, `fluentbit_input_bytes_total`, output processing counters, retries, and dropped records for the relevant instances. These counters are described in the [monitoring reference](https://docs.fluentbit.io/manual/administration/monitoring). Input bytes represent Fluent Bit's ingested record data, so they are not a raw file-byte offset. Verify destination arrival separately, especially with outputs that implement their own buffering.

For Linux cgroup v2, inspect the collector's actual cgroup. If its container exposes that cgroup at `/sys/fs/cgroup`, the following reads apply:

```bash
cat /sys/fs/cgroup/memory.current
cat /sys/fs/cgroup/memory.max
cat /sys/fs/cgroup/memory.events
cat /sys/fs/cgroup/cpu.stat
```

Otherwise resolve the correct cgroup path first; a host-level reading can include unrelated workloads. Compare counter deltas across the same interval. `memory.events` distinguishes high-limit reclaim, maximum-limit pressure, and OOM kills. `cpu.stat` exposes CPU usage and, when applicable, throttling counters. Those meanings come from the [kernel cgroup v2 documentation](https://www.kernel.org/doc/html/latest/admin-guide/cgroup-v2.html).

A rising throttle count supports a CPU-quota explanation. Rising memory-pressure counters support investigating reclaim or allocation pressure. Neither proves which Fluent Bit function is responsible.

## Account for memory outside the input queue

Tail allocates a read buffer for each open file, starting at `buffer_chunk_size` and growing toward `buffer_max_size`. For 100 files, a 32,000-byte initial buffer alone represents about 3.2 MB before chunks, parsers, output buffers, threads, and the rest of the process. This is sizing arithmetic, not an RSS prediction. The [Tail documentation](https://docs.fluentbit.io/manual/data-pipeline/inputs/tail) describes the per-file allocation model.

`mem_buf_limit` controls input buffering in memory-only mode. It can allow one write beyond the configured threshold before pausing; it is not a hard cap on process memory. It also does not control filesystem-backed input buffering. Check for pause/resume messages and consult the [backpressure reference](https://docs.fluentbit.io/manual/administration/backpressure) before lowering this value in response to an OOM.

Distinguish a large physical line from a large message assembled by multiline processing. A physical-line limit does not bound every multiline accumulator, and filesystem storage does not eliminate parsing or per-file memory.

## Reproduce with one variable changing

Use an isolated directory and generate equal-size files with different line lengths:

```python
from pathlib import Path

root = Path("tail-cpu-fixtures")
root.mkdir(exist_ok=False)
for name, line_bytes in [("small.log", 1000), ("large.log", 200000)]:
    with (root / name).open("wb") as output:
        line = b"x" * (line_bytes - 1) + b"\n"
        for _ in range(4000000 // line_bytes):
            output.write(line)
```

Both files contain 4,000,000 bytes, including line endings. One has 4,000 records; the other has 20. This controls total bytes while changing record shape. It does not isolate every cost, since record count changes too.

Start with a minimal test pipeline using an absolute path to one fixture:

```yaml
service:
  flush: 1
  log_level: info
  http_server: true
  http_listen: 127.0.0.1
  http_port: 2020

pipeline:
  inputs:
    - name: tail
      tag: cpu.check
      path: /absolute/path/tail-cpu-fixtures/large.log
      read_from_head: true
      buffer_chunk_size: 32000
      buffer_max_size: 256000
      skip_long_lines: true
      mem_buf_limit: 4000000
  outputs:
    - name: 'null'
      match: cpu.check
```

The [Null output](https://docs.fluentbit.io/manual/data-pipeline/outputs/null) discards records, removing the remote backend from this experiment. It is not a production replacement. Integer byte values avoid unit ambiguity; Fluent Bit's [unit suffixes](https://docs.fluentbit.io/manual/administration/configuring-fluent-bit#unit-sizes) are decimal.

Run each case in a fresh process. This fixture intentionally omits an offset database; production inputs should retain their normal persistent state. Compare elapsed ingestion time, input counts, CPU usage, and memory under identical limits. Repeat with more memory, then restore the original limit and add parsing, filters, and the real output one stage at a time. Test oversize skipping separately with a line larger than 256,000 bytes.

## Turn the result into a specific fix

If only the parsed pipeline spikes, investigate the parser or filter against the saved sample. If the minimal pipeline slows only under tight memory, measure the memory-pressure change before selecting a larger resource allowance. If only the remote-output case stalls, inspect retries and queue growth.

The [AWS Fluent Bit debugging guide](https://github.com/aws/aws-for-fluent-bit/blob/mainline/troubleshooting/debugging.md) emphasizes collecting configuration and evidence around resource behavior. Historical [issue 9903](https://github.com/fluent/fluent-bit/issues/9903) reports a large-line stall, but it does not establish that your current image has the same defect.

For a persistent reproducible stall, compare the installed release with a supported newer build using the same fixture and limits. Submit the smallest failing configuration, redacted input, counter timeline, and version details upstream. Avoid treating deletion of Tail databases as a repair: it changes replay behavior and can destroy the evidence needed to explain the stall.
