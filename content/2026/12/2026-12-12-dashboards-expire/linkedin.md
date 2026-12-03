# LinkedIn — dashboards-expire


Every monitoring estate I inherit has a panel that has been wrong for a year. Nobody fixed it, because nobody owns it, and everybody has learned to stop reading it.

That last part is the expensive one.

Dashboards get built during a project. Somebody has a question, builds the panel that answers it, and the panel is right on the day it is built. Then the network changes underneath it. A device is replaced and the metric name changes. A link is renamed. A site is added and never added to the query. Each change is reasonable, and none of them reaches the dashboard. The panel keeps drawing a line, and the line looks exactly like data.

Nothing alerts on a dashboard being wrong. A broken alert eventually fires, or conspicuously never does. A broken panel just sits there, plausible, while people quietly route around it.

And once people route around one panel, they start discounting the ones next to it. That is the real cost. Not the wrong number, but the habit of not trusting the screen, and it shows up at the worst moment: mid-incident, when someone has seconds to decide whether the graph in front of them is real.

Dashboards expire. Treat them like anything else that does.

Every panel gets an owner by name and a review date. Every panel states the question it answers, so it is obvious when that question no longer exists. And anything nobody will put their name to gets deleted, because a panel nobody owns is not neutral. It is teaching your team to ignore the dashboard.

Fewer panels you trust beat a wall of panels you have learned to skim.

Who owns the panel your team stopped reading?

#Observability #NetworkMonitoring #NetOps
