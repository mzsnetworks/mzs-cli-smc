# Master — week-one-guardrails

**Preset:** Business (LinkedIn company page + Facebook + Instagram + X, all on the MZS account)
**Date:** 2027-01-15
**Thesis:** Experienced staff avoid the guardrails because they remember where the edges are; new engineers do not, so their first weeks test what the environment enforces versus what it only expects. Treat their near misses as defects in the environment, record them without blame, and turn the important ones into enforced controls so the safe path is the default.
**Pillar:** Engineering Systems
**Source:** ideas-2026-10-18-business #27
**Stats:** none. Judgment and field practice only; any counts or times in the copy are illustrative.
**Adjacency:** `before-touching-anything` (Nov 25) is about a takeover's first week of questions; `the-reason-behind-it` (Dec 4) about knowledge in one head. This is about guardrails that exist only in memory.

---

What a new engineer breaks in their first week tells you what your guardrails actually are.

Experienced staff don't hit the guardrails, because they know where the edges are. They know which switch can't be rebooted, which VLAN is shared with the building systems, which change has to go past a specific person first. None of that is enforced anywhere. It is simply remembered.

A new engineer doesn't have the memory. So their first weeks are an accurate test of what the environment enforces versus what it merely expects.

In most estates we work in, the result is uncomfortable. A new engineer can make changes that only a few people should, because access was granted by role rather than by risk. The process that prevents a mistake turns out to be a colleague who happens to notice. The documentation that would have warned them exists, but nobody points them to it until afterwards.

The useful response is not to restrict new engineers. It is to treat whatever they trip over as a defect in the environment.

If a new person could reboot the wrong device, the protection was never real. It was relying on everyone else knowing.

So write down every near miss from someone's first month, without blame. Each one is a guardrail that exists only in people's heads. Turn the important ones into something enforced: an approval step, a permission boundary, a warning in the tool, a check in the pipeline.

The goal is an environment where the safe path is the default, not the one only the veterans know.

What did your last new engineer almost break?
