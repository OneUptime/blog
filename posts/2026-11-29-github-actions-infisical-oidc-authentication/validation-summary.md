# Validation review

Status: validated

Post type: technical tutorial

Technologies: Infisical, GitHub Action, OIDC, Security

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://infisical.com/docs/documentation/platform/identities/oidc-auth/github
- https://docs.github.com/en/actions/reference/security/oidc
- https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments
- https://infisical.com/docs/internals/permissions/project-permissions
- https://infisical.com/docs/documentation/platform/access-controls/role-based-access-controls
- https://infisical.com/docs/documentation/platform/access-controls/folder-rbac
- https://docs.github.com/en/actions/reference/security/secure-use
- https://api.github.com/repos/Infisical/secrets-action/git/ref/tags/v1.0.9
- https://api.github.com/repos/Infisical/secrets-action/git/trees/v1.0.9?recursive=1
- https://raw.githubusercontent.com/Infisical/infisical/v0.167.17/docs/documentation/platform/identities/oidc-auth/github.mdx
- https://raw.githubusercontent.com/Infisical/secrets-action/8a06c1bdcd5b8635d510c52d4b57a92c1ccef785/action.yaml
- https://raw.githubusercontent.com/Infisical/secrets-action/8a06c1bdcd5b8635d510c52d4b57a92c1ccef785/package.json
- https://raw.githubusercontent.com/Infisical/secrets-action/8a06c1bdcd5b8635d510c52d4b57a92c1ccef785/README.md
- https://raw.githubusercontent.com/Infisical/infisical/v0.167.17/backend/src/services/identity-oidc-auth/identity-oidc-auth-service.ts
- https://raw.githubusercontent.com/Infisical/infisical/v0.167.17/backend/src/services/identity-oidc-auth/identity-oidc-auth-fns.ts
- https://raw.githubusercontent.com/Infisical/infisical/v0.167.17/backend/src/services/identity-oidc-auth/identity-oidc-auth-validators.ts
- https://raw.githubusercontent.com/Infisical/infisical/v0.167.17/backend/src/server/routes/v1/identity-oidc-auth-router.ts
- https://raw.githubusercontent.com/Infisical/secrets-action/8a06c1bdcd5b8635d510c52d4b57a92c1ccef785/index.js
- https://raw.githubusercontent.com/Infisical/secrets-action/8a06c1bdcd5b8635d510c52d4b57a92c1ccef785/infisical.js
- https://codeload.github.com/Infisical/secrets-action/tar.gz/8a06c1bdcd5b8635d510c52d4b57a92c1ccef785
- https://raw.githubusercontent.com/Infisical/infisical/v0.167.17/backend/src/server/routes/v3/deprecated-secret-router.ts
- https://infisical.com/docs/documentation/platform/identities/universal-auth
- https://github.blog/changelog/2026-09-23-node-20-is-no-longer-available-in-github-actions/

## Review and checks

- {"name": "Exact JSON/YAML parse, intended policy/claims, least permissions and action input schema", "result": "passed", "scope": "Syntax and configuration review; no authorization execution"}
- {"name": "Both exact workflow shell blocks parse under bash -n", "result": "passed"}
- {"name": "Official v1.0.9 tag-to-commit and extracted action/key dependency blob hashes", "result": "passed"}
- {"name": "Nine native action and exact probe cases", "result": "passed", "detail": "Success,missing identity,missing request credential,401 issuance,missing issuer value,403 exchange,403 secret read,missing marker,empty marker. Exact audience/body/queries,bearer handoff,environment output and failure exits verified."}
- {"name": "README metadata, known tags, exact title, unique catalog path, balanced fences, internal links, trailing whitespace and README-only folder", "result": "passed"}
- {"name": "Final prose-only citation edit preserves every previously tested code fence exactly", "result": "passed", "evidence": "[local validation fixture]"}
- {"name": "Current GitHub runtime correction; final code fences retain tested hashes", "result": "passed", "evidence": "[local validation fixture]"}
- {"name": "Independent root review, current runtime correction and exact final fence/source/artifact verification", "result": "passed", "evidence": "[local validation fixture]"}
- Nine actual pinned-action cases and exact published probes reused, not rerun.
- Final three fences byte-match successfully executed inputs; six source/dependency gitblob hashes match official pinned tree.
- 18 cached official sources and all preserved snapshots hash verified.
- README-only folder, known metadata, unique catalog title/path, local internal link, 17 externalHTTP200 and three remaining anchors verified.

## Corrections

- Current GitHub.com Node24 runtime distinguished from historical node20 action metadata, supported by current GitHub changelog.
- Removed unsupported UniversalAuth step URL fragment; correct full documentation page retained.
- Restored original executed evidence hashes; runtime correction retained in supplements.

## Limitations

- Actual unmodified official release action entrypoint and bundled modules; private recorder returns fixed synthetic responses. No GitHub issuer or Infisical server logic executes.
- Local Node v24.22.3 checks did not execute the GitHub-hosted runner or action dispatch. The pinned action metadata still says node20, while current GitHub.com runners use Node24 per the September23,2026 changelog.
- A minimal parser transfers the action environment file into a shell process for the published probe; this does not execute the real GitHub runner or establish runner masking.
- Raw synthetic add-mask commands are retained in evidence, with no claim that the raw process stdout omits values.
- No real credentials, live GitHub workflow, Infisical configuration, project, identity, folder or secrets accessed or changed.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `3157619a0d48f1b46a2cf73689279a804dadedf5f01725425ac9277b69a0ed4d`
