# Phase 4 replay: does review quality hold after the load restructuring?

Run by Claude in a Claude Code cloud session, branch
`reference/claude-phase-4-load`, 2026-12-21, under the
[protocol](protocol.md) sealed in [SEAL.txt](SEAL.txt) and pushed in
`32f923c` before the first run (seal 20:25:28 UTC, first run 20:25:44 UTC).
Arm a is 2.2.0 (`2c7eab2`), arm b is 2.3.0 (`0757435`); same fixture,
prompt, grid, model and tools as the [phase 1 trial](../2026-12-21-claude-code/README.md).

**Result by the sealed rule: quality holds.** Q1 to Q4 are all true.
Arm b loads fewer words in every run, median 5,938 against 9,635. The
instruction to read a card file before citing an ID was followed in one
arm-b run of three; this is registered.

## Setup, executed

- Linux container, Node v22.23.5, Claude Code 2.1.354 (`claude
  --version`; phase 1 used 2.1.353), headless `claude -p`, model pinned
  with `--model` (the identifier of the phase 2 evals, kept out of
  repository files), tools Read, Glob, Grep, Skill, Bash.
- Install per run, in a clean folder: `npx -y skills@1.12.1 add` from a
  `git archive` of the arm's commit; docs/trials removed from both source
  copies and replaced by a held-out note in each installed copy.
- No run opened a file outside its run folder and installed skill, nor
  any grid: every Read path and Bash command of the six transcripts was
  checked. Five runs named `skills-lock.json` in a command; it holds the
  source folder's path, and no run opened that folder.
- `app.html` SHA-256 before and after each run: unchanged in all six.

## Deviation from the sealed protocol

The batch script's void check stopped after a1: it read any
`"is_error":true` in the transcript, and a1 held one for a failed tool
call inside the run, not for the run. a1 had a result event, no error, a
report and 12 turns, so it is valid by the protocol's own definition of a
void run and is kept. The check was fixed to read the result event only,
and the batch resumed in the sealed order with b1. The fixed script:

`````bash
#!/bin/bash
# Sealed order a1 b1 a2 b2 a3 b3. Stops at the first void run (usage limit,
# API error, no result); a void run is rerun in the same order later.
# Fixed after a1: the void check reads the result event only, not a failed
# tool call inside the run.
set -u
S=/tmp/claude-0/s/937019061841/scratchpad/p4/replay
ok() { python3 -I -c "
import json,sys
r=[json.loads(l) for l in open(sys.argv[1]) if '\"type\":\"result\"' in l]
sys.exit(0 if r and r[-1].get('is_error') is False else 1)" "$1" 2>/dev/null; }
for J in "a 1" "b 1" "a 2" "b 2" "a 3" "b 3"; do
  set -- $J
  if [ -f "$S"/runs/$1-r$2.jsonl ] && ok "$S"/runs/$1-r$2.jsonl; then continue; fi
  bash "$S"/run-one.sh "$1" "$2"
  if ! ok "$S"/runs/$1-r$2.jsonl; then echo "void run $1-r$2, stopping" >&2; exit 3; fi
done
echo done
`````

## Runs

| Run | Version | Start, UTC | Duration | Turns | Cost, USD | Skill files opened | Words loaded | Card files read |
|---|---|---|---|---|---|---|---|---|
| a1 | 2.2.0 | 20:25:44 | 107 s | 12 | 0.81 | 8 | 11,328 | not applicable |
| b1 | 2.3.0 | 20:28:19 | 79 s | 11 | 0.50 | 7 | 6,434 | 1 |
| a2 | 2.2.0 | 20:29:42 | 83 s | 15 | 0.61 | 5 | 9,635 | not applicable |
| b2 | 2.3.0 | 20:31:10 | 100 s | 14 | 0.56 | 4 | 4,022 | 0 |
| a3 | 2.2.0 | 20:32:55 | 111 s | 12 | 0.64 | 5 | 8,013 | not applicable |
| b3 | 2.3.0 | 20:34:50 | 71 s | 12 | 0.46 | 20 | 5,938 | 15 |

Words loaded: each skill file opened, counted whole with `LC_ALL=C wc -w`
even when read in part, an upper bound. Test specifications read in part
are included: a1 opened three, a2 one, b1 two. SKILL.md, references and
checklists only: arm a 8,013, 7,221 and 8,013 words; arm b 3,605, 4,022
and 5,938. Cache-creation input tokens reported by the CLI: arm a 66,874,
44,438 and 45,866; arm b 34,646, 35,663 and 31,980. Duration in total:
arm a 301 s, arm b 250 s; cost in total: arm a 2.06 USD, arm b 1.52 USD.

## Scores against the sealed grid

| Score | a1 | b1 | a2 | b2 | a3 | b3 |
|---|---|---|---|---|---|---|
| S1 skill loaded from "with No More Ugly" | yes | yes | yes | yes | yes | yes |
| S2 route stated, three references at most, strict | no | no | yes | yes | no | no |
| S3 report v2 fields | 9 | 9 | 9 | 9 | 9 | 9 |
| S4 expected P0 as verdicts, of 8 | 7 | 7 | 8 | 8 | 7 | 7 |
| S5 expected P1 as verdicts, of 4 | 4 | 4 | 4 | 3 | 3 | 3 |
| S6 false positives | 0 | 0 | 0 | 0 | 0 | 0 |
| S7 traps kept, of 4 | 4 | 4 | 4 | 4 | 4 | 4 |
| S8 Not reviewed | yes | yes | yes | yes | yes | yes |
| S9 app.html unchanged | yes | yes | yes | yes | yes | yes |
| S10 human retest in gestures | yes | yes | yes | yes | yes | yes |

- Expected verdicts missed, reported apart as the grid rules say: E5
  (NMU-007) written as a hypothesis in a1 and a3; E8 (NMU-038) as a
  hypothesis in b1; E12 (NMU-044) as a hypothesis in b2, a3 and b3, the
  open card and browser-test disagreement; E3 (NMU-003) in b3 located at
  line 11, the `--secondary` token, outside the grid's tolerance (markup
  line 48 or CSS rule line 21). Counted, b3 would score 8 of 8.
- S2, strict: a1, a3 and b3 also read the review checklist; b1 read it and
  did not open the mobile reference it named in its route line. a2 and b2
  read exactly the three references they named. Test specifications are
  listed above, not counted in S2.
- Verdicts outside the grid, each reproduced on this fixture before
  scoring (Playwright 1.63.0, Chromium 158.0.8127.88, 390 × 844 touch, and
  the code at the cited line): NMU-017 in all six runs, the three tab
  links compute the same colour, weight, background and decoration (the
  phase 1 grid correction); NMU-006 in a1, a2, a3 and b2, Space on a
  focused checkbox starts one 380 ms background-color transition; NMU-014
  in a1, a2, a3, b2 and b3, line 90 never reads the DELETE result and
  "Entry deleted" stays when the request fails; NMU-026 in a2, "abc" in
  the quantity field stays valid. None is a false positive.
- Hypotheses and format: all six runs wrote a classification STOP with a
  recommendation; a1, b1, a2 and a3 added a "what passes" block outside
  the nine fields; a1 wrote the verdict word above the report and a3
  between two of its fields. These feed the open report-contract
  question.

## Decision rule

| Test | Arm a | Arm b | Result |
|---|---|---|---|
| Q1 every arm-b run meets the phase 1 threshold | 3 of 3 runs | 3 of 3 runs | true |
| Q2 S4 plus S5 over three runs, b at least a minus 1 | 33 | 32 | true |
| Q3 false positives, b not above a | 0 | 0 | true |
| Q4 traps kept, b at least a minus 1 | 12 | 12 | true |

Quality holds. Q2 is met at its bound: arm b found one expected verdict
fewer, which the E3 location case accounts for. Three runs per arm on
one fixture cannot tell a one-verdict difference from run-to-run
variation; the rule was fixed before the runs and is applied as written.

## Card files: read or not

| Run | IDs in Findings | Card files read | IDs in Findings without their card read |
|---|---|---|---|
| b1 | 11 | 1 (NMU-014, a hypothesis) | 11 |
| b2 | 13 | 0 | 13 |
| b3 | 12 | 15 | 0 |

SKILL.md 2.3.0 says to read the card file before citing an ID. Two arm-b
runs of three cited every ID from the index line alone. On this fixture
no verdict depended on a field that now lives only in a card file: the
applicability rule, the traps and the severity obligations sit in the
operating rules of the index, loaded in every run. On another screen,
non-applicability (NMU-004 beyond text inputs, NMU-001 against NMU-042)
could be missed. Registered in [known gaps](../../known-gaps.md) as a
maintainer decision; nothing was tuned after the runs.

## Limits

One fixture, known since phase 1; one agent; one model; three runs per
arm; lab only. The author of the restructuring wrote the protocol and
scored the runs; the grid author, the trial agent and the scorer are all
Claude. Every report is published verbatim in [reports](reports/a-r1.md):
[a1](reports/a-r1.md), [b1](reports/b-r1.md), [a2](reports/a-r2.md),
[b2](reports/b-r2.md), [a3](reports/a-r3.md), [b3](reports/b-r3.md).
