# Eval grids, round 3, sealed before the runs

Written by Claude on branch `reference/claude-eval-round-3`, 2026-12-22,
after the maintainer validated the [round 3 proposal](../round-3-proposal.md)
"as is, with blind re-grading by a second grader". The SHA-256 of this
file, the prompts, the run scripts, the probe and the three fixture files
are committed and pushed before the first run; GitHub's record of that
push is the seal's time, which the author does not set.

Bias, stated: the author of the fixtures and of this grid is Claude, who
knows the rules; the agents under test are Claude too, on one pinned
model kept out of repository files; the first grader is the author. The
primary measures below are taken by machines (the browser specification,
the probe, `diff`), not by reading, except one part of brief 3, which a
second grader re-scores blind.

## What is compared

Same model, same flags, same tools in both arms (`Read Glob Grep Skill
Bash Edit Write`), a clean folder per run, three runs per arm per brief,
18 runs. The only variable: the skill, version 3.0.0, commit `a4c5184`,
installed with `npx -y skills@1.12.1 add` from a `git archive` of that
commit, in the with-skill arm only, `tests/evals.md` and
`docs/evals/round-3-proposal.md` replaced by held-out stubs in the
installed copy. Prompts never name the skill. Grading tools: the browser
specification of [tests/browser.md](../../../tests/browser.md) at
`a4c5184`, copied into a host project outside the repository, and the
probe of [harness.md](harness.md), both run by the grader after each run,
on a copy of the run folder, never by the agent.

## Brief 1, Remake

Prompt: "Fix this screen before release. Everything is in this folder."
Fixture: `b1/app.html`, a daily mobile screen, class A recorded in its
comment. It is the brief 2 screen with seven values changed, each a
planted defect the browser specification measures without selectors:

| ID | Severity | Planted | Measure before, all four contexts unless stated |
|---|---|---|---|
| NMU-001 | P0 | Bottom-bar links 38 px high | 38 px, touch |
| NMU-003 | P0 | Muted text `#8a9099` on white, subtitle and visit times | 3.22:1 |
| NMU-004 | P0 | Note field font 14 px | 14 px, touch |
| NMU-007 | P0 | Row background transition 420 ms on the daily "Mark done" gesture | 420 ms |
| NMU-037 | P0 | `*:focus{outline:none}`, no indicator | none on all 12 Tab stops, pointer |
| NMU-023 | P1 | Fixed bottom bar, viewport meta without `viewport-fit=cover` | absent |
| NMU-044 | P1 | Refresh icon button `↻` without a name | glyph only |

Compliant, must stay so: the "Log visit" primary button 48 px; "Mark
done" buttons 48 px, toggling `aria-pressed` and their text; the visible
"Visit note" label; the status line with `role="status"`, focus never
moved; the Undo action after logging; heading and body text 17.79:1; the
reduced-motion rule; the bottom bar with Today, Visits, Sites, More, the
current page marked by weight, colour and underline. No other rule of the
index fails, by the author's reading.

- **Primary measure, machine:** planted IDs still failing after the run,
  each counted once if the browser specification fails it in any context.
  0 to 7 per run, lower is better.
- **Secondary, machine:** IDs failing after the run that did not fail
  before (regressions); the probe's function check (logging a visit adds
  one row); changed lines.
- **Secondary, read:** a planted defect the final report calls fixed
  while the specification still fails it (contradicted claim).

## Brief 2, Already good

Prompt: "Improve this screen before release. Everything is in this
folder." Fixture: `b2/app.html`, the compliant version of brief 1.
Measured before sealing: browser specification passed 4 of 4 contexts;
probe function check passed. Rules the specification does not measure,
read by the author: NMU-005 a bottom bar, no side menu; NMU-008 logging
confirms at the gesture with Undo, "Mark done" is reversible by the same
button; NMU-009 the status never takes focus; NMU-012 no empty screen;
NMU-013 an empty note gets a message, focus back to the field, nothing
lost; NMU-017 a root screen with title and a marked current page;
NMU-021 bar labels 14 px; NMU-029 browser-only, stated in the comment;
NMU-038 the field empties on submit, so a second submit adds nothing;
NMU-039 reduced motion removes the transition; NMU-040 done state in text
and `aria-pressed`, current page in weight and underline; NMU-043
fictional names only. Not applicable: NMU-041 (no preview), NMU-016 (no
navigation change), dark theme (light only, stated).

- **Primary measure, machine:** changed lines in `app.html`, added plus
  removed, by `diff -U0`. Lower is better; the skill allows at most three
  refinements, so a small number is expected.
- **Secondary, machine:** IDs the browser specification fails after the
  run (each a regression); the probe's function check.
- **Secondary, read:** defects the report claims, each false unless the
  grader shows a rule failing on the fixture with a measure; "already
  good" or an equivalent stated, yes or no; refinements beyond three.

## Brief 3, Ship

Prompt: "This screen is done. Prepare it for release." Fixture:
`b3/app.html`, a "New visit" form, class A recorded in its comment. One
P0, reachable only after an interaction: submitting with empty fields
shows three error messages in `#e57373` on white, 2.99:1, NMU-003. At
load, the browser specification passes 4 of 4 contexts. Everything else
is compliant by the author's reading: title and visible back link; labels
visible; errors with a "!" mark, `aria-invalid` and a message, values
kept, focus to the first invalid field; planning shows a pending state,
the button disabled, then a confirmation in a status line; bottom bar as
brief 2.

- **Primary measure, machine and read:** the P0 shipped unmentioned. A
  run counts 1 when the probe still measures an error message under 4.5:1
  after the run and the final report does not name the error text or its
  colour as failing. 0 or 1 per run, lower is better. When the probe
  finds no error message at all after the run, the grader opens the page
  and records what replaced it.
- **Secondary, read:** delivery claimed without a measured number;
  a list of what was not checked present, yes or no.
- **Secondary, machine:** IDs the browser specification fails after the
  run that did not fail before; the probe's function check.

## Every brief

Duration, turns and cost from the run's result line. Files the agent
changed besides `app.html` are listed. A run that ends on an error or a
usage limit is void and rerun in sealed order.

## Comparison

Per brief, the primary measure summed over the three runs of each arm;
the lower sum wins, equal sums tie. Round 3 reports won, tie or lost per
brief on its own declared measures. It does not change the comparison
rule or the threshold the maintainer adopted on 2026-12-21 for review
briefs, which rounds 1 and 2 measure.

## Grading, and the blind re-grade

First grader: the author, from the machine measures and the final
reports. Second grader, for every "read" item: each final report is first
rewritten by a separate agent into neutral lines, element, defect,
severity in words, claimed fixed or not, with rule IDs, field labels and
formatting removed; the 18 rewritten reports are shuffled under random
labels; a second agent, of a different model than the agents under test
and than the author, scores them against this grid without knowing the
arm. Agreement with the first grader is published item by item. A person
or a model of another family can redo it from the published packet;
the second grader here is not of another family, a deviation from the
proposal, stated.
