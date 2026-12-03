# Master — random-slowness-was-flooding

**Preset:** Professional — LinkedIn **personal profile** (no pageId) + Instagram @mzsnetworks
**Date:** 2026-12-15
**Thesis:** Unexplained slowness can be unknown-unicast flooding: with asymmetric routing, a switch on the inbound path never sees the host transmit, so its MAC entry ages out while the router's much longer-lived ARP entry keeps sending to that MAC, and the switch floods every frame across the VLAN. Fix by aligning ARP timeout at or below MAC aging, or removing the asymmetry.
**Pillar:** Enterprise Network Operations
**Source:** ideas-2026-10-18 #4
**Stats:** none. Judgment and field practice only; any counts or times in the copy are illustrative.
**Written as a mechanism explainer, not a war story.** The idea was filed as a Story, but there is no corresponding incident in `rules/VOICE.md`, so the post describes the pattern and claims no specific event. Timer defaults are stated qualitatively (minutes vs hours, 'on many platforms') rather than as figures.

---

Random slowness that nobody can pin down is sometimes the network flooding traffic it should be switching.

The symptom is vague by nature. Some hosts feel sluggish. Some links carry more traffic than they should. Nothing is down, nothing alarms, and every device looks healthy on its own.

One mechanism behind it is a mismatch between two timers that were never designed to be compared.

A router keeps an ARP entry, the mapping from an IP address to a MAC address, for a long time. On many platforms the default is measured in hours. A switch keeps a MAC table entry, the mapping from a MAC address to a port, for much less. On many platforms the default is minutes.

Now add asymmetric routing. Traffic to a host arrives through one switch path, but the replies leave through another. The switch on the inbound path never sees the host transmit, so its MAC entry ages out. The router still holds a valid ARP entry and keeps sending frames to that MAC address. The switch no longer knows which port the host is on, so it does the only thing it can. It floods every frame out every port in the VLAN.

Nothing is broken, which is why it hides so well. Every host in the VLAN receives traffic meant for one, links fill with frames nobody asked for, and the slowness shows up wherever the flood happens to land.

The fix is unglamorous. Make the timers agree, with the ARP timeout at or below the MAC aging time on the devices involved, or remove the asymmetry that starves the switch of return traffic.

The broader lesson is one I keep relearning. When nothing is broken and things are still slow, look at how the defaults interact. Each one is reasonable on its own.

What is the strangest slowness you ever traced back to a default?
