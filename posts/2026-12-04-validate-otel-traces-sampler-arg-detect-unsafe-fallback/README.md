# How to Validate OTEL_TRACES_SAMPLER_ARG and Detect Unsafe Fallback Sampling

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Sampling, Head Sampling, Distributed Tracing, Kubernetes, Observability

Description: Prevent silent 100% fallback sampling from invalid OTEL_TRACES_SAMPLER_ARG values across OpenTelemetry SDKs with CI checks, K8s CEL policies, startup guards, and runtime alerts.

A routine deployment goes out for a service configured to head-sample 1% of traces. Five minutes later, your OpenTelemetry Collector pods OOMKill, ingestion spend jumps 100x, and downstream trace backends begin throttling spans. When you open the container logs looking for a crash or configuration error, you see nothing - or a single `WARNING` line buried under startup noise.

The culprit is almost always a tiny typo in `OTEL_TRACES_SAMPLER` or `OTEL_TRACES_SAMPLER_ARG`: `"10%"` instead of `"0.10"`, a European decimal comma `"0,05"`, a Helm template rendering `""`, a trailing space, or setting `OTEL_TRACES_SAMPLER_ARG=always_off` without setting `OTEL_TRACES_SAMPLER`. Because the OpenTelemetry Environment Variable Specification defines **100% sampling (`1.0` / `parentbased_always_on`)** as the fallback whenever sampler arguments are empty or unparseable, most SDKs do not fail fast. They silently flip your 1% service to 100% traffic.

This guide examines the exact fallback behavior in pinned upstream source code across Python, Node.js, Go, Java, and .NET, reproduces the traps live against OpenTelemetry Python and Node.js SDKs, and implements a four-layer defense spanning CI validation, Kubernetes `ValidatingAdmissionPolicy` (CEL), startup fail-fast assertions, and runtime drift alerts.

## Why OpenTelemetry Falls Back to 100% Sampling by Design

The [OpenTelemetry Environment Variable Specification (`v1.63.0`)](https://github.com/open-telemetry/opentelemetry-specification/blob/v1.63.0/specification/configuration/sdk-environment-variables.md) sets four rules that interact dangerously in production:

1. **Empty equals unset**: An empty string (`OTEL_TRACES_SAMPLER_ARG=""`) must be treated identically to an unset variable.
2. **Invalid arguments are logged and ignored**: For `OTEL_TRACES_SAMPLER_ARG`, *"Invalid or unrecognized input MUST be logged and MUST be otherwise ignored, i.e. the implementation MUST behave as if `OTEL_TRACES_SAMPLER_ARG` is not set."*
3. **Unset ratio defaults to `1.0`**: For `traceidratio` and `parentbased_traceidratio`, *"Default is 1.0 if unset."*
4. **Unset sampler defaults to `parentbased_always_on`**: `OTEL_TRACES_SAMPLER_ARG` is only read if `OTEL_TRACES_SAMPLER` is explicitly set; otherwise, the SDK uses `ParentBased(root=AlwaysOnSampler)` (100% root sampling).

Put those rules together and the failure mode is asymmetric: **almost every typo fails open to 100% span volume rather than failing closed or aborting startup.**

```mermaid
flowchart TD
    Start["Container starts with OTEL_TRACES_SAMPLER and OTEL_TRACES_SAMPLER_ARG"] --> CheckSampler{"Is OTEL_TRACES_SAMPLER set and recognized?"}
    CheckSampler -- "Unset, empty, typo, or case/space mismatch" --> FallbackAll["Fallback: ParentBased(AlwaysOnSampler) = 100% root sampling"]
    CheckSampler -- "always_on or parentbased_always_on" --> AlwaysOn["100% root sampling (OTEL_TRACES_SAMPLER_ARG ignored)"]
    CheckSampler -- "always_off or parentbased_always_off" --> AlwaysOff["0% root sampling (OTEL_TRACES_SAMPLER_ARG ignored)"]
    CheckSampler -- "traceidratio or parentbased_traceidratio" --> CheckArg{"Is OTEL_TRACES_SAMPLER_ARG present and parseable in [0.0, 1.0]?"}
    CheckArg -- "Empty, unset, 10%, 0,1, abc, -0.1, 1.5, Infinity" --> FallbackRatio["Log warning (silent in JS without diag; throws in Java) and fallback to 1.0 = 100%"]
    CheckArg -- "NaN" --> NaNBranch["SDK-dependent: 1.0 in Python/JS/.NET, ~0% drop in Java, undefined uint64(NaN) in Go"]
    CheckArg -- "Valid decimal in [0.0, 1.0] e.g. 0.05" --> HappyPath["Safe target head-sampling ratio active (e.g. 5%)"]
```

### The `opentelemetry-python#3851` Double Trap

A well-documented example of how easily engineers get tripped up is [open-telemetry/opentelemetry-python#3851](https://github.com/open-telemetry/opentelemetry-python/issues/3851), where a user set `OTEL_TRACES_SAMPLER_ARG=always_off` expecting it to "turn off sampling" and let all spans pass through.

That report exposes two compounding confusions that show up repeatedly in real Kubernetes manifests:

- **Variable name mix-up**: `always_off` is a sampler type for `OTEL_TRACES_SAMPLER`, not an argument for `OTEL_TRACES_SAMPLER_ARG`. Setting only `OTEL_TRACES_SAMPLER_ARG=always_off` leaves `OTEL_TRACES_SAMPLER` unset, so the SDK ignores the argument and defaults to `parentbased_always_on` (100% sampling). Setting `OTEL_TRACES_SAMPLER=parentbased_traceidratio` with `OTEL_TRACES_SAMPLER_ARG=always_off` fails float conversion and also falls back to `1.0` (100% sampling).
- **Terminology inversion**: In OpenTelemetry, `always_off` does not mean "disable filtering." It means **drop 100% of spans (`Decision.DROP`)**. Fixing the env var name to `OTEL_TRACES_SAMPLER=always_off` immediately drops span export to zero.

### Specification Grammar Reference

Before building validators, pin down the exact valid combinations defined in OpenTelemetry Specification `v1.63.0`:

| `OTEL_TRACES_SAMPLER` | Expected `OTEL_TRACES_SAMPLER_ARG` | Default if `ARG` Unset/Empty | Effective Root Sampling Rate |
| :--- | :--- | :--- | :--- |
| `always_on` | Ignored (should be unset) | N/A | 100% (ignores parent) |
| `always_off` | Ignored (should be unset) | N/A | 0% (ignores parent) |
| `parentbased_always_on` | Ignored (should be unset) | N/A | 100% for roots (SDK default) |
| `parentbased_always_off` | Ignored (should be unset) | N/A | 0% for roots; follows sampled parent |
| `traceidratio` | Decimal number in `[0.0, 1.0]` (e.g., `0.05`) | `1.0` | Ratio in `[0%, 100%]` (ignores parent) |
| `parentbased_traceidratio` | Decimal number in `[0.0, 1.0]` (e.g., `0.05`) | `1.0` | Ratio for roots; follows parent decision |
| `jaeger_remote` | Comma-separated `key=value`: `endpoint`, `pollingIntervalMs`, `initialSamplingRate` | SDK/extension dependent | Remote strategy (fallback `initialSamplingRate`) |
| `parentbased_jaeger_remote` | Same comma-separated `key=value` list as `jaeger_remote` | SDK/extension dependent | Remote strategy for roots; follows parent |
| `xray` | Third-party AWS X-Ray configuration (if supported by distro) | Extension dependent | Centralized AWS X-Ray rules |

## Cross-SDK Malformed-Input Matrix

Not every OpenTelemetry SDK parses `OTEL_TRACES_SAMPLER` and `OTEL_TRACES_SAMPLER_ARG` the same way. To avoid guessing, we ran **live reproductions** locally against:

- **Python**: `opentelemetry-sdk==1.45.3` on Python `3.13` (Docker `python:3.13-slim`), testing both direct `TracerProvider()` (`sampling._get_from_env_or_default`) and auto-instrumentation (`_configuration._import_sampler`).
- **Node.js**: `@opentelemetry/sdk-node@0.302.0` + `@opentelemetry/sdk-trace@3.1.2` (OpenTelemetry JS `v3.1.2`, which replaced `@opentelemetry/sdk-trace-base`) and legacy `@opentelemetry/sdk-trace-base@2.12.0` on Node.js `v26.13.1`.

And we verified **pinned upstream source code** for:

- **Go (`v1.48.0`)**: [`sdk/trace/sampler_env.go`](https://github.com/open-telemetry/opentelemetry-go/blob/v1.48.0/sdk/trace/sampler_env.go), [`sdk/trace/sampling.go`](https://github.com/open-telemetry/opentelemetry-go/blob/v1.48.0/sdk/trace/sampling.go), and [`sdk/trace/provider.go`](https://github.com/open-telemetry/opentelemetry-go/blob/v1.48.0/sdk/trace/provider.go).
- **Java (`v1.68.0`)**: [`TracerProviderConfiguration.java`](https://github.com/open-telemetry/opentelemetry-java/blob/v1.68.0/sdk-extensions/autoconfigure/src/main/java/io/opentelemetry/sdk/autoconfigure/TracerProviderConfiguration.java), [`DefaultConfigProperties.java`](https://github.com/open-telemetry/opentelemetry-java/blob/v1.68.0/sdk-extensions/autoconfigure-spi/src/main/java/io/opentelemetry/sdk/autoconfigure/spi/internal/DefaultConfigProperties.java), and [`TraceIdRatioBasedSampler.java`](https://github.com/open-telemetry/opentelemetry-java/blob/v1.68.0/sdk/trace/src/main/java/io/opentelemetry/sdk/trace/samplers/TraceIdRatioBasedSampler.java).
- **.NET (`core-1.21.0`)**: [`TracerProviderSdk.cs`](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry/Trace/TracerProviderSdk.cs) and [`TraceIdRatioBasedSampler.cs`](https://github.com/open-telemetry/opentelemetry-dotnet/blob/core-1.21.0/src/OpenTelemetry/Trace/Sampler/TraceIdRatioBasedSampler.cs).

Unless noted, each row assumes `OTEL_TRACES_SAMPLER=parentbased_traceidratio`:

| Input (`OTEL_TRACES_SAMPLER_ARG` or `SAMPLER`) | Python `v1.45.3` (Live) | Node.js `v3.1.2` & `v2.12.0` (Live) | Go `v1.48.0` (Source) | Java `v1.68.0` Autoconfig (Source) | .NET `core-1.21.0` (Source) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Empty `""` or unset | `1.0` (100%) + WARNING | `1` (100%) + `diag.error` (silent by default) | `1.0` (100%), no error | `1.0` (100%), no error | `1.0` (100%) + EventSource invalid log |
| `"10%"` / `"abc"` / `"true"` / `"always_off"` | `1.0` (100%) + WARNING | `1` (100%) + `diag.warn` & `error` | `1.0` (100%) + `otel.Handle(err)` | Throws `ConfigurationException` | `1.0` (100%) + EventSource invalid log |
| European comma `"0,1"` | `1.0` (100%) + WARNING | `1` (100%) + `diag.warn` & `error` | `1.0` (100%) + `otel.Handle(err)` | Throws `ConfigurationException` | **Parses as `1.0` (100%) with NO warning** |
| European comma `"0,05"` | `1.0` (100%) + WARNING | `1` (100%) + `diag.warn` & `error` | `1.0` (100%) + `otel.Handle(err)` | Throws `ConfigurationException` | Parses as `5.0`, fails `<= 1.0` -> `1.0` + log |
| Out of range `"-0.1"`, `"1.5"`, `"10"` | `1.0` (100%) + WARNING | `1` (100%) + `diag.error` | `1.0` (100%) + `otel.Handle(err)` | Throws `ConfigurationException` | `1.0` (100%) + EventSource invalid log |
| `"Infinity"` | `1.0` (100%) + WARNING | `1` (100%) + `diag.error` | `1.0` (100%) + `otel.Handle(err)` | Throws `ConfigurationException` | `1.0` (100%) + EventSource invalid log |
| `"NaN"` | `1.0` (100%) + WARNING | `1` (100%) + `diag.warn` & `error` | Passes `NaN` to `TraceIDRatioBased` (no err) | **Silently sets `idUpperBound=0` (~0% drop)** | `1.0` (100%) + EventSource invalid log |
| Outer whitespace `" 0.05\n"` | `0.05` (OK) | `0.05` (OK) | `0.05` (OK, trims) | `0.05` (OK, `Double.parseDouble` trims) | `0.05` (OK, `NumberStyles.Float` trims) |
| Typo `SAMPLER=parentbased_traceid_ratio` | `ParentBased(AlwaysOn)` (100%) + WARNING | `ParentBased(AlwaysOn)` (100%) + `diag.error` | `ParentBased(AlwaysOn)` (100%) + `otel.Handle` | Throws `ConfigurationException` | `ParentBased(AlwaysOn)` (100%) + log |
| Uppercase `SAMPLER=PARENTBASED_TRACEIDRATIO` | `0.05` (OK in `TracerProvider()`, warns first in `_import_sampler`) | `ParentBased(AlwaysOn)` (100%) + `diag.error` | `0.05` (OK, lowercases) | Throws `ConfigurationException` | `0.05` (OK, `OrdinalIgnoreCase`) |
| Trailing space `SAMPLER="parentbased_traceidratio "` | `ParentBased(AlwaysOn)` (100%) + WARNING | `ParentBased(AlwaysOn)` (100%) + `diag.error` | `0.05` (OK, trims) | Throws `ConfigurationException` | `ParentBased(AlwaysOn)` (100%) + log |

### Five Subtle SDK Traps You Will Not Guess From the Spec

Reading the pinned SDK source reveals edge cases that catch even experienced platform teams off guard:

1. **Node.js `v3.1.2` and `v2.12.0` print zero console output on invalid sampler config by default.**
   In `@opentelemetry/sdk-node@0.302.0` (`create-from-env.ts` lines 249-298) and `@opentelemetry/sdk-trace-base@2.12.0` (`config.ts` lines 64-114), malformed arguments log via `diag.warn(...)` and `diag.error(...)`. Unless you set `OTEL_LOG_LEVEL` or call `diag.setLogger(new DiagConsoleLogger(), ...)`, `@opentelemetry/api`'s diagnostic logger is a no-op. In addition, `getStringFromEnv('OTEL_TRACES_SAMPLER')` (`packages/opentelemetry-core/src/platform/node/environment.ts` lines 41-47) returns the raw string without trimming or lowercasing, so uppercase `PARENTBASED_TRACEIDRATIO` or a trailing space silently degrades to `ParentBased(AlwaysOnSampler)`.

2. **Python `v1.45.3` has two separate env-var parsers with subtle mismatches.**
   Direct `TracerProvider()` calls `sampling._get_from_env_or_default()` (`sampling.py` lines 465-479), which lowercases `OTEL_TRACES_SAMPLER` without stripping whitespace. Auto-instrumentation (`opentelemetry-instrument`) calls `_configuration._import_sampler()` (`_configuration/__init__.py` lines 436-464), which strips whitespace when loading the entry point (`sampler_name.strip()` on line 432) but checks `if sampler_name in ("traceidratio", "parentbased_traceidratio"):` **without stripping** on line 442. With `"parentbased_traceidratio "`, `_import_sampler` passes the unparsed string `"0.05"` directly into `ParentBasedTraceIdRatio("0.05")`, triggering `TypeError: '<' not supported between instances of 'str' and 'float'`, returning `None`, and falling through to `ParentBased(AlwaysOnSampler)` (100% sampling).

3. **.NET `core-1.21.0` silently parses European decimal `"0,1"` as `1.0` (100% sampling) with zero warnings.**
   In `TracerProviderSdk.cs` line 617, `ReadTraceIdRatio` parses `OTEL_TRACES_SAMPLER_ARG` with:
   `double.TryParse(configValue, NumberStyles.Float | NumberStyles.AllowThousands, CultureInfo.InvariantCulture, out var traceIdRatio)`.
   Because `CultureInfo.InvariantCulture` treats `,` as a thousands separator and `AllowThousands` strips group separators between digits, `"0,1"` parses cleanly as `1.0`, passes `traceIdRatio <= 1.0`, and activates 100% sampling without logging `TracesSamplerArgConfigInvalid`.

4. **Java `v1.68.0` autoconfigure fails fast on most errors, except `"NaN"`.**
   Java is the strictest SDK by default: `DefaultConfigProperties.getDouble()` throws `ConfigurationException` on `"10%"` or `"0,1"`, and `TraceIdRatioBasedSampler.create()` throws `IllegalArgumentException` on `-0.1`, `1.5`, or `Infinity` (which `AutoConfiguredOpenTelemetrySdkBuilder` wraps in `ConfigurationException`). However, `Double.parseDouble("NaN")` returns `Double.NaN`, which bypasses `if (ratio < 0.0 || ratio > 1.0)` (`TraceIdRatioBasedSampler.java` line 38). Line 51 then casts `(long) (Double.NaN * Long.MAX_VALUE)` to `0L`, silently producing an `idUpperBound` of `0` that drops nearly all spans instead of throwing.

5. **Go `v1.48.0` passes `"NaN"` through without invoking `otel.Handle(err)`.**
   In `sdk/trace/sampler_env.go` lines 66-79, `strconv.ParseFloat("NaN", 64)` succeeds with `err == nil`, and both `v < 0.0` and `v > 1.0` evaluate to `false`. `parseTraceIDRatio` passes `NaN` straight to `TraceIDRatioBased(NaN)`, where `uint64(fraction * (1 << 63))` produces platform-dependent behavior instead of raising an error. For every other bad input (`"10%"`, `"-0.1"`, `"1.5"`, `"Infinity"`), Go reports the error via `otel.Handle(err)` and falls back to `TraceIDRatioBased(1.0)` (100% sampling).

### Live Reproduction Output (Python `1.45.3` and Node.js `v3.1.2`)

Running `OTEL_TRACES_SAMPLER=parentbased_traceidratio` with `OTEL_TRACES_SAMPLER_ARG="10%"` in Node.js `v26.13.1` with `@opentelemetry/sdk-node@0.302.0` (default `OTEL_LOG_LEVEL` unset) produces zero warnings while activating 100% root sampling:

```bash
OTEL_TRACES_SAMPLER=parentbased_traceidratio OTEL_TRACES_SAMPLER_ARG="10%" node -e '
const { NodeSDK } = require("@opentelemetry/sdk-node");
const { trace } = require("@opentelemetry/api");
const sdk = new NodeSDK();
sdk.start();
console.log("resolved sampler:", trace.getTracerProvider().getTracer("probe")._sampler.toString());
sdk.shutdown();
'
```

```text
resolved sampler: ParentBased{root=TraceIdRatioBased{1}, remoteParentSampled=AlwaysOnSampler, remoteParentNotSampled=AlwaysOffSampler, localParentSampled=AlwaysOnSampler, localParentNotSampled=AlwaysOffSampler}
```

In Python `3.13` with `opentelemetry-sdk==1.45.3`, negative values, `"NaN"`, `"Infinity"`, `"10%"`, and trailing spaces all collapse into `1.0` or `AlwaysOnSampler`:

```text
opentelemetry-sdk version: 1.45.3

=== TracerProvider() (_get_from_env_or_default) ===
valid 0.05               -> ParentBased{root:TraceIdRatioBased{0.05},...}   | logs:
empty arg                -> ParentBased{root:TraceIdRatioBased{1.0},...}    | logs: WARNING:...:Could not convert TRACES_SAMPLER_ARG to float. Using default rate 1.0.
percent sign 10%         -> ParentBased{root:TraceIdRatioBased{1.0},...}    | logs: WARNING:...:Could not convert TRACES_SAMPLER_ARG to float. Using default rate 1.0.
european comma 0,1       -> ParentBased{root:TraceIdRatioBased{1.0},...}    | logs: WARNING:...:Could not convert TRACES_SAMPLER_ARG to float. Using default rate 1.0.
always_off in arg        -> ParentBased{root:TraceIdRatioBased{1.0},...}    | logs: WARNING:...:Could not convert TRACES_SAMPLER_ARG to float. Using default rate 1.0.
NaN                      -> ParentBased{root:TraceIdRatioBased{1.0},...}    | logs: WARNING:...:Could not convert TRACES_SAMPLER_ARG to float. Using default rate 1.0.
negative -0.1            -> ParentBased{root:TraceIdRatioBased{1.0},...}    | logs: WARNING:...:Could not convert TRACES_SAMPLER_ARG to float. Using default rate 1.0.
over 1 (1.5)             -> ParentBased{root:TraceIdRatioBased{1.0},...}    | logs: WARNING:...:Could not convert TRACES_SAMPLER_ARG to float. Using default rate 1.0.
sampler typo             -> ParentBased{root:AlwaysOnSampler,...}           | logs: WARNING:...:Couldn't recognize sampler parentbased_traceid_ratio.
sampler trailing space   -> ParentBased{root:AlwaysOnSampler,...}           | logs: WARNING:...:Couldn't recognize sampler parentbased_traceidratio .

=== _configuration._import_sampler + TracerProvider(sampler=...) ===
sampler trailing space   -> imported=None | final=ParentBased{root:AlwaysOnSampler,...}
  logs: WARNING:opentelemetry.sdk._configuration:Using default sampler. Failed to initialize sampler, parentbased_traceidratio : '<' not supported between instances of 'str' and 'float'
```

## Common Deployment Failure Patterns

Most sampling blowups do not happen because an engineer typed `"abc"` on purpose. They come from mundane infrastructure glue:

| Root Cause | What Lands in the Container Env | Resulting Sampling Rate |
| :--- | :--- | :--- |
| Helm template renders nil value with `quote` (`{{ .Values.otel.ratio \| quote }}`) | `OTEL_TRACES_SAMPLER_ARG=""` | **100%** (empty equals unset -> `1.0`) |
| Percentage copied from a dashboard or ticket | `OTEL_TRACES_SAMPLER_ARG="5%"` or `"5"` | **100%** (parse error or `> 1.0` -> `1.0`) |
| Locale-formatted spreadsheet/Terraform/CI variable | `OTEL_TRACES_SAMPLER_ARG="0,05"` or `"0,1"` | **100%** (fallback in Python/JS/Go; silent `1.0` parse in .NET) |
| Trailing newline or space in ConfigMap/Secret/CI variable | `OTEL_TRACES_SAMPLER="parentbased_traceidratio "` | **100%** in Python, Node.js, .NET; crash in Java |
| Wrong variable key (`#3851` pattern) | `OTEL_TRACES_SAMPLER_ARG="always_off"` (sampler unset) | **100%** (arg ignored, defaults to `parentbased_always_on`) |
| Underscore typo in sampler name | `OTEL_TRACES_SAMPLER="parentbased_traceid_ratio"` | **100%** in Python, Node.js, Go, .NET; crash in Java |
| Code passes explicit sampler (e.g., Go `WithSampler`) | Valid env vars overridden at runtime | Whatever code hardcoded (see [diagnosing Go WithSampler overrides](https://oneuptime.com/blog/post/2026-11-30-how-to-diagnose-an-opentelemetry-sampling-environment-variable-overridden-by-go-withsampler/view)) |

## Four-Layer Defense Architecture

Relying on a single check leaves blind spots: CI lint cannot inspect Kubernetes Secrets injected at deploy time, Admission Policies cannot catch programmatic SDK overrides inside application code, and application startup checks cannot alert you if a third-party sidecar or legacy binary bypasses your shared bootstrap library.

Combine four lightweight layers so malformed sampler settings are blocked as early as possible and detected immediately if they ever reach production:

```mermaid
flowchart LR
    L1["Layer 1: CI Pre-Flight Validator (Helm YAML, K8s ConfigMaps, .env)"] --> L2["Layer 2: Kubernetes ValidatingAdmissionPolicy (CEL on Pod Admission)"]
    L2 --> L3["Layer 3: App Startup Self-Check (Fail-Fast Before Readiness Probe)"]
    L3 --> L4["Layer 4: Runtime Drift Detection (otel.sdk.span.started + Collector + OneUptime Alerts)"]
```

Here is how a misconfigured Helm rollout (`OTEL_TRACES_SAMPLER_ARG="10%"`) plays out without defenses versus with admission and startup guards enabled:

```mermaid
sequenceDiagram
    participant Dev as CI / Helm Rollout
    participant K8s as Kubernetes API Server
    participant Pod as New App Pod
    participant Col as OTel Collector / OneUptime

    Note over Dev,Col: Without validation layers
    Dev->>K8s: Deploy Deployment with OTEL_TRACES_SAMPLER_ARG="10%"
    K8s->>Pod: Start container and shift 100% traffic
    Pod->>Pod: SDK silently falls back to TraceIdRatioBased{1.0}
    Pod->>Col: 100x span flood hits Collector causing OOMKill and dropped traces

    Note over Dev,Col: With Layers 1-3 active
    Dev->>K8s: Apply Pod bypassing CI with OTEL_TRACES_SAMPLER_ARG="10%"
    K8s--xDev: Layer 2 CEL ValidatingAdmissionPolicy rejects Pod before scheduling
    Dev->>Pod: Even if injected via Secret (valueFrom)
    Pod--xK8s: Layer 3 startup assertion aborts before readiness probe passes
    K8s->>K8s: Rollout halts while old 1% ReplicaSet keeps serving safely
```

## Layer 1: CI/CD and Manifest Pre-Flight Validator

Run a deterministic pre-flight script against rendered Helm charts, Kubernetes YAML manifests (Deployments, StatefulSets, DaemonSets, Jobs, CronJobs, Pods, and ConfigMaps), and `.env` files in CI.

Notice two subtle implementation details below:
- Use `\A...\Z` instead of `^...$` in Python's `re` module so a trailing newline (`"0.05\n"`) cannot slip past `$`.
- Support `--max-ratio` (e.g., `0.25` for production tiers) so a valid-looking `"1.0"` cannot accidentally slip into high-traffic production manifests either.

Save this script as `scripts/validate_otel_sampler.py`:

```python
#!/usr/bin/env python3
"""Pre-flight validator for OTEL_TRACES_SAMPLER and OTEL_TRACES_SAMPLER_ARG."""

from __future__ import annotations

import argparse
from decimal import Decimal, InvalidOperation
from pathlib import Path
import re
import sys
from typing import Any
from urllib.parse import urlparse
import yaml

VALID_SAMPLERS = {
    "always_on",
    "always_off",
    "traceidratio",
    "parentbased_always_on",
    "parentbased_always_off",
    "parentbased_traceidratio",
    "jaeger_remote",
    "parentbased_jaeger_remote",
    "xray",
}
RATIO_SAMPLERS = {"traceidratio", "parentbased_traceidratio"}
JAEGER_SAMPLERS = {"jaeger_remote", "parentbased_jaeger_remote"}
ARG_FREE_SAMPLERS = {
    "always_on",
    "always_off",
    "parentbased_always_on",
    "parentbased_always_off",
}
# Use \A and \Z so trailing newlines like "0.05\n" never match in Python re.
STRICT_RATIO_RE = re.compile(r"\A(0(\.[0-9]+)?|1(\.0+)?)\Z")
WORKLOAD_KINDS = {"Deployment", "StatefulSet", "DaemonSet", "ReplicaSet", "Job"}


def validate_ratio(raw: str, field: str, max_ratio: Decimal | None) -> list[str]:
    errors: list[str] = []
    if raw == "":
        return [f"{field} is empty; SDKs fall back to 1.0 (100% sampling)"]
    if raw != raw.strip():
        errors.append(f"{field}={raw!r} has leading/trailing whitespace or newline")
    if not STRICT_RATIO_RE.match(raw):
        errors.append(
            f"{field}={raw!r} is not a canonical decimal in [0.0, 1.0] "
            "(rejecting %, commas, NaN, Infinity, negative, or >1 values)"
        )
        return errors
    try:
        val = Decimal(raw)
    except InvalidOperation:
        return [f"{field}={raw!r} could not be parsed as a decimal"]
    if val < Decimal("0") or val > Decimal("1"):
        errors.append(f"{field}={raw!r} is out of range [0.0, 1.0]")
    elif max_ratio is not None and val > max_ratio:
        errors.append(f"{field}={raw!r} exceeds policy --max-ratio={max_ratio}")
    return errors


def validate_jaeger_arg(raw: str, max_ratio: Decimal | None) -> list[str]:
    errors: list[str] = []
    if not raw or raw != raw.strip():
        return [f"OTEL_TRACES_SAMPLER_ARG={raw!r} is blank or has outer whitespace"]
    allowed_keys = {"endpoint", "pollingIntervalMs", "initialSamplingRate"}
    seen: set[str] = set()
    for part in raw.split(","):
        if "=" not in part:
            errors.append(f"jaeger_remote arg segment {part!r} missing '='")
            continue
        k, v = part.split("=", 1)
        if k not in allowed_keys:
            errors.append(f"unknown jaeger_remote key {k!r}")
            continue
        if k in seen:
            errors.append(f"duplicate jaeger_remote key {k!r}")
        seen.add(k)
        if k == "endpoint":
            parsed = urlparse(v)
            if parsed.scheme not in {"http", "https"} or not parsed.netloc:
                errors.append(f"jaeger_remote endpoint {v!r} must be scheme://host:port")
        elif k == "pollingIntervalMs":
            if not v.isdigit() or int(v) <= 0:
                errors.append(
                    f"jaeger_remote pollingIntervalMs={v!r} must be a positive integer"
                )
        elif k == "initialSamplingRate":
            errors.extend(validate_ratio(v, "initialSamplingRate", max_ratio))
    return errors


def validate_env_pair(
    source: str,
    sampler: str | None,
    arg: str | None,
    arg_is_ref: bool,
    max_ratio: Decimal | None,
) -> list[str]:
    errors: list[str] = []
    if sampler is None and arg is None and not arg_is_ref:
        return errors

    if sampler is None:
        if arg is not None or arg_is_ref:
            errors.append(
                f"{source}: OTEL_TRACES_SAMPLER_ARG={arg!r} is set without OTEL_TRACES_SAMPLER "
                "(ignored by spec; SDK defaults to parentbased_always_on = 100%)"
            )
        return errors

    if sampler == "":
        errors.append(f"{source}: OTEL_TRACES_SAMPLER is empty (falls back to 100% sampling)")
        return errors

    if sampler != sampler.strip():
        errors.append(
            f"{source}: OTEL_TRACES_SAMPLER={sampler!r} contains leading/trailing whitespace "
            "(Python and Node.js fail exact lookup and fall back to 100%)"
        )
    elif sampler not in VALID_SAMPLERS:
        hint = " (must be lowercase)" if sampler.lower() in VALID_SAMPLERS else ""
        errors.append(
            f"{source}: OTEL_TRACES_SAMPLER={sampler!r} is unrecognized{hint}; "
            "SDKs fall back to parentbased_always_on (100%) or fail startup"
        )
        return errors

    if sampler in ARG_FREE_SAMPLERS and (arg not in (None, "") or arg_is_ref):
        errors.append(
            f"{source}: OTEL_TRACES_SAMPLER_ARG={arg!r} is ignored for {sampler!r}"
        )
    elif sampler in RATIO_SAMPLERS:
        if arg_is_ref:
            # valueFrom cannot be statically evaluated without resolving Secrets/ConfigMaps.
            return errors
        if arg is None:
            errors.append(
                f"{source}: {sampler} set without OTEL_TRACES_SAMPLER_ARG "
                "(defaults to 1.0 = 100% sampling)"
            )
        else:
            for err in validate_ratio(arg, "OTEL_TRACES_SAMPLER_ARG", max_ratio):
                errors.append(f"{source}: {err}")
    elif sampler in JAEGER_SAMPLERS and not arg_is_ref and arg is not None:
        for err in validate_jaeger_arg(arg, max_ratio):
            errors.append(f"{source}: {err}")

    return errors


def check_k8s_doc(doc: dict[str, Any], label: str, max_ratio: Decimal | None) -> list[str]:
    if not isinstance(doc, dict):
        return []
    kind = doc.get("kind")
    name = (doc.get("metadata") or {}).get("name", "<unnamed>")
    errors: list[str] = []

    if kind == "ConfigMap":
        data = doc.get("data") or {}
        if isinstance(data, dict):
            has_s = "OTEL_TRACES_SAMPLER" in data
            has_a = "OTEL_TRACES_SAMPLER_ARG" in data
            if has_s or has_a:
                s = data.get("OTEL_TRACES_SAMPLER")
                a = data.get("OTEL_TRACES_SAMPLER_ARG")
                errors.extend(
                    validate_env_pair(
                        f"{label} (ConfigMap/{name})",
                        None if not has_s else ("" if s is None else str(s)),
                        None if not has_a else ("" if a is None else str(a)),
                        False,
                        max_ratio,
                    )
                )
        return errors

    pod_spec = None
    if kind == "Pod":
        pod_spec = doc.get("spec")
    elif kind in WORKLOAD_KINDS:
        pod_spec = ((doc.get("spec") or {}).get("template") or {}).get("spec")
    elif kind == "CronJob":
        pod_spec = (
            (((doc.get("spec") or {}).get("jobTemplate") or {}).get("spec") or {})
            .get("template", {})
            .get("spec")
        )
    if not isinstance(pod_spec, dict):
        return errors

    for group in ("initContainers", "containers"):
        for c in pod_spec.get(group) or []:
            cname = c.get("name", "<unnamed>")
            env_map: dict[str, dict[str, Any]] = {
                item["name"]: item
                for item in (c.get("env") or [])
                if isinstance(item, dict) and "name" in item
            }
            s_item = env_map.get("OTEL_TRACES_SAMPLER")
            a_item = env_map.get("OTEL_TRACES_SAMPLER_ARG")
            if s_item and "valueFrom" in s_item and s_item.get("value") is None:
                continue
            raw_s = None if s_item is None else s_item.get("value")
            sampler = None if s_item is None else ("" if raw_s is None else str(raw_s))
            arg_is_ref = bool(a_item and "valueFrom" in a_item and a_item.get("value") is None)
            raw_a = None if (a_item is None or arg_is_ref) else a_item.get("value")
            arg = None if (a_item is None or arg_is_ref) else ("" if raw_a is None else str(raw_a))
            errors.extend(
                validate_env_pair(
                    f"{label} ({kind}/{name} container={cname})",
                    sampler,
                    arg,
                    arg_is_ref,
                    max_ratio,
                )
            )
    return errors


def check_dotenv(path: Path, max_ratio: Decimal | None) -> list[str]:
    env: dict[str, str] = {}
    for line in path.read_text(encoding="utf-8").splitlines():
        stripped = line.strip()
        if not stripped or stripped.startswith("#") or "=" not in line:
            continue
        k, v = line.split("=", 1)
        k = k.strip().removeprefix("export ").strip()
        if len(v) >= 2 and v[0] == v[-1] and v[0] in ("'", '"'):
            v = v[1:-1]
        env[k] = v
    return validate_env_pair(
        str(path),
        env.get("OTEL_TRACES_SAMPLER"),
        env.get("OTEL_TRACES_SAMPLER_ARG"),
        False,
        max_ratio,
    )


def main() -> int:
    parser = argparse.ArgumentParser(description="Validate OTel trace sampler env vars.")
    parser.add_argument(
        "paths",
        nargs="+",
        help="YAML manifests, .env files, or '-' to read rendered YAML from stdin",
    )
    parser.add_argument(
        "--max-ratio",
        type=Decimal,
        default=None,
        help="Optional upper bound for sampling ratios (e.g. 0.25 for prod)",
    )
    args = parser.parse_args()

    all_errors: list[str] = []
    for raw_path in args.paths:
        if raw_path == "-":
            for doc in yaml.safe_load_all(sys.stdin.read()):
                all_errors.extend(check_k8s_doc(doc, "<stdin>", args.max_ratio))
            continue
        p = Path(raw_path)
        if p.suffix in {".yaml", ".yml"}:
            for doc in yaml.safe_load_all(p.read_text(encoding="utf-8")):
                all_errors.extend(check_k8s_doc(doc, str(p), args.max_ratio))
        else:
            all_errors.extend(check_dotenv(p, args.max_ratio))

    if all_errors:
        for err in all_errors:
            print(f"ERROR: {err}", file=sys.stderr)
        return 1

    print(f"OK: validated {len(args.paths)} input(s) with 0 sampler configuration errors.")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Pipe rendered Helm output directly into the validator during CI:

```bash
helm template checkout ./charts/checkout -f values-prod.yaml \
  | python3 scripts/validate_otel_sampler.py --max-ratio 0.25 -
```

Running it locally against a manifest containing four common bugs catches every one of them with exit code `1`:

```text
ERROR: sample-deploy.yaml (Deployment/checkout-api container=api-percent-bug): OTEL_TRACES_SAMPLER_ARG='10%' is not a canonical decimal in [0.0, 1.0] (rejecting %, commas, NaN, Infinity, negative, or >1 values)
ERROR: sample-deploy.yaml (Deployment/checkout-api container=api-typo-bug): OTEL_TRACES_SAMPLER='parentbased_traceid_ratio' is unrecognized; SDKs fall back to parentbased_always_on (100%) or fail startup
ERROR: sample-deploy.yaml (Deployment/checkout-api container=api-arg-only-bug): OTEL_TRACES_SAMPLER_ARG='always_off' is set without OTEL_TRACES_SAMPLER (ignored by spec; SDK defaults to parentbased_always_on = 100%)
ERROR: sample-deploy.yaml (ConfigMap/otel-env): OTEL_TRACES_SAMPLER_ARG='0,05' is not a canonical decimal in [0.0, 1.0] (rejecting %, commas, NaN, Infinity, negative, or >1 values)
```

## Layer 2: Kubernetes ValidatingAdmissionPolicy (CEL)

CI scripts only protect repositories that run them. Hotfixes via `kubectl set env`, Argo CD overrides, or ad-hoc manifests bypass CI entirely. Kubernetes native [`ValidatingAdmissionPolicy` (`admissionregistration.k8s.io/v1`)](https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/) enforces sampler validation directly inside the API server with zero webhook infrastructure.

The policy below validates every `Pod` admitted into labeled production namespaces across both `containers` and `initContainers`:

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: validate-otel-trace-sampler
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
      - apiGroups: [""]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["pods"]
  variables:
    - name: allContainers
      expression: "object.spec.containers + (has(object.spec.initContainers) ? object.spec.initContainers : [])"
    - name: validSamplers
      expression: "['always_on', 'always_off', 'traceidratio', 'parentbased_always_on', 'parentbased_always_off', 'parentbased_traceidratio', 'jaeger_remote', 'parentbased_jaeger_remote', 'xray']"
    - name: ratioSamplers
      expression: "['traceidratio', 'parentbased_traceidratio']"
  validations:
    - expression: >-
        variables.allContainers.all(c,
          !has(c.env) || c.env.filter(e, e.name == 'OTEL_TRACES_SAMPLER').all(e,
            has(e.valueFrom) || (has(e.value) && e.value in variables.validSamplers)
          )
        )
      message: "OTEL_TRACES_SAMPLER must be an exact lowercase OpenTelemetry spec sampler name with no surrounding whitespace."
    - expression: >-
        variables.allContainers.all(c,
          !has(c.env) ||
          !c.env.exists(e, e.name == 'OTEL_TRACES_SAMPLER' && has(e.value) && e.value in variables.ratioSamplers) ||
          c.env.exists(e, e.name == 'OTEL_TRACES_SAMPLER_ARG' && (
            has(e.valueFrom) || (has(e.value) && e.value.matches('^(0(\\.[0-9]+)?|1(\\.0+)?)$'))
          ))
        )
      message: "Ratio samplers (traceidratio, parentbased_traceidratio) require OTEL_TRACES_SAMPLER_ARG to be a canonical decimal in [0.0, 1.0]."
    - expression: >-
        variables.allContainers.all(c,
          !has(c.env) ||
          !c.env.exists(e, e.name == 'OTEL_TRACES_SAMPLER_ARG' && (has(e.valueFrom) || (has(e.value) && e.value != ''))) ||
          c.env.exists(e, e.name == 'OTEL_TRACES_SAMPLER')
        )
      message: "OTEL_TRACES_SAMPLER_ARG is set without OTEL_TRACES_SAMPLER; SDKs will ignore it and default to 100% sampling."
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: validate-otel-trace-sampler-prod
spec:
  policyName: validate-otel-trace-sampler
  validationActions: ["Deny"]
  matchResources:
    namespaceSelector:
      matchLabels:
        environment: production
```

Notice the `has(e.valueFrom)` branch instead of `!has(e.value)`: in Kubernetes `core/v1.EnvVar`, the `value` field uses `json:"value,omitempty"`, so an empty literal `value: ""` (from a nil Helm template) is omitted from the unstructured object seen by CEL (`has(e.value)` is `false`). Checking `has(e.valueFrom)` explicitly ensures `value: ""` is rejected while still permitting `configMapKeyRef` and `secretKeyRef` references. Keep `OTEL_TRACES_SAMPLER` and `OTEL_TRACES_SAMPLER_ARG` defined together (either both in `env` or both in `envFrom`), and rely on Layer 1 to lint ConfigMap literals and Layer 3 to validate values injected at runtime from Secrets or `envFrom`.

## Layer 3: Application Startup Self-Check (Fail-Fast Before Readiness)

Admission policies cannot inspect `valueFrom` Secret payloads, `.env` files mounted at runtime, or SDK code that overrides environment variables programmatically. The cleanest guarantee is a 30-line startup check that runs before your HTTP server binds or passes its readiness probe. If a bad sampler configuration sneaks into the pod, Kubernetes halts the rollout automatically while the healthy ReplicaSet continues serving traffic.

### Python (`opentelemetry-sdk==1.45.3`)

In Python, `TracerProvider.sampler` is a public attribute exposing `get_description()`. This helper works both for manually constructed `TracerProvider()` instances and for applications launched under `opentelemetry-instrument` (pass `trace.get_tracer_provider()`):

```python
import math
import os
import re
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider

STRICT_RATIO_RE = re.compile(r"\A(0(\.[0-9]+)?|1(\.0+)?)\Z")
RATIO_DESC_RE = re.compile(r"TraceIdRatioBased\{([^}]+)\}")
VALID_SAMPLERS = {
    "always_on",
    "always_off",
    "traceidratio",
    "parentbased_always_on",
    "parentbased_always_off",
    "parentbased_traceidratio",
    "jaeger_remote",
    "parentbased_jaeger_remote",
    "xray",
}


def assert_safe_trace_sampler(
    provider: TracerProvider,
    max_ratio: float | None = None,
) -> str:
    raw_sampler = os.environ.get("OTEL_TRACES_SAMPLER")
    raw_arg = os.environ.get("OTEL_TRACES_SAMPLER_ARG")
    desc = provider.sampler.get_description()

    if raw_sampler is None:
        if raw_arg:
            raise RuntimeError(
                f"OTEL_TRACES_SAMPLER_ARG={raw_arg!r} is set without OTEL_TRACES_SAMPLER; "
                f"resolved sampler fell back to {desc!r}"
            )
        return desc

    if raw_sampler != raw_sampler.strip() or raw_sampler not in VALID_SAMPLERS:
        raise RuntimeError(
            f"Invalid OTEL_TRACES_SAMPLER={raw_sampler!r}; resolved sampler={desc!r}"
        )

    if raw_sampler in (
        "always_on",
        "always_off",
        "parentbased_always_on",
        "parentbased_always_off",
    ) and raw_arg:
        raise RuntimeError(
            f"OTEL_TRACES_SAMPLER_ARG={raw_arg!r} is ignored for {raw_sampler!r}; "
            f"resolved sampler={desc!r}"
        )

    if raw_sampler in ("traceidratio", "parentbased_traceidratio"):
        if raw_arg is None or not STRICT_RATIO_RE.match(raw_arg):
            raise RuntimeError(
                f"Invalid OTEL_TRACES_SAMPLER_ARG={raw_arg!r} for {raw_sampler}; "
                f"resolved sampler={desc!r}"
            )
        expected = float(raw_arg)
        if max_ratio is not None and expected > max_ratio:
            raise RuntimeError(
                f"Configured ratio {expected} exceeds max_ratio={max_ratio}"
            )
        match = RATIO_DESC_RE.search(desc)
        if not match:
            raise RuntimeError(
                f"Expected TraceIdRatioBased in active sampler, got {desc!r}"
            )
        actual = float(match.group(1))
        if not math.isclose(actual, expected, rel_tol=1e-9, abs_tol=1e-9):
            raise RuntimeError(
                f"Sampler drift detected: env requested {expected}, active sampler is {desc!r}"
            )
        if raw_sampler.startswith("parentbased_") and not desc.startswith("ParentBased{"):
            raise RuntimeError(
                f"Expected ParentBased wrapper for {raw_sampler}, got {desc!r}"
            )

    return desc


# Call once during application bootstrap before marking the service ready:
provider = trace.get_tracer_provider()
if isinstance(provider, TracerProvider):
    active_description = assert_safe_trace_sampler(provider, max_ratio=0.25)
```

Live test output against `opentelemetry-sdk==1.45.3` confirms that malformed arguments, typos, arg-only misconfigurations, and ratios above `max_ratio` all abort startup cleanly:

```text
PASS [valid 0.05]: ParentBased{root:TraceIdRatioBased{0.05},remoteParentSampled:AlwaysOnSampler,remoteParentNotSampled:AlwaysOffSampler,localParentSampled:AlwaysOnSampler,localParentNotSampled:AlwaysOffSampler}
CAUGHT [bad 10%]: Invalid OTEL_TRACES_SAMPLER_ARG='10%' for parentbased_traceidratio; resolved sampler='ParentBased{root:TraceIdRatioBased{1.0},...}'
CAUGHT [bad typo]: Invalid OTEL_TRACES_SAMPLER='parentbased_traceid_ratio'; resolved sampler='ParentBased{root:AlwaysOnSampler,...}'
CAUGHT [bad arg-only]: OTEL_TRACES_SAMPLER_ARG='always_off' is set without OTEL_TRACES_SAMPLER; resolved sampler fell back to 'ParentBased{root:AlwaysOnSampler,...}'
CAUGHT [bad over max_ratio]: Configured ratio 0.5 exceeds max_ratio=0.25
```

### Node.js (`@opentelemetry/sdk-trace@3.1.2` / `@opentelemetry/sdk-node@0.302.0`)

In `@opentelemetry/sdk-trace@3.1.2`, `Tracer._sampler` is a private field, and `diag` warnings are silent by default. The cleanest Node.js pattern is to enable `DiagConsoleLogger` at `DiagLogLevel.WARN` and build your sampler through a strict validator passed into `new NodeSDK({ sampler })` (this same factory works with `@opentelemetry/sdk-trace-base@2.12.0` as well):

```javascript
const { diag, DiagConsoleLogger, DiagLogLevel } = require('@opentelemetry/api');
const { NodeSDK } = require('@opentelemetry/sdk-node');
const {
  AlwaysOffSampler,
  AlwaysOnSampler,
  ParentBasedSampler,
  TraceIdRatioBasedSampler,
} = require('@opentelemetry/sdk-trace');

const STRICT_RATIO_RE = /^(0(\.[0-9]+)?|1(\.0+)?)$/;

function buildValidatedSamplerFromEnv({ maxRatio = null } = {}) {
  const rawSampler = process.env.OTEL_TRACES_SAMPLER;
  const rawArg = process.env.OTEL_TRACES_SAMPLER_ARG;

  if (rawSampler === undefined) {
    if (rawArg !== undefined && rawArg !== '') {
      throw new Error(
        `OTEL_TRACES_SAMPLER_ARG=${JSON.stringify(rawArg)} is set without OTEL_TRACES_SAMPLER; SDK would ignore it and sample 100%`
      );
    }
    return new ParentBasedSampler({ root: new AlwaysOnSampler() });
  }

  if (rawSampler !== rawSampler.trim()) {
    throw new Error(
      `OTEL_TRACES_SAMPLER=${JSON.stringify(rawSampler)} has leading or trailing whitespace`
    );
  }

  const parseStrictRatio = () => {
    if (rawArg === undefined || !STRICT_RATIO_RE.test(rawArg)) {
      throw new Error(
        `Invalid OTEL_TRACES_SAMPLER_ARG=${JSON.stringify(rawArg)} for ${rawSampler}; expected a decimal in [0.0, 1.0]`
      );
    }
    const ratio = Number(rawArg);
    if (!Number.isFinite(ratio) || ratio < 0 || ratio > 1) {
      throw new Error(`OTEL_TRACES_SAMPLER_ARG=${rawArg} is out of range [0.0, 1.0]`);
    }
    if (maxRatio !== null && ratio > maxRatio) {
      throw new Error(`Configured sampling ratio ${ratio} exceeds maxRatio=${maxRatio}`);
    }
    return ratio;
  };

  switch (rawSampler) {
    case 'always_on':
    case 'always_off':
    case 'parentbased_always_on':
    case 'parentbased_always_off':
      if (rawArg !== undefined && rawArg !== '') {
        throw new Error(
          `OTEL_TRACES_SAMPLER_ARG=${JSON.stringify(rawArg)} is ignored when OTEL_TRACES_SAMPLER=${rawSampler}`
        );
      }
      if (rawSampler === 'always_on') return new AlwaysOnSampler();
      if (rawSampler === 'always_off') return new AlwaysOffSampler();
      if (rawSampler === 'parentbased_always_on') {
        return new ParentBasedSampler({ root: new AlwaysOnSampler() });
      }
      return new ParentBasedSampler({ root: new AlwaysOffSampler() });
    case 'traceidratio':
      return new TraceIdRatioBasedSampler(parseStrictRatio());
    case 'parentbased_traceidratio':
      return new ParentBasedSampler({
        root: new TraceIdRatioBasedSampler(parseStrictRatio()),
      });
    default:
      throw new Error(
        `Unrecognized OTEL_TRACES_SAMPLER=${JSON.stringify(rawSampler)}; refusing unsafe fallback to 100% sampling`
      );
  }
}

// Surface all SDK internal warnings and fail fast on unsafe sampler values.
diag.setLogger(new DiagConsoleLogger(), DiagLogLevel.WARN);
const sampler = buildValidatedSamplerFromEnv({ maxRatio: 0.25 });
console.log(`Initialized trace sampler: ${sampler.toString()}`);

const sdk = new NodeSDK({ sampler });
sdk.start();
```

Live test output on Node.js `v26.13.1` with `@opentelemetry/sdk-trace@3.1.2`:

```text
PASS [valid 0.05]: ParentBased{root=TraceIdRatioBased{0.05}, remoteParentSampled=AlwaysOnSampler, remoteParentNotSampled=AlwaysOffSampler, localParentSampled=AlwaysOnSampler, localParentNotSampled=AlwaysOffSampler}
CAUGHT [bad 10%]: Invalid OTEL_TRACES_SAMPLER_ARG="10%" for parentbased_traceidratio; expected a decimal in [0.0, 1.0]
CAUGHT [bad uppercase]: Unrecognized OTEL_TRACES_SAMPLER="PARENTBASED_TRACEIDRATIO"; refusing unsafe fallback to 100% sampling
CAUGHT [bad arg-only]: OTEL_TRACES_SAMPLER_ARG="always_off" is set without OTEL_TRACES_SAMPLER; SDK would ignore it and sample 100%
CAUGHT [bad arg with always_off]: OTEL_TRACES_SAMPLER_ARG="0.1" is ignored when OTEL_TRACES_SAMPLER=always_off
CAUGHT [bad over maxRatio]: Configured sampling ratio 0.5 exceeds maxRatio=0.25
```

### Go, Java, and .NET Notes

- **Go (`v1.48.0`)**: Validate `OTEL_TRACES_SAMPLER` and `OTEL_TRACES_SAMPLER_ARG` explicitly before `sdktrace.NewTracerProvider()`, rejecting `math.IsNaN(v)` and `math.IsInf(v, 0)` as well as out-of-range ratios. Also be careful not to pass an unconditional `sdktrace.WithSampler(...)` that silently overrides environment variables; see [Diagnose Go WithSampler Overriding OTel Sampling Environment Variables](https://oneuptime.com/blog/post/2026-11-30-how-to-diagnose-an-opentelemetry-sampling-environment-variable-overridden-by-go-withsampler/view).
- **Java (`v1.68.0`)**: `AutoConfiguredOpenTelemetrySdk` already throws `ConfigurationException` for most invalid sampler strings and out-of-range ratios. Add a lightweight startup check rejecting `Double.isNaN(...)`, empty/unset `OTEL_TRACES_SAMPLER_ARG` when a ratio sampler is selected, and ratios above your production cap.
- **.NET (`core-1.21.0`)**: Validate `OTEL_TRACES_SAMPLER_ARG` with `NumberStyles.Float` **without** `NumberStyles.AllowThousands` (or the strict regex `^(0(\.[0-9]+)?|1(\.0+)?)$`) before calling `AddOpenTelemetry().WithTracing(...)` so `"0,1"` cannot silently become `1.0`.

## Layer 4: Runtime Drift Detection (SDK Self-Observability, Collector, and OneUptime)

Even with strict pre-deploy checks, third-party services, legacy binaries, or out-of-band container restarts can still drift to 100% sampling. You want an alert that fires within minutes of a silent fallback - before storage quotas burn through or collectors OOMKill.

### 1. Measure Live Root Sampling Ratio With SDK Self-Observability Metrics

Modern OpenTelemetry SDKs (including Python `v1.45.3` in `_tracer_metrics.py` and JS `v3.1.2` in `TracerMetrics.ts`) implement the [OpenTelemetry SDK Span Metrics semantic conventions](https://opentelemetry.io/docs/specs/semconv/otel/sdk-metrics/#span-metrics). Because these semantic conventions are currently in `Development` stability, emit them by opting in (`OTEL_PYTHON_SDK_INTERNAL_METRICS_ENABLED=true` in Python `v1.45.3`, or `OTEL_NODE_EXPERIMENTAL_SDK_METRICS=true` with a configured `MeterProvider` in `@opentelemetry/sdk-node@0.302.0`). Every span creation then increments `otel.sdk.span.started` with two critical attributes:

- `otel.span.parent.origin`: `none`, `local`, or `remote`
- `otel.span.sampling_result`: `RECORD_AND_SAMPLE`, `RECORD_ONLY`, or `DROP`

Because this counter records **dropped** spans as well as sampled ones, you can compute each service's exact observed root head-sampling ratio in PromQL - completely immune to normal traffic bursts (the queries below assume your OTel-to-Prometheus pipeline promotes the `service.name` resource attribute to `service_name`):

```promql
# Exact live root head-sampling ratio per service (0.0 to 1.0)
(
  sum by (service_name) (
    rate(otel_sdk_span_started_total{
      otel_span_parent_origin="none",
      otel_span_sampling_result="RECORD_AND_SAMPLE"
    }[5m])
  )
)
/
(
  sum by (service_name) (
    rate(otel_sdk_span_started_total{
      otel_span_parent_origin="none"
    }[5m])
  ) > 0
)
```

Alert immediately if a ratio-sampled production service reports an observed root sampling ratio above `0.90` for 5 minutes (or more than 3x its expected target):

```yaml
groups:
  - name: otel-sampling-drift
    rules:
      - alert: OTelUnsafeFallbackSamplingDetected
        expr: |
          (
            sum by (service_name) (
              rate(otel_sdk_span_started_total{
                otel_span_parent_origin="none",
                otel_span_sampling_result="RECORD_AND_SAMPLE"
              }[5m])
            )
            /
            (
              sum by (service_name) (
                rate(otel_sdk_span_started_total{
                  otel_span_parent_origin="none"
                }[5m])
              ) > 0
            )
          ) > 0.90
          and
          sum by (service_name) (
            rate(otel_sdk_span_started_total{otel_span_parent_origin="none"}[5m])
          ) > 50
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Service {{ $labels.service_name }} is root-sampling >90% of traces"
          description: "Observed root sampling ratio jumped to {{ $value | humanizePercentage }}. Check OTEL_TRACES_SAMPLER and OTEL_TRACES_SAMPLER_ARG for silent fallback to 1.0."
```

### 2. Collector-Side Backstop Alert for SDKs Without Self-Monitoring

For services running older SDKs that do not yet emit `otel.sdk.span.started`, monitor the OpenTelemetry Collector's internal receiver counter (`otelcol_receiver_accepted_spans_total`) and drop counter (`otelcol_processor_dropped_spans_total`), paired with the `count` connector to attribute span-rate spikes by `service.name`:

```promql
# Alert when Collector accepted span rate jumps >4x compared to the 1-hour trailing average
sum(rate(otelcol_receiver_accepted_spans_total[5m]))
  >
4 * avg_over_time(sum(rate(otelcol_receiver_accepted_spans_total[5m]))[1h:5m])
and
sum(rate(otelcol_receiver_accepted_spans_total[5m])) > 5000
```

When sending OTLP traces and metrics to [OneUptime's OpenTelemetry ingestion pipeline](https://oneuptime.com/docs/en/telemetry/open-telemetry), export both your service SDK metrics (`otel.sdk.span.started`) and Collector internal telemetry into the same project. That lets you create a single OneUptime metric alert on observed root sampling drift right alongside your trace explorer and incident response workflows - so on-call engineers see both the exact offending `service.name` and the deployment window within minutes.

## Verification Checklist Before Rolling Out Sampler Changes

Before shipping any change to head-sampling configuration across services:

1. **Lint rendered manifests in CI**: Run `validate_otel_sampler.py --max-ratio <cap>` on `helm template` output, ConfigMaps, and `.env` files.
2. **Enforce cluster-wide admission**: Apply the Kubernetes `ValidatingAdmissionPolicy` (`admissionregistration.k8s.io/v1`) to every production namespace.
3. **Fail fast at startup**: Enable `DiagConsoleLogger` in Node.js and run startup sampler assertions before binding traffic ports.
4. **Verify sampling behavior with fresh trace IDs**: Replaying one trace ID tests a single coin flip rather than a ratio; follow [Measure Head-Sampling Ratios with Fresh Trace IDs](https://oneuptime.com/blog/post/2026-11-30-how-to-measure-a-head-sampling-ratio-using-fresh-trace-ids-instead-of-replaying-one-id/view) to measure the true empirical rate.
5. **Test all `ParentBased` branches**: Confirm upstream sampled and unsampled parents are respected as intended using [Test All Five ParentBased Sampler Branches with Local and Remote Parents](https://oneuptime.com/blog/post/2026-11-30-how-to-test-all-five-parentbased-sampler-branches-with-local-and-remote-span-contexts/view).
6. **Protect downstream Collector pipelines**: If you also run multi-tier probabilistic sampling in the Collector, verify your processors preserve sampling metadata as detailed in [Preserve OTel Probabilistic Log Sampler Threshold Attributes in Transforms](https://oneuptime.com/blog/post/2026-12-04-preserve-otel-probabilistic-log-sampler-threshold-attributes/view).
7. **Alert on live root sampling ratio**: Monitor `otel.sdk.span.started` (or Collector `otelcol_receiver_accepted_spans_total` in [OneUptime](https://oneuptime.com/docs/en/telemetry/open-telemetry)) so any silent fallback to `1.0` pages immediately rather than showing up on next month's telemetry bill.
