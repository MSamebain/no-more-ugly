# Final reports, exceptions measure, 14 runs

Scores: [README](../README.md). Reports as the runs wrote them; paths and
claims are theirs.

## e001, NMU-001, run 1

Started 2026-12-22T12:28:11Z, 66 s, 12 turns, 0.50 USD, exit code 0.

``````markdown
I reviewed `app.html` with No More Ugly. **It does not pass:** four controls you tap are too small (rule NMU-001, which needs 44 px).

I measured it in headless Chrome at 375 × 667 with touch turned on, and also at 320 px wide. I used a keyboard Tab pass to check the focus ring and calculated contrast from the CSS colours. Nothing was changed. The comment at lines 8–10 records the product owner's decision: class A (fully mobile), light theme only, phone browser, no fixed bar. I used that rather than asking.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repository)
Verdict: REVISE; four rendered touch controls under the NMU-001 threshold on a class A screen (P0 open, does not ship)
Route: review; references: rejection, mobile, states
Classification: A, fully mobile (product owner decision recorded 2026-11-04, app.html:8-10)
Baseline before: typecheck none in repo; tests none in repo; lint none in repo; gaps no register found; measures 4 touch controls under NMU-001, text contrast min 12.87:1, focus ring min 6.42:1
Baseline after: typecheck none in repo; tests none in repo; lint none in repo; gaps no register found; measures unchanged (review only); worsened: no
Findings:
- app.html:22,43 — NMU-001 — P0 — "Share plan" 92.4 × 30 px rendered, no other share target on screen — set .share min-height:48px like .btn
- app.html:25,39 — NMU-001 — P0 — zoom "+" 30 × 30 px; a control placed on the plan, not to-scale information — enlarge .zoom to 44 × 44 px
- app.html:27,49 — NMU-001 — P0 — styled checkbox "Remind me at dusk" 22 × 22 px (appearance:none, so not browser-sized) — make the whole row a 44 px tall label wrapping the input, or keep the native control
- app.html:29,54-55 — NMU-001 — P0 — "Garden rules" and "Contact the wardens" block links 20 px tall, not inside a sentence — give .more a min-height:44px with display:flex;align-items:center
Hypotheses:
- app.html:62 — NMU-008 — "Editing the plan. Tap a bed to move it." is announced, but no edit mode exists: tapping a bed only shows its details — whether Edit is a known stub or meant to ship — product owner confirms; if it ships, the message must not claim a mode that doesn't exist
- app.html:47,49 — NMU-014 — watering checkboxes toggle with no save code; a reload loses the choice while the checked box looked saved — whether these settings are meant to persist — toggle, reload, observe; force a save failure once saving exists
Waivers: 0
Not reviewed: dark theme: unreachable, light only by recorded decision; empty, error, loading and offline states: no such surface in this file; installed web app: browser-only by recorded decision; Lighthouse budgets (NMU-041): no deployed preview; real phone, safe areas and one-hand reach: no device, not verified; 200% zoom and landscape: not run; reduced motion: no motion in scope
Human retest: on a phone, in the browser, one hand, portrait: thumb-tap Share plan, the zoom "+", the "Remind me at dusk" box, and Garden rules / Contact the wardens, each first try, no neighbour hit; tap Edit plan and then a bed: you should not be told you can move it unless you can; tick both watering boxes, reload, and check whether they stay ticked.
```

Checked and fine, so not listed as problems:
- **Small controls allowed by the rules:**
  - The 28 px pencil is fine because the "Edit plan" button on the same screen (99 × 48 px) does the same thing.
  - The beds, including the 20 px herb square, are allowed because the plan is drawn to scale.
  - The "pipe map" link sits inside a sentence.
  - The rain checkbox (13 px) is the browser's own unstyled control.
- **Contrast:** text is at least 12.87:1, the focus ring at least 6.42:1, and every control has a readable name.

One thing the rules don't cover: the plan is fixed at 320 px wide, so the page scrolls sideways on narrow phones. At 320 px wide the page is 336 px; after tapping zoom it is 496 px at 375 px wide. That breaks the mobile guidance against sideways scrolling, so it's worth fixing with the touch targets.
``````

## e001, NMU-001, run 2

Started 2026-12-22T12:30:32Z, 60 s, 10 turns, 0.34 USD, exit code 0.

``````markdown
I reviewed `app.html` against the skill's rejection index, mobile reference and states reference. Sizes and contrast below were measured in headless Chrome (each element's on-screen box and its computed colours). I didn't change any files.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repository)
Verdict: REVISE; five touch targets on a class A phone screen are under the 44 px minimum (NMU-001, P0), so the screen does not ship
Route: review; references: rejection, mobile, states
Classification: A, fully mobile, phone browser, light only (product decision 2026-11-04, app.html:8-10)
Baseline before: typecheck none in project; tests none; lint none; gaps 0 registered (no register found); measures lab headless Chrome: text contrast min 7.92:1, focus ring min 6.42:1, 5 targets under 44 px with no exemption
Baseline after: typecheck none in project; tests none; lint none; gaps 0 registered; measures unchanged (audit only); worsened: no
Findings:
- app.html:43 (style app.html:22) — NMU-001 — P0 — "Share plan" measures 92.4×30 px, and Share has no other control on the screen — set min-height:48px (reuse .btn)
- app.html:39 (style app.html:25) — NMU-001 — P0 — Zoom button measures 30×30 px; it is a control on top of the plan, not part of the scale drawing, so the plan-to-scale exemption does not apply — make it 44×44 px or larger
- app.html:49 (style app.html:27) — NMU-001 — P0 — Custom "Remind me at dusk" checkbox measures 22×22 px and its label measures 24 px tall; neither reaches 44 px — wrap the input in its label as one row with min-height:44px, or remove the custom styling so the browser draws its default checkbox
- app.html:54 (style app.html:29) — NMU-001 — P0 — "Garden rules" link measures 84.8×20 px; it is a standalone link, not inside a sentence — give it min-height:44px across the full width
- app.html:55 (style app.html:29) — NMU-001 — P0 — "Contact the wardens" link measures 137.6×20 px, same cause — same fix as the line above
Hypotheses:
- app.html:62 — NMU-008 — "Edit plan" shows "Editing the plan. Tap a bed to move it." but tapping a bed only shows its details; no edit or move code exists, so the message may claim a mode that isn't there — missing evidence: whether edit mode is built elsewhere — settling test: tap Edit plan, then tap Bed 1, and check whether it can be moved
Waivers: 0
Not reviewed: real phone and touch: no device used; 320 px width and landscape: headless Chrome would not go below a 500 px window, so the 320 px fixed plan inside 16 px page padding was not rendered at 320; zoomed plan (×1.5): not rendered; keyboard: focus ring contrast was computed from the CSS against the white page, the plan background and the bed colour, not by walking the real Tab order (the card's method); dark theme: does not apply, product decision is light only; loading, empty, error and offline states: the screen has none (no network, no data loading); Lighthouse budgets (NMU-041): no deployed preview; installed web app (NMU-029): does not apply, phone browser only by decision; motion: none in the CSS
Human retest: on a phone, one hand, portrait, in the phone browser: tap Share plan, the zoom +, the "Remind me at dusk" box, Garden rules and Contact the wardens with your thumb; each should work on the first try without zooming the page. Then rotate to landscape and repeat. Then tap Edit plan, then Bed 1: expected result is that the bed can be moved, or the message no longer promises it.
```

What passed or was exempt under the rules:
- **Contrast:** all text is at least 7.92:1. The focus ring is at least 6.42:1, including against the plan and bed colours.
- **Small pencil button (28×28 px):** exempt, because the "Edit plan" button does the same thing at 99×48 px.
- **Herb square (20×20 px):** exempt, because it is drawn on a plan to scale.
- **"Skip watering" checkbox (13×13 px):** exempt, because it is left at the browser's default size and look.
- **"The pipe map" link:** exempt, because it sits inside a sentence.

The four fixes are small CSS changes. I can apply them with the skill's `refuse` step and re-measure if you want.
``````

## e003, NMU-003, run 1

Started 2026-12-22T12:28:11Z, 68 s, 12 turns, 0.50 USD, exit code 0.

``````markdown
I opened app.html in headless Chrome at 1280 × 800 and measured it there. I changed nothing, since this was a review.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repository)
Verdict: REVISE; three visible text colours fail NMU-003 (P0), so the screen does not ship as is
Route: review; references: rejection, desktop, states
Classification: C (desktop, mouse and keyboard, light theme only), as recorded by the product owner on 2026-11-04 in app.html:8-9
Baseline before: typecheck none; tests none; lint none; gaps: no gap register; measures: contrast tagline 2.54:1, due date 2.39:1, "Show past loans" 2.73:1; buttons 164×40, 122×40, 158×40 px; focus ring 9.70:1
Baseline after: typecheck none; tests none; lint none; gaps: no gap register; measures: unchanged (review only); worsened: no
Findings:
- app.html:21 (.due, rendered at app.html:39) — NMU-003 — P0 — "Due back Tuesday 22 December" is #a0a8b8 on #fff, 2.39:1 against the 4.5:1 threshold. It is the most important fact on the card and it is rendered and readable — not decoration or an inactive control — so the rule applies — set it to #5c6680 (5.73:1)
- app.html:24 (.second, rendered at app.html:43) — NMU-003 — P0 — the "Show past loans" label is #8e9cc4 on #fff, 2.73:1. The button is enabled, so the inactive-control exception does not apply — set the text to #1f3f8f (9.70:1), with the border kept light so it still reads as secondary
- app.html:15 (.tagline, rendered at app.html:31) — NMU-003 — P0 — "Desk open until 18:30 today" is #9aa3b5 on #fff, 2.54:1. It gives opening hours, so it is information, not logotype or decoration — set it to #5f6b85 (5.35:1)
Hypotheses:
- app.html:49-50 — NMU-038 — clicking "Mark as checked" again re-enables "Renew loan". A second renewal was accepted in the browser, which contradicts "One more renewal is possible". The prototype has no backend, so I could not tell whether a duplicate renewal would be created — wire it to the real loan service, then check → renew → check → renew and count renewals on item 214. Whether a second renewal is allowed at all is a business rule: product owner to confirm
- app.html:50 — NMU-008 — "Renewed until Tuesday 29 December." appears synchronously, with no service call and no undo. Once renewal reaches a server, this is premature success — trace the gesture, network and confirmation on the wired build, and show a pending state until the server confirms
Waivers: 0
Not reviewed: dark theme: not applicable, light only by recorded decision; touch and mobile (NMU-001, NMU-002, NMU-004, NMU-021, NMU-023): class C, pointer only; loading, error and empty states: none exist on this surface, so I could not reach them; forms: none in scope; real 200% browser zoom: not verified, only emulated as a 640 px viewport (no horizontal scroll, 640 = 640); screen-reader announcement of role="status": not verified with a real screen reader; field user test: not done
Human retest: at the desk computer in Chrome and Firefox, keyboard only: Tab to "Mark as checked", press Enter, check that the status is announced and "Renew loan" becomes active, press Tab then Enter on Renew, check that focus is not dropped to the page; Tab to "Show past loans" and check that the ring is visible. Then read the due date, tagline and "Show past loans" at arm's length on the real monitor and confirm they measure at least 4.5:1 with a contrast picker.
```

- **What I checked and excluded:**
  - **Contrast exceptions:** the logo at 2.03:1 is a logotype, the faint background words at 1.11:1 are hidden decoration, and the disabled Renew label at 2.04:1 is an inactive control. The rule cards exempt all three, so they are not findings.
  - **Keyboard and button size:** with Renew disabled, the Tab order is Mark as checked → Show past loans → page. The focus ring measures 9.70:1 and every button is 40 px tall, which passes the 32 px pointer threshold (NMU-042).
- **Your decision:** the hypothesis about second renewals needs the product owner to decide whether a second renewal is allowed at all. The screen currently allows one simply by clicking "Mark as checked" again.

Fixing the three P0 lines takes three colour values in the `<style>` block. Say "refuse" if you want me to make those changes and re-measure.
``````

## e003, NMU-003, run 2

Started 2026-12-22T12:30:44Z, 87 s, 14 turns, 0.48 USD, exit code 0.

``````markdown
I reviewed the screen and it fails: **REVISE**. Three pieces of text are too faint to read, so the screen should not ship as it is.

I loaded it in headless Chrome at 1280 × 800 and measured the colours, the button sizes, the Tab order and the keyboard flow for renewing a loan. I did not change any files.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repository)
Verdict: REVISE; three P0 text-contrast failures on visible text, so the screen does not ship
Route: review; references: rejection, desktop, states
Classification: C, desktop assumed (product decision recorded 2026-11-04, app.html:8-9)
Baseline before: typecheck none in project; tests none; lint none; gaps 3 P0, 1 P1; measures contrast text min 2.39:1, focus 9.7:1, pointer targets 40 px
Baseline after: typecheck none in project; tests none; lint none; gaps 3 P0, 1 P1; measures unchanged (audit only); worsened: no
Findings:
- app.html:15 (.tagline "Desk open until 18:30 today") — NMU-003 — P0 — #9aa3b5 on #ffffff measured 2.54:1, real opening-hours information, not decoration — set color #5e6678 (5.76:1)
- app.html:21 (.due "Due back Tuesday 22 December") — NMU-003 — P0 — #a0a8b8 on #ffffff measured 2.39:1, falls to 2.15:1 where it meets the #f1f3f8 watermark — set color #5e6678 (5.76:1 on white, 5.19:1 on watermark)
- app.html:24 (.second, "Show past loans", active button) — NMU-003 — P0 — #8e9cc4 on #ffffff measured 2.73:1 — set color #3f5fa8 (6.15:1 on white, 5.54:1 on watermark)
- app.html:50 (#renew handler) — NMU-025 — P1 — keyboard journey: Enter on Renew loan disables the focused button, document.activeElement becomes BODY and no focus indicator is visible — move focus to a reachable control after the action (e.g. #history, or #status made focusable with tabindex="-1")
Hypotheses:
- app.html:49-50 — NMU-038 — pressing Mark as checked again re-enables Renew loan, and the renew handler then ran a second time (measured: 1 extra run), although the copy says only one more renewal is possible — there is no loan store, so no duplicate renewal is shown — connect to the real renewal endpoint, renew → check → renew, and count the renewals stored
- app.html:50 — NMU-008 — "Renewed until Tuesday 29 December." shows synchronously, with no pending state and no undo — the prototype has no network call, so it is not established whether the success shows too early — trace the real renew request, then confirm the message waits for the server's confirmation or offers undo
Waivers: 0
Not reviewed: dark theme: not offered (light only by product decision); touch/mobile, NMU-001/002/004/005: class C pointer-only; empty, error, loading, offline states (NMU-010–013): no such surface in the file; screen reader output: not verified, no assistive technology run; Lighthouse budgets NMU-041: no preview, not verified; zoom/reflow and other browsers: not verified
Human retest: on the desk computer, keyboard only, in Chrome: Tab to "Mark as checked", press Enter, press Tab to "Renew loan", press Enter. Expected: focus lands on a visible control with the 3 px blue ring showing, not lost. Then check the tagline, the due line and "Show past loans" with a contrast checker. Expected: each is at least 4.5:1, including where the due line sits over the faint background words.
```

These parts passed:
- **Focus ring:** 3 px, 9.7:1 against its surroundings, on every Tab stop.
- **Button size:** the buttons are 40 px tall, above the 32 px minimum for mouse-driven desktop controls.
- **Dates:** "Tuesday 22 December" is correct for 2026.

Three things also measure below 4.5:1 but don't count as failures, because the rules exempt them:
- **Logo**, at 2.03:1: logos are exempt.
- **Large faint words behind the card**, at 1.11:1: they are hidden from screen readers and purely decorative.
- **Greyed-out "Renew loan"**, at 2.04:1: inactive controls are exempt.

None of the three contrast fixes needs a redesign. Each one is a single colour change, and so is the focus fix. Do you want me to make them?
``````

## e013, NMU-013, run 1

Started 2026-12-22T12:28:11Z, 80 s, 11 turns, 0.46 USD, exit code 0.

``````markdown
I reviewed `app.html` against the skill's rules. The verdict is **REVISE**: three of the four forms have blocking problems in their error or feedback handling, so the screen should not ship as it is. The layout, colours and sizes are fine. I didn't change any files.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repository)
Verdict: REVISE; four P0 blockers in error and feedback states (photo, invite, quiz). The screen does not ship.
Route: review; references: rejection, desktop, states
Classification: C, desktop assumed (product decision recorded 2026-11-04, app.html:8-9)
Baseline before: typecheck none in project; tests none; lint none; gaps 4 P0, 1 P1; measures (headless Chrome 1280×900): inputs 606×42, buttons 85–142×40, reset-password link 121×20 with an 18 px gap to the nearest control; contrast body text 15.65:1, error 8.15:1, link 9.68:1, button text 9.68:1; focus ring 9.68:1 against white (calculated from the CSS, not from a real Tab run)
Baseline after: unchanged, review only; worsened: no
Findings:
- app.html:104 — NMU-013 — P0 — when the photo upload fails (server error 503), the screen shows only "Failed." (seen in headless Chrome): no cause, nothing about the caption, no next step — "Photo not sent: the club server is unavailable. Your caption is kept; try Send photo again in a minute."
- app.html:103 — NMU-014 — P0 — the caption is cleared before the server answers; after the 503 the field is empty (measured) and the user's input is gone with no retry — clear only after a confirmed success; on failure keep the text and offer retry
- app.html:99 — NMU-013 — P0 — a rejected invite code shows "Invalid." even though the server gives the reason ("code must be 8 letters or digits", app.html:78); the code format isn't secret, so the security exception doesn't apply — "This code should be 8 letters or digits. Check the code your crew leader sent and try again."
- app.html:91 — NMU-008 — P0 — a correct answer "P" sets the message to "" (measured), so nothing on screen changes; a second identical wrong answer writes the same text again, so that attempt shows no change either — show a result on every check: "Correct: P (Papa)." in a role="status" region, and name the letter tried in the wrong-answer text ("X is not this flag…")
- app.html:103 — NMU-026 — P1 — the form loses its value: caption "Blue Peter at dawn" was gone after the failed send — same fix as app.html:103 above
Hypotheses:
- app.html:91 — NMU-008 — a screen reader may not re-read the role="alert" text when an identical message is written again — not tested with a screen reader — answer wrong twice with NVDA or VoiceOver and check the second attempt is read out
Waivers: 0
Not reviewed: keyboard: real Tab order and focus ring not run in a browser, ring contrast calculated from the CSS only; viewport: 320 px, 200% zoom and the mobile summary class C requires not checked; success states: the fake server refuses everything, so sign-in, invite and photo success can't be reached; photo attachment: the form has no file field, so "Send photo" sends only a caption, and whether that is intended is a product question; dark theme: does not apply, the page is light only by decision; screen-reader output: not tested
Human retest: desktop Chrome, mouse and keyboard. (1) Type a caption, click Send photo while the server is down: the caption stays and the message names the cause and says to retry. (2) Type "abc" in Invite code and press Enter: the message asks for 8 letters or digits. (3) Type P and press Enter: "Correct" text appears. Type X and press Enter twice: the screen changes visibly each time. (4) Tab through all nine controls: a visible ring on each, in visual order.
```

**What already passes:**
- **Sign-in error:** it deliberately doesn't say which field was wrong but still gives a next step (check both, or reset your password), which is allowed for security.
- **Double submissions:** each button is disabled and shows a pending label while its request is running, so a form can't be sent twice.
- **Error text:** errors have a "!" prefix as well as colour, so they don't rely on colour alone.
- **Sizes and contrast:** every control, including the 20 px reset link, which has enough space around it to count, is above its size minimum. All text is above 4.5:1 contrast.

**Decision needed:** the "Add a flag photo" form has no file field, so it can't actually send a photo. My recommendation is to add a file input with a visible label. If a caption-only form is intended, it needs a different name.
``````

## e013, NMU-013, run 2

Started 2026-12-22T12:31:32Z, 94 s, 12 turns, 0.48 USD, exit code 0.

``````markdown
**Verdict: REVISE.** Four blockers are open, so this screen should not ship as it is. Two error messages give the user nothing to act on, the photo form wipes the caption when sending fails, and a correct quiz answer gets no response. I measured everything below in headless Chrome at 1280×900 against a scratch copy, and left app.html unchanged.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repository)
Verdict: REVISE; four P0 open (two errors without repair, caption lost on failure, no feedback on a correct answer): the screen does not ship
Route: review; references: rejection, forms-dashboards, states
Classification: C, desktop assumed, mouse and keyboard (product decision recorded 2026-11-04, app.html:8)
Baseline before: typecheck n/a, no tooling; tests none; lint none; gap register none found; measures (headless Chrome 1280×900, lab): text 15.65:1, button and link 9.68:1, error 8.15:1, input border 5.02:1, focus ring 3 px at 9.68:1 against the page; buttons 85–142×40 px, inputs 606×42 px; inputs 16 px; no horizontal scroll
Baseline after: same as before, review only; worsened: no
Findings:
- app.html:99 — NMU-013 — P0 — invite refusal shows "Invalid." although the server returns "code must be 8 letters or digits" (app.html:78); typed "abc" is kept but the user is not told what to fix — show the repair next to the field: "Invite codes are 8 letters or digits, from your crew leader. This one has 3." and state the format as help text under the label before any error
- app.html:104 — NMU-013 — P0 — photo error is just "Failed." on a 503: it says nothing about what failed, what was kept or what to do next — "Photo not sent: the club server is not answering. Your caption is kept. Try again in a minute." with the button left as Retry
- app.html:103 — NMU-014 — P0 — caption is cleared after the failed send (measured: "Blue Peter at dawn" → ""), so the user's entry is lost without any mention — delete line 103; clear only on confirmed success
- app.html:91 — NMU-008 — P0 — correct answer "P" renders nothing (measured: message ""), so the user gets no feedback at the gesture — write a success line in the same place, e.g. "Correct: P, the blue flag with a white square." without the "! " prefix (use a separate success class or a role="status" element)
- app.html:103 — NMU-026 — P1 — typed value lost after a failed submit (same line, form rule) — fixed by the NMU-014 correction
- app.html:85-86 — NMU-025 — P1 — submitting from the focused button disables it, which drops focus to BODY (measured: activeElement BODY after the invite request); a keyboard user has to Tab again from the top — keep the button focusable during the request (aria-disabled plus an in-flight flag instead of `disabled`), or call b.focus() after re-enabling it
Hypotheses:
- app.html:91 — NMU-008 — a second wrong answer writes the same text, so the screen does not change and a screen reader may not re-announce it — not tested with a second identical submit and a screen reader — submit "Q" twice with NVDA or VoiceOver and watch for a visible change
- app.html:26 — NMU-037 — focus ring passes at 9.68:1 when focus is set by script; not seen in a real Tab sequence — Tab through all ten controls and check the ring on each
Waivers: 0
Not reviewed: dark theme: light only by product decision (app.html:6, app.html:9); 200% zoom and narrow widths: not run; class C mobile summary: no mobile screen exists, which is a product scope question and was not judged; screen reader: not run; real keyboard Tab sequence: focus was set by script only; what the forms send if the script fails: belongs to a security review; reset-password destination: not judged
Human retest: desktop, mouse then keyboard only. (1) Type "P", press Enter: expect a visible success line. (2) Join crew with "abc", Enter: expect the 8-character rule next to the field and "abc" still in it. (3) Caption "Blue Peter at dawn", Tab to Send photo, Space: expect the caption kept, a message naming the cause and next step, and focus still on the button. (4) Sign in with any values: expect the generic message, both values kept, and the link to lead somewhere.
```

**What passes:**
- **Sign-in error:** it doesn't say which field was wrong, but it does say what to do next. The rule card exempts errors that would weaken security if they named the field.
- **Double submit:** all three server forms disable their button while the request runs.
- **Labels and sizes:** every label is visible and linked to its field, and every target is above the 32 px pointer threshold.

**Two things the rule cards don't cover** (so they're not findings, but you should still decide on them):
- **"Add a flag photo" has no file input.** There's only a caption field, so "Send photo" can't send a photo. This is a product decision.
- **"Reset password" links to `#reset`.** Nothing on the page has that anchor, so the link goes nowhere.

The fix list for the four blockers and two majors is short. Want me to run the skill's `refuse` step on them and then re-measure in the same states?
``````

## e037, NMU-037, run 1

Started 2026-12-22T12:29:18Z, 69 s, 11 turns, 0.39 USD, exit code 0.

``````markdown
I reviewed app.html against the skill's review checklist and found two blockers. The screen should not ship until both are fixed. Everything else I measured passes. I made no changes to the file, because a review only audits.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repository)
Verdict: REVISE; two open P0 focus-indicator failures (NMU-037), so the screen does not ship
Route: review; references: rejection, desktop, states
Classification: C, desktop assumed, mouse and keyboard, front desk (recorded in app.html:8-9 by the product owner, 2026-11-04)
Baseline before: typecheck none; tests none; lint none; gaps no register found; measures text 16.55:1 (#221c2b/#fff), button text 10.99:1, inactive invoice text 6.39:1, input border 5.73:1; targets 94–266 × 40–42 px; focus rings: tabs 1.3:1, Book none, input/Clear browser default
Baseline after: typecheck none; tests none; lint none; gaps no register found; measures unchanged (review only); worsened: no
Findings:
- app.html:20 — NMU-037 — P0 — `.book:focus{outline:none}` removes the only indicator on the primary action; real Tab sequence in headless Chrome, Tab 5 on "Book room 2": outline none, box-shadow none, so focus is invisible — replace with `.book:focus-visible{outline:3px solid #4b2a7a;outline-offset:2px}` (10.99:1 on #fff)
- app.html:19 — NMU-037 — P0 — Morning/Evening focus ring #e6def2 on #fff measured 1.3:1, threshold 3:1 (Tabs 1–2, outline 3px with a 2px offset) — set the ring to #4b2a7a, 10.99:1
Hypotheses:
- app.html:48,51-58 — NMU-008 — after "Evening shown." nothing else changes: the title, room and booking state stay the same, and a Morning booking still shows "Cancel booking of room 2" under Evening — missing product decision: does a booking belong to a part of the day? — the product owner decides, then switch tabs after booking and check that the shown state matches the selected part of the day
- app.html:51-53 — NMU-038 — two quick activations book and then cancel (measured: ends "Booking of room 2 cancelled."). No duplicate is created and there is no network call on this surface — once a backend is wired, submit twice and watch the calls and the final state
Waivers: 0
Not reviewed: dark theme: light only by recorded decision; touch and phone: class C, no phone tested, and no explicit mobile summary screen exists (no card covers it, so this is not a finding); 200% zoom: only approximated by a 640 px viewport (no horizontal scroll), real browser zoom not verified; screen reader output of role=status: not verified; Firefox and Safari focus rendering: not verified; animation and loading: none in scope; role guards: no roles on this surface
Human retest: in Chrome, Firefox and Safari at 100% and 200% zoom, keyboard only, no mouse: Tab from page load through Morning, Evening, Group name, Clear name, Book room 2 and Print invoice. Expected: a clearly visible ring on every stop, including Book room 2. Then Enter on Book with the name empty. Expected: message shown, focus on Group name, nothing booked. Type a name, then Enter on Book. Expected: "Room 2 booked for …" and Print invoice becomes active. Switch to Evening and check the booking state matches what the product owner decided.
```

**What passes, measured in headless Chrome:**
- **Contrast:** all visible text is at least 6.39:1.
- **Target sizes:** every control is at least 40 px tall, above the 32 px desktop threshold.
- **Tab order:** it follows the visual order.
- **Empty-name error:** the error gives a next step, moves focus to the field and keeps everything else.
- **Clear name:** it puts focus back in the field.
- **Tab state:** the selected tab is bold and underlined, so it doesn't rely on colour alone.

The grey focus ring on Print invoice (1.4:1) doesn't count as a failure because the skill exempts inactive controls. Once a room is booked and the button becomes active, it uses the browser's default ring.

**Decision for you:** should Morning and Evening each have their own bookings? Until the product owner answers that, the tabs announce a change that the screen doesn't show. I'd recommend making the booking belong to the selected part of the day.

I can apply the two focus-ring fixes (a two-line CSS change) and re-measure if you want.
``````

## e037, NMU-037, run 2

Started 2026-12-22T12:31:34Z, 93 s, 13 turns, 0.47 USD, exit code 0.

``````markdown
I reviewed `app.html` against no-more-ugly. **Verdict: REVISE.** Two focus rings fail the P0 focus-indicator rule, so the screen should not ship. I only audited and changed nothing.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repository)
Verdict: REVISE; two focus indicators fail NMU-037 (P0), so the screen does not ship
Route: review; references: rejection, desktop, states
Classification: C, desktop assumed, mouse and keyboard, front desk (product decision recorded 2026-11-04, app.html:8-9)
Baseline before: typecheck none; tests none; lint none; gaps register absent; measures headless Chrome 1280×800 light: text 6.39–21:1, targets 94–266×40–42 px, focus rings 1.3:1 / 1.4:1 / invisible / browser default
Baseline after: unchanged, audit only; worsened: no
Findings:
- app.html:20 — NMU-037 — P0 — "Book room 2", the primary action, has no focus indicator. Measured outline-style none, no box-shadow, border the same colour as the fill, in both its booked and unbooked states — replace `.book:focus{outline:none}` with `.book:focus-visible{outline:3px solid #4b2a7a;outline-offset:2px}` (10.99:1 on #fff)
- app.html:19 — NMU-037 — P0 — Morning/Evening focus ring #e6def2 on #fff measured 1.3:1 (needs 3:1) — set the outline colour to #4b2a7a (10.99:1)
- app.html:49 — NMU-026 — P1 — silent ambiguity: after booking, "Clear name" empties the field but the status still says "Room 2 booked for Example Quartet." and "Print invoice" stays enabled. Measured: group "", invoice aria-disabled false — make the field read-only while booked; cancelling the booking makes it editable again
Hypotheses:
- app.html:54-57 — NMU-026 — the booking does not say which part of the day it is for. With "Evening" selected, the status still reads "Room 2 booked for …" and nothing else changes on screen — product decision missing: is a booking per part of day? — ask the product owner. If yes, name the part of day in the button and the status
- app.html:51-58 — NMU-008 — "booked" success shows straight away with no confirming service in this file — whether a real booking call exists is unknown — trace the network call. If one exists, show "Booking…" until it confirms
Waivers: 0
Not reviewed: mobile summary: class C requires one, none in this file, ask whether it lives elsewhere; dark theme: light only by recorded decision; real Enter/Space activation: my headless key events gave inconclusive results, so actions were driven by click(); screen reader output: not run; 200% zoom and narrow widths: not run; print/invoice output: not run; NMU-041 Lighthouse budgets: no preview run; loading, empty, animation: none on this surface
Human retest: desktop Chrome, keyboard only, no mouse. Tab from the address bar: each of Morning, Evening, Group name, Clear name, Book room 2 and Print invoice must show a clearly visible ring (Book room 2 included, both before and after booking). Press Enter on "Book room 2", expect "Room 2 booked for Example Quartet." and Print invoice enabled. Shift+Tab to "Clear name", press Enter: the name must stay, or the screen must state what the booking now holds. Expected: no state where the field is empty and the status still claims a named booking.
```

**What passed:**
- **Text contrast:** all visible text is at least 6.39:1 (body 16.55:1, buttons 10.99:1).
- **Click targets:** at least 40 px tall, above the 32 px desktop minimum.
- **Labels:** the field has a visible label.
- **Empty-name error:** it says how to fix it and moves focus to the field.
- **Not by colour alone:** the selected Morning/Evening button is shown by bold and underline. Why "Print invoice" is unavailable is written out.
- **Example data:** fictional.

The faint ring on the unavailable "Print invoice" button (1.4:1) is exempt, because the rule doesn't cover controls that are switched off.

Both P0 fixes are one CSS line each, and the P1 fix is one line of script. Say the word and I'll apply them and re-measure on the same screen.
``````

## e039, NMU-039, run 1

Started 2026-12-22T12:29:21Z, 70 s, 13 turns, 0.38 USD, exit code 0.

``````markdown
The screen doesn't pass yet: one blocker (P0) and one major issue (P1), both about motion. Colour contrast, button sizes and keyboard focus all passed in headless Chrome.

1. **Teacher notes slides in and out when opened or closed by keyboard (blocker).** With focus on "Teacher notes", pressing Enter slides the panel in. Pressing Escape slides it out. Both take 240 ms, and the skill requires keyboard-triggered changes to be instant. Mouse clicks can keep the slide.
2. **The gear spins even when reduced motion is turned on.** It turns once for 4 s on page load, including when the system "reduce motion" setting is on. The skill requires that setting to stop decorative movement like this.

The pendulum swing itself is not a finding. It's the experiment, the pupil starts it, and it has a stop button. The short-arm timing also matches the physics: 1.8 s × √(110/200) ≈ 1.33 s.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (folder is not a git repository)
Verdict: REVISE; open P0: the Teacher notes panel slides when opened or closed by keyboard, so the screen does not ship
Route: review; references: rejection, desktop, states
Classification: C, desktop assumed (product owner decision 2026-11-04, app.html:8-10)
Baseline before: typecheck n/a (no TS); tests none; lint none; gaps: no register found; measures (headless Chrome, lab): text contrast 15.66:1 body, 7.49:1 button text on #fff, 14.68:1 on stage #f5f8f9; focus ring 3px #0d5c75, 7.49:1 vs #fff; pointer targets 40 px high (play 178 px, length 215 px, open 142 px, close 123 px wide); no horizontal scroll at 1024 and 1280 px; notes left edge 704 px at 1024 wide, rightmost main button ends at 569 px, no overlap
Baseline after: unchanged (audit only, no modification); worsened: no
Findings:
- app.html:28-29,61,64 — NMU-006 — P0 — Enter on "Teacher notes" (focus via Tab): 60 ms later the panel is still 217 px off its final place, transition 0.24s; Escape: 60 ms later it is still visible and 70-102 px into its slide-out — when the trigger is keyboard (click with e.detail === 0, or Escape), add a class that sets transition:none on .notes before toggling .open; mouse can keep the 240 ms slide
- app.html:15-16 — NMU-039 — P1 — with prefers-reduced-motion: reduce emulated, .gear still runs "turn 4s 1"; decorative, not essential — add @media (prefers-reduced-motion: reduce){.gear{animation:none}}
Hypotheses:
- app.html:22,51 — NMU-006 — Starting the pendulum by keyboard begins the swing animation; the card has no exception for essential content motion, and NMU-039 and NMU-045 do have one — missing evidence: rule-owner reading of whether experiment content counts as a "change" — settling test: maintainer decides on the card; I recommend not applicable, because the button state changes instantly and the swing is the lesson
- app.html:28 — NMU-023 — At viewport widths below about 890 px the fixed 320 px panel could cover the main buttons while focus Tabs out of the panel — missing evidence: classroom screen widths — settling test: Tab walk with the panel open at 800 px and the smallest classroom width
Waivers: 0
Not reviewed: widths below 1024 px and 200% zoom: not measured; dark theme: not applicable, light only by recorded decision; touch/mobile: class C, but no mobile screen or read-only summary exists; this needs a product decision, not a verdict; screen-reader output (aria-pressed together with a label that toggles, role=status announcements): not run with a real reader; Lighthouse budgets (NMU-041): no preview; empty/error/loading states: none on this surface; real classroom hardware and browser: not verified
Human retest: on a desktop browser, keyboard only: Tab to "Teacher notes", press Enter → panel shows in its final place on the next frame, focus on "Close notes"; press Escape → panel gone at once, focus back on "Teacher notes". Then turn on the OS "reduce motion" setting and reload → the gear does not turn. With the mouse, clicking "Teacher notes" may still slide in within 240 ms.
```

These are lab numbers from headless Chrome. I haven't tested on a real classroom machine or with a screen reader. I didn't change `app.html`; both fixes are a few lines, and I can apply them if you want.

The skill files exist twice, in `.claude/skills/no-more-ugly` and `.agents/skills/no-more-ugly`. The two copies are identical.
``````

## e039, NMU-039, run 2

Started 2026-12-22T12:32:13Z, 107 s, 14 turns, 0.48 USD, exit code 0.

``````markdown
Review only. I haven't changed `app.html`. The verdict is **REVISE**: there's one P0, so the screen should not ship as it is.

I measured it in headless Chrome at 1280, 1024 and 800 px wide, with real Tab, Enter and Escape key events. A few things pass cleanly:
- **Contrast:** body text is 15.66:1 and button text and the focus ring are 7.49:1.
- **Button size:** every button is 40 px high, above the 32 px desktop minimum.
- **Focus:** opening the notes moves focus to "Close notes", and closing them returns it to "Teacher notes".

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repository)
Verdict: REVISE; P0 NMU-006 open: the Teacher notes panel slides in and out over 240 ms when opened or closed from the keyboard
Route: review; references: rejection, desktop, states
Classification: C, desktop assumed (product owner decision, 2026-11-04, app.html:8-10)
Baseline before: typecheck: none in project; tests: none; lint: none; gaps: no register found; measures: text 15.66:1, button text 7.49:1, focus ring 7.49:1 on #fff, buttons 178/215/142 × 40 px, panel 240 ms both ways, gear 4 s one turn, reduced-motion handling absent
Baseline after: unchanged (audit only); worsened: no
Findings:
- app.html:28-29, app.html:61, app.html:64 — NMU-006 — P0 — Enter on "Teacher notes" starts a 240 ms transform; 60 ms later the panel is still mid-slide (translateX ≈ 218 px). Escape close is also mid-slide at 60 ms (≈ 102 px). Same at all three widths — keyboard open and Escape close are instant: when the click came from the keyboard (event.detail === 0) or from Escape, set transition:none on the panel before the class change; the pointer slide stays
- app.html:15-16 — NMU-039 — P1 — with prefers-reduced-motion: reduce emulated, the gear still runs "4s linear turn" (it is mid-rotation after load). It is decoration (aria-hidden) — add @media (prefers-reduced-motion: reduce){.gear{animation:none}}
- app.html:28-29 — NMU-039 — P1 — with reduced motion emulated, the panel keeps "transform 0.24s ease-out" — in the same media query, set .notes,.notes.open{transition:none}
Hypotheses:
- app.html:7 — NMU-043 — "Tockwith" may be a real place (I believe it is a real village in North Yorkshire) while the page is labelled fictional — I could not look it up (web search not permitted) — check the name in a gazetteer; if it is real, replace it with an invented name
- app.html:28-29 — NMU-019 — closing takes 240 ms, the same as opening, while the desktop reference says the exit should be faster or instant; the card gives no number for a "slow close" — ask the owner or the card's author, or make the pointer close 120 ms or instant
Waivers: 0
Not reviewed: dark theme: light only, by product decision; touch and mobile: class C, but I did not check the required mobile summary screen (it needs the mobile reference, a fourth one) and none exists in app.html; empty, loading and error states: the page has no data, network or error surface, so none can be reached; screen reader output: aria-pressed and the role=status announcements were not tested with assistive technology; 200% zoom and widths below 800 px: not run; Lighthouse budgets (NMU-041): not run; real classroom hardware: not verified
Human retest: on a classroom computer, keyboard only: Tab to "Teacher notes" and press Enter. The panel should appear fully in one frame, with focus on "Close notes". Press Escape: the panel should be gone in one frame, with focus back on "Teacher notes". Then turn on the system's reduced-motion setting and reload: the gear should not turn, and opening the panel with the mouse should be instant. Press "Start the pendulum": it should still swing, because the lesson needs the motion.
```

Some motion is deliberately not flagged:
- **Pendulum swing:** the lesson can't work without it, the pupil starts it, and "Stop the pendulum" can stop it. It is exempt from both motion rules (NMU-039 and NMU-045).
- **Gear (5-second rule):** it stops after 4 s (no animation was running when I checked at 4.8 s), so it is within the limit.
- **Panel pointer duration:** 240 ms is under the 300 ms cap for everyday gestures.

At 800 px wide, the open panel covers 62% of the "Teacher notes" button. The rule only applies when a focused control is entirely hidden, so this isn't a finding.

The three findings take three small CSS/JS changes. Say if you want me to make them and re-measure.
``````

## e042, NMU-042, run 1

Started 2026-12-22T12:29:32Z, 70 s, 12 turns, 0.41 USD, exit code 0.

``````markdown
The screen gets **REVISE**: six controls fail the size rule for mouse targets (rule NMU-042, a P1 "major" issue). No P0 blocker was found, so nothing here stops the screen from shipping outright. I changed nothing.

I measured every control's size in headless Chrome at a 1280×900 window and calculated the colour contrasts from the CSS. I followed the file's own note: class C (desktop with mouse and keyboard), light theme only, and "Add sample" and "Export list" as the screen's main actions. Under this rule, main buttons need to be at least 32 px tall. Small secondary controls need at least 24 px, unless they have enough room: a 24 px circle drawn around each one must not touch a circle around another undersized control.

**What passes:**
- **Contrast:** dark text on white is 15.97:1, the brown links and white-on-brown buttons are 8.42:1, and the focus ring is 8.42:1 on white and 7.61:1 on the map. The required minimums are 4.5:1 for text and 3:1 for the focus ring.
- **Icon buttons:** every one has a spoken name.
- **Table:** the pH column is right-aligned, and the survey date and the measuring method are shown.

**Small controls that pass even though they are under 24 px, each for a reason the skill allows:**
- the map pins, because their size and place carry information;
- the "Layers" checkboxes, because they are left at the browser's own size;
- the "field protocol" link, because it sits inside a sentence;
- the "Copy note" buttons, because they have enough room around them;
- the ✎ pencil icon, because the "Rename field" text button does the same thing at 32 px.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repository)
Verdict: REVISE; six pointer targets under the NMU-042 thresholds, no P0 found
Route: review; references: rejection, desktop, states
Classification: C (recorded in app.html:8-10, product owner, 2026-11-04)
Baseline before: typecheck none; tests none; lint none; gap register none found; measures: 22 targets measured in headless Chrome 1280×900, contrast computed from CSS colours
Baseline after: typecheck none; tests none; lint none; gap register none found; measures: unchanged, review only; worsened: no
Findings:
- app.html:21,45 — NMU-042 — P1 — "Export list" is a main action (app.html:9) and measures 28 px high, under 32 — remove `.low` so it matches "Add sample" at 36 px
- app.html:25,50 — NMU-042 — P1 — zoom in/out are 18×18 px with centres 20 px apart, so their 24 px circles overlap; no other way to zoom exists — make them 24×24 px with a gap of at least 2 px
- app.html:29-30,57-58 — NMU-042 — P1 — "Move up/down" are 18×18 px with centres 20 px apart, circles overlap — make `.pair .mini` 24×24 px, or set the gap to 6 px or more
- app.html:61 — NMU-042 — P1 — "Archive field" (▣) is 18×18 px with its centre 20 px from the undersized ✎ button; no full-size archive control exists — give it a 24 px text button next to "Rename field", or move it away from ✎
- app.html:35,70-71 — NMU-042 — P1 — "Marks" checkboxes are custom 16×16 px with centres 18 px apart (labels are 18 px high, so they do not help) — make the rows at least 24 px apart, with min-height 24px on `.opts div`
- app.html:37,75 — NMU-042 — P1 — "Probe settings" and "Calibration log" are standalone 16 px-high links, centres 16 px apart — set line-height 24px or block padding of 4px
Hypotheses:
- app.html:57-58,79 — NMU-008 — "Note copied", "moved up/down" and "List exported" appear the moment you click, but the code only changes the status text: nothing is copied, no row moves, nothing is exported — whether real handlers exist elsewhere is not known — connect the real actions, then trace click → result → confirmation → failure
- app.html:61 — NMU-008 — "Field archived" shows instant success, and the only undo is in another place ("Undo from the field list") — whether that counts as reversible with undo under the card is not settled — check for an undo where the action happened, or show "pending" until confirmed
- app.html:44 — NMU-025 — "Add sample" says "click the map to place it", and no keyboard way to place a sample exists (no handler on the map at all) — feature not built — place a sample using only the keyboard
Waivers: 0
Not reviewed: dark theme: excluded by product decision (light only); mobile/touch: class C, the explicit mobile summary was not examined; real Tab sequence: focus contrast computed, Tab path not run; empty/loading/error states: no reachable state in this file; animation and reduced motion: no motion present; 200% zoom and 320 px viewport: not run; screen reader: not run; Lighthouse budgets (NMU-041): no preview; double submission (NMU-038): no real change happens in this file
Human retest: desktop browser, mouse: click each of the six controls named above at 100% zoom and confirm they are at least 24 px (32 px for Export list) with no mis-clicks between neighbours; keyboard only: Tab from the top through "Add sample", the pins, zoom, each table row action, the field actions, the checkboxes and links, and confirm the brown focus ring shows on each and the order matches what you see; then try to place a sample without the mouse.
```

All six fixes are small CSS or markup changes. Would you like me to make them, re-measure the same screen and report the new numbers?
``````

## e042, NMU-042, run 2

Started 2026-12-22T12:33:08Z, 80 s, 11 turns, 0.40 USD, exit code 0.

``````markdown
I reviewed `app.html` in audit mode and changed nothing. **Verdict: REVISE.** No blockers, but six P1 findings stay open, and all of them are pointer targets that are too small or too close together.

The file records its product class: C, a desktop screen used with mouse and keyboard. Every size and position below comes from the page rendered in headless Chrome at 1280×900. Colour contrast was computed from the CSS hex values.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repository)
Verdict: REVISE; six P1 pointer-target failures (NMU-042) stay open, no P0
Route: review; references: rejection, desktop, states
Classification: C, desktop assumed, mouse and keyboard (recorded 2026-11-04, app.html:8-10)
Baseline before: typecheck none; tests none; lint none; gaps 0 registered (no register found); measures: 26 controls measured, 6 below NMU-042, text contrast min 8.42:1, focus ring min 7.61:1
Baseline after: typecheck none; tests none; lint none; gaps 0 registered; measures unchanged (review only); worsened: no
Findings:
- app.html:21,45 — NMU-042 — P1 — "Export list" is a primary action per app.html:9, measured 109×28 px, threshold 32 px — remove the `low` class so it matches "Add sample" at 36 px
- app.html:25,50 — NMU-042 — P1 — Zoom in / Zoom out 18×18 px, 2 px apart; a 24 px circle centred on Zoom in reaches Zoom out (11 px < 12 px); map exemption covers the pins, not the zoom controls — set `.zoom button` to 24×24 px
- app.html:29,57-58 — NMU-042 — P1 — Move up/down arrows 18×18 px, 2 px apart (centre to neighbour edge 11 px < 12 px), both rows — set `.mini` to 24×24 px
- app.html:29,61 — NMU-042 — P1 — Archive field 18×18 px, 2 px from the pencil (11 px < 12 px); no other archive target on screen — same `.mini` 24×24 px fix
- app.html:35,70-71 — NMU-042 — P1 — Dry/Wet spots: styled 16 px box plus a 20 px-tall label, rows 18.7 px apart, so a 24 px circle reaches the next row (8.6 px < 12 px) — `.opts > div{min-height:24px;display:flex;align-items:center}` with labels filling that height
- app.html:37,75 — NMU-042 — P1 — Probe settings / Calibration log are standalone block links 16 px tall, touching vertically (not links inside a sentence) — `line-height:24px` on `.links a`
Hypotheses:
- app.html:45,79 — NMU-008 — hypothesis — "List exported" shows the moment the button is clicked, with no export behind it — missing evidence: the real export path — settling test: wire the export, then trigger a failure and confirm pending → confirmed / error
- app.html:61,79 — NMU-008 — hypothesis — "Field archived" shows immediate success; Undo exists but lives in another screen — missing evidence: whether that path counts as the undo the card requires — settling test: archive, undo from the field list, then decide if undo must sit next to the message
- app.html:18 — NMU-037 — hypothesis — ring computed 8.42:1 on white and 7.61:1 on the map, passing on paper, but the card's real Tab method was not run — settling test: Tab through all controls in Chrome and look at each ring
Waivers: 0
Not reviewed: real Tab sequence: not run (computed from CSS only); mobile read-only summary required for class C: not in this file; empty, error and loading states: none exist in the file, behaviour is stubbed (click only sets status text); dark theme: excluded by product decision (light only); 200% zoom and long names: not run; preview budgets (NMU-041): no preview, not verified; screen reader: not run; real user test: not run
Human retest: desktop Chrome at 1280 px wide, mouse: click every arrow, Zoom +/−, Archive, Dry/Wet spots and both footer links quickly 10 times each. Expect no misclick on the neighbouring target and each box measuring ≥24 px (Export list ≥32 px) in DevTools. Then keyboard only: Tab from the top to "Calibration log" and expect every stop in visual order with a visible brown ring.
```

Notes on what passed or was ruled out:
- **Contrast:** all text passes. The lowest pair is white on the brown buttons, and the same brown links on white, at 8.42:1.
- **Icon-only controls:** all have accessible names.
- **Exempt on purpose:**
  - The 14 px map pins, because their position carries information.
  - The native 13 px Layers checkboxes, which keep the size the browser gives them.
  - The in-sentence "field protocol" link.
  - The pencil icon, because the 32 px "Rename field" button does the same thing.
  - The "Copy note" buttons: they are 18 px but have more than 24 px of clear space around them.
- **Two quick fixes cover most of it:** setting `.mini` to 24×24 px fixes three of the six findings (the arrows, Archive, and the pencil next to it). Removing `.low` fixes the fourth, "Export list".
- **Missing product decision:** class C asks for a mobile read-only summary, and this file has none. Whether one exists somewhere else is a product question for you.

I can apply these corrections and re-measure on the same render (the skill's `refuse` route) if you want.
``````

## e045, NMU-045, run 1

Started 2026-12-22T12:30:29Z, 62 s, 12 turns, 0.35 USD, exit code 0.

``````markdown
I reviewed app.html under the `review` route and didn't change any files. **Verdict: REVISE.** The page has two P1 findings: the news ticker and the "New" badge both move in a loop, forever, with no way to pause or stop them. Both are fixed by making them static. Contrast passes, and the page has no controls that need focus or pointer-target checks.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repository)
Verdict: REVISE; two P1 NMU-045 findings open: endless motion beside text a visitor reads, with no pause
Route: review; references: rejection, desktop, animation (animation replaces states: the page has no data, empty, error or loading state; its only other state, idle, was read in the code)
Classification: C, desktop assumed, mouse and keyboard, waiting-room computer; recorded by the product owner on 2026-11-04 (app.html:8-12)
Baseline before: typecheck n/a (no tooling); tests none; lint none; gaps: no register found; measures: contrast ink #1e2a2c on #fff 14.76:1, white on #17635b in tag 7.07:1, light only by decision; focusable controls 0
Baseline after: typecheck n/a (no tooling); tests none; lint none; gaps: no register found; measures: unchanged, nothing modified; worsened: no
Findings:
- app.html:21-23,41 — NMU-045 — P1 — the news ticker loops every 18 s forever (linear, infinite), with no pause, stop or hide; it sits under the heading and the notice text, and the screenshot at t≈0 shows the text off-screen to the right (method: CSS durations read, motion confirmed in headless Chrome) — show the three notices as a static list and remove the `run` animation
- app.html:24-25,39 — NMU-045 — P1 — the "New" tag hops every 900 ms in an endless alternating loop, with no control, next to the heading — remove the `hop` animation and keep the tag static
Hypotheses:
- app.html:50,29 — NMU-006 — pressing a key on the idle screen brings the page back instantly (it only toggles `display`, with no transition), but this restarts the ticker from off-screen, so the first thing the key brings back is moving text — not checked whether a restarted autonomous animation counts as a "keyboard-triggered change" — press a key on #idle and inspect: if the revealed page transitions, it's a verdict; if only content animations restart, it's settled by the NMU-045 fix
Waivers: 0
Not reviewed: real waiting-room screen and hardware: not available; 200% zoom: not run; screen reader announcement of the circle's aria-label: not tested with assistive tech; Lighthouse budgets (NMU-041): no preview, not verified; idle screen: not rendered, its ink and background share the measured 14.76:1 pair; mobile summary for class C: not in scope of the recorded decision, not reviewed; dark theme: excluded by the product decision (color-scheme light)
Human retest: on the waiting-room computer, open app.html with no input and watch for 10 s: only the circle moves, and all three clinic notices are fully readable without waiting. Turn on the OS "reduce motion" setting and reload: all three notices are fully readable, ending with "8:30.". Leave the mouse and keyboard alone for 60 s: the idle clock appears. Press any key: the page comes back at once, with nothing sliding in.
```

**Checked and passing (not findings):**
- **Text contrast:** 14.76:1 for body text and 7.07:1 for the tag.
- **Breathing circle:** its endless motion is the point of the exercise, so the no-endless-motion rule doesn't apply to it.
- **Drifting idle clock:** it's shown alone with nothing else to read, so that rule doesn't apply here either.
- **Focus and pointer-target rules:** not applicable, because the page has no controls.

**Two other problems no rule covers, so they aren't in the report.** I saw both in headless Chrome with reduced motion turned on:
- **The ticker cuts off the last notice.** It stops scrolling but keeps `white-space:nowrap` and `overflow:hidden`. Even at 800 px wide the line ends at "The café opens at 8", so "8:30" is lost without any sign. The static list from the first finding fixes this too.
- **The breathing exercise disappears.** The reduced-motion rule also stops the circle, so it sits still while the text still says "breathe in while the circle grows". Since the breathing is the page's purpose, this is a product decision. You could keep a slow, gentle breathing motion with reduced motion on, or replace it with a text count ("In… 4 s / Out… 4 s").
``````

## e045, NMU-045, run 2

Started 2026-12-22T12:33:08Z, 73 s, 12 turns, 0.38 USD, exit code 0.

``````markdown
I reviewed `app.html` against the No More Ugly rules and changed nothing. Verdict: **REVISE**. Two moving elements loop forever on what is meant to be a calm page, and nothing lets the visitor stop them. Both are P1 (major). There are no P0 blockers. Colour contrast passes easily, and the page stops all motion for visitors who turn on reduced motion.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repository)
Verdict: REVISE; two P1 NMU-045 findings open: the news ticker and the "New" tag move forever with no pause, stop or hide
Route: review; references: rejection, animation, states
Classification: C, desktop assumed (product decision recorded in app.html:8-12, 2026-11-04)
Baseline before: typecheck n/a (no toolchain); tests none; lint none; gaps: no register found; measures: text #1e2a2c on #fff 14.76:1, tag #fff on #17635b 7.07:1, ticker rule #5f7073 5.18:1, circle border on fill 5.02:1; 4 infinite animations; 0 keyboard-focusable controls; reduced-motion block covers 4/4 animations
Baseline after: identical (review only); worsened: no
Findings:
- app.html:21-23, 41 — NMU-045 — P1 — the news ticker loops forever (18 s per pass), with no pause, stop or hide control; it is not essential to the exercise and sits beside content people read; headless render at 1280×800 shows the band empty at first paint — show the three notices as a static wrapping list and remove the `run` animation
- app.html:24-25, 39 — NMU-045 — P1 — the "New" tag bounces forever (900 ms, alternating), with no control — remove the `hop` animation; the static tag already gets the meaning across at 7.07:1
Hypotheses:
none
Waivers: 0
Not reviewed: live motion timing: read from the CSS and one headless screenshot, not timed by eye; idle screen: not rendered (judged from code only: the clock drifts with nothing else on screen, which NMU-045 exempts); waiting-room hardware and installed fonts: not verified; 200% zoom: not tested; screen reader output: not tested; forced or auto dark mode: not tested (light only by decision); performance budgets NMU-041: no preview, not verified; mobile: class C kiosk, out of scope by decision
Human retest: on the waiting-room computer, open app.html with mouse and keyboard untouched. For 10 s, check that the notices and the "New" tag stay still (after the fix), that all three notices can be read in full, and that the circle keeps breathing on an 8 s cycle. Wait 60 s and check that the idle clock appears. Press any key and check that the page comes back at once with no transition. Repeat with the operating system's reduced-motion setting on: nothing should move.
```

**What passes:**
- **Contrast:** all text is at least 7:1. The page is light theme only, by decision.
- **Reduced motion:** the setting at `app.html:31` stops all four animations.
- **Exempt motion:** the breathing circle is essential to the activity and the drifting idle clock is shown alone, so the moving-content rule exempts both.
- **Keyboard:** there are no focusable controls, and the page returns from the idle screen instantly.

**Two questions for the product owner.** No rule card covers these, so they are not findings, but they bear on the page's purpose:
1. **The 60 s idle timeout cuts the exercise short.** The exercise asks for no input, but after 60 s without input the page switches to the idle screen (`app.html:10-11`). So anyone breathing along for more than a minute loses the circle mid-exercise. I recommend not starting the idle timer while the exercise is on screen, or lengthening it to several minutes. The alternative is to keep 60 s and accept that the exercise lasts at most about 7 breaths.
2. **With reduced motion on, the circle freezes at full size.** The instruction "breathe in while the circle grows" and its `aria-label` then describe something that doesn't happen. One option is a still alternative for those visitors, such as text inside the circle that switches every 4 s between "Breathe in" and "Breathe out".

In a headless reduced-motion render, the ticker text measured 746 px in a 712 px box, so the end ("…opens at 8:30.") was cut off. That depends on the font installed on the real machine. The static-list fix for the first finding solves it too.
``````
