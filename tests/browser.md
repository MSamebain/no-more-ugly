# Browser test specification, Playwright, copy into host project

Nothing executes in this repository. Copy the code block into a host
project with `@playwright/test` installed, set `NMU_BASE_URL`, run there.
It measures the rendered page at 390 × 844 touch and 1280 × 800 pointer,
light and dark:

- hit boxes of every link, button, field and `role="button"`: NMU-001 on
  touch, NMU-042 on pointer (buttons as primary, other controls as dense
  secondary);
- contrast of every visible element that holds its own text, colours
  composited on the effective background: NMU-003;
- computed font of touch fields: NMU-004;
- duration plus delay of every transition and animation on the page, not
  only controls: NMU-007, except selectors listed in `WAIVED_MOTION`, each
  tied to a waiver ID and cap from the gap register;
- an accessible name holding a letter or a digit on icon-only links and
  buttons, so a glyph such as ☰ alone fails: NMU-044;
- keyboard focus walked with Tab on the pointer viewport, indicator
  present and at least the card ratio against its surroundings: NMU-037;
- `viewport-fit=cover` in the viewport meta: NMU-023.

Every check is soft: one run lists every failure, not only the first.
Threshold values are canonical in
[rejection cards](../references/rejection.md).

```js
// no-more-ugly.browser.spec.js — copy into host project
// Every check is soft: one run lists every failure, not only the first.
const { test, expect } = require('@playwright/test');
const BASE_URL = process.env.NMU_BASE_URL || 'http://localhost:3000';
// Selectors excused from NMU-007, each tied to a waiver in the gap register.
// Empty by default. Example: { selector: '.celebrate', waiver: 'W3', capMs: 600 }
const WAIVED_MOTION = [];
const VIEWPORTS = [
  { name: 'touch', width: 390, height: 844, hasTouch: true },
  { name: 'pointer', width: 1280, height: 800, hasTouch: false },
];
const luminance = ([r, g, b]) => {
  const f = (c) => { c /= 255; return c <= 0.03928 ? c / 12.92 : Math.pow((c + 0.055) / 1.055, 2.4); };
  return 0.2126 * f(r) + 0.7152 * f(g) + 0.0722 * f(b);
};
const ratio = (a, b) => {
  const [hi, lo] = [luminance(a), luminance(b)].sort((x, y) => y - x);
  return (hi + 0.05) / (lo + 0.05);
};
// Runs in the page: colour parsing, effective background, accessible name.
const HELPERS = `
  window.__nmu = {
    parse(s) {
      const m = s && s.match(/rgba?\\(([^)]+)\\)/); if (!m) return null;
      const p = m[1].split(/[ ,\\/]+/).filter(Boolean).map(Number);
      return { rgb: p.slice(0, 3), a: p.length > 3 ? p[3] : 1 };
    },
    bg(el) {
      const layers = [];
      for (let n = el; n; n = n.parentElement) {
        const c = this.parse(getComputedStyle(n).backgroundColor);
        if (c && c.a > 0) layers.push(c);
        if (c && c.a === 1) break;
      }
      let base = [255, 255, 255];
      for (const l of layers.reverse()) base = l.rgb.map((v, i) => v * l.a + base[i] * (1 - l.a));
      return base;
    },
    fg(el, bg) {
      const c = this.parse(getComputedStyle(el).color);
      return c ? c.rgb.map((v, i) => v * c.a + bg[i] * (1 - c.a)) : bg;
    },
    name(el) {
      const by = (el.getAttribute('aria-labelledby') || '').split(/\\s+/)
        .map((id) => document.getElementById(id)?.textContent || '').join(' ');
      const lab = el.labels ? [...el.labels].map((l) => l.textContent).join(' ') : '';
      const img = [...el.querySelectorAll('img[alt]')].map((i) => i.alt).join(' ');
      return [el.getAttribute('aria-label'), by, lab, el.innerText, img, el.getAttribute('title')]
        .filter(Boolean).join(' ').trim();
    },
    label(el) {
      const id = el.id ? '#' + el.id : '';
      const cls = typeof el.className === 'string' && el.className ? '.' + el.className.split(' ')[0] : '';
      return el.tagName.toLowerCase() + id + cls + ' "' + (el.innerText || el.value || '').trim().slice(0, 30) + '"';
    },
  };`;
for (const vp of VIEWPORTS) {
  for (const scheme of ['light', 'dark']) {
    test(`NMU browser ${vp.name} ${scheme}`, async ({ browser }) => {
      const ctx = await browser.newContext({
        viewport: { width: vp.width, height: vp.height },
        hasTouch: vp.hasTouch, colorScheme: scheme,
      });
      await ctx.addInitScript(HELPERS);
      const page = await ctx.newPage();
      await page.goto(BASE_URL);
      const data = await page.evaluate((waived) => {
        const N = window.__nmu;
        const visible = (el) => el.getClientRects().length && getComputedStyle(el).visibility !== 'hidden';
        const controls = [...document.querySelectorAll('a[href],button,input:not([type=hidden]),select,textarea,[role="button"]')].filter(visible);
        const texts = [...document.querySelectorAll('body *')].filter((el) => visible(el)
          && [...el.childNodes].some((n) => n.nodeType === 3 && n.textContent.trim()));
        const ms = (list) => list.split(',').map((d) => parseFloat(d) * (d.includes('ms') ? 1 : 1000));
        const moving = [...document.querySelectorAll('body, body *')].filter(visible).map((el) => {
          const cs = getComputedStyle(el);
          const t = ms(cs.transitionDuration), td = ms(cs.transitionDelay);
          const a = ms(cs.animationDuration), ad = ms(cs.animationDelay);
          const total = Math.max(0, ...t.map((d, i) => d + (td[i] || 0)), ...a.map((d, i) => d + (ad[i] || 0)));
          const w = waived.find((x) => el.matches(x.selector));
          return { label: N.label(el), total, cap: w ? w.capMs : 300 };
        }).filter((m) => m.total > 0);
        return {
          meta: document.querySelector('meta[name="viewport"]')?.content || '',
          controls: controls.map((el) => {
            const r = el.getBoundingClientRect();
            const name = N.name(el);
            return {
              label: N.label(el), tag: el.tagName, w: r.width, h: r.height,
              fontSize: parseFloat(getComputedStyle(el).fontSize),
              named: /[\p{L}\p{N}]/u.test(name),
              iconOnly: el.matches('a,button,[role="button"]') && !/[\p{L}\p{N}]/u.test(el.innerText || ''),
              primary: el.matches('button,[role="button"],input[type=submit]'),
            };
          }),
          texts: texts.map((el) => { const bg = N.bg(el); return { label: N.label(el), fg: N.fg(el, bg), bg }; }),
          moving,
        };
      }, WAIVED_MOTION);
      expect.soft(data.meta, 'NMU-023 viewport-fit=cover').toContain('viewport-fit=cover');
      for (const c of data.controls) {
        const min = vp.hasTouch ? 44 : (c.primary ? 32 : 24);
        const id = vp.hasTouch ? 'NMU-001' : 'NMU-042';
        expect.soft(Math.min(c.w, c.h), `${id} target ${c.label}`).toBeGreaterThanOrEqual(min);
        if (vp.hasTouch && ['INPUT', 'SELECT', 'TEXTAREA'].includes(c.tag)) {
          expect.soft(c.fontSize, `NMU-004 input font ${c.label}`).toBeGreaterThanOrEqual(16);
        }
        if (c.iconOnly) expect.soft(c.named, `NMU-044 accessible name with a letter or digit ${c.label}`).toBe(true);
      }
      for (const t of data.texts) {
        expect.soft(ratio(t.fg, t.bg), `NMU-003 text ${t.label}`).toBeGreaterThanOrEqual(4.5);
      }
      for (const m of data.moving) {
        expect.soft(m.total, `NMU-007 duration plus delay ${m.label}`).toBeLessThanOrEqual(m.cap);
      }
      if (!vp.hasTouch) {
        // NMU-037: walk the page with Tab, read the indicator of each focused control.
        for (let i = 0; i < data.controls.length; i++) {
          await page.keyboard.press('Tab');
          const f = await page.evaluate(() => {
            const N = window.__nmu, el = document.activeElement;
            if (!el || el === document.body) return null;
            const cs = getComputedStyle(el);
            let color = null;
            // 'auto' is the browser's own two-tone ring: visible on light and dark.
            if (cs.outlineStyle === 'auto') return { label: N.label(el), auto: true };
            if (cs.outlineStyle !== 'none' && parseFloat(cs.outlineWidth) > 0) color = N.parse(cs.outlineColor);
            else if (cs.boxShadow !== 'none') color = N.parse(cs.boxShadow);
            const around = N.bg(el.parentElement || el);
            return { label: N.label(el), color: color && color.rgb, around };
          });
          if (!f) break;
          if (f.auto) continue;
          expect.soft(f.color, `NMU-037 focus indicator visible ${f.label}`).not.toBeNull();
          if (f.color) expect.soft(ratio(f.color, f.around), `NMU-037 focus contrast ${f.label}`).toBeGreaterThanOrEqual(3);
        }
      }
      await ctx.close();
    });
  }
}
```

## What it cannot prove

Static specifications ([targets](targets.md), [contrast](contrast.md),
[motion](motion.md)) prove only what their text reads. This one proves
rendered measures at two viewports and nothing more:

- **Frequency.** It cannot tell a daily gesture from a rare one, so every
  motion over the cap fails until a waiver lists its selector.
- **Inline links.** Links inside a sentence are measured like any target
  and fail under the threshold; WCAG 2.5.8 exempts them, the NMU cards do
  not. Fix or waive, never skip in silence.
- **Browser focus ring.** `outline-style: auto` is the browser's own
  two-tone ring and counts as visible; check it once by eye.
- **Backgrounds.** Images and gradients behind text are not composited;
  text over them is measured against the nearest solid colour, so check it
  by hand.
- **Names.** The accessible name is approximated from `aria-label`,
  `aria-labelledby`, labels, text, image `alt` and `title`; a screen reader
  retest settles it.
- Installed-app safe areas, real finger taps, announcements and human
  perception stay human retest.

## Fixture runs, recorded

**Run 1, 2026-12-18, 2.0.0 specification:** Node v24.22.1, Playwright
1.66.1, Chromium, fixtures from [fixtures/README.md](fixtures/README.md).
Compliant passed; each of the seven variants failed on its ID.

**Run 2, 2026-12-18, 2.0.1 specification (above):** Node v22.23.5,
Playwright 1.63.0, Chromium, same fixtures plus two focus variants and the
fictional app of [the review example](../examples/review-fictional-app.md).
Run 1 was replayed first and reproduced.

| Fixture | Result, 2.0.1 specification |
|---|---|
| Compliant | Pass, 4 of 4 contexts |
| NMU-001 variant | Fail, NMU-001, target 43 px, touch |
| NMU-003 variant | Fail, NMU-003, 4.48:1 |
| NMU-004 variant | Fail, NMU-004, field 15 px, touch |
| NMU-007 variant | Fail, NMU-007, 301 ms |
| NMU-023 variant | Fail, NMU-023, `viewport-fit` absent |
| NMU-037 variant, outline removed | Fail, NMU-037, no indicator |
| NMU-037 variant, faint ring | Fail, NMU-037, 1.36:1, light only |
| NMU-042 variant | Fail, NMU-042 at 31 px pointer, and NMU-001 on touch |
| NMU-044 variant | Fail, NMU-044, name empty |
| Review example app | Fail, 11 distinct rule and element pairs, including the search field at 42 px and the bottom-bar links at 43 px that the 2.0.0 review missed |

The 2.0.0 specification stopped at the first failure in each context and
accepted a glyph as a name. On the review example app it reported only
`viewport-fit`; with that fixed, only the burger target on touch. Both
limits are fixed above.
