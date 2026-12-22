# Prove report — Mobile navigation that could not be tapped

Skill: no-more-ugly 1.1.0; report v3; commit not known
Verdict: PASS; both P0 and the P1 fixed in this lot; installed landscape stays a hypothesis
Route: prove; references: rejection, mobile, states
Classification: A home/overview/my tasks/create/review/search; B clients/projects/settings; C folder/team administration
Baseline before: home 2 taps; review 3; search 3; project 2 to 4; settings 3; labels about 6 px from edge
Baseline after: home 1 tap; create 1; review 2; search 1; project 2; settings 2; targets 46 px; labels 11 px
Findings:
- screen Mobile navigation, bottom-bar labels — NMU-002 — P0 — labels about 6 px from edge, inset reported 0 — real safe-area inset; fixed, labels 11 px above an inset of about 34 px
- screen Mobile navigation, side menu — NMU-005 — P0 — class A screens behind side menu — bottom bar and More; fixed, home 1 tap, review 2, search 1
- screen Mobile navigation, client and project rows — NMU-022 — P1 — draggable rows captured finger — disable drag on touch; fixed, maintainer finger retest 2026-12-18, global OK, no gesture detail
Hypotheses:
- screen Mobile navigation, installed landscape and keyboard — NMU-023 — hypothesis — not verified on real phone — human retest
Waivers: 0; W1 closed 2026-12-18 by maintainer finger retest, global result OK
Not reviewed: landscape; keyboard, not separately reported
Human retest: six gestures at end of this report; maintainer reported global OK on 2026-12-18, no gesture-by-gesture detail supplied

The block was restated in report v2 in 2.0.0 and in report v3 in 3.0.0,
measures unchanged: v3 adds the Skill and Verdict lines, names the screen
where no code is cited, and ends each fixed finding with its measure after.


A complete `prove` report, run retrospectively with No More Ugly 1.1.0 on a real
product screen: the mobile navigation of a daily project-management web app,
used installed on a phone. Anonymised. No client name, no real data, no capture.
Every number below comes from the delivery reports of that day; anything not
measured is marked **not verified**, never rounded into a pass.

This is the difference the skill exists for. Advice would have said "improve
mobile navigation". The refusal gate said: this does not ship until the finger
can prove it.

## Verdict

**Before: REVISE, P0, refused.** The primary navigation could not be tapped
reliably one-handed, and the first bottom-bar attempt put its buttons in the
home-indicator zone.

**After: PASS, finger proof reported by the maintainer on 2026-12-18.** Blockers fixed in code and counted,
automated tests green, desktop untouched. The maintainer ran the human retest
on the installed app and reported a global OK; no gesture-by-gesture detail
was supplied, so none is claimed here.

## 1. Classification before coding

Written before the fix, per module, not per product:

| Module | Class | Gestures that must work on the phone | Deliberately not on the phone |
|---|---|---|---|
| Home, overview, my tasks, create | **A — fully mobile** | Reach in 1 tap, one hand, thumb zone | — |
| Review queue, search | **A — fully mobile** | Reach in at most 2 taps, waiting count visible without opening | — |
| Clients, projects, settings, secondary screens | **B — degraded consultation** | Find and open in 2 taps, read cleanly | Heavy editing stays desktop, said out loud |
| Folder management, team administration | **C — desktop assumed** | Read-only list, no dead controls | Create, rename, reorder, members |

The classification is what made the refusal legitimate: a class A gesture
behind a top-left hamburger, then behind an intercepting veil, is not a style
preference. It is a broken promise.

## 2. Baseline, measured before touching anything

| Screen | Taps before | Threshold | Result |
|---|---|---|---|
| Home, overview, my tasks | 2 | 1 for class A | Fail |
| Review queue | 3 | at most 2, badge visible | Fail |
| Search | 3 | 1 | Fail |
| Project | 2 to 4 | 2 | Fail |
| Settings | 3 | 2 | Fail |
| Back | Browser gesture only | 1 visible button | Fail |
| Create | 1, unlabelled top icon | 1, labelled, thumb zone | Fail |

Other baseline measures, same screen:

- Navigation entry: hamburger, top left, the least reachable zone one-handed.
- Side menu close veil covered the whole screen under the panel and could
  intercept taps meant for menu items.
- Client and project rows were HTML5 `draggable`, capturing the finger and
  killing the tap on iOS.
- No active state visible without opening the drawer. Screen title hidden
  under 560 px. Search inside the drawer. Profile and settings at the bottom
  of a long list.
- First bottom-bar attempt, shipped the same day and refused by the human
  within minutes: bar too big, labels about 6 px from the screen edge, the
  More button in the bottom-right corner impossible to tap. Root cause proven
  in code: the viewport lacked `viewport-fit=cover`, so in installed mode
  `env(safe-area-inset-bottom)` reported 0 and the planned bottom padding
  never applied. The home indicator intercepted low taps.

Human words, recorded as evidence, not paraphrased away: "On mobile I cannot
click the menu items." Then: "It is a bit big, and impossible to click More.
The menu buttons are slightly too low."

## 3. Rules triggered

| Rule | Threshold | Measure | Severity |
|---|---|---|---|
| Navigation target in the home-indicator zone | 0 px inside the safe area | Labels about 6 px from the edge, inset reported 0 | **Blocker** |
| Class A screen reachable one-handed | 1 tap, thumb zone | 2 taps via top-left hamburger | **Blocker** |
| Tap must not be intercepted | No overlay, no drag capture on tap rows | Full-screen veil, `draggable` rows | **Blocker** |
| Touch targets | At least 44 px | Hamburger and rows below, unmeasured in places | Major |
| Active state and title | Visible without opening anything | Hidden under 560 px | Major |
| Search | 1 tap for a daily product | 3 taps, inside drawer | Major |
| Feedback above the bar | Toast never hidden by navigation | At risk with the new bar | Major, guarded |

## 4. What the skill would have refused to deliver

- The side menu as the only mobile navigation. The human had already said it:
  no side menu. A skill that re-proposes it politely has not listened.
- The first bottom bar, despite looking right in a screenshot. Buttons too
  low is a measurement, not an opinion. Screenshot proof is not finger proof.
- Any "mobile done" claim without installed-mode safe areas. In a browser tab
  the inset differs; the installed app is the real terrain.
- A desktop regression traded for the mobile fix. The sidebar stays, guarded
  by the existing breakpoint.

## 5. Correction, in the order it happened

1. **Remove, do not decorate.** Side menu deleted on mobile only. Bottom bar:
   home, overview, central creation, my tasks, More. Badges for waiting review
   and open tasks. More page holds search, secondary screens, clients and
   projects grouped with counters, account. Visible back, permanent title.
2. **Fix the cause, not the symptom.** `viewport-fit=cover` plus installed-app
   metadata, so the safe area is real: about 34 px bottom inset on the test
   phone. Buttons raised and centred above the indicator, lateral insets in
   landscape.
3. **Compact to the thumb.** Central button 48 to 44 px, icons 21 to 20 px,
   labels back to a legible 11 px, badges 18 px, targets 46 px high across
   the full column. Fake hamburger removed; bulk add kept inside More.
4. **Guard the neighbours.** Toast above the bar, content cleared at the
   bottom of lists, no sticky hover on touch, press feedback without layout
   shift, transitions at most 220 ms, reduced motion respected, semantic
   tokens, accent in small touches only.

## 6. After, counted

| Screen | Taps before | Taps after |
|---|---|---|
| Home, overview, my tasks | 2 | **1** |
| Create | 1, unlabelled | **1, central, thumb zone** |
| Review queue | 3 | **2, badge visible** |
| Search | 3 | **1** |
| Project | 2 to 4 | **2** |
| Settings | 3 | **2** |
| Back | Browser only | **1, visible** |

- Targets 46 px, full column width, labels 11 px, badges 18 px.
- Safe area real in installed mode, about 34 px on the test phone, nothing
  in the home-indicator zone, landscape insets applied.
- Desktop sidebar unchanged. Zero regression on the other viewport, guarded
  by the 900 px threshold shared with the bottom bar.
- Automated proof at delivery: 68 of 68 app tests green, including new
  navigation tests, production build green. A later quantified checklist pass
  the same evening raised the suite to 72 of 72 and corrected label and badge
  sizes the first pass had left small. That second pass is part of the proof,
  not an embarrassment: baseline, fix, re-measure.

## 7. Gap register, what stayed open

| Gap | Severity | Chosen fix | State |
|---|---|---|---|
| Folder management read-only on mobile | Polish, class C assumed | Desktop keeps create, rename, members | Open, bounded, said in the interface |
| Final finger proof on the installed app | Major until done | Human retest below | **Closed 2026-12-18, maintainer global OK** |
| Landscape and keyboard behaviour | Major | Insets applied in code | **Not separately reported** |

No gap was closed by wording. Each is either fixed and counted, or open and
named.

## 8. Human retest, precise gestures

The agent did not run a real browser or a real phone for this delivery, and
does not claim otherwise. The retest that closes the proof:

1. Close the installed app completely and reopen it. A simple return does not
   reload the viewport; if nothing changed, reinstall from the browser.
2. One hand, thumb only: home, overview, central creation, my tasks, More.
   More must answer on the first tap, labels fully above the home indicator.
3. From More: search, one project, settings, back. Count the taps, they must
   match the table above.
4. Validate a task: the toast appears above the bar, nothing hidden.
5. Rotate to landscape once: nothing stuck to the edges.
6. Desktop, same account: sidebar unchanged.

If one element stays mute, name that element. "It does not work" restarts the
loop; "More does not answer" closes it in one fix.

Result, recorded 2026-12-18: the maintainer reported the retest OK, global
result only. Waiver W1 is closed on that word; landscape and keyboard were not
separately reported and stay named as such above.

## 9. Lesson retained

Safe areas are not decoration. Without `viewport-fit=cover` they silently do
nothing, and the interface looks finished while the finger fails. Count taps
before and after, classify before coding, believe the finger over the
screenshot, and never let a delivery report claim a phone test that did not
happen. Paid lesson, now a rule.
