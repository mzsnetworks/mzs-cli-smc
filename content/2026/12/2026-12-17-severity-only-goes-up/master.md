# Master — severity-only-goes-up

**Preset:** Professional — LinkedIn **personal profile** (no pageId) + Instagram @mzsnetworks
**Date:** 2026-12-17
**Thesis:** Severity is set before impact is known, and cautiously high; it is almost never lowered because lowering feels like a risky claim. So severity inflates, and responders learn top-level pages usually aren't — the same decay as noisy alerts. Treat severity as a hypothesis with a scheduled restatement, and make lowering it a normal step.
**Pillar:** Lessons from Production
**Source:** ideas-2026-10-18 #36
**Stats:** none. Judgment and field practice only; any counts or times in the copy are illustrative.
**Replaces:** ideas-2026-07-08 #10 (AI copilots are fastest at being confidently wrong), retired 2026-12-02: it would be the third post on that argument after `llm-config-operationally-wrong` (Sep 24) and `im-the-one-who-signs-it` (Nov 12). **Adjacency:** `i-dont-know-yet` (Nov 14) is about progress language during an incident; this is about the severity label.

---

Severity gets assigned in the first minutes of an incident, before anyone knows the impact. And it almost never comes back down.

That is not anyone's fault. Someone has to decide how loud to be before the facts are in, and the cautious choice is to be loud. Paging too many people is recoverable. Paging too few is a career conversation.

The problem is what happens next. Twenty minutes in, the picture is clearer. The outage affects one building, not the campus. There is a workaround. The system everyone was worried about was never involved. And the incident stays at the top severity, with the bridge call, the executive updates and the full response still attached.

Nobody lowers it, because lowering severity feels like a claim that can be wrong in the dangerous direction. Raising it is safe. Lowering it is a bet.

So severity drifts upward over the year. Every incident looks critical in the record. The people paged at the top level learn that most top-level pages are not, and they start responding accordingly. It is the same decay that ruins alerts, applied to people.

What I would rather see is severity treated as a hypothesis with a review time. Assign it fast and loud, as now. Then, at a fixed point, say thirty minutes in, the incident lead restates it against what is now known, out loud, and either confirms it or lowers it. Lowering it becomes a normal step in the process, not an admission.

The goal is not fewer serious incidents. It is a severity scale people still believe.

When did you last see an incident's severity lowered while it was still open?
