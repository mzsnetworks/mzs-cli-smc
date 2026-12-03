# Master — same-evidence-two-answers

**Preset:** Professional — LinkedIn **personal profile** (no pageId) + Instagram @mzsnetworks
**Date:** 2027-01-12
**Thesis:** When two engineers read the same evidence differently, settling it by seniority hides the cases where seniority is wrong and teaches juniors to stop disagreeing. Move the argument onto what distinguishes the hypotheses: state them precisely, name the observation each predicts, agree in advance what would change each mind, run the cheapest separating test; if time runs out, make an explicit call with a switch condition.
**Pillar:** Lessons from Production
**Source:** ideas-2026-10-18 #33
**Stats:** none. Judgment and field practice only; any counts or times in the copy are illustrative.
**Adjacency:** `fewer-certainties` (Sep 19) is about what seniority is; `check-both-directions` (Sep) about one-way evidence. This is the procedure for resolving a disagreement. Written as practice, not as a specific incident.

---

Two engineers look at the same evidence and reach opposite conclusions. In most teams, the more senior one wins. That is the worst way to settle it.

Not because seniority is wrong more often. Usually it isn't. But when it is, nobody finds out, because the disagreement ended on rank instead of on evidence, and the junior engineer learns to stop disagreeing.

When I'm in that situation, on either side, I try to move the argument off the conclusions and onto what would tell them apart.

First, state both hypotheses precisely enough that they predict different things. "It's the firewall" and "it's the application" are not hypotheses yet. "The firewall drops return traffic for sessions older than its idle timeout" is.

Second, name the observation each one predicts that the other doesn't. If the firewall theory is right, the failures line up with session age. If the application theory is right, they line up with load. Now there is something to look at.

Third, agree before looking what result would change each person's mind. This is the step that matters most and gets skipped. Without it, whatever comes back gets reinterpreted to fit what each of us already believed.

Fourth, run the cheapest test that separates them, and let it decide.

Sometimes the evidence can't separate them in time and someone has to make a call. That's fine. Then make it explicitly a call, "we're going with this, and here's what would make us switch," rather than a verdict.

The goal isn't to be right. It's to make being wrong cheap and visible, for both of us.

How does your team settle a technical disagreement when the evidence is split?
