# Runbook: hypervisor patch window

| Field | Value |
| --- | --- |
| Purpose | Update the Proxmox host (packages, kernel, firmware settings) with a known rollback path and minimal downtime |
| Last done | 2026-11-10: 89 packages upgraded, 5 new, 0 removed, exit 0. Reboot 00:20 to 00:36 Central through the BIOS. Post-check 0 fail, 0 warn. Sites down about 15 minutes. |

Values in angle brackets are placeholders.

## When to use

- The monthly window, or when hypervisor packages are waiting. Hypervisor packages (the Proxmox manager, kernels, the container and cluster stack, ZFS) are excluded from automatic updates on purpose and need this window.
- Any time the host needs a reboot for a new kernel.

## Prerequisites

- A fresh nightly backup of every container, finished before the window starts.
- A quiet time: after the evening package job, and finished well before the 02:00 backup.
- A monitor and keyboard on the host if the kernel or the boot chain changes, or if firmware settings will be touched.
- Anything stateful stopped cleanly first (the game server, for example).
- A heads-up to the household: the DNS filter runs on this host, so home internet names drop during the reboot.

## Steps

0. **Baseline.** Run the post-check script now and record the result. It should show 0 failures before anything changes.
1. **Hold the watchdog** for every production container, so it does not "fix" planned downtime:

        <WATCHDOG_HOLD> set ct <CTID> --reason "host update" --hours 3

2. **Snapshot every container** and save a host rollback kit (package list, versions, and a tarball of /etc and the boot files):

        pct snapshot <CTID> pre_host_update_<DATE>
        pveversion -v > <KIT_DIR>/pveversion.txt
        dpkg -l > <KIT_DIR>/dpkg-l.txt

3. **Simulate first.** Hold any boot chain packages that should not move in this window, then:

        apt-get -s full-upgrade | grep -E "^(Remv|Purg)|upgraded,|kept back"

   Stop on any removal, especially of the Proxmox packages. Always `full-upgrade`, never plain `upgrade`.

4. **Upgrade inside tmux,** so a dropped session does not kill it, with the log written to a file:

        DEBIAN_FRONTEND=noninteractive apt-get -y -o Dpkg::Options::=--force-confold full-upgrade 2>&1 | tee <KIT_DIR>/full-upgrade.log

5. **Before the reboot,** all must look right: exit 0, `dpkg --audit` clean, the expected `pveversion`, holds still in place, the new kernel files present, no failed units.
6. **Pin the boot kernel** to the known good one if the new kernel is not yet trusted:

        proxmox-boot-tool kernel pin <KNOWN_GOOD_KERNEL>
        proxmox-boot-tool kernel list

7. **Reboot.** If firmware settings are part of the window, enter the BIOS during this boot. Do not touch Secure Boot.
8. **After boot,** run the post-check again, then confirm from outside: every site answers, DNS resolves through the filter, the uptime monitor is green.
9. **Release the watchdog holds** and confirm one clean watchdog cycle.
10. **Keep the snapshots about 7 days,** then delete them.

## Verify

- Post-check: 0 fail, 0 warn.
- `pveversion` shows the new version; `uname -r` shows the pinned kernel.
- Every container running; no failed units on the host.
- Public sites answer 200; watchdog cycle clean; holds cleared.

## Rollback

- **One container misbehaves:** start it, read its journal, and fix forward. Last resort: `pct rollback <CTID> pre_host_update_<DATE> --start` (loses changes made since the snapshot).
- **Host will not boot, or has no network:** at the console, pick the previous kernel from the boot menu's advanced options, then pin it.
- **There is no downgrade of Proxmox itself.** The real rollback is the container snapshots, the nightly backups, the offsite copies and the host tarball.

## How it is automated

- Security updates install automatically every night on the host and on 11 containers (as of 2026-10-23), except the hypervisor packages listed above. The stopped template has none, so a new clone needs it turned on.
- A monthly maintenance timer runs on the first Sunday at 08:00. It waits for backups and needs a fresh one, stops if any Proxmox package would be removed, then snapshots and fully upgrades every running container: the Docker app containers with a health check and rollback, the rest with a rollback if the upgrade fails and a check that no service broke. After each upgrade it checks that my VPN's firewall rules are still there and restarts the VPN service once if they are gone. It sends a push with the result. Its host upgrade and reboot step only runs once a flag file is set; that flag stays off until the newer kernel has passed a one-boot trial at the console.
