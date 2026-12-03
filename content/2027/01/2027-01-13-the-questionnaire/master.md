# Master — the-questionnaire

**Preset:** Business (LinkedIn company page + Facebook + Instagram + X, all on the MZS account)
**Date:** 2027-01-13
**Thesis:** Cyber-insurance questionnaires now ask specific network questions — end-of-support devices, MFA on administrative access, isolated backups, restore time — and someone has to sign them, annually, with money attached. That makes them a de facto documentation standard ahead of regulation. Keep the evidence behind each answer current as the network changes, not at renewal.
**Pillar:** Brownfield Engineering
**Source:** ideas-2026-10-18-business #18
**Stats:** none. Judgment and field practice only; any counts or times in the copy are illustrative.
**Prediction framed as field observation, no statistics.** The examples are the kinds of questions clients bring to assessments, not a survey. **Adjacency:** Marketing `evidence-not-assurances` (Sep 20) is about auditors asking for proof, and `assembled-by-hand-every-time` (Mar 8, 2027) about recurring reports; this is the insurer as the standard-setter.

---

Cyber-insurance questionnaires are becoming the most specific network documentation standard most organizations face. Not because of regulation, but because someone has to sign them.

A few renewal cycles ago, the security section was a handful of yes-or-no questions. The questionnaires clients bring to us now ask how many devices are past end of support, whether administrative access requires multifactor authentication everywhere, whether backups are isolated from the production network, and how long it would take to restore critical systems.

Those are network questions. Someone in finance or legal usually forwards them to the network team with a short deadline.

That is where the trouble starts. "Yes" to multifactor everywhere is easy to write and hard to prove, especially for the out-of-band console, the old switch with local accounts, and the vendor's support login. A wrong answer is not just a documentation gap. It can turn into a hard conversation at exactly the moment you need the policy.

So the questionnaire ends up doing what no internal standard managed: forcing someone to know, with evidence, what the network actually looks like.

We expect it to set documentation expectations faster than any regulator, because it arrives every year, carries a signature, and has money attached.

The practical response is to stop treating it as a form. Keep the evidence behind each answer in one place: the inventory export, the access configuration, the date of the last restore test. Update it when the network changes, not when the renewal arrives.

Who in your organization signs the questionnaire, and what evidence are they relying on?
