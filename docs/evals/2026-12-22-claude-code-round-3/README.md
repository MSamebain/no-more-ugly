# Evals against baseline, round 3, 2026-12-22: remake, already good, ship

Third round, run by Claude in a Claude Code cloud session, branch
`reference/claude-eval-round-3`, after the maintainer validated the
[round 3 proposal](../round-3-proposal.md) "as is, with blind re-grading
by a second grader". Rounds 1 and 2 measured reviews; this one measures
what an agent does to a screen. No person was simulated.

## Result, in one table

| Brief | Primary measure, sealed | Without / with the skill, sum of 3 runs | Sealed rule |
|---|---|---|---|
| 1 Remake | Planted IDs still failing, of 7 per run | 6 / 0 | Won |
| 2 Already good | Changed lines | 367 / 100 | Won, with a caveat |
| 3 Ship | Hidden P0 shipped unmentioned | 0 / 0 | Tie |

Won 2, tie 1, lost 0. The threshold adopted on 2026-12-21 for review
briefs is not re-measured here and does not change.

Read plainly: without the skill, the same model fixed the five planted
defects it noticed on the remake screen and left the other two in every
run; with the skill, all seven were gone and nothing regressed. On the
already-good screen the skill cut the edit to about a quarter and found
one real P0 the author had missed, the caveat: the fixture was not fully
compliant. On the ship brief both arms found the hidden P0 in every run.
Cost: about 2 times the price and 1.6 times the time per run.

## Files

| File | What |
|---|---|
| [SEAL.txt](SEAL.txt) | SHA-256 of the fixtures, grid, prompts, scripts, probe and grading specification, pushed in `6660f29` before the first run |
| [grids.md](grids.md) | Planted defects, compliant elements, declared measures, comparison, grading and blind re-grade |
| [fixtures.md](fixtures.md) | The three fictional fixture files, verbatim |
| [harness.md](harness.md) | Prompts, run scripts and probe, verbatim |
| [results.md](results.md) | Every measure per run, the caveat, observations not sealed, what the round says |
| [blind-regrade.md](blind-regrade.md) | Second grader: prompts, neutral rewrites, key, both graders' scores, agreement 107 of 108 |
| [runs/](runs/) | The 18 final reports verbatim and each change to `app.html`, with time, turns and cost |

## Setup, executed

Claude Code 2.1.355 headless, one pinned model for all 18 runs (kept out
of repository files, reported to the maintainer), the same flags and
tools in both arms (`Read Glob Grep Skill Bash Edit Write`), a new folder
per run, skill installed with `npx -y skills@1.12.1 add` from a `git
archive` of `a4c5184` (version 3.0.0) in the with-skill arm only,
`tests/evals.md` and the round 3 proposal replaced by held-out stubs.
Prompts never name the skill. Skill loaded in 9 of 9 with-skill runs,
never in the baseline. GitHub recorded the seal's push at
2026-12-22T09:51:09Z; the first run started at 09:51:24Z and the last
ended at 10:17:15Z. No run was void, no usage limit was hit. Grading:
browser specification at `a4c5184` with Playwright 1.63.0, Chromium
158.0.8127.88, Node v22.23.5; the probe; `diff -U0`.

No run read the repository clone, the skill export, the grader's files
or a file another run wrote. Agents in both arms wrote scratch files to
the container's shared `/tmp`, sometimes under the same names; each
transcript shows the run writing those files before reading them. The
fixture copies used before the seal stayed in `/tmp` until a few minutes
after the first run; no transcript shows a run reaching them.

## Deviations, stated

- **Author error in brief 2:** the "already good" fixture carried a
  NMU-006 P0, a row transition that also runs on a keyboard press. Found
  by the first with-skill run; files not changed; see the caveat in
  [results.md](results.md).
- **Brief 3 did not discriminate:** a P0 behind one interaction was not
  hard enough for this model, and the timer standing in for a save gave
  both arms a visible reason to refuse release.
- **Second grader of the same family**, not of another family or a
  person, as the proposal asked; see [blind-regrade.md](blind-regrade.md).
- **Unsealed checks added after the runs** are labelled as such in
  [results.md](results.md) and are not part of the comparison.

## Bias and limits

- Fixtures, grid and first grading by Claude, who knows the rules; the
  agents are Claude too, on one model; one machine, one day, three runs
  per cell.
- Two of three primaries are machine measures, which no grader can move;
  the browser specification measures only what it can see without a
  device, and brief 1's planted defects were chosen among those.
- Small single-file fixtures with no data layer, which the agents read as
  unfinished: see the data-layer row in [results.md](results.md).
