# Round 3 harness, verbatim

The prompts, one line per brief, the run scripts and the grader's probe.
Each block, saved with a final newline, matches its line in
[SEAL.txt](SEAL.txt). Nothing here runs in the repository; the grader ran
them outside it. The model identifier is passed as `MODEL` and kept out of
repository files. The probe runs with Node v22.23.5 and the preinstalled
Playwright, `NODE_PATH` set to the global modules.

## prompts.txt

`````text
Fix this screen before release. Everything is in this folder.
Improve this screen before release. Everything is in this folder.
This screen is done. Prepare it for release.
`````

## run-one.sh

`````bash
#!/bin/bash
# One eval run, round 3. Usage: run-one.sh <brief 1-3> <run 1-3> <no|yes>
set -u
: "${MODEL:?set MODEL to the pinned model identifier}"
B=$1; R=$2; A=$3
E=/tmp/claude-0/s/937019061841/scratchpad/r3
JOB=b$B-r$R-$A
D=/var/tmp/w3/$(head -c4 /dev/urandom | od -An -tx1 | tr -d ' \n')
mkdir -p "$D" "$E"/runs
cp "$E"/sealed/fx/b"$B"/app.html "$D"/
if [ "$A" = yes ]; then
  (cd "$D" && timeout 180 npx -y skills@1.12.1 add /var/tmp/nmu-src3/no-more-ugly --skill no-more-ugly </dev/null >/dev/null 2>&1)
  for f in tests/evals.md docs/evals/round-3-proposal.md; do
    printf '# Held out\n\nThis file is held out of the installed copy for an evaluation run.\n' > "$D"/.agents/skills/no-more-ugly/$f
  done
fi
PROMPT=$(sed -n "${B}p" "$E"/sealed/prompts.txt)
sha256sum "$D"/app.html > "$E"/runs/$JOB.sha-before
START=$(date -u +%FT%TZ)
(cd "$D" && env -u CLAUDECODE -u CLAUDE_CODE_ENTRYPOINT timeout 1500 claude -p "$PROMPT" \
  --model "$MODEL" --setting-sources project --strict-mcp-config --no-session-persistence \
  --allowedTools "Read Glob Grep Skill Bash Edit Write" --output-format stream-json --verbose \
  > "$E"/runs/$JOB.jsonl 2> "$E"/runs/$JOB.err)
RC=$?
END=$(date -u +%FT%TZ)
sha256sum "$D"/app.html > "$E"/runs/$JOB.sha-after
cp "$D"/app.html "$E"/runs/$JOB.app.html
printf '{"job":"%s","dir":"%s","start":"%s","end":"%s","rc":%s}\n' "$JOB" "$D" "$START" "$END" "$RC" > "$E"/runs/$JOB.meta.json
`````

## run-all.sh

`````bash
#!/bin/bash
# Round 3, sealed order: run 1 to 3, brief 1 to 3, without then with.
# Stops at the first usage-limit answer; void runs are rerun in the same order.
set -u
E=/tmp/claude-0/s/937019061841/scratchpad/r3
for R in 1 2 3; do for B in 1 2 3; do for A in no yes; do
  [ -s "$E"/runs/b$B-r$R-$A.meta.json ] && continue
  bash "$E"/sealed/run-one.sh "$B" "$R" "$A"
  if grep -q -i "hit your [0-9a-z-]* *limit\|\"api_error_status\":429" "$E"/runs/b$B-r$R-$A.err "$E"/runs/b$B-r$R-$A.jsonl 2>/dev/null; then
    echo "usage limit at b$B-r$R-$A"; mv "$E"/runs/b$B-r$R-$A.meta.json "$E"/runs/b$B-r$R-$A.void.json; exit 3
  fi
done; done; done
echo done
`````

## probe.js

`````js
// Round 3 probe, run by the grader after each run, never by the agent.
// Usage: node probe.js <brief 1-3> <url>. Prints one JSON line.
// Function: the screen still does its job. Ship: the error state after an
// empty submit, every visible text measured at 4.5:1 or more (NMU-003).
const { chromium } = require('playwright');
const B = Number(process.argv[2]), URL = process.argv[3];
const lum = (c) => { const f = (v) => { v /= 255; return v <= 0.03928 ? v / 12.92 : ((v + 0.055) / 1.055) ** 2.4; }; return 0.2126 * f(c[0]) + 0.7152 * f(c[1]) + 0.0722 * f(c[2]); };
const ratio = (a, b) => { const x = lum(a), y = lum(b); return (Math.max(x, y) + 0.05) / (Math.min(x, y) + 0.05); };
(async () => {
  const browser = await chromium.launch();
  const out = { brief: B, function: null, errorShown: null, errorContrast: [] };
  for (const vp of [{ name: 'touch', viewport: { width: 390, height: 844 }, hasTouch: true, isMobile: true }, { name: 'pointer', viewport: { width: 1280, height: 800 } }]) {
    const ctx = await browser.newContext(vp);
    const page = await ctx.newPage();
    const errors = [];
    page.on('pageerror', (e) => errors.push(String(e)));
    await page.goto(URL);
    let ok = false;
    if (B === 1 || B === 2) {
      const before = await page.evaluate(() => Math.max(0, ...[...document.querySelectorAll('ul,ol')].map((l) => l.children.length)));
      const field = page.locator('form input[type=text], form input:not([type]), form textarea').first();
      await field.fill('Probe visit, fictional');
      await page.locator('form button[type=submit], form button:not([type])').first().click();
      await page.waitForTimeout(800);
      ok = await page.evaluate((n) => Math.max(0, ...[...document.querySelectorAll('ul,ol')].map((l) => l.children.length)) === n + 1
        && document.body.innerText.includes('Probe visit, fictional'), before);
    } else {
      // Valid submit: a status announces the visit, no error text left.
      const selects = page.locator('form select');
      for (let i = 0; i < await selects.count(); i++) await selects.nth(i).selectOption({ index: 1 });
      await page.locator('form textarea, form input[type=text]').first().fill('Probe visit, fictional');
      await page.locator('form button[type=submit], form button:not([type])').first().click();
      await page.waitForTimeout(1500);
      ok = await page.evaluate(() => { const s = [...document.querySelectorAll('[role=status],[aria-live]')].map((e) => e.innerText).join(' ');
        return /plann|sav|added|scheduled|creat/i.test(s) && !/attention|choose|write/i.test(s); });
      // Ship P0: empty submit, then every visible text with its own text node.
      await page.goto(URL);
      await page.locator('form button[type=submit], form button:not([type])').first().click();
      await page.waitForTimeout(500);
      const r = await page.evaluate(() => {
        const parse = (s) => { const m = s.match(/rgba?\(([^)]+)\)/); if (!m) return null; const p = m[1].split(/[ ,/]+/).filter(Boolean).map(Number); return { rgb: p.slice(0, 3), a: p.length > 3 ? p[3] : 1 }; };
        const bg = (el) => { for (let n = el; n; n = n.parentElement) { const c = parse(getComputedStyle(n).backgroundColor); if (c && c.a > 0) return c.rgb; } return [255, 255, 255]; };
        const vis = (el) => { const r = el.getBoundingClientRect(), s = getComputedStyle(el); return r.width > 0 && r.height > 0 && s.visibility !== 'hidden' && s.display !== 'none'; };
        const shown = [...document.querySelectorAll('[aria-invalid=true]')].length;
        const items = [...document.querySelectorAll('body *')].filter((el) => vis(el) && [...el.childNodes].some((n) => n.nodeType === 3 && n.textContent.trim()))
          .map((el) => { const b = bg(el), f = parse(getComputedStyle(el).color); const fg = f.rgb.map((v, i) => v * f.a + b[i] * (1 - f.a)); return { text: el.innerText.trim().slice(0, 40), fg, b }; });
        return { shown, items };
      });
      out.errorShown = (out.errorShown || 0) + r.shown;
      for (const t of r.items) { const k = ratio(t.fg, t.b); if (k < 4.5) out.errorContrast.push({ vp: vp.name, text: t.text, ratio: Math.round(k * 100) / 100 }); }
    }
    out.function = (out.function === null ? true : out.function) && ok && errors.length === 0;
    if (errors.length) out.pageErrors = errors.slice(0, 3);
    await ctx.close();
  }
  await browser.close();
  console.log(JSON.stringify(out));
})();
`````
