# Validation review

Status: validated

Post type: technical tutorial

Technologies: PostgreSQL, PgBadger, Troubleshooting, Logging

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://raw.githubusercontent.com/darold/pgbadger/v13.3/README
- https://raw.githubusercontent.com/darold/pgbadger/0514893e97296695c77755fa36c59288c3afef3e/pgbadger
- https://www.postgresql.org/docs/19/runtime-config-logging.html#GUC-LOG-LINE-PREFIX

## Review and checks

- {"name": "Final article code executed verbatim", "result": "passed", "evidence": "[local validation fixture]", "detail": "Extracted all four code fences unchanged into article-run, executed the Python generator/checker and Bash report loop using pinned native Perl pgBadger. Six cases each generated HTML and JSON; all sample/count/marker/suffix assertions passed."}
- {"name": "Exact SQL retained in report outputs", "result": "passed", "evidence": "[local validation fixture]", "detail": "All six JSON per-group samples exactly match expected retained text; cross-checked top_slowest. All count1 query and12ms. HTML original-sample element query-d-1-1 matches JSON after whitespace normalization. No browser-rendering claim."}
- {"name": "Real ordinary stderr multiline log", "result": "passed", "evidence": "[local validation fixture]", "detail": "Isolated local PostgreSQL14.17 Unix-socket-only cluster logged an actual three-line SELECT. Default parsing retained MULTILINE_END; -M and -M -m0 lost it while each count remained1. Cluster stopped and temporary directory removed."}
- {"name": "Versioned source and official documentation", "result": "passed", "detail": "Browsed official tagged README, commit-pinned source and PostgreSQL current logging docs; inspected local separate continuation and maxlen paths. Statements and version boundaries match focused tests."}
- {"name": "Post structure, metadata, catalog and staged-path guard", "result": "passed", "evidence": "[local validation fixture]", "detail": "Exact original title, author, existing tags, README-only directory, four balanced code fences, no current title/slug duplicate; internal linked posts exist in catalog; no tracked/staged changes, only owned untracked README in scoped status. Todo/Blogs unchanged."}
- {"name": "Full draft and writer evidence", "result": "passed", "details": "Read complete README, reviewer instructions, item848, every attempt1-7, all exploration/native/final/artifact scripts including preserved failed runner, exact native SQL/server log and artifact manifest."}
- {"name": "Exact final fence bytes", "result": "passed", "details": "Both Python fences byte-match their saved executed files. Combined Bash fences exactly match executed wrapper body; wrapper adds only pinned Perl invocation and evidence-local PID path. Final README and source hashes verified."}
- {"name": "Artifact manifest integrity", "result": "passed", "files_verified": 42, "details": "Independently recomputed every manifest entry SHA256; all source inputs, outputs, runner files and failed/successful records remain unchanged."}
- {"name": "Independent retained-sample readback", "result": "passed", "observed": [{"name": "multiline-full", "queries": 1, "duration_ms": 12, "end_marker": true, "clipped": false, "sample_length": 115, "html_matches_json": true}, {"name": "multiline-disabled", "queries": 1, "duration_ms": 12, "end_marker": false, "clipped": false, "sample_length": 38, "html_matches_json": true}, {"name": "multiline-disabled-unlimited", "queries": 1, "duration_ms": 12, "end_marker": false, "clipped": false, "sample_length": 38, "html_matches_json": true}, {"name": "length-clipped", "queries": 1, "duration_ms": 12, "end_marker": false, "clipped": true, "sample_length": 134, "html_matches_json": true}, {"name": "length-raised", "queries": 1, "duration_ms": 12, "end_marker": true, "clipped": false, "sample_length": 369, "html_matches_json": true}, {"name": "length-unlimited", "queries": 1, "duration_ms": 12, "end_marker": true, "clipped": false, "sample_length": 369, "html_matches_json": true}], "details": "Read actual6 JSON and6 HTML outputs, exact expected complete/first-line/clipped strings, counts, durations, top_slowest agreement, and original-sample HTML element text. No runtime rerun performed."}
- {"name": "Native evidence and cleanup", "result": "passed", "details": "Inspected14.17 startup, actual logged multiline SQL, successful psql output and successful stop record; read all3 actual native JSON outputs. Shutdown log present, named runtime absent, and no [local validation fixture] directory remains."}
- {"name": "Failure preservation and correction", "result": "passed", "details": "Attempt01 query_info=null does not masquerade as retained SQL proof; corrected attempt02 and final schema checks supply it. Attempt03 FileNotFoundError has no subprocess records or started server; attempt04 explicit executable paths succeeded. Original attempt files and all writer history remain intact."}
- {"name": "Focused coverage and artifact boundary", "result": "passed", "details": "Final draft substantively fulfills coverage-review848 missing workflow; post directory contains only README. No change to old posts, catalog, Todo, tags, memory or other articles; no commit, npm validation or new infrastructure."}
- All exact Python/Bash fences freshly executed: six cases each generated HTML and JSON; counts1 and12ms preserved while end marker and clipping suffix differ as documented.
- Fresh artifact parser verified exact per-group sample bytes, top-slowest text, HTML original-query elements and JSON equality after whitespace normalization.
- Read prior real PostgreSQL14.17 fixture command/output and saved native samples: multiline marker retained by default, absent with-M and-M-m0. Original server shutdown verified; no new server started.
- No browser rendering, PostgreSQL19 runtime, arbitrary log paths or Unicode length semantics tested.

## Limitations

- HTML artifact/sample text inspected statically; browser rendering and interactive controls were not tested.
- Examples and source claims are scoped to ordinary duration/statement stderr handling in pgBadger13.3; no blanket -M behavior claim for prepared/bind/parameter/error-detail/lock/temp/JSON/syslog paths.
- Local real-server test used PostgreSQL14.17 as a fixture, not a deployment recommendation; PostgreSQL19 runtime and production logging/collection were not tested.
- ASCII fixtures do not establish Unicode length semantics or arbitrary multiline boundary behavior.
- Fixture-specific JSON checker expects one sample and documented13.3 key spelling; adaptation is required for many-sample production reports.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `6b31e0d50ee81b95e9911f75cade509dc472a76e2242b19b0ad12e89c3079c40`
