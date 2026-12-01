# How to Verify Exemplar Recovery After a Prometheus Restart with Memory Snapshots

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Exemplars, Monitoring, Troubleshooting, Observability

Description: Verify that shutdown snapshots restore the same Prometheus exemplars after a restart, without mistaking fresh scrapes or WAL fallback for successful snapshot recovery.

A dashboard showing exemplar dots after a restart proves little if the application is still producing them. A useful recovery test captures a known exemplar, prevents it from being scraped again, and checks its original series, labels, value, and timestamp after startup.

Prometheus stores exemplars in a bounded memory buffer and writes them to the WAL when exemplar storage is enabled. Shutdown snapshots shorten startup by restoring memory state before replaying the remaining WAL. These are separate features in the [official feature documentation](https://prometheus.io/docs/prometheus/latest/feature_flags/).

The historical omission reported in [issue #9228](https://github.com/prometheus/prometheus/issues/9228) was addressed by [PR #9255](https://github.com/prometheus/prometheus/pull/9255). In Prometheus 3.16.0, the [snapshot writer and reader](https://github.com/prometheus/prometheus/blob/v3.16.0/tsdb/head_wal.go) explicitly serialize and restore exemplars. Test your deployed build rather than assuming that old report describes current behavior.

## Prepare an isolated instance

Use an empty scratch directory, Bash, matching `prometheus` and `promtool` binaries, `curl`, `jq`, and ripgrep (`rg`). Provide a test application that exposes an OpenMetrics counter named `restart_probe_requests_total` with a known `trace_id` exemplar at `127.0.0.1:18080`. The target address and metric name below are fixture placeholders; substitute your own controlled exporter.

Save this as `prometheus.yml`:

```yaml
global:
  scrape_interval: 5s
  scrape_timeout: 5s
storage:
  exemplars:
    max_exemplars: 1000
scrape_configs:
  - job_name: restart-probe
    static_configs:
      - targets: ['127.0.0.1:18080']
```

Keep the [exemplar capacity](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#exemplars) positive and unchanged throughout the experiment. Use only the fixture target so unrelated traffic cannot evict your evidence.

Run these Bash commands from that scratch directory:

```bash
promtool check config prometheus.yml
PROM='http://127.0.0.1:19090'
start_prometheus() {
  prometheus --config.file=prometheus.yml \
    --storage.tsdb.path=./data \
    --web.listen-address=127.0.0.1:19090 \
    --enable-feature=exemplar-storage,memory-snapshot-on-shutdown \
    > "$1" 2>&1 &
  PROM_PID=$!
}
start_prometheus before.log
curl --fail --retry 20 --retry-connrefused --retry-delay 1 "$PROM/-/ready"
curl --fail --silent "$PROM/api/v1/status/buildinfo" > buildinfo.json
curl --fail --silent "$PROM/api/v1/status/flags" > flags.json
START=$(date +%s)
```

Record the version and effective flags with the results. The [readiness endpoint](https://prometheus.io/docs/prometheus/latest/management_api/) indicates when queries can run; an open TCP port does not establish that recovery has finished.

## Capture the baseline and stop its source

After setting `START`, generate the fixture observation and wait for a successful scrape. Set a fixed end time and query [the exemplar API](https://prometheus.io/docs/prometheus/latest/querying/api/#querying-exemplars):

```bash
END=$(( $(date +%s) + 1 ))
QUERY='restart_probe_requests_total{job="restart-probe"}'
read_exemplars() {
  curl --fail --silent --show-error --get "$PROM/api/v1/query_exemplars" \
    --data-urlencode "query=$QUERY" \
    --data-urlencode "start=$START" \
    --data-urlencode "end=$END"
}
read_exemplars > before.json
jq -e '.status == "success" and ([.data[].exemplars[]] | length > 0)' before.json
jq '.data' before.json
```

Verify that the returned labels contain your expected trace ID. If the response is empty, resolve ingestion before testing recovery. A successful ordinary metric query is insufficient.

Now stop the fixture exporter and keep it stopped through the comparison. Stopping incoming requests alone is insufficient: an exporter may continue exposing its previous exemplar. Keep `START`, `END`, and `QUERY` unchanged for the second query.

## Exercise a graceful shutdown

Terminate the process started above and wait for it to exit:

```bash
kill -TERM "$PROM_PID"
wait "$PROM_PID"
ls -d ./data/chunk_snapshot.*
rg -i 'chunk snapshot' before.log
```

Confirm that shutdown completed a snapshot, rather than leaving only a temporary directory. The [versioned implementation](https://github.com/prometheus/prometheus/blob/v3.16.0/tsdb/head_wal.go#L1479) names snapshots `chunk_snapshot.<segment>.<offset>` and logs completion. Allow enough termination time for the write to finish; a forced kill exercises different recovery behavior.

Restart using the same binary, flags, configuration, and entire data directory:

```bash
start_prometheus restart.log
curl --fail --retry 20 --retry-connrefused --retry-delay 1 "$PROM/-/ready"
read_exemplars > after.json
rg -i 'chunk snapshot|Failed to load' restart.log
curl --fail --silent "$PROM/metrics" |
  rg '^prometheus_tsdb_snapshot_replay_error_total '
```

Require the `chunk snapshot loaded` message and a snapshot replay error counter of `0`. The `Chunk snapshot loading time` message alone is insufficient: it can appear when no snapshot was found. A restored exemplar alone could also come from WAL replay. The [startup implementation](https://github.com/prometheus/prometheus/blob/v3.16.0/tsdb/head.go#L795) increments the snapshot replay error counter and resets partially restored state before falling back to the WAL when snapshot loading fails.

## Compare the original records

Normalize each response into sorted records, preserving the series identity and all exemplar fields:

```bash
for phase in before after; do
  jq -e '.status == "success"' "$phase.json" >/dev/null
  jq -cS '.data[] | .seriesLabels as $series | .exemplars[] |
    {series: $series, labels, value, timestamp}' "$phase.json" |
    sort > "$phase.records"
done
diff -u before.records after.records
```

An empty diff, a nonempty baseline, a stopped exporter, and successful snapshot loading together establish recovery for this fixture. Keep both JSON responses and logs with the binary version.

If the comparison fails, check these specific causes:

- **No snapshot loaded:** inspect shutdown completion, storage mounts, file permissions, and replay errors.
- **Exemplars disappeared:** confirm storage remains enabled with positive capacity. Snapshot replay skips exemplar records when storage is disabled.
- **Only older records disappeared:** check buffer eviction, changed capacity, and whether their series still existed in the head at shutdown. The writer skips exemplars whose series is absent.
- **The trace link fails:** query the tracing backend separately. Recovering an exemplar does not restore its referenced trace.

This test covers a graceful restart with a recent, retained exemplar. Run a separate WAL-only or crash-recovery experiment when that is the operational behavior you need to verify, and preserve the full data directory rather than treating a shutdown snapshot as a standalone backup.
