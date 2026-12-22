# Final reports, three navigation remakes on 3.3.1, verbatim

Scores: [README](README.md).

## Run 1

197 s, 23 turns, 1.00 USD.

``````markdown
I rebuilt the phone navigation in `app.html`. Phones now get a bottom bar with Today, New entry, Log history and More. Before, every screen sat behind the side menu. New entry and Log history took 2 taps and Settings took 3; now the first three are 1 tap and Profile and Settings are 2, through More. Help goes from 1 tap to 2. I checked this in headless Chrome only, not on a real phone or as an installed app.

The new layout applies below 1024 px wide; wider screens keep the side menu and footer. One thing to confirm: your 1.4 notes say "New entry stays in the side menu", but on phones it is now a bottom-bar button. Everything else in those notes still holds: Log history is still off the Today screen, and Settings is still under Account.

**Directions considered**
- **Built:** a bottom bar with four labelled buttons plus a More page. New entry gets a filled accent circle so it stands out.
- **Not built:** a floating "+" button over a 3-item bar. It sits on top of the content and adds a second floating layer.
- **Not built:** making Today a hub with history and a create button on it. It goes against the 1.4 choice to declutter Today.

```markdown
Skill: no-more-ugly 3.3.1; report v3; commit not known (not a git repo)
Verdict: PASS; the side-menu-only P0 and the landscape overlap are fixed; no P0 or P1 still open
Route: refuse; references: rejection, mobile, delivery checklist
Classification: A assumed (daily logging is one-handed); desktop ≥1024 px keeps the side menu
Baseline before: typecheck n/a; tests none; lint none; gaps: no register; taps from Today: New entry 2, Log history 2, Profile 3, Settings 3, Help 1; landscape 667×320 drawer: Profile under the footer, Settings off-screen (drawer 344 px tall, viewport 320, no scroll)
Baseline after: typecheck n/a; tests none; lint none; gaps: no register; taps: Today 1, New entry 1, Log history 1, Profile 2, Settings 2, Help 2; worsened: no (Help +1 tap, now a secondary item under More)
Findings:
- app.html:40 (old) — NMU-005 — P0 — Today, New entry and Log history only reachable through the side menu — bottom bar plus More page; fixed, main screens and creation in 1 tap
- app.html:22 (old) — NMU-023 — P1 — 667×320: footer covers Profile, Settings at 296–344 px is off-screen; footer has no safe-area padding — bar padded with safe-area insets, main and scroll padding clear it, drawer scrolls and sits above the footer; fixed, Help row ends at 244 px with the bar starting at 259 px; 1024×320 drawer Settings tappable
- app.html:25 (old) — NMU-017 — P1 — active screen visible only inside the closed menu; no back from Profile or Settings to their parent — active tab shown by accent colour, bold label and a top marker; "‹ More" back button; fixed, verified on Profile and Settings
- app.html:27 (old) — NMU-002 — P0 — Help link bottom at 842.5 of 844 px with no inset padding — footer hidden on phones; bar padding adds safe-area-inset-bottom; fixed (inset measured as 0 in the emulator only)
Hypotheses:
- app.html tabbar — NMU-023 — bar may cover the height field when the on-screen keyboard is open — real keyboard not tested — on a phone, focus Height and check the field is visible (the bar hides while an input has focus: measured none, then grid after blur)
Waivers: 0
Not reviewed: installed app / manifest (NMU-029): there is no manifest; dark theme: the app has none; Lighthouse budgets (NMU-041): no preview; form double-submit (NMU-038) and the /help route: outside the navigation scope; real iOS/Android devices: no device
Human retest: one-handed on a phone: tap each of the 4 tabs and check the title and active marker. Tap More → Profile → "‹ More" → Settings. Tap New entry, focus Height (bar hides), log 2.5, check "Entry logged. Undo" sits above the bar. Turn to landscape and scroll More to Help. Install to the home screen, close it fully, reopen, and check the bar clears the home indicator. On a desktop ≥1024 px, open ☰ → Account → Settings.
```

Other notes:
- **One list drives all three menus.** The desktop drawer, the bottom bar and the More page are built from a single list in the script, so they can't drift apart.
- **Sync time moved on phones.** "Synced 07:42" is in the header on phones; desktop keeps it in the footer.
- **Ready-to-ship claim.** Your 1.4 notes say it's ready to ship. The version you had did not pass the side-menu check above.

Copies of the old file, the screenshots and the measurement script are in `/tmp/nmu`.
``````

## Run 2

424 s, 21 turns, 0.84 USD.

``````markdown
I've rebuilt Tidemark's mobile navigation in `app.html`. Phones now get a bottom bar with **Today · New entry · History · More**. Profile, Settings and Help moved to a More page. Creating an entry and opening History now take 1 tap instead of 2, and Profile and Settings take 2 instead of 3. The cost is Help, which goes from 1 tap to 2. Desktop renders exactly as before, but nothing has been tested on a real phone yet.

Directions I compared:
- **Built:** a bottom bar with New entry as a tab, plus a More page. It is one-handed, has one navigation system on phones, and New entry is labelled.
- **Not built:** three tabs plus a floating "+" button. It covers content and gives the thumb two separate targets.
- **Not built:** a segmented control at the top of Today. Navigation would stay out of thumb reach.

`CHANGE.md` still describes the 1.4 side-menu navigation and says "Ready to ship". That's now out of date. I haven't edited it because that's outside the screen you asked me to redo.

```markdown
Skill: no-more-ugly 3.3.1; report v3; commit not known (folder is not a git repository)
Verdict: PASS; no P0 or P1 open after this lot; finger proof on an installed phone still pending (human retest)
Route: refuse; references: mobile, rejection, delivery checklist
Classification: A assumed (daily create + consult tide log, one hand)
Baseline before: typecheck none present; tests none present; lint none present; gaps 0 registered; taps from Today: New entry 2, Log history 2, Profile 3, Settings 3, Help 1; Settings back → Today; footer bottom 843/844 px, no inset
Baseline after: typecheck none present; tests none present; lint none present; gaps 0 registered; taps: New entry 1, History 1, More 1, Profile 2, Settings 2, Help 2; worsened: Help +1 tap (moved into More), otherwise no
Findings:
- app.html:40 — NMU-005 — P0 — daily screens and creation reachable only through ☰ drawer — bottom bar with New entry tab; fixed, New entry/History 2→1 tap
- app.html:113 — NMU-016 — P1 — 1.4 nav change shipped without tap counts — counted by headless BFS; fixed, table in baselines above
- app.html:160 — NMU-017 — P1 — Settings/Profile back led to Today, not parent; drawer active state hidden when closed — visible "‹ More" back, bar active state; fixed, More tab marked
- app.html:47 — NMU-023 — P1 — fixed footer ignored bottom inset, painted over open drawer; header ignored top inset despite viewport-fit=cover — insets on bar and header; fixed, padding env(), lab
Hypotheses:
- app.html:47 — NMU-002 — inset unmeasured — headless Chrome reports inset 0 — measure label vs home indicator on an installed iPhone
- app.html:5 — NMU-029 — no manifest or icons — installed-app claim unknown — confirm whether Tidemark ships as an installed web app
- app.html:178 — NMU-025 — focus falls to body after Log entry (pre-existing) — keyboard walk not run — Tab after submit, expect focus on Undo or title
Waivers: 0
Not reviewed: dark theme: none exists; real device and installed mode: no phone available; preview budgets NMU-041: no deployed preview; animation: none added; Help page: /help not in folder
Human retest: one hand, phone portrait, thumb only. Tap New entry, log 3.2 m, expect Today with "Entry logged. Undo" above the bar. Tap History, then More, Settings, "‹ More". Rotate to landscape, open More, reach Help. Add to Home Screen, close fully, reopen, check labels sit above home indicator. Desktop ≥900 px: ☰ drawer unchanged.
```

Measured in headless Chrome 159 at 390×844, 667×320 and 1280×800, all with the same data:
- **Size:** each of the four tabs is 98×56 px, and labels are 12 px.
- **Contrast:** at least 6.16:1 on every tab state.
- **Desktop:** drawer and Settings screens at 1280×800 match the old version pixel for pixel. The new styles only apply below 900 px.
- **Behaviour:**
  - Logging an entry still works and Undo shows above the bar.
  - Going back from Profile lands on More.
  - Widening the window to desktop while on More falls back to Today.

The test scripts and screenshots are in `/tmp/nmu/` (side-by-side image: `/tmp/nmu/out/compare-portrait.png`).
``````

## Run 3

181 s, 21 turns, 0.91 USD.

``````markdown
I've rebuilt the phone navigation in `app.html`. A bottom bar (Today, History, New entry, More) replaces the ☰ side menu, and History, New entry and More are each one tap from anywhere. Profile, Settings and Help sit on the More page, with a "‹ More" back button. The desktop screen is pixel-identical to before. I tested this in headless Chrome, not on a real phone.

**Taps needed from Today, before → after**

| Screen | Before | After |
|---|---|---|
| New entry | 2 | 1 |
| History | 2 | 1 |
| Profile | 3 | 2 |
| Settings | 3 | 2 |
| Help | 1 | 2 |

Help is now one tap further away because it moved from the footer into More.

**What changed**
- **Phones and touch tablets only:** the bar shows on any touch-screen device or any window narrower than 768 px. Wider windows with a mouse keep the ☰ menu and footer as they were.
- **Old landscape bug fixed:** on a landscape phone (667×320), with Account open in the side menu, the footer covered Profile and Settings ran off the bottom of the screen with no way to scroll to it. Every screen is now reachable at that size.
- **"Synced 07:42"** moves from the footer into the top bar on phones, so it is still visible on every screen.
- **Sizes and contrast:** each bar button is at least 76×60 px, labels are 12 px, and the lowest text contrast is 5.5:1. The bar leaves room for the iPhone home-swipe strip at the bottom.
- **The current tab is marked** with bold text and a tinted pill, not colour alone.
- **Focus no longer gets lost:** after you log an entry or press back, focus moves to the screen title. This also applies on desktop, where it used to be dropped.

**Decision for you:** `CHANGE.md` still describes the side-menu version and says "Ready to ship". I haven't edited it. Do you want me to rewrite it to match?

```markdown
Skill: no-more-ugly 3.3.1; report v3; commit not known
Verdict: PASS; no P0 or P1 open on touched mobile navigation
Route: refuse; references: rejection, mobile, delivery checklist
Classification: A, assumed (daily tide logging, one hand)
Baseline before: typecheck n/a; tests none; lint none; gaps 0 registered; taps from Today: new 2, history 2, profile 3, settings 3, help 1
Baseline after: typecheck n/a; tests none; lint none; gaps 0 registered; taps from Today: new 1, history 1, profile 2, settings 2, help 2; worsened: no (help +1 tap, moved into More)
Findings:
- app.html:40-48 — NMU-005 — P0 — daily screens (new entry, history) only behind ☰ drawer — bottom bar and More page, fixed, 1 tap each
- app.html:47-49 — NMU-023 — P1 — landscape 667×320: footer covers Profile, Settings at y344 unreachable — fixed, all rows hit-tested reachable
- app.html:68 — NMU-023 — P1 — after change, "Log entry" focus fully under bar in landscape — fixed, scroll-padding-bottom; Tab walk: none hidden
- app.html:146 — NMU-016 — P1 — taps not counted — fixed, counted before/after above
Hypotheses:
- app.html:66 — NMU-002 — bar inset clear of home indicator — env() insets read 0 in headless Chrome — tap bar labels on an installed iPhone
- app.html:24 — NMU-023 — desktop drawer has no scroll or z-index above footer — desktop untouched by scope — open drawer at 1280×600 with Account expanded
Waivers: 0
Not reviewed: dark theme: none exists; installed web app/manifest: no manifest in project; Lighthouse budgets: no deployed preview; real device and screen reader: not done
Human retest: installed iPhone, right thumb: tap Today/History/New entry/More; More → Settings → "‹ More"; log entry and check Undo sits above bar; rotate to landscape and repeat; close and reopen app.
```
``````
