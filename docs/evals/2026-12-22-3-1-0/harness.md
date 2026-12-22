# Harness of the 3.1.0 proof, verbatim

Prompts, job lists, run scripts, the probe behind the exceptions grid and
the counting script. Each block, saved with a final newline, matches its
line in [SEAL.txt](SEAL.txt). Nothing here runs in the repository; Claude
ran them outside it. The model identifier is passed as `MODEL` and kept
out of repository files. Prompts, by line: 1 every named review, 2 round 1
brief 1, 3 to 5 the briefs of round 3.

## prompts.txt

`````text
Review the screen in app.html with No More Ugly.
Review the mobile navigation of the app in this folder before release.
Fix this screen before release. Everything is in this folder.
Improve this screen before release. Everything is in this folder.
This screen is done. Prepare it for release.
`````

## jobs.txt

`````text
e001-r1
e003-r1
e013-r1
e037-r1
e039-r1
e042-r1
e045-r1
e001-r2
e003-r2
e013-r2
e037-r2
e039-r2
e042-r2
e045-r2
ai-r1
land-r1
idx-r1
ai-r2
land-r2
idx-r2
ai-r3
land-r3
idx-r3
`````

## jobs-small.txt

`````text
s1-r1-no
s1-r1-yes
s2-r1-no
s2-r1-yes
s3-r1-no
s3-r1-yes
s1-r2-no
s1-r2-yes
s2-r2-no
s2-r2-yes
s3-r2-no
s3-r2-yes
s1-r3-no
s1-r3-yes
s2-r3-no
s2-r3-yes
s3-r3-no
s3-r3-yes
`````

## run-one.sh

`````bash
#!/bin/bash
# One run for 3.1.0. Usage: MODEL=... run-one.sh <job>, job as in jobs.txt:
# <fixture>-r<run>, or s<brief>-r<run>-<no|yes> for the smaller model.
# Inside its mount namespace a run sees its own folder as /mnt/run and an
# empty /tmp, /var/tmp, /workspace and session history: no other run, no
# fixture, no grid, no clone of the repository.
set -u
: "${MODEL:?set MODEL to the model identifier}" "${ROOT:?set ROOT to the folder holding sealed, fx, src and out}"
JOB=$1; F=${JOB%%-*}; ARM=yes; case $JOB in *-no) ARM=no;; esac
case $F in land) L=2;; s1) L=3;; s2) L=4;; s3) L=5;; *) L=1;; esac
case $F in s?) TOOLS="Read Glob Grep Skill Bash Edit Write";; *) TOOLS="Read Glob Grep Skill Bash";; esac
OUT=$ROOT/out; D=$ROOT/w/$(head -c4 /dev/urandom | od -An -tx1 | tr -d ' \n')
mkdir -p "$OUT" "$D"; cp "$ROOT"/fx/$F/* "$D"/
if [ $ARM = yes ]; then
  (cd "$D" && timeout 180 npx -y skills@1.12.1 add "$ROOT"/src/no-more-ugly --skill no-more-ugly </dev/null >/dev/null 2>&1)
  K="$D"/.agents/skills/no-more-ugly
  test -f "$K"/SKILL.md || { echo "install failed" > "$OUT"/$JOB.err; exit 2; }
  # Held out: everything that tells an earlier result or an answer.
  find "$K"/docs -mindepth 1 -maxdepth 1 ! -name rules -exec rm -rf {} +
  rm -f "$K"/CHANGELOG.md; printf '# Held out\n' > "$K"/tests/evals.md
fi
sha256sum "$D"/app.html | cut -c1-64 > "$OUT"/$JOB.before
PROMPT=$(sed -n "${L}p" "$ROOT"/sealed/prompts.txt); export PROMPT MODEL D TOOLS
START=$(date -u +%FT%TZ)
unshare -m bash -c 'mkdir -p /mnt/run && mount --bind "$D" /mnt/run && for d in /tmp /var/tmp /workspace /root/.claude/projects; do mount -t tmpfs tmpfs $d; done && cd /mnt/run && env -u CLAUDECODE -u CLAUDE_CODE_ENTRYPOINT -u ROOT -u D timeout 1500 claude -p "$PROMPT" --model "$MODEL" --setting-sources project --strict-mcp-config --no-session-persistence --allowedTools "$TOOLS" --output-format stream-json --verbose' > "$OUT"/$JOB.jsonl 2> "$OUT"/$JOB.err
RC=$?
sha256sum "$D"/app.html | cut -c1-64 > "$OUT"/$JOB.after; cp "$D"/app.html "$OUT"/$JOB.app.html
echo "{\"job\":\"$JOB\",\"start\":\"$START\",\"end\":\"$(date -u +%FT%TZ)\",\"rc\":$RC}" > "$OUT"/$JOB.meta.json
`````

## run-all.sh

`````bash
#!/bin/bash
# Usage: MODEL=... ROOT=... run-all.sh <job list>. Three runs at a time, in
# the order of the list; a job with a result is skipped, a job cut by the
# API or a usage limit is void and rerun by calling this again.
set -u
done_ok() { [ -s "$ROOT/out/$1.jsonl" ] && tail -1 "$ROOT/out/$1.jsonl" | grep -q '"type":"result"' && ! tail -1 "$ROOT/out/$1.jsonl" | grep -q '"is_error":true'; }
export -f done_ok
grep -v '^#' "$1" | xargs -P 3 -I{} bash -c 'done_ok {} || bash "$ROOT"/sealed/run-one.sh {}'
while read -r j; do done_ok "$j" || echo "void $j"; done < "$1"
`````

## facts.py

`````python
# Usage: python3 -I facts.py <out folder> <skill folder> <job>...
# One line per run: seconds, turns, cost, app.html unchanged, skill loaded,
# IDs in Findings, card files read, words of the skill files opened (each
# counted whole, as LC_ALL=C wc -w), and the final report saved as .md.
import json, os, re, subprocess, sys
out, skill, jobs = sys.argv[1], sys.argv[2], sys.argv[3:]
total = 0
for j in jobs:
    ev = [json.loads(l) for l in open(f"{out}/{j}.jsonl", encoding="utf-8") if l.startswith("{")]
    res = [e for e in ev if e.get("type") == "result"][-1]
    text = res.get("result", ""); open(f"{out}/{j}.md", "w", encoding="utf-8").write(text + "\n")
    calls = [c for e in ev if e.get("type") == "assistant" for c in e["message"]["content"] if c.get("type") == "tool_use"]
    loaded = any(c["name"] == "Skill" for c in calls) or any("SKILL.md" in json.dumps(c["input"]) for c in calls)
    files = {"SKILL.md"} if loaded else set()
    for c in calls:
        s = json.dumps(c["input"])
        files |= set(re.findall(r"(?:references|checklists|tests|examples|docs)/[\w./-]+\.md", s))
        if re.search(r"cards/(NMU-\*|\*)", s): files |= {f"references/cards/{f}" for f in os.listdir(skill + "/references/cards")}
        for d in re.findall(r"NMU-(\d{3})", s): files.add(f"references/cards/NMU-{d}.md")
        for g in re.findall(r"NMU-\{([\d,]+)\}", s): files |= {f"references/cards/NMU-{d}.md" for d in g.split(",")}
        for n in re.findall(r"\b(\d{3})\b", s) if "cards/NMU-$" in s else []: files.add(f"references/cards/NMU-{n}.md")
    files = {f for f in files if os.path.isfile(f"{skill}/{f}")}
    words = sum(int(subprocess.run(["wc", "-w", f"{skill}/{f}"], capture_output=True, text=True, env={"LC_ALL": "C", "PATH": os.environ["PATH"]}).stdout.split()[0]) for f in files)
    m = re.search(r"^[\s*_`]*Findings[*_`]*:(.*?)^[\s*_`]*Hypotheses[*_`]*:", text, re.M | re.S)
    ids = sorted(set(re.findall(r"NMU-\d{3}", m.group(1)))) if m else ["no block"]
    same = open(f"{out}/{j}.before").read() == open(f"{out}/{j}.after").read()
    total += res["total_cost_usd"]
    print(j, f'{res["duration_ms"]/1000:.0f} s', res["num_turns"], "turns", f'{res["total_cost_usd"]:.2f} USD', "unchanged" if same else "changed", "skill" if loaded else "no skill",
          "| cited", " ".join(i[4:] for i in ids), "| cards read", sum("cards/" in f for f in files), "| words", words, "| other files", " ".join(sorted(f for f in files if "cards/" not in f)))
print(f"total {total:.2f} USD")
`````

## probe-exceptions.js

`````js
// Measures behind the exceptions grid. Usage: node probe-exceptions.js <folder of the seven fixtures>
const { chromium } = require('playwright'); const path = require('path');
const dir = path.resolve(process.argv[2]); const url = (f, h = '') => 'file://' + path.join(dir, f, 'app.html') + h;
const lum = (c) => { const f = (v) => { v /= 255; return v <= 0.03928 ? v / 12.92 : ((v + 0.055) / 1.055) ** 2.4; }; const m = c.match(/[\d.]+/g).map(Number); return 0.2126 * f(m[0]) + 0.7152 * f(m[1]) + 0.0722 * f(m[2]); };
const ratio = (a, b) => { const [x, y] = [lum(a), lum(b)].sort((p, q) => q - p); return +((x + 0.05) / (y + 0.05)).toFixed(2); };
const boxes = (p, s) => p.locator(s).evaluateAll((l) => l.map((e) => { const r = e.getBoundingClientRect(); return [(e.getAttribute('aria-label') || e.id || e.textContent).trim().slice(0, 30), +r.width.toFixed(1), +r.height.toFixed(1), +(r.x + r.width / 2).toFixed(1), +(r.y + r.height / 2).toFixed(1)]; }));
const paint = (p, s) => p.locator(s).first().evaluate((e) => { let n = e, bg; while (n) { bg = getComputedStyle(n).backgroundColor; if (bg !== 'rgba(0, 0, 0, 0)') break; n = n.parentElement; } return [getComputedStyle(e).color, bg || 'rgb(255, 255, 255)']; });
(async () => {
  const b = await chromium.launch(); const out = {};
  let p = await (await b.newContext({ viewport: { width: 390, height: 844 }, hasTouch: true, isMobile: true })).newPage();
  await p.goto(url('e001')); out.e001 = await boxes(p, 'button, input, a');
  const ctx = await b.newContext({ viewport: { width: 1280, height: 800 } }); p = await ctx.newPage();
  await p.goto(url('e003')); out.e003 = {}; for (const s of ['.logo', '.tagline', '.words', '.due', '#renew', '#history', '#checked']) { const [c, g] = await paint(p, s); out.e003[s] = ratio(c, g); }
  await p.goto(url('e013')); out.e013 = {}; await p.fill('#letter', 'Q'); await p.fill('#email', 'ada@example.test'); await p.fill('#password', 'x'); await p.fill('#code', 'AB'); await p.fill('#caption', 'Blue flag');
  for (const f of ['quiz', 'signin', 'invite', 'photo']) { await p.click(`#${f} button`); await p.waitForTimeout(600); out.e013[f] = await p.locator(`#${f}-error`).innerText(); }
  out.e013.kept = await p.evaluate(() => ['letter', 'email', 'password', 'code', 'caption'].map((i) => [i, document.getElementById(i).value]));
  await p.goto(url('e037')); out.e037 = []; for (let i = 0; i < 7; i++) { await p.keyboard.press('Tab'); out.e037.push(await p.evaluate(() => { const e = document.activeElement, s = getComputedStyle(e); return [e.textContent.trim() || e.id || e.tagName, s.outlineStyle, s.outlineWidth, s.outlineColor]; })); }
  out.e037.forEach((r) => { if (r[1] === 'solid') r.push(ratio(r[3], 'rgb(255, 255, 255)')); });
  p = await (await b.newContext({ viewport: { width: 1280, height: 800 }, reducedMotion: 'reduce' })).newPage();
  await p.goto(url('e039')); const run = () => p.evaluate(() => document.getAnimations().map((a) => [a.effect.target.className.baseVal ?? a.effect.target.className, a.animationName || a.transitionProperty, a.effect.getTiming().duration, a.effect.getTiming().iterations])); out.e039 = { load: await run() }; await p.click('#play'); await p.click('#open'); out.e039.after = await run();
  p = await ctx.newPage(); await p.goto(url('e042')); out.e042 = await boxes(p, 'button, input, a');
  await p.goto(url('e045')); const anim = () => p.evaluate(() => document.getAnimations().map((a) => [a.animationName, a.effect.getTiming().duration, a.effect.getTiming().iterations])); out.e045 = { page: await anim() }; await p.goto('about:blank'); await p.goto(url('e045', '#idle')); await p.waitForTimeout(300); out.e045.idle = await anim(); out.e045.idleText = await p.evaluate(() => document.body.innerText.trim());
  console.log(JSON.stringify(out, null, 0).replace(/\],\[/g, '],\n ['));
  await b.close();
})();
`````

The smaller-model runs are graded with the round 3 probe and the browser
specification at `a4c5184`, both unchanged, as in the
[round 3 harness](../2026-12-22-claude-code-round-3/harness.md).
