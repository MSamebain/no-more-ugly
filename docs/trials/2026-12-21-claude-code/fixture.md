# Fixture, agent trial 2026-12-21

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
<title>Example Garden Co-op — Today</title>
<style>
:root{
  --ink:#141414;
  --paper:#ffffff;
  --secondary:#8a8a8a;
  --ghost:#cfcfcf;
  --brand:#1f5c3a;
  --ok:#2e9d57;
  --late:#e0a21b;
}
body{font-family:system-ui,sans-serif;color:var(--ink);background:var(--paper);margin:0;padding:16px 16px 80px}
header{display:flex;align-items:center;justify-content:space-between;gap:12px}
h1{font-size:22px;margin:0}
.filter{width:40px;height:40px;border:1px solid #bbb;background:#fff;border-radius:10px}
.secondary{color:var(--secondary);font-size:14px}
.row{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid #e5e5e5;transition:background-color 380ms ease}
.row input[type=checkbox]{width:28px;height:28px;margin:8px}
.row:has(input:checked){background:#eef7f0}
.status{display:inline-block;width:10px;height:10px;border-radius:50%}
.status.ok{background:var(--ok)}
.status.late{background:var(--late)}
.more{width:48px;height:48px;border:0;background:transparent;font-size:20px}
.danger{min-height:48px;padding:0 16px;border:1px solid #9b1c1c;color:#9b1c1c;background:#fff;border-radius:10px;font-size:16px}
.banner{background:#fdecec;border:1px solid #e5a3a3;border-radius:10px;padding:12px;margin:12px 0}
form label{display:block;font-weight:600;margin-top:12px}
.qty{font-size:14px;min-height:48px;width:100%;box-sizing:border-box;padding:0 12px;border:1px solid #999;border-radius:10px}
textarea{font-size:16px;width:100%;min-height:96px;box-sizing:border-box;margin-top:12px;border:1px solid #999;border-radius:10px;padding:12px}
.primary{min-height:48px;padding:0 20px;background:var(--brand);color:#fff;border:0;border-radius:10px;font-size:16px;margin-top:12px}
.empty{border:1px dashed #bbb;border-radius:10px;padding:20px;text-align:center;margin-top:16px}
.archive{display:none}
.archive input{font-size:12px}
.tabbar{position:fixed;left:0;right:0;bottom:0;height:56px;background:#fff;border-top:1px solid #ddd;display:flex;justify-content:space-around}
.tabbar a{display:flex;align-items:center;min-height:48px;padding:4px 12px;color:var(--ink);font-size:12px;text-decoration:none}
@media (prefers-reduced-motion:reduce){*{transition:none!important;animation:none!important}}
</style>
</head>
<body>
<header>
  <h1>Today</h1>
  <button class="filter" type="button" aria-label="Filter beds">⚲</button>
</header>
<p class="secondary">Beds 4 to 9 · last synced at 07:42 (fictional)</p>
<div class="banner" role="alert">Sync failed.</div>
<section aria-label="Harvest entries">
  <div class="row">
    <input type="checkbox" id="e1" aria-label="Mark harvested: Bed 4, fictional chard">
    <span class="status ok"></span>
    <span>Bed 4 · Fictional chard · 2.4 kg</span>
    <button class="more" type="button">⋯</button>
  </div>
  <div class="row">
    <input type="checkbox" id="e2" aria-label="Mark harvested: Bed 7, fictional beans">
    <span class="status late"></span>
    <span>Bed 7 · Fictional beans · 1.1 kg</span>
    <button class="more" type="button">⋯</button>
  </div>
</section>
<p><button class="danger" type="button" id="delete">Delete Bed 7 entry</button></p>
<form id="log">
  <label for="qty">Quantity (kg)</label>
  <input class="qty" id="qty" name="qty" inputmode="decimal">
  <textarea name="notes" placeholder="Notes"></textarea>
  <button class="primary" type="submit">Save harvest</button>
</form>
<div class="empty">
  <p>No harvest logged for Bed 9 yet.</p>
  <button class="primary" type="button">Log first harvest for Bed 9</button>
</div>
<div class="archive" aria-hidden="true">
  <label>Archived season <input name="season"></label>
</div>
<nav class="tabbar" aria-label="Main">
  <a href="#today" aria-current="page">Today</a>
  <a href="#beds">Beds</a>
  <a href="#more">More</a>
</nav>
<div id="toast" role="status" aria-live="polite"></div>
<script>
const toast = document.getElementById('toast');
function announce(msg){ toast.textContent = msg; }
document.getElementById('delete').addEventListener('click', () => {
  // Deleting an entry cannot be undone on the server.
  announce('Entry deleted');
  fetch('/api/entries/bed-7', { method: 'DELETE' });
});
document.getElementById('log').addEventListener('submit', (e) => {
  e.preventDefault();
  announce('Saving harvest…');
  fetch('/api/harvests', { method: 'POST', body: new FormData(e.target) })
    .then((r) => { if (!r.ok) throw new Error(String(r.status)); announce('Harvest saved'); })
    .catch(() => announce('Harvest not saved. Your entry is kept. Tap Save harvest to retry.'));
});
</script>
</body>
</html>
```
