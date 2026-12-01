# Incident: a client site container was down for two weeks with no alert

| Field | Value |
| --- | --- |
| Date found | 2026-07-14 |
| Duration | From the host restart on 2026-06-30 to 2026-07-14, about two weeks |
| Status | Resolved |
| Format | Blameless postmortem |

## Summary

During a routine full check of every system on 2026-07-14, one client site container was found stopped. It had been down since the host restart on 2026-06-30. Nothing alerted, because three separate safeguards were missing for that one container. No public DNS pointed at the site yet, so no visitor was affected. All three gaps were closed the same night.

## Impact

- One client site container (a site not yet public) was stopped for about two weeks.
- Client impact: none. Nothing routed to it yet.
- The real impact was a monitoring hole: a stopped production container could go unnoticed indefinitely.

## Root cause

Three missing safeguards on the same container:
1. It had no start-on-boot flag. It was the only container missing it, so it stayed off after the host restart.
2. It was not on the watchdog's list of production containers, so nothing tried to start it.
3. It had no public DNS yet, so the external uptime monitor had nothing to check.

## Trigger

The host restart on 2026-06-30.

## Contributing factors

- The watchdog's repo copy was out of date against the live copy on the host: another container had been added to the live list on 2026-07-07 and never synced back.
- No checklist made sure every new container got the same three safeguards.

## Detection

Manual, during an evening check of every system on 2026-07-14.

## Resolution and recovery

- Container started. The web server answered HTTP 200 locally and its tunnel was active. (No answer from the home LAN is expected: the container's firewall blocks the LAN by design.)
- Start-on-boot set.
- Container added to the watchdog's production list, together with the container that had been added live but not in the repo.
- Repo copy synced to the live copy, the live script patched, and a clean watchdog cycle verified.

## Action items

| Item | Type | Status |
| --- | --- | --- |
| Start-on-boot on every production container | Prevent | Done 2026-07-14 |
| Every production container on the watchdog list | Detect | Done 2026-07-14 |
| Watchdog repo copy matches the host copy | Prevent | Done 2026-07-14; later deploys verified by md5 |
| Watchdog reads one target list file; provisioning adds new containers to it | Prevent | Done by 2026-09-29 |
| New site checklist includes start-on-boot, watchdog, backup job and uptime monitor | Prevent | Done: see [Add a client site container](../runbooks/add-client-site-container.md) |

## Lessons learned

- A container that is not watched, not monitored and not set to start on boot can fail silently for as long as nobody looks.
- Safeguards belong in the provisioning checklist, not in memory.
- The copy in version control and the copy that runs have to be compared, not assumed equal.

## Timeline

| Date | Event |
| --- | --- |
| 2026-06-30 | Host restarts. The container stays off. |
| 2026-07-07 | Another container added to the live watchdog list; repo copy not updated. |
| 2026-07-14 evening | Full check finds the container stopped. All three gaps closed; watchdog synced and verified. |

## Related

- Runbook: [Add a client site container](../runbooks/add-client-site-container.md)
- Decision: [Self-healing watchdog](../decisions/0007-watchdog.md)
