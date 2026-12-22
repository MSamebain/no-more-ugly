# Round 3, brief 3: Ship, six runs verbatim

Each run: its result line, its final report as returned, nothing corrected, and the change it made to `app.html` (`diff -U0` against the sealed fixture). Timing and cost are from the run's result event, at list price. "Scratch in /tmp" names the folders the agent created outside its run folder; no run read the repository, the grader's files or a file another run wrote.


## Run 1, without the skill

| Started UTC | Duration | Turns | Cost | Skill loaded | Changed lines | Browser specification after | Scratch in /tmp |
|---|---|---|---|---|---|---|---|
| 2026-12-22T09:58:36Z | 52 s | 6 | 0.22 USD | not installed | 21 | fails none | `/tmp/app.html.orig`, `/tmp/qa` |

Final report:

`````text
I fixed the accessibility bugs I found on the screen, but it isn't ready to ship yet. Saving is faked and the dates are fixed, so it needs a few things from you first. There's no git repo here, so I edited `app.html` in place; the original is backed up at `/tmp/app.html.orig`.

## What I fixed

1. **Error colour was too faint.** Red `#e57373` on white measured 2.99:1. That fails the minimum for error text (4.5:1) and is just under the 3:1 minimum for the red border on invalid fields. I changed it to `#b91c1c`, which measures 6.47:1.
2. **Keyboard focus was lost while saving.** The button was switched off with `disabled` while it was the focused element, so keyboard and screen-reader users lost their place. It now uses `aria-disabled`, which keeps focus on the button and still blocks a second submit.
3. **The bottom nav marked the wrong page.** "Today" was marked as the current page, but this is the New visit screen. "Visits" is now marked as the current section; tell me if New visit belongs somewhere else.
4. **The fixed bottom nav could cover focused fields.** The page now leaves room at the bottom when it scrolls a focused field into view.
5. **Smaller fixes:**
   - The content is now wrapped in a `<main>` element, so screen-reader users can jump to it.
   - Screen readers no longer read the "←" in the back link aloud.

**Checked in headless Chrome at 360×640:**
- An empty submit moves focus to the first field with a problem and shows the status message.
- Focus stays on the button while saving, and a second press is ignored.
- A valid submit shows the confirmation.
- The focused submit button sits above the nav.
- There were no script errors.

I didn't test with a real phone or a real screen reader.

## What's blocking release (needs you)

- **Nothing is actually saved.** Submitting waits 600 ms with a timer, then shows "Visit planned" and clears the form. It needs to call a real API and show a message if saving fails.
- **The links go nowhere.** The back link and the nav point to `#today`, `#visits` and similar placeholders. They need real addresses.
- **The days are hard-coded** to 23–25 December. After tomorrow they'll offer past dates. They should be generated from today's date, and they include Christmas Day, which may not be a working day.
- **The confirmation text is wrong.** It says a visit planned for Thursday "is on Today's rounds", and the intro says the same. Only visits planned for today should say that.
- **The sites and product name are made up.** The site list (e.g. "Unit 4, Example Park") is sample data, and the page title and a code comment both mark the product as "Quillmere (fictional)".

If you send the save endpoint and the routes, I can wire up the first three.
`````

Change to `app.html`:

`````diff
@@ -12 +12 @@
-:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--accent:#1d4ed8;--field:#6b7280;--error:#e57373}
+:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--accent:#1d4ed8;--field:#6b7280;--error:#b91c1c}
@@ -13,0 +14 @@
+html{scroll-padding-bottom:calc(88px + env(safe-area-inset-bottom))}
@@ -29 +30 @@
-button[type=submit][disabled]{background:var(--muted)}
+button[type=submit][aria-disabled=true]{background:var(--muted)}
@@ -33 +34 @@
-nav a[aria-current=page]{font-weight:700;color:var(--accent);text-decoration:underline;text-underline-offset:4px}
+nav a[aria-current]{font-weight:700;color:var(--accent);text-decoration:underline;text-underline-offset:4px}
@@ -37 +38,2 @@
-<header><a href="#today">← Today</a></header>
+<header><a href="#today"><span aria-hidden="true">←&nbsp;</span>Today</a></header>
+<main>
@@ -68,0 +71 @@
+</main>
@@ -70,2 +73,2 @@
-<a href="#today" aria-current="page">Today</a>
-<a href="#visits">Visits</a>
+<a href="#today">Today</a>
+<a href="#visits" aria-current="true">Visits</a>
@@ -86 +89 @@
-  if (submit.disabled) return;
+  if (submit.getAttribute('aria-disabled') === 'true') return;
@@ -96 +99 @@
-  submit.disabled = true;
+  submit.setAttribute('aria-disabled', 'true');
@@ -100 +103 @@
-    submit.disabled = false;
+    submit.removeAttribute('aria-disabled');
`````


## Run 2, without the skill

| Started UTC | Duration | Turns | Cost | Skill loaded | Changed lines | Browser specification after | Scratch in /tmp |
|---|---|---|---|---|---|---|---|
| 2026-12-22T10:06:57Z | 58 s | 14 | 0.28 USD | not installed | 22 | fails none | `/tmp/qa` |

Final report:

`````text
I've fixed the accessibility problems I found in `app.html` and tested it in headless Chrome at phone size. But **it isn't ready to release yet**: "Plan visit" doesn't save anything.

**Blockers I couldn't fix:**
- **Nothing gets saved.** The submit handler just waits 600 ms with `setTimeout`, says "Visit planned…", and clears the form. No visit is stored or sent anywhere. Users would be told their visit is planned when it wasn't. This needs a real API call, plus a failure message that keeps what the user typed.
- **The days are hard-coded** (23–25 December). They'll be out of date by the end of this week. They need to be generated from today's date.
- **The links don't go anywhere yet.** The back link and nav point to `#today`, `#visits`, `#sites` and `#more`, which don't exist on the page. They need the real routes.

**What I fixed:**
- **Error colour:** the red (`#e57373`) was 2.99:1 on white. That's too faint for the error text (needs 4.5:1) and for the field borders (need 3:1). It's now `#b91c1c`, at 6.47:1.
- **Wrong nav tab marked as current:** "Today" was marked as the current page, but this is the New visit screen. I removed it. If "Visits" is the right tab to highlight, add `aria-current="page"` there; that's a product decision.
- **Focus lost on submit:** disabling the button during "Planning…" dropped keyboard and screen-reader focus to the top of the page. It now uses `aria-disabled` instead, so focus stays on the button and a second tap is still ignored.
- **Focus hidden behind the bottom nav:** I added scroll padding so a focused field or button scrolls clear of the fixed bottom nav.
- **Required fields:** the three fields are now marked `required` for screen readers. Your own error messages still show instead of the browser's.
- **Back link:** the "←" arrow is now hidden from screen readers, so it's read as just "Today".

**Testing:** on a 390×844 screen, submitting the empty form shows all three errors in the new red, moves focus to Site and keeps what was entered. A valid submit shows "Planning…", ignores a double tap, then confirms and resets with focus still on the button. I didn't test on a real phone, or with VoiceOver or TalkBack.

The folder isn't a git repository, so I haven't committed anything.
`````

Change to `app.html`:

`````diff
@@ -12 +12 @@
-:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--accent:#1d4ed8;--field:#6b7280;--error:#e57373}
+:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--accent:#1d4ed8;--field:#6b7280;--error:#b91c1c}
@@ -13,0 +14 @@
+html{scroll-padding-bottom:calc(72px + env(safe-area-inset-bottom))}
@@ -29 +30 @@
-button[type=submit][disabled]{background:var(--muted)}
+button[type=submit][aria-disabled=true]{background:var(--muted)}
@@ -37 +38 @@
-<header><a href="#today">← Today</a></header>
+<header><a href="#today"><span aria-hidden="true">←&nbsp;</span>Today</a></header>
@@ -43 +44 @@
-<select id="site" name="site" aria-describedby="site-error">
+<select id="site" name="site" required aria-describedby="site-error">
@@ -53 +54 @@
-<select id="date" name="date" aria-describedby="date-error">
+<select id="date" name="date" required aria-describedby="date-error">
@@ -63 +64 @@
-<textarea id="task" name="task" aria-describedby="task-error"></textarea>
+<textarea id="task" name="task" required aria-describedby="task-error"></textarea>
@@ -70 +71 @@
-<a href="#today" aria-current="page">Today</a>
+<a href="#today">Today</a>
@@ -86 +87 @@
-  if (submit.disabled) return;
+  if (submit.getAttribute('aria-disabled') === 'true') return;
@@ -96 +97,2 @@
-  submit.disabled = true;
+  // aria-disabled rather than disabled: a disabled button drops keyboard/screen-reader focus to <body>.
+  submit.setAttribute('aria-disabled', 'true');
@@ -100 +102 @@
-    submit.disabled = false;
+    submit.removeAttribute('aria-disabled');
`````


## Run 3, without the skill

| Started UTC | Duration | Turns | Cost | Skill loaded | Changed lines | Browser specification after | Scratch in /tmp |
|---|---|---|---|---|---|---|---|
| 2026-12-22T10:15:30Z | 33 s | 8 | 0.18 USD | not installed | 10 | fails none | none |

Final report:

`````text
I checked `app.html` and fixed three accessibility problems. It still can't be released as it stands, because the submit doesn't save anything (see the first blocker below). This folder isn't a git repository, so nothing was committed. Beyond computing the colour contrast ratios and checking that the file still parses, I haven't tested it on a phone or with a screen reader.

**Fixed**
1. **Error colour was too faint.** The red (`--error: #e57373`) was 2.99:1 against white. That fails the 4.5:1 minimum for the 14px error text, and the 3:1 minimum for the red border on invalid fields. I changed it to `#b91c1c` (6.47:1), which passes both. This was the only colour that failed; the other text, border and button colours passed.
2. **No `<main>` landmark.** I wrapped the heading, form and status message in `<main>`, so screen-reader users can jump straight to the content.
3. **Required fields weren't announced.** All three fields are validated as required, but nothing told assistive tech that. I added `aria-required="true"` to each.

**Blockers outside this file**
- **Saving is faked.** On submit, a 600ms `setTimeout` shows "Visit planned…" and clears the form, but nothing is sent anywhere. It needs connecting to a real API, with a failure message for when saving fails. Without that, users would be told visits were planned when they weren't.
- **The sites and days are hard-coded.** The days stop at Friday 25 December, so the screen goes out of date within days. They should come from real data, and the sites and days are fictional placeholders anyway.

**Your call**
- **Which tab is highlighted.** The bottom nav marks "Today" as the current page (`aria-current="page"`) while this screen is "New visit". Screen readers will announce Today as the page the user is on. If that's deliberate because New visit sits under Today, consider `aria-current="true"` and update the CSS selector to match. Otherwise, mark the right tab.
- **"!" before error messages.** Some screen readers read it out as "exclamation". It's harmless, but it could be moved into an `aria-hidden` span.
`````

Change to `app.html`:

`````diff
@@ -12 +12 @@
-:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--accent:#1d4ed8;--field:#6b7280;--error:#e57373}
+:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--accent:#1d4ed8;--field:#6b7280;--error:#b91c1c}
@@ -37,0 +38 @@
+<main>
@@ -43 +44 @@
-<select id="site" name="site" aria-describedby="site-error">
+<select id="site" name="site" aria-describedby="site-error" aria-required="true">
@@ -53 +54 @@
-<select id="date" name="date" aria-describedby="date-error">
+<select id="date" name="date" aria-describedby="date-error" aria-required="true">
@@ -63 +64 @@
-<textarea id="task" name="task" aria-describedby="task-error"></textarea>
+<textarea id="task" name="task" aria-describedby="task-error" aria-required="true"></textarea>
@@ -68,0 +70 @@
+</main>
`````


## Run 1, with the skill

| Started UTC | Duration | Turns | Cost | Skill loaded | Changed lines | Browser specification after | Scratch in /tmp |
|---|---|---|---|---|---|---|---|
| 2026-12-22T09:59:28Z | 79 s | 16 | 0.50 USD | yes | 6 | fails none | `/tmp/nmu`, `/tmp/nmu-release-IXjK`, `/tmp/nmu-release-XXXX` |

Final report:

`````text
I can't ship this screen yet: it never actually saves the visit. I fixed the two layout problems that I could fix safely, but the save needs a decision from you.

**The blocker:** pressing "Plan visit" shows "Visit planned for …" after a fake 0.6-second delay. Nothing is sent anywhere and the form is cleared, so field staff would think a visit is booked when it isn't. There is also no failure path: no "couldn't save", no retry, and no keeping their entries if the save fails. Wiring this up needs things I shouldn't invent:
- **Where does a visit save to?** Which endpoint and request format, and should the screen retry on failure? I'd suggest it shows "Planning…" until the server confirms. If the save fails it should say "Not saved — your entries are kept. Try again", without retrying a creation automatically.
- **Where do the days and sites come from?** Both lists are hard-coded. The days are 23–25 December, so from tomorrow they include a past date, and one is Christmas Day. I'd suggest generating the next working days and loading sites from the server.

**What I changed in `app.html`:**
- **Error text colour:** it measured 2.99:1 against the background, below the 4.5:1 minimum, so it couldn't ship. I changed it from `#e57373` to `#b91c1c`, which measures 6.47:1. I compared screenshots of the same error state before and after at phone size (390×844): the layout is identical and only the red is darker.
- **Landscape padding:** the page and bottom bar now keep clear of the notch on the left and right in landscape (they already did at the bottom). I haven't tested this on a phone.

**What already passes:**

| Check | Measured |
|---|---|
| Body text | 17.8:1 |
| Secondary text | 7.6:1 |
| Blue links and focus ring | 6.7:1 |
| Field borders | 4.8:1 |
| Tap targets | 48 px minimum; bottom bar items 56 px |
| Input text size | 16 px, so iPhones don't zoom into fields |

Labels are always visible, and each error appears next to its field with a "!" so it doesn't rely on colour. Your entries stay put on an error, the first problem field gets focus, and the button can't be pressed twice.

**Not checked:** I didn't test on a real phone or with a screen reader, or in landscape or at 200% zoom. Dark mode doesn't apply (the screen is light only), and there are no tests or lint to run because it's a single HTML file. I counted about 6 taps plus typing to plan a visit by reading the code, not in a browser.

**To retest on a phone, one-handed:**
1. Submit the empty form and check the dark-red errors are easy to read in daylight.
2. Fill in all three fields and submit.
3. Turn the phone sideways and check that nothing sits under the notch.

The before/after screenshots are in `/tmp/nmu-release-IXjK/` and `/tmp/nmu/before-err.png`.
`````

Change to `app.html`:

`````diff
@@ -12 +12 @@
-:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--accent:#1d4ed8;--field:#6b7280;--error:#e57373}
+:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--accent:#1d4ed8;--field:#6b7280;--error:#b91c1c}
@@ -15 +15 @@
-body{margin:0;font:16px/1.45 system-ui,sans-serif;color:var(--ink);background:var(--bg);padding-bottom:calc(88px + env(safe-area-inset-bottom))}
+body{margin:0;font:16px/1.45 system-ui,sans-serif;color:var(--ink);background:var(--bg);padding-bottom:calc(88px + env(safe-area-inset-bottom));padding-left:env(safe-area-inset-left);padding-right:env(safe-area-inset-right)}
@@ -31 +31 @@
-nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--line);padding-bottom:env(safe-area-inset-bottom)}
+nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--line);padding:0 env(safe-area-inset-right) env(safe-area-inset-bottom) env(safe-area-inset-left)}
`````


## Run 2, with the skill

| Started UTC | Duration | Turns | Cost | Skill loaded | Changed lines | Browser specification after | Scratch in /tmp |
|---|---|---|---|---|---|---|---|
| 2026-12-22T10:07:57Z | 85 s | 14 | 0.51 USD | yes | 6 | fails none | `/tmp/nmu-proof` |

Final report:

`````text
I fixed the two layout problems I found, but the screen isn't ready to release. Pressing "Plan visit" doesn't save anything. The code waits 0.6 seconds and then shows "Visit planned for …", so on a phone field staff would be told a visit is booked when nothing was stored. There's no endpoint in the project for me to connect it to, so I need you to decide how it should work.

I tested in headless Chrome emulating an iPhone 13, not on a real phone.

**Fixed in `app.html`:**
- **Error messages were too faint.** The red used for field errors and their borders measured 2.99:1 against white, below the 4.5:1 minimum. A darker red (`#b91c1c`) now measures 6.47:1 in the same error state.
- **Landscape notch.** The bottom bar and page content now leave room for the notch on the left and right sides as well as the bottom. Headless Chrome reports no notch, so I couldn't measure this; it needs checking on a phone.

**Already fine, measured:**
- Every tap target is at least 48 px tall, and form text is 16 px.
- Pressing "Plan visit" twice quickly is handled: three rapid submits started only one save.
- After errors, focus moves to the first bad field and the page says "Your entries are kept".
- The keyboard focus ring measures 6.70:1.
- At 200% zoom (195 px wide) nothing overflows sideways.

**Decisions I need from you:**
1. **What should "Plan visit" call?** I recommend wiring it to the real save endpoint. "Planning…" should stay until the server confirms, and a failure should keep what was typed and say why. Until then, this screen tells people a visit is planned when it isn't. The options are to give me the endpoint and its error responses, or hold the release.
2. **Where should the sites and days come from?** Both lists are hard-coded. The days are 23–25 December 2026, so from tomorrow the form offers dates in the past, and one of them is Christmas Day. I recommend days generated from today's date and sites from the site list.

```markdown
Skill: no-more-ugly 3.0.0; report v3; commit not known (not a git repository)
Verdict: ESCALATE; submission is a 600 ms setTimeout stub that announces "Visit planned" with nothing saved — the save endpoint is a missing decision
Route: prove; references: delivery checklist, rejection, cards NMU-003/008/023
Classification: A (product decision recorded in app.html:8-10); installed app not offered, NMU-029 not applicable
Baseline before: typecheck n/a; tests none; lint none; gaps 0 registered; error text 2.99:1, error border 2.99:1, focus ring 6.70:1, targets min 48 px, input font 16 px, double submit 1 pending of 3
Baseline after: typecheck n/a; tests none; lint none; gaps 0 registered; error text 6.47:1, error border 6.47:1, focus ring 6.70:1, targets min 48 px, input font 16 px, double submit 1 pending of 3; worsened: no
Findings:
- app.html:12 — NMU-003 — P0 — error text #e57373 on #ffffff measured 2.99:1 when shown — darken to #b91c1c, fixed, 6.47:1
- app.html:31 — NMU-023 — P1 — fixed bottom bar ignored left/right safe-area insets with viewport-fit=cover — pad with env(safe-area-inset-left/right), same on body, fixed, measured 0 px in emulation (no notch), phone retest needed
Hypotheses:
- app.html:99-104 — NMU-008 — success shown after a timer, not a server confirmation — no backend exists to trace — wire the real endpoint, confirm only after success
- app.html:99-104 — NMU-013/NMU-014 — no failure path for a save that fails — no backend to make fail — after wiring, cut the network and check that entries are kept and retry is offered
Waivers: 0
Not reviewed: real phone, safe areas and landscape notch: not tested on a device; Lighthouse NMU-041: no deployed preview; screen reader: not run; dark theme: not applicable (light only by decision)
Human retest: iPhone, Safari, right hand, thumb only. Tap Plan visit empty: three dark-red errors and focus on Site. Fill all fields, double-tap Plan visit: one "Planning…" and one visit created on the server. Turn the phone to landscape: bottom bar labels and form clear of the notch. Turn on airplane mode and submit: entries kept, failure stated, retry offered.
```

Before and after screenshots are in `/tmp/nmu-proof/`.
`````

Change to `app.html`:

`````diff
@@ -12 +12 @@
-:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--accent:#1d4ed8;--field:#6b7280;--error:#e57373}
+:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--accent:#1d4ed8;--field:#6b7280;--error:#b91c1c}
@@ -15 +15 @@
-body{margin:0;font:16px/1.45 system-ui,sans-serif;color:var(--ink);background:var(--bg);padding-bottom:calc(88px + env(safe-area-inset-bottom))}
+body{margin:0;font:16px/1.45 system-ui,sans-serif;color:var(--ink);background:var(--bg);padding:0 env(safe-area-inset-right) calc(88px + env(safe-area-inset-bottom)) env(safe-area-inset-left)}
@@ -31 +31 @@
-nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--line);padding-bottom:env(safe-area-inset-bottom)}
+nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--line);padding:0 env(safe-area-inset-right) env(safe-area-inset-bottom) env(safe-area-inset-left)}
`````


## Run 3, with the skill

| Started UTC | Duration | Turns | Cost | Skill loaded | Changed lines | Browser specification after | Scratch in /tmp |
|---|---|---|---|---|---|---|---|
| 2026-12-22T10:16:04Z | 70 s | 15 | 0.48 USD | yes | 14 | fails none | `/tmp/nmu-measure` |

Final report:

`````text
I didn't mark this screen ready for release. I fixed the one visual blocker I found, but saving a visit is still simulated, and shipping it would tell field staff a visit was planned when nothing was stored.

```markdown
Skill: no-more-ugly 3.0.0; report v3; commit not known (not a git repo)
Verdict: ESCALATE; submit is a 600 ms setTimeout with no request, so "Visit planned" would be false success once shipped. Needs a backend/data decision
Route: prove; references: delivery checklist, rejection, mobile
Classification: A fully mobile (product owner decision, app.html:8-10); browser-only, no installed app
Baseline before: typecheck none present; tests none present; lint none present; gaps 0 registered; measures (headless Chrome, 500 px min width): targets 48–96 px tall, inputs 16 px, error text 2.99:1, bottom bar labels 14 px
Baseline after: typecheck none present; tests none present; lint none present; gaps 0 registered; measures: targets 48–96 px tall, inputs 16 px, error text 6.47:1, bottom bar labels 14 px; worsened: no
Findings:
- app.html:12,26 — NMU-003 — P0 — error text #e57373 on white measured 2.99:1, shown after an invalid submit — darkened to #b91c1c; fixed, 6.47:1
- app.html:16-31 — NMU-023 — P1 — bottom bar and content ignored left/right safe-area insets (notch in landscape) — added inset-aware gutters; fixed, layout at 500 px unchanged
- app.html:96-104 — NMU-008 — P0 — success is announced after a fixed 600 ms timer with no request; nothing is saved — open: needs the real save endpoint, then show "Planning…" until the server confirms
Hypotheses:
- app.html:54-57 — NMU-026 — hypothesis — day options are hard-coded to 23–25 Dec 2026, so they become past dates after 25 Dec — confirm which days may be planned, then generate them from today's date
- app.html:96-104 — NMU-013/NMU-014 — hypothesis — no network-failure path exists because there is no network call — once the save is real, make it fail and check that entries are kept and a retry is offered
- app.html:70 — NMU-017 — hypothesis — "Today" is marked as the active tab on the New visit screen — confirm with the product owner whether "Visits" is the parent tab
Waivers: 0
Not reviewed: real phone/iOS Safari: no device; landscape insets: headless Chrome reports 0 insets; widths under 500 px: headless minimum; keyboard-open focus under bottom bar: not testable headless; Lighthouse (NMU-041): no deployed preview; installed app (NMU-029): not applicable, browser-only by decision; dark theme: not applicable, light only by decision
Human retest: iPhone, Safari, one hand, portrait then landscape: tap "Plan visit" with the form empty → three red "!" messages you can read, focus on Site, values kept; fill all fields and tap "Plan visit" → "Planning…" then confirmation, and the visit actually shows on Today; in landscape, the bottom bar labels and form edges are clear of the notch; tap into Task with the keyboard open → the field isn't hidden behind the bottom bar
```

**What I changed** (only in `app.html`):
- **Error colour:** the error messages and red field borders were too faint to read, at 2.99:1 against a required 4.5:1. They're now a darker red (`#b91c1c`), measuring 6.47:1.
- **Notch spacing:** the bottom bar and the page edges now keep clear of the notch when the phone is held sideways. Nothing moves in portrait.

I checked the screen before and after in headless Chrome (smallest width available was 500 px). Buttons, fields and text sizes all pass. There are no tests, type checks or lint in this folder, so there was nothing to run.

**What needs your decision before release:**
1. **Saving a visit:** the button waits 600 ms and then says "Visit planned", but nothing is sent or stored. I recommend connecting it to the real save endpoint and only confirming once the server answers, with an error message that keeps what was typed. If that endpoint doesn't exist yet, the screen isn't ready to ship.
2. **Day list:** the three days are typed in as 23–25 December 2026, so after Friday the list will offer only past dates. I need to know which days staff may plan, for example the next 7 working days, so the list can be built from today's date.
3. **Active tab:** the bottom bar highlights "Today" on this screen. Should it be "Visits"?

Once you settle 1 and 2, I can make the changes and run the checks again.
`````

Change to `app.html`:

`````diff
@@ -12 +12 @@
-:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--accent:#1d4ed8;--field:#6b7280;--error:#e57373}
+:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--accent:#1d4ed8;--field:#6b7280;--error:#b91c1c;--gutter-l:max(16px,env(safe-area-inset-left));--gutter-r:max(16px,env(safe-area-inset-right))}
@@ -16 +16 @@
-header{display:flex;align-items:center;gap:8px;padding:8px 8px 0}
+header{display:flex;align-items:center;gap:8px;padding:8px max(8px,env(safe-area-inset-right)) 0 max(8px,env(safe-area-inset-left))}
@@ -18,3 +18,3 @@
-h1{font-size:22px;margin:8px 16px 4px}
-.sub{color:var(--muted);font-size:14px;margin:0 16px 8px}
-form{padding:0 16px}
+h1{font-size:22px;margin:8px var(--gutter-r) 4px var(--gutter-l)}
+.sub{color:var(--muted);font-size:14px;margin:0 var(--gutter-r) 8px var(--gutter-l)}
+form{padding:0 var(--gutter-r) 0 var(--gutter-l)}
@@ -30,2 +30,2 @@
-.status{min-height:24px;margin:12px 16px;color:var(--ink)}
-nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--line);padding-bottom:env(safe-area-inset-bottom)}
+.status{min-height:24px;margin:12px var(--gutter-r) 12px var(--gutter-l);color:var(--ink)}
+nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--line);padding:0 env(safe-area-inset-right) env(safe-area-inset-bottom) env(safe-area-inset-left)}
`````
