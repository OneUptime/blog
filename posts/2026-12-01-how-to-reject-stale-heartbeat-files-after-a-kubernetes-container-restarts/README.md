# How to Reject Stale Heartbeat Files After a Kubernetes Container Restarts

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Python, Health Check

Description: Tie file-based health evidence to the current container process lifetime and reject old, malformed, or expired heartbeat records after a restart.

A probe such as `test -f /run/health/heartbeat` proves only that a file exists. If that file lives on an `emptyDir` volume, it can survive the crash and restart of the container that wrote it. The replacement process can appear healthy before it has done any work.

Kubernetes documents that [`emptyDir` survives container crashes](https://kubernetes.io/docs/concepts/storage/volumes/#emptydir) within the same Pod. Pod UID is therefore not a sufficient heartbeat generation identifier: it also stays the same during an ordinary container restart.

A useful heartbeat needs two properties: it belongs to the current process lifetime, and it records recent progress.

## Define the process and storage assumptions

The example below targets Linux containers with their own PID namespace. PID 1 must live for the lifetime of the container. Do not use it unchanged with `hostPID: true` or `shareProcessNamespace: true`; in a [shared Pod process namespace](https://kubernetes.io/docs/tasks/configure-pod-container/share-process-namespace/), PID 1 can belong to the sandbox instead of your container.

The application and exec probe must be able to read `/proc/1/stat` and `/proc/sys/kernel/random/boot_id`. Give the application a private writable directory at `/run/health`, with one heartbeat writer. Do not share the same heartbeat path among several workers or containers.

We identify the container lifetime using the host boot ID and PID 1's start time. The [Linux proc documentation](https://docs.kernel.org/filesystems/proc.html) describes the process start-time field. Including the boot ID prevents a timestamp from a previous host boot being mistaken for the current lifetime.

## Write a complete record atomically

Package this module as `/app/heartbeat.py` in the application image:

```python
import json
import os
from pathlib import Path
import sys
import time

ROOT = Path("/run/health")
STATE = ROOT / "heartbeat.json"
MAX_AGE_SECONDS = 30.0


def container_epoch():
    boot = Path("/proc/sys/kernel/random/boot_id").read_text().strip()
    # The command name in parentheses can contain spaces.
    fields = Path("/proc/1/stat").read_text().rsplit(")", 1)[1].split()
    start_ticks = fields[19]  # Field 22; fields[0] is field 3.
    return [boot, start_ticks]


def mark_progress():
    record = {"epoch": container_epoch(), "at": time.monotonic()}
    temporary = ROOT / "heartbeat.tmp"
    temporary.write_text(json.dumps(record))
    os.replace(temporary, STATE)


def healthy():
    try:
        record = json.loads(STATE.read_text())
        age = time.monotonic() - float(record["at"])
        return (
            record["epoch"] == container_epoch()
            and 0 <= age <= MAX_AGE_SECONDS
        )
    except (OSError, ValueError, KeyError, TypeError, IndexError):
        return False


if __name__ == "__main__":
    sys.exit(0 if healthy() else 1)
```

Create the writable directory through your image or volume setup before calling `mark_progress()`. The temporary file and destination are in the same directory. Python's [`os.replace()`](https://docs.python.org/3/library/os.html#os.replace) provides an atomic replacement on a successful same-filesystem operation, so the probe sees either the preceding complete record or the new complete record.

[`time.monotonic()`](https://docs.python.org/3/library/time.html#time.monotonic) avoids wall-clock adjustments when measuring elapsed time. The process-lifetime identifier prevents an old record from passing immediately after a container restart, even if its age is still below 30 seconds.

## Update the heartbeat from useful progress

Import `mark_progress()` into the application and call it after the operation whose progress you want to monitor. For a queue worker, that might be a completed unit of work or a successful bounded poll when the queue is empty.

Do not run an independent timer that keeps writing while the worker is deadlocked. That measures the timer's health rather than the worker's progress. Likewise, choose an age budget that allows legitimate long-running work, or publish progress within that work at meaningful boundaries.

If writing the heartbeat fails, make the failure observable through the application's normal logs. Do not manufacture a new heartbeat from the probe itself; doing so would let the observer keep the workload healthy indefinitely.

## Gate liveness on the first valid record

```yaml
# Container-level fragment; Python and /app/heartbeat.py must exist.
startupProbe:
  exec:
    command: ["python3", "/app/heartbeat.py"]
  periodSeconds: 5
  timeoutSeconds: 2
  failureThreshold: 30
livenessProbe:
  exec:
    command: ["python3", "/app/heartbeat.py"]
  periodSeconds: 5
  timeoutSeconds: 2
  failureThreshold: 3
```

The startup probe waits for the current container to produce a valid record. Liveness starts after startup succeeds, as described in the [Kubernetes probe guide](https://kubernetes.io/docs/concepts/workloads/pods/probes/). These thresholds are examples; include process startup cost and normal work duration in your own budget.

## Test stale evidence explicitly

In a test environment, verify a missing file, invalid JSON, an old timestamp, and a record from the previous container lifetime all fail. A fresh record from the current lifetime should pass. Stop progress without stopping the process and confirm that the record eventually becomes unhealthy.

Finally, restart only the application container while retaining its `emptyDir`. Confirm that the old record fails before the replacement produces its first progress record. This is the case that a file-existence probe misses. If the runtime uses a different PID model, implement an application-specific generation check or an in-process health endpoint instead of assuming PID 1 represents the worker.
