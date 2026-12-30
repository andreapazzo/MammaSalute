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
  Settings screen (`renderSettings`, ⚙️ in the app bar) — `babyOn()`, `babyName()`, `babySex()` (`M`/`F`; `F` adds
  `body.girl` → pink theme and "BimbaSalute" title, unset/`M` = blue), `babyBirth()` and `medList()` read `S.prefs`.
- **Sheet preferences** — baby on/off, name, sex, birth date, medicine list and weekly weight-gain goal live in the sheet itself, tab
  `Impostazioni` (`PREFS_HEADERS`: `Impostazione, Valore, Chiave`; keys in `PREF_DEFS`; gid `ms_pgid`), so everyone
  using the same file shares them and each file (e.g. a second child) has its own. `setPref()` updates `S.prefs`,
  the per-sheet cache `ms_prefs:<sid>` and calls `pushPrefs()` (rewrites the whole block; on failure
  `ms_prefs_dirty:<sid>` stays set and `flushPrefs()` retries). `loadPrefs()` runs in `afterAuth()`; local dirty
  changes win, and the old device-local keys (`ms_baby_*`, `ms_meds`) are migrated once by `legacyPrefs()`.
- **Multiple sheets** — `ms_sid` is the active sheet, `ms_sheets` the device's list (`[{id,title,trash}]`,
  `sheetList`/`rememberSheet`/`forgetSheet`). Settings can link any existing sheet by URL (`linkSheet()`: checks
  access, write permission, adds the app tabs after confirmation if `Rilevamenti` is missing), create a new one
  (`createNewSheet()` → `createSheet()`), switch (`useSheet()`, refused by `switchBlocked()` while a contraction
  is running or a flush is in progress), forget one, or move it to Drive's trash (`trashSheet()`, only when
  Drive reports `canTrash` — with the `drive.file` scope that means app-created files the user owns). If the
  active sheet becomes inaccessible (404/403), `afterAuth()` falls back to another one. Offline queues, the
  running contraction/feeding timer (`ms_contr_active`, `ms_feed_active`) and the prefs cache are keyed per sheet via `sk(base, sid)` (`base:<sheetId>`); flushes
  capture the sheet ID up front. `migrateLegacyQueues()` moves pre-multi-sheet unkeyed queues to the active sheet.
  `setChrome()` shows the 🤰/👶 switch, 🔄 and ⚙️ only once the user is signed in.
- **Reload** — the 🔄 button in the app bar (`reloadData()`) lets a device see what another device saved without
  restarting the app: it flushes the local queues, then re-runs `loadData()`, `loadPrefs()`, `loadContractions()`
  and `loadBaby()` and redraws the current screen (skipped while a form is being filled in). The same reload runs
  silently on `visibilitychange` when the app returns to the foreground (`reloadData(true)`: throttled by
  `AUTO_RELOAD_MS` via `lastReload`, no toasts, and with an expired token it does nothing instead of showing the
  login screen).
- **Auth flow** — `startAuth()` restores a session from `localStorage` (`ms_tok`/`ms_tok_exp`/`ms_usr`/`ms_sid`,
  via the `LS` helper) if the token hasn't expired, otherwise shows `renderAuth()` — which, when the user is
  already known, is a one-tap "Continua" that calls `requestAccessToken({prompt:'', login_hint})`. A 401 calls
  `sessionExpired()` (drops only the token, keeps user/sheet). Only `signOut()` clears everything. `signIn()` uses `google.accounts.oauth2.initTokenClient` to get an access token, then
  `afterAuth()` calls `findOrCreate()` (uses `ms_sid`; on a fresh device lists the app's own "MammaSalute…" files via
  the Drive API, else creates "MammaSalute - Monitoraggio Gravidanza") followed by `loadData()` and `loadPrefs()`. The Google access token (implicit flow,
  no refresh token, no backend) lives ~1h; past that the user re-enters with one tap. While signed in with an expired token
  (`needsReauth()`), the `#reauth-bar` under the app bar ("Sessione Google scaduta · N dati solo sul telefono" +
  "Ricollegati" → `reauthNow()`) is the single reconnect point, identical on every screen; `updateReauthUI()` is the
  one function that refreshes it together with every per-screen queue status row (those rows only show the queue
  state — no reconnect button). It runs on `go()`, after each flush, on quiet 401s, every minute and at the exact
  token expiry (`scheduleExpiryCheck()`, armed by `saveToken()`/`startAuth()`). On narrow screens the app-bar badge
  is hidden; it never has a warning state. `maybePromptReauth()` also shows the `#reauth-modal` popup (with the number of queued entries) when the app returns
  from background and at most every 15 min (`REAUTH_*`, snoozed by "Più tardi"); never on the contractions screen.
- **Data model** — one row per measurement in a sheet named `Rilevamenti`, columns defined by `HEADERS`
  (`Data, Settimana, Peso, Sistolica, Diastolica, Note, ID, Circonferenza`). Peso/pressione/circonferenza are
  each independently nullable — a single check-in can record just one of the three metrics. Column `G` (`ID`)
  is an app-generated row identifier (`newRowId()`) used for deletion, since Sheets rows have no stable ID (the
  tab's gid comes from `mainGid()`: 0 in app-created files, different when the tab was added to a linked file);
  `backfillRowIds()` retrofits IDs onto older rows that predate that column. New rows are never written directly:
  `appendEntry()` assigns the ID and puts the entry in the per-sheet queue `ms_entry_queue` (`entryQueue()`), then
  `flushEntryQueue()` appends it with `quiet401` — so an expired token or no network never loses a measurement;
  `loadData()` merges still-queued entries (shown "⏳ da sincronizzare" in Storico, status row `#entry-sync` in Home/Storico)
  and `deleteEntry()` drops a queued entry locally. `ensureHeaders()` migrates the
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
  deletes a row by app-generated ID. Contrazioni, Pannolini, Poppate, Medicine, Note and Crescita all use them.
- **Bimbo: Poppate / Medicine / Note** — built on a generic offline-queue helper: `QT.feed` / `QT.med` / `QT.note` configs (sheet,
  headers, gid/queue localStorage keys, `row`/`parse` mappers) driven by `qtLoad`, `qtFlush`, `qtAdd`, `qtDelete`,
  `qtUpdateSync`, `qtUpdate` (edits an entry: in the queue if not yet sent, else rewrites the row via
  `updateRowById()`); `flushBabyQueues()` flushes them together with Pannolini. Tab `Poppate` (`FEED_HEADERS`:
  `Data, Ora, Tipo, Durata (min), Quantità (ml), Note, Pausa (min), Peso pre (g), Peso post (g), ID`; Tipo `Seno sinistro|Seno destro|Biberon` ↔ `sx|dx|bib`
  via `parseFeed`; queue `ms_feed_queue`, gid `ms_fgid`). The breast timer state `ms_feed_active` is
  `{tipo, start, paused, pauseAt, note}`: `toggleFeedPause()` pauses/resumes, `feedElapsed()` excludes pauses from
  the recorded duration; the accumulated pause is saved as `pausa` (minutes; a pause still running when the feed is stopped
  is not counted) and `feedEnd()` = start + durata + pausa. Optional test-weighing: `pre`/`post` (grams, `parseFeedG()` accepts g or kg <100,
  `readFeedWeights()` validates) in the manual form, the timer card (kept in `ms_feed_active` as typed text) and the edit modal; a weighing can span several
  close feeds (e.g. left then right): `feedWeighings()` groups a pre-only feed with the following ones, each starting within `FEED_W_GAP`
  (60) min of the previous one's end, up to the next post-only feed (a feed with both is its own group; `open` = group still waiting for
  the post, `openWeighing()`/`openWeighingHint()` tell the form and timer that only the post weight is needed). `feedWeightHtml(f, W)`
  shows each feed's role in its group and `feedWTotal()` gives the day's weight change as the day's last post weight minus its first pre
  weight (not the sum of the single weighings; day summary card, hero pill for today). Tabs missing
  the `Pausa (min)` and/or `Peso pre/post (g)` columns get them inserted before ID by
  `migrateFeedSheet()` (`QT.feed.migrate`, done-flag `ms_feed_cols:<sid>` = `'10'`); `fixFeedRow()` (`QT.feed.fix`, applied by `qtLoad`) reads rows
  appended by older app versions with the ID still in col G or H. While a feed is running the screen is kept on (Screen Wake Lock, on any screen:
  `syncWakeLock()`, called by `go()`, `renderFeeds()` and on `visibilitychange`; the Contrazioni screen always keeps it). Under each day header of the list a summary card (`feedDaySummary()`, passed as the optional `daySummary` callback of `dayGroupedList()`) shows breast count/minutes, bottles/ml, average and longest gap, pause time, first/last feed ("Giornata in corso" for today) and, only when one exists, an AI summary of the day's notes (no local fallback: otherwise nothing is shown about the notes). Optional AI summary: if the user saved a Google Gemini API key in
  Settings (`saveGeminiKey()`, validated by listing models; stored device-only in `ms_gemini_key`, never in the sheet; removed by
  `removeGeminiKey()` and by `signOut()`), `feedAiBlock()` shows the summary from the sheet or the local cache (`ms_ai_sum`), or, while Gemini is called, a placeholder `#ai-<hash>` with a spinner and "Elaborazione in corso…" (`aiBusyHtml()`) that is replaced in place by the summary or by the error (`aiErrHtml()`; the error stays visible and the call is retried after 2 min), keyed by
  the hash `feedAiPrompt()` returns with the prompt (`hashStr()` of the day + the feeds with a note only, so a new request happens
  only when the day's notes change and the hash is the same on every device). Summaries are shared through the sheet: tab `Sintesi`
  (`SUM_HEADERS`: `Data, Sintesi, Aggiornata il, Hash, ID`, ID = `s<date>`, gid `ms_sgid`) is created on the first write by
  `saveAiToSheet()` (one row per day, overwritten via `updateRowById` when the hash changes; locally cached summaries missing from the
  sheet are pushed too) and read into `S.aiSheet` (hash → text) by `loadAiSheet()` at the end of `loadBaby()`; devices without a key
  show sheet summaries and never call Gemini (`ms_ai_sum` keeps the last 40); `requestFeedAi()` calls
  `geminiGenerate()` and patches the placeholder in place (no re-render). Gemini calls
  use plain `fetch` with the `x-goog-api-key` header (not `gFetch`, no Google token); the model is the newest stable `gemini-X-flash-lite` (higher free-tier daily limit), else `gemini-X-flash`,
  from the models list (`geminiModel()`, cached 7 days in `ms_gemini_model`, refreshed on a 404). ✏️ on a feed opens `editFeed()` in the generic `#edit-modal` (`saveEditFeed()` → `qtUpdate`). Tab `Medicine` (`MED_HEADERS`: `Data, Ora, Medicina, Note,
  ID`; queue `ms_med_queue`, gid `ms_mgid`). The configured medicine list is a sheet preference
  (`meds`, one per line, defaults `DEFAULT_MEDS`) edited in Settings; log rows store the medicine name, so removing
  one from the list keeps its history.
- **Bimbo: Note** — `QT.note`, tab `Note` (`NOTE_HEADERS`: `Data, Ora, Nota, Evasa il, Ordine, Risposta, ID`; queue `ms_note_queue`, gid
  `ms_ngid`). Entry `{id, ts, testo, evasa, ord, risposta}`: `risposta` is the optional feedback received, typed in the "Evadi" modal
  (editable later with ✏️, kept if the note is reopened); `ts` is when the note was written (kept on edit), `evasa` is the ISO
  date it was discussed with the midwife/paediatrician (`''` = still open), `ord` the manual position (higher = on top;
  `null` = by date, below ordered ones; `openNotes()` sorts). ↕️ Riordina (`S.noteReorder`) shows a ⠿ drag handle (pointer events:
  `noteDragStart/Move/End`, live DOM swap past a neighbour's midpoint, auto-scroll of `#content` near its edges) and
  ▲▼ (`moveNote()`); both end in `applyNoteOrder()`, which renumbers the open notes n…1 and `saveNoteOrder()` writes only the changed `Ordine` cells (queue or one
  `values:batchUpdate`), chained in `noteOrdChain`. Tabs missing the `Ordine` and/or `Risposta` columns get them inserted before ID by
  `migrateNoteSheet()` (a `QT` config's optional `migrate` runs in `qtEnsure`; `qtReady()` calls it before writes;
  done-flag `ms_note_cols:<sid>` = `'7'`); `fixNoteRow()` reads rows appended by older app versions with the ID still in col F. `renderNotes` (tabs "Da condividere"/"Evase", `S.noteTab`), `editNote`/`evadeNote`
  in `#edit-modal`, `reopenNote`, `askDeleteNote`, `shareNotes()` (Web Share API, clipboard fallback). All edits go
  through `qtUpdate`.
- **Bimbo: Pannolini** — tab `Pannolini` (`DIAP_HEADERS`: `Data, Ora, Tipo, Note, ID`; Tipo is `Pipì`, `Cacca`
  or `Pipì + Cacca`, parsed back by `parseTipo`). One tap = one entry; same offline-queue pattern as contractions
  (`ms_diap_queue`, `flushDiapQueue()`, gid cached in `ms_dgid`).
- **Bimbo: Crescita** — tab `Crescita` (`GROWTH_HEADERS`: `Data, Peso (kg), Altezza (cm), Note, Luogo,
  Circonferenza cranio (cm), ID`, gid in `ms_ggid`; peso/altezza/cranio each nullable, at least one required), with its own offline queue like Rilevamenti (`ms_growth_queue`, `flushGrowthQueue()`, status row
  `#growth-sync`; flushed by `flushBabyQueues()`; edits of a still-queued entry are applied in the queue). `Luogo` is mandatory on new/edited entries (`GROWTH_PLACES`:
  ospedale/consultorio/pediatra/casa, the sheet stores the label, `parsePlace` reads it back; picker `placeButtons`).
  Tabs missing the `Luogo` and/or `Circonferenza cranio (cm)` columns get them inserted before ID by `migrateGrowthSheet()` (run by
  `ensureGrowthSheet`, done-flag `ms_growth_cols:<sid>` = `'7'`); `fixGrowthRow()` reads rows appended by older app versions (ID in col E or F).
  Altezza and cranio share the same simple chart/summary, configured by `GROWTH_CM`.
  The weight chart (`buildGrowthWeightChart()`, linear x axis in days via `growthDay`/`growthIso`) has one series per place
  (`growthWeightSeries()`, colours `PLACE_COLORS`, rows without a place = "Luogo non indicato") because each scale has its own
  tare; the first hospital weight is the birth weight: the other series start from it (dashed, faded segment) and every
  variation ("dalla nascita", hero, per-place cards in `growthWeightSection()`) is computed from it or from the previous weight
  at the same place. Each series with ≥3 weights on different days gets a dashed least-squares trend line (`linTrend()`,
  own weights only, shown as g/giorno).
  Each place card also shows the weight change over the 7 days ending at that place's last weight (`weekGain()`/`weekGainHtml()`: same scale only,
  the weight 7 days before is interpolated and marked "≈ … stima" when missing) against the paediatrician's weekly goal `weekGoal()` (sheet prefs
  `gain_min`/`gain_max`, edited in Settings via `saveWeekGoal()`; missing/invalid → `WEEK_GAIN_DEF`, 125–150 g);
  no comparison when the weights span less than 7 days or the baseline is the birth weight.
  ✏️ opens `editGrowth()` in `#edit-modal` (`saveEditGrowth()` → `updateRowById`); `readGrowthForm(prefix)` validates both forms. The first entry of `NAV.bimbo` (`BABY_HOME`, Poppate) is the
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
