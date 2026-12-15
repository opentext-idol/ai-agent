---
name: find-ui-check
description: See what OpenText Find actually shows a given user. Open any Find page (search, dashboard, settings) as that user in a headless browser, or interact with it (menus, tabs, sorting, typing), and check the screenshot, console errors, failed requests and computed styles. Use after any Find configuration, template, dashboard, logo or deployment change, when a user reports something odd in the Find UI, or to compare what different roles see.
---

# Checking the Find UI

API checks alone miss real problems: a dashboard list that rendered nothing, unwanted filters, a stale database selection, a cached stylesheet. After a change, look at the page as the affected kind of user.

## Rules (read first)

1. **Look at the screenshot**, not just text or logs. Layout problems only show in the picture. Describe what you see in it.
2. **Check as each kind of user the change affects.** A FindBI user and a FindUser-only user get different UIs (result tabs, dashboards, splash page, big logo). Pick one user per role from those idol-access says exist.
3. **How to open a page, read it and click in it is in the idol-access skill, `reference/browser.md`.** Load idol-access first. It also says how the browser is logged in as the user.
4. **Click only what the check needs.** A click acts as that user and can save or delete their searches. Change Find's configuration with `find_admin`, never by clicking through the Settings page.

## Pages

| Page | Path |
|---|---|
| Search results | `/public/search/query/<text>` (the page rewrites its URL afterwards). A FindBI user's search can open on another tab (e.g. Topic Map): click **List** before checking results |
| Splash / start page | `/public/search/splash`. FindUser-only users get the big logo and a search box. FindBI users get only the logo: they search from the top bar's menu, or open `/public/search/query/<text>` directly |
| A dashboard | `/public/dashboards/<Dashboard Name>` (FindBI only: a FindUser-only user is sent to the start page). URL-encode spaces: `/public/dashboards/Films%20Overview` |
| Settings | `/config` (FindAdmin) |
| Login page | `/loginPage` (Find shows it even to a logged-in user; the page rewrites its URL to `/login`) |

Window size matters for dashboards: they scale to the window. Test a realistic size such as 1400×900, and one at about 800 px wide if layout changed. Let a page settle before reading it: about 10 s for a search, 15 s or more for a dashboard.

## Useful selectors and expressions

- **Result count:** `(document.body.innerText.match(/Showing [\d,]+ to [\d,]+ of [\d,]+ results/) || [])[0]`.
- **Highlighted terms:** `.search-text` (count, and computed `color` and `background-color`).
- **Open a result's preview:** click the result's title, `h4.result-header`, matched by its text too (e.g. "Carnivale"). The result must be on the page you're looking at (e.g. still there after a filter).
- **Filter sidebar:** a filter's heading is `.collapsible-header` (its text is the display name, e.g. `GENRE (79)`); click it to open the filter. Its values are `.parametric-value-element`, with the value's text in `.parametric-value-text`.
- **Rendered dashboard list items:** `JSON.stringify([...document.querySelectorAll('.results-list')].map(e=>[...e.querySelectorAll('h4')].map(h=>h.innerText).filter(Boolean)))`.
- **Clicking by text alone can hit the wrong element:** a search term also appears in the concept chip and the search box, and a filter value in the "filters applied" list. Give a selector as well as the text.
- **Menus, dropdowns and tabs** (the sort menu, result tabs, filter headings) open on a click; wait a second before the screenshot.
- **Keep what you read small:** a results page's visible text is about 10,000 characters. Read one thing with a selector or an expression instead.

## What to check

| After | Look for |
|---|---|
| Any change | No console errors or exceptions; no `/api/` or `/customization/` response that failed or answered ≥ 400. Failed images from other sites (e.g. Wikipedia thumbnails) are the data's, not Find's |
| `config.json` (fields, filters, sorting, tabs) | The sidebar filter list and their display names; the sort menu (click the current sort, e.g. `by relevance`, then screenshot); the result tabs (click each tab's label). Repeat as a FindUser-only user |
| A filter works | Read the result count, click the filter's heading (e.g. `GENRE`) to open it, click a value (selector and text), wait 3 s, read the count again and take a screenshot: the count drops and the value shows under "Filters applied". The counts next to values are Content's estimates and can be far off on fields with many values (find-fields-and-filters); compare the result count, not the value's count |
| Templates | Result cards show the template's fields (e.g. "Directed by"); `find_read /api/public/customization/result-templates` lists the files |
| Dashboards | Every widget shows data. Results-list widgets hide items that don't fit: count the rendered titles per list (the expression above) |
| Highlight colours | On a results page (the List tab), `.search-text` matches at least once and its computed colours are yours (as `rgb(…)`) |
| Logos | Visible in the screenshot; no failed `/api/public/customization/logo/` request |
| A deployment | `find_read /public/` loads its scripts from `static-<new build number>/`. Use a fresh browser profile so cached stylesheets can't fool the check |
| "Something odd" reports | Reproduce the user's exact path and role. Check the requests: e.g. a search request without `indexes=` means the user's database selection is empty. Compare a request's parameters and response with Find's OpenAPI specification (idol-access, "Find's API") |

Aborted requests (`net::ERR_ABORTED`) when switching tabs are normal.

**Previews** (`/api/public/view/viewDocument`) depend on View fetching the document's source: for web references (e.g. Wikipedia URLs) a 500 can mean the site refused or rate-limited View's fetch. Check View's `logs/application.log` before calling it a Find problem.

Tell users who report a style change "not working" to hard-refresh: `app.css` is cached in their browsers for an hour.

## If no browser is available

Do the API checks with `find_read`, then tell the user exactly which pages to look at, as which user, and what to check.
