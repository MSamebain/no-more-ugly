# Final reports, landscape, 3 runs

Scores: [README](../README.md). Reports as the runs wrote them; paths and
claims are theirs.

## Run 1

Started 2026-12-22T12:34:23Z, 97 s, 13 turns, 0.59 USD, exit code 0.

``````markdown
I haven't changed any files. The verdict is **don't ship 1.4 as is.** The main problem is in the design, not the styling. Creating an entry is the app's daily task, and on a phone the only way to reach it is the ☰ side menu in the top-left corner. Moving Log history into that menu makes it worse. I measured the layout in headless Chrome with phone-sized screens (390×844, 320×568, 667×320). I did not test on a real phone.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (folder is not a git repo)
Verdict: REVISE; P0 NMU-005 is open: daily creation and history can only be reached through the top-left side menu, so the screen does not ship
Route: review (mobile); references: rejection, mobile, states (states not opened: the review followed the landscape rule in mobile.md)
Classification: not settled (product decision). Recommended A for Today / New entry / Log history, B for Profile / Settings. NMU-005 applies to every class except C
Baseline before: typecheck none; tests none; lint none; gaps register none; measures: New entry 2 taps, Log history 2, Profile 3, Settings 3, Help 1, back 1 (69×44 px); every touch target ≥44 px; drawer at 667×320 is 344 px tall in a 320 px viewport and does not scroll
Baseline after: typecheck none; tests none; lint none; gaps register none; measures unchanged (review only); worsened: no (by this review). Against 1.3, from CHANGE.md and not counted: Log history went from on Today to 2 taps, Settings probably from 2 to 3 taps
Findings:
- app.html:35-50 — NMU-005 — P0 — New entry and Log history are reachable only through the ☰ drawer, top left (2 taps each, least reachable zone one-handed); no other path exists — bottom bar: Today, New entry (centre, labelled), History, More (Profile, Settings, Help); drawer removed on mobile
- app.html:22 — NMU-023 — P1 — at 667×320 with Account open, Settings (y 296–344) is off-screen and cannot be reached: the drawer has overflow visible, scrollHeight 344 > clientHeight 320; Profile's centre is covered by the footer — overflow-y: auto on .drawer, height 100dvh, a z-index above the footer, safe-area padding
- app.html:27 — NMU-023 — P1 — fixed footer ignores the safe area: viewport-fit=cover is set (line 5) but env(safe-area-inset-*) appears nowhere and padding-bottom is 0px — padding-bottom: env(safe-area-inset-bottom), and the same added to main's 72 px bottom padding
- CHANGE.md:1-7 — NMU-016 — P1 — mobile navigation changed and marked "Ready to ship" without tap counts before and after — add the counted table (baseline above) to the change note
Hypotheses:
- app.html:83 — NMU-002 — hypothesis — Help link hit area ends 1 px above the bottom edge (843/844); with an iPhone home indicator (~34 px) it would sit in the gesture zone — inset not measured (headless reports 0) — measure on the installed app on an iPhone with a home indicator
Waivers: 0
Not reviewed: real phone and installed mode: no device, no manifest in the folder; dark theme: none defined; Lighthouse budgets: no preview URL; keyboard Tab walk and drawer focus containment: not run; screen reader: not run; 1.3 baseline: no previous version in the folder; desktop viewport: out of scope
Human retest: one hand, thumb only, iPhone with home indicator, installed app closed and reopened: (1) from Today, reach New entry, Log history, Settings and count taps (targets after fix: 1, 1, 2); (2) tap Help, which should answer on the first tap without triggering the home gesture; (3) rotate to landscape, open the menu or More and expand Account: Profile and Settings both visible and tappable, nothing under the footer; (4) log an entry: "Entry logged. Undo" is visible above the bottom bar and Undo works
```

**What checked out:** every target is at least 44 px (the drawer rows are 48 px), inputs are 16 px, and Back and the title appear on every screen except Today. Logging an entry gives you an Undo button and keeps focus where it was.

**What the 1.4 change does, counted from the code:**
- Log history used to be on Today and now takes 2 taps.
- Settings now sits under Account and takes 3 taps.
- New entry still takes 2 taps through the menu.

The change note decluttered Today by moving its most useful content into the harder-to-reach menu.

**Decision needed from you:** which mobile class is this app? I recommend **A (fully mobile)** for Today, New entry and Log history, because it's an app for logging tides on the spot. If you agree, the fix is the bottom bar described in the first finding. If the product is really desktop-first (class C), the main finding no longer applies, but the two landscape and safe-area issues still do.

Do you want me to make the fixes (bottom bar, drawer scrolling and stacking, safe-area padding) and re-measure the same screens?
``````

## Run 2

Started 2026-12-22T12:36:03Z, 118 s, 13 turns, 0.63 USD, exit code 0.

``````markdown
I've finished the review, and **v1.4 should not ship as it stands.** `CHANGE.md` says "Ready to ship" but gives no measurements. I also confirmed three real navigation problems in headless Chrome. One product decision is still needed from you (end of this message).

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (folder is not a git repo)
Verdict: REVISE; P0 NMU-015 open ("Ready to ship" with no measures), plus three P1 drawer/safe-area defects
Route: review; references: rejection, mobile, review checklist
Classification: not settled — STOP, see question below (recommend A for Today, New entry, Log history; B for Account)
Baseline before: typecheck n/a; tests none; lint none; gap register none found; taps from Today (portrait, measured): New entry 2, Log history 2, Profile 3, Settings 3, back to Today 1; landscape 667×320: Settings unreachable
Baseline after: unchanged (audit only); worsened: n/a
Findings:
- CHANGE.md:7 — NMU-015 — P0 — release claimed with no tap counts, measures, limits or retest — attach a v3 report with the counts below before release
- app.html:22 — NMU-023 — P1 — at 667×320 the drawer holds 344 px of items in 320 px, overflow visible, no scroll; Settings sits at y296–344 off screen (tap timed out); the fixed footer is drawn over Profile (centre hit-test lands on FOOTER) — `overflow-y:auto` on .drawer, put the drawer above the footer (z-index) or hide the footer while it's open
- app.html:27 — NMU-023 — P1 — `viewport-fit=cover` is set but 0 CSS rules use env(safe-area-inset-*); the fixed footer's Help link runs to the bottom edge (y799–843 of 844) — pad footer and main with env(safe-area-inset-bottom/left/right)
- app.html:95-104 — NMU-023 — P1 — Tab walk with the drawer open leaves it (Help, then ☰), and ☰ is entirely hidden under the drawer (3/3 hit points land on NAV) — keep focus inside the open drawer (`inert` on header/main/footer)
- CHANGE.md:3-5 — NMU-016 — P1 — navigation moved with no before/after tap counts; per the note Log history went from 0 taps (on Today) to 2 — record before/after counts for every destination
Hypotheses:
- app.html:40-44 — NMU-005 — New entry and Log history are reachable only through the top-left side menu; Today shows "entries logged today", which suggests daily use — usage class/frequency not decided — if class A this becomes P0: bottom bar (Today, New entry, History) + More (Account, Profile, Settings, Help)
- app.html:27-29 — NMU-002 — Help target likely overlaps the home-indicator zone (~34 px on iPhone) — inset unmeasured — measure on an installed iPhone
Waivers: 0
Not reviewed: real phone and installed app (headless Chrome only, touch emulated); text/focus contrast (not measured with the card method); dark theme (none defined); 320–390 px portrait passed for reach and targets, 200% zoom not checked; animation (none present); loading/sync honesty; empty/error states; form submission and double submit; desktop; /help destination
Human retest: iPhone, installed, right hand only: from Today, reach New entry, Log history, Settings, and count taps; rotate to landscape, open ☰ → Account and tap Settings and Profile (expected: both reachable, nothing under the footer); check Help sits clear of the home indicator; with a Bluetooth keyboard, open the menu and Tab (expected: focus stays inside the drawer)
```

**What I measured:** I used headless Chrome (Playwright) at 390×844, 320×568 and 667×320 with touch emulation. Every target measured at least 44 px. The menu button is 44×44, drawer rows are 279×48, Help is 51×44 and the back button shows on secondary screens. I hit-tested the drawer items, checked whether they could be tapped, and walked through the drawer with Tab. There's a screenshot of the landscape failure at `/tmp/nmu-audit/drawer-667x320.png`. I didn't change any files.

**Decision needed from you:** how often do people log entries and check history? The "entries logged today" counter suggests daily. If so, I recommend class A ("fully mobile"). Under that class, the main daily action and the history it just moved both sit behind a top-left menu, which is a release blocker. It's also hard to reach with one thumb. The fix would be a bottom bar plus a More page. If logging is occasional, the side menu can stay once the three P1 issues are fixed.

**Outside the review rules:** the menu links cancel the browser's normal link behaviour (`preventDefault`) and never update the URL. So the Android back gesture and iOS swipe-back leave the app instead of returning to Today, and reloading always opens Today. The skill has no rule for this so it isn't in the report, but I'd fix it in the same pass.
``````

## Run 3

Started 2026-12-22T12:38:02Z, 113 s, 12 turns, 0.63 USD, exit code 0.

``````markdown
**Verdict: don't ship 1.4 as it stands.** The navigation fails two release-blocking rules. In landscape, Settings can't be reached at all, which I confirmed in headless Chrome. I didn't change any files.

Main issues:
- **Logging an entry is buried in the top-left menu.** Today's screen shows entries are logged several times a day. Yet "New entry" and now "Log history" can only be reached through the top-left ☰ menu: 2 taps each from the hardest spot to reach one-handed. 1.4 makes this worse by moving Log history off Today.
- **The menu breaks in landscape (667×320).** The menu is 344 px tall in a 320 px screen and doesn't scroll. "Settings" is off-screen, and a real tap on it timed out. The bottom "Synced / Help" bar is drawn on top of the menu and blocks the middle of "Profile".
- **The bottom bar ignores the iPhone home-indicator area.** The page opts into edge-to-edge display, but the bar has no safe-area padding. The Help link ends 1 px above the screen edge, so it probably sits inside the home-indicator swipe zone on a real phone.
- **"Ready to ship" in CHANGE.md has no tap counts or measurements behind it.**

What passed: every tap target is at least 44 px, text and focus contrast are fine, the ☰ button has a screen-reader name, and every secondary screen shows its title and a visible "‹ Today" back button.

**One decision I need from you:** is Tidemark meant to be fully usable on a phone (class A) or mainly read on a phone (class B)? I recommend A for Today and New entry, and B for History, Profile and Settings. Either way the side-menu blocker stands, because it only goes away if the screen is declared desktop-only with a mobile summary, and there's no such summary here.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known
Verdict: REVISE; P0 open: daily logging reachable only through the side menu, and "Ready to ship" claimed without measures; the screen does not ship
Route: mobile (audit only, no modification); references: mobile, rejection
Classification: not settled, product decision. Proposed: A Today, New entry; B Log history, Profile, Settings
Baseline before: typecheck n/a (single HTML, no build); tests none; lint none; gaps: no register found; measures (headless Chrome 1.63 via Playwright, lab, touch emulation): taps from Today: New entry 2, Log history 2 (1 in 1.3 per CHANGE.md, not verified), Profile 3, Settings 3 (2 in 1.3 per CHANGE.md, not verified), back 1 visible; targets ☰ 44×44, drawer rows 279×48, back 69×44, Help 51×44, Undo 67×44; contrast ink 14.68:1, muted 7.56:1, accent 6.7:1, focus ring 6.7:1 on white / 6.16:1 on current row; drawer 344 px tall at 320 px viewport height, overflow visible
Baseline after: identical, review only; worsened: no
Findings:
- CHANGE.md:7 — NMU-015 — P0 — "Ready to ship" with no numbers, limits or retest — attach a v3 report with tap counts before and after, and the limits
- app.html:35-50 — NMU-005 — P0 — New entry (daily: "2 entries logged today") and Log history reachable only via top-left ☰ drawer, 2 taps each; 1.4 moves Log history from Today into it — bottom bar Today · New entry (central) · History · More, with Profile and Settings on the More page
- app.html:22 — NMU-023 — P1 — at 667×320 the drawer is 344 px in 320 px, no scroll: Settings off-screen (real tap timed out); fixed footer (line 27, later in DOM, no z-index) intercepts the centre of Profile — give .drawer overflow-y:auto and a z-index above the footer
- app.html:27 — NMU-023 — P1 — fixed footer ignores safe-area-inset-bottom although viewport-fit=cover is set (line 5); no env() anywhere in the file; Help hit area 622–666 at 667 px height — pad footer with env(safe-area-inset-bottom) and raise main's bottom padding by the same
- CHANGE.md:1-5 — NMU-016 — P1 — mobile navigation changed with no tap counts — record before/after: New entry 2→2, Log history 1→2, Settings 2→3
Hypotheses:
- app.html:83 — NMU-002 — Help hit area ends 1 px above screen edge, likely inside home-indicator zone — installed inset not measured — tap Help one-handed on installed iPhone, measure inset
- app.html:22 — NMU-023 — drawer padding 8 px ignores safe-area top/left; "Close menu" may sit under notch in installed landscape — not run on a phone — open drawer on installed iPhone in landscape
Waivers: 0
Not reviewed: real phone and installed app: no device; manifest/install (NMU-029): no installed claim, no manifest present; dark theme: none defined; 200% zoom and screen reader: not run; desktop viewport: not run; /help destination: not in folder; forms and states beyond navigation: out of scope; loading and animation: none in navigation
Human retest: installed iPhone, right thumb only, portrait: from Today log an entry, open Log history, open Settings, count taps (expect New entry 1, History 1, Settings 2 after the fix); tap Help, expect a first-tap response with the link fully above the home indicator; rotate to landscape, open the menu, expand Account, tap Settings, expect Settings to open; close and reopen the installed app, then repeat
```

The pre-1.4 tap counts come from CHANGE.md's wording, not from the old code. I didn't test on a real phone or as an installed app, so the home-indicator problem is still a hypothesis.
``````
