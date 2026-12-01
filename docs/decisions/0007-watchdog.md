# 0007: Self-healing watchdog

| Field | Value |
| --- | --- |
| Date | Running by 2026-06-08; rebuilt 2026-09-05; current form 2026-11-12 |
| Status | Current |

## Context

Sites and services that stop need to come back without someone watching a screen. Failures seen on this host include stopped services, a stopped container and dead tunnels, which a restart fixes.

## Decision

A timer on the host runs every 5 minutes and checks three kinds of target from one list file:
- Containers: running, and able to reach the gateway. Otherwise start or reboot it.
- Public URLs: answer 2xx or 3xx. Otherwise restart the tunnel connector in the container that serves that URL.
- Services: active. Otherwise restart the unit inside its container.

Every recovery is strike-limited, and a hold pauses recovery on one target during planned work. Alerts go out through a public push service instead of the self-hosted one, so they can still reach a phone when a container is down.

## Options weighed

- Monitoring that only alerts, with every fix done by hand.
- Monitoring plus automatic recovery for the failures a restart fixes. Chosen.
- For planned work: one kill switch for the whole watchdog, or a hold per target. On 2026-09-28 a service was stopped on purpose and the watchdog restarted it minutes later, because the only lever was the kill switch, which blinds it to every other container. Per-target holds were added the next day.

## Why

It brings back the common failures in minutes, at any hour, and an action is only as good as the evidence behind it, so each revision raised that bar.

## Revisions

| Date | Change | Driven by |
| --- | --- | --- |
| 2026-07-14 | Every production container on the list | [Silent container outage](../incidents/2026-07-14-silent-container-outage.md) |
| 2026-09-05 | Restart the tunnel in the container that serves the URL; reboot a running container with no network | [Host power loss](../incidents/2026-09-05-host-power-loss.md) |
| 2026-09-29 | One target list file, checked against a strict pattern; per-target holds | Planned work being undone |
| 2026-11-05 | Reboot only after 3 missed pings on two cycles in a row, never when the host or other containers fail at the same moment | [False reboots](../incidents/2026-11-05-watchdog-false-reboots.md) |
| 2026-11-11 | A standby-copy answer counts as down | [Fiber outage](../incidents/2026-11-11-fiber-outage.md) |
| 2026-11-12 | WAN check: no tunnel restarts while the internet is down | [Fiber outage](../incidents/2026-11-11-fiber-outage.md) |

## What would make me change it

If an automatic action causes an outage again, I tighten its rule so it does not happen again, as I did on 2026-11-05.
