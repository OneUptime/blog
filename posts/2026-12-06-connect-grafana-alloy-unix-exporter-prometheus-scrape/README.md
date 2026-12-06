# How to Connect Grafana Alloy Unix Exporter to a Prometheus Scrape Pipeline

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Grafana Alloy, Prometheus, Node Exporter, OpenTelemetry, Observability

Description: Wire Grafana Alloy prometheus.exporter.unix targets into prometheus.scrape, discovery.relabel, remote_write, and OTLP pipelines without silent metric drops.

You add `prometheus.exporter.unix "host" {}` to your Grafana Alloy configuration, run `alloy validate`, restart the agent, and confirm the component shows as healthy in the Alloy UI. Then you open Prometheus, Grafana, or OneUptime to query `node_cpu_seconds_total` or `node_memory_MemAvailable_bytes`, and nothing is there.

This happens because `prometheus.exporter.unix` does not scrape itself and does not push metrics anywhere. It embeds Prometheus `node_exporter` inside the Alloy process, registers a `/metrics` HTTP handler on Alloy's built-in HTTP service (reached over Alloy's in-memory listener during local scrapes), and exports a target list via `.targets`. Until you wire that `.targets` attribute into a `prometheus.scrape` component and connect `forward_to` to a downstream receiver (`prometheus.remote_write` or `otelcol.receiver.prometheus`), Alloy produces zero scraped samples.

This guide walks through how `prometheus.exporter.unix` constructs targets under the hood, how to wire minimal and production relabeled pipelines, how to avoid silent traps like `job_name` overrides and `labelkeep` drops, how to run it inside Docker or clustered Alloy deployments, and how to forward those host metrics to Prometheus or OneUptime. All Alloy syntax, runtime errors, component API payloads, and end-to-end delivery checks below were verified against Grafana Alloy `v1.22.0`.

## How `prometheus.exporter.unix` Works Under the Hood

A standalone `node_exporter` binary opens a TCP port (typically `:9100`) and waits for an external Prometheus server to pull from it. In Grafana Alloy, [`prometheus.exporter.unix`](https://grafana.com/docs/alloy/latest/reference/components/prometheus/prometheus.exporter.unix/) runs the same `node_exporter` collectors in-process without binding an extra network port.

In the upstream Alloy `v1.22.0` implementation ([`exporter.go`](https://github.com/grafana/alloy/blob/v1.22.0/internal/component/prometheus/exporter/exporter.go) and [`unix.go`](https://github.com/grafana/alloy/blob/v1.22.0/internal/component/prometheus/exporter/unix/unix.go)), instantiating `prometheus.exporter.unix "host" {}` does two things:

1. **Registers an internal HTTP metrics handler** on Alloy's HTTP service ([`http.go`](https://github.com/grafana/alloy/blob/v1.22.0/internal/service/http/http.go)) at `/api/v0/component/prometheus.exporter.unix.host/metrics`.
2. **Exports a single `targets` attribute** (`list(map(string))`) pointing `__address__` to Alloy's in-memory listener (`alloy.internal:12345` by default, controlled by `--server.http.memory-addr` in [`cmd_run.go`](https://github.com/grafana/alloy/blob/v1.22.0/internal/alloycli/cmd_run.go)).

When you declare only the exporter block:

```alloy
prometheus.exporter.unix "host" { }
```

`alloy validate` exits `0`, and `/api/v0/web/components/prometheus.exporter.unix.host` reports `"state": "healthy"`. You can even fetch live `node_*` metrics manually from Alloy's HTTP server with `curl http://127.0.0.1:12345/api/v0/component/prometheus.exporter.unix.host/metrics`. However, the component's `referencedBy` and `dataFlowEdgesTo` arrays are empty, so nothing ever scrapes it:

```mermaid
flowchart LR
    subgraph Broken["Broken: Exporter Declared Alone"]
        direction LR
        E1["prometheus.exporter.unix.host"] -.->|"exports .targets (referencedBy = [])"| Void["No consumer: 0 scrapes, 0 samples"]
    end

    subgraph Working["Working: Complete Scrape and Forward Pipeline"]
        direction LR
        E2["prometheus.exporter.unix.host"] -->|".targets"| R["discovery.relabel.host (optional)"]
        R -->|".output"| S["prometheus.scrape.host"]
        S -->|"forward_to (.receiver)"| RW["prometheus.remote_write"]
        S -->|"forward_to (.receiver)"| OTel["otelcol.receiver.prometheus -> otlphttp"]
    end
```

### Default Target Labels Exported by `prometheus.exporter.unix`

Inspecting `/api/v0/web/components/prometheus.exporter.unix.host` on a running Alloy `v1.22.0` instance shows the exact 7 labels present in `prometheus.exporter.unix.host.targets`:

| Label | Default Value | Retained on Scraped Series? | Purpose |
| --- | --- | --- | --- |
| `__address__` | `alloy.internal:12345` | No (internal) | Virtual address intercepted by Alloy's in-memory `DialFunc` |
| `__scheme__` | `http` | No (internal) | Scheme used for the internal HTTP scrape request |
| `__metrics_path__` | `/api/v0/component/prometheus.exporter.unix.<LABEL>/metrics` | No (internal) | Route to the component's embedded `node_exporter` handler |
| `job` | `integrations/unix` | Yes | Pre-populated Prometheus `job` label for the Unix integration |
| `instance` | Host machine hostname | Yes | Derived from `$HOSTNAME` (falling back to `os.Hostname()`) via `HostNameInstanceKey()` |
| `__meta_component_name` | `prometheus.exporter.unix` | No (internal) | Component type metadata available to `discovery.relabel` |
| `__meta_component_id` | `prometheus.exporter.unix.<LABEL>` | No (internal) | Full component ID available to `discovery.relabel` |

Every label prefixed with `__` is stripped by Prometheus after target discovery and before metrics are stored, while `job` and `instance` are attached to every scraped sample. That pre-populated `job = "integrations/unix"` label has an important side effect on `prometheus.scrape` that we will unpack in the relabeling section.

## Minimal Working Pipeline: Exporter to Scrape to Remote Write

To collect and ship host metrics, connect three components in sequence:

1. `prometheus.exporter.unix` creates the embedded `node_exporter` target.
2. [`prometheus.scrape`](https://grafana.com/docs/alloy/latest/reference/components/prometheus/prometheus.scrape/) pulls metrics from `prometheus.exporter.unix.<LABEL>.targets` on a schedule.
3. [`prometheus.remote_write`](https://grafana.com/docs/alloy/latest/reference/components/prometheus/prometheus.remote_write/) buffers samples in a local Write-Ahead Log (WAL) and ships Snappy-compressed Protobuf batches to your remote write endpoint.

```alloy
prometheus.exporter.unix "host" {
	include_exporter_metrics = false
}

prometheus.scrape "host" {
	targets         = prometheus.exporter.unix.host.targets
	scrape_interval = "15s"
	scrape_timeout  = "10s"
	forward_to      = [prometheus.remote_write.prometheus.receiver]
}

prometheus.remote_write "prometheus" {
	endpoint {
		url = "http://prometheus.internal:9090/api/v1/write"
	}
}
```

### How the In-Memory Scrape Executes

When `prometheus.scrape` initializes ([`scrape.go`](https://github.com/grafana/alloy/blob/v1.22.0/internal/component/prometheus/scrape/scrape.go)), it passes `httpData.DialFunc` into Prometheus's `scrape.Manager`. Whenever a target's `__address__` matches `--server.http.memory-addr` (`alloy.internal:12345`), `DialFunc` bypasses TCP sockets and connects directly through Alloy's in-memory `memconn` listener:

```mermaid
sequenceDiagram
    participant Scrape as prometheus.scrape.host
    participant Dial as http.Data.DialFunc
    participant Mem as In-Memory Listener (alloy.internal:12345)
    participant Unix as prometheus.exporter.unix.host
    participant RW as prometheus.remote_write.prometheus
    participant Backend as Remote Write Backend

    Note over Scrape: Every scrape_interval (15s)
    Scrape->>Dial: Dial("tcp", "alloy.internal:12345")
    Dial->>Mem: memLis.DialContext(ctx) (no TCP socket)
    Mem->>Unix: GET /api/v0/component/prometheus.exporter.unix.host/metrics
    Unix-->>Scrape: 200 OK (Prometheus exposition text: node_* series)
    Scrape->>RW: Append samples via storage.AppendableV2
    Note over RW: Persist to local WAL, batch, Snappy-compress
    RW->>Backend: POST /api/v1/write (Snappy Protobuf)
```

### Component Wiring Quick Reference

Most Alloy configuration errors happen by referencing a component block itself instead of its exported field, or by confusing `.targets` with `.output` and `.receiver` with `.input`. Keep this wiring map handy:

| Component | Key Input Attribute | Exported Field to Reference | Runtime Value / Capsule Type |
| --- | --- | --- | --- |
| `prometheus.exporter.unix.<LABEL>` | Collector flags / paths | `.targets` | `list(map(string))` |
| `discovery.relabel.<LABEL>` | `targets` | `.output` | `list(map(string))` |
| `prometheus.scrape.<LABEL>` | `targets`, `forward_to` | *(none; forwards via `forward_to`)* | Expects `list(map(string))` and `list(storage.AppendableV2)` |
| `prometheus.relabel.<LABEL>` | `forward_to` | `.receiver` | `capsule("storage.AppendableV2")` |
| `prometheus.remote_write.<LABEL>` | `endpoint` blocks | `.receiver` | `capsule("storage.AppendableV2")` |
| `otelcol.receiver.prometheus.<LABEL>` | `output.metrics` | `.receiver` | `capsule("storage.AppendableV2")` |
| `otelcol.processor.batch.<LABEL>` | `output.metrics` | `.input` | `capsule("otelcol.Consumer")` |
| `otelcol.auth.headers.<LABEL>` | `header` blocks | `.handler` | `capsule("auth.Handler")` |
| `otelcol.exporter.otlphttp.<LABEL>` | `client` block | `.input` | `capsule("otelcol.Consumer")` |

## Rewriting `job`, `instance`, and Host Metadata with `discovery.relabel`

Before putting a scrape pipeline into production, two labeling surprises regularly trip up teams migrating from standalone `node_exporter`.

### Why `job_name` on `prometheus.scrape` Does Not Overwrite `integrations/unix`

It is natural to write `job_name = "node-exporter"` inside `prometheus.scrape` and expect scraped metrics to carry `job="node-exporter"`. In practice, **the scraped samples still arrive with `job="integrations/unix"`**.

Here is the decoded target entry that Alloy `v1.22.0` reports in `debugInfo` for `/api/v0/web/components/prometheus.scrape.with_job_name` (flattened from Alloy's syntax-tree JSON payload; the Alloy UI renders the same fields as a `target { ... }` block) when `job_name = "custom-node-job"` is set directly on `prometheus.scrape` without `discovery.relabel`:

```json
{
  "job": "custom-node-job",
  "url": "http://alloy.internal:12345/api/v0/component/prometheus.exporter.unix.host/metrics",
  "health": "up",
  "labels": {
    "instance": "web-01.internal",
    "job": "integrations/unix"
  }
}
```

Prometheus's scrape manager only injects `job_name` as the `job` label when the target does not already define a `job` label. Because `prometheus.exporter.unix` already attaches `"job" = "integrations/unix"` in its exported target map, you must rewrite `job` using [`discovery.relabel`](https://grafana.com/docs/alloy/latest/reference/components/discovery/discovery.relabel/) before scraping (or post-scrape with [`prometheus.relabel`](https://grafana.com/docs/alloy/latest/reference/components/prometheus/prometheus.relabel/)).

### Production Pipeline with `discovery.relabel` and `prometheus.relabel`

Use `discovery.relabel` to standardize target-level identity (`job`, `instance`, `env`, `role`) before scraping, and use `prometheus.relabel` after scraping to filter out high-cardinality or unused `node_*` metrics before they hit the WAL:

```alloy
prometheus.exporter.unix "host" {
	include_exporter_metrics = false
	disable_collectors       = ["mdadm", "ipvs", "infiniband"]
}

discovery.relabel "host" {
	targets = prometheus.exporter.unix.host.targets

	// Overwrite the default "integrations/unix" job label.
	rule {
		target_label = "job"
		replacement  = "node-exporter"
	}

	// Pin a stable instance label using Alloy's built-in hostname constant.
	rule {
		target_label = "instance"
		replacement  = constants.hostname
	}

	// Attach environment and role labels from environment variables.
	rule {
		target_label = "env"
		replacement  = sys.env("DEPLOY_ENV")
	}

	rule {
		target_label = "role"
		replacement  = sys.env("HOST_ROLE")
	}
}

prometheus.scrape "host" {
	targets         = discovery.relabel.host.output
	scrape_interval = "15s"
	scrape_timeout  = "10s"
	forward_to      = [prometheus.relabel.host_metrics.receiver]
}

prometheus.relabel "host_metrics" {
	forward_to = [prometheus.remote_write.prometheus.receiver]

	// Keep core host capacity metrics and drop high-cardinality noise.
	rule {
		source_labels = ["__name__"]
		regex         = "(up|node_cpu_seconds_total|node_memory_.*|node_filesystem_.*|node_disk_.*|node_network_.*|node_load.*|node_boot_time_seconds|node_uname_info)"
		action        = "keep"
	}
}

prometheus.remote_write "prometheus" {
	endpoint {
		url = "http://prometheus.internal:9090/api/v1/write"
	}
}
```

### Understanding the Relabeling Boundary and the Silent `labelkeep` Trap

Understanding what happens **before** versus **after** `prometheus.scrape` prevents the sneakiest silent failure in Alloy pipelines:

```mermaid
flowchart TD
    T0["Exported Target: __address__, __scheme__, __metrics_path__, job='integrations/unix', instance='host'"] --> DR["discovery.relabel (Pre-Scrape Target Labels)"]
    DR --> Check{"Which internal labels survived?"}
    Check -->|"__address__ stripped (e.g., labelkeep omits __*)"| Drop["Silent drop: targets_gauge = 1, active debugInfo = [], 0 scrapes"]
    Check -->|"__address__ kept, __metrics_path__ stripped"| Wrong["Wrong endpoint: scrapes Alloy /metrics (health='up') instead of node_exporter"]
    Check -->|"Both __address__ and __metrics_path__ preserved"| Scrape["prometheus.scrape fetches /api/v0/component/.../metrics and strips __* labels"]
    Scrape --> PR["prometheus.relabel (Post-Scrape Metric Series)"]
    PR --> Out["Final series: node_cpu_seconds_total with job, instance, env, role"]
```

If you put a `labelkeep` rule inside `discovery.relabel` without preserving internal `__.*` labels:

```alloy
// BROKEN: strips __address__, __scheme__, and __metrics_path__!
discovery.relabel "broken_labelkeep" {
	targets = prometheus.exporter.unix.host.targets

	rule {
		action = "labelkeep"
		regex  = "instance|job"
	}
}
```

Alloy `v1.22.0` will validate cleanly, start healthy, and even report `prometheus_scrape_targets_gauge = 1`. Yet the target has no `__address__`, so Prometheus's scrape manager silently drops it and `debugInfo` on `prometheus.scrape` becomes `[]`. Even worse, if you keep `__address__` but strip `__metrics_path__`, Prometheus defaults to `/metrics` on `alloy.internal:12345` and scrapes Alloy's own internal process metrics instead of `node_exporter`.

Always either include `__.*` in pre-scrape `labelkeep` regexes (`regex = "instance|job|env|role|__.*"`) or keep `discovery.relabel` focused on `replace` rules and perform metric filtering in `prometheus.relabel`.

### Combining Unix Exporter Targets with Other Scrape Targets

You can pass `prometheus.exporter.unix` targets alongside other static or discovered targets into a single `prometheus.scrape` block by using [`array.concat`](https://grafana.com/docs/alloy/latest/reference/stdlib/array/):

```alloy
prometheus.exporter.unix "host" { }

discovery.relabel "host" {
	targets = prometheus.exporter.unix.host.targets

	rule {
		target_label = "job"
		replacement  = "node-exporter"
	}
}

prometheus.scrape "infra" {
	targets = array.concat(
		discovery.relabel.host.output,
		[{
			"__address__" = "127.0.0.1:12345",
			"job"         = "alloy",
			"instance"    = constants.hostname,
		}],
	)
	scrape_interval = "15s"
	forward_to      = [prometheus.remote_write.prometheus.receiver]
}

prometheus.remote_write "prometheus" {
	endpoint {
		url = "http://prometheus.internal:9090/api/v1/write"
	}
}
```

## Running Embedded Unix Exporter in Docker, Kubernetes, and Clustered Alloy

On a bare-metal or VM Linux host (see [How to Set Up Grafana Alloy (Agent) on Ubuntu](https://oneuptime.com/blog/post/2026-03-02-how-to-set-up-grafana-alloy-agent-on-ubuntu/view)), `prometheus.exporter.unix` reads `/proc`, `/sys`, `/`, and `/run/udev/data` directly. Inside a Docker container or Kubernetes DaemonSet pod, those default paths point to the container's own namespaces rather than the underlying host.

### Mounting Host Filesystems in Containers

Configure `procfs_path`, `sysfs_path`, `rootfs_path`, and `udev_data_path` to point to read-only bind mounts of the host filesystems, and exclude Docker/containerd overlay paths in the `filesystem` block (verified against `config.go` defaults in Alloy `v1.22.0`; Linux container mount execution should be tested in your target Linux runtime):

```alloy
prometheus.exporter.unix "host" {
	procfs_path    = "/host/proc"
	sysfs_path     = "/host/sys"
	rootfs_path    = "/host/root"
	udev_data_path = "/host/run/udev/data"

	filesystem {
		mount_points_exclude = "^/(dev|proc|run/credentials/.+|sys|var/lib/docker/.+|var/lib/containerd/.+)($|/)"
		fs_types_exclude     = "^(autofs|binfmt_misc|bpf|cgroup2?|configfs|debugfs|devpts|devtmpfs|fusectl|hugetlbfs|iso9660|mqueue|nsfs|overlay|proc|procfs|pstore|rpc_pipefs|securityfs|selinuxfs|squashfs|sysfs|tracefs)$"
	}
}

discovery.relabel "host" {
	targets = prometheus.exporter.unix.host.targets

	rule {
		target_label = "instance"
		replacement  = sys.env("HOST_NAME")
	}

	rule {
		target_label = "job"
		replacement  = "node-exporter"
	}
}

prometheus.scrape "host" {
	targets         = discovery.relabel.host.output
	scrape_interval = "15s"

	// Keep clustering disabled for local node_exporter targets so every node scrapes itself.
	clustering {
		enabled = false
	}

	forward_to = [prometheus.remote_write.prometheus.receiver]
}

prometheus.remote_write "prometheus" {
	endpoint {
		url = "http://prometheus.internal:9090/api/v1/write"
	}
}
```

Launch the container with host PID/network namespaces and read-only bind mounts (using `rslave` mount propagation on `/host/root` so host mount changes are visible without leaking mounts back):

```bash
docker run -d --name alloy \
  --pid=host \
  --net=host \
  -e HOST_NAME="$(hostname)" \
  -v /etc/alloy/config.alloy:/etc/alloy/config.alloy:ro \
  -v /:/host/root:ro,rslave \
  -v /proc:/host/proc:ro \
  -v /sys:/host/sys:ro \
  -v /run/udev/data:/host/run/udev/data:ro \
  grafana/alloy:v1.22.0 \
  run --server.http.listen-addr=127.0.0.1:12345 --storage.path=/var/lib/alloy/data /etc/alloy/config.alloy
```

In Kubernetes DaemonSets, pass `spec.nodeName` via the Downward API into `HOST_NAME` so `instance` identifies the Kubernetes node rather than the ephemeral Alloy pod name.

### Why You Should Disable Clustering on the Local Unix Scrape Job

Grafana Alloy's clustering distributes scrape targets across cluster peers using consistent hashing on target labels. Because `prometheus.exporter.unix` sets `instance` to the local machine's hostname and points `__address__` at each pod's own in-memory `alloy.internal:12345` listener, turning on `clustering { enabled = true }` causes peers to hash different target sets and can cause nodes to skip scraping their own local exporter. Always isolate `prometheus.exporter.unix` in a dedicated `prometheus.scrape` component with `clustering { enabled = false }`, even if other `prometheus.scrape` components in the same config file use clustering for shared Kubernetes service discovery.

## Forwarding Embedded Unix Metrics to OneUptime (Remote Write or OTLP)

Once your `prometheus.scrape` component is collecting `node_*` metrics, you can forward them to [OneUptime](https://oneuptime.com/) through either of two verified ingestion paths depending on your architecture.

### Option A: Direct Prometheus Remote Write (Simplest)

OneUptime natively accepts Prometheus Remote Write 1.0 and 2.0 payloads at `https://oneuptime.com/telemetry/prometheus/api/v1/write` (see [OneUptime Compatible Endpoints documentation](https://oneuptime.com/docs/en/telemetry/compatible-endpoints)). This requires zero protocol translation and preserves the WAL durability of `prometheus.remote_write`:

```alloy
prometheus.exporter.unix "host" { }

discovery.relabel "host" {
	targets = prometheus.exporter.unix.host.targets

	rule {
		target_label = "job"
		replacement  = "node-exporter"
	}

	rule {
		target_label = "instance"
		replacement  = constants.hostname
	}
}

prometheus.scrape "host" {
	targets         = discovery.relabel.host.output
	scrape_interval = "30s"
	forward_to      = [prometheus.remote_write.oneuptime.receiver]
}

prometheus.remote_write "oneuptime" {
	endpoint {
		url          = "https://oneuptime.com/telemetry/prometheus/api/v1/write"
		bearer_token = sys.env("ONEUPTIME_TELEMETRY_KEY")
	}
}
```

If you want Remote Write 2.0 (which transmits metric type, unit, and help metadata inline), add `protobuf_message = "io.prometheus.write.v2.Request"` inside the `endpoint` block and start Alloy with `--stability.level=experimental` (required by Alloy `v1.22.0` to enable Remote Write 2.0).

### Option B: Bridge to OpenTelemetry OTLP (and Optional Dual Fan-Out)

If your Alloy agent already runs an OpenTelemetry pipeline (`otelcol.processor.*` for resource enrichment, attribute filtering, or shared batching) or you want to fan out metrics to both a local Prometheus server and OneUptime's [OpenTelemetry OTLP endpoint](https://oneuptime.com/docs/en/telemetry/open-telemetry), bridge the Prometheus scrape output with [`otelcol.receiver.prometheus`](https://grafana.com/docs/alloy/latest/reference/components/otelcol/otelcol.receiver.prometheus/).

Because `prometheus.scrape` requires receivers of type `storage.AppendableV2`, you **cannot** pass `otelcol.exporter.otlphttp.*.input` (type `otelcol.Consumer`) directly into `forward_to`. Placing `otelcol.receiver.prometheus` in between converts Prometheus samples to OTLP metrics, batches them with `otelcol.processor.batch`, and ships them via [`otelcol.exporter.otlphttp`](https://grafana.com/docs/alloy/latest/reference/components/otelcol/otelcol.exporter.otlphttp/) authenticated by [`otelcol.auth.headers`](https://grafana.com/docs/alloy/latest/reference/components/otelcol/otelcol.auth.headers/):

```alloy
prometheus.exporter.unix "host" { }

discovery.relabel "host" {
	targets = prometheus.exporter.unix.host.targets

	rule {
		target_label = "job"
		replacement  = "node-exporter"
	}

	rule {
		target_label = "instance"
		replacement  = constants.hostname
	}
}

prometheus.scrape "host" {
	targets         = discovery.relabel.host.output
	scrape_interval = "30s"
	forward_to      = [
		prometheus.remote_write.local_prom.receiver,
		otelcol.receiver.prometheus.oneuptime.receiver,
	]
}

prometheus.remote_write "local_prom" {
	endpoint {
		url = "http://prometheus.internal:9090/api/v1/write"
	}
}

otelcol.receiver.prometheus "oneuptime" {
	output {
		metrics = [otelcol.processor.batch.oneuptime.input]
	}
}

otelcol.processor.batch "oneuptime" {
	send_batch_size     = 2000
	send_batch_max_size = 3000
	timeout             = "5s"

	output {
		metrics = [otelcol.exporter.otlphttp.oneuptime.input]
	}
}

otelcol.auth.headers "oneuptime" {
	header {
		key   = "x-oneuptime-token"
		value = sys.env("ONEUPTIME_TELEMETRY_KEY")
	}
}

otelcol.exporter.otlphttp "oneuptime" {
	client {
		endpoint = "https://oneuptime.com/otlp"
		auth     = otelcol.auth.headers.oneuptime.handler
	}
}
```

Note that `otelcol.exporter.otlphttp` automatically appends `/v1/metrics` to `client.endpoint`, sending gzip-compressed Protobuf requests to `https://oneuptime.com/otlp/v1/metrics` with your `x-oneuptime-token` header.

### Comparing Remote Write vs. OTLP Forwarding

| Criteria | `prometheus.remote_write` | `otelcol.receiver.prometheus` + `otelcol.exporter.otlphttp` |
| --- | --- | --- |
| Wire protocol & compression | Prometheus Remote Write (`application/x-protobuf`, Snappy) | OTLP/HTTP (`application/x-protobuf`, Gzip) |
| Local disk durability | Built-in WAL (`--storage.path`) survives restarts and outages | In-memory `sending_queue` by default (optional persistent storage extension) |
| Component count | 1 downstream component | 3 to 4 components (receiver, batch processor, auth headers, exporter) |
| OneUptime endpoint | `https://oneuptime.com/telemetry/prometheus/api/v1/write` | `https://oneuptime.com/otlp` (posts to `/v1/metrics`) |
| Authentication | `bearer_token` (or `x-oneuptime-token` header) | `otelcol.auth.headers` setting `x-oneuptime-token` |
| Best fit | Pure metrics collection, intermittent networks, minimal config | Unified OTel pipelines sharing `otelcol.processor.*` with logs/traces |

## Diagnostic Workflow and Common Wiring Mistakes

When host metrics fail to appear in your backend, avoid guessing. Follow Alloy's dataflow graph from source to sink using this diagnostic decision tree:

```mermaid
flowchart TD
    Start["No node_* metrics in backend"] --> S1{"Does 'alloy validate' pass and 'alloy run' log 'Alloy is running'?"}
    S1 -->|"No"| F1["Fix syntax or runtime capsule/field type error from startup logs"]
    S1 -->|"Yes"| S2{"Does curl /api/v0/component/prometheus.exporter.unix.LABEL/metrics return node_* lines?"}
    S2 -->|"No"| F2["Fix collector flags, container mounts (/host/proc, /host/sys), or OS permissions"]
    S2 -->|"Yes"| S3{"Is referencedBy non-empty on prometheus.exporter.unix.LABEL?"}
    S3 -->|"No"| F3["Wire prometheus.exporter.unix.LABEL.targets into discovery.relabel or prometheus.scrape"]
    S3 -->|"Yes"| S4{"Does prometheus.scrape debugInfo show target with health='up'?"}
    S4 -->|"No (debugInfo is empty)"| F4["Wait ~5s for initial scrape sync, or check discovery.relabel for keep/labelkeep rules dropping __address__"]
    S4 -->|"No (health='down')"| F5["Read last_error in debugInfo (timeout, wrong __metrics_path__, auth/TLS)"]
    S4 -->|"Yes"| S5{"Are prometheus_remote_storage_samples_total or otelcol_exporter_sent_metric_points_total rising?"}
    S5 -->|"No"| F6["Check Alloy logs for HTTP 401/403/404, DNS/firewall blocks, or prometheus.relabel drop rules"]
    S5 -->|"Yes"| Done["Samples delivered: verify target url (/api/v0/component/...) plus job/instance filters and time range in backend"]
```

### Common Wiring Mistakes Verified Against Alloy `v1.22.0`

Notice an important nuance we verified during live testing: [`alloy validate`](https://grafana.com/docs/alloy/latest/reference/cli/validate/) checks syntax, block structure, and required attributes, **not** runtime expression evaluation or component export field types. Mistakes 2 through 5 below pass `alloy validate` with exit code `0` and only fail when `alloy run` evaluates the component graph.

| # | Mistake | `alloy validate` | `alloy run` / Runtime Symptom | Exact Fix |
| --- | --- | --- | --- | --- |
| 1 | Declaring `prometheus.exporter.unix` alone | Passes (`0`) | Healthy component, `referencedBy = []`, zero scrapes | Add `prometheus.scrape` consuming `.targets` and `forward_to` |
| 2 | `targets = prometheus.exporter.unix.host` (missing `.targets`) | Passes (`0`) | `prometheus.exporter.unix.host should be array, got object` | Append `.targets` |
| 3 | `targets = discovery.relabel.host.targets` (wrong export name) | Passes (`0`) | `field "targets" does not exist` | Reference `discovery.relabel.host.output` |
| 4 | `forward_to = [prometheus.remote_write.prom]` (missing `.receiver`) | Passes (`0`) | `prometheus.remote_write.prom should be capsule, got object` | Append `.receiver` |
| 5 | `forward_to = [otelcol.exporter.otlphttp.oneuptime.input]` | Passes (`0`) | `expected capsule("storage.AppendableV2"), got capsule("otelcol.Consumer")` | Insert `otelcol.receiver.prometheus` and reference its `.receiver` |
| 6 | Omitting `forward_to` on `prometheus.scrape` | Fails (`1`) | `missing required attribute "forward_to"` | Add `forward_to = [...]` |
| 7 | Setting `job_name` on `prometheus.scrape` to rename `integrations/unix` | Passes (`0`) | Target label stays `job="integrations/unix"` | Overwrite `job` in `discovery.relabel` |
| 8 | `discovery.relabel` `labelkeep` omitting `__.*` | Passes (`0`) | `targets_gauge = 1`, healthy, but `debugInfo = []` and 0 scrapes | Include `|__.*` in `labelkeep` or filter metrics in `prometheus.relabel` |

## End-to-End Verification Checklist

Run these five checks after deploying or editing your Alloy configuration (refer to the [Alloy troubleshooting guide](https://grafana.com/docs/alloy/latest/troubleshoot/debug/) and [`alloy fmt`](https://grafana.com/docs/alloy/latest/reference/cli/fmt/) reference for additional flags):

### 1. Format and Validate Static Syntax

```bash
alloy fmt --test /etc/alloy/config.alloy
alloy validate /etc/alloy/config.alloy
```

### 2. Verify the Exporter Serves Raw `node_*` Metrics Locally

```bash
curl -s http://127.0.0.1:12345/api/v0/component/prometheus.exporter.unix.host/metrics \
  | grep -E "^node_(uname_info|load1|boot_time_seconds|memory_)" \
  | head -n 10
```

Expected output includes live host samples such as `node_boot_time_seconds`, `node_load1`, and `node_uname_info`.

### 3. Verify Target Wiring and Active Scrape Health

Inspect the exporter's `referencedBy` array and the scraper's `debugInfo` via Alloy's local web API:

```bash
# Confirm the exporter is actually referenced by discovery.relabel or prometheus.scrape
curl -s http://127.0.0.1:12345/api/v0/web/components/prometheus.exporter.unix.host \
  | jq '{health: .health.state, referencedBy: .referencedBy, targets: .exports}'

# Confirm prometheus.scrape has an active target with health == "up" and the expected labels
# (wait ~5s after startup for the initial scrape manager sync to populate debugInfo)
curl -s http://127.0.0.1:12345/api/v0/web/components/prometheus.scrape.host \
  | jq '{
      health: .health.state,
      targets: [
        .debugInfo[]? | select(.name == "target") |
        .body | map({
          key: .name,
          value: (if .value.type == "object" then (.value.value | map({key: .key, value: .value.value}) | from_entries) else .value.value end)
        }) | from_entries
      ]
    }'
```

Look for `"health": "up"`, a target `url` pointing at `/api/v0/component/prometheus.exporter.unix.host/metrics`, a recent `last_scrape` timestamp, and your rewritten `job`, `instance`, `env`, and `role` labels in `targets`. You can also open `http://127.0.0.1:12345/graph` in a browser (via SSH port forwarding if remote) to visually confirm an unbroken edge from `prometheus.exporter.unix.host` to your sink component.

### 4. Verify Outbound Delivery Counters in Alloy's Own `/metrics`

```bash
curl -s http://127.0.0.1:12345/metrics \
  | grep -E "^(prometheus_scrape_targets_gauge|prometheus_remote_storage_samples_total|prometheus_remote_storage_samples_failed_total|otelcol_exporter_sent_metric_points_total|otelcol_exporter_send_failed_metric_points_total)"
```

Healthy pipelines show `prometheus_scrape_targets_gauge` at `1` (or more when concatenating targets) and steadily climbing `prometheus_remote_storage_samples_total` or `otelcol_exporter_sent_metric_points_total` with `0` failed samples.

### 5. Alert on Silent Host Disappearances

Once host metrics flow reliably, pair your `up == 0` scrape alerts with missing-sender detection so you know immediately if an Alloy agent stops running altogether. See [How to Alert on Hosts That Stop Sending Metrics Through Grafana Alloy](https://oneuptime.com/blog/post/2026-11-28-alloy-alert-hosts-stop-sending-metrics/view) for complete PromQL patterns.

## Summary

Connecting Grafana Alloy's embedded Unix exporter to a Prometheus or OpenTelemetry backend comes down to treating `prometheus.exporter.unix` as a target producer rather than a push agent:

- **Wire the full chain:** pass `prometheus.exporter.unix.<LABEL>.targets` into `discovery.relabel.<LABEL>` (consuming `.output`) and then into `prometheus.scrape.<LABEL>` with a valid `forward_to` receiver list.
- **Relabel before scraping to change `job`:** `prometheus.exporter.unix` pre-populates `job="integrations/unix"`, so `prometheus.scrape.job_name` alone will not override it.
- **Preserve internal `__.*` labels pre-scrape:** never drop `__address__` or `__metrics_path__` inside `discovery.relabel`, and keep metric series filtering in `prometheus.relabel`.
- **Handle containers and clusters intentionally:** bind-mount host `/proc`, `/sys`, and `/` read-only when running in Docker or Kubernetes, and keep `clustering { enabled = false }` on the local host scraper.
- **Choose your sink cleanly:** forward directly via `prometheus.remote_write` (supported natively by Prometheus, Mimir, and OneUptime's compatible endpoint) or bridge through `otelcol.receiver.prometheus` when sending to an OTLP pipeline.
