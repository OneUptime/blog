# Validation Summary: How to Configure UFW with Docker on Ubuntu (Fix Docker Bypassing UFW)

## Status
validated

## Post Type
Tutorial / Troubleshooting Guide

## Technologies Covered
- Ubuntu
- Docker (daemon, daemon.json, docker-compose)
- UFW (Uncomplicated Firewall)
- iptables / netfilter (DOCKER, DOCKER-USER chains, nat PREROUTING/POSTROUTING)
- UFW custom rules (`/etc/ufw/after.rules`)
- chaifeng/ufw-docker tool
- Cloud security group concepts (AWS, GCP, DigitalOcean)

## Sources Consulted
- Docker docs — "Packet filtering and firewalls" / DOCKER-USER chain: https://docs.docker.com/network/packet-filtering-firewalls/
- Docker daemon CLI reference (iptables option, daemon.json): https://docs.docker.com/reference/cli/dockerd/
- chaifeng/ufw-docker README: https://github.com/chaifeng/ufw-docker
- Ubuntu manpages — ufw(8), iptables(8), netfilter-persistent
- netfilter.org documentation (conntrack module, NAT/MASQUERADE)

## Issues Found
1. **Invalid ufw-docker syntax (Solution 4):** The post used `sudo ufw-docker allow from 192.168.1.0/24 to nginx 80`, which is not a supported ufw-docker subcommand — the tool does not implement a `from <CIDR> to <container>` form. Replaced with a note that ufw-docker has no `from` syntax, alongside the correct native `ufw route allow proto tcp from 192.168.1.0/24 to any port 80` command.
2. **Incomplete ufw-docker delete syntax:** Changed `sudo ufw-docker delete allow nginx 80` to `sudo ufw-docker delete allow nginx 80/tcp` (the README's delete examples include the protocol) and added the broader `sudo ufw-docker delete allow nginx` form which removes all rules for a container.
3. While reworking that block, added an `ufw-docker allow nginx` (all published ports) example and `ufw-docker allow nginx 443/tcp` to match the tool's documented usage patterns.
4. **Missing external interface filter on `DOCKER-USER` DROP rule (Solution 1):** `sudo iptables -I DOCKER-USER -j DROP` without `-i <ext_if>` blocked outbound traffic from containers on Docker's bridge networks (`172.17.0.0/16`, etc.) because `DOCKER-USER` runs on all `FORWARD` traffic. Scoped Solution 1 rules with `-i eth0` (with instructions to verify the interface via `ip route show default`) and switched allow targets to `-j RETURN`.
5. **`iptables-persistent` conflicts with `ufw` (Solution 1 & Recommended Approach):** Installing `iptables-persistent` on Ubuntu (including 24.04) removes `ufw` due to package conflicts. Replaced `iptables-persistent` / `netfilter-persistent save` with persistent `:DOCKER-USER` rules in `/etc/ufw/after.rules` loaded via `sudo ufw reload`.

## Review Notes
- Because the Solution 1 rules are scoped to `-i eth0` and use `-j RETURN` for allowed traffic, outbound container connections arriving from Docker bridge interfaces fall through to Docker's trailing `RETURN` rule, while reply packets match `ESTABLISHED,RELATED` on `eth0`. Declaring `:DOCKER-USER - [0:0]` in `/etc/ufw/after.rules` causes UFW's `iptables-restore --noflush` to cleanly flush and repopulate only `DOCKER-USER` on `ufw reload` without touching Docker's other chains.
- Docker's isolation chains are technically `DOCKER-ISOLATION-STAGE-1` and `DOCKER-ISOLATION-STAGE-2` on modern Docker; the post's shorthand `DOCKER-ISOLATION` is a minor simplification but not technically wrong as a conceptual grouping.
- `version: '3'` in the docker-compose example is considered obsolete under the Compose Specification (Compose V2 ignores it with a warning) but still works — left as-is since it is not incorrect.
- The MASQUERADE rule for `172.17.0.0/16` matches the default `docker0` bridge subnet; correct.
- `net.ipv4.ip_forward=1` written to `/etc/sysctl.conf` is acceptable, though `/etc/sysctl.d/*.conf` is the more conventional placement on modern Ubuntu. Not changed since both work.
- `sudo netstat -tlnp` requires the legacy `net-tools` package on modern Ubuntu (deprecated in favor of `ss`); the post already lists `ss -tlnp` first, so this is fine.
