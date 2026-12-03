# Master — truck-roll-priced-in-days

**Preset:** Business (LinkedIn company page + Facebook + Instagram + X, all on the MZS account)
**Date:** 2026-12-20
**Thesis:** At a site with no technical staff, a mistake that costs minutes at headquarters costs a dispatch and days, yet remote sites are usually designed like the head office. Design for hands that are not there: remote power cycling, an independent path in, labels a non-engineer can follow, a preconfigured spare, and changes that roll themselves back.
**Pillar:** Enterprise Network Operations
**Source:** ideas-2026-10-18-business #5
**Stats:** none. Judgment and field practice only; any counts or times in the copy are illustrative.
**Replaces:** ideas-2026-08-30 #16 (four automations that pay for themselves in a quarter), retired 2026-12-02: it overlaps `read-only-first` (Aug 29) and repeats the inventory point of `if-you-trusted-your-data` (Dec 11, nine days earlier on the same accounts). ideas-2026-10-18-business #35 was considered and rejected: December already carries three 'one person' posts (Dec 4, 9, 10). **Adjacency:** `oob-is-decoration` (Nov 5) covers out-of-band paths in depth; here it is one item of five.

---

At a site with no local IT, every design decision is a truck-roll decision, and it is priced in days.

At headquarters, a mistake costs minutes. Someone walks to the closet, reseats a cable, power-cycles a box, reads the label. At a branch hundreds of miles away with nobody technical on site, the same mistake costs a dispatch, a technician's day, and however long the site stays down waiting. If the only person who can fix it is a day's drive away, the outage is a day long before anyone starts troubleshooting.

That changes what good design means at a remote site. And remote sites are usually designed as if they were headquarters.

The questions we ask about them are less about bandwidth and more about hands.

Can everything be power-cycled remotely, including the device that provides the remote access?

Is there a way in that does not depend on the thing that failed?

Could someone with no networking background follow the label on the cabinet at 7am, with an engineer on the phone?

Is there a spare on site, preconfigured, that a non-engineer can swap?

Does a failed change roll itself back, or does it wait for someone to arrive?

None of that is expensive compared with a single dispatch. Most of it gets skipped because the site was designed like the head office, by people who never had to drive there.

The rule we work to: at a site without hands, every recovery should be possible from somewhere else, or performable by someone who is not an engineer. Anything that needs an engineer physically present is a multi-day outage with a ticket number.

Which of your sites would be down until someone drove there?
