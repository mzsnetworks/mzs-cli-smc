# LinkedIn — the-trust-boundary


The QoS trust boundary is a political boundary that happens to be configured on a switch port.

Every QoS design relies on DSCP markings, a value in each packet that says how important it is. The network queues and drops according to that value. The technical question is where you start believing it.

Trust the marking at the phone, and you are trusting the phone vendor's defaults. Trust it at the access port, and you are trusting every device that can plug in there. Trust it from the server farm, and you are trusting every application team's idea of what priority means. Some of them will mark everything as urgent, because to them it is.

That is why the boundary is not a technical decision. It decides whose judgment the network accepts without question.

The usual failure is not a broken design. It is drift. A trust boundary set carefully at the edge, then extended to a new segment because a vendor said their appliance needed it, then to a hypervisor because the voice platform moved there. Each step was reasonable. A few years later, the network trusts markings from devices nobody on the network team administers, and the priority queue is full of traffic that called itself important.

What I check in an inherited estate: where re-marking happens, which ports trust inbound markings and why, and what is actually sitting in the priority queue on the busiest links. That last one is usually the surprise.

Trust should be granted deliberately, at a boundary someone can name, and revisited when the devices behind it change.

Who decided what traffic your network trusts?

#QoS #NetworkEngineering #NetworkDesign
