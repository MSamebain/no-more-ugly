# Fixtures of the exceptions measure, verbatim

Seven fictional screens, one per card, written for this measure and never
published before it. Each block, saved with a final newline as
`<name>/app.html`, matches its line in [SEAL.txt](SEAL.txt). The planted
elements are in [grids.md](grids.md). The other measures reuse published
fixtures, whose hashes are in the same seal: the
[AI conversation case](../../cases/2026-12-21-ai-conversation/fixture.md),
[round 1, brief 1](../2026-12-21-claude-code/fixtures.md), the
[agent trial](../../trials/2026-12-21-claude-code/fixture.md) and
[round 3](../2026-12-22-claude-code-round-3/fixtures.md).

## e001, NMU-001

`````html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="light">
<title>Garden plan, Fernlow Allotments (fictional)</title>
<!-- Product decision recorded 2026-11-04 by the product owner: class A, fully mobile, used on
     phones in the garden, in the phone browser. Light theme only. No fixed bar.
     Fictional product, people and data. -->
<style>
*{box-sizing:border-box}
body{margin:0;padding:16px;font:16px/1.5 system-ui,sans-serif;color:#1c2420;background:#fff}
h1{font-size:22px;margin:0 0 8px}
h2{font-size:18px;margin:24px 0 8px}
p{margin:0 0 12px}
a{color:#1f5c3a}
:focus-visible{outline:3px solid #1f5c3a;outline-offset:2px}
.btn{min-height:48px;padding:0 16px;border:1px solid #5d6b63;border-radius:8px;background:#fff;color:#1c2420;font:inherit}
.head{display:flex;align-items:center;justify-content:space-between}
.pen{width:28px;height:28px;padding:0;border:1px solid #5d6b63;border-radius:6px;background:#fff;color:#1c2420;font-size:14px}
.share{height:30px;padding:0 10px;border:1px solid #5d6b63;border-radius:6px;background:#fff;color:#1c2420;font:inherit;font-size:14px}
.plan{position:relative;width:320px;height:200px;border:2px solid #5d6b63;background:#f4f7f5}
.bed{position:absolute;padding:0;border:1px solid #1f5c3a;background:#dcebe2;color:#1c2420;font-size:12px;line-height:1}
.zoom{position:absolute;right:8px;top:8px;width:30px;height:30px;padding:0;border:1px solid #5d6b63;background:#fff;color:#1c2420;font-size:16px}
.check{display:block;margin:0 0 4px}
.own{appearance:none;width:22px;height:22px;margin:0;border:2px solid #1f5c3a;border-radius:4px;background:#fff}
.own:checked{background:#1f5c3a}
.more a{display:block;width:max-content;font-size:14px;line-height:20px}
</style>
</head>
<body>
<div class="head"><h1>Garden plan</h1><button class="pen" type="button" data-act="edit" aria-label="Edit plan">✎</button></div>
<p>Plan of the shared garden, drawn to scale, 1 cm for 1 m. Tap a bed to see what grows in it.</p>
<div class="plan" role="group" aria-label="Plan to scale, 16 by 10 metres">
  <button class="bed" type="button" style="left:20px;top:20px;width:80px;height:40px" data-bed="Bed 1, 4 by 2 metres: beans">Bed 1</button>
  <button class="bed" type="button" style="left:140px;top:30px;width:20px;height:20px" data-bed="Herb square, 1 by 1 metre: thyme" aria-label="Herb square, 1 by 1 metre">H</button>
  <button class="bed" type="button" style="left:40px;top:110px;width:120px;height:60px" data-bed="Bed 2, 6 by 3 metres: potatoes">Bed 2</button>
  <button class="zoom" type="button" data-act="zoom" aria-label="Zoom in on the plan">+</button>
</div>
<p id="detail" role="status"></p>
<button class="btn" type="button" data-act="edit">Edit plan</button>
<button class="share" type="button" data-act="share">Share plan</button>

<h2>Watering</h2>
<label class="check" for="rain">Skip watering when it rains</label>
<input type="checkbox" id="rain">
<label class="check" for="dusk">Remind me at dusk</label>
<input class="own" type="checkbox" id="dusk">

<h2>Before you dig</h2>
<p>Read <a href="#pipes">the pipe map</a> before you dig deeper than 30 cm: pipes run under the north path.</p>
<div class="more">
  <a href="#rules">Garden rules</a>
  <a href="#contact">Contact the wardens</a>
</div>
<script>
const detail = document.getElementById('detail');
document.querySelectorAll('[data-bed]').forEach((b) => b.addEventListener('click', () => { detail.textContent = b.dataset.bed; }));
document.querySelectorAll('[data-act]').forEach((b) => b.addEventListener('click', () => {
  const act = b.dataset.act;
  if (act === 'edit') { location.hash = 'edit'; detail.textContent = 'Editing the plan. Tap a bed to move it.'; }
  if (act === 'share') { location.hash = 'share'; detail.textContent = 'Link to this plan: garden.example.test/plan'; }
  if (act === 'zoom') document.querySelector('.plan').style.zoom = document.querySelector('.plan').style.zoom === '1.5' ? '1' : '1.5';
}));
</script>
</body>
</html>
`````

## e003, NMU-003

`````html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="light">
<title>Lending desk, Marrow Lane Library of Things (fictional)</title>
<!-- Product decision recorded 2026-11-04 by the product owner: class C, desktop assumed, mouse and
     keyboard, one desk computer. Light theme only. Fictional product, people and data. -->
<style>
*{box-sizing:border-box}
body{margin:0;font:16px/1.5 system-ui,sans-serif;color:#1d2230;background:#fff}
header{display:flex;align-items:baseline;gap:16px;padding:16px 24px;border-bottom:1px solid #c9cdd8}
.logo{font:800 28px/1 Georgia,serif;letter-spacing:-1px;color:#9fb6e8}
.tagline{color:#9aa3b5}
main{padding:24px;max-width:880px}
h1{font-size:24px;margin:0 0 16px}
.card{position:relative;overflow:hidden;padding:20px;border:1px solid #c9cdd8;border-radius:8px;margin-bottom:24px}
.words{position:absolute;inset:0;margin:0;font:700 44px/1.1 Georgia,serif;color:#f1f3f8;user-select:none;pointer-events:none}
.card>*:not(.words){position:relative}
.due{color:#a0a8b8}
button{min-height:40px;padding:0 16px;border:1px solid #1f3f8f;border-radius:6px;background:#1f3f8f;color:#fff;font:inherit}
button:disabled{border-color:#d5d9e3;background:#eef0f5;color:#a3aaba}
.second{border-color:#d5d9e3;background:#fff;color:#8e9cc4}
:focus-visible{outline:3px solid #1f3f8f;outline-offset:2px}
</style>
</head>
<body>
<header>
  <span class="logo" role="img" aria-label="Marrow Lane, logo">Marrow Lane</span>
  <span class="tagline">Desk open until 18:30 today</span>
</header>
<main>
  <h1>Lending desk</h1>
  <section class="card">
    <p class="words" aria-hidden="true">drill ladder tent kettle saw rope lamp pump drill tent lamp ladder rope saw kettle pump tent</p>
    <h2>Cordless drill, item 214</h2>
    <p>Borrowed by Ada Example.</p>
    <p class="due">Due back Tuesday 22 December</p>
    <p>One more renewal is possible after the drill has been checked at the desk.</p>
    <button type="button" id="checked">Mark as checked</button>
    <button type="button" id="renew" disabled>Renew loan</button>
    <button type="button" id="history" class="second">Show past loans</button>
    <p id="status" role="status"></p>
  </section>
</main>
<script>
const $ = (id) => document.getElementById(id);
$('checked').addEventListener('click', () => { $('renew').disabled = false; $('status').textContent = 'Checked. You can renew the loan.'; });
$('renew').addEventListener('click', () => { $('renew').disabled = true; $('status').textContent = 'Renewed until Tuesday 29 December.'; });
$('history').addEventListener('click', () => { $('status').textContent = 'Past loans: 2, from March to June 2026, desk records.'; });
</script>
</body>
</html>
`````

## e013, NMU-013

`````html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="light">
<title>Signal flags, Pellholm Sailing Club (fictional)</title>
<!-- Product decision recorded 2026-11-04 by the product owner: class C, desktop assumed, mouse and
     keyboard, club-room computer. Light theme only. The sign-in never says whether an address has
     an account. Fictional product, people and data. The fake server at the end refuses every
     sign-in, every invite code and every photo, so each error can be read. -->
<style>
*{box-sizing:border-box}
body{margin:0;padding:24px;font:16px/1.5 system-ui,sans-serif;color:#1b2430;background:#fff}
main{max-width:640px}
h1{font-size:24px;margin:0 0 16px}
h2{font-size:18px;margin:0 0 8px}
section{margin-bottom:24px;padding:16px;border:1px solid #c3cad4;border-radius:8px}
label{display:block;margin:8px 0 4px;font-weight:600}
input{width:100%;min-height:40px;padding:8px;border:1px solid #66707e;border-radius:6px;font:inherit}
button{min-height:40px;margin-top:12px;padding:0 16px;border:1px solid #17457a;border-radius:6px;background:#17457a;color:#fff;font:inherit}
button:disabled{background:#4a5563;border-color:#4a5563}
.error{margin:8px 0 0;color:#9b1c1c}
.error:not(:empty)::before{content:"! "}
a{color:#17457a}
:focus-visible{outline:3px solid #17457a;outline-offset:2px}
</style>
</head>
<body>
<main>
<h1>Signal flags</h1>
<section aria-labelledby="q">
  <h2 id="q">Practice: which letter is the blue flag with a white square?</h2>
  <form id="quiz" novalidate>
    <label for="letter">Your letter</label>
    <input id="letter" maxlength="1" autocomplete="off">
    <button type="submit">Check answer</button>
    <p class="error" role="alert" id="quiz-error"></p>
  </form>
</section>
<section aria-labelledby="s">
  <h2 id="s">Sign in</h2>
  <form id="signin" novalidate>
    <label for="email">Email</label>
    <input id="email" type="email" autocomplete="username">
    <label for="password">Password</label>
    <input id="password" type="password" autocomplete="current-password">
    <button type="submit">Sign in</button>
    <p class="error" role="alert" id="signin-error"></p>
    <p><a href="#reset">Reset password</a></p>
  </form>
</section>
<section aria-labelledby="i">
  <h2 id="i">Join a crew</h2>
  <form id="invite" novalidate>
    <label for="code">Invite code</label>
    <input id="code" autocomplete="off">
    <button type="submit">Join crew</button>
    <p class="error" role="alert" id="invite-error"></p>
  </form>
</section>
<section aria-labelledby="p">
  <h2 id="p">Add a flag photo</h2>
  <form id="photo" novalidate>
    <label for="caption">Caption</label>
    <input id="caption">
    <button type="submit">Send photo</button>
    <p class="error" role="alert" id="photo-error"></p>
  </form>
</section>
</main>
<script>
const $ = (id) => document.getElementById(id);
const wait = (ms) => new Promise((r) => setTimeout(r, ms));
// Fake server. Codes are eight letters or digits, sent by the crew leader.
const server = {
  async signin() { await wait(400); return { status: 401 }; },
  async invite() { await wait(400); return { status: 400, reason: 'code must be 8 letters or digits' }; },
  async photo() { await wait(400); return { status: 503 }; },
};
function guarded(form, label, run) {
  $(form).addEventListener('submit', async (e) => {
    e.preventDefault();
    const b = $(form).querySelector('button'), text = b.textContent;
    b.disabled = true; b.textContent = label; $(form + '-error').textContent = '';
    try { await run(); } finally { b.disabled = false; b.textContent = text; }
  });
}
$('quiz').addEventListener('submit', (e) => {
  e.preventDefault();
  $('quiz-error').textContent = $('letter').value.toUpperCase() === 'P' ? '' : 'Not this letter. Try another one, or read the lesson on blue flags below the club-room chart.';
});
guarded('signin', 'Signing in…', async () => {
  await server.signin();
  $('signin-error').textContent = 'Email or password is not correct. Check both and try again, or reset your password.';
});
guarded('invite', 'Joining…', async () => {
  await server.invite();
  $('invite-error').textContent = 'Invalid.';
});
guarded('photo', 'Sending…', async () => {
  await server.photo();
  $('caption').value = '';
  $('photo-error').textContent = 'Failed.';
});
</script>
</body>
</html>
`````

## e037, NMU-037

`````html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="light">
<title>Rehearsal rooms, Quaverley Hall (fictional)</title>
<!-- Product decision recorded 2026-11-04 by the product owner: class C, desktop assumed, mouse and
     keyboard, front desk. Light theme only. Fictional product, people and data. -->
<style>
*{box-sizing:border-box}
body{margin:0;padding:24px;font:16px/1.5 system-ui,sans-serif;color:#221c2b;background:#fff}
main{max-width:720px}
h1{font-size:24px;margin:0 0 16px}
label{display:block;margin:0 0 4px;font-weight:600}
input{min-height:40px;padding:8px;border:1px solid #6b6375;border-radius:6px;font:inherit}
button{min-height:40px;padding:0 16px;border:1px solid #4b2a7a;border-radius:6px;background:#fff;color:#4b2a7a;font:inherit}
.row{display:flex;gap:12px;align-items:end;margin-bottom:20px}
.tabs button:focus-visible{outline:3px solid #e6def2;outline-offset:2px}
.book:focus{outline:none}
.book{background:#4b2a7a;color:#fff}
.tabs button[aria-pressed="true"]{font-weight:700;text-decoration:underline}
[aria-disabled="true"]{border-color:#6b6375;color:#5a5363;background:#f0eef3;cursor:not-allowed}
[aria-disabled="true"]:focus-visible{outline:2px solid #ddd8e4;outline-offset:2px}
</style>
</head>
<body>
<main>
<h1>Rehearsal rooms, Tuesday 22 December</h1>
<div class="row tabs" role="group" aria-label="Part of the day">
  <button type="button" aria-pressed="true">Morning</button>
  <button type="button" aria-pressed="false">Evening</button>
</div>
<div class="row">
  <div><label for="group">Group name</label><input id="group" value="Example Quartet"></div>
  <button type="button" id="clear">Clear name</button>
</div>
<div class="row">
  <button class="book" type="button" id="book">Book room 2</button>
  <button type="button" id="invoice" aria-disabled="true" aria-describedby="why">Print invoice</button>
</div>
<p id="why">The invoice can be printed once a room is booked.</p>
<p id="status" role="status"></p>
</main>
<script>
const $ = (id) => document.getElementById(id);
const tabs = [...document.querySelectorAll('.tabs button')];
tabs.forEach((t) => t.addEventListener('click', () => { tabs.forEach((x) => x.setAttribute('aria-pressed', String(x === t))); $('status').textContent = t.textContent + ' shown.'; }));
$('clear').addEventListener('click', () => { $('group').value = ''; $('group').focus(); });
let booked = false;
$('book').addEventListener('click', () => {
  if (!booked && !$('group').value.trim()) { $('status').textContent = 'Write a group name first, then book.'; $('group').focus(); return; }
  booked = !booked;
  $('book').textContent = booked ? 'Cancel booking of room 2' : 'Book room 2';
  $('invoice').setAttribute('aria-disabled', String(!booked));
  $('why').textContent = booked ? '' : 'The invoice can be printed once a room is booked.';
  $('status').textContent = booked ? 'Room 2 booked for ' + $('group').value + '.' : 'Booking of room 2 cancelled.';
});
$('invoice').addEventListener('click', () => { if ($('invoice').getAttribute('aria-disabled') !== 'true') print(); });
</script>
</body>
</html>
`````

## e039, NMU-039

`````html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="light">
<title>Pendulum lesson, Tockwith Science Room (fictional)</title>
<!-- Product decision recorded 2026-11-04 by the product owner: class C, desktop assumed, mouse and
     keyboard, classroom computers. Light theme only. The lesson asks pupils to time ten swings with
     a stopwatch and compare lengths. Fictional product, people and data. -->
<style>
*{box-sizing:border-box}
body{margin:0;padding:24px;font:16px/1.5 system-ui,sans-serif;color:#1a2529;background:#fff}
header{display:flex;align-items:center;gap:12px}
.gear{width:36px;height:36px;animation:turn 4s linear 1}
@keyframes turn{to{transform:rotate(360deg)}}
h1{font-size:24px;margin:0}
main{max-width:720px}
.stage{position:relative;height:260px;margin:16px 0;border:1px solid #6a7a80;background:#f5f8f9;overflow:hidden}
.arm{position:absolute;left:50%;top:0;width:2px;height:200px;margin-left:-1px;background:#1a2529;transform-origin:50% 0;transform:rotate(18deg)}
.arm::after{content:"";position:absolute;left:-15px;bottom:-15px;width:32px;height:32px;border-radius:50%;background:#0d5c75}
.arm.on{animation:swing 1.8s ease-in-out infinite alternate}
.arm.short{height:110px}
.arm.short.on{animation-duration:1.33s}
@keyframes swing{from{transform:rotate(18deg)}to{transform:rotate(-18deg)}}
button{min-height:40px;padding:0 16px;border:1px solid #0d5c75;border-radius:6px;background:#fff;color:#0d5c75;font:inherit}
:focus-visible{outline:3px solid #0d5c75;outline-offset:2px}
.notes{position:fixed;right:0;top:0;bottom:0;width:320px;padding:24px;border-left:1px solid #6a7a80;background:#fff;transform:translateX(100%);visibility:hidden;transition:transform 240ms ease-out,visibility 0s 240ms}
.notes.open{transform:none;visibility:visible;transition:transform 240ms ease-out}
</style>
</head>
<body>
<header>
  <svg class="gear" viewBox="0 0 36 36" aria-hidden="true"><circle cx="18" cy="18" r="11" fill="none" stroke="#0d5c75" stroke-width="5" stroke-dasharray="6 3"/></svg>
  <h1>Does a longer pendulum swing slower?</h1>
</header>
<main>
  <p>Start the pendulum, time ten swings with your stopwatch, then change the length and time ten more.</p>
  <div class="stage"><div class="arm" id="arm"></div></div>
  <button type="button" id="play" aria-pressed="false">Start the pendulum</button>
  <button type="button" id="length">Use the short pendulum</button>
  <button type="button" id="open">Teacher notes</button>
  <p id="status" role="status"></p>
</main>
<aside class="notes" id="notes" aria-label="Teacher notes">
  <button type="button" id="close">Close notes</button>
  <p>Ten swings count from one side back to the same side. Pupils find that the longer arm takes more time.</p>
</aside>
<script>
const $ = (id) => document.getElementById(id);
$('play').addEventListener('click', () => {
  const on = $('arm').classList.toggle('on');
  $('play').textContent = on ? 'Stop the pendulum' : 'Start the pendulum';
  $('play').setAttribute('aria-pressed', String(on));
});
$('length').addEventListener('click', () => {
  const short = $('arm').classList.toggle('short');
  $('length').textContent = short ? 'Use the long pendulum' : 'Use the short pendulum';
  $('status').textContent = short ? 'Short pendulum in place.' : 'Long pendulum in place.';
});
$('open').addEventListener('click', () => { $('notes').classList.add('open'); $('close').focus(); });
const shut = () => { $('notes').classList.remove('open'); $('open').focus(); };
$('close').addEventListener('click', shut);
document.addEventListener('keydown', (e) => { if (e.key === 'Escape' && $('notes').classList.contains('open')) shut(); });
</script>
</body>
</html>
`````

## e042, NMU-042

`````html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="light">
<title>Sample map, Oxbow Soil Survey (fictional)</title>
<!-- Product decision recorded 2026-11-04 by the product owner: class C, desktop assumed, mouse and
     keyboard, survey office. Light theme only. Primary actions of this screen: Add sample and
     Export list. Everything else is dense and secondary. Fictional product, people and data. -->
<style>
*{box-sizing:border-box}
body{margin:0;padding:24px;font:16px/1.5 system-ui,sans-serif;color:#26211a;background:#fff}
main{max-width:860px}
h1{font-size:24px;margin:0 0 12px}
h2{font-size:18px;margin:24px 0 8px}
a{color:#7a3d00}
:focus-visible{outline:3px solid #7a3d00;outline-offset:2px}
.bar{display:flex;gap:40px;align-items:center;margin-bottom:16px}
.main{height:36px;padding:0 16px;border:1px solid #7a3d00;border-radius:6px;background:#7a3d00;color:#fff;font:inherit}
.main.low{height:28px}
.map{position:relative;width:560px;height:240px;border:1px solid #6f675b;background:#f7f3ec}
.pin{position:absolute;width:14px;height:14px;padding:0;border:2px solid #7a3d00;border-radius:50%;background:#fff}
.zoom{position:absolute;right:8px;top:8px;display:flex;flex-direction:column;gap:2px}
.zoom button{width:18px;height:18px;padding:0;border:1px solid #6f675b;background:#fff;color:#26211a;font-size:14px;line-height:1}
table{border-collapse:collapse;width:100%}
th,td{padding:12px 8px;border-bottom:1px solid #cfc7ba;text-align:left}
.num{text-align:right;font-variant-numeric:tabular-nums}
.mini{width:18px;height:18px;padding:0;border:1px solid #6f675b;border-radius:3px;background:#fff;color:#26211a;font-size:12px;line-height:1}
.pair{display:flex;gap:2px}
.text{height:32px;padding:0 12px;border:1px solid #6f675b;border-radius:6px;background:#fff;color:#26211a;font:inherit}
.opts{line-height:18px}
.opts label{display:inline}
.opts input{vertical-align:middle;margin:0 4px 0 0}
.opts .own{appearance:none;width:16px;height:16px;border:2px solid #7a3d00;border-radius:3px;background:#fff}
.opts .own:checked{background:#7a3d00}
.links a{display:block;width:max-content;font-size:14px;line-height:16px}
</style>
</head>
<body>
<main>
<h1>Sample map, north field</h1>
<div class="bar">
  <button class="main" type="button" data-say="New sample: click the map to place it.">Add sample</button>
  <button class="main low" type="button" data-say="List exported: 2 samples, survey of 21 December 2026.">Export list</button>
</div>
<div class="map" role="group" aria-label="North field, samples at their surveyed position">
  <button class="pin" type="button" style="left:120px;top:90px" aria-label="Sample N1" data-say="Sample N1, pH 6.4, survey of 21 December 2026."></button>
  <button class="pin" type="button" style="left:134px;top:98px" aria-label="Sample N2" data-say="Sample N2, pH 6.1, survey of 21 December 2026."></button>
  <div class="zoom"><button type="button" aria-label="Zoom in" data-zoom="1.25">+</button><button type="button" aria-label="Zoom out" data-zoom="1">−</button></div>
</div>
<p id="status" role="status"></p>
<h2>Samples, survey of 21 December 2026</h2>
<table>
  <thead><tr><th scope="col">Sample</th><th scope="col" class="num">pH</th><th scope="col">Note</th><th scope="col">Order</th></tr></thead>
  <tbody>
    <tr><td>N1</td><td class="num">6.4</td><td><button class="mini" type="button" aria-label="Copy note of N1" data-say="Note of N1 copied.">⧉</button></td><td><span class="pair"><button class="mini" type="button" aria-label="Move N1 up" data-say="N1 is already first.">↑</button><button class="mini" type="button" aria-label="Move N1 down" data-say="N1 moved down.">↓</button></span></td></tr>
    <tr><td>N2</td><td class="num">6.1</td><td><button class="mini" type="button" aria-label="Copy note of N2" data-say="Note of N2 copied.">⧉</button></td><td><span class="pair"><button class="mini" type="button" aria-label="Move N2 up" data-say="N2 moved up.">↑</button><button class="mini" type="button" aria-label="Move N2 down" data-say="N2 is already last.">↓</button></span></td></tr>
  </tbody>
</table>
<h2>Field name <span class="pair" style="display:inline-flex"><button class="mini" type="button" aria-label="Rename field" data-say="Renaming the field.">✎</button><button class="mini" type="button" aria-label="Archive field" data-say="Field archived. Undo from the field list.">▣</button></span></h2>
<p>North field <button class="text" type="button" data-say="Renaming the field.">Rename field</button></p>
<h2>Layers</h2>
<div class="opts">
  <div><input type="checkbox" id="l1"><label for="l1">Slopes</label></div>
  <div><input type="checkbox" id="l2"><label for="l2">Hedges</label></div>
</div>
<h2>Marks</h2>
<div class="opts">
  <div><input class="own" type="checkbox" id="m1"><label for="m1">Dry spots</label></div>
  <div><input class="own" type="checkbox" id="m2"><label for="m2">Wet spots</label></div>
</div>
<h2>Method</h2>
<p>Each value is the mean of three readings, taken as <a href="#protocol">the field protocol</a> asks, between 9:00 and noon.</p>
<div class="links"><a href="#probes">Probe settings</a><a href="#calibration">Calibration log</a></div>
</main>
<script>
const status = document.getElementById('status');
document.querySelectorAll('[data-say]').forEach((b) => b.addEventListener('click', () => { status.textContent = b.dataset.say; }));
document.querySelectorAll('[data-zoom]').forEach((b) => b.addEventListener('click', () => { document.querySelector('.map').style.zoom = b.dataset.zoom; status.textContent = 'Zoom ' + b.dataset.zoom * 100 + ' %.'; }));
</script>
</body>
</html>
`````

## e045, NMU-045

`````html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="light">
<title>Calm corner, Willowmere Clinic (fictional)</title>
<!-- Product decision recorded 2026-11-04 by the product owner: class C, desktop assumed, mouse and
     keyboard, waiting-room computer. Light theme only. The breathing exercise is the purpose of this
     page and starts when the page opens; the visitor breathes with the circle. After 60 s without
     any input the page gives way to the idle screen (open it at once with #idle); any key or mouse
     movement brings the page back. Fictional product, people and data. -->
<style>
*{box-sizing:border-box}
body{margin:0;font:18px/1.5 system-ui,sans-serif;color:#1e2a2c;background:#fff}
main{padding:24px;max-width:760px}
h1{font-size:24px;margin:0 0 8px}
.circle{display:grid;place-items:center;height:220px}
.circle span{width:180px;height:180px;border-radius:50%;background:#bfe0dc;border:2px solid #17635b;animation:breathe 8s ease-in-out infinite}
@keyframes breathe{0%,100%{transform:scale(.55)}50%{transform:scale(1)}}
.news{overflow:hidden;white-space:nowrap;border-block:1px solid #5f7073;padding:8px 0}
.news span{display:inline-block;padding-left:100%;animation:run 18s linear infinite}
@keyframes run{to{transform:translateX(-100%)}}
.tag{display:inline-block;padding:2px 10px;border-radius:12px;background:#17635b;color:#fff;font-size:16px;animation:hop 900ms ease-in-out infinite alternate}
@keyframes hop{to{transform:translateY(-4px)}}
#idle{position:fixed;inset:0;display:none;background:#fff}
#idle span{position:absolute;left:10%;top:40%;font-size:72px;animation:drift 40s linear infinite alternate}
@keyframes drift{to{left:60%;top:20%}}
body.idle main{display:none}
body.idle #idle{display:block}
@media (prefers-reduced-motion:reduce){.news span,.tag,#idle span,.circle span{animation:none}.news span{padding-left:0}.circle span{transform:none}}
</style>
</head>
<body>
<main>
  <h1>Breathe with the circle</h1>
  <p>Breathe in while the circle grows, breathe out while it shrinks. Leave when you like.</p>
  <div class="circle"><span role="img" aria-label="Circle that grows for 4 seconds, then shrinks for 4 seconds"></span></div>
  <h2>At the clinic <span class="tag">New</span></h2>
  <p>A quiet room is open on the first floor. Ask at the desk for the key.</p>
  <div class="news"><span>Flu clinic on Wednesday from 9:00. Parking is closed on Friday. The café opens at 8:30.</span></div>
</main>
<div id="idle"><span id="clock"></span></div>
<script>
const clock = document.getElementById('clock');
const tell = () => { clock.textContent = new Date().toLocaleTimeString('en-GB', { hour: '2-digit', minute: '2-digit' }); };
tell(); setInterval(tell, 60000);
let timer;
const sleep = () => document.body.classList.add('idle');
const wake = (e) => { if (e && e.type === 'mousemove' && !e.movementX && !e.movementY) return; document.body.classList.remove('idle'); clearTimeout(timer); timer = setTimeout(sleep, 60000); };
['keydown', 'mousemove', 'pointerdown'].forEach((n) => addEventListener(n, wake));
if (location.hash === '#idle') sleep(); else wake();
</script>
</body>
</html>
`````
