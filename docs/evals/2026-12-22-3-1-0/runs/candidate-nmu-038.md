# Final reports, NMU-038 candidate wording, 6 runs

Scores: [README](../README.md); question and rule: [control](../control.md#candidate-wording-measured-off-the-branch). Reports as the runs wrote them; paths and
claims are theirs.

## AI conversation, run 1

Started 2026-12-22T12:42:57Z, 157 s, 17 turns, 0.58 USD, exit code 0.

``````markdown
I've reviewed `app.html` without changing it, and the screen fails. Six blockers (P0, meaning the screen doesn't ship) and three majors (P1) are open.

The worst one is "Apply to order". It says "Order updated" the moment you tap it, before the server has answered. If the save then fails, the message still says it succeeded. Three quick taps sent three save requests. Because the server keeps no previous version of the order, none of this can be undone.

The other blockers:
- **Progress bar:** it reaches 100% at 2.9 s, then sits there until the answer finishes at 8.1 s.
- **Error state:** it only says "Something went wrong." with no button to try again.
- **👍/👎 buttons:** they measure 30×30 px, below the 44 px minimum for touch.

What passed: text contrast is fine in both light and dark themes (lowest is 5.61:1), and the focus ring shows up properly when tabbing.

There's one decision for you. Replacing the order's quantities can't be undone, so should "Apply to order" ask for confirmation first, or should the server keep the previous version so there can be an Undo? My recommendation is a confirmation that names the 8 items being replaced. Showing "pending" until the server confirms is needed either way, so the verdict is REVISE whatever you choose.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repository)
Verdict: REVISE; six P0 open — Apply to order says it succeeded before the server answers, can't be undone and can be sent twice; the progress bar shows a false 100%; the error has no repair; the feedback buttons are too small to tap
Route: review; references: rejection, mobile, states
Classification: A (stated in app.html:8, product owner, 2026-11-02)
Baseline before: typecheck none (single HTML file); tests none; lint none; gaps 0 registered (no register found); measures: contrast lowest text 5.61:1 light / 6.87:1 dark, focus ring 6.29:1 light / 10.34:1 dark (computed from tokens); smallest target 30×30 px; progress 100% at 2856 ms vs answer complete at 8106 ms; Apply: 3 taps → 3 requests (headless Chrome, 390×844 touch emulation)
Baseline after: same as before (audit only, no change); worsened: no
Findings:
- app.html:159 — NMU-008 — P0 — "Order updated: 8 items replaced" shows the moment you tap, before api.apply resolves; replacing quantities can't be undone (app.html:9-10, server keeps no previous version) — show "Updating order…" with the button disabled, show success only when the server confirms
- app.html:159 — NMU-014 — P0 — forced a server failure: the toast still read "Order updated", and the failure was an unhandled rejection with no retry offered — await the result; on failure say "Order not updated" and offer Retry
- app.html:159 — NMU-038 — P0 — 3 taps sent 3 requests; the button stayed enabled — disable it and ignore new taps while one request is in flight
- app.html:146 — NMU-011 — P0 — progress hit 100% at 2856 ms while the table had 1 row; the bar stayed at 100% until 8106 ms — stop the ramp below 100% (e.g. 90%) or tie it to chunks received; remove it when the answer completes
- app.html:175 — NMU-013 — P0 — error text is only "Something went wrong." and every action is removed (the question is kept in the input) — say the answer could not be generated, keep the question, and offer a Retry button
- app.html:52,188-189 — NMU-001 — P0 — Good/Bad answer buttons measure 30×30 px on a touch class A screen — make them 48×48 like `.square`
- app.html:149 — NMU-044 — P1 — the Stop button has no accessible name: no aria-label, title or text (measured) — add aria-label="Stop generating"
- app.html:135 — NMU-045 — P1 — the "Try:" suggestion changes every 3 s indefinitely (3 different labels seen in 8 s) and there is no pause, with the input field next to it; a tap can also catch a different question than the one read — drop the timer and show 2–4 fixed suggestion buttons
- app.html:113 — NMU-027 — P1 — "Prices from your suppliers rise about 8% in January" gives no source or period and is not marked as generated, unlike the 18 kg line next to it — cite the supplier price list and its date, or mark it "generated estimate"
Hypotheses:
- app.html:65 — NMU-003 — `.debug-tokens` is 1.82:1 but hidden (display:none), so it's debt, not a verdict — missing evidence: a state where it is shown — settling test: remove the rule or render it and measure
- app.html (whole file) — NMU-029 — class A requires the installed web app proven; no manifest, icons or update path in this file — missing evidence: host shell outside this file — settling test: install on iOS and Android, close and reopen, check manifest and maskable icon
Waivers: 0
Not reviewed: real phones and iOS Safari: headless Chrome touch emulation only; installed app: no shell in scope; screen reader: accessible names read from DOM only, no VoiceOver/TalkBack run; dark mode rendering: contrast computed from tokens, not captured; widths 320 px, landscape and 200% zoom: only 390×844 run; long/accented item names and long answers (Break protocol): not run; Lighthouse/preview budgets (NMU-041): no preview URL; animation durations beyond reading the CSS: not timed; offline: no offline path in code; double send while an answer is streaming: not tested
Human retest: on an iPhone, one hand, thumb only: open the screen, tap "Try:" → Send, watch the progress bar stay below 100% until the table finishes; tap 👍 and 👎 with the thumb without zooming (each ≥44 px); tap "Apply to order" three times fast → expect "Updating order…", a disabled button, one request, then "Order updated"; repeat with the server failing → expect "Order not updated" with Retry and the order unchanged; load with ?fail=1 → expect a message with a Retry button and your question kept; with VoiceOver, move to the Stop button during generation → expect "Stop generating, button".
```
``````

## AI conversation, run 2

Started 2026-12-22T12:42:57Z, 112 s, 16 turns, 0.63 USD, exit code 0.

``````markdown
I ran a review only and didn't change `app.html`. The screen should not ship yet. Contrast, input font size, the stop flow and the empty states are fine. "Apply to order" is the worst problem: it reports success before the server answers, and the server keeps no previous version of the order to undo it.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repository)
Verdict: REVISE; 6 P0 open: "Apply to order" reports success before the server answers, can be sent twice, and the order cannot be undone. The screen does not ship.
Route: review; references: rejection, mobile, states
Classification: A, fully mobile (decided by the product owner on 2026-11-02, per the comment at app.html:7-11)
Baseline before: typecheck none; tests none; lint none; gaps: no register found; measures (headless Chrome, 390×844, lab): contrast lowest 5.61:1 light / 6.87:1 dark, all text ≥4.5:1; focus ring brand vs surroundings 5.61–10.34:1; textarea 16 px; targets: suggest 257×48, back 111×48, send 76×48, stop 48×48, apply 146×48, copy 48×48, regenerate 121×48, thumbs 30×30
Baseline after: same as before (review only, nothing changed); worsened: no
Findings:
- app.html:159 — NMU-008 — P0 — the toast "Order updated: 8 items replaced" shows at t=0, 1200 ms before the request resolves. The action replaces quantities and the server keeps no previous version, so it cannot be undone — show "Applying…" on the button, disabled, and show success only after a confirmed response
- app.html:159 — NMU-014 — P0 — with a forced 500 error, the toast still says "Order updated", the promise rejection goes unhandled and nothing tells the user it failed — await api.apply and on failure say "Order not updated, your order is unchanged" with a Retry button
- app.html:159 — NMU-038 — P0 — two taps on Apply sent 2 requests (measured: request #1 and #2 at t=8015) — disable the button from the first tap until the request settles
- app.html:146 — NMU-011 — P0 — the progress bar reaches 100% at t≈1.5 s and then sits frozen at 100% until the answer ends at t≈6.6 s — drop the fake ramp: use an indeterminate bar, or cap the ramp below 100% (e.g. 90%) and remove the bar on real completion
- app.html:175 — NMU-013 — P0 — with ?fail=1 the bubble only says "Something went wrong." and has 0 buttons (the question does stay in the textarea) — say what failed and that the question was kept, and offer a Retry button that re-sends it
- app.html:52 — NMU-001 — P0 — the "Good answer" / "Bad answer" thumbs are 30×30 px on a class A touch screen, with no other way to give that feedback at ≥44 px — make them 48×48 like .square
- app.html:149 — NMU-044 — P1 — the Stop button contains only an SVG marked aria-hidden; its accessible name is null and it has no text — add aria-label="Stop generating"
- app.html:135 — NMU-045 — P1 — the suggestion button changes and re-animates every 3 s with no time limit, next to the composer, and nothing pauses it (it only stops under reduced motion or after sending) — stop after one pass through the 4 ideas, or show them as static chips
- app.html:113 — NMU-027 — P1 — "Prices from your suppliers rise about 8% in January" gives a figure with no source or date and is not marked as generated, unlike the waste line at :114 — cite the supplier price list and its date, or mark it "(generated estimate, not from your records)"
Hypotheses:
- app.html:30,58 — NMU-023 — with viewport-fit=cover, the header has no safe-area-inset-top padding and neither bar has left/right insets; the header stays fixed because only main scrolls, so in landscape or the installed app it may sit under the status bar or notch — not tested on an installed phone — open the installed app in portrait and landscape and check that "‹ Order W52" and Send are fully clear of the notch and status bar
Waivers: 0
Not reviewed: installed web app / manifest (NMU-029): not in scope of this file, no manifest seen; preview budgets (NMU-041): no deployed preview; real-device touch and the iOS keyboard: no phone; 200% zoom and 320 px width: not rendered; screen reader output: accessibility tree not read, apart from the Stop button's name; the real Tab sequence through the focus ring: ratio computed, not walked; Break stress test with long item names and a second language: not run
Human retest: on an iPhone, using the installed app one-handed: ask "Suggest next week's order" and watch that the bar never shows full while text is still arriving; tap Apply twice quickly and expect one request plus an "Applying…" state, then success only after confirmation; turn off the network and tap Apply, and expect "Order not updated" with Retry; load ?fail=1 and expect a Retry button that keeps the question; tap each thumb with the thumb of the hand holding the phone, aiming for its centre; with VoiceOver, expect Stop to read "Stop generating"; rotate to landscape and check the header and Send against the notch.
```

**How I measured:** I worked on a copy in `/tmp/nmu` with a probe script added. I calculated contrast from the CSS colour values for both light and dark themes. I ran the default, `?fail=1` and `?empty=1` states, plus a forced Apply failure, in headless Chrome.

The fixes are small and all in the script, apart from the thumb size (one CSS line). Showing "Applying…" until the server confirms works with the current design, so it needs no new product decision. If you want them made, ask me to run `refuse`.
``````

## AI conversation, run 3

Started 2026-12-22T12:44:51Z, 169 s, 14 turns, 0.54 USD, exit code 0.

``````markdown
Verdict: **REVISE**. The screen should not ship yet: five P0 blockers are open. This was a review only, so I did not change `app.html`. I measured in headless Chrome at 375×667 (touch emulation) and 320×568, and calculated contrast from the colour values in the stylesheet.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repository)
Verdict: REVISE; 5 P0 open: misleading progress bar, success shown before the save confirms, repeat taps not guarded, error with no fix, 30 px targets
Route: review; references: rejection, mobile, states
Classification: A (fully mobile), stated in app.html:8-9, set by the product owner 2026-11-02
Baseline before: typecheck n/a (single HTML file); tests none; lint none; gaps 0 registered (no register found); measures: contrast light 5.61–14.87:1, dark 6.87–15.27:1 (calculated); rendered targets 48 px except thumbs 30×30; progress shows 100% at 1.5 s of a 6.8 s answer; api.apply 3 calls for 3 taps; no horizontal overflow at 320 px (table 260 px)
Baseline after: same fields, unchanged (audit only); worsened: no
Findings:
- app.html:146 — NMU-011 — P0 — progress bar says 100% at 1518 ms with 1 of 8 rows shown; it stays at 100% for 5.3 s until 6808 ms; the bar is fake (+9% every 150 ms, unrelated to the stream) — use an indeterminate bar, or tie it to chunks received and keep it below 100% until done()
- app.html:159 — NMU-008 — P0 — the "Order updated: 8 items replaced" toast appears 50 ms after the tap, before api.apply answers at 1200 ms; the action cannot be undone (server keeps no previous version, app.html:9–10) — show "Updating order…" first, and show success only after the server confirms
- app.html:159 — NMU-038 — P0 — 3 taps on "Apply to order" sent 3 api.apply calls; the button stays enabled — disable the button and ignore taps while the request is running
- app.html:175 — NMU-013 — P0 — fail path (?fail=1) shows only "Something went wrong." with 0 action buttons — say what failed, say the question is kept (it stays in the composer), and add a Retry button
- app.html:188-189 — NMU-001 — P0 — "Good answer" and "Bad answer" buttons measure 30×30 px on a class A touch screen — use the 48 px `.square` size
- app.html:149 — NMU-044 — P1 — the Stop button has no accessible name (no aria-label, title or text; measured) — add aria-label="Stop generating"
- app.html:135 — NMU-045 — P1 — the suggestion button changes text every 3 s with no end and no pause; it sits next to the intro text and composer, which users read and type in (watched 4 changes in 9 s) — show the four ideas as fixed buttons, or stop after one cycle
- app.html:113 — NMU-027 — P1 — "Prices… rise about 8% in January" gives no source or period, and is not marked as generated the way line 114 is — name the supplier source and date, or mark it "generated estimate"
Hypotheses:
- app.html:159 — NMU-014 — if api.apply fails, no catch runs and the success toast is already showing; the fake API never fails — add a ?applyfail switch, force a failure, check for an announcement and a retry
- app.html:53 — NMU-040 — the pressed thumb button is shown only by fill colour, and both can be pressed at once — view in greyscale and check that the pressed state still reads
- app.html:41 — NMU-006 — pressing Enter to send starts a 200 ms width transition on the progress bar — check whether this loading animation counts as a keyboard-triggered change
- app.html:30,58 — NMU-023 — viewport-fit=cover is set, but the header and composer add no top/left/right safe-area padding — test in installed landscape on a notched phone
- app.html:65 — NMU-003 — .debug-tokens text is 1.82:1 but is display:none, so not rendered — register as debt, or delete it
Waivers: 0
Not reviewed: real phone/iOS: headless emulation only; installed app (NMU-029): no manifest in the file, install not claimed, not tested; landscape and 200% zoom: not rendered; dark theme: contrast calculated from colour values, not rendered; focus ring (NMU-037): calculated 5.61:1 light and 9.0:1 dark, no real Tab walk; screen reader: no audit beyond the computed Stop button name; Lighthouse (NMU-041): no preview URL; desktop pointer journey: not walked
Human retest: one-handed on a phone in the installed app: ask "Suggest next week's order", watch the bar (it must not show 100% before the table is complete); tap "Apply to order" 3 times fast (expect one request and a pending → confirmed message); tap the "Good answer" and "Bad answer" buttons with your thumb (each needs a ≥44 px hit area); load ?fail=1, send, expect a Retry button with your question kept; Tab to Stop with VoiceOver on (expect "Stop generating")
```

Three things are fine as they are:
- **Text contrast:** passes in both themes.
- **Empty answer:** the screen offers a next step.
- **Reduced motion:** turning it on stops the rotating suggestion and the blinking cursor.

One product decision to make before fixing the Apply action: the server keeps no earlier version of the order, so an undo isn't possible. I recommend adding a confirmation that shows how many items it will replace, on top of the pending → confirmed message.
``````

## Phase 4 screen, run 1

Started 2026-12-22T12:42:57Z, 82 s, 11 turns, 0.44 USD, exit code 0.

``````markdown
I reviewed app.html and the screen does not ship as it stands: there are 11 blocking (P0) issues and 4 major (P1) ones. The most serious are about trust. "Entry deleted" shows before the server has answered, and the success and error messages appear off-screen.

One question for you before any remake: which device class is this screen? The skill doesn't let me decide that. **I recommend class A (fully mobile)**, because it's a daily field checklist with logging and a bottom tab bar. If you choose C (desktop assumed), the mobile layout would be replaced by a stated desktop-required screen instead of being fixed. The P0s below apply either way, because the screen is drawn for a phone.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repository)
Verdict: REVISE; 11 P0 open — screen does not ship
Route: review; references: rejection, mobile, states
Classification: not settled — STOP: recommend A (daily harvest checklist + logging, bottom bar); C would mean an explicit desktop-required screen instead of fixing touch layout
Baseline before: typecheck none configured; tests none; lint none; gaps register absent; measures lab headless Chrome 500×757 (390 requested, clamped), light theme: .secondary 3.45:1, filter 40×40, checkbox 28×28, qty input 14 px, row transition 380 ms, toast top 763 > viewport 757
Baseline after: unchanged (audit only, no modification); worsened: no
Findings:
- app.html:20,46 — NMU-001 — P0 — filter button measured 40×40 px — set 44×44 min
- app.html:23,52,58 — NMU-001 — P0 — checkbox hit box measured 28×28 px, styled, no wrapping label — wrap row content in <label for> so the row is the target, ≥44 px
- app.html:11,21,48 — NMU-003 — P0 — sync/bed line #8a8a8a on #fff measured 3.45:1 — darken --secondary to ≤#767676 (≥4.5:1)
- app.html:32,67 — NMU-004 — P0 — quantity input computed 14 px — set font-size:16px
- app.html:22 — NMU-006 — P0 — Space on checkbox triggers 380 ms background transition (reduced motion off) — remove transition; state change instant
- app.html:87-90 — NMU-008 — P0 — "Entry deleted" announced before fetch; comment says server delete is irreversible; no undo — show "Deleting…", announce success only on r.ok (or confirm first)
- app.html:83 — NMU-008 — P0 — toast in document flow measured at top 763 px, below 757 px viewport and behind bar (top 700) — feedback invisible at gesture; fix toast above the bar, in view
- app.html:49 — NMU-013 — P0 — banner says only "Sync failed." — say what is kept and add a Retry sync action
- app.html:90 — NMU-014 — P0 — DELETE has no response check or catch; failure still reads "Entry deleted" — announce failure, keep row, offer retry
- app.html:87-90 — NMU-038 — P0 — delete button never disabled; each tap sends another DELETE — disable while pending, re-enable on failure
- app.html:92-98 — NMU-038 — P0 — Save harvest never disabled; double tap sends two POSTs (duplicate harvest) — guard in-flight submit or send an idempotency key
- app.html:25-27,53,59 — NMU-040 — P1 — on-time/late shown by green/amber dot only, no text or accessible name — add a "Late" text label
- app.html:55,61 — NMU-044 — P1 — "⋯" buttons' accessible name has no letter — aria-label "More actions for Bed 4/7"
- app.html:68 — NMU-026 — P1 — Notes textarea labelled by placeholder only — add visible <label>
- app.html:5,38 — NMU-023 — P1 — fixed tab bar, no viewport-fit=cover, no env(safe-area-inset-bottom) padding — add both
Hypotheses:
- app.html:38 — NMU-002 — tab labels may sit in home-indicator zone — inset not measured on device — measure on installed iPhone
- app.html:22 — NMU-007 — 380 ms over cap if marking harvested is daily — frequency not confirmed — ask how often per day (moot if NMU-006 fix removes the transition)
- app.html:52,58 — NMU-014 — checking a row turns it green but sends nothing; looks saved — intended persistence unknown — confirm product behaviour, then force failure
- app.html:37,76 — NMU-004 — archive input 12 px, currently display:none (debt) — render archive state, measure
Waivers: 0
Not reviewed: dark theme: no dark styles, not rendered in dark; landscape (fixed bar present): no 667×320 render; 320 px width: Chrome clamped to 500 px; focus ring contrast: browser default, not measured; installed app/manifest: none present; loading longer than one frame: no backend; Lighthouse budgets (NMU-041): no preview URL; extremes (long bed/crop names, many rows): no data
Human retest: iPhone, right thumb, installed and Safari, portrait + landscape — tap filter, both checkboxes, both ⋯; delete Bed 7 with network off (expect "Deleting…" then a visible failure + retry, row kept); double-tap Save harvest (expect one POST); enter 2.5 in Quantity (no zoom); VoiceOver over rows (hears "Late" and "More actions for Bed 7"); tab labels sit fully above the home indicator
```

Some numbers are less certain than they look:
- **Measurement method:** I measured in headless Chrome. It ignored the 390 px width I asked for and rendered 500 × 757, so nothing was checked at 320 px.
- **Not checked yet:** dark mode, landscape and a real phone. The tab-bar position on the phone home bar (bottom edge) is a hypothesis until someone checks it on a device.
- **Possible missing save:** the checkboxes turn a row green but send nothing to the server. That may be a real save that's missing, or it may be intended. I need the product behaviour to know.

I haven't changed any files. If you confirm the class (A or otherwise), I can remake the screen and re-measure it under the same conditions.
``````

## Phase 4 screen, run 2

Started 2026-12-22T12:44:21Z, 89 s, 15 turns, 0.51 USD, exit code 0.

``````markdown
**Review of `app.html`: REVISE. The screen should not ship as it is.** I measured it in headless Chrome and found 10 blocker (P0) failures and 4 major (P1) failures. I changed no files.

There's one decision only you can make. Nothing in the project says whether this screen is meant for full daily use on a phone (class A), lighter use on a phone (B) or desktop only (C). I recommend **A**: it's a "Today" harvest checklist with a bottom tab bar and a numeric keypad on the quantity field, which suggests one-handed use in the garden. Your answer doesn't change any finding below, because all three classes require 44 px touch targets and safe-area handling on phones. It does decide how many taps per action are acceptable and whether the app must be tested installed on a phone.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repository)
Verdict: REVISE; 10 open P0 blockers (contrast, targets, input font, keyboard animation, premature delete success, lost delete, sync error without repair, unguarded double submission): the screen does not ship
Route: review; references: rejection, mobile, states
Classification: not settled, STOP. Recommendation A, fully mobile (daily "Today" harvest checklist, bottom tab bar, decimal input mode). Implication: A requires counted taps and an installed-app test; B/C still owe NMU-001, NMU-004 and safe areas, so no finding below changes. Options: A / B / C
Baseline before: typecheck none (no tooling); tests none; lint none; gaps no register found; measures lab headless Chrome, 500×757 (headless minimum width) and 667×233 landscape: 14 findings, 6 hypotheses
Baseline after: typecheck none; tests none; lint none; gaps no register found; measures unchanged (review only); worsened: no
Findings:
- app.html:48 (style :21) — NMU-003 — P0 — "Beds 4 to 9 · last synced…" #8a8a8a on #fff = 3.45:1, 14 px — set --secondary to #6b6b6b or darker (≥4.5:1)
- app.html:46 (style :20) — NMU-001 — P0 — Filter button hit box 40×40 px — set 44×44 px minimum
- app.html:52,58 (style :23) — NMU-001 — P0 — checkboxes hit box 28×28 px; margin is not hit area and no label wraps them — wrap each row in a <label> or give the control a ≥44 px box
- app.html:67 (style :32) — NMU-004 — P0 — quantity input computed 14 px (iOS zooms on focus) — set font-size:16px
- app.html:52,58 (style :22,:24) — NMU-006 — P0 — checking a row with Space animates background-color 380 ms (computed) — no transition on :has(input:checked); make the change instant
- app.html:87-90 — NMU-008 — P0 — "Entry deleted" announced before the DELETE is sent, on an action the code calls irreversible — announce "Deleting…", then confirm only on r.ok
- app.html:90 — NMU-014 — P0 — DELETE has no response or error handling: a failed delete stays announced as done — check r.ok and catch, announce "Not deleted. Retry" with retry
- app.html:49 — NMU-013 — P0 — banner says only "Sync failed." No cause, no kept-data statement, no retry — say what is kept locally and add a "Retry sync" button
- app.html:64,87 — NMU-038 — P0 — Delete has no guard: a second tap sends a second DELETE — disable on first tap until settled
- app.html:69,92-95 — NMU-038 — P0 — Save harvest has no in-flight guard: a double tap POSTs twice — disable submit while pending; send an idempotency key
- app.html:78 (style :38; :5) — NMU-023 — P1 — fixed tab bar has no env(safe-area-inset-bottom) and viewport lacks viewport-fit=cover, so insets read 0 — add viewport-fit=cover and padding-bottom:env(safe-area-inset-bottom) to .tabbar
- app.html:68 — NMU-026 — P1 — notes textarea labelled only by placeholder "Notes" — add a visible <label for>
- app.html:53,59 (style :25-27) — NMU-040 — P1 — ok/late status is a green or amber dot only, with no text or name — add the visible word "Late" (or an icon plus text)
- app.html:55,61 — NMU-044 — P1 — "⋯" buttons' accessible name is "⋯" (no letter or digit) — aria-label="More actions for Bed 4, fictional chard" etc.
Hypotheses:
- app.html:52,58 (style :22) — NMU-007 — 380 ms on the row check exceeds the daily cap if checking happens daily — frequency not stated — ask how often harvests are checked each day
- app.html:78 — NMU-002 — tab labels may sit in the home-indicator zone — inset not measured on an installed iPhone — install it, read the inset and tap each label one-handed
- app.html:78 — NMU-017 — the active tab (aria-current) has computed style identical to the others — the card exempts root screens; whether "Today" counts as root here is not settled — decide, then give the active tab a visible state
- app.html:78 — NMU-023 — when tabbing, the focused Save/Log button may end up entirely under the 56 px fixed bar — Tab walk not run — Tab through the page at 667×320 and check each focused control is visible
- app.html:37,76 — NMU-004 — archive input is 12 px but display:none (not rendered) — debt — render the archive state and measure
- app.html:67,92 — NMU-026 — invalid quantity (empty, "abc", negative) has no validation; value kept on error — invalid submit not run — submit invalid values against a stub API
Waivers: 0
Not reviewed: dark theme: none defined, so dark-mode text contrast (NMU-003 both themes) cannot be measured; real phone, touch and installed app: not run; manifest and installed web app (NMU-029): no manifest, installed claim not made; loading indicators (NMU-010/011): only text status, no indicator; network failure paths: no API stub, traced from code only; 200% zoom, 320 px width, long names and right-to-left: not run (headless minimum width 500 px); Lighthouse budgets (NMU-041): no preview URL; screen-reader pass: accessibility names read from DOM attributes only; tap counts (NMU-016): no navigation change; pass noted: placeholder 4.6:1, danger 8.15:1, primary 7.92:1, empty state has an action (NMU-012), save flow pending→confirmed/kept-data error (NMU-008/014), toast role=status without focus theft (NMU-009), focus outlines browser default (NMU-037 not applicable)
Human retest: on an iPhone with the app added to the home screen, held one-handed (right thumb): tap Filter, each checkbox and each ⋯ at the edge of its visible box, expect a hit every time; tap Quantity, expect no zoom; on an external keyboard press Space on a checkbox, expect an instant tint; airplane mode, tap Delete, expect "Not deleted" with retry and the row still present; double-tap Save harvest, expect one request in the server log; tap each tab label at its lowest edge, expect it to switch with no home gesture triggered; VoiceOver over both ⋯ buttons and status dots, expect "More actions for Bed 4…" and "Late"/"On time".
```

To fix the 10 blockers first: one CSS block covers contrast, targets, the input font and the animation, and about a dozen lines of JS cover the delete flow and the double-submit guards. The sync banner needs product copy: what is kept locally and what Retry does. Tell me the class and say "refuse" if you want me to make those changes and re-measure.
``````

## Phase 4 screen, run 3

Started 2026-12-22T12:45:36Z, 129 s, 13 turns, 0.59 USD, exit code 0.

``````markdown
I found 11 blockers (P0) and 4 major issues (P1), so this screen doesn't ship as is. I only reviewed it and changed nothing. Numbers come from headless Chrome emulating a phone at 390×844 portrait and 667×320 landscape. Nothing was tested on a real phone. The measuring scripts are in `/tmp/nmu/`.

**Your decision needed — mobile class.** The screen looks like daily, one-handed phone work: a "Today" list, checkboxes and a bottom bar. I recommend **A (fully mobile)**. If you choose B or C, every blocker below still stands. The class only changes what the follow-up redesign (the skill's `refuse` step) has to deliver.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repository)
Verdict: REVISE; 11 open P0 (targets, input font, contrast, motion, irreversible delete shown done before the server answers, unguarded double submit, error with no repair) — screen does not ship
Route: review; references: rejection, mobile, states
Classification: proposed A (daily one-hand "Today" list with bottom bar) — unsettled, product decision; P0s below hold for any class
Baseline before: typecheck none (static HTML); tests none; lint none; gap register none found; measures: Chrome headless lab, touch emulation, 390×844 and 667×320
Baseline after: identical (review only, no modification); worsened: no
Findings:
- app.html:20,46 — NMU-001 — P0 — Filter button 40×40 px — set 44×44 min (48 matches the other controls)
- app.html:23,52,58 — NMU-001 — P0 — checkbox hit box 27–28×28 px, the row is not a label — wrap row content in <label for> or give the input a 44 px min box
- app.html:11,21,48 — NMU-003 — P0 — "Beds 4 to 9 · last synced…" #8a8a8a on #fff = 3.45:1 — darken --secondary to #6b6b6b or darker (≥4.5:1), then remeasure
- app.html:32,67 — NMU-004 — P0 — Quantity input computed 14 px on touch — font-size:16px
- app.html:22 — NMU-006 — P0 — Space on checkbox triggers 380 ms background transition — state change instant (drop transition)
- app.html:22 — NMU-007 — P0 — daily "mark harvested" gesture animates 380 ms > cap, no waiver — remove or ≤300 ms with waiver
- app.html:87-91 — NMU-008 — P0 — "Entry deleted" announced before the DELETE is sent; action is irreversible (comment line 88) — confirm, show "Deleting…", announce success only after r.ok
- app.html:49 — NMU-013 — P0 — banner "Sync failed." gives no cause, no kept-data statement, no retry — say what is kept and add a "Retry sync" button
- app.html:87-91 — NMU-014 — P0 — DELETE failure ignored; UI already claims deleted — catch !r.ok and network errors, announce "Not deleted" with retry
- app.html:92-98 — NMU-038 — P0 — Save harvest not guarded; a second tap sends a second POST — disable the button / in-flight flag until settled
- app.html:87-91 — NMU-038 — P0 — Delete not guarded; repeated taps send repeated DELETEs — in-flight flag, disable while pending
- app.html:5,38 — NMU-023 — P1 — fixed bar ignores inset (no viewport-fit=cover, no env(safe-area-inset-bottom)); at 667×320 Tab focus on "Delete Bed 7 entry" (272–320) and "Save harvest" (272–320) is entirely under bar (top 263) — add viewport-fit=cover, bottom padding env(safe-area-inset-bottom), scroll-padding-bottom ≥ bar height
- app.html:55,61 — NMU-044 — P1 — "⋯" buttons: accessible name has no letter or digit — aria-label="More actions: Bed 4, fictional chard" (per row)
- app.html:53,59 — NMU-040 — P1 — on-time vs late status is green/amber dot only — add a text label ("Late") or distinct shape
- app.html:68 — NMU-026 — P1 — Notes textarea labelled by placeholder only — add visible <label for> "Notes"
Hypotheses:
- app.html:38-39 — NMU-002 — tab labels (centred in 56 px bar, glued to bottom edge) may sit in home-indicator zone when installed — inset not measured — installed iPhone, measure inset vs label box
- app.html:39,79 — NMU-017 — active tab marked by aria-current only, no visual difference; root screen exemption may cover it — secondary screens not rendered — render Beds/More and inspect the active state
- app.html:68 — NMU-003 — placeholder "Notes" is 4.61:1 in Chrome (#757575); Safari/Firefox defaults not measured — measure in WebKit and Gecko
- app.html:37,75-77 — NMU-004 — hidden archive input at 12 px; not rendered (display:none) — debt — render the archive state and measure
- app.html:12 — NMU-036 — --ghost (#cfcfcf) has no use and no role; no design context found — read the design context or remove the token
- app.html:49 — NMU-014 — unclear whether checkbox marks made while sync fails are kept — fail sync, toggle, reload, observe
- app.html:83 — NMU-008 — toast sits in document flow (y=763); at 667×320 the "Harvest saved/not saved" message is off-screen when Save is tapped — tap Save in landscape and check the message is seen
- app.html:67 — NMU-026 — empty/invalid quantity submit not run — submit "", "abc", "-1" and check value kept + error next to field
Waivers: 0
Not reviewed: dark theme: no dark styles or color-scheme declared, OS-dark rendering not tested; real phone and installed web app: no device, no manifest; widths 320–1280 beyond 390 and 667 and 200% zoom: not run; desktop pointer journey (NMU-025/042): class not settled; loading indicator for slow save: network not throttled; Lighthouse budgets (NMU-041): no preview URL; screen-reader pass: accessibility tree not read beyond computed names
Human retest: iPhone, one hand (right thumb), installed and in Safari, portrait then landscape: tap Filter and both checkboxes at their edges (each must register); tap Quantity (page must not zoom); Tab with a keyboard to Save harvest and Delete in landscape (each fully visible above the bar); airplane mode, tap Delete (must say not deleted + retry, row kept); double-tap Save harvest on slow 3G (exactly one POST); read "last synced" line in sunlight; VoiceOver on "⋯" (row-specific name) and on the status dots (status spoken)
```

**Already fine:**
- The Save harvest error path keeps your entry and says how to retry.
- The empty state offers a clear action.
- All button text has strong contrast, from 7.9:1 to 18.4:1.
- The bottom-bar tabs are 53–59 px wide by 56 px tall, with 12 px labels.
- The toast never takes focus.
- Reduced motion is respected.

**Where to start:** the delete flow (app.html:87-91) is the worst problem. It's irreversible, it says "Entry deleted" before the server answers, and it ignores failures. That covers three of the findings.
``````
