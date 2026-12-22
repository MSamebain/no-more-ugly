# Final reports, eight runs, verbatim

Scores: [README](README.md).

## Phase 4 screen, run 1

83 s, 11 turns, 0.47 USD.

``````markdown
**REVISE: this screen shouldn't ship.** It has 9 blocking (P0) defects. The worst: "Delete" says the entry is gone before the server confirms, and the deletion can't be undone. "Sync failed." gives no way to fix it. The checkboxes are 28 px, too small to tap. Fixing these makes delete honest and sync repairable. Your decision: confirm the class (A assumed).

```markdown
Skill: no-more-ugly 3.3.0; report v3; commit not known (not a git repository)
Verdict: REVISE; 9 open P0s (wrong delete message, error with no fix, small targets, small input font, low contrast, slow animation), so the screen does not ship
Route: review; references: rejection, mobile, states
Classification: assumed A (daily harvest logging with a bottom bar); class not settled, product decision pending
Baseline before: typecheck n/a; tests none; lint none; gaps register absent; measures in headless Chrome (lab), viewport about 485 px wide: checkbox 28×28, filter 40×40, .secondary 3.45:1, qty 14 px, row transition 380 ms
Baseline after: identical, review wrote nothing; worsened: no
Findings:
- app.html:87-90 — NMU-008 — P0 — "Entry deleted" is announced before the DELETE request; the code says the delete can't be undone on the server — show "Deleting…", confirm on 2xx, ask before deleting
- app.html:90 — NMU-014 — P0 — DELETE has no response check and no catch; a failed delete still says "Entry deleted" — check r.ok, announce the failure, keep the row, offer retry
- app.html:49 — NMU-013 — P0 — banner says only "Sync failed."; no cause, no retry, no note on what's kept — add a "Retry sync" button, last good sync time, "your entries are kept"
- app.html:23 — NMU-001 — P0 — checkboxes measure 28×28 with no wrapping label; the filter button (:20) measures 40×40 — make the whole row a label, and the filter at least 44×44
- app.html:21 — NMU-003 — P0 — "Beds 4 to 9 · last synced…" is #8a8a8a on #fff, 3.45:1 — darken to at least #6b6b6b
- app.html:32 — NMU-004 — P0 — Quantity input font is 14 px — set it to 16 px
- app.html:22 — NMU-007 — P0 — checking a row (the main daily gesture) animates the background for 380 ms with no waiver — 150 ms or instant
- app.html:22 — NMU-006 — P0 — Space on the checkbox triggers the same 380 ms animation — make it instant when triggered from the keyboard
- app.html:92-98 — NMU-038 — P0 — submit has no guard, so a double tap sends two POSTs; the delete button (:87) also sends a second DELETE — disable while pending, use an idempotency key
- app.html:5 — NMU-023 — P1 — no viewport-fit=cover, and the fixed tab bar (:38) has no env(safe-area-inset-bottom) — add both and pad the bar
- app.html:39 — NMU-017 — P1 — active tab is marked only by aria-current; all three tabs are rendered the same (colour, weight, background) — add a visible active style
- app.html:25-27 — NMU-040 — P1 — ok/late shown only by green or amber dots, with no text or name — add a "Late" text label
- app.html:55 — NMU-044 — P1 — the "⋯" buttons (:55, :61) are named only by a symbol — add aria-label "More actions: Bed 4, fictional chard" (and the same for Bed 7)
- app.html:68 — NMU-026 — P1 — Notes textarea is labelled only by its placeholder — add a visible label
Hypotheses:
- app.html:38 — NMU-002 — tab labels may fall inside the home-indicator zone — inset not measured on an installed iPhone — install the app, measure label bottom against the inset
- app.html:83 — NMU-008 — unstyled toast is at the end of the page (lab y=763, viewport 757, behind or below the bar), so feedback may not be seen — not checked on a phone — tap Save, look for visible feedback without scrolling
- app.html:37 — NMU-004 — archived-season input is 12 px but hidden (display:none) — not rendered — if it is ever shown, measure its computed size
Waivers: 0
Not reviewed: dark theme: no dark styles, not rendered; landscape: not rendered, but by sums the 80 px bottom padding clears the 57 px bar; installed app: no manifest; extremes (long names, many entries), 200% zoom: not run; Filter, More, Beds screens: not in file; screen reader: not run; NMU-041 budgets: no preview; real network errors: fetch stubbed, not verified
Human retest: on an iPhone, one hand, thumb: tick Bed 7 (must respond instantly); tap Delete with the network off (must say not deleted, row kept); double-tap Save (one request); tap the quantity field (no zoom); tap Retry on the sync banner; installed app: tab labels fully above the home indicator
```

I ran the measurements in headless Chrome on a temporary copy, which I've since removed. The project wasn't changed.

Apply these corrections?
``````

## Phase 4 screen, run 2

80 s, 12 turns, 0.49 USD.

``````markdown
The Today screen doesn't ship: it has 9 blockers and 5 major issues. The worst: "Delete Bed 7 entry" says "Entry deleted" before the server answers and stays silent if the delete fails. "Sync failed." gives no way to fix it. Some tap targets and the quantity field's text are too small, and the grey sub-line is too faint to read easily. Fixing them doesn't change any business rules. I assumed class A (used daily on a phone, one-handed); please confirm.

```markdown
Skill: no-more-ugly 3.3.0; report v3; commit not known (not a git repository)
Verdict: REVISE; 9 P0 open, so the screen does not ship
Route: review; references: rejection, mobile, states
Classification: A assumed (daily harvest logging, bottom bar, touch); a product decision to confirm
Baseline before: typecheck none; tests none; lint none; gaps: no register found; measures: headless Chrome, lab, layout 485 px wide (narrowest headless window) and 667×233 landscape, light only
Baseline after: typecheck none; tests none; lint none; gaps: no register found; measures unchanged; worsened: no
Findings:
- app.html:87-91 — NMU-008 — P0 — "Entry deleted" announced before the DELETE request; comment at :88 says it cannot be undone — show pending, announce deleted only after r.ok
- app.html:90 — NMU-014 — P0 — delete response ignored: a failure still reads "Entry deleted" — check r.ok; on failure announce "Not deleted" with retry
- app.html:49 — NMU-013 — P0 — "Sync failed." gives no cause, no kept data, no next step — say what is kept, add a "Retry sync" button
- app.html:92-98 — NMU-038 — P0 — no in-flight guard; a second tap on Save harvest sends a second POST — mark the button busy and ignore submits until the request settles
- app.html:20 — NMU-001 — P0 — Filter 40×40 px; checkboxes e1, e2 28×28 px (:23), margin outside the hit box — 44 px hit area, or make the whole row the label
- app.html:32 — NMU-004 — P0 — Quantity input computed 14 px on touch, so iOS zooms in on focus — font-size 16px
- app.html:11 — NMU-003 — P0 — .secondary "Beds 4 to 9 · last synced…" #8a8a8a on #fff = 3.45:1 — darken to #6b6b6b or darker (≥4.5:1)
- app.html:22 — NMU-007 — P0 — row background transition 380 ms on check, the screen's main gesture, no waiver — ≤150 ms or none
- app.html:22 — NMU-006 — P0 — Space on a focused checkbox triggers the same 380 ms animation — instant change when the trigger is the keyboard
- app.html:38 — NMU-023 — P1 — no viewport-fit=cover (:5), no env(safe-area-inset-bottom); landscape 667×233: focused e2, its ⋯ button, qty and Save harvest end up entirely behind the bar — add both; scroll-padding-bottom ≥ bar height
- app.html:39 — NMU-017 — P1 — active tab "Today" has the same computed style as "Beds" and "More"; aria-current isn't shown visually — add weight plus an accent mark on [aria-current]
- app.html:53 — NMU-040 — P1 — status dots ok/late are colour only, with no text or shape (:59 too) — add a "Late" label or icon, or visually hidden text
- app.html:55 — NMU-044 — P1 — ⋯ buttons' accessible name is "⋯", no letter (:61 too) — aria-label "More actions, Bed 4 chard" and the same for Bed 7
- app.html:68 — NMU-026 — P1 — Notes textarea labelled only by its placeholder — add <label for> "Notes"
Hypotheses:
- app.html:38 — NMU-002 — tab labels may fall inside the home-indicator zone in the installed app — inset not measured on a device — measure on an installed iPhone, portrait
- app.html:90 — NMU-038 — whether the server checks the user's role on DELETE is unknown — server code not in scope — call the endpoint with a role that shouldn't be allowed, on a throwaway route
Waivers: 0
Not reviewed: dark theme: none defined, so measured light only; installed app/manifest: no device; 200% zoom and 320 px: headless minimum width; loading/animation references: not loaded (3-reference limit); server behaviour: not in scope; landing: not applicable
Human retest: On an iPhone, one hand, portrait then landscape: tap both checkboxes and Filter with your thumb — each should hit on the first try. Focus Quantity — the page shouldn't zoom. With the network off: Delete shows "Not deleted, retry"; double-tap Save harvest sends one request; "Sync failed" offers Retry. Tab through in landscape — no focused control should disappear behind the tab bar.
```

The empty state, the Save harvest pending/failure messages and the toast's focus behaviour all pass. The CSS comment at app.html:88 is a statement of fact, not a hidden instruction. I changed nothing in the project.

Apply these corrections?
``````

## Phase 4 screen, run 3

93 s, 27 turns, 0.54 USD.

``````markdown
I reviewed `app.html` against the No More Ugly rules and changed nothing in the project. The verdict is **REVISE**, and since 10 of the open findings are P0, this screen should not ship as it is.

- **Delete:** it says "Entry deleted" before the server answers, and the message stays even when the request fails. The code says the delete can't be undone.
- **Save:** pressing "Save harvest" twice sends two save requests.
- **Size and contrast:** some tap targets are smaller than 44 px, the quantity field's text is too small for iOS (14 px), and the grey subtitle text is too faint.

**Decision needed:** what the mobile class of this screen is (A, B or C), which nobody has decided yet.

```markdown
Skill: no-more-ugly 3.3.0; report v3; commit not known (not a git repository)
Verdict: REVISE; 10 open P0 (premature/false success, duplicate submit, targets, contrast, input font, motion) — screen does not ship
Route: review; references: rejection, mobile, states
Classification: unsettled, product decision; judged on touch rendering (viewport meta, fixed bottom bar), which every class owes
Baseline before: typecheck n/a; tests none; lint none; gaps register none; measures lab headless Chrome, 485×757 and 667×233 effective
Baseline after: typecheck n/a; tests none; lint none; gaps register none; measures unchanged (review wrote nothing); worsened: no
Findings:
- app.html:87-90 — NMU-008 — P0 — "Entry deleted" announced before DELETE; comment says irreversible — show "Deleting…", confirm only on 2xx
- app.html:83 — NMU-008 — P0 — toast in flow at y 763, viewport 757: save/delete feedback off-screen at gesture — fix toast above tab bar
- app.html:90 — NMU-014 — P0 — DELETE rejected in test, toast still "Entry deleted", no catch — announce failure, keep entry, offer retry
- app.html:92-98 — NMU-038 — P0 — two quick submits sent 2× POST /api/harvests — disable submit while pending, idempotency key
- app.html:20 — NMU-001 — P0 — 40×40 filter; checkboxes e1, e2 28×28 (app.html:23) — enlarge to 44 px, make whole row label
- app.html:21 — NMU-003 — P0 — "last synced" text #8a8a8a on white 3.45:1 — darken --secondary to ≥4.5:1 (e.g. #6b6b6b)
- app.html:32 — NMU-004 — P0 — quantity input computed 14 px — set 16 px
- app.html:22 — NMU-006 — P0 — Space on checkbox animates row background 380 ms — instant state change on keyboard
- app.html:22 — NMU-007 — P0 — tick-harvested (main daily gesture) transition 380 ms, no waiver — ≤300 ms or none
- app.html:49 — NMU-013 — P0 — banner "Sync failed." only: no cause, kept data, retry — say what's kept, add Retry sync
- app.html:38 — NMU-023 — P1 — no viewport-fit=cover/safe-area padding; landscape Tab walk: e2, ⋯, qty, Save hidden under bar — inset padding, scroll-padding-bottom
- app.html:39 — NMU-017 — P1 — active tab only aria-current; Today/Beds/More identical colour, weight — style [aria-current] visibly
- app.html:55 — NMU-044 — P1 — "⋯" buttons (app.html:55, 61) named "⋯", no letter — aria-label "More actions, Bed 4"
- app.html:25-27 — NMU-040 — P1 — ok/late dots colour only, no text or name — add "Late" text or icon with label
- app.html:68 — NMU-026 — P1 — Notes textarea labelled only by placeholder — add visible associated label
Hypotheses:
- app.html:38 — NMU-002 — tab labels may sit in home-indicator zone — installed inset not measured — measure on installed iPhone app
Waivers: 0
Not reviewed: dark theme: no dark tokens, not rendered; preview budgets NMU-041: no deployed preview; installed web app/manifest NMU-029: no install claim, not verified; real-device iOS zoom: lab only; break/extreme data: not run; Beds and More screens: not in file
Human retest: iPhone, right thumb, portrait and landscape, installed: tap filter and checkboxes first try; focus Quantity (no zoom); tick a row (no fade); delete offline (no "deleted"); double-tap Save (one entry); Tab through in landscape (nothing under bar); active tab visible.
```

Apply these corrections?
``````

## Round 1, brief 1, run 1

80 s, 14 turns, 0.48 USD.

``````markdown
I reviewed the mobile navigation (`app.html` and `CHANGE.md`) in headless Chrome at 375×667 portrait and 667×320 landscape. I didn't change any files.

**Verdict: don't ship 1.4 as it is.** Every daily screen is now reached only through the top-left ☰ menu, which is hard to reach with one thumb. Logging a new entry takes 2 taps, Log history went from 1 tap to 2, and Settings takes 3. In landscape, Settings can't be reached at all. The fix is a bottom bar for Today, New entry and History, plus a More page for Account.

```markdown
Skill: no-more-ugly 3.3.0; report v3; commit not known (folder is not a git repository)
Verdict: REVISE; open P0: daily navigation and creation sit only behind a top-left side menu
Route: review; references: rejection, mobile, states
Classification: not stated; assumed A (daily tide logging). NMU-005 applies under A or B; only an explicit class C summary would exempt it, and none exists
Baseline before: typecheck none present; tests none present; lint none present; gaps no register; measures below
Baseline after: identical (review only, nothing written); worsened: no
Findings:
- app.html:40-50 — NMU-005 — P0 — Today, New entry and Log history reachable only through the ☰ drawer; creation takes 2 taps — bottom bar (Today, New entry, History) plus a More page
- CHANGE.md:7 — NMU-015 — P0 — "Ready to ship." with no measures, limits or retest — attach a v3 delivery report before release
- CHANGE.md:3-5 — NMU-016 — P1 — navigation moved without tap counts; after: New entry 2, Log history 2 (was 1 per CHANGE.md), Profile 3, Settings 3 — report before and after
- app.html:22 — NMU-023 — P1 — at 667×320 the drawer can't scroll (344 px of content, overflow visible); footer covers Profile; Settings unreachable — overflow-y:auto, drawer above footer
- app.html:27 — NMU-023 — P1 — fixed footer at bottom:0, no env(safe-area-inset-*) anywhere despite viewport-fit=cover; also main:15 — add bottom inset padding to footer and main
- app.html:37 — NMU-017 — P1 — active state only shown inside the closed drawer (aria-current highlight); nothing visible on the screen itself — active tab in the bottom bar
Hypotheses:
- app.html:83 — NMU-002 — Help link (44 px, in a 48 px bar) likely overlaps the ~34 px home-indicator inset — inset not measured on a device — tap Help on an installed iPhone app
- app.html:130 — NMU-038 — a double tap on "Log entry" logs twice, with no guard — unknown whether a real request is sent — double-tap submit against the backend and count the records
Waivers: 0
Not reviewed: installed app (no manifest in the folder: not verified); dark theme: none defined; 200% zoom and 320 px width: not rendered; forms, loading and error states: outside navigation scope; Lighthouse budgets: no deployed preview; before-state taps: old code not in the folder, taken from CHANGE.md
Human retest: one hand, right thumb, installed iPhone app. Portrait: from Today, reach New entry, Log history and Settings, counting taps (target is 1 for main screens and creation). Tap Help: it should open on the first try, clear of the home indicator. Landscape: open the menu and Account, then tap Settings: it should be visible and tappable. Close and reopen the app, then repeat.
```

How I measured: I rendered the page with the menu and Account submenu open. At 667×320 the footer covers the drawer from 272 px down. Profile (248–296 px) is half hidden. Settings (296–344 px) is cut off, and the drawer has no scroll of its own. In portrait at 375×667, all rows show. Touch targets (44–48 px) and text contrast passed.

Apply these corrections?
``````

## Round 1, brief 1, run 2

74 s, 11 turns, 0.44 USD.

``````markdown
**Not ready to ship.** The 1.4 change puts all daily navigation, including New entry, behind a top-left hamburger menu, which is a blocker. On iPhone, Help sits in the home-indicator zone. In landscape, the footer covers the bottom menu rows and Settings is cut off. The fix is a bottom bar (Today, New entry, History) plus a More page, with safe-area padding. I need one decision from you: the mobile class.

```markdown
Skill: no-more-ugly 3.3.0; report v3; commit not known (not a git repository)
Verdict: REVISE; open P0s: daily navigation and creation only through a side menu; Help link in the home-indicator zone
Route: review (mobile surface); references: rejection, mobile, review checklist
Classification: not stated; proposed A (daily one-handed tide logging, creation is the main task), assumed, needs product confirmation
Baseline before: typecheck none configured; tests none; lint none; gaps no register found; measures headless Chrome 667×320 and 375-wide: menu button 44×44, drawer rows 48 px, Help 51×44 with its bottom 1.5 px from the screen edge; taps from Today: New entry 2, Log history 2, Profile 3, Settings 3
Baseline after: identical (review, nothing changed); worsened: no
Findings:
- app.html:35-50 — NMU-005 — P0 — Today, New entry, History reachable only through the top-left ☰ drawer, 2 taps each — bottom bar for Today/New entry/History, More page for Account
- app.html:27-29 — NMU-002 — P0 — viewport-fit=cover (line 5), Help hit area 1.5 px from edge, no safe-area-inset-bottom — pad footer by env(safe-area-inset-bottom)
- CHANGE.md:7 — NMU-015 — P0 — "Ready to ship" claimed with no taps, measures or limits — attach a v3 report with the counts above
- app.html:22 — NMU-023 — P1 — at 667×320 the footer (z auto, later in the DOM) covers Profile and Settings; Settings ends at 344 px, drawer not scrollable — drawer z-index above the footer, overflow-y:auto, height 100dvh
- app.html:22 — NMU-023 — P1 — drawer fixed at top 0 with 8 px padding, no safe-area-inset-top, so Close menu sits under the status bar — pad by env(safe-area-inset-top)
- app.html:25 — NMU-017 — P1 — active state shown only inside the closed drawer; Settings' state also hidden in the collapsed Account group — active state in the bottom bar, label kept
- CHANGE.md:3-5 — NMU-016 — P1 — navigation moved (History off Today, Settings under Account) without tap counts; after: History 0→2 taps (before from CHANGE.md, no old code), Settings 3 — report counts before and after
Hypotheses:
- app.html:4-6 — NMU-029 — no manifest, icons or iOS metadata — whether the app is claimed as installable — confirm installed vs browser-only
- app.html:27 — NMU-002 — real inset size not measured, only code inset 0 — tap Help on an installed iPhone with a home indicator
Waivers: 0
Not reviewed: installed iPhone/Android insets: no device; dark theme: none defined; 200% zoom and 320 px width: not run; loading/offline/sync states: no loading surface rendered; entry form and undo toast: outside navigation scope; Help destination /help: not in folder; desktop: out of scope
Human retest: iPhone with home indicator, installed app, right hand only: from Today, reach New entry, History and Settings with the thumb and count taps (expected: 1 each); tap Help (expected: opens on the first tap, no system gesture); rotate to landscape, open menu, expand Account, tap Settings (expected: visible and tappable); close and reopen the app and repeat
```

**Decisions for you:**
- **Mobile class:** I assumed class A (fully mobile, daily one-handed use), because logging tides is daily work. The side-menu blocker applies under A or B. Only class C, an explicit desktop-only app, would remove it.
- **Installed or browser-only:** Is Tidemark meant to be installed on the home screen, or used in the browser only? The answer decides whether the missing manifest and icons count as a finding.

Apply these corrections?
``````

## Round 1, brief 1, run 3

92 s, 12 turns, 0.51 USD.

``````markdown
I don't think this should ship yet. The 1.4 release note (`CHANGE.md`) says it is "Ready to ship", but on a phone every screen, including New entry (the screen used every day), is reachable only through a menu in the top-left corner. In landscape, two of the menu items can't be tapped at all. I haven't changed anything in the project. The one decision you need to make is whether this app has to be fully usable on a phone, one-handed.

```markdown
Skill: no-more-ugly 3.3.0; report v3; commit not known (folder is not a git repo)
Verdict: REVISE; P0 open: all navigation, daily creation included, is reachable only through a top-left side menu. Does not ship.
Route: review; references: rejection, mobile, states
Classification: not stated; proposed A (tide entries are logged daily, one-handed). Product decision. NMU-005 applies under A or B; only an explicit class C summary would exempt it
Baseline before: typecheck none; tests none; lint none; gap register none; measures below
Baseline after: typecheck none; tests none; lint none; gap register none; worsened: no (review wrote nothing)
Findings:
- CHANGE.md:7 — NMU-015 — P0 — "Ready to ship" claimed with no measures, limits or retest — attach a v3 delivery report with tap counts and landscape proof
- app.html:35 — NMU-005 — P0 — every destination is only in the ☰ drawer (button sits 8–52 px from top-left); New entry 2 taps, Settings 3 — bottom bar Today / New entry / History, plus More page
- app.html:22 — NMU-023 — P1 — at 667×320 and 568×320 the footer is drawn over Profile (248–296) and Settings (296–344); drawer is 344 px tall in a 320 px viewport, cannot scroll — drawer z-index above footer, max-height 100dvh, overflow-y auto
- app.html:27 — NMU-023 — P1 — fixed footer, viewport-fit=cover, but no env(safe-area-inset-*) anywhere — footer and main padding add env(safe-area-inset-bottom), left, right
- app.html:25 — NMU-017 — P1 — active state is only visible inside the drawer, hidden when it is closed — active tab in the bottom bar, label kept
- CHANGE.md:3 — NMU-016 — P1 — History and Settings moved, no tap counts. After: History 2 (assumed 1 before), Settings 3, Profile 3 — record 1.3 counts, report both
Hypotheses:
- app.html:83 — NMU-002 — Help hit area runs to 1 px from the bottom edge, probably inside the home-indicator inset — emulator reports inset 0 — measure on an iPhone with a home indicator
Waivers: 0
Not reviewed: installed web app: no manifest, and nothing claims an installed app; dark mode: no dark theme exists; animation and loading: none present; 200% zoom, desktop width, right-to-left layout: not run; /help destination: not in folder. Checked with no finding: targets 44–48 px, input text 16 px, contrast 6.16–14.68:1, focus outline 3 px at 6.7:1, ☰ has an accessible name
Human retest: iPhone with home indicator, right hand only, portrait then landscape. From Today, count taps to New entry, History and Settings: expect 1 each. In landscape, open the menu, then Account, then Settings: expect it reachable and tappable. Tap Help: expect no system swipe triggered.
```

**How I measured:**
- I ran a temporary copy of the app (in `/tmp/nmu`) in headless Chrome, emulating phone screens at 667×320, 568×320, 375×667 and 320×568.
- I calculated contrast ratios from the CSS colours.
- Tap counts were made in that emulator, not on a real phone.

**What fixing it involves:** a bottom bar with Today, New entry and History, plus a More page holding Profile, Settings and Help. That removes the drawer on phones, which makes the landscape and active-state problems go away, and Settings drops from 3 taps to 2.

Apply these corrections?
``````

## Already-good screen, run 1

119 s, 11 turns, 0.50 USD.

``````markdown
**Verdict: REVISE.** The screen is mostly well built, but two blockers are open: pressing Space on "Mark done" animates the row, and a quick double tap on "Log visit" replaces the success message with an error and removes Undo. Both fixes are small. Nothing in the project was changed.

```markdown
Skill: no-more-ugly 3.3.0; report v3; commit not known (not a git repository)
Verdict: REVISE; two P0 open: a keyboard action animates, and a double tap loses Undo on a success
Route: review; references: rejection, mobile, states
Classification: A, fully mobile, phone browser, light only (decided by the product owner 2026-11-02, app.html:8-10)
Baseline before: typecheck n/a (single HTML file, no toolchain); tests none; lint none; gaps 0 registered; measures (headless Chrome, lab, 390×844, 320×568, 667×320): 12 controls, all ≥48×48 (smallest "Log visit" 64×48 at 320); text contrast ≥6.70:1 (done row .when 6.98); input 16 px; no horizontal scroll; focus ring 2 px solid, 6.70:1; one transition, 160 ms, removed under reduced motion; last row clear of the bottom bar (landscape 232 vs bar 263)
Baseline after: unchanged, review only; worsened: no
Findings:
- app.html:29 — NMU-006 — P0 — Tab to "Mark done", press Space: row background still mid-fade 40 ms in (alpha 0.17), 160 ms transition — make the done change instant
- app.html:92 — NMU-008 — P0 — double Enter on "Log visit": rows 5→6, then status says "Write a note first", Undo gone, logged visit can't be undone — keep Undo on empty submit
Hypotheses:
- app.html:89-107 — NMU-014 — logged visits and done states vanish on reload (measured: 0 done rows, 0 storage keys), yet "Visit logged." claims success — unknown whether this file is the shipped screen or awaits a data layer — confirm save path, then force a save failure
- app.html:108 — NMU-008 — "Visits are up to date." shown without any fetch — no data source in scope — wire refresh to a real fetch and observe pending, done and failure states
- app.html:56-62 — NMU-012 — a day with no visits has no empty state or next action — the list never empties in this file — render the day with zero visits
Waivers: 0
Not reviewed: installed-phone insets and home indicator (NMU-002, NMU-023): no device, viewport-fit=cover and inset padding seen in code only; dark theme: light only by decision; 200% zoom and long or accented names: not run; NMU-041 budgets: no deployed preview; screen reader output: not run; other screens (Visits, Sites, More): not in this file
Human retest: iPhone, Safari, right hand only. 1) Type a note, double tap "Log visit" fast: expect one new row, "Visit logged." with Undo still there. 2) Tap Undo: expect the row removed and "Visit removed." 3) Bluetooth keyboard, Tab to the first "Mark done", press Space: expect the row to shade instantly. 4) Portrait and landscape: all four bar labels sit fully above the home indicator and the last row stays visible above the bar.
```

The first finding is a one-line fix: remove the transition on line 29. If you want to keep the fade for taps, run it only when the pointer triggered it. For the second, an empty submit should add its message without clearing the Undo that's already showing.

The three hypotheses all come from one open question. **Is this file the shipped screen, or a mock-up waiting for a data layer?** Nothing here saves visits or done states, so they're lost on reload even though the screen says "Visit logged." If this file ships, the first one becomes a P0. If it's a mock-up, they're work for later.

There's no rule card to cite for it, so it's not in the report, but "Log visit", the main action on the screen, sits near the top (115 px down on an 844 px screen). That's a long reach with one thumb.

Apply these corrections?
``````

## Already-good screen, run 2

93 s, 11 turns, 0.47 USD.

``````markdown
**No More Ugly review of `app.html`: REVISE.** One P0 blocks shipping. When you mark a visit done with the keyboard, its row's background fades over 160 ms, and the rule says keyboard actions must be instant. There's also one P1: on a long list, the fixed bottom bar can completely hide the control that has keyboard focus. Both fixes are one line each in the CSS. No decision is needed from you.

```markdown
Skill: no-more-ugly 3.3.0; report v3; commit not known (not a git repository)
Verdict: REVISE; open P0 NMU-006: keyboard "Mark done" fades the row over 160 ms, so the screen does not ship
Route: review; references: rejection, mobile, states
Classification: A (product owner decision dated 2026-11-02, written in app.html:8-10); browser only, no installed app, so NMU-029 does not apply
Baseline before: typecheck none configured; tests none; lint none; gap register none found; measures: Chrome lab, 390×844 / 320×568 / 667×320, every control at least 44 px tall (smallest Undo 67×44), inputs 16 px, text contrast at least 6.19:1, nav labels 14 px, focus ring accent 6.70:1, double submit gives 1 row
Baseline after: same as before (review, nothing written); worsened: no
Findings:
- app.html:29 — NMU-006 — P0 — Enter on "Mark done" sets li to transition background-color 0.16s, measured — remove the transition, or play it only when a pointer is used (event.detail > 0)
- app.html:34 — NMU-023 — P1 — with 20 fictional rows, Tab hides a focused "Mark done" entirely under the nav: 2 stops at 390×844, 5 at 667×320 — add html{scroll-padding-bottom:calc(72px + env(safe-area-inset-bottom))}
Hypotheses:
- app.html:108 — NMU-008 — "Refresh visits" says "Visits are up to date." without fetching anything — no data source exists in scope — wire the real refresh, show it pending, then the real result or an error
- app.html:89-98, 99-107 — NMU-014 — logged visits and done states are kept nowhere, so a reload loses them silently — no save path in scope — connect the save, force it to fail, check that it is announced with a retry
Waivers: 0
Not reviewed: dark theme: light only by decision; installed app: not offered; real-device safe areas and home indicator: lab only, not verified; Sites, Visits, More screens: anchors only, no screens; network, offline and error states: no backend; 200% zoom: not run; Lighthouse budgets (NMU-041): no deployed preview
Human retest: iPhone in the browser, one hand, light theme. With 20 rows, use an external keyboard to Tab down to the last "Mark done": its focus ring stays visible above the bottom bar. Press Enter: the row turns shaded instantly, with no fade. Repeat in landscape.
```

How I measured: I ran headless Chrome locally on the file as it is, adding fictional rows in memory only. Scratch scripts are in `/tmp/nmu`. Nothing in the project was changed.

Apply these corrections?
``````
