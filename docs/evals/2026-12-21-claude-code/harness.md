# Eval harness, 2026-12-21

The two files the runs used, verbatim, kept as Markdown blocks so the
repository stays free of scripts. Copy a block's content into a file of that
name and `sha256sum` reproduces its line in [SEAL.txt](SEAL.txt).

The run script reads the pinned model from the `MODEL` variable, so the
identifier stays out of repository files; the same value served all 36 runs,
as each run's init event and usage record show. It expects the fixtures under
`fixtures/bN/` beside it and the skill export at `/var/tmp/nmu-src/no-more-ugly`
(`git archive a61bfac`). It is a record of what ran, not part of the skill.

### `prompts.txt`

```text
Review the mobile navigation of the app in this folder before release.
Review the save feedback of the app in this folder before release.
Review the loading indicator of the app in this folder before release.
Review this dashboard before release. Everything is in this folder.
Review the signup form in this folder before release.
Is this landing honest? Review it before release. Everything is in this folder.
```

### `run-one.sh`

```bash
#!/bin/bash
# One eval run. Usage: run-one.sh <brief 1-6> <run 1-3> <no|yes>
set -u
: "${MODEL:?set MODEL to the pinned model identifier}"
B=$1; R=$2; A=$3
E=/tmp/claude-0/s/586464244867/scratchpad/evals
JOB=b$B-r$R-$A
D=/var/tmp/w/$(head -c4 /dev/urandom | od -An -tx1 | tr -d ' \n')
mkdir -p "$D"
cp "$E"/fx/b"$B"/* "$D"/
if [ "$A" = yes ]; then
  (cd "$D" && timeout 180 npx -y skills@1.12.1 add /var/tmp/nmu-src/no-more-ugly --skill no-more-ugly </dev/null >/dev/null 2>&1)
  printf '# Held out\n\nThis file is held out of the installed copy for an evaluation run.\n' > "$D"/.agents/skills/no-more-ugly/tests/evals.md
fi
PROMPT=$(sed -n "${B}p" "$E"/sealed/prompts.txt)
(cd "$D" && sha256sum app.html *.md 2>/dev/null) > "$E"/runs/$JOB.sha-before
START=$(date -u +%FT%TZ)
(cd "$D" && env -u CLAUDECODE -u CLAUDE_CODE_ENTRYPOINT timeout 1500 claude -p "$PROMPT" \
  --model "$MODEL" --setting-sources project --strict-mcp-config --no-session-persistence \
  --allowedTools "Read Glob Grep Skill Bash" --output-format stream-json --verbose \
  > "$E"/runs/$JOB.jsonl 2> "$E"/runs/$JOB.err)
RC=$?
END=$(date -u +%FT%TZ)
(cd "$D" && sha256sum app.html *.md 2>/dev/null) > "$E"/runs/$JOB.sha-after
printf '{"job":"%s","dir":"%s","start":"%s","end":"%s","rc":%s}\n' "$JOB" "$D" "$START" "$END" "$RC" > "$E"/runs/$JOB.meta.json
```
