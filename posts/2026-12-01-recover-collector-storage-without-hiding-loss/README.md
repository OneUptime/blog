# Recover Collector Queues After Power Loss Without Hiding Data Loss

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, Collector, Persistent Queue, Reliability

Description: Preserve Collector storage after a power failure, replay isolated working copies, understand recreate and fsync limits, and verify which queued records were recovered.

A Collector that starts successfully after a power failure has not necessarily recovered its queued telemetry. It might have opened the original database, recreated an empty one, or encountered queue metadata that it could not interpret.

Recovery needs two outcomes: preserve the best available evidence, and establish which records reached a destination. Some damaged or never-persisted records may be unrecoverable. Making that uncertainty visible is part of the procedure.

This guide uses **Collector Contrib 0.166.0** as its implementation reference. Retain the incident's exact binary and configuration too; test version changes on separate copies rather than assuming every queue format is interchangeable.

## Know what the upstream fix actually fixes

[Issue 49735](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/49735) reported a startup-compaction panic after unexpected node power loss on 0.154.0. The merged [fix in PR 49739](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/49739) added panic/error handling; the [0.160.0 changelog](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/CHANGELOG.md) records it.

That fix is present in the pinned release. It improves failure handling around compaction, including the configured recreation path. It does not reconstruct missing telemetry or prove that a damaged database's contents are intact.

## Preserve evidence before another startup attempt

Stop the affected queue owner and prevent its automatic restart while collecting evidence. Preserve the volume, effective configuration, exporter IDs, signal types, image version, current and previous logs, and storage errors. Keep other healthy ingestion paths available where your deployment supports them.

Take a consistent snapshot or copy with the writer stopped. Retain existing `.backup` files and compaction leftovers for investigation. Mount the evidence copy read-only, and create a separate writable copy for each replay attempt.

**Starting the Collector is not a read-only inspection**, even with `recreate: false`. Storage initialization and queue recovery can write state. [Storage initialization](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/storage/filestorage/client.go).

```mermaid
flowchart LR
    S[Stopped incident storage] --> E[Preserved evidence copy]
    E --> W[Separate writable working copy]
    W --> C[Isolated Collector replay]
    C --> D[Capture destination]
    D --> V[Compare expected and observed record identities]
    E --> A[Available for another independent recovery attempt]
```

The following helper copies an already-consistent evidence directory into a new working directory and checks file contents. It resolves the root paths and refuses symlinks encountered within the source tree, an empty source, and a destination inside the source. `copytree` refuses an existing destination. This content check does not replace preserving volume metadata and permissions separately.

```python
import hashlib
import shutil
import sys
from pathlib import Path

source, working = (Path(p).resolve() for p in sys.argv[1:3])
if working == source or source in working.parents:
    raise SystemExit("Working copy must be outside the evidence directory")

def hashes(directory):
    result = {}
    for path in sorted(directory.rglob("*")):
        if path.is_symlink():
            raise ValueError(f"Inspect symlink before copying: {path}")
        if path.is_file():
            digest = hashlib.sha256()
            with path.open("rb") as handle:
                for block in iter(lambda: handle.read(1024 * 1024), b""):
                    digest.update(block)
            result[str(path.relative_to(directory))] = digest.hexdigest()
    return result

before = hashes(source)
if not before:
    raise SystemExit("Evidence directory contains no regular files")
shutil.copytree(source, working)
assert hashes(working) == before
assert hashes(source) == before
print(f"Verified {len(before)} copied files; evidence contents unchanged")
```

Save it as `copy-evidence.py`. Both locations below are examples; the destination must not exist:

```bash
python3 copy-evidence.py /mnt/recovery-evidence /mnt/recovery-work-01
```

## Understand what recreation preserves

When certain bbolt panics trigger `recreate: true`, file storage renames the problematic database to a timestamped `.backup` path and initializes a fresh database. It does not automatically extract the old records into that new database, and it does not handle every possible corruption failure. [Recreation implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/storage/filestorage/extension.go).

```mermaid
flowchart TD
    P[Covered database panic with recreation enabled] --> B[Rename database to a backup file]
    B --> N[Create fresh database]
    N --> H[Collector may start successfully]
    B --> I[Old contents still require investigation]
    H --> U[Original backlog recovery remains unproven]
```

Keeping the backup is valuable. Treat a successful restart from fresh state as restored service availability, while tracking the original backlog as unresolved. Preserve any such backup before later cleanup or another experiment.

## Replay only a working copy

For an initial diagnostic replay, disable automatic replacement and compaction in the separate recovery configuration:

```yaml
extensions:
  file_storage:
    directory: ${env:QUEUE_RECOVERY_WORK}
    create_directory: false
    recreate: false
    fsync: true
    compaction:
      on_start: false
      on_rebound: false
      cleanup_on_start: false
service:
  extensions: [file_storage]
  telemetry:
    logs:
      level: debug
      encoding: json
```

Merge this fragment with the incident configuration, retaining its actual extension IDs and other required entries. `create_directory: false` catches a missing directory; it does not prevent creating a new database inside an existing empty directory. Confirm the expected component database files are present.

Keep the exporter type, full component ID, and signal consistent with the stored queue. Changing these can select a different database. Point the existing exporter at an isolated compatible capture destination, prevent new input, and begin with one consumer. Review the retry policy and capture destination before starting: replay can resend records previously accepted before an acknowledgment was lost.

```bash
export QUEUE_RECOVERY_WORK=/mnt/recovery-work-01
otelcol-contrib --version
otelcol-contrib validate --config recovery.yaml
otelcol-contrib --config recovery.yaml > collector-replay.log 2>&1
```

Validation checks configuration, not database integrity. Watch startup and replay from another terminal:

```bash
rg 'Loaded queue metadata|Failed getting metadata|Failed to dispatch item|Failed unmarshalling item|Corrupted database file renamed|Exporting failed' \
  collector-replay.log
```

`recreate: false` is not a universal stop-on-error guarantee. In 0.166.0, a queue metadata load error can initialize new metadata, while a failed item dispatch can remove an unreadable entry. Those paths are another reason to operate on a copy and examine debug logs. [Persistent queue recovery](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queue/persistent_queue.go).

| Observation | What it establishes | Next action |
| --- | --- | --- |
| Database cannot open | Normal replay cannot proceed with this copy | Preserve the error and seek version-specific recovery guidance |
| Metadata reset after an error, or item decoding failure | Some queue state was not interpreted normally | Stop treating the run as complete recovery; retain logs and another untouched copy |
| Backend rejection or exhausted retries | Reading records did not ensure successful delivery | Correct the destination problem before another fresh-copy attempt |
| Queue empty and Collector healthy | No currently visible backlog remains | Verify actual destination records |

If normal replay fails, restoring a known-good storage snapshot or re-ingesting retained source data may be the available recovery path. A generic compaction or recreation switch cannot promise repair. Keep the preserved files available when escalating to the distribution maintainer or storage provider.

## Verify records, not just process health

Use stable record identities, source offsets, or a known canary inventory. Export destination results into a normalized JSON array such as `[{"id":"record-1"}]`, then compare them with an independently established list of expected IDs:

```python
import json
from collections import Counter
from pathlib import Path

expected = set(Path("expected-ids.txt").read_text().splitlines())
rows = json.loads(Path("destination-records.json").read_text())
counts = Counter(row["id"] for row in rows)
observed = set(counts)
print(json.dumps({
    "missing": sorted(expected - observed),
    "unexpected": sorted(observed - expected),
    "duplicate_deliveries": sum(n - 1 for n in counts.values()),
}, indent=2))
```

Without an independent expected inventory, report the verified recovered subset and the unknown remainder. Queue counters alone cannot reconstruct records that never reached durable storage.

Our bounded control replayed an intact, stopped disposable queue containing 20 known records. All 20 unique IDs arrived; hashes confirmed the original and evidence copy stayed unchanged, while the working database changed during replay. This validates the copy-and-verification workflow. It does not simulate power loss or demonstrate repair of corrupted pages.

For future writes, `fsync: true` requests database synchronization at a performance cost. It cannot recover earlier missing writes, protect against loss of the storage device, or persist telemetry still buffered elsewhere in memory. Combine durable storage with tested recovery copies, upstream retention, and record-level verification. [File-storage durability settings](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/storage/filestorage/README.md).
