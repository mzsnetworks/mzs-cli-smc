# Instagram — it-ran-as-you


Most network automation I inherit has the same hidden dependency. It runs as the person who wrote it. 🔑

The logic is fine. But the job authenticates with:

→ An engineer's own account
→ An SSH key in their home directory
→ A token they generated one afternoon to get it working

It runs for years, because that engineer is there for years.

Then they move teams. Their account gets disabled, as it should, and every job that borrowed their identity fails that night. Nobody connects it to the leaver process. ⚠️

Credentials are the part of automation nobody designs. Whose identity a job runs under is decided by whoever was at the keyboard when it first worked.

Second problem: every change the job makes is logged as that person. The audit trail says an engineer changed forty devices at 3am. They were asleep.

The fix gets skipped because the script already works. Give automation its own identity: a service account per job, scoped to what it touches, credentials in a vault, rotated on a schedule. ⚙️

The check takes an hour. List every scheduled job and the account it authenticates as. Any line with a person's name on it is not automation. It is that person, running on a timer.

Whose account is your automation logged in as?

#NetworkAutomation #NetDevOps #NetworkEngineering #DevSecOps #Python
