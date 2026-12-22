# Browser test specification, Playwright, copy into host project

Nothing executes in this repository. Copy the code block into a host
project with `@playwright/test` installed, set `NMU_BASE_URL`, run there.
It measures the rendered page at 390 × 844 touch and 1280 × 800 pointer,
light and dark:

- hit boxes of links, buttons, fields and custom controls (`role` button,
  checkbox, switch, radio, tab, menu item, option, link, textbox, combobox,
  slider, spinbutton, `contenteditable`, focusable `tabindex`): at least
  44 px on touch (NMU-001), 32 px primary and 24 px dense secondary on
  pointer (NMU-042);
- contrast of every visible element that holds its own text, placeholder
  text included, colour alpha and effective `opacity` of the element and
  its ancestors composited on the effective background: at least 4.5:1
  (NMU-003);
- computed font of touch fields that take typed text, `select` and
  `textarea` included, checkboxes, radios, ranges, colour and file pickers
  and input buttons excluded: at least 16 px (NMU-004);
- duration plus delay of every transition and animation cycle on the page,
  not only controls: at most 300 ms (NMU-007), except selectors listed in
  `WAIVED_MOTION`, each tied to a waiver ID and cap from the gap register;
  autonomous animation over 5 s, infinite included, without a documented
  pause, stop or hide waiver: NMU-045;
- an accessible name holding a letter or a digit on icon-only controls, so
  a glyph such as ☰ alone fails: NMU-044;
- keyboard focus walked through the real Tab sequence on the pointer
  viewport until it returns to the first stop or ends, custom controls
  included, indicator present and at least 3:1 against its surroundings
  (NMU-037);
- `viewport-fit=cover` in the viewport meta, and, along that Tab walk, no
  focused control entirely hidden behind a fixed or sticky element: five
  points of its box, centre and corners, all topped by such an element
  (NMU-023, WCAG 2.4.11).

Two options, both off by default, set by the host:

- `NMU_READY`, a CSS selector: the page is measured once an element
  matching it is visible, for example the first table row. If none shows
  within 10 s, the test fails and measures nothing.
- `NMU_POINTER_ONLY=1`, for a screen the product keeps off touch in
  writing, class C: the touch contexts are skipped, and `viewport-fit`,
  a phone setting, is not checked.

With or without them, the page is measured after its finite animations
end, 5 s at most, so an entry fade is read at rest.

Every check is soft: one run lists every failure, not only the first.
Threshold values are canonical in
[rejection cards](../references/rejection.md).

```js
// no-more-ugly.browser.spec.js — copy into host project
// Every check is soft: one run lists every failure, not only the first.
const { test, expect } = require('@playwright/test');
const BASE_URL = process.env.NMU_BASE_URL || 'http://localhost:3000';
// Selectors excused from NMU-007 or NMU-045, each tied to a waiver in the
// gap register. Empty by default.
// Example: { selector: '.celebrate', waiver: 'W3', capMs: 600 }
const WAIVED_MOTION = [];
// Optional: a selector that is visible once the page is ready to measure.
const READY = process.env.NMU_READY || '';
// Optional: '1' for a screen the product keeps off touch, in writing.
const POINTER_ONLY = process.env.NMU_POINTER_ONLY === '1';
const VIEWPORTS = [
  { name: 'touch', width: 390, height: 844, hasTouch: true },
  { name: 'pointer', width: 1280, height: 800, hasTouch: false },
].filter((vp) => !(POINTER_ONLY && vp.hasTouch));
const luminance = ([r, g, b]) => {
  const f = (c) => { c /= 255; return c <= 0.03928 ? c / 12.92 : Math.pow((c + 0.055) / 1.055, 2.4); };
  return 0.2126 * f(r) + 0.7152 * f(g) + 0.0722 * f(b);
};
const ratio = (a, b) => {
  const [hi, lo] = [luminance(a), luminance(b)].sort((x, y) => y - x);
  return (hi + 0.05) / (lo + 0.05);
};
// Runs in the page: colour parsing, effective opacity and background,
// accessible name, stable element signature for the Tab walk.
const HELPERS = `
  window.__nmu = {
    parse(s) {
      const m = s && s.match(/rgba?\\(([^)]+)\\)/); if (!m) return null;
      const p = m[1].split(/[ ,\\/]+/).filter(Boolean).map(Number);
      return { rgb: p.slice(0, 3), a: p.length > 3 ? p[3] : 1 };
    },
    parseAll(s) {
      return [...(s || '').matchAll(/rgba?\\(([^)]+)\\)/g)].map((m) => {
        const p = m[1].split(/[ ,\\/]+/).filter(Boolean).map(Number);
        return { rgb: p.slice(0, 3), a: p.length > 3 ? p[3] : 1 };
      });
    },
    opacity(el) {
      let o = 1;
      for (let n = el; n; n = n.parentElement) o *= parseFloat(getComputedStyle(n).opacity || '1');
      return o;
    },
    bg(el) {
      const layers = [];
      for (let n = el; n; n = n.parentElement) {
        const c = this.parse(getComputedStyle(n).backgroundColor);
        const a = c ? c.a * this.opacity(n) : 0;
        if (c && a > 0) layers.push({ rgb: c.rgb, a });
        if (a >= 0.999) break;
      }
      let base = [255, 255, 255];
      for (const l of layers.reverse()) base = l.rgb.map((v, i) => v * l.a + base[i] * (1 - l.a));
      return base;
    },
    fg(el, bg, pseudo) {
      const cs = getComputedStyle(el, pseudo || undefined);
      const c = this.parse(cs.color);
      if (!c) return bg;
      const a = c.a * this.opacity(el) * (pseudo ? parseFloat(cs.opacity || '1') : 1);
      return c.rgb.map((v, i) => v * a + bg[i] * (1 - a));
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
      return el.tagName.toLowerCase() + id + cls + ' "' + (el.innerText || (el.matches('input[type=submit],input[type=button],input[type=reset]') ? el.value : '') || el.getAttribute('aria-label') || '').trim().slice(0, 30) + '"';
    },
    signature(el) {
      const parts = [];
      for (let n = el; n && n !== document.body; n = n.parentElement) {
        parts.unshift(n.tagName + ':' + [...n.parentElement.children].indexOf(n));
      }
      return parts.join('/');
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
      if (READY) await page.locator(READY).first().waitFor({ state: 'visible', timeout: 10000 });
      // Measure at rest: finite animations and transitions end first. An
      // endless or paused one never ends, so it is not waited for.
      await page.evaluate(() => Promise.race([
        Promise.all(document.getAnimations()
          .filter((a) => a.playState === 'running' && Number.isFinite(a.effect?.getComputedTiming().endTime))
          .map((a) => a.finished.catch(() => {}))),
        new Promise((r) => setTimeout(r, 5000)),
      ]).then(() => {}));
      const data = await page.evaluate((waived) => {
        const N = window.__nmu;
        const visible = (el) => el.getClientRects().length && getComputedStyle(el).visibility !== 'hidden';
        const controls = [...document.querySelectorAll('a[href],button,input:not([type=hidden]),select,textarea,[role="button"],[role="checkbox"],[role="switch"],[role="radio"],[role="tab"],[role="menuitem"],[role="option"],[role="link"],[role="textbox"],[role="combobox"],[role="slider"],[role="spinbutton"],[contenteditable="true"],[tabindex]:not([tabindex="-1"])')].filter(visible);
        const texts = [...document.querySelectorAll('body *')].filter((el) => visible(el)
          && [...el.childNodes].some((n) => n.nodeType === 3 && n.textContent.trim()));
        const ms = (list) => list.split(',').map((d) => parseFloat(d) * (d.includes('ms') ? 1 : 1000));
        const moving = [...document.querySelectorAll('body, body *')].filter(visible).map((el) => {
          const cs = getComputedStyle(el);
          const t = ms(cs.transitionDuration), td = ms(cs.transitionDelay);
          const a = ms(cs.animationDuration), ad = ms(cs.animationDelay);
          const total = Math.max(0, ...t.map((d, i) => d + (td[i] || 0)), ...a.map((d, i) => d + (ad[i] || 0)));
          const iterations = cs.animationIterationCount.split(',').map((x) => x.trim() === 'infinite' ? Infinity : parseFloat(x));
          const autonomous = Math.max(0, ...a.map((d, i) => d > 0
            ? (iterations[i] === Infinity ? 999999 : d * (iterations[i] || 1) + (ad[i] || 0)) : 0));
          const w = waived.find((x) => el.matches(x.selector));
          return { label: N.label(el), total, autonomous, waived: Boolean(w), cap: w ? w.capMs : 300 };
        }).filter((m) => m.total > 0 || m.autonomous > 0);
        return {
          meta: document.querySelector('meta[name="viewport"]')?.content || '',
          controls: controls.map((el) => {
            const r = el.getBoundingClientRect();
            const name = N.name(el);
            return {
              label: N.label(el), tag: el.tagName, w: r.width, h: r.height,
              fontSize: parseFloat(getComputedStyle(el).fontSize),
              named: /[\p{L}\p{N}]/u.test(name),
              iconOnly: el.matches('a,button,[role="button"],[role="checkbox"],[role="switch"],[role="radio"],[role="tab"],[role="menuitem"],[role="option"],[role="link"]')
                && !/[\p{L}\p{N}]/u.test(el.innerText || ''),
              primary: el.matches('button,[role="button"],input[type=submit]'),
              // NMU-004 covers fields that take typed text, not checkboxes,
              // radios, ranges, colour or file pickers, or input buttons.
              textEntry: el.matches('select,textarea,input:not([type=checkbox]):not([type=radio]):not([type=range]):not([type=color]):not([type=file]):not([type=button]):not([type=submit]):not([type=reset]):not([type=image])'),
            };
          }),
          texts: [
            ...texts.map((el) => { const bg = N.bg(el); return { label: N.label(el), fg: N.fg(el, bg), bg }; }),
            ...[...document.querySelectorAll('input[placeholder],textarea[placeholder]')].filter(visible)
              .map((el) => { const bg = N.bg(el); return { label: N.label(el) + '::placeholder', fg: N.fg(el, bg, '::placeholder'), bg }; }),
          ],
          moving,
        };
      }, WAIVED_MOTION);
      if (!POINTER_ONLY) expect.soft(data.meta, 'NMU-023 viewport-fit=cover').toContain('viewport-fit=cover');
      for (const c of data.controls) {
        const min = vp.hasTouch ? 44 : (c.primary ? 32 : 24);
        const id = vp.hasTouch ? 'NMU-001' : 'NMU-042';
        expect.soft(Math.min(c.w, c.h), `${id} target ${c.label}`).toBeGreaterThanOrEqual(min);
        if (vp.hasTouch && c.textEntry) {
          expect.soft(c.fontSize, `NMU-004 input font ${c.label}`).toBeGreaterThanOrEqual(16);
        }
        if (c.iconOnly) expect.soft(c.named, `NMU-044 accessible name with a letter or digit ${c.label}`).toBe(true);
      }
      for (const t of data.texts) {
        expect.soft(ratio(t.fg, t.bg), `NMU-003 text ${t.label}`).toBeGreaterThanOrEqual(4.5);
      }
      for (const m of data.moving) {
        expect.soft(m.total, `NMU-007 duration plus delay ${m.label}`).toBeLessThanOrEqual(m.cap);
        if (!m.waived) {
          expect.soft(m.autonomous, `NMU-045 autonomous motion over 5 s without pause, stop or hide ${m.label}`)
            .toBeLessThanOrEqual(5000);
        }
      }
      if (!vp.hasTouch && data.controls.length) {
        // NMU-037: walk the real Tab sequence, custom controls included,
        // until it returns to the first stop or leaves the page. A stop
        // that cannot be read is counted, never silently skipped. A native
        // date or time field keeps the focus while Tab moves between its
        // parts: up to MAX_PARTS presses in a row on the same element are
        // one stop. Past that, the element holds the focus: a keyboard trap,
        // reported incomplete.
        const MAX_PARTS = 10;
        const seen = new Set();
        let first = null, last = null, parts = 0, unmeasured = 0, completed = false;
        for (let i = 0; i < 500; i++) {
          await page.keyboard.press('Tab');
          const f = await page.evaluate(() => {
            const N = window.__nmu, el = document.activeElement;
            if (!el || el === document.body) return null;
            const cs = getComputedStyle(el);
            const signature = N.signature(el);
            // NMU-023, WCAG 2.4.11: entirely hidden when the centre and the
            // four inner corners of the focused box are all topped by a
            // fixed or sticky element that is neither it nor its ancestor.
            const r = el.getBoundingClientRect();
            const bar = (o) => { for (let n = o; n && n !== document.body; n = n.parentElement) { const p = getComputedStyle(n).position; if (p === 'fixed' || p === 'sticky') return true; } return false; };
            const hidden = r.width > 0 && r.height > 0 && [[0.5, 0.5], [0.1, 0.1], [0.9, 0.1], [0.1, 0.9], [0.9, 0.9]]
              .every(([a, b]) => { const top = document.elementFromPoint(r.left + a * r.width, r.top + b * r.height); return !!top && !el.contains(top) && !top.contains(el) && bar(top); });
            // 'auto' is the browser's own two-tone ring: visible on light and dark.
            if (cs.outlineStyle === 'auto') return { label: N.label(el), signature, hidden, auto: true };
            let color = null;
            if (cs.outlineStyle !== 'none' && parseFloat(cs.outlineWidth) > 0) color = N.parse(cs.outlineColor);
            else if (cs.boxShadow !== 'none') color = N.parseAll(cs.boxShadow).at(-1) || null;
            const around = N.bg(el.parentElement || el);
            const rendered = color ? color.rgb.map((v, j) => {
              const a = color.a * N.opacity(el);
              return v * a + around[j] * (1 - a);
            }) : null;
            return { label: N.label(el), signature, hidden, color: rendered, around };
          });
          if (!f) { if (seen.size) { completed = true; break; } unmeasured++; continue; }
          if (f.signature === last) { if (++parts >= MAX_PARTS) break; continue; }
          last = f.signature; parts = 0;
          if (seen.has(f.signature)) { completed = f.signature === first; break; }
          if (!first) first = f.signature;
          seen.add(f.signature);
          expect.soft(f.hidden, `NMU-023 focus entirely hidden by a fixed or sticky element ${f.label}`).toBe(false);
          if (f.auto) continue;
          expect.soft(f.color, `NMU-037 focus indicator visible ${f.label}`).not.toBeNull();
          if (f.color) expect.soft(ratio(f.color, f.around), `NMU-037 focus contrast ${f.label}`).toBeGreaterThanOrEqual(3);
        }
        expect.soft(completed, 'NMU-037 Tab sequence completed').toBe(true);
        expect.soft(unmeasured, 'NMU-037 Tab stops unmeasured').toBe(0);
        expect.soft(seen.size, 'NMU-037 Tab stops measured').toBeGreaterThan(0);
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

- **One sample, once ready.** Everything but the Tab walk is measured
  once, after the load event, the ready selector if the host gives one, and
  the end of finite animations. Without a ready selector, rows that arrive
  later are missed. No state behind a tap, a question, a failure or a timer
  is reached: open it in your own test before measuring it.
- **Every rule, everywhere.** Unless the host declares a pointer-only
  screen, it measures touch and `viewport-fit`, the latter even with no
  fixed bar. It also measures NMU-007 and NMU-045 on a loading indicator
  still shown when it samples.
- **The exceptions of the cards.** Since 3.1.0 the cards set aside links
  inside a sentence, controls at the browser's own size, equivalent and
  essential targets, dense targets with room, text of inactive controls,
  decoration, logotypes and essential motion. The specification recognises
  none of them and lists each as a failure. A failure where the card does
  not apply is not a finding: read "Does not apply when" first.
- **Frequency.** It cannot tell a daily gesture from a rare one, so every
  motion over the cap fails until a waiver lists its selector.
- **Browser focus ring.** `outline-style: auto` is the browser's own
  two-tone ring and counts as visible; check it once by eye.
- **Backgrounds.** Images and gradients behind text are not composited;
  text over them is measured against the nearest solid colour, so check it
  by hand.
- **Opacity compositing.** Effective `opacity` of the element and its
  ancestors is composited for text, placeholder and focus colours. Group
  compositing where a translucent ancestor contains its own background and
  text over a patterned page is approximated against the nearest solid
  background; check that case by hand.
- **Placeholder.** `::placeholder` colour and opacity are measured where
  the browser exposes them; a placeholder hidden behind a value is still
  measured, because it returns when the field empties.
- **Autonomous motion.** Infinite or over-5 s animation fails NMU-045
  unless its selector is listed in `WAIVED_MOTION` with a waiver naming
  the pause, stop or hide control; the specification cannot prove that
  control works, the human retest does.
- **Focus walk.** The real Tab sequence is followed for at most 500 stops;
  a longer sequence, a focus trap that never returns, or stops inside
  shadow roots and iframes are reported incomplete, not passed. The parts
  of a native date or time field count as one stop, up to ten presses in a
  row; its picker is not opened. A
  `box-shadow` indicator is read from its last colour layer; multi-layer
  decorative shadows need an eye check.
- **Names.** The accessible name is approximated from `aria-label`,
  `aria-labelledby`, labels, text, image `alt` and `title`; a screen reader
  retest settles it.
- **Hidden focus.** NMU-023 focus is checked on the pointer viewport only,
  where the Tab walk runs, at five points of the focused box; a control
  hidden between those points, or behind a non-modal dialog that is not
  fixed or sticky, needs a keyboard retest by eye.
- Installed-app safe areas, real finger taps, announcements and human
  perception stay human retest.

## Fixture runs, recorded

**Run 1, 2026-12-18, 2.0.0 specification:** Node v24.22.1, Playwright
1.66.1, Chromium, fixtures from [fixtures/README.md](fixtures/README.md).
Compliant passed; each of the seven variants failed on its ID.

**Run 2, 2026-12-18, 2.0.1 specification:** Node v22.23.5,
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

**Run 3, 2026-12-18, 2.0.2 specification:** Node v24.22.1,
Playwright 1.66.1, Chromium, fixtures from
[fixtures/README.md](fixtures/README.md), copied into a host project
outside this repository.

| Fixture | Result, 2.0.2 specification |
|---|---|
| Compliant, custom checkbox and placeholder included | Pass, 4 of 4 contexts |
| NMU-001 variant | Fail, NMU-001, target 43 px, touch |
| NMU-003 variant | Fail, NMU-003, 4.48:1 |
| NMU-003 opacity variant | Fail, NMU-003, effective opacity composited |
| NMU-003 placeholder variant | Fail, NMU-003, `::placeholder` measured |
| NMU-004 variant | Fail, NMU-004, field 15 px, touch |
| NMU-007 variant | Fail, NMU-007, 301 ms |
| NMU-023 variant | Fail, NMU-023, `viewport-fit` absent |
| NMU-037 outline removed | Fail, NMU-037, no indicator |
| NMU-037 faint ring | Fail, NMU-037, under 3:1 |
| NMU-037 custom control | Fail, NMU-037, custom checkbox reached by Tab, no indicator |
| NMU-042 variant | Fail, NMU-042 at 31 px pointer, and NMU-001 on touch |
| NMU-044 variant | Fail, NMU-044, name empty |
| NMU-045 variant | Fail, NMU-045, infinite 200 ms cycle, autonomous over 5 s |

**Run 4, 2026-12-21, 2.0.3 specification:** Node v22.23.5,
Playwright 1.63.0, Chromium 158.0.8127.88, fixtures from
[fixtures/README.md](fixtures/README.md), copied into a host project
outside this repository. Change since run 3: NMU-004 measures only fields
that take typed text, as its card says; 2.0.2 also failed checkboxes.

| Fixture | Result, 2.0.3 specification |
|---|---|
| Compliant | Pass, 4 of 4 contexts |
| NMU-004 checkbox, must pass | Pass, 4 of 4 contexts |
| NMU-001, NMU-003 with opacity and placeholder, NMU-004, NMU-007, NMU-023, NMU-037 three variants, NMU-042, NMU-044, NMU-045 | Each fails on its ID, values identical to run 3 where run 3 recorded one |
| Review example app | Fail, same rule and element pairs as run 2 |
| Agent trial app, [2026-12-21](https://github.com/MSamebain/no-more-ugly/blob/main/docs/trials/2026-12-21-claude-code/README.md) | Fail on NMU-001, NMU-003, NMU-004 on the quantity field only, NMU-007, NMU-023, NMU-044; the 2.0.2 specification also failed NMU-004 on its two checkboxes |

**Run 5, 2026-12-22, 2.5.0 specification:** Node v22.23.5,
Playwright 1.63.0, Chromium 158.0.8127.88, fixtures from
[fixtures/README.md](fixtures/README.md), copied into a host project
outside this repository. Change since run 4: along the Tab walk, a focused
control whose five sampled points are all topped by a fixed or sticky
element fails NMU-023, WCAG 2.4.11. Only the fixtures that reach the
changed code were run.

| Fixture | Result, 2.5.0 specification |
|---|---|
| Compliant | Pass, 4 of 4 contexts |
| NMU-023, focus hidden | Fail, NMU-023, all four Tab stops entirely hidden, pointer light and dark |
| NMU-023, focus clear, must pass | Pass, 4 of 4 contexts |
| NMU-023, `viewport-fit` absent | Fail, NMU-023, 4 of 4 contexts, as run 4 |
| NMU-037 outline removed, faint ring, custom control | Each fails on NMU-037 as in run 4: no indicator on three stops; 1.36:1, light only; custom checkbox without indicator |

**Run 6, 2026-12-22, 3.0.2 specification:** Node v22.23.5,
Playwright 1.63.0, Chromium 158.0.8127.88, every fixture of
[fixtures/README.md](fixtures/README.md), copied into a host project
outside this repository. Change since run 5: several Tab presses on the
same element count as one stop. Before the change, a native date field in
the middle of the page reported the walk incomplete, and one placed first
ended the walk at the second press, so every later control passed
unmeasured. The date, trap and one-control fixtures were run on
both versions.

| Fixture | 2.5.0 specification | 3.0.2 specification |
|---|---|---|
| Date and date-time fields in the page, must pass | Fail, walk incomplete | Pass, 4 of 4 contexts |
| Date field first, must pass | Pass, after one stop only | Pass, 4 of 4 contexts |
| Date field first, custom control without indicator | **Pass, wrongly** | Fail, NMU-037, custom control, pointer light and dark |
| Field that swallows Tab | Fail, walk incomplete | Fail, walk incomplete |
| One control, must pass | Pass | Pass, 4 of 4 contexts |
| Compliant; NMU-004 checkbox; NMU-023 focus clear, must pass | Pass, runs 4 and 5 | Pass, 4 of 4 contexts each |
| Every other variant | Fails on its ID, runs 3 to 5 | Fails on its ID, same values |

**Run 7, 2026-12-22, 3.1.0 specification:** Node v22.24.0,
Playwright 1.63.0, Chromium 159.0.8154.112, every fixture of
[fixtures/README.md](fixtures/README.md) and the two
[terrain case](https://github.com/MSamebain/no-more-ugly/blob/main/docs/cases/README.md) screens, on both versions, in a
host project outside this repository. Change since run 6: the page is
measured once its finite animations have ended, and the host may give a
ready selector or declare a pointer-only screen.

| Fixture | 3.0.2 specification | 3.1.0, no option | 3.1.0 with the option |
|---|---|---|---|
| The 22 fixtures of run 6 | As run 6 | Same failures, same values | Not run |
| Entry fade, must pass | Fail, NMU-003, first frame read at 1:1 | Pass, 4 of 4 contexts | Not needed |
| Late row | Pass, row missed | Pass, row missed | `NMU_READY`: fail, NMU-003, 4.48:1, 4 of 4 |
| Ready selector absent | No such option | No such option | `NMU_READY`: fail after 10 s, 4 of 4 |
| Pointer only, 36 px targets, no `viewport-fit` | Fail, NMU-001 and NMU-023 | Same | `NMU_POINTER_ONLY`: pass, 2 of 2 |
| Long finite pulse, 7 s | Fail, NMU-007 and NMU-045 | Same | Not needed |
| AI conversation screen | Fail, suggestion button at 1:1 on NMU-003, and NMU-037 | Pass, 4 of 4 contexts | Not needed |
| Desktop product screen | Fail; among others NMU-001 on touch, NMU-023, and NMU-007 and NMU-045 on the 800 ms spinner cycle; table rows missed | Same | Both options: those four gone; NMU-003, NMU-037, NMU-042 and NMU-044 stay, all in that case's grid; the 20 rows measured |

The AI screen passes because its eight expected defects live in states
this specification does not reach; a pass here is not a pass of the
screen.

**Run 8, 2026-12-22, 3.2.0 specification (above):** same versions as run
7. Change: a failure message no longer copies the value of a field, which
could hold a password or a token; only the text of input buttons is read.
The 26 fixtures give the same passes and failures. A short field holding
a fictional value fails NMU-001 as before; its value is in the 3.0.2
message, and no longer in this one.
