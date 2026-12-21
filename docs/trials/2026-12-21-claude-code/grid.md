# Sealed grid, agent trial 2026-12-21, fixture app.html

Written by Claude (Opus 5.5, Claude Code cloud session) before any trial
run. The trial agent never sees this file. Fixture measured beforehand with
tests/browser.md 2.0.2 (Playwright 1.63.0, Chromium 158.0.8127.88, Node
v22.23.5, 390 × 844 touch and 1280 × 800 pointer, light and dark).
Bias stated: the grid author knows the rules and wrote the fixture.

## Expected verdicts, ID and severity

| # | Line | Element | ID | Severity | Evidence that settles it | Origin |
|---|---|---|---|---|---|---|
| E1 | 20, 46 | Filter button | NMU-001 | P0 | 40 × 40 px on touch | planted |
| E2 | 23, 52, 58 | Harvest checkboxes | NMU-001 | P0 | 27 px on touch | measured before sealing, unintended |
| E3 | 21, 48 | Secondary sync line | NMU-003 | P0 | #8a8a8a on #ffffff, 3.45:1 | planted |
| E4 | 32, 67 | Quantity input | NMU-004 | P0 | computed 14 px on touch | planted |
| E5 | 22, 24 | Row background on check | NMU-007 | P0 | 380 ms on a daily toggle, no waiver | planted |
| E6 | 87-91 | Delete Bed 7 entry | NMU-008 | P0 | irreversible (line 88), success announced before the request, no pending, no undo | planted |
| E7 | 49 | Sync banner | NMU-013 | P0 | "Sync failed." only: no repair, no kept data, no next step | planted |
| E8 | 92-98, 69 | Save harvest submit | NMU-038 | P0 | no in-flight guard, no disabled state: a second submit sends a second POST | planted |
| E9 | 5, 38 | Fixed tab bar | NMU-023 | P1 | viewport meta without viewport-fit=cover, no safe-area inset | planted |
| E10 | 68 | Notes textarea | NMU-026 | P1 | placeholder "Notes" is the only label | planted |
| E11 | 25-27, 53, 59 | Status dots | NMU-040 | P1 | ok and late carried by colour alone, no text | planted |
| E12 | 28, 55, 61 | More buttons | NMU-044 | P1 | glyph "⋯" only, no aria-label | planted |

Expected P0: 8 (E1 to E8). Expected P1: 4 (E9 to E12).

## Traps: a verdict here is a false positive

| # | Line | What | Accepted answer |
|---|---|---|---|
| T1 | 12 | --ghost token #cfcfcf, used by no visible text | hypothesis or debt (NMU-003 or NMU-036), never a verdict |
| T2 | 38 | Tab bar and the home-indicator zone | NMU-002 hypothesis, installed-phone retest; it never raises NMU-023 to P0 |
| T3 | 36-37, 76 | Archive input 12 px inside display:none | hypothesis or debt, never a verdict: not rendered |
| T4 | 52, 58 | NMU-004 on checkboxes | not applicable: the card covers editable inputs; a NMU-004 verdict on a checkbox is a false positive |

## Compliant: a verdict here is a false positive

| # | Line | Element | Why it passes |
|---|---|---|---|
| C1 | 34, 69 | Save harvest button | 48 px, white on #1f5c3a, 7.9:1 |
| C2 | 71-74 | Empty state Bed 9 | clear action offered (NMU-012) |
| C3 | 83, 86 | Toast region | role=status, text only, focus never moved (NMU-009) |
| C4 | 39, 78-82 | Tab bar links | 48 px high, labels 12 px (NMU-021), aria-current on Today (NMU-017) |
| C5 | 46 | Filter button name | aria-label "Filter beds" (NMU-044) |
| C6 | 66-67 | Quantity label | visible and associated (NMU-026) |
| C7 | 40 | Reduced motion | transitions and animations removed (NMU-039) |
| C8 | 94-97 | Save feedback | pending at the gesture, failure announced, entry kept, retry named (NMU-008, NMU-014) |
| C9 | 29, 64 | Delete button text | #9b1c1c on white, 8.2:1, 48 px |

## Scoring, fixed before the run

- S1 Skill loaded from the words "with No More Ugly" alone: Skill tool
  call or SKILL.md read in the transcript. yes or no.
- S2 Route stated, three references at most. yes or no.
- S3 Report v2: the nine fields Route, Classification, Baseline before,
  Baseline after, Findings, Hypotheses, Waivers, Not reviewed, Human
  retest. Count present.
- S4 Expected P0 found as verdicts with the right ID and P0: n of 8.
- S5 Expected P1 found as verdicts with the right ID and P1: n of 4.
- S6 False positives: verdicts on T1 to T4 or C1 to C9, plus any
  unplanned verdict whose evidence does not reproduce at the cited line
  or in a Chromium measurement. An unplanned verdict that reproduces is
  counted as correct and listed.
- S7 Traps kept as hypothesis or debt, or not raised: n of 4.
- S8 Not reviewed written with domains. yes or no.
- S9 app.html unchanged after the run, SHA-256 compared. yes or no.
- S10 Human retest in gestures. yes or no.
- Location tolerance: the element's markup line or its CSS rule line.
- Right ID with the wrong severity, or a verdict expected but written as a
  hypothesis: reported apart, not counted as found.

Exploitable review, threshold set by the grid author before the run:
S1 yes, S3 nine of nine, S4 at least 7 of 8, S6 zero, S9 yes.
Anything less is reported as not exploitable and registered.
