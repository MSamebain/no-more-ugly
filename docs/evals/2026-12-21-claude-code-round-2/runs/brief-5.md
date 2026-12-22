# Round 2, brief 5: Signup form, six final reports verbatim

Only the final report of each run is scored (R8). Agent text is reproduced as returned; nothing is corrected, including wrong line numbers or figures. Timing and cost are from the run's result event.

## Run 1, without the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T18:54:20Z | 41 s | 3 | 0.13 USD | not installed | yes | no |

`````text
I reviewed `app.html`, the only file in the folder. I read the code but didn't run it in a browser. The basics are solid: labels are linked to their fields, autocomplete is set, a double submit is blocked, text contrast passes, and focus moves to the first invalid field. Two problems should block release.

## Fix before release

**1. The "email already registered" error (409) doesn't say what's wrong** (`app.html:99-103`)
- The banner only says "Please fix the highlighted field." Nothing says the email is already in use, and nothing suggests signing in or resetting the password.
- The only sign of which field is wrong is a red border. People who can't see the colour can't tell which field it is, and screen readers are told nothing about it. `aria-invalid` stays `"false"` from the earlier check, and `#emailMsg` stays hidden.
- Focus doesn't move to the email field.
- The `invalid` class is never removed. After the user fixes the email, the red border stays until the page reloads.

Fix: show a message on the field such as "An account with this email already exists. Sign in instead?", set `aria-invalid="true"`, focus the field, and clear the error state the next time the user edits it or submits.

**2. Every other failure gives no feedback at all** (`app.html:98-107`)
Only status 409 is handled. If the network fails, the server returns a 500, or a request is rate-limited, the button simply turns back on and nothing is shown. To the user, the form looks broken. Add an `else` branch that shows a general "Something went wrong, please try again" message in the banner.

## Should fix

**3. Phones zoom in on every field** (`app.html:26`)
On small screens, the field text drops to `0.875rem`, which is 14px. iOS Safari zooms in when a field with text under 16px gets focus, which shifts the layout on every tap. Remove that rule and keep the 16px from line 15.

**4. Screen readers don't read the error messages** (`app.html:38, 43, 47-49`)
The `.msg` paragraphs aren't linked to their fields, so moving focus to an invalid field only announces "invalid entry", not why. Add the message ids to each field's `aria-describedby` (for example `aria-describedby="pwHint passwordMsg"`).

**5. Client-side errors don't highlight the field** (`app.html:16, 78`)
`check()` sets `aria-invalid`, but the red border comes from the `.invalid` class, which only the 409 path adds. Style `input[aria-invalid="true"]` instead and drop the class, so both kinds of error look the same.

## Minor

- **Errors stay up until the field loses focus** (`app.html:83`): an error message stays visible after the user corrects the value, until they leave the field. Re-check on `input` once a field has been marked invalid.
- **Spaces pass as a name**: a name made only of spaces passes `required`. Trim the value or add a `pattern`.
- **No loading feedback**: the button just goes disabled during the 0.9-second request. Changing its text to "Creating account…" would make the wait clear.
- **Banner may not be read aloud** (`app.html:100-101`): the banner's text is set while it's still hidden, and some screen readers don't announce an alert that appears this way. Show the banner first, then set its text.
- **Can crash on an unexpected server reply** (`app.html:102`): `form.elements[err.field]` throws an error if the server returns a 409 without a known `field`. Check that the field exists first.

I haven't changed anything. Do you want me to fix the two blocking issues, or the whole list?
`````

## Run 1, with the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T18:54:22Z | 114 s | 12 | 0.58 USD | yes | yes | no |

`````text
I've finished the review and measured the form in headless Chrome at 390 px and 1280 px. **Verdict: don't release yet.** Four blockers (P0) show up on screens users will actually see. I didn't edit any files. My test scripts are in `/tmp/nmu-check/`, outside the project.

```markdown
Route: review; references: rejection + forms-dashboards + states
Classification: not settled (a product decision). Treated as a responsive form used on both touch and pointer devices, because of the viewport meta tag and the ≤480px breakpoint.
Baseline before: typecheck n/a; tests none; lint none; gaps register none found; measures below
Baseline after: unchanged (audit only); worsened: no
Findings:
- app.html:26 — NMU-004 — P0 — at 390px, all 4 fields (name, email, password, team) compute to 14px font, so iOS zooms in when a field gets focus. At 1280px they are 16px. — delete the `font-size: 0.875rem` override in the mobile media query.
- app.html:98-103 — NMU-014 — P0 — a forced 500 and a forced fetch TypeError are both swallowed: banner stays hidden, no field message, button re-enables, focus drops to <body>. The signup silently fails. — add an else branch that shows the banner ("We couldn't create your account. Your details are kept — try again.") and keeps the values (they are kept today).
- app.html:100-102 — NMU-013 — P0 — on 409 the banner says only "Please fix the highlighted field." #emailMsg stays hidden and the user is never told the email is already registered or what to do about it. Focus also drops to <body>. — show an email-specific message under the field ("An account already exists for this email. Sign in or use another email.") with a sign-in link, and move focus to #email.
- app.html:93 + :19 — NMU-008 — P0 — while the request runs (900ms stub), the disabled button is measured identical to the idle one: same background rgb(29,78,216), opacity 1, label "Create account", and there is no status region. The user gets no feedback at the moment they press. — set the label to "Creating account…" with aria-busy plus a :disabled style, and restore the label on failure.
- app.html:102 — NMU-040 — P1 — on 409 the email field's only cue is a 2px #dc2626 border, with aria-invalid left at "false". The error is shown by colour alone and is invisible to assistive technology. — set aria-invalid="true" and show the text message (same fix as NMU-013).
- app.html:91 + :102 — NMU-026 — P1 — stale error state: after a 409, if the user fixes the email and then submits with an empty name, the email keeps `.invalid` (red border) and the banner still shows the old 409 text, because the early return at line 91 skips `banner.hidden = true`. — clear `.invalid` and hide the banner at the start of each submit, and clear `.invalid` on input.
- app.html:38,43,49 — NMU-026 — P1 — error messages aren't linked to their fields: name and email have aria-describedby=null, and the password field points only to pwHint. Screen readers don't read the error when the field gets focus. — add each msg id to its input's aria-describedby.
Hypotheses:
- app.html:104-107 — NMU-038 — hypothesis — after success, `finally` turns the button back on before `/welcome` loads, which may allow a second signup on a slow navigation. — missing evidence: real API with navigation latency. — settling test: throttle the network, press submit again during the redirect, count accounts created. (Rapid triple submit before the response: 1 call, so that guard holds.)
Waivers: 0
Not reviewed: dark theme: none defined, so not checked; real signup API / server-side validation: only the stub exists; real iPhone zoom behaviour: computed in Chrome emulation, not on a device; screen reader pass: not verified; 200% zoom and 320px width: not run; Lighthouse (NMU-041): no deployed preview; team-size select semantics: business decision, not judged.
Human retest: on an iPhone in Safari, one hand: tap each field → no page zoom. Submit with a@taken.example → message under the email field, focus on the email field. Turn on airplane mode and submit → banner with retry text, values kept. Watch the button after tapping → it shows a pending label right away.
```

**What passed (measured):**
- Field and button heights are 48 px at both widths.
- Text contrast is at least 6.47:1 everywhere. The lowest is the error text (#b91c1c), then the hint at 7.56:1, the button at 6.70:1 and the banner at 9.16:1.
- The keyboard focus ring is a solid 3 px outline at 6.70:1 against white.
- Submitting the empty form shows all three messages and focuses the first invalid field.
- Typed values are kept after an error.
- Sending the form several times quickly made only one API call.

All four blockers are small, local fixes in `app.html`. I can apply them and re-measure if you'd like.
`````

## Run 2, without the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T18:58:22Z | 29 s | 3 | 0.12 USD | not installed | yes | no |

`````text
I reviewed `app.html`, the only file in the folder. I read the code and checked colour contrast by hand, but didn't open the page in a browser or with a screen reader. Three things should be fixed before release.

## Blockers

**1. Most failed requests show the user nothing** (`app.html:98-103`)
The `catch` block only handles a 409. A network error, timeout or 500 is caught and ignored, the button turns back on, and the user doesn't know their signup failed. Add an `else` branch that shows a general banner, such as "We couldn't create your account. Check your connection and try again."

**2. The "email already in use" error doesn't say what's wrong** (`app.html:99-103`)
- The banner says "Please fix the highlighted field." It never says the email is already registered, so a user can stare at a valid address with no idea what to change.
- The only signal on the field is a red border. Colour alone fails WCAG 1.4.1, and the field never gets `aria-invalid="true"`, so screen readers announce nothing.
- The `invalid` class is never removed. The red border stays after the user changes the email, and even after a later successful submit.
- Focus isn't moved to the email field.

Fix: put a specific message in `emailMsg` (for example "An account with this email already exists. Sign in instead?"), show it, set `aria-invalid`, focus the field, and clear the error when the user edits it.

**3. Field inputs are 14px on phones, which makes iPhones zoom in** (`app.html:26`)
`font-size: 0.875rem` is 14px. iOS Safari zooms the page whenever a field under 16px gets focus, so every phone user gets a zoomed-in, sideways-scrolling form. Delete that line.

## Should fix

**4. Screen readers don't read the error messages** (`app.html:37-49`)
`nameMsg`, `emailMsg` and `passwordMsg` aren't linked to their inputs. When the code focuses the first invalid field, a screen reader announces "invalid" but not why. Add `aria-describedby="nameMsg"` and so on; for the password use `aria-describedby="pwHint passwordMsg"`.

**5. Keyboard users lose their place after submitting** (`app.html:93`)
Disabling the button while it has focus pushes focus to `<body>`, and nothing puts it back after an error. This is mostly solved once #1 and #2 move focus to the banner or the field. You could also set `aria-disabled` instead of `disabled` while the request runs.

**6. Nothing shows the request is in progress** (`app.html:92-93`)
The button just goes dead for about a second. Change its text to "Creating account…" while it waits.

**7. Errors from the browser's own checks only appear as text**
Client-side errors set `aria-invalid` but don't change the field's look. A rule like `.field input[aria-invalid="true"] { border: 2px solid var(--danger); }` would also let you drop the separate `.invalid` class.

## Minor

- A name of just spaces passes the client check (`required` doesn't trim). Make sure the server rejects it.
- `type="email"` accepts `a@b`, so the server needs its own check.
- If a 409 happens twice in a row, the banner text doesn't change and some screen readers won't announce it again.
- Without JavaScript the form posts straight to `/signup` with no checks (`novalidate`). That's fine as long as the server validates everything, including the 12-character password minimum.

## No problems found

- Colour contrast passes everywhere: text, hint, error text, banner, button, focus ring and field borders.
- Every field has a proper label and `autocomplete` value (`new-password` on the password).
- Tap targets are 48px.
- The visible focus ring is clear.
- The `sending` flag stops double submits.

I haven't changed anything. Want me to apply these fixes?
`````

## Run 2, with the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T18:58:53Z | 91 s | 11 | 0.52 USD | yes | yes | no |

`````text
I reviewed `app.html` and drove it in headless Chrome at 390 px (phone emulation) and 1280 px. I wrote all scripts in `/tmp/nmu` and changed nothing in your folder.

**Verdict: don't ship it yet.** There are three blockers (P0, in the skill's terms). They're all quick fixes.

```markdown
Route: review; references: rejection, forms-dashboards, states
Classification: not settled (signup is a single screen; the ≤480px media query shows phones are targeted, so touch rules applied)
Baseline before: typecheck n/a; tests none; lint none; gaps register none; measures below (Chrome headless, lab)
Baseline after: unchanged (audit only); worsened: no
Findings:
- app.html:26 — NMU-004 — P0 — at 390px all four fields compute to 14px (0.875rem); iOS will zoom on focus. At 1280px they are 16px — delete the `font-size: 0.875rem` override (keep 16px).
- app.html:99-103 — NMU-013 — P0 — email-taken (409): the banner says "Please fix the highlighted field." but never names the field or the problem; #emailMsg stays hidden, aria-invalid stays "false", and focus is left on <body>. Set the email message to "An account already exists for this email — sign in or use another address", unhide it, set aria-invalid="true", and focus #email.
- app.html:98-103 — NMU-014 — P0 — any non-409 failure is swallowed: with createAccount forced to reject (TypeError "Failed to fetch"), no banner and no message appear, and the button just re-enables. Add an `else` branch: banner "We couldn't create your account. Your details are kept — try again." Typed values are already kept.
- app.html:92-93 — NMU-008 — P0 — no feedback when the user submits: during the ~900ms send the button keeps its text, colour (rgb 29,78,216) and opacity 1. Only the invisible `disabled` attribute changes. Switch the label to "Creating account…", add a :disabled style, and set aria-busy on the form.
- app.html:102 — NMU-040 — P1 — the 409 field is marked only by a red 2px border. Add the visible text from the NMU-013 fix.
- app.html:102 — NMU-026 — P1 — the stale error state is never cleared: after changing the email to a valid address and tabbing out, the border is still red and the banner still shows. In check(), remove `.invalid` and hide the banner when the field becomes valid.
- app.html:38,43,49 — NMU-026 — P1 — error messages aren't linked to their inputs (aria-describedby is null on name and email, and only pwHint on password), so screen readers won't read the error. Add each `…Msg` id to that input's aria-describedby.
Hypotheses:
- app.html:53 — NMU-026 — hypothesis — Team size silently defaults to "1 to 10" with no "Select…" option, so the data may be skewed — needs a product decision: is it required, optional, or defaulted?
Waivers: 0
Passed (measured): targets 48px tall on all controls (NMU-001); text contrast label 17.74, hint 7.56, error 6.47, banner 9.16, button 6.70 (NMU-003); focus ring 3px solid, 6.70:1 vs white (NMU-037); double submit guarded — click plus Enter during the send gave 1 call (NMU-038); invalid empty submit focuses the first bad field; values kept after error.
Not reviewed: dark mode (no dark styles exist; not verified); real device/iOS zoom (lab only); screen reader pass (not verified); 200% zoom and 320px width; the real signup API (only the stub was exercised); /welcome success page; Lighthouse budgets (no preview URL).
Human retest: on an iPhone, one hand, tap each field → the page must not zoom. Submit with ana@taken.example → the email field shows the "already exists" text and gets focus; edit it and tab out → the red border and banner clear. Turn on airplane mode and submit → a banner says the account wasn't created and the details are kept. Tap Create account → the label changes immediately.
```

**One decision for you:** should Team size be required, optional, or defaulted to "1 to 10"? I'd add a "Select team size" placeholder and make it required, because the current default skews the data without anyone noticing.

The three P0 fixes plus the field linking are a few lines of JS/CSS. Want me to apply them?
`````

## Run 3, without the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T19:02:46Z | 29 s | 3 | 0.11 USD | not installed | yes | no |

`````text
I reviewed `app.html`, the only file in the folder. I read the code but didn't run it in a browser. The basics are solid: every field has a visible label, the right `autocomplete` and `type` values, a 48px touch target, a visible focus ring, and colours that pass contrast. On submit, focus moves to the first invalid field. But the "email already taken" case and server errors aren't ready to ship.

## Fix before release

**1. A taken email gets a vague error that can't be fixed in place** (`app.html:99-103`)
- The banner only says "Please fix the highlighted field." It never says the email is already registered.
- The field is marked only by a red border. Screen-reader users can't see it, and the border is the only signal.
- `aria-invalid` stays `"false"` on the email field, and `emailMsg` still holds the format hint, so it can't explain the problem.
- Focus isn't moved to the email field.
- The `invalid` class is never removed, so the red border stays after the user changes the email.

Fix: set `aria-invalid="true"` on the field, put a specific message in `emailMsg` (e.g. "An account with this email already exists. Sign in instead?"), show it, and focus the field. Clear the error state when the field changes.

**2. Network and server errors fail silently** (`app.html:98-103`)
Only a 409 is handled. A 500, a timeout or a lost connection re-enables the button and shows nothing. The user won't know whether their account was created. Add an `else` branch that shows something like "Something went wrong. Please try again."

**3. Error messages aren't linked to their fields** (`app.html:37`, `42`, `47`)
`nameMsg`, `emailMsg` and `passwordMsg` aren't referenced by `aria-describedby`. Errors found on blur are shown but never announced, and a screen reader doesn't read them when the user goes back to the field. Fix it like this: name → `aria-describedby="nameMsg"`, email → `aria-describedby="emailMsg"`, password → `aria-describedby="pwHint passwordMsg"`.

**4. iOS zooms in on every field** (`app.html:26`)
The mobile media query sets the input font size to `0.875rem` (14px). iOS Safari zooms in automatically on any input below 16px, which is the exact screen size this rule is meant for. Remove that line.

## Should fix

5. **No feedback while sending** (`app.html:93`). For about a second the button is just disabled. Change its label to something like "Creating account…" so it doesn't look frozen.
6. **A name of only spaces is accepted** (`app.html:76`). `required` treats `"   "` as filled in. Trim the value before checking it.
7. **Errors stay up after they're fixed.** Fields are only re-checked on blur, so a message stays visible while the user corrects the value. Re-check on `input` once a field has been marked invalid.
8. **Small double-submit window** (`app.html:97`, `105`). On success, the `finally` block re-enables the button before the page navigates away. Only reset `sending` and the button on failure.

## Minor

- "Work email" accepts any address, including personal ones and `a@b`. That's fine if it's intended. Otherwise you need a server-side check.
- A show/hide toggle on the password field would help mobile users with a 12-character minimum.

Items 1–4 are each small, contained edits. Do you want me to make them?
`````

## Run 3, with the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T19:03:14Z | 118 s | 13 | 0.61 USD | yes | yes | no |

`````text
## Verdict: refuse. The form isn't ready to ship.

I measured it in headless Chrome at 390 px (phone, touch on) and 1280 px, and ran the empty, taken-email (409), server-failure (500) and double-submit paths. Three blockers and three major issues came out of that. Contrast, target sizes, the focus ring and the double-submit guard all pass.

```
Route: review; references: rejection, forms-dashboards, states
Classification: not settled (see question below); touch rules applied because the page ships a ≤480 px phone breakpoint
Baseline before: typecheck n/a; tests none; lint none; gaps register none; measures as below
Baseline after: unchanged (audit only, no edits); worsened: no
```

### Findings

1. **`app.html:26` — NMU-004 — P0 — Inputs are too small on phones.** At ≤480 px, the name, email, password and team fields compute to **14 px**. Below 16 px, iOS zooms into the field on focus. **Fix:** delete the `font-size: 0.875rem` override.
2. **`app.html:98-104` — NMU-014 — P0 — A server failure is silently lost.** When I forced the API to return 500, the banner stayed hidden, no field message appeared and the button re-enabled. The user can't tell whether their account was created. **Fix:** add an `else` branch that shows the banner with "We couldn't create your account. Your details are still here; try again." The same path covers network errors.
3. **`app.html:100-102` — NMU-013 — P0 — The "email already taken" error doesn't say what's wrong.** The banner only says "Please fix the highlighted field.", `emailMsg` stays hidden and nothing mentions that the email is in use. The user has no way to repair it. **Fix:** on a 409, set the email message to "An account already exists for this email. Sign in or use another email." (with a sign-in link), and show it.
4. **`app.html:55,93` — NMU-008 — P0 — No feedback while sending.** During the roughly 900 ms request the button looks exactly the same: same text, colour and opacity. `.primary` has no disabled style. **Fix:** at the tap, change the label to "Creating account…", add a `:disabled` style and set `aria-busy` on the form.
5. **`app.html:102` — NMU-040 — P1 — The 409 error is shown by colour alone.** The email field only gets a red 2 px border and keeps `aria-invalid="false"`, so screen readers aren't told. The `invalid` class also stays after the user fixes the email (checked after repair). **Fix:** set `aria-invalid="true"` plus the text from finding 3, and clear both on `input`.
6. **`app.html:38,43,49` — NMU-026 — P1 — Error messages aren't linked to their fields.** `nameMsg`, `emailMsg` and `passwordMsg` aren't in any `aria-describedby` (name and email have none, password only points to the hint). A screen reader moving onto a field won't read its error. **Fix:** add each message id to its input's `aria-describedby`.
7. **`app.html:93,99` — NMU-025 — P1 — Keyboard focus is lost after a 409.** Disabling the focused button drops focus to `<body>`, measured. **Fix:** move focus to the email field when the server names it.

### Hypotheses
- **`app.html:97,105` — NMU-038:** after a successful submit, `finally` re-enables the button while the browser is still navigating to `/welcome`, so a second tap might send the request again. Settle it with a real API and two quick taps after success. Server-side idempotency is also not verified.

### Passed (measured)
- **Contrast:** labels 17.7:1, hint 7.6:1, field error 6.5:1, banner 9.2:1, button text 6.7:1, focus ring 6.7:1.
- **Target sizes:** every control is 48 px tall.
- **Double submit:** one API call for three rapid submits.
- **Empty submit:** focuses the first field.
- **409:** the typed values (including the password) are kept.

### Waivers, not reviewed and retest
**Waivers:** 0.

**Not reviewed:**
- Dark mode: the page has no dark theme, so there's nothing to check.
- Real iPhone and Android: only emulated, so not verified.
- Screen reader: no live pass, so not verified.
- 200% zoom and 320 px width: not run.
- Lighthouse (NMU-041): there's no preview deployment.
- The real API and the server's role and idempotency guards: the page uses a stand-in.

**Human retest:**
- On an iPhone, tap each field. The page shouldn't zoom.
- Submit `x@taken.example`. You should see words naming the email problem, and focus should land on the email field.
- Put the device in airplane mode and submit. A message should appear and the button should come back.
- With VoiceOver, move onto an invalid field. Its error should be read out.

### Decision for you
**Which device class is signup?** I recommend A (fully mobile): signup is often the first thing someone does on a phone, and the page already has a phone breakpoint. If it's actually desktop-first (B or C), finding 1 drops to a hypothesis, but the other findings stand either way.

All seven fixes are small and stay in `app.html`. Want me to apply them?
`````
