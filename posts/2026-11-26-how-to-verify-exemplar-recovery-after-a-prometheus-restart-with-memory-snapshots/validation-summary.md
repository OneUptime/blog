# Validation review

Status: validated

Post type: technical tutorial

Technologies: Prometheus, Exemplars, Monitoring, Troubleshooting, Observability

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://prometheus.io/docs/prometheus/latest/feature_flags/
- https://prometheus.io/docs/prometheus/latest/configuration/configuration/#exemplars
- https://prometheus.io/docs/prometheus/latest/querying/api/#querying-exemplars
- https://prometheus.io/docs/prometheus/latest/management_api/
- https://prometheus.io/docs/prometheus/latest/command-line/prometheus/
- https://prometheus.io/docs/prometheus/latest/command-line/promtool/
- https://github.com/prometheus/prometheus/issues/9228
- https://api.github.com/repos/prometheus/prometheus/pulls/9255
- https://github.com/prometheus/prometheus/releases/tag/v3.16.0
- https://raw.githubusercontent.com/prometheus/prometheus/v3.16.0/tsdb/head_wal.go
- https://raw.githubusercontent.com/prometheus/prometheus/v3.16.0/tsdb/head.go

## Review and checks

- Read the complete drafted README, scope entry, writer report, reviewer instructions, and validation script steps 1-3.
- Independently checked current official feature, configuration, management, HTTP API, and command-line documentation.
- Independently downloaded and inspected the v3.16.0 snapshot writer/reader and startup source: exemplar serialization, missing-series skip, disabled-storage skip, snapshot filenames, completion/load logs, error counter, and WAL fallback.
- Confirmed issue 9228 is closed by PR 9255 and used the official GitHub pull API to verify that PR 9255 merged on 2021-08-30 after the HTML endpoint timed out.
- Verified Prometheus 3.16.0 release existence and consistency with the retained buildinfo response.
- Independently executed bash -n on each of the five article Bash blocks and their concatenation.
- Independently executed the article baseline jq assertion and exact normalization/comparison block against copies of the retained before/after API captures: nonempty baseline and empty diff.
- Inspected the retained runtime fixture, checksum record, buildinfo, API responses, completed snapshot log, chunk snapshot loaded restart log, and zero replay-error metric; evidence is internally consistent.
- Verified the article YAML is byte-identical to the writer article YAML previously checked with promtool; reviewed the schema against official configuration documentation.
- Verified title and path match scope, all five tags exist in Tags.md, and the post folder contains only README.md.

## Corrections

- Listed Bash, matching prometheus/promtool binaries, and ripgrep as prerequisites because the instructions invoke them.
- Required the exact chunk snapshot loaded message and zero snapshot replay errors; explained that Chunk snapshot loading time can occur when no snapshot exists and therefore is not sufficient proof.
- Adjusted the versioned startup source anchor to the snapshot loading branch at head.go line 795.

## Limitations

- Did not independently rerun Prometheus or promtool because the downloaded binary was no longer retained. Runtime conclusions rely on inspection of the writer's preserved passing fixture and artifacts; shell syntax and jq comparison were independently executed.
- Retained runtime evidence covers a recent counter exemplar on Prometheus 3.16.0 macOS arm64 during graceful shutdown/restart; crashes, Kubernetes termination, upgrades/downgrades, corruption, and buffer eviction were not exercised.
- No npm validation commands, artifact generation, commits, catalog/Todo/tag edits, or automation-memory changes were performed.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `21f9e23651368d71543cbd153b146da41409f3d1fac9463381c8d495845479ee`
