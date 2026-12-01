# Validation review

Status: validated

Post type: technical tutorial

Technologies: Go, HTTPS, TLS, Certificate Rotation

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://pkg.go.dev/crypto/tls#Config
- https://github.com/golang/go/blob/go1.26.0/src/crypto/tls/common.go
- https://pkg.go.dev/net/http#Server.ListenAndServeTLS
- https://github.com/golang/go/blob/go1.26.0/src/net/http/server.go
- https://pkg.go.dev/crypto/x509#Certificate.Verify

## Review and checks

- Reviewed Blogs.json and existing general rotation/Collector/Fulcio guides; no Go GetCertificate cache implementation already covers this workflow.
- Reviewed official tls.Config immutable-lifetime contract, SNI/empty-Certificates callback condition, SupportsCertificate semantics and HTTP ServeTLS callback path in Go 1.26.0 source.
- Compiled exact article cache and NewServer code.
- Go 1.26.0 darwin/arm64 go test -race ./server -v passed on ephemeral loopback HTTPS: certificate A initially, pooled connection retains A after replacement, new full handshake sees B, mismatch leaves B, no-SNI handshake gets B, concurrent full handshakes during serialized replacements succeed.
- TLS verification remained enabled with an in-memory temporary CA; server session tickets disabled and client session cache nil to verify full handshakes.
- Server closed and all transports closed idle connections; fixture private keys remained only in process memory.
- Integration checks exact title, existing tags, metadata, single README and whitespace.

## Limitations

- No live Kubernetes or production rollout; test used HTTP/1.1 loopback and did not exercise HTTP/2 draining or session resumption.
- Sample cache performs pair parsing and compatibility checking only; text explicitly requires deployment-specific time/name/chain/EKU policy before publication.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `cec96d44b1702e34139ec28d948515782836dc7b171fe52cbc293c32855937e4`
