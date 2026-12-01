# Validation review

Status: validated

Post type: technical tutorial

Technologies: Prometheus, PromQL, Monitoring, Observability

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://raw.githubusercontent.com/prometheus/node_exporter/master/collector/hwmon_linux.go
- https://prometheus.io/docs/prometheus/latest/querying/operators/#vector-matching
- https://prometheus.io/docs/prometheus/latest/querying/functions/#label_replace

## Review and checks

- Read full guide and actual current node_exporter hwmon implementation plus official PromQL documentation.
- All4 exact expressions passed native promtool3.16.0 tests with named55C sensor, unnamed42C sensor, and another host sharing temp1 but different label66C; final union retains each measured identity once and preserves values.

## Limitations

- No Linux hwmon/sysfs or physical hardware was exercised on this macOS host; exporter generation was source-reviewed.
- Duplicate-metadata errors are documented matching constraints; no live collection remediation was tested.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `d00c93d28fb07eaa379db9d034fb78726bfba0b8aa4686efbe96e052db70eea4`
