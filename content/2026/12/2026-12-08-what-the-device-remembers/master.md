# Master — what-the-device-remembers

**Preset:** Professional — LinkedIn **personal profile** (no pageId) + Instagram @mzsnetworks
**Date:** 2026-12-08
**Thesis:** An ISSU that fails on a healthy, redundant device usually fails on accumulated operational state the procedure assumes is clean, such as residue from earlier incomplete install attempts. Health and redundancy checks read the running system; the upgrade depends on the history underneath it. Green health means running, not ready.
**Pillar:** Brownfield Engineering
**Source:** ideas-2026-07-08 #2
**Stats:** none. Judgment and practice only; any counts in the copy are illustrative.
**Supersedes:** `content/2026/06/2026-06-24-operational-state`, the same war story (rules/VOICE.md) written in June as the README's worked example and never published. That folder stays as the README example; this is the publishable version, written fresh to the current length bands.

---

Two supervisors. Full redundancy. Every health check green. The ISSU still refused to run.

Nothing in that sentence was false. It was describing the wrong layer.

In-service upgrades rarely fail because someone skipped a step. They fail because the procedure assumes the device is in a clean state, and a device that has lived through years of maintenance windows rarely is.

This one had history. Somewhere in its past, an earlier install attempt had stopped partway and left residue behind. Not in the running configuration. Not in anything redundancy status reports. In the upgrade machinery's own record of what it had already tried.

Health checks read the running system. Redundancy status reads the running system. An in-service upgrade depends on more than the running system. It depends on the accumulated state underneath it, and nothing on the dashboard points there.

That is the part of brownfield work nobody puts in the plan. A new box has no history to contradict you. A ten-year-old production device carries the leftovers of every change window it has survived, and almost all of it is invisible until the one operation that depends on it fails.

The fix was not a better procedure. It was working out what the device still remembered from upgrades that never finished, and clearing that before trying again.

I read pre-upgrade checks differently since. Green health tells me the device is running. It does not tell me the device is ready. Before an in-service upgrade, I look for evidence of earlier attempts, not only for current faults.

Configuration tells you what a device should do. Logs tell you what it did. Operational state tells you what it still remembers.

What is the last healthy device that lied to you?
