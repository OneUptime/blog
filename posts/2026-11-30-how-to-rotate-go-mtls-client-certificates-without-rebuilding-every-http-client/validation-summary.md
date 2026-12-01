# Validation review

Status: validated

Post type: technical tutorial

Technologies: Go, mTLS, TLS, Certificate Rotation

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://pkg.go.dev/crypto/tls#Config
- https://pkg.go.dev/net/http#hdr-Clients_and_Transports
- https://github.com/golang/go/blob/go1.26.0/src/crypto/tls/common.go
- https://pkg.go.dev/net/http#Transport.CloseIdleConnections
- https://github.com/golang/go/blob/go1.26.0/src/net/http/transport.go

## Review and checks

- Reviewed existing catalog mTLS/rotation guides; no existing GetClientCertificate plus transport-reuse implementation.
- Reviewed official callback nonnil/empty return rules, static Certificates override, immutable certificate/config contracts, and version-pinned SupportsCertificate implementation.
- Reviewed net/http reuse guidance and CloseIdleConnections implementation/contract; active requests and HTTP/2 streams are not forcibly interrupted.
- Compiled exact article Identity, NewClient and Rotate helpers.
- Go 1.26.0 darwin/arm64 go test -race ./client -v passed with one client and transport: A initially, old pooled A after installing B, B after idle drain, mismatch rejected, an active B request successfully finished across rotation back to A and CloseIdleConnections; fresh request then saw A.
- Loopback mTLS server used RequireAndVerifyClientCert; server verification on client remained enabled; tickets disabled and client cache nil; generated in-memory fixture CA/keys and closed server/transports.
- Metadata, single README artifact, existing tags and whitespace checked by integration helper.

## Limitations

- Native test HTTP/1.1 only; no live Kubernetes, HTTP/2 draining, session resumption or real workload authorization tested.
- Example requires deployment-specific validity/client-EKU/issuer/identity checks at explicit marker.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `7e572ffca0562e35a0f2cd52d365b24f0836049f0b4145e4dbcb9c877a49e579`
