# 0004: One container per website

| Field | Value |
| --- | --- |
| Date | March 2026 (the first client site, C&D Lift, ran in its own container by 2026-03-26) |
| Status | Current |

## Context

The same host runs client websites, my own business site, internal tools and home services.

## Decision

Every website gets its own Linux container, cloned from a template, with its own web server, its own tunnel connector, its own firewall rules, and its own place in the nightly backup and the weekly restore drill.

## Options weighed

Not recorded beyond the choice itself.

## Why

- One site breaking, or being compromised, cannot touch the others.
- Each site container's firewall allows only SSH in from the home network and blocks traffic out to the home network except the gateway (read on the host 2026-11-26).
- A site can be restored, rebooted or patched on its own.

## Tradeoffs

More containers to patch and watch. That is handled with automation: automatic security updates, the watchdog's target list, a provisioning script and a [checklist](../runbooks/add-client-site-container.md). The [2026-07-14 incident](../incidents/2026-07-14-silent-container-outage.md) showed what happens when one container misses a safeguard.
