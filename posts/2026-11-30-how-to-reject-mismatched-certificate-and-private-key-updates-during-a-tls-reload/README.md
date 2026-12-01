# How to Reject Mismatched Certificate and Private-Key Updates During a TLS Reload

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Go, TLS, Kubernetes, Certificate Rotation

Description: Validate a complete certificate generation before publishing it to a Go TLS cache, reject mismatched keys, and preserve the last usable pair when reloads fail.

A reload can fail even when the certificate issuer produced a correct pair. If an application reads the new certificate and the previous private key, it has assembled a combination that never existed at the issuer. Installing each field separately makes the race worse: concurrent handshakes can observe a partially updated object.

Treat a reload as a transaction. Read one candidate generation, validate it privately, and publish one immutable object. Any failure before publication leaves the currently installed pair untouched.

## Make the input pair coherent

For ordinary files, have the writer place both PEM files in a new immutable directory and atomically update a pointer to that directory. Copying `tls.crt` and `tls.key` one after another does not provide this contract. A debounce delay can reduce failures but cannot prove the writes completed together.

Kubernetes Secret projection already uses generation directories behind `..data`. Resolve that link once, then open both files inside the resolved directory. Reading each visible path separately may follow different generations if the link switches between opens. The [Kubernetes v1.35.0 atomic writer](https://github.com/kubernetes/kubernetes/blob/v1.35.0/pkg/volume/util/atomic_writer.go) also removes the superseded generation; a reader racing that cleanup can fail and must retry.

Keep both keys in the same Secret update. Combining unrelated Secrets in a [projected volume](https://kubernetes.io/docs/concepts/storage/projected-volumes/) does not create a transaction across separate API updates. The application still needs to reject an inconsistent published pair.

## Parse before replacing the active object

Go's `tls.LoadX509KeyPair` reads PEM files and delegates to `X509KeyPair`. The [Go 1.26.0 implementation](https://github.com/golang/go/blob/go1.26.0/src/crypto/tls/tls.go) parses the leaf and private key and compares their public keys. A different key produces an error; file existence alone is not sufficient validation.

Here is a cache for one server identity. The example additionally checks the leaf's time window and hostname. It deliberately does not implement chain, issuer, revocation, or extended-key-usage policy; add those checks before the final store when your deployment requires them.

```go
package pair

import (
    "crypto/tls"
    "crypto/x509"
    "fmt"
    "path/filepath"
    "sync"
    "sync/atomic"
    "time"
)

type Cache struct {
    reloadMu sync.Mutex
    current  atomic.Pointer[tls.Certificate]
}

func (c *Cache) Reload(dir, hostname string, now time.Time) error {
    c.reloadMu.Lock()
    defer c.reloadMu.Unlock()

    // Kubernetes projected-volume layout: choose one generation once.
    generation, err := filepath.EvalSymlinks(filepath.Join(dir, "..data"))
    if err != nil {
        return fmt.Errorf("resolve generation: %w", err)
    }
    candidate, err := tls.LoadX509KeyPair(
        filepath.Join(generation, "tls.crt"),
        filepath.Join(generation, "tls.key"),
    )
    if err != nil {
        return fmt.Errorf("load candidate pair: %w", err)
    }
    leaf, err := x509.ParseCertificate(candidate.Certificate[0])
    if err != nil {
        return err
    }
    if now.Before(leaf.NotBefore) || !now.Before(leaf.NotAfter) {
        return fmt.Errorf("candidate is outside its validity window")
    }
    if err := leaf.VerifyHostname(hostname); err != nil {
        return fmt.Errorf("candidate identity: %w", err)
    }
    candidate.Leaf = leaf
    // Insert any required chain/EKU/issuer checks BEFORE this publication.
    c.current.Store(&candidate)
    return nil
}

func (c *Cache) Current() *tls.Certificate {
    return c.current.Load() // Caller must treat the entire object as immutable.
}
```

The reload mutex covers reading as well as publication. If multiple event sources trigger reloads, this prevents a slower earlier attempt from overwriting a newer installation. Handshake readers only load the pointer and never wait for filesystem I/O. Use the [atomic pointer API](https://pkg.go.dev/sync/atomic#Pointer) without copying the cache after use.

Keep the cache private to the service. `Current` exposes a pointer for the TLS callback, not permission for callers to edit it. The certificate slices, parsed leaf, and private key all belong to that immutable published generation. Go's [TLS configuration documentation](https://pkg.go.dev/crypto/tls#Config) requires returned certificates to remain unmodified.

## Decide what acceptance means

Matching keys establish that the private key corresponds to the leaf's public key. They do not establish that clients trust the issuer, that the chain is complete, or that the certificate is authorized for your workload.

For a service with a prescribed CA, build explicit root and intermediate pools and run `leaf.Verify` before publishing. Supply the expected DNS name, current time, and `ExtKeyUsageServerAuth`. Use the certificates after the leaf as candidate intermediates; do not silently promote them to trusted roots. For client identities, use a client-specific identity policy and `ExtKeyUsageClientAuth` instead of copying this server hostname policy. The [x509 verifier documentation](https://pkg.go.dev/crypto/x509#Certificate.Verify) explains chain verification and notes that it does not perform revocation checking.

A certificate may legitimately rotate while retaining the same key, so key comparison cannot detect every mixed generation. Reading one generation remains necessary. Likewise, a coherent but wrongly issued pair can pass key matching; acceptance policy is a separate decision.

## Exercise rejection and recovery

Use temporary certificates and private keys in a local test. First install pair A, retain its pointer, then attempt each candidate below. Every rejected attempt should preserve that exact active pointer.

| Candidate | Expected result |
|---|---|
| Certificate B with key A | Reject key mismatch |
| Malformed certificate PEM | Reject parsing |
| Missing private-key file | Reject incomplete read |
| Matching but expired pair | Reject validity window |
| Matching pair for another hostname | Reject identity |
| Complete valid pair B | Publish B |

These cases passed with Go 1.26.0 on macOS under `go test -race`. The fixture used temporary local generation directories and generated keys, which were removed afterward. This verifies the illustrated loader and cache behavior, not kubelet propagation or a live TLS endpoint.

On startup, require a successful load before accepting traffic. During operation, record the rejection reason and retry on the next event or bounded timer; do not mark a failed generation as installed. Log certificate serials or public fingerprints rather than PEM material. Track the installed certificate's expiry alongside reload failures, because the previous pair remains usable only while its own validity and trust permit it.

After a successful installation, verify a new full handshake through the real client path. Existing connections and resumed sessions do not necessarily exercise the replacement certificate. This keeps “candidate accepted” and “clients can authenticate the new identity” as two observable steps in the rollout.
