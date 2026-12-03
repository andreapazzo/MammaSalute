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
bottom. It's ~2400 lines, no modules, no framework — just a hand-rolled SPA router over global state.

- **Global state** — a single `S` object (`S.screen`, `S.user`, `S.token`, `S.sheetId`, `S.data`, `S.form`,
  `S.chartTab`, `S.saving`) is the source of truth. There's no reactivity/virtual DOM: screens are rendered by
  calling `html(id, markup)` to overwrite `innerHTML` with a template string.
- **Router** — `go(screen)` sets `S.screen`, tears down Chart.js instances (`destroyCharts()`), and dispatches
  to one of the `render*` functions via the `render` map. Add a new screen by adding a `render*` function, wiring
  it into that map and adding it to the `NAV` table.
- **Mamma / Bimbo modes** — the app has two sections sharing one login and one spreadsheet. `S.mode`
  (`'mamma'|'bimbo'`, persisted in `ms_mode`) picks the bottom-nav set from `NAV` and the theme (`body.baby`
  overrides `--mauve`/`--mauve-dk` with blue). `setMode()` rebuilds the nav; `go()` switches mode automatically
  based on the target screen (`BABY_SCREENS`), except for `settings`. The baby section is opt-in from the
  Settings screen (`renderSettings`, ⚙️ in the app bar) — `babyOn()` reads `ms_baby_on`; baby name/birth date
  are `ms_baby_name`/`ms_baby_birth`, sex is `ms_baby_sex` (`M`/`F`; `F` adds `body.girl` → pink theme and
  "BimbaSalute" title, unset/`M` = blue). These are device-local preferences, not stored in the sheet.
  `setChrome()` shows the 🤰/👶 switch and ⚙️ only once the user is signed in.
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
- **Extra tabs helper** — `ensureTab(title, headers, cacheKey, color)` finds/creates a tab (ID must be the last
  header column, which gets hidden) and caches its gid in localStorage; `deleteRowById(title, gid, idCol, id)`
  deletes a row by app-generated ID. Contrazioni, Pannolini, Poppate, Medicine and Crescita all use them.
- **Bimbo: Poppate / Medicine** — built on a generic offline-queue helper: `QT.feed` / `QT.med` configs (sheet,
  headers, gid/queue localStorage keys, `row`/`parse` mappers) driven by `qtLoad`, `qtFlush`, `qtAdd`, `qtDelete`,
  `qtUpdateSync`; `flushBabyQueues()` flushes them together with Pannolini. Tab `Poppate` (`FEED_HEADERS`:
  `Data, Ora, Tipo, Durata (min), Quantità (ml), Note, ID`; Tipo `Seno sinistro|Seno destro|Biberon` ↔ `sx|dx|bib`
  via `parseFeed`; queue `ms_feed_queue`, gid `ms_fgid`). Tab `Medicine` (`MED_HEADERS`: `Data, Ora, Medicina, Note,
  ID`; queue `ms_med_queue`, gid `ms_mgid`). The configured medicine list is a device-local preference
  (`ms_meds`, JSON array, defaults `DEFAULT_MEDS`) edited in Settings; log rows store the medicine name, so removing
  one from the list keeps its history.
- **Bimbo: Pannolini** — tab `Pannolini` (`DIAP_HEADERS`: `Data, Ora, Tipo, Note, ID`; Tipo is `Pipì`, `Cacca`
  or `Pipì + Cacca`, parsed back by `parseTipo`). One tap = one entry; same offline-queue pattern as contractions
  (`ms_diap_queue`, `flushDiapQueue()`, gid cached in `ms_dgid`).
- **Bimbo: Crescita** — tab `Crescita` (`GROWTH_HEADERS`: `Data, Peso (kg), Altezza (cm), Note, ID`, gid in
  `ms_ggid`), saved directly like Rilevamenti. The first entry of `NAV.bimbo` (`BABY_HOME`, Poppate) is the
  baby section's landing screen. Weight input > 100 is treated as grams. Baby tabs are created/loaded
  by `loadBaby()` only when the section is enabled; its errors never block the app.
- **API access** — `gFetch()` is the sole fetch wrapper: attaches the bearer token, and on a 401 clears
  `sessionStorage`/`S` and forces re-auth. All Sheets/Drive calls go through it.
- **Charts** — Chart.js (loaded from a CDN) renders line charts for the three metrics on the "Grafici" screen;
  instances are tracked in module-level `pesoChart`/`presChart`/`circChart`/`babyChart` and must be destroyed before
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
