# Homelab: self-hosted infrastructure for a small web hosting business

One mini PC running Proxmox hosts client websites, internal tools and home services; this repo is its system map, runbooks, postmortems and decision records.

Dominic Stroder, Oklahoma City. Working toward help desk, desktop support and data center roles; studying for CompTIA A+. Last updated 2026-11-30.

## At a glance (checked 2026-11-30)

- **12 running Linux containers plus a template** on one Proxmox mini PC with a 1 TB NVMe drive. One job per container.
- **No router port open for any website.** Each site goes out through its own Cloudflare tunnel.
- **Nightly backups, three copies:** on the host, on an external drive, and encrypted offsite for 30 nights.
- **Restore drills:** each Saturday one site, rotating through three, is restored from last night's backup and its pages tested (last pass 2026-11-28). The password vault gets a monthly drill (first scheduled run 2026-12-05).
- **WAN-aware watchdog** every 5 minutes, and a **monthly patch window** on the host.

## Start here

| Read | What it shows |
| --- | --- |
| [Fiber outage postmortem, 2026-11-11](docs/incidents/2026-11-11-fiber-outage.md) | Blameless postmortem: impact, root cause, timeline, action items |
| [Restore a container from backup](docs/runbooks/restore-container-from-backup.md) | The SOP behind the weekly restore drill |
| [Decision records](docs/decisions/README.md) | From an old laptop to this setup: what I chose, what I weighed, and why |

Also: [system map](docs/system-map.md), [all runbooks](docs/runbooks/), [all incidents](docs/incidents/), [changelog](CHANGELOG.md).

## Skills shown

| Duty (help desk, data center) | Where it shows |
| --- | --- |
| Troubleshooting hardware, power and network faults to root cause | [Incidents](docs/incidents/): five postmortems |
| Procedures: backup and verified restore, patching, new sites | [Runbooks](docs/runbooks/) |
| Monitoring, alert response and keeping users informed | [Sites down](docs/runbooks/sites-down.md), [watchdog](docs/decisions/0007-watchdog.md), [fiber outage](docs/incidents/2026-11-11-fiber-outage.md) |
| Networking and access: DNS, VPN, tunnels, key-only SSH, two-step login | [System map](docs/system-map.md), [tunnel decision](docs/decisions/0005-cloudflare-tunnel.md) |

![Architecture: one mini PC running Proxmox, one container per job, websites out through a Cloudflare tunnel, admin in through a VPN, and three backup copies, with one site restore-tested each week](docs/diagram/architecture.svg)

## My path

- It started with a Minecraft server for friends, on rented hosting.
- I liked the idea of running my own server but never tried it until early March 2026: Ubuntu Server and CasaOS on an old laptop, running Pi-hole and a Minecraft server ([0001](docs/decisions/0001-first-server-laptop-casaos.md)).
- When the laptop could not keep up and started failing, I moved to a low-power mini PC that could do everything I needed and more, and started fresh on Proxmox instead of copying the old setup ([0003](docs/decisions/0003-mini-pc-proxmox.md)).
- I set it up myself following guides, then automated much of it with scripts and my AI setup so I can work smarter and faster, even while I am away.
- I started testing backups as a skill for data center work. Now I do it because I want my data safe even if something goes wrong ([0006](docs/decisions/0006-offsite-backups.md)).
- I made each change when something better fit the job, not just to change it. The [decision records](docs/decisions/README.md) show each one.
