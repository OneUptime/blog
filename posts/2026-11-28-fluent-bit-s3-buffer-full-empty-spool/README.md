# How to Investigate Fluent Bit S3 Buffer Full Errors When the Spool Directory Is Empty

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Fluent Bit, AWS S3, Logging, Troubleshooting

Description: Investigate Fluent Bit S3 buffer-full errors by comparing the reported byte counters, incoming chunk size, mounted spool contents, and version-specific accounting behavior.

An S3 output reporting `Buffer is full` while its spool looks empty needs more investigation than a larger disk allocation. The error describes the plugin's capacity check. It can reflect a real incoming chunk that will not fit, inspection of the wrong directory, or inconsistent accounting in a particular build.

Preserve the complete error line, Fluent Bit version and image digest, effective S3 configuration, and recent retry or cleanup messages. Do this before a restart changes the counters.

## Read all three sizes in the error

The diagnostic includes `current_buffer_size`, `new_data`, and `store_dir_limit_size`. Interpret them together:

| Observation | Next check |
| --- | --- |
| Current size is plausible and near the limit | Look for pending files, stalled uploads, or restored backlog |
| Current size is zero but incoming data reaches the limit | The chunk itself cannot fit inside the configured budget |
| Current size is vastly larger than the filesystem | Investigate accounting and compare against the exact release source |

The [current S3 store implementation](https://github.com/fluent/fluent-bit/blob/v5.2.1/plugins/out_s3/s3_store.c) checks the prospective buffered size before accepting new data. At or above the configured limit, it rejects or defers the addition according to the active upload mode. An empty spool therefore does not guarantee that the next chunk is admissible.

Do not confuse this plugin limit with `storage.total_limit_size`. The S3 output owns a separate `store_dir` and uses `store_dir_limit_size`, as explained in its [official reference](https://docs.fluentbit.io/manual/data-pipeline/outputs/s3).

## Recognize an implausible unsigned counter

Upstream [issue 12149](https://github.com/fluent/fluent-bit/issues/12149) reports the symptom on versions 5.0.7 and 5.0.9, including this value:

```text
current_buffer_size=18446744073684963328
```

That is close to the maximum unsigned 64-bit integer. Examine the arithmetic without treating it as a definitive diagnosis:

```python
reported = 18446744073684963328
wrap_boundary = 1 << 64
print("distance below 2^64:", wrap_boundary - reported)
print("same bits as signed:", reported - wrap_boundary)
```

This prints 24,588,288 bytes below the wrap boundary and a signed interpretation of -24,588,288. A subtraction underflow is a plausible explanation for that shape of number; it is not a measurement of exabytes of real spool data.

The report alone does not prove the same defect exists in later versions. In v5.2.1, the [accounting code](https://github.com/fluent/fluent-bit/blob/v5.2.1/plugins/out_s3/s3_store.c) uses atomic updates, checks overflow, and clamps an underflowing subtraction to zero while logging an accounting mismatch. Compare your exact image with that implementation and test a supported newer build before attributing a current incident to the old report.

## Inspect the collector's filesystem view

Verify the configured `store_dir` inside the affected container. A similarly named host directory or a different replica's volume is not equivalent. In Kubernetes, save the pod specification to check the mount path and volume identity:

```bash
kubectl -n logging get pod FLUENT_BIT_POD -o yaml
```

Inspect recursively, including subdirectories used for upload state or quarantined data. This small script lists regular files and sums their logical lengths:

```python
from pathlib import Path

root = Path("/var/lib/fluent-bit/s3")
if not root.is_dir():
    raise SystemExit("Configured spool directory is not visible here")

total = 0
for path in root.rglob("*"):
    try:
        if path.is_file():
            size = path.stat().st_size
            total += size
            print(size, path.relative_to(root))
    except FileNotFoundError:
        print("changed during inspection:", path)
print("visible logical file bytes:", total)
```

A live spool can change during inspection, so take repeated observations and preserve errors. This sum is not expected to equal the plugin counter byte-for-byte: metadata, filesystem allocation, quarantine accounting, and concurrent uploads can differ. It is useful for detecting a gross contradiction.

Also check filesystem free space and inode capacity. Deleted files held open by a process can consume disk space without appearing in a directory listing; [Linux unlink documentation](https://man7.org/linux/man-pages/man2/unlink.2.html) defer reclamation until open references are closed. Use an available open-file inspection tool when filesystem usage and visible files disagree.

## Reproduce the cleanup path safely

On an isolated collector, reproduce the relevant lifecycle: ingest uniquely numbered records, cause a controlled upload failure, allow the configured retry policy to run, restore access, and observe buffer accounting as files are uploaded or retired. Record exactly which retry-exhaustion settings the installed version accepts and what they do. Do not copy an option from an issue report without checking that build's documentation.

Repeat with a restart against the same preserved test spool, then compare with the newer build. Include a second case where one chunk exceeds the spool budget, so ordinary capacity rejection is distinguishable from incorrect accounting.

Avoid deleting live spool files or Tail databases as a diagnostic shortcut. The former can contain acknowledged but undelivered records; the latter changes source replay. If production recovery requires a controlled restart, first preserve available state and the evidence timeline, then verify both backlog handling and new record arrival afterward.

A useful upstream report includes the exact build, minimal configuration, all three sizes from the error, filesystem measurements from the correct namespace, and the operation immediately preceding the mismatch. That evidence lets maintainers distinguish a real capacity limit from an accounting defect without assuming the spool's appearance tells the whole story.
