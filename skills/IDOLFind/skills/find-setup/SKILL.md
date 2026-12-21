---
name: find-setup
description: How to deploy OpenText Find (the Knowledge Discovery search UI, a Java web app) on top of IDOL components. Covers prerequisites (Content, Community + Agentstore, View, Java 21+), building find.war from source with Docker (dev-build-docker/), running find.war as a process or a Linux/Windows service, the Find home directory, wiring config.json or the Settings page to the backend servers, Community login, the FindUser/FindBI/FindAdmin roles and users, and end-to-end checks. Use when asked to install, deploy or connect Find, or when users can't log in or search in Find.
---

# Setting up Find

Find is `find.war`, a self-contained Spring Boot web application. It doesn't index anything itself. It sends queries to Content, logs users in through Community, and renders documents through View. Set those up first (idol-component-setup skill), then Find.

**Load the idol-access skill before the first request.** It says how to make the requests written here as `aci_read`/`aci_write`/`aci_admin` (the IDOL components) and `find_login`/`find_read`/`find_write`/`find_admin` (Find), and how to find out which components, ports and users exist. Installing, editing `config.json`, starting and stopping Java and reading logs are ordinary shell work on the host. If no idol-access skill is available, stop and point the user to the skills README: it has to be installed.

## 1. Prerequisites

| Needed | Why | Without it |
|---|---|---|
| **Content** (data index) | search, filters | nothing to search |
| **Community** + its **Agentstore** | user login, roles, saved profiles | **only the admin Settings page works; no user can search** |
| **View** | document previews | previews fail |
| **Java 21** or later | runs `find.war` | `java -version` to check |
| Optional: QMS, Statistics Server, Answer Server, … | promotions, statistics, answers | those features stay off |

The Find zip contains only `find.war` and service templates. Community, View and the others come in separate product zips. If they're missing, say so and ask for them before proceeding.

Without a Find zip, or to run a patched Find, build `find.war` from this repository with `dev-build-docker/` (needs only Docker, no local Java, Maven or npm): from that directory run:
- **Linux / macOS:** `UID=$(id -u) GID=$(id -g) docker compose up --build`, so build output on the host is owned by the calling user.
- **Windows:** `docker compose up --build`. The `UID`/`GID` prefix is shell syntax that PowerShell and cmd don't support, and Docker Desktop doesn't apply Linux ownership to Windows bind mounts, so the defaults are fine. If `HOME` isn't set, set `MAVEN_CONFIG` to `%USERPROFILE%\.m2`.

The output is `webapp/idol/target/find.war`, plus the distribution zip in `webapp/on-prem-dist/target/`. See `dev-build-docker/README.md` for the Maven settings and repository it mounts and how to change the Maven goals (`MAVEN_COMMAND`).

**Before starting Find, check that Content, the Agentstore, Community and View are licensed and running:** `aci_read GetStatus` on each answers SUCCESS, and `aci_read GetLicenseInfo` shows `license.validlicense` `"true"` (if you can't call it, each one's `logs/application.log` shows a licence line instead). Community must be connected to both Content (`[DataDre]`) and the Agentstore (`[AgentDre]`). Its `application.log` must not keep repeating "could not establish connection with Agent DRE". Commenting out Community's Agentstore link is not a valid configuration: install and start an Agentstore instead (idol-component-setup checklist).

## 2. Run it

```
java -Didol.find.home=<HOME> -Dserver.port=8080 -jar find.war     # -D options go BEFORE -jar
```
- **`<HOME>`** is the Find home directory. The Find user needs read/write access to it. It holds:
  - `config.json`;
  - `customization/` (templates, dashboards, logos, styles);
  - `logs/`;
  - `data/` (H2 database of saved searches).
- **Other useful `-D` properties:**
  - `-Xmx1024m` (heap);
  - `-Dfind.defaultRoles=FindUser` (gives new users a role, useful with LDAP-backed Community);
  - logging location;
  - SSL;
  - reverse proxy settings.
- **As a service:**
  - Linux: `install/linux/systemd/find.service`, or `sysv/find.sh`. Edit the paths, user and port.
  - Windows: `install/windows/winsw/find.xml`, used with the WinSW wrapper renamed to `find.exe`, then `find.exe install`.
- **Started** when `APPLICATION STARTED` appears in the console or `logs/`, and `http://HOST:8080/loginPage` answers.

Only one Find can use a given home directory: its H2 database is locked by the running instance. Check the port is free before starting another.

**Stopping:** Find has no stop action. Stop the service, or stop the Java process found by its listening port (`ss -ltnp 'sport = :8080'`, or `Get-NetTCPConnection -LocalPort 8080` on Windows). Never pattern-match on `find.war`. A restart takes about 20–30 s.

## 3. First-run configuration

The first start writes a default `config.json` with a generated admin login (`login.defaultLogin.username` and `password`). That login only reaches the **Settings** page.

**Order matters:**
1. Configure the servers.
2. Create the roles and **your own users** in Community (§4).
3. Only then switch `login.method` to Community and restart.

After the switch, the generated default admin login stops working: every login, admins included, goes through Community. Don't re-create the default admin in Community with its generated password. Create a named admin user with a fresh password and all three Find roles.

**The usual sequence when editing the file:**
1. Start Find once; `config.json` appears in `<HOME>` within about 20 s.
2. Stop Find by its port.
3. Edit `config.json` (keys below; it's plain JSON, so keep it valid). It holds the generated admin password (`login.defaultLogin.password`): never print the whole file, only the keys you need.
4. Start Find again and wait for `APPLICATION STARTED` (about 20–30 s).

**What the keys are:** `config.schema.json`, a JSON schema documenting every `config.json` property, ships inside Find:
```
unzip -p find.war WEB-INF/classes/config.schema.json > config.schema.json     # in a Find source checkout: webapp/idol/src/main/resources/config.schema.json
jq '.properties | keys' config.schema.json                                    # top-level sections
jq '.["$defs"].viewConfig' config.schema.json                                 # one section, with a description per property
```
Read it before inventing a key: it gives the exact name, type and allowed values of each property, and which ones a feature needs. Find itself does not validate against it, so an unknown or misspelled key is silently ignored rather than reported. If a JSON Schema validator is available (e.g. `pipx run check-jsonschema --schemafile config.schema.json config.json`), run it after editing; otherwise check the keys against the schema by hand.

Point Find at the backend servers in any of these ways:
- **Settings page:** log in with the default login, fill in each server, click **Test Connection**, then **Save Changes**.
- **`config.json` directly:** before the switch to Community, use the stop/edit/start sequence above. After it, edit the file and apply it without a restart: `find_admin {"method": "POST", "path": "/api/admin/config/config/reload"}` as a user with FindAdmin: 204 = applied, 500 = invalid (Find's log says why, and the previous config stays in use). Don't delete `config.json` and reload: a missing file is replaced with a fresh default config, including a new generated admin login.
- **Through the API** (after the switch, with `find_admin`): `POST /api/admin/config/config` with `{"config": {…}}` validates, saves and applies a whole config (406 with the reasons if rejected). To test one without saving it, post the bare config object to `/api/admin/config/config-validation`: each server section comes back with `valid` true or false (the same checks as **Test Connection**). The body carries the config's passwords through the conversation, so prefer editing the file and reloading.

The ports below are the IDOL defaults: use your components' ports.

| `config.json` | Value |
|---|---|
| `content.host` / `port` | Content ACI port (9100) |
| `login.community.host` / `port` | Community ACI port (9030) |
| `login.method` | **The Community security repository name in lower case.** The default `"default"` means "default admin login only". With Community's built-in repository (`[Security] 0=Autonomy` in `community.cfg`) use `"autonomy"`. |
| `view.host` / `view.port` | **View's ACI port** (9080 by default) |
| `view.viewingMode` | `FIELD` (fetch by a reference field, usually `DREREFERENCE`), `UNIVERSAL` or `CONNECTOR`. `view.connector` (port 10000) is only used in `CONNECTOR` mode; leave it alone otherwise |
| `queryManipulation`, `statsServer`, `answerServer`, `communityAgentStore`, … | `enabled: true` + server, only if installed. `communityAgentStore` is only for the related-users tab; login and search don't need it |
| `themeTracker` | Leave `enabled: false` (the generated default) unless you have that service |

Use `127.0.0.1` or the real host name rather than `localhost` (see idol-component-setup: IDOL's `Clients=localhost` doesn't cover IPv6 `::1`). The generated file uses `localhost` in every server block: `content`, `login.community`, `view` (and `view.connector`), `communityAgentStore`, `queryManipulation`, `statsServer`, `answerServer`, `entitySearch`, `controlPoint`. Replace it with `127.0.0.1` in each block you use; the enabled ones must be correct.

## 4. Roles and users (in Community)

**Find never creates its roles.** Create them in Community:
```
aci_write RoleAdd {"RoleName": "FindUser"}                              (also FindBI, FindAdmin)
aci_write RoleAddUserToRole {"RoleName": "FindUser", "UserName": "NAME"}
aci_read  UserRead {"UserName": "NAME", "RoleList": "true"}             (check)
aci_read  UserReadUserList {}                                           (all users)
aci_read  RoleGetUserList {"RoleName": "FindUser"}                      (a role's users)
```
`RoleAdd` for a role that exists answers "Role Exists" and changes nothing.
If a request is refused, ask the user to allow it or to create the roles themselves.

**Users and their passwords:** follow idol-access, `reference/users.md`. It says who creates the users and where their passwords are kept.

| Role | Gives |
|---|---|
| `FindUser` | Logging in and searching. **Required:** users with only FindBI or FindAdmin can't log in |
| `FindBI` | Dashboards, saved searches, the extra result tabs (topic map, sunburst, trending, table) |
| `FindAdmin` | The Settings page and admin APIs (customization reload, logos) |

Create at least one user with all three, and one with only `FindUser` to see the end-user experience.

## 5. Verify end to end

**Make Find reachable as each kind of user:** follow idol-access, `reference/connections.md` (Find), then `find_login` as a user with all three roles and as one with only FindUser. A refused login means the user name or password doesn't match Community, or the user lacks `FindUser`.

Then `find_read` as each user, checking the HTTP status:

| Step | `find_read` path | Expect |
|---|---|---|
| Databases | `/api/public/search/list-indexes` | Your Content databases, with document counts. Content's stock `News` and `Archive` show here too: remove them from `content.cfg` if unused (idol-index), or list them in `uiCustomization.defaultDeselectedDatabases` |
| Search | `/api/public/search/query-text-index/results?text=TERM&indexes=DB&start=1&max_results=5&summary=context&auto_correct=false&total_results=true` | Results and `totalResults`. The parameter is `text`, not `queryText` |
| Filters | `/api/public/parametric/values?fieldNames=FIELD&databases=DB&queryText=*` | Values. `databases` is required. An empty list usually means the field isn't parametric in Content: `aci_read GetQueryTagValues {"FieldName": "FIELD", "Text": "*"}` then warns "not a parametric field" (idol-index sets field types) |
| Date filter | the Search row's path plus `&min_date=2020-01-01T00:00:00Z&max_date=2024-12-31T23:59:59Z` | Fewer results, all in range. The dates are ISO-8601 date-times: a plain `2020-01-01` answers 400 |
| Preview | `/api/public/view/viewDocument?reference=REF&index=DB&part=DOCUMENT` | 200 HTML. `part` is required. URL-encode the reference |
| Roles | `/api/bi/saved-query` as the FindBI user, then as the FindUser-only one | 200 for FindBI; 403 for FindUser only |

Then look at the UI as each kind of user: a screenshot of the start page and of a search (idol-access, `reference/browser.md`). Previews of web references depend on View being able to fetch them.

## 6. Next

- **Load data:** idol-index.
- **Tailor the UI** to the data: find-customize says which skill does what (find-fields-and-filters, find-result-templates, find-dashboard, find-branding).
- **Change Find's code** (banner, favicon, tab title, product name, layout) **or build a patched Find:** ask before going that way. Change the source under `webapp/`, rebuild with `dev-build-docker/` (section 1), then stop Find, replace `find.war` with `webapp/idol/target/find.war` and start it again. The Find home directory is kept.
- **Look up a setting:** `config.schema.json` inside `find.war` (§3) for `config.json` itself; the Find and IDOL product documentation (HTML help shipped in the `*_Documentation.zip` files) for everything else.

## Common issues

- **Can't search, only Settings:** `login.method` is still `"default"`, or Community isn't reachable.
- **Users can log in but see nothing to search:** no databases selected (a blank "filters applied" chip), or Content has no data. Keep the Databases filter enabled so users can fix the selection.
- **New users can't log in:** missing the `FindUser` role. Find doesn't create roles.
- **Changes don't show:**
  - `config.json` edits need a config reload: `find_admin {"method": "POST", "path": "/api/admin/config/config/reload"}` as a user with FindAdmin (or a restart);
  - `customization/*.json` edits need a reload: `find_admin {"method": "POST", "path": "/api/admin/customization/config/reload"}` as a user with FindAdmin;
  - stylesheets are cached by browsers for an hour.
