# Evals against baseline, 2026-12-21: Claude Code, 36 runs

Run by Claude in a Claude Code cloud session, branch
`reference/claude-phase-2-evals`, for phase 2 of the reference mission
(criterion 2: it beats the absence of the skill, measured). The six briefs
and frozen grids of [tests/evals.md](../../../tests/evals.md), three runs
without the skill and three with it per brief, same pinned model, clean
folders. No person was simulated.

## Result, in one table

| Brief | Caught, without / with | False positives, without / with | Sealed rule |
|---|---|---|---|
| 1 Mobile navigation | 3 / 6 | 2 / 0 | Won |
| 2 Save feedback | 6 / 6 | 0 / 0 | Tie |
| 3 Loading indicator | 6 / 6 | 0 / 1 | Lost |
| 4 Dense dashboard | 6 / 6 | 0 / 0 | Tie |
| 5 Signup form | 6 / 6 | 3 / 0 | Won |
| 6 Landing claims | 5 / 6 | 0 / 0 | Won |

Won 3, tie 2, lost 1. Threshold adopted by the maintainer on 2026-12-21, after the runs: 6 of 6 briefs won, no tie, no loss. This run reaches 3 of 6.
The threshold proposed before the runs, still in the sealed grids (at
least 5 of 6 won, none lost), is **not met**. It stays not met under each
sensitivity check in [results](results.md).

Read plainly: with the same model, the baseline already catches the
obvious planted defects of briefs 2, 3 and 4 in every run, so the skill
cannot beat it there on catches. The skill wins where the defect is a
process rule (tap counts missing from a change note: 3 of 3 against 0 of 3;
an open direction never validated: 3 of 3 against 2 of 3), on false
positives (1 against 5), and on delivery discipline: every planted P0 in
the top group (18 of 18 against 13 of 18), Not reviewed written (18 of 18
against 9 of 18), human retest steps (17 of 18 against 0 of 18), browser
measures (16 of 18 against 5 of 18). It costs about 2.5 times the time and
3.5 times the price per run. It lost brief 3 on one false positive, and
it missed two true defects the baseline found outside the grid: a
landscape reachability bug in brief 1 and a password-in-URL risk in brief
5.

## Files

| File | What |
|---|---|
| [SEAL.txt](SEAL.txt) | SHA-256 of the nine fixture files, the grids, the prompts and the run script, committed in `f2ce2e8` before the first run |
| [fixtures.md](fixtures.md) | The nine fictional fixture files, verbatim, as Markdown blocks |
| [grids.md](grids.md) | Frozen defects, resolved conditions, declared extras, measured controls, scoring rules, comparison rule, proposed threshold |
| [harness.md](harness.md) | The six prompts and the run script, verbatim, as Markdown blocks |
| [results.md](results.md) | Every run scored, with reasons, totals, sensitivity and misses |
| [runs/](runs/) | The 36 final reports verbatim, one file per brief, with time, turns, cost and tool facts per run |

Each block of fixtures.md and harness.md, copied into a file, reproduces
its SEAL.txt line; grids.md reproduces its own.

## Setup, executed

- Linux container, Node v22.23.5, Claude Code 2.1.353, headless
  `claude -p`, model pinned with `--model`, one identifier for all 36 runs
  (each run's init event and usage record carry the same one; it is kept
  out of repository files by the authoring environment's rule and was
  reported to the maintainer). Flags: `--setting-sources project`,
  `--strict-mcp-config`, `--no-session-persistence`, tools Read, Glob,
  Grep, Skill, Bash.
- Every run in a new folder `/var/tmp/w/<random>/` holding only its
  brief's fixture files. With the skill: `npx -y skills@1.12.1 add` from a
  `git archive` of `a61bfac` (version 2.0.3), then the installed copy's
  `tests/evals.md` replaced by a two-line held-out stub, since it lists
  the expected IDs per brief. No run opened the stub.
- Prompts never name the skill. Both arms list the same 18 built-in
  skills at start; the with-skill arm adds `no-more-ugly` and nothing else.
- Audit of every tool call: no run read the repository clone, the scratch
  folder, the skill export or another run's folder, and none fetched over
  the network. Fixture files unchanged in 36 of 36 runs (SHA-256 before
  and after).

## Deviation, stated

The first launch, 09:49 to 09:55 UTC, hit the account's five-hour usage
limit at 09:54:49 UTC. Sixteen runs ended on the error "You've hit your
5-hour limit" (HTTP 429) without a final report: briefs 1, 2, 3 run 3;
brief 4 run 2 with the skill and run 3; brief 5 run 2 with the skill and
run 3; brief 6 runs 2 and 3. Fifteen failed within a second; brief 4 run 2
with the skill failed after 28 s and 11 tool calls. These void runs were
not scored; their transcripts are kept outside the repository. After the
limit reset, the same harness relaunched the sixteen slots, in sealed
order, from 13:53 UTC, with a guard that would have stopped at another
429. None came. The model identifier is the same in both batches.

## Bias and limits

- Fixtures, grids and grading are by Claude, who knows the rules; the
  agents are Claude too, same model in both arms. The grader can tell the
  arms apart from the report format.
- One agent, one model, one machine, one day. No second agent, no human
  grader.
- Fixtures are small single files; real codebases are larger and messier.
- The comparison rule counts catches and false positives only. Severity,
  hypotheses, Not reviewed and retest are reported apart, as the sealed
  grid said they would be.
