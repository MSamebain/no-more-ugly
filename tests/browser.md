# Browser test specification, Playwright, copy into host project

Nothing executes in this repository. Copy the code block into a host
project with Playwright installed, adapt `BASE_URL`, run there. It
measures the rendered page at 390 × 844 and 1280 × 800, light and dark:
hit boxes, computed contrast with transparency composited on the
effective background, transition duration plus delay, input font size,
`viewport-fit=cover`, accessible name of icon-only controls.
Threshold values are canonical in
[rejection cards](../references/rejection.md): NMU-001, NMU-003,
NMU-004, NMU-007, NMU-037, NMU-042, NMU-044.

```js
// no-more-ugly.browser.spec.js — copy into host project
const { test, expect } = require('@playwright/test');
const BASE_URL = process.env.NMU_BASE_URL || 'http://localhost:3000';
const VIEWPORTS = [
  { name: 'touch', width: 390, height: 844, hasTouch: true, minTarget: 44 },
  { name: 'pointer', width: 1280, height: 800, hasTouch: false, minTarget: 32 },
];
function luminance([r, g, b]) {
  const f = (c) => { c /= 255; return c <= 0.03928 ? c / 12.92 : Math.pow((c + 0.055) / 1.055, 2.4); };
  return 0.2126 * f(r) + 0.7152 * f(g) + 0.0722 * f(b);
}
function ratio(a, b) {
  const [hi, lo] = [luminance(a), luminance(b)].sort((x, y) => y - x);
  return (hi + 0.05) / (lo + 0.05);
}
for (const vp of VIEWPORTS) {
  for (const scheme of ['light', 'dark']) {
    test(`NMU browser ${vp.name} ${scheme}`, async ({ browser }) => {
      const ctx = await browser.newContext({
        viewport: { width: vp.width, height: vp.height },
        hasTouch: vp.hasTouch, colorScheme: scheme,
      });
      const page = await ctx.newPage();
      await page.goto(BASE_URL);
      const data = await page.evaluate(() => {
        const parse = (s) => {
          const m = s.match(/rgba?\(([^)]+)\)/); if (!m) return null;
          const p = m[1].split(',').map(Number);
          return { rgb: p.slice(0, 3), a: p.length > 3 ? p[3] : 1 };
        };
        const effectiveBg = (el) => {
          let node = el, layers = [];
          while (node) {
            const c = parse(getComputedStyle(node).backgroundColor);
            if (c && c.a > 0) layers.push(c);
            if (c && c.a === 1) break;
            node = node.parentElement;
          }
          let base = [255, 255, 255];
          for (const layer of layers.reverse()) {
            base = layer.rgb.map((v, i) => v * layer.a + base[i] * (1 - layer.a));
          }
          return base;
        };
        const els = [...document.querySelectorAll('a,button,input,select,textarea,[role="button"]')]
          .filter((el) => el.getClientRects().length);
        return {
          meta: document.querySelector('meta[name="viewport"]')?.content || '',
          items: els.map((el) => {
            const r = el.getBoundingClientRect(), cs = getComputedStyle(el);
            const fg = parse(cs.color), bg = effectiveBg(el);
            const fgRgb = fg ? fg.rgb.map((v, i) => v * fg.a + bg[i] * (1 - fg.a)) : bg;
            const durations = cs.transitionDuration.split(',').map((d) => parseFloat(d) * (d.includes('ms') ? 1 : 1000));
            const delays = cs.transitionDelay.split(',').map((d) => parseFloat(d) * (d.includes('ms') ? 1 : 1000));
            return {
              tag: el.tagName, type: el.getAttribute('type') || '',
              name: (el.getAttribute('aria-label') || el.innerText || el.value || '').trim(),
              w: r.width, h: r.height, fg: fgRgb, bg,
              fontSize: parseFloat(cs.fontSize),
              motionMs: Math.max(0, ...durations.map((d, i) => d + (delays[i] || 0))),
            };
          }),
        };
      });
      expect(data.meta, 'NMU-023 viewport-fit').toContain('viewport-fit=cover');
      for (const it of data.items) {
        expect(Math.min(it.w, it.h), `NMU target ${it.tag} ${it.name}`).toBeGreaterThanOrEqual(
          vp.hasTouch ? 44 : (it.tag === 'BUTTON' ? 32 : 24));
        if (it.name) expect(ratio(it.fg, it.bg), `NMU-003 ${it.name}`).toBeGreaterThanOrEqual(4.5);
        expect(it.motionMs, `NMU-007 ${it.name}`).toBeLessThanOrEqual(300);
        if (vp.hasTouch && it.tag === 'INPUT') expect(it.fontSize, 'NMU-004').toBeGreaterThanOrEqual(16);
        if (it.tag === 'BUTTON') expect(it.name, 'NMU-044 icon-only name').not.toBe('');
      }
      await ctx.close();
    });
  }
}
```

Static specifications ([targets](targets.md), [contrast](contrast.md),
[motion](motion.md)) prove only what their text reads: tokens, rules,
declared values. They do not prove rendered size, composited contrast,
real duration, focus visibility, or finger behaviour. Browser
specification proves rendered measures at the two viewports above; it
does not prove installed-app safe areas, real finger taps, or human
perception. Those stay human retest.

## Fixture run, recorded

Run 2026-12-18, Node v24.22.1, Playwright 1.66.1, Chromium, fictional
fixtures from [fixtures/README.md](fixtures/README.md), viewports
390 × 844 touch and 1280 × 800 pointer, light and dark.

| Fixture | Result |
|---|---|
| Compliant | Pass |
| NMU-001 variant | Fail, target 43 px touch |
| NMU-003 variant | Fail, contrast 4.48:1 |
| NMU-004 variant | Fail, input 15 px touch |
| NMU-007 variant | Fail, transition 301 ms |
| NMU-023 variant | Fail, viewport-fit absent |
| NMU-042 variant | Fail, primary target 31 px pointer |
| NMU-044 variant | Fail, icon button name empty |
