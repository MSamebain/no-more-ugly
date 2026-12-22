The screen is **refused**: it has 10 blocker-level (P0) failures and must not ship until they're fixed. I measured it in headless Chrome at a 485 px wide window (the narrowest it would render; I asked for 390 px). I also ran the delete and save buttons against a fake network that always fails. I didn't change any files.

**One decision I need from you:** which mobile class is this screen? Those are the skill's three levels: A is daily work done one-handed on a phone, B is mostly reading on mobile, C is desktop only. I recommend **A**: the screen is called "Today", has a bottom tab bar and a quick harvest log, so it looks like field work done one-handed. Under A, every blocker below is a hard stop. If it's B or C, the size and font findings still apply, but the mobile proof required is smaller.

```markdown
Route: review; references: rejection, mobile, states
Classification: unsettled (STOP); recommended A, see above
Baseline before: typecheck n/a (single HTML file); tests none; lint none; gap register none; measures in Findings
Baseline after: identical (review only); worsened: no
Findings:
- app.html:90 — NMU-008 — P0 — "Entry deleted" is announced before the DELETE request is even sent; the server delete cannot be undone (line 88) — show "Deleting…" first, and "Deleted" only once the server confirms
- app.html:90 — NMU-014 — P0 — the DELETE has no success or failure handling, so a failed delete still shows "Entry deleted" — on failure, announce it, keep the row and offer retry
- app.html:49 — NMU-013 — P0 — banner only says "Sync failed.": no cause, no retry, nothing about whether local data is kept — say what is kept and add a "Retry sync" button
- app.html:92 — NMU-038 — P0 — measured: submitting twice sent 2 × POST /api/harvests — disable the button and ignore new submits while a save is in progress, re-enable on result
- app.html:22 — NMU-007 — P0 — row background fades for 380 ms when you tick a checkbox, the screen's main daily gesture; no waiver — at most 150 ms, or none
- app.html:11 — NMU-003 — P0 — "Beds 4 to 9 · last synced…" is #8a8a8a on #fff = 3.45:1 (needs 4.5:1) — use #6b6b6b (5.3:1)
- app.html:32 — NMU-004 — P0 — Quantity input computes to 14 px; iOS zooms in on focus — set 16 px
- app.html:20 — NMU-001 — P0 — Filter button measures 40×40 px — make it 44×44 or more
- app.html:23 — NMU-001 — P0 — both checkboxes measure 28×28 px; the 8 px margin isn't tappable — wrap each row in a <label> so the whole row (56 px tall) is the tap area
- app.html:5 — NMU-023 — P1 — fixed tab bar sits on the screen's bottom edge (bottom = 757 = viewport height); no viewport-fit=cover, no env(safe-area-inset-bottom) — add both
- app.html:79 — NMU-017 — P1 — current tab is only marked with aria-current; all three tabs render identically (same colour, contrast 18.42) — add a visible accent and weight to the current tab
- app.html:25 — NMU-040 — P1 — on-time vs late is shown only by a green/amber dot, with no text or accessible name — add "Late" text or an icon
- app.html:68 — NMU-026 — P1 — the Notes field's only label is its placeholder — add <label for> "Notes (optional)"
Hypotheses:
- app.html:38 — NMU-002 — tab labels may sit inside the iPhone home-indicator gesture zone — inset not measured on a device — check on an installed iPhone
- app.html:55 — NMU-044 — the two "⋯" buttons are only named by the ⋯ character, which is not empty but tells a screen reader nothing and doesn't say which row — screen-reader retest; fix with aria-label "More actions, Bed 4"
- app.html:37 — NMU-004 — hidden archive input is 12 px; it isn't rendered (0×0), so it's debt, not a verdict — record it in a gap register
- app.html:46 — NMU-037 — focus ring visibility not measured — tab through in a real browser and measure ring contrast (3:1)
Waivers: 0
Not reviewed: dark theme (none exists, so contrast is light only); 320 px, landscape and 200% zoom (only 485 px measured); installed web app (no manifest found); loading indicators (no loading UI on screen); counted taps / NMU-016 (no navigation change in scope); real device and screen reader (not done)
Human retest: on an installed iPhone, one-handed: tap each checkbox's row text, which should toggle with no visible fade; tap Filter with your thumb; focus Quantity, the page must not zoom; turn on airplane mode and tap Delete, it should say "Deleting…" then a failure with Retry, and the row stays; double-tap Save harvest, only one entry should be created; check the tab labels sit fully above the home indicator and the "Today" tab stands out.
```

What already works: the empty state has a clear action; a failed save keeps your entry and says how to retry; the status message (toast) doesn't take keyboard focus; reduced-motion settings are respected; text in the tab bar is large enough at 12 px; and the Delete, Save and tab bar buttons are all 48 px or taller.

My recommended next step is to remake the delete flow, the sync banner and the form's double-submit guard first. Those fix the four blockers about false success, lost actions and duplicate entries. The other blockers are one-line CSS changes. Tell me the class (A/B/C) and say if you want me to make the fixes.