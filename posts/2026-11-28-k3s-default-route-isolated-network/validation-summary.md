# Validation review

Status: validated

Post type: technical tutorial

Technologies: k3s, Kubernetes, Air-Gapped, Networking, Troubleshooting

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://docs.k3s.io/installation/airgap
- https://docs.k3s.io/installation/requirements
- https://docs.k3s.io/cli/agent
- https://man7.org/linux/man-pages/man8/ip-route.8.html
- https://man7.org/linux/man-pages/man8/ip-link.8.html

## Review and checks

- Bash/YAML syntax and README metadata/fences/diff passed
- Offline Python ipaddress fixture confirmed documented /31 adjacency and model of connected-versus-default route selection
- No host routes/interfaces/services modified; no Linux routing or cluster integration performed
- Read complete README,original Todo scope,catalog metadata and author evidence. Catalog/front-matter/README-only checks passed; unchanged examples reuse recorded focused checks.
- Independently verified official dummy0 /31 gateway recipe,default-route role,node-ip/flannel-iface options,and route lookup/interface semantics. Read subnet/route-model evidence and code; prior Bash/YAML checks reused. No host route/interface changes or Linux/CNI network integration.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `c731b1fb86cc1456c50b91de5b2d14c5144b045e502df2ab3ec6da582ee2578a`
