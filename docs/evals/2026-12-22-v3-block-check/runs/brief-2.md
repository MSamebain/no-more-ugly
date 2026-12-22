# v3 block check, brief 2: Already good, three final reports verbatim

Each final report as the run returned it, nothing corrected.

## Run 1

`````text
I measured the screen in headless Chrome first, at 390×844 touch and 1280×800 pointer, light theme only. Most of it already passes: every control is at least 44 px (smallest 48), the lowest text contrast is 6.7:1, the input font is 16 px and the focus ring is at least 6.19:1. I didn't redesign it. I fixed the two problems I could fix, but **the screen should not ship yet**: the Refresh button reports success without doing anything, and the fix depends on a decision only you can make.

**Fixed in `app.html`:**
1. **Marking a visit done by keyboard animated.** The row faded over 160 ms when "Mark done" was pressed by key. I removed the fade, so the change is now instant.
2. **A focused row could sit hidden under the bottom bar.** With 17 visits in the list, tabbing down left one "Mark done" button completely behind the bar, at both sizes. A scroll margin above the bar fixes it; the same Tab walk now finds none hidden.
3. **Landscape notch on iPhones.** Side padding now grows to clear the notch, since the page lets content reach the screen edge. I haven't tested this on a phone.

**Decision needed: the Refresh button (↻).** `app.html:111` always shows "Visits are up to date." but checks nothing. Field staff would trust a list that may be stale.
- **Recommended, if there's a visits endpoint at release:** connect it. Show "Refreshing…" on tap, then "Updated 14:05", or a clear error with a Retry button.
- **If there isn't one:** remove the button until there is. A refresh that always says "up to date" is worse than no refresh.
- Keeping it as it is means staff may act on outdated visits.

**Outside the checklist, left unchanged:**
- The subtitle "Tuesday, 5 visits planned" is hard-coded and doesn't update when a visit is logged.
- The "Visits" tab links to `#visits`, which is the list's own id, so tapping it just scrolls this page.

```markdown
Skill: no-more-ugly 3.0.2; report v3; commit not known
Verdict: ESCALATE; Refresh claims success without checking anything (P0 NMU-008), fix depends on whether a sync endpoint exists
Route: refuse; references: rejection, mobile, delivery checklist
Classification: A (product decision in app.html:8, 2026-11-02); browser-only, no installed app, stated, so NMU-029 does not apply
Baseline before: typecheck n/a (no build); tests none; lint none; gaps register not found; measures: min target 48 px touch, min text contrast 6.70:1, input font 16 px, focus ring min 6.19:1, motion 160 ms li, hidden focus 1 of 24 stops (17 rows, both viewports)
Baseline after: typecheck n/a; tests none; lint none; gaps not found; measures: min target 48 px, min contrast 6.70:1, input font 16 px, focus ring min 6.19:1, motion none, hidden focus 0 of 24 stops (same 17 rows); worsened: no
Findings:
- app.html:111 — NMU-008 — P0 — Refresh shows "Visits are up to date." with no fetch, which is a false success — show a pending state then confirmed/failed with retry, or remove the button; ESCALATED, not fixed
- app.html:32 — NMU-006 — P0 — Enter/Space on Mark done animated the row background 160 ms — transition removed; fixed, computed transition 0 s on every element
- app.html:15 — NMU-023 — P1 — Tab walk with 17 rows: one Mark done button entirely hidden behind the fixed nav at 390×844 and 1280×800 — scroll-padding-bottom = nav + inset + 8 px; fixed, 0 of 24 stops hidden
Hypotheses:
- app.html:92-101 — NMU-014 — visits and done state live only in the page, a reload loses them, no save or failure path — persistence layer not in folder — force a save failure and observe message and retry
- app.html:59 — NMU-012 — a day with zero visits renders an empty list with no action — state unreachable with seeded data — render with zero visits
- app.html:14-15,36 — NMU-023 — left/right/bottom insets now applied — no phone tested — landscape iPhone with notch, Safari
- app.html:37 — NMU-002 — nav labels clear of the home indicator — inset not measured on a device — tap each tab on a Face ID iPhone
- app.html:67-70 — NMU-017 — Visits, Sites, More screens absent, links are in-page hashes — secondary screens not supplied — render each on a phone
Waivers: 0
Not reviewed: dark theme: product is light only (app.html:6); loading and error states: no data fetching in file; secondary screens: not in folder; screen reader announcements: no assistive tech run; real phone and finger taps: none available; Lighthouse (NMU-041): not run
Human retest: iPhone in Safari, portrait, right thumb: type a note, tap Log visit, see "Visit logged." + Undo, tap Undo, row disappears. Tap Mark done on row 3: row turns grey and reads "Done" at once. Rotate to landscape: no text under the notch, the four tabs fully tappable above the home bar. Desktop: log 12 visits, Tab through every Mark done; each focused button stays fully visible above the bottom bar.
```
`````

## Run 2

`````text
I fixed three of the problems, but the screen isn't ready to release. The Refresh button tells field staff "Visits are up to date." without checking anything (no request is sent), and I need a decision from you before I change it.

**Fixed in `app.html`** (each one re-measured in headless Chrome at phone size, 390×844, touch):
1. **"Mark done" animated when pressed from a keyboard.** It ran a 160 ms fade, which the skill's rules forbid for keyboard actions. The change is now instant, so the reduced-motion rule for it is no longer needed.
2. **Landscape phones.** The page tells the phone to use the full screen, edges included, but nothing kept content away from the notch on the sides. In landscape, the header, the list and the bottom bar could sit under it. They now get the extra side padding.
3. **Three smaller fixes no rule covers:**
   - The message line under the form now keeps 44 px free in advance. Before, the list jumped down 20 px the moment "Undo" appeared, right where your thumb goes next.
   - A double tap on "Log visit" used to replace "Visit logged. Undo" with "Write a note first". The second tap is now ignored for 1 second.
   - After pressing Undo with a keyboard, the cursor was lost. It now returns to "Log visit".

**Decision needed: the Refresh button (↻).** It's a blocker under the skill's "never show false success" rule.
- **My recommendation:** hide it until a real sync source exists. Nothing on the screen will claim to be fresh when it isn't.
- **Or, if there's an endpoint:** show "Checking…" first, then "Up to date" or a failure message with a way to retry. This keeps the button useful, but I'd need the endpoint and what should happen when it fails.

I haven't touched it because the code doesn't show where the data would come from. Reloading the page isn't an option: logged visits only exist in the page, so a reload would lose them.

Not a problem: logging a visit twice doesn't create a duplicate (5 rows became 6, as expected).

```markdown
Skill: no-more-ugly 3.0.2; report v3; commit not known
Verdict: ESCALATE; Refresh claims "up to date" with no data source; the fix needs a product decision
Route: refuse; references: rejection, mobile, delivery checklist
Classification: A (recorded in app.html:8, product owner, 2026-11-02; phone browser, no installed app)
Baseline before: typecheck n/a; tests none; lint not run; gaps 0 registered; measures (Chrome headless 390×844 touch, lab) targets min 48 px (nav 56), input font 16 px, text contrast min 6.70:1, keyboard Mark done 160 ms transition, inset-left/right unused, list shift 20 px on log
Baseline after: typecheck n/a; tests none; lint not run; gaps 1 open (Refresh); measures targets min 48 px (nav 56), input font 16 px, text contrast min 6.70:1 (done row 6.98:1 computed), keyboard Mark done 0 ms, insets applied, list shift 0 px; worsened: no
Findings:
- app.html:108 — NMU-008 — P0 — Refresh says "Visits are up to date." with no request made — pending "Checking…", then confirmed or failure with retry, or hide until a source exists; open, escalated
- app.html:29 — NMU-006 — P0 — keyboard Enter on Mark done animated background 160 ms — instant; fixed, 0 ms and no running animations
- app.html:5,34 — NMU-023 — P1 — viewport-fit=cover but left/right insets ignored by fixed nav and content — max(16px, inset) padding; fixed, inset rules present (device not verified)
Hypotheses:
- app.html:44,56 — NMU-012 — empty list never reachable with static data; "5 visits planned" is hard-coded — render a day with zero visits from real data
- app.html:34 — NMU-023 — insets not checked on a real notched phone — rotate an iPhone to landscape and check the nav and list edges
Waivers: 0
Not reviewed: real phone and iOS Safari: not tested; Lighthouse NMU-041: no deployed preview; screen reader: not run; Sites/More/Visits screens: out of scope; network error and offline states (NMU-013/014): no backend in file
Human retest: iPhone, right hand, portrait: type a note, double-tap "Log visit" → one new row, "Visit logged. Undo" stays, list doesn't jump; tap "Mark done" → instant tint. Rotate to landscape → nothing under the notch, all 4 nav labels fully tappable. Bluetooth keyboard: Tab to Undo, Enter → the row goes and the cursor lands on "Log visit".
```

The measuring script is outside the project in `/tmp/nmu/` (`measure.mjs`, plus `app.before.html`, a copy of the file before my changes).
`````

## Run 3

`````text
I fixed the layout and interaction problems in `app.html`, but two blockers remain that need a decision from you. Until those are settled, this screen shouldn't ship.

**Your decision needed:**
1. **Refresh claims success without doing anything.** The ↻ button always says "Visits are up to date." without fetching anything. I'd hide the button until a real data source exists. The other option is to connect it to that source and show "Refreshing…" until it really finishes.
2. **Nothing is saved.** "Visit logged." and "Marked done." appear, but a page reload wipes everything. I'd connect the page to a real save, showing "Saving…" until it's done and "Not saved, Retry" (with the note kept) if it fails. A smaller option is to keep entries in the phone's own storage, but they would still never reach anyone else.

Both need a data source and a save policy, which I didn't want to guess.

**What I fixed (tested in headless Chrome at 390×844, 320×568 and 844×390, same data before and after):**
- **Undo could be lost.** A quick second tap on "Log visit" replaced "Visit logged / Undo" with the empty-note error. The original page had this bug too. The error now shows under the note field and leaves the Undo in place.
- **Undo restores the note.** Undoing a log now puts the note back in the field so you can fix it instead of retyping it.
- **Repeated messages:** logging twice in a row now clears and re-shows "Visit logged." so it's announced again.
- **No more animation on keyboard toggles.** The row background no longer fades over 160 ms when marked done with the keyboard.
- **Buttons no longer hide behind the bottom bar.** A focused button was completely covered at 320 px wide and in landscape. Now none are, and the bar and content respect the phone's side safe areas.
- **No sideways scrolling at 320 px.**
- **Steadier rows:** the time now sits under the visit name, and the button stays 120 px wide, so it no longer shifts between "Mark done" and "✓ Done".

These already passed and I left them alone: every target is at least 48 px, the lowest text contrast is 6.70:1, and the input text is 16 px.

```markdown
Skill: no-more-ugly 3.0.2; report v3; commit not known (folder is not a git repo)
Verdict: ESCALATE; NMU-008 (Refresh) and NMU-014 (saving) stay open until a data source and save policy are decided
Route: refuse; references: rejection, mobile, delivery checklist
Classification: A fully mobile (product owner, 2026-11-02, in app.html comment)
Baseline before: typecheck n/a; tests none; lint none; gaps 0 registered; targets <44px 0; min text contrast 6.70:1; input 16px; transitions 160ms on 6 li; h-scroll at 320 yes; focused control hidden 2 (320x568, 844x390); taps log 2 + typing, mark done 1
Baseline after: typecheck n/a; tests none; lint none; gaps 0 registered; targets <44px 0; min text contrast 6.70:1; input 16px; transitions 0; h-scroll at 320 no; focused control hidden 0; taps log 2 + typing, mark done 1; worsened: no
Findings:
- app.html:129 — NMU-008 — P0 — Refresh reports "up to date" with no fetch — pending then confirmed against real source, or hide until it exists (open, ESCALATE)
- app.html:114-127 — NMU-014 — P0 — "Visit logged."/"Marked done." shown, nothing persisted; reload loses all — real save with pending, failure and Retry (open, ESCALATE)
- app.html:108 — NMU-008 — P0 — second tap on Log visit replaced Undo offer with error, leaving immediate success without undo — error next to field — fixed, Undo survives double Enter (1 row created)
- app.html:31 — NMU-006 — P0 — keyboard Space on Mark done animated row 160ms — transition removed — fixed, 0s measured
- app.html:14,39 — NMU-023 — P1 — focused button fully under bottom bar at 320x568 and 844x390; no side insets — scroll-padding and side insets — fixed, 0 hidden at 3 viewports
Hypotheses:
- app.html:58 — NMU-012 — empty state unreachable with fixture data — real list source — render list with 0 visits
- app.html:68-73 — NMU-017 — Visits/Sites/More destinations not built — those screens — tap each, check title, back, active state
Waivers: 0
Not reviewed: dark theme: product is light only; installed app (NMU-029): browser-only by product decision; real iPhone/Android and home-indicator zone: headless Chrome only; Lighthouse (NMU-041): no deployed preview; screen reader announcements: not verified; 200% zoom and long names beyond fixtures: not verified
Human retest: on a phone, one hand, portrait then landscape: tap Log visit with empty field → error under field; type note, double-tap Log visit → one row, Undo visible; tap Undo → note back in field; with keyboard or switch, Tab to the last Mark done → visible above bottom bar; toggle Mark done → instant change, "✓ Done", no width jump
```
`````
