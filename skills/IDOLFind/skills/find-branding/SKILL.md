---
name: find-branding
description: Brand OpenText Find - replace the logos (big, small, splash footer, login - sizes, backgrounds, upload and apply through Find's admin API), change the search-term highlight colours and other LESS stylesheet variables (customization/style.json), and set the message of the day. Covers how to prove Find serves the new logos, colours and other stylesheet changes. Use when asked to rebrand, re-skin or theme Find, change its logo, name, colours or stylesheet, or set a banner message. Settings only, no code: banner images, favicon, tab title or product name need code changes to Find, which these skills don't cover.
---

# Find: logos, highlight colours, stylesheet variables and message of the day

## Rules (read first)

1. **Logos are drawn at their native pixel size** in fixed boxes. Make them exactly **240×45** (big), **100×20** (small), **229×55** (splash footer) and **229×55** (login), as PNG.
2. **Logo changes go through the admin API** (`find_admin`) as a user with FindAdmin, not by copying files. They apply immediately.
3. **The style file is `customization/style.json`** (not `styles.json`). It needs a **reload**; browsers cache the stylesheet for an hour, so users must hard-refresh.
4. **Check what Find serves**, not just what you wrote: the served logo bytes and the served CSS.
5. **Load the idol-access skill before the first request.** It says how to make the requests written here as `find_read` and `find_admin`, and which Find users exist. If no idol-access skill is available, stop and point the user to the skills README.

## Logos

| Logo | Size | Where it shows | Background it sits on |
|---|---|---|---|
| `BIG_LOGO` | 240×45 | splash/start page, and the main page for users without FindBI | light |
| `SMALL_LOGO` | 100×20 | the navigation bar, top left | dark (blue gradient) |
| `SPLASH_FOOTER_LOGO` | 229×55 | the bottom of the splash screen | light |
| `LOGIN_LOGO` | 229×55 | the login page, top of the right-hand panel | dark grey (LESS `@loginPanelColour`, `rgb(48, 57, 60)`; settable through `variables` below) |

Make them with any image tool (e.g. Pillow, ImageMagick, Inkscape): a wordmark in a readable weight (the small logo is only 20 px high, so use a mark or a short word there), **transparent background** (a solid box shows as a patch on the navigation bar's gradient), dark text for the big and splash footer logos, and light text for the small and login ones.

Upload each (`file` is an absolute path; it's sent as the multipart field `file`), then make Find use them, all as a user with FindAdmin:
```
find_admin {"method": "POST", "path": "/api/admin/customization/assets/BIG_LOGO",           "file": "/abs/path/big.png"}     # 201; 409 = a file of that name exists: repeat with PUT
find_admin {"method": "POST", "path": "/api/admin/customization/assets/SMALL_LOGO",         "file": "/abs/path/small.png"}
find_admin {"method": "POST", "path": "/api/admin/customization/assets/SPLASH_FOOTER_LOGO", "file": "/abs/path/footer.png"}
find_admin {"method": "POST", "path": "/api/admin/customization/assets/LOGIN_LOGO",         "file": "/abs/path/login.png"}
find_admin {"method": "POST", "path": "/api/admin/customization/config", "body": "{\"assets\": {\"BIG_LOGO\": \"big.png\", \"SMALL_LOGO\": \"small.png\", \"SPLASH_FOOTER_LOGO\": \"footer.png\", \"LOGIN_LOGO\": \"login.png\"}}"}     # 204
```
The names in the last call are the uploaded file names. `find_read /api/admin/customization/assets/BIG_LOGO` lists the files uploaded for that logo.

## Highlight colours and other stylesheet variables

`customization/style.json` in the Find home directory:
```json
{
  "variables": { },
  "termHighlightColor": "#1B2A4A",
  "termHighlightBackground": "#FDE7D0"
}
```
- `termHighlightColor`/`termHighlightBackground` are plain CSS colour values. **No extra quotes inside the strings**: Find copies the value into the CSS as-is, so `"'#FDE7D0'"` produces an invalid rule that browsers drop. Find's own default file has `"''"` in both: that is its "unset" value (an empty rule, so Find's built-in colours apply). Replace it with your colour.
- `variables` lets you set **any** LESS variable the stylesheet uses, not just colours (e.g. fonts, spacing, sizes) — anything the `.less` files reference, including ones Find ships with as well as ones added to a customised stylesheet build. Keys must not clash with Find's built-in LESS variable names (e.g. `termHighlightColor`, `staticResourcesPath`) or config generation fails.
- `simpleVariables` is **deprecated**: it still works (keys are prefixed with `USER_CUSTOM_` so they never clash), but prefer `variables` for new configuration.
- Reload: `find_admin {"method": "POST", "path": "/api/admin/customization/config/reload"}` (answers 204).

## Not covered by these settings

The start page's banner photo, the browser tab title and icon, and the product name are part of Find's build, not its customization settings. Changing them is a source change to Find and a rebuilt `find.war` (`dev-build-docker/`, see find-setup): say so and ask before going down that route. Never edit files inside a deployed `find.war`.

## Message of the day

`"messageOfTheDay": {"message": "Spring sale: 20% off tents"}` in `config.json` (shown in the navigation bar; optional `"cssClass"`, e.g. `"text-info"` or `"text-warning"`). Needs a config reload, `find_admin {"method": "POST", "path": "/api/admin/config/config/reload"}` (find-fields-and-filters skill, "Apply").

## Done means (collect this evidence)

1. **Find uses your logos:** `find_read /api/admin/customization/assets/BIG_LOGO` lists your file (same for `SMALL_LOGO`, `SPLASH_FOOTER_LOGO`, `LOGIN_LOGO`), the config call answered 204, and `find_read /api/public/customization/logo/BIG_LOGO/current` answers HTTP 200. Its body is the image: if idol-access can save a binary reply to a file, its `sha256sum` matches your PNG's; if not, don't try to compare it. The screenshots in item 3 show which logo is served.
2. **Find serves your colours (and any other stylesheet variables):** open a results page (e.g. `/public/search/query/<a common word>`) in the browser as the **FindUser-only** user (idol-access, `reference/browser.md`; a FindBI user's search page can open on another tab, e.g. Topic Map, where nothing matches) and read `.search-text`: the count of matches is above 0, and its computed `color` and `background-color` are your colours (as `rgb(…)`). If you set other `variables`, check the computed style of an element they affect in the same way (e.g. `font-family` on `body`). (`app.css` itself, at `/customization/style/app.css`, is about 400 KB: save it to a file and search it if you need a rule, but the computed style is the proof that matters.)
3. **It looks right:** screenshots (idol-access, `reference/browser.md`), opened and checked, of the start page and a search results page as a FindUser-only user (big logo, highlighted terms, splash footer logo), the login page (`/loginPage`: the login logo, on the dark panel), and the search page as a FindBI user (small logo in the navigation bar). Note anything that looks off, e.g. a logo with a visible box behind it.
