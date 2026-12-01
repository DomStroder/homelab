# 0006: Encrypted offsite backups, proven by restore

| Field | Value |
| --- | --- |
| Date | 2026-07-27 (photos offsite), 2026-10-16 (container copies encrypted), 2026-11-26 (container copies moved to Google Drive) |
| Status | Current |

## Context

The host holds client sites, business data and family photos on one disk in one house. A disk failure, theft or fire would take all of it unless copies live somewhere else, and a copy is only worth something if it restores. I started testing backups because it was a skill I was learning for data center work. Now I do it because I want my data safe even if something goes wrong.

## Decision

Three copies, all checked:
1. A full backup of every container each night at 02:00, on the host. Since 2026-10-30 the host keeps only the latest night, so every night fits on its disk; history lives in the other two copies.
2. A copy on an external drive at 04:00, kept 14 days (cut from 30 on 2026-08-27, when the drive filled).
3. An encrypted copy offsite, kept 30 nights. The container backups go to Google Drive; the photo library and the backend's own nightly archive go to Cloudflare R2. Every offsite copy is encrypted with rclone crypt before it leaves the house (names and contents).

Checks on top: a freshness check after every offsite push, a daily dead-man alert if the push or the restore drill did not run, and a weekly restore drill ([runbook](../runbooks/restore-container-from-backup.md)).

## Options weighed

For where the container copies live (compared 2026-11-18):
- Everything on R2: storage cost was rising as the nightly backups grew.
- Container copies on Google Drive, photos and the backend archive on R2. Chosen.
- Everything on Google Drive: cheapest, but one provider for everything.

## Why

- Google Drive storage was already paid for under an existing 2 TB plan.
- Keeping the photos on R2 keeps the one irreplaceable set with a second provider.
- The move was proven before the switch: all 13 container backups uploaded (30.7 GiB), `rclone cryptcheck` found 0 differences on 26 files, and one backup pulled back from the Drive matched its original sha256.

## History

- 2026-07-27: the photo library's offsite push to Google Drive had moved zero bytes (see the [incident](../incidents/2026-07-27-photo-offsite-silent-failure.md)). Photos moved to R2; first full copy 20,436 of 20,436 files.
- 2026-10-16: container offsite copies switched to encrypted. The old unencrypted copies were deleted on 2026-10-20.
- 2026-11-26: container copies moved from R2 to Google Drive, same encryption keys. A daily prune keeps 30 nights and refuses to run unless the last push was clean.
