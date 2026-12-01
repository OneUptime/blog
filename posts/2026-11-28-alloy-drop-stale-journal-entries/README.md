# How to Drop Stale Journal Entries Before Grafana Alloy Replays Them to Loki

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Grafana Alloy, Grafana Loki, journald, Troubleshooting

Description: Bound journal startup lookback, discard entries by their actual timestamp, and verify intentional drops before replayed logs reach Loki.

After an Alloy restart, an old journal backlog can arrive alongside current application logs. Loki may reject it, or a large replay may consume the capacity you need for live traffic. Decide how much history you intend to preserve before adding a filter: dropping old entries is an explicit data-loss policy.

There are two useful controls. `loki.source.journal.max_age` limits the source's starting point. A `loki.process` age filter checks each entry when it reaches the processor. Use them together when your requirement is to collect only recent events, even while draining a slow backlog.

## Set a deliberate replay window

This example retains a two-hour window and applies the same threshold immediately before the writer:

```alloy
loki.source.journal "system" {
  max_age    = "2h"
  labels     = { job = "system-journal", host = "edge-01" }
  forward_to = [loki.process.recent_journal.receiver]
}

loki.process "recent_journal" {
  stage.drop {
    older_than          = "2h"
    drop_counter_reason = "stale_journal"
  }
  forward_to = [loki.write.logs.receiver]
}

loki.write "logs" {
  endpoint {
    url = "https://logs.example.com/loki/api/v1/push"
  }
}
```

Replace the host label and endpoint, and add your backend authentication. Keep the existing journal component name when applying this to a deployed collector. The [journal reference](https://grafana.com/docs/alloy/latest/reference/components/loki/loki.source.journal/) documents a default `max_age` of seven hours; spelling out the value makes the intended policy reviewable.

Two hours is an example, not a universal Loki limit. Choose it from your recovery requirements, expected outage duration, backend acceptance policy, and clock accuracy. If you need to retain every event through a day-long outage, a two-hour cutoff contradicts that requirement.

## Understand the cursor and timestamp

The [Alloy 1.22 journal implementation](https://github.com/grafana/alloy/blob/v1.22.0/internal/component/loki/source/journal/internal/sdjournal/sdjournal.go) tries to resume from a saved cursor. When the located resume point is older than a positive `max_age`, it seeks to the cutoff. Without a cursor, a positive lookback also sets the starting point. This is source positioning when the reader opens, not a continuously moving per-entry retention rule.

The [journal tailer](https://github.com/grafana/alloy/blob/v1.22.0/internal/component/loki/source/journal/tailer.go) uses the journal entry's realtime timestamp for the emitted log. It does not normally assign the current ingestion time. Consequently, the age filter works without parsing a date from `MESSAGE` or turning the journal entry into JSON.

If another stage deliberately replaces the timestamp, ordering matters. Place the age check after the timestamp stage whose interpretation you intend to enforce. Rewriting every old event to the current time would make it pass the filter while misrepresenting when it happened.

Preserve Alloy's writable storage directory and component identity across restarts. Removing position files or renaming the source can change where collection resumes. Neither action is necessary to add the age filter.

## Check what was actually dropped

The [processing reference](https://grafana.com/docs/alloy/latest/reference/components/loki/loki.process/) defines `older_than` as a comparison against the current time minus the duration. Drops increment `loki_process_dropped_lines_total` with the selected reason. Observe it on Alloy's metrics endpoint:

```promql
sum by (component_id) (
  increase(loki_process_dropped_lines_total{reason="stale_journal"}[10m])
)
```

A nonzero result means the processor intentionally discarded entries. Source-level skipping can happen before the processor, so a zero value does not prove the source replayed all available history.

Do not combine an age condition with an unrelated expression in the same `stage.drop` unless you want both conditions to match. Conditions in one block use AND. Separate blocks express independent reasons to drop.

## Test the boundary without deleting history

On a staging Linux host, inspect the available timestamps and compare them with the host clock:

```bash
journalctl -u myapp.service --since '3 hours ago' -o short-iso --no-pager
date -u
```

Use a controlled journal fixture containing an entry comfortably older than two hours and one recent entry. Temporarily route the processor to `loki.echo` in the isolated test collector. The recent record should appear; the stale record should increment the drop counter. Avoid an exact two-hour boundary in a manual test because time advances while the fixture runs.

Restart the test collector using the same storage, then repeat with deliberately fresh test storage to exercise cursor reuse and first-start behavior separately. Keep production storage untouched. A synthetic log source can test the processor in isolation, but it cannot prove Linux journal access or cursor handling.

## Separate stale data from other Loki rejections

Loki distinguishes old samples from entries too far behind a stream's newest timestamp. Its [request-validation guide](https://grafana.com/docs/loki/latest/operations/request-validation-rate-limits/) also describes rate limits and future timestamps. Read the actual rejection reason before widening a lookback or changing backend settings.

An age filter cannot prevent records already queued after that filter from becoming stale during a long outage. It also does not repair a clock running ahead. Watch downstream errors after recovery, verify a new application event reaches Loki, and confirm that the chosen history window matches what operators expect to lose.
