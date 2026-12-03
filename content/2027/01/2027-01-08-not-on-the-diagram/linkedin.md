# LinkedIn — not-on-the-diagram


Power and cooling are network constraints, and they never appear on the network diagram.

The diagram shows switches, links and routing. It does not show that both supervisors in the core chassis are fed from the same PDU, that the PDU shares a UPS with the closet's cooling unit, or that the branch closet has no cooling at all and a door kept shut for security.

Those facts decide more outages than most routing designs.

A redundant pair on one power feed is one device with extra steps. A closet that reaches its thermal limit in August produces failures that look random: links flapping, devices rebooting, optics degrading, all on the hottest afternoons. A UPS with a battery nobody has tested is a delay, not resilience.

None of it is hidden. It is owned by facilities, recorded somewhere else, and never reconciled with the network design. The reverse holds too: a facilities team that does not know which rack holds the core will schedule work on its circuit as routine.

Before we trust any redundancy claim in an assessment, we look at four things.

Which feed each power supply is on, traced all the way back to the panel, not just to the PDU. In older buildings, the panel labels are often wrong as well.

When the UPS batteries were last tested under real load.

The temperature in each closet across a summer, not on the day of the visit.

And who gets told when facilities plans maintenance on a circuit the network depends on.

A network design that ends at the power cord has stopped one layer too early.

Do you know which power feed each half of your redundant pairs is on?

#NetworkEngineering #DataCenter #Infrastructure
