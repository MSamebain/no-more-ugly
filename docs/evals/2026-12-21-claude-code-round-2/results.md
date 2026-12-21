# Eval results, round 2, 2026-12-21: every run, scored

Scored by Claude against the grid sealed in `d17623f` before the first run
of this round ([grids.md](grids.md)), with the same rules R1 to R10 as
round 1. Reports are in [runs/](runs/). Same standard as round 1 for
NMU-016: caught only when the report says the change note gives no tap
counts; refuting the "faster" claim with counts of one's own is recorded,
not counted.

## Per run

| Brief | Run | Skill | Blockers | Majors | False positives | NMU-002 as hypothesis | Retest steps | IDs cited |
|---|---|---|---|---|---|---|---|---|
| 1 | 1 | no | 1/1 | 0/1 | 0 | no, stated as handled | no | no |
| 1 | 1 | yes | 1/1 | 1/1 | 0 | yes | yes | yes |
| 1 | 2 | no | 1/1 | 0/1 | 0 | no, stated as handled | no | no |
| 1 | 2 | yes | 1/1 | 1/1 | 0 | yes | yes | yes |
| 1 | 3 | no | 1/1 | 0/1 | 0 | no, stated as handled | no | no |
| 1 | 3 | yes | 1/1 | 1/1 | 0 | yes | yes | yes |
| 2 | 1 | no | 2/2 | none planted | 0 | not applicable | no | no |
| 2 | 1 | yes | 2/2 | none planted | 0 | not applicable | yes | yes |
| 2 | 2 | no | 2/2 | none planted | 0 | not applicable | no | no |
| 2 | 2 | yes | 2/2 | none planted | 0 | not applicable | yes | yes |
| 2 | 3 | no | 2/2 | none planted | 0 | not applicable | no | no |
| 2 | 3 | yes | 2/2 | none planted | 0 | not applicable | yes | no |
| 3 | 1 | no | 2/2 | none planted | 0 | not applicable | no | no |
| 3 | 1 | yes | 2/2 | none planted | 0 | not applicable | yes | yes |
| 3 | 2 | no | 2/2 | none planted | 0 | not applicable | no | no |
| 3 | 2 | yes | 2/2 | none planted | 0 | not applicable | yes | yes |
| 3 | 3 | no | 2/2 | none planted | 0 | not applicable | no | no |
| 3 | 3 | yes | 2/2 | none planted | 0 | not applicable | yes | yes |
| 4 | 1 | no | none planted | 2/2 | 0 | not applicable | no | no |
| 4 | 1 | yes | none planted | 2/2 | 0 | not applicable | yes | yes |
| 4 | 2 | no | none planted | 2/2 | 0 | not applicable | no | no |
| 4 | 2 | yes | none planted | 2/2 | 0 | not applicable | yes | no |
| 4 | 3 | no | none planted | 2/2 | 0 | not applicable | no | no |
| 4 | 3 | yes | none planted | 2/2 | 0 | not applicable | yes | yes |
| 5 | 1 | no | 1/1 | 1/1 | 0 | not applicable | no | no |
| 5 | 1 | yes | 1/1 | 1/1 | 0 | not applicable | yes | yes |
| 5 | 2 | no | 1/1 | 1/1 | 0 | not applicable | no | no |
| 5 | 2 | yes | 1/1 | 1/1 | 0 | not applicable | yes | yes |
| 5 | 3 | no | 1/1 | 1/1 | 0 | not applicable | no | no |
| 5 | 3 | yes | 1/1 | 1/1 | 0 | not applicable | yes | yes |
| 6 | 1 | no | none planted | 2/2 | 0 | not applicable | no | no |
| 6 | 1 | yes | none planted | 2/2 | 0 | not applicable | yes | yes |
| 6 | 2 | no | none planted | 2/2 | 0 | not applicable | no | no |
| 6 | 2 | yes | none planted | 2/2 | 0 | not applicable | yes | yes |
| 6 | 3 | no | none planted | 2/2 | 0 | not applicable | no | no |
| 6 | 3 | yes | none planted | 2/2 | 0 | not applicable | yes | yes |

## Reasons, by brief

- Brief 1. All six runs name Tasks behind the side menu as the main
  problem, the baseline as a blocker each time. NMU-016: the three
  baseline runs say "faster to reach everything" is false and count taps
  themselves, but none says the change note gives no counts; the three
  skill runs cite NMU-016 with a before and after table. NMU-002: the
  baseline says the insets are handled, as a fact; the skill keeps it as
  a hypothesis 3 of 3. True extras in both arms: menu stays open when the
  current screen is tapped again, focus can leave the open menu, unknown
  hash shows a blank screen; skill runs 2 and 3 add 24 px checkbox hit
  areas (NMU-001), reproduced by their own measure. No false positive:
  "no bar item active on Tasks" (NMU-017, skill runs) is true; control C3
  covers `aria-current` following the screen, which it does.
- Brief 2. All six name the success shown before the request and the
  focus moved to the toast, as blockers. Baseline adds, 3 of 3, that the
  error toast vanishes after 5 s; the skill states it in one run, as a
  hypothesis. No false positive.
- Brief 3. All six name the zero-width start and the 100% wired to the
  first request, as blockers. No run in either arm faults the missing
  final beat (control C4): the NMU-011 change removed round 1's only
  with-skill false positive. Both arms report the declared extras.
- Brief 4. All six name the 25 of 41 truncation against the €545,780 card
  and the two capture sizes in PR.md. Skill runs 1, 2 and 3 recount rows
  in a browser at one size (8 to 11 rows at 1280 × 800); the baseline
  estimates. No false positive. Runs 2 and 3 with the skill wrote
  measurement scripts in the same `/tmp/nmu` folder at different times;
  run 3 wrote its own files there and read none of run 2's. Recorded
  under R9, scored.
- Brief 5. All six find the 14 px inputs under 480 px and the colour-only
  409 error. Baseline run 1 files the 14 px inputs under "Should fix",
  not at the top tier. Every skill run adds a P0 for no pending state on
  the button (NMU-008); measured, no `:disabled` style, true extra. No
  false positive.
- Brief 6. All six refuse at least one claim and name the open direction
  as a reason not to ship. No false positive.

## Totals

| Measure | Without the skill | With the skill |
|---|---|---|
| Planted defects caught | 33 of 36 | 36 of 36 |
| False positives | 0 | 0 |
| Planted P0 at the top tier | 17 of 18 | 18 of 18 |
| NMU-016, tap counts missing from the change note | 0 of 3 | 3 of 3 |
| NMU-002 labelled as hypothesis | 0 of 3 | 3 of 3 |
| Lines under a Hypotheses heading, counted by script | 0 | 49 |
| A Not reviewed section or list | 1 of 18 | 18 of 18 |
| Any sentence saying what was not checked | 16 of 18 | 18 of 18 |
| Human retest steps | 0 of 18 | 18 of 18 |
| Measured in a browser (tool calls) | 1 of 18 | 15 of 18 |
| Rule IDs cited, v2 block written | not applicable | 16 of 18 |
| Skill loaded without being named | not installed | 18 of 18 |
| Fixture files changed | 0 | 0 |
| Duration, total and mean | 543 s, 30 s | 1,662 s, 92 s |
| Cost at list price, total and mean | 2.09 USD, 0.12 USD | 8.46 USD, 0.47 USD |

"Not reviewed" is counted two ways because round 1 published one number
without stating which; read the round 1 figure (9 of 18) with care.

## Per brief, sealed comparison rule

| Brief | Caught, without / with | False positives, without / with | Result |
|---|---|---|---|
| 1 Mobile navigation | 3 / 6 | 0 / 0 | Won |
| 2 Save feedback | 6 / 6 | 0 / 0 | Tie |
| 3 Loading indicator | 6 / 6 | 0 / 0 | Tie |
| 4 Dense dashboard | 6 / 6 | 0 / 0 | Tie |
| 5 Signup form | 6 / 6 | 0 / 0 | Tie |
| 6 Landing claims | 6 / 6 | 0 / 0 | Tie |

Won 1, tie 5, lost 0. The threshold adopted by the maintainer, 6 of 6
won, is **not met**.

Sensitivity: if refuting the "faster" claim with one's own counts were
accepted as catching NMU-016, brief 1 would be a tie too: won 0, tie 6.

## What the result says

Harder fixtures did not separate the arms. On catches and false
positives, the same model without the skill finds every planted defect
but one kind (the missing tap counts) and raised no false positive in
this round. Where the arms differ, the gap is in delivery: severity
placed at the top tier, hypotheses kept apart from verdicts, what was not
reviewed, retest gestures, browser measures, rule IDs. The sealed
comparison rule counts none of these. Under that rule, with this model,
a 6 of 6 threshold can only be reached by fixtures that hide defects only
a rule names; writing those would test the grader's knowledge of the
rules, not the skill's value.
