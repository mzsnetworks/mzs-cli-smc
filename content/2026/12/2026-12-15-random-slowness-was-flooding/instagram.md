# Instagram — random-slowness-was-flooding


Random slowness nobody can pin down is sometimes the network flooding traffic it should be switching. 🐢

Nothing is down, nothing alarms, every device looks healthy on its own.

One mechanism is a mismatch between two timers that were never designed to be compared:

→ A router keeps an ARP entry (IP to MAC) for a long time, often hours by default
→ A switch keeps a MAC table entry (MAC to port) for much less, often minutes

Add asymmetric routing. Traffic to a host arrives through one switch, the replies leave through another. The inbound switch never sees the host transmit, so its MAC entry ages out.

The router still has a valid ARP entry and keeps sending to that MAC. The switch no longer knows the port, so it floods every frame out every port in the VLAN. ⚠️

Every host gets traffic meant for one. Links fill with frames nobody asked for.

The fix: ARP timeout at or below MAC aging on the devices involved, or remove the asymmetry. ⚙️

When nothing is broken and things are still slow, look at how the defaults interact.

What is the strangest slowness you ever traced back to a default?

#NetworkEngineering #Switching #NetOps #CCNP #Troubleshooting
