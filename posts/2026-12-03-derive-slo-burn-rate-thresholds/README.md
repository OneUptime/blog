# How to Derive SLO Burn-Rate Thresholds from Error-Budget Spend

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: SLO, Error Budget, Burn Rate, Alerting, Prometheus, SRE

Description: Derive multi-window SLO burn-rate thresholds from your error-budget spend target for 7d, 28d, 30d, and 90d windows, with a Python calculator and verified PromQL rules.

Most SLO alerting guides hand you four burn-rate numbers from [Chapter 5 of the Google SRE Workbook](https://sre.google/workbook/alerting-on-slos/): `14.4x` over 1 hour, `6x` over 6 hours, `3x` over 24 hours, and `1x` over 3 days. Those numbers work cleanly for a 30-day rolling SLO. Copy them onto any other compliance window, and the budget math quietly breaks.

Here is what happens when you reuse the 30-day thresholds unchanged across 7-day, 28-day, and 90-day SLO windows:

| Hardcoded 30d Rule | 7d SLO (168h) Actual Spend | 28d SLO (672h) Actual Spend | 30d SLO (720h) Actual Spend | 90d SLO (2160h) Actual Spend |
|--------------------|----------------------------|-----------------------------|-----------------------------|------------------------------|
| `14.4x` over `1h`  | **8.57%** (4.3x too late)  | 2.14%                       | 2.00% (intended)            | **0.67%** (3x too noisy)     |
| `6x` over `6h`     | **21.43%** (4.3x too late) | 5.36%                       | 5.00% (intended)            | **1.67%** (3x too noisy)     |
| `3x` over `24h`    | **42.86%** (4.3x too late) | 10.71%                      | 10.00% (intended)           | **3.33%** (3x too noisy)     |
| `1x` over `72h`    | **42.86%** (4.3x too late) | 10.71%                      | 10.00% (intended)           | **3.33%** (3x too noisy)     |

On a 7-day SLO, a copied `6x` slow-page rule lets an incident burn more than a fifth of your weekly error budget before waking anyone up. On a 90-day SLO, `14.4x` pages after only 0.67% budget spend, creating unnecessary pages. And if you apply `14.4x` to a 90% availability SLO, the rule demands a 144% error rate and can never fire at all.

Instead of memorizing magic multipliers, you can derive every burn-rate threshold in one line of algebra from the error-budget percentage you are willing to spend, check two hard boundary inequalities to prove the rule is valid, and verify the resulting Prometheus alerting rules locally with `promtool`.

## Start from Budget Consumed, Not Magic Numbers

In [Google SRE Workbook Chapter 5](https://sre.google/workbook/alerting-on-slos/), burn-rate alerting begins with three quantities:

- **Error budget ratio (`B`)**: the fraction of bad events your SLO permits, `B = 1 - SLO`. For a 99.9% SLO, `B = 0.001` (0.1%).
- **Burn rate (`r`)**: how fast you consume error budget relative to steady-state spend across the compliance period `P`. A burn rate of `1x` consumes 100% of the budget at the exact end of `P`. Formally, `r = e / (1 - SLO)`, where `e` is the observed error ratio (`bad_events / total_events`).
- **Budget fraction consumed (`c`)**: the share of your total compliance-period error budget burned during an alerting window `W` at burn rate `r`.

Under roughly steady traffic, the fraction of budget consumed over a window `W` inside a compliance period `P` is:

```text
c = (r * W) / P
```

Solve for `r` to derive the burn-rate threshold directly from the budget fraction `c` you are willing to spend before firing:

```text
r = c * (P / W)
```

Keep `P` and `W` in the same time unit (hours is usually clearest). To turn `r` into the error-ratio threshold used inside PromQL rules, multiply by the error budget ratio:

```text
error_ratio_threshold = r * (1 - SLO)
```

```mermaid
flowchart LR
    C["Target budget spend c (e.g., 0.02)"] --> R["Burn-rate threshold r = c * (P / W)"]
    P["SLO compliance period P (e.g., 672h)"] --> R
    W["Long alerting window W (e.g., 1h)"] --> R
    SLO["SLO target (e.g., 0.999)"] --> EB["Error budget B = 1 - SLO"]
    R --> ET["Error-ratio threshold = r * B"]
    EB --> ET
    W --> SW["Short confirm window = W / 12"]
    R --> CHK["Verify bounds: 1 to 1 / B"]
    EB --> CHK
```

Plug in the 30-day (`P = 720h`) Google SRE Workbook targets and all four classic numbers drop out immediately:

- **2% in 1h**: `r = 0.02 * (720 / 1) = 14.4`
- **5% in 6h**: `r = 0.05 * (720 / 6) = 6.0`
- **10% in 24h**: `r = 0.10 * (720 / 24) = 3.0`
- **10% in 72h**: `r = 0.10 * (720 / 72) = 1.0`

Notice two structural consequences of `r = c * (P / W)`:

1. **The burn-rate multiplier `r` is independent of the SLO target** (`99%`, `99.9%`, `99.99%`) as long as `r` stays below the physical ceiling `1 / (1 - SLO)`. The SLO target only scales `error_ratio_threshold = r * (1 - SLO)`.
2. **Time to full budget exhaustion does not depend on `P`**:

```text
time_to_exhaustion = P / r = P / (c * P / W) = W / c
```

Spending 2% of your budget in 1 hour always exhausts 100% of the budget in `1h / 0.02 = 50 hours` (`2.08 days`), whether your compliance period is 7 days, 28 days, 30 days, or 90 days. Spending 5% in 6 hours always exhausts the budget in `6h / 0.05 = 120 hours` (`5.00 days`).

## The Two Hard Bounds Every Threshold Must Obey

Before you put any derived burn rate into production, verify that it sits between two mathematical walls:

```text
1 <= r <= 1 / (1 - SLO)
```

Substituting `r = c * (P / W)` expresses both bounds directly in terms of your chosen budget-spend fraction `c`:

```text
W / P  <=  c  <=  W / (P * (1 - SLO))
```

Violating the lower bound creates false alerts on a healthy service. Violating the upper bound creates dead alerts that can never fire.

### Lower Bound: Why `r < 1` Alerts on a Healthy Service

If your alerting window `W` covers a larger slice of the compliance period than your budget-spend target `c` (`W / P > c`), then `r = c * (P / W)` falls below `1.0`. An alert with `r < 1` fires even when your service is burning slower than steady state and is on pace to meet its SLO with budget to spare.

This shows up in real production tooling. In [Sloth `v0.16.0`'s embedded 28-day window catalog](https://github.com/slok/sloth/blob/v0.16.0/internal/alert/windows/google-28d.yaml) and [burn-rate formula](https://github.com/slok/sloth/blob/v0.16.0/internal/alert/window.go), the `ticket.slow` rule keeps `errorBudgetPercent: 10` and `longWindow: 3d` (`72h`) on a `28d` (`672h`) SLO:

```text
W / P = 72h / 672h = 10.71% > 10%
r     = 0.10 * (672 / 72) = 0.9333x
```

At `0.933x`, a service running steadily at a `0.95x` burn rate (0.095% errors against a 99.9% SLO, projected to finish the 28-day window with 5% budget remaining) trips the slow-ticket alert.

You have two clean ways to keep `r >= 1`:

1. **Shrink the long window to `W = c * P`** so `r` stays pinned at `1.0x`. For `c = 10%` on a 28-day SLO, `W = 0.10 * 672h = 67.2h` (`4032m` in PromQL), with a short window of `W / 12 = 5.6h` (`336m`). On a 7-day SLO, `W = 0.10 * 168h = 16.8h` (`1008m`), with a short window of `84m`.
2. **Raise `c` above `W / P`** while keeping the calendar-friendly `3d` window (for example, `c = 12%` on 28d gives `r = 0.12 * 672 / 72 = 1.12x`).

### Upper Bound: Why Low SLOs Make Fast Alerts Unreachable

An error ratio `e` cannot exceed `1.0` (100% outage), so the maximum physically possible burn rate is `r_max = 1 / (1 - SLO)`. If your derived `r` exceeds `r_max`, `error_ratio_threshold = r * (1 - SLO)` exceeds `100%`, and the alert can never fire.

Chapter 5 of the SRE Workbook calls this out under Extreme Availability Goals. Check what happens to the standard 30-day fast-page rule (`c = 2%`, `W = 1h`, `r = 14.4x`) across different SLO targets:

| SLO Target | Error Budget (`B`) | Max Burn Rate (`1/B`) | `14.4x` Error Threshold | 100% Outage Alert Time (2% in 1h) | 100% Outage Full Exhaustion | Status |
|------------|--------------------|-----------------------|-------------------------|-----------------------------------|-----------------------------|--------|
| 90.000%    | 10.000%            | `10x`                 | 144.000%                | Never (1h = 1.39% spend)     | 72.0 hours                  | **Unreachable** |
| 95.000%    | 5.000%             | `20x`                 | 72.000%                 | 43.2 min                     | 36.0 hours                  | Reachable (strict) |
| 99.000%    | 1.000%             | `100x`                | 14.400%                 | 8.64 min                     | 7.20 hours                  | Good |
| 99.500%    | 0.500%             | `200x`                | 7.200%                  | 4.32 min                     | 3.60 hours                  | Good |
| 99.900%    | 0.100%             | `1,000x`              | 1.440%                  | 51.8 sec                     | 43.2 min                    | Good |
| 99.950%    | 0.050%             | `2,000x`              | 0.720%                  | 25.9 sec                     | 21.6 min                    | Good |
| 99.990%    | 0.010%             | `10,000x`             | 0.144%                  | 5.18 sec                     | 4.32 min                    | Faster than scrape |
| 99.999%    | 0.001%             | `100,000x`            | 0.014%                  | 0.52 sec                     | 25.9 sec                    | Needs canarying |

At 90% availability, you must lower `c` below `1.39%` or widen `W` (for example, `2%` over `2h` gives `r = 7.2x`, a 72% error rate). At 99.999%, the math is reachable, but a 100% global outage wipes out the entire monthly budget in 25.9 seconds - faster than metric scrape and alert evaluation intervals. At five nines, burn-rate alerts defend against partial degradations and small-blast-radius canary rollouts, not global outages.

```mermaid
flowchart TD
    Start["Proposed rule: (c, P, W, SLO)"] --> Calc["Compute r = c * (P / W) and r_max = 1 / (1 - SLO)"]
    Calc --> Low{"Is r below 1?"}
    Low -->|Yes| FixLow["Invalid: fires below steady-state spend. Shrink W to c * P or raise c above W / P"]
    Low -->|No| High{"Is r above r_max?"}
    High -->|Yes| FixHigh["Unreachable: requires over 100% error rate. Widen W or lower c"]
    High -->|No| Fast{"Is 100%-outage alert faster than 2x scrape interval?"}
    Fast -->|Yes| NoteFast["Valid math, but global outage beats alerting. Pair with progressive canarying"]
    Fast -->|No| Valid["Valid burn-rate tier. Set W_short = W / 12"]
```

## Reference Tables for 7d, 28d, 30d, and 90d SLO Windows

Using `r = c * (P / W)`, clamping `W = c * P` whenever `r < 1`, and setting `W_short = W / 12` yields exact PromQL-safe durations (integer minutes, hours, or days) for the four most common rolling windows. The `99.9% Error Ratio` column multiplies `r` by `0.001`; for another SLO target, replace `0.001` with `1 - SLO`.

| Compliance Window | Tier | Severity | Target Spend (`c`) | Long Window (`W`) | Short Window (`W/12`) | Burn Rate (`r`) | Exhaustion Time (`W/c`) | 99.9% Error Ratio |
|-------------------|------|----------|--------------------|-------------------|-----------------------|-----------------|-------------------------|-------------------|
| **7d (168h)**     | Fast page   | Page   | 2%  | `1h`    | `5m`   | `3.36x`  | 2.08d (50h)  | 0.336% |
| **7d (168h)**     | Slow page   | Page   | 5%  | `6h`    | `30m`  | `1.40x`  | 5.00d (120h) | 0.140% |
| **7d (168h)**     | Slow ticket | Ticket | 10% | `1008m` (16.8h) | `84m` | `1.00x` | 7.00d (168h) | 0.100% |
| **28d (672h)**    | Fast page   | Page   | 2%  | `1h`    | `5m`   | `13.44x` | 2.08d (50h)  | 1.344% |
| **28d (672h)**    | Slow page   | Page   | 5%  | `6h`    | `30m`  | `5.60x`  | 5.00d (120h) | 0.560% |
| **28d (672h)**    | Fast ticket | Ticket | 10% | `1d`    | `2h`   | `2.80x`  | 10.00d (240h) | 0.280% |
| **28d (672h)**    | Slow ticket | Ticket | 10% | `4032m` (2.8d) | `336m` (5.6h) | `1.00x` | 28.00d (672h) | 0.100% |
| **30d (720h)**    | Fast page   | Page   | 2%  | `1h`    | `5m`   | `14.40x` | 2.08d (50h)  | 1.440% |
| **30d (720h)**    | Slow page   | Page   | 5%  | `6h`    | `30m`  | `6.00x`  | 5.00d (120h) | 0.600% |
| **30d (720h)**    | Fast ticket | Ticket | 10% | `1d`    | `2h`   | `3.00x`  | 10.00d (240h) | 0.300% |
| **30d (720h)**    | Slow ticket | Ticket | 10% | `3d`    | `6h`   | `1.00x`  | 30.00d (720h) | 0.100% |
| **90d (2160h)**   | Fast page   | Page   | 2%  | `1h`    | `5m`   | `43.20x` | 2.08d (50h)  | 4.320% |
| **90d (2160h)**   | Slow page   | Page   | 5%  | `6h`    | `30m`  | `18.00x` | 5.00d (120h) | 1.800% |
| **90d (2160h)**   | Fast ticket | Ticket | 10% | `1d`    | `2h`   | `9.00x`  | 10.00d (240h) | 0.900% |
| **90d (2160h)**   | Mid ticket  | Ticket | 10% | `3d`    | `6h`   | `3.00x`  | 30.00d (720h) | 0.300% |
| **90d (2160h)**   | Slow ticket | Ticket | 10% | `9d`    | `18h`  | `1.00x`  | 90.00d (2160h) | 0.100% |

Two non-obvious details jump out of this table:

- **7-day SLOs collapse to three tiers**: A `10% in 1d` fast ticket already drops below `1x` (`0.70x`) because 1 day is 14.3% of a week. Clamping `W` to `0.10 * 168h = 16.8h` (`1008m`) merges the two ticket tiers into one `1.00x` ticket alert.
- **90-day SLOs need a `9d` tier (or lower `c`) to avoid a `1x`-to-`3x` blind spot**: If you stop at `3d` (`3.00x`), a steady `2.0x` degradation consumes your entire quarterly error budget in 45 days without firing a single ticket. Adding a `9d / 18h` tier (`10%` spend at `1.00x`) or lowering the `3d` ticket spend target to `3.33%` (`1.00x`) closes that gap. Note also that `43.20x` on a 90-day SLO requires `1 - SLO <= 1 / 43.2 = 2.31%`, so a 95% SLO over 90 days cannot use a 2%-in-1h fast page.

## Sizing the Short Window: Detection Time, Reset Time, and Why `for:` Hurts

Suppose your service starts from a clean 0% error baseline and suffers a sudden sustained error ratio `e` greater than `r * (1 - SLO)`. From [Google SRE Workbook Chapter 5](https://sre.google/workbook/alerting-on-slos/), the time for the long window `W` to accumulate enough bad events to cross the threshold is:

```text
t_alert = (r * (1 - SLO) * W) / e = (c * P * (1 - SLO)) / e
```

Check this on our 28-day 99.9% Fast Page rule (`r = 13.44x`, `W = 60m`, `error_ratio_threshold = 0.01344`) during a 15% error outage (`e = 0.15`):

```text
t_alert = (0.01344 * 60m) / 0.15 = 5.38 minutes
```

Now pair `W = 60m` with a short window `W_short = W / 12 = 5m` using the **same** burn-rate threshold `13.44x` combined with `and`:

- **Detection delay added by `W_short`**: zero for a sustained outage from a clean baseline. The 5-minute window crosses `0.01344` in `5.38m / 12 = 26.9 seconds`, well before the 1-hour window crosses at `5.38m`.
- **Reset time after mitigation**: once the 15% error burst stops after 10 minutes, the 1-hour window holds `0.0250` (`25x` burn) for 50 minutes and stays above `0.01344` for roughly 55 minutes. Because the alert requires both windows to exceed `0.01344`, the page clears as soon as the 5-minute window drains to zero (4 to 5 minutes after recovery, depending on scrape alignment).

```mermaid
sequenceDiagram
    participant Traffic as Checkout Traffic
    participant Short as 5m Short Window
    participant Long as 1h Long Window
    participant Alert as CheckoutSLOFastPage

    Note over Traffic,Alert: t=0m..60m: Clean baseline (0% errors, threshold 0.01344)
    Traffic->>Short: t=61m: 15% errors start (150 bad/min)
    Short-->>Alert: 5m ratio = 0.0300 (30x) - above 0.01344
    Long-->>Alert: 1h ratio = 0.0025 (2.5x) - below 0.01344
    Note over Alert: Silent while long window stays below threshold
    Traffic->>Long: t=66m: 6 minutes of 15% errors
    Short-->>Alert: 5m ratio = 0.1500 (150x) - true
    Long-->>Alert: 1h ratio = 0.0150 (15x) - crossed threshold
    Alert->>Alert: FIRING (both windows above 13.44x)
    Traffic->>Short: t=70m: Outage mitigated (0% errors resume)
    Note over Long: 1h ratio stays at 0.0250 (25x) for ~50m
    Short-->>Alert: t=74m: 5m ratio drops to 0.0000 - false
    Alert->>Alert: RESOLVED in 4m (instead of ~55m)
```

Why not use Prometheus's `for:` duration clause instead of a long window (or on top of it)? Because `for:` adds a fixed delay that does not scale with outage severity. On a 30-day 99.9% SLO, a 100% outage crosses the 2%-spend threshold in `51.8 seconds`. Adding `for: 10m` delays paging by another 10 minutes, burning `10.86m / 43.2m = 25.15%` of your entire monthly error budget before anyone gets paged. Worse, as Chapter 5 warns, any brief dip back under threshold resets the `for:` timer to zero, so a flapping service can burn huge chunks of budget without firing. Leave `for:` unset (or `0s`) on multi-window burn-rate alerts; the long window already filters transient noise.

## Python Calculator to Derive and Audit Your Thresholds

Run this zero-dependency Python 3 script to derive thresholds for any `(SLO, compliance window)` pair, automatically flag `BELOW 1x` and `UNREACHABLE` rules, and print PromQL-ready integer durations.

```python
#!/usr/bin/env python3
"""Derive multi-window SLO burn-rate thresholds from budget-spend targets."""

import argparse
from dataclasses import dataclass


@dataclass(frozen=True)
class TierSpec:
    name: str
    severity: str
    budget_pct: float
    long_hours: float
    short_ratio: float = 1 / 12


DEFAULT_TIERS = [
    TierSpec("fast-page", "page", 2.0, 1.0),
    TierSpec("slow-page", "page", 5.0, 6.0),
    TierSpec("fast-ticket", "ticket", 10.0, 24.0),
    TierSpec("slow-ticket", "ticket", 10.0, 72.0),
]


def fmt_duration(hours: float) -> str:
    minutes = round(hours * 60)
    if minutes % (24 * 60) == 0:
        return f"{minutes // (24 * 60)}d"
    if minutes % 60 == 0:
        return f"{minutes // 60}h"
    return f"{minutes}m"


def derive_threshold(slo: float, window_days: float, tier: TierSpec, clamp: bool) -> dict:
    period_h = window_days * 24.0
    error_budget = 1.0 - slo
    c = tier.budget_pct / 100.0
    max_burn = 1.0 / error_budget

    raw_burn = c * (period_h / tier.long_hours)
    long_h = tier.long_hours
    clamped = False
    if clamp and raw_burn < 1.0:
        # Keep burn rate >= 1.0x by setting long_window = c * P
        long_h = c * period_h
        clamped = True

    burn_rate = c * (period_h / long_h)
    short_h = long_h * tier.short_ratio
    err_threshold = burn_rate * error_budget
    exhaust_days = (period_h / burn_rate) / 24.0
    detect_100pct = (
        "never" if burn_rate > max_burn else f"{err_threshold * long_h * 3600.0:.1f}s"
    )

    status = "OK"
    if burn_rate > max_burn:
        status = f"UNREACHABLE (max {max_burn:.1f}x)"
    elif burn_rate < 1.0:
        status = f"BELOW 1x ({burn_rate:.2f}x)"
    elif clamped:
        status = f"CLAMPED (raw {raw_burn:.2f}x)"

    return {
        "name": tier.name,
        "severity": tier.severity,
        "budget_pct": tier.budget_pct,
        "long": fmt_duration(long_h),
        "short": fmt_duration(short_h),
        "burn_rate": burn_rate,
        "err_threshold_pct": err_threshold * 100.0,
        "exhaust_days": exhaust_days,
        "detect_100pct": detect_100pct,
        "status": status,
    }


def main() -> None:
    parser = argparse.ArgumentParser(description="Derive SLO burn-rate thresholds")
    parser.add_argument("--slo", type=float, default=0.999, help="SLO target as ratio (e.g. 0.999)")
    parser.add_argument("--window-days", type=float, default=28.0, help="Compliance window in days")
    parser.add_argument("--no-clamp", action="store_true", help="Do not shrink long window when burn rate < 1x")
    args = parser.parse_args()

    print(
        f"SLO={args.slo*100:.3f}% | Error budget={(1-args.slo)*100:.3f}% | "
        f"Window={args.window_days:g}d ({args.window_days*24:g}h)"
    )
    print(
        f"{'Tier':<12} {'Sev':<7} {'Spend':>6} {'Long':>6} {'Short':>6} "
        f"{'BurnRate':>9} {'ErrThresh':>10} {'Exhaust':>8} {'100%Outage':>11}  Status"
    )
    print("-" * 96)
    for tier in DEFAULT_TIERS:
        row = derive_threshold(args.slo, args.window_days, tier, clamp=not args.no_clamp)
        print(
            f"{row['name']:<12} {row['severity']:<7} {row['budget_pct']:>5.1f}% "
            f"{row['long']:>6} {row['short']:>6} {row['burn_rate']:>8.2f}x "
            f"{row['err_threshold_pct']:>9.3f}% {row['exhaust_days']:>7.2f}d "
            f"{row['detect_100pct']:>11}  {row['status']}"
        )


if __name__ == "__main__":
    main()
```

Running the script against a 28-day 99.9% SLO (with and without clamping) and against a 90% SLO over 30 days shows every boundary clearly:

```bash
python3 slo_threshold_calculator.py --slo 0.999 --window-days 28
python3 slo_threshold_calculator.py --slo 0.999 --window-days 28 --no-clamp
python3 slo_threshold_calculator.py --slo 0.90 --window-days 30
```

```text
SLO=99.900% | Error budget=0.100% | Window=28d (672h)
Tier         Sev      Spend   Long  Short  BurnRate  ErrThresh  Exhaust  100%Outage  Status
------------------------------------------------------------------------------------------------
fast-page    page      2.0%     1h     5m    13.44x     1.344%    2.08d       48.4s  OK
slow-page    page      5.0%     6h    30m     5.60x     0.560%    5.00d      121.0s  OK
fast-ticket  ticket   10.0%     1d     2h     2.80x     0.280%   10.00d      241.9s  OK
slow-ticket  ticket   10.0%  4032m   336m     1.00x     0.100%   28.00d      241.9s  CLAMPED (raw 0.93x)

SLO=99.900% | Error budget=0.100% | Window=28d (672h)
Tier         Sev      Spend   Long  Short  BurnRate  ErrThresh  Exhaust  100%Outage  Status
------------------------------------------------------------------------------------------------
fast-page    page      2.0%     1h     5m    13.44x     1.344%    2.08d       48.4s  OK
slow-page    page      5.0%     6h    30m     5.60x     0.560%    5.00d      121.0s  OK
fast-ticket  ticket   10.0%     1d     2h     2.80x     0.280%   10.00d      241.9s  OK
slow-ticket  ticket   10.0%     3d     6h     0.93x     0.093%   30.00d      241.9s  BELOW 1x (0.93x)

SLO=90.000% | Error budget=10.000% | Window=30d (720h)
Tier         Sev      Spend   Long  Short  BurnRate  ErrThresh  Exhaust  100%Outage  Status
------------------------------------------------------------------------------------------------
fast-page    page      2.0%     1h     5m    14.40x   144.000%    2.08d       never  UNREACHABLE (max 10.0x)
slow-page    page      5.0%     6h    30m     6.00x    60.000%    5.00d    12960.0s  OK
fast-ticket  ticket   10.0%     1d     2h     3.00x    30.000%   10.00d    25920.0s  OK
slow-ticket  ticket   10.0%     3d     6h     1.00x    10.000%   30.00d    25920.0s  OK
```

## Writing and Testing Derived Prometheus Rules with `promtool`

Translate the clamped 28-day 99.9% table into Prometheus [recording rules](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/) and [alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/). Notice that PromQL range durations accept integer units (`4032m` and `336m`, not `2.8d` or `5.6h`), and none of the multi-window alerts add a `for:` clause.

Make sure your service initializes the `status="500"` (or `5xx`) counter series at `0` on startup so zero-error windows evaluate to `0` rather than an empty vector.

```yaml
# slo_28d_rules.yml
groups:
  - name: checkout_slo_28d_recording
    interval: 1m
    rules:
      - record: slo:checkout_http_errors:ratio_rate5m
        expr: |
          sum by (service) (rate(http_requests_total{service="checkout",status=~"5.."}[5m]))
          /
          sum by (service) (rate(http_requests_total{service="checkout"}[5m]))

      - record: slo:checkout_http_errors:ratio_rate30m
        expr: |
          sum by (service) (rate(http_requests_total{service="checkout",status=~"5.."}[30m]))
          /
          sum by (service) (rate(http_requests_total{service="checkout"}[30m]))

      - record: slo:checkout_http_errors:ratio_rate1h
        expr: |
          sum by (service) (rate(http_requests_total{service="checkout",status=~"5.."}[1h]))
          /
          sum by (service) (rate(http_requests_total{service="checkout"}[1h]))

      - record: slo:checkout_http_errors:ratio_rate2h
        expr: |
          sum by (service) (rate(http_requests_total{service="checkout",status=~"5.."}[2h]))
          /
          sum by (service) (rate(http_requests_total{service="checkout"}[2h]))

      - record: slo:checkout_http_errors:ratio_rate6h
        expr: |
          sum by (service) (rate(http_requests_total{service="checkout",status=~"5.."}[6h]))
          /
          sum by (service) (rate(http_requests_total{service="checkout"}[6h]))

      - record: slo:checkout_http_errors:ratio_rate1d
        expr: |
          sum by (service) (rate(http_requests_total{service="checkout",status=~"5.."}[1d]))
          /
          sum by (service) (rate(http_requests_total{service="checkout"}[1d]))

      - record: slo:checkout_http_errors:ratio_rate336m
        expr: |
          sum by (service) (rate(http_requests_total{service="checkout",status=~"5.."}[336m]))
          /
          sum by (service) (rate(http_requests_total{service="checkout"}[336m]))

      - record: slo:checkout_http_errors:ratio_rate4032m
        expr: |
          sum by (service) (rate(http_requests_total{service="checkout",status=~"5.."}[4032m]))
          /
          sum by (service) (rate(http_requests_total{service="checkout"}[4032m]))

  - name: checkout_slo_28d_alerts
    interval: 1m
    rules:
      - alert: CheckoutSLOFastPage
        expr: |
          (
            slo:checkout_http_errors:ratio_rate1h > (13.44 * 0.001)
            and
            slo:checkout_http_errors:ratio_rate5m > (13.44 * 0.001)
          )
        labels:
          severity: page
          slo_window: 28d
          budget_spend: 2pct
        annotations:
          summary: "Checkout burning 28d error budget at >13.44x (2% in 1h)"
          description: "1h error ratio is {{ printf \"%.4f\" $value }} (threshold 0.01344 for 99.9% SLO over 28d)."

      - alert: CheckoutSLOSlowPage
        expr: |
          (
            slo:checkout_http_errors:ratio_rate6h > (5.6 * 0.001)
            and
            slo:checkout_http_errors:ratio_rate30m > (5.6 * 0.001)
          )
        labels:
          severity: page
          slo_window: 28d
          budget_spend: 5pct
        annotations:
          summary: "Checkout burning 28d error budget at >5.6x (5% in 6h)"
          description: "6h error ratio is {{ printf \"%.4f\" $value }} (threshold 0.00560 for 99.9% SLO over 28d)."

      - alert: CheckoutSLOFastTicket
        expr: |
          (
            slo:checkout_http_errors:ratio_rate1d > (2.8 * 0.001)
            and
            slo:checkout_http_errors:ratio_rate2h > (2.8 * 0.001)
          )
        labels:
          severity: ticket
          slo_window: 28d
          budget_spend: 10pct
        annotations:
          summary: "Checkout burning 28d error budget at >2.8x (10% in 1d)"
          description: "1d error ratio is {{ printf \"%.4f\" $value }} (threshold 0.00280 for 99.9% SLO over 28d)."

      - alert: CheckoutSLOSlowTicket
        expr: |
          (
            slo:checkout_http_errors:ratio_rate4032m > (1.0 * 0.001)
            and
            slo:checkout_http_errors:ratio_rate336m > (1.0 * 0.001)
          )
        labels:
          severity: ticket
          slo_window: 28d
          budget_spend: 10pct
        annotations:
          summary: "Checkout burning 28d error budget at >1.0x (10% in 2.8d)"
          description: "67.2h error ratio is {{ printf \"%.4f\" $value }} (threshold 0.00100 for 99.9% SLO over 28d)."
```

Verify both the fast-page timing and the clamped slow-ticket boundary with [Prometheus `promtool` unit tests](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/):

```yaml
# slo_28d_test.yml
rule_files:
  - slo_28d_rules.yml

evaluation_interval: 1m

tests:
  # 1. 15% error burst for 10m after 60m clean traffic (1000 req/min).
  # Fires at t=66m (1h ratio 0.0150 > 0.01344) and clears at t=74m (4m after recovery).
  - interval: 1m
    input_series:
      - series: 'http_requests_total{service="checkout",status="200"}'
        values: '0+1000x60 60850+850x9 69500+1000x19'
      - series: 'http_requests_total{service="checkout",status="500"}'
        values: '0+0x60 150+150x9 1500+0x19'

    alert_rule_test:
      - eval_time: 65m
        alertname: CheckoutSLOFastPage
        exp_alerts: []

      - eval_time: 66m
        alertname: CheckoutSLOFastPage
        exp_alerts:
          - exp_labels:
              severity: page
              service: checkout
              slo_window: 28d
              budget_spend: 2pct
            exp_annotations:
              summary: "Checkout burning 28d error budget at >13.44x (2% in 1h)"
              description: "1h error ratio is 0.0150 (threshold 0.01344 for 99.9% SLO over 28d)."

      - eval_time: 73m
        alertname: CheckoutSLOFastPage
        exp_alerts:
          - exp_labels:
              severity: page
              service: checkout
              slo_window: 28d
              budget_spend: 2pct
            exp_annotations:
              summary: "Checkout burning 28d error budget at >13.44x (2% in 1h)"
              description: "1h error ratio is 0.0250 (threshold 0.01344 for 99.9% SLO over 28d)."

      - eval_time: 74m
        alertname: CheckoutSLOFastPage
        exp_alerts: []

  # 2. Steady 0.95x burn (0.095% errors, within 99.9% SLO): clamped SlowTicket stays silent.
  - interval: 1h
    input_series:
      - series: 'http_requests_total{service="checkout",status="200"}'
        values: '0+99905x70'
      - series: 'http_requests_total{service="checkout",status="500"}'
        values: '0+95x70'

    alert_rule_test:
      - eval_time: 70h
        alertname: CheckoutSLOSlowTicket
        exp_alerts: []

  # 3. Steady 1.2x burn (0.12% errors): clamped SlowTicket fires.
  - interval: 1h
    input_series:
      - series: 'http_requests_total{service="checkout",status="200"}'
        values: '0+99880x70'
      - series: 'http_requests_total{service="checkout",status="500"}'
        values: '0+120x70'

    alert_rule_test:
      - eval_time: 70h
        alertname: CheckoutSLOSlowTicket
        exp_alerts:
          - exp_labels:
              severity: ticket
              service: checkout
              slo_window: 28d
              budget_spend: 10pct
            exp_annotations:
              summary: "Checkout burning 28d error budget at >1.0x (10% in 2.8d)"
              description: "67.2h error ratio is 0.0012 (threshold 0.00100 for 99.9% SLO over 28d)."
```

Run both checks using `promtool` (tested with Prometheus `v3.16.0`):

```bash
promtool check rules slo_28d_rules.yml
promtool test rules slo_28d_test.yml
```

```text
Checking slo_28d_rules.yml
  SUCCESS: 12 rules found

Processing test file: slo_28d_test.yml
  SUCCESS
```

### Mapping Derived Thresholds to OpenSLO and Sloth

If you manage SLOs declaratively instead of hand-writing PromQL, the exact same derived values carry over:

- **OpenSLO (`openslo/v1`)**: an [`AlertCondition`](https://openslo.com/schema/v1/alertcondition/) with `spec.condition.kind: burnrate` takes the derived `threshold` and `lookbackWindow` directly (OpenSLO `v1` defines a single lookback window per condition, leaving short-window confirmation to the alerting backend):

```yaml
apiVersion: openslo/v1
kind: AlertCondition
metadata:
  name: checkout-28d-fast-page
spec:
  severity: page
  condition:
    kind: burnrate
    op: gt
    threshold: 13.44
    lookbackWindow: 1h
```

- **Sloth (`v0.16.0`)**: pass a directory of custom `AlertWindows` YAML specs with `--slo-period-windows-path` (which replaces Sloth's embedded catalog, so include every SLO period you generate). Because Sloth's `Windows.Validate()` requires all four tiers (`page.quick`, `page.slow`, `ticket.quick`, and `ticket.slow`), set `ticket.slow` to `4032m`/`336m` at 10% on 28-day SLOs, and populate all four tiers on 7-day SLOs while keeping every burn rate `>= 1x` (for example, `1h`/`5m` at 2% (`3.36x`), `6h`/`30m` at 5% (`1.40x`), `14h`/`70m` at 10% (`1.20x`), and `1008m`/`84m` at 10% (`1.00x`)).

## Real-World Assumptions That Bend the Math

The closed-form formula `r = c * (P / W)` is exact for constant traffic and independent alerts. In production, account for four operational realities:

1. **Diurnal traffic swings**: Request-based error budgets count events, not clock hours. If peak daytime traffic is 3x the daily average, 1 hour of daytime failures consumes roughly 3x more error budget than `r * (W / P)` predicts, while overnight hours consume less. Treat the derived `c` as the steady-traffic baseline rather than a hard cap.
2. **Low-traffic services**: At 10 requests per hour on a 99.9% SLO, one failed request yields a 10% hourly error ratio (`100x` burn) and trips every fast-page threshold immediately. Keep that failure in SLO accounting, and gate paging separately as described in [How to Keep Low-Traffic Burn-Rate Alerts from Paging on a Single Failed Request](https://oneuptime.com/blog/post/2026-08-29-how-to-keep-low-traffic-burn-rate-alerts-from-paging-on-a-single-failed-request/view).
3. **Cross-tier alert suppression**: A severe outage that burns 10% of your budget in 30 minutes trips `FastPage`, `SlowPage`, and eventually `FastTicket` simultaneously. Configure Alertmanager inhibition rules so `severity="page"` suppresses `severity="ticket"` for the same service, or group tiers cleanly by severity.

```mermaid
flowchart TD
    S["Sustained high burn (e.g., 25x)"] --> FP["FastPage fires (2% in 1h)"]
    S --> SP["SlowPage fires later (5% in 6h)"]
    S --> FT["FastTicket fires later (10% in 1d)"]
    FP --> AM["Alertmanager grouping and inhibition"]
    SP --> AM
    FT --> AM
    AM -->|"Page active: group pages, suppress ticket"| Page["Single on-call page"]
    AM -->|"Only ticket active"| Ticket["Next-business-day ticket"]
```

4. **Rolling-window recovery vs. active burn**: Burn-rate alerts answer "how fast are we losing budget right now?", not "how much budget is left?". Pair burn-rate alerts with a rolling budget dashboard and budget policy; see [How to Explain Error Budget Recovery in a Rolling SLO Window](https://oneuptime.com/blog/post/2026-11-15-how-to-explain-error-budget-recovery-in-a-rolling-slo-window/view) and [How to Build Multi-Burn-Rate SLO Alerts from OpenTelemetry Metrics](https://oneuptime.com/blog/post/2026-02-06-multi-burn-rate-slo-alerts/view) for the complementary pieces.

If you track SLOs in [OneUptime](https://oneuptime.com/docs/en/slo/burn-rate-alerts), its built-in burn-rate rules apply this exact scaling automatically: Fast burn (2% in 1h) and Slow burn (5% in 6h) scale to `3.36x`/`1.4x` on 7d, `13.44x`/`5.6x` on 28d, `14.4x`/`6x` on 30d, and `43.2x`/`18x` on 90d, while Slow leak clamps its long window to one tenth of the SLO window on periods shorter than 30 days (`16.8h`/`84m` on 7d and `2.8d`/`5.6h` on 28d) so its threshold stays at `1x`. You can also keep Prometheus evaluating the rules above and route firing alerts into OneUptime through the [Prometheus Alertmanager integration](https://oneuptime.com/docs/en/integrations/prometheus-alertmanager).
