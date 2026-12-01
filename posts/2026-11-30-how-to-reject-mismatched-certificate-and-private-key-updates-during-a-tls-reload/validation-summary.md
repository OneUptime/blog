# Validation review

Status: validated

Post type: technical tutorial

Technologies: Go, TLS, Kubernetes, Certificate Rotation

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://github.com/kubernetes/kubernetes/blob/v1.35.0/pkg/volume/util/atomic_writer.go
- https://kubernetes.io/docs/concepts/storage/projected-volumes/
- https://github.com/golang/go/blob/go1.26.0/src/crypto/tls/tls.go
- https://pkg.go.dev/crypto/tls#Config
- https://pkg.go.dev/crypto/x509#Certificate.Verify
- https://pkg.go.dev/sync/atomic#Pointer

## Review and checks

- Reviewed catalog broad rotation guide, Collector recovery and Fulcio listener guide; none implements transactional candidate rejection with an immutable atomic cache.
- Reviewed Go 1.26.0 X509KeyPair public-key comparison and official x509 verification docs; distinguished parsing/key correspondence from name/time/chain/EKU/revocation checks.
- Compiled exact article Cache code with Go 1.26.0 darwin/arm64.
- go test -race ./pair -v passed: mismatched B certificate/A key, malformed PEM, missing key, expired pair and wrong hostname all rejected while preserving the same active pointer; subsequent complete B installed.
- Ephemeral ECDSA keys generated for fixture; disk copies automatically removed by t.TempDir.
- Metadata, existing tags, single README artifact, fence balance and whitespace checked by integration helper.

## Limitations

- Local filesystem fixture on macOS only; no live kubelet or TLS endpoint tested for this article.
- Example intentionally checks leaf time and hostname, not chain/EKU/revocation; text specifies placement and semantics for additional verification.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `f75c3ccc76fdc6277a6d9d70c20a277af1247d8d474be0c6441301aec453b536`
