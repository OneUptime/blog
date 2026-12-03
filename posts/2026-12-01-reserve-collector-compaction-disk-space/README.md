# Reserve Disk Space for Collector File Storage Compaction

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, Collector, Persistent Queue, Storage

Description: Budget temporary space for Collector database compaction, verify filesystem placement, and distinguish disk requirements from transaction and memory limits.

Compaction can reclaim unused database space, but it needs working space before it releases the old file. Waiting until a queue volume is completely full can leave too little room to perform that work.

This guide targets **OpenTelemetry Collector Contrib 0.166.0** and its bbolt-backed `file_storage` extension. The goal is to reserve space for the actual copy-and-replace operation, including the effects of filesystem placement and overlapping compactions.

## Separate the four sizes

| Quantity | What it measures | Why it matters |
| --- | --- | --- |
| Source database footprint | Existing file allocation, including reusable free pages | Draining a queue does not automatically shrink this file |
| Live stored contents | Entries still retained, plus database structures | Determines what compaction must preserve |
| Temporary database footprint | New compacted file built during the operation | Requires additional disk space while the source exists |
| `max_transaction_size` | Compaction transaction batching threshold | Controls commit frequency, not total output-file size |

A file's apparent length and allocated filesystem blocks can differ. Sparse files, snapshots, filesystem overhead, and quotas further complicate capacity accounting. Compare file measurements with the space actually available on the mounted volume.

bbolt compaction copies retained entries into a destination database. The old file remains while the new one is constructed. [bbolt compaction implementation](https://github.com/etcd-io/bbolt/blob/v1.5.0/compact.go).

```mermaid
flowchart LR
    S[Source database with live and reusable pages] --> C[Copy retained entries]
    C --> T[Temporary compacted database]
    S --> O[Both files occupy disk space]
    T --> O
    O --> R[Replace source and reopen database]
```

The historical [issue 26256](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/26256) concerned full volumes on Collector 0.74.0. Its discussion explains why a large file may not shrink while substantial contents remain. Treat it as historical context; use the pinned implementation for current configuration and replacement behavior.

## Budget additional free space

For source and temporary files on one filesystem, start with:

```text
free space required before compaction
  >= peak temporary allocation from overlapping compactions
     + other growth during the maintenance window
     + operating reserve
```

The source already occupies space, so do not subtract it from available space a second time. When sizing a new volume, include all existing occupancy as well.

Here is an illustrative budget using GiB consistently:

| Budget item | Size |
| --- | ---: |
| Existing queue database | 8 GiB |
| Other existing files | 2 GiB |
| Estimated temporary compacted database | 3 GiB |
| Allowance for other writers and growth | 1 GiB |
| Operating reserve | 2 GiB |
| Planned filesystem capacity | 16 GiB |

This example needs at least 6 GiB available before compaction. The 3 GiB temporary estimate must come from representative measurements, with allowance for variation. It is not inferred directly from the OTLP queue's item or byte count.

Allow for multiple component databases compacting at once and for stale temporary files or snapshots already consuming capacity. A fixed “twice the database size” rule is not an exact bound: the live contents, database layout, concurrent work, and reserve all matter. Alert when available space approaches the measured working-space requirement, not only at a generic utilization percentage.

## Verify the filesystem, not just the directory name

Prefer source and scratch directories under one verified mounted volume. A common path prefix does not establish this: a subdirectory can be a separate mount.

In a Linux diagnostic environment with the same volume mounts, inspect both paths:

```bash
queue_dir=/var/lib/otelcol/state
compact_dir=/var/lib/otelcol/compact

findmnt -T "$queue_dir"
findmnt -T "$compact_dir"
df -B1 "$queue_dir" "$compact_dir"
du -B1 "$queue_dir" "$compact_dir"
du -B1 --apparent-size "$queue_dir" "$compact_dir"
```

Also check the applicable volume and filesystem quotas. Two paths reporting the same device ID are useful evidence, but are not proof that replacement works across every mount layout.

This optional probe tests only two newly created disposable files. Save it as `check-rename.py` and run it as the Collector's storage-owning user in the same mount environment:

```python
import os
import sys
import tempfile
from pathlib import Path

queue_dir, compact_dir = map(Path, sys.argv[1:3])
print("device IDs:", queue_dir.stat().st_dev, compact_dir.stat().st_dev)

with tempfile.TemporaryDirectory(prefix=".rename-check-", dir=compact_dir) as src:
    with tempfile.TemporaryDirectory(prefix=".rename-check-", dir=queue_dir) as dst:
        source = Path(src) / "probe"
        target = Path(dst) / "probe"
        source.write_bytes(b"compaction placement check")
        target.write_bytes(b"disposable destination")
        os.replace(source, target)
        assert target.read_bytes() == b"compaction placement check"
        print("Direct replacement succeeded for these paths.")
```

```bash
python3 check-rename.py "$queue_dir" "$compact_dir"
```

The [Python replacement operation](https://docs.python.org/3/library/os.html#os.replace) can fail across filesystems. A failure warrants investigating the mount layout; this probe neither opens nor replaces a real queue file.

In Collector 0.166.0, an `EXDEV` rename failure invokes a fallback: read the entire compacted file into memory, truncate the destination, write the contents, then remove the temporary source. This is a **non-atomic replacement**, and its memory requirement follows the compacted file's apparent length, plus overhead. [Pinned replacement implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/storage/filestorage/client.go).

```mermaid
flowchart TD
    T[Compacted temporary file] --> R{Direct rename succeeds?}
    R -->|Yes| N[Reopen replacement database]
    R -->|EXDEV| M[Read entire compacted file into memory]
    M --> D[Truncate and copy destination]
    D --> X[Remove temporary file]
    X --> N
    R -->|Other error| E[Report replacement failure]
```

Moving scratch space to another disk therefore changes both failure behavior and RAM requirements. Budget each filesystem independently if you use that layout; extra scratch capacity does not establish sufficient destination space or memory.

## Choose compaction timing deliberately

Merge this illustrative storage configuration into an existing pipeline. Both paths must be on the verified volume, and the exporter must reference `storage: file_storage` under `sending_queue`. Preserve any other service extensions:

```yaml
extensions:
  file_storage:
    directory: /var/lib/otelcol/state
    create_directory: true
    fsync: true
    compaction:
      directory: /var/lib/otelcol/compact
      on_start: false
      on_rebound: true
      rebound_needed_threshold_mib: 2048
      rebound_trigger_threshold_mib: 256
      check_interval: 5s
      max_transaction_size: 65536
      cleanup_on_start: false
service:
  extensions: [file_storage]
```

`on_start` attempts compaction during storage-client startup, after opening the source. Rebound compaction checks in the background for total database space at least as large as the needed threshold and estimated used space at or below the trigger. Those measurements concern bbolt page space, not process RSS or exporter queue units. The operation locks that storage client while compacting, so “online” does not mean its reads and writes continue without waiting. [Startup behavior](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/storage/filestorage/extension.go), [rebound checks and locking](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/storage/filestorage/client.go).

The transaction setting batches key/value copying into commits. It is not a strict process-memory cap, and an individual entry can exceed the threshold. Lowering it does not cap the complete temporary database or the cross-filesystem fallback allocation. Zero disables transaction-size limits. [Transaction handling](https://github.com/etcd-io/bbolt/blob/v1.5.0/compact.go).

Likewise, `max_size` limits each database's growth; it does not reserve filesystem space for all databases and their temporary copies. `cleanup_on_start`, if enabled, removes `tempdb*` entries in the configured scratch directory. Use scratch ownership that excludes other active Collector processes, and establish file ownership before cleanup. [File-storage settings](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/storage/filestorage/README.md).

## Check the budget with disposable data

In a small local 0.166.0 test, a grow-and-drain workload left an 8 MiB database containing ten retained records. Startup compaction with transaction thresholds of 65,536 and 1,024, and a separate rebound test, each produced a 512 KiB database. Sampling observed the old 8 MiB file and new 512 KiB file together: 8.5 MiB of combined allocation. All ten retained record IDs delivered afterward.

This confirms overlap and preservation for that fixture, not a universal peak-space ratio. Measure representative stopped copies or disposable workloads on your intended filesystem, retain headroom above sampled peaks, and verify delivery after compaction. Run copied queues in an isolated Collector pointed at a test destination so the drill does not resend telemetry to production. Do not delete active database or temporary files to create working space; provision the space before the operation needs it.
