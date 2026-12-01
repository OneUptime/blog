# Validation review

Status: validated

Post type: technical tutorial

Technologies: Kubernetes, Spring Boot, Troubleshooting

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://kubernetes.io/docs/concepts/workloads/pods/probes/
- https://docs.spring.io/spring-boot/reference/actuator/endpoints.html
- https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_top/kubectl_top_pod/
- https://github.com/google/cadvisor/blob/master/docs/storage/prometheus.md
- https://raw.githubusercontent.com/google/cadvisor/master/docs/storage/prometheus.md
- https://docs.oracle.com/en/java/javase/25/docs/specs/man/jcmd.html
- https://prometheus.io/docs/prometheus/latest/querying/functions/#rate
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_exec/

## Review and checks

- Bash block 1 syntax passed
- YAML block 2 parsed
- YAML block 3 parsed
- Bash block 5 syntax passed
- Exact jq filter selected app among sidecars and preserved missing livenessProbe as null
- Title, tags, balanced fences and README-only directory verified
- Bash block 1: passed syntax check
- YAML block 2: parsed
- YAML block 3: parsed
- Bash block 5: passed syntax check
- jq fixture selected only app container and preserved absent liveness as null
- All tags found; code fences balanced
- Final formatted Bash blocks passed bash -n after line wrapping.
- Spring properties, main-port path behavior, slow-indicator warning semantics, cAdvisor counter definition, jcmd Thread.print/JFR.start flags, and kubectl flags checked against official docs.
- Independently verified Spring probe properties, main-port additional paths, default readiness membership, and warning-only slow-indicator threshold.
- Verified readiness timeout/default and restart distinction against Kubernetes probe docs.
- Verified CPU throttling enforcement, cAdvisor counter units, PromQL rate semantics, and kubectl command flags.
- Verified jcmd same-user/group requirement, Thread.print -l, JFR.start options, recording output location, and profiling overhead.

## Limitations

- No live Kubernetes cluster, Spring Boot workload, JVM attach, JFR recording, or Prometheus query execution.
- YAML parsed and properties documentation-checked, not bound through a running Spring Boot application.
- CPU/profile decision table is a diagnostic workflow, not proof that a particular timeout is CPU-caused.
- No live Kubernetes, Spring Boot application, JVM attach/JFR, or Prometheus query execution.
- YAML is parsed and properties are verified against documentation; no runtime Spring configuration binding was performed.
- The diagnostic workflow identifies evidence to compare; it does not assert CPU is the cause of any real deployment timeout.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `548323ee7973e05ffad0b424c0292b58414f8ab04884c0caf1785851aa540132`
