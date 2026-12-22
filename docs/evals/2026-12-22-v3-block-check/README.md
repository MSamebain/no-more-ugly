# Does every final report carry the v3 block? 2026-12-22

**Status: declared, not run yet.** This page is committed and pushed
before the first run.

## Question

In [round 3](../2026-12-22-claude-code-round-3/README.md), 6 of 9
with-skill final reports carried the whole v3 block, and 5 of 9 also named
the skill version. 3.0.2 changes two sentences of SKILL.md: the block is
due in every final report, and the version is written on its Skill line.
Does the share move?

## Measure, declared before the runs

- Same three fixtures and prompts as round 3, sealed there; same pinned
  model, flags and tools; with the skill only, three runs per brief, nine
  runs. The skill is a `git archive` of the commit that adds this page.
- **Primary:** final reports holding the eleven labels, each once, in
  order. Counted by the script below, which finds 6 of 9 on the round 3
  reports, as the hand count did.
- **Secondary:** of those, how many name `no-more-ugly 3.0.2`.
- **Reading:** 9 of 9 closes the register row; anything less keeps it
  open with the count. Nine runs show whether the fix holds here, not a
  rate for every screen or agent. There is no arm without the skill:
  this is a check of the contract, not a comparison.
- **Differences from round 3, stated:** runs go three at a time, each with
  a private `/tmp`; `docs/evals/` is removed from the installed copy.

## Script of the measure

`````python
# Usage: python3 -I block-check.py <version> <report file>...
# One line per final report: v3 block whole, and version on the Skill line.
import re, sys
LABELS = ["Skill", "Verdict", "Route", "Classification", "Baseline before", "Baseline after",
          "Findings", "Hypotheses", "Waivers", "Not reviewed", "Human retest"]
version, files = sys.argv[1], sys.argv[2:]
whole = named = 0
for f in files:
    lines = open(f, encoding="utf-8").read().splitlines()
    hits = [(i, l) for i, line in enumerate(lines) for l in LABELS if re.match(r"\s*[*_`]*" + re.escape(l) + r"[*_`]*:", line)]
    ok = [l for _, l in hits] == LABELS
    skill = next((lines[i] for i, l in hits if l == "Skill"), "")
    v = f"no-more-ugly {version}" in skill
    whole += ok; named += ok and v
    print(f.split("/")[-1], "block", "whole" if ok else "absent" if not hits else "partial:" + ",".join(l for _, l in hits), "| version named", "yes" if v else "no")
print(f"whole block {whole} of {len(files)}; with version {version} named {named} of {len(files)}")
`````

## Script of a run

`````bash
#!/bin/bash
# Usage: MODEL=... block-run.sh <brief 1-3> <run 1-3>. With the skill only.
# Each run gets its own folder and its own /tmp, so runs cannot meet.
set -u
: "${MODEL:?set MODEL to the pinned model identifier}"
B=$1; R=$2; OUT=/var/tmp/block/out; D=/var/tmp/block/w/$(head -c4 /dev/urandom | od -An -tx1 | tr -d ' \n')
mkdir -p "$OUT" "$D" "$D.tmp"; cp /var/tmp/block/fx/b"$B"/app.html "$D"/
(cd "$D" && timeout 180 npx -y skills@1.12.1 add /var/tmp/block/src/no-more-ugly --skill no-more-ugly </dev/null >/dev/null 2>&1)
printf '# Held out\n' > "$D"/.agents/skills/no-more-ugly/tests/evals.md
rm -rf "$D"/.agents/skills/no-more-ugly/docs/evals
PROMPT=$(sed -n "${B}p" /var/tmp/block/prompts.txt); export PROMPT MODEL D
START=$(date -u +%FT%TZ)
unshare -m bash -c 'mount --bind "$D.tmp" /tmp && cd "$D" && env -u CLAUDECODE -u CLAUDE_CODE_ENTRYPOINT timeout 1500 claude -p "$PROMPT" --model "$MODEL" --setting-sources project --strict-mcp-config --no-session-persistence --allowedTools "Read Glob Grep Skill Bash Edit Write" --output-format stream-json --verbose' > "$OUT"/b$B-r$R.jsonl 2> "$OUT"/b$B-r$R.err
RC=$?
echo "{\"job\":\"b$B-r$R\",\"start\":\"$START\",\"end\":\"$(date -u +%FT%TZ)\",\"rc\":$RC}" > "$OUT"/b$B-r$R.meta.json
`````
