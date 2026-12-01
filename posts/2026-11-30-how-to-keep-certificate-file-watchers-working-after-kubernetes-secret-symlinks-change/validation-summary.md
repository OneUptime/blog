# Validation review

Status: validated

Post type: technical tutorial

Technologies: Kubernetes, Go, TLS, Certificate Rotation

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://kubernetes.io/docs/concepts/configuration/secret/#using-secrets-as-files-from-a-pod
- https://github.com/kubernetes/kubernetes/blob/v1.35.0/pkg/volume/util/atomic_writer.go
- https://github.com/fsnotify/fsnotify/tree/v1.9.0#watching-a-file-doesnt-work-well
- https://pkg.go.dev/github.com/fsnotify/fsnotify@v1.9.0

## Review and checks

- Read current Blogs.json and nearest rotation/Collector/Fulcio articles for substantive overlap; no complete directory watcher implementation present.
- Reviewed official Kubernetes projection/subPath behavior and v1.35.0 atomic-writer rename/generation removal implementation.
- Compiled exact article Go helper with fsnotify v1.9.0 and Go 1.26.0 darwin/arm64.
- go test -race ./watch -v passed: three successive symlink generation swaps, old-directory removal, current generation observed before next swap, context cancellation. Local fixture cleaned by t.TempDir.
- Reviewed title, author, existing tags, single README artifact, fence balance and git diff whitespace.

## Limitations

- Native test ran on macOS/kqueue, not Linux/inotify or a Kubernetes cluster. No live Secret volume or TLS handshake tested in this watcher-specific fixture.
- Backend notification ordering is deliberately unspecified; timer fallback and transactional candidate reload remain required.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `2649f8d6bb32450db134320c792507ed790786d8717504df3d61914352352686`
