# Master — who-complains

**Preset:** Professional — LinkedIn **personal profile** (no pageId) + Instagram @mzsnetworks
**Date:** 2027-01-16
**Thesis:** The dependency that breaks a cutover is the unlisted one, and interviews, flow data and documentation miss monthly jobs, partner access and forgotten pollers. Remove the old path deliberately before cutover — reversible in seconds, announced, long enough to catch slow consumers — and record what breaks. That is the real dependency list.
**Pillar:** Brownfield Engineering
**Source:** ideas-2026-10-18 #19
**Stats:** none. Judgment and field practice only; any counts or times in the copy are illustrative.
**Adjacency:** `decommissioning-is-a-project` (Dec 13) covers passive checks (counters, flows, references) before removal; this is the active removal test before a cutover.

---

Before a cutover, the dependency that hurts you is the one with no owner. The fastest way I know to find it is to take the thing away in a test and see who complains.

Every migration has an inventory: the systems, flows and applications known to use the old path. It is never complete. Somewhere there is a batch job, a monitoring poller, a vendor's remote access or a license check that uses the thing you are about to move, and nobody listed it, because nobody remembers it.

Interviews won't find it. Flow data helps, but it misses anything that runs monthly or quarterly. Documentation won't find it, by definition.

So, carefully, you remove it on purpose before the cutover removes it by accident.

Pick a window that is quiet but representative. Shut the old interface, block the old address, or withdraw the route: something you can reverse in seconds. Announce it in advance, widely, with the exact time it will be restored. Then wait, and log everything that breaks or starts retrying.

What comes back is your real dependency list. The job that fails at 2am. The partner who emails asking what happened. The dashboard that goes quietly blank.

Two rules keep it safe. The removal must be instantly reversible, with the person who can reverse it watching. And the window has to be long enough to catch the slow consumers, or you only find the noisy ones.

It feels reckless. It is far less reckless than finding the same dependency during the cutover, with no way back.

What would you find if you switched off your oldest path for an hour?
