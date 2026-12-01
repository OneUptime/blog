# Fix Infisical Redis Authentication: URI Encoding, TLS, ACLs, and Sentinel

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Infisical, Redis, Troubleshooting, Security

Description: Diagnose Infisical Redis connection failures by separating credentials, URI encoding, TLS trust, ACL permissions, and Sentinel discovery from data-node authentication.

An Infisical Redis error can mean that authentication never happened, the credentials were rejected, or authentication succeeded but a command was forbidden. A TLS handshake failure happens before Redis can evaluate any password. Fixing the wrong layer often produces another restart with the same error.

This guide uses **Infisical v0.167.17** and its locked **ioredis 5.11.1** behavior as the reference. The diagnostic commands use Redis ACLs; the optional `ACL DRYRUN` check requires Redis 7 or later. Run connection checks from the application network, or an authorized diagnostic environment with the same network access and CA trust.

## Classify the first useful error

Capture the complete underlying Redis error from Infisical's logs. Do not copy the Redis URL or passwords into an incident report.

| Evidence | What to investigate |
| --- | --- |
| `NOAUTH Authentication required` | No successful authentication on that connection; credentials may be absent or an earlier `AUTH` may have failed |
| `WRONGPASS` | Wrong username/password pair, disabled user, or credentials for a different endpoint |
| `NOPERM` | The authenticated user lacks permission for the command, key, or channel |
| Certificate validation or TLS handshake error | Scheme, TLS port, trusted CA, certificate identity, or required client certificate |
| Connection refused, timeout, or DNS failure | Endpoint and network path before credential changes |
| Sentinel discovery failure | Discovery credentials, monitored master name, Sentinel command permissions, and reachability of discovered Redis nodes |

Read surrounding errors as well as the last line. A failed `AUTH` can be followed by `NOAUTH` when the client tries `PING`; the second error does not erase the first. Redis distinguishes [authentication](https://redis.io/docs/latest/commands/auth/) from [ACL authorization](https://redis.io/docs/latest/operate/oss_and_stack/management/security/acl/).

## Confirm which Redis configuration Infisical actually selects

Check the effective configuration in the running deployment without printing secret values. In the [pinned Redis builder](https://github.com/Infisical/infisical/blob/v0.167.17/backend/src/lib/config/redis.ts), the selection order is:

1. A nonempty `REDIS_URL` selects URL mode.
2. Otherwise, configured `REDIS_CLUSTER_HOSTS` selects Cluster mode.
3. Otherwise, the client uses Sentinel settings.

For **URL mode**, credentials must be supplied in the URL. That branch does not pass the separate `REDIS_USERNAME` and `REDIS_PASSWORD` fields to the client. For **Sentinel mode**, those fields authenticate to the Redis data node, while `REDIS_SENTINEL_USERNAME` and `REDIS_SENTINEL_PASSWORD` authenticate to Sentinel.

Remove stale competing settings from the deployment source. Editing a local environment file does not change an already running process; deploy the corrected configuration and verify that the replacement process received it. Check every API and worker instance if only part of the fleet reports errors.

## Test raw credentials independently of URL parsing

Set the non-secret shell variables `REDIS_HOST`, `REDIS_PORT`, and `REDIS_USER` to the intended endpoint and ACL username. Set `REDIS_CA_FILE` to the trusted CA PEM file available in the diagnostic environment. For a TLS endpoint, run:

```bash
redis-cli -e --tls --cacert "$REDIS_CA_FILE" --sni "$REDIS_HOST" \
  -h "$REDIS_HOST" -p "$REDIS_PORT" \
  --user "$REDIS_USER" --askpass PING
```

Enter the **raw password**, not a percent-encoded password. The prompt keeps it out of the command arguments. For an explicitly configured plaintext private endpoint, omit `--tls`, `--cacert` and its value, and `--sni` and its value. Use the correct port for that transport.

Require an actual `PONG` and inspect stderr. A zero exit code alone is not sufficient evidence of a successful authentication sequence; `-e` helps surface command errors. A successful `PING` establishes only this connection and command. It does not prove Infisical's full command set or background jobs have permission.

Use the ACL username provided by your Redis operator. Redis's password-only authentication maps to the `default` user; a named application user is not selected merely because its password matches. The [Redis CLI reference](https://redis.io/docs/latest/develop/tools/cli/) documents prompting, URI syntax, TLS, and certificate options.

If the raw-credential test fails with `WRONGPASS`, fix the endpoint, username, user status, or password first. If it succeeds while Infisical URL mode fails, investigate encoding and the effective URL rather than immediately rotating the password again.

## Encode the URL components once

Characters such as `@`, `:`, `/`, `?`, `#`, and `%` can have structural meaning in a URI. Encode the username and password separately, leaving the scheme, separators, hostname, port, and database path intact. Shell quoting prevents shell interpretation; it does not perform URI encoding.

Save this small utility as `make-redis-url.py`. It accepts a DNS hostname, prompts for the raw password, and creates a private file without overwriting an existing one:

```python
import argparse
import getpass
import os
from urllib.parse import quote

parser = argparse.ArgumentParser()
parser.add_argument("--host", required=True)
parser.add_argument("--port", type=int, default=6379)
parser.add_argument("--user", default="default")
parser.add_argument("--tls", action="store_true")
args = parser.parse_args()

if not args.host or any(c in args.host for c in ":/@?# "):
    parser.error("--host must be a DNS hostname, without a scheme or port")
if not 1 <= args.port <= 65535:
    parser.error("--port must be between 1 and 65535")

password = getpass.getpass("Redis password: ")
scheme = "rediss" if args.tls else "redis"
uri = (
    f"{scheme}://{quote(args.user, safe='')}:{quote(password, safe='')}"
    f"@{args.host}:{args.port}/0"
)
fd = os.open("redis-url.txt", os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o600)
with os.fdopen(fd, "w") as output:
    output.write(uri + "\n")
print("Wrote redis-url.txt; import it through your secret provisioning process.")
```

For example:

```bash
python3 make-redis-url.py --host redis.internal --port 6379 \
  --user infisical --tls
```

Import the resulting value as `REDIS_URL` using your normal secret provisioning process. The example selects database 0; preserve your intended database selection. Protect the generated file as a credential and remove the temporary copy after importing it.

Pass the original password to the encoder exactly once. If the literal password contains `%40`, encoding it as `%2540` is correct; if `%40` was already an encoding of `@`, encoding it again changes the password. The pinned [ioredis URL parser](https://github.com/redis/ioredis/blob/v5.11.1/lib/utils/index.ts) parses the URL and percent-decodes its credential components before authentication.

Do not percent-encode the separate `REDIS_PASSWORD` or `REDIS_SENTINEL_PASSWORD` values used in Sentinel mode. Those are password fields, not URI components.

## Fix TLS trust without disabling verification

Use `rediss://` for a TLS Redis URL and `redis://` for plaintext. Check the provider's TLS port rather than assuming a different port number. A password change cannot repair an untrusted certificate or a plaintext connection sent to a TLS listener.

For a private CA in URL mode, make the correct CA PEM available inside the Infisical container and configure `NODE_EXTRA_CA_CERTS` with that file's absolute path before starting the process. Node reads this setting at startup, so changing the environment of a running process is insufficient. See [Node's extra CA behavior](https://nodejs.org/api/cli.html#node_extra_ca_certsfile), including its limitations when a client supplies an explicit CA configuration.

Check the certificate chain, expiry, and endpoint identity. If the server requires mutual TLS, supplying the CA alone does not supply a client certificate and key. A successful CLI command with `--cert` and `--key` does not automatically configure those credentials in Infisical. Resolve the application's supported TLS configuration for your release instead of disabling certificate verification.

## Diagnose permissions after authentication works

Ask a Redis administrator to inspect the application user and recent security events. Set `REDIS_ADMIN_USER` to the authorized administrative username. These Bash commands retain the TLS settings from the earlier check and prompt for the administrator password separately:

```bash
admin=(redis-cli -e --tls --cacert "$REDIS_CA_FILE" --sni "$REDIS_HOST"
  -h "$REDIS_HOST" -p "$REDIS_PORT"
  --user "$REDIS_ADMIN_USER" --askpass)
"${admin[@]}" ACL GETUSER "$REDIS_USER"
"${admin[@]}" ACL LOG 10
```

Inspect whether the user exists and is enabled, and review its command permissions, key patterns, and channel patterns. Treat the output as operational evidence: it includes password hashes or connection details that do not belong in public logs.

[`ACL LOG`](https://redis.io/docs/latest/commands/acl-log/) distinguishes `auth`, `command`, `key`, and `channel` failures. Match the username, denied object, and timing to the Infisical error. An absent entry does not prove success; logs are bounded, and a managed service may restrict this command or expose equivalent evidence elsewhere.

On Redis 7 or later, an administrator can check a proposed command without executing it:

```bash
"${admin[@]}" ACL DRYRUN "$REDIS_USER" GET infisical:diagnostic
```

[`ACL DRYRUN`](https://redis.io/docs/latest/commands/acl-dryrun/) evaluates the named user's permissions. Replace this illustrative command and key with the actual denied operation where practical. Inspect the reply text: a denied dry run returns an explanatory string, so `redis-cli -e` can still exit successfully. Require `OK` for an allowed invocation. Even then, that result does not establish a complete Infisical ACL policy.

Correct the specific user status, credential, command, key, or channel rule through the Redis configuration owner. Do not solve every `NOPERM` by granting `+@all`. Also avoid assuming that allowing only `GET` and `SET` supports all application jobs. Validate the required operations for your exact Infisical version and features, then exercise those workflows. Ensure the intended users and ACLs are consistently provisioned on nodes that may become primary.

## Diagnose Sentinel discovery and Redis authentication separately

For Sentinel mode, first remove or clear `REDIS_URL` and `REDIS_CLUSTER_HOSTS` so they cannot select another branch. Confirm `REDIS_SENTINEL_HOSTS` contains reachable `host:port` pairs and `REDIS_SENTINEL_MASTER_NAME` exactly matches the monitored name. It is a Sentinel configuration name, not necessarily a DNS hostname.

For a private plaintext Sentinel endpoint, set `SENTINEL_HOST`, `SENTINEL_PORT`, `SENTINEL_USER`, and `SENTINEL_MASTER` to that service's values, then query discovery using its password:

```bash
redis-cli -e -h "$SENTINEL_HOST" -p "$SENTINEL_PORT" \
  --user "$SENTINEL_USER" --askpass \
  SENTINEL get-master-addr-by-name "$SENTINEL_MASTER"
```

Expect a host and port. An empty result can mean that this Sentinel does not know that master name; command completion alone is not enough. A `NOPERM` here concerns the discovery user's Sentinel command permissions. Check the [Sentinel client and authentication guidance](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/) with your Redis operator.

Next, test the returned Redis address with the **data-node** username and password, using the appropriate transport from the earlier `PING` check. Confirm that address is reachable from the application network. A successful Sentinel login does not authenticate the later connection to Redis, and Sentinel's own credentials for monitoring Redis are another server-side configuration.

For the pinned Infisical release, `REDIS_SENTINEL_ENABLE_TLS=true` alone does **not** enable TLS on either the discovery or data connection: the builder omits the `sentinelTLS` and `tls` options required by its locked client. The [HA guide](https://oneuptime.com/blog/post/2026-11-29-infisical-ha-replicas-postgresql-redis-sentinel/view) explains the source-level limitation. Do not interpret a separately successful TLS CLI probe as proof that Infisical's Sentinel path uses TLS; resolve that release-specific requirement before deployment.

After applying the specific correction, restart the affected application processes through your normal rollout procedure. Verify an authenticated Infisical secret operation and any required background job, then confirm the corresponding Redis errors stop. Direct Redis connectivity is useful evidence, but the application workflow is the final check.

The command examples were checked with an isolated Redis 7.0.11 fixture, including authentication and permission failures, local TLS, and a single Sentinel discovery query. URI encoding was checked with Node’s native WHATWG URL parser and percent-decoding, the primitives used by the pinned ioredis helper; the complete ioredis client was not executed. This is not a production-version recommendation or a test of Infisical itself, managed Redis, mutual TLS, or Sentinel failover.
