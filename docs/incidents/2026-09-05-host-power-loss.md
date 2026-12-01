# Incident: unclean power-off of the hypervisor host

| Field | Value |
| --- | --- |
| Date | 2026-09-05 |
| Duration | 07:31 to 10:08 Central (2 h 25 min for the C&D Lift site, 2 h 37 min for the business site) |
| Status | Resolved. Some action items open (see below). |
| Format | Blameless postmortem |

A note on times: the outage began at 07:31, per the host and service journals. The C&D Lift site was down from 07:31 to 09:56.

## Summary

The Proxmox host stopped hard at 07:31:16 with no shutdown entries in its journal, and it stayed off until it was found off and powered on at about 09:55. Every container came back through its start-on-boot setting, but the business website's container booted with a dead virtual network interface and stayed unreachable until it was rebooted at about 10:08. No alert reached a phone: the push service, the daily digest and the watchdog all ran on the host that was off. While recovering, the watchdog restarted the wrong tunnel twice; that was fixed the same day.

## Impact

- C&D Lift website: down 07:31 to 09:56.
- Business website: down 07:31 to 10:08.
- Client intake and internal tools: down 07:31 to 09:57.

## Root cause

A power interruption at about 07:31 (inferred). Evidence: a wireless extender on the home network went offline at the same moment, nothing thermal appears in the log, and the CPU package read 51 C after boot. The host then stayed off until it was powered on by hand.

## Trigger

Loss of power to the host at 07:31 (inferred, see above).

## Contributing factors

- The host's boot history (`last -x`) showed four earlier boots that also ended in "crash" (June 23, June 30, and two on August 14). Unclean stops were a pattern, not a one-off.
- No UPS.
- The BIOS was not yet set to power the host back on after a power loss. That became a follow-up item.
- The push alerts, the daily digest and the watchdog all ran on the host that lost power. The outside uptime monitor recorded the outage but sent no alert, and the reason was never found.
- The business site's container came up "running" with a dead virtual network interface: it had an address but could not reach the gateway, so its tunnel connector timed out on DNS. Why the interface came up dead was not determined.
- The watchdog mapped every public URL to the backend container's tunnel, so a failure on the business site restarted the wrong tunnel.

## Detection

Manual. The host was found powered off at about 09:55. No automated alert fired.

## Resolution and recovery

1. Host powered on at about 09:55. All 11 containers started on boot.
2. The C&D Lift site answered at 09:56; intake and internal tools at 09:57.
3. Every container was checked for a path to the gateway. Only the business site's container failed. It was rebooted at about 10:08, and the site answered HTTP 200 at 10:08.

Root-cause fix the same morning, to the watchdog:
- A URL-to-container map, so a failed site restarts the tunnel in the container that serves it.
- A new check that pings the LAN gateway from inside every running production container and reboots a container that is running with no network (strike-limited).
- Deployed with the old copy kept as a backup; the repo copy and the host copy matched by md5; the first live cycle ran clean.

Later finding: that gateway check used a single ping, which turned out to cause false reboots. See [Watchdog reboots turned short network blips into outages](2026-11-05-watchdog-false-reboots.md).

## Action items

| Item | Type | Status |
| --- | --- | --- |
| Watchdog restarts the tunnel in the right container | Fix | Done 2026-09-05 |
| Watchdog reboots a container that is running with no network | Detect and fix | Done 2026-09-05, tightened 2026-11-05 |
| BIOS set to power on after AC power loss | Prevent | Done 2026-11-10, in the maintenance sitting that rebooted through the BIOS for this setting. The value was not read back from the host afterwards; a cord-pull test the same night showed the host powering back on by itself. |
| An alert from outside the host when the host itself is down | Detect | Partly done: the outside uptime monitor's email alert was proven with a test on 2026-10-05, and a Cloudflare tunnel health alert was added 2026-11-11. Still open as of 2026-11-12: an outside check that reads the standby copy's header, because the standby copy added after the [fiber outage](2026-11-11-fiber-outage.md) answers with HTTP 200 while the host is unreachable. |
| UPS | Prevent | Open |

## Lessons learned

- An unclean stop leaves no shutdown entry. The boot history (`last -x`) shows whether it is a pattern.
- "Running" is not the same as "serving". A container can start with an address and no working network.
- A self-healing action has to target the component that actually failed.
- Alerts that live on the failing machine cannot report its failure.

## Timeline (Central, 2026-09-05)

| Time | Event |
| --- | --- |
| 07:28:47 | Watchdog cycle runs clean. |
| 07:31:16 | Host stops hard, no shutdown entries. A wireless extender goes offline at the same time. |
| About 09:55 | Host found off and powered on. All containers start on boot. |
| 09:56 | C&D Lift site back. |
| 09:57 | Intake and internal tools back. |
| 10:01 to 10:02 | Watchdog restarts the backend container's tunnel twice for the business site's failure (wrong target). |
| About 10:08 | Business site container rebooted; site answers HTTP 200. |
| 10:09 | Fixed watchdog's first live cycle runs clean. |

## Related

- Runbook: [Sites are down](../runbooks/sites-down.md)
- Decision: [Self-healing watchdog](../decisions/0007-watchdog.md)
