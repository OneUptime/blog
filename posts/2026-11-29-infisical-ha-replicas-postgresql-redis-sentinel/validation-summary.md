# Validation review

Status: validated

Post type: technical tutorial

Technologies: Infisical, Kubernetes, PostgreSQL, Redis, High Availability

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://raw.githubusercontent.com/Infisical/infisical/v0.167.17/backend/src/lib/config/redis.ts
- https://raw.githubusercontent.com/Infisical/infisical/v0.167.17/backend/package-lock.json
- https://raw.githubusercontent.com/redis/ioredis/v5.11.1/lib/connectors/SentinelConnector/index.ts
- https://raw.githubusercontent.com/redis/ioredis/v5.11.1/lib/redis/RedisOptions.ts
- https://raw.githubusercontent.com/redis/ioredis/v5.11.1/lib/Redis.ts
- https://raw.githubusercontent.com/Infisical/infisical/v0.167.17/backend/src/lib/config/env.ts
- https://raw.githubusercontent.com/Infisical/infisical/v0.167.17/backend/src/lib/zod/index.ts
- https://raw.githubusercontent.com/Infisical/infisical/v0.167.17/backend/src/server/routes/index.ts
- https://raw.githubusercontent.com/Infisical/infisical/v0.167.17/docs/self-hosting/deployment-options/kubernetes-helm.mdx
- https://github.com/kubernetes/api/blob/v0.37.0/core/v1/types.go
- https://github.com/Infisical/infisical/blob/v0.167.17/docs/self-hosting/configuration/envars.mdx
- https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/
- https://kubernetes.io/docs/concepts/workloads/pods/disruptions/
- https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/
- https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/
- https://kubernetes.io/docs/tasks/inject-data-application/define-environment-variable-container/
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_rollout/kubectl_rollout_status/
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_get/
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_apply/

## Review and checks

- {"name": "Exact native Kubernetes manifest", "result": "passed", "evidence": "[local validation fixture]", "scope": "Five focused checks using API v0.37.0: strict decoding of four documents, selector and port alignment, existing ConfigMap/Secret references, explicit topology overrides, hard hostname placement, rollout/PDB quantities and probes. No API server or scheduler."}
- {"name": "Exact final fences and shell syntax", "result": "passed", "evidence": "[local validation fixture]", "scope": "Two final fences match stored fixture bytes. bash -n passes for the five kubectl commands. Command option forms reviewed against official kubectl reference, without executing a cluster request."}
- {"name": "Pinned Sentinel source and readiness semantics", "result": "passed", "evidence": "[local validation fixture]", "scope": "Pinned builder and exact ioredis 5.11.1 source establish topology precedence, separate credentials and the two-hop TLS limitation. zpStr and API comments establish empty override handling. Status route source qualifies readiness."}
- {"name": "Coverage, metadata, links and ownership", "result": "passed", "evidence": "[local validation fixture]", "scope": "Exact Todo title, known tags, six prior article hashes and catalog membership, two internal route targets, README-only post directory, unchanged tracked/staged state and baseline HEAD."}
- {"scope": "Entire draft and full writer evidence read, then exact final correction diff verified. Independently researched pinned Infisical builder/config/helper/status handler, locked ioredis5.11.1 constructor/default/TLS paths and official HA/Kubernetes docs. TLS and topology claims resolved against actual source, not flag names or stale docs.", "evidence": "[local validation fixture]", "supplement": "[local validation fixture]"}
- {"scope": "Full native Go checker, results/log and module inputs read; four exact YAML objects strictly decode and five cross-reference checks pass. No whole application/controller build or runtime-behavior replica.", "evidence": "[local validation fixture]"}
- {"scope": "33artifact hashes,11source hashes,2exactfinalfences,README-only directory, two internal route/catalog targets and before/after correction hashes verified.", "evidence": "[local validation fixture]"}
- {"scope": "Root checked all five exact kubectl option sets with cached1.37 --help and inspected relevant help output. No server calls.", "evidence": "[local validation fixture]"}
- {"scope": "All8externalcitationsHTTP200; noanchors.", "evidence": "[local validation fixture]"}
- {"scope": "Fresh6catalog/prior128gate and targeted HA scope review, exact-hash prior corpus/content reviews reused. This workflow is not substantively covered.", "evidence": "[local validation fixture]"}

## Corrections

- {"time": "2026-11-29T13:11:55.512985+00:00", "requested_by": "/root", "before_sha256": "fe966d7d33401806a268b9333f9b67f9c67b52d897adf383b64e3ff340a35069", "after_sha256": "21c8d7959e68eab09ac4f48991cb9ef6fb2b4302582d5bbd0fdc1f879a453396", "correction": "EndpointSlice default columns do not expose ready conditions. Added -o yaml and named endpoints[].conditions.ready.", "prior_check": "Initial shell syntax passed; corrected shell fence will be re-extracted and syntax checked. Native manifest fence remains unchanged."}

## Limitations

- Native API decoding and reference assertions are not full Kubernetes server validation, admission, defaulting, scheduling or reconciliation.
- No kubectl server command, live Kubernetes cluster, Infisical process, authenticated secret workflow, PostgreSQL failover, Redis Sentinel election, network failure or TLS handshake was executed.
- Existing namespace, Secret, PostgreSQL writer endpoint, Redis services, credentials and ingress are explicit prerequisites; their existence and permissions were not verified.
- The pinned TLS finding is source-derived. The plaintext example is unsuitable where encrypted Redis transport is required until a supported solution is validated.
- Resource sizes, probe allowance and replica count are examples to tune; no capacity, latency, zero-downtime upgrade, data durability or recovery-time guarantee is established.
- Historical blog commands were not rerun. Prior coverage reviews were reused only after exact hash and current catalog membership verification.
- Internal blog links have current catalog targets and the published route pattern; unpublished targets were not asserted to return live HTTP 200.
- Root CLI checks append --help, proving option recognition only; no API resource discovery or request was executed.
- Image tag availability reuses exact-hash item877 public metadata review. No image pull or container execution.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `b198d2c552f073ffd31169afcc74dee108a486698275723c3efd5668c1ab3f8b`
