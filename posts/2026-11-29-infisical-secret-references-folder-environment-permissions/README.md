# How to Use Infisical Secret References Across Folders and Environments Without Permission Failures

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Infisical, Security, Secret, Troubleshooting

Description: Trace Infisical secret references across folders and environments, grant access to their dependencies, and compare raw and expanded values without printing credentials.

A workload can read its application folder and still fail to retrieve a value stored there. If that value references a secret elsewhere, reading the destination is only the first permission check. The workload also needs access to the sources that expansion follows.

This guide uses **Infisical CLI v0.45.15**, a machine-identity access token, and the **v4 Secrets API**, with server behavior checked against **v0.167.17**. The example stays within one project and uses direct secrets with no imports configured in the example folders. Older clients, imported values, and cross-project sharing can follow different resolution paths.

## Write down the address of every reference

A secret's address includes its project, environment slug, folder path, and key. A display name such as “Production” is not necessarily the slug `prod`. The environment is separate from the folder: `/apps/billing` is the path, not `/prod/apps/billing`.

For a value stored in `prod` at `/apps/billing`, these references mean:

| Reference | Environment | Folder | Key |
| --- | --- | --- | --- |
| `${APP_CHECK}` | `prod` | `/apps/billing` | `APP_CHECK` |
| `${prod.REGION_CHECK}` | `prod` | `/` | `REGION_CHECK` |
| `${prod.shared.telemetry.REGION_CHECK}` | `prod` | `/shared/telemetry` | `REGION_CHECK` |
| `${common.reference-data.SUFFIX_CHECK}` | `common` | `/reference-data` | `SUFFIX_CHECK` |

The first form is local. The other forms name the environment explicitly, followed by folder segments and the final key. Use this dot syntax inside the reference, rather than a slash path. See the [reference syntax documentation](https://infisical.com/docs/documentation/platform/secret-reference#syntax).

Create this harmless example as a project administrator. Create the `common` environment if it does not exist, using that exact slug. Enter the values literally in Infisical's secret editor; the backticks below only mark text in this article.

| Environment | Folder | Key | Stored value |
| --- | --- | --- | --- |
| `prod` | `/apps/billing` | `APP_CHECK` | `billing` |
| `prod` | `/apps/billing` | `REFERENCE_CHECK` | `${APP_CHECK}:${prod.shared.telemetry.REGION_CHECK}:${common.reference-data.SUFFIX_CHECK}` |
| `prod` | `/shared/telemetry` | `REGION_CHECK` | `eu-west-1` |
| `common` | `/reference-data` | `SUFFIX_CHECK` | `v1` |

The expected expanded value is `billing:eu-west-1:v1`. These are public test markers, not credentials. The `common` environment illustrates an approved dependency on shared configuration; it is not a reason to let development workloads read production passwords.

Trace references recursively when designing a real value. If `REGION_CHECK` itself references another secret, that next address belongs in the dependency inventory too. Keep chains short and avoid cycles. Moving a secret to another folder can change what a local `${KEY}` means, while an explicit environment/path reference keeps pointing to its written address. The pinned [reference resolver](https://raw.githubusercontent.com/Infisical/infisical/v0.167.17/backend/src/services/secret-v2-bridge/secret-reference-fns.ts) shows the lookup and recursive expansion rules.

## Grant the workload access to the dependency paths

Add the billing machine identity to the project and give it secret description and value-read access to these three pairs:

| Environment | Exact folder | Purpose |
| --- | --- | --- |
| `prod` | `/apps/billing` | Read the composed value and its local dependency |
| `prod` | `/shared/telemetry` | Resolve the cross-folder reference |
| `common` | `/reference-data` | Resolve the cross-environment reference |

For a custom project role, the following is the `permissions` array, not a complete role-creation request:

```json
[
  {
    "subject": "secrets",
    "action": ["describeSecret", "readValue"],
    "conditions": {
      "environment": { "$eq": "prod" },
      "secretPath": { "$eq": "/apps/billing" }
    }
  },
  {
    "subject": "secrets",
    "action": ["describeSecret", "readValue"],
    "conditions": {
      "environment": { "$eq": "prod" },
      "secretPath": { "$eq": "/shared/telemetry" }
    }
  },
  {
    "subject": "secrets",
    "action": ["describeSecret", "readValue"],
    "conditions": {
      "environment": { "$eq": "common" },
      "secretPath": { "$eq": "/reference-data" }
    }
  }
]
```

Keep each environment tied to its intended path. A rule that independently allows several environments and several paths can allow unintended combinations. Exact path equality also excludes child folders. These grants allow the folder's other secrets to be read directly, so every value in a shared folder must suit its readers. For stricter policies, Infisical also supports secret-name and tag conditions; account for every referenced key when using them. The [project permissions reference](https://infisical.com/docs/internals/permissions/project-permissions#subject-secrets) documents these fields.

Use `describeSecret` and `readValue` together for this workflow. Do not combine them with legacy `read`: the pinned [permission-input validator](https://raw.githubusercontent.com/Infisical/infisical/v0.167.17/backend/src/server/lib/project-permission-input.ts) rejects that mixture. Runtime readers need no secret-write permission for expansion.

Review the identity's other roles and additional privileges. Project roles combine permissions, so attaching this narrow role alongside Viewer does not remove Viewer's broader access. Custom-role availability depends on your plan or license; check the [RBAC documentation](https://infisical.com/docs/documentation/platform/access-controls/role-based-access-controls). Also inspect **Folder Access**: a folder grant can override project-role access and can be inherited from an ancestor. The example assumes no such override. See [folder access controls](https://infisical.com/docs/documentation/platform/access-controls/folder-rbac).

## Compare raw and expanded results with the workload token

Use a fresh token for the billing machine identity, not an administrator's browser session. Supply `INFISICAL_TOKEN`, `INFISICAL_DOMAIN`, and `INFISICAL_PROJECT_ID` through trusted runtime configuration. The domain must be the correct HTTPS base URL for your instance or Cloud region. The [headless CLI guide](/blog/post/2026-11-29-infisical-cli-headless-ci-universal-auth/view) explains Universal Auth token capture.

Run this Bash script after creating the exact markers above:

```bash
#!/usr/bin/env bash
set +x
set -euo pipefail

: "${INFISICAL_TOKEN:?Provide the billing machine-identity token}"
: "${INFISICAL_DOMAIN:?Set the Infisical base URL}"
: "${INFISICAL_PROJECT_ID:?Set the project ID}"

export INFISICAL_TOKEN
unset INFISICAL_UNIVERSAL_AUTH_ACCESS_TOKEN
unset APP_CHECK REFERENCE_CHECK REGION_CHECK SUFFIX_CHECK

for expand in false true; do
  if [ "$expand" = false ]; then
    expected='${APP_CHECK}:${prod.shared.telemetry.REGION_CHECK}:${common.reference-data.SUFFIX_CHECK}'
  else
    expected='billing:eu-west-1:v1'
  fi

  infisical secrets-manager run \
    --silent \
    --log-level=error \
    --domain="$INFISICAL_DOMAIN" \
    --projectId="$INFISICAL_PROJECT_ID" \
    --env=prod \
    --path=/apps/billing \
    --include-imports=false \
    --expand="$expand" \
    --recursive=false \
    --secret-overriding=false \
    -- sh -eu -c '
      if [ "${REFERENCE_CHECK-}" != "$1" ]; then
        printf "%s\n" "Reference marker did not match the expected value" >&2
        exit 1
      fi
      printf "Reference check passed (expand=%s)\n" "$2"
    ' sh "$expected" "$expand"
done
```

The first request must deliver the literal reference expression. The second must deliver the exact composed marker. A missing key, a literal reference, an empty component, or a different environment's value fails the comparison. No returned value is printed. The expected marker is harmless and appears in command arguments; do not adapt this by placing real expected credentials there.

Clearing inherited markers prevents the parent shell from supplying a false success. Clearing the alternate token variable prevents it from taking precedence in this CLI release. Error-level logging avoids debug output of injected values. The command still retrieves the other authorized secrets in the application folder, so use a trusted execution environment.

The pinned [CLI request implementation](https://raw.githubusercontent.com/Infisical/cli/v0.45.15/packages/api/api.go) sends `expandSecretReferences=false` or `true` to `/api/v4/secrets`. The server performs the expansion on this path. Its [secret-list service](https://raw.githubusercontent.com/Infisical/infisical/v0.167.17/backend/src/services/secret-v2-bridge/secret-v2-bridge-service.ts) expands direct values before handling `includeImports=false`, so disabling imports does not disable references. Likewise, `--recursive=false` controls folder traversal, not reference dependencies. These flags do not reduce the token's server-side permissions.

## Diagnose the failing stage before changing permissions

Use the two results to narrow the investigation:

| Observation | Next check |
| --- | --- |
| Raw check fails | Confirm the token's identity, project, destination environment/path, marker existence, and destination read access. |
| Raw passes; expanded request returns `403` | Inspect each referenced address and the workload's effective value-read permission there, including deeper references and folder overrides. |
| Expanded request succeeds; marker comparison fails | Check spelling, empty sources, unresolved references, unexpected source values, and cycles. |
| Both pass; the application still fails | Confirm the real consumer uses the same identity and expansion settings, then check delivery and application parsing. |

In the pinned direct-reference resolver, an existing source that the caller cannot read raises a permission error. The list service collects expansion failures and returns `403`. A missing source with otherwise permitted access is different: the resolver leaves its `${...}` text in place. An existing source with an empty value substitutes an empty string. Neither a successful HTTP response nor a nonempty composed value proves that all dependencies resolved.

Do not apply one failure description to every Infisical client. The general documentation includes client-side and unresolved-reference descriptions, while the v4 service used here can reject the whole request. Record the client version, API path, and server version when comparing reports.

Have an administrator confirm that each source exists, then verify each source read using the same workload identity without printing its value. A failed request alone cannot distinguish missing permission from an expired token, an incorrect project, or a network failure. Also check other reference-bearing secrets in the requested folder: one unrelated failing reference can make the folder request fail.

In an isolated test setup, remove only the identity's `common` → `/reference-data` read access and repeat the script. The raw check should still pass, while the expanded request should fail. Restore the intended access and repeat. If expansion still succeeds, investigate a broader role, additional privilege, or overriding folder grant. Separately verify that administrator-confirmed markers in unrelated application folders and environments remain unreadable; successful reference expansion proves the positive dependency path only.

## Keep import and project changes explicit

This example has no imports. If you later import a reference-bearing value, recheck where local references resolve. The v4 API has destination-aware relative resolution for imported secrets, so a local `${KEY}` can select a different value than a source-only lookup. Explicit environment/path references remain tied to their named address. See [relative reference resolution](https://infisical.com/docs/documentation/platform/secret-reference#relative-reference-resolution-in-imported-secrets).

Cross-project references use a separate sharing feature and Project Grants; the same-project role recipe above does not configure them. Keep that change separate from repairing a missing same-project permission. After changing a base secret, fetch again and verify the application receives the new value: an already running process does not automatically replace its environment variables.

The examples were checked against official documentation and pinned source. The exact script was exercised with the official CLI against synthetic loopback API responses to verify its request flags, two comparisons, failure handling, and output. Those checks do not execute Infisical's server-side authorization or reference resolver. Complete the positive and negative checks against your own deployment before relying on the permissions.
