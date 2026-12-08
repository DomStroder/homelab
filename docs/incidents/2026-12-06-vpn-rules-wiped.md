# Incident: the monthly update window wiped my VPN's firewall rules

| Field | Value |
| --- | --- |
| Date | 2026-12-06 |
| Duration | 08:04 to 17:47 Central, about 9 hours 43 minutes |
| Status | Resolved. The prevention is live; its first real run is the window on 2027-01-03. |
| Format | Blameless postmortem |

## Summary

The monthly update window now checks my VPN's firewall rules after every container update, restarts the VPN service once if they are gone, and flags the run "needs a look" if they still are. That check exists because of this incident. On 2026-12-06 the window upgraded the firewall package inside the VPN container, which restarted the container's firewall service at 08:04. That restart cleared every firewall rule, including the ones the VPN service had added, so remote access through that container stopped working. The VPN service itself kept running, and the window's report listed the container as updated with nothing wrong. A snapshot was taken and the VPN service restarted at 17:47, which put the rules back.

## Impact

- Remote access through the VPN container (admin from a phone or laptop) did not work from 08:04 to 17:47.
- Websites do not use the VPN; they go out through their own Cloudflare tunnels, so they were not part of this.
- No data was lost. The host stayed up the whole time (up since 2026-11-10).

## Root cause

The container's firewall config starts with `flush ruleset`, so any restart of the firewall service clears every rule in it. The VPN service adds its own rules at startup through `iptables`, which on this container writes into the same nftables ruleset. When the firewall service restarted, those rules were cleared, and the VPN service does not add them back until it is restarted.

## Trigger

The monthly window's package upgrade in the VPN container (08:03:58 to 08:04:03) included the nftables package, which restarted the firewall service at 08:04:00.

## Contributing factors

- The VPN service stayed running, and its log shows it still talking to its control server through the day, so anything that only asks "is the service running" saw nothing wrong.
- The window's check for these containers compares failed services before and after the upgrade. Nothing failed, so the container was reported as updated.
- No check looked for the VPN's firewall rules themselves.

## Detection

My scheduled morning check caught the symptom at 08:18, about 14 minutes after the break: it reported that my PC could not reach my server on the house network. The cause was found that evening at 17:11, when the VPN container turned out to have no forwarding rules at all. The update window's own report that morning listed the VPN container as updated (its "needs a look" flag that day came from a different container's failed upgrade), so the symptom check caught it and the window did not.

## Resolution and recovery

- 17:47: snapshot of the VPN container taken before any change.
- 17:47:10 to 17:47:16: VPN service restarted; it came back up and the rules were back. Remote access answered again from both a PC and a phone.
- Later check, 2026-12-08: the VPN service is active and its rules are present (16 matching lines in the container's firewall).

Prevention, added to the window on 2026-12-07:
- After each non Docker container's update, the window checks whether the VPN service runs there. If it does, it counts the VPN's rules in the firewall.
- If the count is zero, it restarts the VPN service once, waits 15 seconds, and counts again.
- If the rules came back, the result is logged in the run's report. If they are still gone, the run is marked as a problem and the push is titled "needs a look".
- In the window's test mode it only reports the count and changes nothing.
- The old script was kept as a backup. The new check was tested against a stand in for the container command (a stub) before it went live. It has not run on a real update yet.

## Action items

| Item | Type | Status |
| --- | --- | --- |
| Restore the VPN rules with a service restart, snapshot first | Fix | Done 2026-12-06 17:47 |
| Window checks for the VPN's rules after every container update and restarts the service once if they are gone | Prevent | Done 2026-12-07 |
| Window flags "needs a look" if the rules are still gone after the restart | Detect | Done 2026-12-07 |
| First real run of the new check | Verify | Open, window on 2027-01-03 |

## Lessons learned

- A running service is not the same as a working one. Here the service was up all day with the rules it needs gone.
- A firewall restart clears rules that other programs add while they run. After an update that can restart the firewall, check those rules, not just the service.
- An update's health check has to test what the service is for. "No failed services" missed this completely.

## Timeline (Central, 2026-12-06 unless noted)

| Time | Event |
| --- | --- |
| 08:00 | Monthly maintenance window starts. |
| 08:03:58 to 08:04:03 | Package upgrade in the VPN container, including the nftables package. |
| 08:04:00 | Firewall service restarts inside the container; the VPN's rules are cleared. |
| 08:05 | Window finishes; its report lists the VPN container as updated. |
| 17:47 | Snapshot taken, then the VPN service restarted. Rules back; remote access answers from a PC and a phone. |
| 12/07 | Rule check and one time restart added to the window, tested with a stub. |
| 2027-01-03 08:00 | Next window, the first real run of the new check. |

## Related

- Runbook: [Hypervisor patch window](../runbooks/hypervisor-patch-window.md)
- Incident: [Unclean power-off of the hypervisor host](2026-09-05-host-power-loss.md) (the same lesson: "running" is not "serving")
