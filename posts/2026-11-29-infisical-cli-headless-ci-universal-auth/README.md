# How to Authenticate the Infisical CLI in Headless CI with Universal Auth and No Browser Login

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Infisical, CI/CD, Security, DevOps

Description: Authenticate the Infisical CLI in CI with machine identity Universal Auth, capture the access token safely, and verify project access without browser login or printing secrets.

A CI runner should not wait for a browser callback or depend on a developer's saved login. With Universal Auth, a machine identity exchanges its Client ID and Client Secret for an access token, then uses that token for the job's Infisical requests.

This guide targets **Infisical CLI v0.45.15**. It uses the release's canonical `infisical secrets-manager run` command and a Bash script that works without a saved user session or an interactive `infisical init`. Install the CLI from the [official release](https://github.com/Infisical/cli/releases/tag/v0.45.15) in your runner image, selecting the correct operating system and architecture and checking the published checksum.

## Prepare a machine identity with project access

In Infisical, create a machine identity for this workload and configure Universal Auth. Obtain its Client ID and create a Client Secret. Add the identity to the target project with a role that can read the required environment and secret path. An organization role alone does not assign project access.

Choose credential and token lifetimes appropriate to the job. The Client Secret and issued access token have separate lifetimes and usage limits. A finite Client Secret use limit must accommodate the number of jobs or matrix workers that authenticate. This example performs a fresh login per job and does not implement token renewal. If you configure periodic tokens, account for their distinct renewal behavior instead of assuming normal TTL and maximum-TTL settings apply. See the [Universal Auth guide](https://infisical.com/docs/documentation/platform/identities/universal-auth).

Create a harmless marker secret named `CI_AUTH_CHECK` with a nonempty value in the environment and folder the job should access. The script below checks that it reaches the child process without printing its value. Use a folder whose contents are appropriate for the job: the run command fetches that folder's secrets, not only the marker.

## Supply the job configuration through CI variables

Configure these variables in your CI system:

| Variable | Purpose |
| --- | --- |
| `INFISICAL_UNIVERSAL_AUTH_CLIENT_ID` | Client ID from the identity's Universal Auth configuration |
| `INFISICAL_UNIVERSAL_AUTH_CLIENT_SECRET` | Client Secret, stored as a protected CI secret |
| `INFISICAL_DOMAIN` | Public base URL of the correct Infisical instance |
| `INFISICAL_PROJECT_ID` | Target project ID |
| `INFISICAL_ENVIRONMENT` | Environment slug, such as `dev` or `prod` |
| `INFISICAL_SECRET_PATH` | Folder path, such as `/ci` |

For the domain, use your self-hosted HTTPS origin, or the correct Cloud region's origin. The official Universal Auth guide lists `https://app.infisical.com` for US Cloud and `https://eu.infisical.com` for EU Cloud. The same endpoint must be used for both authentication and secret retrieval.

These Client ID/Secret variable names are supported by the pinned [CLI authenticator](https://github.com/Infisical/cli/blob/v0.45.15/packages/util/auth.go) and [constants](https://github.com/Infisical/cli/blob/v0.45.15/packages/util/constants.go). They avoid placing the Client Secret in a `--client-secret` process argument. CI environment variables still require trusted jobs and runners; do not expose them to untrusted pull-request code or print the job environment.

## Exchange credentials and verify access in one shell

Save this as `ci/infisical-check.sh` and invoke it with Bash in the job that receives the variables above:

```bash
#!/usr/bin/env bash
set +x
set -euo pipefail

: "${INFISICAL_DOMAIN:?Set the Infisical base URL}"
: "${INFISICAL_PROJECT_ID:?Set the project ID}"
: "${INFISICAL_ENVIRONMENT:?Set the environment slug}"
: "${INFISICAL_SECRET_PATH:?Set the secret folder path}"
: "${INFISICAL_UNIVERSAL_AUTH_CLIENT_ID:?Provide the Client ID}"
: "${INFISICAL_UNIVERSAL_AUTH_CLIENT_SECRET:?Provide the Client Secret}"

unset INFISICAL_TOKEN INFISICAL_UNIVERSAL_AUTH_ACCESS_TOKEN CI_AUTH_CHECK
trap 'unset INFISICAL_TOKEN INFISICAL_UNIVERSAL_AUTH_CLIENT_ID INFISICAL_UNIVERSAL_AUTH_CLIENT_SECRET' EXIT

INFISICAL_TOKEN="$(
  infisical login \
    --method=universal-auth \
    --plain \
    --silent \
    --log-level=error \
    --domain="$INFISICAL_DOMAIN"
)"

if [[ -z "$INFISICAL_TOKEN" ]]; then
  printf '%s\n' 'Infisical login returned no token' >&2
  exit 1
fi
export INFISICAL_TOKEN
unset INFISICAL_UNIVERSAL_AUTH_CLIENT_ID INFISICAL_UNIVERSAL_AUTH_CLIENT_SECRET

infisical secrets-manager run \
  --silent \
  --log-level=error \
  --domain="$INFISICAL_DOMAIN" \
  --projectId="$INFISICAL_PROJECT_ID" \
  --env="$INFISICAL_ENVIRONMENT" \
  --path="$INFISICAL_SECRET_PATH" \
  --include-imports=false \
  --expand=false \
  --recursive=false \
  -- sh -eu -c '
    : "${CI_AUTH_CHECK:?CI_AUTH_CHECK is missing}"
    printf "%s\n" "Infisical CI access verified"
  '
```

The explicit `--method=universal-auth` selects machine authentication. `--interactive` is a user-login option; it is not needed for this flow. In the [pinned login implementation](https://github.com/Infisical/cli/blob/v0.45.15/packages/cmd/login.go), machine login with `--plain` prints the returned token and exits that branch without saving a user login profile.

The assignment and `export` are separate on purpose. A plain assignment takes the command substitution's exit status, so a failed login stops this Bash script under `set -e`. Combining them as `export INFISICAL_TOKEN="$(...)"` can hide the login failure behind a successful `export`.

The script also clears `INFISICAL_UNIVERSAL_AUTH_ACCESS_TOKEN` before login because that variable takes precedence over `INFISICAL_TOKEN` in this release. Otherwise, a stale token could silently override the newly captured one. The precedence is defined in the [token-selection helper](https://github.com/Infisical/cli/blob/v0.45.15/packages/util/helper.go).

`--silent` suppresses informational output; it is not a general secret-redaction control. The explicit error log level also avoids ambient debug logging of the injected environment. The [run implementation](https://github.com/Infisical/cli/blob/v0.45.15/packages/cmd/run.go) logs injected variables at debug level. Keep shell tracing disabled around authentication and secret-consuming commands.

The script clears any inherited `CI_AUTH_CHECK` so an unrelated runner variable cannot make the marker check pass. The example disables imported secrets, recursive fetching, and reference expansion to make the smoke check's scope explicit. Adjust those options deliberately if the real workload needs imports or references. The identity's permissions remain the authorization boundary.

## Run the actual workload in the same job

Once the marker check succeeds, replace the command after `--` with your existing build, test, or deployment command. For example, an existing executable `./ci/build.sh` can become the child command. Keep the login and secret-consuming invocation in the same script, or explicitly handle your CI platform's environment transfer between steps.

Do not print or persist the returned token merely to transfer it between jobs. Authenticate separately in each job that needs it, using that job's protected credentials and appropriate permissions. The script removes the bootstrap credentials before starting the child, but the child still runs in a trusted environment containing the access token and injected secrets.

The EXIT trap clears shell variables; it does not revoke the server-side token. Use configured expiration and the platform's credential/token revocation controls for lifecycle management. Long-running workflows need an intentional renewal or fresh-login strategy; this script does not automatically renew its captured token.

## Diagnose the layer that failed

| Symptom | What to check |
| --- | --- |
| Browser prompt or user-login flow | Explicit `--method=universal-auth`, correct CLI binary, and the script actually being executed |
| Missing Client ID/Secret error | CI variable names, secret availability to this job, and empty or incorrectly scoped variables |
| Login rejected | Credential pair, selected instance/region, secret expiration or use limits, and any configured network restrictions |
| Authentication succeeds but secret retrieval is denied | Project membership, project role, environment slug, path permissions, and token restrictions |
| Marker missing | Correct environment/folder, exact `CI_AUTH_CHECK` key, nonempty value, and whether the job expected an import that this check disables |
| Works locally but fails in CI | Runner DNS/egress/TLS trust, the installed CLI version, and differences in protected-variable availability |

A successful login proves credential exchange. It does not prove access to a project. A successful marker check proves that the CLI could retrieve the configured marker secret and inject it into that child process; it does not test the rest of your application.

The exact script was checked with the official v0.45.15 binary against a private recording API fixture using synthetic credentials and responses. The checks cover the CLI request flow, token handoff, failure propagation, and child environment behavior. They do not validate a live Infisical server's authentication, RBAC, expiration rules, real CI secret injection, or a production deployment.
