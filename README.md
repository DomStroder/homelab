# Homelab: self-hosted infrastructure for a small web hosting business

I run client websites, internal tools and home services on one Proxmox mini PC. This repo has the system map, step-by-step procedures, incident reviews and decision records.

Dominic Stroder, Oklahoma City. Working toward help desk, desktop support and data center roles; studying for CompTIA A+. Last updated 2026-12-08.

## At a glance (checked 2026-12-08)

- **13 Linux containers on one Proxmox mini PC** with a 1 TB NVMe drive. Each service runs in its own container.
- **No router port open for any website** (router checked 2026-11-30). Each site goes out through its own Cloudflare tunnel.
- **Nightly backups, three copies:** on the host, on an external drive, and encrypted offsite for 30 nights.
- **Restore drills:** every Saturday I restore one of three sites from last night's backup and test it (last pass 2026-12-05). I also run a monthly restore drill on my password vault (last pass 2026-12-05).
- **A watchdog** checks every 5 minutes and restarts stopped containers and services on its own. The host gets a **monthly patch window**.

## Start here

| Read | What it shows |
| --- | --- |
| [Fiber outage incident review, 2026-11-11](docs/incidents/2026-11-11-fiber-outage.md) | Incident review: what broke, why, the timeline, and what I changed |
| [Restore a container from backup](docs/runbooks/restore-container-from-backup.md) | The step-by-step guide behind the weekly restore drill |
| [Decision records](docs/decisions/README.md) | From an old laptop to this setup: what I chose, what I weighed, and why |

Also: [system map](docs/system-map.md), [all runbooks](docs/runbooks/), [all incidents](docs/incidents/), [changelog](CHANGELOG.md).

## Skills shown

| Duty (help desk, data center) | Where it shows |
| --- | --- |
| Troubleshooting hardware, power and network faults to find the cause | [Incidents](docs/incidents/): six incident reviews |
| Procedures: backup and verified restore, patching, new sites | [Runbooks](docs/runbooks/) |
| Monitoring, alert response and keeping users informed | [Sites down](docs/runbooks/sites-down.md), [watchdog](docs/decisions/0007-watchdog.md), [fiber outage](docs/incidents/2026-11-11-fiber-outage.md) |
| Networking and access: DNS, VPN, tunnels, key-only SSH, two-step login | [System map](docs/system-map.md), [tunnel decision](docs/decisions/0005-cloudflare-tunnel.md) |

![Architecture: one mini PC running Proxmox, one container per job, websites out through a Cloudflare tunnel, admin in through a VPN, and three backup copies, with one site restore-tested each week](docs/diagram/architecture.svg)

## My path

- I've run Minecraft servers for years, both on my own PC with router port forwarding and on rented servers for modded playthroughs.
- By January 2026 I had Ubuntu Server running a Minecraft server on a laptop, with the port forwarding set up myself. By March it also ran CasaOS to manage apps, including Pi-hole and Jellyfin. I used an AI chat to walk me through the setup, but I typed the commands and made the changes myself ([0001](docs/decisions/0001-first-server-laptop-casaos.md), [0002](docs/decisions/0002-linux-server-os.md)).
- The laptop couldn't keep up, so I moved to a low-power mini PC. I picked Proxmox so I could split one machine into separate containers and control each one. I wanted to learn how this stuff works and build things I would actually use ([0003](docs/decisions/0003-mini-pc-proxmox.md)).
- I planned the build out first, then set up Proxmox by hand.
- I kept a log of my work so I could track it against my plan.
- I started with Google Gemini, moved to Claude, then to Claude Code in April 2026. Since then I've automated a lot of the work with scripts and AI tools. I still check the important steps myself.
- I started testing backups as a skill for data center work. Now I do it because I want my data safe even if something goes wrong ([0006](docs/decisions/0006-offsite-backups.md)).
- I made changes when they better fit the job. The decision records explain why.
