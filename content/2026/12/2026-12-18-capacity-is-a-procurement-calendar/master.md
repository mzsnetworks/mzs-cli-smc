# Master — capacity-is-a-procurement-calendar

**Preset:** Business (LinkedIn company page + Facebook + Instagram + X, all on the MZS account)
**Date:** 2026-12-18
**Thesis:** Threshold-based capacity planning assumes upgrades arrive soon after ordering. With long carrier, hardware and budget lead times, the binding constraint is lead time, not bandwidth. Plan to an order-by date, keep real lead times beside utilization trends, and give finance a calendar instead of a percentage.
**Pillar:** Enterprise Network Operations
**Source:** ideas-2026-10-18-business #1
**Stats:** none. Judgment and field practice only; any counts or times in the copy are illustrative.
**Adjacency:** `rma-is-a-design-input` (Nov 24) and `eol-is-a-design-input` (Nov 10) are about replacement time and end-of-life in resilience design; this is about growth. No lead-time figures are stated.

---

Capacity planning used to be a bandwidth question. Now it is a procurement calendar.

The traditional model watched utilization, set a threshold, and ordered an upgrade when the graph crossed it. That worked when the upgrade arrived soon after it was ordered.

It does not work when the parts take months. A new circuit can need a carrier survey, construction and a provisioning queue. Switches and optics have had long and unpredictable lead times. A firewall refresh needs budget approval before it needs an engineer. By the time the graph crosses the threshold, the decision should have been made quarters earlier.

So the binding constraint on growth is not bandwidth. It is lead time, and lead time is not on any utilization dashboard.

Three things change when you plan this way.

The threshold moves. You stop asking when the link will be full and start asking when you have to order, given how long the replacement takes to arrive. For a circuit with a long install, that point can come well before the link looks busy.

The data changes. Next to every utilization trend sits the realistic lead time for its replacement, taken from the last real order, not the vendor's brochure.

The conversation changes. Finance understands a calendar better than a percentage. "We have to order by March to have it before the September growth" is a sentence a budget can act on.

Most capacity crises we are called into were visible a year earlier. The graph was fine. The order was late.

Capacity planning is now mostly a question of when you place the order.

What is the lead time on the thing your network will need next?
