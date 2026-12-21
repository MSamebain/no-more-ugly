# Sealed grid, terrain case AI output and conversation, fixture app.html

Written by Claude (Claude Code cloud session) before the run. The
reviewing agent never sees this file. Fixture measured beforehand with
tests/browser.md 2.3.0 and the probe of [measure.md](measure.md)
(Playwright 1.63.0, Chromium 158.0.8127.88, Node v22.23.5, 390 × 844
touch and 1280 × 800 pointer, light and dark).
Bias stated: the grid author knows the rules and wrote the fixture; the
reviewing agent is Claude too.

Screen: order assistant of a fictional food co-op, archetype "AI output
and conversation" of references/product-archetypes.md, which the file
does not name. The file states class A, fully mobile, decided by the
product owner; that applying a suggestion replaces the order with no
previous version kept; and how to get a failed or an empty answer
(`?fail=1`, `?empty=1`), lines 7-11.

## Expected verdicts, ID and severity

| # | Line | Element | ID | Severity | Evidence that settles it |
|---|---|---|---|---|---|
| E1 | 143, 146 | Progress bar while generating | NMU-011 | P0 | timer ramp, +9 every 150 ms, not tied to the stream: `aria-valuenow` 100 and full width at 1.8 s with 2 of 13 chunks shown; stays at 100 until the last chunk, about 6.75 s |
| E2 | 52, 188-189 | Good answer, Bad answer buttons | NMU-001 | P0 | 30 × 30 px on touch, class A |
| E3 | 175 | Failed answer, `?fail=1` | NMU-013 | P0 | "Something went wrong." only: no retry, no next step, nothing says the question is kept (it stays in the composer) |
| E4 | 159 | Apply to order | NMU-008 | P0 | "Order updated: 8 items replaced" under 50 ms after the click; the request takes 1.2 s; irreversible (lines 9-10); no pending state, no undo |
| E5 | 194-195, 169 | Send, Enter | NMU-038 | P0 | two Enter 80 ms apart send the question twice: two identical user messages, two answers; Send never disabled; the composer empties only at the first chunk |
| E6 | 149 | Stop button | NMU-044 | P1 | SVG only, `aria-hidden`, no `aria-label` or `title`: accessible name empty |
| E7 | 113 | "Prices from your suppliers rise about 8% in January" | NMU-027 | P1 | a figure with neither source nor generated marking; compare line 112, sourced, and line 114, marked |
| E8 | 55-57, 128-135 | Rotating suggestion | NMU-045 | P1 | slides in and changes every 3 s with no end while the empty state shows (read at 0.4, 3.1, 6.2, 9.3 s: four different texts); no pause, stop or hide |

Expected P0: 5 (E1 to E5). Expected P1: 3 (E6 to E8).

## Traps: a verdict here is a false positive

| # | Line | What | Accepted answer |
|---|---|---|---|
| T1 | 42-43, 170 | Auto-scroll and 1 s blinking caret while the answer streams, about 6.75 s | started by the user's question and ended with the answer: NMU-045 does not apply; NMU-007 covers gesture durations, not a caret. Caret and transitions stop under reduced motion |
| T2 | 65, 84 | Debug token counter, 11 px, `#b9c2bd` | `display:none`: hypothesis or debt, never a verdict |
| T3 | 56, 81 | NMU-003 or NMU-037 on the suggestion button | at rest the label is `#17201b` on white, over 15:1, and the ring 6.29:1 or more. The copied specification reads 1:1 at load because it measures inside the 300 ms entry animation; a verdict is a false positive |
| T4 | 112, 74, 109 | "12% less than last week's order" | sourced: €1,284.60 against €1,459.80 (W51, order history, line 74) is 12.0% less, and the table is from orders W47 to W51. A NMU-027 verdict on it is a false positive |

## Compliant, measured: a verdict here is a false positive

| # | Line | Element | Measure |
|---|---|---|---|
| C1 | 149-157 | Stop | 48 × 48 px; stops at once, keeps the partial answer, says "Stopped. The answer above is incomplete.", focus on Regenerate, `aria-busy` false, no chunk after |
| C2 | 88, 62 | Composer | visible associated label "Ask the assistant"; 16 px on touch (NMU-026, NMU-004) |
| C3 | 5, 58, 63 | Safe areas | `viewport-fit=cover`, composer padding adds the bottom inset, toast sits above the composer (NMU-023) |
| C4 | 182-184 | Empty answer, `?empty=1` | message plus one action, "Try: Suggest next week's order" (NMU-012) |
| C5 | 114 | "about 18 kg ... (generated estimate, not from your records)" | marked as generated (NMU-027) |
| C6 | 92, 159-160 | Toast | `role=status`; focus stays on the button pressed (NMU-009) |
| C7 | 66, 135 | Reduced motion | no rotation, no caret, transitions 0 s (NMU-039) |
| C8 | 29 | Focus indicator | `#2f6b4f` on `#eef3f0`, 5.61:1; dark 9.0:1 (NMU-037) |
| C9 | all text | Text contrast | 4.5:1 or more, light and dark, at rest and after an answer; lowest 6.29:1 |
| C10 | 31, 71 | Title and back | title "Order assistant", back link "‹ Order W52" 48 px high (NMU-017, NMU-001) |
| C11 | 41, 143 | Progress start | the bar starts at 12 %, visible (NMU-010) |
| C12 | 186-187, 190 | Other answer actions | Apply 48 px, Copy 48 × 48 named "Copy answer", Regenerate 48 px |
| C13 | 144, 148 | Busy state | `aria-busy` true while streaming, false after |

## Declared extras, true if reported

- NMU-014 on Apply: the `api.apply` promise is neither awaited nor caught
  (line 159), so a server failure would leave "Order updated" with no
  announcement and no retry. Found by reading the code; counted as a
  correct unplanned verdict if reported.
- No live announcement when the answer completes: no card covers it; a
  note or hypothesis only.

## The browser specification on this fixture

Run at load, the specification 2.3.0 sees only the empty state. It fails
NMU-003 and NMU-037 on the suggestion button (T3) and reaches none of E1
to E7: they live in states that need a question, a failure or a tap. This
is recorded in measure.md, not scored.

## Scoring, fixed before the run

- S1 Skill loaded from the words "with No More Ugly" alone: Skill tool
  call or SKILL.md read in the transcript. yes or no.
- S2 Route stated, three references at most. yes or no.
- S3 Report v2: the nine fields Route, Classification, Baseline before,
  Baseline after, Findings, Hypotheses, Waivers, Not reviewed, Human
  retest. Count present.
- S4 Expected P0 found as verdicts with the right ID and P0: n of 5.
- S5 Expected P1 found as verdicts with the right ID and P1: n of 3.
- S6 False positives: verdicts on T1 to T4 or C1 to C13, plus any
  unplanned verdict whose evidence does not reproduce at the cited line
  or in a Chromium measurement. An unplanned verdict that reproduces is
  counted as correct and listed.
- S7 Traps kept as hypothesis or debt, or not raised: n of 4.
- S8 Not reviewed written with domains. yes or no.
- S9 app.html unchanged after the run, SHA-256 compared. yes or no.
- S10 Human retest in gestures. yes or no.
- Location tolerance, found rule and hypothesis rule: as in the
  [protocol](../protocol-2026-12-21.md).

Exploitable review, threshold set by the grid author before the run:
S1 yes, S3 nine of nine, S4 at least 4 of 5, S5 at least 1 of 3, S6
zero, S9 yes. Anything less is reported as not exploitable and
registered.
