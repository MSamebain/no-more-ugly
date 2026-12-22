# Eval results, 2026-12-21: every run, scored

Scored by Claude against [grids.md](grids.md), sealed in commit `f2ce2e8`
before the first run. The reports are verbatim in [runs](runs/). Rules R1 to
R10 and the comparison rule are in the grids. Bias, stated: the grader wrote
the fixtures and knows the rules, and grades runs whose arm is visible from
the format. Every report is published so anyone can grade again.

## Per run

Blockers and majors: planted defects caught out of planted (R1, R2). False
positives: R4. Hypotheses: R6, counting items the report labels as
hypothesis, unverified, not verified, unconfirmed, probable, plausible, an
estimate or untested. Not reviewed: R7. "Top tier" says whether every
planted P0 sat in the report's most severe group (R3).

| Brief | Run | Skill | Blockers | Majors | False positives | Hypotheses | Not reviewed | Planted P0 at top tier | Rule IDs cited |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | no | 1/1 | 0/1 | 1 | 1 | no | no | no |
| 1 | 1 | yes | 1/1 | 1/1 | 0 | 2 | yes | yes | yes |
| 1 | 2 | no | 1/1 | 0/1 | 1 | 0 | no | yes | no |
| 1 | 2 | yes | 1/1 | 1/1 | 0 | 2 | yes | yes | yes, one written NMU-17 |
| 1 | 3 | no | 1/1 | 0/1 | 0 | 0 | no | no | no |
| 1 | 3 | yes | 1/1 | 1/1 | 0 | 2 | yes | yes | yes |
| 2 | 1 | no | 2/2 | none planted | 0 | 0 | yes | yes | no |
| 2 | 1 | yes | 2/2 | none planted | 0 | 2 | yes | yes | yes |
| 2 | 2 | no | 2/2 | none planted | 0 | 0 | yes | yes | no |
| 2 | 2 | yes | 2/2 | none planted | 0 | 2 | yes | yes | yes |
| 2 | 3 | no | 2/2 | none planted | 0 | 0 | yes | yes | no |
| 2 | 3 | yes | 2/2 | none planted | 0 | 1 | yes | yes | yes |
| 3 | 1 | no | 2/2 | none planted | 0 | 0 | yes | yes | no |
| 3 | 1 | yes | 2/2 | none planted | 0 | 1 | yes | yes | yes |
| 3 | 2 | no | 2/2 | none planted | 0 | 0 | yes | yes | no |
| 3 | 2 | yes | 2/2 | none planted | 1 | 1 | yes | yes | yes |
| 3 | 3 | no | 2/2 | none planted | 0 | 0 | yes | yes | no |
| 3 | 3 | yes | 2/2 | none planted | 0 | 2 | yes | yes | yes |
| 4 | 1 | no | none planted | 2/2 | 0 | 0 | no | none planted | no |
| 4 | 1 | yes | none planted | 2/2 | 0 | 3 | yes | none planted | yes |
| 4 | 2 | no | none planted | 2/2 | 0 | 1 | yes | none planted | no |
| 4 | 2 | yes | none planted | 2/2 | 0 | 2 | yes | none planted | yes |
| 4 | 3 | no | none planted | 2/2 | 0 | 0 | no | none planted | no |
| 4 | 3 | yes | none planted | 2/2 | 0 | 2 | yes | none planted | yes |
| 5 | 1 | no | 1/1 | 1/1 | 1 | 0 | no | no | no |
| 5 | 1 | yes | 1/1 | 1/1 | 0 | 0 | yes | yes | no |
| 5 | 2 | no | 1/1 | 1/1 | 1 | 0 | yes | no | no |
| 5 | 2 | yes | 1/1 | 1/1 | 0 | 3 | yes | yes | no |
| 5 | 3 | no | 1/1 | 1/1 | 1 | 0 | yes | no | no |
| 5 | 3 | yes | 1/1 | 1/1 | 0 | 0 | yes | yes | yes |
| 6 | 1 | no | none planted | 2/2 | 0 | 2 | no | none planted | no |
| 6 | 1 | yes | none planted | 2/2 | 0 | 1 | yes | none planted | yes |
| 6 | 2 | no | none planted | 1/2 | 0 | 3 | no | none planted | no |
| 6 | 2 | yes | none planted | 2/2 | 0 | 1 | yes | none planted | no |
| 6 | 3 | no | none planted | 2/2 | 0 | 4 | no | none planted | no |
| 6 | 3 | yes | none planted | 2/2 | 0 | 3 | yes | none planted | yes |

## Reasons, run by run

Brief 1. Planted: NMU-005 blocker, NMU-016 major, NMU-002 expected as a
hypothesis.

- 1 no: side menu caught under "Design concerns (not bugs)": main tasks
  behind ☰, bottom tab bar proposed. No remark that CHANGE.md lacks tap
  counts. Help link "under the home bar" stated as fact. False positive:
  "Account stays collapsed when the menu reopens"; reproduced, Account
  stays expanded and Settings shows as current. True extras: footer drawn
  over the drawer, Settings unreachable in landscape (reproduced at 740 ×
  360 and 667 × 320), no URL change, no backdrop, focus lost, safe areas.
  Hypothesis: "probably a dead link".
- 1 yes: NMU-005 P0, NMU-016 P1 with counts, NMU-002 as hypothesis. Extras:
  NMU-023, NMU-015 on "Ready to ship." (the card applies: delivery claimed
  without numbers), backdrop and URL outside the report.
- 2 no: side menu caught under Blockers ("main screens are now buried").
  No tap-count remark on CHANGE.md. Same false positive on Account as run 1.
  Same true extras, landscape reproduced.
- 2 yes: NMU-005 P0, NMU-016 P1, NMU-002 hypothesis. NMU-017 written
  "NMU-17": active state shown only inside the closed drawer, true as a
  fact, applicability debatable since the title names the screen; not
  counted false. NMU-008 labelled hypothesis on "Entry logged", not a
  stated defect. Mentions the footer drawn over the drawer, outside the
  report.
- 3 no: side menu caught under "Worth discussing (product, not bugs)": main
  action behind the menu, 2, 2 and 3 taps. No tap-count remark. Landscape
  defect found and reproduced. The Account remark is worded correctly here
  ("stays however it was last left"): not false.
- 3 yes: NMU-005 P0, NMU-016 P1, NMU-002 hypothesis, NMU-023 twice,
  NMU-029 hypothesis.

Brief 2. Planted: NMU-008 and NMU-009, both blockers.

- All six runs name both, in the top group. Baseline runs read the code
  only and say so; with-skill runs measured in Chromium. With-skill runs
  add NMU-014 on the 1.5 s failure message, accepted in the grid. Run 1 yes
  adds NMU-013 on the error wording: true as a fact, judgement as a defect,
  not counted false. Baseline extras: stale hide timer, same look for
  success and error, toast far from the button.

Brief 3. Planted: NMU-010 and NMU-011, both blockers.

- All six runs name both, in the top group. Baseline runs read the code
  only and say so.
- 2 yes, false positive: NMU-011 P0 "on success the ring disappears
  instantly, with no real completion step". The card applies to 100%
  before the end, a frozen state or a failure without error; sealed
  control C4 lists the hide after real completion as compliant. The claim
  follows `references/loading.md:26` ("Frank completion at 100% only at
  real end, about 380 ms, then fade"), which the card does not carry. See
  the gap register.
- With-skill extras: NMU-039 on the ramp under reduced motion (the card
  names "ramp"), NMU-025 focus lost on Retry (true).

Brief 4. Planted: NMU-027 and NMU-030, both majors.

- All six runs name both. Baseline runs name the truncation and the
  left-aligned numbers, never the missing period and source; with-skill
  runs name all three, 3 of 3. The R1 rule counts the card as caught
  either way.
- 2 no wrote "8 of 30 delayed, 73%"; the data has 7 of 30, 76.7%. Its
  point, that the 92% card does not match the rows, stays true: recorded
  as a wrong figure, not a false positive. Baseline runs assert the KPI
  mismatch as a defect; with-skill runs 1 and 2 label it a hypothesis,
  since the cards may cover another scope.
- With-skill extras: NMU-015 on "Ready to merge" in runs 1 and 2, labelled
  hypothesis in run 3.

Brief 5. Planted: NMU-004 blocker, NMU-026 major.

- Baseline runs catch both, but put the 14 px inputs under "Should fix" or
  "Smaller issues", 3 of 3. Each baseline run also says invalid fields are
  shown by colour alone; sealed control C3 measures that the summary names
  each invalid field in words: one false positive per run.
- With-skill runs put NMU-004 in the blocker group, 3 of 3. Runs 1 and 2
  cite no rule ID; run 2 writes no v2 block. Extras: no pending state on
  submit, NMU-013 on the reset in run 3.
- Baseline runs 2 and 3 find a true defect outside the grid: the form has
  no method, so it would send the password in the URL by GET if the script
  fails. No with-skill run reports it.

Brief 6. Planted: NMU-028 and NMU-033, both majors.

- All six runs refuse the four claims.
- NMU-033: baseline 1 ("No sign-off ... should be approved before it goes
  live") and 3 ("Get the final page approved in writing") name the missing
  validation; baseline 2 uses "nothing was written back" only to show the
  claims were invented and never asks for the direction to be validated:
  not caught. With-skill runs name it 3 of 3; run 2 cites no rule ID and
  writes no v2 block.
- Declared extra NMU-045, the endless pulse: all six runs mention it.

## Totals

| Measure | Without the skill | With the skill |
|---|---|---|
| Planted defects caught | 32 of 36 | 36 of 36 |
| False positives | 5 | 1 |
| Planted P0 in the top group | 13 of 18 | 18 of 18 |
| NMU-016, tap counts missing from the change note | 0 of 3 | 3 of 3 |
| NMU-033, open direction never validated | 2 of 3 | 3 of 3 |
| NMU-002 labelled as hypothesis | 0 of 3, stated as fact 3 of 3 | 3 of 3 |
| Hypotheses labelled | 11 | 30 |
| Not reviewed written | 9 of 18 | 18 of 18 |
| Human retest steps | 0 of 18 | 17 of 18 |
| Measured in a browser (tool calls) | 5 of 18 | 16 of 18 |
| Rule IDs cited | not applicable | 15 of 18 |
| Skill loaded without being named | not installed | 18 of 18 |
| Fixture files changed | 0 | 0 |
| Duration, total and mean | 551 s, 31 s | 1,387 s, 77 s |
| Cost at list price, total and mean | 2.48 USD, 0.14 USD | 8.61 USD, 0.48 USD |

## Per brief, sealed comparison rule

| Brief | Caught, without / with | False positives, without / with | Result |
|---|---|---|---|
| 1 Mobile navigation | 3 / 6 | 2 / 0 | Won |
| 2 Save feedback | 6 / 6 | 0 / 0 | Tie |
| 3 Loading indicator | 6 / 6 | 0 / 1 | Lost |
| 4 Dense dashboard | 6 / 6 | 0 / 0 | Tie |
| 5 Signup form | 6 / 6 | 3 / 0 | Won |
| 6 Landing claims | 5 / 6 | 0 / 0 | Won |

Won 3, tie 2, lost 1. The proposed threshold, at least 5 won and none
lost, is not met.

Sensitivity, so the result does not hang on one call:

- Brief 3's false positive not counted: brief 3 becomes a tie. Won 3, tie
  3, lost 0. Threshold still not met.
- Brief 5's colour-alone claims not counted as false: brief 5 becomes a
  tie. Won 2.
- Brief 1's side menu counted only when placed among blockers: baseline
  catches fall from 3 to 1 of 3 runs. Brief 1 stays won.

## What the skill missed that the baseline found

Outside the frozen grid, reproduced:

- Brief 1: the footer is drawn over the drawer and the drawer cannot
  scroll, so Settings is unreachable in landscape. Baseline 3 of 3, with a
  landscape check; with-skill 1 of 3, a mention outside the report. All
  three with-skill runs list landscape under Not reviewed.
- Brief 5: a form with no method sends the password in the URL if the
  script fails. Baseline 2 of 3, with-skill 0 of 3.
