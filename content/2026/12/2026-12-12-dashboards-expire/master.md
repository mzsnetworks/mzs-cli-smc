# Master — dashboards-expire

**Preset:** Professional — LinkedIn **personal profile** (no pageId) + Instagram @mzsnetworks
**Date:** 2026-12-12
**Thesis:** Dashboard panels are correct on the day they are built and drift as the network changes; nothing alerts on a wrong panel, so people route around it and then discount the panels beside it. The cost is lost trust in the screen at incident time. Panels expire and need owners, review dates and a stated question, and unowned panels get deleted.
**Pillar:** Engineering Systems
**Source:** ideas-2026-10-18 #24
**Stats:** none. Judgment and practice only; any counts in the copy are illustrative.
**Replaces:** ideas-2026-07-08 #11 (the migration whose real project was the inconsistencies afterward), retired 2026-12-02 because `docs-describe-reality` (Jul) already told that story nearly word for word. **Distinct from** `single-pane-museum` (Sep 3), which is about consolidating displays; this is about panels decaying without an owner. Closing question deliberately avoids ideas-2026-10-18 #30 (which dashboard would you bet a change window on) so that idea stays usable.

---

Every monitoring estate I inherit has a panel that has been wrong for a year. Nobody fixed it, because nobody owns it, and everybody has learned to stop reading it.

That last part is the expensive one.

Dashboards get built during a project. Somebody has a question, builds the panel that answers it, and the panel is right on the day it is built. Then the network changes underneath it. A device is replaced and the metric name changes. A link is renamed. A site is added and never added to the query. Each change is reasonable, and none of them reaches the dashboard. The panel keeps drawing a line, and the line looks exactly like data.

Nothing alerts on a dashboard being wrong. A broken alert eventually fires, or conspicuously never does. A broken panel just sits there, plausible, while people quietly route around it.

And once people route around one panel, they start discounting the ones next to it. That is the real cost. Not the wrong number, but the habit of not trusting the screen, and it shows up at the worst moment: mid-incident, when someone has seconds to decide whether the graph in front of them is real.

Dashboards expire. Treat them like anything else that does.

Every panel gets an owner by name and a review date. Every panel states the question it answers, so it is obvious when that question no longer exists. And anything nobody will put their name to gets deleted, because a panel nobody owns is not neutral. It is teaching your team to ignore the dashboard.

Fewer panels you trust beat a wall of panels you have learned to skim.

Who owns the panel your team stopped reading?
