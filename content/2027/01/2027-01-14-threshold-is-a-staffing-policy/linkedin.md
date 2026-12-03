# LinkedIn — threshold-is-a-staffing-policy


A monitoring threshold is a decision about who gets woken up. It is a staffing policy written in YAML.

When someone sets "CPU above 80% for five minutes" to page, they are not describing the device. They are deciding that a person, probably asleep, will be interrupted when that condition is met. Multiply that across every threshold in the system and you have written much of the on-call job description, without anyone in management reading it.

That is why threshold changes deserve more review than they get. Lowering one by a few points can double the pages a rotation receives. A "just in case" alert on a new service adds a recurring cost to someone's nights. None of it shows up in a change record, because changing monitoring is rarely treated as a change.

The questions I ask about any threshold that pages a person:

Does it have to be now? If it can wait until morning without harm, it should wait until morning, as a ticket or a report.

Who chose the number, and from what? "80%" is usually a guess that became a standard because nobody revisited it.

What did it cost last month? Pages per week, how many were at night, and how many led to someone actually doing something. A threshold that pages every week and never leads to action is a cost with no benefit.

Who owns it? A threshold with no owner never gets tuned, only added to.

Treat threshold changes like the staffing changes they are: reviewed, owned, and revisited on a schedule. The rotation will notice the difference before anyone else does, usually in how they sleep.

Who reviews the thresholds that decide when your team gets woken up?

#Monitoring #OnCall #NetOps
