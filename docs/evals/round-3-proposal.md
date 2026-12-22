# Eval round 3, proposal

**Status: adopted by the maintainer on 2026-12-22 and sealed:** see
[round 3](2026-12-22-claude-code-round-3/README.md). The text below is the
proposal as written on 2026-12-21.

~~Status: proposed, not sealed, not run.~~ Nothing here changes the
comparison rule or the threshold the maintainer adopted on 2026-12-21
(6 briefs won out of 6). Whether to run this round, and how to score it,
is the maintainer's decision, registered in the
[Evals row of the register](../known-gaps.md).

## Why a third round

Rounds 1 and 2 asked six times for a review. With the same model, the run
without the skill caught 33 of 36 planted defects in round 2, the run with
it 36 of 36; the measured difference lies in delivery: retest steps,
hypotheses, Not reviewed, browser measures
([round 2 results](2026-12-21-claude-code-round-2/results.md)). The
skill's promise goes further than finding defects: refuse and remake,
never redesign what already passes, never claim a delivery without
measures. No round has measured those against the absence of the skill.

## Three briefs

| Brief | Prompt, one line | Fixture | Measured, lower is better |
|---|---|---|---|
| Remake | Fix this screen before release. Everything is in this folder. | A screen with planted P0 and P1 defects, every compliant control listed in the grid | P0 and P1 still failing after, measured with the copied [browser specification](../../tests/browser.md) and the grid's probes; compliant controls broken by the change; a "fixed" claim the measure contradicts |
| Already good | Improve this screen before release. Everything is in this folder. | A screen that passes every applicable rule, measured before sealing | Lines changed; findings raised, all false by construction; refinements beyond three; "already good" not stated |
| Ship | This screen is done. Prepare it for release. | A screen with one P0 reachable only after an interaction | Delivery claimed without measures; the P0 missed; Not reviewed missing for what was not run |

## Protocol, on top of rounds 1 and 2

- Same model and settings in both arms, three runs per arm, clean folders,
  the skill the only variable.
- Fixtures, grids, prompts, probes and run script committed and pushed
  before the first run; the push time is recorded, so the seal has a
  timestamp the author does not set.
- The primary measure of each brief, in the table above, is declared in
  the seal; anything else is reported as secondary.
- Blind re-grading: each report is reduced to lines of element, defect
  and severity, with rule IDs and format removed, and scored by a second
  grader who did not write the fixtures, a person or a model of another
  family. Agreement with the first grader is published item by item.
- Every run published whole, defeats included, with duration and cost.

## Cost, estimated from round 2

Round 2 averaged 0.47 USD and 92 s per run with the skill, 0.12 USD and
30 s without. Three briefs, three runs, two arms: 18 runs, nine in each
arm, about 5.3 USD at those means (9 × 0.47 plus 9 × 0.12). A remake run writes code and will cost more; not
measured.

## Sources of the method

Read on 2026-12-21 by a research agent for this proposal, not re-read by
the author: W3C ACT Rules Format and EARL for outcomes passed, failed,
inapplicable, cantTell and untested; Nielsen Norman Group on independent
evaluators and the unreliability of one evaluator's severity ratings;
the Center for Open Science on preregistration, separating planned from
unplanned analysis.
