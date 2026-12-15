# Skills

Claude Code skills for deploying and configuring *demo* instances of OpenText IDOL and OpenText Find. 


The skills make some attempt to prevent passwords/credentials from appearing in the agent session, but as with all LLM based AI there is a possibility that mistakes can happen. Therefore after configuring your demo it is good practice to manually change/revoke passwords. 

The skills do not make any attempt to secure the demo, it is left to you to follow the documentation to secure the deployment.

Some skills will look at the contents of the documents used in the demo. *DO NOT* use these skills with sensitive information as this may end up being sent to the 3rd party agent. 

Each skill is a folder with a `SKILL.md` file. Claude Code loads the skills in `.claude/skills/` automatically for anyone who opens the project. Claude uses a skill when a request matches its `description`.

To use them in another project, copy `.claude/skills/` into it, and choose an access skill (below).


## Choose an access skill

The skills write every request to an IDOL server or to Find in one notation (`aci_read`, `find_read`, `find_admin`, ...). The `idol-access` skill says how those requests are made, and there are two versions of it. **Install exactly one**, as `.claude/skills/idol-access/`:

| Version | Where it is in this repository | Use it when |
|---|---|---|
| **kd MCP server** (recommended) | `.claude/skills/idol-access/` (installed by default) | You can add MCP servers to Claude Code |
| **Direct** (`curl` from the shell) | `.claude/skill-variants/direct/idol-access/` | Your environment doesn't allow extra MCP servers |

To switch to the direct version, replace the folder: `rm -r .claude/skills/idol-access && cp -r .claude/skill-variants/direct/idol-access .claude/skills/`.

**Why the kd version is recommended.** Both versions follow the same skills and produce the same stack. With kd:
- **Claude never handles the Find passwords.** kd holds the Find logins (and the servers' addresses) in its own configuration, which Claude is denied, and Claude names a connection and an identity instead. In the direct version Claude generates the Find passwords, keeps them in a private credentials file, and logs in with them.
- **Each server allows only the actions you list.** kd refuses anything else (e.g. Content's `Query` but not `DREDELETEDBASE`). In the direct version Claude can send any action a server accepts.
- **Permissions follow risk.** Read, write and admin are separate tools, so Claude Code can allow reads and ask before every change. With `curl`, a read and a delete look the same to Claude Code's permission rules.
- **An audit log** of every request kd made.
- **Built-in browser checks.** kd's `find_screenshot` and `find_browse` show Find as a given user. The direct version has Claude drive a browser itself (a browser tool, Playwright, or headless Chrome), which needs Chrome and Node.js on the machine and more steps.
- **Long replies are cut** and saved to files, so a 400 KB stylesheet doesn't flood the conversation.

Setup for each is below: "The kd MCP server" and "Direct access".

## IDOL components

| Skill | Use it to |
|---|---|
| `idol-component-setup` | Install, license, configure, start, verify and stop IDOL / Knowledge Discovery components (Content, Community, View, and others). |
| `idol-index` | Index a dataset (IDX file) into Content: field types, reindexing and verification. |
| `idol-access` | How the other skills make their requests (see "Choose an access skill"). |

## OpenText Find

| Skill | Use it to |
|---|---|
| `find-setup` | Deploy Find (`find.war`) on top of the IDOL components, and set up its users and roles. |
| `find-customize` | Start here for broad "tailor Find to this data" requests. It points to the skills below. |
| `find-fields-and-filters` | Rename fields, change filters and sort options, and set result tabs (`config.json`). |
| `find-result-templates` | Change result cards and the preview panel with Handlebars templates. |
| `find-dashboard` | Create or change dashboards and their saved searches. |
| `find-branding` | Change logos, highlight colours and the message of the day. |
| `find-ui-check` | Check what a given user actually sees in the Find UI: screenshots and interaction in a browser. |

## Changes to Find's code

Changes that the settings above can't make (banner, favicon, tab title, product name, page layout) are **code changes** to Find's front end. They need Find's source code, a build (`dev-build-docker/`, see `find-setup`) and a new `find.war`. The skills don't cover making the code change itself. Ask before going that way. When changing the front end, Find's OpenAPI specification (`webapp/api-contract/`) describes each backend endpoint it can call.

## Prerequisites

Most of the skills need a running IDOL environment. Set up the components with `idol-component-setup`, then Find with `find-setup`. `find.war` comes from the Find product zip, or can be built from this repository with Docker using `dev-build-docker/`. The `find-*` customisation skills need a running Find with data in Content.

## The kd MCP server

With the kd version of `idol-access`, the skills make **every request to an IDOL server or to Find through the kd MCP server** (`kd-mcp`), never with `curl` or a script aimed at their ports. The server holds the addresses, ports and Find logins in a file outside this project. Claude names a *connection* and, for Find, an *identity*. Each connection allows some of three risk classes, and each class is its own tool:

| Class | ACI servers (Content, Community, View, ...) | Find |
|---|---|---|
| read | `aci_read`: the actions a connection lists as read (e.g. GetStatus, Query) | `find_read`: any GET |
| write | `aci_write`: the actions listed as write (e.g. DREADD, DRESYNC; Community's UserAdd) | `find_write`: saved searches (POST/PUT/DELETE outside `/api/admin`) |
| admin | `aci_admin`: the actions listed as admin (e.g. Stop on the service port) | `find_admin`: anything under `/api/admin` (config and customization reloads, logos and assets) |

For IDOL servers, the kd configuration lists the allowed actions per port and class; anything not listed is refused.

For looking at Find as a user: `find_screenshot` (read: a page as an identity, with a screenshot, errors and style checks) and `find_browse` (write: the same, plus clicks, typing and scripts as that user). They need Chrome or Chromium on the machine running kd.

Plus `connections` (what's configured), `aci_help` (Query, Text and FieldText syntax), `profile_idx` (profile an IDX file offline), `find_login` and `find_logout`.

A reply holds at most 20,000 characters of a response. A longer one comes back cut, and kd saves the whole response to a file in `~/.kd-mcp-output` (owner-only; JSON indented) and gives its path, so Claude can search it without calling again. `saveResponse: true` saves any response and returns only the path. kd never deletes these files: clear the folder out now and then.

Work on the host itself stays with ordinary shell commands: extracting zips, editing `.cfg` and `config.json` files, starting processes, reading logs, building `find.war`.

### Setting it up

1. Get the server (OpenText internal for now: needs the OpenText network or VPN). Download the newest `kd-mcp-27.1.0-<timestamp>-<n>.jar` from [Artifactory](https://artifactory.otxlab.net/artifactory/cs-knowledgediscovery-maven-dev/com/opentext/idol/solutions/kd-mcp/27.1.0-SNAPSHOT/) and save it outside this project, e.g. as `~/kd-mcp/kd-mcp.jar`. It is a self-contained jar and needs **Java 21** or later, as does Find (find-setup), so one Java 21+ install serves both.
2. Register it in this project's `.mcp.json` under the name **`kd`** (the skills and the permissions below assume that name), with the full path to the jar:
   ```json
   {"mcpServers": {"kd": {"command": "java", "args": ["-jar", "/home/<you>/kd-mcp/kd-mcp.jar"]}}}
   ```
3. Describe the systems in `~/.kd-mcp/config.yaml` (`chmod 600`). For example, for a stack running on ports 1000 above the defaults:
   ```yaml
   kd:
     aci:
       content:
         type: content
         description: "Content (the data)"
         url: "http://127.0.0.1:10100"
         service-url: "http://127.0.0.1:10102"
         index-url: "http://127.0.0.1:10101"
         actions:
           read: [GetStatus, GetVersion, GetLicenseInfo, Query, GetContent, GetQueryTagValues, GetTagNames, IndexerGetStatus]
           blocked-parameters: { read: [Output, FileName, StoreState] }
         index-actions:   { write: [DREADD, DREADDDATA, DREDELETEREF, DRESYNC] }
         service-actions: { admin: [Stop] }
       community:
         type: community
         description: "Community (Find users and roles)"
         url: "http://127.0.0.1:10030"
         actions: { read: [GetStatus, UserRead, UserReadUserList, RoleGetUserList], write: [RoleAdd, UserAdd, RoleAddUserToRole] }
     find:
       find:
         description: "Find"
         url: "http://127.0.0.1:8180"
         allow: [read, write, admin]
         default-identity: curator
         identities:
           curator: { username: curator, password-file: ~/.kd-mcp/find-curator.pw }   # FindUser + FindBI + FindAdmin
           viewer:  { username: viewer,  password-file: ~/.kd-mcp/find-viewer.pw }    # FindUser only
   ```
   Use `login: browser` instead of a password file for an identity whose password you'd rather type yourself; Claude then gives you a local login page to open.
4. Permissions (`.claude/settings.json`): allow the read tools and reading kd's saved responses, ask for write and admin, and keep Claude away from the server's own files (`~/.kd-mcp`, not to be confused with `~/.kd-mcp-output`) and from reaching the systems directly:
   ```json
   {"permissions": {
     "allow": ["mcp__kd__connections", "mcp__kd__aci_read", "mcp__kd__aci_help", "mcp__kd__profile_idx",
               "mcp__kd__find_read", "mcp__kd__find_screenshot", "mcp__kd__find_login", "mcp__kd__find_logout",
               "Read(~/.kd-mcp-output/**)"],
     "ask":   ["mcp__kd__aci_write", "mcp__kd__find_write", "mcp__kd__find_browse", "mcp__kd__aci_admin", "mcp__kd__find_admin"],
     "deny":  ["Read(~/.kd-mcp/**)", "Edit(~/.kd-mcp/**)", "Bash(curl:*)", "Bash(wget:*)"]}}
   ```

### What still needs you

- **New components.** While installing, Claude can't add connections: it gives you the YAML for each new component (name, ports, classes) to paste into `~/.kd-mcp/config.yaml`. Restart the MCP server (`/mcp` in Claude Code) to pick it up. If it then fails to connect, the configuration has a mistake: `kd-mcp.log` in the system temp folder (e.g. `/tmp/kd-mcp.log`, or the file `KD_MCP_LOG` names) says what.
- **User passwords.** Claude creates Find's roles in Community, but by default you create the users and their passwords (Community's admin page, `/action=admin`), and add them as identities. Claude only sets passwords itself if you say so for a throwaway test install: the password then passes through the conversation and the audit log.
- **Folder trust.** Claude Code ignores this project's `allow` rules until the folder has been trusted once (open it interactively and accept the dialog). For headless runs (`claude -p`), pass the allowed tools with `--allowedTools`.

## Direct access

With the direct version of `idol-access`, Claude makes the requests with `curl` from the shell. It needs:
- `curl`, plus network access from Claude's machine to the IDOL servers and Find.
- For checking the UI: Chrome or Chromium, and Node.js 22 or later (or Playwright, or a browser tool in your Claude Code setup).

Claude keeps two things for each stack:
- **Stack notes**, `STACK.md` in the install folder: components, ports, Find's URL, user names and roles. No passwords.
- **A private folder** outside any git repository, e.g. `~/.idol-demo/<stack>/` (`chmod 700`): the Find users' passwords (`credentials.txt`, `chmod 600`) and their session cookies.

Claude generates the Find users' passwords itself and doesn't show them. Change them once the demo is set up (Community's admin page, `/action=admin`).

**Permissions.** Claude Code's Bash permission rules match the command text, so they can't reliably tell a `curl` that reads from one that changes something. Leave `curl` unallowed (Claude Code then asks before each request) unless you're happy for Claude to make any request on its own. The kd version is the one that can actually limit what Claude does.
