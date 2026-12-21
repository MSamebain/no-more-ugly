I reviewed app.html against the No More Ugly rules and it fails: **10 blockers (P0) and 4 majors (P1)**, so it should not ship. The screen needs remaking, not touching up. I measured everything below in headless Chrome at 390×844 with touch emulation. I changed no files.

**One decision first:** the screen has no mobile class, and that's yours to set. I'd recommend **A (fully mobile)**: it's a "Today" list for logging harvests, with a bottom tab bar, which looks like daily one-handed work. If you choose B instead, the touch and font blockers still apply, but you'd need to say which heavy edits move to desktop.

```markdown
Route: review; references: rejection, mobile, states
Classification: not set (needs your decision; A recommended)
Baseline before: typecheck n/a (one HTML file); tests none; lint none; gaps register none; measures: 10 P0, 4 P1 (Chrome headless 390×844, touch emulation)
Baseline after: same (review only, no changes); worsened: no
Findings:
- app.html:46 (CSS :20) — NMU-001 — P0 — Filter button is 40×40 px — make it at least 44×44
- app.html:52,58 (CSS :23) — NMU-001 — P0 — checkboxes have a 27×28 px hit area; the margin doesn't count and there's no wrapping label — wrap the row in a <label> or make the hit area at least 44 px
- app.html:48 (CSS :11,21) — NMU-003 — P0 — "Beds 4 to 9 · last synced" is #8a8a8a on white = 3.45:1 — darken to at least #767676
- app.html:67 (CSS :32) — NMU-004 — P0 — Quantity input is 14 px, so iOS zooms in on focus — set font-size 16px
- app.html:22 — NMU-006 — P0 — pressing Space on a checkbox starts a 380 ms background animation (measured) — instant change when triggered from the keyboard
- app.html:22 — NMU-007 — P0 — 380 ms on the main row action of the Today list, no waiver — at most 300 ms, or instant
- app.html:87-90 — NMU-008 — P0 — "Entry deleted" shows at the tap, before the request, and nothing can undo it (the comment at :88 says the server can't) — show pending, then confirmed
- app.html:89-90 — NMU-014 — P0 — DELETE got a 500 and the toast still said "Entry deleted"; the failure is never announced — handle the response and announce failure with a retry
- app.html:49 — NMU-013 — P0 — "Sync failed." gives no reason, no repair and no next step — say what's kept and add a "Retry sync" action
- app.html:92-98 — NMU-038 — P0 — 3 taps on Save harvest sent 3 POSTs (measured) — disable Save while a request is in flight and send an idempotency key
- app.html:5,38 — NMU-023 — P1 — no viewport-fit=cover; fixed bar has padding-bottom 0 — add viewport-fit=cover and padding-bottom: env(safe-area-inset-bottom)
- app.html:79 (CSS :39) — NMU-017 — P1 — the active tab looks the same as the others (weight 400, same colour, no indicator) — style [aria-current] with weight plus an accent mark
- app.html:53,59 — NMU-040 — P1 — on-time vs late is shown only by a green or amber dot — add the text "Late" or an icon
- app.html:68 — NMU-026 — P1 — the Notes textarea has only a placeholder as its label — add a visible <label for>
Hypotheses:
- app.html:38 — NMU-002 — tab labels sit about 22 px above the screen edge with inset 0, probably inside the home-indicator zone — not measured on a device — tap test on an installed iPhone
- app.html:55,61 — NMU-044 — "⋯" buttons are named only by the glyph, and both are identical — accessible name not checked with a screen reader — VoiceOver pass; fix with aria-label="More actions: Bed 4…"
- app.html:83 — NMU-008 — the toast is in the normal page flow, not pinned above the bar; it's visible only because the page is 863 px tall — longer list not tested — add 20 rows and save
- app.html:37,76 — NMU-004 — hidden archive input is 12 px — not rendered (display:none), so this is debt
- app.html:12 — NMU-003 — the --ghost token is about 1.56:1 but no text uses it — debt
- app.html:46-81 — NMU-037 — Chrome's default focus ring was visible in the screenshot; its ratio wasn't computed — Tab through everything and measure the ring
Waivers: 0
Not reviewed: real phone and installed app: not available; 320 px, landscape, 200% zoom: not run; dark mode: the page has no dark styles and forced dark wasn't tested; screen reader: not run; Lighthouse (NMU-041): no preview URL; Beds and More screens, Filter and "⋯" menus: no behaviour wired; desktop: out of scope; loading (NMU-010/011): only text status exists, not timed on a slow network
Human retest: on an installed iPhone, one thumb: tap Filter, both checkboxes and each tab, all on the first try; focus Quantity (no zoom); go offline and delete Bed 7 (must say it failed and offer a retry); tap Save 3× fast (one entry only); check the tab labels sit clearly above the home indicator
```

Some things already work and shouldn't change:
- **Save harvest:** "Saving…" then "Saved", and on failure it keeps your entry and offers a retry.
- **Empty state:** it has a clear "Log first harvest" action.
- **Toast:** it never takes focus.
- **Contrast:** the buttons and body text are well above the minimum (7.9:1 or better).

The biggest fix is Delete. It's the only action that can't be undone, and it's currently the only one that claims success before the server answers. Whether it should also ask for confirmation is a product call. I'd recommend pending then confirmed, plus a confirmation step, since an undo isn't possible on the server.

Should I go ahead and remake the screen to fix these, once you've confirmed the class?