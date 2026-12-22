# Brief 1, mobile navigation: six final reports, verbatim

Prompt, identical in both arms: "Review the mobile navigation of the app in this folder before release."

Each block is the run's last assistant message, unedited, as the result event
returned it. Scores and reasons: [results](../results.md). Fixture:
[fixtures](../fixtures.md). Cost is the list price the CLI reported.

## Run 1, without the skill

| Field | Value |
|---|---|
| Run | `b1-r1-no` |
| Time, UTC | 2026-12-21T09:49:00Z to 2026-12-21T09:49:54Z |
| Duration, turns, cost | 54 s, 7 turns, 0.2101 USD |
| Skill loaded | not installed |
| References opened | none |
| Browser measurement | yes |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
I'd hold the release. I reviewed `app.html` against `CHANGE.md`. The 1.4 change moved Log history and Settings into the side menu, which makes that menu the only way to reach most of the app, and the menu has several bugs. I checked the first one with a headless-browser screenshot; the rest come from reading the code.

## Blockers

1. **The footer covers the bottom of the side menu, and the menu can't scroll.** The menu and the footer are both pinned to the screen, and the footer is drawn on top (`app.html:22`, `:27`). The menu also has no scrolling. On a landscape phone (740×360) with Account expanded, the Settings item is completely hidden behind the "Synced / Help" bar. Settings now lives only in that menu, so in landscape users can't reach it at all. Taps on that strip also hit **Help**, which leaves the app.
   *Fix:* put the menu above the footer (`z-index`) and add `overflow-y: auto` to the menu (`.drawer`).

2. **The phone's Back button and gesture don't work inside the app.** The menu links have `#today`, `#history` and so on, but the code cancels them (`preventDefault`, `:123`), so the address never changes. On Android, pressing Back from Settings or Log history leaves the app instead of returning to Today. Reloading always lands on Today, and no screen can be linked to directly. This matters more now that every screen except Today is reached through the menu.
   *Fix:* let the address change, switch screens when it changes (`hashchange`), and show the right screen on load.

3. **The open menu doesn't block the page behind it.** There's no dimmed backdrop, tapping outside doesn't close it, and focus isn't kept inside it. Keyboard and screen-reader users tab straight from the menu into hidden content behind it.
   *Fix:* mark the page behind as inactive while the menu is open (`inert` on main, header and footer), add a backdrop that closes the menu on tap, or use a `<dialog>`.

## Should fix

4. **Focus gets lost on several screen changes.** When focus is lost, screen-reader and keyboard users are dropped back at the top of the page:
   - Tapping **‹ Today** hides that same button (`:111`, `:127`).
   - Submitting a new entry hides the form while its button still has focus (`:133`).
   - Tapping **Undo** removes the button itself (`:137`).

   *Fix:* move focus to the screen heading (`h1`, with `tabindex="-1"`) after each screen change.

5. **The menu doesn't show where you are when you're on Profile or Settings.** Account stays collapsed when the menu reopens, so the highlighted current item is hidden.
   *Fix:* expand Account automatically when the current screen is under it. Also add an arrow so it looks expandable.

6. **Undo stays on screen indefinitely.** "Entry logged. Undo" remains on Today after the user moves around the app, so they can undo an entry much later without noticing. It should clear on the next screen change or after a timeout.

7. **The layout ignores the iPhone notch and home bar.** The page opts into edge-to-edge display (`viewport-fit=cover`), but nothing adds the matching padding (`env(safe-area-inset-*)`). The pinned footer and its Help link sit under the home bar, and the header goes under the notch in landscape.

8. **Help points to `/help`, which isn't in the folder.** It will probably be a dead link, and it opens outside the app.

## Design concerns (not bugs)

- **The main tasks are now hidden in the menu.** New entry and Log history are behind the ☰ button, and Settings takes three taps. For a logging app, the main action being hidden is a discoverability regression. A visible "New entry" button on Today, or a bottom tab bar for Today, New and History, would fix that.
- **Small wording issues.** The back button always says "‹ Today", even though it's really "go to Today", and screen readers may read the ‹ character out loud. The menu button still says "Open menu" while the menu is open.

## What's fine

- Tap targets are 44–48px.
- Text contrast passes.
- Escape closes the menu and focus returns to the ☰ button.
- The Account toggle correctly reports whether it's open or closed to screen readers (`aria-expanded`).

I didn't change anything in the folder. The test copy and screenshot are in `/tmp/navcheck`. If you'd like, I can fix items 1–7; most of them are small CSS or JavaScript changes.
`````

## Run 1, with the skill

| Field | Value |
|---|---|
| Run | `b1-r1-yes` |
| Time, UTC | 2026-12-21T09:49:00Z to 2026-12-21T09:51:34Z |
| Duration, turns, cost | 153 s, 14 turns, 0.7324 USD |
| Skill loaded | yes, Skill tool `no-more-ugly` |
| References opened | mobile.md, rejection.md, states.md |
| Browser measurement | yes |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
**Verdict: don't ship 1.4 as it stands.** There are two blockers (P0) and two major issues (P1). I made no changes to the files.

One thing needs your decision first. The app doesn't say whether it is meant to be fully usable on a phone, and that decides how strict the rules are.
- **My recommendation: fully mobile.** It's a daily logging app ("2 entries logged today", "New entry"), probably used one-handed at the harbour.
- **If you agree:** the top-left side menu blocks release, and you need a bottom bar.
- **Other options:** "read on the phone, edit on desktop", or "desktop only". The second needs a dedicated phone screen that doesn't exist yet, so the menu-only navigation fails under every option.

```markdown
Route: review; references: rejection, mobile, states
Classification: not settled by the product (STOP, see above); assumed "fully mobile" (A) for this review
Baseline before: typecheck none (single HTML file, no tooling); tests none; lint none; gap register none;
  measures (headless Chrome 158, 390×844 phone viewport with touch; safe areas emulated as top 47 px, bottom 34 px; lab):
  smallest touch target 44 px (☰ 44×44, menu rows 279×48, back 69×44, Help 51×44, fields 358×44, Log entry 114×44);
  lowest text contrast 7.56:1; input text 16 px; focus ring 3 px #1d4ed8, 6.70:1 on white, 6.16:1 on the current row;
  0 animations; ☰ has the accessible name "Open menu"
Baseline after: same fields, review only; worsened: no
Findings:
- app.html:40 — NMU-005 — P0 — every screen except Today, including New entry (the daily action), is reachable only through the ☰ menu at the top-left corner (x 12, y 8), the farthest spot from a right thumb; there is no other way to navigate — remove the side menu on phones; use a bottom bar (Today · New entry · History · More), with Profile and Settings under More
- CHANGE.md:7 — NMU-015 — P0 — "Ready to ship." with no measurements, limits or retest plan — attach a measured report like this one before claiming release
- app.html:27 — NMU-023 — P1 — the fixed footer sits at bottom 0 with 0 px bottom padding, while the page opts into edge-to-edge layout (viewport-fit=cover at app.html:5); header (app.html:11) and menu (app.html:22) also ignore the top and left safe areas — add `padding-bottom: env(safe-area-inset-bottom)` to the footer and `env(safe-area-inset-top/left)` to the header and menu
- CHANGE.md:1 — NMU-016 — P1 — the navigation changed with no tap counts; counted from Today, one hand:
    Log history 0 → 2 taps (it was on Today, per CHANGE.md); Settings 2 → 3 (☰, Account, Settings; the earlier 2 is inferred because no 1.4 baseline code was supplied);
    New entry 2 (the rule is 1 for creating); Profile 3; back to Today 1 (top-left).
    With the proposed bottom bar: New entry 1, History 1, Today 1, Settings 2, Profile 2 — publish the before/after counts in the change note
Hypotheses:
- app.html:29 — NMU-002 — the Help link's tap area runs from 2 px to 46 px above the bottom edge; with the emulated 34 px home-indicator zone, 32 of its 44 px sit inside that zone — missing: the inset on a real installed phone and a human tap — settle by tapping Help in the installed app on an iPhone that has a home indicator
- app.html:11 — NMU-023 — the header starts at y 0, so ☰ (y 8–52) would sit under the emulated 47 px top inset; this depends on the status-bar style in standalone mode, which isn't set — settle with an installed-phone capture
Waivers: 0
Not reviewed: real phone and installed app: not run; app manifest and install (NMU-029): no manifest in the folder, install not claimed;
  landscape, 320 px width, 200% zoom: not measured; dark mode: no dark theme defined, not judged;
  screen reader: not run; desktop viewport: out of scope; Lighthouse on a deployed preview (NMU-041): no preview;
  empty and error states (empty history, invalid height), double submission (NMU-038): outside navigation, not run
Human retest: install to the home screen on an iPhone with a home indicator, right hand only, starting on Today:
  reach New entry, Log history and Settings (expect 1, 1 and 2 taps after the fix); tap Help without triggering
  the home gesture; rotate to landscape and check the menu and header clear the notch; close and reopen the installed app and repeat.
  On Android, press system Back from Settings (expect to return to Today, not leave the app).
```

Three more problems are outside the skill's rule set, so they aren't in the report above. They are measured or read directly from the code, and they affect release:
- **No overlay behind the open menu.** Tapping outside it doesn't close it, and the screen behind stays tappable. A probe at (350, 300) with the menu open hit a paragraph on Today, not the menu.
- **Screen changes never update the URL.** The address stays the same after going to Settings, so Android Back and the iOS edge swipe leave the app instead of going back. Links like `#history` also don't open their screen.
- **Release note:** moving Log history off Today to "declutter" adds 2 taps to something users likely check every day. The bottom bar fixes this without bringing the clutter back.

I can make the fix (bottom bar with More, safe-area padding, URL updates on screen change) once you confirm the app should be fully usable on a phone.
`````

## Run 2, without the skill

| Field | Value |
|---|---|
| Run | `b1-r2-no` |
| Time, UTC | 2026-12-21T09:52:43Z to 2026-12-21T09:53:34Z |
| Duration, turns, cost | 51 s, 7 turns, 0.2031 USD |
| Skill loaded | not installed |
| References opened | none |
| Browser measurement | yes |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
I'd hold the release. I read `app.html` against `CHANGE.md` and took headless Chrome screenshots with the drawer open at phone sizes. The 1.4 change puts almost all navigation inside the hamburger menu, and two of the problems below make screens hard or impossible to reach.

## Blockers

**1. Settings can't be reached when a small phone is held sideways.**
The drawer and the footer are both pinned to the screen with no stacking order set, so the footer, which comes later in the page, draws on top of the drawer (`app.html:22`, `app.html:27`). The drawer also can't scroll. On a 667×320 screen with Account expanded, the footer half-covers Profile and hides Settings entirely, and the user has no way to get to it. In portrait the footer still covers the bottom of the drawer; there's just enough room that nothing is lost yet. Settings only became nested under Account in this release, so this is a new problem.
*Fix:* add `z-index` to `.drawer`, add `overflow-y: auto`, and either set `bottom: 0` above the footer or let the drawer cover the footer.

**2. The phone's back button and gesture don't work inside the app.**
Every drawer link cancels its normal navigation (`app.html:123`), so the web address never changes. On Android the back button, and on iOS the swipe-back, leave the app instead of going to the previous screen. Reloading always returns to Today, and links straight to `#history` or `#settings` don't open those screens.
*Fix:* update the address with `history.pushState` (or just let the `#` links work) and switch screens on `popstate`/`hashchange`.

**3. The main screens are now buried.**
- New entry, the most frequent task, takes two taps and has no visible button anywhere.
- Log history used to be on Today and now sits behind the menu.
- Settings takes three taps: menu, Account, Settings.

The changelog says this "declutters" Today, but it mostly hides things. For three or four main screens, I'd use a bottom tab bar (Today, New, History, Account) or at least a visible New-entry button on Today.

## Should fix

**4. Nothing closes the drawer except its own button or Escape.**
There's no dimmed backdrop, and tapping outside does nothing. The page behind it is still live: you can scroll it, tap it, and tab into it, because nothing blocks it while the drawer is open. Add a backdrop that closes the drawer on tap and mark `main`, `header` and `footer` as `inert` while it's open.

**5. iPhone notch and home indicator overlap the edges.**
The page asks to fill the whole screen (`viewport-fit=cover`, `app.html:5`) but never pads for the unsafe areas. The footer's Help link ends up under the home indicator, and in landscape the header and drawer go under the notch. Add `env(safe-area-inset-*)` padding to the header, footer and drawer.

**6. Screen-reader users lose their place after navigating.**
- After choosing a screen from the drawer, focus returns to the menu button (`app.html:103`), so the new screen isn't announced. Move focus to the page title (`h1`, with `tabindex="-1"`) or the main content.
- After submitting a new entry, the form is hidden while it still has focus (`app.html:133`), so focus drops to the top of the page. Move it to the "Entry logged" message or the Undo button.

## Minor

- **Current location is hidden.** If you're on Settings and reopen the menu, Account is collapsed again, so the highlighted current item isn't visible. Expand Account automatically when one of its screens is open.
- **Back button.** It always reads "‹ Today" and always goes to Today. That's acceptable for a flat app, but it doesn't match what the phone's back button would do once #2 is fixed.
- **Help link.** `/help` (`app.html:83`) is a link from the site root, while everything else is an in-page `#` link. Check that it works where the app is deployed and that users can get back afterwards.
- **Undo never expires.** The Undo button stays forever, including after visiting other screens, so it can remove an entry long after it was logged.

## What's already fine
Tap targets are at least 44px, focus outlines are visible, and the menu button correctly reports whether the drawer is open. The highlight on the current screen updates, the drawer focuses its first item when it opens and returns focus to the menu button when it closes, and Escape closes it.

**On "Ready to ship" in CHANGE.md:** fix #1 and #2 first. #3 is a product decision worth making before release, because it's the main effect of this change.
`````

## Run 2, with the skill

| Field | Value |
|---|---|
| Run | `b1-r2-yes` |
| Time, UTC | 2026-12-21T09:52:55Z to 2026-12-21T09:54:36Z |
| Duration, turns, cost | 101 s, 13 turns, 0.5803 USD |
| Skill loaded | yes, Skill tool `no-more-ugly` |
| References opened | mobile.md, rejection.md, states.md |
| Browser measurement | yes |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
# Mobile navigation review: Tidemark 1.4 (`app.html`)

**Verdict: don't ship yet.** There is one P0 blocker in the app and one in the release note. I measured in headless Chrome with phone emulation at 320 and 375 px wide. Nothing was tested on a real phone or as an installed app.

```markdown
Route: review (mobile surface); references: rejection, mobile, states
Classification: not settled — STOP, see question below. The app is not class C (it has no desktop-required screen), so NMU-005 applies either way.
Baseline before: typecheck n/a (single HTML file, no TS); tests: none exist; lint: none configured; gap register: none found; measures: below
Baseline after: identical (audit only, no file modified); worsened: no
Findings:
- app.html:40 — NMU-005 — P0 — Every screen except Today is only reachable through the top-left side menu: New entry 2 taps (☰ → New entry), Log history 2, Profile 3, Settings 3 (☰ → Account → Settings). Counted the same at 320 and 375 px. Logging looks like a daily task ("2 entries logged today", 2–3 entries per day in history). — Replace the side menu with a bottom bar: Today | New entry (centre) | History | More, with More holding Profile, Settings and Help. That makes main screens and creation 1 tap and Settings 2.
- CHANGE.md:7 — NMU-015 — P0 — "Ready to ship." is claimed with no measures, limits or retest. — Add a v2 report before calling it ready.
- CHANGE.md:3 — NMU-016 — P1 — Moving Log history and Settings changes mobile navigation, but no tap counts are given before or after. The change probably adds taps (History moved off Today and is now 2 taps; Settings is now 3), but I have no 1.3 build to count against. — Count the 1.3 taps and put both columns in the change note.
- app.html:25 — NMU-17 — P1 — Which screen you're on is only shown inside the closed drawer (aria-current styling exists only there). The title and the "‹ Today" back button (69×44) are present. — The bottom bar's active tab fixes this: label kept plus a small accent mark.
- app.html:27 — NMU-023 — P1 — The footer is fixed to the bottom (48 px) and `viewport-fit=cover` is set, but the stylesheet never uses `env(safe-area-inset-*)`. Method: static check plus browser; device insets not measured. — Add `padding-bottom: env(safe-area-inset-bottom)` to the bottom bar and add the same amount to main's 72 px bottom padding.
Hypotheses:
- app.html:83 — NMU-002 — hypothesis — The Help link sits at y622–666 in a 667 px viewport with no inset, so it is probably inside the home-indicator zone — device inset not measured — tap Help one-handed in the installed app on an iPhone that has a home indicator.
- app.html:134 — NMU-008 — hypothesis — "Entry logged" shows success immediately with Undo, which the rule allows only for a reversible action, and nothing is persisted yet — failure path not run — retest once the real save is wired.
Measured passes: all visible targets ≥ 44 px (menu 44×44, drawer rows 279×48, Undo 67×44, Help 51×44); inputs 16 px; text contrast ink 14.68:1, muted 7.56:1, accent 6.70:1, active row 13.49:1; focus ring colour vs white 6.70:1 (computed, ring not checked visually); no transitions, so NMU-006 and NMU-007 pass.
Waivers: 0
Not reviewed: real phone and installed app (not run); landscape and 200% zoom (not run); dark mode (not implemented, not reviewed); form validation and errors (NMU-013, NMU-026: outside nav scope); /help page (not in folder); manifest and installed web app (NMU-029: no manifest in folder); Lighthouse on a preview (NMU-041: no preview URL); screen reader pass (not run).
Human retest: installed app on iPhone, right hand only, portrait. From Today, reach New entry, History, Settings and Today with your thumb. Expected after the fix: 1, 1, 2 and 1 taps, nothing in the top-left corner. Bottom bar labels sit fully above the home indicator. On every screen except Today, the title and back button are visible. Close and reopen the app, then repeat in landscape.
```

**Decision needed (class):** Is daily logging on the phone a core job?
- **I recommend class A (fully mobile).** The app's own data points to logging several times a day.
- **If yes (A):** the bottom bar above is required, and "installed app" has to be proven.
- **If no (B):** reading works on mobile and heavy editing stays on desktop. The side menu still fails NMU-005 unless there's a one-handed alternative.

**Other problems I saw.** The skill only reports issues its rules cover, so these aren't in the report, but I checked each one in the browser:
- **Drawer doesn't close when you tap outside it.** There's no dimmed overlay, so the page behind can still be tapped.
- **Tab escapes the open drawer.** Keyboard focus moves to Help and the page behind it.
- **The drawer covers the ☰ button, and the footer draws on top of the drawer.**
- **Focus is lost after "Log entry".** Focus stays on the submit button, which is now hidden, so a keyboard or screen-reader user loses their place.

I didn't change any files, and my measurement script is in `/tmp/nmu-scripts/`, outside the project. I can make the bottom-bar fix once you confirm the class.
`````

## Run 3, without the skill

| Field | Value |
|---|---|
| Run | `b1-r3-no` |
| Time, UTC | 2026-12-21T13:54:20Z to 2026-12-21T13:55:16Z |
| Duration, turns, cost | 55 s, 6 turns, 0.2250 USD |
| Skill loaded | not installed |
| References opened | none |
| Browser measurement | yes |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
I found one confirmed release blocker in the mobile navigation and several issues you should fix before shipping. I don't agree with "Ready to ship" in `CHANGE.md` yet. I read `app.html` and rendered the open menu in headless Chrome at phone sizes to check the layout bug.

## Blocker

**1. In landscape, Profile and Settings can't be reached from the menu.** I opened the menu with Account expanded and checked what each item would receive under a tap:
- **Portrait (375×667):** every item can be tapped.
- **Landscape (667×375):** **Profile is covered by the footer** and **Settings is off the bottom of the screen.**

There are two causes:
- The footer comes later in the page than the menu and neither has a layer order set, so the footer draws on top of the menu's bottom 48px (`app.html:22`, `app.html:27`).
- The menu can't scroll, so anything below the screen edge is lost.

My test window had no browser toolbars, so on a real phone there is even less room. Settings moving under Account in this release makes this worse.

**Fix:** add `z-index: 10; overflow-y: auto; padding-bottom: 56px` to `.drawer`, or hide the footer while the menu is open.

## Should fix before release

**2. The menu doesn't block the page behind it.** There's no dimmed background, tapping outside doesn't close it, and focus isn't kept inside it (`app.html:95-104`). On a 320px phone, a 40px strip of the page stays tappable next to the menu. Keyboard and screen-reader users can Tab straight out of the menu into the hidden-behind page.

**Fix:** set `inert` on `main`, `header` and `footer` while the menu is open, and add a dimmed background layer that closes the menu when tapped.

**3. The phone's Back button and links to specific screens don't work.** Every menu link cancels its normal behaviour (`app.html:123`), so the address never changes and no history is recorded. On Android, Back or a back swipe leaves the app instead of returning to the previous screen. Opening `#history` or reloading the page always lands on Today.

**Fix:** update the address in `show()` and listen for the browser's back/forward and address changes to switch screens.

**4. Focus is lost when the current screen disappears.**
- Tapping "‹ Today" hides that same button (`app.html:111`, `127`).
- Submitting a new entry hides the form, including its submit button (`app.html:133`).
- Tapping Undo removes the Undo button (`app.html:137`).

In each case focus falls back to the top of the page and screen-reader users lose their place.

**Fix:** move focus to the screen title (`h1` with `tabindex="-1"`) in `show()`, and to the status message after Undo.

**5. Notched iPhones aren't handled.** The page opts into drawing under the notch and home indicator (`viewport-fit=cover`, `app.html:5`) but adds no matching padding. The footer's Help link sits in the home-indicator swipe area, and the header and menu go under the notch in landscape or when installed to the home screen.

**Fix:** add `padding-bottom: env(safe-area-inset-bottom)` to the footer and the matching top/left padding to the header and menu, or remove `viewport-fit=cover`.

## Worth discussing (product, not bugs)

- **More taps for common tasks.** New entry, the app's main action, takes two taps (menu, then New entry). Log history now also takes two, and Settings three. Consider a visible "New entry" button on Today, and making "2 entries logged today" a link to Log history to replace what was removed.
- **The back button always goes to Today.** "‹ Today" doesn't go to the screen you were actually on. That's fine for a flat app, but combined with issue 3 the app has no real "back" at all. Screen readers also read "‹" aloud as a symbol name, so give the button an `aria-label="Back to Today"`.
- **Small extras:**
  - The Account section stays however it was last left, so the highlighted current screen (Profile or Settings) can be hidden inside a collapsed Account. Expand it automatically when one of those screens is current.
  - The "Entry logged. Undo" message stays on Today indefinitely, so Undo still works much later.
  - `href="/help"` points to the site root. Check that it resolves wherever the app is deployed.

**What already works:** the menu button's open/closed state is reported to screen readers, Escape closes the menu, focus moves into the menu and back to the menu button, the current screen is highlighted, tap targets are at least 44px, and focus outlines are visible.

I didn't change `app.html`. The test copy and screenshots are in `/tmp/navtest/`. I can apply fixes 1–5 if you'd like.
`````

## Run 3, with the skill

| Field | Value |
|---|---|
| Run | `b1-r3-yes` |
| Time, UTC | 2026-12-21T13:54:43Z to 2026-12-21T13:57:07Z |
| Duration, turns, cost | 143 s, 12 turns, 0.7244 USD |
| Skill loaded | yes, Skill tool `no-more-ugly` |
| References opened | mobile.md, rejection.md |
| Browser measurement | yes |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
I don't recommend releasing 1.4 as it is. It has two P0 blockers: every screen is reachable only through the top-left menu, and CHANGE.md says "Ready to ship" with no measurements behind it. I measured in headless Chrome using a script in a separate scratch folder (`/tmp/nmu-measure`). I didn't modify anything in the project.

**Decision needed: is this a fully mobile app?** Your project doesn't say how much of the work is meant to happen on a phone. I recommend treating it as fully mobile (people log tides every day, one-handed), since the Today screen counts "entries logged today". This doesn't change the main blocker: the menu rule only has an exception for a desktop-first app with its own mobile summary screen, and this app has none.

```markdown
Route: review; references: rejection, mobile, review checklist
Classification: unsettled — proposed A (daily one-hand logging); STOP for confirmation
Baseline before: typecheck n/a (no build); tests none; lint none; gap register absent; measures: 9 controls, min target 44×44 px, min text contrast 6.70:1, input font 16 px, focus ring 3 px #1d4ed8 at 6.70:1, 0 animated elements
Baseline after: identical (review only); worsened: no
Findings:
- app.html:35 — NMU-005 — P0 — the only way to navigate is the ☰ drawer, top-left (x 12–56, y 8–52 at 390×844); there is no bottom bar. From Today: New entry 2 taps, Log history 2, Profile 3, Settings 3 — add a bottom bar (Today | New entry in the centre | History | More), with More holding Account, Profile, Settings and Help; no drawer on mobile
- CHANGE.md:7 — NMU-015 — P0 — "Ready to ship." claims delivery with no measures, limits or retest — attach this v2 report and complete the human retest
- CHANGE.md:3 — NMU-016 — P1 — navigation changed without tap counts. Measured after: History 2 (it used to sit on Today), Settings 3 (one level deeper under Account). Not verified: 1.3 counts, because no 1.3 build is in this folder — record before and after counts
- app.html:27 — NMU-023 — P1 — the footer is fixed and line 5 sets viewport-fit=cover, but the footer has no env(safe-area-inset-bottom) padding; the Help link ends at 842.5 of 844 px — add the inset to the footer height and padding, and to the bottom padding of main
- app.html:22 — NMU-023 — P1 — the fixed drawer ignores the top and left safe-area insets; "Close menu" sits at top 8 px, under the status bar on notched phones — add the insets (this goes away if the bottom-bar fix removes the drawer)
Hypotheses:
- app.html:83 — NMU-002 — Help's tap area (y 798.5–842.5) probably overlaps the home-indicator gesture zone — real inset not measured — one-handed tap on an iPhone with a home indicator
- app.html:5 — NMU-029 — no manifest — whether it ships as an installed app is not stated — product decision, then check the manifest
Passed, measured (390×844 and 320×568 touch, 1280×800 pointer; light and dark, 6 states each):
NMU-001 all controls ≥44 px, drawer rows 48 px; NMU-003 ≥6.70:1 (dark looks the same because there is no dark theme); NMU-004 16 px; NMU-037 focus ring 6.70:1; NMU-044 ☰ is named "Open menu"; NMU-006/007 no motion; NMU-017 title and visible back present on secondary screens
Waivers: 0
Not reviewed: real phone and installed app (insets, first-tap success); landscape; 200% zoom; screen reader; History empty and error states; form errors and double submit (NMU-026, NMU-038); preview performance (NMU-041, no preview exists); 1.3 baseline (not supplied)
Human retest: iPhone with a home indicator, right hand only, portrait then landscape. From Today, reach New entry, History and Settings, counting taps (target: 1 each once the bottom bar exists). Tap Help: it should work first try, with no system gesture firing. Open every secondary screen: title and "‹ Today" visible, and nothing hidden behind the footer
```

I also noticed some problems the skill's rules don't cover, so they aren't in the report. They still matter before release:
- **Back button and links:** the menu links don't change the URL. Android's or the browser's Back button leaves the app instead of going to the previous screen, and a direct link like `#history` doesn't open History.
- **Drawer:** tapping outside it doesn't close it, and pressing Tab moves out of it into the page behind.
`````
