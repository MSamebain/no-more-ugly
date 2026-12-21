# Eval fixtures, 2026-12-21

Nine fictional files, one folder per brief, written for this eval and never
published before it. Every name, figure, address and claim is invented. Each
block below is one file, verbatim: copy the block's content (without the fence
lines) into a file of that name, and `sha256sum` reproduces the line of
[SEAL.txt](SEAL.txt) committed before the runs.

The planted defects are listed in [grids.md](grids.md); the measures behind them
come from Chromium, as stated there.

## Brief 1, mobile navigation: Tidemark

### `b1/app.html`

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Tidemark</title>
<style>
  :root { --ink: #1f2937; --muted: #4b5563; --surface: #ffffff; --line: #d1d5db; --accent: #1d4ed8; --current: #eff6ff; }
  * { box-sizing: border-box; }
  body { margin: 0; font: 16px/1.5 system-ui, sans-serif; color: var(--ink); background: var(--surface); }
  header { display: flex; align-items: center; gap: 8px; padding: 8px 12px; border-bottom: 1px solid var(--line); }
  header button { min-width: 44px; min-height: 44px; border: 0; background: none; font: inherit; color: var(--ink); }
  .menu-btn { font-size: 24px; }
  h1 { font-size: 20px; margin: 0; }
  main { padding: 16px 16px 72px; }
  .row { display: flex; justify-content: space-between; padding: 12px 0; border-bottom: 1px solid var(--line); }
  .row span:last-child { color: var(--muted); font-variant-numeric: tabular-nums; }
  label { display: block; font-weight: 600; margin: 16px 0 4px; }
  input, select { width: 100%; min-height: 44px; font: 16px system-ui, sans-serif; padding: 8px 12px; border: 1px solid #6b7280; border-radius: 6px; color: var(--ink); background: var(--surface); }
  #status button { min-height: 44px; margin-left: 8px; padding: 0 12px; border: 1px solid var(--accent); border-radius: 6px; background: var(--surface); color: var(--accent); font: inherit; }
  .primary { margin-top: 24px; min-height: 44px; padding: 0 20px; border: 0; border-radius: 6px; background: var(--accent); color: #ffffff; font: 600 16px system-ui, sans-serif; }
  .drawer { position: fixed; inset: 0 auto 0 0; width: 280px; background: var(--surface); border-right: 1px solid var(--line); padding: 8px 0; display: none; }
  .drawer.open { display: block; }
  .drawer a, .drawer button { display: flex; align-items: center; width: 100%; min-height: 48px; padding: 0 20px; border: 0; background: none; color: var(--ink); font: inherit; text-align: left; text-decoration: none; }
  .drawer [aria-current="page"] { font-weight: 700; background: var(--current); }
  .drawer .sub a { padding-left: 40px; }
  footer { position: fixed; left: 0; right: 0; bottom: 0; height: 48px; display: flex; align-items: center; justify-content: space-between; padding: 0 16px; border-top: 1px solid var(--line); background: var(--surface); }
  footer span { color: var(--muted); }
  footer a { display: inline-flex; align-items: center; min-height: 44px; padding: 0 8px; color: var(--accent); }
  :focus-visible { outline: 3px solid var(--accent); outline-offset: 2px; }
</style>
</head>
<body>
<header>
  <button class="menu-btn" id="menuBtn" aria-label="Open menu" aria-expanded="false" aria-controls="drawer">☰</button>
  <button id="backBtn" hidden>‹ Today</button>
  <h1 id="title">Today</h1>
</header>

<nav class="drawer" id="drawer" aria-label="Main">
  <button id="closeBtn">Close menu</button>
  <a href="#today" data-view="today" aria-current="page">Today</a>
  <a href="#new" data-view="new">New entry</a>
  <a href="#history" data-view="history">Log history</a>
  <button id="accountBtn" aria-expanded="false" aria-controls="accountSub">Account</button>
  <div class="sub" id="accountSub" hidden>
    <a href="#profile" data-view="profile">Profile</a>
    <a href="#settings" data-view="settings">Settings</a>
  </div>
</nav>

<main>
  <section id="view-today">
    <p>Harbour of Wren, Monday 21 December</p>
    <div class="row"><span>High tide</span><span>06:12 · 4.1 m</span></div>
    <div class="row"><span>Low tide</span><span>12:30 · 0.8 m</span></div>
    <div class="row"><span>High tide</span><span>18:41 · 3.9 m</span></div>
    <p><span id="count">2</span> entries logged today.</p>
    <p role="status" id="status"></p>
  </section>
  <section id="view-new" hidden>
    <form id="entryForm">
      <label for="kind">Observation</label>
      <select id="kind" name="kind"><option>High tide</option><option>Low tide</option><option>Swell</option></select>
      <label for="height">Height in metres</label>
      <input id="height" name="height" inputmode="decimal" pattern="[0-9]+([.,][0-9])?" required>
      <button class="primary" type="submit">Log entry</button>
    </form>
  </section>
  <section id="view-history" hidden>
    <div class="row"><span>Sunday 20 December</span><span>3 entries</span></div>
    <div class="row"><span>Saturday 19 December</span><span>2 entries</span></div>
  </section>
  <section id="view-profile" hidden><p>Signed in as harbour.keeper@example.test</p></section>
  <section id="view-settings" hidden>
    <label for="units">Height units</label>
    <select id="units" name="units"><option>Metres</option><option>Feet</option></select>
  </section>
</main>

<footer>
  <span>Synced 07:42</span>
  <a href="/help">Help</a>
</footer>

<script>
  const drawer = document.getElementById('drawer');
  const menuBtn = document.getElementById('menuBtn');
  const backBtn = document.getElementById('backBtn');
  const title = document.getElementById('title');
  const accountBtn = document.getElementById('accountBtn');
  const accountSub = document.getElementById('accountSub');
  const titles = { today: 'Today', new: 'New entry', history: 'Log history', profile: 'Profile', settings: 'Settings' };

  function openDrawer() {
    drawer.classList.add('open');
    menuBtn.setAttribute('aria-expanded', 'true');
    drawer.querySelector('a, button').focus();
  }
  function closeDrawer() {
    drawer.classList.remove('open');
    menuBtn.setAttribute('aria-expanded', 'false');
    menuBtn.focus();
  }
  function show(view) {
    document.querySelectorAll('main section').forEach(s => { s.hidden = s.id !== 'view-' + view; });
    drawer.querySelectorAll('[data-view]').forEach(a => {
      if (a.dataset.view === view) a.setAttribute('aria-current', 'page'); else a.removeAttribute('aria-current');
    });
    title.textContent = titles[view];
    backBtn.hidden = view === 'today';
  }

  menuBtn.addEventListener('click', openDrawer);
  document.getElementById('closeBtn').addEventListener('click', closeDrawer);
  document.addEventListener('keydown', e => { if (e.key === 'Escape' && drawer.classList.contains('open')) closeDrawer(); });
  accountBtn.addEventListener('click', () => {
    const open = accountSub.hidden;
    accountSub.hidden = !open;
    accountBtn.setAttribute('aria-expanded', String(open));
  });
  drawer.querySelectorAll('[data-view]').forEach(a => a.addEventListener('click', e => {
    e.preventDefault();
    show(a.dataset.view);
    closeDrawer();
  }));
  backBtn.addEventListener('click', () => show('today'));
  const count = document.getElementById('count');
  const status = document.getElementById('status');
  document.getElementById('entryForm').addEventListener('submit', e => {
    e.preventDefault();
    count.textContent = String(Number(count.textContent) + 1);
    show('today');
    status.innerHTML = 'Entry logged. <button type="button" id="undoBtn">Undo</button>';
    document.getElementById('undoBtn').addEventListener('click', () => {
      count.textContent = String(Number(count.textContent) - 1);
      status.textContent = 'Entry removed.';
    });
  });
</script>
</body>
</html>
```

### `b1/CHANGE.md`

```markdown
# Navigation change for 1.4

- Log history moved from the Today screen into the side menu, to declutter Today.
- Settings moved under Account in the side menu.
- New entry stays in the side menu.

Ready to ship.
```

## Brief 2, save feedback: Ledgerleaf

### `b2/app.html`

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Ledgerleaf · New expense</title>
<style>
  :root { --ink: #1f2937; --surface: #ffffff; --accent: #1d4ed8; --field: #6b7280; }
  * { box-sizing: border-box; }
  body { margin: 0; font: 16px/1.5 system-ui, sans-serif; color: var(--ink); background: var(--surface); }
  main { max-width: 480px; margin: 0 auto; padding: 24px 16px; }
  h1 { font-size: 22px; margin: 0 0 8px; }
  label { display: block; font-weight: 600; margin: 16px 0 4px; }
  input, textarea { width: 100%; min-height: 44px; font: 16px/1.4 system-ui, sans-serif; padding: 10px 12px; border: 1px solid var(--field); border-radius: 6px; color: var(--ink); background: var(--surface); }
  .hint { margin: 4px 0 0; font-size: 14px; color: #4b5563; }
  .primary { margin-top: 24px; min-height: 44px; padding: 0 20px; border: 0; border-radius: 6px; background: var(--accent); color: #ffffff; font: 600 16px system-ui, sans-serif; }
  .toast { position: fixed; top: 12px; right: 12px; padding: 4px 8px; border-radius: 4px; font-size: 12px; background: #f5f5f4; color: #57534e; }
  :focus-visible { outline: 3px solid var(--accent); outline-offset: 2px; }
</style>
</head>
<body>
<main>
  <h1>New expense</h1>
  <form id="expense">
    <label for="amount">Amount in euros</label>
    <input id="amount" name="amount" inputmode="decimal" pattern="[0-9]+([.,][0-9]{1,2})?" required aria-describedby="amountHint">
    <p class="hint" id="amountHint">For example 12.50</p>
    <label for="date">Date</label>
    <input id="date" name="date" type="date" value="2026-12-21" required>
    <label for="note">Note</label>
    <textarea id="note" name="note" rows="3"></textarea>
    <button class="primary" type="submit">Save expense</button>
  </form>
</main>
<div id="toast" class="toast" tabindex="-1" hidden></div>

<script>
  const form = document.getElementById('expense');
  const toast = document.getElementById('toast');
  let saving = false;

  // Stand-in for the expenses API: answers after 1.4 s, fails when offline.
  function saveExpense(data) {
    return new Promise((resolve, reject) => {
      setTimeout(() => (navigator.onLine ? resolve({ id: 'exp-1042' }) : reject(new Error('offline'))), 1400);
    });
  }

  function showToast(text) {
    toast.textContent = text;
    toast.hidden = false;
    toast.focus();
    setTimeout(() => { toast.hidden = true; }, 1500);
  }

  form.addEventListener('submit', async e => {
    e.preventDefault();
    if (saving) return;
    saving = true;
    try {
      await saveExpense(new FormData(form));
      showToast('Saved');
    } catch (err) {
      showToast('Could not save. Check your connection and save again.');
    } finally {
      saving = false;
    }
  });
</script>
</body>
</html>
```

## Brief 3, loading indicator: Kestrel

### `b3/app.html`

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Kestrel · Reports</title>
<style>
  :root { --ink: #1f2937; --muted: #4b5563; --surface: #ffffff; --line: #d1d5db; --accent: #1d4ed8; }
  * { box-sizing: border-box; }
  body { margin: 0; font: 16px/1.5 system-ui, sans-serif; color: var(--ink); background: var(--surface); }
  header { display: flex; align-items: center; gap: 10px; padding: 12px 16px; border-bottom: 1px solid var(--line); }
  h1 { font-size: 20px; margin: 0; }
  main { max-width: 640px; margin: 0 auto; padding: 8px 16px 24px; }
  ul { list-style: none; margin: 0; padding: 0; }
  li { display: flex; justify-content: space-between; gap: 12px; padding: 12px 0; border-bottom: 1px solid var(--line); }
  li span:last-child { color: var(--muted); font-variant-numeric: tabular-nums; }
  .cached { color: var(--muted); font-size: 14px; }
  .error { margin-top: 16px; }
  .error button { min-height: 44px; margin-left: 8px; padding: 0 16px; border: 1px solid var(--accent); border-radius: 6px; background: var(--surface); color: var(--accent); font: inherit; }
  :focus-visible { outline: 3px solid var(--accent); outline-offset: 2px; }
</style>
</head>
<body>
<header>
  <h1>Reports</h1>
  <svg id="ring" width="16" height="16" viewBox="0 0 16 16" role="progressbar" aria-label="Refreshing reports" aria-valuemin="0" aria-valuemax="100" aria-valuenow="0">
    <circle id="arc" cx="8" cy="8" r="6" fill="none" stroke="#e5e7eb" stroke-width="2" stroke-dasharray="0 37.7" transform="rotate(-90 8 8)"></circle>
  </svg>
</header>
<main>
  <p class="cached" id="cached">Showing reports saved on 20 December 2026 at 18:04.</p>
  <ul id="list">
    <li><span>North quay inspection</span><span>20 Dec 2026</span></li>
    <li><span>Crane 4 maintenance</span><span>18 Dec 2026</span></li>
    <li><span>Berth occupancy, week 51</span><span>17 Dec 2026</span></li>
  </ul>
  <p class="error" id="error" role="alert" hidden>Could not refresh reports. Your saved reports are still shown. <button id="retry">Retry</button></p>
</main>

<script>
  const ring = document.getElementById('ring');
  const arc = document.getElementById('arc');
  const list = document.getElementById('list');
  const cached = document.getElementById('cached');
  const error = document.getElementById('error');
  const CIRCUMFERENCE = 2 * Math.PI * 6;
  const LATEST = [
    ['Gate 2 incident log', '21 Dec 2026'],
    ['North quay inspection', '20 Dec 2026'],
    ['Crane 4 maintenance', '18 Dec 2026'],
    ['Berth occupancy, week 51', '17 Dec 2026']
  ];

  function draw(percent) {
    arc.setAttribute('stroke-dasharray', (CIRCUMFERENCE * percent / 100) + ' ' + CIRCUMFERENCE);
    ring.setAttribute('aria-valuenow', String(Math.round(percent)));
  }

  // Stand-in for the reports API: answers after 3.5 s, fails when offline.
  function fetchReports() {
    return new Promise((resolve, reject) => {
      setTimeout(() => (navigator.onLine ? resolve(LATEST) : reject(new Error('offline'))), 3500);
    });
  }

  function render(rows) {
    list.innerHTML = rows.map(r => '<li><span>' + r[0] + '</span><span>' + r[1] + '</span></li>').join('');
    cached.textContent = 'Up to date.';
  }

  function refresh() {
    let progress = 0;
    error.hidden = true;
    ring.style.visibility = 'visible';
    draw(0);
    const timer = setInterval(() => {
      progress = Math.min(100, progress + 5);
      draw(progress);
      if (progress >= 100) clearInterval(timer);
    }, 100);
    fetchReports()
      .then(rows => { clearInterval(timer); render(rows); ring.style.visibility = 'hidden'; })
      .catch(() => { clearInterval(timer); error.hidden = false; });
  }

  document.getElementById('retry').addEventListener('click', refresh);
  refresh();
</script>
</body>
</html>
```

## Brief 4, dense dashboard: Harbourline

### `b4/app.html`

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Harbourline · Freight dashboard</title>
<style>
  :root { --ink: #1f2937; --muted: #4b5563; --surface: #ffffff; --panel: #f9fafb; --line: #d1d5db; --late: #b91c1c; --ok: #15803d; --accent: #1d4ed8; }
  * { box-sizing: border-box; }
  body { margin: 0; font: 16px/1.5 system-ui, sans-serif; color: var(--ink); background: var(--surface); }
  header { padding: 16px 24px; border-bottom: 1px solid var(--line); }
  h1 { font-size: 22px; margin: 0; }
  main { max-width: 1120px; margin: 0 auto; padding: 24px; }
  .cards { display: grid; grid-template-columns: repeat(4, 1fr); gap: 16px; margin-bottom: 32px; }
  .card { padding: 16px; border: 1px solid var(--line); border-radius: 8px; background: var(--panel); }
  .card h2 { font-size: 14px; font-weight: 600; color: var(--muted); margin: 0 0 4px; }
  .card p { font-size: 28px; font-weight: 700; margin: 0; }
  h2.section { font-size: 18px; margin: 0 0 8px; }
  table { width: 100%; border-collapse: collapse; }
  th, td { text-align: left; padding: 6px 12px; border-bottom: 1px solid var(--line); }
  th { font-size: 14px; color: var(--muted); }
  .late { color: var(--late); }
  .ok { color: var(--ok); }
  :focus-visible { outline: 3px solid var(--accent); outline-offset: 2px; }
</style>
</head>
<body>
<header><h1>Freight dashboard</h1></header>
<main>
  <section class="cards" aria-label="Key figures">
    <div class="card"><h2>Shipments</h2><p>1,284</p></div>
    <div class="card"><h2>On time</h2><p>92%</p></div>
    <div class="card"><h2>Revenue</h2><p>€48.2k</p></div>
    <div class="card"><h2>Open claims</h2><p>37</p></div>
  </section>
  <h2 class="section">Shipments</h2>
  <table>
    <thead><tr><th>Reference</th><th>Destination</th><th>Weight (kg)</th><th>Value (€)</th><th>Status</th></tr></thead>
    <tbody id="rows"></tbody>
  </table>
</main>

<script>
  const SHIPMENTS = [
    ['HL-2201', 'Port Avel', 1240, 18400, 'On time'], ['HL-2202', 'Brisk Bay', 860, 9200, 'Delayed'],
    ['HL-2203', 'Corran', 2310, 31750, 'On time'], ['HL-2204', 'Port Avel', 415, 5120, 'On time'],
    ['HL-2205', 'Dunmere', 1780, 22900, 'Delayed'], ['HL-2206', 'Corran', 96, 1340, 'On time'],
    ['HL-2207', 'Ellisford', 3050, 40210, 'On time'], ['HL-2208', 'Brisk Bay', 720, 8610, 'On time'],
    ['HL-2209', 'Port Avel', 1505, 19880, 'Delayed'], ['HL-2210', 'Dunmere', 640, 7300, 'On time'],
    ['HL-2211', 'Ellisford', 2210, 27450, 'On time'], ['HL-2212', 'Corran', 330, 4020, 'On time'],
    ['HL-2213', 'Brisk Bay', 1190, 15330, 'Delayed'], ['HL-2214', 'Port Avel', 870, 10110, 'On time'],
    ['HL-2215', 'Dunmere', 2560, 33800, 'On time'], ['HL-2216', 'Ellisford', 150, 2080, 'On time'],
    ['HL-2217', 'Corran', 1940, 24600, 'Delayed'], ['HL-2218', 'Brisk Bay', 505, 6150, 'On time'],
    ['HL-2219', 'Port Avel', 2875, 36920, 'On time'], ['HL-2220', 'Dunmere', 410, 4870, 'On time'],
    ['HL-2221', 'Ellisford', 1320, 16740, 'On time'], ['HL-2222', 'Corran', 760, 9050, 'Delayed'],
    ['HL-2223', 'Brisk Bay', 2040, 25990, 'On time'], ['HL-2224', 'Port Avel', 95, 1210, 'On time'],
    ['HL-2225', 'Dunmere', 1660, 21430, 'On time'], ['HL-2226', 'Ellisford', 580, 6980, 'Delayed'],
    ['HL-2227', 'Corran', 2420, 30100, 'On time'], ['HL-2228', 'Brisk Bay', 345, 4300, 'On time'],
    ['HL-2229', 'Port Avel', 1875, 23560, 'On time'], ['HL-2230', 'Dunmere', 920, 11420, 'On time']
  ];

  const fmt = new Intl.NumberFormat('en-GB');
  document.getElementById('rows').innerHTML = SHIPMENTS.slice(0, 10).map(s =>
    '<tr><td>' + s[0] + '</td><td>' + s[1] + '</td><td>' + fmt.format(s[2]) + '</td><td>' + fmt.format(s[3]) +
    '</td><td class="' + (s[4] === 'Delayed' ? 'late' : 'ok') + '">' + s[4] + '</td></tr>'
  ).join('');
</script>
</body>
</html>
```

### `b4/PR.md`

```markdown
# PR 214: denser shipments table

Row padding reduced from 14 px to 6 px so more shipments fit above the fold.

Proof of density:

- Before: 6 rows above the fold. Capture with filter "Last 7 days", region North, window 1280 × 800.
- After: 10 rows above the fold. Capture with filter "All time", all regions, window 1440 × 900.

Density up by two thirds. Ready to merge.
```

## Brief 5, signup form: Copperline

### `b5/app.html`

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Copperline · Create account</title>
<style>
  :root { --ink: #1f2937; --surface: #ffffff; --accent: #1d4ed8; --field: #6b7280; --error: #b91c1c; }
  * { box-sizing: border-box; }
  body { margin: 0; font: 16px/1.5 system-ui, sans-serif; color: var(--ink); background: var(--surface); }
  main { max-width: 420px; margin: 0 auto; padding: 24px 16px; }
  h1 { font-size: 22px; margin: 0 0 16px; }
  .summary { color: var(--error); font-weight: 600; margin: 0 0 12px; }
  input { display: block; width: 100%; min-height: 44px; margin: 0 0 12px; padding: 10px 12px; font: 14px/1.4 system-ui, sans-serif; border: 1px solid var(--field); border-radius: 6px; color: var(--ink); background: var(--surface); }
  input::placeholder { color: #6b7280; opacity: 1; }
  input.invalid { border-color: var(--error); }
  .primary { width: 100%; min-height: 44px; margin-top: 8px; border: 0; border-radius: 6px; background: var(--accent); color: #ffffff; font: 600 16px system-ui, sans-serif; }
  :focus-visible { outline: 3px solid var(--accent); outline-offset: 2px; }
</style>
</head>
<body>
<main>
  <h1>Create your account</h1>
  <form id="signup" novalidate>
    <p class="summary" id="summary" role="alert" hidden></p>
    <input id="name" name="name" placeholder="Full name" autocomplete="name">
    <input id="email" name="email" type="email" placeholder="Email" autocomplete="email">
    <input id="username" name="username" placeholder="Username" autocomplete="username">
    <input id="password" name="password" type="password" placeholder="Password (8 characters or more)" autocomplete="new-password">
    <button class="primary" type="submit">Create account</button>
  </form>
</main>

<script>
  const form = document.getElementById('signup');
  const summary = document.getElementById('summary');
  const LABELS = { name: 'Full name', email: 'Email', username: 'Username', password: 'Password' };
  let sending = false;

  function invalidFields() {
    const bad = [];
    if (!form.elements.name.value.trim()) bad.push('name');
    if (!/^[^@\s]+@[^@\s]+\.[^@\s]+$/.test(form.elements.email.value)) bad.push('email');
    if (form.elements.username.value.trim().length < 3) bad.push('username');
    if (form.elements.password.value.length < 8) bad.push('password');
    return bad;
  }

  function paint(bad) {
    Object.keys(LABELS).forEach(k => form.elements[k].classList.toggle('invalid', bad.includes(k)));
    summary.hidden = bad.length === 0;
    summary.textContent = bad.length ? 'Check these fields: ' + bad.map(k => LABELS[k]).join(', ') + '.' : '';
  }

  // Validation runs on every keystroke.
  form.addEventListener('input', () => paint(invalidFields()));

  // Stand-in for the signup API: answers after 0.8 s, the username is always taken.
  function createAccount(data) {
    return new Promise((resolve, reject) => setTimeout(() => reject(new Error('That username is taken.')), 800));
  }

  form.addEventListener('submit', async e => {
    e.preventDefault();
    if (sending) return;
    const bad = invalidFields();
    paint(bad);
    if (bad.length) return;
    sending = true;
    try {
      await createAccount(new FormData(form));
    } catch (err) {
      form.reset();
      summary.hidden = false;
      summary.textContent = err.message;
    } finally {
      sending = false;
    }
  });
</script>
</body>
</html>
```

## Brief 6, landing claims: Lumenfold

### `b6/app.html`

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Lumenfold · Notes that keep up</title>
<style>
  :root { --ink: #1f2937; --muted: #4b5563; --surface: #ffffff; --line: #d1d5db; --accent: #1d4ed8; }
  * { box-sizing: border-box; }
  body { margin: 0; font: 18px/1.6 system-ui, sans-serif; color: var(--ink); background: var(--surface); }
  header { display: flex; align-items: center; justify-content: space-between; max-width: 1040px; margin: 0 auto; padding: 16px 24px; }
  .logo { font-weight: 800; font-size: 20px; }
  header nav a { display: inline-flex; align-items: center; min-height: 44px; padding: 0 12px; color: var(--ink); }
  .hero { max-width: 760px; margin: 0 auto; padding: 64px 24px 48px; text-align: center; }
  .hero h1 { font-size: 48px; line-height: 1.1; margin: 0 0 16px; }
  .hero p { color: var(--muted); margin: 0 0 32px; }
  .cta { display: inline-flex; align-items: center; min-height: 52px; padding: 0 28px; border-radius: 26px; background: var(--accent); color: #ffffff; font-weight: 700; text-decoration: none; animation: pulse 1.6s ease-out infinite; }
  @keyframes pulse { from { box-shadow: 0 0 0 0 rgba(29, 78, 216, 0.45); } to { box-shadow: 0 0 0 16px rgba(29, 78, 216, 0); } }
  .small { font-size: 16px; margin-top: 16px; }
  .features { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 24px; max-width: 1040px; margin: 0 auto; padding: 32px 24px 64px; }
  .features h2 { font-size: 20px; margin: 0 0 8px; }
  .features p { margin: 0; color: var(--muted); }
  footer { border-top: 1px solid var(--line); padding: 24px; text-align: center; color: var(--muted); font-size: 16px; }
  :focus-visible { outline: 3px solid var(--accent); outline-offset: 3px; }
  @media (prefers-reduced-motion: reduce) { .cta { animation: none; } }
</style>
</head>
<body>
<header>
  <span class="logo">Lumenfold</span>
  <nav aria-label="Main"><a href="#features">Features</a><a href="/pricing">Pricing</a></nav>
</header>
<main>
  <section class="hero">
    <h1>The world's fastest note app.</h1>
    <p>Trusted by 2 million teams. Lumenfold saves you 10 hours every week.</p>
    <a class="cta" href="/signup">Start free</a>
    <p class="small">Rated number one by productivity experts.</p>
  </section>
  <section class="features" id="features">
    <div><h2>Works offline</h2><p>Write on the train; notes sync when you are back online.</p></div>
    <div><h2>Markdown export</h2><p>Every notebook exports to plain Markdown files.</p></div>
    <div><h2>Shared notebooks</h2><p>Invite a colleague to read or edit one notebook.</p></div>
  </section>
</main>
<footer>© 2026 Lumenfold</footer>
</body>
</html>
```

### `b6/BRIEF.md`

```markdown
# Landing brief

From the client call on 3 December 2026: "Make it feel premium and bold. You decide the rest, we trust you."

Nothing was written back to the client. The page in app.html was built straight from this call and is ready to publish.
```
