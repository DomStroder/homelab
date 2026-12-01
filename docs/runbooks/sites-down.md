# Runbook: sites are down

| Field | Value |
| --- | --- |
| Purpose | Find out fast whether a site outage is the home internet, the host, or one container, and fix the right thing |
| Last tested | 2026-11-11: standby failover on the business site, tunnel stopped on purpose; the copy answered on the first check |
| Built from | The [2026-11-11 fiber outage](../incidents/2026-11-11-fiber-outage.md) and the [2026-09-05 power loss](../incidents/2026-09-05-host-power-loss.md) |

Values in angle brackets are placeholders.

## When to use

- A client or a monitor reports a site down or showing a Cloudflare error page.
- A tunnel health alert says "Down".

## Prerequisites

- A phone on cellular data (not home Wi-Fi), to see what visitors see.
- Shell on the Proxmox host, from home or over the VPN. If the host cannot be reached at all, start at step 2.

## Steps

1. **Confirm from outside the house.** On cellular data, load the site. Then read the standby header:

        curl -sI https://<SITE_DOMAIN>/ | grep -i <STANDBY_HEADER>

   - `copy`: the origin is unreachable and the standby copy is serving. Visitors see the site. Go to step 2.
   - `origin`: the server is answering. The problem is narrower (one page or one form).
   - An error page with no header: the standby route is missing or failing. That points at Cloudflare, not the house (inferred).

2. **Upstream or local?**
   - If the watchdog's WAN-down marker file exists and its log says `WAN DOWN - no tunnel restarts`, the home internet is out.
   - Every tunnel dropping in the same second also points upstream.
   - If the host itself cannot be reached, treat it as power or upstream until proven otherwise (inferred). Check whether the host is powered on.
   - No marker, and only one site failing: it is that container. Go to step 3.

3. **Match the symptom to the cause.**

   | Symptom | Likely cause | Fix |
   | --- | --- | --- |
   | Every site down, error 1033 or 530, WAN marker present | Home internet down | Wait. The standby copy serves. Do not restart anything (step 4). |
   | Host unreachable, no marker visible | Host off or hung | Power it on. Confirm every container shows running. |
   | One site down after a host boot, container "running" | Container has no working network | From the host: `pct exec <CTID> -- ping -c 3 <GATEWAY>`. If it fails while others pass, `pct reboot <CTID>`. |
   | One site shows a Cloudflare error page, others fine | That container's tunnel connector is down | `pct exec <CTID> -- systemctl status cloudflared`, then restart it. |
   | One site returns 502 or refuses connections | Web server stopped, or disk full | `systemctl status nginx`, `journalctl -u nginx -n 50`, `df -h /`, then restart nginx. |
   | Site answers but serves the wrong thing | DNS or route changed | `dig <SITE_DOMAIN> +short` and check the tunnel's public hostname. |

4. **During an internet outage, do not touch:** tunnel connectors, containers or the host. Tunnels cannot connect without internet, and restarts only add noise. Do not remove the standby routes and do not start a failover test.

5. **Confirm recovery.**
   - The tunnel health alert mails "Healthy".
   - The watchdog logs `WAN back` and removes the marker.
   - The standby header reads `origin` again (the 2026-11-11 test flipped back in 3 seconds; allow up to about 2 minutes).
   - The uptime monitor shows every monitor up.
   - Then check that timers caught up, that no form submissions were held, and that no payment webhooks are waiting.

6. **Tell the affected client early,** before they find it: what happened, that the backup copy is serving, and when full service is expected. Send a short all-clear when it is back.

## Verify

- Every public site answers 200 from cellular data, and the standby header reads `origin`.
- The watchdog's last cycle is clean.

## Rollback

Every step here is a read, a wait, or a single service or container restart. If a restart makes a container worse, restore it with the [restore runbook](restore-container-from-backup.md).

## What the standby copy covers

For GET and HEAD it serves a stored copy when the origin returns 502, 503, 504, 520 to 527 or 530, throws an error, or sends no headers within 8 seconds. Form posts always go to the origin; the contact form relay runs on Cloudflare, so leads still arrive. It does not cover client intake, the client portal or the internal tools.
