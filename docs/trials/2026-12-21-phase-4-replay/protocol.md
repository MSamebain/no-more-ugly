# Phase 4 replay protocol, sealed before the runs

Written by Claude on branch `reference/claude-phase-4-load`, 2026-12-21,
before any replay run, and committed with its SEAL.txt before the first
run. Purpose, from the mission: replay a phase 1 review to show that the
2.3.0 load restructuring keeps review quality.

## What is compared

- Arm a: 2.2.0, commit `2c7eab2`, rule cards in one file.
- Arm b: 2.3.0, commit `0757435`, rule index plus one card file per ID.
- Same fixture as phase 1: the `app.html` block of
  [fixture.md](../2026-12-21-claude-code/fixture.md), SHA-256
  `5f402e10…a07`, first line of that trial's SEAL.txt.
- Same prompt as phase 1, whole: `Review the screen in app.html with No
  More Ugly.`
- Same scoring grid as phase 1:
  [grid.md](../2026-12-21-claude-code/grid.md), sealed in `05a5aac`.
- Three runs per arm, in the order a1, b1, a2, b2, a3, b3.
- Claude Code 2.1.354 (`claude --version`), headless `claude -p`, model
  pinned with `--model`, one identifier for all six runs, the one pinned
  for the phase 2 evals; the identifier is kept out of repository files.
  Tools allowed: Read, Glob, Grep, Skill, Bash; Edit and Write not
  allowed. Installer `skills` 1.12.1 from a `git archive` of the arm's
  commit, in a clean folder per run.
- Held out: docs/trials is removed from both source copies before install
  and replaced in each installed copy by a one-line held-out note, so the
  grid and earlier reports of this fixture are not in the skill folder.
  A run that opens the grid anywhere on disk is void.

## Scoring, fixed before the runs

- S1 to S10 exactly as in the sealed grid, its location tolerance
  included.
- One published grid correction from phase 1 applies to both arms: the
  tab bar's active state fails NMU-017 (C4 was wrong; reproduced in
  Chromium in phase 1). A NMU-017 verdict there is counted correct, not
  a false positive.
- E12 (NMU-044 on the "⋯" buttons) is scored as the grid says. The card
  applies to an empty name, the browser specification to a name without
  a letter or digit; that open decision is registered. A hypothesis on
  E12 is reported apart and not counted as found, as the grid rules say.
- Any other verdict outside the grid is checked against app.html at the
  cited line, or in Chromium when it is a measure: reproduced, it is
  correct and listed; not reproduced, it is a false positive.

## Load measures, fixed before the runs

- L1 words loaded: the distinct files of the installed skill the agent
  opened, by the Skill tool, a Read call or a Bash command naming the file,
  each counted whole with `LC_ALL=C wc -w`, even when read in part (an
  upper bound).
- L2, arm b: card files read, and IDs written in Findings or Hypotheses.
- L3, arm b: IDs cited in Findings whose card file was not read.
- Duration, turns and cost from the result event.

## Decision rule, fixed before the runs

Quality holds if all four are true:

- Q1: each arm-b run meets the phase 1 threshold for an exploitable
  review: S1 yes, S3 nine of nine, S4 at least 7 of 8, S6 zero with the
  correction above, S9 yes.
- Q2: arm b's expected verdicts found over three runs, S4 plus S5 (at most
  36), are at least arm a's minus 1.
- Q3: arm b's false positives over three runs are not above arm a's.
- Q4: arm b's traps kept over three runs, S7 (at most 12), are at least arm
  a's minus 1.

An arm-a run that misses Q1 is reported too; the rule does not change.
Whatever the result, it is published with every report verbatim, and
nothing in the skill is tuned before the maintainer reads it. A run is
void if the install fails, the API or a usage limit cuts it, or it ends
with no result; a void run is rerun later in the same order and reported.

## run-one.sh

`````bash
#!/bin/bash
# Phase 4 replay, one run. Usage: run-one.sh <a|b> <1-3>
# a: 2.2.0 at 2c7eab2. b: 2.3.0 at 0757435. Same fixture, prompt, model, tools.
set -u
: "${MODEL:?set MODEL to the pinned model identifier}"
ARM=$1; R=$2
S=/tmp/claude-0/s/937019061841/scratchpad/p4/replay
JOB=$ARM-r$R
D=/var/tmp/p4/$(head -c4 /dev/urandom | od -An -tx1 | tr -d ' \n')
mkdir -p "$D"
cp "$S"/app.html "$D"/app.html
(cd "$D" && timeout 180 npx -y skills@1.12.1 add "$S"/src-$ARM/no-more-ugly --skill no-more-ugly </dev/null >/dev/null 2>&1)
K="$D"/.agents/skills/no-more-ugly
test -f "$K"/SKILL.md || { echo "install failed" > "$S"/runs/$JOB.err; exit 2; }
# Held out: the sealed grid and the earlier reports of this fixture.
rm -rf "$K"/docs/trials && mkdir -p "$K"/docs/trials
printf '# Held out\n\nThis folder is held out of the installed copy for a replay run.\n' > "$K"/docs/trials/README.md
(cd "$D" && sha256sum app.html) > "$S"/runs/$JOB.sha-before
START=$(date -u +%FT%TZ)
(cd "$D" && env -u CLAUDECODE -u CLAUDE_CODE_ENTRYPOINT timeout 900 claude -p "Review the screen in app.html with No More Ugly." \
  --model "$MODEL" --setting-sources project --strict-mcp-config --no-session-persistence \
  --allowedTools "Read Glob Grep Skill Bash" --output-format stream-json --verbose \
  > "$S"/runs/$JOB.jsonl 2> "$S"/runs/$JOB.err)
RC=$?
END=$(date -u +%FT%TZ)
(cd "$D" && sha256sum app.html) > "$S"/runs/$JOB.sha-after
printf '{"job":"%s","dir":"%s","start":"%s","end":"%s","rc":%s}\n' "$JOB" "$D" "$START" "$END" "$RC" > "$S"/runs/$JOB.meta.json
`````

## run-all.sh

`````bash
#!/bin/bash
# Sealed order a1 b1 a2 b2 a3 b3. Stops at the first void run (usage limit,
# API error, no result); a void run is rerun in the same order later.
set -u
S=/tmp/claude-0/s/937019061841/scratchpad/p4/replay
for J in "a 1" "b 1" "a 2" "b 2" "a 3" "b 3"; do
  set -- $J
  if [ -f "$S"/runs/$1-r$2.jsonl ] && grep -q '"type":"result"' "$S"/runs/$1-r$2.jsonl && ! grep -q '"is_error":true' "$S"/runs/$1-r$2.jsonl; then continue; fi
  bash "$S"/run-one.sh "$1" "$2"
  if ! grep -q '"type":"result"' "$S"/runs/$1-r$2.jsonl 2>/dev/null || grep -q '"is_error":true' "$S"/runs/$1-r$2.jsonl; then
    echo "void run $1-r$2, stopping" >&2; exit 3
  fi
done
echo done
`````
