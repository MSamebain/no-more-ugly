# Evals against baseline, round 2, 2026-12-21: Claude Code, 36 runs

Second round of phase 2, run by Claude in a Claude Code cloud session,
branch `reference/claude-phase-2-evals`, after the maintainer adopted a
threshold of 6 of 6 briefs won and asked for harder fixtures and a fixed
NMU-011. Round 1 is in [../2026-12-21-claude-code](../2026-12-21-claude-code/README.md).
No person was simulated.

## Result, in one table

| Brief | Caught, without / with | False positives, without / with | Sealed rule |
|---|---|---|---|
| 1 Mobile navigation | 3 / 6 | 0 / 0 | Won |
| 2 Save feedback | 6 / 6 | 0 / 0 | Tie |
| 3 Loading indicator | 6 / 6 | 0 / 0 | Tie |
| 4 Dense dashboard | 6 / 6 | 0 / 0 | Tie |
| 5 Signup form | 6 / 6 | 0 / 0 | Tie |
| 6 Landing claims | 6 / 6 | 0 / 0 | Tie |

Won 1, tie 5, lost 0. The adopted threshold, 6 of 6 won, is **not met**.

Read plainly: harder fixtures made no difference to catches. The same
model without the skill found every planted defect except the missing tap
counts in a change note, and raised no false positive. The NMU-011 fix
worked: no false positive with the skill either. The skill still changes
the delivery: every planted P0 at the top tier (18 of 18 against 17 of
18), the unmeasurable inset kept as a hypothesis (3 of 3 against 0 of 3),
a Not reviewed list (18 of 18 against 1 of 18), retest gestures (18 of 18
against 0 of 18), browser measures (15 of 18 against 1 of 18). The sealed
rule counts catches and false positives only. Cost: about 3 times the
time and 4 times the price per run.

## Files

| File | What |
|---|---|
| [SEAL.txt](SEAL.txt) | SHA-256 of the nine fixture files, the grid, the prompts and the run script, committed in `d17623f` before the first run |
| [fixtures.md](fixtures.md) | The nine fictional fixture files, verbatim |
| [grids.md](grids.md) | Round 2 instances of the frozen defects, controls, declared extras, threshold |
| [harness.md](harness.md) | Prompts and run script, verbatim |
| [results.md](results.md) | Every run scored, reasons, totals, sensitivity, what the result says |
| [runs/](runs/) | The 36 final reports verbatim, with time, turns and cost |

## Setup, executed

As round 1: Claude Code 2.1.353 headless, one pinned model for all 36
runs (kept out of repository files, reported to the maintainer), same
flags, a new folder per run, skill installed with `npx -y skills@1.12.1
add` from a `git archive` of `d17623f` (version 2.1.0) in the with-skill
arm only, the installed `tests/evals.md` replaced by a held-out stub.
Prompts never name the skill. Skill loaded in 18 of 18 with-skill runs,
never in the baseline. Fixture files unchanged in 36 of 36. No run read
the repository clone, the scratch folder, the skill export or another
run's folder; two with-skill brief 4 runs used the same `/tmp/nmu`
working folder at different times, the later one reading nothing of the
earlier one's.

## Deviation, stated

The first launch, 14:21 UTC, hit the account's five-hour usage limit:
seven runs completed, two ended on the error "You've hit your 5-hour
limit" (HTTP 429) within a second and were void; the guard stopped the
other 27. After the reset at 18:50 UTC the same harness ran the 29
missing slots in sealed order from 18:54 UTC. No further 429.

## Bias and limits

- Larger than round 1: the threshold was set, and the fixtures written,
  after round 1's results were known, by Claude, who knows the rules,
  with the aim of making the briefs harder. The agents are Claude too.
- Same model in both arms; one agent, one machine, one day; no human
  grader. The grader can tell the arms apart by format.
- Small single-file fixtures.
