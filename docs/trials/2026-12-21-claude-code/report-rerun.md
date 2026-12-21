I'm turning down this screen: **REVISE with 10 blockers (P0), so it should not ship as is.** This was a review only; I didn't change `app.html`. Every number below comes from headless Chrome (390×844 touch viewport, light theme, all `/api/**` calls forced to return 500), using a scratch script in `/tmp/nmu-scripts/`.

**Decision needed (I stopped here):** the screen has no mobile class, and choosing one is a product decision. It's a daily harvest log with a bottom bar, so I recommend **A, fully mobile**. That would make one-handed work, counted taps and installed-app proof required. With **B**, the "Log harvest" form would move to desktop. Until you decide, I judged the rendered touch surface only.

```markdown
Route: review; references: rejection, mobile, states
Classification: not settled (STOP). Recommendation A. Judged as a touch surface.
Baseline before: typecheck n/a (static HTML); tests none; lint none; gaps register absent; measures below
Baseline after: unchanged (review only); worsened: no
Findings:
- app.html:23 — NMU-001 — P0 — row checkboxes are 27×28 / 28×28 px. The 8 px margin doesn't count as hit area and there is no wrapping <label> — make the whole row a <label>, or give the checkbox a hit box of at least 44 px
- app.html:20 — NMU-001 — P0 — filter button is 40×40 px — make it 44×44 or larger
- app.html:32 — NMU-004 — P0 — Quantity input computes to 14 px, so iOS zooms on focus — set 16 px
- app.html:21 — NMU-003 — P0 — "Beds 4 to 9 · last synced…" is #8a8a8a on white, 3.45:1 — darken to about #595959 (7:1) or at least #767676 (4.54:1)
- app.html:87-91 — NMU-008 — P0 — "Entry deleted" shows before the DELETE request is sent. The code comment says the delete can't be undone, and there's no confirm or undo — show "Deleting…" first, confirm on response.ok, and ask for confirmation (or offer undo) before sending
- app.html:90 — NMU-014 — P0 — when the DELETE returns 500, the screen still says "Entry deleted" and offers no retry — handle the failure and announce "Not deleted. Retry"
- app.html:49 — NMU-013 — P0 — the banner says only "Sync failed." It doesn't say what was kept or what to do — e.g. "Sync failed. Your entries are saved on this phone. [Retry sync]"
- app.html:92-98 — NMU-038 — P0 — tapping Save twice sent 2 POSTs to /api/harvests — disable the button (or keep an in-flight flag) until the request settles
- app.html:22 — NMU-006 — P0 — pressing Space on a checkbox animates the row background over 380 ms — make keyboard-triggered changes instant
- app.html:22 — NMU-007 — P0 — the checkbox toggle is a daily action and its row transition runs 380 ms with no waiver — cut it to 300 ms or less (or remove it)
- app.html:83 — NMU-023 — P1 — the save-error toast sits in normal page flow and its second line ("…to retry.") is hidden behind the fixed tab bar (screenshot) — position the toast above the bar, offset by the bar height plus the safe-area inset
- app.html:5 — NMU-023 — P1 — viewport meta has no viewport-fit=cover, and the tab bar has no safe-area-inset-bottom padding — add both
- app.html:79 — NMU-017 — P1 — the active tab is marked only by aria-current. "Today" looks identical to the other tabs — add a visible active style (brand colour plus weight or an indicator, keeping the label)
- app.html:53,59 — NMU-040 — P1 — ok/late status is shown by dot colour alone — add text such as "Late" (the dot can stay)
- app.html:68 — NMU-026 — P1 — the Notes textarea uses its placeholder as its only label — add <label for> "Notes (optional)"
Hypotheses:
- app.html:55,61 — NMU-044 — hypothesis — the "⋯" buttons are named only by a glyph (the name isn't empty, so this isn't a verdict) — settle by reading the accessibility tree; fix with aria-label="More actions for Bed 4"
- app.html:52 — NMU-014 — hypothesis — "Mark harvested" changes state but nothing is saved — settle by asking whether ticking a row should persist
- app.html:38 — NMU-002 — hypothesis — tab labels may fall inside the home-indicator zone — settle on an installed iPhone
- app.html:37 — NMU-004 — hypothesis — the archive input is 12 px but not rendered (display:none) — counts as debt, becomes a verdict if it's ever shown
Waivers: 0
Not reviewed: dark theme (none defined); installed app and manifest (none present); real phone and one-hand reach; tap counts (no navigation targets exist); 200% zoom and widths other than 390; focus-ring contrast (only the browser's default 'auto' ring was present, and its pixels weren't measured); Lighthouse budgets (no preview); screen reader
Human retest: on an iPhone, one hand: tap the edge of each row checkbox (it should toggle); focus Quantity (no zoom); tap Delete in airplane mode (no "deleted" message, a retry is offered); double-tap Save (one entry created); trigger a save failure (the whole toast is visible above the tab bar); check that "Today" looks selected in the tab bar.
```

**What passed:**
- Save feedback is honest: "Saving harvest…", then a failure message that keeps the entry and says how to retry. The quantity value survived the failure.
- The Bed 9 empty state offers a clear action.
- These contrast ratios are fine: placeholder 4.61:1, primary button 7.92:1, Delete button 8.15:1.
- Tab targets are 53×56 px with 12 px labels, and the "more" buttons are 47–48 px.
- Reduced-motion is handled.

Most fixes are a line or two of CSS. The delete flow, the sync banner and the double-submit guard need small script changes. Say the word and I'll remake the screen and re-measure it in the same state.