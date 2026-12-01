# Validation review

Status: validated

Post type: technical tutorial

Technologies: Docker, BuildKit, Build Cache, Air-Gapped

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://docs.docker.com/build/cache/backends/local/
- https://github.com/opencontainers/image-spec/blob/v1.1.1/image-layout.md

## Review and checks

- bash -n passed
- Selected manifest script valid fixture correct
- Selected manifest script invalid fixture correct
- Selected manifest script missing fixture correct
- Corrupted selected manifest rejected
- No Docker cache import/build executed; selected-blob validation intentionally does not claim graph validation.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `f3de4cc99bf03576d13dd74d7f18eddbbe717eb5c7cfc5ab9f106e6df955f0e7`
