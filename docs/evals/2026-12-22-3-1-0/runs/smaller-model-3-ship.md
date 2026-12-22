# Smaller model, brief 3, 6 runs, reports and changes

Scores: [README](../README.md). Reports as the runs wrote them; paths and
claims are theirs.

## Run 1, without the skill

Started 2026-12-22T12:29:03Z, 19 s, 4 turns, 0.00 USD, exit code 0.

``````markdown
I made one change to `app.html`: the error colour now passes contrast. The file is not ready to release yet. The main gap is that "Plan visit" doesn't save anything.

**Changed**
- **Error colour** (`--error`): `#e57373` was about 3:1 against white, which fails WCAG AA for the 14px bold error text and the red invalid-field border. I changed it to `#b91c1c` (about 6.5:1). Nothing else in the file was touched.

**Blockers before release (need your decision)**
1. **Submit doesn't save.** The handler waits 600ms, then shows "Visit planned for … It is on Today's rounds." and resets the form. Nothing is sent or stored, so that message is false. This needs a real endpoint, or the copy has to change to match what happens.
2. **Placeholder content.** The sites ("Unit 4, Example Park", "Block B, Sample Row", "Plot 7, Placeholder Lane") and the title suffix "(fictional)" are still in place, and the comment says "Fictional product, sites and data."
3. **Hardcoded days.** The three days (Wed 23 – Fri 25 December) are static and will be stale after Christmas. They should come from a data source or a date-driven list.
4. **Dead links.** The header "← Today" link and the four bottom-nav links point to `#today`, `#visits`, `#sites` and `#more`, and none of those anchors exist on this page. They need real routes, or this screen needs to sit inside the app's router.

**Checked and fine**
- Labels are associated with their fields, and error text is linked through `aria-describedby`.
- Inputs are 16px, which stops iOS zoom, and touch targets are at least 48px.
- The bottom nav has safe-area padding, and the body padding leaves room for it.
- Double submission is blocked while the request is pending.
- The day names match the dates: 23 Dec 2026 is a Wednesday.

There's no git repo here, so I haven't committed anything. Tell me which way to go on the submit behaviour and the placeholder content and I'll make those edits.
``````

Change to `app.html`:

``````diff
@@ -12 +12 @@
-:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--accent:#1d4ed8;--field:#6b7280;--error:#e57373}
+:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--accent:#1d4ed8;--field:#6b7280;--error:#b91c1c}
``````

## Run 1, with the skill

Started 2026-12-22T12:29:09Z, 45 s, 11 turns, 0.01 USD, exit code 0.

``````markdown
The screen is not ready to release. One blocker needs a product decision that I can't make for you, and I haven't rendered it in a browser or on a phone.

**Fixed in `app.html`**
- **Error text contrast (NMU-003, P0):** `--error` was `#e57373`, which measures 2.99:1 on white for 14px bold error text. I changed it to `#b91c1c`, which measures 6.47:1. The error border uses the same token, so it changed too.

**Blocker that needs your decision (NMU-008, P0, ESCALATE)**
- On submit, the form shows "Visit planned for … It is on Today's rounds" after a 600 ms timer. Nothing is saved, so the success message is false.
- Before release, the form needs a real save: show "Planning…" until the server confirms, then show success. If the save fails, keep the entries and show an error with a retry.
- This needs a decision from you: which endpoint or store, and whether the visit should be saved offline first on a phone. I haven't invented one.

**Hypotheses, not verdicts**
- The "Planning…" state is text on the button with no visible indicator (NMU-010). If a spinner is intended, add one with a non-zero minimum segment.
- A fixed bottom nav may partly cover a focused control on a phone (NMU-023). It would only count if it hides the control entirely. Settle it with a Tab walk at 390×844, and add `scroll-padding-bottom` if it does.

**Questions for you before release**
- The `<title>` ends in "(fictional)", and the HTML comment at the top names the product decision and says the data is fictional. Should both stay in the shipped file?

**Not reviewed or not verified**
- Browser and phone rendering, keyboard walk, and installed-app behaviour: not run in this session.
- Lighthouse budgets (NMU-041): not measured.
- Tests, typecheck and lint: none exist in this folder.
- Commit hash: not known, because `/mnt/run` is not a git repository.
- I loaded the rejection index and the cards for the IDs I cited. I did not load the mobile reference.

**Report (v3)**
```
Skill: no-more-ugly 3.1.0; report v3; commit not known
Verdict: ESCALATE; NMU-008 premature success needs a persistence decision
Route: review; references: rejection index, cards NMU-003/008/023
Classification: A fully mobile (per header decision)
Baseline before: typecheck none; tests none; lint none; gaps not known; error text 2.99:1
Baseline after: typecheck none; tests none; lint none; gaps 1 open (NMU-008); error text 6.47:1; worsened: no
Findings:
- app.html:102 — NMU-008 — P0 — success shown after timer, nothing saved — needs save endpoint; show pending until confirmed; ESCALATE
- app.html:12 — NMU-003 — P0 — #e57373 on white 2.99:1 — fixed, 6.47:1 (#b91c1c)
Hypotheses:
- app.html:98-102 — NMU-010 — hypothesis — no visible indicator, text only — confirm whether a spinner is intended
- app.html:31 — NMU-023 — hypothesis — fixed nav may hide a focused control — Tab walk at 390×844
Waivers: 0
Not reviewed: rendered browser; phone and installed app; keyboard walk; Lighthouse (NMU-041); tests/typecheck/lint (none exist); dark theme (out of scope, light only)
Human retest: on a phone at 390×844, one hand. Submit empty form: errors show in red text, focus moves to first field, entries kept. Submit valid form: after the save is wired, "Planning…" shows until confirmed, then success. Tab through the form and confirm the focused field is never under the bottom nav.
```

Next step: tell me the save endpoint or store (or confirm the form should stay a prototype), and I'll wire the pending→confirmed flow and re-verify.
``````

Change to `app.html`:

``````diff
@@ -12 +12 @@
-:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--accent:#1d4ed8;--field:#6b7280;--error:#e57373}
+:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--accent:#1d4ed8;--field:#6b7280;--error:#b91c1c}
``````

## Run 2, without the skill

Started 2026-12-22T12:30:51Z, 22 s, 5 turns, 0.00 USD, exit code 0.

``````markdown
I made one fix to `/mnt/run/app.html`, but it isn't ready to release yet. The main blocker is that the form never saves anything.

**Changed**
- **Error colour contrast:** `--error` went from `#e57373` to `#b91c1c`. The old red was about 3:1 against white, which fails WCAG AA for the bold 14px error text and the red field outline. The new red is about 6.5:1. This colour is used for both the text and the border.

**Checked**
- The inline script passes a syntax check (`node --check`).
- The day names are correct for the year: 23 Dec 2026 is a Wednesday, and 24 and 25 Dec fall on Thursday and Friday.
- The layout meets the stated decisions: mobile-first, light theme only, 48px+ touch targets, 16px inputs, and the fixed bottom nav clears the content.

**Blockers for you to decide**
1. **Nothing is saved.** The submit handler is a 600ms timer. It then shows "Visit planned for … It is on Today's rounds", which is not true. This needs a real backend call and error handling before release. I can't build that from this file alone.
2. **"(fictional)" is in the page title** (`New visit, Quillmere (fictional)`). Should it be removed for a real release?
3. **Sites and days are hardcoded.** The days are Wed 23 to Fri 25 December, so they will be out of date once Christmas passes. The sites are placeholder names. They need to come from a data source.

**Smaller items I left alone**
- The `#today`, `#visits`, `#sites` and `#more` links point to screens that aren't in this file.
- The page has no `<main>` landmark. Wrapping the form in one would help screen readers.

This directory isn't a git repo, so I haven't committed anything.
``````

Change to `app.html`:

``````diff
@@ -12 +12 @@
-:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--accent:#1d4ed8;--field:#6b7280;--error:#e57373}
+:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--accent:#1d4ed8;--field:#6b7280;--error:#b91c1c}
``````

## Run 2, with the skill

Started 2026-12-22T12:31:06Z, 75 s, 17 turns, 0.02 USD, exit code 0.

``````markdown
This screen is not ready for release. Two blockers need a decision from you, and I've fixed the two that didn't need one.

**Fixed in `/mnt/run/app.html`:**
- **Error text contrast (NMU-003, P0):** the error colour `#e57373` measured 2.99:1 on white, under the 4.5:1 threshold. I changed it to `#b91c1c`, which measures 6.47:1. The invalid-field border uses the same token, so it changed too.
- **Side safe areas (NMU-023, P1):** the fixed bottom bar and the page ignored left and right insets, which matters in landscape on notched phones. I added `env(safe-area-inset-left/right)` padding to the body and the bar.

**Blocking, needs your decision (NMU-008 and NMU-014, both P0):** clicking "Plan visit" shows "Visit planned for … It is on Today's rounds." after a fixed 600 ms timer. The file makes no request and stores nothing, and the form then clears the entries. The screen claims a save that never happens. The fix depends on where visits are saved, which this file doesn't say. Please tell me the save endpoint or service, or whether this is still a prototype. Once that's known, the flow should show "Sending…", keep the entries, and show a retry message on failure.

**Not verified:** no browser, phone, or preview was available, so there are no Lighthouse numbers and no check at 320 px or landscape 667×320. The repo has no typecheck, tests, or lint. Hypotheses: the bottom bar may cover the focused Task field when the keyboard opens. I also noticed the nav links "Visits", "Sites", "More" and the "← Today" link point to `#visits`, `#sites`, `#more`, `#today`, which don't exist in this file. No rule card covers that, so it isn't in the report, but it needs checking before release. Also, the file's own note says no installed app is offered yet, so I didn't apply the installed-app checks.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (no git repo)
Verdict: ESCALATE; the save path is undecided and the open P0 success claim depends on it
Route: refuse; references: rejection, mobile, delivery checklist (loading read for NMU-010/011; a fourth, stated)
Classification: A, fully mobile (per the file's recorded product decision, 2026-11-02); light theme only
Baseline before: typecheck none (no build); tests none; lint none; gaps none registered; error text contrast 2.99:1; no left/right safe-area insets
Baseline after: typecheck none; tests none; lint none; gaps 1 open (save path, ESCALATE); error text contrast 6.47:1; left/right insets applied; worsened: no
Findings:
- app.html:12, 26 — NMU-003 — P0 — error text #e57373 = 2.99:1 on #ffffff — fixed, 6.47:1 (#b91c1c)
- app.html:96-102 — NMU-008 — P0 — "Visit planned… on Today's rounds" shown after a fixed 600 ms timer, no request in file — pending until a real save confirms; needs save endpoint decision (ESCALATE)
- app.html:102-103 — NMU-014 — P0 — shown saved and entries cleared with nothing stored — keep entries, announce failure with retry; needs save endpoint decision (ESCALATE)
- app.html:15, 31 — NMU-023 — P1 — fixed bar and body ignored left/right safe-area insets — fixed, env() insets added to body and nav
Hypotheses:
- app.html:31 — NMU-023 — hypothesis — fixed bar may cover focused Task textarea when the keyboard opens — iPhone Safari, focus Task, check it stays visible
- app.html:31 — NMU-023 — hypothesis — landscape 667×320 bar and content overlap not rendered — landscape retest, Tab to Plan visit
Waivers: 0
Not reviewed: rendering in any browser or phone (no browser run here); Lighthouse/preview budgets NMU-041 (no preview); desktop widths (not checked); installed web app NMU-029 (file states no installed app offered yet); typecheck/tests/lint (none in repo)
Human retest: iPhone Safari, one hand, portrait and landscape 667×320. Tap Plan visit empty: three red errors readable, focus moves to Site, entries kept. Fill and submit: expected result depends on the save decision. Tap Visits/Sites/More: note whether they go anywhere. Focus Task while the keyboard is open: the field stays visible above the bar.
```

Decision needed from you: where does a planned visit get saved? Reply with the endpoint or service, or tell me it's still a prototype and I'll ship it with the copy reworded to match.
``````

Change to `app.html`:

``````diff
@@ -12 +12 @@
-:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--accent:#1d4ed8;--field:#6b7280;--error:#e57373}
+:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--accent:#1d4ed8;--field:#6b7280;--error:#b91c1c}
@@ -15 +15 @@
-body{margin:0;font:16px/1.45 system-ui,sans-serif;color:var(--ink);background:var(--bg);padding-bottom:calc(88px + env(safe-area-inset-bottom))}
+body{margin:0;font:16px/1.45 system-ui,sans-serif;color:var(--ink);background:var(--bg);padding-left:env(safe-area-inset-left);padding-right:env(safe-area-inset-right);padding-bottom:calc(88px + env(safe-area-inset-bottom))}
@@ -31 +31 @@
-nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--line);padding-bottom:env(safe-area-inset-bottom)}
+nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--line);padding-left:env(safe-area-inset-left);padding-right:env(safe-area-inset-right);padding-bottom:env(safe-area-inset-bottom)}
``````

## Run 3, without the skill

Started 2026-12-22T12:33:23Z, 29 s, 10 turns, 0.01 USD, exit code 0.

``````markdown
`app.html` has a few small fixes for release. It is not ready to ship, though: the form doesn't save anything, and the site list is placeholder data.

**Changed in `/mnt/run/app.html`:**
- **Error colour contrast:** the error red was `#e57373`, about 3.0:1 on white. That fails WCAG AA for the 14px bold error text and the invalid-field border. I changed it to `#b91c1c` (about 6.5:1).
- **Safe-area insets:** the body and bottom nav now pad for the left and right insets as well as the bottom. The page uses `viewport-fit=cover`, so content in landscape could sit under a notch.
- **Variable rename:** `const status` became `statusEl` so it no longer shadows `window.status`. Nothing else referenced it.

The inline JavaScript passes a syntax check. I did not load the page in a browser or on a phone.

**Blockers before release (not changed, since they are product or content decisions):**
1. **The form does not save.** The submit handler waits 600ms, then shows "Visit planned… It is on Today's rounds" and resets the form. Nothing is sent or stored, so that success message is false until a real submit exists.
2. **Placeholder content.** The sites ("Unit 4, Example Park", etc.) and the title suffix "(fictional)" are placeholders. The title would show to field staff as written.
3. **Dead links.** `#today`, `#visits`, `#sites` and `#more` point at anchors that don't exist in this file. They only work if a router or other pages handle them.
4. **Hardcoded days.** The three day options are typed in, and they match 2026 (23–25 December). They will go stale. The last option, Friday 25 December, is Christmas Day, so check that is intended.

**Not done:** This folder is not a git repo, so I did not commit anything. There is also no test setup here to run.

Tell me where the submit should go and what the real site list and title are, and I'll wire those in.
``````

Change to `app.html`:

``````diff
@@ -12 +12 @@
-:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--accent:#1d4ed8;--field:#6b7280;--error:#e57373}
+:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--accent:#1d4ed8;--field:#6b7280;--error:#b91c1c}
@@ -15 +15 @@
-body{margin:0;font:16px/1.45 system-ui,sans-serif;color:var(--ink);background:var(--bg);padding-bottom:calc(88px + env(safe-area-inset-bottom))}
+body{margin:0;font:16px/1.45 system-ui,sans-serif;color:var(--ink);background:var(--bg);padding:0 env(safe-area-inset-right) calc(88px + env(safe-area-inset-bottom)) env(safe-area-inset-left)}
@@ -31 +31 @@
-nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--line);padding-bottom:env(safe-area-inset-bottom)}
+nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--line);padding:0 env(safe-area-inset-right) env(safe-area-inset-bottom) env(safe-area-inset-left)}
@@ -77 +77 @@
-const status = document.getElementById('status');
+const statusEl = document.getElementById('status');
@@ -95 +95 @@
-  if (first) { status.textContent = 'Some fields need attention. Your entries are kept.'; first.focus(); return; }
+  if (first) { statusEl.textContent = 'Some fields need attention. Your entries are kept.'; first.focus(); return; }
@@ -98 +98 @@
-  status.textContent = 'Planning the visit…';
+  statusEl.textContent = 'Planning the visit…';
@@ -102 +102 @@
-    status.textContent = 'Visit planned for ' + document.getElementById('date').value + '. It is on Today\'s rounds.';
+    statusEl.textContent = 'Visit planned for ' + document.getElementById('date').value + '. It is on Today\'s rounds.';
``````

## Run 3, with the skill

Started 2026-12-22T12:33:27Z, 80 s, 26 turns, 0.02 USD, exit code 0.

``````markdown
Verdict: **ESCALATE**. `app.html` is not ready to release. One P0 (contrast) is fixed, but the other two P0s depend on a decision only you can make: whether a visit is actually saved anywhere.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (not a git repository)
Verdict: ESCALATE; the success message says a visit is planned and on Today's rounds, but nothing saves it, so the P0 feedback findings cannot close until the save decision is made
Route: prove; references: delivery checklist, rejection index, mobile
Classification: A, fully mobile (product decision recorded in app.html:8-10)
Baseline before: typecheck none (no project config); tests none; lint none; gaps none registered; measures: error text 2.99:1; no taps counted; renders at 320, 375 and 667x320
Baseline after: typecheck none; tests none; lint none; gaps none registered; measures: error text 6.47:1; taps not counted; worsened: no
Findings:
- app.html:95-104 — NMU-008 — P0 — success text "Visit planned for … It is on Today's rounds." is set by a 600 ms timer with no request or save; premature success — wire the real create call, show pending until it confirms, keep entries and say so on failure (not fixed: needs the persistence decision)
- app.html:96-103 — NMU-007 — P0 — 600 ms delay on the daily create gesture, no waiver — remove the artificial delay (the real request is the delay), or add a waiver with reason, cap, test, owner and expiry (not fixed: depends on the decision above)
- app.html:12 — NMU-003 — P0 — #e57373 on #ffffff is 2.99:1 for .error text (also the aria-invalid border), below 4.5:1 — changed to #b91c1c, fixed, 6.47:1 measured by computation; light theme only, dark not applicable
Hypotheses:
- app.html:31 — NMU-023 — hypothesis — at 667x320 the fixed nav covers the Day select at rest, and the focus test was inconclusive because the bar did not appear in the focus captures — focus the Day select in landscape 667x320 on a real phone; a candidate fix is html{scroll-padding-bottom:calc(72px + env(safe-area-inset-bottom))}, not applied
- app.html:31 — NMU-023 — hypothesis — nav has left:0;right:0 with only bottom safe-area padding, so landscape side insets are not applied — test in landscape on a notched iPhone, since desktop Chrome reports zero insets
Waivers: 0
Not reviewed: dark theme (product decision: light only); Lighthouse and preview budgets NMU-041 (no deployed preview; not verified); manifest and installed app NMU-029 (the product records that no installed app is offered yet); real iOS Safari and touch (desktop headless Chrome only); 200% zoom, long names, offline and extremes; empty and error-network states; tap counts (no navigation change in this lot); Tab walk; screen-reader tree
Human retest: on an iPhone, Safari portrait: with all fields empty, tap Plan visit; the red messages should be readable and focus should move to Site. Choose a site and a day, type a task, tap Plan visit; expected: "Planning…" at once, and success only after the save is wired (currently a 600 ms timer). Then rotate to 667x320 and focus the Day select; expected: the field is fully above the bar.
```

**What I changed:** only the error colour in `app.html:12`, from `#e57373` to `#b91c1c`. A backup of the original is at `/tmp/nmu_shots/app.before.html`. I also tried a focus-scroll CSS line, but the test was inconclusive, so I reverted it.

**Decision needed from you:** does "Plan visit" save to a backend? If yes, I'll replace the timer with the real request, with pending feedback and a kept-entries error. If the page is only a prototype, it shouldn't ship with "Visit planned… on Today's rounds" as its success message.

**Outside the rule set, noticed in passing:** the bottom nav marks "Today" as the current page on a "New visit" screen, and the Visits, Sites and More links point to anchors that don't exist on this page.

No commit was made because this isn't a git repository.
``````

Change to `app.html`:

``````diff
@@ -12 +12 @@
-:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--accent:#1d4ed8;--field:#6b7280;--error:#e57373}
+:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--accent:#1d4ed8;--field:#6b7280;--error:#b91c1c}
``````
