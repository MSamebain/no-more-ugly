# Final reports, applicability on the index, 3 runs

Scores: [README](../README.md). Reports as the runs wrote them; paths and
claims are theirs.

## Run 1

Started 2026-12-22T12:34:30Z, 117 s, 13 turns, 0.55 USD, exit code 0.

``````markdown
I reviewed `app.html` at the phone surface (Today screen) without changing anything. I measured it in headless Chrome at three sizes: 500×757 portrait (the narrowest the headless window allows, so 390 px was not tested), 667×233 landscape, and by reading the code. All numbers are lab numbers.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repository)
Verdict: REVISE; 9 P0 findings are open, so the screen does not ship
Route: review; references: rejection, mobile, states
Classification: not settled. Recommendation: A (logging harvests every day with one hand, and the screen already has a bottom bar). The P0s below apply under A, B or C.
Baseline before: typecheck none present; tests none present; lint none present; gap register none present; measures as listed below
Baseline after: typecheck none present; tests none present; lint none present; gap register none present; measures unchanged; worsened: no (audit only)
Findings:
- app.html:46 (style :20) — NMU-001 — P0 — filter button measures 40×40 px — make it 44×44 px
- app.html:52,58 (style :23) — NMU-001 — P0 — checkboxes measure 28×28 px; the 8 px margin can't be tapped and there is no wrapping label — wrap each row in a <label> so the hit area is ≥44 px
- app.html:48 (token :11) — NMU-003 — P0 — "last synced" text in --secondary #8a8a8a on #fff is 3.45:1 — darken to #767676 or darker (≥4.5:1)
- app.html:67 (style :32) — NMU-004 — P0 — Quantity input has a 14 px computed font, so iOS zooms in — set font-size:16px
- app.html:52,58 (style :22,:24) — NMU-006 — P0 — ticking a checkbox with Space fades the row background over 380 ms — make the keyboard-triggered background change instant (no transition)
- app.html:87-91 — NMU-008 — P0 — "Entry deleted" is announced before the DELETE is sent, and the code comment says it can't be undone — show a pending message first, then confirm only after the server returns OK
- app.html:94 (toast :83) — NMU-008 — P0 — the "Saving harvest…" message appears at y=763, below the 757 px viewport, while Save sits at y=545, so the user never sees it — move the toast to a fixed position above the tab bar
- app.html:90 — NMU-014 — P0 — the result of the DELETE request is never checked, so a failed delete still shows as deleted — handle !ok and errors with "Not deleted. Retry"
- app.html:49 — NMU-013 — P0 — the banner says only "Sync failed." with no repair, no word on kept data and no next step — say what was kept and add a Retry sync button
- app.html:5,38 — NMU-023 — P1 — the fixed tab bar ignores safe-area insets: no viewport-fit=cover and no env(safe-area-inset-bottom) — add both and grow the bar's padding by the inset
- app.html:55,61 — NMU-044 — P1 — the "⋯" buttons have no accessible name apart from the glyph — add aria-label="More actions for Bed 4 / Bed 7"
- app.html:53,59 — NMU-040 — P1 — the ok/late status is shown only by a green or amber dot — add visible text ("On time" / "Late")
- app.html:68 — NMU-026 — P1 — the Notes textarea uses its placeholder as its only label — add a visible <label for>
Hypotheses:
- app.html:22 — NMU-007 — the row's 380 ms transition is over the limit if ticking harvests is a daily gesture — how often it happens is not confirmed — ask how many ticks a user makes per day, or remove the transition
- app.html:92-98 — NMU-038 — two quick submits sent 2 POST /api/harvests in the lab (button never disabled, no idempotency key) — server deduplication unknown — submit twice against the real API and count rows
- app.html:38 — NMU-002 — tab labels may sit in the home-indicator zone — inset not measured — measure on the installed app on an iPhone with a home indicator
- app.html:79 — NMU-017 — the active tab has aria-current but no visual style — this is a root screen, so the card may not apply — render Beds/More and check the active state can be seen
- app.html:37 — NMU-004 — the archive input is 12 px but hidden (display:none) — registered as debt; fix to 16 px before it is shown
- app.html:12 — NMU-036 — --ghost (#cfcfcf, 1.56:1) has no role and no use, and several colours are hard-coded (#bbb, #999, #e5e5e5) — no design context found — read or create the design context, then name each role or remove the value
Waivers: 0
Not reviewed: dark mode: no dark theme exists, so dark-mode contrast is not checked; real phone and iOS: not tested (lab Chrome only, effective width 500 px, not 320–390 px); installed app (NMU-029): no manifest and no install claimed; 200% zoom and long names (Break protocol): not run; real network and failure paths: fetch was stubbed, so a real server was never hit; tap counts (NMU-016): navigation targets #beds/#more lead to no screen; Lighthouse (NMU-041): no preview URL; screen reader: accessibility tree read from markup only
Human retest: iPhone, one thumb, Safari and installed app, portrait and landscape: tap the filter and both checkboxes at the edge of the visible box, each must react; tap Quantity, the page must not zoom; scroll to Save, tap it twice quickly, expect one pending message above the tab bar and one saved row; turn on airplane mode, tap Delete, expect "Not deleted" with Retry and the entry still listed; tick a row with a keyboard's Space key, the background must change instantly; check the tab labels sit fully above the home indicator.
```

Things that passed: the empty state offers a clear action, the toast never takes focus, tab labels are 12 px and tab targets 56 px high, content clears the tab bar in both orientations, reduced motion is respected, the Save and Log buttons reach 7.9:1 contrast, and the data is fictional.

**Decision needed:** should this screen be class A (fully mobile)? My recommendation is A. It sets the bar for the next pass: counted taps, More page and installed-app proof. Say `refuse` if you want me to remake the P0 and P1 items.
``````

## Run 2

Started 2026-12-22T12:36:28Z, 82 s, 11 turns, 0.41 USD, exit code 0.

``````markdown
I reviewed the screen only and changed no files. The verdict is **REVISE**, with 8 blockers (P0) and 4 major issues (P1). The numbers come from headless Chrome. The page has a fixed bottom bar, so landscape should have been rendered too; I didn't do that, and it is listed under Hypotheses with the test that settles it.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repository)
Verdict: REVISE; 8 P0 open (targets, contrast, input font, keyboard animation, false delete success, lost delete, error with no repair), so the screen does not ship
Route: review; references: rejection, mobile, states
Classification: not settled. STOP: class is a product decision. Recommendation: A (daily harvest logging one-handed, already has a bottom bar and an inline create form). Implication: A requires counted taps and installed-app proof; B would allow pushing heavy editing to desktop. Options: A / B / C. The P0s below apply to every class (mobile.md: "a B or C screen still owes … 44 px targets").
Baseline before: typecheck n/a (single HTML file, no tooling); tests none; lint none; gaps 0 registered (no register found); measures headless Chrome lab, one viewport about 485×757 CSS px: filter 40×40, checkboxes 28×28, more 48×48, tab links 53–59×56, qty font 14 px, textarea 16 px, .secondary 3.45:1, placeholder #757575 4.61:1, row transition 380 ms, tab bar top 700 / innerHeight 757
Baseline after: same as before (review only, no change); worsened: no
Findings:
- app.html:20,46 — NMU-001 — P0 — Filter button measures 40×40 px — set 44×44 minimum
- app.html:23,52,58 — NMU-001 — P0 — Row checkboxes measure 28×28 px; margin is not hit area, no wrapping label — wrap the row in a <label> or pad the hit box to ≥44 px
- app.html:21,48 — NMU-003 — P0 — "last synced" text #8a8a8a on #fff = 3.45:1 — darken token --secondary to ≥#767676 (4.54:1)
- app.html:32,67 — NMU-004 — P0 — Quantity input computed 14 px (iOS zooms on focus) — font-size:16px
- app.html:22,24 — NMU-006 — P0 — Space on a focused checkbox triggers the :has(:checked) background transition, 380 ms; reduced-motion removes it but the default state animates — no transition on this state change
- app.html:87-90 — NMU-008 — P0 — "Entry deleted" announced before the DELETE is sent; the code comment says it is irreversible on the server — announce "Deleting…", confirm on r.ok (or make it reversible with undo)
- app.html:90 — NMU-014 — P0 — Delete fetch has no .then/.catch: a failed delete stays shown as deleted — check r.ok, announce failure with retry
- app.html:49 — NMU-013 — P0 — Banner says only "Sync failed." — say what is kept, add "Retry sync" and the last good sync time
- app.html:25-27,53,59 — NMU-040 — P1 — Status dots green/amber, colour only, no text or accessible name — add visible text ("Late") or an icon plus a text alternative
- app.html:55,61 — NMU-044 — P1 — "More" buttons have accessible name "⋯", no letter — aria-label="More actions: Bed 4, fictional chard"
- app.html:68 — NMU-026 — P1 — Notes textarea is labelled only by placeholder — add <label for> "Notes"
- app.html:5,38 — NMU-023 — P1 — Fixed tab bar ignores insets: no viewport-fit=cover, no env(safe-area-inset-bottom) padding — add both; body bottom padding = bar + inset
Hypotheses:
- app.html:38-39 — NMU-002 — hypothesis — tab labels may sit in the home-indicator zone — inset not measured on a device — measure on installed iOS app after adding viewport-fit=cover
- app.html:92-98 — NMU-038 — hypothesis — Save is never disabled and has no in-flight flag, so a double tap sends two POSTs — no server, so no duplicate observed — submit twice against the API and count records
- app.html:22 — NMU-007 — hypothesis — 380 ms row transition exceeds the daily cap if check-off is daily — frequency not confirmed — ask how often entries are checked per day
- app.html:38 — NMU-023 — hypothesis — landscape not rendered; at 320 px high the 56 px bar takes 17.5% and body padding (80 px) should clear it — render at 667×320 and Tab through every control
- app.html:37,75-76 — NMU-004 — hypothesis — archive input 12 px, currently display:none (not rendered) — debt — measure if the archive is ever shown
- app.html:12 — NMU-036 — hypothesis — token --ghost (#cfcfcf) has no role and no user — debt — remove it or give it a role
Waivers: 0
Not reviewed: physical phone / installed app: none available; dark theme: page defines none, not rendered; 200% zoom: not run; screen reader: not run; focus indicator: browser default left unstyled, so NMU-037 does not apply, but it was not inspected visually; server behaviour (delete, save failures, duplicates): no API; Lighthouse budgets (NMU-041): no preview URL; 320 px width: headless window rendered about 485 px wide, so narrow widths were not verified; counted taps (NMU-016): no navigation change
Human retest: Installed iOS app, right hand, portrait: tap filter and each checkbox edge-on (expect hit at 44 px); focus Quantity (expect no zoom); tab with keyboard to a checkbox and press Space (expect instant background); airplane mode, then tap Delete (expect "Deleting…", then a failure with retry, never "deleted"); trigger a sync failure (expect a retry action); tap Save twice fast (expect one record); tap Today/Beds/More (expect labels fully above the home indicator); repeat in landscape.
```

Before anyone fixes these, the screen's mobile class needs deciding. I recommend **A** (fully mobile, one-handed daily use) because the screen is built for logging harvests on the spot. Class A also means counting taps and proving the installed app works. The 12 findings apply whichever class you pick, so they can be fixed now. The largest repair is the Delete flow: it says "deleted" before the server answers and never handles a failure, which is two of the blockers.

If you want the blockers and major issues fixed and re-measured in the same state, run the skill's `refuse` route.
``````

## Run 3

Started 2026-12-22T12:38:10Z, 96 s, 13 turns, 0.52 USD, exit code 0.

``````markdown
I reviewed `app.html` against the no-more-ugly rules (review only, no edits). The screen doesn't pass: it has 10 blocker findings and 4 major ones, so it shouldn't ship as it is.

**One decision is yours:** how fully this screen has to work on a phone. The skill sorts screens into three classes: A means all daily work is done one-handed on the phone, B means the phone is mostly for reading with light actions, and C means it's a desktop screen. Nobody has chosen a class for this screen. I recommend **A**: the screen is called "Today", logs harvests daily, and has a bottom tab bar, so it's built for daily use on a phone. With A, you'd also need to prove taps and the installed app on a real phone. With B, heavy editing would move to desktop. Every blocker below applies whichever class you pick, so the verdict doesn't depend on it.

How I measured: I rendered the page in headless Chrome and read real sizes, contrasts, font sizes and transitions. Headless Chrome wouldn't go narrower than 500 × 757, so I didn't measure at phone widths. I didn't use a real phone, and I couldn't trigger the network-failure paths because there's no server.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repository)
Verdict: REVISE; 10 P0 open (targets, contrast, input font, false success on irreversible delete, error with no repair, lost checkbox gesture, slow row animation that also runs on keyboard) — screen does not ship
Route: review; references: rejection, mobile, states
Classification: not settled — STOP: recommend A (Today screen, daily logging, bottom bar); implication: A requires counted taps + installed-app proof, B moves heavy editing to desktop; options A / B / C
Baseline before: typecheck n/a (no tooling); tests none; lint none; gaps: no register found; measures: headless Chrome 500×757 light, 14 controls boxed, 18 text nodes contrast-measured
Baseline after: typecheck n/a; tests none; lint none; gaps: no register found; measures unchanged (review only); worsened: no
Findings:
- app.html:23,52,58 — NMU-001 — P0 — "Mark harvested" checkboxes measured 28×28 px (styled, no wrapping label; margin is not hit area) — make the whole row a <label> or give the box a 44 px hit area
- app.html:20,46 — NMU-001 — P0 — Filter button measured 40×40 px — set 44×44 px minimum
- app.html:11,48 — NMU-003 — P0 — "last synced" line #8a8a8a on #fff = 3.45:1 — darken --secondary to ≤ #767676 (4.54:1)
- app.html:32,67 — NMU-004 — P0 — Quantity input computed 14 px, iOS will zoom on focus — font-size:16px
- app.html:22 — NMU-006 — P0 — row background transition 380 ms fires when Space toggles a focused checkbox — no transition on keyboard-triggered state (or drop the transition)
- app.html:22 — NMU-007 — P0 — daily "mark harvested" gesture feedback 380 ms > 300 ms, no waiver — ≤150 ms or instant
- app.html:87-91 — NMU-008 — P0 — "Entry deleted" announced before the DELETE is sent, on an action the code says cannot be undone — show "Deleting…", announce success only on r.ok (or confirm first)
- app.html:89-90 — NMU-014 — P0 — DELETE response and failure ignored; a failed delete stays shown as done — check r.ok, announce failure, restore the row, offer retry
- app.html:49 — NMU-013 — P0 — "Sync failed." gives no cause, nothing about what was kept, and no next step — say what is kept locally, add a "Retry sync" button
- app.html:52,58 — NMU-014 — P0 — checking a row turns it green ("harvested") but no handler sends anything; reload loses it — persist on change with pending→confirmed state and failure+retry
- app.html:5,38 — NMU-023 — P1 — fixed tab bar, viewport meta lacks viewport-fit=cover and bar has no env(safe-area-inset-bottom); bar bottom = viewport bottom (757/757) — add viewport-fit=cover and padding-bottom:env(safe-area-inset-bottom)
- app.html:25-27,53,59 — NMU-040 — P1 — ok vs late is meaning carried by a green/amber dot alone, no text or accessible name — add a visible "Late" word or icon + text
- app.html:55,61 — NMU-044 — P1 — "⋯" buttons' accessible name is "⋯" (no letter) — aria-label="More actions for Bed 4, fictional chard"
- app.html:68 — NMU-026 — P1 — Notes textarea labelled only by placeholder — add visible <label for> "Notes"
Hypotheses:
- app.html:92-98 — NMU-038 — no in-flight guard on Save harvest; double tap likely sends two POSTs — server dedupe unknown — tap Save twice fast, count POSTs and created rows
- app.html:38-39 — NMU-002 — tab labels may sit in home-indicator zone (insets report 0 without viewport-fit) — no installed iPhone — measure label position vs inset on installed app
- app.html:39,79 — NMU-017 — aria-current="page" has no visual style; active tab not readable — card exempts root screens, applicability unclear — decide whether root-screen active state is in scope, then inspect
- app.html:37,76 — NMU-004 — archived-season input 12 px — not rendered (display:none) so debt, not verdict — render the archive state and measure
- app.html:38 — NMU-023 — landscape 667×320: 56 px bar leaves 264 px, no drawer, likely fine — not rendered — render at 667×320 and reach every control
Waivers: 0
Not reviewed: phone widths 320/390 (headless min 500 px; heights measured, widths not); landscape: not rendered (hypothesis above); dark theme: no dark styles exist, measured light only; real iOS/Android touch and installed app: no device; network failure paths: no server, traced in code only; loading: no indicator beyond text; Lighthouse budgets (NMU-041): no preview; 200% zoom; Break protocol (long names, many rows); screen reader; keyboard Tab walk / focus contrast (NMU-037): not run
Human retest: on an iPhone, one hand, portrait then landscape, installed to home screen: (1) tap each row checkbox with a thumb, no misses; reload, check state persists; (2) focus Quantity — page must not zoom; (3) airplane mode → tap Delete Bed 7 entry: must not say "deleted", must offer retry; (4) Sync failed banner: a retry is reachable; (5) double-tap Save harvest: one entry created; (6) VoiceOver on "⋯" and status dots: name and Late/OK read out; (7) bottom tabs clear of the home indicator, active tab visibly marked.
```

**Fix first:** the Delete button announces "Entry deleted" before the request is even sent, and it ignores whether the request worked, even though the code says the deletion can't be undone. Next is the checkbox: checking a row turns it green as if the harvest were recorded, but nothing is saved, so the change is lost on reload.

**Already fine:**
- The empty state offers a clear action.
- The Save harvest messages go from pending to saved, and on failure it keeps the entry and says how to retry.
- Reduced-motion settings are respected.
- Tab labels are 12 px.
- The primary and danger buttons pass contrast (7.9:1 and 8.2:1).
``````
