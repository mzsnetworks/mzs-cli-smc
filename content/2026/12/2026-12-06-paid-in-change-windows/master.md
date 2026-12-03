# Master — paid-in-change-windows

**Preset:** Business (LinkedIn company page + Facebook + Instagram + X, all on the MZS account)
**Date:** 2026-12-06
**Thesis:** Debt conversations price the principal (the rebuild), which is large, so they stall. The interest is the extra time, steps and risk every change pays to work around what is already there — it compounds, because each workaround becomes something the next change works around. Counting it from change records turns a modernization argument into an operating cost.
**Pillar:** Brownfield Engineering
**Source:** ideas-2026-10-18-business #16
**Stats:** none. Judgment and field practice only; the window durations are illustrative, not measured.
**Adjacency:** Business Dec 13 (`#31`, emergency changes are deferred planned changes) argues about deferral; this post stays on the per-change cost of what already exists and avoids the word "defer".

---

Technical debt has an interest rate. You pay it in change windows.

Most debt conversations price the principal: what it would cost to replace the platform, redo the design, clean up the exceptions. That number is large, so the conversation ends.

The interest is smaller, and it never stops. It is every change that takes longer because of what is already there.

The VLAN change that needs a separate procedure for the three sites still on the old template. The upgrade that waits on the one device nobody wants to reboot. The pre-check that runs twice because one switch pair reports state differently. The rollback plan with an extra page for the exception.

None of that appears as debt in any report. It appears as a ninety-minute window that needed three hours, a change moved from Tuesday to Saturday, an engineer on a bridge call explaining the exception again.

And it compounds. Each workaround is written to get one change through, and the next change has to work around the workaround. Most estates we assess are not slowed by one bad decision. They are slowed by the procedures that grew around it.

This is also why the principal never gets approved. Finance hears "rebuild the WAN edge" and sees a project with a price. Nobody shows them the interest, because nobody counts it.

So count it. For the next ten change windows, record how much of each one went to steps that exist only because of an old decision. Not estimated. Taken from the change record.

That number is your interest rate. It turns a modernization argument into an operating cost, and operating costs get decided.

How much of your last change window went to work that exists only because of the past?
