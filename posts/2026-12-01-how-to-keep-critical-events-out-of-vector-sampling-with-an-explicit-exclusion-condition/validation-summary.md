# Validation review

Status: validated

Post type: technical tutorial

Technologies: Vector, Logging, Observability

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://vector.dev/docs/reference/configuration/transforms/sample/#exclude
- https://vector.dev/docs/reference/configuration/transforms/remap/
- https://vector.dev/docs/reference/vrl/functions/
- https://github.com/vectordotdev/vector/blob/v0.63.0/src/transforms/sample/transform.rs

## Review and checks

- Exact published YAML, generator and assertion executed Vector0.63.0: all6 exempt categories retained,10of100normal records.
- Verified exempt events receive no new vector_sample_ratio and ordinary retained events annotate string0.1. YAML/bashes parsed. No live pipeline.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `5e3376a0a284af8297b2eace10b64f66d04f4c1fc2ede3b08289a561db2aa869`
