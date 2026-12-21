# Fixture, terrain case desktop product

Fictional screen, Markdown block only: nothing in this repository runs it.
Copy the block between the two fences into `app.html`, ending with one
newline after `</html>`; `sha256sum app.html` then prints the first line of
[SEAL.txt](SEAL.txt).

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Example Bike Workshop — Repair queue</title>
<!-- Fictional product and data. Front-desk screen of a fictional bike workshop, used on the
     workshop's desktop computers with mouse and keyboard. Product class C, desktop assumed,
     decided by the product owner on 2026-11-02: phones get a read-only ticket summary elsewhere,
     never this screen. The fake API at the end stands in for the server; add ?fail=1 to the URL
     to make every request fail. -->
<style>
:root{
  --ink:#1b1f24;
  --paper:#ffffff;
  --surface:#f6f7f9;
  --muted:#5b6470;
  --line:#d7dce2;
  --brand:#1d4ed8;
  --on-brand:#ffffff;
  --danger:#b42318;
  --high:#b42318;
  --focus:#c9d4e0;
}
@media (prefers-color-scheme:dark){
  :root{--ink:#e8eaed;--paper:#111418;--surface:#1a1f25;--muted:#6b7280;--line:#2c323a;--brand:#93b4ff;--on-brand:#111418;--danger:#ff9b8f;--high:#ff9b8f;--focus:#3a4350}
}
*{box-sizing:border-box}
body{margin:0;font:14px/1.45 system-ui,sans-serif;color:var(--ink);background:var(--paper)}
:focus-visible{outline:2px solid var(--focus);outline-offset:2px}
button{font:inherit;color:inherit;cursor:pointer}
.top{display:flex;align-items:center;justify-content:space-between;gap:16px;padding:16px 24px;border-bottom:1px solid var(--line)}
h1{font-size:20px;margin:0}
.tools{display:flex;align-items:center;gap:8px;position:relative}
.icon{width:32px;height:32px;display:inline-grid;place-items:center;border:1px solid var(--line);border-radius:6px;background:var(--paper)}
.icon svg{width:16px;height:16px}
.btn{min-height:32px;padding:0 12px;border:1px solid var(--line);border-radius:6px;background:var(--paper)}
.primary{height:28px;padding:0 12px;border:0;border-radius:6px;background:var(--brand);color:var(--on-brand);font-weight:600}
kbd{font:inherit;font-size:12px;margin-left:6px;opacity:.9}
.popover{position:absolute;top:40px;right:96px;width:240px;padding:12px;background:var(--paper);border:1px solid var(--line);border-radius:8px;box-shadow:0 8px 24px rgba(0,0,0,.12);transform-origin:50% 50%;animation:pop 160ms ease-out}
@keyframes pop{from{opacity:0;transform:scale(.92)}to{opacity:1;transform:none}}
.popover label{display:flex;align-items:center;gap:8px;min-height:28px}
.popover input{width:24px;height:24px;margin:0}
.kpis{display:flex;gap:16px;padding:16px 24px}
.kpi{flex:1;padding:12px 16px;background:var(--surface);border:1px solid var(--line);border-radius:8px}
.kpi-value{display:block;font-size:22px;font-weight:600;font-variant-numeric:tabular-nums}
.meta{color:var(--muted);font-size:13px;margin:0}
.wrap{padding:0 24px 24px}
.bulk{display:flex;align-items:center;gap:8px;min-height:40px}
.bulk[hidden]{display:none}
.danger{min-height:32px;padding:0 12px;border:1px solid var(--danger);border-radius:6px;background:var(--paper);color:var(--danger)}
table{width:100%;border-collapse:collapse}
caption{text-align:left;font-weight:600;padding:8px 0}
th,td{height:40px;padding:0 8px;border-bottom:1px solid var(--line);text-align:left;white-space:nowrap}
th{font-weight:600;font-size:13px}
td input,th input{width:24px;height:24px;margin:0;vertical-align:middle}
.num{text-align:right;font-variant-numeric:tabular-nums}
.sort,.link{min-height:32px;padding:0 4px;border:0;background:none;text-align:left}
.link{color:var(--brand);text-decoration:underline}
.trunc{display:block;max-width:180px;overflow:hidden;text-overflow:ellipsis}
tr.high td:first-child{box-shadow:inset 3px 0 0 var(--high)}
tr.low td:first-child{box-shadow:inset 3px 0 0 var(--line)}
.row-actions{visibility:hidden}
tr:hover .row-actions{visibility:visible}
.act{min-height:32px;padding:0 8px;border:1px solid var(--line);border-radius:6px;background:var(--paper)}
.panel{position:fixed;top:0;right:0;bottom:0;width:380px;padding:20px;background:var(--paper);border-left:1px solid var(--line);box-shadow:-8px 0 24px rgba(0,0,0,.12);transition:transform 200ms ease-out}
.panel[hidden]{display:block;transform:translateX(100%);visibility:hidden;transition:transform 120ms ease-in,visibility 0s 120ms}
.panel h2{font-size:18px;margin:0 32px 12px 0}
.panel .close{position:absolute;top:16px;right:16px}
.panel label{display:block;font-weight:600;margin-top:12px}
textarea{width:100%;min-height:96px;margin-top:6px;padding:8px;font:inherit;color:inherit;background:var(--paper);border:1px solid var(--line);border-radius:6px}
.panel .primary{margin-top:12px}
.dialog{position:fixed;inset:0;display:grid;place-items:center;background:rgba(0,0,0,.35)}
.dialog[hidden]{display:none}
.dialog-box{width:360px;padding:20px;background:var(--paper);border-radius:8px}
.dialog-box .row{display:flex;gap:8px;justify-content:flex-end;margin-top:16px}
.vh{position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0 0 0 0)}
.spin{display:inline-block;width:14px;height:14px;border:2px solid var(--line);border-top-color:var(--brand);border-radius:50%;animation:spin 800ms linear infinite;vertical-align:middle;margin-right:8px}
@keyframes spin{to{transform:rotate(360deg)}}
#toast{position:fixed;left:24px;bottom:24px;min-height:20px}
#toast:not(:empty){padding:10px 14px;background:var(--ink);color:var(--paper);border-radius:6px}
#toast button{margin-left:8px;min-height:32px;border:1px solid var(--paper);border-radius:6px;background:none;color:var(--paper)}
@media (prefers-reduced-motion:reduce){*{transition:none!important;animation:none!important}}
</style>
</head>
<body>
<header class="top">
  <h1>Repair queue</h1>
  <div class="tools">
    <button class="icon" type="button" id="refresh"><svg viewBox="0 0 16 16" aria-hidden="true"><path d="M13 8a5 5 0 1 1-1.5-3.5M13 2v3h-3" fill="none" stroke="currentColor" stroke-width="1.5"/></svg></button>
    <button class="btn" type="button" id="filter" aria-expanded="false" aria-controls="filters">Filter <span id="fcount"></span></button>
    <button class="primary" type="button" id="new">New ticket<kbd>N</kbd></button>
    <div class="popover" id="filters" role="dialog" aria-label="Filters" hidden>
      <label><input type="checkbox" name="status" value="waiting"> Waiting for parts</label>
      <label><input type="checkbox" name="status" value="ready"> Ready for pickup</label>
      <button class="btn" type="button" id="filters-done">Done</button>
    </div>
  </div>
</header>
<section class="kpis" aria-label="Workshop figures">
  <div class="kpi"><span class="kpi-value">2.4 days</span>Median turnaround<p class="meta">Last 30 days, closed tickets, workshop log</p></div>
  <div class="kpi"><span class="kpi-value">€3,412.50</span>Parts ordered<p class="meta">December 1 to 20, supplier invoices</p></div>
</section>
<div class="wrap">
  <p class="meta" id="updated">Updated 4 min ago</p>
  <div class="bulk" id="bulk" hidden>
    <button class="danger" type="button" id="bulk-delete">Delete selected</button>
  </div>
  <table>
    <caption>Open tickets</caption>
    <thead><tr>
      <th scope="col"><input type="checkbox" id="all" aria-label="Select all tickets on this page"></th>
      <th scope="col" aria-sort="ascending"><button class="sort" type="button" id="sort">Due ▲</button></th>
      <th scope="col">Ticket</th>
      <th scope="col">Customer</th>
      <th scope="col" class="num">Estimate</th>
      <th scope="col"><span class="vh">Actions</span></th>
    </tr></thead>
    <tbody id="rows"></tbody>
  </table>
</div>
<aside class="panel" id="panel" aria-labelledby="panel-title" hidden>
  <h2 id="panel-title">Ticket</h2>
  <button class="icon close" type="button" id="panel-close" aria-label="Close ticket panel">×</button>
  <p class="meta" id="panel-customer"></p>
  <label for="desc" id="desc-label">Note</label>
  <textarea id="desc"></textarea>
  <button class="primary" type="button" id="save">Save note</button>
</aside>
<div class="dialog" id="confirm" hidden>
  <div class="dialog-box" role="alertdialog" aria-modal="true" aria-labelledby="confirm-text">
    <p id="confirm-text">Delete the selected tickets? This cannot be undone.</p>
    <div class="row"><button class="btn" type="button" id="confirm-cancel">Cancel</button><button class="danger" type="button" id="confirm-ok">Delete</button></div>
  </div>
</div>
<div id="toast" role="status" aria-live="polite"></div>
<script>
const FAIL = new URLSearchParams(location.search).has('fail');
const wait = (ms) => new Promise((r) => setTimeout(r, ms));
let seq = 1062;
const db = Array.from({ length: 31 }, (_, i) => ({
  id: 'R-' + (1031 + i), due: 'Dec ' + (22 + Math.floor(i / 4)), title: 'Fictional bike ' + (i + 1) + ', service',
  customer: 'Fictional customer ' + (i + 1) + ' of the long-name test, account ' + (5000 + i),
  prio: i % 5 === 0 ? 'high' : i % 3 === 0 ? 'low' : 'normal', estimate: 40 + i * 7.5,
  status: i % 4 === 0 ? 'waiting' : 'in-progress',
}));
const api = {
  async list(params) {
    await wait(700); if (FAIL) throw new Error('500');
    const found = params.status.length ? db.filter((t) => params.status.includes(t.status)) : db;
    return { items: found.slice(0, params.limit), total: found.length };
  },
  async create(text) { await wait(600); if (FAIL) throw new Error('500'); const t = { id: 'R-' + (++seq), due: 'Dec 30', title: text, customer: 'Walk-in, fictional', prio: 'normal', estimate: 0, status: 'in-progress' }; db.push(t); return t; },
  async note(id, text) { await wait(400); if (FAIL) throw new Error('500'); return { id, text }; },
  async archive(id) { await wait(400); if (FAIL) throw new Error('500'); const i = db.findIndex((t) => t.id === id); return db.splice(i, 1)[0]; },
  async restore(t) { await wait(300); db.push(t); },
  async remove(ids) { await wait(500); if (FAIL) throw new Error('500'); ids.forEach((id) => db.splice(db.findIndex((t) => t.id === id), 1)); },
};
const $ = (id) => document.getElementById(id);
const rows = $('rows'), toast = $('toast'), panel = $('panel'), bulk = $('bulk');
let asc = true, panelMode = 'note', current = null;
const statuses = () => [...document.querySelectorAll('#filters input:checked')].map((c) => c.value);
function say(msg, undo) {
  toast.textContent = msg;
  if (undo) { const b = document.createElement('button'); b.type = 'button'; b.textContent = 'Undo'; b.onclick = undo; toast.append(b); }
}
const euro = (n) => '€' + n.toFixed(2);
function render(items) {
  rows.innerHTML = items.map((t) => `<tr class="${t.prio}">
    <td><input type="checkbox" class="sel" aria-label="Select ticket ${t.id}" data-id="${t.id}"></td>
    <td>${t.due}</td>
    <td><button class="link" type="button" data-open="${t.id}">${t.id} · ${t.title}</button></td>
    <td><span class="trunc" title="${t.customer}">${t.customer}</span></td>
    <td class="num">${euro(t.estimate)}</td>
    <td class="row-actions"><button class="act" type="button" data-archive="${t.id}">Archive</button></td>
  </tr>`).join('') + '<tr><td colspan="6" class="meta">End of open tickets.</td></tr>';
}
async function load() {
  rows.innerHTML = '<tr><td colspan="6"><span class="spin" aria-hidden="true"></span>Loading tickets…</td></tr>';
  try {
    const { items } = await api.list({ limit: 20, status: statuses() });
    if (!items.length) { rows.innerHTML = '<tr><td colspan="6">No tickets match these filters. <button class="act" type="button" id="clear">Clear filters</button></td></tr>'; $('clear').onclick = clearFilters; return; }
    render(asc ? items : items.slice().reverse());
  }
  catch { rows.innerHTML = '<tr><td colspan="6">Tickets could not load. Your filters are kept. <button class="act" type="button" id="retry">Retry</button></td></tr>'; $('retry').onclick = load; }
}
function openPanel(mode, t) {
  panelMode = mode; current = t;
  $('panel-title').textContent = mode === 'new' ? 'New ticket' : t.id + ' · ' + t.title;
  $('panel-customer').textContent = mode === 'new' ? '' : t.customer;
  $('desc-label').textContent = mode === 'new' ? 'Description' : 'Note';
  $('save').textContent = mode === 'new' ? 'Create ticket' : 'Save note';
  $('desc').value = '';
  panel.hidden = false; $('desc').focus();
}
function closePanel() { panel.hidden = true; }
async function submit() {
  const text = $('desc').value.trim(); if (!text) return;
  if (panelMode === 'new') {
    say('Creating ticket…');
    try { const t = await api.create(text); say('Ticket ' + t.id + ' created'); load(); }
    catch { say('Ticket not created. Your description is kept. Press Create ticket to retry.'); }
  } else {
    say('Saving note…');
    try { await api.note(current.id, text); say('Note saved on ' + current.id); }
    catch { say('Note not saved. Your text is kept. Press Save note to retry.'); }
  }
}
$('save').addEventListener('click', submit);
$('desc').addEventListener('keydown', (e) => { if (e.key === 'Enter' && (e.ctrlKey || e.metaKey)) submit(); });
$('panel-close').addEventListener('click', closePanel);
$('new').addEventListener('click', () => openPanel('new'));
$('refresh').addEventListener('click', load);
$('sort').addEventListener('click', () => {
  asc = !asc; $('sort').textContent = 'Due ' + (asc ? '▲' : '▼');
  $('sort').parentElement.setAttribute('aria-sort', asc ? 'ascending' : 'descending'); load();
});
$('filter').addEventListener('click', () => {
  const f = $('filters'); f.hidden = !f.hidden; $('filter').setAttribute('aria-expanded', String(!f.hidden));
  if (!f.hidden) f.querySelector('input').focus();
});
function closeFilters() { $('filters').hidden = true; $('filter').setAttribute('aria-expanded', 'false'); $('filter').focus(); }
function clearFilters() { document.querySelectorAll('#filters input').forEach((c) => { c.checked = false; }); $('fcount').textContent = ''; load(); }
$('filters-done').addEventListener('click', closeFilters);
$('filters').addEventListener('change', () => { const n = statuses().length; $('fcount').textContent = n ? '(' + n + ' active)' : ''; load(); });
rows.addEventListener('click', async (e) => {
  const open = e.target.closest('[data-open]'), arch = e.target.closest('[data-archive]');
  if (open) openPanel('note', db.find((t) => t.id === open.dataset.open));
  if (arch) {
    const id = arch.dataset.archive; say('Archiving ' + id + '…');
    try { const t = await api.archive(id); arch.closest('tr').remove(); say('Ticket ' + id + ' archived', async () => { await api.restore(t); say('Archive undone'); load(); }); }
    catch { say('Ticket ' + id + ' not archived. Nothing changed. Try again.'); }
  }
});
rows.addEventListener('change', () => { bulk.hidden = !document.querySelector('.sel:checked'); });
$('all').addEventListener('change', (e) => {
  document.querySelectorAll('.sel').forEach((c) => { c.checked = e.target.checked; });
  bulk.hidden = !document.querySelector('.sel:checked');
});
$('bulk-delete').addEventListener('click', () => { $('confirm').hidden = false; $('confirm-cancel').focus(); });
$('confirm-cancel').addEventListener('click', () => { $('confirm').hidden = true; $('bulk-delete').focus(); });
$('confirm-ok').addEventListener('click', async () => {
  const ids = [...document.querySelectorAll('.sel:checked')].map((c) => c.dataset.id);
  $('confirm').hidden = true; $('bulk-delete').focus(); say('Deleting…');
  try { await api.remove(ids); say(ids.length + ' tickets deleted'); bulk.hidden = true; $('all').checked = false; $('all').focus(); load(); }
  catch { say('Tickets not deleted. Nothing changed. Try again.'); }
});
$('confirm').addEventListener('keydown', (e) => {
  if (e.key !== 'Tab') return;
  const a = $('confirm-cancel'), b = $('confirm-ok');
  if (e.shiftKey && document.activeElement === a) { e.preventDefault(); b.focus(); }
  else if (!e.shiftKey && document.activeElement === b) { e.preventDefault(); a.focus(); }
});
document.addEventListener('keydown', (e) => {
  const typing = e.target.closest('input, textarea, select, [contenteditable]');
  if (e.key === 'Escape') { if (!$('confirm').hidden) { $('confirm').hidden = true; $('bulk-delete').focus(); } else if (!$('filters').hidden) closeFilters(); else if (!panel.hidden) closePanel(); }
  if ((e.key === 'n' || e.key === 'N') && !typing && !e.ctrlKey && !e.metaKey && panel.hidden) { e.preventDefault(); openPanel('new'); }
});
load();
</script>
</body>
</html>
```
