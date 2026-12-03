# LinkedIn — decommissioning-is-a-project


Decommissioning gets treated as a ticket. It is a project, and it has a blast radius.

Turning something on gets a design review, a change window and a rollback plan. Turning something off gets a line in a queue, because removing a thing feels like the safe direction. It is not. Removal is a change like any other, with one difference: what breaks is whatever nobody remembered depended on it.

Before a circuit or device actually goes away, we run five checks.

1. Who is still sending it traffic. Not who the diagram says. Look at interface counters, flow data and ARP tables for a week. Quiet is evidence. Documentation is not.

2. What refers to its address. Static routes, ACL entries, firewall objects, DNS records, syslog and SNMP targets on other devices. The device leaving does not remove the references, and some of them will start failing silently.

3. What the contract says. Circuits and support agreements often renew automatically and need notice well in advance. A circuit unplugged in March can keep billing until the notice period runs out.

4. What has to be kept, and what has to be wiped. Take the final configuration and logs first, because an audit or an incident review may need them next year. Then actually wipe the device, because a retired box still holds credentials.

5. Where it still exists on paper. Inventory, monitoring, IPAM, diagrams, the vendor portal. Miss one and the device lives on as a ghost, alerting, renewing, or confusing the next person who finds it.

None of this is hard. It gets skipped because decommissioning has no owner once the ticket closes.

An estate does not get simpler when things are switched off. It gets simpler when they are removed completely.

What is still running in your network because nobody finished turning it off?

#NetworkEngineering #BrownfieldEngineering #ITOperations
