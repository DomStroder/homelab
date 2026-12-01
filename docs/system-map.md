# System map

Last checked: 2026-11-30 (container count and host disk read on the host). Labels are by role on purpose: no real names, addresses or IDs.

![Architecture: one mini PC running Proxmox, one container per job, websites out through a Cloudflare tunnel, admin in through a VPN, and three backup copies, with one site restore-tested each week](diagram/architecture.svg)

## Host

| Item | Value |
| --- | --- |
| Hardware | Minisforum NAB6 Lite mini PC, Intel i5-12600H (12 cores, 16 threads), 15 GiB RAM |
| Storage | 1 TB NVMe (953.9 GiB, checked 2026-11-30), plus an external USB hard drive for the second backup copy |
| Hypervisor | Proxmox VE 9.2 (9.2.26 since 2026-11-10), built on Debian 13; boot kernel pinned (7.0.0-3) while a network driver issue stays under watch |
| Boot | Secure Boot on; boot chain packages held for a console sitting |
| Network | One wired link to the internet provider's gateway, 1 Gb/s link speed (read 2026-11-30); static addresses for the host and every container |
| Power | No UPS yet |

## Containers by role

12 running, plus 1 stopped template. 6 run Ubuntu 24.04 and 6 run Debian (checked 2026-11-26).

| Role | Software | Notes |
| --- | --- | --- |
| DNS filter | Pi-hole | Blocks malware, bad ads and tracking at the DNS level for the home network |
| VPN | Mesh VPN client | Remote admin from a phone or laptop; the TUN device is passed through to an unprivileged container |
| Backend | Python and Bash services | Business backend, client intake and portal, internal tools; 66 systemd timers, system ones included (listed 2026-11-30) |
| Uptime monitor | Self-hosted uptime monitor | Checks sites and services and pushes alerts to a phone |
| Website: C&D Lift | nginx, cloudflared | Own container, own tunnel, own firewall |
| Website: my business site | nginx, cloudflared | Same pattern |
| Website: a third client | nginx, cloudflared | Same pattern |
| Game server | Crafty Controller in Docker | Minecraft |
| Web analytics | Self-hosted analytics | Page view counts for the websites |
| Password vault | Self-hosted password manager | Monthly restore drill with a database integrity check |
| Photo library | Self-hosted photo library | Encrypted offsite copy on Cloudflare R2 |
| E-signature | Self-hosted e-signature | |
| Site template (stopped) | nginx | Cloned for each new site ([runbook](runbooks/add-client-site-container.md)) |

## Traffic paths

- **Visitors:** Cloudflare edge, then a tunnel, then the site's own container. No router port is forwarded for any website. If the home connection is down, a standby copy on Cloudflare's edge answers for the business sites.
- **Admin:** VPN to the host or a container. SSH is key-only on the backend and site containers; the Proxmox web console requires two-step login.
- **Home devices:** DNS through the DNS filter.
- **Alerts:** the uptime monitor and the watchdog push to a phone. The watchdog uses a public push service so its alerts do not depend on a container being up.

## Scheduled jobs on the host

| When (Central) | Job |
| --- | --- |
| Every 5 minutes | Watchdog: containers, public URLs, key services, internet check |
| Nightly | Automatic security updates (hypervisor packages excluded) |
| Daily 02:00 | Backup of every container; the host keeps the latest night |
| Daily 04:00 | Copy to the external drive, kept 14 days |
| Daily 05:00 | Encrypted offsite push, then a freshness check of every container's backup |
| Daily 10:30 | Dead-man check: alerts if the offsite push or the restore drill did not run |
| Daily 11:00 | Offsite prune, keeps 30 nights, refuses unless the last push was clean |
| Saturdays 03:00 | Restore drill, rotating three websites |
| First Saturday 03:30 | Password vault restore drill |
| First Sunday 08:00 | Monthly maintenance window |

## Related

- [Decision records](decisions/README.md)
- [Runbooks](runbooks/)
- [Incidents](incidents/)
