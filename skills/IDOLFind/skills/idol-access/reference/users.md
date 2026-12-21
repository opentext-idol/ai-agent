# Find users and their passwords (kd)

Find's users live in Community. You create the **roles** and give them to users (find-setup §4). The **users and their passwords** are the user's by default, because a password you set passes through this conversation and kd's audit log.

**Ask the user who creates them:**
- **By default the user does**, in Community's admin page (`/action=admin` on Community's ACI port, under Control > Roles and Users), choosing the passwords themselves. Give them the user names and the roles each needs; you add the roles yourself with `RoleAddUserToRole` once the users exist.
- **Only if the user says so** (e.g. a throwaway test install), create them yourself with `aci_write UserAdd {"UserName": "NAME", "Password": "PW"}` (if Community's connection lists it), with a randomly generated password (16+ letters and digits). Say that the password passes through the conversation and the audit log. Write each one to its own `chmod 600` file outside the project (e.g. `~/find-NAME.pw`, the password only), generated straight into the file, never printed, so the user can point an identity's `password-file` at it.

Then the user adds the users as identities on Find's connection (reference/connections.md).
