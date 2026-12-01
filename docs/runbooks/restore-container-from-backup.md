# Runbook: restore a container from backup

| Field | Value |
| --- | --- |
| Purpose | Bring a container back from its nightly backup, or prove a backup restores before it is needed |
| Last tested | 2026-11-28, automated weekly drill, Option A: PASS (C&D Lift site, 7 of 7 pages, 30 seconds). Hand run 2026-11-26: PASS (business site, 6 of 6 pages, 30 seconds). |
| Option B | Not yet run for real on this host |

Values in angle brackets are placeholders.

## When to use

- Option A, test restore: on a schedule, or any time a backup needs proving. The live container keeps running.
- Option B, real restore: a container is broken, deleted or compromised and has to come back from the last good backup.

## Prerequisites

- Shell on the Proxmox host as root.
- The ID of the container to restore: `<CTID>`.
- For a test restore, a spare ID not used by any container: `<SPARE_ID>`.
- The thin pool under 85 percent full. The automated drill refuses to run above that.
- No backup job running. Wait for the nightly job to finish.

## Steps, Option A: test restore

1. Find the newest backup for the container:

        ls -t <BACKUP_DIR>/vzdump-lxc-<CTID>-*.tar.zst | head -1

   If it is more than about a day old, stop and find out why the nightly backup did not run.

2. Restore it into the spare ID:

        pct restore <SPARE_ID> <BACKUP_FILE> --storage <STORAGE> --unique 1

3. Remove its network before it starts. A copy with the same address and tunnel as the live site would fight the live site.

        pct set <SPARE_ID> --delete net0 --onboot 0
        pct config <SPARE_ID> | grep '^net'     # must print nothing

4. Start it and check the site inside it:

        pct start <SPARE_ID>
        pct exec <SPARE_ID> -- nginx -t
        pct exec <SPARE_ID> -- nginx            # start by hand: with no network, systemd waits forever
        pct exec <SPARE_ID> -- curl -s -o /dev/null -w '%{http_code}\n' -H 'Host: <SITE_HOST>' http://localhost/<PAGE>

5. Compare the copy's web root to the live one. File count and bytes should match, or be close if the site was deployed after the backup.

6. Destroy the copy and confirm nothing is left:

        pct stop <SPARE_ID>
        pct destroy <SPARE_ID> --purge 1
        pct status <SPARE_ID>                   # should say it does not exist

## Steps, Option B: real restore

1. Stop the broken container: `pct stop <CTID>`.
2. If it still exists, snapshot or back it up as it is, in case the restore goes wrong.
3. Restore the newest good backup over it:

        pct restore <CTID> <BACKUP_FILE> --storage <STORAGE> --force 1

4. Start it: `pct start <CTID>`. The network is present, so services start on their own.

## Verify

- Option A: every listed page answers 200, a made-up page answers the site's own 404, and the bytes served equal the file on disk. `pct status <SPARE_ID>` says the copy no longer exists.
- Option B: the site loads from outside the house (home page, inner pages, contact form), the uptime monitor shows it up, and the container is still in the nightly backup job and the watchdog list.

## Rollback

- Option A changes nothing live. If the copy will not destroy, stop it and leave it for a manual look; the drill counts a copy left behind as a failure.
- Option B: if the restored container is worse than before, restore the snapshot or backup taken in step 2.

## How it is automated

- A weekly drill runs Option A every Saturday at 03:00, rotating through the three client and business sites by week. It alerts only on a failure and writes a PASS or FAIL verdict with a history line for every run.
- Gates: one drill at a time (a lock), the spare ID must not exist, the thin pool must be under 85 percent, it waits for the nightly backup, and it never starts a copy that has a network line.
- A daily dead-man check alerts if the last drill result is older than 8 days.
- A monthly drill on the first Saturday restores the password vault the same way and runs a database integrity check.

## Lessons from running it

- A restore that has never been tested is a hope, not a backup.
- Test the test. The drill failed on 2026-10-24 and again on 2026-11-14 because one page on its check list had been retired and now answered 301. The backup itself restored both times. The check list was corrected on 2026-11-17, and the corrected drill passed on that site on 2026-11-26.
