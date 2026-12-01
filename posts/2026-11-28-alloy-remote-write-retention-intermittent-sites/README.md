# How to Size Grafana Alloy Remote-Write Retention for Intermittently Connected Sites

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Grafana Alloy, Prometheus, Remote Write, WAL

Description: Plan Alloy buffering for intermittent links using segment truncation, measured disk growth, recovery throughput, and receiver acceptance instead of a retention-duration promise.

A site that reconnects after six hours is not necessarily finished recovering. Alloy must send the accumulated samples while collecting new ones, and the backend must still accept their timestamps. A large `max_keepalive_time` is only one part of that plan.

Treat the requirement as a measured delivery objective: survive the expected outage, drain the backlog within a defined interval, and verify the complete sample history at the receiver.

## Separate the WAL from the in-memory queue

`prometheus.remote_write` appends received metrics to its WAL. Each endpoint has queues that read and send that data. Increasing `queue_config.capacity` adds memory buffering; it does not turn RAM into long-term retention.

The [Alloy WAL settings](https://grafana.com/docs/alloy/latest/reference/components/prometheus/prometheus.remote_write/#wal) currently default to:

| Setting | Default | Planning role |
|---|---|---|
| `truncate_frequency` | `2h` | Cleanup cadence |
| `min_keepalive_time` | `5m` | Minimum-age control used during cleanup |
| `max_keepalive_time` | `8h` | Maximum-age control that eventually permits removal despite failed delivery |

Do not import a full Prometheus server's approximate two-hour outage guidance as an Alloy guarantee. Their storage lifecycles differ.

## Account for segment checkpointing

Alloy's [data-retention documentation](https://grafana.com/docs/alloy/latest/reference/components/prometheus/prometheus.remote_write/#data-retention) explains that cleanup checkpoints roughly the oldest two-thirds of eligible segments. Checkpointed data is no longer available for ordinary remote-write replay. Segment boundaries and changing ingestion rates prevent a simple one-to-one mapping between a duration setting and a recoverable outage.

Intermittent connectivity is especially important: a brief successful send can advance cleanup progress even while other queued data remains behind. The versioned [remote-write cleanup loop](https://github.com/grafana/alloy/blob/v1.22.0/internal/component/prometheus/remotewrite/remote_write.go) uses the lowest successfully sent timestamp and keepalive controls; the [WAL truncation implementation](https://github.com/grafana/alloy/blob/v1.22.0/internal/static/metrics/wal/wal.go) selects segment ranges for checkpoints. Test the interaction, including the phase of the cleanup timer, rather than assuming that an eight-hour maximum ensures eight hours of replay.

Longer cleanup intervals can increase disk use, retained state, and restart work. Longer retention settings cannot restore samples already removed or rejected.

## Calculate whether the link can catch up

Let `I` be the incoming sample rate, `O` the outage duration, and `C` the sustainable accepted send rate after reconnecting:

```text
backlog = I * O
catch-up time = backlog / (C - I), when C > I
```

For 5,000 samples/second and a six-hour outage:

```text
backlog = 5,000 * 21,600 = 108,000,000 samples

C = 15,000 samples/second
catch-up = 108,000,000 / (15,000 - 5,000)
         = 10,800 seconds = 3 hours
```

This is a fluid-flow estimate, not a replay simulation. Measure accepted throughput with realistic labels, histograms, compression, receiver limits, and concurrent sites recovering. If `C <= I`, the backlog cannot drain while live collection continues. Short connectivity windows may close before recovery completes.

Queue concurrency is only one constraint. Raising `max_shards` can increase memory and overload the receiver; the [Prometheus tuning guide](https://prometheus.io/docs/practices/remote_write/) describes the queue and series-cache costs. Reduce unnecessary sample volume or improve link capacity before assuming more shards solve the problem.

## Choose test settings and provision disk together

For the six-hour example, this is a candidate for a controlled retention experiment:

```alloy
prometheus.remote_write "site" {
  endpoint {
    url = "https://metrics.example.com/api/v1/write"
    queue_config {
      sample_age_limit = "0s"
    }
  }
  wal {
    truncate_frequency = "24h"
    min_keepalive_time  = "12h"
    max_keepalive_time  = "48h"
  }
}
```

Connect your scrape pipeline to `prometheus.remote_write.site.receiver` and configure endpoint authentication. The wider values provide room to investigate the planned six-hour outage and three-hour drain; they do not establish a hard recovery window. `sample_age_limit="0s"` disables that sender-side age filter. A shorter nonzero limit could discard buffered data before this experiment finishes.

Measure WAL growth during a representative disconnected test. If the observed average is 32 bytes per incoming sample, sizing 48 hours at 5,000 samples/second gives:

```text
5,000 * 32 * 48 * 3,600 = 27.65 GB approximately
with 50% illustrative headroom = 41.47 GB approximately
```

These are decimal gigabytes and invented planning inputs, not benchmark results. Include checkpoints, series churn, segment rounding, filesystem reserve, other components, and restart peaks. Use durable storage at the effective `--storage.path`; a container's ephemeral filesystem does not preserve a buffer across replacement. The [run reference](https://grafana.com/docs/alloy/latest/reference/cli/run/) defines that path.

## Verify the receiver and exercise intermittent failures

Check tenant ingestion limits, oldest accepted sample age, and ordering rules. Out-of-order tolerance and age acceptance are different questions: data can arrive in order yet be too old. Mimir's [out-of-order settings](https://grafana.com/docs/mimir/latest/configure/configure-out-of-order-samples-ingestion/) describe a window relative to the latest received sample for a series, not an unlimited backfill capability.

In staging, test an uninterrupted outage, repeated brief reconnects, reduced recovery bandwidth, a restart with backlog, and failures near a truncation boundary. Use a known heartbeat series and compare expected timestamps with stored history. Monitor free disk, queue lag, failures, drops, and whether the highest successfully sent timestamp returns to normal.

Only call the objective satisfied after the receiver contains the expected history. If recurring partitions exceed the measured envelope, choose an architecture with local queryable storage or a supported durable forwarding/backfill path instead of treating the WAL as an archive.
