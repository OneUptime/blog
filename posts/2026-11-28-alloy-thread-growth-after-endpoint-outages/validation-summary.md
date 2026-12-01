# Validation review

Status: validated

Post type: technical tutorial

Technologies: Grafana Alloy, Prometheus, Loki, Troubleshooting

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://github.com/grafana/alloy/issues/7019
- https://www.kernel.org/doc/html/latest/filesystems/proc.html
- https://raw.githubusercontent.com/grafana/alloy/v1.22.0/go.mod
- https://raw.githubusercontent.com/prometheus/client_golang/v1.25.0/prometheus/num_threads.go
- https://raw.githubusercontent.com/prometheus/client_golang/v1.25.0/prometheus/go_collector.go
- https://pkg.go.dev/runtime/pprof
- https://pkg.go.dev/net/http/pprof
- https://grafana.com/docs/alloy/latest/reference/http/
- https://grafana.com/docs/alloy/latest/reference/cli/run/
- https://grafana.com/docs/alloy/latest/reference/components/prometheus/prometheus.remote_write/
- https://raw.githubusercontent.com/grafana/prometheus/6ac45be9754c/storage/remote/queue_manager.go
- https://grafana.com/docs/alloy/latest/reference/components/loki/loki.write/

## Review and checks

- All README Bash blocks passed bash-n. Linux ps/proc/systemctl commands source checked only; no Linux runtime available.
- Initial native outage fixture failed after15s because it asserted nonexistent prometheus_remote_storage_samples_retries_total from docs. No commit followed. Failure-1 preserves exact test, log, baseline and failure explanation. Updated article/fixture after checking exported samples_retried_total and pinned source.
- Second attempt failed preflight bind with EADDRINUSE before starting collector/listener. lsof showed no active listener. Failure-2 retained. Changed to fresh explicit ports12363/12364/12365; no external service stopped or modified.
- Final native Alloy1.22 runtime fixture passed: synthetic scrape and log input, loopback HTTP503 both destinations, asserted both retry counters increase, then204 recovery accepted metrics and two log entries with zero Loki dropped entries. Every listed diagnostic metric present. Exact portable README curl script ran against fixture and produced metrics plus goroutine debug2 and threadcreate debug1 text profiles. Final results retained fixtures-40/results.json, snapshots and requests.
- All test-owned subprocesses and HTTP listeners stopped in finally and closed ports asserted. Absolute per-fixture storage and cwd outside repo. Short macOS HTTP503 fixture does not reproduce long network blackhole, Linux OS-thread growth, or establish production leak/fix. Stub acknowledged bytes without storing/querying them; article tells reader to verify real destination data.
- Read complete README,original Todo scope,catalog metadata and author evidence. Catalog/front-matter/README-only checks passed.
- Independently checked pinned client_golang ThreadCreateProfile/NumGoroutine and queue_manager samples_retried_total source. Inspected complete HTTP503/recovery fixture,diagnostic capture assertions and results,including retained first failed metric-name check/preflight failure. Reused corrected passing run,not earlier failures. No Linux thread-growth/network-blackhole/backend-storage test claimed.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `30ba9c7a99023d0b10819c1aae6e4dfef617a9199a433adb4f165c582bfe6ad1`
