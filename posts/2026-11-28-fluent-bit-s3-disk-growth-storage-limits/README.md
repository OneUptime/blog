# How to Diagnose Fluent Bit S3 Disk Growth When Generic Storage Limits Do Not Apply

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Fluent Bit, AWS S3, Logging, Troubleshooting

Description: Identify which Fluent Bit storage layer is growing, bound the S3 plugin spool with store_dir_limit_size, and test outage capacity and recovery.

An S3 output can keep consuming local disk even when you configured `storage.total_limit_size`. Fluent Bit has an engine storage layer, and the S3 output has a separate spool. A limit on one does not automatically cap the other, nor does either limit cap every file on the volume.

The useful first question is which directory is growing. Capture the effective configuration, the Fluent Bit version, and filesystem measurements before changing limits.

## Map the storage boundaries

Build a small inventory for the affected collector:

| Location or setting | What it represents |
| --- | --- |
| `service.storage.path` | Engine filesystem chunks shared across applicable inputs and output routes |
| S3 `store_dir` | Files owned by the S3 plugin's buffering and upload process |
| Tail `db` | File identity and read-offset state |
| Container log directory | Original source logs, governed by runtime and node retention |

The S3 flush callback normally accepts data into its own filesystem buffer and reports success to the engine before a completed object is necessarily available in S3. Its uploader runs separately. The [S3 output documentation](https://docs.fluentbit.io/manual/data-pipeline/outputs/s3) consequently directs operators to `store_dir_limit_size` for the S3 spool and explains why generic output counters are not delivery confirmation.

Engine filesystem storage can still exist for other routes or upstream buffering. Do not remove its controls merely because S3 has its own spool. The [buffering documentation](https://docs.fluentbit.io/manual/administration/buffering-and-storage) describes the engine's independent chunk lifecycle.

## Measure the actual mounted paths

From the collector's filesystem namespace, inspect the configured locations:

```bash
du -sk /var/lib/fluent-bit/chunks /var/lib/fluent-bit/s3
df -h /var/lib/fluent-bit/s3
df -i /var/lib/fluent-bit/s3
```

Use your real paths. The first command estimates allocated directory space; the others show filesystem capacity and inode availability. Repeat over time. A directory can appear modest while the shared filesystem is full because another process or directory occupies the same volume.

Check the pod's mounts as well:

```bash
kubectl -n logging get pod FLUENT_BIT_POD -o yaml
```

Confirm that `store_dir` points into the intended writable volume rather than the container's ephemeral writable layer. A Kubernetes `emptyDir` survives container crashes within a pod but is deleted when that pod is removed from its node. The [volume documentation](https://kubernetes.io/docs/concepts/storage/volumes/#emptydir) explains this lifecycle. Select storage durability to match the backlog you expect to preserve.

## Bound the S3 spool explicitly

Adapt this output fragment to an existing pipeline:

```yaml
pipeline:
  outputs:
    - name: s3
      match: application.*
      bucket: example-log-archive
      region: us-east-1
      store_dir: /var/lib/fluent-bit/s3
      store_dir_limit_size: 2000000000
      total_file_size: 100000000
      upload_chunk_size: 10485760
      upload_timeout: 1m
      s3_key_format: '/application/%Y/%m/%d/%H/%M/$UUID'
```

Use the real bucket, region, and tag match. The example permits roughly 2 GB of plugin-buffered data, targets 100 MB objects, and uses 10 MiB multipart parts. Integer byte values make these choices explicit. The [versioned S3 configuration implementation](https://github.com/fluent/fluent-bit/blob/v5.2.1/plugins/out_s3/s3.c) defines these options and their size checks.

`total_file_size` controls an object target; it is not a cap on total pending data. `upload_timeout` triggers upload work for older buffered data; it cannot guarantee delivery while S3 is unavailable. The plugin's [store implementation](https://github.com/fluent/fluent-bit/blob/v5.2.1/plugins/out_s3/s3_store.c) accounts for accepted buffered data against the spool limit.

Leave headroom beyond the spool limit for filesystem overhead, engine chunks, offset databases, and other users of the volume. Multiple S3 outputs also need explicit budgets and clear ownership of their spool directories. A plugin limit is not a filesystem quota.

## Size the outage window

Measure the rate at which data actually accumulates in `store_dir` during a controlled upload outage. Do not estimate it solely from compressed S3 object sizes.

For example, growth at 2,000,000 bytes per second for ten minutes requires:

```text
2,000,000 bytes/second × 600 seconds = 1,200,000,000 bytes
```

That excludes pre-existing backlog and operational headroom. Recovery also needs an upload rate greater than the continuing arrival rate; otherwise the spool never drains.

Test the boundary on an isolated collector and test bucket. Keep production credentials and network paths untouched. Observe disk growth, plugin errors, source retention, and eventual marker arrival after connectivity returns. Test a restart with the same spool volume to establish what your exact version restores.

## Diagnose the reason data is not draining

Inspect S3-specific errors for credentials, access policy, endpoint reachability, request rejection, or failed upload completion. The [AWS debugging guide](https://github.com/aws/aws-for-fluent-bit/blob/mainline/troubleshooting/debugging.md) is useful for collecting the version, configuration, and log evidence needed to distinguish expected retries from loss.

When the spool fills, behavior depends on the installed release and its throttling settings. With throttling disabled, current documentation describes a retry request; exhausted retries can discard data. A finite spool therefore needs an explicit loss and source-retention policy, not just an alert at 100 percent usage.

If measurements exceed the expected budget, identify the growing layer and compare against the installed version's implementation before declaring a limit broken. Avoid deleting live spool files to reclaim space: they may represent the only remaining copy of records already acknowledged by the S3 output. Restore upload progress or add measured capacity, then verify backlog drainage and actual objects in the bucket.
