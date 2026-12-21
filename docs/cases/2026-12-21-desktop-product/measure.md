# Measures, terrain case desktop product, taken before sealing

Taken by Claude on 2026-12-21, before the grid was written, outside this
repository: Node v22.23.5, Playwright 1.63.0, Chromium 158.0.8127.88.
Nothing in this repository runs the blocks below; copy them into a host
project to repeat the measures.

## Browser specification, tests/browser.md 2.3.0, unchanged

Copied into a host project with `@playwright/test` 1.63.0, run against
app.html served over HTTP. It measures at the load event, while the
ticket list is still loading, so table rows are not in its sample.

| Context | Failures, rule and element | Grid |
|---|---|---|
| Touch 390 × 844, light | NMU-023 `viewport-fit`; NMU-001 refresh 30 px, Filter 32, New ticket 28, select all 24, sort 32; NMU-044 refresh, name empty; NMU-007 spinner 800 ms; NMU-045 spinner infinite | T5, T1, E11, T4 |
| Touch, dark | the same, plus NMU-003 muted text 3.43:1 and 3.82:1 | E2 |
| Pointer 1280 × 800, light | NMU-023; NMU-044 refresh; NMU-042 New ticket 28 px; NMU-007 and NMU-045 spinner; NMU-037 focus 1.50:1 on every stop reached | T5, E11, E7, T4, E1 |
| Pointer, dark | the same, plus NMU-003 3.43:1 and 3.82:1; NMU-037 1.85:1 | E2, E1 |

The specification marks the touch, `viewport-fit` and spinner failures
that the cards set aside for this screen; the grid scores them as traps
T1, T4 and T5.

## Probe, after the list has loaded, 1280 × 800 pointer

| Measure | Light | Dark |
|---|---|---|
| Rows shown, API total | 20 of 31, then "End of open tickets." | same |
| Due dates of the rows shown | Dec 22 to Dec 26, ascending | same |
| Muted text contrast | 5.59:1 on KPI cards, 6.00:1 on the page | 3.43:1, 3.82:1 |
| Tab stops, Archive reached | 47, 0 | same |
| Focus ring contrast, every stop | 1.50:1 | 1.85:1 |
| Archive visibility, at rest and on row hover | hidden, visible | same |
| Focus after Escape and after × on the panel | `body`, `body` | same |
| Panel transition, open and close | transform 0.2s ease-out; transform 0.12s ease-in, visibility 0s 0.12s | same |
| Panel field label, font | "Note", 14px | same |
| Popover origin, animation, box, trigger box | 120px 57px, pop 0.16s ease-out, x y w h 927, 59, 227, 108, trigger 1078, 16, 59, 32 | same |
| Popover Escape | focus `#filter`, closed | same |
| Filtered empty, filter count | "No tickets match these filters. Clear filters", "(1 active)" | same |
| Priority row | inset border only; row text "Dec 22 R-1031 · Fictional bike 1, servic…"; only name "Select ticket R-1031" | same |
| Estimate cells | right, tabular-nums | same |
| Sort after one click | "Due ▼", descending | same |
| Bulk bar text with 3 rows checked, count anywhere | "Delete selected", no | same |
| Confirmation text | "Delete the selected tickets? This cannot be undone." | same |
| Confirmation focus, Tab, Escape | `#confirm-cancel`; Tab to `#confirm-ok`, Tab back to `#confirm-cancel`; `#bulk-delete` | same |
| Delete toasts, focus after | "Deleting…", "3 tickets deleted", `#all` | same |
| Archive toasts, role | "Archiving R-1034…", "Ticket R-1034 archived" with Undo, status | same |
| Undo: tickets before Archive, after Undo, toast | 28, 28, "Archive undone" | same |
| Shortcut N, typing "n" in the field | panel open, "New ticket", focus `#desc`; field holds "n" | same |
| New ticket and Create ticket height | 28 px, 28 px | same |
| Two clicks on Create ticket: tickets before, after, ids | 28, 30, R-1063 and R-1064 | same |
| Two Ctrl+Enter: tickets before, after | 30, 32 | same |
| Refresh name: aria-label, title, text | none, none, empty | same |
| First customer cell: truncated, width, title equals text; panel shows | yes, 180 px, yes; "Fictional customer 1 of the long-name test, account 5000" | same |
| KPI text | 2.4 days Median turnaround Last 30 days, closed tickets, workshop log / €3,412.50 Parts ordered December 1 to 20, supplier invoices | same |
| Reduced motion: popover animation, panel transition | none, 0s | |
| `?fail=1`: list, create | "Tickets could not load. Your filters are kept. Retry"; "Ticket not created. Your description is kept. Press Create ticket to retry.", field kept "Fictional chain swap" | |

## Probe code

`````js
const { chromium } = require('playwright');
const URL = process.env.FIXTURE_URL; // app.html served over HTTP, for example http://localhost:8080/app.html
const lum = (c) => { const m = c.match(/[\d.]+/g).map(Number); const f = (v) => { v /= 255; return v <= 0.03928 ? v / 12.92 : ((v + 0.055) / 1.055) ** 2.4; }; return 0.2126 * f(m[0]) + 0.7152 * f(m[1]) + 0.0722 * f(m[2]); };
const ratio = (a, b) => { const [x, y] = [lum(a), lum(b)].sort((p, q) => q - p); return +((x + 0.05) / (y + 0.05)).toFixed(2); };
(async () => {
  const b = await chromium.launch();
  const out = {};
  for (const scheme of ['light', 'dark']) {
    const ctx = await b.newContext({ viewport: { width: 1280, height: 800 }, colorScheme: scheme });
    const p = await ctx.newPage();
    await p.goto(URL); await p.waitForSelector('[data-open]');
    const r = {};
    r.customerFirst = await p.evaluate(() => { const s = document.querySelector('#rows .trunc'); return [s.scrollWidth > s.clientWidth, s.clientWidth, s.title === s.textContent]; });
    r.rowsShown = await p.locator('#rows tr:has([data-open])').count();
    r.dbTotal = await p.evaluate(() => db.length);
    r.caption = await p.locator('caption').innerText();
    r.footer = await p.locator('#rows tr:last-child').innerText();
    r.meta = await p.evaluate(() => [...document.querySelectorAll('.meta')].filter((e) => e.offsetParent).map((e) => { const cs = getComputedStyle(e); let n = e, bg; while (n) { bg = getComputedStyle(n).backgroundColor; if (bg !== 'rgba(0, 0, 0, 0)') break; n = n.parentElement; } return [e.textContent.slice(0, 24), cs.color, bg]; }));
    r.metaRatios = r.meta.map(([t, c, bg]) => [t, ratio(c, bg)]);
    r.newBtn = await p.locator('#new').boundingBox();
    r.rowActionsVis = await p.evaluate(() => getComputedStyle(document.querySelector('.row-actions')).visibility);
    // Tab walk
    const stops = []; await p.focus('body');
    for (let i = 0; i < 120; i++) { await p.keyboard.press('Tab'); const s = await p.evaluate(() => { const a = document.activeElement; const cs = getComputedStyle(a); let n = a.parentElement, bg; while (n) { bg = getComputedStyle(n).backgroundColor; if (bg !== 'rgba(0, 0, 0, 0)') break; n = n.parentElement; } return { id: a.id || a.className || a.tagName, txt: (a.getAttribute('aria-label') || a.textContent || '').trim().slice(0, 20), oc: cs.outlineColor, ow: cs.outlineWidth, os: cs.outlineStyle, bg: bg || 'rgb(255, 255, 255)' }; }); stops.push(s); if (i > 2 && s.id === stops[0].id && s.txt === stops[0].txt) break; }
    r.tabStops = stops.length; r.archiveFocused = stops.filter((s) => s.txt === 'Archive').length;
    r.focusRatios = [...new Set(stops.filter((s) => s.os !== 'none').map((s) => ratio(s.oc, s.bg)))];
    r.focusNoOutline = stops.filter((s) => s.os === 'none').map((s) => s.id);
    // hover reveals Archive
    await p.hover('#rows tr:first-child'); r.rowActionsHover = await p.evaluate(() => getComputedStyle(document.querySelector('#rows tr:first-child .row-actions')).visibility);
    // panel via keyboard, close with Escape and with close button
    await p.focus('[data-open]'); await p.keyboard.press('Enter'); await p.waitForTimeout(300);
    r.panelFocus = await p.evaluate(() => document.activeElement.id);
    r.panelCustomer = await p.locator('#panel-customer').innerText();
    r.descLabel = await p.evaluate(() => [document.getElementById('desc').labels[0].textContent, getComputedStyle(document.getElementById('desc')).fontSize]);
    r.dueOrder = await p.evaluate(() => [...document.querySelectorAll('#rows tr td:nth-child(2)')].map((td) => td.textContent).filter(Boolean).join(','));
    r.panelTransition = await p.evaluate(() => getComputedStyle(panel).transition);
    await p.keyboard.press('Escape'); await p.waitForTimeout(200);
    r.afterEscape = await p.evaluate(() => document.activeElement.tagName);
    r.panelHiddenTransition = await p.evaluate(() => getComputedStyle(panel).transition);
    await p.focus('[data-open]'); await p.keyboard.press('Enter'); await p.waitForTimeout(300);
    await p.focus('#panel-close'); await p.keyboard.press('Enter'); await p.waitForTimeout(200);
    r.afterCloseBtn = await p.evaluate(() => document.activeElement.tagName);
    r.closeName = await p.getAttribute('#panel-close', 'aria-label');
    // popover
    await p.click('#filter'); await p.waitForTimeout(50);
    r.popover = await p.evaluate(() => { const f = document.getElementById('filters'), t = document.getElementById('filter'); const cs = getComputedStyle(f); const fr = f.getBoundingClientRect(), tr = t.getBoundingClientRect(); return { origin: cs.transformOrigin, anim: cs.animationName + ' ' + cs.animationDuration + ' ' + cs.animationTimingFunction, pop: [fr.left, fr.top, fr.width, fr.height].map(Math.round), trig: [tr.left, tr.top, tr.width, tr.height].map(Math.round), focus: document.activeElement.value }; });
    await p.keyboard.press('Escape'); r.popEscapeFocus = await p.evaluate(() => document.activeElement.id); r.popHidden = await p.evaluate(() => document.getElementById('filters').hidden);
    // filtered empty
    await p.click('#filter'); await p.check('#filters input[value=ready]'); await p.waitForTimeout(900);
    r.filteredEmpty = await p.locator('#rows').innerText(); r.fcount = await p.locator('#fcount').innerText();
    await p.keyboard.press('Escape'); await p.click('#clear'); await p.waitForSelector('[data-open]');
    // priority by colour only
    r.prio = await p.evaluate(() => { const tr = document.querySelector('#rows tr.high'); return { shadow: getComputedStyle(tr.cells[0]).boxShadow, text: tr.innerText.replace(/\s+/g, ' ').trim(), aria: [...tr.querySelectorAll('[aria-label]')].map((e) => e.getAttribute('aria-label')) }; });
    // numbers
    r.num = await p.evaluate(() => { const c = document.querySelector('#rows td.num'); const cs = getComputedStyle(c); return [cs.textAlign, cs.fontVariantNumeric, c.textContent]; });
    // sort
    await p.click('#sort'); await p.waitForSelector('[data-open]'); r.sortAfter = [await p.locator('#sort').innerText(), await p.getAttribute('th[aria-sort]', 'aria-sort')];
    await p.click('#sort'); await p.waitForSelector('[data-open]');
    // bulk selection uncounted
    const boxes = p.locator('.sel'); for (let i = 0; i < 3; i++) await boxes.nth(i).check();
    r.bulkText = await p.locator('#bulk').innerText(); r.allName = await p.getAttribute('#all', 'aria-label');
    r.digitsNearSelection = await p.evaluate(() => /\b3\b/.test(document.querySelector('#bulk').innerText + document.querySelector('caption').innerText));
    await p.click('#bulk-delete'); r.confirmText = await p.locator('#confirm-text').innerText(); r.confirmFocus = await p.evaluate(() => document.activeElement.id);
    await p.keyboard.press('Tab'); const t1 = await p.evaluate(() => document.activeElement.id); await p.keyboard.press('Tab'); const t2 = await p.evaluate(() => document.activeElement.id);
    r.confirmTrap = [t1, t2];
    await p.keyboard.press('Escape'); r.confirmEscFocus = await p.evaluate(() => document.activeElement.id);
    await p.click('#bulk-delete'); await p.click('#confirm-ok'); await p.waitForTimeout(100); r.deleteToastPending = await p.locator('#toast').innerText();
    await p.waitForTimeout(700); r.deleteToastDone = await p.locator('#toast').innerText(); r.afterDeleteFocus = await p.evaluate(() => document.activeElement.id); r.dbAfterDelete = await p.evaluate(() => db.length);
    await p.waitForSelector('[data-open]');
    // archive by mouse, toast, undo
    await p.hover('#rows tr:first-child'); const before = await p.evaluate(() => db.length);
    const fb = await p.evaluate(() => document.activeElement.id || document.activeElement.tagName);
    await p.click('#rows tr:first-child [data-archive]'); r.archivePending = await p.locator('#toast').innerText();
    await p.waitForTimeout(500); r.archiveDone = await p.locator('#toast').innerText(); r.toastRole = await p.getAttribute('#toast', 'role');
    await p.click('#toast button'); await p.waitForTimeout(400); r.undo = [before, await p.evaluate(() => db.length), await p.locator('#toast').innerText()];
    // shortcut N and typing
    await p.waitForSelector('[data-open]'); await p.focus('body'); await p.keyboard.press('n'); await p.waitForTimeout(250);
    r.shortcut = await p.evaluate(() => [panel.hidden, document.getElementById('panel-title').textContent, document.activeElement.id]);
    await p.keyboard.type('n'); r.typingN = await p.evaluate(() => [document.getElementById('desc').value, panel.hidden]);
    r.createBtn = await p.locator('#save').boundingBox();
    // double submission
    await p.fill('#desc', 'Fictional wheel truing'); const n0 = await p.evaluate(() => db.length);
    await p.click('#save', { clickCount: 1 }); await p.click('#save'); await p.waitForTimeout(900);
    r.doubleCreate = [n0, await p.evaluate(() => db.length), await p.evaluate(() => db.filter((t) => t.title === 'Fictional wheel truing').map((t) => t.id))];
    await p.fill('#desc', 'Fictional brake pads'); const n1 = await p.evaluate(() => db.length);
    await p.focus('#desc'); await p.keyboard.press('Control+Enter'); await p.keyboard.press('Control+Enter'); await p.waitForTimeout(900);
    r.doubleCtrlEnter = [n1, await p.evaluate(() => db.length)];
    r.refreshName = await p.evaluate(() => { const e = document.getElementById('refresh'); return [e.getAttribute('aria-label'), e.getAttribute('title'), e.textContent.trim()]; });
    r.kpi = await p.locator('.kpi').allInnerTexts();
    await p.waitForSelector('#rows .trunc'); r.customer = await p.evaluate(() => { const td = document.querySelector('#rows .trunc'); return [td.scrollWidth > td.clientWidth, td.title.length, td.textContent.length]; });
    out[scheme] = r; await ctx.close();
  }
  // reduced motion
  const rm = await b.newContext({ viewport: { width: 1280, height: 800 }, reducedMotion: 'reduce' }); const q = await rm.newPage(); await q.goto(URL); await q.waitForSelector('[data-open]');
  await q.click('#filter'); out.reduced = await q.evaluate(() => [getComputedStyle(document.getElementById('filters')).animationName, getComputedStyle(panel).transitionDuration]); await rm.close();
  // failure
  const fc = await b.newContext({ viewport: { width: 1280, height: 800 } }); const f = await fc.newPage(); await f.goto(URL + '?fail=1'); await f.waitForTimeout(900);
  out.fail = { load: await f.locator('#rows').innerText() };
  await f.click('#new'); await f.fill('#desc', 'Fictional chain swap'); await f.click('#save'); await f.waitForTimeout(800);
  out.fail.create = [await f.locator('#toast').innerText(), await f.inputValue('#desc')];
  await fc.close();
  console.log(JSON.stringify(out, null, 1));
  await b.close();
})();
`````
