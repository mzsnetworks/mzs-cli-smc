# Instagram — count-the-hosts-you-have


Most VLANs in an inherited estate were sized for a building that no longer exists. 🏢

Someone drew a /24 for a floor of desktops years ago. Since then: laptops on Wi-Fi, phones, printers, badge readers, cameras, powered devices nobody registered.

The VLAN still says "Floor 3 users."

So I size from what's there, not what it was drawn for:

→ Count hosts that actually appear: ARP, MAC tables and DHCP leases over a week
→ Look at the mix, not just the count: fifty laptops and fifty cameras are different domains
→ Check the broadcast and multicast rate, because small can still be loud
→ Find the statics outside the DHCP range, because they break when you renumber

Then size from the failure you can tolerate, not the address space you can spare. ⚙️

A broadcast domain is the set of devices that suffer together when one misbehaves. Draw it around the things that should share a fate.

Address space is cheap. A loop that takes down a floor is not. ⚠️

When did you last count the hosts in your biggest VLAN?

#NetworkEngineering #NetworkDesign #BrownfieldEngineering #NetOps #CCNP
