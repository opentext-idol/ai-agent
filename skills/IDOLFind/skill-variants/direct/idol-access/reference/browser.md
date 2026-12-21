# Looking at Find as a user (direct)

You drive a browser yourself, logged in as a Find user.

## Rules

1. **Use a fresh browser profile** (a new temporary folder) each time, so cached CSS and saved state from earlier runs can't hide or fake a result. Delete it afterwards.
2. **Don't type passwords into the page or screenshot the login form filled in.** Log in over HTTP (SKILL.md, "Log in to Find") and give the browser the session cookie.
3. **Don't use the user's own browser or profile** unless they ask you to.
4. **Open every screenshot** (read the PNG) and describe what you see. Layout problems only show in the picture.

## Choosing a browser

Use the first that's available:
1. **A browser tool this agent already has**, if it can set a cookie: give it the user's `FINDSESSIONID` (below) and open the page. If it can only type into pages, use 2 or 3 instead (rule 2).
2. **Playwright or Puppeteer**, if installed: add the cookie (below) to the context, then open the page.
3. **Headless Chrome/Chromium over the DevTools protocol**, with no packages (Node 22+ has `fetch` and `WebSocket` built in). Write a small script that:
   1. Reads the `FINDSESSIONID` value from the user's cookie jar (`$S/jar-NAME.txt`, the last field of its line).
   2. Starts Chrome: `--headless=new --remote-debugging-port=0 --user-data-dir=<fresh temp dir> --window-size=1400,900 about:blank`. Port 0 avoids clashes; Chrome prints `DevTools listening on ws://127.0.0.1:<port>/…` on stderr.
   3. `GET http://127.0.0.1:<port>/json/list`, and connects a WebSocket to the page target's `webSocketDebuggerUrl`.
   4. Sends `Runtime.enable`, `Network.enable`, `Page.enable`, then `Network.setCookie {name: "FINDSESSIONID", value, domain: "127.0.0.1", path: "/", httpOnly: true}` and `Page.navigate {url}`.
   5. Collects `Runtime.consoleAPICalled` (console errors), `Runtime.exceptionThrown`, `Network.responseReceived` (the status of `/api/` and `/customization/` requests) and `Network.loadingFailed`.
   6. Waits (10–12 s for search pages, 15 s+ for dashboards), runs the checks with `Runtime.evaluate`, and saves `Page.captureScreenshot` (base64 PNG) to a file.
   7. Closes the socket, stops Chrome, waits for it to exit, and deletes the profile folder.

   Keep the script in your own working folder, with the page path, the user and the checks as arguments, so you can reuse it.

## Checks

Read the page without changing it, with `Runtime.evaluate` (or the browser tool's equivalent). Wrap the expression in `JSON.stringify(…)` and pass `returnByValue: true`, so the result comes back as one string:
- **Count and text:** `document.querySelectorAll('<selector>').length`, and `.innerText` of the first match.
- **Computed style:** `getComputedStyle(document.querySelector('<selector>')).backgroundColor` (colours come back as `rgb(…)`).
- **Errors:** report console errors, exceptions, and `/api/` or `/customization/` responses with status ≥ 400. Failed images from other sites (e.g. Wikipedia thumbnails) are the data's, not Find's. Aborted requests (`net::ERR_ABORTED`) when switching tabs are normal.

## Interacting

**Click with real mouse events.** `element.click()` through `Runtime.evaluate` opens some menus (e.g. the sort menu) but not others: the filter headings in the sidebar ignore it. Do what a user does: get the element's centre from `getBoundingClientRect()` (scroll it into view first), then send `Input.dispatchMouseEvent` `mousePressed` and `mouseReleased` there (`button: "left"`, `clickCount: 1`). Wait a second before the next step or the screenshot. A click acts as that user and can save or delete their searches, so click only what the check needs. If something won't open headless, check the same thing through the API and say so.

The find-ui-check skill lists the pages and what to check after each kind of change.
