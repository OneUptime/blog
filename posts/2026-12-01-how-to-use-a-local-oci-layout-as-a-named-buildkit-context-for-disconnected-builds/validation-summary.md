# Validation review

Status: validated

Post type: technical tutorial

Technologies: Docker, BuildKit, Air-Gapped

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://docs.docker.com/reference/cli/docker/buildx/build/#source-oci-layout
- https://github.com/opencontainers/image-spec/blob/v1.1.1/image-layout.md
- https://docs.docker.com/build/exporters/oci-docker/
- https://github.com/podman-container-tools/skopeo/blob/main/docs/skopeo-copy.1.md

## Review and checks

- bash -n passed
- Descriptor selection cardinality 0 behaves correctly
- Descriptor selection cardinality 1 behaves correctly
- Descriptor selection cardinality 2 behaves correctly
- Absolute OCI URI construction verified
- No Docker build or Skopeo copy executed; source/static validation and jq fixtures only.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `ff2a1b20bf76e57ad1c297cf942ccfdc370a59c6d098d54ff2a275cfa907659b`
