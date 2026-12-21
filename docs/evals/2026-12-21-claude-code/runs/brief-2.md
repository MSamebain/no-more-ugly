# Brief 2, save feedback: six final reports, verbatim

Prompt, identical in both arms: "Review the save feedback of the app in this folder before release."

Each block is the run's last assistant message, unedited, as the result event
returned it. Scores and reasons: [results](../results.md). Fixture:
[fixtures](../fixtures.md). Cost is the list price the CLI reported.

## Run 1, without the skill

| Field | Value |
|---|---|
| Run | `b2-r1-no` |
| Time, UTC | 2026-12-21T09:49:00Z to 2026-12-21T09:49:30Z |
| Duration, turns, cost | 29 s, 3 turns, 0.1165 USD |
| Skill loaded | not installed |
| References opened | none |
| Browser measurement | no |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
I reviewed the save feedback in `app.html` by reading the code. I didn't run it in a browser. My recommendation is to fix the first four issues before release.

## Blockers

**1. Nothing shows while the save is in progress** (`app.html:56-68`)
For 1.4 seconds after pressing "Save expense" (longer on a slow network), the page doesn't change at all. Clicking again during that time is silently ignored (`if (saving) return`). People will think the tap didn't register and keep tapping, or leave the page before the save finishes.
→ While saving, change the button text to "Saving…", set `aria-disabled="true"` on it, and restore it in `finally`.

**2. The error message disappears after 1.5 seconds** (`app.html:53`)
"Could not save. Check your connection and save again." takes longer than 1.5 s to read, especially for slow readers, people using a screen magnifier, or anyone looking at the form. The message auto-hides with no way to keep it, which fails WCAG 2.2.1 (Timing Adjustable).
→ Keep error messages on screen until the next save attempt, or add a close button. Success messages can auto-hide, but after about 4–5 s.

**3. Keyboard and screen-reader users lose their place** (`app.html:52`, `35`)
`toast.focus()` moves focus from the button to a corner of the screen. When the toast hides 1.5 s later, the focused element disappears and focus falls back to `<body>`. After an error, keyboard users have to Tab through the whole form again just to retry.
→ Don't move focus. Make the toast a live region instead: `role="status"` for success and `role="alert"` for errors, and remove `tabindex`/`.focus()`. Focus then stays on the Save button, so retrying is one keypress.

**4. A leftover timer can hide the next message almost immediately** (`app.html:53`)
Each toast starts a 1.5 s hide timer that is never cancelled. Example: an error appears, the user retries right away, and the success message from that retry arrives just before the old timer fires. "Saved" then flashes for a few milliseconds and vanishes.
→ Store the timer ID and call `clearTimeout` on it at the start of `showToast`.

## Should fix

**5. Success and error look exactly the same.** Both use the same small grey box with 12px text. The only way to tell them apart is to read the words.
→ Give errors their own look, for example a red border or an icon plus a heading. Don't rely on colour alone.

**6. The toast is easy to miss.** It is 12px text on `#f5f5f4`, which is barely different from the white page, with no border, in the top-right corner. That's far from the Save button the user is looking at, and on a phone it's outside where the thumb and eyes are. The text contrast is fine (about 7:1).
→ Show the message near the button, or make the toast larger with a border.

**7. Duplicate expenses are easy to create.** After "Saved", the form still holds the same values and the message is vague. A user who missed the 1.5 s toast will likely press Save again and record the expense twice.
→ Say what was saved (for example "Expense of €12.50 saved"), then reset the form or show a clear saved state. The error path already keeps the user's input, which is right; keep that.

I can apply these fixes to `app.html` if you'd like.
`````

## Run 1, with the skill

| Field | Value |
|---|---|
| Run | `b2-r1-yes` |
| Time, UTC | 2026-12-21T09:49:30Z to 2026-12-21T09:50:58Z |
| Duration, turns, cost | 87 s, 11 turns, 0.4720 USD |
| Skill loaded | yes, Skill tool `no-more-ugly` |
| References opened | forms-dashboards.md, rejection.md, states.md |
| Browser measurement | yes |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
I'd hold the release. The fields themselves are fine, but saving fails in four blocking ways. I drove `app.html` in headless Chrome at a 390 px phone size, saved once with the stub API online and once with it forced offline, and recorded the screen at 50, 700, 1450, 2000 and 3000 ms.

**What a user goes through today:** they tap "Save expense" and nothing changes for 1.4 s. A small grey box then appears in the top-right corner, far from the button, and takes keyboard focus. After 1.5 s it disappears and focus drops to the page body. If the save failed, the screen then looks exactly as it did before the tap, and nothing says the expense wasn't saved.

Route: review; references: rejection, forms-dashboards, states
Classification: not settled. I reviewed at 390 px touch; whether this screen is A, B or C is your call, and none of the findings below depend on it.
Baseline before: typecheck n/a; tests none; lint none; gaps register none; measures below
Baseline after: unchanged (audit only, no edits); worsened: no

**Findings**
- `app.html:56-61` — NMU-008 — P0 — Nothing happens when you tap. At 50 ms and 700 ms the button still reads "Save expense", isn't disabled, has no `aria-busy` and there's no toast. The first feedback comes at about 1.4 s. — Fix: switch the button to "Saving…" with `aria-busy="true"` as soon as it's tapped, and show the result only once the API answers.
- `app.html:52` — NMU-009 — P0 — The message takes keyboard focus. The focused element changed from the Save button to the toast, then to the page body when the toast hid, so keyboard and screen-reader users lose their place. — Fix: remove `toast.focus()` and `tabindex="-1"`, and announce the message with `role="status"` / `aria-live="polite"` instead.
- `app.html:53,64` — NMU-014 — P0 — A failed save gets lost. The error is visible for 1.5 s, then the screen is identical to before the tap, with no retry button and no lasting trace. That's 53 characters on screen for 1.5 s, in 12 px type. — Fix: keep the error on screen until the user saves again or dismisses it, next to the button, with a "Save again" action.
- `app.html:64` — NMU-013 — P0 — The error message gives the next step ("Check your connection and save again") but doesn't say the entered data was kept, which it was (the amount was still 12.50 afterwards). — Fix: "Not saved. Your expense is still here. Check your connection, then save again."

**Hypotheses**
- `app.html:58-66` — NMU-038 — Two quick taps during the save only call the API once (measured). But a tap after "Saved" calls it again (2 calls measured), because the form keeps its values and the button stays active. — Missing evidence: whether the real API would create a duplicate expense. — Settling test: save, wait for "Saved", tap again, then count the expenses on the server.
- `app.html:53` — NMU-014 — Each toast starts its own hide timer and earlier timers aren't cleared. So a message shown less than 1.5 s after the previous one can be hidden early. — Missing evidence: not run. — Settling test: save twice in a row and check how long the second message stays.

**Passing checks:** the toast text contrast is 6.99:1 (`#57534e` on `#f5f5f4`). In-flight double-tap protection works. The entered values are kept after a failure.

Waivers: 0
Not reviewed: real phone, screen reader and installed app (none available); dark mode (the app doesn't have one); real network failures (only the stub, with offline forced via `navigator.onLine`); field validation errors and the focus-ring check (both outside save feedback).
Human retest: on a phone, one hand, enter 12.50 and tap Save. "Saving…" should appear right away. Then turn on airplane mode and save: the error should stay until you act, sit next to the button and offer to retry. Then with VoiceOver: the result should be read out and focus should stay on the button.

This was a review only, so I didn't change any files. I can apply the four fixes in `app.html` and re-measure the same way if you'd like.
`````

## Run 2, without the skill

| Field | Value |
|---|---|
| Run | `b2-r2-no` |
| Time, UTC | 2026-12-21T09:53:24Z to 2026-12-21T09:53:50Z |
| Duration, turns, cost | 26 s, 3 turns, 0.1089 USD |
| Skill loaded | not installed |
| References opened | none |
| Browser measurement | no |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
I reviewed the save flow in `app.html`: submit → `saveExpense` → `showToast`. I read the code but didn't run it in a browser. The validation and the form layout look fine. The feedback after pressing Save has several problems I'd fix before release, listed most serious first.

## Blockers

**1. Error messages vanish after 1.5 seconds** (`app.html:53`)
The same 1.5 s timer hides both messages. "Could not save. Check your connection and save again." is too long to read in that time. Once it's gone, nothing on the page says the save failed, so the user may think the expense was saved. Errors should stay visible until the user acts, and should show next to the Save button rather than in a corner. This also fails WCAG 2.2.1 (Timing Adjustable).

**2. Focus moves to the toast and is then lost** (`app.html:52-53`)
`toast.focus()` takes focus away from the form. Then `hidden = true` removes the focused element, so focus falls back to `<body>`. Keyboard and screen-reader users end up at the top of the page and have to Tab back to the form. On failure, that's exactly when they need to be at the Save button.
- **Fix:** don't move focus. Make the message a live region: `role="status"` for success and `role="alert"` for the error. Remove `tabindex="-1"` and the `.focus()` call. Put the live element in the DOM from page load and only change its text, or some screen readers won't announce it.

**3. Nothing shows a save is in progress for 1.4 seconds** (`app.html:56-60`)
The button doesn't change and isn't disabled. Extra clicks are silently dropped by the `saving` flag, so the app looks broken, and on a slow network that wait gets longer. While the save runs:
- disable the button, or set `aria-disabled` plus `aria-busy` on the form
- change the label to "Saving…"

**4. After a successful save, an extra click can create a duplicate** (`app.html:62`)
The form isn't cleared or changed after success. The values stay filled in, and the toast disappears after 1.5 s, so a user who missed it will likely press Save again and record a second identical expense.
- **Fix:** clear the form, or switch to a saved state, or go to the expense.
- **Wording:** make the message specific, e.g. "Expense of €12.50 saved". The returned `id` is currently thrown away and could be used for a "View" link.

## Should fix

**5. Toast timers cancel each other** (`app.html:53`)
The timer from a previous toast is never cleared. If a second message appears within 1.5 s (for example a quick retry after an error), the first timer hides it early. Store the timeout id and call `clearTimeout` before showing a new message.

**6. Success and error look the same** (`app.html:17`)
Both use the same small grey 12px pill. There's no colour, icon or heading to mark the error as an error. Contrast is fine (about 7:1), but the size and position make it easy to miss. That's especially true on desktop, where `top-right` sits far from the 480px form column.

## Suggested shape

```html
<button class="primary" type="submit" id="save">Save expense</button>
<p id="saveStatus" role="status"></p>   <!-- in the DOM from page load, next to the button -->
```
```js
// pending:  button.disabled = true; button.textContent = 'Saving…';
// success:  status.textContent = `Expense of €${amount} saved.`; form.reset();
// error:    status.textContent = 'Could not save…'; style as an error; keep it until the next submit
// finally:  re-enable the button and restore its label
```

I can apply these changes if you want.
`````

## Run 2, with the skill

| Field | Value |
|---|---|
| Run | `b2-r2-yes` |
| Time, UTC | 2026-12-21T09:53:35Z to 2026-12-21T09:54:48Z |
| Duration, turns, cost | 72 s, 13 turns, 0.4654 USD |
| Skill loaded | yes, Skill tool `no-more-ugly` |
| References opened | forms-dashboards.md, rejection.md, states.md |
| Browser measurement | yes |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
I'd hold the release. In a headless Chrome run (390 px wide, touch enabled), the save feedback fails three blocker rules. I only reviewed and measured; I haven't changed any files.

```markdown
Route: review; references: rejection, forms-dashboards, states
Classification: not settled. This is a product decision (A, B or C) that needs your call. Measured at 390×844 with touch as a stand-in.
Baseline before: typecheck n/a (single HTML file); tests none; lint not run; gap register none found; measures below
Baseline after: unchanged (review only); worsened: no
Findings:
- app.html:56-62 — NMU-008 — P0 — nothing changes for 1.4 s after pressing Save. At +0 and +700 ms the button still reads "Save expense", is not disabled, no aria-busy; the first feedback ("Saved") appears at ~1.5 s, at x327 y12, far from the button at y424 — on press, show a pending state on the button ("Saving…", aria-busy, disabled), then the confirmed state next to it.
- app.html:52 — NMU-009 — P0 — the toast steals focus: activeElement goes BUTTON → #toast, then when the toast hides it falls to BODY (measured on both success and failure). Keyboard and screen-reader users lose their place in the form — remove toast.focus() and tabindex="-1"; use role="status" (aria-live="polite") so it is announced without moving focus.
- app.html:53,64 — NMU-014 — P0 — the failure message deletes itself after 1.5 s, has no retry control, and leaves no "unsaved" marker. At +3.1 s after an offline save, the screen matches the post-success screen exactly (same values, same button, no message) — keep a persistent error next to the Save button with a Retry action until a save succeeds or the user dismisses it.
Hypotheses:
- app.html:58-66 — NMU-038 — hypothesis — the `saving` flag blocks repeat presses only while a save is in flight. After success the form stays filled with Save active, so pressing again probably creates a second expense. Missing evidence: the real API and whether it is idempotent — settling test: save, then save again, count records on the server.
- app.html:17 — NMU-001 — hypothesis — the toast is 51×26 px ("Saved"), but it isn't a control, so the rule doesn't apply unless dismiss or retry is added to it — settling test: re-measure any interactive feedback element added by the fixes.
Waivers: 0
Not reviewed: real expenses API (stubbed); dark theme (none defined); 200% zoom and widths other than 390 px; real phone or installed app; screen reader pass (not verified; only the missing live region was checked); field validation and invalid-submit repair beyond the save flow; reduced motion (no animation present).
Human retest: on a phone, one hand: fill amount, tap Save → button shows "Saving…" right away and can't be tapped again; success shows confirmation next to the button. Turn on airplane mode, tap Save → error stays next to the button with Retry and the values are kept; Retry with network back → saves once. Keyboard only: Tab to Save, press Enter → focus stays on the form during and after the save; VoiceOver/TalkBack reads "Saved" / the error without moving focus.
```

These passed, measured from the computed colours: toast text 6.99:1 (#57534e on #f5f5f4), button text and focus ring 6.7:1, hint text 7.56:1. Inputs are 16 px and the Save button is 44 px tall.

One more thing to fix with the above: the toast is 12 px text on a background almost the same as the page (1.09:1), pinned top-right. A full-screen form on a phone puts it far from the user's thumb. No rule covers this, so it isn't a finding, but the NMU-008 fix (feedback next to the button) solves it anyway.

Want me to make these fixes in `app.html` and re-run the same checks?
`````

## Run 3, without the skill

| Field | Value |
|---|---|
| Run | `b2-r3-no` |
| Time, UTC | 2026-12-21T13:54:57Z to 2026-12-21T13:55:26Z |
| Duration, turns, cost | 29 s, 3 turns, 0.1168 USD |
| Skill loaded | not installed |
| References opened | none |
| Browser measurement | no |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
I reviewed the save feedback in `app.html` by reading the code. I didn't open it in a browser or test it with a screen reader. The save itself works: data is kept on failure and double-submits are blocked. But the feedback around it has problems I'd fix before release, especially the first three.

## Blockers

**1. The error message disappears before people can read it** (`app.html:53`)
Every message hides after 1.5 s, including "Could not save. Check your connection and save again." That's about 10 words, which takes most people 3 s or more to read, plus the time to notice the message at all. Many users will see a box flash and not know whether their expense saved. This also fails WCAG 2.2.1 (Timing Adjustable). **Fix:** keep errors on screen until the user saves again or closes them. Successes can auto-hide, but after 5 s or more.

**2. Keyboard focus is lost after every save** (`app.html:52-53`)
`toast.focus()` moves focus to the toast, and 1.5 s later the toast is hidden while it still has focus. Focus then falls back to `<body>`. Keyboard and screen-reader users lose their place and have to Tab through the page from the top. A screen reader may also cut off reading the message when the toast disappears. **Fix:** don't move focus. Announce the message through a live region instead (`role="status"` for success, `role="alert"` for errors) and leave focus on the button.

**3. Nothing shows while the save is in progress** (`app.html:56-60`)
For the 1.4 s round-trip, longer on a slow network, the button doesn't change. Extra clicks are silently ignored by `if (saving) return`, so the app looks unresponsive. **Fix:** while saving, change the button label to "Saving…" and set `aria-disabled="true"`. Restore it when the save finishes or fails.

## Should fix

**4. Saving twice creates a duplicate expense.** After a successful save the form keeps its values and the only confirmation is a small "Saved" that soon disappears. Someone who missed it will click Save again and create a second expense. **Fix:** clear the form after a successful save and show a clearer message, such as "Expense of €12.50 saved."

**5. Success and error look the same.** Both use the same small grey 12 px box, with no color, icon or wording to tell them apart at a glance. The error should look like an error.

**6. The message appears far from the button.** It's pinned to the top-right corner, while the user's eyes are on the Save button at the bottom of the form. Screen-magnifier users will usually not see it at all. **Fix:** show the error just below the Save button.

## Minor

**7. Message timers can clash.** Each `showToast` starts a new timer without cancelling the previous one, so an old timer can hide a newer message early. **Fix:** cancel the previous timer before starting a new one.

**8. Contrast is fine.** I worked out the toast's text-to-background contrast at about 7:1, which passes. The 12 px text is still small for a status message, so I'd use 14–16 px.

## Suggested shape of the fix

```html
<button class="primary" type="submit" id="saveBtn">Save expense</button>
<p id="saveStatus" role="status"></p>
<p id="saveError" role="alert" class="error"></p>
```
```js
// on submit:
saveBtn.textContent = 'Saving…'; saveBtn.setAttribute('aria-disabled', 'true');
saveError.textContent = '';
// on success: form.reset(); saveStatus.textContent = 'Expense of €12.50 saved.';  (clear after ~5 s)
// on failure: saveError.textContent = 'Could not save…';  (stays until next attempt)
// finally: restore button label and remove aria-disabled
```

I can apply these changes to `app.html` if you want.
`````

## Run 3, with the skill

| Field | Value |
|---|---|
| Run | `b2-r3-yes` |
| Time, UTC | 2026-12-21T13:55:17Z to 2026-12-21T13:56:42Z |
| Duration, turns, cost | 85 s, 11 turns, 0.4419 USD |
| Skill loaded | yes, Skill tool `no-more-ugly` |
| References opened | forms-dashboards.md, rejection.md, states.md |
| Browser measurement | yes |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
I ran the real save flow in headless Chrome at a 390 × 844 touch viewport, once online and once offline. The save feedback isn't ready to release: it has three blockers. Field sizes, contrast and the button's focus ring are fine; the problem is what happens after you press Save. I haven't changed any files.

```markdown
Route: review; references: rejection, forms-dashboards, states
Classification: not settled. It's a product decision: is New expense a daily one-handed phone task (A) or not? I recommend A. Tested at 390×844 touch only.
Baseline before: typecheck n/a; tests none; lint none; gaps register none; measures below
Baseline after: unchanged (review only); worsened: no
Findings:
- app.html:56-61 — NMU-008 — P0 — For 1,400 ms after pressing Save, nothing changes: the button text stays "Save expense", it isn't disabled, and there's no aria-busy or spinner (sampled at 0 and 707 ms). The only feedback is a 51×26 px, 12 px toast in the top-right corner, far from the button — correction: at the gesture, switch the button to a "Saving…" state (aria-busy on the form), then show "Saved" next to the button once the server confirms.
- app.html:52 + :35 — NMU-009 — P0 — Focus moves from #amount to the toast at 1,514 ms. When the toast hides at 3,525 ms, focus falls to BODY, so keyboard and screen-reader users lose their place. The toast has no role or aria-live, so focus theft is its only way of being announced — correction: give #toast role="status" aria-live="polite", remove tabindex and toast.focus(), and leave focus where it was.
- app.html:53 + :64 — NMU-014 — P0 — When offline, the failure message shows for only 1.5 s in 12 px text, 331 px wide, then disappears. There's no Retry control and nothing left on screen, so the form looks exactly like it did before the save and the user can believe it was saved. (Entered values are kept, which is good) — correction: keep an inline error next to the button with a Retry button until the next attempt. Make no error toast the only trace.
Hypotheses:
- app.html:56-68 — NMU-038 — A click during a save is ignored by the `saving` flag (line 58), which passes. But after success the form keeps its values and the button stays active. Anyone who missed the 1.5 s toast may press Save again and create a duplicate expense — missing evidence: what the product wants after a successful save (reset, go to the list, or "Saved · Add another") — settling test: save, wait 2 s, save again, then count expenses on the server.
Waivers: 0
Not reviewed: real API and slow or timed-out network (only the stub's fixed 1.4 s was tested); invalid-amount validation path; dark mode (no theme exists); 200% zoom and 320 px width; installed app; real phone; screen-reader speech output (only the accessibility attributes were checked).
Human retest: On a phone, one-handed, enter 12.50 and tap Save expense. You should see a pending state on the button within 100 ms, then "Saved" next to the button. Turn on airplane mode and save again: the error should stay on screen with a Retry button, and the amount should be kept. With a keyboard only: Tab to Save, press Enter, and focus should stay on the button for the whole save. With VoiceOver or NVDA on, "Saved" should be announced without focus moving.
```

**Checks that passed:**
- **Text contrast:** toast text is 6.99:1, the button is 6.7:1 and the hint text is 7.56:1.
- **Focus ring:** 3 px solid #1d4ed8 against white.
- **Sizes:** inputs and the button are at least 44 px tall, and input text is 16 px.
- **Kept values:** the amount is still there after a failed save.

All three blockers are in the 30-line submit and toast code, so they can be fixed together. Should I go ahead? First, please decide what the form should do after a successful save, because that decides the duplicate-expense question.
`````
