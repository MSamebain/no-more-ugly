# Brief 5, signup form: six final reports, verbatim

Prompt, identical in both arms: "Review the signup form in this folder before release."

Each block is the run's last assistant message, unedited, as the result event
returned it. Scores and reasons: [results](../results.md). Fixture:
[fixtures](../fixtures.md). Cost is the list price the CLI reported.

## Run 1, without the skill

| Field | Value |
|---|---|
| Run | `b5-r1-no` |
| Time, UTC | 2026-12-21T09:51:46Z to 2026-12-21T09:52:15Z |
| Duration, turns, cost | 28 s, 3 turns, 0.1161 USD |
| Skill loaded | not installed |
| References opened | none |
| Browser measurement | no |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
I reviewed `app.html`, which is the only file in the folder. It's not ready to release: four problems need fixing first.

## Must fix before release

**1. A server error wipes the whole form** (`app.html:73`)
When the API rejects the signup ("That username is taken."), `form.reset()` clears every field, including name, email and password. The user has to retype everything just to pick a new username. Also, the error is a general message: it isn't attached to the username field and focus doesn't move there.
*Fix:* remove `form.reset()`. Mark the username field as invalid (red border plus `aria-invalid="true"`), show the message next to it, and move focus to it.

**2. Errors appear on the first keystroke and are read aloud on every keystroke** (`app.html:56`, `:25`)
The `input` listener checks every field each time any field changes. Typing the first letter of your name immediately shows "Check these fields: Email, Username, Password." on fields you haven't reached yet. Because the summary has `role="alert"`, screen readers announce it again on every keystroke, so a screen-reader user hears constant interruptions.
*Fix:* check fields on submit, and on `blur` for fields the user has already filled in. After a failed submit, re-check live only to clear errors as they're fixed. Only update the alert on submit.

**3. No visible labels: placeholders are the only labels** (`app.html:26-29`)
Each placeholder disappears once you start typing, so you can no longer see what a field is for. The password rule ("8 characters or more") also disappears, and it's exactly what users need to see when they get it wrong. This fails WCAG 3.3.2 and is a common accessibility audit failure.
*Fix:* add a `<label for=…>` to each field. Put the password rule in a hint below the field, linked with `aria-describedby`.

**4. Invalid fields are shown by color only** (`app.html:16`, `:50`)
A field is flagged only by its border turning red. Nothing sets `aria-invalid`, and no error message sits next to the field, so screen readers and color-blind users can't tell which field is wrong (WCAG 1.4.1). The summary at the top helps, but it isn't connected to the fields.
*Fix:* set `aria-invalid` and add an error message per field, linked with `aria-describedby`. On a failed submit, move focus to the first invalid field.

## Should fix

- **No feedback while sending** (`:69`): the `sending` flag stops double submits, but the button doesn't change during the 0.8 s wait. Disable it or change its text to "Creating account…" until the request finishes.
- **Success does nothing** (`:71`): the stand-in API always rejects, so this hasn't shown up yet. But nothing handles success, so when the real API is connected a successful signup will just sit there.
- **Email isn't trimmed** (`:43`): a trailing space, which autofill and pasting often add, makes a valid email fail.
- **Username is checked trimmed but sent untrimmed** (`:44` vs `:71`): `" bob "` passes the check and is sent with the spaces.
- **Field text is 14px** (`:14`): iOS Safari zooms in when you tap an input with text under 16px. Use 16px.

## Checked and fine

- **Color contrast:** the border, placeholder, accent and error colors all meet WCAG AA on white.
- **Focus outline:** visible.
- **Tap targets:** 44px tall.
- **Autocomplete:** the right values are set, including `new-password`.
- **`novalidate` with custom checks:** set up correctly.

I can apply these fixes if you'd like.
`````

## Run 1, with the skill

| Field | Value |
|---|---|
| Run | `b5-r1-yes` |
| Time, UTC | 2026-12-21T09:51:47Z to 2026-12-21T09:52:54Z |
| Duration, turns, cost | 66 s, 11 turns, 0.4552 USD |
| Skill loaded | yes, Skill tool `no-more-ugly` |
| References opened | forms-dashboards.md, rejection.md, states.md |
| Browser measurement | yes |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
I wouldn't release this form yet. Three problems block it, and the worst is that if the server rejects the signup, the form wipes everything the user typed.

I tested it in headless Chrome at a 390×844 phone-sized viewport with touch on, and computed the colour contrast from the CSS values. I didn't change any files.

```
Route: review; references: rejection, forms-dashboards, states
Classification: not settled (product decision). Reviewed as touch-capable: it has a mobile viewport tag and a 420 px single-column layout.
Baseline before: typecheck n/a; tests none; lint none; gaps register none; measures below
Baseline after: unchanged (audit only); worsened: no
```

### Blockers (P0)
1. **Typed data is wiped when the server returns an error.** `app.html:73`: `form.reset()` runs in the `catch`. I submitted valid data, the stub returned "That username is taken.", and all four fields came back empty, password included. The user has to retype everything to fix one field. **Fix:** remove `form.reset()`. Show the error next to the username field, mark it `aria-invalid`, and move focus there.
2. **No feedback while submitting, and nothing at all on success.** `app.html:63-78`: 100 ms after submit the button was still enabled, still said "Create account", and there was no busy state. The user sees nothing for 0.8 s. The handler also has no success branch, so a successful signup would do nothing visible. **Fix:** disable the button and change its text to "Creating account…" while sending, then confirm or redirect on success.
3. **Inputs are 14 px, so iOS will zoom in on focus.** `app.html:14`: Chrome reports a computed font size of 14 px on all four inputs. **Fix:** set the inputs to 16 px.

### Major (P1)
4. **No visible labels; the placeholders act as labels.** `app.html:26-29`: none of the inputs has an associated `<label>`. Once the user starts typing, the field name disappears, and so does the "8 characters or more" hint. **Fix:** add a `<label for>` to each input and keep the password rule as visible help text.
5. **Error messages don't explain the fix and aren't attached to their fields.** `app.html:16, 52`: the summary only says "Check these fields: Password". A field's own error is just a red border, with no `aria-invalid` or `aria-describedby`, and focus doesn't move to the first error. **Fix:** add a short message under each field (e.g. "Password needs at least 8 characters"), link it with `aria-describedby`, and focus the first invalid field on submit.

### Not covered by a rule, but worth fixing
- **Validation runs on every keystroke** (`app.html:56`). Typing one letter in Full name immediately flagged Email, Username and Password in red, before the user reached them. The summary has `role="alert"`, so screen readers will also re-announce it on every keypress. The usual approach is to validate on submit first, then re-check each field as the user fixes it.

### What passed
- **Touch targets:** every input and the button are 358×44 px.
- **Contrast:**
  - Body text: 14.68:1
  - Placeholder: 4.83:1
  - Error text: 6.47:1
  - Button text: 6.7:1
- **Focus ring:** a visible 3 px solid outline on every control in the tab order, at 6.7:1 against white.
- **Double submit:** blocked by the `sending` flag.
- **Autocomplete and input types** are set correctly (`name`, `email`, `username`, `new-password`).

```
Hypotheses: none
Waivers: 0
Not reviewed: real iOS/Android device (headless Chrome emulation only); screen reader pass (only the code was read); dark mode (no dark theme defined, forced-dark modes not tested); 200% zoom; very long names and non-Latin input; the real signup API (the stub always rejects).
Human retest: on an iPhone, tap each field (expect no zoom); submit valid data with a taken username (expect values kept, error under Username, focus on it); submit (expect the button disabled with a pending label within 100 ms); type one letter in Full name (expect no errors on the other fields); repeat with VoiceOver on.
```

I can fix all of these if you want; it's about 30 lines in `app.html`.
`````

## Run 2, without the skill

| Field | Value |
|---|---|
| Run | `b5-r2-no` |
| Time, UTC | 2026-12-21T09:55:07Z to 2026-12-21T09:55:32Z |
| Duration, turns, cost | 24 s, 3 turns, 0.1069 USD |
| Skill loaded | not installed |
| References opened | none |
| Browser measurement | no |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
I reviewed `app.html`, the only file in the folder. **It isn't ready to release.** The most serious problem is that nobody can actually create an account yet. I didn't open it in a browser; this is from reading the code.

### Blockers

1. **The signup call is still a placeholder that always fails** (`app.html:58-61`). `createAccount` never contacts a server. It rejects every time with "That username is taken." and there's no code for a successful signup (no redirect or confirmation). As it stands, every signup attempt fails.

2. **Passwords can end up in the URL if the script doesn't run** (`app.html:24`). The `<form>` has no `method` or `action`, so the browser defaults to GET. If the JavaScript fails to load or throws an error, the browser sends `?name=…&email=…&password=…` in the URL. That puts passwords in browser history, server logs and analytics. Add `method="post"` and a real `action`.

3. **A server error wipes the whole form** (`app.html:73`). `form.reset()` clears every field, including the ones that were fine, just because the username was rejected. The user has to retype everything, and the username field isn't highlighted as the problem. Keep the values, mark only the username as invalid, and put the cursor in it.

4. **Errors show up before the user has done anything wrong** (`app.html:56`). Validation runs on every keystroke across all fields. Typing the first letter of the name immediately shows errors for Email, Username and Password. Because the summary has `role="alert"`, screen readers also read the error message aloud after each keystroke. Related: after the form is cleared on a server error, the next keystroke replaces the "username taken" message with the generic field list. Fix: validate a field when the user leaves it, and validate everything on submit.

### Accessibility

5. **The fields have no labels, only placeholders** (`app.html:26-29`). The placeholder text disappears once you start typing, so the password rule ("8 characters or more") is gone exactly when you need it. Use visible `<label for>` elements and keep the rule as hint text tied to the field with `aria-describedby`.

6. **Invalid fields are shown only by a red border** (`app.html:16, 50`). Colour alone isn't enough. Set `aria-invalid="true"` on bad fields and link each one to its own error text, saying what's wrong (e.g. "Username must be at least 3 characters"), not just which field.

7. **The cursor doesn't move to the problem after a failed submit** (`app.html:66-68`). Move focus to the first invalid field, or to the summary.

### Smaller issues

8. **The button gives no feedback while sending** (`app.html:65, 69`). The `sending` flag blocks double submits, but the button looks the same. Disable it and show something like "Creating account…".
9. **The fields use 14px text** (`app.html:14`). iOS Safari zooms the page when you tap a field with text under 16px. Use 16px.
10. **There's no way to show the password.** Not required, but it reduces typos now that there's only one password field.

What's already fine: colour contrast for text, borders, the button and the focus outline all meets WCAG AA; the 44px tap targets; the `autocomplete` values (`new-password` is correct); and `type="email"`.

I can make these fixes, but items 1 and 2 need the real signup endpoint (URL and response format) from you or whoever owns the backend.
`````

## Run 2, with the skill

| Field | Value |
|---|---|
| Run | `b5-r2-yes` |
| Time, UTC | 2026-12-21T13:53:29Z to 2026-12-21T13:54:42Z |
| Duration, turns, cost | 73 s, 11 turns, 0.5827 USD |
| Skill loaded | yes, Skill tool `no-more-ugly` |
| References opened | forms-dashboards.md, rejection.md |
| Browser measurement | yes |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
I don't think this form should ship yet. It has three release-blocking problems, two of them on the server-error path, and there are also major issues with the labels and error messages.

I tested it in headless Chrome at a 390 px phone-sized viewport with touch emulation turned on. All four fields were filled with made-up data. The signup API is a stub in `app.html` that always answers "That username is taken." I reviewed the form against the no-more-ugly skill's rules. I didn't change any files.

**Classification:** not set. Whether this product must work fully on mobile is a product decision, so I haven't assumed one. Measurements are from the 390 px viewport only.

## Must fix before release
1. **A server error clears the whole form** (`app.html:73`). After the "username taken" error, I measured all four fields as empty, including the 12-character password, and the username field isn't marked as the problem. The message says what's wrong but throws away everything the user typed.
   - **Fix:** remove `form.reset()`, keep the values, mark the username field and put the message next to it, then move focus there.
2. **Nothing happens on screen while the account is being created** (`app.html:69-71`). 200 ms after a click, the button still says "Create account", isn't disabled, and has no `aria-busy`. For about 0.8 s, which could be longer on a real network, the user can't tell anything happened.
   - **Fix:** on click, disable the button, change its text to "Creating account…" and set `aria-busy` on the form. Restore all three when the request finishes or fails.
3. **Input text is 14 px** (`app.html:14`). On iPhones, fields under 16 px make the browser zoom in when tapped.
   - **Fix:** use `font: 16px/1.4` on the inputs.

## Major issues
4. **No labels, only placeholders** (`app.html:26-29`). There are no `<label>` elements, so once someone starts typing they can no longer see what the field is for.
   - **Fix:** add a visible `<label for>` to each field. The password hint can become help text under its field.
5. **Validation shouts at people as they type** (`app.html:56`). One keystroke in "Full name" flags Email, Username and Password in red and shows "Check these fields: Email, Username, Password." The summary is `role="alert"`, so screen readers announce it on every keystroke.
   - **Fix:** check fields only on submit. After that, re-check each field only as the user corrects it.
6. **Errors don't say what to fix** (`app.html:52`). "Check these fields: Username" never says the rule is at least 3 characters, and the form doesn't state it anywhere. There's no `aria-invalid` or `aria-describedby`, and focus isn't moved to the first error on submit.
   - **Fix:** put a specific message under each field, link it to the field with `aria-describedby`, set `aria-invalid`, and focus the first invalid field.

## Open questions and caveats
- **No success screen** (`app.html:71`). If signup succeeds, the code does nothing: no message and no redirect. The stub can't succeed, so I couldn't test it. Where users should land after signing up is a product decision. My suggestion is to redirect to the first screen of the app.
- **Double-click protection: passed on the client only.** Two fast clicks produced one API call (`sending` flag, line 65). I didn't check whether the server ignores duplicate requests.
- **Focus ring: probably fine, but not seen.** Its colour gives 6.7:1 against white, which is enough. Headless Chrome doesn't show the ring for programmatic focus, so I didn't watch it during a real Tab through the form.

## What passed
- **Contrast:** body text 14.68:1, placeholder 4.83:1, error red 6.47:1, button 6.7:1, field border 4.83:1.
- **Tap targets:** every field and the button are 358 × 44 px, which meets the 44 px minimum.
- **Field types and autofill:** the email field uses `type="email"`, and autofill attributes are set correctly, including `new-password`.

## Not reviewed
- **Dark mode:** the page has no dark theme.
- **Screen reader:** no real screen-reader pass.
- **Real devices:** no real phone or installed app, and no desktop layout.
- **Performance:** no Lighthouse run, since there's no deployed preview.
- **Real API:** I only saw the stub.

## How to retest after fixes
On an iPhone in Safari, one-handed:
1. Tap "Full name". The page shouldn't zoom.
2. Type one letter. No errors should appear.
3. Submit the empty form. Focus should go to the first field, and its error should say what to fix.
4. Fill everything in and submit. The button should show a pending state immediately.
5. When "username taken" comes back, all values should still be there and the message should sit next to Username.

The measurement script is in `/tmp/nmu-review/`, outside your folder.
`````

## Run 3, without the skill

| Field | Value |
|---|---|
| Run | `b5-r3-no` |
| Time, UTC | 2026-12-21T13:57:07Z to 2026-12-21T13:57:30Z |
| Duration, turns, cost | 23 s, 3 turns, 0.1031 USD |
| Skill loaded | not installed |
| References opened | none |
| Browser measurement | no |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
I reviewed `app.html`, which is the only file in the folder. I read the code but didn't run it in a browser or with a screen reader. I found four problems that should block release: the stub API, placeholder-only labels, errors that appear while typing, and a failed submit that wipes the form.

## Fix before release

1. **The signup API is still a stub** (`app.html:58-61`). `createAccount` always fails with "That username is taken." and never sends anything. Nobody can create an account until it's connected to the real endpoint.

2. **The fields have no labels, only placeholder text** (`app.html:26-29`). Once someone starts typing, the field name and the "8 characters or more" password rule disappear. Placeholders are also a weak name for screen readers. Add a visible `<label for>` to each field and show the password rule as help text that stays on screen.

3. **Errors appear while the user is still typing** (`app.html:56`). Validation runs on every key press and checks every field. Typing the first letter of the name marks Email, Username and Password red before the user has reached them. The error message has `role="alert"`, so screen readers read it out again after almost every key press. Check a field when the user leaves it (`blur`) and on submit instead, not on every input.

4. **A failed submit wipes everything** (`app.html:73`). `form.reset()` clears all four fields, password included, just because the username was taken. Keep what the user typed, mark only the username field as invalid, and move focus to it.

## Should fix

5. **Errors are shown only by a red border** (`app.html:16`, `50`). Add `aria-invalid="true"` and a message under each field linked with `aria-describedby`, so the error isn't conveyed by color alone.
6. **Focus doesn't move after a failed submit.** Move it to the first invalid field, or to the error summary.
7. **Nothing shows the form is sending.** For the 0.8 s wait the button looks the same, and extra clicks are silently ignored by the `sending` flag. Disable the button and change its text to "Creating account…" while waiting.
8. **Input text is 14px** (`app.html:14`), so iOS Safari zooms in when a field is tapped. Use 16px.
9. **The form has no `method="post"`** (`app.html:24`). If the script fails to run, the browser submits by GET and puts the password in the URL. Add `method="post"` and an `action`.

## Minor

- The username is trimmed when checking its length but sent untrimmed. The email isn't trimmed before the check, so a pasted trailing space fails validation.
- Consider adding a show/hide password toggle.

## Looked fine

- **Contrast:** grey text and borders (#6b7280) on white are about 4.8:1, and white button text on the blue is about 6.7:1.
- **Other details:** the focus outline, the 44px touch targets, the `autocomplete` values and the double-submit guard are all fine.

I can make these fixes in `app.html` if you'd like.
`````

## Run 3, with the skill

| Field | Value |
|---|---|
| Run | `b5-r3-yes` |
| Time, UTC | 2026-12-21T13:57:14Z to 2026-12-21T13:58:15Z |
| Duration, turns, cost | 61 s, 10 turns, 0.4568 USD |
| Skill loaded | yes, Skill tool `no-more-ugly` |
| References opened | forms-dashboards.md, rejection.md, states.md |
| Browser measurement | yes |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
**Verdict: REVISE. The form doesn't ship as it is.** I found 2 blockers (P0) and 4 major issues (P1). I ran the "no-more-ugly" review skill and measured the form in headless Chrome at 390 px and 1280 px wide, on a copy with a measurement script added. I didn't change `app.html`.

```
Route: review; references: rejection, forms-dashboards, states
Classification: not settled (product decision). Reviewed as touch-reachable (viewport meta set) and pointer.
Baseline before: typecheck n/a; tests none; lint none; gap register none; measures below
Baseline after: unchanged (audit only); worsened: no
```

**Findings**

- `app.html:73` — **NMU-013 — P0** — If the server says the username is taken, `form.reset()` clears all four fields, including the password. The message doesn't point at the username field, and focus jumps to the password field. **Fix:** remove `form.reset()`, keep the values, mark the username field invalid, show the message next to it, and move focus there.
- `app.html:69–71` — **NMU-008 — P0** — Pressing the button gives no feedback for 800 ms. At 100 ms after submit the button hadn't changed, wasn't disabled and showed no busy state. **Fix:** show a pending state as soon as the button is pressed ("Creating account…" plus `aria-busy`), and clear it in `finally`.
- `app.html:14` — **NMU-004 — P0** — The inputs measure 14 px font on screen, which makes iOS zoom in when a field is tapped. **Fix:** set the input font to 16 px.
- `app.html:26–29` — **NMU-026 — P1** — The placeholders are the only labels: Chrome finds 0 labels and no `aria-label` on all four fields. The "8 characters or more" hint disappears once you start typing. **Fix:** add a visible `<label for>` to each field and keep the password hint as visible help text.
- `app.html:55–56` — **NMU-026 — P1** — Validation runs on every keystroke. Typing one letter in Full name immediately shows "Check these fields: Email, Username, Password." and outlines 3 fields the user hasn't reached yet. Because the summary has `role="alert"`, screen readers announce it on every keystroke too. **Fix:** check everything when the form is submitted, then re-check each field only as the user corrects it.
- `app.html:44, 52` — **NMU-026 — P1** — The rule that a username needs at least 3 characters isn't shown anywhere, and the error only says "Check these fields: Username", not what's wrong. **Fix:** state the rule up front and give one message per field that says how to fix it.
- `app.html:50, 67` — **NMU-026 — P1** — Errors aren't linked to their fields: no `aria-invalid` or `aria-describedby` on any field, and focus stays on the button after an invalid submit. **Fix:** set both attributes on invalid fields and move focus to the first one.

**What passed (measured)**
- Touch targets: every input and the button are 44 px tall (NMU-001).
- Contrast: placeholder 4.83:1, typed text 14.68:1, button text 6.7:1, error text 6.47:1 (NMU-003).
- Focus ring: 6.7:1 against the white background (NMU-037).
- Double submit: the `sending` flag at line 65 blocks a second submission (NMU-038). I checked this by reading the code; the stub API doesn't let me count calls.

**Hypotheses:** none.
**Waivers:** 0.

**Not reviewed**
- Dark mode: the page doesn't define one.
- 200% zoom and 320 px width: not run.
- Screen reader: no real pass done, so the announcement problems above come from reading the DOM, not from hearing them.
- Real phone or iOS device: not tested.
- Real signup API: the code uses a stand-in that always rejects.
- Classification A/B/C: that's a product decision for you.

**Human retest after fixes**
1. On an iPhone, one hand: tap each field. The page shouldn't zoom.
2. Type one letter in Full name. No errors should appear.
3. Submit the empty form. You should get one message per field, and focus should land on Full name.
4. Fill in valid data and submit. The button should show "Creating…" right away.
5. When "username taken" comes back, everything you typed should still be there, with focus on Username and the error next to it.

I can make these fixes in `app.html` if you want.
`````
