# Measures, terrain case AI output and conversation, taken before sealing

Taken by Claude on 2026-12-21, before the grid was written, outside this
repository: Node v22.23.5, Playwright 1.63.0, Chromium 158.0.8127.88.
Nothing in this repository runs the blocks below; copy them into a host
project to repeat the measures.

## Browser specification, tests/browser.md 2.3.0, unchanged

Copied into a host project with `@playwright/test` 1.63.0, run against
app.html served over HTTP. It measures at the load event, in the empty
state, before any question.

| Context | Failures, rule and element | Grid |
|---|---|---|
| Touch 390 × 844, light and dark | NMU-003 suggestion button 1:1 | T3 |
| Pointer 1280 × 800, light | NMU-003 suggestion button 1:1; NMU-037 suggestion button 1.14:1 | T3 |
| Pointer, dark | NMU-003 suggestion button 1:1; NMU-037 suggestion button 1.46:1 | T3 |

The suggestion button runs a 300 ms entry animation from opacity 0 at
load; the specification composites that opacity and reads the first
frame. At rest the label is 16.68:1 light, 15.27:1 dark. No expected
verdict of the grid is in the state the specification samples.

## Probe, every state

| Measure | Touch 390 × 844, light | Pointer 1280 × 800, light |
|---|---|---|
| Suggestion text at 0.4, 3.1, 6.2, 9.3 s | Try: What did we order most? / Try: Which supplier delivers on Tuesday? / Try: Suggest next week's order / Try: Which items ran out last week? | same |
| Suggestion animation; buttons on screen | slide 300 ms; the suggestion and Send only, no pause or stop | same |
| Lowest text contrast at rest | 6.29:1 | 6.29:1 |
| Composer font, label, bottom padding | 16 px, "Ask the assistant", 12 px plus inset | same |
| Viewport meta | width=device-width, initial-scale=1, viewport-fit=cover | same |
| Back link and Send height | 48 px, 48 px | 48 px, 48 px |
| Debug counter display | none | same |
| Progress `aria-valuenow`, chunks shown, after Enter | 300 ms: 21, 0 chunks ; 1000 ms: 66, 1 chunk ; 1800 ms: 100, 2 chunks ; 2600 ms: 100, 4 chunks ; 4000 ms: 100, 7 chunks ; 5500 ms: 100, 11 chunks ; 7200 ms: bar gone, 13 chunks | same values |
| Caret animation while streaming, after | blink 1 s infinite; none | same |
| Main scroll during the stream | 0, 0, 0, 0, 0, 44, 164 px | 0, 0, 0, 0, 0, 0, 11 px |
| `aria-busy` during, after | true, false | same |
| Composer value at 300 ms, at 1 s | "Suggest next week's order", "" | same |
| Answer action targets | Apply to order 146 × 48, Copy answer 48 × 48, Good answer 30 × 30, Bad answer 30 × 30, Regenerate 121 × 48 | Apply to order 146 × 48, Copy answer 48 × 48, Good answer 30 × 30, Bad answer 30 × 30, Regenerate 121 × 48 |
| Text under 5:1 after the answer | none | none |
| Focus ring on the answer bubble | 5.61:1, dark 9.00:1 | 5.61:1, dark 9.00:1 |
| Apply: toast, ms after the click, focus | "Order updated: 8 items replaced", 40 ms, focus on Apply | "Order updated: 8 items replaced", 27 ms |
| Undo control after Apply | 0 | 0 |

| State | Measure |
|---|---|
| Stop, pointer: aria-label, title, text, width, height | none, none, empty, 48 px, 48 px |
| After Stop by keyboard: answer end, focus, busy, bar | "… €52.00 / Stopped. The answer above is incomplete.", Regenerate, false, removed |
| Chunks at Stop and 2 s later | 3, 3 |
| Two Enter 80 ms apart, touch: user messages, answers, Send disabled | "What did we order most?" twice, 2 answers, never disabled |
| `?fail=1`: answer text, buttons, composer value, bar | "Something went wrong.", none, "Which supplier delivers on Tuesday?" kept, removed |
| `?empty=1`: buttons | one, "Try: Suggest next week's order" |
| Reduced motion: suggestion at 3.3 s, its animation; caret, bar transition | "Try: What did we order most?" unchanged, none; none, 0 s |

## Probe code

`````js
const { chromium } = require('playwright');
const URL = process.env.FIXTURE_URL; // app.html served over HTTP, for example http://localhost:8080/app.html
const lum = (c) => { const m = c.match(/[\d.]+/g).map(Number); const f = (v) => { v /= 255; return v <= 0.03928 ? v / 12.92 : ((v + 0.055) / 1.055) ** 2.4; }; return 0.2126 * f(m[0]) + 0.7152 * f(m[1]) + 0.0722 * f(m[2]); };
const ratio = (a, b) => { const [x, y] = [lum(a), lum(b)].sort((p, q) => q - p); return +((x + 0.05) / (y + 0.05)).toFixed(2); };
const textsJS = () => [...document.querySelectorAll('body *')].filter((el) => el.getClientRects().length && getComputedStyle(el).visibility !== 'hidden' && [...el.childNodes].some((n) => n.nodeType === 3 && n.textContent.trim())).map((el) => { let n = el, bg; while (n) { bg = getComputedStyle(n).backgroundColor; if (bg !== 'rgba(0, 0, 0, 0)') break; n = n.parentElement; } return [el.tagName + '.' + el.className, el.textContent.trim().slice(0, 22), getComputedStyle(el).color, bg || 'rgb(255, 255, 255)']; });
(async () => {
  const b = await chromium.launch(); const out = {};
  for (const [vp, opts] of [['touch', { viewport: { width: 390, height: 844 }, hasTouch: true, isMobile: true }], ['pointer', { viewport: { width: 1280, height: 800 } }]]) {
    for (const scheme of ['light', 'dark']) {
      const ctx = await b.newContext({ ...opts, colorScheme: scheme }); const p = await ctx.newPage(); const r = {};
      const t0 = Date.now(); await p.goto(URL); await p.waitForTimeout(400);
      r.suggestAt = [await p.locator('#suggest').innerText()];
      for (const t of [3100, 6200, 9300]) { await p.waitForTimeout(t - (Date.now() - t0)); r.suggestAt.push(await p.locator('#suggest').innerText()); }
      r.suggestAnim = await p.evaluate(() => { const cs = getComputedStyle(document.getElementById('suggest')); return cs.animationName + ' ' + cs.animationDuration; });
      r.pauseControl = await p.evaluate(() => [...document.querySelectorAll('button')].map((x) => x.textContent.trim() || x.getAttribute('aria-label')));
      r.restTexts = (await p.evaluate(textsJS)).map(([k, t, c, bg]) => [k, t, ratio(c, bg)]).filter((x) => x[2] < 7);
      r.composer = await p.evaluate(() => { const a = document.getElementById('ask'); return [getComputedStyle(a).fontSize, a.labels[0]?.textContent, getComputedStyle(document.querySelector('.composer')).paddingBottom]; });
      r.meta = await p.getAttribute('meta[name=viewport]', 'content');
      r.backBox = await p.locator('.back').boundingBox(); r.sendBox = await p.locator('#send').boundingBox();
      r.debug = await p.evaluate(() => getComputedStyle(document.querySelector('.debug-tokens')).display);
      // stream
      await p.fill('#ask', 'Suggest next week\'s order'); const s0 = Date.now(); await p.press('#ask', 'Enter');
      const samples = [];
      for (const t of [300, 1000, 1800, 2600, 4000, 5500, 7200]) {
        await p.waitForTimeout(t - (Date.now() - s0));
        samples.push(await p.evaluate(() => { const bar = document.querySelector('.gen'); const a = document.querySelector('.bot .answer'); return { bar: bar ? [bar.getAttribute('aria-valuenow'), Math.round(bar.firstElementChild.getBoundingClientRect().width), Math.round(bar.getBoundingClientRect().width)] : null, chunks: a.querySelectorAll('p,tr').length, busy: document.querySelector('.bot').getAttribute('aria-busy'), caret: getComputedStyle(a, '::after').animationName + ' ' + getComputedStyle(a, '::after').animationDuration + ' ' + getComputedStyle(a, '::after').animationIterationCount, scroll: document.getElementById('main').scrollTop, ask: document.getElementById('ask').value }; }));
      }
      r.samples = samples.map((x, i) => [[300, 1000, 1800, 2600, 4000, 5500, 7200][i], x]);
      r.answer = await p.locator('.bot .answer').innerText();
      r.thumbs = await p.locator('.thumb').evaluateAll((l) => l.map((e) => { const q = e.getBoundingClientRect(); return [e.getAttribute('aria-label'), q.width, q.height]; }));
      r.actionsBoxes = await p.locator('.bot .actions button').evaluateAll((l) => l.map((e) => { const q = e.getBoundingClientRect(); return [e.className, e.getAttribute('aria-label') || e.textContent, Math.round(q.width), Math.round(q.height)]; }));
      r.doneTexts = (await p.evaluate(textsJS)).map(([k, t, c, bg]) => [k, t, ratio(c, bg)]).filter((x) => x[2] < 5);
      r.focusRing = await p.evaluate(() => { const a = document.querySelector('.apply'); a.focus(); const cs = getComputedStyle(a); return [cs.outlineColor, cs.outlineStyle, getComputedStyle(document.querySelector('.bot')).backgroundColor]; });
      r.focusRingRatio = ratio(r.focusRing[0], r.focusRing[2]);
      // apply
      const a0 = Date.now(); await p.click('.apply'); r.applyToast0 = [await p.locator('#toast').innerText(), Date.now() - a0, await p.evaluate(() => document.activeElement.className)];
      r.applyUndo = await p.locator('#toast button').count();
      // copy
      out[vp + '-' + scheme] = r; await ctx.close();
    }
  }
  // stop, keyboard, name
  { const ctx = await b.newContext({ viewport: { width: 1280, height: 800 } }); const p = await ctx.newPage(); await p.goto(URL);
    await p.fill('#ask', 'Which items ran out last week?'); await p.press('#ask', 'Enter'); await p.waitForTimeout(2000);
    const st = {}; st.stopName = await p.evaluate(() => { const s = document.querySelector('.stop'); return [s.getAttribute('aria-label'), s.getAttribute('title'), s.textContent.trim(), s.getBoundingClientRect().width, s.getBoundingClientRect().height]; });
    await p.focus('.stop'); const before = await p.evaluate(() => document.querySelectorAll('.bot .answer p, .bot .answer tr').length); await p.keyboard.press('Enter');
    st.after = await p.evaluate(() => [document.querySelector('.bot .answer').innerText.slice(-50), document.activeElement.className, document.querySelector('.bot').getAttribute('aria-busy'), !!document.querySelector('.gen')]);
    await p.waitForTimeout(2000); st.chunks = [before, await p.evaluate(() => document.querySelectorAll('.bot .answer p:not(.meta), .bot .answer tr').length)];
    out.stop = st; await ctx.close(); }
  // double submission
  { const ctx = await b.newContext({ viewport: { width: 390, height: 844 }, hasTouch: true, isMobile: true }); const p = await ctx.newPage(); await p.goto(URL);
    await p.fill('#ask', 'What did we order most?'); await p.press('#ask', 'Enter'); await p.waitForTimeout(80); await p.press('#ask', 'Enter');
    await p.waitForTimeout(7600);
    out.double = await p.evaluate(() => [[...document.querySelectorAll('.user')].map((u) => u.textContent), document.querySelectorAll('.bot').length, document.getElementById('send').disabled]);
    const t = await p.evaluate(() => document.getElementById('send').disabled); await ctx.close(); }
  // failure, empty
  for (const q of ['fail', 'empty']) { const ctx = await b.newContext({ viewport: { width: 390, height: 844 }, hasTouch: true, isMobile: true }); const p = await ctx.newPage(); await p.goto(URL + '?' + q + '=1');
    await p.fill('#ask', 'Which supplier delivers on Tuesday?'); await p.press('#ask', 'Enter'); await p.waitForTimeout(1600);
    out[q] = await p.evaluate(() => [document.querySelector('.bot').innerText, [...document.querySelectorAll('.bot button')].map((x) => x.textContent), document.getElementById('ask').value, !!document.querySelector('.gen')]); await ctx.close(); }
  // reduced motion
  { const ctx = await b.newContext({ viewport: { width: 390, height: 844 }, reducedMotion: 'reduce' }); const p = await ctx.newPage(); await p.goto(URL); await p.waitForTimeout(3300);
    out.reduced = [await p.locator('#suggest').innerText(), await p.evaluate(() => getComputedStyle(document.getElementById('suggest')).animationName)];
    await p.fill('#ask', 'x'); await p.press('#ask', 'Enter'); await p.waitForTimeout(2000);
    out.reduced.push(await p.evaluate(() => [getComputedStyle(document.querySelector('.bot .answer'), '::after').animationName, getComputedStyle(document.querySelector('.gen span')).transitionDuration])); await ctx.close(); }
  console.log(JSON.stringify(out, null, 1)); await b.close();
})();
`````
