# Instagram — two-links-is-not-twice


Two links are not twice the capacity. ⚖️

They are twice the capacity for most traffic, most of the time, and the difference is where outages come from.

ECMP hashes each flow and sends all of its packets down one link, so they arrive in order. Two consequences:

→ A single large transfer only ever gets one link's speed
→ Two heavy flows can land on the same link while the other sits idle

The aggregate graph looks fine. The application does not.

The worse one is failure. Two links at sixty percent look comfortable. Lose one, and the survivor is asked for a hundred and twenty percent. Redundancy in the diagram, none in the numbers. ⚠️

"We have 2x capacity" is a budget sentence, not a throughput one.

Ask instead:

→ Does the largest single flow fit on one link?
→ If one member fails, does the rest carry the peak?
→ Is anyone graphing each link, not just the bundle? ⚙️

Load balancing shares the load. Failover is what happens when there is less to share it with.

What is your busiest bundle running at, per link, on its worst day?

#NetworkEngineering #NetworkDesign #NetOps #CCNP #DataCenter
