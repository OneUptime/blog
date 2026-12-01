# How to Authenticate GitHub Actions to Infisical with OIDC Instead of a Long-Lived Client Secret

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Infisical, GitHub Action, OIDC, Security

Description: Replace a stored Infisical Client Secret in GitHub Actions with OIDC authentication, exact workload claims, scoped project access, and a pinned secrets-fetching action.

A GitHub Actions job can prove its identity to Infisical using a signed token issued for that job. Infisical checks the token against a machine identity's OIDC configuration and issues an access token. The job then uses that access token to retrieve its secrets.

This removes the stored Universal Auth Client Secret from the workflow. Temporary bearer credentials and the application secrets still exist on the runner, so trusted workflow code, narrow permissions, and careful output handling remain necessary.

The example uses GitHub.com, a GitHub environment named `production`, and Infisical environment slug `prod`. It pins **Infisical Secrets Action v1.0.9** to its release commit and checks server behavior against **Infisical v0.167.17**. These are explicit example versions, not a claim that they are the latest.

## Create a dedicated identity and a small secret scope

Create a machine identity such as `github-billing-prod` in Infisical. Give it only the organization permissions it needs; a runtime reader normally does not need organization administration. Configure **OIDC Auth** on this identity. A new identity may initially have Universal Auth enabled; remove that unused method for this dedicated identity. Keep an existing production identity intact while you establish and test the replacement. Infisical's [GitHub OIDC guide](https://infisical.com/docs/documentation/platform/identities/oidc-auth/github) describes the identity configuration and exchange.

Add the identity to the required project. Organization membership alone does not authorize secret reads. For this example, create `/apps/billing` in `prod`, with a harmless, nonempty secret named `CI_AUTH_CHECK`. Keep this folder free of imports and secret references while establishing the smoke check.

Assign a custom project role containing this permission rule:

```json
[
  {
    "subject": "secrets",
    "action": ["describeSecret", "readValue"],
    "conditions": {
      "environment": {"$eq": "prod"},
      "secretPath": {"$eq": "/apps/billing"}
    }
  }
]
```

This is a role's permissions array, not a complete role-creation request. The paired conditions grant reads in that exact environment and folder, without write access or child-folder access. The [project permissions reference](https://infisical.com/docs/internals/permissions/project-permissions#subject-secrets) documents these modern actions. Do not mix them with the legacy `read` action in the same secret permission rule.

Custom roles require an appropriate plan or license. Project roles combine permissions, so retaining Viewer or Admin alongside this role would preserve broader access. Check [role availability and permissions](https://infisical.com/docs/documentation/platform/access-controls/role-based-access-controls), including additional privileges. Also inspect **Folder Access**: folder grants can replace the project role's effective permissions and can apply to descendants. This example assumes no overriding grant. See [folder access controls](https://infisical.com/docs/documentation/platform/access-controls/folder-rbac).

If scoped roles are unavailable, use a separately isolated project containing only secrets appropriate for this identity, and review the broader built-in role explicitly. A request's folder filter is not an authorization policy.

## Bind OIDC trust to the intended job

Configure the identity's OIDC fields as follows:

| Field | Value for this example |
| --- | --- |
| OIDC Discovery URL | `https://token.actions.githubusercontent.com` |
| Issuer | `https://token.actions.githubusercontent.com` |
| Audiences | `infisical-billing-prod` |
| Subject | The exact `sub` issued for the intended repository's `production` job |
| Access Token TTL | `600` seconds for this short fetch operation |
| Access Token Max TTL | `600` seconds |

The audience is a deliberately chosen recipient string, not a URL the action visits. The workflow below requests that same string with `oidc-audience`. A matching audience alone is insufficient: another repository can request that audience too.

Determine the actual subject before configuring it. A job using `environment: production` has an environment-shaped subject, rather than a branch-shaped subject. For example, a legacy default subject could be `repo:example/billing:environment:production`; an immutable-format example is `repo:example@123456/billing@456789:environment:production`.

GitHub.com repositories created after July 15, 2026 use the immutable default format; renames and transfers after that date also switch formats. Older repositories can opt in, and organization templates can replace the default subject structure. GitHub Enterprise Server is outside this rollout. Copy the exact configured or observed subject, including case and escaping, rather than substituting names into a remembered example. See [GitHub's subject reference](https://docs.github.com/en/actions/reference/security/oidc#immutable-subject-claims).

For an uncertain subject, use the selected-claims procedure in [Debug GitHub OIDC Cloud Login](/blog/post/2026-11-20-debug-github-oidc-cloud-login-claims/view) inside the same job before the fetch step, with `OIDC_AUDIENCE=infisical-billing-prod`. Inspect only the necessary claims; decoding them does not verify the signature. Do not paste the encoded JWT into a public decoder.

Add these bound claims, replacing the two numeric placeholders with your actual repository and owner IDs:

```json
{
  "repository_id": "YOUR_REPOSITORY_ID",
  "repository_owner_id": "YOUR_OWNER_ID",
  "ref": "refs/heads/main",
  "event_name": "workflow_dispatch"
}
```

This is the **Claims** map, not an entire OIDC configuration request. It matches the manually triggered `main` workflow below. Infisical v0.167.17 verifies the JWT and its issuer, enforces the subject and audience restrictions, and checks every configured claim. Its [OIDC service](https://github.com/Infisical/infisical/blob/v0.167.17/backend/src/services/identity-oidc-auth/identity-oidc-auth-service.ts) rejects missing or mismatched bound claims. Use exact strings here; the supported glob matching can make a repository-wide wildcard substantially broader than intended.

Create the GitHub `production` environment before running the workflow. Restrict its deployment branches to `main`, and configure required reviewers where supported by your repository and plan. These [environment rules](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments) gate whether the job starts. The Infisical `ref` bound claim separately restricts which token can authenticate. An environment subject by itself does not encode the branch.

This trust permits any otherwise matching job in the repository. If you also need to constrain a particular workflow, deliberately bind its actual `workflow_ref`, or `job_workflow_ref` for a called reusable workflow, after checking the claims produced by that arrangement. Protect changes to privileged workflow files and the branch they run from.

## Fetch secrets with the pinned action

Under the GitHub `production` environment's configuration variables, set:

| Variable | Contents |
| --- | --- |
| `INFISICAL_IDENTITY_ID` | The dedicated machine identity's ID |
| `INFISICAL_PROJECT_SLUG` | The target project's slug, not its UUID |
| `INFISICAL_DOMAIN` | Your Infisical HTTPS base URL, without a trailing slash |

The [documented Cloud base URLs](https://infisical.com/docs/documentation/platform/identities/universal-auth) are `https://app.infisical.com` for US Cloud and `https://eu.infisical.com` for EU Cloud; use your own origin when self-hosting. These identifiers and addresses are configuration, not Client Secrets. The runner must reach Infisical; the Infisical server must also reach GitHub's discovery and signing-key endpoints.

Save this workflow as `.github/workflows/infisical-check.yml`:

```yaml
name: Infisical OIDC access check

on:
  workflow_dispatch:

permissions: {}

jobs:
  verify:
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    environment: production
    permissions:
      id-token: write
    steps:
      - name: Clear an inherited smoke-check value
        shell: bash
        run: printf 'CI_AUTH_CHECK=\n' >> "$GITHUB_ENV"

      - name: Fetch billing secrets
        uses: Infisical/secrets-action@8a06c1bdcd5b8635d510c52d4b57a92c1ccef785 # v1.0.9
        with:
          method: oidc
          identity-id: ${{ vars.INFISICAL_IDENTITY_ID }}
          oidc-audience: infisical-billing-prod
          domain: ${{ vars.INFISICAL_DOMAIN }}
          project-slug: ${{ vars.INFISICAL_PROJECT_SLUG }}
          env-slug: prod
          secret-path: /apps/billing
          include-imports: 'false'
          recursive: 'false'
          export-type: env

      - name: Verify delivery without printing the value
        shell: bash
        run: |
          set +x
          set -euo pipefail
          : "${CI_AUTH_CHECK:?Infisical smoke-check secret is missing or empty}"
          printf '%s\n' 'Infisical OIDC access verified'
```

The `id-token: write` permission lets this job request an OIDC token. It grants neither repository write access nor Infisical project access. No checkout is needed for this check. If your real job checks out code, grant the required `contents: read` permission and pin that action too. GitHub explains these distinctions in its [OIDC permissions and token-request documentation](https://docs.github.com/en/actions/reference/security/oidc#workflow-permissions-for-the-requesting-the-oidc-token).

The commit above is the verified v1.0.9 release target. Its [action metadata](https://github.com/Infisical/secrets-action/blob/8a06c1bdcd5b8635d510c52d4b57a92c1ccef785/action.yaml) still declares `runs.using: node20`. GitHub.com runners now execute JavaScript actions on Node 24: GitHub's [September 23, 2026 announcement](https://github.blog/changelog/2026-09-23-node-20-is-no-longer-available-in-github-actions/) confirms that Node 20 and its temporary opt-out are unavailable. A commit pin identifies the action code without fixing the hosted runner's runtime. Verify the pinned release on your target runner and review Node 24 support when selecting upgrades.

## Understand the credentials and exported values

In this release, [the authentication implementation](https://github.com/Infisical/secrets-action/blob/8a06c1bdcd5b8635d510c52d4b57a92c1ccef785/infisical.js) calls `core.getIDToken(oidcAudience)`. The toolkit uses the runner's `ACTIONS_ID_TOKEN_REQUEST_URL` and `ACTIONS_ID_TOKEN_REQUEST_TOKEN` to obtain a JWT. The action posts `identityId` and that JWT to `/api/v1/auth/oidc-auth/login`, then uses the returned access token as a bearer credential for its secret request. There is no Universal Auth Client Secret in this path.

The same release fetches through `/api/v3/secrets/raw`, which is deprecated but present in the pinned server. It always requests reference expansion. Disabling imports and recursion therefore does not disable references; add reference dependencies to the permission review before using a reference-bearing folder. The [server route](https://github.com/Infisical/infisical/blob/v0.167.17/backend/src/server/routes/v3/deprecated-secret-router.ts) documents that request surface.

With `export-type: env`, the [action entrypoint](https://github.com/Infisical/secrets-action/blob/8a06c1bdcd5b8635d510c52d4b57a92c1ccef785/index.js) registers fetched values for masking and writes them through GitHub's environment-file mechanism. Subsequent steps in the job can read all fetched values. The access token is used internally rather than exported as an action output. This release has no post-job token-revocation hook or renewal loop.

Fetch immediately before the steps that need secrets. Do not run untrusted pull-request code in this privileged job or print its environment, raw API responses, or encoded tokens. Masks are not protection against transformed output or uploaded artifacts; see GitHub's [secure workflow guidance](https://docs.github.com/en/actions/reference/security/secure-use).

Set the Infisical token lifetime explicitly instead of relying on a default. The example's ten-minute lifetime is for authentication and fetching, and should be adjusted to the actual operation. Each action invocation performs a fresh login. Token expiry does not erase values already exported into the job, revoke the underlying database password, or refresh an application secret after rotation. The [OIDC login response](https://github.com/Infisical/infisical/blob/v0.167.17/backend/src/server/routes/v1/identity-oidc-auth-router.ts) reports the configured lifetime; distinguish it from GitHub's JWT lifetime and the application's credential lifetime.

## Verify the boundary before retiring the Client Secret

Dispatch the workflow from `main`. Confirm the fetch succeeds, the marker check passes, and the Infisical audit event identifies the intended machine identity. The action retrieves the folder's secrets; the marker only proves delivery of that nonempty key to the next step.

Use a disposable test identity and harmless data to exercise rejection cases: an incorrect audience, another repository, an unapproved event or branch, and a read outside the allowed Infisical folder. Separate a skipped job or an environment gate from a request actually rejected by Infisical. Do not broaden the production identity just to make a negative test run.

When something fails, locate the operation first:

| Failure stage | Check |
| --- | --- |
| Job does not start | Selected branch, job condition, environment rules, and pending review |
| GitHub token request fails | Effective `id-token: write`, runner token-request variables, and reusable-workflow caller permissions |
| OIDC exchange is rejected | Identity ID, instance, issuer, audience, exact subject, bound claims, JWT validity, and server access to discovery/JWKS |
| Login succeeds but fetching fails | Project slug, membership, role, environment/path, folder overrides, and reference dependencies |
| Fetch succeeds but marker is absent | Marker key and value, selected folder, and unintended permissions filtering |

After the required workflows pass using the new identity, remove their old Client Secret inputs and revoke the obsolete Universal Auth credential through your normal credential-management process. Re-run the workflows to detect hidden fallback paths. Keep unrelated consumers of that credential in the migration inventory before revoking it.

The workflow and JSON examples were checked locally. The pinned action's actual entrypoint and bundled dependencies were exercised against fixed synthetic loopback responses, including token issuance, exchange, fetch failures, and missing markers. These checks used Node 24 locally; they did not execute a GitHub-hosted runner or its action dispatch. They do not establish real GitHub claim issuance, Infisical signature verification or authorization, environment protection, or runner masking. Complete the acceptance and rejection checks against your own deployment before relying on the boundary.
