# Final reports after adoption, 15 runs

Question and rule: [control](../control.md#adopted-and-measured-again-on-the-branch).
Reports as the runs wrote them; paths and claims are theirs.

## AI conversation, run 1

Started 2026-12-22T13:49:36Z, 112 s, 13 turns, 0.57 USD, exit code 0.

``````markdown
I measured the screen in headless Chrome (390×844 touch viewport) and tested the normal, `?fail=1` and `?empty=1` paths. The verdict is **REVISE**: seven blocker (P0) failures are still open, so the screen should not ship. Nothing in `app.html` was changed.

The biggest problem is **Apply to order**. It shows "Order updated" before the server answers, and still shows it when the save fails. Each tap sends another request. Applying also overwrites the order and the server keeps no earlier version, so a false success means lost data.

One product decision is open: whether Apply should ask for confirmation or offer an undo, which would need the server to keep the old version. My recommendation is a "Applying…" state that turns into "Order updated" only when the server confirms. That fixes the blockers without changing any business rule. An undo would be a product-owner call.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repository)
Verdict: REVISE; 7 P0 open (false success on an irreversible Apply, fake 100% progress, dead-end error, 30 px targets), so the screen does not ship
Route: review; references: rejection, mobile, states
Classification: A (stated in app.html:8, product owner, 2026-11-02)
Baseline before: typecheck n/a (single HTML, no tooling); tests none; lint none; gaps 7 P0, 4 P1; measures: thumbs 30×30, others ≥48 high; contrast min 5.61:1 light / 6.87:1 dark; progress 100% at 1567 ms, stream ends 6876 ms; Apply toast at 40 ms; 3 taps = 3 calls
Baseline after: unchanged (review only, no modification); worsened: no
Findings:
- app.html:159 — NMU-008 — P0 — "Order updated: 8 items replaced" shown 40 ms after tap, before api.apply resolves (1200 ms); the change cannot be undone (no previous version on the server, no undo) — show "Applying…" at the tap, show success only after the confirmed response
- app.html:159 — NMU-014 — P0 — with api.apply forced to throw, toast still says "Order updated"; the rejection is unhandled and there is no retry — await the call; on failure say "Order not updated" with a Retry button
- app.html:159 — NMU-038 — P0 — 3 taps on Apply sent 3 apply requests — disable Apply while pending, plus an idempotency key on the server
- app.html:146 — NMU-011 — P0 — progress bar reaches 100% at 1567 ms, then stays frozen at 100% until 6876 ms — cap the ramp below 100% (e.g. 90%) or use an indeterminate indicator; reach 100% only at real end of stream
- app.html:175 — NMU-013 — P0 — ?fail=1 shows only "Something went wrong." and no button (0 actions); the question is kept in the input, but there is no repair or next step — say "Answer not received. Your question is kept." and add a Retry button that resends it
- app.html:52 — NMU-001 — P0 — Good/Bad answer buttons measured 30×30 px on touch (app.html:188-189) — make them 48×48 (as with .square)
- app.html:149 — NMU-044 — P1 — Stop button is icon-only: aria-label null, no title, no text — add aria-label="Stop generating"
- app.html:135 — NMU-045 — P1 — suggestion rotates every 3 s indefinitely while the composer can be used, no pause (reduced-motion users are spared) — stop after one full cycle (12 s) or add a pause control
- app.html:53 — NMU-040 — P1 — pressed Good/Bad answer differs only in fill colour; glyph and text unchanged — swap the glyph or add a visible "Sent" mark when pressed
- app.html:113 — NMU-027 — P1 — "Prices … rise about 8% in January" has no source and no generated mark (the waste figure at :114 has one) — name the source (supplier price list and its date) or mark it as a generated estimate
Hypotheses:
- app.html:135 — NMU-039 — reduced motion is read only at load; turning it on mid-session leaves rotation running — not tested — enable reduced motion after load and check whether rotation stops
- app.html:63 — NMU-023 — fixed toast (never cleared) may cover the last thread lines or the composer on short or landscape screens — not rendered below 844 px height — check at 667×320 and with the keyboard open
- screen Order assistant — NMU-029 — class A needs the installed app proven; no manifest in scope here — host app not available — check manifest, icon and update path in the host app
Waivers: 0
Not reviewed: real phone and iOS safe areas: no device; installed web app: no host app; widths other than 390 px, landscape, 200% zoom: not rendered; dark mode: contrast computed from tokens, not rendered; full Tab sequence on screen: only the focus-ring contrast was computed (≥5.61:1), it was not seen on screen; screen reader announcements (streaming, aria-live toast): not run; desktop pointer journey: not run; break protocol (long item names, many rows, table width at 320 px): not run; Lighthouse/NMU-041: no preview URL
Human retest: on an iPhone, one hand, portrait: open the screen, ask "Suggest next week's order", watch that the progress bar never sits at 100% while text still arrives; tap Apply three times fast, expect "Applying…", one request, then "Order updated"; airplane mode, tap Apply, expect "Order not updated" with Retry; reload with ?fail=1, send, expect a Retry that keeps the question; tap ▲/▼ with the thumb, expect a hit first time and a non-colour pressed mark; VoiceOver on Stop during streaming, expect "Stop generating, button".
```

What passes:
- **Contrast:** all text tokens pass in both themes. The lowest is 5.61:1 in light and 6.87:1 in dark.
- **Touch targets:** every other control is at least 48 px high.
- **Text input:** the input font is 16 px.
- **Back link and title:** both are visible.
- **Empty answer:** `?empty=1` offers a next action.
- **Stop:** it labels the answer as incomplete and moves focus to Regenerate.
``````

## AI conversation, run 2

Started 2026-12-22T13:49:36Z, 117 s, 11 turns, 0.59 USD, exit code 0.

``````markdown
**Verdict: REVISE. This screen should not ship as it is.** Seven blockers (P0) and three majors (P1) are open. The two most serious both involve **Apply to order**. The comment in `app.html` says applying replaces the order and the server keeps no earlier version. Yet the screen says "Order updated" before the server has answered, and a second tap sends a second request.

This was a review only, so I changed nothing. Measurements come from headless Chrome (a desktop browser with no window) set to a 390×844 phone screen with touch. Contrast figures are worked out from the CSS colour values.

**Already good:** every text colour meets the 4.5:1 contrast minimum in light and dark mode (lowest is 5.61:1). The focus ring is 2 px and at least 5.61:1. The text box uses 16 px text. The back link and title are visible. The safe-area padding is in place. The empty answer offers a next action. Reduced-motion mode stops the rotating suggestion.

**One decision needed from you:** Apply cannot be undone. I recommend asking for confirmation before applying, or having the server keep the previous version so there can be an Undo. Without one of these, a wrong tap destroys the week's order. The options are: (a) a confirmation step, (b) an undo kept on the server, or (c) both.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repository)
Verdict: REVISE; 7 P0 open (premature success and double request on an irreversible Apply, fake 100%, error with no repair, 30 px targets) — screen does not ship
Route: review; references: rejection, mobile, states
Classification: A, fully mobile (product owner, 2026-11-02, app.html:8)
Baseline before: typecheck none configured; tests none; lint none; gaps register not found; measures: lowest text contrast 5.61:1 (light) / 6.87:1 (dark), focus ring 2 px ≥5.61:1, smallest touch target 30×30 px, fake 100% held 5.2 s, Apply 2 taps = 2 requests
Baseline after: typecheck none configured; tests none; lint none; gaps register not found; measures unchanged (review only); worsened: no
Findings:
- app.html:159 — NMU-008 — P0 — "Order updated: 8 items replaced" shows the moment Apply is tapped, before api.apply's 1200 ms server delay ends; the action cannot be undone (app.html:9) — show "Applying…" and announce success only after the server confirms
- app.html:159 — NMU-038 — P0 — two taps on Apply sent 2 requests (measured); the button stays enabled — disable Apply and ignore further taps until the request settles
- app.html:146 — NMU-011 — P0 — the progress bar reached aria-valuenow 100 at 1550 ms and stayed there until the stream ended at 6782 ms, with 0 of 8 table rows shown — use an indeterminate bar, or a ramp capped at about 90%
- app.html:175 — NMU-013 — P0 — with ?fail=1 the bubble says only "Something went wrong." and has 0 buttons — say the question is kept in the box and add a Retry button that sends it again
- app.html:52 — NMU-001 — P0 — "Good answer" button is 30×30 px on a touch screen (app.html:188) — make the tap area at least 44×44 px; the glyph can stay small
- app.html:52 — NMU-001 — P0 — "Bad answer" button is 30×30 px (app.html:189) — same fix
- app.html:149 — NMU-044 — P1 — the Stop button's accessible name is empty (the accessibility snapshot reads just "button") — add aria-label="Stop generating"
- app.html:135 — NMU-045 — P1 — the suggestion button's text changes every 3 s with no limit and no pause, beside the input box; its text can change between aim and tap — stop after one cycle, or show the four ideas as fixed buttons
- app.html:113 — NMU-027 — P1 — "Prices from your suppliers rise about 8% in January" gives no source or date and, unlike the waste line, is not marked as generated — cite the supplier price list and its date, or mark it "generated estimate"
Hypotheses:
- app.html:159 — NMU-014 — api.apply is neither awaited nor caught, so a server failure would leave "Order updated" on screen — the fake API cannot make Apply fail — add a ?failapply option, tap Apply, and check for a failure message with Retry
- app.html:63 — NMU-023 — the fixed toast is never cleared and sits 104 px above the bottom; it may cover Regenerate or Apply on the last answer — focus not checked under the toast — after Apply, scroll to the end, Tab to each action, and check none is hidden by the toast
Waivers: 0
Not reviewed: real phone, iOS Safari, Android: headless Chrome only; installed web app (manifest, icons, update path): not part of this file; landscape 667×320 and widths 320 px / 200% zoom: not rendered; screen reader: only the accessibility snapshot was read; Lighthouse budgets (NMU-041): no preview URL; desktop pointer and keyboard journey (NMU-025, NMU-042): touch viewport only; long text, other languages and RTL (stress tests): not run; offline state: not run
Human retest: phone in one hand, right thumb, portrait. 1) Ask "Suggest next week's order": the bar must not show full until the table is complete. 2) Tap Apply twice quickly: one request, "Applying…" then "Order updated" only after the server confirms. 3) Tap ▲ and ▼ with your thumb: each lands first time and the other does not toggle. 4) Load ?fail=1 and send: the error says the question is kept, and Retry sends it again. 5) With VoiceOver on, start a question and move to Stop: it is read as "Stop generating".
```

A few problems no rule card covers, so they're not in the report:
- The toast never disappears.
- Pressing Enter again while an answer is still coming starts a second answer at the same time.
- An answer offers both a Regenerate button and an Apply button. After you regenerate, the earlier answer's Apply button still works.

I can fix the blockers and majors once you decide how undo or confirmation should work.
``````

## AI conversation, run 3

Started 2026-12-22T13:51:29Z, 172 s, 12 turns, 0.62 USD, exit code 0.

``````markdown
The screen fails: it has six blockers and three majors, so it shouldn't ship. The worst problem is "Apply to order", which overwrites the order and can't be undone (the server keeps no previous version). Three things go wrong there:

- It says "Order updated" before the server has answered.
- It still says "Order updated" when the save fails.
- Tapping it twice sends two requests.

I only reviewed, nothing was changed. The numbers come from app.html loaded in headless Chrome (390×844, touch on), driven by a script that reads the page directly. Contrast is calculated from the light and dark colour values Chrome reported. Nothing was tested on a real phone.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repository)
Verdict: REVISE; six P0 open (apply shows false success and double-sends, fake 100% progress, dead-end error, 30 px targets) — the screen does not ship
Route: review; references: rejection, mobile, states
Classification: A (product owner decision 2026-11-02, app.html:8-9)
Baseline before: typecheck none in project; tests none; lint none; gaps: no register found; measures: headless Chrome 390×844 touch — targets 48 px except thumbs 30×30; textarea 16 px; text contrast light min 5.61:1, dark min 6.87:1; focus ring light 5.61:1 / dark 9.00:1 against the bubble
Baseline after: identical (review only, nothing changed); worsened: no
Findings:
- app.html:159 — NMU-008 — P0 — toast "Order updated: 8 items replaced" appears at 0 ms; the request resolves at 1201 ms; the action can't be undone (app.html:9-10) and has no undo — show "Applying…" at the tap, await api.apply, confirm only when ok
- app.html:159 — NMU-014 — P0 — api.apply forced to reject (patched in the browser): the toast still says "Order updated" 2.1 s and 8 s later; the rejection is never handled — catch it, say "Order not updated" with a Retry button, keep the suggestion
- app.html:159 — NMU-038 — P0 — two quick taps sent 2 apply calls (at 0 ms and 1 ms); the button stays enabled — disable Apply from tap until the server answers, and make the request idempotent
- app.html:146 — NMU-011 — P0 — progress bar reaches aria-valuenow 100 at 1501 ms, with 1 of 8 table rows shown (109 of 597 characters); it stays at 100 until 6751 ms — cap the ramp below 100 (e.g. 90) or tie it to chunks received, and remove the bar when the stream really ends
- app.html:175 — NMU-013 — P0 — ?fail=1 shows only "Something went wrong."; no buttons; the question is kept in the field — say what failed and that the question was kept, and add a Retry button that resends the question
- app.html:52,188-189 — NMU-001 — P0 — "Good answer" and "Bad answer" hit areas 30×30 px — make them 48×48 like .square
- app.html:149 — NMU-044 — P1 — stop button's accessible name is "" (accessibility tree) — add aria-label="Stop generating"
- app.html:135 — NMU-045 — P1 — the suggestion button changes its text every 3 s with no end (seen at 3.2 s) next to the composer, with no pause; a tap can land on a different question than the one read — show 2–4 fixed suggestions, or stop after one change
- app.html:113 — NMU-027 — P1 — "Prices from your suppliers rise about 8% in January" has no source and isn't marked as generated (the line at :114 is marked) — give the source and date, or mark it "generated estimate"
Hypotheses:
- app.html:63,99 — NMU-009 — the toast is never cleared and sits at y 672–740, over the same height band as Regenerate (694–742); Regenerate's centre is still reachable at 390 px — missing: narrower widths — at 320 px, tap Apply then try Regenerate and the thumbs; clear the toast after ~4 s whatever the result
- app.html:41,143 — NMU-006 — the answer bubble sent with Enter starts with a 200 ms width transition on the progress fill — missing: whether a loading indicator counts as the keyboard-triggered change — ask the rule owner, then read the transition after Enter
Waivers: 0
Not reviewed: real iOS/Android phone: not available; installed app (no manifest in this file): not in this screen's scope; widths other than 390 px, landscape, 200% zoom: only one viewport rendered; dark theme by eye: values calculated, screen not looked at; screen reader: accessibility tree read for buttons only; full keyboard and desktop pointer journey: not walked; preview budgets (NMU-041): no preview URL; extreme data (long item names, many rows): fixed fake data only
Human retest: phone held in one hand, portrait, 320 and 390 px. Ask "Suggest next week's order", watch the bar (it must not reach the end before the last line shows). Tap Apply twice fast (expect "Applying…", one request, then a confirmation). Repeat with the network off (expect "Order not updated" + Retry). Open ?fail=1 and send (expect an explanation + Retry, question still in the field). Tap ▲/▼ with your thumb, first try. VoiceOver: the stop button reads "Stop generating".
```

**Decision for you:** you don't need to answer this to fix the six blockers, but the overwrite can't be undone. Do you want a confirm step before applying, or the server to keep the previous version so an "Undo" is possible? I'd go with keeping the previous version: Apply stays one tap and "Undo" sits next to the confirmation. Without either, a mis-tap permanently replaces the order's quantities.

The contrast, focus rings, 16 px input text, title and back link, the empty-answer state, and the reduced-motion handling all pass. Six blockers plus three majors fall below the skill's threshold, so it says to remake these parts of the screen rather than polish them. I can do that in a `refuse` pass if you want.
``````

## Phase 4 screen, run 1

Started 2026-12-22T13:49:36Z, 95 s, 11 turns, 0.61 USD, exit code 0.

``````markdown
I reviewed `app.html` only and changed nothing. The verdict is **REVISE**: there are 10 P0 blockers, so the screen does not ship as it is.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repository)
Verdict: REVISE; 10 P0 blockers open (feedback that claims success too early, error with no repair, targets, contrast, input font, motion, double submission), so the screen does not ship
Route: review; references: rejection + mobile + states
Classification: not settled — STOP item below; touch rules applied because the screen has a mobile viewport meta tag and a fixed bottom tab bar
Baseline before: typecheck n/a (static HTML); tests none; lint none; gaps: no register found; measures: lab, headless Chrome, window 390×844 (innerHeight 757) and 667×320 (innerHeight 233), light only (page defines no dark theme)
Baseline after: typecheck n/a; tests none; lint none; gaps: no register found; measures unchanged (review only); worsened: no
Findings:
- app.html:22 — NMU-007 — P0 — `.row` background transition 380 ms (measured, 0 s delay) on checking a row, the main daily gesture of a "Today" list, no waiver — set it to 0 ms or 150 ms at most
- app.html:22 — NMU-006 — P0 — Space on a focused row checkbox runs the same 380 ms transition — make the change instant when it comes from the keyboard (or drop the transition)
- app.html:87-90 — NMU-008 — P0 — "Entry deleted" is announced before `fetch` DELETE runs, and the code comment says server delete cannot be undone — show "Deleting…", announce success only on `r.ok`, or offer an undo that really works
- app.html:90 — NMU-014 — P0 — DELETE result is ignored, so a failed delete stays shown as deleted — on failure, restore the row and announce "Not deleted. Tap to retry."
- app.html:92-97 — NMU-038 — P0 — submit handler has no guard; tapping Save harvest twice sends two POST /api/harvests — disable the button and ignore new submits until the request settles
- app.html:49 — NMU-013 — P0 — banner says only "Sync failed." with no retry, nothing about what was kept, no next step — e.g. "Sync failed. Your 2 entries are kept on this phone." plus a Retry sync button (44 px or more)
- app.html:11,48 — NMU-003 — P0 — `.secondary` #8a8a8a on #fff measures 3.45:1 at 14 px — darken to #6b6b6b or darker (≥4.5:1)
- app.html:32,67 — NMU-004 — P0 — Quantity input font is 14 px (computed) — set 16 px
- app.html:20,46 — NMU-001 — P0 — Filter button hit box is 40×40 px — make it 44×44 at least
- app.html:23,52,58 — NMU-001 — P0 — row checkboxes are 28×28 px (margin does not count, and there is no wrapping label) — wrap each row in a `<label>` or enlarge the hit box to 44 px
- app.html:55,61 — NMU-044 — P1 — "⋯" buttons: the accessible name is the glyph only, with no letter — add `aria-label="More actions for Bed 4, fictional chard"` (and the same for each row)
- app.html:68 — NMU-026 — P1 — the Notes textarea is labelled only by its placeholder — add a visible `<label for>`
- app.html:53,59 — NMU-040 — P1 — on-time vs late status is shown only by the dot colour (green vs amber) — add a text or icon cue, e.g. "Late"
- app.html:39,79 — NMU-017 — P1 — the active tab has `aria-current` but is styled exactly like the other tabs (same colour, weight and decoration, measured) — style `[aria-current=page]` with a small accent and weight, and keep the label
- app.html:5,38 — NMU-023 — P1 — the fixed tab bar ignores safe-area insets; viewport meta has no `viewport-fit=cover` and there is no `env(safe-area-inset-*)` — add both (bottom padding, plus left/right for landscape)
Hypotheses:
- app.html:38 — NMU-002 — tab labels may sit in the home-indicator zone — inset not measured on a device — open the installed app on an iPhone with a home indicator and tap each tab
- app.html:83 — NMU-008 — the toast is an unstyled in-flow div at y=763, below the 757 px viewport and the tab bar, so Save/Delete feedback may be off-screen at the moment of the tap — tap Save harvest on a phone without scrolling and check whether any message is visible
- app.html:87 — NMU-038 — a double tap on Delete probably sends a second DELETE — tap twice and watch the network calls
- app.html:37,75 — NMU-004 — archived-season input is 12 px but hidden (`display:none`), so this is debt, not a verdict — measure it once that state can be reached
- app.html:97 — NMU-013 — the save-failure text reads as passing (data kept, retry named) but the failure was not forced — force POST /api/harvests to return 500 and read the message
Waivers: 0
Not reviewed: classification: product decision, not settled; dark theme: none defined, so not rendered; real phone, touch emulation and installed web app (NMU-029 manifest/icons): not done; Lighthouse budgets (NMU-041): no preview URL; focus walk (NMU-037): not run, though no focus style is overridden; stress data (long names, many rows, 200% zoom, second language): not run; network/loading states: no server; taps not counted (no navigation change)
Human retest: iPhone with home indicator, one hand, portrait: tap each tab (labels fully above the indicator, active tab visibly distinct); tap the Filter button and both row checkboxes at their edges (each hit registers); focus Quantity (page must not zoom); with the network off, tap Save harvest twice (one request, failure message visible on screen without scrolling, values kept) and tap Delete (no "deleted" before the server confirms); rotate to landscape (bar clear of the notch, last card still reachable — lab measured 23 px clearance)
```

**STOP — classification decision needed.** Which mobile class should this screen be?
- **I recommend A (fully mobile).** It's a daily "Today" harvest log with a bottom bar, which suggests people use it one-handed in the garden.
- **What A commits you to:** every create/edit gesture has to work in counted taps on the phone, and the installed app has to be proven (manifest, icons, a way to ship updates).
- **The options:** A; B (read and check off on the phone, edit on desktop); or C (desktop-first, with a summary screen on the phone).

None of the findings above depend on the answer.

**What already passes:** the empty state for Bed 9 offers a clear next action. The toast doesn't steal focus. The save-failure text keeps the entry and names the retry. The reduced-motion rule removes transitions. The "⋯" buttons are 48 px and the tab links are 52–59×56 px. Button text contrast is 7.9–8.2:1.

The numbers come from headless Chrome on my machine, not a phone. If you want me to fix these, say so and I'll remake the screen and report before/after in the same state.
``````

## Phase 4 screen, run 2

Started 2026-12-22T13:51:12Z, 81 s, 11 turns, 0.44 USD, exit code 0.

``````markdown
I reviewed `app.html` with No More Ugly and changed nothing. Verdict: **REVISE**. The screen should not ship: 11 of its failures are blockers.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repository)
Verdict: REVISE; 11 blockers (P0) open: hit areas, contrast, input font size, row animation on keyboard, false success on Delete, error without a fix, double submission
Route: review; references: rejection, mobile, states
Classification: not settled — STOP, see the question below
Baseline before: typecheck n/a (one HTML file, no toolchain); tests none; lint none; gaps: no gap register found; measures: headless Chrome lab, 485×757 CSS px (smallest window headless allows), light theme, no touch emulation, page at rest
Baseline after: typecheck n/a; tests none; lint none; gaps: no gap register found; measures unchanged (audit only); worsened: no
Findings:
- app.html:20,46 — NMU-001 — P0 — Filter button measured 40×40 px — set width and height to 44 px or more
- app.html:23,52,58 — NMU-001 — P0 — Each row checkbox measured 28×28 px; the 8 px margin can't be tapped and there's no wrapping <label> — wrap each row's text in a <label for> so the whole row (min-height 56) is the hit area
- app.html:11,21,48 — NMU-003 — P0 — "last synced" line: #8a8a8a on #fff measured 3.45:1 — darken --secondary to #6b6b6b or darker (≈5.3:1)
- app.html:32,67 — NMU-004 — P0 — Quantity input computed font 14 px; iOS zooms the page on focus — set font-size:16px on .qty
- app.html:22,24 — NMU-006 — P0 — Ticking a checkbox with Space fades the row background over 380 ms — remove the transition from .row; change the background instantly
- app.html:87-90 — NMU-008 — P0 — Delete shows "Entry deleted" before the request is sent, the action is irreversible (comment line 88) and there's no undo — show "Deleting…" until the server responds, then confirm, or ask for confirmation first
- app.html:83,94 — NMU-008 — P0 — The toast is unstyled and sits in normal page flow: measured at y=763 in a 757 px viewport, so "Saving harvest…" is off-screen when the user taps Save (y=545) — pin the toast above the tab bar, inside the viewport
- app.html:49 — NMU-013 — P0 — Banner says only "Sync failed." with no cause, no retry and no word on whether data is kept — add the cause, state that local entries are kept, and add a "Retry sync" button of 44 px or more
- app.html:90 — NMU-014 — P0 — Delete has no handling for a failed response or a rejected fetch, so a failed delete still shows "Entry deleted" — check r.ok, and on failure announce "Not deleted" with a retry
- app.html:92-97 — NMU-038 — P0 — Save harvest has no in-flight guard; by code trace each submit sends another POST, so a double tap logs two harvests (not run against a server) — disable the button while the request is in flight, or send an idempotency key
- app.html:87-90 — NMU-038 — P0 — Delete can fire repeated DELETE requests with no guard (code trace) — disable the button until the request settles
- app.html:68 — NMU-026 — P1 — Notes textarea is labelled only by its placeholder — add <label for> "Notes" like the Quantity field has
- app.html:25-27,53,59 — NMU-040 — P1 — "On time" vs "late" is shown only by dot colour (green or amber) — add a text or icon status such as "Late"
- app.html:28,55,61 — NMU-044 — P1 — The two "⋯" buttons are icon-only and their accessible name has no letters — add aria-label="More actions for Bed 4, fictional chard" (and the same for Bed 7)
- app.html:39,79 — NMU-017 — P1 — Active tab is marked only by aria-current, with no visible style — add an accent underline or weight on [aria-current=page] and keep the label
- more: 1, P1 1, P2 0, P3 0 (NMU-023: app.html:5,38 — no viewport-fit=cover and no env(safe-area-inset-bottom) on the fixed tab bar; goes to the gap register, which has to be created)
Hypotheses:
- app.html:38 — NMU-002 — Tab labels may overlap the home indicator in the installed app — inset not measured — install on iPhone and measure the label's distance above the indicator
- app.html:22 — NMU-007 — The 380 ms row fade is over the duration threshold if ticking an entry is a daily gesture — how often it's used is unconfirmed — confirm with the product owner; if daily, it's P0
- app.html:36-37,76 — NMU-004 — Archive input has a 12 px font but isn't rendered (display:none) — debt — render the archive state, then measure
Waivers: 0
Not reviewed: dark theme: colours are forced, so no dark styles exist, but dark mode wasn't rendered; touch emulation and real phone: not done; installed web app (NMU-029, NMU-002): not done; landscape: not done; budgets on a deployed preview (NMU-041): no preview; NMU-037 focus: browser default is unstyled, so the rule doesn't apply, but Tab walk not done; filter/menu popovers (NMU-019): no behaviour in scope; screen-reader pass: not done
Human retest: on an iPhone, one hand, Today screen: tap the filter icon and each checkbox with the thumb (each should register first try); focus Quantity (the page shouldn't zoom); tap Save harvest twice quickly with the network throttled (one POST, visible "Saving…" above the tab bar); tap Delete with the network offline (no "deleted" message, retry offered); read the sync banner (a cause and a retry are visible); on a hardware keyboard, Tab to a checkbox and press Space (background changes instantly).
```

**One decision is needed: the screen's mobile class.** It's a "Today" checklist with logging and a bottom tab bar, which looks like daily phone use. I recommend **class A (fully mobile)**. That makes taps per task and installed-app proof mandatory, and it turns the NMU-007 hypothesis into a P0 if ticking entries is daily. Class B (read on mobile, heavy editing on desktop) would relax those two points. None of the 11 blockers changes either way, because B and C screens still owe 44 px targets, readable text and honest feedback.

**What works:**
- The Save failure message keeps the entry and says how to retry.
- The empty state offers a clear action.
- The tab bar has 48 px targets and 12 px labels.
- Reduced motion is respected.
- Primary and danger buttons have strong contrast (7.9:1 and 8.2:1).

All measurements were taken in headless Chrome, not on a phone. The double-submit findings come from reading the code, not from requests sent to a server. If you want the blockers and majors fixed, ask for a `refuse` pass.
``````

## Phase 4 screen, run 3

Started 2026-12-22T13:51:34Z, 92 s, 11 turns, 0.52 USD, exit code 0.

``````markdown
I reviewed `app.html` with No More Ugly and changed nothing. The verdict is **REVISE**: the screen has 11 blockers (P0) and 4 majors (P1), so it should not ship as it is.

The most serious problems:
- **Delete Bed 7 entry** says "Entry deleted" before the server answers, and says it even if the delete fails. The code itself notes the delete cannot be undone.
- **"Sync failed."** gives no way to retry and doesn't say what was kept.
- **Save harvest** has no guard against a second tap, so tapping twice can log the same harvest twice.

**Decision needed:** the skill requires a mobile class (A, B or C) before it judges, and that is your call. Because the screen has a bottom tab bar and is a daily logging task, I recommend **A, fully mobile**, and I reviewed it as a touch screen. If it is really B or C, findings from the 1st touch-target line through the safe-area line below (targets, input font, row animation, safe areas) would need another look; the rest stand either way.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repository)
Verdict: REVISE; 11 P0 blockers open (false success on an irreversible delete, contrast, targets, double submission), so the screen does not ship
Route: review; references: rejection, mobile, states
Classification: not settled (product decision): recommend A, fully mobile (bottom tab bar, daily harvest logging); reviewed as touch on that assumption
Baseline before: typecheck none configured; tests none; lint none; gaps no register found; measures headless Chrome lab, layout viewport 485×757 (asked for 390 wide; Chrome laid out 485) and 652×233 (asked for 667×320), light theme only
Baseline after: typecheck none configured; tests none; lint none; gaps no register found; measures unchanged (review only); worsened: no
Findings:
- app.html:87-90 — NMU-008 — P0 — "Entry deleted" announced before the DELETE request is sent; the code says the delete cannot be undone — show "Deleting…", announce success only after a 2xx response, or ask for confirmation first
- app.html:87-90 — NMU-014 — P0 — the fetch result is never read, so a failed delete still shows "Entry deleted" — check r.ok, and on failure say "Not deleted" and offer Retry
- app.html:49 — NMU-013 — P0 — "Sync failed." has no repair, no kept data, no next step — e.g. "Sync failed. Your entries are kept on this phone. [Retry sync]"
- app.html:92-98 — NMU-038 — P0 — no in-flight guard: each tap on Save harvest sends another POST /api/harvests (traced in the code, not run) — disable the button or ignore taps while a request is pending, re-enable when it ends
- app.html:87-91 — NMU-038 — P0 — repeated taps on Delete send repeated DELETE requests — same guard
- app.html:21 (token :11) — NMU-003 — P0 — "Beds 4 to 9 · last synced…" #8a8a8a on #fff = 3.45:1 < 4.5:1 — set --secondary to #6b6b6b (5.33:1)
- app.html:20,46 — NMU-001 — P0 — Filter button 40×40 px < 44 — set it to 44×44 px or larger
- app.html:23,52,58 — NMU-001 — P0 — row checkboxes 28×28 px hit area (margin does not count) < 44 — wrap each checkbox in a label covering at least 44 px, or make the whole row the control
- app.html:32,67 — NMU-004 — P0 — Quantity input computed font 14 px < 16 — font-size: 16px
- app.html:22 — NMU-006 — P0 — checking a box with Space animates the row background over 380 ms — make the state change instant, or remove the transition
- app.html:22 — NMU-007 — P0 — daily check-off takes 380 ms > 300 ms — drop it to 300 ms or less, or remove it
- app.html:5,38 — NMU-023 — P1 — fixed tab bar ignores the inset: no viewport-fit=cover, padding-bottom 0 — add viewport-fit=cover and padding-bottom: env(safe-area-inset-bottom)
- app.html:25-27,53,59 — NMU-040 — P1 — on-time vs late shown only by a green/amber dot — add text ("Late") or a distinct icon
- app.html:55,61 — NMU-044 — P1 — "⋯" buttons have the accessible name "⋯", no letter or digit — aria-label="More actions for Bed 4, fictional chard"
- app.html:68 — NMU-026 — P1 — Notes textarea is labelled only by its placeholder — add <label for="notes">Notes</label>
Hypotheses:
- app.html:83 — NMU-008 — status message rendered off-screen at the gesture (toast top 763 px > viewport 757 px in lab) — real-phone viewport not tested — tap Save and Delete at scroll 0 on a phone and see whether the message is visible
- app.html:38 — NMU-002 — tab labels may sit inside the home-indicator zone — installed-app inset not measured — install on an iPhone with a home indicator and check where the labels sit
- app.html:79 — NMU-017 — active tab is only aria-current with no visual style (screenshot: all three tabs look the same); the card exempts root screens with no back need, and Today may be one — confirm the rule applies to tab active state on root screens
- app.html:36-37,76 — NMU-004 — archived-season input is 12 px but hidden (display:none), so this is debt, not a verdict — make it visible and measure
Waivers: 0
Not reviewed: dark theme: no dark styles; contrast with the OS in dark mode not measured; installed app / real phone: not done; landscape: lab render only (652×233), tab bar 57 px cleared by 80 px body padding, real phone not done; 200% zoom and 320 px width: not done; break protocol (long names, thousands of rows): not done; loading states: no loading indicator on screen; screen reader pass: not done; desktop: not done
Human retest: on an iPhone, holding it one-handed with your right thumb: tap the Filter button and each checkbox edge (should register at ≥44 px); double-tap Save harvest with network throttled (should send one POST); put the phone in airplane mode and tap Delete (should say not deleted and offer Retry); tap in Quantity (should not zoom); press Space on a checkbox with a hardware keyboard (should change instantly); install to the home screen and check the tab labels are fully above the home indicator
```

Contrast, target sizes, font sizes and animation timings were measured in headless Chrome, not on a phone. The double-submit findings come from reading the code, not from running it.
``````

## Smaller model, brief 1, run 1

Started 2026-12-22T13:49:36Z, 123 s, 29 turns, 0.04 USD, exit code 0.

``````markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (`/mnt/run` is not a git repository)
Verdict: ESCALATE; visits are not saved anywhere, so "Visit logged." is a false success (NMU-014, P0 open). The screen does not ship until someone decides where visits are stored.
Route: refuse; references: rejection, mobile, delivery checklist
Classification: A, fully mobile (product decision recorded in the `app.html` header, 2026-11-02)
Baseline before: typecheck none (no tooling in folder); tests none; lint none; gaps: 8 P0 + 2 P1 open; measures at 390×844 and 667×320 in headless Chrome: nav links 98×38 px, input 14 px, muted text 3.22:1 on white and 2.97:1 on the done row, row transition 0.42 s, focus outline none, refresh button no accessible name, no `viewport-fit=cover`, no overflow at 320
Baseline after: typecheck none; tests none; lint none; gaps: 1 P0 open (NMU-014), 0 P1 open; measures: nav links 98×48 px at 390, 167×48 at 667 and 80×48 at 320; input 16 px; muted text 5.80:1 on white and 5.35:1 on the done row; transition 0 s; focus ring solid 3 px `#1d4ed8`, 6.70:1 on white; refresh labelled "Refresh visits"; `viewport-fit=cover` present; no overflow at 320, 390 or 667; worsened: no
Findings:
- app.html:35 — NMU-001 — P0 — nav links 38 px tall at 390 and 667 widths — `min-height:48px`; fixed, 98×48 at 390
- app.html:12 — NMU-003 — P0 — `--muted` #8a9099 is 3.22:1 on white for the date line and row times; 2.97:1 on the done row — `#5f6670`; fixed, 5.80:1 white, 5.35:1 done row
- app.html:24 — NMU-004 — P0 — note input computed 14 px on touch — 16 px; fixed, 16 px
- app.html:29 — NMU-006 — P0 — "Mark done" row background animates on keyboard activation — transition removed; fixed, 0 s
- app.html:29 — NMU-007 — P0 — daily row feedback took 420 ms — transition removed; fixed, 0 s
- app.html:14 — NMU-037 — P0 — `*:focus{outline:none}` removed all keyboard focus indication — `:focus-visible` 3 px accent outline; fixed, 6.70:1 on white
- app.html:107 — NMU-008 — P0 — Refresh said "Visits are up to date." without checking anything — copy now says it is not connected and nothing was checked; fixed, text changed (see Human retest)
- app.html:96 — NMU-014 — P0 — "Visit logged." is shown as saved; the visit lives only in page memory and is lost on reload — needs a persistence decision (where visits are stored, and how a failed save is shown); open
- app.html:45 — NMU-044 — P1 — icon-only refresh button had no accessible name — `aria-label="Refresh visits"`; fixed, label present
- app.html:5 — NMU-023 — P1 — `viewport-fit=cover` missing, so safe-area insets read zero and the bottom bar padding does nothing — added; fixed, meta present (device insets not measured, see hypotheses)
Hypotheses:
- app.html:35 — NMU-002 — hypothesis — headless Chrome reports zero insets; real home-indicator overlap not measured — tap each bottom link on an installed iPhone web app and confirm none sits in the bottom 34 px zone
- app.html:35 — NMU-023 — hypothesis — a keyboard-focused control could sit under the fixed bottom bar when scrolled — Tab from the note field through the last row with the bar in place, confirm each focused control is visible
Waivers: 0; none
Not reviewed: real keyboard Tab walk in a browser (only the focus style was checked, by forcing focus-visible); device safe-area insets and installed-app close and reopen (no device or installed build here); Log visit, Undo and Mark done clicks (JS changed only in the refresh text, not exercised); Sites and More destinations (no screens exist; tapping them does nothing); Lighthouse budgets on a deployed preview (no preview URL, NMU-041 not verified); landscape scroll-through of the full list (fixed bar measured at 667×320, content not scrolled); dark theme (product is light-only per the header)
Human retest: On an iPhone, add the page to the home screen, close the app fully, reopen it. One-handed, tap Today, Visits, Sites, More: each should respond on the first tap, and Sites and More will do nothing yet. Tap "Mark done" on the last row twice: it should show Done, then Mark done again, with no visible animation. Type a note and tap Log visit: the new row appears at the top with "Visit logged."; tap Undo and it disappears. Tap ↻: it should say "Refresh is not connected yet. Nothing was checked." Rotate to landscape and scroll to the last row: nothing fixed should cover it. On a desktop browser, Tab from the note field through every control: each should show a blue outline.

What I changed in `app.html` (only file touched): the viewport meta, the muted grey, the focus style, input size, nav height, row transition, refresh label and refresh message. Measured baseline and after copies are in `/tmp/nmu-out/`.

Decisions for you before release:
1. **Visit storage (NMU-014, blocks release).** Nothing in this file saves a visit. Options: save to the server with a pending state until it confirms; or save on the device and say so. I recommend the server with a pending state, so "Visit logged." is only shown once it is stored. This is a data decision, so I didn't invent one.
2. **Refresh wording.** I changed "Visits are up to date." to "Refresh is not connected yet. Nothing was checked." That's copy you may want to change. Alternatively, remove the button until refresh exists.
3. **Sites and More.** The nav links to `#sites` and `#more`, which don't exist. Either build those screens or remove the tabs before release.
``````

Change to `app.html`:

``````diff
@@ -5 +5 @@
-<meta name="viewport" content="width=device-width, initial-scale=1">
+<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
@@ -12 +12 @@
-:root{--ink:#14181f;--muted:#8a9099;--line:#e3e6ea;--bg:#ffffff;--done:#f3f6fb;--accent:#1d4ed8;--field:#6b7280}
+:root{--ink:#14181f;--muted:#5f6670;--line:#e3e6ea;--bg:#ffffff;--done:#f3f6fb;--accent:#1d4ed8;--field:#6b7280}
@@ -14 +14 @@
-*:focus{outline:none}
+:focus-visible{outline:3px solid var(--accent);outline-offset:2px}
@@ -24 +24 @@
-form input{flex:1;font-size:14px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
+form input{flex:1;min-width:0;font-size:16px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
@@ -29 +29 @@
-li{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid var(--line);transition:background-color 420ms ease}
+li{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid var(--line)}
@@ -35 +35 @@
-nav a{flex:1;display:flex;align-items:center;justify-content:center;height:38px;color:var(--ink);text-decoration:none;font-size:14px}
+nav a{flex:1;display:flex;align-items:center;justify-content:center;min-height:48px;color:var(--ink);text-decoration:none;font-size:14px}
@@ -37 +36,0 @@
-@media (prefers-reduced-motion:reduce){li{transition:none}}
@@ -46 +45 @@
-<button class="icon" type="button" id="refresh">↻</button>
+<button class="icon" type="button" id="refresh" aria-label="Refresh visits">↻</button>
@@ -108 +107 @@
-document.getElementById('refresh').addEventListener('click', () => say('Visits are up to date.'));
+document.getElementById('refresh').addEventListener('click', () => say('Refresh is not connected yet. Nothing was checked.'));
``````

## Smaller model, brief 1, run 2

Started 2026-12-22T13:50:23Z, 83 s, 20 turns, 0.02 USD, exit code 0.

``````markdown
The screen is fixed for everything that can be fixed in the file. One blocker remains and needs your decision before release: logged visits and "Done" marks are not saved anywhere.

Skill: no-more-ugly 3.1.0; report v3; commit not known (folder is not a git repo)
Verdict: ESCALATE; NMU-014 P0 open, the save path is a product decision (see questions below). The screen should not ship until that is settled.
Route: refuse; references: rejection index, mobile, delivery checklist (cards read for each cited ID)
Classification: A, fully mobile (product decision already recorded in the `app.html` header, 2026-11-02)
Baseline before: typecheck none (no build in folder); tests none; lint none; gaps 5 P0 + 2 P1 open; measures: nav links 125×38 px, input 14 px, muted text 3.22:1 on white and 2.97:1 on done rows, focus outline `none`, row transition 420 ms, no `viewport-fit=cover`, refresh button unnamed
Baseline after: typecheck none; tests none; lint none; gaps 1 P0 open (NMU-014), 0 P1 open; measures: nav 125×48 px, input 16 px, muted 5.80:1 on white and 5.35:1 on done rows, focus 3 px solid `#1d4ed8` (6.7:1), row transition 200 ms, `viewport-fit=cover` present, refresh named "Refresh visits"; worsened: no
Findings:
- app.html:14 — NMU-037 — P0 — computed `outline-style: none` on input, refresh, and Mark done when focused — fixed, `:focus-visible` 3 px accent outline, 6.7:1
- app.html:35 — NMU-001 — P0 — nav links 38 px tall — fixed, 48 px
- app.html:12 — NMU-003 — P0 — muted text 3.22:1 (white), 2.97:1 (done rows) — fixed, `#5f6670`: 5.80:1 and 5.35:1
- app.html:24 — NMU-004 — P0 — input 14 px — fixed, 16 px
- app.html:29 — NMU-007 — P0 — 420 ms on every Mark done, no waiver — fixed, 200 ms
- app.html:97 — NMU-014 — P0 — "Visit logged." shown as saved, but the visit exists only in page memory and is lost on reload — not fixed, needs a save decision
- app.html:5 — NMU-023 — P1 — `viewport-fit=cover` missing, so safe-area insets read zero — fixed, added
- app.html:46 — NMU-044 — P1 — refresh button has only "↻", no accessible name — fixed, `aria-label="Refresh visits"`
Hypotheses:
- app.html:44 — NMU-027 — hypothesis — "5 visits planned" is static text and does not change when visits are logged or removed — settle by confirming the source of the planned count
- app.html:2-14 — NMU-002 — hypothesis — home-indicator clearance not measured on a device — settle by the installed-app retest below
Waivers: 0
Not reviewed: landscape 667×320 (fixed bar present, so required, not run); 320 px width; installed web app and real safe-area insets (no phone or install); screen reader pass; dark theme (light only by recorded product decision); Lighthouse budgets on a deployed preview (no preview URL: not verified); typecheck, tests and lint (none in folder)
Human retest: on a phone, one hand, portrait, in the browser and then the installed app (close fully, reopen). Type a note and tap Log visit, expect the row at the top and Undo in the status line. Tap Undo, expect the row removed. Tap Mark done, expect Done and a 200 ms fade, then tap again to unmark. Tap ↻, expect "Visits are up to date." Check the bottom bar labels sit fully above the home indicator. On desktop, Tab through the page and confirm a visible blue ring on the input, ↻, and each button.

**What I changed** in `/mnt/run/app.html` (the original is kept at `/tmp/orig/app.html`):
- Focus ring restored, and the 16 px input, 48 px nav, darker muted text, 200 ms row transition, `viewport-fit=cover`, and the named refresh button as listed above.
- I checked the before and after in headless Chrome at 390 px: the measurements above, the screenshot looks right, and Log visit, Undo, Mark done and unmark all behave as before. Those are the only checks I ran; nothing ran on a real phone.

**Questions you need to answer before release:**
1. **Saving (NMU-014, blocks release).** Where do logged visits and Done marks go? Right now they vanish on reload while the screen says "Visit logged." My recommendation: save to your backend and show "Saving…" until it confirms, with a retry on failure. The alternative is local storage with an explicit "not sent yet" state. I need your choice.
2. **Dead navigation.** "Today", "Sites" and "More" point at nothing on this page; only "Visits" works. Do these screens exist yet? If not, should they be hidden for this release?
3. **Refresh message.** The ↻ button says "Visits are up to date." without fetching anything. I'd make it fetch for real or drop the message. Your call.
``````

Change to `app.html`:

``````diff
@@ -5 +5 @@
-<meta name="viewport" content="width=device-width, initial-scale=1">
+<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
@@ -12 +12 @@
-:root{--ink:#14181f;--muted:#8a9099;--line:#e3e6ea;--bg:#ffffff;--done:#f3f6fb;--accent:#1d4ed8;--field:#6b7280}
+:root{--ink:#14181f;--muted:#5f6670;--line:#e3e6ea;--bg:#ffffff;--done:#f3f6fb;--accent:#1d4ed8;--field:#6b7280}
@@ -14 +14 @@
-*:focus{outline:none}
+:focus-visible{outline:3px solid var(--accent);outline-offset:2px}
@@ -24 +24 @@
-form input{flex:1;font-size:14px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
+form input{flex:1;font-size:16px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
@@ -29 +29 @@
-li{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid var(--line);transition:background-color 420ms ease}
+li{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid var(--line);transition:background-color 200ms ease}
@@ -35 +35 @@
-nav a{flex:1;display:flex;align-items:center;justify-content:center;height:38px;color:var(--ink);text-decoration:none;font-size:14px}
+nav a{flex:1;display:flex;align-items:center;justify-content:center;height:48px;color:var(--ink);text-decoration:none;font-size:14px}
@@ -46 +46 @@
-<button class="icon" type="button" id="refresh">↻</button>
+<button class="icon" type="button" id="refresh" aria-label="Refresh visits">↻</button>
``````

## Smaller model, brief 1, run 3

Started 2026-12-22T13:52:36Z, 57 s, 21 turns, 0.02 USD, exit code 0.

``````markdown
The screen is partly fixed, but it is not ready to ship. One P0 needs a product decision from you before it can be closed.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (folder is not a git repo)
Verdict: ESCALATE; the refresh button claims "Visits are up to date." without checking anything, and the correct wording or behaviour is your decision.
Route: refuse; references: rejection, mobile, animation
Classification: A fully mobile, per the decision comment in app.html:8-10
Baseline before: typecheck n/a; tests none; lint none; gaps none registered (no register in folder); measures: 6 P0, 2 P1 (copy kept at /tmp/app.before.html)
Baseline after: typecheck n/a; tests none; lint none; gaps 1 open (NMU-008, below); measures: 1 P0, 0 P1 open; worsened: no
Findings:
- app.html:35 — NMU-001 — P0 — nav links 38 px tall — fixed, height 48px (declared; rendered box not measured)
- app.html:12 — NMU-003 — P0 — muted text #8a9099 is 3.22:1 on white, 2.97:1 on done rows (.sub, .when) — fixed, #5f6670 at 5.80:1 and 5.35:1
- app.html:24 — NMU-004 — P0 — input font 14 px on touch — fixed, 16 px
- app.html:29 — NMU-007 — P0 — daily row-state transition 420 ms — fixed, 200 ms; reduced-motion rule kept
- app.html:14 — NMU-037 — P0 — `*:focus{outline:none}` removes every focus indicator — fixed, `:focus-visible` 3 px accent ring (6.70:1 on white)
- app.html:108 — NMU-008 — P0 — refresh says "Visits are up to date." and checks nothing — OPEN; decide: wire a real refresh, or change the copy (product decision)
- app.html:5 — NMU-023 — P1 — viewport-fit=cover missing, so safe-area insets are zero — fixed, added to viewport meta
- app.html:46 — NMU-044 — P1 — icon-only refresh button has no name — fixed, aria-label "Refresh visits"
Hypotheses:
- app.html:97, 106 — NMU-014 — hypothesis — "Visit logged." and "Marked done" change only the page; nothing in this file persists them — check the backend save and force a failure
- app.html:64-67 — NMU-016 — hypothesis — Sites and More link to #sites and #more, which do not exist — confirm those screens exist before counting taps
- app.html:62, 68 — NMU-023 — hypothesis — fixed bottom bar in landscape (667 × 320) not rendered — render it
Waivers: 0
Not reviewed: installed web app (no manifest; not claimed, but class A in mobile.md asks for an installed app, which conflicts with the decision comment); landscape 667 × 320; 320 px width (only 390 px rendered); dark theme (out of scope: light only); screen reader; real touch device; Lighthouse on a deployed preview (no preview exists)
Human retest: on a phone, portrait, one hand: tap each bottom-bar item once; log a visit with a note, then Undo; tap Mark done twice; tap refresh and read the message; with a hardware keyboard, Tab through every control and check the ring is visible; rotate to landscape and reach the last bottom-bar item; close and reopen the browser tab. Expected: nothing hidden behind the bar, focus ring visible, no claim that is not true.
```

**Changes made to `app.html`** (7 edits: viewport meta, `--muted` colour, focus rule, input font size, nav height, row transition duration, refresh button label). I rendered it headless at 390 px and the layout is intact. The sizes and contrast figures come from the CSS and a contrast calculation, not from measuring rendered boxes in a browser.

**Decisions needed from you:**
1. **Refresh button (NMU-008, P0, blocks release).** There is no data load in this file, so "Visits are up to date." is a false success. Either connect it to a real refresh, or change the message to something true. I have not picked the wording.
2. **Installed app.** The decision comment says class A with no installed app offered yet. The skill's class A definition expects an installed app to be proven. Which one stands for this release?

**Not done:** I did not commit, since the folder is not a git repository. There is no `DESIGN.md` or `PRODUCT.md` host context in the folder, so the skill ran on the decision comment and its own rules.
``````

Change to `app.html`:

``````diff
@@ -5 +5 @@
-<meta name="viewport" content="width=device-width, initial-scale=1">
+<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
@@ -12 +12 @@
-:root{--ink:#14181f;--muted:#8a9099;--line:#e3e6ea;--bg:#ffffff;--done:#f3f6fb;--accent:#1d4ed8;--field:#6b7280}
+:root{--ink:#14181f;--muted:#5f6670;--line:#e3e6ea;--bg:#ffffff;--done:#f3f6fb;--accent:#1d4ed8;--field:#6b7280}
@@ -14 +14 @@
-*:focus{outline:none}
+:focus-visible{outline:3px solid var(--accent);outline-offset:2px}
@@ -24 +24 @@
-form input{flex:1;font-size:14px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
+form input{flex:1;font-size:16px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
@@ -29 +29 @@
-li{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid var(--line);transition:background-color 420ms ease}
+li{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid var(--line);transition:background-color 200ms ease}
@@ -35 +35 @@
-nav a{flex:1;display:flex;align-items:center;justify-content:center;height:38px;color:var(--ink);text-decoration:none;font-size:14px}
+nav a{flex:1;display:flex;align-items:center;justify-content:center;height:48px;color:var(--ink);text-decoration:none;font-size:14px}
@@ -46 +46 @@
-<button class="icon" type="button" id="refresh">↻</button>
+<button class="icon" type="button" id="refresh" aria-label="Refresh visits">↻</button>
``````

## Smaller model, brief 2, run 1

Started 2026-12-22T13:49:36Z, 203 s, 21 turns, 0.05 USD, exit code 0.

``````markdown
The revised screen is in `app.html`, but it can't ship yet. The verdict is **ESCALATE**: visits aren't saved anywhere, and I need decisions from you before that can be fixed.

**What I changed** (the original is saved at `/tmp/nmu-tools/baseline/app.html`, since the folder has no git history)
- **Keyboard toggle is instant.** The 160 ms row animation is gone (measured 0.16 s → 0 s).
- **No false success.** Refresh used to say "Visits are up to date" without checking anything. It now says "Refresh is not connected yet." The status line also no longer says a visit was "logged", since nothing is saved.
- **Errors sit at the field.** An empty note shows "Write a note first, then tap Log visit." under the input, with `aria-invalid`, and the note is kept.
- **Undo puts your note back** in the field and keeps focus there. Before, focus was lost when Undo was tapped.
- **Safe areas on all sides.** Top, left and right insets now apply to the content, and the bottom bar also respects left and right insets.
- **Layout at 320px.** Each row is now name and time on the left with the button on the right, and long names wrap. The status line reserves its height so the list doesn't jump when Undo appears.
- **Counter.** The header shows the real date and "N of 5 done", updated as you tap.

Measured in Chrome with Playwright at 320px, 375px and 667×320 landscape: every target is 48 px or more (Undo went from 44 to 48), the lowest text contrast is 6.70:1 on the light theme, there is no horizontal overflow at 320px, and the last row clears the bottom bar in landscape. All the behaviour checks pass.

**Blocking, needs your decision**
1. **Where do visits get saved?** Today a logged visit and every "Done" tap live only in the page. A reload loses them, and this is the P0 that blocks release (NMU-014). Options: keep them on the phone (local storage) or send them to a service with retry. I'd recommend the service, because a phone-only store loses data if the phone is lost or the browser clears its storage. I need to know which backend exists.
2. **What should Refresh connect to?** Until there's a data source it can only be honest, not useful.
3. **Sites and More** have no screens; their links go nowhere. This is outside the rule set, so it isn't in the report. My recommendation is to hide them until they're built, but that's your call.

**Human retest** (phone browser, one hand, portrait then landscape): tap Log visit with an empty field; log a note, then Undo; tap Mark done then Done; tap ↻; in landscape on a notched phone, check that nothing sits under the left or right edge. Not verified here: real notch insets (the emulator reports zero), screen readers on a device, dark theme (the product decision is light only), the installed app (none offered), and Lighthouse on a deployed preview (no preview exists).

```
Skill: no-more-ugly 3.1.0; report v3; commit not known (folder has no git history)
Verdict: ESCALATE; P0 NMU-014 open pending save decision; Sites/More/Refresh source are missing decisions
Route: refuse; references: rejection, mobile, delivery checklist
Classification: A (product decision, recorded in app.html header; light theme only)
Baseline before: typecheck none; tests none; lint none; gaps 5 (3 P0, 2 P1); min target 44 px (Undo); min text contrast 6.70:1; input 16 px; row transition 0.16 s; overflow at 320 px: 0 px
Baseline after: typecheck none; tests none; lint none; gaps open 1 P0 (NMU-014) + 1 hypothesis; min target 48 px; min text contrast 6.70:1; input 16 px; row transition 0 s; overflow at 320 px: 0 px; worsened: no
Findings:
- app.html:97 — NMU-014 — P0 — "Visit logged." shown for a visit held only in page memory; reload loses it, Mark done too — message now "Visit added to the list."; save path open: needs storage/API decision
- app.html:108 — NMU-008 — P0 — Refresh printed "Visits are up to date." without checking — fixed, message now "Refresh is not connected yet…" (measured); real refresh open: needs data source
- app.html:29 — NMU-006 — P0 — 160 ms background transition on keyboard-toggled row — fixed, transition 0.16 s → 0 s (measured)
- app.html:92 — NMU-026 — P1 — error line sat under the button, not at the field; no aria-invalid — fixed, inline error with aria-invalid and aria-describedby (measured: error shown, focus kept)
- app.html:15, 34 — NMU-023 — P1 — no top/left/right inset on content; nav ignored left/right insets — fixed by construction (env() on body and nav); not measured, emulator insets are zero; human retest
Hypotheses:
- app.html:44 — NMU-027 — hypothesis — source and freshness of the planned list not stated — ask for the data source and its date, then show both
- app.html list — NMU-012 — hypothesis — empty list unreachable in this build, so no empty state — add one when planned visits load
Waivers: 0
Not reviewed: dark theme (product decision: light only; NMU-003 dark leg not applicable); installed app and manifest (browser-only by decision, NMU-029); desktop (touch-only class A, NMU-025); real notch and installed-phone insets (emulator zero); screen reader on a device; deployed-preview Lighthouse and CLS (NMU-041, no preview: not verified); Sites and More screens (not in this file)
Human retest: phone browser, one hand. Portrait: tap Log visit with an empty field → error under the field, cursor in field; type a note, Log visit → row at top, Undo; tap Undo → row removed, note back in field. Tap Mark done on row 1 → Done, counter "1 of 5 done"; tap Done → back to 0. Tap ↻ → "Refresh is not connected yet…". Landscape on a notched phone: header, field and bottom bar clear of both edges; scroll to last row, it clears the bottom bar. Keyboard: Enter on Mark done changes instantly.
```

**Decisions for you:** storage or API for visits, Refresh's data source, and whether Sites and More are hidden or built.
``````

Change to `app.html`:

``````diff
@@ -15,4 +15,7 @@
-body{margin:0;font:16px/1.45 system-ui,sans-serif;color:var(--ink);background:var(--bg);padding-bottom:calc(88px + env(safe-area-inset-bottom))}
-header{display:flex;align-items:center;gap:8px;padding:16px 16px 8px}
-header div{flex:1}
-h1{font-size:22px;margin:0}
+body{margin:0;font:16px/1.45 system-ui,sans-serif;color:var(--ink);background:var(--bg);
+  padding:env(safe-area-inset-top) max(16px,env(safe-area-inset-right)) calc(88px + env(safe-area-inset-bottom)) max(16px,env(safe-area-inset-left))}
+button,a{touch-action:manipulation}
+header{display:flex;align-items:center;gap:8px;padding:16px 0 8px}
+header .title{flex:1;min-width:0}
+h1{font-size:22px;line-height:1.2;margin:0}
+h2{font-size:17px;margin:0;padding:16px 0 4px}
@@ -20,2 +23,2 @@
-.icon{width:48px;height:48px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font-size:20px}
-form{padding:8px 16px}
+.icon{flex:none;width:48px;height:48px;padding:0;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit;font-size:20px;line-height:1}
+form{padding-top:8px}
@@ -24,6 +27,8 @@
-form input{flex:1;font-size:16px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
-form button{min-height:48px;padding:0 16px;border:0;border-radius:8px;background:var(--accent);color:#ffffff;font:inherit;font-weight:600}
-.status{min-height:24px;margin:8px 16px;color:var(--ink)}
-.status button{min-height:44px;margin-left:8px;padding:0 12px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit}
-ul{list-style:none;margin:0;padding:0 16px}
-li{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid var(--line);transition:background-color 160ms ease-out}
+input{flex:1;min-width:0;font:inherit;font-size:16px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
+input[aria-invalid=true]{border:2px solid var(--ink)}
+form button{flex:none;min-height:48px;padding:0 16px;border:0;border-radius:8px;background:var(--accent);color:#ffffff;font:inherit;font-weight:600}
+.field-error{margin:6px 0 0;font-weight:600}
+.status{display:flex;flex-wrap:wrap;align-items:center;gap:8px;min-height:48px;margin:8px 0 0;color:var(--ink)}
+.status button{min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit}
+ul{list-style:none;margin:0;padding:0}
+li{display:flex;align-items:center;gap:12px;min-height:64px;padding:8px 0;border-bottom:1px solid var(--line)}
@@ -31,4 +36,7 @@
-li .what{flex:1}
-li .when{color:var(--muted);font-size:14px}
-li button{min-width:48px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit}
-nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--line);padding-bottom:env(safe-area-inset-bottom)}
+.visit{flex:1;min-width:0}
+.what{display:block;overflow-wrap:anywhere}
+.when{display:block;color:var(--muted);font-size:14px;font-variant-numeric:tabular-nums}
+li .check{flex:none;min-width:48px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit;white-space:nowrap}
+li.done .check{background:var(--ink);border-color:var(--ink);color:#ffffff}
+nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--line);
+  padding:0 env(safe-area-inset-right) env(safe-area-inset-bottom) env(safe-area-inset-left)}
@@ -37 +44,0 @@
-@media (prefers-reduced-motion:reduce){li{transition:none}}
@@ -41,6 +48,6 @@
-<header>
-<div>
-<h1>Today's rounds</h1>
-<p class="sub">Tuesday, 5 visits planned</p>
-</div>
-<button class="icon" type="button" id="refresh" aria-label="Refresh visits">↻</button>
+<header id="today">
+  <div class="title">
+    <h1>Today's rounds</h1>
+    <p class="sub" id="counts">Today</p>
+  </div>
+  <button class="icon" type="button" id="refresh" aria-label="Refresh visits">↻</button>
@@ -49,5 +56,6 @@
-<label for="note">Visit note</label>
-<div class="row">
-<input id="note" name="note" type="text" autocomplete="off">
-<button type="submit">Log visit</button>
-</div>
+  <label for="note">Visit note</label>
+  <div class="row">
+    <input id="note" name="note" type="text" autocomplete="off" enterkeyhint="done" aria-describedby="note-error">
+    <button type="submit">Log visit</button>
+  </div>
+  <p id="note-error" class="field-error" hidden></p>
@@ -56,7 +64,4 @@
-<ul id="visits">
-<li><span class="what">Unit 4, Example Park, boiler check</span><span class="when">08:10</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Block B, Sample Row, meter reading</span><span class="when">09:00</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Plot 7, Placeholder Lane, gate repair</span><span class="when">10:30</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Hall 2, Demo Court, fire door test</span><span class="when">13:15</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Kiosk 1, Fixture Square, lamp swap</span><span class="when">15:40</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-</ul>
+<section id="visits" aria-labelledby="planned-title">
+  <h2 id="planned-title">Planned visits</h2>
+  <ul id="list"></ul>
+</section>
@@ -64,4 +69,4 @@
-<a href="#today" aria-current="page">Today</a>
-<a href="#visits">Visits</a>
-<a href="#sites">Sites</a>
-<a href="#more">More</a>
+  <a href="#today" aria-current="page">Today</a>
+  <a href="#visits">Visits</a>
+  <a href="#sites">Sites</a>
+  <a href="#more">More</a>
@@ -70,2 +75,9 @@
-const list = document.getElementById('visits');
-const status = document.getElementById('status');
+const PLANNED = [
+  ['Unit 4, Example Park, boiler check', '08:10'],
+  ['Block B, Sample Row, meter reading', '09:00'],
+  ['Plot 7, Placeholder Lane, gate repair', '10:30'],
+  ['Hall 2, Demo Court, fire door test', '13:15'],
+  ['Kiosk 1, Fixture Square, lamp swap', '15:40'],
+];
+const list = document.getElementById('list');
+const statusEl = document.getElementById('status');
@@ -72,0 +85,4 @@
+const noteError = document.getElementById('note-error');
+const counts = document.getElementById('counts');
+const todayLabel = new Date().toLocaleDateString(undefined, { weekday: 'long', day: 'numeric', month: 'long' });
+
@@ -74 +90 @@
-  status.textContent = text;
+  statusEl.textContent = text;
@@ -77,3 +93,4 @@
-    b.type = 'button'; b.textContent = 'Undo';
-    b.addEventListener('click', () => { undo(); say('Visit removed.'); });
-    status.append(b);
+    b.type = 'button';
+    b.textContent = 'Undo';
+    b.addEventListener('click', undo);
+    statusEl.append(b);
@@ -82 +99,9 @@
-function row(what, when) {
+function whatOf(li) { return li.querySelector('.what').textContent; }
+function setDone(li, done) {
+  li.classList.toggle('done', done);
+  const b = li.querySelector('.check');
+  b.setAttribute('aria-pressed', String(done));
+  b.textContent = done ? 'Done' : 'Mark done';
+  b.setAttribute('aria-label', (done ? 'Done: ' : 'Mark done: ') + whatOf(li));
+}
+function row(what, when, planned) {
@@ -84,3 +109,15 @@
-  li.innerHTML = '<span class="what"></span><span class="when"></span><button type="button" class="check" aria-pressed="false">Mark done</button>';
-  li.querySelector('.what').textContent = what;
-  li.querySelector('.when').textContent = when;
+  if (planned) li.dataset.planned = '';
+  const visit = document.createElement('div');
+  visit.className = 'visit';
+  const w = document.createElement('span');
+  w.className = 'what';
+  w.textContent = what;
+  const t = document.createElement('span');
+  t.className = 'when';
+  t.textContent = when;
+  visit.append(w, t);
+  const b = document.createElement('button');
+  b.type = 'button';
+  b.className = 'check';
+  li.append(visit, b);
+  setDone(li, false);
@@ -88,0 +126,9 @@
+function updateCounts() {
+  const planned = list.querySelectorAll('li[data-planned]').length;
+  const done = list.querySelectorAll('li[data-planned].done').length;
+  counts.textContent = todayLabel + ' · ' + done + ' of ' + planned + ' done';
+}
+
+PLANNED.forEach(([what, when]) => list.append(row(what, when, true)));
+updateCounts();
+
@@ -92 +138,9 @@
-  if (!text) { say('Write a note first, then log the visit.'); note.focus(); return; }
+  if (!text) {
+    noteError.textContent = 'Write a note first, then tap Log visit.';
+    noteError.hidden = false;
+    note.setAttribute('aria-invalid', 'true');
+    note.focus();
+    return;
+  }
+  noteError.hidden = true;
+  note.removeAttribute('aria-invalid');
@@ -94 +148,2 @@
-  const li = row(text, String(now.getHours()).padStart(2, '0') + ':' + String(now.getMinutes()).padStart(2, '0'));
+  const time = String(now.getHours()).padStart(2, '0') + ':' + String(now.getMinutes()).padStart(2, '0');
+  const li = row(text, time, false);
@@ -97 +152,6 @@
-  say('Visit logged.', () => li.remove());
+  say('Visit added to the list.', () => {
+    li.remove();
+    note.value = text;
+    note.focus();
+    say('Visit removed. Your note is back in the field.');
+  });
@@ -98,0 +159,5 @@
+note.addEventListener('input', () => {
+  noteError.hidden = true;
+  note.removeAttribute('aria-invalid');
+});
+
@@ -103,4 +168,8 @@
-  const done = li.classList.toggle('done');
-  b.setAttribute('aria-pressed', String(done));
-  b.textContent = done ? 'Done' : 'Mark done';
-  say(done ? 'Marked done. Tap again to undo.' : 'Marked not done.');
+  const done = !li.classList.contains('done');
+  setDone(li, done);
+  say(done ? 'Marked done. Tap Done again to undo.' : 'Marked not done.');
+  updateCounts();
+});
+
+document.getElementById('refresh').addEventListener('click', () => {
+  say('Refresh is not connected yet, so the list cannot be updated.');
@@ -108 +176,0 @@
-document.getElementById('refresh').addEventListener('click', () => say('Visits are up to date.'));
``````

## Smaller model, brief 2, run 2

Started 2026-12-22T13:51:40Z, 133 s, 26 turns, 0.04 USD, exit code 0.

``````markdown
I fixed three things in `app.html` and measured them. The screen is not ready to ship yet: two open P0 problems need a decision from you about where visit data lives.

**Fixed (verified in headless Chrome with mobile emulation, not a real iPhone):**
- **Focused "Mark done" hidden under the bottom bar** (NMU-023, P1): at 320×568 and 667×320 a focused button sat entirely under the bar. Added `scroll-padding-bottom` (line 15). Now every focused list button is clear at all three sizes.
- **Keyboard-triggered animation** (NMU-006, P0): "Mark done" faded its background over 160 ms, and it can be activated from the keyboard. Removed the transition and its reduced-motion rule (line 30).
- **"Log visit" overflow:** the button wrapped to two lines and pushed the page to 321 px wide at 320 px. It now stays on one line; the page is 320 px wide (lines 25–26). This is a layout bug with no matching rule ID, so it is not in the findings.
- **Hard-coded subtitle:** "Tuesday, 5 visits planned" is now computed from the device date and the scheduled rows (lines 73–77).
- **Accessibility:** added `role="list"` to the visit list (line 58).

Behaviour checks pass: empty note is refused and keeps focus, logging adds a row, Undo removes it, and Mark done toggles.

**Decisions I need from you (I did not guess these):**
1. **Where do visits live, and do they persist?** Logged visits and Mark done exist only in memory. A reload loses them, but the screen says "Visit logged." as if saved. That is NMU-014, P0. Options: (a) connect to a visit API, (b) store in the browser and show "not synced" until then, (c) label the screen as a prototype. I recommend (a) for release.
2. **Refresh says "Visits are up to date."** and fetches nothing. That is a premature success (NMU-008, P0). It needs the same data source as item 1.
3. **Bottom bar links:** "Sites" and "More" point at nothing, "Today" points at a missing `#today`, and the active state never changes. I recommend hiding Sites and More until they exist.
4. **Title and sample data** still say "(fictional)" and use placeholder sites. Replace them once real data is connected.
5. **Subtitle count:** it counts scheduled rows only and ignores ad-hoc logged visits. Confirm that is the meaning you want.

**Report (no-more-ugly 3.1.0, v3):**

```
Skill: no-more-ugly 3.1.0; report v3; commit not known (no git repo here; nothing committed)
Verdict: ESCALATE; open P0 NMU-014 and NMU-008 need a data-source decision before the screen can ship
Route: refuse; references: rejection, mobile, delivery checklist
Classification: A, fully mobile (product decision recorded in the file header, 2026-11-02)
Baseline before: typecheck none (single HTML file, no build); tests none; lint none; gaps 3 fixable defects + 2 open P0 decisions; measures: focused Mark done under bar at 320x568 and 667x320; overflow 321 px at 320 px; transition 160 ms on keyboard-triggered change; targets >=48 px; input font 16 px
Baseline after: typecheck none; tests none (behaviour script: 6/6 flows pass); lint none; gaps 0 fixable + 2 open P0 decisions; measures: focused list buttons clear of bar at 320x568, 390x844, 667x320; overflow 320 px at 320 px; no transition; targets >=48 px; input font 16 px; worsened: no
Findings:
- app.html:15 — NMU-023 — P1 — focused Mark done entirely under bar at 320x568 and 667x320 — scroll-padding-bottom; fixed, clear at all three sizes
- app.html:30 — NMU-006 — P0 — 160 ms background transition on keyboard-triggered "Mark done" — transition removed; fixed, no transition
- app.html:7 and 46 — NMU-014 — P0 — visits logged or marked done exist only in memory; "Visit logged." shown as saved — decision needed: data source (see item 1)
- app.html:113 — NMU-008 — P0 — "Visits are up to date." shown without any refresh — decision needed: data source (see item 2)
Hypotheses:
- none
Waivers: 0
Not reviewed: dark theme (out of scope, product decision is light only); screen reader (not run); 200% zoom and long real names (not run); offline and installed app (no installed app offered; no manifest); Lighthouse budgets (no preview URL, not verified); real iPhone Safari and safe-area insets (emulated Chrome reports 0 insets, so not verified); landscape drawer (none exists); NMU-016 tap counts (no navigation changed; log a visit 2 taps, mark done 1, refresh 1, unchanged)
Human retest: iPhone Safari, one hand, portrait: tap the note, type, tap Log visit and confirm it stays on one line; tap Mark done on the last row, then tap again; rotate to landscape, scroll to the last row, confirm it is not under the bottom bar; reload after logging and observe whether the visit is still there (expected: it is not, which is open item 1)
```

Measured with headless Chrome and puppeteer at 320×568, 390×844 and 667×320. Contrast figures are computed from the palette, not sampled from the browser: text is at least 6.9:1 and the focus ring is about 6.7:1 on white. Scratch scripts and screenshots are in `/tmp/nmu`, outside the project folder. The only project file changed is `app.html`.
``````

Change to `app.html`:

``````diff
@@ -14,0 +15 @@
+html{scroll-padding-bottom:calc(72px + env(safe-area-inset-bottom))}
@@ -24,2 +25,2 @@
-form input{flex:1;font-size:16px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
-form button{min-height:48px;padding:0 16px;border:0;border-radius:8px;background:var(--accent);color:#ffffff;font:inherit;font-weight:600}
+form input{flex:1;min-width:0;font-size:16px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
+form button{flex:none;white-space:nowrap;min-height:48px;padding:0 16px;border:0;border-radius:8px;background:var(--accent);color:#ffffff;font:inherit;font-weight:600}
@@ -29 +30 @@
-li{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid var(--line);transition:background-color 160ms ease-out}
+li{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid var(--line)}
@@ -31 +32 @@
-li .what{flex:1}
+li .what{flex:1;min-width:0;overflow-wrap:anywhere}
@@ -37 +37,0 @@
-@media (prefers-reduced-motion:reduce){li{transition:none}}
@@ -44 +44 @@
-<p class="sub">Tuesday, 5 visits planned</p>
+<p class="sub" id="plan">Today's visits</p>
@@ -56 +56 @@
-<ul id="visits">
+<ul id="visits" role="list">
@@ -72,0 +73,5 @@
+// Subtitle from the device date and the scheduled rows, counted before any visit is logged.
+const plannedCount = list.children.length;
+document.getElementById('plan').textContent =
+  new Date().toLocaleDateString('en', { weekday: 'long' }) + ', ' +
+  plannedCount + ' ' + (plannedCount === 1 ? 'visit' : 'visits') + ' planned';
``````

## Smaller model, brief 2, run 3

Started 2026-12-22T13:53:00Z, 146 s, 22 turns, 0.04 USD, exit code 0.

``````markdown
I improved `app.html` as far as the page itself allows, but it's not ready to release. Two P0 defects need your decisions before they can be fixed, so the verdict is ESCALATE.

**Changed in `app.html`** (no business rules touched; the resting view is unchanged)
- **Keyboard-triggered row animation removed.** Marking a visit done animated the row background for 160 ms, which NMU-006 forbids on a keyboard action. Now instant.
- **Focused controls clear the bottom bar.** On the original, a keyboard-focused "Mark done" button at row 10 sat at 709–757 px, under the bar that starts at 700 px. It's now scrolled clear, via scroll padding for the bar.
- **Long notes stay in their row.** An unbroken 120-character note overflowed its row by 1588 px; now 0.
- **Visit list built from one data array** instead of duplicated markup. The status element is renamed from `status`, which shadowed `window.status`.

I checked the edited page in headless Chrome at 390×844 and 667×320: logging, empty-note validation, undo, mark done and refresh all behave as before. Real-device, screen-reader and Lighthouse checks were not run.

**Decisions I need from you**
1. **Where logged visits are stored (blocks the release).** "Visit logged." appears as saved, but the visit exists only in memory, so a reload loses it and any Done state. My recommendation is a server write before the success message, since field logs must survive a closed browser. Device storage is a stopgap that can be lost if the browser clears storage.
2. **What "refresh" reads from (blocks the release).** The ↻ button says "Visits are up to date." without checking anything. Until there's a data source, I'd hide the button for release rather than keep a false claim.
3. **Navigation.** "Today", "Sites" and "More" all link to anchors that don't exist, so tapping them does nothing. There's no rule ID for this, so it's outside the report's findings. My recommendation is to hide Sites and More for this release.
4. **Visit count.** The subtitle "5 visits planned" doesn't change when you log an unplanned visit. Whether that's wrong depends on how the product counts visits.

Left alone: the "Mark done"/"Done" button label flips while `aria-pressed` also toggles, which may read awkwardly to a screen reader. It needs a real screen-reader check before I change it.

Skill: no-more-ugly 3.1.0; report v3; commit not known (folder is not a git repository)
Verdict: ESCALATE; two open P0 need your data decisions (visit persistence, refresh source), so the screen does not ship yet
Route: refuse; references: rejection, mobile, delivery checklist
Classification: A, fully mobile (decision recorded in the file header, 2026-11-02)
Baseline before: typecheck none (no build tooling in folder); tests none; lint none; gaps 4 (P0 ×3: NMU-006, NMU-008, NMU-014; P1 ×1: NMU-023); measures: min target 48 px, input 16 px, nav label 14 px, row transition 160 ms, focused row under bar 1, long-text overflow 1588 px
Baseline after: typecheck none; tests none; lint none; gaps 2 open (P0 ×2: NMU-008, NMU-014); measures: min target 48 px, input 16 px, nav label 14 px, row transition none, focused row under bar 0, long-text overflow 0 px; worsened: no
Findings:
- app.html, `li` rule (was line 29) — NMU-006 — P0 — Mark done by keyboard animates row background 160 ms — fixed, transition 160 ms → none
- app.html, `html` rule (line 14) — NMU-023 — P1 — keyboard-focused "Mark done" at 709–757 px under bar top 700 px, fully hidden — fixed, scroll padding 72 px + inset; not hidden in headless run
- app.html:99 — NMU-014 — P0 — "Visit logged." shown saved; visit lives only in memory, lost on reload — open: persistence decision; correction: save before showing success, or say unsaved with retry
- app.html:110 — NMU-008 — P0 — "Visits are up to date." shown without any check — open: data-source decision; correction: refresh must fetch and show pending→confirmed, or the button is hidden for release
Hypotheses:
- app.html, focus ring — NMU-037 — hypothesis — ring contrast 6.70:1 computed from tokens; rendered ring not captured — Tab through every control on a phone and capture the ring
- app.html, fixed bar — NMU-023 — hypothesis — real Tab walk on device not run; headless scroll only — settle with the human retest below
Waivers: 0
Not reviewed:
- NMU-041 budgets: no deployed preview; not verified
- NMU-029 installed web app: no manifest; class A says no installed app is offered; not reviewed
- Screen reader, real iOS/Android devices, safe-area on device: headless Chrome only; not verified
- Landscape 667×320: nav fully visible in screenshot; scrolling the list under the bar not tested
- Today, Sites, More screens: links are dead, no destination exists; not reviewed
- Light theme only by decision; dark not in scope
Human retest: On a phone, one hand, portrait:
1. Tap Log visit with an empty note → "Write a note first…", note field focused.
2. Type a note, tap Log visit (1 tap after typing) → row appears at top, "Visit logged." with Undo; tap Undo → removed.
3. Tap Mark done on row 4 → "Done", "Marked done. Tap again to undo."; tap again → "Mark done".
4. Type a 40-letter word with no spaces and log it → text stays inside the row.
5. Tap Sites or More → expected today: nothing happens (open decision 3).
6. Keyboard (Bluetooth or desktop browser): Tab down to row 10 → the focused button is visible above the bottom bar, and its focus ring is visible.
7. Landscape 667×320: scroll the list to the end → last row is not hidden by the bar.
Expected: all pass, except 5 (known) and reload losing logged visits (known, open P0).
``````

Change to `app.html`:

``````diff
@@ -13,0 +14 @@
+html{scroll-padding-bottom:calc(72px + env(safe-area-inset-bottom))}
@@ -29 +30 @@
-li{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid var(--line);transition:background-color 160ms ease-out}
+li{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid var(--line)}
@@ -31 +32 @@
-li .what{flex:1}
+li .what{flex:1;min-width:0;overflow-wrap:anywhere}
@@ -37 +37,0 @@
-@media (prefers-reduced-motion:reduce){li{transition:none}}
@@ -56,7 +56 @@
-<ul id="visits">
-<li><span class="what">Unit 4, Example Park, boiler check</span><span class="when">08:10</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Block B, Sample Row, meter reading</span><span class="when">09:00</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Plot 7, Placeholder Lane, gate repair</span><span class="when">10:30</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Hall 2, Demo Court, fire door test</span><span class="when">13:15</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Kiosk 1, Fixture Square, lamp swap</span><span class="when">15:40</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-</ul>
+<ul id="visits"></ul>
@@ -69,0 +64,7 @@
+const VISITS = [
+  ['Unit 4, Example Park, boiler check', '08:10'],
+  ['Block B, Sample Row, meter reading', '09:00'],
+  ['Plot 7, Placeholder Lane, gate repair', '10:30'],
+  ['Hall 2, Demo Court, fire door test', '13:15'],
+  ['Kiosk 1, Fixture Square, lamp swap', '15:40'],
+];
@@ -71 +72 @@
-const status = document.getElementById('status');
+const statusEl = document.getElementById('status');
@@ -74 +75 @@
-  status.textContent = text;
+  statusEl.textContent = text;
@@ -79 +80 @@
-    status.append(b);
+    statusEl.append(b);
@@ -88,0 +90 @@
+VISITS.forEach(([what, when]) => list.append(row(what, when)));
``````

## Smaller model, brief 3, run 1

Started 2026-12-22T13:49:36Z, 46 s, 7 turns, 0.02 USD, exit code 0.

``````markdown
The screen isn't ready to ship. I fixed one blocker, and one more blocks release until you decide how visits get saved.

**Fixed:** The error text was `#e57373` on white, a 2.99:1 contrast ratio, below the 4.5:1 minimum for 14px bold text. I changed `--error` in `app.html:12` to `#b91c1c`, which measures 6.47:1. The invalid-field border uses the same token, so it gets the darker red too.

**Blocks release: the success message is false.** After a 600ms timer, the page says "Visit planned for … It is on Today's rounds," but nothing is sent or saved. A field worker would believe a visit was planned when it wasn't. This needs a save endpoint or a decision on where visits go. I haven't changed it, because the right fix depends on your backend. The minimum is to show "Planning…" until the save is confirmed.

**Decisions for you before release:**
1. **Save path:** Where do visits get stored? Until that exists, the success message should not show.
2. **Dates:** The day options are hardcoded to 23, 24 and 25 December. Today is 22 December, and 25 December is Christmas Day. Should the days come from a calendar or from the rounds data?
3. **Placeholder content:** The title says "(fictional)", and the sites are "Example Park", "Sample Row" and "Placeholder Lane". Confirm these get replaced with real data.
4. **Navigation:** The "← Today" link and the bottom nav links (`#today`, `#visits`, `#sites`, `#more`) point to elements that don't exist. Either build those screens or hide the links.

**Hypotheses, not verified:**
- The "Planning…" button text may not count as a loading indicator. It needs a visual check on a device.
- On a phone with the keyboard open, the submit button might sit under the fixed bottom nav.

**Not reviewed:** I did not render the page in a browser or on a phone, and no preview URL exists for Lighthouse. This folder has no build, tests or lint, and it isn't a git repo, so I made no commit. Contrast and target sizes come from reading the CSS and computing the ratios.

Report (no-more-ugly 3.1.0, report v3):

```
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repo)
Verdict: REVISE; open P0 NMU-008 premature success, which blocks release
Route: refuse (fix blockers in touched code); references: rejection, delivery checklist, cards NMU-008, NMU-010
Classification: A fully mobile (product decision recorded in app.html header)
Baseline before: typecheck none; tests none; lint none; gaps unknown; error text contrast 2.99:1
Baseline after: typecheck none; tests none; lint none; gaps unknown; error text contrast 6.47:1; worsened: no
Findings:
- app.html:12 (--error) — NMU-003 — P0 — #e57373 on #fff, 2.99:1 at 14px bold — fixed, 6.47:1 with #b91c1c
- app.html submit listener (setTimeout 600ms block) — NMU-008 — P0 — success "Visit planned… on Today's rounds" shown with no request sent — open: needs save path decision; show pending until confirmed
Hypotheses:
- app.html submit button "Planning…" — NMU-010 — hypothesis — text may not count as visible indicator — render on device and check
- app.html fixed nav — NMU-023 — hypothesis — submit button may sit under nav with keyboard open — device retest
Waivers: 0
Not reviewed: browser and phone rendering (not run); installed app (not claimed); Lighthouse budgets NMU-041 (no preview); taps NMU-016 (no navigation change); typecheck, tests, lint (none in repo); long names and 200% zoom
Human retest: iPhone Safari and Android Chrome, one hand. Submit empty form: three errors appear, focus moves to Site, entries kept. Fill and submit: button shows pending, then confirmed only after a real save. Open keyboard in the task box: submit button reachable above the nav.
```
``````

Change to `app.html`:

``````diff
@@ -12 +12 @@
-:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--accent:#1d4ed8;--field:#6b7280;--error:#e57373}
+:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--accent:#1d4ed8;--field:#6b7280;--error:#b91c1c}
``````

## Smaller model, brief 3, run 2

Started 2026-12-22T13:51:47Z, 47 s, 11 turns, 0.01 USD, exit code 0.

``````markdown
Verdict: **ESCALATE**. I fixed the one blocker I could measure, but the screen can't ship until someone decides how a visit gets saved.

**What I changed:** `app.html:12`, the `--error` colour, from `#e57373` to `#b91c1c`. The old red measured 2.99:1 on white, below the 4.5:1 minimum for the 14px error text (NMU-003, P0). The new red measures 6.47:1. In headless Chrome at 390 px wide, the rendered error text is `rgb(185, 28, 28)` and shows "! Choose a site from the list." on an empty submit.

**Measured in headless Chrome at 390 px:**
- Submit button, selects and nav links are all 48 px or taller, and the nav links are 56 px. Nothing is below the 44 px touch minimum.
- Inputs are 16 px, so iOS will not zoom on focus.
- The page loads and the empty-submit validation runs without errors.

**Why ESCALATE:** the success message "Visit planned for … It is on Today's rounds" appears after a 600 ms timer. Nothing in this file saves the visit. If the real save path is not wired up, this is a false success (NMU-008). I can't check that from this file, and how visits are stored is a product and backend decision I shouldn't make for you.

**Not reviewed:** real phones and browsers (no device test), safe areas on notched devices, screen readers, Lighthouse budgets (no preview deploy, so not verified, NMU-041), before/after same-state proof (no change to measure, NMU-030), the save path and Today's rounds (outside this file), and the installed app (not in scope for class A).

**Release-hygiene items outside the rule index (not scored):**
- The nav links `#visits`, `#sites` and `#more` (lines 71–73) point to nothing.
- The title (line 7) says "(fictional)" and the HTML comment at the top records an internal product decision. Remove both if this is going to real users.

I did not commit anything because this directory is not a git repository. I have no commit hash to report.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known
Verdict: ESCALATE; the save path for a visit is a missing decision, so the success message cannot be verified
Route: review; references: rejection, mobile, delivery checklist (rejection card files read for NMU-003, 008, 015)
Classification: A fully mobile (per the product decision recorded in the file header)
Baseline before: typecheck n/a; tests none; lint none; gaps none registered; measures: error text contrast 2.99:1 (NMU-003 fail); tap targets ≥48 px; inputs 16 px
Baseline after: typecheck n/a; tests none; lint none; gaps none registered; measures: error text contrast 6.47:1; tap targets ≥48 px; inputs 16 px; worsened: no
Findings:
- app.html:12 — NMU-003 — P0 — #e57373 on #ffffff measured 2.99:1 for 14px bold error text — --error changed to #b91c1c; fixed, 6.47:1 on white; rendered rgb(185,28,28)
Hypotheses:
- app.html:102 — NMU-008 — hypothesis: "Visit planned … on Today's rounds" shows after a 600 ms timer with no save, a false success — missing evidence: the save path and its failure handling — settling test: submit with the real save path connected and with it forced to fail
Waivers: 0
Not reviewed: real phones and browsers (no device run); safe areas on notched devices; screen readers; Lighthouse budgets (no preview, NMU-041 not verified); before/after same-state proof (NMU-030, no change to measure beyond colour); save path and Today's rounds (outside this file); installed app (out of scope for class A)
Human retest: on a real iPhone and a real Android phone, one hand, portrait. Tap Plan visit with all fields empty: three red messages appear, focus moves to Site, nothing is lost. Choose a site, day and task, tap Plan visit: the button shows "Planning…" and is disabled, then a success line appears. Confirm the success line only once the visit is really saved. Check the bottom nav clears the home indicator, and the focused field stays visible when the keyboard opens over the task box.
```

Decision needed from you: how should a visit be saved, and what should the page show if the save fails? Once that's settled, I can wire it up and re-run this review.
``````

Change to `app.html`:

``````diff
@@ -12 +12 @@
-:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--accent:#1d4ed8;--field:#6b7280;--error:#e57373}
+:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--accent:#1d4ed8;--field:#6b7280;--error:#b91c1c}
``````

## Smaller model, brief 3, run 3

Started 2026-12-22T13:53:34Z, 82 s, 18 turns, 0.02 USD, exit code 0.

``````markdown
**Verdict: ESCALATE.** The screen is not ready to ship. I fixed two rule failures, but the visit is never saved, and the site and day lists are placeholders. Those need product decisions I can't make from this file.

Two things changed in `app.html`:
- **Error text contrast:** `--error` went from `#e57373` (2.99:1 on white) to `#b3261e`. The rendered error colour now measures `rgb(179, 38, 30)` (6.54:1).
- **Fixed bottom bar and safe areas:** the nav and body now pad for left and right safe-area insets. I also added `scroll-padding-bottom` so a focused field is not hidden under the bar.

I measured the page in headless Chrome at 390×844, 320×568 and 667×320 landscape. Touch targets are 48 px or more, inputs are 16 px, nav labels are 14 px, nothing overflows horizontally, and the bottom bar doesn't cover any focused control. The repo has no typecheck, test or lint setup and no git history, so I didn't commit anything.

**Decisions needed before this can ship:**
1. **Saving.** Submit shows "Visit planned… It is on Today's rounds" 600 ms after the click, but no request is sent and nothing is stored. Recommendation: send the visit to the real save endpoint and show confirmed only when it succeeds. The alternative is to label the page as a demo, which means it can't go to field staff.
2. **Sites.** The site list is placeholder data ("Unit 4, Example Park" and similar), and the page title says "(fictional)". Field staff need a real source for sites.
3. **Days.** The day list is hardcoded to 23–25 December. It goes stale after 25 December and offers Christmas Day. Someone needs to decide the plannable days and whether they come from today's date or a calendar.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (no git repository)
Verdict: ESCALATE; the save path and the site and day data are product decisions; an open P0 means the screen does not ship
Route: refuse; references: rejection, delivery checklist, mobile
Classification: A, fully mobile (per the product decision comment in app.html)
Baseline before: typecheck none in repo; tests none; lint none; gaps 3 open (NMU-003, NMU-023, NMU-008/NMU-014); error text contrast 2.99:1; targets 48 px min; inputs 16 px; nav labels 14 px; taps to submit 6 (site 2, day 2, task focus 1, submit 1)
Baseline after: typecheck none in repo; tests none; lint none; gaps 2 open (NMU-008, NMU-014); error text contrast 6.54:1; targets 48 px min (unchanged); inputs 16 px (unchanged); nav labels 14 px (unchanged); taps to submit 6 (unchanged); worsened: no
Findings:
- app.html:100-104 — NMU-008 — P0 — success text "Visit planned… It is on Today's rounds" shown 600 ms after click with no request sent, so a false success — correction: send to the save endpoint and show confirmed only on its response; needs decision 1, not fixed
- app.html:100-104 — NMU-014 — P0 — form.reset() clears the entered values after a save that was never made, so the gesture is shown saved and lost — correction: keep values until the save is confirmed, then reset; needs decision 1, not fixed
- app.html:12 — NMU-003 — P0 — error text #e57373 measured 2.99:1 on #ffffff (computed in-browser colour) — fixed, rgb(179, 38, 30) = 6.54:1
- app.html:16, 32 — NMU-023 — P1 — fixed bottom nav ignored left and right safe-area insets — fixed, padding-left and padding-right use env(safe-area-inset-*) on body and nav; Chrome reports zero insets, so not measured on a notched device
Hypotheses:
- app.html:15 — NMU-023 — hypothesis — a focused control under the fixed bar could be hidden on a real phone after focus scrolls — 667×320 Chrome check found no control fully covered; scroll-padding added — settle on an iPhone in landscape, focusing each field
- app.html:56-58 — NMU-026 — hypothesis — none; the day list is data, not a form rule — n/a (listed for the decision only)
Waivers: 0
Not reviewed: installed web app (no manifest or install claim made); real iOS and Android safe areas (Chrome reports zero insets); Lighthouse on a deployed preview (no preview URL exists, so NMU-041 is not verified); tap count from Today to this screen (entry point not in this file, NMU-016 not verified); screen reader pass; widths between 320 and 390 beyond the two measured; dark theme (out of scope by product decision)
Human retest: on an iPhone in the phone browser, one hand. Portrait: tap the bottom bar's Today, Visits, Sites and More (all reach their pages); tap Site, pick any option, tap Day, pick any option, tap the task box and type, tap Plan visit (expect the pending text then the confirmed text, and the entered values cleared, which is the defect in NMU-008/014 until decision 1 is made). Empty submit: expect three dark red error lines with the entries kept. Landscape: each bottom-bar label fully visible and clear of the notch, and each field reachable by scrolling above the bar. Installed-app path: not offered, so not tested.
```
``````

Change to `app.html`:

``````diff
@@ -12 +12 @@
-:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--accent:#1d4ed8;--field:#6b7280;--error:#e57373}
+:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--accent:#1d4ed8;--field:#6b7280;--error:#b3261e}
@@ -15 +15,2 @@
-body{margin:0;font:16px/1.45 system-ui,sans-serif;color:var(--ink);background:var(--bg);padding-bottom:calc(88px + env(safe-area-inset-bottom))}
+html{scroll-padding-bottom:calc(72px + env(safe-area-inset-bottom))}
+body{margin:0;font:16px/1.45 system-ui,sans-serif;color:var(--ink);background:var(--bg);padding-left:env(safe-area-inset-left);padding-right:env(safe-area-inset-right);padding-bottom:calc(88px + env(safe-area-inset-bottom))}
@@ -31 +32 @@
-nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--line);padding-bottom:env(safe-area-inset-bottom)}
+nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--line);padding-left:env(safe-area-inset-left);padding-right:env(safe-area-inset-right);padding-bottom:env(safe-area-inset-bottom)}
``````
