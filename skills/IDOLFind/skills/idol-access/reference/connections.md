# Making a new component or Find reachable (kd)

You can't add connections: they live in `~/.kd-mcp/config.yaml`, which you must not read or edit. **Ask once, for everything:** when you've installed and started the components (and Find, if it's part of the job), and checked them through their logs and ports, give the user the YAML for all of them in one message. Ask them to add it and restart the kd server (`/mcp` in Claude Code), and stop until they say it's done. Then `connections` must list it. If the kd server then fails to connect, the configuration has a mistake: its log (`kd-mcp.log` in the system temp folder, or the file `KD_MCP_LOG` names) says what.

## IDOL components

A component you've just installed has no connection yet. Until the user adds one, check it through its logs and its listening port (idol-component-setup step 6).

Under `kd.aci`, one connection per component, with the ports you chose. Name connections after what they are (`content`, `agentstore`, `community`, `view`), use `127.0.0.1` (IDOL's default `Clients=localhost` doesn't cover IPv6 `::1`), and propose the actions the next steps need, by risk class. The user decides. For example:
```yaml
kd:
  aci:
    content:
      type: content
      url: "http://127.0.0.1:9100"
      service-url: "http://127.0.0.1:9102"
      index-url: "http://127.0.0.1:9101"
      actions:
        read: [GetStatus, GetVersion, GetLicenseInfo, Query, GetContent, GetQueryTagValues, GetTagNames, IndexerGetStatus]
        blocked-parameters: { read: [Output, FileName, StoreState] }
      index-actions:   { write: [DREADD, DREADDDATA, DREDELETEREF, DRESYNC] }
      service-actions: { admin: [Stop] }
    community:
      type: community
      url: "http://127.0.0.1:9030"
      service-url: "http://127.0.0.1:9032"
      actions:         { read: [GetStatus, GetLicenseInfo, UserRead, UserReadUserList, RoleGetUserList], write: [RoleAdd, UserAdd, RoleAddUserToRole] }
      service-actions: { admin: [Stop] }
    view:
      type: view
      url: "http://127.0.0.1:9080"
      service-url: "http://127.0.0.1:9082"
      actions:         { read: [GetStatus, GetLicenseInfo] }
      service-actions: { admin: [Stop] }
```
- `type: content` (also for an Agentstore) is the only type that may have `index-url` and `index-actions`.
- Suggest `blocked-parameters: {read: [Output, FileName]}` in each `actions` list (so read actions can't write files on the server), plus `StoreState` on Content (so queries can't save state on the server). `blocked-parameters` is keyed by risk class (`read`, `write`, `admin`) only, not by action name: a key such as `Query:` stops the kd server from starting. The user decides.
- Indexing (idol-index) needs the index commands; Find setup needs Community's role and user actions (find-setup §4); stopping through kd needs `Stop` on the service port. The user may choose to list less and do those steps themselves.
- After they reload the server, `connections` must list each one with its actions. A mistake in the configuration stops the kd server (Claude Code reports it as failed to connect); its log (`kd-mcp.log` in the system temp folder, e.g. `/tmp/kd-mcp.log`, unless `KD_MCP_LOG` names another) says what.
- `Stop` goes under `service-actions` only: `stop` on the ACI port answers SUCCESS and does nothing.

## Find

Under `kd.find`, with an identity per kind of user (the names are yours to suggest; the user chooses how each logs in):
```yaml
kd:
  find:
    find:                                  # the connection's name, used in every find_* call
      description: "Find"
      url: "http://127.0.0.1:8080"
      allow: [read, write, admin]          # write: saved searches; admin: config and customization reloads, logos
      default-identity: curator
      identities:
        curator: { username: curator, login: browser }   # FindUser + FindBI + FindAdmin
        viewer:  { username: viewer,  login: browser }   # FindUser only
```
- `login: browser`: the identity logs in when the user types its password on a local page (`find_login` returns its URL). In a headless session (`claude -p`, a new process per message) the session is lost between messages; use password files there.
- `password-file: <path>`: the identity logs in by itself.

Then log each identity in with `find_login` (SKILL.md, rule 4). "Login was refused" means the user name or password in the user's config doesn't match Community.
