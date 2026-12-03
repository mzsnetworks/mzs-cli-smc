# Instagram — who-complains


Before a cutover, the dependency that hurts you is the one with no owner. 🔍

Fastest way to find it: take the thing away in a test and see who complains.

Every migration inventory is incomplete. Somewhere there's a batch job, a monitoring poller, a vendor's remote access or a license check nobody listed. Interviews miss it. Flow data misses monthly jobs.

So remove it on purpose, before the cutover does it by accident:

→ Something reversible in seconds: shut the interface, block the address, withdraw the route
→ Announced widely, with the exact restore time
→ Long enough to catch the slow consumers
→ The person who can reverse it, watching

Then log everything that breaks or starts retrying. That's your real dependency list. ⚙️

It feels reckless. It's far less reckless than finding the same dependency mid-cutover, with no way back. ⚠️

What would you find if you switched off your oldest path for an hour?

#NetworkMigration #BrownfieldEngineering #NetworkEngineering #NetOps #ChangeManagement
