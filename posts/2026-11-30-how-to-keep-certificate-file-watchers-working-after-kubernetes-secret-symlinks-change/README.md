# How to Keep Certificate File Watchers Working After Kubernetes Secret Symlinks Change

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Go, TLS, Certificate Rotation

Description: Keep TLS reloads working across repeated Kubernetes Secret updates by watching the mounted directory, reconciling changes, and reading a coherent certificate generation.

A certificate reload works once, then stops. The Secret has a new resource version, the mounted certificate looks correct, and restarting the application fixes the connection. Check what the file watcher actually watches: a stable pathname does not mean the underlying file stays the same.

For a Linux Kubernetes Secret volume, design the watcher around the mounted directory and make reload an idempotent reconciliation operation. A notification should mean “check the currently published material,” not “this event contains a complete new certificate.”

## Understand the two layers of links

A simplified mounted volume looks like this:

```text
/etc/service-tls/
  ..generation-A/tls.crt
  ..generation-A/tls.key
  ..data -> ..generation-A
  tls.crt -> ..data/tls.crt
  tls.key -> ..data/tls.key
```

Kubernetes prepares a new hidden directory, writes its contents, and switches `..data` to that directory. The visible links can remain unchanged. The Linux publication uses an atomic rename, followed by removal of the old generation. This is implementation detail verified against the [Kubernetes v1.35.0 atomic writer](https://github.com/kubernetes/kubernetes/blob/v1.35.0/pkg/volume/util/atomic_writer.go), not a promise about every CSI driver or filesystem.

A watcher attached to the resolved `tls.crt` file can stay associated with the old object and disappear when that object is removed. Reopening the pathname would find the new certificate, but the application may never receive its expected next write event. The [fsnotify guidance](https://github.com/fsnotify/fsnotify/tree/v1.9.0#watching-a-file-doesnt-work-well) recommends watching the parent directory for files replaced atomically.

Also check the mount. Mount the Secret directory, not an individual key with `subPath`. Kubernetes documents both eventual propagation of Secret updates and the absence of automatic updates for [Secret subPath mounts](https://kubernetes.io/docs/concepts/configuration/secret/#using-secrets-as-files-from-a-pod).

## Reconcile on directory events and a timer

This Go helper uses fsnotify v1.9.0. Put it in a package and supply a `reload` function that validates a candidate and publishes it only after success. Install the dependency with `go get github.com/fsnotify/fsnotify@v1.9.0`.

```go
package watch

import (
    "context"
    "fmt"
    "log"
    "time"

    "github.com/fsnotify/fsnotify"
)

func WatchDirectory(ctx context.Context, dir string, reload func() error) error {
    w, err := fsnotify.NewWatcher()
    if err != nil {
        return err
    }
    defer w.Close()
    if err := w.Add(dir); err != nil {
        return err
    }
    // Register first so changes during initial loading also produce hints.
    if err := reload(); err != nil {
        return fmt.Errorf("initial certificate load: %w", err)
    }
    tick := time.NewTicker(30 * time.Second)
    defer tick.Stop()
    events, failures := w.Events, w.Errors
    reconcile := func() {
        if err := reload(); err != nil {
            log.Printf("certificate reload rejected: %v", err)
        }
    }
    for {
        select {
        case <-ctx.Done():
            return ctx.Err()
        case _, ok := <-events:
            if !ok {
                events = nil // Keep periodic reconciliation running.
                log.Print("certificate watch events closed")
                continue
            }
            reconcile() // Include hidden ..data changes, not just tls.crt.
        case err, ok := <-failures:
            if !ok {
                failures = nil
                continue
            }
            log.Printf("certificate watch error: %v", err)
            reconcile()
        case <-tick.C:
            reconcile()
        }
    }
}
```

Watch the small directory dedicated to certificate material. Processing all its events avoids accidentally filtering out `..data` or temporary-link changes. Duplicate notifications are harmless when `reload` compares the installed generation or certificate fingerprint and returns quickly for unchanged material. Serialize reconciliation as this loop does; spawning a goroutine for every event can let an older load finish after a newer one.

The initial load must succeed before the service becomes ready. This helper returns an error if no usable certificate can be installed initially. Later failures leave the previously installed certificate available. Its callback runs synchronously, so keep it bounded and local; do not place remote certificate issuance in this event loop.

The timer provides recovery if a hint is missed. The example also continues polling if event channels close. In a larger service, report watcher degradation and recreate the watcher under supervision. If the mounted directory itself is replaced, reattach the watch. The periodic path check remains useful while that recovery happens. The [fsnotify API documentation](https://pkg.go.dev/github.com/fsnotify/fsnotify@v1.9.0) describes the event and error channels; consume both rather than silently dropping overflow or backend errors.

## Read one generation before installing anything

A directory watch solves notification delivery, not pair consistency. Opening `/etc/service-tls/tls.crt` and then `/etc/service-tls/tls.key` can cross a `..data` switch between the two reads.

For the illustrated Kubernetes layout, resolve `..data` once and read both filenames under that resolved generation directory. Never modify those files. If Kubernetes removes the old directory while loading, reject the incomplete attempt and retry against the current generation. Keep the last successful in-memory pair until the replacement passes validation. Do not record a failed generation as successfully installed, or the next reconciliation may incorrectly skip it.

Parse the certificate and key together, apply your required validity, identity, and chain policy, then publish an immutable pair through a synchronized cache. A file event itself is no reason to clear that cache. Continue monitoring the expiry of the installed certificate: retaining an old pair buys recovery time, but cannot extend its validity.

## Test repeated replacement, not a single write

A useful local regression test creates the links above, starts the watcher, and performs three successive generation-directory swaps. Delete the superseded directory after each rename. Assert that reconciliation observes every final generation and that cancellation closes the watcher. That catches a watcher that survives one update but loses later replacements.

For this article, that test passed with Go 1.26.0 and fsnotify v1.9.0 under the race detector on macOS. It exercised local symlinks and directory notifications; it did not exercise kubelet or Linux inotify. Repeat the scenario in a staging Pod to verify your actual volume backend and permissions.

Finally, check the certificate presented on a new full TLS handshake. An existing HTTP connection can keep working without another handshake, and session resumption needs separate consideration. Compare the installed certificate serial with the observed serial, then verify the next renewal too. The operational success condition is sustained rotation across generations, not one log line saying a filesystem event arrived.
