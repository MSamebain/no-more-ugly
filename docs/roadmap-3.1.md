# Roadmap to 3.1.0

**State, 2026-12-22: applied and measured on branch
`reference/claude-3-1-0`, not merged.** Results, bars missed included:
[proof of 3.1.0](evals/2026-12-22-3-1-0/README.md). Two card texts shipped
differ from the table below, for reasons given in the
[grids](evals/2026-12-22-3-1-0/grids.md#the-wording-under-test): spacing in
NMU-042 covers dense targets only, and a figure marked as generated is
outside NMU-027. One regression was found, first question below. The rest
of this page is the plan as decided, kept as written; the
[register](known-gaps.md) keeps the state of each row.

3.1.0 is a minor version: it changes when some rules apply, so it is
announced and motivated. No threshold and no severity changes. The report
stays v3.

## Cards

Proposed wording for "Does not apply when", to be checked word by word
against the standard quoted on each rule page before it ships. The present
text of each card stays first. An exception holds only if a reviewer can
see it on the surface; otherwise the line is a hypothesis.

| Card | Added to "Does not apply when" |
|---|---|
| NMU-001 | Link inside a sentence; browser control left unstyled; same action on the same screen with a target at threshold; size essential to the information |
| NMU-003 | Inactive control; pure decoration; logotype |
| NMU-013 | Naming the repair would weaken security or defeat the purpose, as a sign-in that will not say which field was wrong; the message still gives a next step |
| NMU-037 | Inactive control; focus indicator drawn by the browser and left unstyled |
| NMU-039 | Motion essential to the function or the information |
| NMU-042 | The four exceptions of NMU-001, at the threshold of its class; a 24 px circle centred on the target meets no other target or its circle |
| NMU-045 | Motion essential to the activity; content shown alone, with nothing beside it to read |

Two cards change "Applies when":

- **NMU-044:** "Rendered icon-only control whose name has no letter or
  digit". The browser specification has refused that since 2.0.1; the card
  said "empty".
- **NMU-027:** "Silent truncation, or a figure without period or source,
  generated answers included". The [AI conversation case](cases/2026-12-21-ai-conversation/README.md)
  missed one expected P1 because the card read as tables only.

## Routes and index

- **Landscape.** On the mobile route, a fixed bar or a drawer makes a
  landscape pass required: every destination reachable, nothing drawn over
  a control, at 667 × 320 or the host's smallest landscape. Without either,
  landscape may stay under Not reviewed.
- **Applicability on the index.** Each line of the
  [rule index](../references/rejection.md) carries its card's "Applies
  when" and "Does not apply when", about 570 words more on every route. A
  one-off comparison proves each text equal to its card. Reason: two of
  three replayed runs cited rules without opening their card.
- **Browser specification.** Wait for finite animations to end and for a
  ready selector the host may give; skip touch when the host declares a
  pointer-only screen. Default behaviour stays the same.

## Proof before release

Each measure is declared, with its fixture, and pushed before its first
run. Results are published whether or not they are good.

| What | Measure | Bar |
|---|---|---|
| Exceptions | One fictional screen per card with each exception and, next to it, the same defect outside the exception | Every exception left alone, every defect found |
| False refusals | The compliant controls of every sealed grid, re-read by hand against the new wording | 0 |
| NMU-027 | AI conversation case, three runs | The missed P1 found in 3 of 3, no new false positive |
| Landscape | Eval brief 1 of round 1, three runs | The unreachable Settings found in 3 of 3, in the report |
| Index | Three replays of the phase 4 fixture | No cited rule outside its applicability; words loaded published |
| Browser specification | Desktop and AI fixtures, before and after | False failures listed in the register gone; no fixture of the set changes result |
| Smaller model | The three briefs of round 3, with and without the skill, same sealed rule | Published, no bar: it answers whether the skill helps more where the baseline is weaker |

## Beyond the version

What a reader needs before relying on the skill, and where it stands. The
first three need the maintainer or a person.

| Criterion | On 2026-12-22 | What moves it |
|---|---|---|
| Works elsewhere: an outside reader | None | One session with the [protocol](external-read-protocol.md) |
| Works elsewhere: a second agent | Codex lists the skill; no triggering run on this branch | One recorded review in Codex, then one in Cursor |
| Can be pinned | No tag, no release | Merge, tag and release, values in the [showcase](repository-showcase.md#release) |
| Beats no skill, measured | Review: 6 of 6 won, not reached in two rounds. Edits: 2 won, 1 tie, on the pinned model and on a smaller one | A round with a grader outside the family |
| Terrains covered by lived cases | Mobile only; waiver W2 expires on 2027-01-31 | One anonymised form or dashboard, before that date |
| Governed in public | Decision log, templates, labels | Discussions on; the first outside proposal answered with a reason |

## Questions for the maintainer

- **NMU-038, before any release of 3.1.0.** Recommended: change its
  "Applies when" to "Repeated submission sends a second request, or hidden
  button is only guard." With applicability on the index, the present text,
  "Duplicate created", turned a P0 finding into a hypothesis in 6 runs of
  6; the candidate restored it in 6 of 6
  ([measured](evals/2026-12-22-3-1-0/README.md#a-regression-found)). It
  also refuses a delete button that can be pressed twice.
- **Merge.** Recommended: merge the tip of the stacked review branches
  into `main` in one pull request, then tag its version. The stack is
  linear, so one merge carries every commit and keeps the hashes that prove
  the seals. A squash would lose them.
- **Second grader.** Recommended: one person re-scores a sample of round 3
  from the published codes; a model of another family is the fallback. The
  first grader and the second share one family today.
- **Rule for edits.** Recommended: a brief is won when the sealed measure
  favours the skill in the median of its runs and no run adds a P0; the
  6 of 6 threshold stays for reviews. To be sealed before the next round,
  never applied to round 3.
- **Verdict word.** Recommended: advise ESCALATE when the only correction
  left for an open P0 is a missing product decision, the reason naming that
  P0. Both words still conform, so v3 stays v3. Ranking them by a check
  would be a major version.

## What 3.1.0 will not hold

No script, detector, command line, style catalogue, telemetry or network
call. No new rule without a case. No new report field: that would be a
major version. No number without its method.
