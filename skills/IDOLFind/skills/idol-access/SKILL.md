---
name: idol-access
description: How the idol-* and find-* skills make their requests to IDOL components (Content, Community, View, ...) and to OpenText Find. This copy makes them through the kd MCP server. Load it whenever you call Find's REST API (/api/...) or an IDOL ACI action, including when asked directly (e.g. "list my saved searches", "run this query against Content"), and before the first request a skill writes as aci_read, aci_write, aci_admin, find_read, find_write, find_admin, find_login, find_screenshot or find_browse, and when a skill points to one of its reference files (users, connections, browser).
---

# Access to IDOL and Find: the kd MCP server

The other skills write each request in one notation. This copy of `idol-access` makes them with the **kd MCP server's tools** (`mcp__kd__*`). Another copy of this skill makes the same requests with `curl` instead; only one is installed (see the skills README).

## Rules (read first)

1. **Every request to an IDOL server or to Find goes through the kd tools**, never `curl`, `wget` or a script aimed at their ports. Work on the host stays ordinary shell work: extracting zips, editing `.cfg` and `config.json` files, starting and stopping processes, reading logs.
2. **Call `connections` first.** On a machine where you're about to install the components, it's empty, and that's expected: host work (installing, configuring, starting) doesn't need it, and reference/connections.md says when to ask the user for the connections. It lists the connections by name, what each allows (`read`, `write`, `admin`, and for IDOL servers the actions in each class), and Find's identities. Addresses and ports are deliberately hidden.
3. **Never read or edit `~/.kd-mcp/`**, the server's own configuration. If a connection, identity, action or class you need is missing, ask the user to add it (reference/connections.md has the YAML to give them). Don't reach the server another way.
4. **Login URLs:** if a call returns a login URL (`WAITING_FOR_BROWSER`, or "not logged in … open …"), give the URL to the user, stop until they say they've logged in, then repeat the call.
5. **Passwords** never pass through you: kd holds the Find logins. reference/users.md says who creates users and their passwords.

## The notation

| The skills write | Call |
|---|---|
| `aci_read Action {params}` (also `aci_write`, `aci_admin`) | `mcp__kd__aci_read {"connection": "<name>", "action": "Action", "parameters": {params}}`. Parameter values are strings. Add `"port": "ACI"` (or `"SERVICE"`) only when the connection lists the action on two ports (often `GetStatus`); `connections` shows which. The default reply format is `simplejson` (don't put `ResponseFormat` in `parameters`). A parameter the connection blocks (e.g. `Output` on read actions) is refused with a message saying so |
| `find_read PATH` as an identity | `mcp__kd__find_read {"connection": "<name>", "path": "PATH", "identity": "<identity>"}` |
| `find_write {"method", "path", "body"}` (also `find_admin`) | `mcp__kd__find_write` / `mcp__kd__find_admin` with the same fields plus `connection` and `identity`. `body` is a JSON **string**; `file` (an absolute path) uploads a file as the multipart field `file` instead |
| `find_login` as an identity | `mcp__kd__find_login {"connection": "<name>", "identity": "<identity>"}`: `LOGGED_IN`, or `WAITING_FOR_BROWSER` with a `loginUrl` (rule 4) |
| A screenshot or a click-through of a Find page as a user | reference/browser.md |
| `profile_idx {"idxFile": …}` | `mcp__kd__profile_idx` with the same arguments (reference/profiling.md) |
| `aci_help {"topic": …}` | `mcp__kd__aci_help`: short pages on Query, Text, FieldText and GetQueryTagValues syntax |
| "an identity with FindAdmin" (or FindBI, or FindUser only) | One of the identities `connections` lists for Find. Its comment or the user tells you its roles; if none fits, ask the user to add one |

**Which ACI class:** use the tool of the class the connection lists the action in (`connections` shows the lists; a refusal such as "is a write action ... use aci_write" names the right tool). A tool whose class no connection allows isn't offered at all. An action that isn't listed at all is the user's decision: ask them to add it to the connection's `actions`, `service-actions` or `index-actions`. `aci_write` and `aci_admin` also take `data` (IDX text, for `DREADDDATA`). Usually index commands (DREADD, DRESYNC, …) are `write` and kd sends them to the index port; `Stop` is `admin` on the service port.

**Find classes:** `find_read` is any GET. `find_write` is POST/PUT/PATCH/DELETE outside Find's configuration (saved searches). Anything under `/api/admin/` needs `find_admin`, and an identity with FindAdmin.

## Replies

- Find replies start with the HTTP status (`HTTP 200`). A 403 says the identity lacks the role.
- A reply holds at most 20,000 characters. A longer body comes back cut, and kd saves the whole response to a file (JSON indented) and gives its path: search that file (e.g. with `grep`) rather than calling again. `saveResponse: true` saves any response and returns only the path.
- **Binary bodies** (images, e.g. a served logo) come back as unreadable text, and a saved copy isn't the original bytes: you can't compare them with a local file. Use the HTTP status and a screenshot instead.

## Find's API

Find's source code describes its `/api/...` endpoints in an OpenAPI specification: `webapp/api-contract/src/main/resources-filtered/com/hp/autonomy/frontend/find/api/contract/find-api.yaml`, which references one file per area under `webapp/api-contract/src/main/resources/com/hp/autonomy/frontend/find/api/contract/` (`idol/search.yaml`, `idol/parametric.yaml`, `idol/saved-query.yaml`, `idol/customization.yaml`, `common/types.yaml`, ...). Read it for an endpoint's path, method, parameters, request body and response shape before writing a request a skill doesn't spell out, when a request is refused with a 400, or when debugging what the UI asks for. It's only there when working in a copy of Find's source repository; otherwise go by the skills.

The specification only tells you what to send. **Send it with the kd tools** (`find_read`, `find_write`, `find_admin`; rule 1), never with `curl`, a client generated from the specification, or a tool that calls the server URLs it lists. If a request it describes is refused because kd doesn't allow its class or the identity lacks the role, ask the user; don't look for another way in.

## Reference files

Mode-specific steps the other skills point to:
- `reference/users.md`: who creates Find's users and their passwords.
- `reference/connections.md`: making a new component or Find reachable (the connection YAML to give the user).
- `reference/browser.md`: screenshots of Find pages as a user, and interacting with them.
- `reference/profiling.md`: profiling an IDX file (`profile_idx`).

## Setting up kd

If `connections` isn't available at all, the kd server isn't installed or connected in this session. Stop and point the user to the skills README ("The kd MCP server"). Don't fall back to `curl`. kd needs Java 21 or later.
