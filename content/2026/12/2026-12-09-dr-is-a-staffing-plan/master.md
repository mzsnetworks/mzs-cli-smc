# Master — dr-is-a-staffing-plan

**Preset:** Business (LinkedIn company page + Facebook + Instagram + X, all on the MZS account)
**Date:** 2026-12-09
**Thesis:** DR designs answer the technical question well; recovery time is decided by people — who can reach the site, who holds access, who has actually performed the failover. Procedures quietly assume the engineer who built them. Test the person on call, timed from the page, not the path.
**Pillar:** Enterprise Network Operations
**Source:** ideas-2026-10-18-business #2
**Stats:** none. Judgment and field practice only.
**Adjacency:** `resilience-isnt-redundancy` (Aug 14) argues failover is never tested; this post is about who performs it, not whether the path works.

---

Your DR site is not a technology problem. It is a staffing problem.

Most DR designs we review are sound on paper. Replicated storage, a second circuit, routing that converges, a failover runbook with screenshots. The design question gets answered thoroughly, and it is the easier question.

The harder one is who makes it work. Not in a test on a Tuesday afternoon with the whole team in the room. On the night it is needed.

Who drives to the recovery site, and how long does that take at 3am in December? Who holds a badge that opens the door, and are they on the same leave calendar as everyone else? Who has the credentials for the console there, and when were they last used? Who on the on-call rotation has actually performed the failover, rather than read about it?

Those questions sound administrative. They decide the recovery time. A runbook that assumes a specific engineer has a single point of failure, and it fails on exactly the dates disasters prefer: holidays, weekends, the week two people are out.

The pattern we see most is not a broken design. It is a design that works for one person. The failover was built and tested by the engineer who designed it, and everything about the procedure quietly assumes them.

So test the people, not only the path. Run the next DR exercise with whoever is on call that night, not the person who built it. Have them reach the site, find the console, and fail over from the runbook alone. Time it from the page, not from the moment someone sits at a keyboard.

What you measure that night is your recovery time. The number in the design document is what you hope it is.

Who on tonight's on-call could fail over your network without calling anyone?
