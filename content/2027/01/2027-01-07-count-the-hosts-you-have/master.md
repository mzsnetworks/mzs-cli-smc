# Master — count-the-hosts-you-have

**Preset:** Professional — LinkedIn **personal profile** (no pageId) + Instagram @mzsnetworks
**Date:** 2027-01-07
**Thesis:** VLANs in inherited estates were sized for a building that no longer exists. Resize from what is actually there — hosts seen in ARP/MAC/DHCP over a week, the device mix, broadcast and multicast rate, statics outside DHCP — and draw the domain around the failure you can tolerate, not the address space you can spare.
**Pillar:** Enterprise Network Operations
**Source:** ideas-2026-10-18 #3
**Stats:** none. Judgment and field practice only; any counts or times in the copy are illustrative.
**Consumes** `ideas-2026-12-02-professional #3` (a VLAN is a shared-fate group) as this post's landing; that row is marked accordingly. **Adjacency:** `brownfield-is-a-negotiation` (Aug 27) mentions inherited VLANs in passing.

---

Most VLANs in an inherited estate were sized for a building that no longer exists.

Someone drew a /24 for a floor of desktops years ago. Since then the desktops became laptops on Wi-Fi, and the floor gained phones, printers, badge readers, cameras and a dozen powered devices nobody registered. The subnet that was comfortable is now full, or nearly empty, depending on the floor.

Neither shows up in the design document. The VLAN still says "Floor 3 users," and the person who drew it left long ago.

So when I size or resize a broadcast domain in an estate I didn't build, I start from what is there, not what it was drawn for.

Count the hosts that actually appear. ARP and MAC tables over a week, and the DHCP leases, not the IPAM reservation.

Look at the mix, not just the count. Fifty laptops and fifty cameras are different broadcast domains in every way that matters: how chatty they are, what a failure takes down, who owns them.

Check the broadcast and multicast rate on the segment, because a domain can be small in hosts and loud in traffic.

Find the devices with static addresses outside the DHCP range. They are the ones that break when you renumber.

Then size it from the failure you can tolerate, not the address space you can spare. A broadcast domain is the set of devices that suffer together when one of them misbehaves. Draw it around the things that should share a fate.

Address space is cheap. A broadcast domain that takes down a floor because one device loops is not.

When did you last count the hosts in your biggest VLAN?
