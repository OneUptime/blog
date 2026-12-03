# How to Debug an OpAMP Supervisor Bootstrap Timeout Before the Collector Connects

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OpAMP, Supervisor, Collector, Troubleshooting

Description: Find out why the OpAMP Supervisor says the Collector never connected during bootstrap, read the right log file, and fix the cause in minutes.

You start the OpAMP Supervisor, wait about three seconds, and it exits with this:

```text
failed to start supervisor: could not get bootstrap info from the Collector: collector's OpAMP client never connected to the Supervisor
```

Your Collector binary exists. Your Collector config works when you run it by hand. Your OpAMP server is up. And yet the Supervisor gives up before it ever talks to the server, so the agent never shows up in your fleet view.

This is the exact report in [opentelemetry-collector-contrib issue #44913](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/44913). The cause there turned out to be a Collector built without the OpAMP extension, but the same message has several other causes. This post explains what the Supervisor is doing during those three seconds, where the real error is hiding, and how to fix each cause.

Everything below was tested against the latest release at the time of writing: Supervisor `v0.166.0` with Collector `v0.166.0`. The Supervisor and the Collector OpAMP extension are both **alpha**, so log wording and defaults can change between releases. Check the [v0.166.0 Supervisor README](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/README.md) and the changelog for your version.

## What "bootstrap" means for the Supervisor

The Supervisor needs an `AgentDescription` (service name, version, host attributes) before it can register with the OpAMP server. Only the Collector knows that information, and the Collector cannot start without a config. The [Supervisor specification](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/specification/README.md#bootstrapping) solves this by starting the Collector once with a throwaway "noop" config whose only job is to load the `opamp` extension and report back.

Here is what Supervisor startup does in v0.166.0, from [the feature-gate probe](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L411-L424) through [`getBootstrapInfo`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L516-L684):

```mermaid
sequenceDiagram
    participant S as Supervisor
    participant L as Local OpAMP server (127.0.0.1:port)
    participant C as Collector (bootstrap run)
    participant R as Remote OpAMP server
    S->>C: run "collector featuregate" to detect service.AllowNoPipelines
    S->>S: pick a port (random, or agent::opamp_server_port)
    S->>S: write noop config to storage_dir/effective.yaml
    S->>L: start one-shot local OpAMP server
    S->>C: start "collector --config effective.yaml" plus agent::args
    C->>L: opamp extension connects over ws://127.0.0.1:port/v1/opamp
    C->>L: AgentToServer with AgentDescription
    L-->>S: done
    S->>C: stop bootstrap Collector
    S->>R: only now: connect to the real OpAMP server
```

Two things in this diagram explain most of the confusion:

1. **The remote OpAMP server is not involved yet.** The Supervisor only starts its OpAMP client after bootstrap succeeds. A wrong server URL, bad TLS, or a down server cannot cause this error. I confirmed this by running a healthy setup with the server endpoint pointing at a closed port: bootstrap still finished in about 200 ms, and only afterwards did the Supervisor log `Failed to connect to the OpAMP server`.
2. **"Connected" means the local loopback connection.** The message is about the Collector's `opamp` extension dialing the Supervisor on `127.0.0.1`, not about anything on the network.

## Read the error message carefully: there are three variants

The timeout branch in the source picks one of two messages, and a third failure returns early:

| Message after `could not get bootstrap info from the Collector:` | What it means | Look first at |
|---|---|---|
| `collector's OpAMP client never connected to the Supervisor` | The bootstrap Collector never opened the WebSocket to the Supervisor within `agent::bootstrap_timeout` | `agent.log` in the storage directory |
| `collector connected but never responded with an AgentDescription message` | The extension connected, but no usable `AgentDescription` arrived before the timeout | Collector version skew, extension errors in `agent.log` |
| `the Collector's instance ID (...) does not match with the instance ID set by the Supervisor (...)` | Something other than the Supervisor's injected config set the extension's `instance_uid` | `agent::args` that override `extensions::opamp` |

There is also a close cousin that is not a timeout at all. If you pin `agent::opamp_server_port` to a port that is already taken, the local server cannot start and you get this immediately:

```text
failed to start supervisor: could not get bootstrap info from the Collector: listen tcp 127.0.0.1:4999: bind: address already in use
```

The rest of this post focuses on the first variant, because it is by far the most common.

## Step 1: Read agent.log, not the Supervisor output

During bootstrap the Collector's stdout and stderr are written to `agent.log` inside `storage::directory` (default `/var/lib/otelcol/supervisor` on Linux and macOS, `%ProgramData%\Otelcol\Supervisor` on Windows). The Supervisor only tells you that the deadline passed. The Collector's own error is in that file.

```bash
STATE_DIR=/var/lib/otelcol/supervisor   # or your storage::directory
tail -n 20 "$STATE_DIR/agent.log"
```

If you would rather see Collector output inline with the Supervisor's own logs, set `agent::passthrough_logs: true`. Turning the Supervisor's log level to `debug` also helps, because it logs each process start and stop:

```yaml
agent:
  passthrough_logs: true

telemetry:
  logs:
    level: debug
    encoding: console
```

One detail that saves time: when the bootstrap Collector crashes right away, the Supervisor still waits the full timeout before it reports failure. In my runs the Supervisor exited after 3.07 seconds even though the Collector had exited with a config error almost immediately. So "it took exactly three seconds" tells you nothing about whether the Collector was slow or dead. `agent.log` does.

## Step 2: Replay the bootstrap config yourself

When bootstrap fails, the noop config is left behind in `effective.yaml` in the storage directory. This is what it looked like in my `v0.166.0` test:

```yaml
extensions:
    opamp:
        capabilities:
            reports_available_components: false
        instance_uid: 01a23ae2-6878-735b-9e5b-ae5541d3c526
        ppid: 37174
        ppid_poll_interval: 5s
        server:
            ws:
                endpoint: ws://127.0.0.1:62233/v1/opamp
                tls:
                    insecure: true
service:
    extensions:
        - opamp
    telemetry:
        metrics:
            level: none
        resource:
            attributes:
                - name: service.instance.id
                  value: 01a23ae2-6878-735b-9e5b-ae5541d3c526
```

Notice what is **not** there: your `agent::config_files`. The bootstrap run only uses this generated file, so a broken pipeline in your own Collector config does not cause a bootstrap timeout (it fails later, when the real config is applied). Also notice there is no `pipelines` section. That is because the Supervisor detected the `service.AllowNoPipelines` feature gate and passes `--feature-gates service.AllowNoPipelines` to the Collector. On a Collector that does not support that gate, the Supervisor adds a `nop` receiver and `nop` exporter pipeline instead.

You can ask the Collector whether it accepts this file without involving the Supervisor at all:

```bash
# Add the feature gate flag only if effective.yaml has no "pipelines" section
/opt/otelcol/otelcol validate \
  --config "$STATE_DIR/effective.yaml" \
  --feature-gates service.AllowNoPipelines
```

If this fails, you have found your problem. If it passes, the issue is timing or something in `agent::args` / `agent::env`, which are applied to the bootstrap run too.

## The diagnosis flow

```mermaid
flowchart TD
    A["Supervisor exits: could not get bootstrap info"] --> B{"Which variant?"}
    B -->|"bind: address already in use"| P["Free the port or remove agent::opamp_server_port"]
    B -->|"instance ID does not match"| U["Remove args that override extensions::opamp"]
    B -->|"connected but never responded"| V["Align Collector and Supervisor versions, check agent.log"]
    B -->|"never connected"| D["Read storage_dir/agent.log"]
    D --> E{"What does agent.log say?"}
    E -->|"unknown type: opamp"| F["Collector built without opampextension"]
    E -->|"unknown type: nop"| G["Add nopreceiver and nopexporter, or use a Collector with service.AllowNoPipelines"]
    E -->|"invalid configuration or env var warnings"| H["Fix agent::args and agent::env"]
    E -->|"normal startup, but late"| I["Raise agent::bootstrap_timeout"]
    E -->|"empty"| J["Check passthrough_logs, or a wrapper that has not started the Collector yet"]
```

## Cause 1: The Collector has no OpAMP extension

This is the cause in issue #44913, and it is easy to hit with official binaries too. The core `otelcol` distribution does not include `opampextension`. The `otelcol-contrib` and `otelcol-k8s` distributions do. You can confirm it in the [v0.166.0 core manifest](https://github.com/open-telemetry/opentelemetry-collector-releases/blob/v0.166.0/distributions/otelcol/manifest.yaml) versus the [contrib manifest](https://github.com/open-telemetry/opentelemetry-collector-releases/blob/v0.166.0/distributions/otelcol-contrib/manifest.yaml).

Pointing the Supervisor at core `otelcol` 0.166.0 reproduces the issue exactly:

```text
$ ./opampsupervisor --config supervisor.yaml
2026-12-03T07:50:46.140Z  debug  supervisor  commander/commander.go:381  Agent process started  {"pid": 37214, "start_mode": "one_shot"}
2026-12-03T07:50:46.187Z  debug  supervisor  commander/commander.go:99   Starting agent  {"agent": "/opt/otelcol/otelcol"}
2026-12-03T07:50:46.190Z  debug  supervisor  commander/commander.go:172  Agent process started  {"pid": 37216, "start_mode": "normal"}
2026/12/03 07:50:49 failed to start supervisor: could not get bootstrap info from the Collector: collector's OpAMP client never connected to the Supervisor
```

And `agent.log` names the real problem:

```text
Error: failed to get config: cannot unmarshal the configuration: decoding failed due to the following error(s):

'extensions' unknown type: "opamp" for id: "opamp" (valid values: [zpages health_check pprof])
```

Check any binary before wiring it into the Supervisor:

```bash
/opt/otelcol/otelcol components | grep -c "name: opamp"   # 0 means the Supervisor cannot manage it
```

**Fix:** use `otelcol-contrib` or `otelcol-k8s`, or add the extension to your [OpenTelemetry Collector Builder](https://opentelemetry.io/docs/collector/custom-collector/) manifest. This minimal manifest built cleanly with `ocb` 0.166.0 and bootstrapped on the first try:

```yaml
dist:
  name: otelcol-custom
  description: Custom Collector managed by the OpAMP Supervisor
  output_path: ./otelcol-custom

extensions:
  - gomod: github.com/open-telemetry/opentelemetry-collector-contrib/extension/opampextension v0.166.0

receivers:
  - gomod: go.opentelemetry.io/collector/receiver/otlpreceiver v0.166.0

exporters:
  - gomod: go.opentelemetry.io/collector/exporter/debugexporter v0.166.0
  - gomod: go.opentelemetry.io/collector/exporter/otlphttpexporter v0.166.0
```

```bash
ocb --config builder-config.yaml
```

## Cause 2: The Collector has no nop components and no AllowNoPipelines gate

Before `v0.123.0`, the bootstrap config always used a `nopreceiver` and `nopexporter` pipeline. Since `v0.123.0` the Supervisor skips that pipeline when the Collector supports the `service.AllowNoPipelines` feature gate (changelog entry for [PR #38809](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/38809)). It detects support by running `collector featuregate` before bootstrap.

If you run an older Supervisor, or the feature gate is not detected, the bootstrap config includes `nop` components. "Not detected" also happens when the `featuregate` probe itself is slow: the probe has a fixed 3-second limit (see [`StartOneShot` in commander.go](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/commander/commander.go#L393)), separate from `agent::bootstrap_timeout`. If the Collector or a wrapper script takes longer than that to answer, the Supervisor stops the probe and falls back to the `nop` pipeline. You can tell which path you got by checking whether `effective.yaml` contains a `pipelines` section. A slim custom build without them fails like this:

```text
Error: failed to get config: cannot unmarshal the configuration: decoding failed due to the following error(s):

'receivers' unknown type: "nop" for id: "nop" (valid values: [otlp])
'exporters' unknown type: "nop" for id: "nop" (valid values: [debug otlp_http otlphttp])
```

I got exactly this output from a slim `ocb` build (the manifest from Cause 1) wrapped in a script that sleeps four seconds before starting the Collector: the probe timed out, the `nop` pipeline was added, and the build could not load it.

**Fix:** upgrade the Supervisor and Collector together, make sure the Collector answers `featuregate` quickly, or add these two lines to your builder manifest to be safe:

```yaml
receivers:
  - gomod: go.opentelemetry.io/collector/receiver/nopreceiver v0.166.0
exporters:
  - gomod: go.opentelemetry.io/collector/exporter/nopexporter v0.166.0
```

## Cause 3: agent::args or agent::env break the bootstrap run

Your `config_files` are not used during bootstrap, but `agent::args` and `agent::env` are. A common way to get bitten is copying an old systemd command line into `args`:

```yaml
agent:
  executable: /opt/otelcol/otelcol-contrib
  args:
    - --config
    - /etc/otelcol/legacy.yaml   # merged into the bootstrap run too
```

The Collector merges every `--config` it receives, so the bootstrap Collector now loads `legacy.yaml` as well. In my test that file used `${env:OTLP_ENDPOINT}`, which was not set for the Supervisor's process, and the result was the same "never connected" timeout with this in `agent.log`:

```text
warn  envprovider@v1.72.0/provider.go:68  Configuration references unset environment variable  {"name": "OTLP_ENDPOINT"}
Error: invalid configuration: exporters::otlphttp: at least one endpoint must be specified
```

**Fix:** move Collector config files into `agent::config_files`, keep `args` for flags like `--feature-gates`, and set any variables your config needs in `agent::env` or in the Supervisor's own environment. If you override anything under `extensions::opamp` from `args`, remove it. The [specification](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/specification/README.md#notes-on-agentconfig_files-agentargs-and-agentenv) warns that overriding values in the injected OpAMP extension config may result in the Supervisor failing to properly start the Collector.

## Cause 4: The Collector is healthy but slow

`agent::bootstrap_timeout` defaults to `3s` (see the [defaults in config.go](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/config.go#L478-L490)). A very large binary on a cold disk, a container with a tight CPU limit, antivirus scanning on Windows, or a wrapper script that does work before `exec` can all push startup past three seconds.

I simulated this with a wrapper script that sleeps five seconds and then runs `exec otelcol-contrib "$@"`. With the default timeout, two waits expired in a row:

| Phase | Limit | What happened |
|---|---|---|
| `featuregate` probe | fixed 3s, not configurable | Probe stopped, `AllowNoPipelines` treated as unsupported, `nop` pipeline added to `effective.yaml` |
| Bootstrap Collector | `agent::bootstrap_timeout` (3s) | No connection within 3s, so `collector's OpAMP client never connected to the Supervisor` |

Because stopping the still-sleeping wrapper also took a while, the whole run lasted about 16 seconds before the Supervisor exited. `agent.log` showed a perfectly normal startup, just too late:

```text
info  extensions/extensions.go:47   Extension is starting...  {"otelcol.component.id": "opamp", "otelcol.component.kind": "extension"}
info  extensions/extensions.go:65   Extension started.        {"otelcol.component.id": "opamp", "otelcol.component.kind": "extension"}
info  service@v0.166.0/service.go:258  Everything is ready. Begin running and processing data.
```

That pattern, a clean startup log with timestamps later than the Supervisor's failure, is the signature of a timing problem. **Fix:** raise the timeout.

```yaml
agent:
  executable: /opt/otelcol/otelcol-contrib
  bootstrap_timeout: 10s
```

With `bootstrap_timeout: 10s` the same wrapper connected about five seconds after the bootstrap Collector started (about eight seconds in total, counting the 3-second probe), and the Supervisor carried on normally. Two caveats:

- The probe limit stays at 3 seconds, so a slow Collector still gets the `nop` bootstrap pipeline. `otelcol-contrib` has those components. A slim custom build without them fails with the [Cause 2](#cause-2-the-collector-has-no-nop-components-and-no-allownopipelines-gate) error even after you raise the timeout.
- In `v0.166.0` the same value is also used by the HUP config reload path (`agent::use_hup_config_reload`), where the Supervisor waits for the Collector's first health report before sending `SIGHUP`. That failure reads `agent has not started after 3s`.

Raising the timeout only helps when the Collector is slow. If `agent.log` shows a crash, a bigger number just makes you wait longer for the same failure.

## Other things worth ruling out

| Symptom | Likely cause | Fix |
|---|---|---|
| `agent.log` is empty or missing after a "never connected" failure | `agent::passthrough_logs: true` (output goes to the Supervisor log instead), or a wrapper script that had not started the Collector yet | Read the Supervisor output, or treat it as [Cause 4](#cause-4-the-collector-is-healthy-but-slow) |
| Error mentions `could not stat agent::executable path` or `could not get feature gates from the Collector: start: fork/exec ...` | Wrong `agent::executable`, missing execute permission, or a binary for the wrong OS or architecture. These fail before bootstrap, so they never produce the timeout | Run the binary by hand with `--version` as the same user the Supervisor runs as |
| Bootstrap fails only on hosts that also run something on port 8888 | Supervisor older than `v0.160.0`, where the bootstrap Collector still started its default internal metrics endpoint on `localhost:8888` | Upgrade; since `v0.160.0` the bootstrap config sets `metrics.level: none` (changelog [#50608](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/50608)) |
| `bind: address already in use` | `agent::opamp_server_port` pinned to a busy port | Pick a free port or remove the setting so a random free port is used |
| Works in a terminal, fails under systemd | Different user or environment (missing variables, unreadable files) | Set variables in `agent::env` and check file ownership for the service user |

## Verify the fix

A healthy start has two markers in the Supervisor log, in this order. This is real output from `v0.166.0` with a custom build and the opamp-go example server:

```text
2026-12-03T07:53:26.519Z  info  supervisor  supervisor/supervisor.go:419   Supervisor starting  {"id": "01a23ae4-d8a3-7952-bb19-448cee38d3dc"}
2026-12-03T07:53:26.535Z  info  supervisor  supervisor/supervisor.go:1086  Connected to the OpAMP server.
2026-12-03T07:53:26.537Z  info  supervisor  supervisor/supervisor.go:1618  No last received remote config found
```

`Supervisor starting` is logged right after bootstrap succeeds, so if you see it, this whole post no longer applies to you. `Connected to the OpAMP server.` is the remote connection. Older builds, such as the one in issue #44913, print `Connected to the server.` instead, so match on the prefix if you alert on it.

You may also see `Error reading agent stdout` or `Error reading agent stderr` lines ending in `file already closed` right at startup. With the default (non-passthrough) logging, the only code in `v0.166.0` that reads the Collector through OS pipes is the short `featuregate` probe ([`StartOneShot` in commander.go](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/commander/commander.go#L311-L393)), and those pipes are closed when the probe process exits, so a read can lose that race. They show up intermittently on successful runs too and are not the cause of a bootstrap timeout.

```mermaid
stateDiagram-v2
    [*] --> FeatureGateProbe
    FeatureGateProbe --> Bootstrap: gates detected, or probe stopped after 3s
    Bootstrap --> Failed: bootstrap_timeout or bind error
    Bootstrap --> SupervisorStarting: AgentDescription received
    SupervisorStarting --> ConnectingToServer
    ConnectingToServer --> Running: Connected to the OpAMP server
    ConnectingToServer --> RunningOffline: server unreachable, keeps retrying
    Failed --> [*]
```

## A known-good starting point

This is the Supervisor config I used for the successful runs, adapted to standard paths:

```yaml
server:
  endpoint: wss://opamp.example.com/v1/opamp

capabilities:
  accepts_remote_config: true
  reports_effective_config: true
  reports_health: true

agent:
  executable: /opt/otelcol/otelcol-contrib
  bootstrap_timeout: 10s
  config_files:
    - /etc/otelcol/collector.yaml

storage:
  directory: /var/lib/otelcol/supervisor

telemetry:
  logs:
    level: info
```

Once the Collector runs, its pipelines can send data anywhere OTLP goes. For OneUptime, `/etc/otelcol/collector.yaml` can use an `otlp_http` exporter pointed at `https://oneuptime.com/otlp` (or your self-hosted URL) with an `x-oneuptime-token` header. This config passes `otelcol-contrib validate` on 0.166.0:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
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
      processors: [batch]
      exporters: [otlp_http/oneuptime]
    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp_http/oneuptime]
    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp_http/oneuptime]
```

The Collector inherits the Supervisor's environment, so `ONEUPTIME_TOKEN` only has to be set for the Supervisor process (for example in its systemd unit). A host that never bootstraps sends no telemetry at all, so it also helps to alert on silence, not just on errors. One option is a OneUptime [Incoming Request monitor](https://oneuptime.com/docs/monitor/incoming-request-monitor) used as a heartbeat: have a cron job or systemd timer ping its heartbeat URL only while the Supervisor service is active, and let the monitor raise an incident when the pings stop.

## Quick checklist

| Check | Command or setting |
|---|---|
| Collector includes the OpAMP extension | `otelcol components`, then look for `name: opamp` under extensions |
| Real error from the bootstrap run | `tail storage_dir/agent.log` or `agent::passthrough_logs: true` |
| Bootstrap config is valid on its own | `otelcol validate --config storage_dir/effective.yaml` (add `--feature-gates service.AllowNoPipelines` if `effective.yaml` has no `pipelines` section) |
| No config files hidden in `agent::args` | Move them to `agent::config_files` |
| Collector simply starts slowly | `agent::bootstrap_timeout: 10s` |
| Supervisor and Collector versions match | Upgrade both together; both are alpha |

## Related reading

- [How to Configure the OpAMP Supervisor to Manage Collector Lifecycle](https://oneuptime.com/blog/post/2026-02-06-opamp-supervisor-collector-lifecycle-auto-restart/view)
- [How to Configure the OpAMP Extension for Remote Collector Management](https://oneuptime.com/blog/post/2026-02-06-opamp-extension-remote-collector-management/view)
- [How to Set Up an OpAMP Server for Remote Mgmt of Your OpenTelemetry Collector](https://oneuptime.com/blog/post/2026-02-06-opamp-server-remote-management-collector-fleet/view)
- [OpAMP Supervisor README (v0.166.0)](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/README.md)
- [OpAMP Supervisor specification, Bootstrapping section (v0.166.0)](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/specification/README.md#bootstrapping)
- [OpAMP extension README (v0.166.0)](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/README.md)
