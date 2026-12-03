# LinkedIn — two-links-is-not-twice


Two links are not twice the capacity. They are twice the capacity for most traffic, most of the time, and the difference is where the outages come from.

Equal-cost multipath spreads traffic by hashing each flow, usually on its addresses and ports, and sending every packet of that flow down the same link. It has to, or packets arrive out of order. So a single large transfer never uses both links. It gets one, at that link's speed, however many links sit beside it.

That is the first surprise. The backup job that needs more than one link's worth of bandwidth runs exactly as slowly after the upgrade as before. And two heavy flows can hash onto the same member while the other sits half idle. The aggregate graph looks fine. The application does not.

The second surprise is worse, because it is about failure rather than speed. Two links each running at sixty percent look comfortable. Lose one, and everything moves to the survivor, which is now being asked for a hundred and twenty percent. The design had redundancy in the diagram and none in the numbers.

That is why I treat "we have 2x capacity" as a budget sentence, not a throughput one. It describes what was purchased. It says nothing about what a single flow can get, or what survives a failure.

The questions I ask instead are narrower. What is the largest single flow this path carries, and does it fit on one link? If one member fails, does what remains carry the peak, not the average? And is anyone graphing each link, or only the bundle?

Load balancing shares the load. Failover is what happens when there is less to share it with.

What is your busiest bundle running at, per link, on its worst day?

#NetworkEngineering #NetworkDesign #NetOps
