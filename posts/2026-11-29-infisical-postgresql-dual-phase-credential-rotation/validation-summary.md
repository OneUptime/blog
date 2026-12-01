# Validation review

Status: validated

Post type: technical tutorial

Technologies: Infisical, PostgreSQL, Security, Secrets Management

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://raw.githubusercontent.com/Infisical/infisical/e486db3cce518503423d77ab990840f0351ac7d7/backend/src/ee/services/secret-rotation-v2/postgres-credentials/postgres-credentials-rotation-constants.ts
- https://raw.githubusercontent.com/Infisical/infisical/e486db3cce518503423d77ab990840f0351ac7d7/backend/src/ee/services/secret-rotation-v2/postgres-credentials/postgres-credentials-rotation-schemas.ts
- https://raw.githubusercontent.com/Infisical/infisical/e486db3cce518503423d77ab990840f0351ac7d7/backend/src/ee/services/secret-rotation-v2/secret-rotation-v2-queue.ts
- https://raw.githubusercontent.com/Infisical/infisical/e486db3cce518503423d77ab990840f0351ac7d7/backend/src/ee/services/secret-rotation-v2/secret-rotation-v2-service.ts
- https://raw.githubusercontent.com/Infisical/infisical/e486db3cce518503423d77ab990840f0351ac7d7/backend/src/ee/services/secret-rotation-v2/shared/sql-credentials/sql-credentials-rotation-fns.ts
- https://raw.githubusercontent.com/Infisical/infisical/e486db3cce518503423d77ab990840f0351ac7d7/backend/src/services/app-connection/postgres/postgres-connection-fns.ts
- https://raw.githubusercontent.com/Infisical/infisical/e486db3cce518503423d77ab990840f0351ac7d7/docs/documentation/platform/secret-rotation/overview.mdx
- https://raw.githubusercontent.com/Infisical/infisical/e486db3cce518503423d77ab990840f0351ac7d7/docs/documentation/platform/secret-rotation/postgres-credentials.mdx
- https://raw.githubusercontent.com/Infisical/infisical/e486db3cce518503423d77ab990840f0351ac7d7/docs/integrations/app-connections/postgres.mdx
- https://infisical.com/docs/documentation/platform/secret-rotation/postgres-credentials
- https://infisical.com/docs/documentation/platform/secret-rotation/overview
- https://infisical.com/docs/integrations/app-connections/postgres
- https://api.github.com/repos/Infisical/infisical/git/ref/tags/v0.167.17
- https://www.postgresql.org/docs/18/sql-alterrole.html
- https://www.postgresql.org/docs/14/sql-alterrole.html
- https://www.postgresql.org/docs/18/sql-alterdefaultprivileges.html
- https://www.postgresql.org/docs/18/ddl-rowsecurity.html
- https://www.postgresql.org/docs/18/role-membership.html
- https://www.postgresql.org/docs/18/libpq-pgpass.html
- https://www.postgresql.org/docs/18/app-psql.html
- https://www.postgresql.org/docs/18/monitoring-stats.html

## Review and checks

- 29 native commands with expected outcomes; three final SQL/bash fences identical to executed inputs.
- Existing and future table/sequence access with both roles; two-way credential overlap; four negative fresh-auth cases; preexisting authenticated session survives changed password.
- Identity-sensitive RLS divergence and exact session observation query verified.
- 120 writer artifacts and21 official source hashes;11 successful final links; private cluster deleted and listener closed.
- {"name": "Pinned Infisical lifecycle and failure boundaries", "result": "passed", "evidence": "[local validation fixture]", "details": "Tag-to-commit verified. Initial reset of both users, subsequent inactive-user reset, connection-name rejection, validation, transactional mapping publication, subsequent cache/sync and failure ordering inspected."}
- {"name": "Native PostgreSQL exact final fences", "result": "passed", "evidence": "[local validation fixture]", "details": "29 native commands including setup, fresh psql probes and session observation. Both users execute inherited table and sequence grants on existing/future objects. Positive A0/B1 then A2/B1 overlap, negative old passwords/mixed pair, preserved authenticated A0 session, RLS identity divergence. All three final fences exactly match tested bytes."}
- {"name": "Metadata, title, citations and code-fence identity", "result": "passed", "evidence": "[local validation fixture]", "details": "Exact immutable U+2019 title, existing tags, 1688 words, only README.md, 3 balanced code fences; all 11 citations HTTP200. Native original README retained; post-test prose changes recorded, fences unchanged."}
- {"name": "Worktree/whitespace scope", "result": "passed", "evidence": "[local validation fixture]", "details": "Tracked git diff --check clean. New-file --no-index --check produced no stdout/stderr (exit1 difference). Only new post directory untracked; catalog/Todo/Tags untouched."}
- {"name": "Independent root review and final artifacts", "result": "passed", "evidence": "[local validation fixture]"}

## Corrections

- Clarified that next attempt can retire prior password even if publication fails.
- Added exclusive role pair per rotation and selfhost private-IP setting.

## Limitations

- No live Infisical server/API, rotation scheduler, gateway, application pool, operator rollout, TLS deployment, or managed database integration tested. Pinned source review is distinct from runtime proof.
- Native database evidence is PostgreSQL14.17 in a private temporary cluster with loopback SCRAM authentication, synthetic credentials and sslmode=disable. SQL administration rules for PostgreSQL18 checked from docs, not executed. Article calls for supported-release rehearsal.
- Manual target password changes in fixtures demonstrate PostgreSQL semantics, not a replica or live execution of Infisical rotation. Native cluster was stopped and its private data removed.
- Initial harness attempt failed before initdb because assumed libpq library path was wrong. Original checker/failure retained; corrected native attempt02 passed. Expected rejection sentinel1 means nonzero; actual psql auth rejection exit was2.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `209e4299d5321bd54ea90d8d6797dabc74f6613cb3f7756ce9c8893b1f049679`
