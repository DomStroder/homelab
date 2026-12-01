# Incident: home internet outage took every hosted site offline

| Field | Value |
| --- | --- |
| Date | 2026-11-11 |
| Duration | 10:42 to 15:33 Central, about 4 hours 51 minutes |
| Status | Resolved. Some action items open (see below). |
| Format | Blameless postmortem |

## Summary

An upstream fiber cut at the internet provider took the home connection down for about 4 hours 51 minutes. Every website served from the home server went offline at the same moment. The server and every container stayed up the whole time. The outside uptime monitor emailed a Down alert for both sites it watches, the business site and the C&D Lift site, within 2 minutes. The alerts that run on the home server went silent, because they sat behind the same connection. The same evening, both of those sites got an offsite standby copy that answers visitors when the home connection is down. The next morning the watchdog gained an internet (WAN) check so it no longer restarts tunnels during an upstream outage.

## Impact

- Down from 10:42 to 15:33: the business website, the C&D Lift website, client intake and the client portal, the internal tools, and local phone alerts. The in-house uptime monitor showed all 5 of its monitors down from 10:46 to 15:33.
- Lost for good: about 5 hours of portal and intake access, web analytics page views for the window, and the watchdog's "human needed" alerts (they go to a public push service, which a dead line cannot reach).
- Not affected: the hypervisor and every container stayed up (0 restarts). Every nightly backup and timer had already run. No payment events were created in the window. The contact form relay runs on Cloudflare, so a lead would still have been emailed. No held-form notices arrived, so most likely no form was sent during the window (inferred: the relay's own log was not readable).

## Root cause

An upstream fiber cut on the provider's side. Power stayed on. Every self-hosted service sits behind one home internet connection, so one cut took every site down together.

## Trigger

The fiber cut at 10:42. All four tunnel connectors on the server (three sites and the backend) logged "no recent network activity" within one second of each other.

## Contributing factors

- The uptime monitor, the push notification service and the internal tools lived on the same server as the sites, so the outage silenced its own alarms.
- No offsite standby copy existed yet, only a test copy from late September with no routes. Cloudflare "Always Online" was on for the C&D Lift site, but it does not act on a dead tunnel's error 1033.
- The watchdog could not tell "internet down" from "tunnel broken". It restarted tunnel connectors with no effect and climbed to strike 53 on four checks.
- The outside uptime monitor was the only alert that got out, and the tunnel health alert covered only one of the two Cloudflare accounts.
- Nobody was home to set up a stopgap, and no status notice went to the client before the client saw the error page.

## Detection

- 10:43 and 10:44: the outside uptime monitor emailed Down alerts for the business site and the C&D Lift site.
- The alerts running on the home server could not get out.
- 11:08: work on the outage started remotely; the internal tools were unreachable.
- 13:58: the client sent a photo of the C&D Lift site showing Cloudflare error 1033.

## Resolution and recovery

- Service came back on its own when the line returned: tunnels re-registered at 15:33, the tunnel health alert mailed "Healthy" at 15:34, and the watchdog saw HTTP 200 at 15:38.
- Same evening, a standby copy went live on Cloudflare's edge for the business site and the C&D Lift site. For GET and HEAD requests it serves a stored copy of the site when the origin returns 502, 503, 504, 520 to 527 or 530, throws an error, or sends no headers within 8 seconds. Form posts always go to the origin.
- Standby checks before going live: 75 of 75 local tests passed, and the stored copy matched the live site file for file (128 of 128).
- Real failover test on the business site: its tunnel was stopped on purpose, the copy answered on the first check, and the origin was serving again 3 seconds after the tunnel was started. The tunnel alert fired Down, then Healthy.
- The client was told at 18:47 that the site now has an automatic backup copy.

## Action items

Status as of 2026-11-12, the postmortem's last update. The WAN check line was re-checked against the watchdog log on 2026-11-30.

| Item | Type | Status |
| --- | --- | --- |
| C&D Lift standby copy live | Mitigate | Done 11/11 16:53 |
| Business site standby copy live, with a real tunnel-stop test | Mitigate | Done 11/11 17:18 |
| Nightly standby copy sync, with an alert if the copy is over 7 days old | Prevent | Done 11/11 |
| Watchdog counts a standby-copy answer as "down" | Detect | Done 11/11 16:53 |
| Watchdog WAN check: no tunnel restarts while the internet is down | Prevent | Done 11/12 09:19. Fired once as of the watchdog log read 2026-11-30: 11/13 09:18 to 09:23, with no tunnel restarts |
| Cloudflare tunnel health alert, first account | Detect | Done 11/11 about 11:30 |
| Real tunnel-stop test of the C&D Lift standby | Verify | Open, needs a quiet window |
| Standby copy sync inside every site deploy | Prevent | Open |
| Tunnel health alert in every Cloudflare account | Detect | Open |
| Uptime check from outside the house that reads the standby header | Detect | Open |
| Fallback email for new-lead alerts from the form relay | Detect | Open |
| Automatic cellular backup internet for the server | Prevent | Open |
| UPS with a data port | Prevent | Open |
| Client notified | Communicate | Done 11/11 18:47 |

## Lessons learned

What went well:
- The host, the containers and the backups were never at risk, and everything recovered by itself when the line came back.
- The standby copy was built, tested and live the same evening.
- The form relay runs off the server, so the lead path did not depend on the home connection.

What went wrong:
- One home connection is a single point of failure for every site.
- Alerting shared a failure domain with the services it watched.
- Restart-based self-healing does nothing useful when the fault is upstream, and it hides the real cause in the log.

Where luck helped:
- No payment events, and most likely no form submissions, fell inside the window.

## Timeline (Central, 2026-11-11 unless noted)

| Time | Event |
| --- | --- |
| 10:42 | All four tunnel connectors log "no recent network activity" within one second. Internet down. |
| 10:43 | Outside uptime monitor emails Down for the business site. |
| 10:44 | Outside uptime monitor emails Down for the C&D Lift site. |
| 10:46 | In-house uptime monitor shows all 5 of its monitors down. |
| 10:48 | Watchdog sees no answer from every site check; restarts tunnel connectors twice per container and climbs toward strike 53. |
| 11:08 | Work on the outage starts remotely; internal tools unreachable. |
| About 11:30 | Cloudflare tunnel health alert set up for all tunnels in the first account. |
| 13:58 | Client sends a photo of the error 1033 page. |
| About 14:16 | Client told the cause and that a fix is coming that night. |
| 15:33 | Tunnels re-register. |
| 15:34 | Tunnel health alert mails "Healthy"; outside uptime monitor emails Up for the C&D Lift site. |
| 15:38 | Watchdog sees HTTP 200 again; outside uptime monitor emails Up for the business site. |
| 16:53 | C&D Lift standby copy live; watchdog patched to count a copy answer as down. |
| 17:18 | Business site standby live; real tunnel-stop test passes. |
| 18:47 | Client told the site now has an automatic backup copy. |
| 11/12 09:19 | Watchdog WAN check live. |
| 11/12 11:58 | Last recovery checks closed (alerts, forms, payments). |

## Related

- Runbook: [Sites are down](../runbooks/sites-down.md)
- Decision: [Cloudflare Tunnel instead of open ports](../decisions/0005-cloudflare-tunnel.md)
- Decision: [Self-healing watchdog](../decisions/0007-watchdog.md)
