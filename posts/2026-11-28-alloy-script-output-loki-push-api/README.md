# How to Send Script Output to Grafana Alloy Through the Loki Push API

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Grafana Alloy, Grafana Loki, Python, Logging

Description: Send short script output to Alloy with correctly encoded Loki push requests, bounded batches, explicit timestamps, and visible delivery failures.

A scheduled shell script does not need a logging SDK to send its output through Alloy. Configure `loki.source.api` as a local HTTP receiver, serialize each line into Loki's push format, and let `loki.write` handle the connection to your backend.

Keep the two HTTP services distinct: Alloy's usual administrative listener is not automatically a Loki ingestion endpoint. The API source starts its own listener on the address and port you configure.

## Create a local ingestion pipeline

Add this configuration, replacing the final endpoint and configuring its authentication:

```alloy
loki.source.api "scripts" {
  http {
    listen_address = "127.0.0.1"
    listen_port    = 15100
  }
  labels                 = {job = "scripts"}
  use_incoming_timestamp = true
  forward_to             = [loki.write.central.receiver]
}

loki.write "central" {
  endpoint {
    url = "https://logs.example.com/loki/api/v1/push"
  }
}
```

The [API component](https://grafana.com/docs/alloy/latest/reference/components/loki/loki.source.api/) accepts POST requests at `/loki/api/v1/push` and exposes `/ready` for listener health:

```bash
curl --fail --silent --show-error http://127.0.0.1:15100/ready
```

Loopback is appropriate when the script and Alloy share the host network namespace. Inside a container, `127.0.0.1` refers to that container's namespace. For remote senders, deliberately configure a reachable interface plus authentication, TLS, and network access controls. The Loki-compatible API does not by itself establish an authenticated trust boundary.

## Serialize lines instead of constructing JSON in the shell

The JSON push format contains stream labels and pairs of timestamp and line. Timestamps are Unix nanoseconds encoded as strings, not JSON numbers. Use a serializer so quotes, backslashes, and Unicode in script output remain valid. See the [Loki ingestion API](https://grafana.com/docs/loki/latest/reference/loki-http-api/#ingest-logs).

Save this as `push_logs.py`. It requires Python 3.7 or newer and takes a script name and stable host identity:

```python
import json
import os
import sys
import time
import urllib.request

if len(sys.argv) != 3:
    raise SystemExit("usage: push_logs.py SCRIPT_NAME HOST_ID")

url = os.environ.get(
    "ALLOY_PUSH_URL", "http://127.0.0.1:15100/loki/api/v1/push"
)
labels = {"script": sys.argv[1], "host": sys.argv[2]}
sys.stdin.reconfigure(errors="replace")


def send(values):
    body = json.dumps({
        "streams": [{"stream": labels, "values": values}]
    }, ensure_ascii=False).encode("utf-8")
    request = urllib.request.Request(
        url, data=body, headers={"Content-Type": "application/json"},
        method="POST",
    )
    with urllib.request.urlopen(request, timeout=10) as response:
        if not 200 <= response.status < 300:
            raise RuntimeError(f"push failed: HTTP {response.status}")


batch = []
last_timestamp = 0
for line in sys.stdin:
    last_timestamp = max(time.time_ns(), last_timestamp + 1)
    batch.append([str(last_timestamp), line.rstrip("\r\n")])
    if len(batch) == 100:
        send(batch)
        batch = []
if batch:
    send(batch)
```

Run a short job from Bash:

```bash
set -o pipefail
./backup.sh 2>&1 | python3 push_logs.py nightly-backup edge-01
```

`2>&1` includes stderr in the stream. `pipefail` makes the pipeline fail when the job fails even if the sender succeeds; a sender failure also makes the pipeline fail. Preserve that exit status in the scheduler or wrapper instead of overwriting it with a later successful command.

The sender dates lines when it reads them. It does not recover timestamps from the original application text. `use_incoming_timestamp=true` tells Alloy to keep those supplied timestamps; its default is false. Keep clocks synchronized, especially if many processes write the same stream.

## Understand the example's delivery boundary

The code flushes at 100 lines or end-of-input, so it is intended for short jobs. A quiet long-running process can leave a partial batch waiting indefinitely. Use a timed flush or a file/journal source for continuous services. Bound producer line length and request bytes too: limiting the number of records does not bound one enormous line.

Python's [URL client](https://docs.python.org/3/library/urllib.request.html) raises errors for failed HTTP requests and network failures. This example exits instead of silently discarding that failure, but it does not persist or retry a failed batch. Earlier successful batches may already have been accepted. For jobs whose logs must survive outages, write a durable local log and collect it, or implement a persistent spool with a defined replay policy.

An ingestion success means the local Alloy source accepted the request. It does not prove Loki has durably stored every line. The downstream [write component](https://grafana.com/docs/alloy/latest/reference/components/loki/loki.write/) batches and sends separately; check its errors and the receiving backend. Retrying an ambiguously acknowledged request can produce duplicate observations, so do not call this exactly-once delivery.

## Verify the stored stream

Send a unique test marker, then query:

```logql
{job="scripts", script="nightly-backup", host="edge-01"} |= "test-marker"
```

Use bounded labels such as script name and host. Keep run IDs, filenames, and error text in the message unless you deliberately need them as indexed dimensions.

If you only need plain newline-delimited text and fixed source labels, `loki.source.api` also supports `/loki/api/v1/raw`. That route timestamps entries on receipt and ignores incoming-timestamp preservation. Use the push route when the sender needs per-stream labels and explicit timestamps.
