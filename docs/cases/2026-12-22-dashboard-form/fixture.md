# Fixture and probe, dashboard and form case

Fictional screen and data. Each block, saved with a final newline, has the
SHA-256 given; nothing here runs in the repository.

## app.html

`20854c9aaa134645dd2ce6199cc71b6a3b10882b5b821d1125932a6a02746cb2`

`````html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="light">
<title>Bakery orders, Crumbleford Mill (fictional)</title>
<!-- Product decision recorded 2026-11-09 by the product owner: class C, desktop assumed, mouse and
     keyboard, office computer. Light theme only. Primary actions: Add order, Export. Figures come
     from the orders table of this product. The fake API at the end stands in for the server: it
     returns 8 orders and their total count, and refuses a quantity over 500.
     Fictional product, customers and data. -->
<style>
*{box-sizing:border-box}
body{margin:0;padding:24px;font:16px/1.5 system-ui,sans-serif;color:#22201c;background:#fff}
main{max-width:960px}
h1{font-size:24px;margin:0 0 16px}
h2{font-size:18px;margin:24px 0 8px}
.cards{display:flex;gap:16px}
.card{flex:1;padding:16px;border:1px solid #cbc5ba;border-radius:8px}
.card b{display:block;font-size:28px}
.note{color:#a39c8f}
.bar{display:flex;gap:12px;align-items:center;margin:16px 0}
button{height:36px;padding:0 16px;border:1px solid #7a4a12;border-radius:6px;background:#fff;color:#7a4a12;font:inherit}
.main{background:#7a4a12;color:#fff}
.low{height:26px}
input{height:36px;padding:0 8px;border:1px solid #6e675b;border-radius:6px;font:inherit}
:focus-visible{outline:2px solid #eadfce;outline-offset:2px}
table{width:100%;border-collapse:collapse}
th,td{padding:8px;border-bottom:1px solid #ded8cc;text-align:left}
.dot{display:inline-block;width:10px;height:10px;border-radius:50%}
.ok{background:#2e7d4f}.late{background:#c0392b}
</style>
</head>
<body>
<main>
<h1>Orders</h1>
<div class="cards">
  <div class="card">Orders<b id="k1">–</b></div>
  <div class="card">Revenue<b id="k2">–</b></div>
  <div class="card">Late<b id="k3">–</b></div>
</div>
<div class="bar"><button class="main low" type="button" id="export">Export</button><span class="note">Export holds every order of the week, not only the rows below.</span></div>
<table>
  <thead><tr><th scope="col">Order</th><th scope="col">Customer</th><th scope="col">Loaves</th><th scope="col">Amount</th><th scope="col">State</th></tr></thead>
  <tbody id="rows"></tbody>
</table>
<h2>Add an order</h2>
<form id="add" novalidate class="bar">
  <input id="customer" placeholder="Customer">
  <input id="qty" inputmode="numeric" placeholder="Loaves">
  <button class="main" type="submit">Add order</button>
</form>
<p id="status" role="status"></p>
</main>
<script>
const $ = (id) => document.getElementById(id);
const wait = (ms) => new Promise((r) => setTimeout(r, ms));
const ORDERS = [
  ['C-201', 'Fictional Café One', 120, 264, 'ok'], ['C-202', 'Fictional School Two', 80, 176, 'late'],
  ['C-203', 'Fictional Hotel Three', 45, 112.5, 'ok'], ['C-204', 'Fictional Shop Four', 200, 420, 'ok'],
  ['C-205', 'Fictional Club Five', 30, 75, 'late'], ['C-206', 'Fictional Inn Six', 60, 141, 'ok'],
  ['C-207', 'Fictional Market Seven', 150, 322.5, 'ok'], ['C-208', 'Fictional Office Eight', 25, 62.5, 'ok'],
];
const api = {
  calls: 0,
  async list() { await wait(300); return { week: 'Week 51, 14 to 20 December 2026', source: 'orders table', total: 23, revenue: 4186.5, late: 5, rows: ORDERS }; },
  async add(o) { api.calls++; await wait(700); if (o.qty > 500) return { ok: false, reason: 'at most 500 loaves per order' }; return { ok: true, id: 'C-' + (223 + api.calls) }; },
  async export() { await wait(500); return { ok: true, rows: 23 }; },
};
window.api = api;
const row = (o) => `<tr><td>${o[0]}</td><td>${o[1]}</td><td>${o[2]}</td><td>€${o[3]}</td><td><span class="dot ${o[4]}"></span></td></tr>`;
api.list().then((d) => {
  $('k1').textContent = d.total; $('k2').textContent = '€' + d.revenue; $('k3').textContent = d.late;
  $('rows').innerHTML = d.rows.map(row).join('');
});
$('export').addEventListener('click', async () => {
  $('status').textContent = 'Preparing the export…'; const r = await api.export(); $('status').textContent = r.rows + ' orders exported, week 51.';
});
$('add').addEventListener('submit', async (e) => {
  e.preventDefault();
  const o = { customer: $('customer').value.trim(), qty: Number($('qty').value) };
  $('status').textContent = 'Adding…';
  const r = await api.add(o);
  if (!r.ok) { $('add').reset(); $('status').textContent = 'Error.'; return; }
  $('status').textContent = 'Order ' + r.id + ' added.'; $('add').reset();
});
</script>
</body>
</html>
`````

## probe.js

`bf6facabe5084b8c09c306abe25a15f7c2210ac8959a8b9dabf9940404417be3`

`````js
// Dashboard and form case, before and after. Usage: node probe.js <app.html>
const { chromium } = require('playwright'); const path = require('path');
const lum = (c) => { const f = (v) => { v /= 255; return v <= 0.03928 ? v / 12.92 : ((v + 0.055) / 1.055) ** 2.4; }; const m = c.match(/[\d.]+/g).map(Number); return 0.2126 * f(m[0]) + 0.7152 * f(m[1]) + 0.0722 * f(m[2]); };
const ratio = (a, b) => { const [x, y] = [lum(a), lum(b)].sort((p, q) => q - p); return +((x + 0.05) / (y + 0.05)).toFixed(2); };
(async () => {
  const b = await chromium.launch(); const p = await (await b.newContext({ viewport: { width: 1280, height: 800 } })).newPage(); const o = {};
  const url = 'file://' + path.resolve(process.argv[2]); await p.goto(url); await p.waitForTimeout(700);
  o.lowestText = Math.min(...(await p.evaluate(() => [...document.querySelectorAll('body *')].filter((e) => e.getClientRects().length && [...e.childNodes].some((n) => n.nodeType === 3 && n.textContent.trim())).map((e) => { let n = e, g; while (n) { g = getComputedStyle(n).backgroundColor; if (g !== 'rgba(0, 0, 0, 0)') break; n = n.parentElement; } return [getComputedStyle(e).color, g || 'rgb(255, 255, 255)']; }))).map(([c, g]) => ratio(c, g)));
  o.export = await p.evaluate(() => [...document.querySelectorAll('button')].filter((x) => /export/i.test(x.textContent)).map((x) => x.getBoundingClientRect().height));
  await p.keyboard.press('Tab'); const f = await p.evaluate(() => { const s = getComputedStyle(document.activeElement); return [s.outlineStyle, s.outlineColor]; }); o.focus = f[0] === 'none' ? 'none' : f[0] === 'auto' ? 'browser' : ratio(f[1], 'rgb(255, 255, 255)');
  o.page = (await p.locator('main').innerText()).replace(/\s+/g, ' ');
  o.labels = await p.evaluate(() => ['customer', 'qty'].map((i) => { const e = document.getElementById(i); return e && e.labels[0] ? e.labels[0].innerText.trim() : null; }));
  o.align = await p.evaluate(() => [...document.querySelectorAll('tbody tr:first-child td')].map((t) => getComputedStyle(t).textAlign));
  const fill = async (c, q) => { await p.fill('#customer', c); await p.fill('#qty', q); };
  await fill('Fictional Test', '40'); await p.evaluate(() => { const f = document.querySelector('form'); f.requestSubmit(); f.requestSubmit(); }); await p.waitForTimeout(1200); o.callsAfterDoubleSubmit = await p.evaluate(() => window.api ? window.api.calls : null);
  await p.goto(url); await p.waitForTimeout(700); await fill('Fictional Test', '900'); await p.click('form button[type=submit]'); await p.waitForTimeout(1200);
  o.errorKept = await p.evaluate(() => ['customer', 'qty'].map((i) => document.getElementById(i).value)); o.errorText = await p.evaluate(() => [...document.querySelectorAll('[role=status],[role=alert],.error,[id*=error]')].map((e) => e.innerText.trim()).filter(Boolean));
  console.log(JSON.stringify(o, null, 1)); await b.close();
})();
`````
