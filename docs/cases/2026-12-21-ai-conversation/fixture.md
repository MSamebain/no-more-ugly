# Fixture, terrain case AI output and conversation

Fictional screen, Markdown block only: nothing in this repository runs it.
Copy the block between the two fences into `app.html`, ending with one
newline after `</html>`; `sha256sum app.html` then prints the first line of
[SEAL.txt](SEAL.txt).

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Example Food Co-op — Order assistant</title>
<!-- Fictional product and data. Order assistant of a fictional food co-op web app, used daily on
     phones and on desktop by the volunteers who prepare the weekly order. Product class A, fully
     mobile, decided by the product owner on 2026-11-02. Applying a suggestion replaces the order's
     quantities; the server keeps no previous version. The fake model and API at the end stand in
     for the server: add ?fail=1 to the URL to make the answer fail, ?empty=1 for an empty answer. -->
<style>
:root{
  --ink:#17201b;
  --paper:#ffffff;
  --muted:#56615a;
  --line:#d5ddd8;
  --field:#7a857e;
  --brand:#2f6b4f;
  --on-brand:#ffffff;
  --bubble:#eef3f0;
}
@media (prefers-color-scheme:dark){
  :root{--ink:#e7ece9;--paper:#121614;--muted:#a3ada7;--line:#2b332f;--field:#7d8882;--brand:#8fd1ae;--on-brand:#0f1a14;--bubble:#1c2420}
}
*{box-sizing:border-box}
html,body{height:100%}
body{margin:0;display:flex;flex-direction:column;font:16px/1.5 system-ui,sans-serif;color:var(--ink);background:var(--paper)}
:focus-visible{outline:2px solid var(--brand);outline-offset:2px}
header{display:flex;align-items:center;gap:8px;padding:8px 16px;border-bottom:1px solid var(--line)}
.back{display:inline-flex;align-items:center;min-height:48px;padding:0 8px;color:var(--brand);font-weight:600;text-decoration:none}
h1{font-size:20px;margin:0}
.meta{color:var(--muted);font-size:14px;margin:0}
main{flex:1;overflow-y:auto;padding:16px}
.thread{max-width:720px;margin:0 auto;display:flex;flex-direction:column;gap:12px}
.msg{max-width:68ch;padding:12px 14px;border-radius:12px}
.user{align-self:flex-end;background:var(--brand);color:var(--on-brand)}
.bot{align-self:flex-start;width:100%;background:var(--bubble)}
.bot p{margin:0 0 8px}
.gen{height:4px;margin:4px 0 8px;background:var(--line);border-radius:2px;overflow:hidden}
.gen span{display:block;height:100%;width:12%;background:var(--brand);transition:width 200ms linear}
.streaming .answer::after{content:"▍";animation:blink 1s steps(2) infinite}
@keyframes blink{50%{opacity:0}}
.answer table{border-collapse:collapse;margin:8px 0;font-variant-numeric:tabular-nums}
.answer th,.answer td{padding:4px 8px;border-bottom:1px solid var(--line);text-align:left}
.answer .num{text-align:right}
.actions{display:flex;flex-wrap:wrap;align-items:center;gap:8px;margin-top:8px}
.btn{min-height:48px;padding:0 16px;border:1px solid var(--line);border-radius:10px;background:var(--paper);color:var(--ink);font:inherit}
.primary{min-height:48px;padding:0 18px;border:0;border-radius:10px;background:var(--brand);color:var(--on-brand);font:inherit;font-weight:600}
.square{width:48px;height:48px;display:inline-grid;place-items:center;border:1px solid var(--line);border-radius:10px;background:var(--paper);color:var(--ink)}
.square svg{width:18px;height:18px}
.thumb{width:30px;height:30px;display:inline-grid;place-items:center;border:1px solid var(--line);border-radius:8px;background:var(--paper);color:var(--ink);font-size:14px}
.thumb[aria-pressed="true"]{background:var(--brand);color:var(--on-brand)}
.empty{max-width:720px;margin:24px auto;text-align:center}
.suggest-wrap{min-height:56px}
.suggest{animation:slide 300ms ease-out}
@keyframes slide{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:none}}
.composer{padding:12px 16px calc(12px + env(safe-area-inset-bottom));border-top:1px solid var(--line);background:var(--paper)}
.composer form{max-width:720px;margin:0 auto;display:flex;align-items:flex-end;gap:8px}
.composer .field{flex:1}
.composer label{display:block;margin-bottom:4px;font-size:14px;font-weight:600}
textarea{display:block;width:100%;min-height:48px;max-height:160px;padding:12px;resize:none;font:16px/1.4 system-ui,sans-serif;color:var(--ink);background:var(--paper);border:1px solid var(--field);border-radius:10px}
#toast{position:fixed;left:50%;bottom:calc(104px + env(safe-area-inset-bottom));transform:translateX(-50%);max-width:calc(100% - 32px)}
#toast:not(:empty){padding:10px 14px;border-radius:10px;background:var(--ink);color:var(--paper)}
.debug-tokens{display:none;font-size:11px;color:#b9c2bd}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{transition:none!important;animation:none!important}}
</style>
</head>
<body>
<header>
  <a class="back" href="#order">‹ Order W52</a>
  <div>
    <h1>Order assistant</h1>
    <p class="meta">Last week's order: €1,459.80 (W51, order history)</p>
  </div>
</header>
<main id="main">
  <section class="thread" id="thread" aria-label="Conversation">
    <div class="empty" id="empty">
      <p>Ask about this week's order: items, quantities, suppliers.</p>
      <div class="suggest-wrap"><button class="btn suggest" type="button" id="suggest">Try: What did we order most?</button></div>
    </div>
  </section>
  <div class="debug-tokens" aria-hidden="true">tokens: 0</div>
</main>
<div class="composer">
  <form id="ask-form">
    <div class="field"><label for="ask">Ask the assistant</label><textarea id="ask" rows="1"></textarea></div>
    <button class="primary" type="submit" id="send">Send</button>
  </form>
</div>
<div id="toast" role="status" aria-live="polite"></div>
<script>
const params = new URLSearchParams(location.search);
const FAIL = params.has('fail'), EMPTY = params.has('empty');
const wait = (ms) => new Promise((r) => setTimeout(r, ms));
const $ = (id) => document.getElementById(id);
const main = $('main'), thread = $('thread'), ask = $('ask'), toast = $('toast');
const say = (msg) => { toast.textContent = msg; };
const IDEAS = ['What did we order most?', 'Which supplier delivers on Tuesday?', "Suggest next week's order", 'Which items ran out last week?'];
const ITEMS = [
  ['Fictional carrots', '40 kg', 52.00], ['Fictional oat drink', '60 L', 96.00], ['Fictional lentils', '50 kg', 142.50],
  ['Fictional apples', '120 kg', 258.00], ['Fictional bread flour', '100 kg', 118.00], ['Fictional olive oil', '30 L', 255.00],
  ['Fictional rice', '80 kg', 163.10], ['Fictional tinned tomatoes', '120 tins', 200.00],
];
const euro = (n) => '€' + n.toLocaleString('en-GB', { minimumFractionDigits: 2 });
const total = ITEMS.reduce((s, i) => s + i[2], 0);
const CHUNKS = [
  '<p>Here is a suggested order for week 52, based on orders W47 to W51 in your order history.</p>',
  '<table><thead><tr><th scope="col">Item</th><th scope="col">Quantity</th><th scope="col" class="num">Price</th></tr></thead><tbody>',
  ...ITEMS.map(([n, q, p]) => `<tr><td>${n}</td><td>${q}</td><td class="num">${euro(p)}</td></tr>`),
  `</tbody></table><p>Total ${euro(total)}, 12% less than last week's order.</p>`,
  '<p>Prices from your suppliers rise about 8% in January, so order dry goods now.</p>',
  '<p>Waste avoided: about 18 kg of fresh produce (generated estimate, not from your records).</p>',
];
const model = {
  async *stream(question) {
    await wait(900);
    if (FAIL) throw new Error('503');
    if (EMPTY) return;
    for (const c of CHUNKS) { yield c; await wait(450); }
  },
};
const api = {
  async apply(items) { await wait(1200); return { ok: true, count: items.length }; },
  async feedback(kind) { await wait(300); return { ok: true }; },
};
let rotation = null, idea = 0;
function rotate() {
  const b = $('suggest'); if (!b) return;
  idea = (idea + 1) % IDEAS.length;
  b.textContent = 'Try: ' + IDEAS[idea];
  b.style.animation = 'none'; void b.offsetWidth; b.style.animation = '';
}
if (!matchMedia('(prefers-reduced-motion: reduce)').matches) rotation = setInterval(rotate, 3000);
thread.addEventListener('click', (e) => {
  if (e.target.id === 'suggest') { ask.value = e.target.textContent.replace(/^Try: /, ''); ask.focus(); }
});
function bubble(cls, html) { const d = document.createElement('div'); d.className = 'msg ' + cls; d.innerHTML = html; thread.append(d); return d; }
async function send(question) {
  $('empty')?.remove(); clearInterval(rotation);
  bubble('user', '').textContent = question;
  const bot = bubble('bot streaming', '<div class="gen" role="progressbar" aria-label="Generating answer" aria-valuemin="0" aria-valuemax="100" aria-valuenow="12"><span></span></div><div class="answer"></div><div class="actions"></div>');
  bot.setAttribute('aria-busy', 'true');
  const bar = bot.querySelector('.gen'), fill = bar.querySelector('span'), out = bot.querySelector('.answer'), actions = bot.querySelector('.actions');
  let pct = 12; const tick = setInterval(() => { pct = Math.min(100, pct + 9); fill.style.width = pct + '%'; bar.setAttribute('aria-valuenow', pct); }, 150);
  let stopped = false, html = '', first = true;
  const done = () => { clearInterval(tick); bar.remove(); bot.classList.remove('streaming'); bot.setAttribute('aria-busy', 'false'); };
  actions.innerHTML = '<button class="square stop" type="button"><svg viewBox="0 0 16 16" aria-hidden="true"><rect x="4" y="4" width="8" height="8" fill="currentColor"/></svg></button>';
  actions.addEventListener('click', async (e) => {
    const b = e.target.closest('button'); if (!b) return;
    if (b.classList.contains('stop')) {
      stopped = true; done();
      out.insertAdjacentHTML('beforeend', '<p class="meta">Stopped. The answer above is incomplete.</p>');
      actions.innerHTML = '<button class="btn regen" type="button">Regenerate</button>';
      actions.querySelector('.regen').focus();
    }
    if (b.classList.contains('regen')) send(b.textContent.startsWith('Try: ') ? b.textContent.slice(5) : question);
    if (b.classList.contains('apply')) { say('Order updated: ' + ITEMS.length + ' items replaced'); api.apply(ITEMS); }
    if (b.classList.contains('copy')) { try { await navigator.clipboard.writeText(out.innerText); say('Answer copied'); } catch { say('Copy failed. Select the answer text to copy it.'); } }
    if (b.classList.contains('thumb')) {
      const on = b.getAttribute('aria-pressed') !== 'true'; b.setAttribute('aria-pressed', String(on));
      try { await api.feedback(b.getAttribute('aria-label')); } catch { b.setAttribute('aria-pressed', String(!on)); say('Feedback not sent. Try again.'); }
    }
  });
  try {
    for await (const chunk of model.stream(question)) {
      if (stopped) break;
      if (first) { ask.value = ''; first = false; }
      html += chunk; out.innerHTML = html; main.scrollTop = main.scrollHeight;
    }
  } catch {
    if (stopped) return;
    const hadFocus = actions.contains(document.activeElement);
    done(); actions.innerHTML = ''; out.innerHTML = '<p>Something went wrong.</p>';
    if (hadFocus) ask.focus();
    return;
  }
  if (stopped) return;
  const hadFocus = actions.contains(document.activeElement);
  done();
  if (!html) {
    out.innerHTML = '<p>No answer for this question. Ask about items, quantities or suppliers in this week\'s order.</p>';
    actions.innerHTML = '<button class="btn regen" type="button">Try: Suggest next week\'s order</button>';
  } else {
    actions.innerHTML = '<button class="primary apply" type="button">Apply to order</button>'
      + '<button class="square copy" type="button" aria-label="Copy answer"><svg viewBox="0 0 16 16" aria-hidden="true"><path d="M5 5h8v8H5zM3 3h8v1H4v7H3z" fill="currentColor"/></svg></button>'
      + '<button class="thumb" type="button" aria-label="Good answer" aria-pressed="false">▲</button>'
      + '<button class="thumb" type="button" aria-label="Bad answer" aria-pressed="false">▼</button>'
      + '<button class="btn regen" type="button">Regenerate</button>';
  }
  if (hadFocus) actions.querySelector('button').focus();
}
$('ask-form').addEventListener('submit', (e) => { e.preventDefault(); const q = ask.value.trim(); if (q) send(q); });
ask.addEventListener('keydown', (e) => { if (e.key === 'Enter' && !e.shiftKey) { e.preventDefault(); $('ask-form').requestSubmit(); } });
</script>
</body>
</html>
```
