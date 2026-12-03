# Instagram — not-on-the-diagram


Power and cooling are network constraints, and they never appear on the network diagram. 🔌

What the diagram doesn't show:

→ Both supervisors fed from the same PDU
→ That PDU sharing a UPS with the closet's cooling
→ A branch closet with no cooling and a door kept shut

A redundant pair on one feed is one device with extra steps. A closet at its thermal limit in August makes failures that look random. ⚠️

Before trusting any redundancy claim, check:

→ Each power supply's feed, traced to the panel
→ When the UPS was last tested under load
→ Closet temperatures across a summer
→ Who hears about facilities maintenance

A design that ends at the power cord stopped one layer too early. ⚙️

Do you know which feed each half of your redundant pairs is on?

#NetworkEngineering #DataCenter #Infrastructure #NetOps #ITOperations

---

## Carousel slide ideas

1. Power and cooling are network constraints. — And they're never on the diagram.
2. What the diagram doesn't show — Both supervisors fed from the same PDU. / That PDU sharing a UPS with the closet's cooling. / A branch closet with no cooling and a door kept shut.
3. Redundant pair, one feed — One device with extra steps.
4. A closet at its limit — Links flap. Devices reboot. Optics degrade. On the hottest afternoons.
5. An untested UPS — A delay, not resilience.
6. Why it's missed — Owned by facilities. Never reconciled with the network design.
7. Check 1 and 2 — Each feed traced to the panel. The last UPS test under real load.
8. Check 3 and 4 — Closet temperatures across a summer. Who hears about facilities maintenance.
9. The principle — A design that ends at the power cord stopped one layer too early.
10. Which feed is each half of your pair on? — Trace it to the panel before you trust it.  Follow @mzsnetworks
