# Validation Summary: Reserve Disk Space for Collector File Storage Compaction

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- OpenTelemetry Collector Contrib 0.166.0 (`file_storage` extension)
- OpenTelemetry Collector 0.166.0 (`exporterhelper` persistent `sending_queue`)
- etcd `bbolt` v1.5.0
- Linux filesystem inspection utilities (`findmnt`, `df`, `du`)
- Python 3 (`os.replace`, `tempfile`, `pathlib`)

## Sources Consulted
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/storage/filestorage/go.mod - Verified `extension/storage/filestorage` at `v0.166.0` depends on `go.etcd.io/bbolt v1.5.0`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/storage/filestorage/config.go - Verified all `file_storage` YAML configuration fields (`directory`, `create_directory`, `fsync`, `max_size`, and `compaction.*` keys) and validation rules.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/storage/filestorage/factory.go - Verified default values (`max_transaction_size: 65536`, `rebound_needed_threshold_mib: 100`, `rebound_trigger_threshold_mib: 10`, `check_interval: 5s`, `directory_permissions: "0750"`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/storage/filestorage/extension.go - Verified `on_start` compaction timing (runs in `GetClient` after opening the source DB), `create_directory` behavior for both data and compaction directories, and `cleanup_on_start` removing `tempdb*` entries in `compaction.directory`.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/storage/filestorage/client.go - Verified `Compact` temporary file lifecycle, `compactionMutex` write-locking during compaction (blocking concurrent reads/writes), `shouldCompact`/`getDbSize` rebound threshold comparisons, and `moveFileWithFallback` `EXDEV` non-atomic fallback (`os.ReadFile`, `os.Truncate`, `os.WriteFile`, `os.Remove`).
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/storage/filestorage/README.md - Verified official `file_storage` configuration documentation, `max_size` per-file semantics, and compaction descriptions.
- https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/README.md - Verified persistent queue exporter configuration uses `sending_queue.storage` (not a top-level exporter `storage` key).
- https://github.com/etcd-io/bbolt/blob/v1.5.0/compact.go - Verified `bbolt.Compact` copies retained entries into a destination DB while the source remains open, batches commits by `len(k) + len(v)` against `txMaxSize` (allowing single oversized entries to exceed the threshold), and treats `0` as unlimited.
- https://github.com/etcd-io/bbolt/blob/v1.5.0/tx.go and https://github.com/etcd-io/bbolt/blob/v1.5.0/db.go - Verified `tx.Size()` and `Stats.FreeAlloc` measure bbolt page allocations rather than process RSS or exporter queue units.
- https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/26256 - Verified historical Collector `0.74.0` full-volume report and maintainer explanation of why draining contents is needed before compaction can shrink a database file.
- https://docs.python.org/3/library/os.html#os.replace - Verified `os.replace` anchor and documented cross-filesystem failure behavior.
- util-linux `findmnt(8)` and GNU coreutils `df`/`du` documentation - Verified `findmnt -T`, `df -B1`, `du -B1`, and `du -B1 --apparent-size` flags.

## Issues Found
- **Ambiguous exporter storage key placement (line 129)**: The text stated "the exporter must reference `storage: file_storage`" without specifying the parent block. In OpenTelemetry Collector `exporterhelper` (`v0.166.0`), persistent queue storage is configured under `sending_queue` (`sending_queue.storage`), not as a top-level exporter field; placing `storage` directly under an exporter fails configuration decoding. Updated line 129 in `README.md` to "and the exporter must reference `storage: file_storage` under `sending_queue`."

## Review Notes
- Verified all 7 external URLs (6 content links plus author profile link) return HTTP 200 and resolve to the exact pinned versions and anchors cited.
- Verified YAML snippet parses cleanly and all keys match `filestorage` `Config` and `CompactionConfig` in `v0.166.0`.
- Executed the `check-rename.py` script locally with Python 3 against isolated temporary directories under `/tmp`; it completed with exit code 0 and cleaned up its disposable probe directories.
- Verified formatting compliance: no em dashes, all fenced code blocks have language tags and are properly closed, heading hierarchy (`H1` -> `H2`) is valid, no `<S>`/`<B>`/`<I>`/`<U>` generics in code, and both Mermaid flowcharts use valid syntax.
