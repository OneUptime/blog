# How to Structure Shared and Per-Application Secrets in Infisical Without Widening Machine-Identity Access

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Infisical, Security, Secret, DevOps

Description: Organize shared and application secrets with exact environment and folder permissions, deliberate imports, separate machine identities, and checks for unintended access.

Billing and orders services both need the telemetry endpoint. A separate payment worker needs the payment-provider credential. Putting everything under `/shared` and granting every machine identity access to that tree makes the configuration convenient while giving each application more credentials than it needs.

Use folders to group secrets by their intended readers, then give each machine identity explicit access to its application folder and the shared folders it actually consumes. Imports assemble configuration; they do not replace the permission design.

This example uses one Infisical project, server behavior checked against **v0.167.17**, and **CLI v0.45.15**. It uses ordinary same-project imports without replication or approval-policy copying. Cross-project sharing has a different authorization model, discussed below.

## Group shared secrets by audience

Within each environment, create a layout like this:

```text
prod
├── apps
│   ├── billing
│   │   ├── DATABASE_URL
│   │   └── BILLING_SCOPE_CHECK
│   └── orders
│       ├── DATABASE_URL
│       └── ORDERS_SCOPE_CHECK
└── shared
    ├── telemetry
    │   ├── OTEL_ENDPOINT
    │   └── SHARED_SCOPE_CHECK
    └── payments
        ├── PAYMENT_API_KEY
        └── PAYMENT_SCOPE_CHECK
```

Here, `prod` is the environment slug, not part of a secret path. The billing path is `/apps/billing`. The two `DATABASE_URL` keys belong to different folders and should use separate database principals. A common database server does not require a common database password.

Treat `/shared/telemetry` as a small contract: every secret placed there must be appropriate for both applications. Keep `/shared` itself empty. Adding a payment credential to the telemetry folder would expose it to every identity already allowed to read that folder, without changing any role.

Use the same folder names in `dev` or `staging` if useful, but create separate identities and permissions for those environments. Do not use a single production identity for developer laptops and preview deployments. Infisical scopes secrets by environment and path; the [access-control concepts](https://infisical.com/docs/documentation/platform/secrets-mgmt/concepts/access-control) describe that hierarchy.

The intended runtime access is:

| Identity | Environment | Exact readable paths |
| --- | --- | --- |
| `billing-prod` | `prod` | `/apps/billing`, `/shared/telemetry` |
| `orders-prod` | `prod` | `/apps/orders`, `/shared/telemetry` |

Neither identity can read `/shared/payments` in this initial design. If billing later needs payments, add that exact folder as a reviewed dependency. Do not replace the two narrow paths with `/shared/**` to make a missing value appear.

## Assign a narrow project role

Create the machine identities, configure their chosen authentication method, and add them to the project. Authentication settings determine who can obtain an identity's token; project permissions determine what that token can retrieve.

In the project's Access Control area, create a custom role named `billing-prod-reader`. Give it only **Describe Secret** and **Read Value** on the two exact environment/path pairs above. For API-based role management, the equivalent `permissions` array is:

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
  }
]
```

This is the permissions array inside a role request, not a complete API request body. Both conditions apply to each rule. Exact equality does not grant child folders such as `/apps/billing/admin`; add another explicit path only when the application needs it. The [project permissions reference](https://infisical.com/docs/internals/permissions/project-permissions) documents the action names and condition operators.

Assign this role to `billing-prod`, and create the corresponding orders role with `/apps/orders`. Leave secret writes, import management, role administration, and identity administration with deployment or platform administrators. The runtime command below fetches secrets from known paths and does not need permission to create imports.

Check every existing project role and additional privilege on the identity. Adding a narrow role alongside Viewer, Member, or Admin does not narrow that broader role: project roles combine their permissions. Viewer still reads across the project. Custom roles require the appropriate plan or self-hosted license; verify availability before choosing this layout. See [role-based access controls](https://infisical.com/docs/documentation/platform/access-controls/role-based-access-controls).

Also inspect the identity's **Folder Access** entries. Folder grants can override project roles, either narrowing or widening access, and a recursive grant on an ancestor can affect new descendants. The policy above assumes no overriding folder grant. These rules differ from additive project roles and [are documented separately](https://infisical.com/docs/documentation/platform/access-controls/folder-rbac).

Use the modern action pair shown above. Do not add the legacy `read` action to it: the pinned [permission-input validator](https://github.com/Infisical/infisical/blob/v0.167.17/backend/src/server/lib/project-permission-input.ts) rejects mixing `read` with `describeSecret` or `readValue`.

## Import only an approved shared folder

As an administrator, open `prod` → `/apps/billing`, select **Add New → Import Secrets**, and import `prod` → `/shared/telemetry` from the same project. Repeat for `/apps/orders`. Keep this example to one ordinary import per destination, with no nested imports in the shared folder.

The application reads its own folder with imports enabled. Its identity still needs the source-folder read permissions shown above. In v0.167.17, the [import resolver](https://github.com/Infisical/infisical/blob/v0.167.17/backend/src/services/secret-import/secret-import-fns.ts) evaluates same-project imported secrets using the source environment and path. The [secret-list service](https://github.com/Infisical/infisical/blob/v0.167.17/backend/src/services/secret-v2-bridge/secret-v2-bridge-service.ts) supplies checks for both secret description and value access. An inaccessible imported key may be omitted; do not assume every missing permission produces a `403`.

Avoid duplicate key names across the application folder and its imports. If several imports contain the same key, their order matters: the bottom-most import wins according to the [import documentation](https://infisical.com/docs/documentation/platform/secret-reference). A role review is much easier when `DATABASE_URL` has one intentional source and telemetry has distinct key names.

A reference is another dependency. For example, a value containing `${prod.shared.telemetry.OTEL_ENDPOINT}` points at the telemetry folder even if you disable imports. Same-project reference expansion also checks access to the referenced secret. In the pinned implementation, [reference expansion](https://github.com/Infisical/infisical/blob/v0.167.17/backend/src/services/secret-v2-bridge/secret-reference-fns.ts) uses permission callbacks for those reads. Review references and imports together; turning off one does not turn off the other.

For the initial configuration, keep the values literal and disable expansion in the check below. If the real application needs references, enable expansion deliberately and test those dependencies too.

## Verify the machine identity, including missing access

Have an administrator create the four harmless, nonempty `*_SCOPE_CHECK` markers in the folders shown above. These markers are test data, not credentials. Obtain a fresh token for **billing-prod**, using its real authentication method rather than an administrator's saved login. The [headless CLI authentication guide](/blog/post/2026-11-29-infisical-cli-headless-ci-universal-auth/view) covers Universal Auth token capture.

Supply `INFISICAL_TOKEN`, `INFISICAL_DOMAIN`, and `INFISICAL_PROJECT_ID` through your trusted runtime configuration. Use the correct HTTPS base URL for your instance or Cloud region. Run this Bash script with CLI v0.45.15:

```bash
#!/usr/bin/env bash
set +x
set -euo pipefail

: "${INFISICAL_TOKEN:?Provide the billing-prod access token}"
: "${INFISICAL_DOMAIN:?Set the Infisical base URL}"
: "${INFISICAL_PROJECT_ID:?Set the project ID}"

export INFISICAL_TOKEN
unset INFISICAL_UNIVERSAL_AUTH_ACCESS_TOKEN
unset BILLING_SCOPE_CHECK SHARED_SCOPE_CHECK ORDERS_SCOPE_CHECK PAYMENT_SCOPE_CHECK

infisical secrets-manager run \
  --silent \
  --log-level=error \
  --domain="$INFISICAL_DOMAIN" \
  --projectId="$INFISICAL_PROJECT_ID" \
  --env=prod \
  --path=/apps/billing \
  --include-imports=true \
  --expand=false \
  --recursive=false \
  --secret-overriding=false \
  -- sh -eu -c '
    : "${BILLING_SCOPE_CHECK:?Billing marker is missing}"
    : "${SHARED_SCOPE_CHECK:?Shared marker is missing}"
    if [ "${ORDERS_SCOPE_CHECK+x}" = x ] || [ "${PAYMENT_SCOPE_CHECK+x}" = x ]; then
      printf "%s\n" "An unexpected scope marker was delivered" >&2
      exit 1
    fi
    printf "%s\n" "Billing and shared markers verified"
  '
```

Clearing inherited marker variables prevents the shell environment from making a missing secret look present. Clearing the alternate token variable prevents it from taking precedence over the supplied token in this CLI release. The check prints no values, and explicit error-level logging avoids debug output of injected secrets. It fetches the folder's other authorized secrets too, so run it only in a trusted environment.

The import flag controls configuration assembly. `--recursive=false` limits the requested folder traversal, and `--expand=false` disables reference expansion for this check. None of these flags restrict what a stolen token could request with different flags. The server-side policy remains the boundary.

A successful check is only the positive half of verification. Using the same identity and an administrator-confirmed set of existing markers, test this matrix with your CLI or SDK's individual-secret read operation and suppress secret-value output:

| Request as `billing-prod` | Required result |
| --- | --- |
| `prod`, `/apps/billing`, `BILLING_SCOPE_CHECK` | Readable |
| `prod`, `/shared/telemetry`, `SHARED_SCOPE_CHECK` | Readable directly as well as through the import |
| `prod`, `/apps/orders`, `ORDERS_SCOPE_CHECK` | No readable value |
| `prod`, `/shared/payments`, `PAYMENT_SCOPE_CHECK` | No readable value |
| `staging`, `/apps/billing`, a marker confirmed to exist there | No readable value |
| `prod`, `/apps/billing/admin`, a marker confirmed to exist there | No readable value |

Distinguish an authorization denial or permission-filtered result from an expired token, nonexistent marker, DNS failure, or wrong project. A failed request alone does not prove the policy is correct. Also list from `/` recursively and confirm that no unauthorized markers are returned; an empty root folder alone proves little. Repeat the checks for `orders-prod` with the application paths reversed.

In an isolated test setup, remove the billing identity's shared-folder permission and repeat the positive script. The shared marker must disappear or the request must fail. Restore the intended permission afterward. This catches a forgotten broad role or folder grant that still makes the shared source readable.

## Keep project boundaries deliberate

Use separate projects when applications have different administrators or need a stronger separation of ownership. A shared folder in one large project is useful organization, but project administrators still control the project.

Cross-project sharing intentionally changes the access model. With the feature enabled and a source-folder Project Grant to the target project, consumers in the target project can use shared secrets without receiving ordinary membership in the source project. That grant delegates access to the target project; review its source folder and the target's readers as carefully as a direct role. It is a paid feature and is distinct from same-project imports. The [cross-project sharing documentation](https://infisical.com/docs/documentation/platform/secret-reference#cross-project-secret-sharing) explains the required organization setting and grants.

Before adding a shared key, changing an import, or introducing a reference, identify every application that can receive the resulting value. After changing the structure, rerun positive and negative reads with fresh workload tokens. Updating Infisical configuration also does not update environment variables in an already running process; handle delivery and application reload separately.

The policy fields and import behavior above were checked against official documentation and pinned source. The exact Bash script was tested with the official CLI against synthetic loopback API responses, including imported markers, missing values, unexpected markers, and request failures. These local checks exercise CLI requests and child-process behavior; they do not establish live Infisical authorization, license availability, or application delivery. Complete the access matrix against your deployment before relying on the boundary.
