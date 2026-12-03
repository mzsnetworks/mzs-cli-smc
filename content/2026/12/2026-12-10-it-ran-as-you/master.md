# Master — it-ran-as-you

**Preset:** Professional — LinkedIn **personal profile** (no pageId) + Instagram @mzsnetworks
**Date:** 2026-12-10
**Thesis:** Inherited automation usually authenticates as the engineer who wrote it, so the leaver process silently breaks it and the audit trail attributes its changes to a person. Identity is the part of automation nobody designs. Give each job its own scoped, vaulted, rotated identity; any scheduled job logged in as a person is that person on a timer.
**Pillar:** Network Automation
**Source:** ideas-2026-10-18 #14
**Stats:** none. Judgment and practice only; any counts in the copy are illustrative.
**Replaces:** ideas-2026-07-08 #13 (CI for network configs), retired 2026-12-02 because `ci-cd-continuous-confidence` (Jul 8) already argues the limits of lint and dry-run diffs. **Distinct from** `the-device-nobody-can-log-into` (Oct 9), which is about humans locked out of a device; this is about automation that only works while a person's account exists.

---

Most network automation I inherit has the same hidden dependency. It runs as the person who wrote it.

The logic is fine. The script is fine. It authenticates with an engineer's own account, from that engineer's jump host, with an SSH key in their home directory and a token they generated one afternoon to get it working. It runs for years, because that engineer is there for years.

Then they move teams. Their account gets disabled, as it should, and every job that borrowed their identity fails that night. Nobody connects the failure to the leaver process, because nobody knew the scripts were using a person.

Credentials are the part of automation nobody designs. The logic gets reviewed. Error handling sometimes gets reviewed. Whose identity the job runs under is decided by whoever was at the keyboard when it first worked, and it is never revisited.

It hides a second problem too. When a job runs as a person, every change it makes is logged as that person. The audit trail says an engineer changed forty devices at 3am. They were asleep. The record is accurate and useless.

The fix is not complicated, and it gets skipped because the script already works. Give automation its own identity. A service account per job or per function, scoped to what that job actually touches, with credentials in a vault instead of a file someone can copy. Rotate them on a schedule that does not wait for somebody to leave.

The check I run on an inherited estate takes an hour. List every scheduled job and the account it authenticates as.

Any line with a person's name on it is not automation. It is that person, running on a timer.

Whose account is your automation logged in as?
