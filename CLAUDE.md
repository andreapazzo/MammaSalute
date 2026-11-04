# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

MammaSalute is a single-page PWA (Italian-language) for tracking weight, blood pressure, and abdominal
circumference during pregnancy. There is no build step, no package manager, and no backend server — the
entire app is client-side and syncs data directly to the user's own Google Sheets file via the Sheets/Drive
REST APIs, authenticated with Google Identity Services (OAuth2 implicit token flow).

## Running / testing locally

There is no build process. Serve the directory statically and open it in a browser:

```bash
python3 -m http.server 8080
# then open http://localhost:8080
```

HTTPS (or localhost) is required for the PWA/service worker and for Google OAuth to work. There are no
automated tests, linter, or CI in this repo — verify changes manually in the browser.

To test the OAuth/Sheets integration end-to-end you need a Google Cloud OAuth Client ID with Sheets API and
Drive API enabled, and the test origin added to "Authorized JavaScript origins" (see README.md for the full
one-time setup). The Client ID is hardcoded in `index.html` as `CLIENT_ID`.

## Architecture

Everything lives in **`index.html`**: CSS in a `<style>` block, all app logic in one `<script>` block at the
bottom. It's ~1260 lines, no modules, no framework — just a hand-rolled SPA router over global state.

- **Global state** — a single `S` object (`S.screen`, `S.user`, `S.token`, `S.sheetId`, `S.data`, `S.form`,
  `S.chartTab`, `S.saving`) is the source of truth. There's no reactivity/virtual DOM: screens are rendered by
  calling `html(id, markup)` to overwrite `innerHTML` with a template string.
- **Router** — `go(screen)` sets `S.screen`, tears down Chart.js instances (`destroyCharts()`), and dispatches
  to one of the `render*` functions (`renderHome`, `renderAdd`, `renderCharts`, `renderHistory`). Add a new
  screen by adding a `render*` function and wiring it into the `render` map in `go()`.
- **Auth flow** — `startAuth()` restores a session from `localStorage` (`ms_tok`/`ms_tok_exp`/`ms_usr`/`ms_sid`,
  via the `LS` helper) if the token hasn't expired, otherwise shows `renderAuth()` — which, when the user is
  already known, is a one-tap "Continua" that calls `requestAccessToken({prompt:'', login_hint})`. A 401 calls
  `sessionExpired()` (drops only the token, keeps user/sheet). Only `signOut()` clears everything. `signIn()` uses `google.accounts.oauth2.initTokenClient` to get an access token, then
  `afterAuth()` calls `findOrCreate()` (locates or creates the user's "MammaSalute - Monitoraggio Gravidanza"
  spreadsheet via the Drive API, then Sheets API) followed by `loadData()`. The Google access token (implicit flow,
  no refresh token, no backend) lives ~1h; past that the user re-enters with one tap.
- **Data model** — one row per measurement in a sheet named `Rilevamenti`, columns defined by `HEADERS`
  (`Data, Settimana, Peso, Sistolica, Diastolica, Note, ID, Circonferenza`). Peso/pressione/circonferenza are
  each independently nullable — a single check-in can record just one of the three metrics. Column `G` (`ID`)
  is an app-generated row identifier (`newRowId()`) used for deletion, since Sheets rows have no stable ID;
  `backfillRowIds()` retrofits IDs onto older rows that predate that column. `ensureHeaders()` migrates the
  header row in place when older sheets are missing the `ID` or `Circonferenza` columns — when adding a new
  tracked field, extend `HEADERS`, `loadData()`'s row mapping, `appendEntry()`, and `ensureHeaders()` together.
- **Contrazioni** — a separate `Contrazioni` tab in the same spreadsheet (`CONTR_HEADERS`: `Data, Ora inizio,
  Ora fine, Durata (sec), Intervallo (min), ID`), created on demand by `ensureContrSheet()` (its gid is cached
  in `ms_cgid` and used for row deletion). The timer screen (`renderContractions`) keeps the in-progress start in
  `ms_contr_active`; each finished contraction goes first into a localStorage queue (`ms_contr_queue`) and is then
  sent by `flushContrQueue()` (uses `gFetch(..., {quiet401:true})` so an expired token doesn't kick the user out
  mid-labor — the queue is flushed after re-auth / on `online`).
- **API access** — `gFetch()` is the sole fetch wrapper: attaches the bearer token, and on a 401 clears
  `sessionStorage`/`S` and forces re-auth. All Sheets/Drive calls go through it.
- **Charts** — Chart.js (loaded from a CDN) renders line charts for the three metrics on the "Grafici" screen;
  instances are tracked in module-level `pesoChart`/`presChart`/`circChart` and must be destroyed before
  re-rendering (`destroyCharts()`) to avoid canvas reuse errors.
- **PWA shell** — `manifest.json` declares the installable app metadata/icons; `sw.js` is a standalone service
  worker (cache-first for static assets, network-first for navigations and all Google-domain requests) bumped
  via `CACHE_NAME` whenever cached assets change. `index.html` registers it and handles the
  `beforeinstallprompt` install banner.

## Working in this codebase

- Keep everything in the single `index.html` file — this project deliberately has no bundler/build step.
- Never commit a real OAuth Client ID change without updating README.md's setup instructions if the flow
  changes; conversely, don't invent a new Client ID — the current one in `CLIENT_ID` is the real deployed app.
- When touching the sheet schema, remember existing users have live spreadsheets with the old column layout —
  changes must go through the `ensureHeaders()` migration path, not assume a fresh sheet.
