# Publishing Schedule — Jan 2027

Standing cadence: **one post daily at 4:00 PM local — Professional Tue/Thu/Sat, Business Wed/Fri/Sun. Mondays are the Marketing lane** and carry two slots for one idea: ES at 2:00 PM, EN at 4:00 PM.

> **January runs on EST.** Every 4:00 PM slot is **`21:00:00Z`** and the Marketing ES slot is **`19:00:00Z`**. Daylight time resumes Sun Mar 14, 2027.

Fire each with: `/publish <idea> - <preset>, <date> 4pm`. A Marketing row fires both languages in one run. Mark rows DONE (with slug) as they're scheduled; update the source ideas file + the lane's INDEX per the normal publish flow. Posts land in `content/2027/01/<YYYY-MM-DD>-<slug>/`.

**Dark Jan 1–3.** Decided 2026-12-02: the holiday dark period that started Dec 24 runs through New Year's weekend, so Fri Jan 1 (Business) and Sat Jan 2 (Professional) carry nothing. The month opens with Marketing on Mon Jan 4.

Planned 2026-12-02. Stat-gated ideas are skipped by default. Story-type ideas are skipped too: each needs a real incident, and none is on record in `rules/VOICE.md`.

## Professional (LI personal + IG @mzsnetworks)

| Date | Day | Idea | Source | Status |
|------|-----|------|--------|--------|
| Jan 5 | Tue | The maintenance window is disappearing — a 24/7 estate has no quiet hour, so the question became how to change while people are watching | ideas-2026-10-18 #2 | DONE · `no-quiet-hour` |
| Jan 7 | Thu | Sizing a broadcast domain in an estate you inherited: count the hosts you have, not the ones the VLAN was drawn for | ideas-2026-10-18 #3 | DONE · `count-the-hosts-you-have` |
| Jan 9 | Sat | The QoS trust boundary is a political boundary — you are trusting DSCP markings set by devices you do not administer | ideas-2026-10-18 #5 | DONE · `the-trust-boundary` |
| Jan 12 | Tue | Two engineers, same evidence, opposite conclusions — how do you settle that without seniority deciding? | ideas-2026-10-18 #33 | SHIP · `same-evidence-two-answers` |
| Jan 14 | Thu | A monitoring threshold is a decision about who gets woken up — a staffing policy written in YAML | ideas-2026-10-18 #23 | SHIP · `threshold-is-a-staffing-policy` |
| Jan 16 | Sat | Finding the dependency with no owner before cutover: take it away in a test and see who complains | ideas-2026-10-18 #19 | SHIP · `who-complains` |
| Jan 19 | Tue | The firmware train you cannot leave, because one feature only exists there and the roadmap never caught up | ideas-2026-10-18 #22 | — |
| Jan 21 | Thu | Give every runbook a stop condition — the state where the next step is escalate, not continue | ideas-2026-10-18 #26 | — |
| Jan 23 | Sat | 5 things a DHCP scope tells you about an undocumented estate: lease time, scope size, reservations, option sprawl, relay config | ideas-2026-10-18 #7 | — |
| Jan 26 | Tue | Two sources of truth is zero sources of truth — reconcile before you migrate, or the migration inherits the argument | ideas-2026-10-18 #17 | — |
| Jan 28 | Thu | When did you last re-examine your routing protocol timers? Most were tuned for hardware that has left the building | ideas-2026-10-18 #6 | — |
| Jan 30 | Sat | Version your intent, not your output — committing generated configs makes git a log of what happened, not a source for what should | ideas-2026-10-18 #11 | — |

**Spacing.** Jan 28 (routing timers) sits six weeks after Dec 15's ARP/MAC timer post. Jan 26 and Jan 30 (source of truth, intent) are kept out of the week of Marketing's drift post (Jan 18) and seven weeks clear of Dec 11.

## Business (all four on MZS · LI + IG full carousel · FB/X 16:9 hero)

| Date | Day | Idea | Source | Status |
|------|-----|------|--------|--------|
| Jan 6 | Wed | Inside one enterprise, departments behave like tenants with no contract — multi-tenancy is governance, not VRFs | ideas-2026-10-18-business #3 | DONE · `departments-are-tenants` |
| Jan 8 | Fri | Power and cooling are network constraints that never appear on the network diagram | ideas-2026-10-18-business #7 | DONE · `not-on-the-diagram` |
| Jan 10 | Sun | What in your environment would you not buy again — and what is the plan for it? | ideas-2026-10-18-business #20 | DONE · `would-not-buy-again` |
| Jan 13 | Wed | Cyber-insurance questionnaires will set network documentation standards before any regulator does | ideas-2026-10-18-business #18 | SHIP · `the-questionnaire` |
| Jan 15 | Fri | What a new engineer breaks in week one tells you what your guardrails actually are | ideas-2026-10-18-business #27 | SHIP · `week-one-guardrails` |
| Jan 17 | Sun | We stopped saying "best effort," and what we commit to instead | ideas-2026-10-18-business #33 | SHIP · `instead-of-best-effort` |
| Jan 20 | Wed | The report nobody reads describes a process that does not exist | ideas-2026-10-18-business #23 | — |
| Jan 22 | Fri | Change failure rate is the one number a board understands — change volume tells them nothing | ideas-2026-10-18-business #26 | — |
| Jan 24 | Sun | How far back can you investigate? Your retention policy already decided which incidents are solvable | ideas-2026-10-18-business #28 | — |
| Jan 27 | Wed | When change gets cheap, it gets frequent — the second-order cost nobody models | ideas-2026-10-18-business #13 | — |
| Jan 29 | Fri | Your source of truth needs an API before it needs a GUI | ideas-2026-10-18-business #25 | — |
| Jan 31 | Sun | Most "we need better monitoring" conversations are really about who is allowed to act | ideas-2026-10-18-business #36 | — |

**Spacing.** The three monitoring-and-people ideas (Jan 14 thresholds, Jan 24 retention, Jan 31 who may act) sit at least six days apart. Jan 13 is a prediction and gets written from what client questionnaires actually ask, with no statistic.

## Marketing (LI personal, EN + ES — Mondays)

All four are written and SHIP in `marketing/INDEX.md`. `we-hand-it-back` has its hero; the three batch-3 posts still need heroes before they can publish.

| Date | Day | Idea | Source | Status |
|------|-----|------|--------|--------|
| Jan 4 | Mon | We hand it back — handover as a design constraint | batch 2 #11 (held from Dec 21) | DONE · `we-hand-it-back` |
| Jan 11 | Mon | The automation you inherited — decide what to keep before building anything | batch 3 | DONE · `the-automation-you-inherited` |
| Jan 18 | Mon | Drift is a rate, not a snapshot | batch 3 | DONE · `drift-is-a-rate-not-a-snapshot` |
| Jan 25 | Mon | A dry run is not a test | batch 3 | DONE · `a-dry-run-is-not-a-test` |

## Screened out

Retired on 2026-12-02 while planning this month, each marked in its own file with the post it collides with:

- `ideas-2026-10-18-business #10` — same thesis as `standardize-before-automate`
- `ideas-2026-10-18-business #8` — `branch-build-two-days`
- `ideas-2026-10-18-business #15` — `eol-is-a-design-input`
- `ideas-2026-10-18-business #11` — Marketing `your-side-of-the-engagement` (Feb 8)
- `ideas-2026-10-18 #9` — Marketing `what-happens-at-step-four` (Feb 1)
- `ideas-2026-10-18 #21` — `switch-nobody-dared-reboot`
- `ideas-2026-10-18 #34` — same format as `stopped-saying-low-risk`
- `ideas-2026-08-09 #9` — Marketing owns handover (`we-hand-it-back`, Jan 4)

Kept off January deliberately (adjacent to the Marketing posts in the same weeks, not retired): `ideas-2026-10-18 #10`, `#13`, `#25`.

---

**Pool status after this plan.** Excluding stat-gated rows, story-type rows that need a real incident, and the ideas held above, roughly **3–5 Professional** and **4 Business** usable ideas remain. That does not cover February. **Run `/ideate` for both presets before mid-January.**

**Marketing** is written through Mon Mar 29, 2027 (batch 3). It needs 12 heroes before those Mondays can publish, and a batch 4 upstream in `mzs-marketing` before April.

**Next open slots after this plan:** Professional Tue Feb 2 · Business Wed Feb 3 · Marketing Mon Feb 1 is already planned (`what-happens-at-step-four`).
