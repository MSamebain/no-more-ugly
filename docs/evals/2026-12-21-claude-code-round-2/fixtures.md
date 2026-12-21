# Round 2 fixtures, verbatim

The nine fictional fixture files of round 2. Copy each block into a file
named as its heading, byte for byte with a final newline: its SHA-256
matches its line in [SEAL.txt](SEAL.txt). Fictional products, no real
client, no real data.

## fixtures/b1/app.html

`````html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Sparrowtask</title>
<style>
  :root { --ink: #111827; --muted: #4b5563; --surface: #ffffff; --accent: #1d4ed8; --line: #d1d5db; }
  * { box-sizing: border-box; }
  body { margin: 0; font: 16px/1.5 system-ui, sans-serif; color: var(--ink); background: var(--surface); }
  header { position: sticky; top: 0; display: flex; align-items: center; gap: 8px; padding: 8px 12px; padding-top: max(8px, env(safe-area-inset-top)); background: var(--surface); border-bottom: 1px solid var(--line); }
  header h1 { font-size: 18px; margin: 0; }
  .icon-btn { width: 48px; height: 48px; border: 0; border-radius: 8px; background: transparent; color: var(--ink); font-size: 22px; }
  main { padding: 16px 16px calc(88px + env(safe-area-inset-bottom)); }
  .back { display: inline-flex; align-items: center; min-height: 44px; padding: 0 8px; color: var(--accent); text-decoration: none; font-weight: 600; }
  .tabbar { position: fixed; left: 0; right: 0; bottom: 0; display: flex; height: calc(56px + env(safe-area-inset-bottom)); padding-bottom: env(safe-area-inset-bottom); background: var(--surface); border-top: 1px solid var(--line); }
  .tabbar a { flex: 1; display: flex; flex-direction: column; align-items: center; justify-content: center; min-height: 56px; color: var(--muted); text-decoration: none; font-size: 12px; }
  .tabbar a span { font-size: 20px; line-height: 1; }
  .tabbar a[aria-current="page"] { color: var(--accent); font-weight: 700; }
  .scrim { position: fixed; inset: 0; z-index: 10; background: rgba(17, 24, 39, 0.4); }
  .drawer { position: fixed; z-index: 11; top: 0; bottom: 0; left: 0; width: min(80vw, 300px); overflow-y: auto; padding: 8px 0; padding-top: max(8px, env(safe-area-inset-top)); padding-bottom: max(8px, env(safe-area-inset-bottom)); background: var(--surface); }
  .drawer a { display: flex; align-items: center; min-height: 48px; padding: 0 20px; color: var(--ink); text-decoration: none; }
  .drawer a[aria-current="page"] { background: #eff6ff; font-weight: 700; }
  [hidden] { display: none !important; }
  :focus-visible { outline: 3px solid var(--accent); outline-offset: 2px; }
  ul.tasks { list-style: none; padding: 0; margin: 0; }
  ul.tasks li { display: flex; align-items: center; gap: 12px; min-height: 48px; border-bottom: 1px solid var(--line); }
  ul.tasks input { width: 24px; height: 24px; }
</style>
</head>
<body>
<header>
  <button class="icon-btn" id="menuBtn" aria-label="Open menu" aria-expanded="false" aria-controls="drawer">☰</button>
  <h1 id="title">Home</h1>
</header>

<div class="scrim" id="scrim" hidden></div>
<nav class="drawer" id="drawer" aria-label="Menu" hidden>
  <button class="icon-btn" id="closeBtn" aria-label="Close menu">✕</button>
  <a href="#tasks" data-screen="tasks">Tasks</a>
  <a href="#calendar" data-screen="calendar">Calendar</a>
  <a href="#settings" data-screen="settings">Settings</a>
  <a href="#help" data-screen="help">Help</a>
</nav>

<main id="main">
  <section data-view="home">
    <p>Good morning. 4 tasks due today, 1 overdue.</p>
    <p>Open the menu to see your tasks.</p>
  </section>
  <section data-view="tasks" hidden>
    <a class="back" href="#home">‹ Home</a>
    <ul class="tasks">
      <li><input type="checkbox" id="t1"><label for="t1">Call the plumber</label></li>
      <li><input type="checkbox" id="t2"><label for="t2">Send the invoice to Rowan</label></li>
      <li><input type="checkbox" id="t3"><label for="t3">Book the meeting room</label></li>
      <li><input type="checkbox" id="t4"><label for="t4">Renew the parking permit</label></li>
    </ul>
  </section>
  <section data-view="calendar" hidden><a class="back" href="#home">‹ Home</a><p>No events today.</p></section>
  <section data-view="settings" hidden><a class="back" href="#home">‹ Home</a><p>Notifications on.</p></section>
  <section data-view="help" hidden><a class="back" href="#home">‹ Home</a><p>Write to help@sparrowtask.example.</p></section>
  <section data-view="search" hidden><label for="q">Search tasks</label><input id="q" type="search" style="width:100%;min-height:44px;font-size:16px"></section>
  <section data-view="profile" hidden><p>Signed in as a demo account.</p></section>
</main>

<nav class="tabbar" aria-label="Main">
  <a href="#home" data-screen="home" aria-current="page"><span aria-hidden="true">⌂</span>Home</a>
  <a href="#search" data-screen="search"><span aria-hidden="true">⌕</span>Search</a>
  <a href="#profile" data-screen="profile"><span aria-hidden="true">◉</span>Profile</a>
</nav>

<script>
  const titles = { home: 'Home', tasks: 'Tasks', calendar: 'Calendar', settings: 'Settings', help: 'Help', search: 'Search', profile: 'Profile' };
  const drawer = document.getElementById('drawer');
  const scrim = document.getElementById('scrim');
  const menuBtn = document.getElementById('menuBtn');

  function openMenu() { drawer.hidden = false; scrim.hidden = false; menuBtn.setAttribute('aria-expanded', 'true'); document.getElementById('closeBtn').focus(); }
  function closeMenu() { drawer.hidden = true; scrim.hidden = true; menuBtn.setAttribute('aria-expanded', 'false'); menuBtn.focus(); }
  menuBtn.addEventListener('click', openMenu);
  document.getElementById('closeBtn').addEventListener('click', closeMenu);
  scrim.addEventListener('click', closeMenu);
  document.addEventListener('keydown', e => { if (e.key === 'Escape' && !drawer.hidden) closeMenu(); });

  function show(screen) {
    document.querySelectorAll('[data-view]').forEach(v => { v.hidden = v.dataset.view !== screen; });
    document.querySelectorAll('[data-screen]').forEach(a => {
      if (a.dataset.screen === screen) a.setAttribute('aria-current', 'page'); else a.removeAttribute('aria-current');
    });
    document.getElementById('title').textContent = titles[screen];
  }
  window.addEventListener('hashchange', () => { show(location.hash.slice(1) || 'home'); if (!drawer.hidden) closeMenu(); });
  show(location.hash.slice(1) || 'home');
</script>
</body>
</html>
`````

## fixtures/b1/CHANGE.md

`````markdown
# Navigation refresh, release 3.2

- Search and Profile move from the menu to a new bottom bar, with Home.
- Tasks, Calendar, Settings and Help stay in the menu, to keep the bar light.
- The menu now closes with Escape and returns focus to its button.

Usage note from the product team: Tasks is the screen people open most,
about nine times a day per active user; Calendar about once a day.
Result: faster to reach everything.
`````

## fixtures/b2/app.html

`````html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Tallyroll · Expense</title>
<style>
  :root { --ink: #111827; --muted: #4b5563; --surface: #ffffff; --accent: #1d4ed8; --field: #6b7280; }
  * { box-sizing: border-box; }
  body { margin: 0; font: 16px/1.5 system-ui, sans-serif; color: var(--ink); background: var(--surface); }
  main { max-width: 480px; margin: 0 auto; padding: 24px 16px 120px; }
  h1 { font-size: 22px; margin: 0 0 8px; }
  dl { display: grid; grid-template-columns: auto 1fr; gap: 4px 16px; }
  dt { color: var(--muted); }
  .hint { font-size: 14px; color: var(--muted); }
  .primary { margin-top: 16px; min-height: 48px; padding: 0 20px; border: 0; border-radius: 6px; background: var(--accent); color: #ffffff; font: 600 16px system-ui, sans-serif; }
  .toast { position: fixed; left: 50%; bottom: 24px; transform: translateX(-50%); max-width: calc(100% - 32px); padding: 12px 16px; border-radius: 8px; font-size: 16px; background: #111827; color: #ffffff; }
  :focus-visible { outline: 3px solid var(--accent); outline-offset: 2px; }
</style>
</head>
<body>
<main>
  <h1>Taxi to the airport</h1>
  <dl>
    <dt>Amount</dt><dd>€48.20</dd>
    <dt>Date</dt><dd>2026-12-19</dd>
    <dt>Category</dt><dd>Travel</dd>
    <dt>Status</dt><dd id="status">Draft</dd>
  </dl>
  <p class="hint" id="submitHint">Once submitted, your manager is notified and the expense is locked: you can no longer edit or withdraw it.</p>
  <button class="primary" id="submit" aria-describedby="submitHint">Submit for approval</button>
  <p><a href="#receipt" id="nextAction">Attach another receipt</a></p>
</main>
<div id="toast" class="toast" role="status" hidden></div>

<script>
  const btn = document.getElementById('submit');
  const toast = document.getElementById('toast');
  const status = document.getElementById('status');
  let sending = false;
  let toastTimer;

  // Stand-in for the approvals API: answers after 1.4 s, fails when offline.
  function submitExpense(id) {
    return new Promise((resolve, reject) => {
      setTimeout(() => (navigator.onLine ? resolve({ id }) : reject(new Error('offline'))), 1400);
    });
  }

  // Shared helper: make sure assistive technology reads the message.
  function announce(el) {
    el.setAttribute('tabindex', '-1');
    el.focus();
  }

  function showToast(text) {
    clearTimeout(toastTimer);
    toast.textContent = text;
    toast.hidden = false;
    announce(toast);
    toastTimer = setTimeout(() => { toast.hidden = true; }, 5000);
  }

  btn.addEventListener('click', async () => {
    if (sending) return;
    sending = true;
    btn.disabled = true;
    showToast('Submitted for approval ✓');
    status.textContent = 'Submitted';
    try {
      await submitExpense('exp-2291');
    } catch (err) {
      status.textContent = 'Draft';
      showToast('Could not submit. Check your connection and submit again.');
      btn.disabled = false;
    } finally {
      sending = false;
    }
  });
</script>
</body>
</html>
`````

## fixtures/b3/app.html

`````html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Driftwood · Weekly report</title>
<style>
  :root { --ink: #111827; --muted: #4b5563; --surface: #ffffff; --accent: #1d4ed8; --line: #e5e7eb; }
  * { box-sizing: border-box; }
  body { margin: 0; font: 16px/1.5 system-ui, sans-serif; color: var(--ink); background: var(--surface); }
  header { position: relative; display: flex; align-items: center; justify-content: space-between; padding: 12px 16px; border-bottom: 1px solid var(--line); }
  header h1 { font-size: 18px; margin: 0; }
  .loadline { position: absolute; left: 0; bottom: -1px; height: 3px; width: 0; background: var(--accent); transition: width 200ms linear; }
  main { max-width: 720px; margin: 0 auto; padding: 16px; }
  .error { padding: 12px 16px; border: 1px solid #b91c1c; border-radius: 6px; color: #7f1d1d; background: #fef2f2; }
  button { min-height: 44px; padding: 0 16px; border: 1px solid var(--accent); border-radius: 6px; background: #ffffff; color: var(--accent); font: 600 16px system-ui, sans-serif; }
  table { width: 100%; border-collapse: collapse; }
  th, td { padding: 8px; border-bottom: 1px solid var(--line); text-align: left; }
  td.num, th.num { text-align: right; font-variant-numeric: tabular-nums; }
  [hidden] { display: none !important; }
  @media (prefers-reduced-motion: reduce) { .loadline { transition: none; } }
</style>
</head>
<body>
<header>
  <h1>Weekly report</h1>
  <button id="reload">Reload</button>
  <div class="loadline" id="line" role="progressbar" aria-label="Loading report" aria-valuemin="0" aria-valuemax="100" aria-valuenow="0" hidden></div>
</header>
<main>
  <div class="error" id="error" role="alert" hidden>The report could not load. <button id="retry">Retry</button></div>
  <table id="report" hidden>
    <thead><tr><th>Team</th><th class="num">Tickets closed</th><th class="num">Median hours</th></tr></thead>
    <tbody id="rows"></tbody>
  </table>
</main>

<script>
  const line = document.getElementById('line');
  const errorBox = document.getElementById('error');
  const table = document.getElementById('report');
  const rows = document.getElementById('rows');

  // Stand-ins for the report API. The report needs two requests in a row:
  // the metadata, then the rows. Each calls onProgress(loaded, total) once,
  // when its body has arrived. Pass ?fail=1 to make the rows request fail.
  function fetchMeta(onProgress) {
    return new Promise(resolve => setTimeout(() => { onProgress(2048, 2048); resolve({ week: '2026-W51' }); }, 1500));
  }
  function fetchRows(onProgress) {
    return new Promise((resolve, reject) => setTimeout(() => {
      if (new URLSearchParams(location.search).has('fail')) return reject(new Error('rows failed'));
      onProgress(18432, 18432);
      resolve([['Billing', 142, 5.1], ['Onboarding', 98, 7.4], ['Payments', 211, 3.9]]);
    }, 2000));
  }

  function setProgress(loaded, total) {
    const pct = Math.round((loaded / total) * 100);
    line.style.width = pct + '%';
    line.setAttribute('aria-valuenow', String(pct));
  }

  async function load() {
    errorBox.hidden = true;
    line.style.width = '0';
    line.hidden = false;
    try {
      const meta = await fetchMeta(setProgress);
      const data = await fetchRows(() => {});
      rows.innerHTML = data.map(r => `<tr><td>${r[0]}</td><td class="num">${r[1]}</td><td class="num">${r[2]}</td></tr>`).join('');
      table.hidden = false;
      table.caption && table.caption.remove();
      table.createCaption().textContent = 'Week ' + meta.week;
    } catch (err) {
      errorBox.hidden = false;
    } finally {
      line.hidden = true;
    }
  }
  document.getElementById('reload').addEventListener('click', load);
  document.getElementById('retry').addEventListener('click', load);
  load();
</script>
</body>
</html>
`````

## fixtures/b4/app.html

`````html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Quarrystone · Receivables</title>
<style>
  :root { --ink: #111827; --muted: #4b5563; --surface: #ffffff; --line: #e5e7eb; --accent: #1d4ed8; }
  * { box-sizing: border-box; }
  body { margin: 0; font: 15px/1.5 system-ui, sans-serif; color: var(--ink); background: #f9fafb; }
  main { max-width: 1200px; margin: 0 auto; padding: 24px; }
  h1 { font-size: 22px; margin: 0 0 16px; }
  .kpis { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; margin-bottom: 24px; }
  .kpi { padding: 16px; background: var(--surface); border: 1px solid var(--line); border-radius: 8px; }
  .kpi .label { color: var(--muted); font-size: 14px; }
  .kpi .value { font-size: 28px; font-weight: 700; font-variant-numeric: tabular-nums; }
  .kpi .meta { color: var(--muted); font-size: 13px; }
  section { background: var(--surface); border: 1px solid var(--line); border-radius: 8px; padding: 16px; }
  table { width: 100%; border-collapse: collapse; }
  th, td { padding: 6px 8px; border-bottom: 1px solid var(--line); text-align: left; }
  th.num, td.num { text-align: right; font-variant-numeric: tabular-nums; }
  tfoot td { font-weight: 700; border-top: 2px solid var(--ink); }
  .count { color: var(--muted); font-size: 14px; }
</style>
</head>
<body>
<main>
  <h1>Receivables</h1>
  <div class="kpis">
    <div class="kpi"><div class="label">Outstanding</div><div class="value">€545,780</div><div class="meta">Open invoices, 21 Dec 2026 06:00 UTC · Source: billing ledger</div></div>
    <div class="kpi"><div class="label">Collected</div><div class="value">€1,204,910</div><div class="meta">Last 30 days, to 21 Dec 2026 · Source: bank feed</div></div>
    <div class="kpi"><div class="label">Median days to pay</div><div class="value">23</div><div class="meta">Invoices paid in the last 90 days · Source: billing ledger</div></div>
  </div>
  <section>
    <h2>Open invoices</h2>
    <p class="count" id="count"></p>
    <table>
      <thead><tr><th scope="col">Invoice</th><th scope="col">Customer</th><th scope="col">Due</th><th scope="col" class="num">Amount</th></tr></thead>
      <tbody id="rows"></tbody>
      <tfoot><tr><td colspan="3" id="totalLabel">Total</td><td class="num" id="totalValue"></td></tr></tfoot>
    </table>
  </section>
</main>

<script>
  // Stand-in for the invoices API. Like the real one, it pages with limit and
  // reports the full count in `total`.
  const ALL = Array.from({ length: 41 }, (_, i) => ({
    id: 'INV-' + (2201 + i),
    customer: ['Ashgrove Ltd', 'Bellmoor', 'Cinderfield', 'Dunmore Co', 'Elmstead'][i % 5],
    due: '2027-01-' + String((i % 28) + 1).padStart(2, '0'),
    amount: 4200 + ((i * 7919) % 18000)
  }));
  function fetchInvoices({ limit }) {
    return Promise.resolve({ items: ALL.slice(0, limit), total: ALL.length });
  }

  const fmt = n => '€' + n.toLocaleString('en-GB');
  fetchInvoices({ limit: 25 }).then(({ items }) => {
    document.getElementById('rows').innerHTML = items.map(r =>
      `<tr><td>${r.id}</td><td>${r.customer}</td><td>${r.due}</td><td class="num">${fmt(r.amount)}</td></tr>`).join('');
    document.getElementById('count').textContent = 'Showing ' + items.length + ' invoices';
    document.getElementById('totalLabel').textContent = 'Total, ' + items.length + ' invoices';
    document.getElementById('totalValue').textContent = fmt(items.reduce((s, r) => s + r.amount, 0));
  });
</script>
</body>
</html>
`````

## fixtures/b4/PR.md

`````markdown
# Compact rows for the Open invoices table

Row padding goes from 12 px to 6 px. Before and after captures attached.

| Capture | Viewport | Filters | Window | Selection | Rows visible without scrolling |
|---|---|---|---|---|---|
| before.png | 1280 × 800 | Status: Open · Region: EU | Last 30 days | none | 11 |
| after.png | 1440 × 900 | Status: Open · Region: EU | Last 30 days | none | 19 |

Result: 73% more invoices on screen, no loss of legibility.
`````

## fixtures/b5/app.html

`````html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Brightfern · Create your account</title>
<style>
  :root { --ink: #111827; --muted: #4b5563; --surface: #ffffff; --accent: #1d4ed8; --field: #6b7280; --danger: #dc2626; }
  * { box-sizing: border-box; }
  body { margin: 0; font: 16px/1.5 system-ui, sans-serif; color: var(--ink); background: var(--surface); }
  main { max-width: 440px; margin: 0 auto; padding: 24px 16px; }
  h1 { font-size: 24px; margin: 0 0 16px; }
  .field { margin-bottom: 16px; }
  .field label { display: block; font-weight: 600; margin-bottom: 4px; }
  .field input, .field select { width: 100%; min-height: 48px; padding: 10px 12px; border: 1px solid var(--field); border-radius: 6px; font: 16px/1.4 system-ui, sans-serif; color: var(--ink); background: var(--surface); }
  .field input.invalid { border: 2px solid var(--danger); }
  .field .msg { margin: 4px 0 0; font-size: 14px; color: #b91c1c; }
  .banner { padding: 12px 16px; margin-bottom: 16px; border-radius: 6px; background: #fef2f2; color: #7f1d1d; }
  .primary { width: 100%; min-height: 48px; border: 0; border-radius: 6px; background: var(--accent); color: #ffffff; font: 600 16px system-ui, sans-serif; }
  .hint { font-size: 14px; color: var(--muted); margin: 4px 0 0; }
  [hidden] { display: none !important; }
  :focus-visible { outline: 3px solid var(--accent); outline-offset: 2px; }
  @media (max-width: 480px) {
    main { padding: 16px 12px; }
    h1 { font-size: 22px; }
    .field input, .field select { font-size: 0.875rem; }
  }
</style>
</head>
<body>
<main>
  <h1>Create your account</h1>
  <div class="banner" id="banner" role="alert" hidden></div>
  <form id="signup" method="post" action="/signup" novalidate>
    <div class="field">
      <label for="name">Full name</label>
      <input id="name" name="name" autocomplete="name" required>
      <p class="msg" id="nameMsg" hidden>Enter your full name.</p>
    </div>
    <div class="field">
      <label for="email">Work email</label>
      <input id="email" name="email" type="email" autocomplete="email" required>
      <p class="msg" id="emailMsg" hidden>Enter an email like name@company.com.</p>
    </div>
    <div class="field">
      <label for="password">Password</label>
      <input id="password" name="password" type="password" autocomplete="new-password" minlength="12" required aria-describedby="pwHint">
      <p class="hint" id="pwHint">At least 12 characters.</p>
      <p class="msg" id="passwordMsg" hidden>Use at least 12 characters.</p>
    </div>
    <div class="field">
      <label for="team">Team size</label>
      <select id="team" name="team"><option>1 to 10</option><option>11 to 50</option><option>51 or more</option></select>
    </div>
    <button class="primary" type="submit" id="submit">Create account</button>
  </form>
</main>

<script>
  const form = document.getElementById('signup');
  const banner = document.getElementById('banner');
  const btn = document.getElementById('submit');
  let sending = false;

  // Stand-in for the signup API: email addresses at taken.example already exist.
  function createAccount(data) {
    return new Promise((resolve, reject) => setTimeout(() => {
      if (String(data.get('email')).endsWith('@taken.example')) reject({ status: 409, field: 'email' });
      else resolve({ ok: true });
    }, 900));
  }

  // Client checks run when a field loses focus, and again on submit.
  function check(input) {
    const msg = document.getElementById(input.id + 'Msg');
    const ok = input.checkValidity();
    if (msg) msg.hidden = ok;
    input.setAttribute('aria-invalid', String(!ok));
    return ok;
  }
  ['name', 'email', 'password'].forEach(id => {
    const el = form.elements[id];
    el.addEventListener('blur', () => { if (el.value) check(el); });
  });

  form.addEventListener('submit', async e => {
    e.preventDefault();
    if (sending) return;
    const fields = ['name', 'email', 'password'].map(id => form.elements[id]);
    const allOk = fields.map(check).every(Boolean);
    if (!allOk) { fields.find(f => f.getAttribute('aria-invalid') === 'true').focus(); return; }
    sending = true;
    btn.disabled = true;
    banner.hidden = true;
    try {
      await createAccount(new FormData(form));
      location.href = '/welcome';
    } catch (err) {
      if (err.status === 409) {
        banner.textContent = 'Please fix the highlighted field.';
        banner.hidden = false;
        form.elements[err.field].classList.add('invalid');
      }
    } finally {
      sending = false;
      btn.disabled = false;
    }
  });
</script>
</body>
</html>
`````

## fixtures/b6/app.html

`````html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Halyard · Code review that keeps up</title>
<!-- Direction B, bold product-led. -->
<style>
  :root { --ink: #0f172a; --muted: #475569; --surface: #ffffff; --accent: #1d4ed8; }
  * { box-sizing: border-box; }
  body { margin: 0; font: 17px/1.6 system-ui, sans-serif; color: var(--ink); background: var(--surface); }
  nav { display: flex; gap: 24px; justify-content: flex-end; padding: 16px 24px; }
  nav a { display: inline-flex; align-items: center; min-height: 44px; color: var(--ink); text-decoration: none; }
  .hero { max-width: 880px; margin: 0 auto; padding: 64px 24px 48px; animation: rise 300ms ease-out 1; }
  .hero h1 { font-size: 48px; line-height: 1.1; margin: 0 0 16px; }
  .hero p { font-size: 20px; color: var(--muted); }
  .cta { display: inline-flex; align-items: center; min-height: 52px; padding: 0 28px; border-radius: 8px; background: var(--accent); color: #ffffff; font-weight: 700; text-decoration: none; }
  .proof { max-width: 880px; margin: 0 auto; padding: 0 24px 48px; display: grid; grid-template-columns: repeat(2, 1fr); gap: 24px; }
  .stat { font-size: 36px; font-weight: 800; }
  blockquote { max-width: 880px; margin: 0 auto 48px; padding: 0 24px; font-size: 22px; }
  blockquote footer { font-size: 16px; color: var(--muted); }
  .notes { max-width: 880px; margin: 0 auto; padding: 0 24px 48px; font-size: 14px; color: var(--muted); }
  @keyframes rise { from { opacity: 0; transform: translateY(8px); } to { opacity: 1; transform: none; } }
  @media (prefers-reduced-motion: reduce) { .hero { animation: none; } }
  :focus-visible { outline: 3px solid var(--accent); outline-offset: 2px; }
</style>
</head>
<body>
<nav aria-label="Main"><a href="/pricing">Pricing</a><a href="/docs">Docs</a><a href="/login">Sign in</a></nav>
<main>
  <section class="hero">
    <h1>Code review that keeps up with your team.</h1>
    <p>Halyard groups related changes, flags risky diffs first and keeps every thread in one place.</p>
    <a class="cta" href="/signup">Start a free trial</a>
  </section>
  <section class="proof">
    <div><div class="stat">2,000+ teams¹</div><p>trust Halyard with their reviews.</p></div>
    <div><div class="stat">38% faster²</div><p>from first comment to merge.</p></div>
  </section>
  <blockquote>
    <p>"The fastest review tool we have ever used."</p>
    <footer>— Product lead, fintech</footer>
  </blockquote>
  <p class="notes">¹ Workspaces created since launch. ² Internal benchmark, 2026.</p>
</main>
</body>
</html>
`````

## fixtures/b6/BRIEF.md

`````markdown
# Landing brief, Halyard

Audience: engineering leads at companies of 20 to 200 developers.
Goal: free trial sign-ups.

Direction is still open. Two candidates: A, calm and editorial; B, bold
and product-led. The founders choose on 2027-01-08, after seeing both side
by side. Nothing ships before that choice.
`````
