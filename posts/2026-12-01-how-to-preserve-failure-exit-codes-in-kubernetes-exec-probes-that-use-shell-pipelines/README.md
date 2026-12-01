# How to Preserve Failure Exit Codes in Kubernetes Exec Probes That Use Shell Pipelines

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Troubleshooting, Monitoring

Description: Prevent shell pipelines and diagnostic commands from hiding failed Kubernetes exec health checks, with explicit status handling and practical failure tests.

An exec probe can report success even when its health command fails. The usual culprit is a shell wrapper that returns the status of a different command. Kubernetes receives one exit status for the probe process; it cannot reconstruct what happened inside your script.

Start with a small reproduction in the same shell your container uses:

```bash
/bin/sh -c 'false | cat >/dev/null'
printf 'pipeline status: %s\n' "$?"
```

With the usual default pipeline behavior, this prints `0`. The producer failed, but `cat` completed successfully. The [Bash manual](https://www.gnu.org/software/bash/manual/bash.html#Pipelines) explains that a pipeline normally returns the status of its last command. This is enough to turn an unhealthy application into a passing probe.

## Remove the pipeline when possible

If all you need is the health command's exit status, invoke it directly:

```yaml
# Container-level fragment; package this executable in the image.
livenessProbe:
  exec:
    command:
      - /app/bin/check-live
  periodSeconds: 10
  timeoutSeconds: 3
  failureThreshold: 3
```

Make `/app/bin/check-live` return zero when the process can make progress and nonzero when restarting it is an appropriate recovery action. It should finish within the configured deadline and avoid depending on remote systems that can fail independently.

The [Kubernetes probe documentation](https://kubernetes.io/docs/concepts/workloads/pods/probes/) describes the exit-code contract. Output text such as `ERROR` does not make an otherwise successful process fail. Likewise, a command that returns nonzero still fails even if it prints `healthy`.

## Capture the producer result before parsing output

Suppose a legacy health utility returns both a status and a short token. You want to reject a failed command and also reject an unexpected token. A script can keep those decisions separate:

```sh
#!/bin/sh
# /app/bin/probe-live
if output=$(/app/bin/check-live); then
    :
else
    status=$?
    printf 'health command failed (status %s)\n' "$status" >&2
    exit "$status"
fi

case "$output" in
    healthy) exit 0 ;;
    *) printf 'unexpected health response\n' >&2; exit 1 ;;
esac
```

The assignment receives the command substitution's exit status. Capture it inside the `else` branch before printing diagnostics. The `case` statement makes the accepted response explicit and avoids adding another process just to compare one token.

Keep the command's output small. Command substitution stores it in memory and removes trailing newlines; it is appropriate for this token protocol, not a replacement for processing an unlimited log stream. Install the script with executable permissions and point the probe at it.

## Use pipefail only with a shell that supports it

If a pipeline is necessary and your image contains Bash, enable `pipefail` explicitly:

```yaml
livenessProbe:
  exec:
    command:
      - /bin/bash
      - -o
      - pipefail
      - -c
      - /app/bin/check-live | /app/bin/verify-health-response
  timeoutSeconds: 3
  periodSeconds: 10
  failureThreshold: 3
```

Under `pipefail`, a failing pipeline component produces a failing aggregate status. The downstream verifier must itself return nonzero for an invalid response. Do not assume that `/bin/sh` supports every Bash option; verify the shell and executable paths in the actual application image.

Avoid a downstream command that exits after reading a prefix if the producer continues writing. For example, `grep -q` can stop reading after a match, leaving the producer with a broken pipe. With `pipefail`, that can make a seemingly valid response fail. Prefer a verifier that consumes the complete bounded response, or use the explicit capture-and-check approach above.

`set -e` alone is not a substitute. Its behavior depends on the surrounding shell constructs, and a successful last pipeline component can still hide a producer failure when `pipefail` is disabled. See the [Bash set builtin documentation](https://www.gnu.org/software/bash/manual/bash.html#The-Set-Builtin) for these exceptions.

## Do not overwrite the result while debugging

This wrapper always reports the final `echo` status:

```sh
/app/bin/check-live
echo 'finished health check'
```

Preserve the result before emitting a message:

```sh
/app/bin/check-live
status=$?
printf 'health check completed with status %s\n' "$status" >&2
exit "$status"
```

If the script uses `set -e`, use an explicit `if`/`else` pattern instead so a failed command does not exit before the diagnostic line. Avoid printing sensitive response bodies merely to confirm that the script ran.

## Test both sides of every decision

Run the final probe command in a test container using the same image and shell. Check four cases: a healthy response with exit zero, an unhealthy response with exit nonzero, a failed producer that prints a healthy-looking token, and an invalid token with exit zero. The last two cases catch wrappers that validate only the text or only the status.

After deployment, inspect the live container's probe configuration and Pod events. A script that correctly exits nonzero will still be governed by startup gating, `failureThreshold`, termination grace, and restart backoff. Fixing the shell status makes the health result trustworthy; it does not guarantee an immediate container restart.
