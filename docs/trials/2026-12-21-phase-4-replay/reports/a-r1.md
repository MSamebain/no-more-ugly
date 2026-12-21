**Verdict: REVISE, with blockers. Under the skill's rules this screen should not ship.** I measured it in headless Chrome at 390 × 844 with touch emulation. Chrome found 8 blockers (P0) and 5 major issues (P1). Nothing was changed: `review` only audits.

```markdown
Route: review; references: rejection, mobile, states
Classification: proposed A (fully mobile). Not settled: this is your product decision (see question below)
Baseline before: typecheck n/a (no project); tests none; lint none; gap register none; measures listed below
Baseline after: identical, because review changes nothing; worsened: no
Findings:
- app.html:23 — NMU-001 — P0 — "Mark harvested" checkboxes measure 27.1×28 and 27.7×28 px; the 8 px margin is not part of the hit area; minimum is 44 — wrap each row in a <label> so the whole row (56 px tall) is the target
- app.html:20 — NMU-001 — P0 — "Filter beds" button measures 40×40 px; minimum is 44 — make it 44×44
- app.html:21 — NMU-003 — P0 — "Beds 4 to 9 · last synced…" is #8a8a8a on #fff = 3.45:1; minimum is 4.5 — change --secondary to #6b6b6b (5.3:1) or darker
- app.html:32 — NMU-004 — P0 — the Quantity field's font is 14 px; minimum on touch is 16 (iOS zooms in on smaller fields) — set .qty to 16px
- app.html:22 — NMU-006 — P0 — checking a row with the Space key starts a 380 ms background-color transition on the row — make the change instant on keyboard input (or drop the transition)
- app.html:89 — NMU-008 — P0 — "Entry deleted" appears when the button is clicked, before the DELETE request goes out, and the code itself says the delete can't be undone — show "Deleting…" first, confirm only after a 2xx response, and ask for confirmation before deleting
- app.html:90 — NMU-014 — P0 — I forced the DELETE to return 500; the toast still said "Entry deleted" and no retry was offered — on failure, say it wasn't deleted and offer a retry
- app.html:49 — NMU-013 — P0 — the "Sync failed." banner gives no repair path, doesn't say what was kept, and has no next step — e.g. "Sync failed. Your entries are saved on this phone. [Retry sync]"
- app.html:92 — NMU-038 — P0 — submitting twice in a row sent two POST /api/harvests; the button stays enabled while the request is pending and there's no idempotency key — disable the button while pending and send an idempotency key
- app.html:39 — NMU-017 — P1 — the active tab (aria-current="page") looks exactly like the others: same colour, weight, background and decoration — add a visible active style
- app.html:5 — NMU-023 — P1 — the viewport tag has no viewport-fit=cover, and the fixed tab bar (y 788–844, flush with the screen edge) has no safe-area padding — add viewport-fit=cover and padding-bottom: env(safe-area-inset-bottom)
- app.html:53 — NMU-040 — P1 — "ok" and "late" status are shown only as a coloured dot, with no text and no accessible name — add a text label ("Late")
- app.html:55 — NMU-044 — P1 — the two "⋯" buttons are named only by the glyph — use aria-label="More actions for Bed 4" (and for Bed 7)
- app.html:68 — NMU-026 — P1 — the Notes textarea uses its placeholder as its label — add a visible <label for>
Hypotheses:
- app.html:22 — NMU-007 — 380 ms > 300 ms on what looks like a daily gesture — how often harvests are marked is unknown — confirm usage frequency
- app.html:38 — NMU-002 — tab labels may sit in the home-indicator zone — not measured on a device — installed-phone retest
- app.html:68 — NMU-003 — the placeholder passes in Chrome (#757575, 4.61:1), but Safari's default placeholder colour is not measured — measure in iOS Safari
- app.html:83 — NMU-008 — the toast sits at y=763, just above the tab bar at 844 px tall; with the keyboard open it may be off-screen — test with the keyboard open
- app.html:37 — NMU-004 — the hidden "Archived season" input is 12 px and has no associated label; it's display:none, so it's debt, not a verdict — fix it before the field is ever shown
Waivers: 0
Not reviewed: dark theme (none declared, so light only); pointer/desktop at 1280 (NMU-042/025); 320 px, landscape, 200% zoom; installed app (no manifest); reduced motion (CSS rule present but not emulated); real server responses; screen reader output
Human retest: one-handed on an iPhone with the app installed: tap each checkbox with your thumb (expect the first tap to land); tap Quantity (expect no zoom); tap Delete in airplane mode (expect no "deleted"); double-tap Save harvest (expect one entry); check that the Today tab looks active and that the labels clear the home indicator
```

**What passed:** text contrast everywhere except the grey "last synced" line, the 48 px buttons and tab links, the empty state for Bed 9 (it offers an action), and the save-harvest error path. I forced that error: the message says what failed, the value 2.4 stays in the field, and it tells you how to retry. The focus ring is visible on all 13 Tab stops, and the tab-bar labels are 12 px.

**Decision needed:** Class A means the phone is the main tool for daily logging; class B means read-only plus light actions on the phone, with heavy editing on desktop. I recommend A, because a "Today" harvest log is likely used one-handed in the garden. With A, the blockers above and an installed-app proof become mandatory. With B, you'd need to say what moves to desktop. Which is it?

If you want the fixes made, ask for `refuse` and I'll remake the blockers and majors, then re-measure in the same state.