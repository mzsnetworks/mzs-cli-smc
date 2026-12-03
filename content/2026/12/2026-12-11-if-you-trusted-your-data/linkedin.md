# LinkedIn — if-you-trusted-your-data


What would you automate first if you actually trusted your data?

We ask that early in most automation conversations, and the answer is more useful than any requirements document.

Teams answer quickly. Push VLANs to every access switch. Rotate credentials across the estate. Generate firewall changes from a request form. Bring a new site up from a template.

Then we ask what is stopping them, and it is almost never the script. Scripts for those jobs exist, and some were written years ago. What stops them is that nobody will run one against data they do not believe.

The VLAN push needs an accurate list of which ports are access ports. The credential rotation needs every device, including the one in the closet nobody inventoried. The firewall automation needs to know which objects are still in use. The site template needs a source of truth that matches what is deployed.

Every one of those is a data problem wearing an automation costume.

This is why so many automation projects stall after the demo. The demo runs against a clean lab. Production runs against an inventory last reconciled when someone had a spare week, and the team, correctly, refuses to let a script act on it.

So the answer to "what would you automate first" is really a list of the data you would have to trust before you could. That list is the first project. Reconcile the inventory against the network. Decide which system is authoritative for each fact. Make the disagreements visible instead of discovering them mid-change.

None of that demos well. All of it is what makes the script safe to run.

What would you automate tomorrow if you trusted the data underneath it?

#NetworkAutomation #SourceOfTruth #NetDevOps
