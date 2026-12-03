# Instagram — the-trust-boundary


The QoS trust boundary is a political boundary that happens to be configured on a switch port. 🚦

QoS runs on DSCP markings: a value in each packet saying how important it is. The question is where you start believing it.

→ Trust it at the phone, and you trust the phone vendor's defaults
→ At the access port, and you trust anything that can plug in
→ From the server farm, and you trust every application team's idea of priority

Some will mark everything urgent, because to them it is.

The usual failure is drift. A boundary set carefully, then extended for a vendor appliance, then for a hypervisor. Each step reasonable. Years later the priority queue is full of traffic that called itself important. ⚠️

What I check in an inherited estate: where re-marking happens, which ports trust and why, and what is actually in the priority queue on the busiest links. ⚙️

Trust should be granted deliberately, at a boundary someone can name.

Who decided what traffic your network trusts?

#QoS #NetworkEngineering #NetworkDesign #NetOps #CCNP
