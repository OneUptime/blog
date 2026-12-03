# How to Start an OpAMP-Managed Collector When the Server Is Down on First Boot

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OpAMP, OpenTelemetry Collector, Reliability, Observability

Description: Use startup_fallback_configs in the OpAMP Supervisor so a brand-new Collector still collects telemetry when the control plane is unreachable on first boot.

You bake the [OpAMP Supervisor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.166.0/cmd/opampsupervisor) and the Collector into a VM image, a container, or a Kubernetes DaemonSet. The Supervisor config only points at your OpAMP server. Everything else (receivers, pipelines, exporters) comes from the server as remote config.

Then a new node boots while the OpAMP server is down, or a firewall rule is not open yet. The Supervisor log fills up with this:

```text
{"level":"error","logger":"supervisor","msg":"Failed to connect to the OpAMP server","error":"dial tcp 127.0.0.1:4321: connect: connection refused"}
{"level":"error","logger":"supervisor.opamp-client","msg":"Connection failed (dial tcp 127.0.0.1:4321: connect: connection refused), will retry."}
```

A Collector process is running, but nothing is listening on 4317 or 4318. Applications on that host get connection refused, and you lose telemetry from exactly the moment you most want it: a fresh node during an incident.

This post explains what the Collector actually runs before the server is reachable, how to fix the first-boot gap with `agent::startup_fallback_configs`, and the edge cases where the fallback does not kick in. Everything below was run locally with the official **v0.166.0** release binaries of `opampsupervisor` and `otelcol-contrib`, against a small test OpAMP server built with [opamp-go](https://github.com/open-telemetry/opamp-go) v0.25.0 (the version the Supervisor pins). The Supervisor is **alpha**, so re-check this when you upgrade.

## What the Collector Runs While the Server Is Unreachable

When the Supervisor starts, it bootstraps the Collector, starts its OpAMP client, and then builds the first config the Collector will run. The OpAMP client connects in the background, so the Collector starts whether or not the server answers.

What that first config contains depends on what is already on disk in `storage::directory`. Without a fallback, a first boot with an empty `agent::config_files` produced this `effective.yaml` (trimmed):

```yaml
extensions:
    opamp:
        instance_uid: 01a23b18-e7fa-71f0-a101-a416d7cb56da
        server:
            ws:
                endpoint: ws://127.0.0.1:64001/v1/opamp
service:
    extensions:
        - opamp
    telemetry:
        resource:
            attributes:
                - name: service.name
                  value: otelcol-contrib
```

And the Collector was started with the `service.AllowNoPipelines` feature gate:

```text
otelcol-contrib --config .../effective.yaml --feature-gates service.AllowNoPipelines
```

So the process is up, the injected `opamp` extension talks to the Supervisor, but there are no receivers and no pipelines. The [Supervisor specification](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/specification/README.md#operation-when-opamp-server-is-unavailable) describes this case as "the collector does not run". In practice on v0.166.0, when the Collector supports `service.AllowNoPipelines` (as `otelcol-contrib` v0.166.0 does), it starts with no pipelines; on Collectors without that gate, the Supervisor injects a built-in `nop` pipeline instead. Either way, the process runs and collects nothing, so your telemetry is gone.

This is the problem reported in [issue #44368](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/44368). It was closed by the `startup_fallback_configs` feature, which shipped in **v0.154.0**. A follow-up fix in **v0.157.0** passes `agent::args` to the fallback validation step, so feature gates are honored.

## How the Supervisor Decides What to Run at Startup

The decision lives in [`loadAndWriteInitialMergedConfig`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L1561-L1590). The fallback is used only when **all** of these are true:

- the Supervisor has not connected to the OpAMP server yet in this process
- no agent config state has been composed yet in this process
- `agent::startup_fallback_configs` is set
- there is no `last_recv_remote_config.dat` in the storage directory (this check only applies when `accepts_remote_config` is enabled)

Otherwise the Supervisor merges `agent::config_files` with the last received remote config, if there is one.

```mermaid
flowchart TD
    A["Supervisor starts"] --> B{"Connected to OpAMP server yet?"}
    B -->|yes| D["config_files + last received remote config, if any"]
    B -->|no| C{"startup_fallback_configs set?"}
    C -->|no| D
    C -->|yes| E{"last_recv_remote_config.dat on disk?"}
    E -->|yes| D
    E -->|no| F["fallback files + opamp extension + own telemetry"]
```

Here is the same thing as a table, with what I saw in each case:

| Situation at Supervisor start | Without fallback | With `startup_fallback_configs` |
|---|---|---|
| First boot, server unreachable, empty `config_files` | Collector runs with no pipelines | Collector runs the fallback config |
| First boot, server unreachable, `config_files` with pipelines | Collector runs `config_files` | Collector runs the fallback config (not merged with `config_files`) |
| Restart, server unreachable, remote config persisted | Last received remote config + `config_files` | Same, fallback is skipped |
| Restart, server unreachable, persisted remote config was empty | Collector not started | Collector not started, fallback is skipped |
| Server reachable | `config_files` + remote config | `config_files` + remote config |

## The Fix: Add a Startup Fallback Config

Configure a standalone fallback Collector config, reference it from the Supervisor config, and let startup validation verify it before deployment.

### Step 1: Write a standalone fallback config

The fallback must be a complete Collector config on its own. The [v0.166.0 README](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/README.md#startup-fallback-configuration) is explicit that it is **not** merged with `agent::config_files`. The Supervisor adds the `opamp` extension and its own telemetry settings for you, so do not add an `opamp` extension yourself.

Keep it boring: accept OTLP from local apps and ship it to a backend you trust. This example sends to [OneUptime's OTLP endpoint](https://oneuptime.com/docs/telemetry/open-telemetry), which takes the ingestion key in the `x-oneuptime-token` header:

```yaml
# /etc/otelcol/fallback.yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 127.0.0.1:4317
      http:
        endpoint: 127.0.0.1:4318

processors:
  memory_limiter:
    check_interval: 1s
    limit_percentage: 80
    spike_limit_percentage: 20
  batch: {}

exporters:
  otlp_http/oneuptime:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: ${env:ONEUPTIME_TOKEN}

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp_http/oneuptime]
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp_http/oneuptime]
    logs:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp_http/oneuptime]
```

`otlp_http` is the exporter name listed by `otelcol-contrib components` in 0.166.0 (the older alias `otlphttp` shown in some docs also validates). Use the same receiver endpoints your remote config uses, so applications do not need to know which config is active.

You can list more than one file. They are merged in order, which is handy for a shared base file plus a small per-environment file.

### Step 2: Point the Supervisor at it

```yaml
# /etc/otelcol/supervisor.yaml
server:
  endpoint: wss://opamp.example.com/v1/opamp

capabilities:
  reports_effective_config: true
  reports_health: true
  accepts_remote_config: true

agent:
  executable: /usr/local/bin/otelcol-contrib
  startup_fallback_configs:
    - /etc/otelcol/fallback.yaml

storage:
  directory: /var/lib/otelcol/supervisor
```

The Supervisor copies `${env:ONEUPTIME_TOKEN}` into `effective.yaml` as-is, and the Collector resolves it when it starts. I confirmed the exporter block in `effective.yaml` still reads `${env:ONEUPTIME_TOKEN}` and the Collector started cleanly. The Collector process inherits the Supervisor's environment plus anything listed under `agent::env`, so set the token in the Supervisor's service environment (a systemd `EnvironmentFile` or a Kubernetes Secret) or in `agent::env`. One caveat: startup fallback validation runs `validate` with only the Supervisor's own environment, not `agent::env`. A header like `x-oneuptime-token: ${env:ONEUPTIME_TOKEN}` still validates when unset, but if you put `${env:...}` in a required field like `endpoint`, define it in the Supervisor's environment so validation succeeds.

### Step 3: Expect validation at startup

When `startup_fallback_configs` is set, the Supervisor checks that each file exists and then runs `<agent::executable> validate --config <file>...` plus your `agent::args` before it does anything else (see [`validateFallbackConfigs`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/config.go#L307-L345)). A broken fallback stops the Supervisor right away, which is what you want: you find out at deploy time, not during the outage. Here is a fallback that references an exporter it never defines:

```text
Error: service::pipelines::logs: references exporter "otlp_http" which is not configured
2026/12/03 08:52:55 failed to create supervisor: error validating config: agent: could not validate startup fallback configs with agent::executable: exit status 1
```

## What Happens When the Server Comes Back

Once the fallback is active, the Supervisor keeps retrying the server. The opamp-go WebSocket client in v0.25.0 uses `cenkalti/backoff` v4 exponential backoff with no overall time limit (500 ms initial interval, 1.5x multiplier, ±50% jitter, base interval capped at 60 s). Because jitter is applied on top of the 60 s cap, waits after a long outage range from 30 s to 90 s, so reconnection can take up to 90 seconds after the server is back. In my run the early gaps between attempts were roughly 0.4 s, 0.9 s, 1.5 s, 2.1 s, 3.4 s and 5.4 s.

On the first successful connection, [`onConnect`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L1085-L1109) runs before the client exchanges its first OpAMP message with the server. It throws away the fallback, rebuilds the config from `agent::config_files`, and triggers a Collector restart. Moments later, when the server's remote config arrives, the Supervisor persists `last_recv_remote_config.dat`, rebuilds the merged config, and restarts the Collector a second time. Those two restarts happen milliseconds apart when the server answers immediately.

```mermaid
sequenceDiagram
    participant S as Supervisor
    participant C as Collector
    participant R as OpAMP server
    S->>R: connect (fails, retry with backoff)
    S->>S: no persisted remote config, use fallback
    S->>C: start with fallback.yaml + opamp extension
    Note over C: OTLP on 4317 and 4318 works
    R-->>S: server back, connection succeeds
    S->>S: drop fallback, compose config_files
    S->>C: restart
    R->>S: remote config
    S->>S: save last_recv_remote_config.dat
    S->>C: restart with config_files + remote config
    S->>R: RemoteConfigStatus APPLIED
```

To see this end to end, I started the Supervisor with the server down, started the test server about 8 seconds later, and probed every second. The fallback listened on 4318, the remote config listened on 4320, and the Supervisor's own `supervisor.agent.fallback_status` metric was scraped from a Prometheus reader:

```text
08:52:16 4318=200 4320=000 collector_pid=18858 fallback_status=1
08:52:23 4318=200 4320=000 collector_pid=18858 fallback_status=1
--- starting OpAMP server
08:52:29 4318=200 4320=000 collector_pid=18858 fallback_status=1
08:52:30 4318=000 4320=200 collector_pid=19305 fallback_status=0
08:52:39 4318=000 4320=200 collector_pid=19305 fallback_status=0
```

And the Supervisor log for the same run:

```text
08:52:15.872 info  Supervisor starting
08:52:15.874 error Failed to connect to the OpAMP server  dial tcp 127.0.0.1:4321: connect: connection refused
08:52:15.874 info  Switching to fallback configuration
08:52:24.158 error Connection failed (dial tcp 127.0.0.1:4321: connect: connection refused), will retry.
08:52:29.584 info  Connected to the OpAMP server.
08:52:29.584 info  No last received remote config found
```

Because the two reconnect restarts happen milliseconds apart when the server replies immediately, a 1-second probe skips the brief intermediate process and jumps straight from the fallback PID (`18858`) to the remote-config PID (`19305`).

## Edge Cases Where the Fallback Does Not Help

The fallback is a first-boot safety net, not a general offline mode. A runtime fallback (switching back after losing the server) was discussed and [deliberately dropped](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/45100#discussion_r2687686152) from the implementation. These are the cases worth planning for.

```mermaid
stateDiagram-v2
    [*] --> Fallback: first boot, server down, nothing persisted
    [*] --> Persisted: restart, remote config on disk
    Fallback --> LocalOnly: connected, no remote config yet
    Fallback --> Remote: connected, remote config received
    LocalOnly --> Remote: remote config received
    Remote --> Remote: server lost, Collector keeps running
    Persisted --> Persisted: server still unreachable
    Persisted --> Remote: connected, remote config received
```

### The server is reachable but has nothing for this agent

"Connected" means the OpAMP connection succeeded, not that config arrived. I ran a test server that accepts the connection but never sends remote config. The moment the Supervisor connected, it dropped the fallback, and with an empty `config_files` the Collector restarted with no pipelines: 4318 went from `200` to connection refused.

Fix this on the server side: give every new agent a default config as soon as it connects, or put the always-on parts in `agent::config_files` (see the next section for the trade-off).

### An empty remote config was persisted earlier

If the server once sent an empty config map, the Supervisor saves it to `last_recv_remote_config.dat`. On the next restart during an outage the fallback is skipped (a persisted remote config exists), the config is empty, and the Supervisor logs:

```text
{"level":"info","logger":"supervisor","msg":"No config present, not starting agent."}
```

No Collector process at all. If you use empty configs to "park" agents, remember they will stay parked through restarts and outages.

### Restarts after the first remote config

Once `last_recv_remote_config.dat` exists, restarts during an outage run the last received remote config, not the fallback. I confirmed this by stopping everything after a successful apply and restarting the Supervisor with the server down: the Collector came back on the remote config port, and the fallback port stayed closed. That is usually what you want. If you also enable `agent::automatic_config_rollback`, the Supervisor can start from the last config that worked instead of the last one received; see the [README section on rollback](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/README.md#automatic-remote-configuration-rollback).

### Ephemeral storage makes every boot a first boot

The fallback check looks at files in `storage::directory`. If that directory is an `emptyDir` or lives in the container filesystem, every restart is a first boot. During an outage you get the fallback (good), but you lose the last remote config and, unless you pin `agent::instance_id`, the generated instance ID stored in `persistent_state.yaml`, so a pod restart during an outage runs the fallback instead of your real config. Put the storage directory on a persistent volume or a host path if you want restarts to resume the last remote config.

## Fallback vs Local config_files

You might wonder why not just put the baseline pipeline in `agent::config_files`. That also works during an outage: I confirmed the Collector served OTLP from a pipeline in `config_files` with the server down and no fallback. The difference is what happens afterwards.

| | `startup_fallback_configs` | `agent::config_files` |
|---|---|---|
| Used before first connection | Yes, only if nothing is persisted | Yes (unless fallback is active) |
| Used after connecting | No, discarded | Yes, merged with every remote config |
| Merged with remote config | Never | Always |
| Validated at Supervisor startup | Yes, with `validate` | No |
| Good for | Temporary "keep collecting" config | Host-specific settings that must always apply |

If your fallback and remote config both open the same ports, putting the fallback into `config_files` would merge two definitions of the same receiver, which is hard to reason about. Use `config_files` for things that are truly local (see [How to Keep Local Compliance Settings from Being Overwritten by OpAMP](https://oneuptime.com/blog/post/2026-12-03-opamp-local-compliance-config-precedence/view) and [How to Keep the OpAMP Extension When Adding Collector Extensions Locally](https://oneuptime.com/blog/post/2026-12-03-opamp-keep-extension-local-extensions/view)), and the fallback for "run something sensible until the server answers".

## Verify Your Setup

Test it before the real outage. Block the OpAMP server (wrong DNS name, a firewall rule, or simply stop it in a test environment) and start a fresh node with an empty storage directory.

1. The Supervisor log contains `Switching to fallback configuration`.
2. `effective.yaml` in the storage directory contains your fallback receivers plus the injected `opamp` extension.
3. Local OTLP works:

```bash
curl -s -o /dev/null -w "%{http_code}\n" \
  -X POST -H 'Content-Type: application/json' \
  -d '{"resourceLogs":[]}' \
  http://127.0.0.1:4318/v1/logs
```

```text
200
```

4. If you expose the Supervisor's own metrics, `supervisor_agent_fallback_status` is `1` during the outage and `0` after the first connection. A Prometheus pull reader in the Supervisor config is enough for a quick check:

```yaml
telemetry:
  metrics:
    level: normal
    readers:
      - pull:
          exporter:
            prometheus:
              host: 127.0.0.1
              port: 9464
```

```text
# HELP supervisor_agent_fallback_status Current fallback status of the collector (1=fallback active, 0=fallback inactive)
# TYPE supervisor_agent_fallback_status gauge
supervisor_agent_fallback_status{otel_scope_name="opamp-supervisor",otel_scope_schema_url="",otel_scope_version=""} 0
```

5. Restore the server and confirm the log shows `Connected to the OpAMP server.` and the server reports `APPLIED` for the agent.

One detail to know before writing alert rules: in v0.166.0 the Supervisor initializes `supervisor_agent_health_status` to `0` at startup, but it does **not** initialize `supervisor_agent_fallback_status` until fallback actually activates. On a healthy first boot where the server is immediately reachable, the fallback metric series is absent from `/metrics`; alert on `supervisor_agent_fallback_status == 1` rather than expecting `0` from every agent.

That metric is worth alerting on. A fleet where many agents sit in fallback for a long time means your control plane is not reaching them. If you scrape it into [OneUptime](https://oneuptime.com/docs/telemetry/open-telemetry) along with the rest of your Collector telemetry, a simple metric monitor on it catches the problem before someone notices that remote config changes are not landing.

If the Supervisor never gets far enough to try the server at all, the issue is usually the bootstrap step, not the network. See [How to Debug an OpAMP Supervisor Bootstrap Timeout Before the Collector Connects](https://oneuptime.com/blog/post/2026-12-03-opamp-supervisor-bootstrap-timeout/view). For the general process lifecycle, see [How to Configure the OpAMP Supervisor to Manage Collector Lifecycle](https://oneuptime.com/blog/post/2026-02-06-opamp-supervisor-collector-lifecycle-auto-restart/view).

## Checklist

| Check | Why |
|---|---|
| Supervisor and Collector are v0.157.0 or newer (feature since v0.154.0) | Fallback validation honors `agent::args` |
| `agent::startup_fallback_configs` points to a complete standalone config | It is not merged with `config_files` |
| No `opamp` extension in the fallback file | The Supervisor injects it |
| Fallback uses the same receiver endpoints as remote config | Apps do not notice the switch |
| Secrets come from `${env:...}` resolved by the Collector | Keeps tokens out of files |
| OpAMP server sends a default config to new agents | Connecting with no config drops the fallback |
| `storage::directory` persists if restarts should resume remote config | Ephemeral storage means fallback on every outage restart |
| `supervisor_agent_fallback_status` is monitored | Spots agents stuck without a control plane |
