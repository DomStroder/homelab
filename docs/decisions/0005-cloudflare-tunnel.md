# 0005: Cloudflare Tunnel instead of open router ports

| Field | Value |
| --- | --- |
| Date | March 2026 (the C&D Lift site was live through a temporary tunnel address by 2026-03-26) |
| Status | Current |

## Context

The websites have to be reachable from the internet, and the server sits on a home connection.

## Decision

Publish every website through Cloudflare Tunnel, with one tunnel connector inside each site container. No router port is forwarded for any website. The router's settings were read on 2026-11-27: its only port forwards are for the game server.

## Options weighed

- A reverse proxy container (Nginx Proxy Manager), proposed in a 2026-03-26 plan.
- Cloudflare Tunnel. Chosen.

## Why

- No inbound port is open for any site, so visitors never connect straight to the home network.
- Each site has its own tunnel, matching [one container per site](0004-one-container-per-site.md).

## Tradeoffs

The sites still depend on the home internet connection. The [2026-11-11 fiber outage](../incidents/2026-11-11-fiber-outage.md) took every site down at once. The fix kept the tunnel design and added a standby copy of the business sites on Cloudflare's edge that answers when the origin cannot.
