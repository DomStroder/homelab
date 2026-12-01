# Incident: watchdog reboots turned short network blips into outages

| Field | Value |
| --- | --- |
| Date reviewed | 2026-11-05 |
| Window | Six reboots between 2026-09-10 and 2026-11-04 |
| Status | Resolved for the reboots. The underlying network stall is not yet located. |
| Format | Blameless postmortem. Parts of the cause are inferred and marked that way. |

## Summary

Between 2026-09-10 and 2026-11-04 the watchdog rebooted a container six times for "no network". Its test was a single ping to the gateway with a 2 second timeout, and the first miss triggered a reboot with no retry. In 2 of the 6 events there was no outage at all: the container's tunnel was healthy until the reboot stopped it. In another, a few-second stall hit every container at once; the other tunnels healed on their own, and the reboot added downtime. The reboot rule was rewritten on 2026-11-05 and has not rebooted a container for a network blip since. Underneath, a real network stall hits every container in the same second; where it sits is not proven.

## Impact

Six container reboots, each a short outage of that container's services (Central times):

| Date | Container role | Notes |
| --- | --- | --- |
| 2026-09-10 09:12 | Backend | |
| 2026-09-17 05:45 | C&D Lift site | During a wider outage: two sites were already failing |
| 2026-10-11 09:57 | Third client site | No outage behind it (verified from logs) |
| 2026-10-18 21:56 | C&D Lift site | Host network link had been down 74 seconds just before |
| 2026-10-24 22:38 | Third client site | No outage behind it (verified from logs) |
| 2026-11-04 15:00 | Backend | Shared stall; other tunnels healed by themselves |

On 2026-11-04 the backend container missed its ping at 15:00:27. The other site tunnels timed out within 4 seconds; two of them re-registered by themselves by 15:00:49. The rebooted container came back at 15:01:05, later than the containers that were left alone.

## Root cause

The watchdog's "no network" rule acted on one lost ping. One ping with a 2 second timeout cannot tell a dead container from a single dropped packet or a short stall shared by every container.

## Trigger

Short packet loss between the containers and the gateway.

What causes that loss is inferred, not proven (confidence medium-low). The leading theory is the host's network driver (Intel I226-V, `igc`) on the 7.0 kernel, with the internet provider's gateway second. Evidence:
- The host kernel log shows two network link drops (2026-09-14, 76 seconds; 2026-10-18, 74 seconds) and one transmit queue timeout with an adapter reset (2026-10-24).
- The host sent pause frames about 79 times a day, which points at receive delays on the host side more than at the cable (inferred).
- Daily tunnel reconnects rose from 2 to 10 a day in early October to 10 to 27 a day from 2026-10-27, on all four tunnels (three sites and the backend) at the same moments, with no host kernel event behind them.
- Public reports on the Proxmox forum describe the same adapter family resetting on 7.0 kernels.

## Detection

A read-only review of the watchdog log, the container journals and the host kernel log on 2026-11-05, after tunnel reconnect counts rose.

## Resolution and recovery

- 2026-11-05, about 12:10 Central: new watchdog rule. A container is rebooted only after missing 3 pings on two cycles in a row, and never when the host or another container fails at the same moment. A shared failure is logged as a "shared stall" and left to heal. The old script was kept as a backup and the installed copy was verified by hash.
- 2026-11-10: the host update installed the newer 7.0.14 kernel build but kept the host booting the pinned 7.0.0-3 build it had already been running, so the update did not change the network driver while the cause was still open.

Verification since the fix (watchdog log, read 2026-11-30):
- No "no network" reboot after 2026-11-04.
- Two shared stalls were logged with no reboot (2026-11-09 and 2026-11-13, Central dates).
- Two single-container misses (2026-11-18 and 2026-11-25, Central dates) cleared before the second cycle, with no reboot.

## Action items

| Item | Type | Status |
| --- | --- | --- |
| Reboot only after 3 missed pings on two cycles in a row | Fix | Done 2026-11-05 |
| Never reboot one container when the host or others fail at the same moment | Fix | Done 2026-11-05 |
| Keep the host on the pinned kernel through the update | Mitigate | Done 2026-11-10 |
| One-second ping logger to the gateway, a LAN device and a public address, to locate the stall | Detect | Open (the ping tool was not installed on the host as of 2026-11-05) |
| One-week comparison of reconnect counts on the 6.17 kernel against 7.0 | Investigate | Open |
| Correctable PCIe errors on the NVMe (about 370 to 510 a day from 2026-09-05, stopped 2026-10-23) | Investigate | Watch item |

## Lessons learned

- An automatic fix needs the same evidence a person would want before acting. One lost ping is not evidence of a dead container.
- Check whether everything fails at once before blaming one component. Many failures at the same second point upstream.
- Separate "what the tool did" from "what the network did". Here they were two problems stacked on each other.

## Timeline (Central)

| Date | Event |
| --- | --- |
| 2026-09-05 | Single-ping gateway check added to the watchdog after the [power-loss incident](2026-09-05-host-power-loss.md). |
| 2026-09-10 to 2026-11-04 | Six "no network" reboots (table above). |
| 2026-10-27 | Tunnel reconnects rise on all four tunnels (three sites and the backend) together. |
| 2026-11-05 morning | Read-only review separates the two problems. |
| 2026-11-05 about 12:10 | New reboot rule live. |
| 2026-11-09 to 2026-11-13 | Shared stalls logged with no reboot (11/09, 11/13); host update keeps the pinned kernel (11/10). |

## Related

- Decision: [Self-healing watchdog](../decisions/0007-watchdog.md)
- Runbook: [Hypervisor patch window](../runbooks/hypervisor-patch-window.md)
