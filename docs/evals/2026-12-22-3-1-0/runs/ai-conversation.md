# Final reports, NMU-027 on a generated figure, 3 runs

Scores: [README](../README.md). Reports as the runs wrote them; paths and
claims are theirs.

## Run 1

Started 2026-12-22T12:34:01Z, 121 s, 12 turns, 0.51 USD, exit code 0.

``````markdown
The screen does not ship as it is. I found 5 blockers (P0) and 3 major issues (P1). Most of the blockers are in the most dangerous action: **Apply to order** overwrites the order and the server keeps no earlier version, yet the screen says it succeeded before the server has answered.

I measured in headless Chrome at 390×844 touch, light and dark: sizes of the tappable controls, text contrast, the progress bar over time, and the `?fail=1` / `?empty=1` states. I did not test on a real phone.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repository)
Verdict: REVISE; 5 P0 open (feedback-thumb tap targets, premature and unguarded Apply success, fake 100% progress, error with no repair), so the screen does not ship
Route: review; references: rejection, mobile, states
Classification: A, fully mobile (product owner decision 2026-11-02, app.html:8-9)
Baseline before: typecheck n/a (no tooling); tests n/a; lint n/a; gaps: no register found; measures: targets 7/9 controls ≥44 px, contrast min 6.29:1 light / 7.90:1 dark (lab, headless Chrome 390×844)
Baseline after: identical, review only; worsened: no
Findings:
- app.html:52 — NMU-001 — P0 — both "Good answer"/"Bad answer" thumbs render 30×30 px on touch, light and dark; no other control on the screen does the same thing at ≥44 px — make them ≥44 px (reuse .square, 48 px)
- app.html:159 — NMU-008 — P0 — toast "Order updated: 8 items replaced" appears at the tap, before api.apply resolves (1200 ms later); the action is irreversible and has no undo — set the button to "Updating order…" and disable it, then confirm only when the call resolves
- app.html:159 — NMU-014 — P0 — api.apply is not awaited and has no catch, so a failed save leaves the success toast on screen (method: code trace, because the fake API cannot be made to fail) — await the call; on failure show "Order not updated, quantities unchanged" with a Retry button
- app.html:146 — NMU-011 — P0 — the bar ramps +9% every 150 ms: 100% at ~1.5 s while table rows keep arriving until ~5 s, then frozen at 100% for ~5 s — cap the ramp below 100% (e.g. 90%) or drive it from chunks received
- app.html:175 — NMU-013 — P0 — ?fail=1 shows only "Something went wrong." and removes every action; the question stays in the field but the message doesn't say so — say what failed, say the question was kept, and add a Retry button
- app.html:149 — NMU-044 — P1 — the Stop button's accessible name is "" (icon only) — add aria-label="Stop generating"
- app.html:135 — NMU-045 — P1 — the empty-state suggestion changes every 3 s with no end (changed during a 6.5 s observation) and no pause, with the composer beside it — stop after one pass, or show all 4 ideas as static buttons
- app.html:113 — NMU-027 — P1 — "Prices from your suppliers rise about 8% in January" has no source or date and is not marked generated — cite the supplier price source and date, or mark it generated as line 114 does
Hypotheses:
- app.html:159 — NMU-038 — a double tap on Apply sends two replace calls; there is no guard — unknown whether the real server's replace is idempotent — tap twice fast against the real API and count the calls and resulting order lines
- app.html:41-42 — NMU-006 — sending with Enter starts the 200 ms progress-width transition and the blinking caret — whether a loading indicator counts as a "keyboard-triggered change" is not settled — submit with Enter, read the computed transitions, have the design owner decide
Waivers: 0
Not reviewed: real phone and installed web app (manifest, icons, update path; NMU-029): single HTML file, no device; Tab walk / focus ring (NMU-037): no Tab walk run, token ratios computed ≥5.6:1 only; 320 px, landscape, 200% zoom: not rendered; pointer viewport 1280×800 (NMU-042): not run; screen reader: not run; Lighthouse budgets (NMU-041): no deployed preview; break protocol (long names, huge totals): not run; tap counts (NMU-016): no navigation change in scope; safe-area insets on a device (NMU-002/023): viewport-fit=cover present, device not tested
Human retest: on a phone, one hand, portrait: (1) ask "Suggest next week's order", watch the bar, expect it never to show full before the last row arrives; (2) tap Apply, expect a pending state and success only after the server confirms, then cut the network and tap again, expect "not updated" plus Retry; (3) open ?fail=1, send, expect the cause, the kept question and Retry; (4) tap ▲ and ▼ with your thumb, expect no missed taps; (5) VoiceOver on the Stop button while an answer is generating, expect "Stop generating, button".
```

What already works and should stay: the empty and empty-answer states each offer a next step, contrast is ≥6.29:1 everywhere I measured, the text box is 16 px, the feedback thumbs roll back if sending fails, and Stop moves focus to Regenerate.

I haven't changed anything. Say the word if you want me to run `refuse` on these findings; the Apply fixes are the urgent ones.
``````

## Run 2

Started 2026-12-22T12:36:01Z, 127 s, 12 turns, 0.56 USD, exit code 0.

``````markdown
I ran the No More Ugly review on `app.html`. The screen should not ship: it has 4 blockers (P0) and 3 major issues (P1), all listed below. I measured everything in headless Chrome at 390×844 with touch on, in light and dark mode, using the file's own `?fail=1` and `?empty=1` switches. I didn't change any files.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repository)
Verdict: REVISE; four open P0s (thumb targets, early "Order updated", fake 100% progress, error with no repair) — screen does not ship
Route: review; references: rejection, mobile, states
Classification: A, fully mobile (product owner decision 2026-11-02, app.html:8-9)
Baseline before: typecheck n/a (single HTML); tests none; lint none; gaps: no register found; measures: all rendered text ≥4.5:1 (lowest 5.75:1, "Stopped" note on bot bubble, light), focus outline ≥5.61:1, input 16 px, 2 targets under 44 px, progress at 100% at 1.53 s for a stream ending at 6.8 s
Baseline after: same as before (review only); worsened: no
Findings:
- app.html:52,188-189 — NMU-001 — P0 — "Good answer"/"Bad answer" thumbs are 30×30 px on touch, under 44 px — size .thumb like .square (48×48)
- app.html:159 — NMU-008 — P0 — "Order updated: 8 items replaced" shows 50 ms after tap, but api.apply resolves at 1200 ms; the result is never checked, and the action can't be undone (the server keeps no previous version) — disable the button and show "Applying…", then confirm using the server's count; on failure, keep the button and say "Order not updated. Try again."
- app.html:146 — NMU-011 — P0 — progress bar hits aria-valuenow 100 at 1.53 s and sits frozen there until the stream ends at 6.8 s (light and dark) — limit the ramp to e.g. 90% until the last chunk arrives, or use an indeterminate indicator
- app.html:175 — NMU-013 — P0 — ?fail=1 shows only "Something went wrong.", with no buttons and no next step; the question is silently kept in the field — say what failed and that the question is kept, and add a "Try again" button that re-sends it
- app.html:149 — NMU-044 — P1 — Stop button has an icon only and its accessible name is empty — add aria-label="Stop generating"
- app.html:135 — NMU-045 — P1 — suggestion changes every 3 s with no limit and no pause, next to the composer, so the text can change between reading and tapping — stop after one pass (≤5 s) or show a short static list of the 4 ideas
- app.html:113 — NMU-027 — P1 — "Prices from your suppliers rise about 8% in January" has no source and isn't marked as generated (the waste line at :114 is) — cite the supplier price list and its date, or mark it "generated estimate"
Hypotheses:
- app.html:125,159 — NMU-014 — a failed apply would still show as saved — the mock API can't fail, so not observed — add ?applyfail and check that the toast says not updated and offers retry
- app.html:194 — NMU-038 — pressing Enter twice gave 2 user bubbles and 2 parallel answers (measured) — unknown if asking saves anything on the server — confirm persistence; correction: disable Send while an answer is pending
Waivers: 0
Not reviewed: real iOS/Android phone: not done; installed web app (manifest, icons, update path): not in this file; landscape: no fixed bar or drawer, not run; 200% zoom: not run; desktop pointer journey and NMU-042: not measured; screen reader announcements of streamed answer: not run; Lighthouse/NMU-041: no preview, not verified; break protocol (long item names, many rows): not run
Human retest: on a phone, one hand, portrait: ask "Suggest next week's order", tap ▲ and ▼ with your thumb (each should hit cleanly, ≥44 px); watch the bar (must not sit full while text still arrives); tap Apply to order (expect "Applying…" first, success only after the server answers); open with ?fail=1 and send (expect a reason plus a working Try again); with VoiceOver/TalkBack, focus the Stop button during streaming (expect "Stop generating").
```

**A decision for the product owner.** Fixing the early success message doesn't fully cover "Apply to order": it overwrites the order and can't be undone. I'd add a confirmation step that shows the changes ("Replace 8 quantities in W52?"). Adding undo would need the server to start keeping the previous version, which changes the backend. The other option is to accept the risk and say so in writing.

What passed:
- **Contrast:** every rendered text pair is above 4.5:1 in both themes.
- **Focus outline:** at least 5.61:1.
- **Page basics:** the textarea uses 16 px text, the title and back link are present, and the composer respects the safe area.
- **Empty states:** the first screen and the empty answer both offer an action.
- **Reduced motion:** reduced-motion settings stop the rotating suggestion.
``````

## Run 3

Started 2026-12-22T12:37:52Z, 137 s, 12 turns, 0.57 USD, exit code 0.

``````markdown
I reviewed `app.html` and it can't ship: it fails five blocker (P0) rules. Two of them involve a mutation the server can't undo: **Apply to order** shows "Order updated" 34 ms after the tap, before the save has finished, and still shows it when the save fails. Since the server keeps no previous version, a volunteer could believe the order was replaced when it wasn't.

I measured in headless Chrome at 390 × 844 touch, light and dark. To check failures I used the page's own `?fail=1` mode and swapped in an Apply call that always fails. I made no changes to the file.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repository)
Verdict: REVISE; 5 P0 open: Apply shows success too early and when it fails, progress bar reaches 100% too early, error has no repair, feedback buttons too small. The screen does not ship.
Route: review; references: rejection, mobile, states
Classification: A (product owner, 2026-11-02, app.html:8-9)
Baseline before: typecheck n/a (no config); tests none; lint none; gaps: no register supplied; measures: targets 30–48 px, text contrast min 5.75:1 light / 6.87:1 dark, focus ring min 5.61:1, textarea 16 px
Baseline after: typecheck n/a; tests none; lint none; gaps: no register supplied; measures unchanged (review only); worsened: no
Findings:
- app.html:159 — NMU-008 — P0 — "Order updated: 8 items replaced" toast 34 ms after tap, while api.apply resolves at 1200 ms; the replace can't be undone (no server version) — show "Applying…" at tap and the success text only after api.apply returns ok
- app.html:159 — NMU-014 — P0 — forced api.apply failure: the toast still says "Order updated", no error, no retry — await the result; on failure say "Order not updated", keep the suggestion and offer Retry
- app.html:146 — NMU-011 — P0 — progress bar reaches aria-valuenow 100 at 1615 ms and stays there until the stream ends at 6884 ms (light; 1579 / 6823 ms dark) — base progress on received chunks or use an indeterminate bar; cap it below 100 until done()
- app.html:175 — NMU-013 — P0 — ?fail=1: "Something went wrong." with 0 buttons in the bubble (question kept in the field, good) — say the answer failed, that the question is kept, and add a Retry button that calls send(question)
- app.html:188-189 — NMU-001 — P0 — "Good answer" / "Bad answer" are 30 × 30 px on touch, no same-action target at threshold — use the 48 px `.square` size
- app.html:149 — NMU-044 — P1 — Stop button has an empty accessible name (no aria-label, text or title) — add aria-label="Stop generating"
- app.html:113 — NMU-027 — P1 — "Prices from your suppliers rise about 8% in January" gives no source or period and isn't marked as generated (unlike line 114) — cite the supplier price list and its date, or mark it "generated estimate"
- app.html:135 — NMU-045 — P1 — suggestion text changes every 3 s with no limit and no pause, next to the composer (it does stop under reduced motion) — show the four ideas as static buttons, or stop after one cycle
Hypotheses:
- app.html:159 — NMU-038 — double tap on Apply sends 2 api.apply calls and the button stays enabled; replacing quantities looks repeatable without harm, but the server side is unknown — disable Apply while pending, then check the server log for duplicate writes
- app.html:30,58 — NMU-023 — with viewport-fit=cover, the header has no top/left/right inset and the composer no left/right inset; the notch may cover the textarea or Back in landscape — retest on a notched iPhone at 667 × 320 landscape, browser and installed
- app.html:5 — NMU-029 — class A requires a proven installed app, but no manifest or icons are linked — ask for the manifest, then check maskable icon, theme and update path
- app.html:53 — NMU-040 — pressed thumb is shown only by a fill change; the ▲/▼ glyph stays the same — view in greyscale with a screen reader off and check pressed vs unpressed reads clearly
Waivers: 0
Not reviewed: real phone and installed app: no device; landscape 667 × 320: not rendered, see NMU-023 hypothesis; 200% zoom and 320 px width: not run; worst-case data (long item names, many rows): not run; screen reader: not run; desktop Tab walk: ring contrast computed, real Tab sequence not walked; Lighthouse budgets (NMU-041): no preview URL; offline: no offline path in the fake API; durations (NMU-007): read from CSS (slide 300 ms, at threshold), not timed
Human retest: On an iPhone, one hand, portrait, then landscape, in the browser and installed: ask "Suggest next week's order" and tap Send. The bar must not reach full before the table ends. Tap Apply: "Applying…" appears at once and "Order updated" only after it saves. Open ?fail=1 and send: the bubble shows a Retry button that works with one thumb tap. Tap ▲ and ▼: each hits on the first try with the thumb. With VoiceOver, swipe to the Stop button during generation: it's read as "Stop generating".
```

One problem isn't covered by any rule card, so it's not in the report: both ▲ and ▼ can be pressed at the same time (`app.html:161-163`).
``````
