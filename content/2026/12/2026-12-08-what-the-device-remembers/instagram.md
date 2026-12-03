# Instagram — what-the-device-remembers


Two supervisors. Full redundancy. Every health check green. The ISSU still refused to run. 🔄

Nothing in that statement was false. It was describing the wrong layer.

In-service upgrades rarely fail because someone skipped a step. They fail because the procedure assumes the device is in a clean state, and a device that has lived through years of maintenance windows rarely is.

This one had history. An earlier install attempt had stopped partway and left residue behind:

→ Not in the running configuration
→ Not in anything redundancy status reports
→ In the upgrade machinery's own record of what it had already tried

Health checks read the running system. The upgrade depends on the accumulated state underneath it, and nothing on the dashboard points there. ⚠️

That is the brownfield tax. A new box has no history to contradict you. A ten-year-old device carries the leftovers of every change window it has survived.

The fix was not a better procedure. It was working out what the device still remembered, and clearing it before trying again.

Green health means running. Not ready. ⚙️

Configuration tells you what a device should do. Logs tell you what it did. Operational state tells you what it still remembers.

What is the last healthy device that lied to you?

#NetworkEngineering #BrownfieldEngineering #NetOps #NetworkUpgrade #Infrastructure
