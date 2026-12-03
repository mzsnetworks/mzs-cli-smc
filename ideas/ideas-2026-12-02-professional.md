# Content Ideas — 2026-12-02 (Professional posts)

For the **Professional preset** (personal LinkedIn — Luis Mazariegos — + IG @mzsnetworks). Personal voice — first-person "I", senior judgment.

Pillars from `rules/VOICE.md`: **ENO** (Enterprise Network Ops) · **NA** (Network Automation) · **BE** (Brownfield Engineering) · **ES** (Engineering Systems) · **LP** (Lessons from Production) · **AIOps**.

**Developed?** column: `—` not started · `drafting` in pipeline · `SHIP` scored ≥85 · `PUBLISHED` live. Update when a post moves. Slug goes next to the status once created.

**How this batch was screened.** Generated 2026-12-02 against all 171 published or planned titles in `content/INDEX.md` and `marketing/INDEX.md`, the January 2027 plan (`schedule-2027-01.md`), and the undeveloped rows still in older files. About forty candidates were dropped as overlaps. Two rules held throughout: **no stat-gated ideas**, and **no story-format ideas** that would need a specific incident — every war story in `rules/VOICE.md` is already used, and a story without a real incident behind it would be invented. Still worth a quick overlap check when an idea is scheduled, as December's swaps showed.

| # | Pillar | Format | Idea (specific angle) | Cited stat? | Developed? |
|---|--------|--------|-----------------------|-------------|------------|
| 1 | ENO | Reframe | A spanning-tree root bridge is a decision — if you didn't make it, the oldest switch did | no | — |
| 2 | ENO | How-to | Reading a routing table you didn't build: start with the default route and the prefixes nobody can explain | no | — |
| 3 | ENO | Reframe | A VLAN is a shared-fate group, not an org chart | no | USED as the landing of `count-the-hosts-you-have` (Jan 7) |
| 4 | ENO | Question | What's the oldest static route in your core, and what breaks if you remove it? | no | — |
| 5 | ENO | Reframe | DNS is the network's most important application, and the network team doesn't own it | no | — |
| 6 | NA | Contrarian | Templates should be boring — the logic belongs in the data, not the Jinja | no | — |
| 7 | NA | Question | What's the smallest change you still make by hand, and why that one? | no | — |
| 8 | NA | Observation | Every automation repo grows a "special cases" folder, and it is a map of your non-standard estate | no | — |
| 9 | NA | How-to | Parsing device output is the fragile part: pin versions and test against captured output from each software train | no | — |
| 10 | NA | Observation | The most valuable line in an automation log is the one that says what it decided not to do | no | — |
| 11 | NA | Reframe | A variables file is an architecture document — review it like one | no | — |
| 12 | BE | Reframe | Every migration has a "both" period, and that is where the outages live — running old and new in parallel is its own architecture | no | — |
| 13 | BE | Observation | A ten-year-old network's real documentation is its change tickets — read them backwards | no | — |
| 14 | BE | Contrarian | Lift-and-shift is the riskiest network migration: it keeps every exception and changes every dependency | no | — |
| 15 | BE | Listicle | 5 signs a migration plan was written from the diagram, not the network | no | — |
| 16 | BE | Observation | The vendor-default config is a time capsule — every setting you never changed was decided by someone who never saw your network | no | — |
| 17 | ES | Contrarian | Page on what users feel, not on what the network sees | no | — |
| 18 | ES | Question | If your monitoring server died, how long until anyone noticed? | no | — |
| 19 | ES | Observation | A backup you have never restored is a hypothesis | no | — |
| 20 | ES | How-to | Name monitors after the action they require, not the metric they watch | no | — |
| 21 | LP | Observation | The best troubleshooting question I know: "what would have to be true for this to happen?" | no | — |
| 22 | LP | Contrarian | The release notes matter more than the upgrade procedure | no | — |
| 23 | LP | Observation | "Let me check" is the most underrated senior answer | no | — |
| 24 | LP | How-to | Write the incident timeline while it happens — one person, timestamps, facts only | no | — |
| 25 | LP | Contrarian | "Best practice" is the vendor's average customer, and your network is not average | no | — |
| 26 | LP | Question | What did you believe about networking five years ago that you don't any more? | no | — |
| 27 | LP | How-to | Reading a "show tech" you've never seen: ignore the counters, find what changed since the last one | no | — |
| 28 | LP | Reframe | Rolling back isn't failure; finishing a bad change is | no | — |
| 29 | LP | Observation | The quietest person on the bridge often has the answer, and the call's format hides it | no | — |
| 30 | LP | Observation | Every "quick change" I regret was made by someone about to go home | no | — |
| 31 | AIOps | How-to | Ask the model for three hypotheses, not the answer | no | — |
| 32 | AIOps | Reframe | Correlation finds what happened together; operators need what happened first | no | — |

## Top 5 to write now

1. **#1** — A spanning-tree root bridge is a decision — if you didn't make it, the oldest switch did
2. **#12** — Every migration has a "both" period, and that is where the outages live — running old and new in parallel is its own architecture
3. **#21** — The best troubleshooting question I know: "what would have to be true for this to happen?"
4. **#16** — The vendor-default config is a time capsule — every setting you never changed was decided by someone who never saw your network
5. **#28** — Rolling back isn't failure; finishing a bad change is
