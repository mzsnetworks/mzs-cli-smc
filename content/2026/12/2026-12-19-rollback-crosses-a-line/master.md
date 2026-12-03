# Master — rollback-crosses-a-line

**Preset:** Professional — LinkedIn **personal profile** (no pageId) + Instagram @mzsnetworks
**Date:** 2026-12-19
**Thesis:** Rollback sections cover what lives in configuration, but most real changes contain a one-way step — consumed licenses, format-converting upgrades, registered serials, migrated data, regenerated keys. Find the point of no return, make it its own step with a go/no-go, and decide the after-this-point answer (usually fix forward) during review.
**Pillar:** Brownfield Engineering
**Source:** ideas-2026-10-18 #18
**Stats:** none. Judgment and field practice only; any counts or times in the copy are illustrative.
**Adjacency:** the Marketing post `rollback-is-an-acceptance-criterion` (Nov 9, same LinkedIn profile) argues a rollback nobody has run is not a plan; this one argues a rollback that crosses a one-way step cannot be run at all. Wording deliberately avoids the 'plan at 2pm, execute at 2am' line from `change-window-checklist` (Aug 12).

---

A rollback plan that crosses an irreversible step is not a rollback plan. It is a hope with a heading.

Most change records I read have a rollback section, and most of them say some version of "revert the configuration." That covers the part of the change that lives in configuration. It does not cover the steps that cannot be undone, and almost every real change has at least one.

The usual ones:

A license that gets consumed or moved to new hardware and cannot simply be moved back.
A software upgrade that converts a configuration or database format the old version cannot read.
A serial number registered against a support contract, a cloud controller or a vendor portal.
Data that is migrated, re-keyed or deleted on the old side.
A certificate, key or trust relationship regenerated on the new side and already pushed to clients.

Each one is a one-way door. Before it, the rollback works. After it, "revert" means something else entirely, and usually something nobody planned.

So the first job when I review a change is not reading the rollback. It is finding the point of no return. Mark it in the plan as its own step, with a go or no-go decision in front of it, and a separate answer to the question of what happens if things fail after that point. The answer is often "fix forward," which is fine, as long as it was decided in the review and not discovered in the window.

A change has two rollback plans: one before the irreversible step, and one after it. Most records only have the first.

Where is the point of no return in your next change?
