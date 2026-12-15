---
name: idol-access
description: How the idol-* and find-* skills make their requests to IDOL components (Content, Community, View, ...) and to OpenText Find. This copy makes them directly from the shell with curl (no MCP server). Load it whenever you call Find's REST API (log in, get a session cookie, GET/POST to /api/...) or an IDOL ACI action, including when asked directly (e.g. "list my saved searches", "run this query against Content"), and before the first request a skill writes as aci_read, aci_write, aci_admin, find_read, find_write, find_admin, find_login, find_screenshot or find_browse, and when a skill points to one of its reference files (users, connections, browser).
---

# Access to IDOL and Find: direct, with curl

The other skills write each request in one notation. This copy of `idol-access` makes them with **`curl` from the shell**. Another copy makes the same requests through the kd MCP server instead; only one is installed (see the skills README).

## Rules (read first)

1. **Requests are `curl` from the shell** to the addresses in the stack notes (below). Use `127.0.0.1` or the real host name, not `localhost`.
2. **Never show a password.** Don't `cat`, `head`, `less` or `grep` (without `-q`) the credentials file or Find's `config.json` (it holds the generated admin password). Read a password into a shell variable and use the variable; never `echo` it, never use `set -x`. Keep passwords out of your messages, reports and files other than the credentials file.
3. **Cookie jars are secrets too:** they hold logged-in sessions. Keep them in the private folder, never print them.
4. **Shell state doesn't carry between commands:** set the variables (`S`, `F`, …) again in each command that needs them.

## The stack notes and the private folder

**Stack notes** (no secrets): a `STACK.md` in the folder the stack is installed in. One line per component with its host and ACI, index and service ports; Find's URL and home directory; each Find user and its roles; and the path of the private folder. Write it when you install something and keep it up to date. Read it at the start of a task; the other skills' "call `connections` first" means this. Look for it only in the current folder, or where the user says the stack is: don't search the disk or other folders for notes or private folders (they may belong to other stacks). If there are no notes and you didn't install the stack, ask the user for the addresses and the Find users (names and roles), and write the notes. For existing users, ask the user to add each one's line to `credentials.txt` themselves, in their own editor (the format is below; create the folder and file with the permissions below first). Never ask them to type or paste a password into the conversation.

**Private folder**, outside any git repository, e.g. `~/.idol-demo/<stack name>/`, created with `mkdir -p -m 700`:
- `credentials.txt` (`chmod 600`): one line per Find user, `user=NAME password=PW roles=FindUser,FindBI,FindAdmin`.
- `jar-NAME.txt`: each user's Find session cookie (curl writes it; `chmod 600` it).

## The notation

`F` is Find's URL, `S` the private folder.

| The skills write | Do |
|---|---|
| `aci_read Action {"P": "v", …}` (also `aci_write`, `aci_admin`) | `curl -s http://127.0.0.1:<ACI port>/ --data-urlencode action=Action --data-urlencode P=v … --data-urlencode ResponseFormat=simplejson`. `--data-urlencode` encodes each value, so spaces, `&` and passwords are safe |
| An **index command**: `aci_write DREADD {…}` (also DRESYNC, DREDELETEREF, DREDELETEDBASE, DRECREATEDBASE, …) | A GET on Content's **index** port, the command as the path: `curl -sG http://127.0.0.1:<index port>/DREADD --data-urlencode Filename=/abs/path/data.idx --data-urlencode DREDbName=Films`. It answers in plain text, `INDEXID=n`; follow the job with `aci_read IndexerGetStatus {"index": "n"}` on the ACI port. The ACI form above is refused there ("BADLY FORMATTED REQUEST"). Prefer `DREADD` with a file path; `DREADDDATA` (sending the IDX text in the request) has its own form, in Content's documentation |
| `aci_admin Stop` | The ACI form, on the component's **service** port (it answers in XML, whatever `ResponseFormat` says) |
| `find_login` as user NAME | The login below |
| `find_read PATH` as user NAME | `curl -s -b $S/jar-NAME.txt -w '\nHTTP %{http_code}\n' "$F/PATH"` |
| `find_write`/`find_admin {"method": M, "path": P, "body": B}` | `curl -s -b $S/jar-NAME.txt -X M -H 'Content-Type: application/json' --data-binary 'B' -w '\nHTTP %{http_code}\n' "$F/P"` (for a long body, write it to a file and use `--data-binary @file.json`) |
| … with `"file": "/abs/path/x.png"` instead of a body | `curl -s -b $S/jar-NAME.txt -X M -F file=@/abs/path/x.png -w '\nHTTP %{http_code}\n' "$F/P"` |
| A screenshot or a click-through of a Find page as a user | reference/browser.md |
| `profile_idx {"idxFile": …}` | reference/profiling.md |
| `aci_help {"topic": …}` | The component's HTML help: unzip its `*_Documentation.zip` (e.g. `Content_26.4_Documentation.zip`) into your working folder and search it for the action or syntax (Query, Text, FieldText, GetQueryTagValues). Ask the user for the zip if you don't have it |
| "an identity with FindAdmin" (or FindBI, or FindUser only) | A Find user in `credentials.txt` with those roles |

`write` and `admin` are the kd copy's risk classes. Here they mean the same requests: a write or admin request changes something, so make only the ones the skill asks for.

**Log in to Find** as user NAME (and again whenever a reply is a 302 to `/loginPage` or a 401: the session expired):
```
S=~/.idol-demo/<stack>; F=http://127.0.0.1:<find port>; U=NAME
PW=$(sed -n "s/^user=$U password=\([^ ]*\).*/\1/p" $S/credentials.txt)
curl -s -c $S/jar-$U.txt -o /dev/null -w '%{http_code} %{redirect_url}\n' --data-urlencode "username=$U" --data-urlencode "password=$PW" $F/authenticate
chmod 600 $S/jar-$U.txt
#   302 to …/public = logged in;  302 to …/loginPage?error=… = wrong user name or password, or the user lacks FindUser
```

## Replies

- Big replies: save them to a file (`-o $S/out.json` or `> file`) and search it with `jq` or `grep`, rather than printing tens of kilobytes. `app.css` is about 400 KB.
- **Binary bodies** (e.g. a served logo): save them with `-o file` and compare with `sha256sum`. Without the session cookie Find answers with an empty body.
- ACI: `simplejson` replies have `autnresponse.response` = `SUCCESS` or `ERROR` (with `responsedata.error.errordescription`).

## Find's API

Find's source code describes its `/api/...` endpoints in an OpenAPI specification: `webapp/api-contract/src/main/resources-filtered/com/hp/autonomy/frontend/find/api/contract/find-api.yaml`, which references one file per area under `webapp/api-contract/src/main/resources/com/hp/autonomy/frontend/find/api/contract/` (`idol/search.yaml`, `idol/parametric.yaml`, `idol/saved-query.yaml`, `idol/customization.yaml`, `common/types.yaml`, ...). Read it for an endpoint's path, method, parameters, request body and response shape before writing a request a skill doesn't spell out, when a request is refused with a 400, or when debugging what the UI asks for. It's only there when working in a copy of Find's source repository; otherwise go by the skills.

## Reference files

Mode-specific steps the other skills point to:
- `reference/users.md`: creating Find's users and their passwords.
- `reference/connections.md`: making a new component or Find reachable.
- `reference/browser.md`: screenshots of Find pages as a user, and interacting with them.
- `reference/profiling.md`: profiling an IDX file (`profile_idx`).
