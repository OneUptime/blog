# Validation review

Status: validated

Post type: technical tutorial

Technologies: Grafana Alloy, Loki, WAL, Troubleshooting

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://grafana.com/whats-new/2026-10-22-alloy-v121/
- https://github.com/grafana/alloy/pull/7257
- https://raw.githubusercontent.com/grafana/alloy/v1.22.0/internal/component/loki/write/write.go
- https://grafana.com/docs/alloy/latest/reference/components/loki/loki.write/
- https://grafana.com/docs/alloy/latest/reference/cli/run/
- https://grafana.com/docs/alloy/latest/reference/cli/validate/
- https://grafana.com/docs/alloy/latest/configure/linux/
- https://raw.githubusercontent.com/grafana/alloy/v1.22.0/operations/helm/charts/alloy/values.yaml
- https://github.com/grafana/alloy/issues/7314

## Review and checks

- Exact README Alloy block passed native1.22 validate with experimental flag; all Bash blocks passed bash-n; Helm YAML parsed and expected alloy.stabilityLevel verified.
- Observed native validate returns0 both with and without experimental flag on WAL-enabled writer, matching documented validator limitations. Retained validate-observation.json.
- Native runtime comparison asserted default WAL-enabled startup exit1 with exact experimental gate error; experimental WAL-enabled startup readiness200 and component WAL directory created; default stability with WAL disabled startup readiness200. All three assertions passed in separate verification call before finish.py. Runtime used fixture-specific absolute storage and loopback12352 with no source, so no destination request or real backend.
- All spawned Alloy processes stopped and fixture ports confirmed closed. Evidence fixtures-39 outside repository. No Linux systemd service or Kubernetes installation modified or tested.
- Read complete README,original Todo scope,catalog metadata and author evidence. Catalog/front-matter/README-only checks passed.
- Independently read v1.22 WAL enabled stability check and WAL/non-WAL consumer selection,chart alloy.stabilityLevel and Linux CUSTOM_ARGS docs. Inspected three-case runtime fixture and validation observation:validate accepts either flag state,actual enabled-WAL runtime requires experimental. Reused passing native test evidence; no Linux service or Kubernetes mutation/integration.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `10b90aafde76eb2846d5914850d782432b788b069d767ed6f2b441f62bfda3f4`
