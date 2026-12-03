# LinkedIn — departments-are-tenants


Inside one enterprise, departments behave like tenants with no contract.

A service provider separates customers with VRFs, address plans and policy, and backs it with an agreement: what each tenant gets, what it may not touch, who pays when it needs more. Inside a company, the same separation is usually built with the same tools, and none of the agreement.

So finance gets a segment, manufacturing gets another, research gets a third, and the network team implements them faithfully. What nobody writes down is everything else. Who approves a new route between two segments. Whose change window applies when a shared service sits between them. Who pays for the firewall capacity that one department's growth consumes. What happens when a department wants an exception, and who is allowed to say no.

Without that, every one of those questions gets negotiated during an incident or a project, by whoever happens to be in the room.

In most estates we assess, the segmentation is technically sound and organizationally undefined. The VRFs are fine. The tenancy is not.

The fix is not more segmentation. It is a short, unglamorous agreement for each segment: who owns it, what it may reach, who approves changes to that list, and how its growth is funded. One page each, kept where the network team and the department heads can both find it.

It turns arguments into lookups, and it makes the next exception a decision instead of a favor.

Multi-tenancy is governance first. The VRF is just where it gets enforced.

Who owns the boundary between your departments' networks?

#NetworkSegmentation #NetworkEngineering #ITGovernance
