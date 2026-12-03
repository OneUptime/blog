# How to Keep Local Compliance Settings from Being Overwritten by OpAMP

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OpAMP, Compliance, Security, Observability

Description: Pin redaction and exporter settings with OpAMP Supervisor config_files so remote config cannot override them, then verify the merged result.

You run OpenTelemetry Collectors under the [OpAMP Supervisor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.166.0/cmd/opampsupervisor) so a platform team can push config from a central OpAMP server. Your security team has a few rules that must hold on every host, no matter what gets pushed: strip `user.email` from spans, send data only to the approved backend, and always use TLS.

So you put those rules in a local file, list it under `agent::config_files`, and move on. A week later someone pushes a new remote config, and `user.email` shows up in your backend again. Nobody touched the local file. The Supervisor reported the remote config as `APPLIED`, and nothing logged an error.

This post shows why that happens, how to order `config_files` so local compliance settings actually win, what a local override can and cannot protect you from, and how to check the merged result. Everything here was run against the **v0.166.0** release of the Supervisor and `otelcol-contrib`. Both the Supervisor and the Collector's OpAMP extension are alpha, so check the behavior again when you upgrade.

## The Symptom

Here is the local compliance file the security team ships with the host:

```yaml
# compliance.yaml
processors:
  attributes/compliance:
    actions:
      - key: user.email
        action: delete
      - key: http.request.header.authorization
        action: delete
exporters:
  otlp_http:
    endpoint: https://otlp.approved.example.com:4318
    tls:
      insecure: false
service:
  pipelines:
    traces:
      processors: [attributes/compliance, batch]
```

And the Supervisor config that looks like it should enforce it:

```yaml
# supervisor.yaml (naive)
server:
  endpoint: wss://opamp.example.com/v1/opamp
capabilities:
  accepts_remote_config: true
  reports_effective_config: true
agent:
  executable: /opt/otelcol/bin/otelcol-contrib
  config_files:
    - /etc/otelcol/compliance.yaml
```

The OpAMP server then pushes this remote config:

```yaml
# remote config sent by the OpAMP server
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:4318
processors:
  batch: {}
exporters:
  debug:
    verbosity: detailed
  otlp_http:
    endpoint: http://collector-gateway.dev.internal:4318
    tls:
      insecure: true
service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug]
```

The `debug` exporter is in the pipeline so you can see the spans in the Collector log. After the Supervisor applies this, the merged file it hands to the Collector (`<storage::directory>/effective.yaml`) contains this (trimmed to the relevant keys):

```text
exporters:
    otlp_http:
        endpoint: http://collector-gateway.dev.internal:4318
        tls:
            insecure: true
processors:
    attributes/compliance:
        actions: [...]
    batch: {}
service:
    pipelines:
        traces:
            processors:
                - batch
```

The compliance processor is defined but no pipeline uses it, and the exporter points at the remote endpoint with TLS turned off. A test span with a `user.email` attribute goes straight through:

```text
Attributes:
     -> user.email: Str(jane@example.com)
     -> http.request.method: Str(POST)
```

## Why It Happens: Merge Order

The Supervisor builds the Collector's config by merging a list of sources from top to bottom. A source lower in the list overwrites keys set by a source higher up. The [Supervisor specification for v0.166.0](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/specification/README.md) defines three special entries you can put in `agent::config_files`:

| Special entry | What it contains |
|---|---|
| `$OWN_TELEMETRY_CONFIG` | Config for the Collector to report its own telemetry |
| `$OPAMP_EXTENSION_CONFIG` | The OpAMP extension config that connects the Collector back to the Supervisor |
| `$REMOTE_CONFIG` | The remote config received from the OpAMP server |

If you leave any of them out, the Supervisor adds them for you at fixed positions. The spec lists the default order, and the `addSpecialConfigFiles` function in the v0.166.0 source does exactly this: `$OWN_TELEMETRY_CONFIG` goes to the top, `$OPAMP_EXTENSION_CONFIG` and `$REMOTE_CONFIG` are appended to the end.

So the naive config above really runs as:

```mermaid
flowchart TD
    A["$OWN_TELEMETRY_CONFIG (added at top)"] --> B["/etc/otelcol/compliance.yaml"]
    B --> C["$OPAMP_EXTENSION_CONFIG (appended)"]
    C --> D["$REMOTE_CONFIG (appended, wins)"]
    D --> E["effective.yaml"]
```

Your compliance file is merged before the remote config, so every key the remote config also sets gets replaced. That is why the processor list and the exporter endpoint changed.

GitHub issue [#39963](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/39963) records how this design came about. Local `config_files` were first merged last, so they were final and could not be overridden. People also wanted local files as a low-priority "base layer", and the maintainers settled on making the order of `config_files` decide precedence, with the special entries marking where each Supervisor-generated part goes. That gives you both options, but you only get "local wins" if you list the special entries yourself.

## The Fix: List the Special Entries Explicitly

Put your compliance file after `$REMOTE_CONFIG`. The spec shows this exact pattern for "compliance configuration at the highest priority":

```yaml
# /etc/otelcol/supervisor.yaml
server:
  endpoint: wss://opamp.example.com/v1/opamp

capabilities:
  accepts_remote_config: true
  reports_effective_config: true

storage:
  directory: /var/lib/otelcol/supervisor

agent:
  executable: /opt/otelcol/bin/otelcol-contrib
  config_files:
    - /etc/otelcol/base.yaml          # optional: defaults the remote config may override
    - $OWN_TELEMETRY_CONFIG
    - $OPAMP_EXTENSION_CONFIG
    - $REMOTE_CONFIG
    - /etc/otelcol/compliance.yaml    # last: keys here always win
```

```mermaid
flowchart TD
    A["base.yaml (lowest priority)"] --> B["$OWN_TELEMETRY_CONFIG"]
    B --> C["$OPAMP_EXTENSION_CONFIG"]
    C --> D["$REMOTE_CONFIG"]
    D --> E["compliance.yaml (highest priority)"]
    E --> F["effective.yaml"]
```

Do not put anything under `extensions.opamp` in the compliance file. The spec warns that overriding values from `$OPAMP_EXTENSION_CONFIG` can stop the Supervisor from managing the Collector.

With the same remote config as before, `effective.yaml` now shows the compliance values (trimmed):

```text
exporters:
    otlp_http:
        endpoint: https://otlp.approved.example.com:4318
        tls:
            insecure: false
service:
    pipelines:
        traces:
            processors:
                - attributes/compliance
                - batch
```

And the same test span arrives without the email:

```text
Attributes:
     -> http.request.method: Str(POST)
```

## How the Merge Actually Works

Moving the file to the bottom is only half of it. You also need to know how keys get merged, because that decides what your compliance file has to spell out.

The Supervisor merges with the Collector's `confmap` package plus a couple of extra rules in [`supervisor/config/confmap.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/confmap.go):

| Value type | Merge behavior (v0.166.0) | What it means for compliance |
|---|---|---|
| Maps | Merged key by key, recursively | Remote config can **add** keys you did not set |
| Scalars | Later source replaces earlier | Pinning `endpoint` or `tls.insecure` works |
| Lists (pipeline `processors`, `actions`, ...) | Later source replaces the whole list | Your `processors` list is the full chain for that pipeline |
| `service::extensions` | Concatenated and de-duplicated | Remote and local extensions both survive |
| `service::telemetry::resource::attributes` | Merged by attribute name | Both sides' attributes survive |
| Explicit `null` | Replaced the earlier value with null in testing (not documented) | You can clear keys a remote config adds |

The `null` row is what we observed on v0.166.0, not a documented guarantee. It follows from how the Collector's `confmap` merge overwrites non-map values, so check it again after upgrades (the policy script below does).

Two rows here matter most.

**Lists replace.** When your compliance file sets `service.pipelines.traces.processors: [attributes/compliance, batch]`, that is the whole chain. If the remote config wanted `[memory_limiter, batch]`, the `memory_limiter` is gone. Put every processor the pipeline needs into the compliance list, or agree with the platform team that this pipeline's processor list belongs to security.

**Maps add.** Your compliance file can pin the keys it sets, but a remote config can still add keys you did not mention. In testing, a remote config that added this to the same processor:

```yaml
processors:
  attributes/compliance:
    include:
      match_type: strict
      services: [does-not-exist]
```

was merged in next to the compliance `actions`, and the processor silently stopped matching any span. The fix is to set the risky keys yourself, even when you only want them empty:

```yaml
# /etc/otelcol/compliance.yaml
# Owned by the security team. Merged LAST, so these keys win over remote config.
processors:
  attributes/compliance:
    # Null out filters so a remote config cannot narrow this processor
    # to "only spans from service X".
    include: null
    exclude: null
    actions:
      - key: user.email
        action: delete
      - key: http.request.header.authorization
        action: delete

exporters:
  otlp_http:
    # Approved destination only, TLS required.
    endpoint: https://oneuptime.com/otlp
    # Clear per-signal overrides so a remote config cannot bypass endpoint.
    traces_endpoint: ""
    logs_endpoint: ""
    metrics_endpoint: ""
    profiles_endpoint: ""
    headers:
      x-oneuptime-token: ${env:ONEUPTIME_TOKEN}
    tls:
      insecure: false
      insecure_skip_verify: false

service:
  pipelines:
    traces:
      # Lists are replaced, not appended: this is the full processor chain.
      processors: [attributes/compliance, batch]
```

This example pins the exporter to [OneUptime's OTLP endpoint](https://oneuptime.com/docs/telemetry/open-telemetry), which takes the ingestion key in the `x-oneuptime-token` header. The Supervisor reads local files without resolving `${...}` references, so `${env:ONEUPTIME_TOKEN}` reaches `effective.yaml` as-is, and the Collector resolves it from its own environment when it starts. Use `agent::env` or the service environment to supply the token.

## What a Local Override Cannot Do

A compliance file can only **set** values at paths it knows about. It cannot delete paths it does not know about. In testing, a remote config that added a second pipeline:

```yaml
service:
  pipelines:
    traces/raw:
      receivers: [otlp]
      processors: []
      exporters: [debug]
```

ended up in `effective.yaml` next to the compliant `traces` pipeline, and the email leaked through `traces/raw`. The compliance file cannot block a pipeline name it has never seen.

```mermaid
flowchart LR
    R["Remote config change"] --> Q{"Does it set a key the compliance file also sets?"}
    Q -->|"Yes"| W["Compliance value wins"]
    Q -->|"No, it adds a new key"| A{"Is the new key inside a map you control?"}
    A -->|"Yes, e.g. include on your processor"| N["Merged in: pin it to null in compliance.yaml"]
    A -->|"No, e.g. a new pipeline or exporter"| L["Merged in: local file cannot stop it"]
    L --> V["Catch it with an effective config check"]
```

Some other gaps to know about:

| Situation | What happens in v0.166.0 | Mitigation |
|---|---|---|
| Compliance file is missing | Supervisor logs `Could not read local config file`, skips it, Collector runs without it, remote config reports `APPLIED` | Alert on that log line, check `effective.yaml` |
| Compliance file has invalid YAML | Same: logged and skipped | Lint the file in CI before it ships |
| You edit `compliance.yaml` on disk | No file watcher; picked up only when the Supervisor rebuilds the config: at startup or the next time it processes a remote config message from the server | Restart the Supervisor after edits |
| Remote config sends an empty config map | The spec says the Collector is stopped until a non-empty config arrives | Make sure your OpAMP server never sends an empty map by accident |
| OpAMP server is unreachable at first start | `startup_fallback_configs` is used, and it is **not** merged with `config_files` | Include the compliance settings in the fallback files too |

The first two rows are the dangerous ones. In the v0.166.0 `composeAgentConfigFiles` function, a local file that fails to load is logged and skipped. It is not a fatal error. Your compliance layer fails open.

On the file edit row: the Supervisor rebuilds the merged config every time it handles a `RemoteConfig` message, even one with an unchanged hash. Some servers resend the remote config on every response, so an edit may appear after the next heartbeat. Others send it only when it changes. Don't depend on either; restart the Supervisor.

The last row comes from the spec: fallback configs are standalone on purpose. The Supervisor adds only its own generated parts (the OpAMP extension config, plus the own-telemetry config in the v0.166.0 source), never your `config_files`. If you rely on fallback, those files need their own copy of the compliance settings.

Also note that the server is never told when a local file overrides one of its values. The status it gets back is `APPLIED`, because the merge worked. The server only sees the difference if it reads the effective config the Supervisor reports.

## The Full Flow

```mermaid
sequenceDiagram
    participant S as OpAMP Server
    participant V as Supervisor
    participant F as compliance.yaml
    participant C as Collector
    S->>V: RemoteConfig (new hash)
    V->>F: Read local files in config_files order
    V->>V: Merge top to bottom, compliance.yaml last
    V->>S: RemoteConfigStatus APPLYING (only if the merged config changed)
    V->>V: Write effective.yaml
    V->>C: Restart with --config effective.yaml
    C-->>V: Healthy
    V->>S: RemoteConfigStatus APPLIED
    V->>S: EffectiveConfig (merged result)
```

## Verify the Effective Config

You can't fully lock the config down from the local side, so check the result. The Supervisor writes the merged config to `<storage::directory>/effective.yaml` (default `/var/lib/otelcol/supervisor` on Linux and macOS). It also reports the effective config to the server, because `reports_effective_config` defaults to `true`.

This script checks the rules that the merge cannot enforce on its own. It needs PyYAML (`pip install pyyaml`). Keep its scope in mind: it only checks `traces` and `logs` pipelines, and it only checks the endpoints and TLS flags of OTLP exporters (`otlp_grpc`, `otlp_http`, and their deprecated aliases `otlp` and `otlphttp`). A remote config that adds a different exporter type (`kafka`, `file`, a vendor exporter, or even `debug`) passes unchecked, so add an allowlist of exporter types or extend the endpoint check for your environment:

```python
#!/usr/bin/env python3
"""Fail if the Supervisor's effective.yaml violates the local compliance policy."""
import sys
import yaml

REQUIRED_PROCESSOR = "attributes/compliance"
APPROVED_ENDPOINTS = {"https://oneuptime.com/otlp"}
OTLP_EXPORTER_TYPES = ("otlp_grpc", "otlp_http", "otlp", "otlphttp")
SIGNAL_ENDPOINT_KEYS = ("traces_endpoint", "logs_endpoint", "metrics_endpoint", "profiles_endpoint")

path = sys.argv[1] if len(sys.argv) > 1 else "/var/lib/otelcol/supervisor/effective.yaml"
with open(path) as f:
    cfg = yaml.safe_load(f) or {}

problems = []

proc = (cfg.get("processors") or {}).get(REQUIRED_PROCESSOR)
if proc is None:
    problems.append(f"processor {REQUIRED_PROCESSOR} is not defined")
elif proc.get("include") or proc.get("exclude"):
    problems.append(f"processor {REQUIRED_PROCESSOR} has include/exclude filters")

pipelines = (cfg.get("service") or {}).get("pipelines") or {}
for name, p in pipelines.items():
    if name.split("/")[0] in ("traces", "logs") and REQUIRED_PROCESSOR not in ((p or {}).get("processors") or []):
        problems.append(f"pipeline {name} does not run {REQUIRED_PROCESSOR}")

for name, exp in (cfg.get("exporters") or {}).items():
    if name.split("/")[0] in OTLP_EXPORTER_TYPES:
        exp = exp or {}
        endpoint = exp.get("endpoint")
        if endpoint not in APPROVED_ENDPOINTS:
            problems.append(f"exporter {name} sends to unapproved endpoint {endpoint}")
        for key in SIGNAL_ENDPOINT_KEYS:
            if exp.get(key):
                problems.append(f"exporter {name} sets unapproved {key} {exp[key]}")
        tls = exp.get("tls") or {}
        if tls.get("insecure") or tls.get("insecure_skip_verify"):
            problems.append(f"exporter {name} disables TLS or certificate verification")

if problems:
    print("COMPLIANCE CHECK FAILED")
    for p in problems:
        print(f"  - {p}")
    sys.exit(1)
print("COMPLIANCE CHECK PASSED")
```

Against the compliant config:

```bash
python3 check_effective.py /var/lib/otelcol/supervisor/effective.yaml
```

```text
COMPLIANCE CHECK PASSED
```

After the remote config added the `traces/raw` bypass pipeline:

```text
COMPLIANCE CHECK FAILED
  - pipeline traces/raw does not run attributes/compliance
```

Run it from a systemd timer or your config management tool on each host, and run the same rules on the server side against the reported effective config before marking a rollout as done. Also alert on the Supervisor log lines `Could not read local config file` and `Could not merge local config file`, since they are the only sign a compliance file was skipped.

## Reproducing This Locally

All the output above came from a local run on v0.166.0:

1. Download `opampsupervisor_0.166.0_<os>_<arch>` (from the `cmd/opampsupervisor/v0.166.0` release) and `otelcol-contrib_0.166.0` (from the `v0.166.0` release) from the [opentelemetry-collector-releases](https://github.com/open-telemetry/opentelemetry-collector-releases/releases) page.
2. Run any OpAMP server that can push a remote config. A small Go program using [opamp-go](https://github.com/open-telemetry/opamp-go) v0.25.0, which returns a fixed YAML body in `ServerToAgent.RemoteConfig`, is enough.
3. Point `server::endpoint` at your local server (for example `ws://127.0.0.1:4320/v1/opamp`), set `storage::directory` to a local folder, and start the Supervisor with `./opampsupervisor --config supervisor.yaml`. Then read `effective.yaml` in that storage folder.
4. Send a span with a `user.email` attribute to the OTLP HTTP receiver and look at `agent.log` in the same storage folder:

```bash
curl -s -H 'Content-Type: application/json' http://127.0.0.1:4318/v1/traces -d '{
  "resourceSpans": [{
    "resource": {"attributes": [{"key": "service.name", "value": {"stringValue": "checkout"}}]},
    "scopeSpans": [{"spans": [{
      "traceId": "5b8efff798038103d269b633813fc60c",
      "spanId": "eee19b7ec3c1b174",
      "name": "POST /checkout",
      "kind": 2,
      "startTimeUnixNano": "1796285500000000000",
      "endTimeUnixNano": "1796285500100000000",
      "attributes": [
        {"key": "user.email", "value": {"stringValue": "jane@example.com"}},
        {"key": "http.request.method", "value": {"stringValue": "POST"}}
      ]
    }]}]
  }]
}'
```

Swap the order of `config_files` between runs and you will see the processor chain and exporter endpoint flip in `effective.yaml`.

## Checklist

| Step | Done when |
|---|---|
| List `$OWN_TELEMETRY_CONFIG`, `$OPAMP_EXTENSION_CONFIG`, `$REMOTE_CONFIG` explicitly | All three appear in `agent::config_files` |
| Put `compliance.yaml` after `$REMOTE_CONFIG` | It is the last entry |
| Write full lists for pipelines you own | `processors` includes every processor the pipeline needs |
| Pin risky map keys | `include: null` / `exclude: null` (or equivalents) set on compliance components |
| Copy compliance settings into `startup_fallback_configs` | Fallback files contain the same processors and exporter settings |
| Lint and ship `compliance.yaml` with config management | CI fails on invalid YAML |
| Check `effective.yaml` continuously | Policy script runs on a schedule and alerts on failure |
| Alert on `Could not read local config file` | Log alert wired to your on-call |

## Further Reading

- [How to Manage Collector Configuration with OpAMP](https://oneuptime.com/blog/post/2026-02-06-manage-collector-configuration-opamp/view)
- [How to Push Remote Configuration Updates to Hundreds of Collectors Using OpAMP](https://oneuptime.com/blog/post/2026-02-06-push-remote-config-updates-collectors-opamp/view)
- [How to Configure the OpAMP Supervisor to Manage Collector Lifecycle](https://oneuptime.com/blog/post/2026-02-06-opamp-supervisor-collector-lifecycle-auto-restart/view)
- [How to Debug an OpAMP Supervisor Bootstrap Timeout Before the Collector Connects](https://oneuptime.com/blog/post/2026-12-03-opamp-supervisor-bootstrap-timeout/view)

Local compliance files work well under OpAMP once they are merged last. They pin values. They do not limit what else a remote config can add. Order `config_files` explicitly, write out the keys you care about, and check the merged config on every host.
