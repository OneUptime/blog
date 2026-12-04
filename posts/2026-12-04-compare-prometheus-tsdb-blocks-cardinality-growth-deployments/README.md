# Compare Prometheus TSDB Blocks to Find Cardinality Growth Across Deployments

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, TSDB, Cardinality, Observability, SRE

Description: Use promtool tsdb analyze, safe snapshots, and a zero-dependency Python diff script to compare Prometheus TSDB blocks and isolate cardinality spikes after deployments.

Prometheus alerts fire on `prometheus_tsdb_compactions_failed_total`, pod memory climbs until an OOMKill hits during background compaction, or logs start repeating `compaction failed` with errors like `exceeding max size of 64GiB` or `symbol table size exceeds 4294967295 bytes`. You open `/api/v1/status/tsdb` to see which metric blew up, and it is either unreachable because Prometheus is crash-looping, or worse, the Head block already rolled over or restarted and reports normal active series counts while the bloated blocks sit untouched on disk.

Every persisted Prometheus TSDB block is an immutable snapshot of the inverted index for a fixed time window. Comparing the last healthy 2-hour block from before a deployment against the first bloated 2-hour block from after the deployment pinpoints the exact metric name, unbounded label, value-length explosion, and pod churn that caused the regression - even hours after an OOM restart.

All CLI flags, internal calculations, API responses, and command outputs in this guide were verified against **Prometheus `v3.16.0`** (`quay.io/prometheus/prometheus:v3.16.0`) and its pinned upstream Go source.

## Why Live `/api/v1/status/tsdb` Misses Post-Deploy and Pre-OOM Spikes

In Prometheus `v3.16.0`, the HTTP endpoint `GET /api/v1/status/tsdb` ([`web/api/v1/api.go`](https://github.com/prometheus/prometheus/blob/v3.16.0/web/api/v1/api.go)) calls `api.db.Stats(labels.MetricName, limit)`, which delegates directly to `Head.Stats` and `MemPostings.Stats` in memory. It **only** inspects the active in-memory Head block. It knows nothing about persisted blocks on disk.

To verify that behavior on a real `v3.16.0` instance, if Prometheus starts up with five persisted blocks on disk (including a post-deployment block containing 2,110 series) and has not yet scraped the broken target into its fresh Head, `/api/v1/status/tsdb` returns zero series:

```json
{
    "status": "success",
    "data": {
        "headStats": {
            "numSeries": 0,
            "numLabelPairs": 0,
            "chunkCount": 0,
            "minTime": 1796378130001,
            "maxTime": 1796378130001
        },
        "seriesCountByMetricName": [],
        "labelValueCountByLabelName": [],
        "memoryInBytesByLabelName": [],
        "seriesCountByLabelValuePair": []
    }
}
```

That creates three blind spots during cardinality incidents:

1. **Post-OOM amnesia:** When compaction or memory pressure OOMKills Prometheus and the offending deployment gets rolled back, the restarted Head no longer reflects the spike that broke compaction.
2. **No historical diffing:** `/api/v1/status/tsdb` only shows a single point-in-time snapshot of the Head, so you cannot diff "before release v2.18.0" against "after release v2.18.0" unless you were already scraping and archiving status snapshots.
3. **No selector drill-down or chunk efficiency metrics:** `/api/v1/status/tsdb` cannot filter by `{job="checkout-api"}` and does not report chunk sample density or per-label churn scores.

### What Explodes Inside a Persisted TSDB `index` File

When a release accidentally attaches an unbounded label like `request_id`, `user_id`, or an unnormalized URL path to a metric, sample volume barely moves, but the TSDB `index` file swells out of proportion. In [`tsdb/index/index.go`](https://github.com/prometheus/prometheus/blob/v3.16.0/tsdb/index/index.go), the v2 index format enforces three hard structural limits that trigger `compaction failed` when high-cardinality blocks merge:

- `ErrSymbolTableTooLarge` (4 GiB): every unique string across all label names and values lives in the symbol table (`uint32` size limit, `4,294,967,295` bytes).
- `ErrPostingsOffsetTableTooLarge` (4 GiB): the offset table mapping every unique `label=value` pair to its postings list cannot exceed 4 bytes of length.
- `ErrIndexExceeds64GiB` (64 GiB): series entries are 16-byte aligned and referenced by 4-byte offsets (`16 * math.MaxUint32`), capping any single block's `index` file at 64 GiB.

```mermaid
flowchart TD
    A["Bad Deployment Adds Unbounded Label (request_id, raw route, user_id)"] --> B["New Series Created on Every Scrape (1 to 2 samples per series)"]
    B --> C["Symbol Table Grows Rapidly (4 GiB Hard Cap: ErrSymbolTableTooLarge)"]
    B --> D["Unique label=value Postings Explode (4 GiB Cap: ErrPostingsOffsetTableTooLarge)"]
    B --> E["Series Records and Tiny Float Chunks Multiply (64 GiB Index Cap: ErrIndexExceeds64GiB)"]
    C --> F["LeveledCompactor Merges Three 2h Blocks into 6h or 18h Block"]
    D --> F
    E --> F
    F --> G{"Memory or Index Format Limit Hit?"}
    G -->|"Yes"| H["compaction failed / OOMKill / prometheus_tsdb_compactions_failed_total Increases"]
    G -->|"No"| I["Bloated Persisted Block Written to Disk (Index Dominates Disk Size)"]
```

Even before hitting the 64 GiB index ceiling, merging three 2-hour blocks whose unique labels never repeat across windows multiplies RAM usage during compaction and frequently OOMKills Prometheus pods.

### Live `/api/v1/status/tsdb` vs `promtool tsdb analyze`

| Dimension | `GET /api/v1/status/tsdb` | `promtool tsdb analyze` |
| --- | --- | --- |
| Scope | Current in-memory Head block only | Any persisted TSDB block ULID on disk (defaults to latest block) |
| Survives OOM / pod restart / rollback | No (resets with Head / WAL truncation) | Yes (immutable persisted blocks stay until retention) |
| Deployment before-vs-after comparison | Not built in | Direct comparison across any two persisted blocks |
| Series filtering (`--match`) | Not supported | Supported (`--match='{job="checkout-api"}'`) |
| Churn score calculation | Not included | Exact per-label and per-label-pair churn scores |
| Chunk compaction efficiency | Not included | Supported via `--extended` (samples and bytes per chunk) |
| Impact on live Prometheus process | Holds `MemPostings` read lock (`limit` up to 10,000) | Zero query/memory impact when run against an offline snapshot |

## Step 1: Locate Comparable Blocks (and Avoid the Level 1 vs Level 2 Trap)

Prometheus persists the in-memory Head into a **Level 1** block every 2 hours by default (`DefaultBlockDuration = 2h` in [`tsdb/db.go`](https://github.com/prometheus/prometheus/blob/v3.16.0/tsdb/db.go)). As blocks age, `LeveledCompactor` merges adjacent blocks using `ExponentialBlockRanges(minBlockDuration, 10, 3)`:

- **Level 1:** 2 hours (flushed directly from Head)
- **Level 2:** 6 hours (3 Level 1 blocks merged)
- **Level 3:** 18 hours (3 Level 2 blocks merged)
- **Level 4+:** 54 hours and upward, capped at `MaxBlockDuration` (defaults to 10% of retention, up to 31 days)

This creates a subtle trap when investigating cardinality spikes: **never compare a Level 2 (6-hour) block against a Level 1 (2-hour) block.** Normal Kubernetes clusters churn pods continuously through HPA scaling, CronJobs, and routine node maintenance. Over a 6-hour window, a healthy cluster naturally accumulates roughly 3x as many short-lived pod series as it does in a 2-hour window. Comparing a 6-hour block against a 2-hour block produces false positives (or hides a real regression) purely from window-length mismatch.

```mermaid
flowchart LR
    subgraph L2 ["Level 2 Compacted Block (6h: 00:00 to 06:00 UTC)"]
        B0["01M90XJ8TRVHC4FZ75GEG77VAT - 329 series (Healthy: 3x routine batch pod churn)"]
    end
    subgraph L1A ["Level 1 Pre-Deploy Block A (2h: 06:00 to 08:00 UTC)"]
        BA["01M90XJ5D3TPJSYXS30FFTSZAN - 217 series (Healthy Baseline)"]
    end
    DEP["Deployment: checkout-api v2.18.0 at 08:15 UTC"]
    subgraph L1B ["Level 1 Post-Deploy Block B (2h: 08:00 to 10:00 UTC)"]
        BB["01M90XJ6EZA5KC3DNS4E8YZBQW - 2,110 series (Cardinality Explosion)"]
    end
    HEAD["In-Memory Head (10:00+ UTC, volatile)"]

    B0 --> BA
    BA --> DEP
    DEP --> BB
    BB --> HEAD
    BA -.->|"VALID: Apples-to-Apples (Level 1 2h vs Level 1 2h)"| BB
    B0 -.->|"AVOID: Skewed (Level 2 6h vs Level 1 2h)"| BA
```

### List Persisted Blocks and Verify `compaction.level`

Start by listing the blocks on disk with `promtool tsdb list -r` (`-r` / `--human-readable` prints UTC timestamps and base-2 byte sizes):

```bash
promtool tsdb list -r /prometheus/snapshots/20261204T161802Z-1cd2b34373ae2d14
```

Output from our Prometheus `v3.16.0` reproduction lab (simulating a three-service `prod-commerce` namespace before and after deploying `checkout-api v2.18.0` at `08:15 UTC`):

```text
BLOCK ULID                  MIN TIME                       MAX TIME                       DURATION      NUM SAMPLES  NUM CHUNKS   NUM SERIES   SIZE
01M90XJ8TRVHC4FZ75GEG77VAT  2026-12-04 00:00:00 +0000 UTC  2026-12-04 05:59:59 +0000 UTC  5h59m59.001s  12747        651          329          63KiB1021B
01M90XJ5D3TPJSYXS30FFTSZAN  2026-12-04 06:00:00 +0000 UTC  2026-12-04 07:59:59 +0000 UTC  1h59m59.001s  4249         217          217          29KiB118B
01M90XJ6EZA5KC3DNS4E8YZBQW  2026-12-04 08:00:00 +0000 UTC  2026-12-04 09:59:59 +0000 UTC  1h59m59.001s  5869         2110         2110         416KiB485B
```

Notice two critical details right away:

1. `promtool tsdb list` does **not** print `compaction.level` (verified in [`cmd/promtool/tsdb.go`](https://github.com/prometheus/prometheus/blob/v3.16.0/cmd/promtool/tsdb.go) lines 348-371). Always confirm `compaction.level`, `compaction.sources`, and `compaction.failed` from each block's `meta.json` - or from the live `GET /api/v1/status/tsdb/blocks` endpoint introduced in Prometheus 3.6:

```bash
# Quick check across all block meta.json files on disk
for meta in /prometheus/snapshots/20261204T161802Z-1cd2b34373ae2d14/*/meta.json; do
  jq -r '[.ulid, "L\(.compaction.level)", ((((.maxTime - .minTime)/36000 | round) / 100 | tostring) + "h"), .stats.numSeries, (.compaction.failed // false)] | @tsv' "$meta"
done
```

Or via HTTP against a running Prometheus server (read-only, no admin API needed):

```bash
curl -fsS http://localhost:9090/api/v1/status/tsdb/blocks \
  | jq -r '.data.blocks[] | [.ulid, "L\(.compaction.level)", ((((.maxTime - .minTime)/36000 | round) / 100 | tostring) + "h"), .stats.numSeries] | @tsv'
```

2. Look closely at `01M90XJ8TRVHC4FZ75GEG77VAT` vs `01M90XJ5D3TPJSYXS30FFTSZAN` in the table above. Both windows were 100% healthy with identical traffic and identical routine batch jobs, yet the 6-hour Level 2 block holds **329 series** (`+51.6%`) while the 2-hour Level 1 block holds **217 series**. Meanwhile, comparing the two Level 1 2-hour blocks (`01M90XJ5D3TPJSYXS30FFTSZAN` vs `01M90XJ6EZA5KC3DNS4E8YZBQW`) immediately exposes the real anomaly: samples grew only **+38.1%** (`4,249` to `5,869`), while series jumped **+872.4%** (`217` to `2,110`) and on-disk size grew **14.3x** (`29 KiB` to `416 KiB`).

### Block Comparability Matrix

| Block A (Baseline) | Block B (Target) | Valid Comparison? | Why |
| --- | --- | --- | --- |
| Level 1 (2h) | Level 1 (2h) | **Yes (Best)** | Identical 2h window; cleanest isolation of a single rollout |
| Level 2 (6h) | Level 2 (6h) | **Yes (Good for older incidents)** | Equal 6h windows when the target incident already compacted |
| Level 2 (6h) | Level 1 (2h) | **No (Avoid)** | 3x wider window accumulates ephemeral pod/job churn and skews deltas |
| Persisted Level 1 (2h) | Live Head (`/api/v1/status/tsdb`) | **No (Avoid)** | Head spans 0-3h dynamically and uses different label-memory accounting |
| Healthy Level 1 (2h) | Partial/OOM-interrupted block (`< 1h`) | **Caution** | Normalize expectations for shorter elapsed time; check `Duration` first |

## Step 2: Safely Snapshot and Read Blocks Without Racing Compaction

Before running `promtool tsdb analyze` against a production Prometheus data directory, keep two TSDB internals from `v3.16.0` in mind:

1. **Compaction race condition:** `promtool tsdb list` and `promtool tsdb analyze` call `tsdb.OpenDBReadOnly(path, "", nil)`, which does **not** acquire Prometheus's `lock` file. That means `promtool` will not corrupt Prometheus, *but* Prometheus's background compactor can compact and delete an obsolete Level 1 block right while `promtool` is scanning it.
2. **The read-only filesystem gotcha:** In [`tsdb/db.go`](https://github.com/prometheus/prometheus/blob/v3.16.0/tsdb/db.go) lines 578-581, `OpenDBReadOnly` creates a temporary directory (`tmp_dbro_sandbox*`) inside `sandboxDirRoot`, and falls back to `dir` whenever `sandboxDirRoot` is empty. Unlike `promtool tsdb dump`, neither `promtool tsdb list` nor `promtool tsdb analyze` exposes a `--sandbox-dir-root` flag. If you mount a snapshot directory read-only (`:ro`), `promtool` fails immediately:

```text
setting up sandbox dir: mkdir /data/tmp_dbro_sandbox3771914886: read-only file system
```

### Safe Pattern A: Zero-Copy Hard-Link Snapshot via Admin API

If Prometheus is started with `--web.enable-admin-api`, take a snapshot with `skip_head=true`:

```bash
curl -fsS -X POST "http://localhost:9090/api/v1/admin/tsdb/snapshot?skip_head=true"
```

Response:

```json
{"status":"success","data":{"name":"20261204T161802Z-1cd2b34373ae2d14"}}
```

Why `skip_head=true` matters: in [`tsdb/db.go`](https://github.com/prometheus/prometheus/blob/v3.16.0/tsdb/db.go) (`DB.Snapshot`) and [`tsdb/block.go`](https://github.com/prometheus/prometheus/blob/v3.16.0/tsdb/block.go) (`Block.Snapshot`), Prometheus locks compaction briefly and **hard-links** every persisted block's `meta.json`, `index`, `tombstones`, and `chunks/*` into `<tsdb-path>/snapshots/<name>/`. Passing `skip_head=true` skips flushing the active Head block, so the snapshot completes in milliseconds, adds near-zero disk usage, and puts no extra memory pressure on an already stressed Prometheus pod.

We verified the hard links directly in our lab using `stat`:

```bash
stat -c '%i %n' \
  /prometheus/01M90XJ5D3TPJSYXS30FFTSZAN/index \
  /prometheus/snapshots/20261204T161802Z-1cd2b34373ae2d14/01M90XJ5D3TPJSYXS30FFTSZAN/index
```

```text
1051344 /prometheus/01M90XJ5D3TPJSYXS30FFTSZAN/index
1051344 /prometheus/snapshots/20261204T161802Z-1cd2b34373ae2d14/01M90XJ5D3TPJSYXS30FFTSZAN/index
```

Identical inode `1051344`. Even if Prometheus compacts and unlinks the original Level 1 directory seconds later, the hard-linked snapshot stays pinned on disk until you delete the snapshot directory after your investigation.

### Safe Pattern B: When Admin API Is Disabled (or Prometheus Is Crash-Looping)

If `--web.enable-admin-api` is off (the default) or Prometheus is down, do not copy the entire multi-terabyte TSDB directory. Copy **only** the two target block directories (or symlink them into a writable `/tmp/tsdb-work` directory if the volume is read-only), or run `promtool tsdb analyze` inside an ephemeral debug container and copy just the two tiny text reports locally:

```bash
# Option 1: Symlink just two blocks from a read-only PVC snapshot into a writable temp dir
# Note: promtool tsdb analyze follows symlinked block dirs (promtool tsdb list skips symlinks)
mkdir -p /tmp/tsdb-work
ln -s /mnt/ro-pvc/01M90XJ5D3TPJSYXS30FFTSZAN /tmp/tsdb-work/
ln -s /mnt/ro-pvc/01M90XJ6EZA5KC3DNS4E8YZBQW /tmp/tsdb-work/
promtool tsdb analyze --limit=100 /tmp/tsdb-work 01M90XJ5D3TPJSYXS30FFTSZAN > block_a.txt
promtool tsdb analyze --limit=100 /tmp/tsdb-work 01M90XJ6EZA5KC3DNS4E8YZBQW > block_b.txt

# Option 2: Run inside a Kubernetes Prometheus pod against a snapshot and pull only text reports
kubectl -n monitoring exec statefulset/prometheus-k8s -c prometheus -- \
  promtool tsdb analyze --limit=100 /prometheus/snapshots/20261204T161802Z-1cd2b34373ae2d14 01M90XJ5D3TPJSYXS30FFTSZAN \
  > block_a.txt

kubectl -n monitoring exec statefulset/prometheus-k8s -c prometheus -- \
  promtool tsdb analyze --limit=100 /prometheus/snapshots/20261204T161802Z-1cd2b34373ae2d14 01M90XJ6EZA5KC3DNS4E8YZBQW \
  > block_b.txt
```

Remember to remove the snapshot directory when you finish (`rm -rf /prometheus/snapshots/<name>`) so old hard-linked blocks do not hold onto disk space past retention.

```mermaid
sequenceDiagram
    participant Eng as On-Call Engineer
    participant Prom as Prometheus Pod (v3.16.0)
    participant Snap as Writable Snapshot Dir (Hard Links)
    participant Local as Local Workstation

    Eng->>Prom: POST /api/v1/admin/tsdb/snapshot?skip_head=true
    Prom->>Snap: Hard-link persisted blocks (near-zero disk copy, no Head flush)
    Prom-->>Eng: 200 OK (snapshot name)
    Eng->>Snap: promtool tsdb list -r and inspect meta.json compaction.level
    Snap-->>Eng: Pick matching Level 1 Block A (pre-deploy) and Block B (post-deploy)
    Eng->>Snap: promtool tsdb analyze --limit=100 (Block A and Block B)
    Snap-->>Local: Save block_a.txt, block_b.txt, and meta.json files (KB, not GB)
    Local->>Local: Run diff_tsdb_blocks.py to isolate metric, label, and churn deltas
    Eng->>Snap: Delete snapshot directory to release unlinked blocks
```

## Step 3: Analyze Individual Blocks with `promtool tsdb analyze`

In Prometheus `v3.16.0`, `promtool tsdb analyze` accepts three flags and two positional arguments:

```text
promtool tsdb analyze [--limit=20] [--extended] [--match=MATCH] [<db path>] [<block id>]
```

- `--limit=20` (default `20`): how many rows to print per section. Raise this to `100` or `200` when diffing blocks so a metric that ranked #35 in Block A does not falsely appear as brand-new in Block B.
- `--extended`: reads every chunk in `chunks/` (significantly more disk I/O than default index-only mode) and prints compaction efficiency histograms (`samples per float chunk`, `bytes per float chunk`, and native histogram chunk stats).
- `--match=MATCH`: scopes the entire analysis to a single PromQL series selector (for example `--match='{job="checkout-api"}'`), letting you drill into one noisy service after the full-block diff identifies it.
- `<block id>`: optional ULID. If omitted, `promtool` analyzes `db.LastBlockID()` (the most recent persisted block).

### How `promtool tsdb analyze` Computes Churn Scores

Understanding the churn numbers saves a lot of guesswork. In [`cmd/promtool/tsdb.go`](https://github.com/prometheus/prometheus/blob/v3.16.0/cmd/promtool/tsdb.go) lines 507-538, for every series in the block, `promtool` computes:

```text
uncovered_fraction = ((block.MaxTime - block.MinTime) - (series.LastChunkMaxTime - series.FirstChunkMinTime))
                     / (block.MaxTime - block.MinTime)
```

It then sums `uncovered_fraction` across every series carrying a given label name or label pair (truncated to an integer). A stable series alive for the entire 2-hour block contributes `0.0`. A single-scrape ephemeral series (like one carrying a per-request UUID) contributes nearly `1.0`. A label with a churn score of `1,904` inside a 2-hour block means roughly 1,904 series-equivalents carrying that label were short-lived rather than steady across the window.

### Section-by-Section Interpretation Guide

| `promtool tsdb analyze` Section | Exact Source Calculation (`cmd/promtool/tsdb.go`) | What a Sharp Post-Deploy Increase Signals |
| --- | --- | --- |
| `Highest cardinality metric names` | Number of series matched by `__name__=<metric>` | Which exact metric(s) absorbed the series explosion |
| `Highest cardinality labels` | Count of distinct values returned by `SortedLabelValues(label)` | Which label turned unbounded (`request_id`, `route`, `user_id`, `pod`) |
| `Label names with highest cumulative label value length` | Sum of `len(value)` across all unique values for that label | Symbol-table memory and `index` bloat from long UUIDs, URLs, or error strings |
| `Label names most involved in churning` | Sum of uncovered-time fraction across series carrying that label | Ephemeral series turnover vs stable high cardinality |
| `Label pairs most involved in churning` | Same churn score grouped by exact `label=value` pair | Pinpoints exact `job=...`, `pod=...`, or `__name__=...` driving churn |
| `Most common label pairs` | Total series count containing each `label=value` pair | Shows which `job`, `namespace`, `status`, or `pod` owns the largest share of series |
| `Compaction analysis` (`--extended`) | Histograms of samples/bytes/buckets across every chunk in `chunks/` | `samples per float chunk` collapsing to 1-2 confirms single-scrape churn destroying XOR compression |

### Verbatim Lab Comparison: Block A vs Block B (`--extended`)

Running `promtool tsdb analyze --limit=20 --extended` on Block A (`01M90XJ5D3TPJSYXS30FFTSZAN`, pre-deploy) and Block B (`01M90XJ6EZA5KC3DNS4E8YZBQW`, post-deploy) highlights both the index bloat and the chunk compression collapse immediately.

**Block A (`06:00-08:00 UTC`, pre-deploy baseline) excerpt:**

```text
Block ID: 01M90XJ5D3TPJSYXS30FFTSZAN
Duration: 1h59m59.001s
Total Series: 217
Label names: 11
Postings (unique label pairs): 54
Postings entries (total label pairs): 1308
...
Highest cardinality labels:
15 pod
7 __name__
6 le
6 queue
5 status
4 warehouse
3 job
3 route

Highest cardinality metric names:
60 payments_jobs_processed_total
54 checkout_http_requests_total
54 checkout_request_duration_seconds_bucket
...
Compaction analysis:

samples per float chunk (min/avg/max): 4/19/25
[ 1, 10]:  56 #########################
[11, 20]:   0 
[21, 30]: 161 ##########################################################################
```

**Block B (`08:00-10:00 UTC`, post-deploy `checkout-api v2.18.0`) excerpt:**

```text
Block ID: 01M90XJ6EZA5KC3DNS4E8YZBQW
Duration: 1h59m59.001s
Total Series: 2110
Label names: 14
Postings (unique label pairs): 2111
Postings entries (total label pairs): 15038
...
Label names with highest cumulative label value length:
48400 request_id
11292 route
3800 user_id
688 pod

Highest cardinality labels:
1210 request_id
453 route
380 user_id
30 pod

Highest cardinality metric names:
1264 checkout_http_requests_total
380 checkout_idempotency_cache_hits_total
324 checkout_request_duration_seconds_bucket
...
Compaction analysis:

samples per float chunk (min/avg/max): 1/2/25
[ 1, 10]: 2003 ##############################################################################################
[11, 20]:    0 
[21, 30]:  107 #####
```

Look at the `--extended` compaction histograms: before the release, 74% of float chunks (`161/217`) held 21-25 samples (average `19`). After the release, **94.9% of float chunks (`2,003/2,110`) collapsed to an average of 2 samples per chunk**, while the `index` file grew from `16.4 KiB` to `359.1 KiB` (**+2,090.7%**, now 86% of the entire block).

## Step 4: Automate Block-to-Block Diffing with `diff_tsdb_blocks.py`

In production, blocks routinely contain hundreds of metrics and dozens of labels. Eyeballing two multi-page `promtool tsdb analyze` outputs during an outage is slow and error-prone.

The zero-dependency Python 3 script below (`diff_tsdb_blocks.py`) automates the entire workflow:

- Reads `meta.json` (plus `index` and `chunks/` file sizes on disk) and **automatically warns** if `compaction.level` or block durations differ (`>10%` ratio) or if `compaction.failed` is set.
- Supports both **direct TSDB directory mode** (`--db-path <dir> <block_a> <block_b>`) and **offline saved-report mode** (`--report-a` / `--report-b`) for air-gapped or locked-down clusters where you only pull text reports off the pod.
- Supports `--match`, `--extended`, `--limit`, and `--format markdown` for pasting clean triage tables directly into an incident channel or postmortem.

```python
#!/usr/bin/env python3
"""Compare two Prometheus TSDB blocks to pinpoint deployment cardinality growth.

Supports two workflows:
  1. Direct TSDB directory mode (--db-path): reads meta.json, checks compaction
     level and duration comparability, runs `promtool tsdb analyze`, and diffs
     all cardinality, label-length, and churn sections.
  2. Offline saved-report mode (--report-a / --report-b): diffs saved outputs
     from `promtool tsdb analyze` without copying TSDB blocks off the cluster.

Zero third-party dependencies (Python 3.9+ standard library only).
"""

import argparse
import datetime
import json
import re
import shlex
import subprocess
import sys
from pathlib import Path
from typing import Dict, List, Optional, Tuple

SECTIONS = [
    ("Highest cardinality metric names", "Highest cardinality metric names:"),
    ("Highest cardinality labels", "Highest cardinality labels:"),
    (
        "Label names with highest cumulative label value length",
        "Label names with highest cumulative label value length:",
    ),
    ("Label names most involved in churning", "Label names most involved in churning:"),
    ("Label pairs most involved in churning", "Label pairs most involved in churning:"),
    ("Most common label pairs", "Most common label pairs:"),
]

SECTION_HEADERS = {header for _, header in SECTIONS}
DURATION_TOKEN_RE = re.compile(r"(\d+(?:\.\d+)?)(ns|us|µs|ms|s|m|h)")


def parse_go_duration_seconds(raw: str) -> Optional[float]:
    """Parse Go time.Duration strings like '1h59m59.001s' into seconds."""
    if not raw:
        return None
    multipliers = {
        "ns": 1e-9,
        "us": 1e-6,
        "µs": 1e-6,
        "ms": 1e-3,
        "s": 1.0,
        "m": 60.0,
        "h": 3600.0,
    }
    total = 0.0
    matched = False
    for value_str, unit in DURATION_TOKEN_RE.findall(raw.strip()):
        total += float(value_str) * multipliers[unit]
        matched = True
    return total if matched else None


def fmt_utc(epoch_ms: int) -> str:
    dt = datetime.datetime.fromtimestamp(epoch_ms / 1000.0, tz=datetime.timezone.utc)
    return dt.strftime("%Y-%m-%d %H:%M:%S UTC")


def fmt_bytes(num_bytes: int) -> str:
    value = float(num_bytes)
    for unit in ("B", "KiB", "MiB", "GiB", "TiB"):
        if abs(value) < 1024.0 or unit == "TiB":
            return f"{value:.1f} {unit}" if unit != "B" else f"{int(value)} B"
        value /= 1024.0
    return f"{num_bytes} B"


def fmt_delta(before: int, after: int) -> Tuple[str, str]:
    diff = after - before
    sign = "+" if diff > 0 else ""
    delta_str = f"{sign}{diff:,}"
    if before == 0:
        pct_str = "NEW*" if after > 0 else "0.0%"
    else:
        pct = (diff / before) * 100.0
        pct_sign = "+" if pct > 0 else ""
        pct_str = f"{pct_sign}{pct:.1f}%"
    return delta_str, pct_str


def load_block_meta(meta_path: Path) -> Dict:
    if not meta_path.is_file():
        raise FileNotFoundError(f"Block metadata not found: {meta_path}")
    with meta_path.open("r", encoding="utf-8") as fh:
        meta = json.load(fh)
    if not isinstance(meta, dict) or "minTime" not in meta or "maxTime" not in meta:
        raise ValueError(f"Invalid TSDB meta.json (missing minTime/maxTime): {meta_path}")

    block_dir = meta_path.parent
    index_file = block_dir / "index"
    chunks_dir = block_dir / "chunks"
    meta["_index_bytes"] = index_file.stat().st_size if index_file.is_file() else None
    meta["_chunks_bytes"] = (
        sum(p.stat().st_size for p in chunks_dir.iterdir() if p.is_file())
        if chunks_dir.is_dir()
        else None
    )
    return meta


def run_promtool_analyze(
    promtool_cmd: str,
    db_path: Path,
    block_id: str,
    limit: int,
    match: Optional[str],
    extended: bool,
) -> str:
    cmd = shlex.split(promtool_cmd) + ["tsdb", "analyze", f"--limit={limit}"]
    if extended:
        cmd.append("--extended")
    if match:
        cmd.append(f"--match={match}")
    cmd.extend([str(db_path), block_id])

    proc = subprocess.run(cmd, capture_output=True, text=True)
    if proc.returncode != 0:
        err_msg = proc.stderr.strip() or proc.stdout.strip() or f"exit code {proc.returncode}"
        raise RuntimeError(f"Command failed: {' '.join(cmd)}\n{err_msg}")
    return proc.stdout


def parse_analyze_output(text: str) -> Dict:
    """Parse stdout from `promtool tsdb analyze`."""
    header: Dict[str, str] = {}
    sections: Dict[str, Dict[str, int]] = {h: {} for h in SECTION_HEADERS}
    extended_summary: Dict[str, str] = {}

    current_section: Optional[str] = None
    in_compaction_section = False

    for raw_line in text.splitlines():
        line = raw_line.strip()
        if not line:
            continue

        if line == "Compaction analysis:":
            current_section = None
            in_compaction_section = True
            continue

        if in_compaction_section:
            if "(min/avg/max):" in line:
                metric_name, vals = line.split("(min/avg/max):", 1)
                extended_summary[metric_name.strip()] = vals.strip()
            continue

        if line in SECTION_HEADERS:
            current_section = line
            continue

        if current_section is None:
            if ":" in line:
                k, v = line.split(":", 1)
                header[k.strip()] = v.strip()
        else:
            parts = line.split(" ", 1)
            if len(parts) == 2 and parts[0].isdigit():
                sections[current_section][parts[1]] = int(parts[0])

    return {"header": header, "sections": sections, "extended": extended_summary}


def check_comparability(
    report_a: Dict,
    report_b: Dict,
    meta_a: Optional[Dict],
    meta_b: Optional[Dict],
) -> List[str]:
    warnings: List[str] = []

    if meta_a and meta_a.get("compaction", {}).get("failed"):
        warnings.append("Block A has compaction.failed=true in meta.json.")
    if meta_b and meta_b.get("compaction", {}).get("failed"):
        warnings.append("Block B has compaction.failed=true in meta.json.")

    if meta_a and meta_b:
        lvl_a = meta_a.get("compaction", {}).get("level")
        lvl_b = meta_b.get("compaction", {}).get("level")
        if lvl_a is not None and lvl_b is not None and lvl_a != lvl_b:
            warnings.append(
                f"Compaction level mismatch: Block A is Level {lvl_a} vs Block B is Level {lvl_b}. "
                "Higher-level compacted blocks accumulate ephemeral series across wider windows and skew cardinality diffs."
            )

        dur_a = (meta_a["maxTime"] - meta_a["minTime"]) / 1000.0
        dur_b = (meta_b["maxTime"] - meta_b["minTime"]) / 1000.0
    else:
        dur_a = parse_go_duration_seconds(report_a["header"].get("Duration", ""))
        dur_b = parse_go_duration_seconds(report_b["header"].get("Duration", ""))

    if dur_a and dur_b and dur_a > 0 and dur_b > 0:
        ratio = max(dur_a, dur_b) / min(dur_a, dur_b)
        if ratio > 1.10:
            warnings.append(
                f"Block duration mismatch: Block A spans {dur_a / 3600.0:.2f}h vs Block B spans {dur_b / 3600.0:.2f}h "
                f"({ratio:.2f}x difference). Compare blocks of matching duration (for example, two 2h Level 1 blocks)."
            )

    matcher_a = report_a["header"].get("Matcher", "")
    matcher_b = report_b["header"].get("Matcher", "")
    if matcher_a != matcher_b:
        warnings.append(
            f"Matcher mismatch: Block A used '{matcher_a or '(none)'}' vs Block B used '{matcher_b or '(none)'}'."
        )

    return warnings


def diff_section(
    map_a: Dict[str, int],
    map_b: Dict[str, int],
    top: int,
    min_delta: int,
    show_drops: bool,
) -> List[Tuple[str, int, int, int]]:
    rows = []
    for key in set(map_a) | set(map_b):
        val_a = map_a.get(key, 0)
        val_b = map_b.get(key, 0)
        delta = val_b - val_a
        if delta >= min_delta or (show_drops and delta <= -min_delta):
            rows.append((key, val_a, val_b, delta))
    if show_drops:
        rows.sort(key=lambda r: (abs(r[3]), r[3], r[2], r[0]), reverse=True)
    else:
        rows.sort(key=lambda r: (r[3], r[2], r[0]), reverse=True)
    return rows[:top]


def render_table(headers: List[str], rows: List[List[str]], fmt: str) -> str:
    if fmt == "markdown":
        esc = lambda s: s.replace("|", "\\|")
        lines = [
            "| " + " | ".join(esc(h) for h in headers) + " |",
            "| " + " | ".join(["---"] * len(headers)) + " |",
        ]
        for row in rows:
            lines.append("| " + " | ".join(esc(cell) for cell in row) + " |")
        return "\n".join(lines)

    widths = [len(h) for h in headers]
    for row in rows:
        for idx, cell in enumerate(row):
            widths[idx] = max(widths[idx], len(cell))
    fmt_str = "  ".join(f"{{:<{w}}}" if i == 0 else f"{{:>{w}}}" for i, w in enumerate(widths))
    lines = [fmt_str.format(*headers), fmt_str.format(*["-" * w for w in widths])]
    for row in rows:
        lines.append(fmt_str.format(*row))
    return "\n".join(lines)


def build_report(
    report_a: Dict,
    report_b: Dict,
    meta_a: Optional[Dict],
    meta_b: Optional[Dict],
    warnings: List[str],
    top: int,
    min_delta: int,
    show_drops: bool,
    fmt: str,
) -> str:
    out: List[str] = []
    id_a = report_a["header"].get("Block ID", "Block A")
    id_b = report_b["header"].get("Block ID", "Block B")

    title = f"TSDB Block Cardinality Diff: {id_a} -> {id_b}"
    out.append(f"## {title}" if fmt == "markdown" else f"{title}\n{'=' * len(title)}")
    out.append("")

    if meta_a and meta_b:
        lvl_a = meta_a.get("compaction", {}).get("level", "?")
        lvl_b = meta_b.get("compaction", {}).get("level", "?")
        out.append(
            f"- Block A (baseline): `{id_a}` | Level {lvl_a} | "
            f"{fmt_utc(meta_a['minTime'])} -> {fmt_utc(meta_a['maxTime'])}"
        )
        out.append(
            f"- Block B (target):   `{id_b}` | Level {lvl_b} | "
            f"{fmt_utc(meta_b['minTime'])} -> {fmt_utc(meta_b['maxTime'])}"
        )
    else:
        out.append(f"- Block A (baseline): `{id_a}` | Duration: {report_a['header'].get('Duration', '?')}")
        out.append(f"- Block B (target):   `{id_b}` | Duration: {report_b['header'].get('Duration', '?')}")

    matcher_a = report_a["header"].get("Matcher")
    matcher_b = report_b["header"].get("Matcher")
    if matcher_a and matcher_a == matcher_b:
        out.append(f"- Series matcher: `{matcher_a}`")
    elif matcher_a or matcher_b:
        out.append(f"- Series matcher: Block A=`{matcher_a or '(none)'}`, Block B=`{matcher_b or '(none)'}`")
    out.append("")

    if warnings:
        out.append("### Comparability Warnings" if fmt == "markdown" else "WARNINGS:")
        for w in warnings:
            out.append(f"- WARNING: {w}")
        out.append("")

    summary_rows: List[List[str]] = []
    header_fields = [
        ("Total Series", "Total Series"),
        ("Matched series", "Matched Series"),
        ("Label names", "Unique Label Names"),
        ("Postings (unique label pairs)", "Unique Label Pairs (Postings)"),
        ("Postings entries (total label pairs)", "Total Postings Entries"),
    ]
    for raw_key, label in header_fields:
        if raw_key in report_a["header"] and raw_key in report_b["header"]:
            va = int(report_a["header"][raw_key])
            vb = int(report_b["header"][raw_key])
            d_str, p_str = fmt_delta(va, vb)
            summary_rows.append([label, f"{va:,}", f"{vb:,}", d_str, p_str])

    if meta_a and meta_b:
        for stat_key, label in (("numSamples", "Total Samples"), ("numChunks", "Total Chunks")):
            va = int(meta_a.get("stats", {}).get(stat_key, 0))
            vb = int(meta_b.get("stats", {}).get(stat_key, 0))
            d_str, p_str = fmt_delta(va, vb)
            summary_rows.append([label, f"{va:,}", f"{vb:,}", d_str, p_str])

        idx_a, idx_b = meta_a.get("_index_bytes"), meta_b.get("_index_bytes")
        if idx_a is not None and idx_b is not None:
            _, p_str = fmt_delta(idx_a, idx_b)
            sign = "+" if idx_b - idx_a > 0 else ""
            summary_rows.append(
                ["Index File Size", fmt_bytes(idx_a), fmt_bytes(idx_b), f"{sign}{fmt_bytes(idx_b - idx_a)}", p_str]
            )
        chk_a, chk_b = meta_a.get("_chunks_bytes"), meta_b.get("_chunks_bytes")
        if chk_a is not None and chk_b is not None:
            _, p_str = fmt_delta(chk_a, chk_b)
            sign = "+" if chk_b - chk_a > 0 else ""
            summary_rows.append(
                ["Chunks Size", fmt_bytes(chk_a), fmt_bytes(chk_b), f"{sign}{fmt_bytes(chk_b - chk_a)}", p_str]
            )

    out.append("### Block Summary" if fmt == "markdown" else "Block Summary:")
    out.append(render_table(["Metric", "Block A", "Block B", "Delta", "% Change"], summary_rows, fmt))
    out.append("")

    if report_a["extended"] or report_b["extended"]:
        ext_rows = [
            [k, report_a["extended"].get(k, "N/A"), report_b["extended"].get(k, "N/A")]
            for k in sorted(set(report_a["extended"]) | set(report_b["extended"]))
        ]
        out.append("### Compaction Efficiency (--extended)" if fmt == "markdown" else "Compaction Efficiency (--extended):")
        out.append(render_table(["Distribution (min/avg/max)", "Block A", "Block B"], ext_rows, fmt))
        out.append("")

    for title_label, section_key in SECTIONS:
        rows = diff_section(
            report_a["sections"][section_key],
            report_b["sections"][section_key],
            top=top,
            min_delta=min_delta,
            show_drops=show_drops,
        )
        if not rows:
            continue
        out.append(f"### {title_label}" if fmt == "markdown" else f"{title_label}:")
        table_rows = []
        for key, va, vb, _ in rows:
            d_str, p_str = fmt_delta(va, vb)
            table_rows.append([key, f"{va:,}", f"{vb:,}", d_str, p_str])
        out.append(render_table(["Item", "Block A", "Block B", "Delta", "% Change"], table_rows, fmt))
        out.append("")

    out.append(
        "*Note: 'NEW*' means the item was absent from Block A's top-N list (either newly introduced "
        "or below the --limit threshold in Block A). Re-run with a larger --limit (e.g. --limit=200) if unsure."
    )
    return "\n".join(out)


def main() -> int:
    parser = argparse.ArgumentParser(
        description="Compare two Prometheus TSDB blocks to isolate deployment cardinality regressions."
    )
    parser.add_argument("--db-path", type=Path, help="Path to TSDB data or snapshot directory.")
    parser.add_argument("block_a", nargs="?", help="Baseline (pre-deployment) block ULID.")
    parser.add_argument("block_b", nargs="?", help="Target (post-deployment) block ULID.")

    parser.add_argument("--report-a", type=Path, help="Offline mode: saved `promtool tsdb analyze` output for Block A.")
    parser.add_argument("--report-b", type=Path, help="Offline mode: saved `promtool tsdb analyze` output for Block B.")
    parser.add_argument("--meta-a", type=Path, help="Optional meta.json for Block A in offline mode.")
    parser.add_argument("--meta-b", type=Path, help="Optional meta.json for Block B in offline mode.")

    parser.add_argument("--promtool", default="promtool", help="promtool binary or wrapper command (default: promtool).")
    parser.add_argument("--limit", type=int, default=100, help="Passed to `promtool tsdb analyze --limit` (default: 100).")
    parser.add_argument("--match", default=None, help="Optional PromQL series selector passed to `--match`.")
    parser.add_argument("--extended", action="store_true", help="Include `--extended` chunk compaction analysis.")
    parser.add_argument("--top", type=int, default=10, help="Max rows to display per diff table (default: 10).")
    parser.add_argument("--min-delta", type=int, default=1, help="Minimum growth delta to include (default: 1).")
    parser.add_argument("--show-drops", action="store_true", help="Also include items that decreased by >= min-delta.")
    parser.add_argument("--format", choices=("text", "markdown"), default="text", help="Output format (default: text).")

    args = parser.parse_args()
    meta_a: Optional[Dict] = None
    meta_b: Optional[Dict] = None

    try:
        if args.report_a or args.report_b:
            if not (args.report_a and args.report_b):
                parser.error("Offline mode requires both --report-a and --report-b.")
            raw_a = args.report_a.read_text(encoding="utf-8")
            raw_b = args.report_b.read_text(encoding="utf-8")
            if args.meta_a:
                meta_a = load_block_meta(args.meta_a)
            if args.meta_b:
                meta_b = load_block_meta(args.meta_b)
        else:
            if not (args.db_path and args.block_a and args.block_b):
                parser.error("Provide --db-path <dir> <block_a> <block_b>, or --report-a and --report-b.")
            meta_a = load_block_meta(args.db_path / args.block_a / "meta.json")
            meta_b = load_block_meta(args.db_path / args.block_b / "meta.json")
            raw_a = run_promtool_analyze(args.promtool, args.db_path, args.block_a, args.limit, args.match, args.extended)
            raw_b = run_promtool_analyze(args.promtool, args.db_path, args.block_b, args.limit, args.match, args.extended)
    except (OSError, RuntimeError, ValueError, json.JSONDecodeError) as exc:
        print(f"ERROR: {exc}", file=sys.stderr)
        return 1

    report_a = parse_analyze_output(raw_a)
    report_b = parse_analyze_output(raw_b)
    warnings = check_comparability(report_a, report_b, meta_a, meta_b)

    print(
        build_report(
            report_a=report_a,
            report_b=report_b,
            meta_a=meta_a,
            meta_b=meta_b,
            warnings=warnings,
            top=args.top,
            min_delta=args.min_delta,
            show_drops=args.show_drops,
            fmt=args.format,
        )
    )
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

### Live Lab Results: Pinpointing Three Distinct Regressions in One Run

Running `diff_tsdb_blocks.py` against our two real Level 1 blocks from Prometheus `v3.16.0`:

```bash
python3 diff_tsdb_blocks.py \
  --db-path /prometheus/snapshots/20261204T161802Z-1cd2b34373ae2d14 \
  --limit 100 --extended --top 8 \
  01M90XJ5D3TPJSYXS30FFTSZAN 01M90XJ6EZA5KC3DNS4E8YZBQW
```

Verbatim output:

```text
TSDB Block Cardinality Diff: 01M90XJ5D3TPJSYXS30FFTSZAN -> 01M90XJ6EZA5KC3DNS4E8YZBQW
=====================================================================================

- Block A (baseline): `01M90XJ5D3TPJSYXS30FFTSZAN` | Level 1 | 2026-12-04 06:00:00 UTC -> 2026-12-04 07:59:59 UTC
- Block B (target):   `01M90XJ6EZA5KC3DNS4E8YZBQW` | Level 1 | 2026-12-04 08:00:00 UTC -> 2026-12-04 09:59:59 UTC

Block Summary:
Metric                          Block A    Block B       Delta  % Change
-----------------------------  --------  ---------  ----------  --------
Total Series                        217      2,110      +1,893   +872.4%
Unique Label Names                   11         14          +3    +27.3%
Unique Label Pairs (Postings)        54      2,111      +2,057  +3809.3%
Total Postings Entries            1,308     15,038     +13,730  +1049.7%
Total Samples                     4,249      5,869      +1,620    +38.1%
Total Chunks                        217      2,110      +1,893   +872.4%
Index File Size                16.4 KiB  359.1 KiB  +342.7 KiB  +2090.7%
Chunks Size                    12.4 KiB   57.0 KiB   +44.6 KiB   +359.2%

Compaction Efficiency (--extended):
Distribution (min/avg/max)    Block A    Block B
--------------------------  ---------  ---------
bytes per float chunk       20/52/196  16/21/178
samples per float chunk       4/19/25     1/2/25

Highest cardinality metric names:
Item                                      Block A  Block B   Delta  % Change
----------------------------------------  -------  -------  ------  --------
checkout_http_requests_total                   54    1,264  +1,210  +2240.7%
checkout_idempotency_cache_hits_total           0      380    +380      NEW*
checkout_request_duration_seconds_bucket       54      324    +270   +500.0%
go_goroutines                                  15       30     +15   +100.0%
checkout_request_duration_seconds_sum           9       18      +9   +100.0%
checkout_request_duration_seconds_count         9       18      +9   +100.0%

Highest cardinality labels:
Item        Block A  Block B   Delta   % Change
----------  -------  -------  ------  ---------
request_id        0    1,210  +1,210       NEW*
route             3      453    +450  +15000.0%
user_id           0      380    +380       NEW*
pod              15       30     +15    +100.0%
__name__          7        8      +1     +14.3%
result            0        1      +1       NEW*

Label names with highest cumulative label value length:
Item        Block A  Block B    Delta   % Change
----------  -------  -------  -------  ---------
request_id        0   48,400  +48,400       NEW*
route            42   11,292  +11,250  +26785.7%
user_id           0    3,800   +3,800       NEW*
pod             316      688     +372    +117.7%
```

Every single one of the `+1,893` net new series is accounted for:

- **`+1,210` series** on `checkout_http_requests_total`: caused by a brand-new unbounded `request_id` label (`+1,210` unique UUID strings adding `48,400` bytes to the symbol table) paired with unnormalized `route` paths (`3 -> 453`, `+15,000%`, adding `11,250` bytes).
- **`+380` series** on a brand-new metric `checkout_idempotency_cache_hits_total`: caused by an unbounded `user_id` label (`0 -> 380`).
- **`+303` series** across `checkout_request_duration_seconds_{bucket,sum,count}` (`+288`) and `go_goroutines` (`+15`): caused by `pod` doubling (`15 -> 30`) from 12 CrashLoopBackOff pods plus 3 rollout replacement pods.

### Drilling Down With `--match` and Offline Mode

Running a scoped diff with `--match='{job="checkout-api"}'` confirms `Matched Series` jumped from `129` to `2,022` (`+1,893`, `+1467.4%`) - proving **100% of the cardinality explosion came from `checkout-api`**, while `payments-worker` and `inventory-svc` remained flat.

In restricted or air-gapped clusters where you only pulled two text reports and `meta.json` files off the pod, run offline mode instead:

```bash
python3 diff_tsdb_blocks.py \
  --report-a block_a.txt \
  --report-b block_b.txt \
  --meta-a block_a_meta.json \
  --meta-b block_b_meta.json \
  --format markdown
```

And if someone accidentally picks the 6-hour Level 2 block (`01M90XJ8TRVHC4FZ75GEG77VAT`) against a 2-hour Level 1 block (`01M90XJ5D3TPJSYXS30FFTSZAN`), `diff_tsdb_blocks.py` catches both mismatches before anyone chases a phantom regression:

```text
WARNINGS:
- WARNING: Compaction level mismatch: Block A is Level 2 vs Block B is Level 1. Higher-level compacted blocks accumulate ephemeral series across wider windows and skew cardinality diffs.
- WARNING: Block duration mismatch: Block A spans 6.00h vs Block B spans 2.00h (3.00x difference). Compare blocks of matching duration (for example, two 2h Level 1 blocks).
```

### Correlating the Bloated Block Window to an Exact Deployment Commit

Once you know the spike began inside Block B (`2026-12-04 08:00:00 UTC -> 2026-12-04 09:59:59 UTC`) and belongs to `job="checkout-api"`, tie it straight to the exact Kubernetes rollout and image digest:

```bash
# List recent ReplicaSets with creation timestamps and container images
kubectl -n prod-commerce get rs -l app=checkout-api \
  --sort-by=.metadata.creationTimestamp \
  -o custom-columns='NAME:.metadata.name,CREATED:.metadata.creationTimestamp,REVISION:.metadata.annotations.deployment\.kubernetes\.io/revision,IMAGE:.spec.template.spec.containers[0].image'

# Inspect rollout history for change-cause annotations
kubectl -n prod-commerce rollout history deployment/checkout-api
```

You can also narrow the exact minute inside the 2-hour block when the new label first appeared using PromQL (or `promtool tsdb dump --match` if Prometheus is down):

```promql
# Earliest sample timestamp (UTC epoch seconds) when request_id appeared in the 2h window
# Evaluate this instant query at Block B's maxTime
min(
  min_over_time(
    timestamp(checkout_http_requests_total{request_id!=""})[2h:1m]
  )
)
```

```mermaid
flowchart TD
    S1["Symptom: compaction failed, OOMKill, or TSDB index surge"] --> S2["List blocks (promtool tsdb list -r) and verify meta.json compaction.level"]
    S2 --> S3["Create hard-link snapshot (?skip_head=true) or copy two matching L1 2h blocks"]
    S3 --> S4["Run diff_tsdb_blocks.py --limit=100 BlockA BlockB"]
    S4 --> S5{"Single job or namespace dominates delta?"}
    S5 -->|"Yes"| S6["Re-run with --match selector on that job to verify 100% attribution"]
    S5 -->|"No"| S7["Inspect cluster-wide label (pod, container, instance) for node/scheduler churn"]
    S6 --> S8{"Primary driver in diff tables?"}
    S7 --> S8
    S8 -->|"Unbounded label value"| S9["Fix app instrumentation; move IDs to exemplars; emergency metric_relabel drop"]
    S8 -->|"Brand-new noisy metric"| S10["Drop metric via metric_relabel_configs action: drop"]
    S8 -->|"High pod churn + 1-2 sample chunks"| S11["Fix CrashLoopBackOff or short-lived job scraping; check scrape sample_limit"]
    S9 --> S12["Verify next Level 1 2h block returns to baseline series count"]
    S10 --> S12
    S11 --> S12
```

## Step 5: Stop the Bleed and Prevent Cardinality Regressions

Once `diff_tsdb_blocks.py` hands you the offending metric and label names, apply a targeted containment fix first, then fix the underlying instrumentation and add automated guardrails.

### Root-Cause to Mitigation Matrix

| Pattern Seen in Block Diff | Safe Emergency Containment in `prometheus.yml` | Permanent Fix | Pitfall to Watch Out For |
| --- | --- | --- | --- |
| Brand-new runaway metric (`checkout_idempotency_cache_hits_total`) | `metric_relabel_configs` with `action: drop` on `__name__` | Remove or aggregate metric in app code before exporting | Verify no alert or recording rule depends on the metric before dropping |
| Unbounded label added to critical metric (`request_id` on `checkout_http_requests_total`) | Drop only polluted series (`source_labels: [__name__, request_id]`, `regex: "checkout_http_requests_total;.+"`, `action: drop`) | Strip `request_id` in app middleware; attach trace/request IDs via Prometheus exemplars | **Never** blindly use `action: labeldrop` without checking uniqueness first, or duplicate samples will collide and drop within the same scrape |
| Unnormalized dynamic `route` (`/api/v1/orders/ord-900123`) | Normalize via `action: replace` regex back to `/api/v1/orders/:id` (only if unique per scrape) or roll back deployment | Use router route templates (`matched_route`) instead of raw `req.URL.Path` | Regex `replace` collapses distinct series into one; verify no collision within a single scrape |
| High `pod` churn + `1-2` samples per float chunk | Set `sample_limit` on the scrape job to cap blast radius | Fix CrashLoopBackOff; aggregate ephemeral batch jobs instead of exposing per-pod high-cardinality labels | `sample_limit` fails the entire scrape when exceeded; alert on `up == 0` and `scrape_samples_scraped` |

### Emergency Relabeling and Scrape Guardrails (`prometheus.yml`)

All scrape-level guardrail fields below (`sample_limit`, `label_limit`, `label_name_length_limit`, `label_value_length_limit`) are verified against [`config/config.go`](https://github.com/prometheus/prometheus/blob/v3.16.0/config/config.go) in Prometheus `v3.16.0`:

```yaml
scrape_configs:
  - job_name: checkout-api
    # Guardrails: reject a runaway scrape before it blows up Head RAM or TSDB compaction
    sample_limit: 5000
    label_limit: 30
    label_name_length_limit: 64
    label_value_length_limit: 128

    metric_relabel_configs:
      # 1. Safe emergency drop of a brand-new runaway metric
      - source_labels: [__name__]
        regex: "checkout_idempotency_cache_hits_total"
        action: drop

      # 2. Safe emergency drop of ONLY series carrying the leaked request_id label
      #    (avoids duplicate-sample collisions caused by blind labeldrop)
      - source_labels: [__name__, request_id]
        regex: "checkout_http_requests_total;.+"
        action: drop
```

Before ever using `action: labeldrop` to strip a label from an active metric, check whether the remaining labels stay unique per scrape - see [Check Prometheus Label Uniqueness Before Applying labeldrop](https://oneuptime.com/blog/post/2026-11-30-how-to-check-label-uniqueness-before-a-prometheus-labeldrop-rule-creates-colliding-series/view). After applying relabeling rules, verify how many samples they actually drop using [Measure Prometheus Metric Relabeling Savings with Sample Counts](https://oneuptime.com/blog/post/2026-11-30-how-to-measure-metric-relabeling-savings-using-prometheus-pre-and-post-relabel-sample-counts/view). And if engineers wanted `request_id` or `trace_id` on latency metrics for debugging, move those IDs out of labels and into exemplars as covered in [How to Replace Trace ID Metric Labels with Real Prometheus Exemplars](https://oneuptime.com/blog/post/2026-12-04-replace-trace-id-metric-labels-with-prometheus-exemplars/view).

### Alerting Rules for Early Detection (Before Compaction Fails)

Do not wait for a 6-hour or 18-hour compaction to OOMKill Prometheus. Alert on the exact TSDB metrics exposed by `tsdb/db.go` and `tsdb/head.go` as soon as a deployment drives series count, series creation rate, or symbol-table size upward:

```yaml
groups:
  - name: prometheus-tsdb-cardinality
    interval: 1m
    rules:
      - alert: PrometheusTSDBCompactionsFailed
        expr: increase(prometheus_tsdb_compactions_failed_total[15m]) > 0
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Prometheus TSDB compaction failed on {{ $labels.instance }}"
          description: "Run promtool tsdb list and diff the latest Level 1 blocks before the next compaction window."

      - alert: PrometheusTSDBHeadSeriesJump
        expr: |
          prometheus_tsdb_head_series > 100000
          and
          prometheus_tsdb_head_series > 1.5 * (prometheus_tsdb_head_series offset 2h)
        for: 15m
        labels:
          severity: warning
        annotations:
          summary: "Head active series jumped >50% vs 2 hours ago on {{ $labels.instance }}"
          description: "Current head series: {{ $value }}. Snapshot and diff the last two Level 1 TSDB blocks."

      - alert: PrometheusTSDBHighSeriesChurn
        expr: rate(prometheus_tsdb_head_series_created_total[15m]) > 500
        for: 15m
        labels:
          severity: warning
        annotations:
          summary: "High TSDB series creation churn on {{ $labels.instance }}"
          description: "Sustained series churn ({{ $value | humanize }}/s) degrades chunk compression and risks compaction OOM."

      - alert: PrometheusTSDBSymbolTableLarge
        expr: prometheus_tsdb_symbol_table_size_bytes > 536870912
        for: 15m
        labels:
          severity: warning
        annotations:
          summary: "TSDB loaded symbol table exceeds 512 MiB on {{ $labels.instance }}"
          description: "Inspect Label names with highest cumulative label value length in promtool tsdb analyze."
```

### Routing TSDB Health Alerts and Long-Term Telemetry to OneUptime

When Prometheus itself is under memory pressure or OOM-looping during compaction, relying solely on dashboards hosted on the same Prometheus instance is risky. Two patterns keep your on-call team blind-spot-free:

- Forward Alertmanager notifications directly to [OneUptime via the Prometheus Alertmanager webhook integration](https://oneuptime.com/docs/en/integrations/prometheus-alertmanager) so `PrometheusTSDBCompactionsFailed` and `PrometheusTSDBHeadSeriesJump` trigger on-call paging and incident timelines even if local Grafana queries time out.
- Remote-write Prometheus's own TSDB health metrics (`prometheus_tsdb_*`, `process_resident_memory_bytes`) to [OneUptime's Prometheus-compatible remote write endpoint](https://oneuptime.com/docs/en/telemetry/compatible-endpoints) and query them with [PromQL in OneUptime](https://oneuptime.com/docs/en/telemetry/promql) to keep a durable external baseline of head series and churn trends across restarts.

To catch unbounded labels earlier in CI/CD before they ever touch a production TSDB block, pair this post-deployment workflow with [Catch Metric Cardinality Regressions Before a Kubernetes Rollout](https://oneuptime.com/blog/post/2026-11-30-how-to-catch-cardinality-regressions-in-a-metrics-endpoint-before-a-kubernetes-rollout/view) and [How to Distinguish Prometheus Series Churn from a Large Stable Active-Series Set](https://oneuptime.com/blog/post/2026-11-30-how-to-distinguish-prometheus-series-churn-from-a-large-stable-active-series-set/view).

## Quick Incident Triage Checklist

1. **Do not trust `/api/v1/status/tsdb` alone after a restart or compaction error** - it only reflects the volatile Head block.
2. **Take a zero-copy snapshot (`POST /api/v1/admin/tsdb/snapshot?skip_head=true`)** or copy/symlink just the two target block ULIDs into a **writable** working directory (so `OpenDBReadOnly` can create `tmp_dbro_sandbox*`).
3. **Verify `compaction.level` and block duration in `meta.json`** - always compare Level 1 (2h) vs Level 1 (2h), or Level 2 (6h) vs Level 2 (6h).
4. **Run `diff_tsdb_blocks.py` with `--limit=100`** (and `--extended` if you suspect short-lived pod churn), then narrow down with `--match='{job="..."}'`.
5. **Correlate Block B's `minTime`/`maxTime` with `kubectl rollout history`**, apply safe containment (`action: drop` or rollback, avoiding blind `labeldrop` collisions), delete the temporary snapshot, and verify the next Level 1 block returns to baseline.

## References

- [Prometheus `promtool` Official Documentation](https://prometheus.io/docs/prometheus/latest/command-line/promtool/)
- [Prometheus Storage & TSDB Internals Documentation](https://prometheus.io/docs/prometheus/latest/storage/)
- [Prometheus HTTP API Documentation (`/api/v1/status/tsdb`, `/api/v1/admin/tsdb/snapshot`)](https://prometheus.io/docs/prometheus/latest/querying/api/)
- [Prometheus `v3.16.0` Source: `cmd/promtool/tsdb.go`](https://github.com/prometheus/prometheus/blob/v3.16.0/cmd/promtool/tsdb.go)
- [Prometheus `v3.16.0` Source: `tsdb/index/index.go`](https://github.com/prometheus/prometheus/blob/v3.16.0/tsdb/index/index.go)
- [Prometheus `v3.16.0` Source: `tsdb/compact.go`](https://github.com/prometheus/prometheus/blob/v3.16.0/tsdb/compact.go)
- [Prometheus `v3.16.0` Source: `tsdb/block.go`](https://github.com/prometheus/prometheus/blob/v3.16.0/tsdb/block.go)
- [Prometheus `v3.16.0` Source: `tsdb/db.go`](https://github.com/prometheus/prometheus/blob/v3.16.0/tsdb/db.go)
- [Prometheus `v3.16.0` Source: `web/api/v1/api.go`](https://github.com/prometheus/prometheus/blob/v3.16.0/web/api/v1/api.go)
