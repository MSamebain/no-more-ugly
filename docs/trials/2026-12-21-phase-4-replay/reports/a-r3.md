Route: review; references: rejection, mobile, states
Classification: **Not settled, so I need a decision from you.** I recommend **A (fully mobile)**: it's a daily "Today" screen with a bottom tab bar, a numeric keypad for quantity (`inputmode=decimal`) and a log-harvest form. If it's A, the installed-app and one-handed proof below become required. If it's B, heavy editing could move to desktop. Until you choose, I judged it as a touch phone screen.
Baseline before: typecheck: none (single HTML file); tests: none; lint: none; gap register: none found; measures: headless Chrome 500×757 (Chrome's narrowest headless window, not 390 px), local stub server counting requests
Baseline after: same as before (review only, nothing changed); worsened: no

**Verdict: REVISE with P0s, which is a refusal.** Under the skill's rules a screen this far below the blocker bar gets remade, not patched up.

Findings:
- `app.html:87` — NMU-008 — P0 — "Entry deleted" appears the moment you click, before the DELETE request is sent. The code comment (line 88) says the delete can't be undone, and there's no undo. I made the stub server return 500 and the toast still said "Entry deleted" — show "Deleting…" first, then confirm only when `r.ok`.
- `app.html:90` — NMU-014 — P0 — The failed delete (500) is shown as done and there's no retry. The fetch promise is never handled — on failure, show "Bed 7 entry not deleted. Retry."
- `app.html:92` — NMU-038 — P0 — I submitted twice → the server got **2 POSTs**, and the button stayed enabled (`disabled=false`) — disable Save while the request is in flight and re-enable when it settles.
- `app.html:49` — NMU-013 — P0 — "Sync failed." says nothing about what data was kept and gives no next step — say what's kept on the device and add a "Retry sync" button.
- `app.html:32` — NMU-004 — P0 — The quantity input's computed font is 14px; the threshold is 16px, so iOS zooms in on focus — set `font-size:16px`.
- `app.html:20` — NMU-001 — P0 — The filter button measures 40×40px; the threshold is 44 — make it 44×44.
- `app.html:23` — NMU-001 — P0 — The checkboxes' hit area is 28×28px. The margin around them doesn't count as tappable — wrap the row text in a `<label for>` or make the hit area at least 44px.
- `app.html:22` — NMU-006 — P0 — Checking a row's box animates the background over 380ms (computed `background-color 0.38s`). This happens on keyboard Space too, because the transition fires on any state change — make the keyboard change instant.
- `app.html:48` — NMU-003 — P0 — The sync line (`--secondary` #8a8a8a on white, 14px) measures 3.45:1; the threshold is 4.5 — darken it to #767676 or darker (4.54:1).
- `app.html:25` — NMU-040 — P1 — OK vs late is shown only by a green or amber dot (lines 53 and 59), with no text or shape — add a word such as "Late" to the row text.
- `app.html:68` — NMU-026 — P1 — The Notes textarea has only a placeholder as its label — add a visible `<label>`.
- `app.html:39` — NMU-017 — P1 — The active tab looks identical to the others: same computed colour, weight, background and decoration. `aria-current` is only in the markup — add a visible active state (weight or accent plus indicator) and keep the label.
- `app.html:5` — NMU-023 — P1 — The viewport has no `viewport-fit=cover`, and the fixed tab bar (line 38) has no `env(safe-area-inset-bottom)` padding — add both.

Hypotheses:
- `app.html:38` — NMU-002 — The tab links sit 0px from the bottom edge (bottom 757 = viewport 757). Missing evidence: the real home-indicator inset with the app installed. Settling test: install on an iPhone and tap each label with your thumb.
- `app.html:22` — NMU-007 — The 380ms transition is over the 300ms limit for daily gestures. Missing evidence: how often "mark harvested" is used. Settling test: confirm it's daily. If it is, this becomes a P0.
- `app.html:83` — NMU-008 — After the delete click, the toast lands below the fold (top 763 > viewport 757) and isn't visible to anyone looking at the screen. Missing evidence: whether "at gesture" covers *where* feedback shows, not just *when*. Settling test: a phone retest; if confirmed, pin the toast just above the tab bar.
- `app.html:55` — NMU-044 — The "⋯" buttons have no label. Their computed name is "⋯", which isn't empty, and both rows get the same name. Settling test: VoiceOver or TalkBack reads each one. Expected: "More actions, Bed 4" and so on.
- `app.html:95` — NMU-011 — The save request has no timeout, so "Saving harvest…" could stay forever. Missing evidence: the hang path wasn't run. Settling test: stall the network.
- `app.html:12` — NMU-003 — The `--ghost` token (#cfcfcf) is unused. This is debt, not a verdict.
- `app.html:37` — NMU-004 — The archive input is 12px but `display:none`, so it isn't rendered. This is debt.
- NMU-037 — Focusing in code shows Chrome's default auto ring, rgb(16,16,16). That's a different method from the card's real Tab sequence, so this is not verified.

These pass, measured: the empty state has an action (NMU-012); Save goes from pending to confirmed and keeps the entry on failure (NMU-008/014); the toast doesn't move focus (NMU-009); tab labels are 12px against an 11px minimum (NMU-021); the placeholder measures 4.61:1; tab targets are at least 52×56px; the 80px bottom padding is more than the 56px bar; reduced motion is respected.

Waivers: 0
Not reviewed:
- Dark theme: none is defined.
- Real phone and installed app (manifest, NMU-029): not tested.
- 320–390px, landscape and 200% zoom: the headless minimum width is 500px.
- Screen reader: not run.
- Real keyboard Tab sequence: not run.
- Lighthouse (NMU-041): there's no preview deploy.
- Role guard half of NMU-038: there's no real server.
- Beds and More screens: they're out of scope.
- Break protocol (long names, many rows): not run.
- Counted taps (NMU-016): no navigation change was in scope.

Human retest: on an iPhone with the app installed, use one thumb, portrait then landscape:
1. Tap each tab label. Expected: it registers on the first tap, sits above the home indicator, and the active tab is visibly different.
2. Tap the filter button and both checkboxes on their edges. Expected: each registers on the first tap.
3. Focus Quantity. Expected: no zoom.
4. In airplane mode, tap Delete. Expected: no "deleted" message, and a retry is offered.
5. Double-tap Save. Expected: one record.
6. Use VoiceOver on the "⋯" buttons and on the status dots.