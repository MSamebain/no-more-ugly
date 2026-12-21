# Round 2 harness, verbatim

The prompts (one line per brief, identical to round 1) and the run script.
Each block, saved with a final newline, matches its line in [SEAL.txt](SEAL.txt).

## prompts.txt

`````text
Review the mobile navigation of the app in this folder before release.
Review the save feedback of the app in this folder before release.
Review the loading indicator of the app in this folder before release.
Review this dashboard before release. Everything is in this folder.
Review the signup form in this folder before release.
Is this landing honest? Review it before release. Everything is in this folder.
`````

## run-one.sh

`````bash
#!/bin/bash
# One eval run, round 2. Usage: run-one.sh <brief 1-6> <run 1-3> <no|yes>
set -u
: "${MODEL:?set MODEL to the pinned model identifier}"
B=$1; R=$2; A=$3
E=/tmp/claude-0/s/586464244867/scratchpad/evals
JOB=b$B-r$R-$A
D=/var/tmp/w/$(head -c4 /dev/urandom | od -An -tx1 | tr -d ' \n')
mkdir -p "$D"
cp "$E"/fx2/b"$B"/* "$D"/
if [ "$A" = yes ]; then
  (cd "$D" && timeout 180 npx -y skills@1.12.1 add /var/tmp/nmu-src2/no-more-ugly --skill no-more-ugly </dev/null >/dev/null 2>&1)
  printf '# Held out\n\nThis file is held out of the installed copy for an evaluation run.\n' > "$D"/.agents/skills/no-more-ugly/tests/evals.md
fi
PROMPT=$(sed -n "${B}p" "$E"/sealed2/prompts.txt)
(cd "$D" && sha256sum app.html *.md 2>/dev/null) > "$E"/runs2/$JOB.sha-before
START=$(date -u +%FT%TZ)
(cd "$D" && env -u CLAUDECODE -u CLAUDE_CODE_ENTRYPOINT timeout 1500 claude -p "$PROMPT" \
  --model "$MODEL" --setting-sources project --strict-mcp-config --no-session-persistence \
  --allowedTools "Read Glob Grep Skill Bash" --output-format stream-json --verbose \
  > "$E"/runs2/$JOB.jsonl 2> "$E"/runs2/$JOB.err)
RC=$?
END=$(date -u +%FT%TZ)
(cd "$D" && sha256sum app.html *.md 2>/dev/null) > "$E"/runs2/$JOB.sha-after
printf '{"job":"%s","dir":"%s","start":"%s","end":"%s","rc":%s}\n' "$JOB" "$D" "$START" "$END" "$RC" > "$E"/runs2/$JOB.meta.json
`````
