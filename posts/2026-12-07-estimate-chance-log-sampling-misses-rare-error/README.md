# Estimate the Chance Log Sampling Misses Every Occurrence of a Rare Error

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Logging, Log Sampling, OpenTelemetry, Observability, SRE, Probability

Description: Calculate the exact probability that log sampling misses every occurrence of a rare error across independent events, Poisson windows, and hashed keys, then fix it with stratified OTel routing.

You cut log ingest costs by setting probabilistic log sampling to 1% across your production services. Three weeks later, an enterprise customer files an urgent ticket reporting 50 checkout failures over the past 24 hours. You open your log explorer, filter by their tenant ID and `ERROR` severity, and get back **zero records** - not fewer logs, literally zero.

Most engineers intuitively assume that 50 failures at 1% sampling should show up at least once, or at least half the time. In reality, even if every single error got an independent coin flip, 50 occurrences at 1% sampling still carry a **60.50%** chance of disappearing completely. Worse, if your OpenTelemetry Collector hashes on `trace_id` or `tenant.id` and all 50 failures belong to a single broken customer, the miss probability jumps to **99.00%**.

OpenTelemetry's [Sampling documentation](https://opentelemetry.io/docs/concepts/sampling/) explains that representativeness works well for high-volume healthy traffic (a 1% sample of 100 million requests accurately characterizes latency percentiles), while explicitly warning about the opportunity cost of missing critical events when sampling is poorly designed. Rare errors sit in the exact opposite statistical regime: you do not need a representative sample of a rare bug; you need **at least one sighting** before it becomes a customer escalation.

Every analytical formula in this guide was cross-checked against 100,000-trial Monte Carlo simulations in Python, and every OpenTelemetry Collector configuration and correlated-key failure mode was executed live in Go against pinned `opentelemetry-collector` and `opentelemetry-collector-contrib v0.166.0` components.

## Model 1: Independent Per-Event Log Sampling

Start with the optimistic baseline: every occurrence of a rare error receives an **independent** Bernoulli trial with retention probability `p` (for example, `p = 0.01` at 1% sampling) and drop probability `1 - p`.

For the sampler to miss **every single one** of `n` independent occurrences, all `n` coin flips must land on drop:

```text
P(miss all n)       = (1 - p)^n
P(see at least one) = 1 - (1 - p)^n
```

To plan backwards from a target detection confidence `C` (such as `0.95` for 95% confidence or `0.99` for 99% confidence), solve `(1 - p)^n <= 1 - C` for `n`:

```text
n_required = ceil( ln(1 - C) / ln(1 - p) )
```

For small sampling rates (`p <= 0.10`), the Taylor approximation `ln(1 - p) ≈ -p` gives a fast mental rule of thumb during incident reviews:

- **50% confidence (coin flip):** `n_50 ≈ 0.69 / p`
- **95% confidence (Rule of 3):** `n_95 ≈ 3.0 / p` (at 1%, roughly 300 errors)
- **99% confidence (Rule of 4.6):** `n_99 ≈ 4.6 / p` (at 1%, roughly 460 errors)

### Exact Miss Probability Matrix: `(1 - p)^n`

The numbers below show how quickly low uniform sampling rates turn rare bugs invisible, even under the best-case assumption of perfectly independent events:

| Raw occurrences (`n`) | 0.1% sampling (`p=0.001`) | 1.0% sampling (`p=0.01`) | 5.0% sampling (`p=0.05`) | 10.0% sampling (`p=0.10`) | 25.0% sampling (`p=0.25`) |
| --- | --- | --- | --- | --- | --- |
| **1** | 99.90% | 99.00% | 95.00% | 90.00% | 75.00% |
| **5** | 99.50% | 95.10% | 77.38% | 59.05% | 23.73% |
| **10** | 99.00% | **90.44%** | 59.87% | 34.87% | 5.63% |
| **25** | 97.53% | 77.78% | 27.74% | 7.18% | 0.08% |
| **50** | 95.12% | **60.50%** | 7.69% | 0.52% | 0.00% |
| **100** | 90.48% | 36.60% | 0.59% | 0.00% | 0.00% |
| **500** | 60.64% | 0.66% | 0.00% | 0.00% | 0.00% |

### Independent Occurrences Required for 50%, 95%, and 99% Detection

| Sampling rate (`p`) | 50% confidence (`n_50`) | 95% confidence (`n_95`) | 99% confidence (`n_99`) |
| --- | --- | --- | --- |
| **0.1%** | 693 | 2,995 | 4,603 |
| **0.5%** | 139 | 598 | 919 |
| **1.0%** | 69 | **299** | **459** |
| **2.0%** | 35 | 149 | 228 |
| **5.0%** | 14 | 59 | 90 |
| **10.0%** | 7 | 29 | 44 |
| **25.0%** | 3 | 11 | 17 |
| **50.0%** | 1 | 5 | 7 |

At 1% sampling, a bug has to hit production **299 independent times** just to reach a 95% chance of leaving a single trace in your logs, and **459 times** to reach 99% confidence. Even at 10% sampling, a bug that occurs 10 times still goes completely unseen more than a third of the time (**34.87%**).

## Model 2: Poisson Arrival Windows and Time to First Sighting

During a canary rollout or post-deploy soak test, you usually do not know the total occurrence count `n` in advance. Instead, you reason about an **error arrival rate** `lambda` (for example, `0.5` rare errors per hour, or 12 per day) over an **observation window** `T` (such as a 24-hour soak).

When events arrive as a Poisson process with rate `lambda` and each event is independently retained with probability `p`, the surviving log stream is a **thinned Poisson process** with effective rate `lambda * p`. The probability of seeing **zero** occurrences during window `T` is:

```text
P(zero sightings in window T) = e^(-lambda * p * T)
```

Because the waiting time until the first event in a Poisson process follows an Exponential distribution with rate `lambda * p`, the exact time-to-first-sighting quantiles are:

```text
T_C  = -ln(1 - C) / (lambda * p)

T_50 = ln(2)   / (lambda * p) ≈ 0.693 / (lambda * p)   # Median wait
T_95 = ln(20)  / (lambda * p) ≈ 2.996 / (lambda * p)   # 95th percentile wait
T_99 = ln(100) / (lambda * p) ≈ 4.605 / (lambda * p)   # 99th percentile wait
```

Consider a rare payment reconciliation race condition firing 12 times per day (`lambda = 0.5` errors/hour):

| Sampling rate (`p`) | `P(zero seen in 24h)` | Median wait (`T_50`) | 95th-percentile wait (`T_95`) | 99th-percentile wait (`T_99`) |
| --- | --- | --- | --- | --- |
| **100.0%** (unsampled) | **0.00%** | 1.4 hours | 6.0 hours (0.2 days) | 9.2 hours (0.4 days) |
| **25.0%** | 4.98% | 5.5 hours | 24.0 hours (1.0 day) | 36.8 hours (1.5 days) |
| **10.0%** | 30.12% | 13.9 hours | 59.9 hours (2.5 days) | 92.1 hours (3.8 days) |
| **5.0%** | 54.88% | 27.7 hours | 119.8 hours (5.0 days) | 184.2 hours (7.7 days) |
| **1.0%** | **88.69%** | 138.6 hours (5.8 days) | **599.1 hours (25.0 days)** | **921.0 hours (38.4 days)** |

At 1% sampling, a bug happening 12 times every single day has an **88.69% chance of remaining completely invisible through your entire 24-hour canary bake**. By the time you reach 95% confidence of seeing even one log line, **25 days** have passed and the offending commit is buried under dozens of subsequent releases.

One crucial caveat: if a single failing request or broken tenant produces a burst of errors, `lambda` must represent the arrival rate of **independent correlation keys** (such as failing traces per hour), not raw log lines per hour.

## Model 3: The Correlated-Key Trap (Trace ID and Tenant Hashing)

The independent model `(1 - p)^n` is already sobering, yet production OpenTelemetry pipelines routinely perform **orders of magnitude worse** because probabilistic samplers do not flip an independent coin per log line.

In OpenTelemetry Collector Contrib [`v0.166.0`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/README.md), [`probabilisticsamplerprocessor/logsprocessor.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/logsprocessor.go) makes a **deterministic** hash decision per correlation key so that related logs stay together:

- By default (`attribute_source: traceID`), the processor derives randomness from the 16-byte `TraceID` (using FNV hashing in `hash_seed` mode or 56-bit W3C randomness in `proportional` / `equalizing` mode).
- When configured with `attribute_source: record` and `from_attribute: tenant.id` (or `user.id`, `session.id`, `service.instance.id`), the processor hashes that attribute value deterministically using `hash_seed`.

That determinism is essential for trace completeness, but it collapses your effective trial count. Suppose a bug emits `m` error logs per correlation key across `k` distinct keys (`n = k * m` raw errors total). Every single log carrying the same hashed key lands in the **exact same bucket** - either all `m` logs pass, or all `m` logs vanish:

```text
Total raw error logs : n = k * m
Independent flips    : k          (NOT n!)
Actual miss chance   : P(miss all) = (1 - p)^k
```

```mermaid
flowchart TD
    BUG["Rare bug emits 500 ERROR logs for 1 enterprise tenant"] --> SPLIT{"How does your log sampler decide?"}
    SPLIT -->|"Independent per-record flip (n=500, p=1%)"| IND["500 independent Bernoulli trials"]
    IND --> IND_RES["P(miss all 500) = 0.99^500 = 0.66% (looks safe!)"]
    SPLIT -->|"Deterministic hash on tenant.id (k=1, p=1%)"| CORR["1 single FNV hash bucket for all 500 logs"]
    CORR --> CORR_RES["P(miss all 500) = 0.99^1 = 99.00% (150x higher miss risk!)"]
    CORR_RES --> OUTCOME["All 500 logs drop or all 500 keep (0 partial visibility)"]
```

Look at what happens in practice when a single enterprise tenant hits a schema edge case 50 times in a row under 1% `tenant.id`-keyed sampling versus stratified severity sampling:

```mermaid
sequenceDiagram
    participant C as Broken Enterprise Tenant
    participant App as Checkout API
    participant Col as OTel Collector
    participant OU as OneUptime Logs

    rect rgb(255, 240, 240)
        Note over C,OU: Uniform 1% Sampling Hashed on tenant.id (k = 1)
        C->>App: Request #1 (fails with schema error)
        App->>Col: ERROR log (tenant.id=acme-corp)
        Col-->>Col: fnv(acme-corp, seed=42) >= threshold -> DROP
        C->>App: Requests #2 through #50 (same failure)
        App->>Col: 49 more ERROR logs (tenant.id=acme-corp)
        Col-->>Col: Exact same hash bucket -> DROP ALL 49
        Note over OU: 0 / 50 ERROR logs stored (99.0% miss chance)
    end

    rect rgb(235, 250, 240)
        Note over C,OU: Stratified Routing (100% ERROR, 1% INFO)
        C->>App: Request #1 (fails with schema error)
        App->>Col: ERROR log (severity_number=17)
        Col->>OU: routing/severity -> logs/errors (100% kept)
        Note over OU: Error #1 visible immediately (0.0% miss chance)
    end
```

### Live Reproduction Against `probabilisticsamplerprocessor v0.166.0`

Running three controlled 1,000-incident simulations directly against `github.com/open-telemetry/opentelemetry-collector-contrib/processor/probabilisticsamplerprocessor v0.166.0` (`sampling_percentage: 1`, `hash_seed: 42`) confirms the exact all-or-nothing collapse:

```text
=== Experiment A: Correlated-Key Trap in probabilisticsamplerprocessor@v0.166.0 (1% sampling) ===
  A1 (1,000 single-trace incidents x 50 errors, traceID hash 1%): 0/50 kept=992 (99.2%), 50/50 kept=8 (0.8%), partial=0
  A2 (1,000 single-tenant bugs x 500 errors, tenant.id hash 1%):  0/500 kept=991 (99.1%), 500/500 kept=9 (0.9%), partial=0
  A3 (1,000 incidents x 50 independent traces, traceID hash 1%):  0/50 kept=621 (62.1%), >=1 kept=379 (37.9%) [theory=60.5% missed]
```

Notice `partial=0` in both A1 and A2:

- **Single-trace error cascades (`A1`):** A failing request that logs 50 `ERROR` lines across retries and downstream microservices still receives only **1** `TraceID` hash evaluation. **992 out of 1,000** incidents produced `0/50` retained logs.
- **Single-tenant bugs (`A2`):** When hashing on `tenant.id`, **991 out of 1,000** customers hitting 500 errors each left **zero** log records behind - even though the naive independent formula `(0.99)^500` claimed a `0.66%` miss risk.
- **Independent traces (`A3`):** Only when all 50 errors carried 50 distinct `TraceID`s did the miss rate drop toward the theoretical independent curve (**62.1%** empirical vs **60.5%** analytical).

### Two Multipliers That Make Miss Probability Even Worse

Before trusting even the correlated-key formula `(1 - p)^k`, verify that your pipeline is not silently reducing `p` even further:

1. **Compounded app + Collector sampling:** If an in-process logger (`zerolog`, `zap`) drops 90% of logs before OTLP export and the Collector samples another 10%, your effective `p` collapses to `0.10 * 0.10 = 0.01`. See [Detect Compounded Log Loss Across App Loggers and OTel Collector Sampling](https://oneuptime.com/blog/post/2026-12-07-detect-compounded-log-loss-app-logger-otel-collector-sampling/view) for detecting double sampling.
2. **Missing randomness under `fail_closed: true`:** In `v0.166.0`, `fail_closed` defaults to `true`. Any background job, cron worker, or startup crash log that lacks both a non-zero `TraceID` and a configured `from_attribute` receives `p = 0` (**100% guaranteed miss**). See [Diagnose Logs Refused for Missing Randomness in OTel Probabilistic Sampler](https://oneuptime.com/blog/post/2026-12-03-diagnose-missing-randomness-opentelemetry-log-sampler/view) and [Choose a Fallback Key for Logs Without Trace IDs in OTel Probabilistic Sampler](https://oneuptime.com/blog/post/2026-12-03-fallback-key-opentelemetry-probabilistic-log-sampler/view).

## Model 4: Inverse Planning and Why Uniform Sampling Cannot Win

Now flip the question for capacity planning: given a rare bug that hits `k` independent keys (distinct traces, tenants, or ungrouped events) and a minimum detection confidence `C`, what uniform sampling rate `p_min` is mathematically required?

```text
(1 - p_min)^k = 1 - C
p_min         = 1 - (1 - C)^(1 / k)
```

| Distinct affected keys (`k`) | `p_min` for 95% confidence | `p_min` for 99% confidence | Daily ingest at 95% rate (of 50 GB/day raw) |
| --- | --- | --- | --- |
| **1** (single tenant or single trace) | **95.00%** | **99.00%** | 47.50 GB/day (5% savings) |
| **2** | 77.64% | 90.00% | 38.82 GB/day (22% savings) |
| **5** | **45.07%** | 60.19% | 22.54 GB/day (55% savings) |
| **10** | 25.89% | **36.90%** | 12.94 GB/day (74% savings) |
| **25** | 11.29% | 16.82% | 5.65 GB/day (89% savings) |
| **50** | 5.82% | 8.80% | 2.91 GB/day (94% savings) |
| **100** | 2.95% | 4.50% | 1.48 GB/day (97% savings) |

This table exposes the fundamental impossibility of uniform log sampling: **cost control and rare-error visibility pull `p` in opposite directions.** To protect a 5-trace bug with 95% confidence, you must pay to ingest **45.07%** of all `INFO` and `DEBUG` noise. To protect a single-customer bug, you essentially cannot sample at all (**95%+**).

### Why Stratified Severity Sampling Breaks the Trade-Off

Production log streams are heavily skewed by severity. Take a typical 100M logs/day (~50 GB/day at 500 bytes/record) fleet split as **88% `INFO`/`DEBUG`**, **10% `WARN`**, and **2% `ERROR`/`FATAL`**:

| Strategy | Retained `INFO`/`DEBUG` | Retained `WARN` | Retained `ERROR`/`FATAL` | Total volume kept | Cost reduction | Miss chance on 10 rare errors | Miss chance on 1 broken tenant |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Unsampled baseline** | 100% (44.00 GB) | 100% (5.00 GB) | 100% (1.00 GB) | 50.00 GB/day | 0.0% | 0.00% | 0.00% |
| **Uniform 1% sampling** | 1% (0.44 GB) | 1% (0.05 GB) | 1% (0.01 GB) | 0.50 GB/day | 99.0% | **90.44%** | **99.00%** |
| **Uniform 45% sampling** | 45% (19.80 GB) | 45% (2.25 GB) | 45% (0.45 GB) | 22.50 GB/day | 55.0% | 0.25% | **55.00%** |
| **Stratified (100% ERR / 25% WARN / 1% INFO)** | 1% (0.44 GB) | 25% (1.25 GB) | **100% (1.00 GB)** | **2.69 GB/day** | **94.6%** | **0.00%** | **0.00%** |

Stratified sampling cuts log storage spend by **94.6%** while driving your rare-error miss probability all the way down to **0.00%** - even for a single occurrence affecting one customer with no `trace_id`.

## Diagnostic Calculator: Estimate Your Own Rare-Error Miss Budget

Before touching your Collector configuration, run your actual numbers (current sampling rate, estimated rare-error frequency, correlation unit, and canary window) through this zero-dependency Python 3 script. Save it as `sampling_miss_budget.py`:

```python
#!/usr/bin/env python3
"""Estimate the probability that log sampling misses every occurrence of a rare error."""

from __future__ import annotations

import argparse
import math
import random
import sys


def miss_prob_independent(p: float, n: int) -> float:
    """Exact P(miss all n) when each occurrence gets an independent retention flip p."""
    if not 0.0 <= p <= 1.0:
        raise ValueError("Sampling probability p must be between 0 and 1.")
    if n < 0:
        raise ValueError("Occurrences n must be >= 0.")
    if p == 1.0:
        return 0.0 if n > 0 else 1.0
    if p == 0.0:
        return 1.0
    return (1.0 - p) ** n


def miss_prob_correlated(p: float, distinct_keys: int) -> float:
    """Exact P(miss all) when errors share k hashed keys (trace_id, tenant.id, etc.)."""
    return miss_prob_independent(p, distinct_keys)


def required_occurrences(p: float, confidence: float) -> int:
    """Minimum independent occurrences n needed so P(>= 1 seen) >= confidence."""
    if not 0.0 < p <= 1.0:
        raise ValueError("Sampling probability p must be in (0, 1].")
    if not 0.0 < confidence < 1.0:
        raise ValueError("Confidence must be in (0, 1).")
    if p == 1.0:
        return 1
    return math.ceil(math.log(1.0 - confidence) / math.log(1.0 - p))


def min_sampling_rate(k: int, confidence: float) -> float:
    """Minimum sampling rate p needed so k independent units reach target confidence."""
    if k <= 0:
        raise ValueError("Independent units k must be >= 1.")
    if not 0.0 < confidence < 1.0:
        raise ValueError("Confidence must be in (0, 1).")
    return 1.0 - (1.0 - confidence) ** (1.0 / k)


def poisson_miss_prob(rate_per_hour: float, p: float, hours: float) -> float:
    """Exact P(zero sightings in T hours) for Poisson arrivals at rate lambda."""
    if rate_per_hour < 0 or hours < 0 or not 0.0 <= p <= 1.0:
        raise ValueError("rate_per_hour >= 0, hours >= 0, and 0 <= p <= 1 required.")
    return math.exp(-rate_per_hour * p * hours)


def time_to_first_sighting_hours(rate_per_hour: float, p: float, confidence: float) -> float:
    """Quantile T_C (hours) until first sighting with probability C."""
    if not 0.0 < confidence < 1.0:
        raise ValueError("Confidence must be in (0, 1).")
    if rate_per_hour < 0 or not 0.0 <= p <= 1.0:
        raise ValueError("rate_per_hour >= 0 and 0 <= p <= 1 required.")
    if rate_per_hour == 0 or p == 0:
        return math.inf
    return -math.log(1.0 - confidence) / (rate_per_hour * p)


def format_hours(hours: float) -> str:
    """Format waiting time in hours, rendering infinite waits cleanly."""
    return "never" if math.isinf(hours) else f"{hours:.1f}h"


def monte_carlo_check(
    p: float,
    n: int,
    distinct_keys: int,
    rate_per_hour: float | None,
    hours: float | None,
    trials: int = 100_000,
    seed: int = 42,
) -> dict[str, float]:
    """Cross-check analytical formulas via Monte Carlo simulation."""
    rng = random.Random(seed)
    indep_misses = 0
    corr_misses = 0
    for _ in range(trials):
        if all(rng.random() >= p for _ in range(n)):
            indep_misses += 1
        if all(rng.random() >= p for _ in range(distinct_keys)):
            corr_misses += 1

    result = {
        "independent_sim": indep_misses / trials,
        "correlated_sim": corr_misses / trials,
    }

    if rate_per_hour is not None and hours is not None:
        eff_rate = rate_per_hour * p
        poisson_misses = 0
        for _ in range(trials):
            if eff_rate == 0.0 or rng.expovariate(eff_rate) > hours:
                poisson_misses += 1
        result["poisson_sim"] = poisson_misses / trials

    return result


def main(argv: list[str]) -> int:
    parser = argparse.ArgumentParser(
        description="Estimate rare-error miss probability under probabilistic log sampling."
    )
    parser.add_argument("--rate", type=float, required=True, help="Sampling rate percentage (e.g., 1 for 1%%)")
    parser.add_argument("--occurrences", type=int, required=True, help="Total raw error log occurrences (n)")
    parser.add_argument(
        "--distinct-keys",
        type=int,
        help="Distinct hashed keys (trace_id / tenant.id). Defaults to --occurrences.",
    )
    parser.add_argument("--lambda-per-hour", type=float, help="Rare error arrival rate per hour")
    parser.add_argument("--window-hours", type=float, default=24.0, help="Observation window in hours")
    parser.add_argument("--confidence", type=float, default=0.95, help="Target detection confidence (0-1)")
    parser.add_argument("--simulate", type=int, default=0, help="Run N Monte Carlo trials to cross-check")
    args = parser.parse_args(argv)

    if not 0.0 <= args.rate <= 100.0:
        parser.error("--rate must be between 0 and 100.")
    if args.occurrences < 1:
        parser.error("--occurrences must be >= 1.")
    if not 0.0 < args.confidence < 1.0:
        parser.error("--confidence must be strictly between 0 and 1 (e.g., 0.95).")
    if args.lambda_per_hour is not None and args.lambda_per_hour < 0:
        parser.error("--lambda-per-hour must be >= 0.")
    if args.window_hours < 0:
        parser.error("--window-hours must be >= 0.")
    if args.simulate < 0:
        parser.error("--simulate must be >= 0.")

    p = args.rate / 100.0
    n = args.occurrences
    k = args.distinct_keys if args.distinct_keys is not None else n
    if k < 1 or k > n:
        parser.error("--distinct-keys must be between 1 and --occurrences.")

    p_miss_ind = miss_prob_independent(p, n)
    p_miss_corr = miss_prob_correlated(p, k)
    p_min_ind = min_sampling_rate(n, args.confidence)
    p_min_corr = min_sampling_rate(k, args.confidence)

    print(f"Sampling rate (p)          : {args.rate:.2f}% (p = {p:.4f})")
    print(f"Total error logs (n)       : {n}")
    print(f"Distinct hashed keys (k)   : {k}")
    print(f"Naive independent miss     : {p_miss_ind * 100:.2f}%  (detection: {(1 - p_miss_ind) * 100:.2f}%)")
    print(f"Key-correlated actual miss : {p_miss_corr * 100:.2f}%  (detection: {(1 - p_miss_corr) * 100:.2f}%)")
    print(f"Min rate for {args.confidence*100:.0f}% conf (n={n}): {p_min_ind * 100:.2f}%")
    print(f"Min rate for {args.confidence*100:.0f}% conf (k={k}): {p_min_corr * 100:.2f}%")
    if p == 0.0:
        print(f"Independent events needed for 95% / 99% at {args.rate:.2f}%: never (p = 0%)")
    else:
        print(
            f"Independent events needed for 95% / 99% at {args.rate:.2f}%: "
            f"{required_occurrences(p, 0.95)} / {required_occurrences(p, 0.99)}"
        )

    if args.lambda_per_hour is not None:
        p_miss_win = poisson_miss_prob(args.lambda_per_hour, p, args.window_hours)
        t50 = time_to_first_sighting_hours(args.lambda_per_hour, p, 0.50)
        t95 = time_to_first_sighting_hours(args.lambda_per_hour, p, 0.95)
        t99 = time_to_first_sighting_hours(args.lambda_per_hour, p, 0.99)
        print(f"Poisson P(0 seen in {args.window_hours:g}h) : {p_miss_win * 100:.2f}%")
        print(
            f"Time to first sighting     : "
            f"T50={format_hours(t50)}, T95={format_hours(t95)}, T99={format_hours(t99)}"
        )

    if args.simulate > 0:
        sim = monte_carlo_check(
            p=p,
            n=n,
            distinct_keys=k,
            rate_per_hour=args.lambda_per_hour,
            hours=args.window_hours if args.lambda_per_hour is not None else None,
            trials=args.simulate,
        )
        print(f"\nMonte Carlo cross-check ({args.simulate:,} trials, seed=42):")
        print(
            f"  Independent miss : analytical={p_miss_ind*100:.2f}% vs simulated={sim['independent_sim']*100:.2f}% "
            f"(diff={abs(p_miss_ind - sim['independent_sim'])*100:.2f}%)"
        )
        print(
            f"  Correlated miss  : analytical={p_miss_corr*100:.2f}% vs simulated={sim['correlated_sim']*100:.2f}% "
            f"(diff={abs(p_miss_corr - sim['correlated_sim'])*100:.2f}%)"
        )
        if "poisson_sim" in sim and args.lambda_per_hour is not None:
            p_miss_win = poisson_miss_prob(args.lambda_per_hour, p, args.window_hours)
            print(
                f"  Poisson window   : analytical={p_miss_win*100:.2f}% vs simulated={sim['poisson_sim']*100:.2f}% "
                f"(diff={abs(p_miss_win - sim['poisson_sim'])*100:.2f}%)"
            )

    return 0


if __name__ == "__main__":
    raise SystemExit(main(sys.argv[1:]))
```

Run it against two real scenarios with 100,000 Monte Carlo trials:

```bash
# Scenario 1: 50 errors across 5 failing traces at 1% sampling, arriving at 0.5/hr over 24h
python3 sampling_miss_budget.py --rate 1 --occurrences 50 --distinct-keys 5 \
  --lambda-per-hour 0.5 --window-hours 24 --simulate 100000

# Scenario 2: 500 errors hitting 1 enterprise tenant under 1% tenant-hashed sampling
python3 sampling_miss_budget.py --rate 1 --occurrences 500 --distinct-keys 1 --simulate 100000
```

Actual verified output:

```text
# Scenario 1
Sampling rate (p)          : 1.00% (p = 0.0100)
Total error logs (n)       : 50
Distinct hashed keys (k)   : 5
Naive independent miss     : 60.50%  (detection: 39.50%)
Key-correlated actual miss : 95.10%  (detection: 4.90%)
Min rate for 95% conf (n=50): 5.82%
Min rate for 95% conf (k=5): 45.07%
Independent events needed for 95% / 99% at 1.00%: 299 / 459
Poisson P(0 seen in 24h) : 88.69%
Time to first sighting     : T50=138.6h, T95=599.1h, T99=921.0h

Monte Carlo cross-check (100,000 trials, seed=42):
  Independent miss : analytical=60.50% vs simulated=60.61% (diff=0.11%)
  Correlated miss  : analytical=95.10% vs simulated=95.21% (diff=0.11%)
  Poisson window   : analytical=88.69% vs simulated=88.69% (diff=0.00%)

# Scenario 2
Sampling rate (p)          : 1.00% (p = 0.0100)
Total error logs (n)       : 500
Distinct hashed keys (k)   : 1
Naive independent miss     : 0.66%  (detection: 99.34%)
Key-correlated actual miss : 99.00%  (detection: 1.00%)
Min rate for 95% conf (n=500): 0.60%
Min rate for 95% conf (k=1): 95.00%
Independent events needed for 95% / 99% at 1.00%: 299 / 459

Monte Carlo cross-check (100,000 trials, seed=42):
  Independent miss : analytical=0.66% vs simulated=0.66% (diff=0.00%)
  Correlated miss  : analytical=99.00% vs simulated=99.02% (diff=0.02%)
```

### Decision Tree: Choosing the Right Sampling Architecture

Use your calculator output to select the right pipeline architecture:

```mermaid
flowchart TD
    START["Audit your log stream and rare-error budget"] --> Q1{"Can you afford to miss a rare ERROR or FATAL?"}
    Q1 -->|"No (production services, billing, auth)"| STRAT["Route severity_number >= 17 to 100% unsampled pipeline"]
    STRAT --> Q2{"Does INFO/DEBUG dominate >70% of ingest?"}
    Q2 -->|"Yes"| SAMPLE_INFO["Sample INFO/DEBUG at 1% to 5% and WARN at 10% to 25%"]
    Q2 -->|"No (errors dominate volume)"| STORM["Fix noisy error loops first + add count/error_rate storm alert"]
    SAMPLE_INFO --> GUARD["Attach count/error_rate metric + OneUptime Metrics Monitor"]
    Q1 -->|"Yes (non-critical debug/access telemetry)"| Q3{"Are errors clustered on 1 tenant or trace?"}
    Q3 -->|"Yes (small k)"| KEY["Hash on per-record UUID or raise p >= 1 - (1 - C)^(1/k)"]
    Q3 -->|"No (independent events)"| UNIF["Set p >= 1 - (1 - C)^(1/n) and verify with Monte Carlo"]
```

## Architectural Fix: Stratified Severity Sampling in OTel Collector `v0.166.0`

To guarantee `0.00%` miss probability on rare errors while keeping 90%+ ingest savings, separate `ERROR`/`FATAL` logs from high-volume `INFO`/`DEBUG` traffic inside your OpenTelemetry Collector.

Always match on OpenTelemetry's standardized numeric [`SeverityNumber`](https://opentelemetry.io/docs/specs/otel/logs/data-model/) field rather than `severity_text`, because SDKs vary wildly in string capitalization (`"err"`, `"ERROR"`, `"Error"`, `"CRITICAL"`):

- `1-8`: `TRACE` / `DEBUG`
- `9-12`: `INFO`
- `13-16`: `WARN`
- `17-20`: `ERROR`
- `21-24`: `FATAL`

```mermaid
flowchart LR
    APP["Services (OTLP gRPC/HTTP)"] --> RX["otlp receiver"]
    RX --> RT["routing/severity connector (by log.severity_number)"]
    RT -->|"severity_number >= 17"| ERR["logs/errors (100% unsampled)"]
    RT -->|"13 <= severity_number <= 16"| WARN["logs/warn (probabilistic_sampler 25%)"]
    RT -->|"default (INFO/DEBUG/TRACE)"| INFO["logs/info (probabilistic_sampler 1%)"]
    ERR --> OU["otlp_http/oneuptime (https://oneuptime.com/otlp)"]
    ERR --> CNT["count/error_rate connector"]
    CNT --> MET["metrics/error_rate -> otlp_http/oneuptime"]
    WARN --> OU
    INFO --> OU
```

### Option 1 (Recommended): `routing` Connector + `count` Connector for Error-Storm Metering

Using [`routingconnector`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/README.md) keeps `ERROR` and `FATAL` logs completely out of `probabilistic_sampler` - so they can never be dropped by `hash_seed` buckets, `fail_closed`, or missing `TraceID`s. Attaching [`countconnector`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/countconnector/README.md) directly to `logs/errors` (instead of `logs/in`) avoids cloning 98% of `INFO`/`WARN` log batches in memory while giving you an exact error-rate metric for alerting.

Export directly to [OneUptime OpenTelemetry](https://oneuptime.com/docs/en/telemetry/open-telemetry) using the [`otlp_http`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/README.md) exporter (note that `otlp_http` replaces the deprecated `otlphttp` alias in `v0.166.0`):

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

connectors:
  routing/severity:
    default_pipelines: [logs/info]
    error_mode: ignore
    table:
      - condition: log.severity_number >= 17
        pipelines: [logs/errors]
      - condition: log.severity_number >= 13
        pipelines: [logs/warn]

  count/error_rate:
    logs:
      log.error.record.count:
        description: Unsampled ERROR and FATAL log count for error-storm detection
        conditions:
          - severity_number >= 17
        attributes:
          - key: service.name
            default_value: unknown

processors:
  probabilistic_sampler/warn_25:
    sampling_percentage: 25
    mode: hash_seed
    hash_seed: 42
    attribute_source: traceID
    from_attribute: log.record.uid
    fail_closed: false

  probabilistic_sampler/info_1:
    sampling_percentage: 1
    mode: hash_seed
    hash_seed: 42
    attribute_source: traceID
    from_attribute: log.record.uid
    fail_closed: true

  batch:
    send_batch_size: 4096
    timeout: 2s

exporters:
  otlp_http/oneuptime:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: ${env:ONEUPTIME_INGESTION_KEY}
    compression: gzip
    retry_on_failure:
      enabled: true
      initial_interval: 5s
      max_interval: 30s
      max_elapsed_time: 300s

service:
  pipelines:
    logs/in:
      receivers: [otlp]
      exporters: [routing/severity]

    logs/errors:
      receivers: [routing/severity]
      processors: [batch]
      exporters: [otlp_http/oneuptime, count/error_rate]

    logs/warn:
      receivers: [routing/severity]
      processors: [probabilistic_sampler/warn_25, batch]
      exporters: [otlp_http/oneuptime]

    logs/info:
      receivers: [routing/severity]
      processors: [probabilistic_sampler/info_1, batch]
      exporters: [otlp_http/oneuptime]

    metrics/error_rate:
      receivers: [count/error_rate]
      processors: [batch]
      exporters: [otlp_http/oneuptime]
```

Watch one subtle `countconnector v0.166.0` detail we caught during live verification: entries under `count.*.logs.*.attributes` only read **record, scope, or resource attributes** (such as `service.name`), NOT top-level `LogRecord` fields like `severity_text`. If you list a key that does not exist as an attribute and omit `default_value`, `countconnector` silently skips counting the record (emitting no data point for it). Always include `default_value` on every attribute dimension in `countconnector`.

### Option 2 (Single Pipeline): `transform` + `sampling_priority`

If you want a single logs pipeline without connectors, stamp a numeric `sampling.priority` attribute with `transform` before `probabilistic_sampler` (see [Set Percentage-Based Log Priorities in OTel Probabilistic Sampler](https://oneuptime.com/blog/post/2026-12-03-log-sampling-priority-opentelemetry-probabilistic-sampler/view) for deeper coverage):

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  transform/severity_priority:
    error_mode: ignore
    log_statements:
      - context: log
        statements:
          - set(log.attributes["sampling.priority"], 100) where log.severity_number >= 17
          - set(log.attributes["sampling.priority"], 25) where log.severity_number >= 13 and log.severity_number < 17

  probabilistic_sampler/tiered:
    sampling_percentage: 1
    mode: hash_seed
    hash_seed: 42
    attribute_source: traceID
    from_attribute: log.record.uid
    sampling_priority: sampling.priority
    fail_closed: true

  batch:
    send_batch_size: 4096
    timeout: 2s

exporters:
  otlp_http/oneuptime:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: ${env:ONEUPTIME_INGESTION_KEY}
    compression: gzip

service:
  pipelines:
    logs:
      receivers: [otlp]
      processors: [transform/severity_priority, probabilistic_sampler/tiered, batch]
      exporters: [otlp_http/oneuptime]
```

**Subtle `v0.166.0` behavior difference between Option 1 and Option 2:** When inspecting [`sampler_mode.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/probabilisticsamplerprocessor/sampler_mode.go) and running live Go tests, we noticed that `newMissingRandomnessMethod()` returns `sampling.AllProbabilitiesRandomness` (all 56 bits set). Because `priorityFunc` runs *after* `fail_closed`, any trace-less log carrying a non-zero `sampling.priority` (even `25` on a `WARN` log!) passes 100% of the time when `log.record.uid` is absent. Option 1 (`routing` connector) keeps severity routing, error metering, and sampler edge cases completely decoupled.

| Capability | Option 1: `routing` Connector | Option 2: `transform` + `sampling_priority` |
| --- | --- | --- |
| Rare trace-less `ERROR` guaranteed 100% kept | **Yes** (never enters sampler) | Yes (`sampling.priority: 100` overrides `fail_closed`) |
| Trace-less `WARN` honors `fail_closed` / target rate | **Yes** (configurable per tier) | No (any non-zero priority passes 100% without randomness) |
| Dedicated unsampled error-storm metric (`count`) | **Yes** (zero cloning of `INFO` logs) | Requires separate `count` exporter on full stream |
| Independent `batch` / exporter routing per severity | **Yes** (e.g., cold S3 archive for `INFO`) | No (single shared pipeline) |
| YAML compactness | Moderate (4 log pipelines + 1 metrics) | High (1 log pipeline) |

## Guarding Against Error Storms on an Unsampled Error Pipeline

Whenever a team moves `ERROR` and `FATAL` logs to 100% retention, the immediate SRE question is valid: *"What stops a tight retry loop from flooding our ingest budget with 10 million identical `ERROR` lines?"*

Protect the unsampled error tier with two guardrails instead of re-introducing blind uniform sampling:

1. **Alert immediately on the pre-export `log.error.record.count` metric:** Because `count/error_rate` exports `log.error.record.count` to OneUptime (or Prometheus), alert whenever a service spikes above both an absolute floor and its recent baseline:

```yaml
groups:
  - name: unsampled-error-pipeline-guards
    interval: 30s
    rules:
      - alert: UnsampledErrorLogStorm
        expr: |
          sum by (service_name) (rate(log_error_record_count_total[5m])) > 500
          and
          sum by (service_name) (rate(log_error_record_count_total[5m]))
            > 5 * sum by (service_name) (rate(log_error_record_count_total[1h] offset 10m))
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "Error log storm detected for {{ $labels.service_name }}"
          description: "Unsampled ERROR/FATAL volume exceeded 500 logs/sec and 5x baseline."
```

   **Prometheus temporality note (`v0.166.0`):** `countconnector` emits **delta** monotonic sums (`AggregationTemporalityDelta`). If you export `metrics/error_rate` to Prometheus (via `prometheus`, `prometheusremotewrite`, or Prometheus OTLP ingestion), insert the `delta_to_cumulative` processor (`deltatocumulativeprocessor`) before `batch` in `metrics/error_rate` so Prometheus scrapes a true cumulative counter instead of resetting on non-contiguous batches or dropping delta samples. Under the default `translation_strategy: UnderscoreEscapingWithSuffixes`, `log.error.record.count` is exposed as `log_error_record_count_total` with label `service_name` (drop `_total` if you configure `UnderscoreEscapingWithoutSuffixes`).

2. **Pair with OneUptime Monitors and Ingestion Budgets:** Configure a [OneUptime Metrics Monitor](https://oneuptime.com/docs/en/monitor/metrics-monitor) on `log.error.record.count` to page on-call within two minutes of an error storm, add a [OneUptime Logs Monitor](https://oneuptime.com/docs/en/monitor/logs-monitor) for critical error patterns, and set [OneUptime Ingestion Budgets](https://oneuptime.com/docs/en/telemetry/ingestion-budgets) as a hard ceiling so a runaway crash loop cannot create an unbounded bill while still guaranteeing that the first errors of every incident always land intact.

## End-to-End Verification

### 1. Live `otelcol v0.166.0` Schema and Pipeline Verification

Both Collector YAML configurations above were validated using `otelcol v0.166.0` config unmarshaling (`fileprovider`, `envprovider`, `otlpreceiver`, `routingconnector`, `countconnector`, `probabilisticsamplerprocessor`, `transformprocessor`, `batchprocessor`, `otlphttpexporter`, and `otelconftelemetry`) and executed against a 10,000-record mixed production batch (`8,800 INFO`, `1,000 WARN`, `199` common `ERROR`, plus **1 rare trace-less `ERROR`** carrying an empty `TraceID` and no `log.record.uid`):

```text
PASS schema validation: stratified-routing.yaml (otelcol v0.166.0)
PASS schema validation: priority-single-pipeline.yaml (otelcol v0.166.0)

=== Experiment B: Stratified routing/severity + count/error_rate Runtime Test ===
  Input : 10,000 logs (8,800 INFO, 1,000 WARN, 200 ERROR incl. 1 trace-less rare ERROR)
  Output: ERROR=200/200 (100.0%, rareFound=true), WARN=253/1000 (25.3%), INFO=97/8800 (1.10%)
  Total kept: 550/10000 (5.50% retained -> 94.50% volume reduction)
  count/error_rate metric log.error.record.count = 200

=== Experiment C: Single-Pipeline transform + sampling_priority Runtime Test ===
  Output: ERROR=200/200 (rareFound=true), WARN=253/1000 (warnNoTraceKept=true), INFO=97/8800
  Total kept: 550/10000 (5.50% retained)
```

Every single `ERROR` - including the 1 rare trace-less `ERROR` - survived untouched (`200/200`), total ingest volume dropped by **94.50%**, and `count/error_rate` emitted the exact pre-export metric count of `200`.

### 2. Live 30-Second Smoke Test Against Your Deployed Collector

Once you roll out the stratified Collector config, inject one synthetic trace-less `ERROR` log directly into the Collector's OTLP/HTTP endpoint and verify it appears immediately in [OneUptime Logs Explorer](https://oneuptime.com/docs/en/telemetry/logs-explorer):

```bash
#!/usr/bin/env bash
set -euo pipefail

COLLECTOR_URL="${COLLECTOR_URL:-http://localhost:4318/v1/logs}"
NOW_NS="$(date +%s)000000000"

# Send 1 rare trace-less ERROR log (SeverityNumber=17)
curl -sfS -X POST "${COLLECTOR_URL}" \
  -H "Content-Type: application/json" \
  -d "{
    \"resourceLogs\": [{
      \"resource\": {
        \"attributes\": [{\"key\": \"service.name\", \"value\": {\"stringValue\": \"checkout-api\"}}]
      },
      \"scopeLogs\": [{
        \"logRecords\": [{
          \"timeUnixNano\": \"${NOW_NS}\",
          \"severityNumber\": 17,
          \"severityText\": \"ERROR\",
          \"body\": {\"stringValue\": \"rare-sampling-smoke-test-${NOW_NS}\"}
        }]
      }]
    }]
  }"

echo "Sent rare trace-less ERROR marker: rare-sampling-smoke-test-${NOW_NS}"
```

Search for `rare-sampling-smoke-test-` in OneUptime Logs Explorer: if the single trace-less record shows up on the first attempt while your `INFO` throughput stays near 1%, your rare-error miss rate is now zero.

## Summary

- **Independent occurrences:** `P(miss all n) = (1 - p)^n`. At 1% sampling, 10 errors carry a **90.44%** miss risk, 50 errors carry a **60.50%** miss risk, and you need **299** occurrences for 95% confidence (**459** for 99%).
- **Poisson observation windows:** `P(zero sightings in T) = e^(-lambda * p * T)` and `T_95 ≈ 3 / (lambda * p)`. A bug firing 12 times/day at 1% sampling has an **88.69%** chance of vanishing across a 24-hour canary and a **25-day** 95th-percentile wait.
- **Correlated-key trap:** Deterministic hashing on `TraceID` or `tenant.id` shrinks `n = k * m` logs down to just `k` independent coin flips (`(1 - p)^k`). A single broken enterprise tenant hitting 500 errors at 1% tenant-keyed sampling still has a **99.00%** miss probability.
- **Inverse planning reality:** Protecting `k` rare units at confidence `C` requires `p_min = 1 - (1 - C)^(1 / k)`, making uniform low-rate sampling mathematically incompatible with rare-error reliability.
- **Production fix:** Route `log.severity_number >= 17` (`ERROR`/`FATAL`) onto an unsampled pipeline with OpenTelemetry Collector's `routing` connector, sample `INFO`/`DEBUG` at 1% to 5% for 90%+ savings, and attach the `count` connector plus OneUptime Metrics Monitors and Ingestion Budgets to catch error storms without dropping rare failures.
