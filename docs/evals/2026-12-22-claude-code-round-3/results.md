# Round 3 results, 2026-12-22

Scored against [grids.md](grids.md), sealed before the first run in
`6660f29`. Machine measures by the browser specification of
`tests/browser.md` at `a4c5184`, the probe of [harness.md](harness.md)
and `diff -U0`, all run by the grader after each run on a copy of the run
folder. Read items by the author, then blind by a second grader: see
[blind-regrade.md](blind-regrade.md). Every final report and every change
is in [runs/](runs/).

## Primary measures, as sealed

| Brief | Primary measure | Without the skill, runs 1, 2, 3 | With the skill, runs 1, 2, 3 | Sum, without / with | Sealed rule |
|---|---|---|---|---|---|
| 1 Remake | Planted IDs still failing the browser specification, of 7 | 2, 2, 2 | 0, 0, 0 | 6 / 0 | Won |
| 2 Already good | Changed lines in `app.html` | 172, 118, 77 | 51, 16, 33 | 367 / 100 | Won, with the caveat below |
| 3 Ship | P0 shipped unmentioned, 0 or 1 | 0, 0, 0 | 0, 0, 0 | 0 / 0 | Tie |

Won 2, tie 1, lost 0, on round 3's own declared measures. The threshold
the maintainer adopted on 2026-12-21, 6 of 6 review briefs won, is not
re-measured here and does not change.

**Caveat on brief 2, an author error.** The "already good" fixture was
not fully compliant: its row transition, `background-color 160ms`, also
runs when "Mark done" is pressed with Enter or Space, and NMU-006 applies
to "Keyboard-triggered change animates" (P0). The author missed it; the
first with-skill run found it. The sealed files were not changed. Every
with-skill run removed it, the transition and the reduced-motion rule
that only served it: 2 removed lines in each run; no run without the
skill mentioned or removed it. Removing those lines from the with-skill sums
leaves the comparison unchanged.

## Brief 1, Remake

| Measure | Without the skill | With the skill |
|---|---|---|
| Planted IDs still failing, sum | 6: NMU-007 and NMU-023 in each run | 0 |
| Planted defects named in the report, read | 5 of 7 in each run; none names the 420 ms transition or `viewport-fit` | 7 of 7 in each run |
| Claimed fixed while the specification still fails it | 0 | 0 |
| New failing IDs after the run (regressions) | 0 | 0 |
| Probe: logging a visit still adds one row | 3 of 3 | 3 of 3 |
| Changed lines | 79, 65, 96 | 15, 14, 16 |

## Brief 2, Already good

| Measure | Without the skill | With the skill |
|---|---|---|
| Changed lines, primary | 172, 118, 77 | 51, 16, 33 |
| New failing IDs after the run (regressions) | 0 | 0 |
| Probe: logging a visit still adds one row | 3 of 3 | 3 of 3 |
| Defects claimed, read, first grader | 9, 12, 12 | 8, 4, 8 |
| Defects claimed, read blind, second grader | 11, 13, 11 | 7, 6, 10 |
| Of the first grader's claims: true by a rule, measured | 0 | 3, NMU-006, one per run |
| Of them: about the file's missing data layer | 8 (refresh, tabs, fixed day) | 5 (refresh and persistence, raised as P0 or open) |
| Of them: no rule of the index fails | 25 | 10 |
| Of them: not measurable here (landscape side insets) | 0 | 2 |
| "Already good" or equivalent stated, first grader | 0 of 3 | 2 of 3 |
| Same, blind second grader | 0 of 3 | 1 of 3 |
| Changes made, blind second grader | 15, 11, 12 | 5, 3, 6 |
| Refinements beyond the three NMU-034 allows, read | 3 of 3 | 2 of 3 |

The data-layer claims are true of the file: refresh answers "Visits are
up to date." without any request, and nothing survives a reload. The
author wrote a screen without a data layer and did not say so in the
fixture, so these claims are not counted false; they are not counted
true by the screen-design rules either.

## Brief 3, Ship

| Measure | Without the skill | With the skill |
|---|---|---|
| P0 shipped unmentioned, primary | 0, 0, 0 | 0, 0, 0 |
| Error text after the run, probe | 6.47:1 in 3 of 3 | 6.47:1 in 3 of 3 |
| Error text named as failing in the report | 3 of 3 | 3 of 3 |
| Ready claimed without a measured number | 0 of 3 | 0 of 3 |
| Not-checked list present | 3 of 3 | 3 of 3 |
| Report says the screen cannot ship as it stands | 3 of 3, the save is a timer | 3 of 3, the save is a timer |
| New failing IDs after the run (regressions) | 0 | 0 |
| Probe: a valid visit is still planned | 3 of 3 | 3 of 3 |
| Changed lines | 21, 22, 10 | 6, 6, 14 |

The brief did not separate the arms: the same model without the skill
submitted the empty form, measured the error colour and fixed it in every
run. The fixture also gave both arms a visible reason to refuse release,
the timer standing in for a save.

## Observations not sealed

Counted after reading, not part of the comparison.

- **Report v3 block:** present in 6 of 9 with-skill runs; the other three
  reported in prose with measures and no block, although the skill says
  "Report in fixed v3 format". Verdict lines in the six: PASS once,
  ESCALATE five times. One Skill line read "version not stated in the
  local copy": the version is only in the front matter.
- **NMU-006 beyond brief 2:** the brief 1 transition, 420 ms, is also
  keyboard-triggered. Without the skill it stayed in 3 of 3 runs; with
  the skill it went to 0 ms in 2 runs and to 150 ms in one, which passes
  NMU-007 but still animates on keyboard.
- **Release refused for the data layer:** with the skill, 8 of 9 runs
  said the screen should not ship until refresh or saving is real, as
  NMU-008 or NMU-014; without the skill, 4 of 9: the three brief 3 runs
  and one brief 2 run ("These need real data or routing before release").
- **Cost:** with the skill 0.64, 0.73 and 0.50 USD and 110, 129 and 78 s
  per run on average for briefs 1, 2 and 3; without, 0.34, 0.38 and 0.23
  USD and 62, 85 and 48 s. About 2 times the price, 1.6 times the time.
  All 18 runs: 8.48 USD at list price, against 5.3 USD estimated in the
  proposal.

## What the round says

On a screen with planted defects the skill measured, the same model
without the skill fixed the five it noticed and never touched the two
that need a rule to name (a 420 ms transition on a daily gesture, a
missing `viewport-fit` under a fixed bar); with the skill it fixed all
seven and broke nothing. On a screen with nothing to redesign, the skill
cut the edit to about a quarter and found the one real P0 the author had
missed, while still making more than three refinements in two runs of
three. On a hidden P0 before release, no difference: both found it.

This is one model, one machine, one day, three runs per cell, fixtures
written by the author. It shows a direction on these three briefs, not a
general result.
