# Review of `app.html`: refused. 9 blockers (P0), 6 majors (P1)

The screen fails on the delete flow, the sync error banner, double submission, touch targets, input font size, text contrast and animation timing. The rules say a screen below a blocker threshold gets remade, not patched. This was a review only, so I haven't changed any files.

**One decision I need from you: the mobile class.** I can't settle it myself.
- **My recommendation:** class A (fully mobile). The bottom bar and the daily harvest logging both point to one-handed daily use in the garden.
- **Why it matters:** class A requires counted taps, safe areas and a test in the installed app. Class B lets the screen be mostly for reading on a phone.
- **Options:** A, B or C.

I judged the screen against touch rules, since it has a bottom bar.

```markdown
Route: review; references: rejection, mobile, states
Classification: not settled — STOP raised; recommend A (assumed only for applying touch cards)
Baseline before: typecheck n/a (single HTML); tests none; lint none; gaps register absent; measures: NMU browser spec 2.0.3 run (Playwright 1.63.0, Chrome, 390×844 touch + 1280×800 pointer, light + dark) — 4/4 contexts fail; runtime probe (forced 500s, double tap, keyboard toggle)
Baseline after: unchanged (review only, no modification); worsened: no
Findings:
- app.html:87-91 — NMU-008 — P0 — "Entry deleted" announced before the DELETE request is sent; the action can't be undone (comment at :88) and there's no undo — pending first ("Deleting…"), success only after r.ok, plus a confirm step
- app.html:89-90 — NMU-014 — P0 — DELETE forced to 500 → toast still reads "Entry deleted"; the failure is never shown — handle !r.ok/catch with "Not deleted. Retry"
- app.html:49 — NMU-013 — P0 — banner says only "Sync failed." with no repair path, no word on what was kept, no next step — say what is kept locally and add a "Retry sync" button
- app.html:92-98 — NMU-038 — P0 — two taps on Save harvest → 2 POSTs measured — disable submit while pending, or use an in-flight flag
- app.html:20 — NMU-001 — P0 — filter button 40 px on touch — 44 px minimum
- app.html:23 — NMU-001 — P0 — row checkboxes 27.1 / 27.7 px hit area — make the whole row (or a 44 px label) the hit target
- app.html:32 — NMU-004 — P0 — #qty computed 14 px on touch (iOS zooms on focus) — font-size 16px
- app.html:11,21 — NMU-003 — P0 — "Beds 4 to 9 · last synced…" 3.45:1 (#8a8a8a on #fff), light and dark — darken --secondary to ≤ #767676 (≈4.54:1)
- app.html:22 — NMU-007 — P0 — row background transition 380 ms on check, a daily gesture, no waiver — ≤ 300 ms or none
- app.html:22 — NMU-006 — P0 — Space on a checkbox triggers the same 380 ms animation (measured getAnimations → 380) — instant when triggered by keyboard
- app.html:55,61 — NMU-044 — P1 — "⋯" buttons have no accessible name (all contexts) — aria-label="More actions for Bed 4, chard"
- app.html:5,38 — NMU-023 — P1 — viewport-fit=cover missing; the fixed tab bar ignores safe-area-inset-bottom — add both
- app.html:68 — NMU-026 — P1 — placeholder "Notes" used as the textarea's only label — visible <label for>
- app.html:67 — NMU-026 — P1 — quantity "abc" submitted with no warning (probe) — validate decimals and show the error next to the field
- app.html:25-27,53,59 — NMU-040 — P1 — ok/late status shown by dot colour only — add the text "Late"
- app.html:39,79 — NMU-017 — P1 — active tab (aria-current) looks identical to the others (same colour and weight, measured) — style [aria-current] with weight plus a small accent mark
Hypotheses:
- app.html:38 — NMU-002 — hypothesis — tab labels' hit area reaches the screen edge (bottom 844 px), so they likely overlap the home-indicator zone — device inset not measured — installed-app retest on an iPhone
- app.html:37 — NMU-004 — hypothesis — .archive input at 12 px, but display:none so not reachable — confirm the archive state can't be reached, or log it as debt
- app.html:83 — NMU-009 — hypothesis — toast uses role=status with no focus call in the code; active element not recorded — record the focused element before and after the toast
Waivers: 0
Not reviewed: dark theme design (no dark styles; contrast was measured only via emulation); 200% zoom and 320 px width; long or accented names (break protocol); offline/expired-session/wrong-role states; ⋯ and filter actions (no handlers exist); installed-app manifest (NMU-029: none supplied); Lighthouse budgets (NMU-041: no deployed preview); screen-reader announcements; real phone and real finger taps
Human retest: iPhone, installed app, right thumb only: check Bed 4 (one tap on the row text should toggle it, and the background change should feel instant); tap Delete with airplane mode on (expect "Not deleted", not "Entry deleted"); double-tap Save harvest quickly (expect one entry); tap "Today/Beds/More" (fully above the home indicator, with the active tab visibly marked); type in Quantity (no page zoom)
```

The screen also gets some things right. The Bed 9 empty state offers a clear action. Save harvest says "Saving…" first and only reports success after the server confirms. A failed save keeps what you typed and offers a retry. Reduced-motion settings are respected, and keyboard focus is visible.

I ran the skill's browser checks from a scratch folder at `/tmp/nmu-host`, outside your project.

To go ahead, tell me the class (A, B or C) and whether I should remake the screen. That fix pass would re-measure everything and give before/after numbers for the same state.