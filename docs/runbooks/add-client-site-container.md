# Runbook: add a client site container

| Field | Value |
| --- | --- |
| Purpose | Give a new client website its own container, with the same safeguards as every other site |

Values in angle brackets are placeholders. Steps 1 to 8 run from one provisioning script on the host; the rest are by hand.

## When to use

A client site is built, approved, and the client has agreed to go live.

## Prerequisites

- A free container ID: `<NEW_CTID>`.
- A free static address on the network, checked unused: `<NEW_IP>`.
- A short hostname (lowercase letters, digits and hyphens): `<NEW_HOSTNAME>`.
- Access to the client's DNS in Cloudflare, to add the tunnel's public hostname.

## Steps

1. **Clone the site template** into `<NEW_CTID>` with the new hostname. The template already has the web server set up.
2. **Set start on boot.** Without it, the container stays off after every host restart until someone notices (see the [2026-07-14 incident](../incidents/2026-07-14-silent-container-outage.md)).
3. **Set the network** to `<NEW_IP>` and the gateway, start it, and check it reaches the gateway.
4. **Set a random root password** and save it straight into the password manager. It is never written anywhere else.
5. **Add the admin SSH public keys** and switch SSH to key-only:

        PermitRootLogin prohibit-password
        PasswordAuthentication no
        KbdInteractiveAuthentication no

   Run `sshd -t` before reloading.
6. **Add the site's own 404 page** to the web server config, run `nginx -t`, and reload.
7. **Add the container to the nightly backup job,** and check it shows up in the job.
8. **Add the container to the watchdog's target list,** so a stopped container or one with no network gets recovered like every other site.
9. **Turn on automatic security updates.** The template has none, so a clone has none until this step.
10. **Turn on the container firewall:** from the home network, allow only SSH; to the home network, block everything except the gateway.
11. **Deploy the site files** into the web root and set the server name to the client's domain.
12. **Publish it through the tunnel:** add the client's domain as a public hostname pointing at the new container. No router port is opened.
13. **Add the site URL to the watchdog** and **add an uptime monitor** so a down alert reaches a phone.
14. **Run a test restore** once the first nightly backup exists ([restore runbook](restore-container-from-backup.md), Option A).

## Verify

- The site loads on its real domain over HTTPS, from cellular data.
- A made-up page shows the site's own 404.
- `pct config <NEW_CTID>` shows start on boot.
- The container appears in the backup job, the watchdog list and the uptime monitor.
- SSH with a password is refused; SSH with the admin key works.
- The root password is in the password manager and nowhere else.
- The first test restore passed.

## Rollback

Before the site is published (step 12), stop the container and destroy it: `pct stop <NEW_CTID>`, then `pct destroy <NEW_CTID> --purge 1`, and remove it from the backup job and the watchdog list. After publishing, remove the tunnel's public hostname first so visitors get no half-built site.
