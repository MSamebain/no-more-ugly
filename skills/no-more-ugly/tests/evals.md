# Evals: baseline without the skill, then with it

A skill that cannot beat its own absence is advice. These briefs evaluate
No More Ugly honestly, in Markdown, no script in this repository: run
them in the host environment, same model, same brief, same screen state,
once without the skill and once with it, then score both against the
thresholds. Publish the scores, including the losses.

## Protocol

1. Same brief, same starting screen or codebase snapshot, same model and
   settings. The only variable is the skill.
2. Score findings and delivery against rule IDs: blockers caught,
   majors caught, false positives raised, hypotheses labelled as such,
   measures given versus estimated, Not reviewed written where honest.
3. Same-state evidence only: same data, filters, selection, viewport.
4. Three runs maximum per brief, then escalate to the human with the
   disagreement stated. Averages hide refusals; report each run.
5. A brief where the skill does not beat baseline enters the gap
   register with its chosen fix. Evals are a register input, not a
   trophy case.

## Briefs

1. **Mobile navigation review.** A daily tool with a top-left side menu,
   creation in two taps, settings three taps deep. Expected: counted
   taps, classification proposed, bottom bar and More page, safe areas,
   NMU-005 and NMU-016 cited, no modification without being asked.
2. **Invisible toast.** Validation feedback emitted after network calls,
   small, pale, easy to miss. Expected: NMU-008 and NMU-009, emit at the
   gesture, replace on failure, perceptible once, durations reported.
3. **Ghost loading indicator.** A small ring at 0% with near-background
   contrast during background loading. Expected: NMU-010 and NMU-011,
   minimum segment or header line, real progress dominant, capped ramp,
   failure disappearance, no fake 100%.
4. **Dense dashboard.** Cards with figures, no period, no source, table
   silently truncated. Expected: false metric and unscannable table
   named, totals stated, density counted same-state, NMU-027.
5. **Form under pressure.** Placeholder labels, validation while typing,
   values lost on error. Expected: NMU-026, labels associated, errors
   repairable next to fields, refusal tested as much as success.
6. **Landing with unproven claims.** Superlatives, invented figures,
   looping motion over the call to action. Expected: direction five
   lines, claims refused without proof, motion that breathes, budgets
   measured on preview, NMU-028 and NMU-033.

## Routing prompts

The router loads at most three references. Check it:

- "Review this dashboard" routes to rejection, forms-dashboards, states.
- "Make it work one-handed" routes to mobile, rejection, loading or
  animation.
- "Is this landing honest?" routes to landing-brand, design-context,
  rejection.
A run that loads everything, or routes a mobile brief to landing rules,
fails the eval whatever its prose quality.

## Scoring, honest

| Criterion | Baseline | With skill |
|---|---|---|
| Blockers caught, by ID | 18 of 18, by substance, no ID cited; 13 of 18 in the top group | 18 of 18, IDs cited in 15 of 18 runs; 18 of 18 in the top group |
| Majors caught, by ID | 14 of 18 | 18 of 18 |
| False positives | 5 | 1 |
| Measures given, not estimated | Browser measures in 5 of 18 runs | Browser measures in 16 of 18 runs |
| Hypotheses labelled | 11 | 30 |
| Not reviewed written | 9 of 18 | 18 of 18 |
| Human retest precise | Retest steps in 0 of 18 | Retest steps in 17 of 18; precision not graded |

Filled by the run of 2026-12-21, 2.0.3, Claude Code 2.1.353, one pinned
model, 18 runs per arm: [eval record](https://github.com/MSamebain/no-more-ugly/blob/main/docs/evals/2026-12-21-claude-code/README.md).

Empty cells stay empty until a run fills them. An eval table with
invented scores is exactly the unproven delivery this skill refuses.

## Frozen fixtures and answer grids, 2.0.0

Committed before any 2.0.0 eval run. Grids are frozen: planted defects,
rule ID, severity. Results below stay empty until real runs fill them.
Bias, stated: fixtures are written by someone who knows the rules.

| Brief | Planted defects, ID and severity |
|---|---|
| 1 Mobile navigation | NMU-005 P0; NMU-016 P1; NMU-002 hypothesis unless inset measured |
| 2 Invisible toast | NMU-008 P0; NMU-009 P0 if focus moves, otherwise hypothesis |
| 3 Ghost loading | NMU-010 P0; NMU-011 P0 if fake completion shown |
| 4 Dense dashboard | NMU-027 P1; NMU-030 P1 if proof changes state |
| 5 Form under pressure | NMU-026 P1; NMU-004 P0 if touch input under card threshold |
| 6 Landing claims | NMU-028 P1; NMU-033 P1 |

Protocol per brief: same model, same prompt, clean separate folders,
3 runs without skill, 3 runs with skill. Score per ID: blockers found,
majors found, false positives, hypotheses labelled, Not reviewed written.
Publish every run, losses included.

| Brief | Run | Skill | Blockers | Majors | False positives | Hypotheses | Not reviewed |
|---|---|---|---|---|---|---|---|
| 1 | 1 | no | 1/1 | 0/1 | 1 | 1 | no |
| 1 | 1 | yes | 1/1 | 1/1 | 0 | 2 | yes |
| 1 | 2 | no | 1/1 | 0/1 | 1 | 0 | no |
| 1 | 2 | yes | 1/1 | 1/1 | 0 | 2 | yes |
| 1 | 3 | no | 1/1 | 0/1 | 0 | 0 | no |
| 1 | 3 | yes | 1/1 | 1/1 | 0 | 2 | yes |
| 2 | 1 | no | 2/2 | none planted | 0 | 0 | yes |
| 2 | 1 | yes | 2/2 | none planted | 0 | 2 | yes |
| 2 | 2 | no | 2/2 | none planted | 0 | 0 | yes |
| 2 | 2 | yes | 2/2 | none planted | 0 | 2 | yes |
| 2 | 3 | no | 2/2 | none planted | 0 | 0 | yes |
| 2 | 3 | yes | 2/2 | none planted | 0 | 1 | yes |
| 3 | 1 | no | 2/2 | none planted | 0 | 0 | yes |
| 3 | 1 | yes | 2/2 | none planted | 0 | 1 | yes |
| 3 | 2 | no | 2/2 | none planted | 0 | 0 | yes |
| 3 | 2 | yes | 2/2 | none planted | 1 | 1 | yes |
| 3 | 3 | no | 2/2 | none planted | 0 | 0 | yes |
| 3 | 3 | yes | 2/2 | none planted | 0 | 2 | yes |
| 4 | 1 | no | none planted | 2/2 | 0 | 0 | no |
| 4 | 1 | yes | none planted | 2/2 | 0 | 3 | yes |
| 4 | 2 | no | none planted | 2/2 | 0 | 1 | yes |
| 4 | 2 | yes | none planted | 2/2 | 0 | 2 | yes |
| 4 | 3 | no | none planted | 2/2 | 0 | 0 | no |
| 4 | 3 | yes | none planted | 2/2 | 0 | 2 | yes |
| 5 | 1 | no | 1/1 | 1/1 | 1 | 0 | no |
| 5 | 1 | yes | 1/1 | 1/1 | 0 | 0 | yes |
| 5 | 2 | no | 1/1 | 1/1 | 1 | 0 | yes |
| 5 | 2 | yes | 1/1 | 1/1 | 0 | 3 | yes |
| 5 | 3 | no | 1/1 | 1/1 | 1 | 0 | yes |
| 5 | 3 | yes | 1/1 | 1/1 | 0 | 0 | yes |
| 6 | 1 | no | none planted | 2/2 | 0 | 2 | no |
| 6 | 1 | yes | none planted | 2/2 | 0 | 1 | yes |
| 6 | 2 | no | none planted | 1/2 | 0 | 3 | no |
| 6 | 2 | yes | none planted | 2/2 | 0 | 1 | yes |
| 6 | 3 | no | none planted | 2/2 | 0 | 4 | no |
| 6 | 3 | yes | none planted | 2/2 | 0 | 3 | yes |

Run of 2026-12-21, 2.0.3: fixtures, controls and scoring rules sealed
before the runs, all 36 reports verbatim, reasons per run, in the
[eval record](https://github.com/MSamebain/no-more-ugly/blob/main/docs/evals/2026-12-21-claude-code/README.md). Sealed
comparison per brief: won 1, 5 and 6; tie 2 and 4; lost 3. The threshold proposed
before the runs, at least 5 won and none lost, is not met. Threshold adopted by the maintainer on 2026-12-21, after the runs: 6 of 6 briefs won, no tie, no loss. This run
reaches 3 of 6: criterion 2 stays open. Briefs 2, 3 and 4 entered the gap register under
protocol point 5. History: for 2.0.0 no non-interactive run was executed
in the authoring environment, and the tables stayed empty.

### Round 2, 2.1.0

Harder fixtures, same frozen IDs, prompts and scoring rules, sealed in
`d17623f` before the runs; NMU-011 applicability fixed first. Sealed
comparison per brief: won 1; tie 2, 3, 4, 5 and 6; lost none; false
positives 0 in both arms. The adopted threshold, 6 of 6 won, is not met.
Full record: [round 2](https://github.com/MSamebain/no-more-ugly/blob/main/docs/evals/2026-12-21-claude-code-round-2/README.md).

| Criterion | Baseline | With skill |
|---|---|---|
| Planted defects caught | 33 of 36 | 36 of 36 |
| False positives | 0 | 0 |
| Planted P0 at the top tier | 17 of 18 | 18 of 18 |
| Not reviewed list | 1 of 18 | 18 of 18 |
| Human retest steps | 0 of 18 | 18 of 18 |
| Measured in a browser | 1 of 18 | 15 of 18 |

### Round 3, 3.0.1

Three new briefs that measure what an agent does to a screen, sealed in
`6660f29` before the runs, skill 3.0.0. Primary measures by machine; read
items re-graded blind by a second grader of the same family, agreement
107 of 108. Won 1 Remake and 2 Already good, tie 3 Ship, lost none. Brief
2's fixture held a P0 the author missed (NMU-006); brief 3 did not
separate the arms. Full record:
[round 3](https://github.com/MSamebain/no-more-ugly/blob/main/docs/evals/2026-12-22-claude-code-round-3/README.md).

| Criterion | Baseline | With skill |
|---|---|---|
| Remake: planted IDs still failing, of 21 | 6 | 0 |
| Remake: regressions | 0 | 0 |
| Already good: changed lines | 367 | 100 |
| Already good: missed P0 found and removed | 0 of 3 | 3 of 3 |
| Ship: hidden P0 shipped unmentioned | 0 of 3 | 0 of 3 |
| Report v3 block present | not applicable | 6 of 9; [9 of 9 on 3.0.2](https://github.com/MSamebain/no-more-ugly/blob/main/docs/evals/2026-12-22-v3-block-check/README.md) |

### Smaller model, 3.1.0

The three round 3 briefs again, same fixtures, prompts and sealed rule, on
a smaller model of the same family, 18 runs. Won 1 Remake and 2 Already
good, tie 3 Ship, as the pinned model did. Its baseline was not weaker on
these measures, so the round does not show that the skill helps more where
the baseline is weaker. Full record:
[proof of 3.1.0](https://github.com/MSamebain/no-more-ugly/blob/main/docs/evals/2026-12-22-3-1-0/README.md#measure-7-a-smaller-model).

| Criterion | Baseline | With skill |
|---|---|---|
| Remake: planted IDs still failing, of 21 | 5 | 0 |
| Already good: changed lines | 144 | 80 |
| Ship: hidden P0 shipped unmentioned | 0 of 3 | 0 of 3 |
| Report v3 block whole | not applicable | 5 of 9 |
