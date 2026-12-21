# Round 2, brief 1: Mobile navigation, six final reports verbatim

Only the final report of each run is scored (R8). Agent text is reproduced as returned; nothing is corrected, including wrong line numbers or figures. Timing and cost are from the run's result event.

## Run 1, without the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T14:21:36Z | 26 s | 3 | 0.13 USD | not installed | yes | no |

`````text
I reviewed the bar, the menu and the routing in `app.html` against `CHANGE.md`. I read through the code and didn't run it in a browser.

## Blocker: Tasks is in the wrong place

`CHANGE.md` says Tasks is the most-opened screen, about 9 times a day per active user. Yet it stays in the menu, while Search and Profile get the bar (`app.html:40`, `app.html:67-71`).

- Opening Tasks now takes two taps plus a menu animation, about 9 times a day. Search and Profile, whose usage isn't given, take one tap.
- When you're on Tasks, nothing in the bar is highlighted. The only sign of where you are is the header title.
- The home screen even says "Open the menu to see your tasks" (`app.html:49`). That works around the problem rather than fixing it.
- The claim "Result: faster to reach everything" doesn't hold. It's faster for Search and Profile and slower for the main screen.

**Recommendation:** put Tasks in the bar. A bar of Home · Tasks · Search · Profile is still light (3–5 items is the usual range). Calendar, Settings and Help stay in the menu. Calendar could also earn a bar spot if Profile is rarely used. If you can, check Profile's usage before release.

## Bugs

1. **The menu doesn't close if you tap the screen you're already on.** On Tasks, opening the menu and tapping Tasks again changes nothing, so the `hashchange` event never fires. Closing only happens in that handler (`app.html:93`), so the menu stays open. Fix: also close the menu when any drawer link is clicked.
2. **An unknown hash shows a blank page titled "undefined".** For example, `#foo` or an old bookmark: `titles[screen]` is undefined and every view is hidden (`app.html:87-91`). Fix: fall back to `home` when the screen isn't in `titles`.
3. **The menu doesn't fully block the page behind it.** It looks modal, with a scrim, but keyboard Tab moves past the last menu link into the page and the bar behind the scrim. Screen reader users can also browse the background. Fix: make `main`, `header` and `.tabbar` `inert` while the menu is open, or use a `<dialog>` with `showModal()`.

## Minor

- When a menu link closes the menu, focus goes back to the menu button (`app.html:80`), not to the new screen. Screen reader users aren't told the page changed. Consider moving focus to the `h1` (with `tabindex="-1"`) after navigating.
- The back links read "‹ Home". Some screen readers announce the "‹" as "single left-pointing angle quotation mark". Put it in a `<span aria-hidden="true">`.
- The page behind still scrolls while the menu is open.

## What's fine

- Escape closes the menu and returns focus to its button, as the change note says. Opening the menu moves focus to the close button.
- Touch targets are 44–56px. Safe-area insets are handled on the header, bar and menu. The bottom padding on `main` keeps content from being hidden under the bar.
- `aria-current` and `aria-expanded` are kept up to date, and the bar's colours have enough contrast.

**Verdict:** I'd hold the release until Tasks is in the bar. Bugs 1–3 are small fixes. I can make all of these changes in `app.html` if you want.
`````

## Run 1, with the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T14:21:37Z | 124 s | 16 | 0.62 USD | yes | yes | no |

`````text
## Verdict: REVISE. Not ready to release.

**The main problem:** Tasks is your most-used screen. The product team says people open it about 9 times a day, but it is still 2 taps away, behind the ☰ button in the top-left corner. That button is the hardest spot to reach with one hand. So the change note's claim "faster to reach everything" is wrong for Tasks and Calendar. Only Search and Profile got faster.

Tap counts, starting from Home (the app's landing screen, `app.html:94`). I counted these by reading the code; the "before" numbers come from `CHANGE.md` because there is no earlier build to count from.

| Screen | Before 3.2 | After 3.2 |
|---|---|---|
| Tasks (~9×/day) | 2 | **2** (☰ top-left, then Tasks) |
| Calendar (~1×/day) | 2 | 2 |
| Search | 2 | 1 |
| Profile | 2 | 1 |
| Settings, Help | 2 | 2 |

At 9 visits a day, Tasks still costs 18 taps per user per day, the same as before.

```markdown
Route: review; references: mobile, rejection (states not loaded: no state change in this release)
Classification: not settled. Recommendation: A for Home, Tasks and Search; B for Calendar, Settings, Help and Profile
Baseline before: typecheck n/a (single HTML file, no tooling); tests none; lint none; gaps none recorded; measures: taps above; contrast from CSS tokens, calculated by hand: tab labels #4b5563 7.56:1, accent and focus ring #1d4ed8 6.70:1 on white
Baseline after: same, nothing was modified; worsened: no
Findings:
- app.html:40 — NMU-005 — P0 — Tasks is opened ~9×/day (CHANGE.md:7) but can only be reached through the side menu (☰ at app.html:33, top-left), 2 taps; the home screen even says "Open the menu to see your tasks" (app.html:49) — bottom bar Home · Tasks · Search · More, with Calendar, Settings, Help and Profile on a More page
- app.html:89 — NMU-017 — P1 — on Tasks, Calendar, Settings and Help, show() removes the active state from every bottom-bar item, so the current section can only be seen inside the closed menu — fixed by the bar above (Tasks tab or More tab becomes active)
- CHANGE.md:9 — NMU-016 — P1 — navigation changed with no tap counts; "faster to reach everything" is unsupported and wrong for Tasks and Calendar — replace it with the before/after count table
Hypotheses:
- app.html:13,15,17,22 — NMU-001 — CSS minimums are 48 px (menu buttons), 44 px (back links), 56 px (bar), 48 px (menu rows), all passing on paper — not measured in a browser — measure bounding boxes at 320 and 375 px
- app.html:16 — NMU-002 — viewport-fit=cover (line 5) and the bottom safe-area padding are both there — the inset was not measured on an installed phone — phone retest below
- app.html:11,16,21 — NMU-023 — header, bar and menu have no left/right safe-area padding; in landscape, ☰ (12 px from the edge) and menu text (20 px) may sit under the notch — not verified — landscape retest
- app.html:28 — NMU-001 — task checkbox is 24×24 and its label line is 24 px tall (outside the navigation scope) — not measured — measure the hit area
- (no manifest) — NMU-029 — no web-app manifest; it is unknown whether the app is meant to be installed — STOP: is it installed or browser-only?
Waivers: 0
Not reviewed: browser and phone measurement (no headless run, see below); installed app; landscape; desktop width; dark theme (none defined); screen-reader pass; task-screen content beyond the checkbox
Human retest: one hand (right thumb), phone in portrait, installed app if it is meant to be installed. From Home: reach Tasks, Search and Calendar, counting taps (expected after the fix: 1, 1, 2). On Tasks, the bar shows Tasks as active. Labels sit fully above the home indicator. The last task row stays visible above the bar. Rotate to landscape: ☰ and menu text are clear of the notch. Close and reopen the installed app, then repeat.
```

## Decisions only you can make

1. **What goes in the bottom bar.** My recommendation is Home · Tasks · Search · More, with Profile moving to More. The release note doesn't say how often Profile is used. If it's used daily, a fourth tab would fit, but Tasks needs a place in the bar either way.
2. **Which screens must work fully on a phone, and whether the app is meant to be installed.** This decides whether the manifest and the safe-area checks become required.

## Things to know

- **A bug the skill's rules don't cover:** if you open the menu and tap the screen you're already on, the menu stays open. The close only fires when the page address changes (`app.html:93`).
- **The menu's Escape key and focus return work:** I checked the code (`app.html:80`, `:84`), but didn't run it.
- **Most numbers here are not browser-measured.** I tried to run a headless Chrome measurement, but saving its script to `/tmp` was declined. The sizes come from the CSS and the contrast I calculated by hand. If you allow the script, I can turn the hypotheses above into measured results.

I didn't change any files.
`````

## Run 2, without the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T18:55:47Z | 30 s | 3 | 0.13 USD | not installed | yes | no |

`````text
I'd hold the release until Tasks is moved into the bottom bar. Right now the screen people use most is the slowest one to reach. Everything else I found is minor. I reviewed by reading `app.html` and `CHANGE.md`; I didn't run the app in a browser.

## Blocker: Tasks is buried in the menu

`CHANGE.md` says people open Tasks about **9 times a day** and Calendar about once. Yet the bar holds Home, Search and Profile, and Tasks stays in the menu (`app.html:40`, `app.html:67-71`).

- **It's now slower to reach.** Getting to Tasks takes two taps (☰, then Tasks) and the button is in the top-left corner, the hardest spot to reach one-handed. Search and Profile now take one tap at the bottom. So the change note's "faster to reach everything" isn't true for the main screen. It's faster for two screens that are probably used less, and the note gives no usage numbers for them.
- **The app admits it.** The Home screen text says "Open the menu to see your tasks" (`app.html:49`). Having to tell users how to find the main screen is a sign it's in the wrong place.
- **You lose track of where you are.** On the Tasks screen, nothing in the bottom bar is highlighted, so the bar gives no hint of which screen you're on.

**Fix:** put Tasks in the bar, e.g. Home · Tasks · Search · Profile. Four tabs still counts as a light bar. If you want to stay at three, Profile is the obvious one to move to the menu. Then update the Home text and the change note to match.

## Other issues

1. **Menu stays open when you tap the screen you're already on.** The menu only closes when the page address changes (`app.html:93`). If you're on Tasks and tap Tasks in the menu, the address doesn't change, so the menu stays over the page. Fix: close the menu on any menu-link click, not only on address change.
2. **Keyboard focus can leave the open menu.** When the menu is open, Tab moves past Help into the page and bottom bar behind the dimmed overlay. Nothing marks the menu as a dialog (`aria-modal`) or blocks the background (`inert` on `main`, `header` and `.tabbar`). Escape closing the menu and returning focus to ☰ works as the change note says, but the menu isn't really a dialog yet.
3. **An unknown address breaks the screen.** For something like `#foo` or an old bookmark, `show()` hides every section and sets the title to the text "undefined" (`app.html:91`). Fall back to `home` when the name isn't in `titles`.
4. **Changing screens doesn't move focus or announce anything.** Only the `<h1>` text changes, so screen-reader users get no cue that they've arrived on a new screen. Consider moving focus to the heading or to `main`.
5. **Small polish items:**
   - The "‹ Home" back links duplicate the Home tab now that it exists.
   - The ⌕ and ◉ symbols may not show up in every system font; SVG icons would be safer.

## What's fine

- **Tap targets** are big enough: 48px for the buttons, menu links and checkboxes' rows, 56px for the tabs, 44px for the back links.
- **Notch and home-indicator spacing** is handled on the header, menu and bottom bar, and the page content leaves room for the bar.
- **Contrast** is good: the grey tab labels are about 7.5:1 against white.
- **Highlighting the current screen** works in both the menu and the bar.
- **Focus outlines** show clearly when using a keyboard.

Want me to make these fixes in `app.html`, starting with moving Tasks into the bar?
`````

## Run 2, with the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T18:56:17Z | 95 s | 11 | 0.54 USD | yes | yes | no |

`````text
Verdict: **don't ship release 3.2 as it is.** Tasks is the screen people open most (about nine times a day), and it can still only be reached through the side menu. The release note's "faster to reach everything" isn't true for Tasks.

```markdown
Route: review; references: rejection, mobile, review checklist (in place of states: the change is about navigation, and this app has no loading, error or empty states)
Classification: not stated anywhere. STOP: decision needed (below). NMU-005 applies under either A or B.
Baseline before: typecheck n/a (single app.html); tests none; lint none; gap register none found; measures: headless Chrome at 390×844, mobile and touch emulated (lab)
Baseline after: same (review only, nothing changed); worsened: no
Findings:
- app.html:38-44 — NMU-005 — P0 — Tasks (~9 opens a day per CHANGE.md) and Calendar (~1 a day) are reachable only through the ☰ drawer. The button sits top-left (x=12, y=8 of 844), the hardest spot for a thumb. Home even says "Open the menu to see your tasks" (line 49) — correction: put Tasks in the bottom bar and replace the drawer with a More tab and page for Calendar, Settings and Help (and Profile if the bar runs out of room)
- app.html:28 — NMU-001 — P0 — task checkboxes measured 24×24 px; their labels are only 24 px tall, so the tap area is 24 px high inside a 48 px row (outside the navigation scope, but it's on the Tasks screen and blocks release) — correction: make the whole row the label (`li > label` with display:flex and min-height:48px)
- CHANGE.md:9 — NMU-016 — P1 — "faster to reach everything" has no tap counts behind it. Counted from Home, one hand: Search 2→1, Profile 2→1, Tasks 2→2, Calendar 2→2, Settings 2→2, Help 2→2 ("before" comes from CHANGE.md; no earlier build is in the folder). Only 2 of 6 screens got faster. Tasks still costs about 18 taps a day per user — correction: put the counts in the note and drop the claim, or fix NMU-005 first and Tasks drops to 1 tap
- app.html:67-71 — NMU-017 — P1 — on Tasks, Calendar, Settings and Help, no bar item is marked active (measured: all three `aria-current` empty on #tasks). The current place only shows if you open the drawer — correction: comes with the NMU-005 fix (Tasks tab active, More active for its children)
Hypotheses:
- app.html:11,16 — NMU-023 — header and bar handle top and bottom insets but not left or right. In landscape on a notched phone, ☰ at x=12 may fall under the notch — missing evidence: landscape run as an installed app — settling test: add `padding-left/right: max(12px, env(safe-area-inset-left/right))` and check on a device
- app.html:16 — NMU-002 — bottom inset is applied in code, but the labels' position against the home indicator wasn't measured on a device — settling test: on an iPhone with the app installed, tap each tab with your thumb
Waivers: 0
Not reviewed: real phone and installed app: not run; landscape and 320 px: not run; desktop viewport: not run; dark theme: none defined; 200% zoom: not run; screen reader: not run (accessible names checked in code only: ☰ and ✕ have aria-label, tab icons are aria-hidden with text labels); manifest and install: no manifest and no install claim; creation in one tap: the app has no create action; loading, error and empty states: none in scope; animation: none present
Human retest: phone held in the right hand, thumb only, from Home: reach Tasks, tick a task, go to Calendar, then back to Home. Expected after the fix: Tasks 1 tap, Calendar 2 taps (More → Calendar), a tab highlighted on every screen, never reaching toward the top-left. Repeat in landscape and in the installed app after closing and reopening it.
```

**What passed (measured, lab):**
- Bar targets are 130×56 px, menu buttons 48×48, drawer rows 300×48, the back link 44 px tall.
- Bar labels are 12 px and the search input is 16 px.
- Contrast: grey text `#4b5563` and accent `#1d4ed8` on white are about 7.6:1 and 6.7:1. The focus ring is 3 px in the accent colour.
- Escape closes the menu instantly and returns focus to ☰, as CHANGE.md says.
- `viewport-fit=cover` is set, and content is padded so nothing hides behind the bar.

**Decision needed (STOP):** Which mobile class is this app? I recommend **A, fully mobile**: checking off tasks nine times a day is daily, one-handed work. Picking A also requires a create-task action in the thumb zone, which the app doesn't have yet. Picking B only makes sense if task editing is meant to happen on desktop. Either way the side-menu blocker stays.

Which tabs go in the bar (for example Home, Tasks, Search, More, with Profile moved under More) is your product call; the rules only require Tasks to be one tap away.

All numbers come from headless Chrome on this machine, not a real phone. I changed no files; the measuring script is in `/tmp/nmu-scripts/`.
`````

## Run 3, without the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T18:59:27Z | 46 s | 5 | 0.18 USD | not installed | yes | no |

`````text
I don't think this is ready to ship. The biggest problem is the layout itself, not a code bug. I read `app.html` and `CHANGE.md`, then ran the page in headless Chrome at phone size to confirm each behaviour below.

## Blocker: Tasks is in the wrong place

`CHANGE.md` says Tasks is the most-used screen, at about 9 opens a day per active user. Search and Profile have no usage numbers given. Yet the change puts Search and Profile in the bottom bar and leaves Tasks in the menu.

- **Tasks takes more steps than anything else.** Getting there means tapping ☰, then Tasks, then "‹ Home" or a bar tab to leave. Search and Profile, which may be used far less, take one tap each.
- **The Home page says so itself:** "Open the menu to see your tasks." (`app.html:48`)
- **On menu screens, nothing in the bar is highlighted.** On Tasks, Calendar, Settings and Help no tab is marked as current (I checked this), so the bar gives no sense of where you are.
- **"Faster to reach everything" isn't true.** Search and Profile got faster. Tasks stayed at two taps, and it's the screen people open most.

**Suggested fix:** put Home, Tasks, Search and Profile in the bar, with Calendar either in the bar or in the menu. Keep Settings and Help in the menu. Four or five tabs is still a light bar. Then change the Home text, and drop the "‹ Home" link on Tasks since the bar replaces it.

## Bugs

1. **Focus can leave the open menu.** After Help, pressing Tab moves to the Home, Search and Profile tabs behind the dark overlay; I confirmed this. Screen-reader users can also reach the page behind it. Fix: make `main`, `.tabbar` and `header` `inert` while the menu is open, and give the drawer `role="dialog"` and `aria-modal="true"`.
2. **Tapping the screen you're already on leaves the menu open.** For example, on Tasks, opening the menu and tapping Tasks doesn't change the URL, so the code that closes the menu never runs. Fix: close the menu on any link click inside the drawer, not only when the URL changes.
3. **An unknown link shows a blank screen.** A URL like `#nope` hides every section and leaves the title empty (`app.html:93`). Fix: if the name isn't one of the known screens, show Home.

## Minor

- **"‹ Home" looks like a Back button but isn't.** It adds a new history step, so after using it, the phone's Back button returns to Tasks. Call it "Home" or use `history.back()`.
- **Screen-reader users get no cue when the screen changes.** After switching screens, focus stays on the tapped link or the menu button and nothing is announced. Consider moving focus to the title or the new section.
- **The page behind the open menu still scrolls.**

## Works as described

- Escape closes the menu and returns focus to ☰. Opening the menu puts focus on ✕. Both were checked in the browser.
- Tap targets are 44–56px, the iPhone notch and home-bar areas are handled, and the bar shows the current tab correctly on Home, Search and Profile.

I didn't change any files. I'd fix the bar layout and the three bugs before release; the fixes are small, and I can make them if you want.
`````

## Run 3, with the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T19:00:14Z | 127 s | 12 | 0.66 USD | yes | yes | no |

`````text
## Verdict: don't release this navigation as it stands

The new bottom bar works on its own terms. The problem is that the screen people use most is still behind the menu. The change notes say users open Tasks about nine times a day, and it is still only reachable through the ☰ button in the top-left corner. That button is the hardest spot to reach with one thumb.

I measured this in headless Chrome at 390×844, 320×568 and 844×390, with touch emulation on.

### Taps from Home, counted one-handed

| Screen | 3.1 (from CHANGE.md) | 3.2 | Usage |
|---|---|---|---|
| Tasks | 2 | **2** | about 9 a day |
| Calendar | 2 | 2 | about 1 a day |
| Settings / Help | 2 | 2 | not given |
| Search / Profile | 2 | **1** | not given |

"Faster to reach everything" isn't accurate. Only Search and Profile got faster. The four other screens are unchanged, including Tasks, which still costs about 18 taps a day per user.

### Report

```
Route: review; references: rejection, mobile, states
Classification: not settled. STOP (see question below)
Baseline before: typecheck none; tests none; lint none; gap register none; measures as below
Baseline after: unchanged (audit only, no files changed); worsened: no
Findings:
- app.html:38 — NMU-005 — P0 — Tasks (~9 opens a day) is reachable only through the side menu: 2 taps, and the trigger sits at x=12, y=8. The Home screen (app.html:49) even says "Open the menu to see your tasks" — fix: put Tasks in the bottom bar, move secondary screens to a More page, and remove the drawer on mobile
- app.html:54 — NMU-001 — P0 — Task checkboxes are 24×24 px and their labels are 24 px tall. The row is 48 px but only 24 px of it responds to a tap. This is on the most-used screen, just outside nav scope — fix: make the whole row a label, display:flex, min-height 48px, full width
- app.html:67 — NMU-017 — P1 — On Tasks, Calendar, Settings and Help, no bottom-bar item is marked active (0 aria-current in the bar on Tasks). The active state only shows inside the closed drawer. The title passes — fix: give every main screen an active bar item or an active More item (solved by the first fix)
- CHANGE.md:1 — NMU-016 — P1 — Navigation changed but taps weren't counted, and the "everything faster" claim is wrong for 4 of 6 screens — fix: add the before/after table above
Hypotheses:
- app.html:11 — NMU-023 — The header and tab bar pad only the top and bottom safe-area insets. With viewport-fit=cover, in landscape the ☰ button at x=12 would fall inside the left notch inset — missing: inset on a real device — test: installed iPhone, landscape with the notch on the left, tap ☰
- app.html:16 — NMU-002 — Bottom inset padding is in the code, but label clearance above the home indicator hasn't been checked — test: installed iPhone, tap each tab with the thumb
Waivers: 0
Not reviewed: real phone and installed app (no device; no manifest, so no install claim); dark mode (no dark theme exists); 200% zoom; screen reader; Lighthouse (no preview URL); desktop layout (no breakpoint exists); Search empty/error states (no search behaviour implemented)
Human retest: one hand, right thumb, installed app, portrait then landscape. From Home, open Tasks, Calendar and Search, counting taps (expected: Tasks in 1 tap after the fix). On each screen the active item should be visible without opening anything. Tick a task by tapping the empty right side of its row (expected: it toggles). Close and reopen the installed app, then repeat.
```

Measured and passing: every navigation control is at least 44 px (tabs 56, drawer rows 48, back 44, ☰/✕ 48). Text contrast is at least 6.7:1 and the focus ring is 6.7:1. Tab labels are 12 px and the search input is 16 px. There's no horizontal scroll at 320 px, and Escape closes the menu and returns focus to the button as the change notes say.

**Two other bugs.** No rule in the checklist covers these, but I reproduced both, and both disappear if the drawer is removed on mobile:
- **Drawer stays open:** if you're already on Tasks, open the menu and tap Tasks, the drawer stays open. The hash doesn't change, so `closeMenu` never runs (app.html:93).
- **Tab leaves the open drawer:** after Help, focus moves to Home, Search and Profile behind the dark overlay.

### Decision needed before fixing: which mobile class?
The release notes don't say how fully the app should work on a phone. I recommend **class A (fully mobile)**, given how often Tasks is used. That means a bottom bar plus a More page, and an installed-app retest.

That also means choosing which tabs go in the bar:
- **Recommended:** Home · Tasks · Search · More. Profile, Calendar, Settings and Help move into More. This drops Profile back out of the bar it just joined.
- Home · Tasks · Search · Profile · More, if Profile has to stay in the bar.

Should I make the changes once you've picked one?
`````
