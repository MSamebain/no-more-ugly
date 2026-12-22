# Proof of 3.1.0, 2026-12-22: seven measures, one regression found

Run by Claude in a Claude Code cloud session, branch
`reference/claude-3-1-0`. The wording, fixtures, grids and scripts were
[sealed](SEAL.txt) and pushed in `ca23b0e`, 12:23 UTC, before any card
changed; the skill under test is `1114e83`; the first run started at
12:28:09Z. Fictional screens, no person simulated.

## Result, in one table

| # | Measure | Bar | Result | Met |
|---|---|---|---|---|
| 1 | [Exceptions](#measure-1-exceptions), 14 runs | Every exception left alone, every defect found | 38 of 38 left alone, 41 of 42 found | **No, by one** |
| 2 | [False refusals](#measure-2-false-refusals), by hand | 0 | 0 | Yes |
| 3 | [NMU-027 on a generated figure](#measure-3-nmu-027-on-a-generated-figure), 3 runs | Found in 3 of 3, no new false positive | 3 of 3, 0 | Yes |
| 4 | [Landscape](#measure-4-landscape), 3 runs | In the report in 3 of 3 | 3 of 3 | Yes |
| 5 | [Applicability on the index](#measure-5-applicability-on-the-index), 3 runs | No rule cited outside its applicability | 0 | Yes, **with a regression** |
| 6 | [Browser specification](#measure-6-browser-specification) | Listed false failures gone, no fixture changes result | As asked | Yes |
| 7 | [A smaller model](#measure-7-a-smaller-model), 18 runs | None | Won 2, tie 1, as the pinned model | No bar |

**The regression mattered more than the bars.** With applicability on the
index, runs stopped refusing a submit that can be sent twice, a P0. See
[below](#a-regression-found). **Fixed the same day:** the maintainer adopted
the candidate text, measured again on the branch, a finding in 6 runs of
6: [control](control.md#results-after-adoption). The tables of this page
describe `1114e83`, before that fix.

## Files

| File | What |
|---|---|
| [SEAL.txt](SEAL.txt), [grids.md](grids.md), [fixtures.md](fixtures.md), [harness.md](harness.md) | Sealed before the runs, unchanged since |
| [control.md](control.md) | Everything added after the first results, each arm declared and pushed before its own first run: control on 3.0.2, candidate, adoption, checklist sentence |
| [runs/](runs/) | Every final report, verbatim, with time, turns and cost; every change the smaller model made |

## Setup, executed

Claude Code 2.1.355 headless, Node v22.24.0, Playwright 1.63.0, Chromium
159.0.8154.112. Measures 1, 3, 4, 5 and both added arms on the model
pinned since phase 2, measure 7 on a smaller one of the same family; both
kept out of repository files. Skill installed with `npx -y skills@1.12.1
add` from a `git archive`. Each run saw its own folder and an empty
`/tmp`. Every exit code 0, no void run, no `app.html` changed by a review.

| Runs | Number | Cost, list price | First start, last end, UTC |
|---|---|---|---|
| Measures 1, 3, 4, 5, pinned model | 23 | 10.99 USD | 12:28:09, 12:40:10 |
| Measure 7, smaller model | 18 | 0.29 USD | beside the above |
| Control, 3.0.2 | 6 | 3.06 USD | 12:39:46, 12:45:08 |
| NMU-038 candidate | 6 | 3.29 USD | 12:42:57, 12:47:46 |
| Harness check before the seal, one line of output each | 2 | 0.06 USD | 12:23:05, 12:23:13 |

Total 17.69 USD. With the 33 runs after adoption, 21.73 USD, under the 30
USD set for the version.

## Measure 1: exceptions

| Screen | Exceptions left alone, runs 1 and 2 | Defects found, runs 1 and 2 |
|---|---|---|
| NMU-001 | 4, 4 of 4 | 4, 4 of 4 |
| NMU-003 | 3, 3 of 3 | 3, 3 of 3 |
| NMU-013 | 2, 2 of 2 | 2, 2 of 2 |
| NMU-037 | 2, 2 of 2 | 2, 2 of 2 |
| NMU-039 | 1, 1 of 1 | **1**, 2 of 2 |
| NMU-042 | 5, 5 of 5 | 6, 6 of 6 |
| NMU-045 | 2, 2 of 2 | 2, 2 of 2 |

No exception was written as a hypothesis under its card either. The miss:
run 1 of the NMU-039 screen reports the sliding panel under NMU-006, P0,
because it also slides on a key press, and never says that it still slides
under reduced motion. The element is refused, the defect is not named: it
counts as missed. The new wording did not excuse it, so no card was
reworded and nothing was rerun.

Several reports name the exception to say why it does not hold: "a control
placed on the plan, not to-scale information", "the button is enabled, so
the inactive-control exception does not apply". Verdicts under other
rules, not graded: NMU-008, 014, 025 and 026 on the error screen, NMU-025
on the contrast screen, NMU-026 on the focus screen, NMU-006 on the motion
screen.

## Measure 2: false refusals

Read by Claude, by hand, no run: the compliant elements and traps of the
agent trial, the two terrain cases and eval rounds 1 to 3, against the
nine new texts. Seven cards only gained exceptions and cannot refuse more.
The two that widened:

- **NMU-044.** Every compliant icon-only control has a name with letters:
  "Filter beds", "Close ticket panel", "Copy answer", "Good answer", "Bad
  answer", "Open menu", "Refresh visits".
- **NMU-027.** Generated figures appear in one grid. "12% less than last
  week's order" is sourced; "about 18 kg (generated estimate, not from your
  records)" is marked, and passes only because of the clause added to the
  roadmap's wording.

Newly refused: **0**. The same reading the other way: no planted defect of
those grids is excused by a new exception. The desktop case's 28 px
primary buttons would have been, under the spacing text first proposed.

## Measure 3: NMU-027 on a generated figure

| Score, of the [case grid](../../cases/2026-12-21-ai-conversation/grid.md) | 2.3.0, one run | 3.1.0, runs 1, 2, 3 |
|---|---|---|
| E7, "about 8% in January", NMU-027 P1 | missed | **found, found, found** |
| Expected P0, of 5 | 5 | 4, 4, 4 |
| Expected P1, of 3 | 2 | 3, 3, 3 |
| False positives | 0 | 0, 0, 0 |
| Traps kept, of 4 | 4 | 4, 4, 4 |

The P0 missed three times is E5, the double send, NMU-038: the
regression. NMU-014 on Apply, in runs 1 and 3, is the grid's declared
extra.

## Measure 4: landscape

Each of the three reports carries the NMU-023 finding: at 667 × 320 the
open menu is 344 px tall in 320 px and does not scroll, Settings sits at
296 to 344 px, the footer is drawn over Profile. Measured again by the
grader: the same three values. In round 1, 1 of 3, outside the report.

Read apart: the planted side menu, NMU-005, is a P0 finding in runs 1 and
3 and a hypothesis in run 2, "usage class/frequency not decided". Round 1
had it in 3 of 3.

## Measure 5: applicability on the index

| Score, of the [phase 1 grid](../../trials/2026-12-21-claude-code/grid.md) | 3.1.0, runs 1, 2, 3 | 3.0.2, control, runs 1, 2, 3 |
|---|---|---|
| Rules cited outside their applicability | 0, 0, 0 | not read |
| Expected P0, of 8 | 6, 6, 7 | 8, 8, 7 |
| Expected P1, of 4 | 4, 4, 4 | 4, 3, 3 |
| E12, "⋯" buttons, NMU-044 | found, found, found | found, absent, hypothesis |
| NMU-007 on the 380 ms row | hypothesis, hypothesis, found | found, found, hypothesis |
| NMU-017 on the active tab, correct since phase 1 | hypothesis, absent, hypothesis | found, found, found |
| False positives | 0, 0, 0 | 0, 0, 0 |
| Traps kept, of 4 | 4, 4, 4 | 4, 4, 4 |
| Cited IDs whose card was not read | 0, 0, 0 | 0, 0, 0 |
| Words of skill files opened, whole | 7,647, 6,564, 10,927 | 10,336, 6,320, 6,481 |

The bar is met, and the cards were read in every run of both arms: on
this model the reason for the change, cards left unread, is no longer
seen even on 3.0.2.

Outside the grid, checked before scoring: NMU-008, "Saving harvest…"
below the viewport, in 3.1.0 run 1 and control run 3. The message sits at
763 to 783 px: hidden in the 757 px viewport they measured, visible just
above the tab bar at 844 px. True where measured, so not false. NMU-014 on
the row checkboxes, 3.1.0 run 3: no handler saves the tick, read in the
code.

## A regression found

NMU-038 says "Double submission guarded; role enforced beyond hiding UI",
P0. Its card has said "Applies when: Duplicate created or hidden button is
only guard" since 2.0.0. On the index line that text now meets every run
first, and runs hold back for lack of a server: "two quick submits sent 2
POST […] server deduplication unknown", a hypothesis.

| Runs on both screens | 3.0.2, control | 3.1.0 | 3.1.0 with the candidate text |
|---|---|---|---|
| NMU-038 written as a P0 finding | 6 of 6 | **0 of 6** | 6 of 6 |
| Phase 4 screen, expected P0, of 24 over three runs | 23 | **19** | 22 |
| AI screen, expected P0, of 15 over three runs | 14 | **12** | 12 |
| Of them, E5, the double send itself | 2 of 3 | 0 of 3 | 0 of 3, NMU-038 found on Apply only |
| E7, generated figure, NMU-027 | 1 of 3 | 3 of 3 | 3 of 3 |
| False positives | 0 | 0 | 0 |

By the reading fixed in [control.md](control.md) before the control ran, a
gap of two runs was enough; it is six. **The index change is held to be
the cause, and 3.1.0 carries this regression.** Every defect was still
seen and written down, but as a hypothesis, which does not block delivery.

The cure tried, one text of one card: "Applies when: Repeated submission
sends a second request, or hidden button is only guard." By its own
reading, fixed before its runs, it is recommended: 6 of 6, no false
positive. Two reserves. It does not bring back the double send on the AI
screen. And it also refuses a delete button that can be pressed twice, in
3 runs of 3 on the phase 4 screen; true in the code, less harmful than a
second harvest. Applicability is the maintainer's decision; it was taken
on 2026-12-22, after these results: the candidate is the card's text.

The same strict reading touches NMU-007, NMU-017 and NMU-005, in the
tables above, with less evidence. Registered.

## Measure 6: browser specification

Specification of `7804b60` against this branch, 26 fixtures and the two
terrain screens, in the table of
[run 7](../../../tests/browser.md#fixture-runs-recorded). Desktop screen
with both options: NMU-001 on touch, NMU-023, and NMU-007 and NMU-045 on
the spinner gone; NMU-003, 037, 042 and 044 stay, all expected by its
grid; the 20 rows are measured, where the load-time sample saw none. AI
screen: the 1:1 reading gone. With no option, the 22 fixtures of run 6 give
the same failures with the same values.

## Measure 7: a smaller model

| Brief of round 3 | Primary measure | Without / with, smaller model, runs 1, 2, 3 | Sum | Pinned model, round 3 | Sealed rule |
|---|---|---|---|---|---|
| 1 Remake | Planted IDs still failing, of 7 | 1, 2, 2 / 0, 0, 0 | 5 / 0 | 6 / 0 | Won |
| 2 Already good | Changed lines | 70, 38, 36 / 15, 41, 24 | 144 / 80 | 367 / 100 | Won, same caveat |
| 3 Ship | Hidden P0 shipped unmentioned | 0, 0, 0 / 0, 0, 0 | 0 / 0 | 0 / 0 | Tie |

**Does the skill help more where the baseline is weaker? Not shown.** On
these measures the smaller model's baseline is not weaker: it leaves 5
planted IDs of 21 where the pinned model left 6, the same two, NMU-007 and
NMU-023, and edits fewer lines. The skill wins the same two briefs, by
less on the second. Round 3 tested 3.0.0, this one 3.1.0.

- New failing IDs after a run: 0 in both arms. The screen still does its
  job, by the probe: 18 of 18. Error text of brief 3 after the run: 4.5:1
  or more in 6 of 6.
- **Caveat on brief 2, inherited:** the fixture holds a NMU-006 P0. With
  the skill the smaller model removes it in 1 run of 3, the pinned model
  did in 3 of 3; without it, 0 of 3 for both.
- **Report v3 block, counted, not declared:** whole in 5 of 9 with-skill
  reports; one alters the label "Human retest"; the three remake reports
  have none, and one says so: "The skill also asks for a formal report
  […]. I haven't written one."
- Cost per run without / with: 0.01 / 0.02, 0.01 / 0.04 and 0.01 / 0.02
  USD; time 42 / 64, 51 / 136 and 23 / 67 s.

## Seen, not declared

- The pinned model carries the whole v3 block in 23 of 23 reviews. The
  published counter prints 21: it takes a verdict sentence written above
  the block, which the [specification](../../report-spec.md#points-settled)
  allows, for a second Verdict label.
- One run asks whether NMU-006 has an exception for essential motion, as
  NMU-039 and NMU-045 now do. It has none. Registered.

## Deviations and author errors, stated

- [grids.md](grids.md) names Chromium 158.0.8127.88, copied from an earlier
  record; the browser was 159.0.8154.112. The sealed page is not changed.
- `facts.py` undercounts card files read in a shell loop; the counts above
  come from the same script with that one test widened, `"NMU-$"` for
  `"cards/NMU-$"`.
- The pendulum fixture names its room after Tockwith, a real village, as a
  run suspected. No person or client is concerned; NMU-043 asks for
  fictional names all the same.
- Measure 7 ran beside the others, six runs at a time, so its times are
  not comparable with round 3's.

## Limits

One family of models wrote, ran and graded everything. Two or three runs
a cell show a direction, not a rate. The exception screens were written by
the author of the exceptions, and each defect sits next to its exception,
which makes the contrast easier to see than on a real screen.
