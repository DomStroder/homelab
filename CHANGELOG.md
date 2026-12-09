# Changelog

Dated milestones, newest first. Times are Central.

## 2026-12

- 2026-12-07: The monthly window now checks the VPN's firewall rules after each container update and restarts the VPN service once if they are gone. [Postmortem](docs/incidents/2026-12-06-vpn-rules-wiped.md)
- 2026-12-06: The monthly window's firewall package upgrade in the VPN container cleared the VPN's rules; remote access was down about 9 hours 43 minutes until the VPN service was restarted, snapshot first.

## 2026-11

- 2026-11-28: Weekly restore drill passed on the C&D Lift site (7 of 7 pages, 30 seconds).
- 2026-11-27: Router settings read: no port is forwarded for any website.
- 2026-11-26: Container offsite copies moved from Cloudflare R2 to Google Drive, still encrypted, proven first (13 backups, 30.7 GiB, `rclone cryptcheck` 0 differences, one pulled back with a matching sha256). Daily prune keeps 30 nights.
- 2026-11-26: Corrected restore drill run by hand on the business site: PASS, 6 of 6 pages, 30 seconds.
- 2026-11-17: Restore drill check list corrected. Its 2026-10-24 and 2026-11-14 failures were a retired page answering 301; the backups had restored both times.
- 2026-11-12: Watchdog WAN check: no tunnel restarts while the home internet is down. [Postmortem](docs/incidents/2026-11-11-fiber-outage.md)
- 2026-11-11: Fiber cut, about 4 hours 51 minutes. Standby copies of both business sites live on Cloudflare's edge the same evening; Cloudflare tunnel health alert added.
- 2026-11-10: Two-step login (TOTP with recovery keys) on the Proxmox web console. Monthly password vault restore drill added.
- 2026-11-10: Host update in a maintenance window: Proxmox VE 9.1.9 to 9.2.26, 89 packages upgraded, 5 new, 0 removed; boot kernel pinned; Secure Boot packages held; reboot through the BIOS 00:20 to 00:36. Post-check 0 fail, 0 warn.
- 2026-11-10: SSH switched to key-only on the three website containers (the backend container on 2026-11-09).
- 2026-11-05: Watchdog reboot rule rewritten: 3 missed pings on two cycles in a row, never during a shared stall. [Postmortem](docs/incidents/2026-11-05-watchdog-false-reboots.md)
- 2026-11-01: Secure Boot packages held; the monthly window's host step gated behind a flag until a kernel trial.

## 2026-10

- 2026-10-30: First night with the host keeping only the latest container backup: 12 of 12 finished, drive copy and offsite push both succeeded.
- 2026-10-25: Encrypted cloud copy of my PC's backup checked: all 34,373 files, 0 differences; the biggest file (16.8 GB) pulled back with a matching checksum.
- 2026-10-24: Weekly restore drill failed on the business site: a retired page answered 301 instead of 200. The backup restored; the check list was corrected on 2026-11-17.
- 2026-10-20: Automatic security updates turned on for 8 more containers, each snapshotted first. Monthly maintenance timer created. Old unencrypted offsite copies deleted.
- 2026-10-16: Container offsite copies encrypted with rclone crypt.
- 2026-10-05: Weekly automated restore drill live (Saturdays 03:00, rotating three websites, alerts only on failure). First runs: 3 of 3 passed.

## 2026-09

- 2026-09-30: First restore drills: the C&D Lift and business site backups restored and served their pages. Offsite dead-man check live.
- 2026-09-29: Backup freshness check after every offsite push. Watchdog moved to one target list file with per-target holds.
- 2026-09-05: Unclean power-off of the host. Watchdog fixed to restart the right tunnel and to catch containers with no network. [Postmortem](docs/incidents/2026-09-05-host-power-loss.md)

## 2026-08

- 2026-08-27: External backup drive filled. Its retention cut from 30 days to 14, freeing 268.6 GB.

## 2026-07

- 2026-07-27: Photo library offsite copy moved to Cloudflare R2 after the Google Drive push was found moving zero bytes. First full copy: 20,436 of 20,436 files. [Postmortem](docs/incidents/2026-07-27-photo-offsite-silent-failure.md)
- 2026-07-14: A client site container found down for two weeks; start-on-boot and watchdog gaps closed. [Postmortem](docs/incidents/2026-07-14-silent-container-outage.md)

## 2026-05

- 2026-05-21: Self-hosted web analytics live.
- 2026-05-07: The business platform's code put under git.
- 2026-05-03: Scheduled host reboot onto a new kernel at 05:00 on a Sunday; the boot list confirms it ran on time.

## 2026-04

- 2026-04-30: Host packages updated; automatic security updates turned on for the host and three containers.
- 2026-04-17: First automated systemd timer on the host.

## 2026-03

- 2026-03-26: Network work log written: Pi-hole running DHCP and DNS for the home network. The C&D Lift site, the first client site, live through a temporary Cloudflare tunnel address.
- 2026-03-15: Everything moved over to the mini PC.
- 2026-03-12: Proxmox VE running.
- 2026-03-11: First build on the mini PC.
- 2026-03-10: Mini PC arrived.
- 2026-03-07: Ordered a Minisforum NAB6 Lite mini PC (Intel i5-12600H, 16 threads) and an external drive for backups.
- Early March: CasaOS on the old laptop, then Pi-hole (2026-03-07), a Minecraft server through Crafty Controller, and Jellyfin. Memory errors traced to a software misreport, not the RAM. [Decision 0001](docs/decisions/0001-first-server-laptop-casaos.md)

## 2026-01

- By 2026-01-24: Ubuntu Server on the laptop running a Minecraft server, port forwarded on the router.
