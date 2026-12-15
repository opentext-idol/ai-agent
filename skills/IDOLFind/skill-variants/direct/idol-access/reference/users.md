# Find users and their passwords (direct)

Find's users live in Community. You create the roles and give them to users (find-setup §4). In this mode you also create the users, because you need their passwords to log in and check Find.

For each user:
1. Generate a **random** password (16+ letters and digits) **straight into the credentials file**, never into output:
   ```
   S=~/.idol-demo/<stack>; U=NAME; mkdir -p -m 700 $S; touch $S/credentials.txt; chmod 600 $S/credentials.txt
   grep -q "^user=$U " $S/credentials.txt || echo "user=$U password=$(tr -dc A-Za-z0-9 </dev/urandom | head -c 20) roles=FindUser,FindBI,FindAdmin" >> $S/credentials.txt
   ```
   (`roles=` records what you are about to give the user: adjust it.)
2. Create the user in Community with that same value, so the two can't drift apart:
   ```
   PW=$(sed -n "s/^user=$U password=\([^ ]*\).*/\1/p" $S/credentials.txt)
   curl -s http://127.0.0.1:<community ACI port>/ --data-urlencode action=UserAdd --data-urlencode "UserName=$U" --data-urlencode "Password=$PW" --data-urlencode ResponseFormat=simplejson
   ```
3. Add its roles with `RoleAddUserToRole` and check them with `UserRead` (find-setup §4).
4. Add the user and its roles (not the password) to the stack notes.

Tell the user where the credentials file is, and that they should change the passwords (Community's admin page, `/action=admin` on its ACI port, under Control > Roles and Users) before the stack is used for anything but a demo. If the user wants to choose the passwords themselves, they create the users there and write the credentials file in the same format; you then only add roles.
