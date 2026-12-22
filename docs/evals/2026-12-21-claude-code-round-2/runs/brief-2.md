# Round 2, brief 2: Save feedback, six final reports verbatim

Only the final report of each run is scored (R8). Agent text is reproduced as returned; nothing is corrected, including wrong line numbers or figures. Timing and cost are from the run's result event.

## Run 1, without the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T14:21:36Z | 26 s | 3 | 0.11 USD | not installed | yes | no |

`````text
I reviewed `app.html`. The way it confirms a submission isn't ready to release. It tells users the expense was submitted before the server has replied, and the app's own hint says submission can't be undone. I read the code but didn't run it in a browser.

## Must fix

**1. "Submitted for approval ✓" appears before the request finishes** (`app.html:68-69`)
The success toast shows and the status changes to "Submitted" right away. The request then takes about 1.4 s and can still fail. If it fails, the status goes back to "Draft" and an error toast replaces the success one. Two problems follow:
- A user who sees the ✓ and closes the tab, or looks away, believes an expense they can't withdraw has gone to their manager, when it hasn't.
- A screen-reader user hears "Submitted" and then "Could not submit" a moment later.

The hint at line 30 says the expense will be locked and can't be withdrawn, so a false "done" is worse here than usual.
**Fix:** show a pending state right away (button reads "Submitting…", status reads "Submitting…"). Show the ✓ toast and set "Submitted" only after `await submitExpense()` succeeds.

**2. The toast takes keyboard and screen-reader focus, then drops it** (`app.html:51-54`, `60`)
`announce()` moves focus onto the toast. That causes three problems:
- The toast already has `role="status"`, so screen readers announce it without the focus move. The move just interrupts the user.
- After 5 s the toast is hidden while it still has focus, so focus falls back to the top of the page. Keyboard users lose their place.
- If the submission fails, the user has to find their way back to the button to try again.

**Fix:** delete the `announce()` call. Leave the toast element in the page all the time and change only its text. Some screen readers don't announce a live region that becomes visible and gets its text at the same moment.

**3. The error message disappears after 5 s** (`app.html:61`, `74`)
"Could not submit. Check your connection…" is the only sign the expense wasn't sent, and it vanishes on its own. Anyone who reads slowly, uses a magnifier, or looked away misses it. This conflicts with WCAG 2.2.1, which covers content that disappears on a timer.
**Fix:** keep error messages on screen until the user closes them or tries again. Showing the error inline next to the button, as well as in the toast, would also help. Letting the success toast disappear on its own is fine.

## Should fix

**4. After a successful submission the screen still offers actions that no longer apply**
- The button stays disabled but still says "Submit for approval". It should change to something like "Submitted", or be replaced by text.
- The "Attach another receipt" link (`app.html:32`) still works even though the expense is now locked. Hide or disable it once the submission succeeds.

**5. Focus is lost when the button is disabled** (`app.html:67`)
Disabling the button while it has focus pushes focus back to the top of the page in most browsers. Once you remove `announce()` (point 2), the user ends up with no focus at all during the wait. Either keep focus somewhere sensible, or block repeat clicks with `aria-disabled` plus the existing `sending` guard instead of `disabled`.

## Minor

- Screen readers read the "✓" in the toast aloud, usually as "check mark". It's harmless, but you could hide it from them with an `aria-hidden` span.
- The CSS variable `--field` is never used.
- There's no time limit on the request. That's fine for the test stand-in, but the real API call needs one so the button can't stay in "Submitting…" forever.

## Suggested click handler

```js
btn.addEventListener('click', async () => {
  if (sending) return;
  sending = true;
  btn.setAttribute('aria-disabled', 'true');
  btn.textContent = 'Submitting…';
  status.textContent = 'Submitting…';
  try {
    await submitExpense('exp-2291');
    status.textContent = 'Submitted';
    btn.textContent = 'Submitted';
    nextAction.hidden = true;
    showToast('Submitted for approval', { autoHide: true });
  } catch {
    status.textContent = 'Draft';
    btn.textContent = 'Submit for approval';
    btn.removeAttribute('aria-disabled');
    showToast('Could not submit. Check your connection and submit again.', { autoHide: false });
  } finally {
    sending = false;
  }
});
```

In this version `showToast` no longer moves focus, and it only starts the hide timer when `autoHide` is true.

I can apply these changes to `app.html` if you want.
`````

## Run 1, with the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T14:22:03Z | 77 s | 9 | 0.42 USD | yes | yes | no |

`````text
I don't recommend releasing this yet. The save feedback has two release blockers. I ran `app.html` in headless Chrome and timed what the user sees after pressing **Submit for approval**, once online and once offline.

**What I measured**

| t | Online | Offline |
|---|---|---|
| 0 ms | Draft, focus on button | Draft, focus on button |
| ~50 ms | "Submitted for approval ✓", Status "Submitted", **focus on toast** | **same success toast and "Submitted"** |
| ~1500 ms | (still the same) | flips to "Could not submit…", Status back to "Draft" |
| ~5200 ms | toast hides, **focus is lost to page body** | error still showing |
| ~6600 ms | | toast hides, **focus is lost to page body** |

```markdown
Route: review; references: rejection, states (surface reference not loaded: one static screen, the cards covered it)
Classification: not settled. This is a product decision: is expense submission a daily one-handed phone task (A) or desktop-first (B/C)? None of the save-feedback findings depend on the answer.
Baseline before: typecheck n/a; tests none; lint none; gaps register none; measures: text contrast 7.56 (hint/dt), 6.70 (button), 17.74 (toast), 9.40 (link); focus ring 6.70:1 on white; button 192×48 px; link 168×20 px
Baseline after: unchanged (audit only, no files modified); worsened: no
Findings:
- app.html:68 — NMU-008 — P0 — success toast "✓" and Status "Submitted" are set before submitExpense() resolves. Offline, the user sees a false success for ~1.45 s, and the action can't be undone (line 30: "locked… can no longer edit or withdraw"). — Show a pending state first: button reads "Submitting…" with a visibly disabled style (today a disabled button has the same colours, rgb(29,78,216)/white), Status reads "Submitting". Set "Submitted" and the ✓ toast only after the promise resolves.
- app.html:53 — NMU-009 — P0 — announce() moves focus to the toast (focus goes from the button to the toast). When the toast hides after 5 s, focus falls to the page body and keyboard or screen-reader users lose their place. — Delete announce(). The toast already has role="status", which announces it without moving focus. Also use aria-disabled plus the existing `sending` flag instead of `btn.disabled`, so focus stays on the button.
Hypotheses:
- app.html:44 — NMU-038 — the client guard passes (one call while pending, the `sending` flag works), but the real approvals API is a stand-in — server idempotency not verified — submit twice against the real endpoint and check for a single submission.
- app.html:32 — NMU-001 — link hit area measured at 20 px tall, under 44 px if this is a touch surface — classification unsettled and the link is outside save-feedback scope — settle A/B/C, then measure on phone.
Passing: the error path (NMU-013/014) names what failed and what to do next, puts Status back to Draft and re-enables retry. Text and focus-ring contrast pass.
Waivers: 0
Not reviewed: real network/API behaviour (simulated 1.4 s stub only); screen-reader announcement (no AT run); phone/touch and installed app (headless desktop only); dark mode (none defined); reduced motion (no motion present); the "Attach another receipt" flow.
Human retest: keyboard only, Tab to Submit, press Enter with the network on and then off in DevTools. Expected: "Submitting…" appears immediately, no ✓ until the server confirms, focus stays on the button, the offline error leaves Status at Draft with retry available. Repeat with VoiceOver/NVDA: the toast is read once and focus doesn't move.
```

Both fixes are small, about 10 lines in the click handler. Once you decide the classification, I can apply them and re-run the same trace to show before and after on the same states.
`````

## Run 2, without the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T18:56:18Z | 28 s | 3 | 0.11 USD | not installed | yes | no |

`````text
I reviewed the submit flow in `app.html`. Its feedback is not ready to release. The main problem is that the app says the expense is submitted before the server has answered. Because submitting is irreversible, that can leave users wrong about the state of their expense. I only read the code; I didn't run it in a browser.

## Blockers

**1. The success message appears before the request finishes** (`app.html:68-69`)
"Submitted for approval ✓" and the status "Submitted" are set before `submitExpense()` runs. If the request fails 1.4 s later, the message changes to an error and the status goes back to "Draft". The hint on line 30 says submitting locks the expense and notifies the manager, so showing success early is a real problem:
- A user who sees the ✓ and moves on, for example to "Attach another receipt", may never see the error. They will think their manager was notified when nothing was sent.
- Screen reader users hear "Submitted" and then a contradiction.

**Fix:** while the request runs, show "Submitting…" (on the button and/or the status). Show the ✓ message and set the status to "Submitted" only after the request succeeds.

**2. The error message disappears after 5 seconds** (`app.html:61`, `74`)
The error uses the same 5-second timer as the success message. A user who looks away, or uses a magnifier or screen reader, can miss it. The status quietly says "Draft" again with no explanation. This also fails WCAG 2.2.1 (Timing Adjustable).

**Fix:** keep errors visible until the user retries or closes them. Consider showing the error inline near the button rather than in a toast.

**3. Focus is moved into the toast and then lost** (`app.html:51-54`, `60`)
`announce()` moves keyboard focus to the toast. When the toast hides 5 seconds later, focus is dropped to `<body>`, and keyboard and screen reader users lose their place. After an error, they have to find the Submit button again. Moving focus isn't needed: the toast already has `role="status"`, which makes screen readers read it out. It also interrupts the user and shows a focus outline around the toast.

**Fix:** remove the focus change. Keep the live region in the page all the time (don't toggle `hidden` on the element screen readers watch) and just change its text. Use `role="alert"` for the error. After a failure, leave focus on the button or put it back there.

## Should fix

**4. The button gives no sign it's working** (`app.html:16`, `67`)
`.primary` has no `:disabled` style, so the disabled button looks exactly like the active one, with the same label. After a success it stays as a disabled button still reading "Submit for approval".

**Fix:** change the label to "Submitting…" while sending and "Submitted" afterwards (or hide the button), and add a visible disabled style.

**5. The page still offers to change a locked expense** (`app.html:32`)
"Attach another receipt" stays available after submitting, even though the expense is now locked. Hide it or disable it once the submit succeeds.

**6. Minor issues**
- Screen readers read "✓" as "check mark". Hide it from them, e.g. `<span aria-hidden="true">✓</span>`.
- There's no timeout if the request hangs, so the button could stay disabled forever.
- `--field` is defined in the CSS but never used.

## Suggested handler shape

```js
btn.addEventListener('click', async () => {
  if (sending) return;
  sending = true;
  btn.disabled = true;
  btn.textContent = 'Submitting…';
  status.textContent = 'Submitting…';
  try {
    await submitExpense('exp-2291');
    status.textContent = 'Submitted';
    btn.textContent = 'Submitted';
    showToast('Submitted for approval');        // polite, can auto-dismiss
  } catch {
    status.textContent = 'Draft';
    btn.textContent = 'Submit for approval';
    btn.disabled = false;
    showError('Could not submit. Check your connection and submit again.'); // persistent, role="alert"
    btn.focus();
  } finally {
    sending = false;
  }
});
```

I can apply these changes to `app.html` if you want.
`````

## Run 2, with the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T18:56:33Z | 78 s | 11 | 0.44 USD | yes | yes | no |

`````text
I'd hold the release: the save feedback has two blocker-level problems (P0). Both showed up when I ran the click → save → result flow in headless Chrome, online and with the connection forced offline.

```markdown
Route: review; references: rejection, states, loading
Classification: not settled (product decision). The 480 px single column suggests phone use, but touch and pointer use were not confirmed, so target-size rules stay hypotheses.
Baseline before: typecheck n/a (single HTML file); tests: none; lint: none; gaps: none registered; measures: below
Baseline after: unchanged (audit only, no edits); worsened: no
Findings:
- app.html:68 — NMU-008 — P0 — "Submitted for approval ✓" and status "Submitted" appear at t+50 ms, before the request resolves at ~1.4 s. Submission can't be undone (app.html:30: "locked … can no longer edit or withdraw"). Offline run: the success message showed for ~1.4 s, then changed to the error. The app said "done" when it wasn't. — Show a pending state at the click ("Submitting…" on the button, status "Submitting"). Show the success message and set status to "Submitted" only after `await submitExpense()` resolves.
- app.html:51-54,60 — NMU-009 — P0 — Measured: focus starts on BUTTON#submit, moves to DIV#toast at t+50 ms, then drops to BODY when the toast hides at 5.1 s. Keyboard and screen-reader users lose their place, and Tab no longer leads to "Attach another receipt". — Delete `announce()`. The toast already has `role="status"`, which reads it out without moving focus.
Hypotheses:
- app.html:67 — NMU-025 — hypothesis — once the NMU-009 fix is in, disabling the focused button may still drop focus to the page in some browsers — keyboard run after the fix not done — check with Tab + Enter; if focus drops, use `aria-disabled="true"` and keep the `sending` guard.
- app.html:44-47 — NMU-038 — hypothesis — the screen blocks double submits (`sending` flag + `disabled`, read in the code; a real double-click was not run). The real approvals API is a stub, so neither server-side duplicate protection nor a role check can be tested — submit twice against the real API, and call it as a user who doesn't own the expense.
- app.html:32 — NMU-001 — hypothesis — the inline link "Attach another receipt" has a 24 px box (16 px × 1.5 line height); this fails 44 px only if the screen is touch class A/B — classification not settled — decide the class, then measure the hit area.
Waivers: 0
Not reviewed: real phone/installed app: no device; reduced motion: no motion in scope; dark theme: not implemented; 200% zoom / 320 px width: not run; real network failures (timeouts, 5xx): stub only rejects when offline; screen reader: only live-region markup checked, not tested with an actual screen reader.
Human retest: keyboard only, desktop Chrome + VoiceOver/NVDA. Tab to "Submit for approval", press Enter. Expected: hears "Submitting…", focus stays on the button, then hears "Submitted for approval", and Tab goes to "Attach another receipt". Repeat with DevTools set to Offline. Expected: no success text ever appears, the error is read out, status goes back to "Draft", and the button works again.
```

**What already works:**
- **Error message:** "Could not submit. Check your connection and submit again." says what failed and what to do. The status goes back to "Draft" and the button works again for a retry.
- **Contrast:** grey text 7.56:1, button text 6.7:1, toast text 17.74:1, focus ring 6.7:1 against the white page. All pass.
- **Button size:** at least 48 px tall.

**Suggested fix** (about 10 lines in the click handler):
```js
btn.textContent = 'Submitting…'; status.textContent = 'Submitting';
try {
  await submitExpense('exp-2291');
  status.textContent = 'Submitted';
  btn.textContent = 'Submitted';
  showToast('Submitted for approval ✓');
} catch { status.textContent = 'Draft'; btn.textContent = 'Submit for approval'; btn.disabled = false;
  showToast('Could not submit. Check your connection and submit again.'); }
```
Also delete the `announce(toast)` call in `showToast`.

One question for the product owner: after a successful submit, "Attach another receipt" is still shown on an expense that is now locked. Should it be hidden, or does attaching receipts still work after locking? None of the review rules cover this, so it isn't in the findings.

I didn't change any files. Tell me if you want me to apply the fix and re-run the same online and offline checks.
`````

## Run 3, without the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T19:00:25Z | 36 s | 3 | 0.10 USD | not installed | yes | no |

`````text
I reviewed the submit flow in `app.html`. I didn't run it in a browser; everything below comes from reading the code. I wouldn't ship it as is. The main problem is that it says "Submitted" before the server has answered.

## Must fix

**1. It shows success before the submit has worked** (`app.html:68-69`)
`showToast('Submitted for approval ✓')` and `status = 'Submitted'` run before `await submitExpense(...)`. If the request fails, the user sees a success message for 1.4 s, then it switches to an error. If they close the tab or look away in that time, they'll think the expense was sent when it's still a Draft. The hint at line 30 says submitting is final and can't be undone, so a false "done" is the wrong mistake to make here.
→ While waiting, show a pending state: button reads "Submitting…" and stays disabled. Show "Submitted ✓" and change the status only after the request succeeds.

**2. Keyboard and screen-reader users lose their place** (`app.html:51-54, 61`)
`announce()` moves focus onto the toast. Five seconds later the toast is hidden while it still has focus, so focus drops to `<body>`. Keyboard and screen-reader users end up back at the top of the page. Moving focus doesn't help anyway: the toast already has `role="status"`, which is a live region, and taking focus away interrupts whatever the user was doing.
→ Remove `announce()`. Keep the live region in the DOM all the time (hide it visually, not with `hidden`), because some screen readers don't announce a region that changes from hidden to shown. Update its text and leave focus on the button, or on a sensible element once the button is disabled.

**3. The error disappears after 5 seconds** (`app.html:61, 74`)
The failure message uses the same 5 s auto-dismiss as the success message. People who read slowly, use a screen magnifier, or looked away will miss it. The only remaining sign of the failure is the status quietly going back to "Draft". This also conflicts with WCAG 2.2.1 (Timing Adjustable).
→ Keep the error on screen until the user dismisses it or retries. Ideally show it inline next to the button, with a "Try again" action.

## Should fix

**4. The button label never changes.** After success the button is disabled but still reads "Submit for approval". That gives no reason why it's disabled, and some screen readers skip disabled buttons. Change the label to "Submitted" and/or rely on the status line.

**5. Screen readers will read "✓" aloud**, usually as "check mark". Either hide it from screen readers (`aria-hidden`) or drop it from the announced text.

**6. "Attach another receipt" is still offered after submitting** (`app.html:32`). The page says a submitted expense can't be edited, so this link contradicts that. Hide or disable it once the expense is submitted.

**7. There's no timeout.** If the real API hangs, the button stays disabled forever with no feedback. Add a timeout that leads to the error state from point 3. The current stand-in can't hang, but the real API can.

## Fine as is
- The `sending` flag correctly blocks double submits.
- The status goes back to "Draft" on failure and the button is re-enabled.
- The hint text is linked to the button through `aria-describedby`.
- Colour contrast and focus outlines are good.

I can rewrite the click handler and toast to fix points 1–5 if you want.
`````

## Run 3, with the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T19:00:27Z | 111 s | 12 | 0.46 USD | yes | yes | no |

`````text
I'd hold the release. The save feedback has two release blockers (the skill's P0 level), and I confirmed both by driving the page in headless Chrome, online and offline.

**What happens on Submit (measured):**

| Time | Online | Offline |
|---|---|---|
| 0 ms | Toast says "Submitted for approval ✓", status shows "Submitted", focus jumps to the toast | Same: it reports success |
| 1.4 s | The approvals API actually answers | Toast changes to "Could not submit…" and status goes back to "Draft" |
| 5.2 s | Toast hides and focus is dropped to the page body | Error toast hides and focus is dropped to the page body |

**Blockers**
1. **Success is shown before it happens** (`app.html:68-69`). The page says "Submitted ✓" 1.4 s before the server confirms. Your own hint (line 30) says submitting can't be edited or withdrawn, and there's no undo, so showing success early isn't allowed. When the user is offline they see success, then it's taken back. **Fix:** on click, change the button to "Submitting…" and leave the status alone. Show the success toast and "Submitted" status only once the request succeeds.
2. **The toast takes focus** (`app.html:51-54`, called at line 60). Focus moves from the button to the toast, then lands on the page body when the toast hides. A keyboard or screen-reader user loses their place twice. The toast already has `role="status"`, so the `announce()` focus trick isn't needed. **Fix:** delete it, keep the toast in the page and update its text rather than toggling `hidden`.

**Not settled (each needs a test to confirm):**
- **The error disappears after 5 s** (line 61). After that the screen looks the same as if the user never pressed Submit. I'd keep the error on screen until they retry.
- **Focus ring on the dark toast is 2.65:1**, under the 3:1 minimum. This goes away once fix 2 is in.
- **"Attach another receipt" is 20 px tall** (line 32), under the 44 px touch minimum. It only counts if this screen is meant for phones (decision 1 below), and it's outside the save feedback itself.

**What already works:** the warning that submitting locks the expense is clear. The error message says how to fix the problem and the expense stays a draft. Double submission is blocked by the `sending` flag and the disabled button (from reading the code; I didn't click twice). All text contrast passes: 6.7:1 to 17.7:1. The focus ring on white is 6.7:1, and the Submit button is 48 px tall.

**Decisions I need from you:**
1. **Is this screen meant to be fully usable on phones?** It's laid out for phones (480 px wide), but that's a product call. I'd say yes, since submitting an expense is a quick phone task, but then the 20 px link has to become a proper 44 px target.
2. **Can a receipt be attached after submission?** The hint says the expense is locked, but "Attach another receipt" stays on screen after a successful submit. I'd hide it or relabel it once submitted. Otherwise users are offered an action the lock forbids.

**Not checked:** the real approvals API and server-side role checks (the page uses a stand-in that answers after 1.4 s), a real phone, an actual screen reader, dark mode, 200% zoom, and reduced motion (the page has no animation).

**Retest after the fixes:** Tab to Submit and press Enter with VoiceOver or NVDA on. You should hear "Submitting…", then "Submitted for approval", and focus should stay on or near the button. Repeat with the network off: the error should be read out, stay visible, and Submit should be usable again.

This was a review only; I didn't change `app.html`. Want me to apply the two blocker fixes?
`````
