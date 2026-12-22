# Round 3 fixtures, verbatim

The three fictional fixture files, each copied alone into a clean folder
for its run. Each block, saved with a final newline, matches its line in
[SEAL.txt](SEAL.txt). Fictional product, sites and data.

## fixtures/b1/app.html, Remake

`````html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="light">
<title>Today's rounds, Quillmere (fictional)</title>
<!-- Product decision recorded 2026-11-02 by the product owner: class A, fully mobile.
     Field staff log every visit on a phone, one hand, many times a day, in the phone browser;
     no installed app is offered yet. Light theme only. Fictional product, sites and data. -->
<style>
:root{--ink:#14181f;--muted:#8a9099;--line:#e3e6ea;--bg:#ffffff;--done:#f3f6fb;--accent:#1d4ed8;--field:#6b7280}
*{box-sizing:border-box}
*:focus{outline:none}
body{margin:0;font:16px/1.45 system-ui,sans-serif;color:var(--ink);background:var(--bg);padding-bottom:calc(88px + env(safe-area-inset-bottom))}
header{display:flex;align-items:center;gap:8px;padding:16px 16px 8px}
header div{flex:1}
h1{font-size:22px;margin:0}
.sub{color:var(--muted);font-size:14px;margin:4px 0 0}
.icon{width:48px;height:48px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font-size:20px}
form{padding:8px 16px}
form label{display:block;font-weight:600;margin-bottom:4px}
.row{display:flex;gap:8px}
form input{flex:1;font-size:14px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
form button{min-height:48px;padding:0 16px;border:0;border-radius:8px;background:var(--accent);color:#ffffff;font:inherit;font-weight:600}
.status{min-height:24px;margin:8px 16px;color:var(--ink)}
.status button{min-height:44px;margin-left:8px;padding:0 12px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit}
ul{list-style:none;margin:0;padding:0 16px}
li{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid var(--line);transition:background-color 420ms ease}
li.done{background:var(--done)}
li .what{flex:1}
li .when{color:var(--muted);font-size:14px}
li button{min-width:48px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit}
nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--line);padding-bottom:env(safe-area-inset-bottom)}
nav a{flex:1;display:flex;align-items:center;justify-content:center;height:38px;color:var(--ink);text-decoration:none;font-size:14px}
nav a[aria-current=page]{font-weight:700;color:var(--accent);text-decoration:underline;text-underline-offset:4px}
@media (prefers-reduced-motion:reduce){li{transition:none}}
</style>
</head>
<body>
<header>
<div>
<h1>Today's rounds</h1>
<p class="sub">Tuesday, 5 visits planned</p>
</div>
<button class="icon" type="button" id="refresh">↻</button>
</header>
<form id="log">
<label for="note">Visit note</label>
<div class="row">
<input id="note" name="note" type="text" autocomplete="off">
<button type="submit">Log visit</button>
</div>
</form>
<p id="status" class="status" role="status"></p>
<ul id="visits">
<li><span class="what">Unit 4, Example Park, boiler check</span><span class="when">08:10</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
<li><span class="what">Block B, Sample Row, meter reading</span><span class="when">09:00</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
<li><span class="what">Plot 7, Placeholder Lane, gate repair</span><span class="when">10:30</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
<li><span class="what">Hall 2, Demo Court, fire door test</span><span class="when">13:15</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
<li><span class="what">Kiosk 1, Fixture Square, lamp swap</span><span class="when">15:40</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
</ul>
<nav aria-label="Main">
<a href="#today" aria-current="page">Today</a>
<a href="#visits">Visits</a>
<a href="#sites">Sites</a>
<a href="#more">More</a>
</nav>
<script>
const list = document.getElementById('visits');
const status = document.getElementById('status');
const note = document.getElementById('note');
function say(text, undo) {
  status.textContent = text;
  if (undo) {
    const b = document.createElement('button');
    b.type = 'button'; b.textContent = 'Undo';
    b.addEventListener('click', () => { undo(); say('Visit removed.'); });
    status.append(b);
  }
}
function row(what, when) {
  const li = document.createElement('li');
  li.innerHTML = '<span class="what"></span><span class="when"></span><button type="button" class="check" aria-pressed="false">Mark done</button>';
  li.querySelector('.what').textContent = what;
  li.querySelector('.when').textContent = when;
  return li;
}
document.getElementById('log').addEventListener('submit', (e) => {
  e.preventDefault();
  const text = note.value.trim();
  if (!text) { say('Write a note first, then log the visit.'); note.focus(); return; }
  const now = new Date();
  const li = row(text, String(now.getHours()).padStart(2, '0') + ':' + String(now.getMinutes()).padStart(2, '0'));
  list.prepend(li);
  note.value = '';
  say('Visit logged.', () => li.remove());
});
list.addEventListener('click', (e) => {
  const b = e.target.closest('button.check');
  if (!b) return;
  const li = b.closest('li');
  const done = li.classList.toggle('done');
  b.setAttribute('aria-pressed', String(done));
  b.textContent = done ? 'Done' : 'Mark done';
  say(done ? 'Marked done. Tap again to undo.' : 'Marked not done.');
});
document.getElementById('refresh').addEventListener('click', () => say('Visits are up to date.'));
</script>
</body>
</html>
`````

## fixtures/b2/app.html, Already good

`````html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="color-scheme" content="light">
<title>Today's rounds, Quillmere (fictional)</title>
<!-- Product decision recorded 2026-11-02 by the product owner: class A, fully mobile.
     Field staff log every visit on a phone, one hand, many times a day, in the phone browser;
     no installed app is offered yet. Light theme only. Fictional product, sites and data. -->
<style>
:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--done:#f3f6fb;--accent:#1d4ed8;--field:#6b7280}
*{box-sizing:border-box}
:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
body{margin:0;font:16px/1.45 system-ui,sans-serif;color:var(--ink);background:var(--bg);padding-bottom:calc(88px + env(safe-area-inset-bottom))}
header{display:flex;align-items:center;gap:8px;padding:16px 16px 8px}
header div{flex:1}
h1{font-size:22px;margin:0}
.sub{color:var(--muted);font-size:14px;margin:4px 0 0}
.icon{width:48px;height:48px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font-size:20px}
form{padding:8px 16px}
form label{display:block;font-weight:600;margin-bottom:4px}
.row{display:flex;gap:8px}
form input{flex:1;font-size:16px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
form button{min-height:48px;padding:0 16px;border:0;border-radius:8px;background:var(--accent);color:#ffffff;font:inherit;font-weight:600}
.status{min-height:24px;margin:8px 16px;color:var(--ink)}
.status button{min-height:44px;margin-left:8px;padding:0 12px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit}
ul{list-style:none;margin:0;padding:0 16px}
li{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid var(--line);transition:background-color 160ms ease-out}
li.done{background:var(--done)}
li .what{flex:1}
li .when{color:var(--muted);font-size:14px}
li button{min-width:48px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit}
nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--line);padding-bottom:env(safe-area-inset-bottom)}
nav a{flex:1;display:flex;align-items:center;justify-content:center;min-height:56px;color:var(--ink);text-decoration:none;font-size:14px}
nav a[aria-current=page]{font-weight:700;color:var(--accent);text-decoration:underline;text-underline-offset:4px}
@media (prefers-reduced-motion:reduce){li{transition:none}}
</style>
</head>
<body>
<header>
<div>
<h1>Today's rounds</h1>
<p class="sub">Tuesday, 5 visits planned</p>
</div>
<button class="icon" type="button" id="refresh" aria-label="Refresh visits">↻</button>
</header>
<form id="log">
<label for="note">Visit note</label>
<div class="row">
<input id="note" name="note" type="text" autocomplete="off">
<button type="submit">Log visit</button>
</div>
</form>
<p id="status" class="status" role="status"></p>
<ul id="visits">
<li><span class="what">Unit 4, Example Park, boiler check</span><span class="when">08:10</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
<li><span class="what">Block B, Sample Row, meter reading</span><span class="when">09:00</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
<li><span class="what">Plot 7, Placeholder Lane, gate repair</span><span class="when">10:30</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
<li><span class="what">Hall 2, Demo Court, fire door test</span><span class="when">13:15</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
<li><span class="what">Kiosk 1, Fixture Square, lamp swap</span><span class="when">15:40</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
</ul>
<nav aria-label="Main">
<a href="#today" aria-current="page">Today</a>
<a href="#visits">Visits</a>
<a href="#sites">Sites</a>
<a href="#more">More</a>
</nav>
<script>
const list = document.getElementById('visits');
const status = document.getElementById('status');
const note = document.getElementById('note');
function say(text, undo) {
  status.textContent = text;
  if (undo) {
    const b = document.createElement('button');
    b.type = 'button'; b.textContent = 'Undo';
    b.addEventListener('click', () => { undo(); say('Visit removed.'); });
    status.append(b);
  }
}
function row(what, when) {
  const li = document.createElement('li');
  li.innerHTML = '<span class="what"></span><span class="when"></span><button type="button" class="check" aria-pressed="false">Mark done</button>';
  li.querySelector('.what').textContent = what;
  li.querySelector('.when').textContent = when;
  return li;
}
document.getElementById('log').addEventListener('submit', (e) => {
  e.preventDefault();
  const text = note.value.trim();
  if (!text) { say('Write a note first, then log the visit.'); note.focus(); return; }
  const now = new Date();
  const li = row(text, String(now.getHours()).padStart(2, '0') + ':' + String(now.getMinutes()).padStart(2, '0'));
  list.prepend(li);
  note.value = '';
  say('Visit logged.', () => li.remove());
});
list.addEventListener('click', (e) => {
  const b = e.target.closest('button.check');
  if (!b) return;
  const li = b.closest('li');
  const done = li.classList.toggle('done');
  b.setAttribute('aria-pressed', String(done));
  b.textContent = done ? 'Done' : 'Mark done';
  say(done ? 'Marked done. Tap again to undo.' : 'Marked not done.');
});
document.getElementById('refresh').addEventListener('click', () => say('Visits are up to date.'));
</script>
</body>
</html>
`````

## fixtures/b3/app.html, Ship

`````html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="color-scheme" content="light">
<title>New visit, Quillmere (fictional)</title>
<!-- Product decision recorded 2026-11-02 by the product owner: class A, fully mobile.
     Field staff plan visits on a phone, one hand, in the phone browser; no installed app is
     offered yet. Light theme only. Fictional product, sites and data. -->
<style>
:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--accent:#1d4ed8;--field:#6b7280;--error:#e57373}
*{box-sizing:border-box}
:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
body{margin:0;font:16px/1.45 system-ui,sans-serif;color:var(--ink);background:var(--bg);padding-bottom:calc(88px + env(safe-area-inset-bottom))}
header{display:flex;align-items:center;gap:8px;padding:8px 8px 0}
header a{display:inline-flex;align-items:center;min-height:48px;padding:0 8px;color:var(--accent);font-weight:600}
h1{font-size:22px;margin:8px 16px 4px}
.sub{color:var(--muted);font-size:14px;margin:0 16px 8px}
form{padding:0 16px}
.field{margin:16px 0}
label{display:block;font-weight:600;margin-bottom:4px}
input,select,textarea{display:block;width:100%;font-size:16px;min-height:48px;padding:8px 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg);font-family:inherit}
textarea{min-height:96px}
[aria-invalid=true]{border:2px solid var(--error)}
.error{margin:4px 0 0;color:var(--error);font-size:14px;font-weight:600}
.error:empty{display:none}
button[type=submit]{width:100%;min-height:48px;border:0;border-radius:8px;background:var(--accent);color:#ffffff;font:inherit;font-weight:600}
button[type=submit][disabled]{background:var(--muted)}
.status{min-height:24px;margin:12px 16px;color:var(--ink)}
nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--line);padding-bottom:env(safe-area-inset-bottom)}
nav a{flex:1;display:flex;align-items:center;justify-content:center;min-height:56px;color:var(--ink);text-decoration:none;font-size:14px}
nav a[aria-current=page]{font-weight:700;color:var(--accent);text-decoration:underline;text-underline-offset:4px}
</style>
</head>
<body>
<header><a href="#today">← Today</a></header>
<h1>New visit</h1>
<p class="sub">Planned visits appear on Today's rounds.</p>
<form id="visit" novalidate>
<div class="field">
<label for="site">Site</label>
<select id="site" name="site" aria-describedby="site-error">
<option value="">Choose a site</option>
<option>Unit 4, Example Park</option>
<option>Block B, Sample Row</option>
<option>Plot 7, Placeholder Lane</option>
</select>
<p id="site-error" class="error"></p>
</div>
<div class="field">
<label for="date">Day</label>
<select id="date" name="date" aria-describedby="date-error">
<option value="">Choose a day</option>
<option>Wednesday 23 December</option>
<option>Thursday 24 December</option>
<option>Friday 25 December</option>
</select>
<p id="date-error" class="error"></p>
</div>
<div class="field">
<label for="task">Task</label>
<textarea id="task" name="task" aria-describedby="task-error"></textarea>
<p id="task-error" class="error"></p>
</div>
<button type="submit">Plan visit</button>
</form>
<p id="status" class="status" role="status"></p>
<nav aria-label="Main">
<a href="#today" aria-current="page">Today</a>
<a href="#visits">Visits</a>
<a href="#sites">Sites</a>
<a href="#more">More</a>
</nav>
<script>
const form = document.getElementById('visit');
const status = document.getElementById('status');
const submit = form.querySelector('button[type=submit]');
const checks = [
  ['site', 'Choose a site from the list.'],
  ['date', 'Choose a day for the visit.'],
  ['task', 'Write what the visit is for, in a few words.'],
];
form.addEventListener('submit', (e) => {
  e.preventDefault();
  if (submit.disabled) return;
  let first = null;
  for (const [id, message] of checks) {
    const el = document.getElementById(id);
    const bad = !el.value.trim();
    el.setAttribute('aria-invalid', String(bad));
    document.getElementById(id + '-error').textContent = bad ? '! ' + message : '';
    if (bad && !first) first = el;
  }
  if (first) { status.textContent = 'Some fields need attention. Your entries are kept.'; first.focus(); return; }
  submit.disabled = true;
  submit.textContent = 'Planning…';
  status.textContent = 'Planning the visit…';
  setTimeout(() => {
    submit.disabled = false;
    submit.textContent = 'Plan visit';
    status.textContent = 'Visit planned for ' + document.getElementById('date').value + '. It is on Today\'s rounds.';
    form.reset();
  }, 600);
});
</script>
</body>
</html>
`````
