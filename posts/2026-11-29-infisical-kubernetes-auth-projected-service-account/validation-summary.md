# Validation review

Status: validated

Post type: technical tutorial

Technologies: Infisical, Kubernetes, Security, DevOps

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://raw.githubusercontent.com/Infisical/infisical/v0.167.17/backend/src/services/identity-kubernetes-auth/identity-kubernetes-auth-service.ts
- https://raw.githubusercontent.com/Infisical/infisical/v0.167.17/backend/src/services/identity-kubernetes-auth/identity-kubernetes-auth-fns.ts
- https://raw.githubusercontent.com/Infisical/infisical/v0.167.17/backend/src/services/identity-kubernetes-auth/identity-kubernetes-auth-types.ts
- https://raw.githubusercontent.com/Infisical/infisical/v0.167.17/backend/src/services/identity-kubernetes-auth/identity-kubernetes-auth-validators.ts
- https://raw.githubusercontent.com/Infisical/infisical/v0.167.17/docs/snippets/documentation/platform/identities/kubernetes-auth-short-lived-tokens.mdx
- https://raw.githubusercontent.com/Infisical/infisical/v0.167.17/backend/src/lib/validator/safe-request.ts
- https://raw.githubusercontent.com/Infisical/infisical/v0.167.17/backend/src/lib/validator/index.ts
- https://raw.githubusercontent.com/Infisical/infisical/v0.167.17/backend/src/lib/validator/validate-url.ts
- https://raw.githubusercontent.com/Infisical/cli/v0.45.15/packages/cmd/login.go
- https://raw.githubusercontent.com/Infisical/cli/v0.45.15/packages/cmd/root.go
- https://raw.githubusercontent.com/Infisical/cli/v0.45.15/packages/cmd/run.go
- https://raw.githubusercontent.com/Infisical/cli/v0.45.15/packages/util/auth.go
- https://raw.githubusercontent.com/Infisical/cli/v0.45.15/packages/util/config.go
- https://raw.githubusercontent.com/Infisical/cli/v0.45.15/packages/util/helper.go
- https://raw.githubusercontent.com/Infisical/cli/v0.45.15/packages/util/constants.go
- https://raw.githubusercontent.com/Infisical/cli/v0.45.15/packages/util/common.go
- https://raw.githubusercontent.com/Infisical/infisical/v0.167.17/backend/src/lib/config/env.ts
- https://raw.githubusercontent.com/Infisical/infisical/v0.167.17/docs/self-hosting/configuration/envars.mdx
- https://infisical.com/docs/documentation/platform/identities/kubernetes-auth
- https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/
- https://kubernetes.io/docs/reference/kubernetes-api/definitions/token-review-v1-authentication/
- https://kubernetes.io/docs/reference/access-authn-authz/rbac/
- https://github.com/Infisical/cli/releases/tag/v0.45.15

## Review and checks

- {"name": "Strict typed Kubernetes manifests", "result": "passed", "detail": "Five exact API documents decoded without unknown or duplicate fields; Cluster-scoped TokenReview-only role and ServiceAccount binding; Pod identity, projected token, omitted audience, lifetime request and directory mount; Nonsecret CLI configuration and exact shell extracted", "evidence": "[local validation fixture]"}
- {"name": "Exact shell and Markdown fences", "result": "passed", "detail": "Published YAML and shell fences match extracted files; /bin/sh -n and bash -n passed."}
- {"name": "success", "result": "passed", "detail": "Native CLI reads current file JWT, posts identityId/jwt to Kubernetes login route, uses returned bearer for exact folder query, and child verifies marker without printing values."}
- {"name": "new_token_file", "result": "passed", "detail": "Native CLI reads current file JWT, posts identityId/jwt to Kubernetes login route, uses returned bearer for exact folder query, and child verifies marker without printing values."}
- {"name": "missing_token_file", "result": "passed", "detail": "Absent file fails native login before API requests and before child execution."}
- {"name": "reject_login", "result": "passed", "detail": "Fixture401 fails the exact shell assignment before secret read or child execution."}
- {"name": "missing_marker", "result": "passed", "detail": "Empty API secret list defeats a nonempty inherited marker because the exact script clears it."}
- {"name": "kubectl option sets", "result": "passed", "detail": "Four exact published option sets accepted with --help only; no API request.", "evidence": "[local validation fixture]"}
- {"name": "Source-reviewed authentication boundaries", "result": "passed", "detail": "Pinned server fallback/TLS/allowlists/private policy and CLI file/flags; current API audience and RBAC semantics. No live service enforcement."}
- {"name": "Metadata, scope, exact fences and ownership", "result": "passed", "evidence": "[local validation fixture]"}
- {"name": "Cleanup and isolation", "result": "passed", "detail": "Native listener closed and private runtime removed; no config-dir access, external credentials, live cluster or non-loopback outbound fixture access."}
- {"name": "Independent review", "result": "passed", "evidence": "[local validation fixture]"}
- {"scope": "Entire initialarticle and exact solefinalprosechange reviewed; fullwriter narrative read. Central rawAPI self-review, minimalRBAC, tokenaudience, projectrole, TLS and outboundpolicy corroborated by currentofficialdocs and focused pinnedsource.", "evidence": ["[local validation fixture]", "[local validation fixture]"]}
- {"scope": "Full nativechecker/Go typeddecoder, manifestresults and allfive CLIcases reviewed; fourexactMarkdownfences and originaldiff verified; listener/runtime cleanup independentlyconfirmed.", "evidence": "[local validation fixture]"}
- {"scope": "All50artifact and18source hashes verified, finalREADME-only folder and exactmetadata/scope checked.", "evidence": "[local validation fixture]"}
- {"scope": "Allseven citationsHTTP200, nofragments/internalroutes.", "evidence": "[local validation fixture]"}
- {"scope": "Currenteleven-catalog/prior128 gate and substantiveUbuntu/Portainer content insufficient for fullKubernetesidentityworkflow.", "evidence": "[local validation fixture]"}

## Corrections

- Clarified unauthenticated /version connectivity probe accepts HTTP statuses below500 and does not establish reviewer permission. Exact original draft reconstructed and hash verified; codefences unchanged.

## Limitations

- Typed decoding and cross-reference checks only; no API server admission, RBAC authorization, JWT issuance or TokenReview
- Placeholder image was not built or pulled; no live cluster or Infisical server
- Official native CLI0.45.15 against private recording API responses; no server authentication, JWT validation, TokenReview or authorization enforcement tested.
- Replaced-token-file case proves a fresh CLI login rereads the file, not Kubernetes file rotation or automatic access-token renewal.
- HOME unchanged; sandbox denies ~/.infisical reads/writes and all non-loopback outbound networking.
- No live cluster, image startup, TLS endpoint or real credentials.
- kubectl commands were checked with help only, not executed against any API server.
- No container image was built or pulled; article explicitly requires replacing the prepared-image placeholder.
- No auto-renewal of Infisical access tokens or bound-token revocation behavior was tested.
- Minimal customRole is inferred from pinned rawAPI implementation and Kubernetes RBAC/API contract, not testedagainstlivecluster.
- Pinnedsourceconfig/safeRequest analysis is not a productionnetwork test.
- Earlier883 sameCLI native403 secretread/failure evidence reused;885 cases newlytest Kuberneteslogin/filehandoff, not server authorization.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `0c16c73b6511196a19389d33c0502b37cfc18680811ab590bf49b8dcf1af56e4`
