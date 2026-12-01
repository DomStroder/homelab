# Incident: photo library offsite copy failing while its health check showed green

| Field | Value |
| --- | --- |
| Date found | 2026-07-27 |
| Duration | Every offsite run from setup until the fix on 2026-07-27 |
| Status | Resolved |
| Format | Blameless postmortem |

## Summary

The self-hosted photo library's offsite push had never completed. Its last run took about 7 hours (25,207 seconds), moved 0 files and 0 bytes, and exited with code 1, while the system health check reported it green. The library had been left out of the nightly container backups on 2026-07-23 by design, because the offsite push was meant to cover it. So the photos existed in one place only: the container's own disk. The destination was moved the same night and the first full copy completed with every file.

## Impact

- About 39 GiB of family photos, roughly four years, had a single copy on one disk.
- No data was lost.

## Root cause

rclone failed in its listing phase against Google Drive with `rateLimitExceeded`. The quota being exceeded belonged to rclone's shared default OAuth client, a pool used by every rclone user, not to the account's own Drive quota. No client-side rate tuning (`--tpslimit` or pacer settings) can fix a global limit outside the account's control.

## Trigger

Every scheduled offsite run hit the same shared quota during listing.

## Contributing factors

- The health check called the job green even though the last run moved zero bytes and exited 1.
- The photo library was removed from the container backups before the offsite copy had been proven.
- The rclone build in that container dated from October 2022.

## Detection

Manual, during a full audit of every system on 2026-07-27 (544 items). The job's own result file showed 0 files, 0 bytes, exit code 1.

## Resolution and recovery

- Destination moved from Google Drive to Cloudflare R2, which has no per-minute query quota. The same encryption key was kept, so one key opens both copies.
- The roughly 39 GiB already on Drive was left in place as a second offsite copy. Nothing was deleted.
- The first R2 push moved 1,809 objects (5.821 GiB) in its first 25 minutes. Drive had moved 0 bytes in 7 hours from the same source.
- A `501 NotImplemented` error appeared mid-run: R2 does not support object versioning, so rclone's post-upload check failed and it re-uploaded every file. A first fix attempt (an ACL setting) did not change it. Capturing the HTTP traffic showed the real cause, and `no_head = true` fixed it.
- Final result: 20,436 of 20,436 files, exit 0, 2 hours 48 minutes.
- The health check now reports the offsite object count and size against the library size: 38.9 GiB and 20,436 objects offsite, 100 percent of the 39.0 GiB library.

## Action items

| Item | Type | Status |
| --- | --- | --- |
| Move the photo offsite copy to R2 | Fix | Done 2026-07-27 |
| Health check compares objects and bytes offsite to the library, not just "job ran" | Detect | Done 2026-07-27 |
| Keep the old Drive copy as a second offsite copy | Mitigate | Done 2026-07-27 |
| Update the outdated rclone build in that container | Prevent | Open |

Later check, 2026-11-18: the latest photo push exited 0, with 37,095 files and 108.0 GB offsite.

## Lessons learned

- A backup is not done until a check confirms the bytes landed.
- A health check has to read the result (exit code, files, bytes), not whether the job ran.
- Before removing a dataset from one backup path, prove the replacement path holds a full copy.
- When a fix guess does not work, capture the actual traffic before trying a second guess.

## Timeline

| Date and time (Central) | Event |
| --- | --- |
| 2026-07-23 | Photo library excluded from the nightly container backups, by design, in favor of the offsite push. |
| 2026-07-27 evening | Audit finds the last offsite run moved 0 bytes in 7 hours and exited 1. Root cause traced to the shared OAuth quota. |
| 2026-07-27 20:51 | First push to R2 starts. |
| About 21:16 | 1,809 objects and 5.821 GiB copied. |
| Same night | Full copy complete: 20,436 of 20,436 files, exit 0, 2 h 48 min. Health check updated. |

## Related

- Decision: [Encrypted offsite backups](../decisions/0006-offsite-backups.md)
