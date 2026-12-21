# Looking at Find as a user (kd)

kd opens Find pages in its own headless browser, logged in as an identity: no password is needed and none should be used. Don't use a browser of your own.

- **`find_screenshot`** (read) opens a page and looks.
- **`find_browse`** (write) does the same, then runs `steps` as that user. Its clicks act as that user and can save or delete their searches, so click only what the check needs. Changes to Find's configuration and logging out are blocked in the browser; they go through `find_admin`.

```
find_screenshot {"connection": "find", "identity": "viewer", "path": "/public/search/query/heist",
                 "checks": [{"selector": ".search-text", "styles": ["color", "background-color"]}]}
find_browse     {"connection": "find", "identity": "curator", "path": "/public/search/query/heist",
                 "steps": [{"action": "click", "text": "by relevance"}, {"action": "screenshot"},
                           {"action": "click", "text": "newest first", "seconds": 4}]}
```

- **Reply:** a JSON summary, then the screenshots as images. The summary has the page's final `path` and `title`, `consoleErrors`, `exceptions`, `failedRequests` (status ≥ 400, or failed loads) and `blockedRequests` (each only when it has entries: a missing one means none), one result per check and step, and the saved screenshot files (in the kd output folder; keep their paths for your report). **Open every screenshot** and describe what you see.
- **Options:** `width`/`height` (default 1400×900), `waitSeconds` (default 10: let the page load its data; use 15+ for dashboards), `checks`, `text: true` (the page's visible text).
- **Checks** read without changing anything: for each CSS selector, how many elements match, the first one's text, and the computed `styles` you name (e.g. `color`, `background-color`, `width`, `font-family`, `background-image`). Colours come back as `rgb(…)`.
- **Steps** (`find_browse`), in order, then the final screenshot and checks:
  - `click`: a `selector`, and/or `text` the element contains (the innermost match is clicked). Real mouse clicks, so menus, dropdowns and tabs open. Waits 1 s after (`seconds` to change it). Give a selector with the text, e.g. `{"action": "click", "selector": "h4.result-header", "text": "Carnivale"}` to open that result's preview.
  - `type`: `text` into the element at `selector`. `key`: `text` = `Enter`, `Escape`, `Tab`, `ArrowDown`, `ArrowUp` or `Backspace`.
  - `wait`: `seconds`. `navigate`: another `path` (waits like the first page). `screenshot`: adds one at that point.
  - `evaluate`: a JavaScript `expression`; its value is returned (e.g. counting rendered items).
  - A step that fails reports an `error` and the rest still run.
- The browser starts with a fresh profile every call, so a cached stylesheet can't fool a check.
- **Login:** if the reply says the identity isn't logged in and gives a login URL, give it to the user, wait for them to log in, and call again.

The find-ui-check skill lists the pages, useful selectors, and what to check after each kind of change.

If `find_screenshot` isn't offered (an older kd server, or no Chrome on the kd host: the call says so), do the API checks with `find_read` and tell the user which pages to look at, as which user, and what to check. Don't drive a browser with a password yourself.
