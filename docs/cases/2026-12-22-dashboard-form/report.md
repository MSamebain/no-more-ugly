# Final report and change, verbatim

158 s, 15 turns, 0.82 USD. Scores: [README](README.md).

``````markdown
I fixed the Orders screen in `app.html` and it is ready to ship. It had four release blockers: some text was too faint to read, the keyboard focus outline was nearly invisible, an order could be submitted twice, and a refused order showed only "Error." and wiped what was typed. All seven problems found are fixed and checked in headless Chrome. The layout is unchanged.

```markdown
Skill: no-more-ugly 3.3.0; report v3; commit not known (no git repository)
Verdict: PASS; all P0 and P1 findings fixed and re-measured in headless Chrome
Route: refuse; references: rejection, desktop, delivery checklist
Classification: C, desktop assumed (product decision recorded 2026-11-09 in app.html)
Baseline before: typecheck n/a; tests none; lint none; gaps 7 (4 P0, 3 P1); min text contrast 2.72:1; focus ring 1.32:1; Export 26 px; triple submit → 3 orders; unlabelled inputs 2; page errors 0
Baseline after: typecheck n/a; tests none; lint none; gaps 0; min text contrast 5.86:1; focus ring 7.46:1; all controls 36 px; triple submit → 1 order; unlabelled inputs 0; page errors 0; worsened: no
Findings:
- app.html:180 — NMU-038 — P0 — 3 clicks/Enter sent 3 add requests — busy guard while pending; fixed, 1 request
- app.html:195 — NMU-013 — P0 — refused order showed only "Error." — reason and repair shown next to Loaves, focus moved to that field; fixed
- app.html:195 — NMU-014 — P0 — refusal reset the form, entry lost — entry kept on refusal and on network failure; fixed, values kept
- app.html:66 — NMU-003 — P0 — export note #a39c8f 2.72:1 — --muted #6b6457; fixed, 5.86:1
- app.html:35 — NMU-037 — P0 — focus ring #eadfce 1.32:1 on white — --focus #7a4a12; fixed, 7.46:1
- app.html:75 — NMU-026 — P1 — placeholder used as label (Customer, Loaves) — visible labels, field errors, invalid submit blocked; fixed
- app.html:68 — NMU-027 — P1 — 8 of 23 rows shown without saying so; key figures without period or source; amounts not aligned (€112.5) — caption "Showing 8 of 23", week and source line, right-aligned €112.50; fixed
- app.html:110 — NMU-040 — P1 — State column was a coloured dot only — "On time" / "Late" text added; fixed
- app.html:66 — NMU-042 — P1 — primary Export button 26 px — standard 36 px; fixed
Hypotheses:
- app.html:116 — NMU-011 — list failure left "–" frozen — fake API never fails — error and Try again added; forced failure in test, verify on real server
- app.html:116 — NMU-012 — empty week had no next action — fake API never returns 0 rows — empty message added; forced in test, verify on real server
Waivers: 0
Not reviewed: dark theme: out of scope by product decision; mobile: class C, no mobile summary checked; 200% zoom and long names: not run; screen reader: not run, ARIA only inspected; real server and export file: not verified, fake API only
Human retest: Desktop Chrome, keyboard only. Tab: Export, Customer, Loaves, Add order; brown ring visible on each. Type "Fictional Test", 600, press Enter 3 times fast: one "Adding…", then the 500-loaf message next to Loaves, values kept, focus in Loaves. Change to 12, Enter: "Order C-… added", form cleared. Empty submit: both field errors, focus in Customer.
```

**Measurement:** I ran two Playwright scripts in headless Chrome at 1280 px against the original file and the fixed one. A screenshot of the result is at `/tmp/nmu/after.png`. There are no tests, typecheck or lint in this folder, so those fields say n/a.

**Assumptions to check:**
- Labels are kept exactly as they were, including "Export", "Orders", "Revenue" and "Late". The period line carries the week instead of renaming anything.
- Money uses the `en-IE` format (€4,186.50).

**One decision for you:** before, the screen accepted an empty customer and 0 loaves. The fix now blocks both: a customer name is required and Loaves must be a whole number of 1 or more. The 500-loaf limit is still enforced only by the server. Should these new form rules stay?
``````

Change to `app.html`:

``````diff
@@ -13,0 +14,7 @@
+/* Tokens, light theme only (product decision). Contrast on --surface measured:
+   --text 15.9:1, --muted 5.86:1, --accent 7.46:1, --danger 7.37:1, --ok 6.49:1. */
+:root{
+  --surface:#fff; --text:#22201c; --muted:#6b6457; --line:#ded8cc; --line-strong:#cbc5ba;
+  --field:#6e675b; --accent:#7a4a12; --on-accent:#fff; --focus:#7a4a12;
+  --danger:#a3261a; --ok:#1f6b40;
+}
@@ -15 +22 @@
-body{margin:0;padding:24px;font:16px/1.5 system-ui,sans-serif;color:#22201c;background:#fff}
+body{margin:0;padding:24px;font:16px/1.5 system-ui,sans-serif;color:var(--text);background:var(--surface)}
@@ -17,6 +24,7 @@
-h1{font-size:24px;margin:0 0 16px}
-h2{font-size:18px;margin:24px 0 8px}
-.cards{display:flex;gap:16px}
-.card{flex:1;padding:16px;border:1px solid #cbc5ba;border-radius:8px}
-.card b{display:block;font-size:28px}
-.note{color:#a39c8f}
+h1{font-size:24px;margin:0}
+h2{font-size:18px;margin:32px 0 8px}
+.meta{margin:0 0 16px;color:var(--muted)}
+.cards{display:flex;gap:16px;margin:0;padding:0;list-style:none}
+.card{flex:1;padding:16px;border:1px solid var(--line-strong);border-radius:8px}
+.card b{display:block;font-size:28px;font-variant-numeric:tabular-nums}
+.note{color:var(--muted)}
@@ -24,5 +32,4 @@
-button{height:36px;padding:0 16px;border:1px solid #7a4a12;border-radius:6px;background:#fff;color:#7a4a12;font:inherit}
-.main{background:#7a4a12;color:#fff}
-.low{height:26px}
-input{height:36px;padding:0 8px;border:1px solid #6e675b;border-radius:6px;font:inherit}
-:focus-visible{outline:2px solid #eadfce;outline-offset:2px}
+button{height:36px;padding:0 16px;border:1px solid var(--accent);border-radius:6px;background:var(--surface);color:var(--accent);font:inherit;cursor:pointer}
+.main{background:var(--accent);color:var(--on-accent)}
+button[aria-disabled="true"]{cursor:progress}
+:focus-visible{outline:2px solid var(--focus);outline-offset:2px}
@@ -30,3 +37,18 @@
-th,td{padding:8px;border-bottom:1px solid #ded8cc;text-align:left}
-.dot{display:inline-block;width:10px;height:10px;border-radius:50%}
-.ok{background:#2e7d4f}.late{background:#c0392b}
+caption{text-align:left;padding:0 0 8px;color:var(--muted)}
+th,td{padding:8px;border-bottom:1px solid var(--line);text-align:left}
+.num{text-align:right;font-variant-numeric:tabular-nums}
+.dot{display:inline-block;width:10px;height:10px;border-radius:50%;margin-right:8px}
+.ok{background:var(--ok)}.late{background:var(--danger)}
+.state-late{color:var(--danger);font-weight:600}
+.form{display:flex;gap:12px;align-items:flex-start;flex-wrap:wrap}
+.field{display:flex;flex-direction:column;gap:4px}
+.field label{font-weight:600}
+.form .actions{padding-top:28px}
+input{height:36px;padding:0 8px;border:1px solid var(--field);border-radius:6px;font:inherit;color:var(--text)}
+#customer{width:280px}#qty{width:120px}
+input[aria-invalid="true"]{border:2px solid var(--danger)}
+.err{margin:0;color:var(--danger);font-size:14px;max-width:280px}
+.err:empty{display:none}
+#status{min-height:1.5em}
+#status.is-error{color:var(--danger)}
+@media (prefers-reduced-motion:reduce){*{transition:none!important;animation:none!important}}
@@ -38,9 +60,11 @@
-<div class="cards">
-  <div class="card">Orders<b id="k1">–</b></div>
-  <div class="card">Revenue<b id="k2">–</b></div>
-  <div class="card">Late<b id="k3">–</b></div>
-</div>
-<div class="bar"><button class="main low" type="button" id="export">Export</button><span class="note">Export holds every order of the week, not only the rows below.</span></div>
-<table>
-  <thead><tr><th scope="col">Order</th><th scope="col">Customer</th><th scope="col">Loaves</th><th scope="col">Amount</th><th scope="col">State</th></tr></thead>
-  <tbody id="rows"></tbody>
+<p class="meta" id="period">Loading the week…</p>
+<ul class="cards" aria-describedby="period">
+  <li class="card">Orders<b id="k1">–</b></li>
+  <li class="card">Revenue<b id="k2">–</b></li>
+  <li class="card">Late<b id="k3">–</b></li>
+</ul>
+<div class="bar"><button class="main" type="button" id="export">Export</button><span class="note" id="export-note">Export holds every order of the week, not only the rows below.</span></div>
+<table aria-busy="true" id="table">
+  <caption id="caption">Loading orders…</caption>
+  <thead><tr><th scope="col">Order</th><th scope="col">Customer</th><th scope="col" class="num">Loaves</th><th scope="col" class="num">Amount</th><th scope="col">State</th></tr></thead>
+  <tbody id="rows"><tr><td colspan="5">Loading orders…</td></tr></tbody>
@@ -48,5 +72,13 @@
-<h2>Add an order</h2>
-<form id="add" novalidate class="bar">
-  <input id="customer" placeholder="Customer">
-  <input id="qty" inputmode="numeric" placeholder="Loaves">
-  <button class="main" type="submit">Add order</button>
+<h2 id="add-title">Add an order</h2>
+<form id="add" novalidate class="form" aria-labelledby="add-title">
+  <div class="field">
+    <label for="customer">Customer</label>
+    <input id="customer" name="customer" autocomplete="off" aria-describedby="customer-err">
+    <p class="err" id="customer-err"></p>
+  </div>
+  <div class="field">
+    <label for="qty">Loaves</label>
+    <input id="qty" name="qty" inputmode="numeric" aria-describedby="qty-err">
+    <p class="err" id="qty-err"></p>
+  </div>
+  <div class="actions"><button class="main" type="submit" id="submit">Add order</button></div>
@@ -72,5 +104,42 @@
-const row = (o) => `<tr><td>${o[0]}</td><td>${o[1]}</td><td>${o[2]}</td><td>€${o[3]}</td><td><span class="dot ${o[4]}"></span></td></tr>`;
-api.list().then((d) => {
-  $('k1').textContent = d.total; $('k2').textContent = '€' + d.revenue; $('k3').textContent = d.late;
-  $('rows').innerHTML = d.rows.map(row).join('');
-});
+
+const eur = new Intl.NumberFormat('en-IE', { style: 'currency', currency: 'EUR' });
+const int = new Intl.NumberFormat('en-IE');
+const esc = (s) => String(s).replace(/[&<>"']/g, (c) => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c]));
+const STATE = { ok: 'On time', late: 'Late' };
+const row = (o) => `<tr><td>${esc(o[0])}</td><td>${esc(o[1])}</td><td class="num">${int.format(o[2])}</td>`
+  + `<td class="num">${eur.format(o[3])}</td><td class="${o[4] === 'late' ? 'state-late' : ''}"><span class="dot ${o[4]}" aria-hidden="true"></span>${STATE[o[4]] || esc(o[4])}</td></tr>`;
+
+function say(text, isError = false) { $('status').textContent = text; $('status').classList.toggle('is-error', isError); }
+
+// Load the week. Failure keeps the screen usable and offers a retry; it never freezes on a dash.
+let week = 'this week';
+async function load() {
+  $('table').setAttribute('aria-busy', 'true');
+  $('caption').textContent = 'Loading orders…';
+  $('rows').innerHTML = '<tr><td colspan="5">Loading orders…</td></tr>';
+  try {
+    const d = await api.list();
+    week = d.week;
+    $('period').textContent = `${d.week}. Source: ${d.source}.`;
+    $('k1').textContent = int.format(d.total); $('k2').textContent = eur.format(d.revenue); $('k3').textContent = int.format(d.late);
+    $('caption').textContent = `Showing ${d.rows.length} of ${d.total} orders, ${d.week}.`;
+    $('rows').innerHTML = d.rows.length ? d.rows.map(row).join('')
+      : '<tr><td colspan="5">No orders yet this week. Add the first one with the form below.</td></tr>';
+  } catch (err) {
+    $('period').textContent = 'The orders could not be loaded.';
+    $('caption').textContent = 'Orders not loaded.';
+    $('rows').innerHTML = '<tr><td colspan="5">The orders could not be loaded. Nothing was changed. <button type="button" id="retry-load">Try again</button></td></tr>';
+    $('retry-load').addEventListener('click', load);
+  } finally {
+    $('table').setAttribute('aria-busy', 'false');
+  }
+}
+load();
+
+// Busy guard: a pending action ignores repeated clicks and Enter, and says it is pending.
+function busy(btn, on, label) {
+  btn.dataset.busy = on ? '1' : '';
+  btn.setAttribute('aria-disabled', on ? 'true' : 'false');
+  btn.textContent = label;
+}
+
@@ -78 +147,12 @@
-  $('status').textContent = 'Preparing the export…'; const r = await api.export(); $('status').textContent = r.rows + ' orders exported, week 51.';
+  const btn = $('export');
+  if (btn.dataset.busy) return;
+  busy(btn, true, 'Exporting…'); say('Preparing the export…');
+  try {
+    const r = await api.export();
+    if (!r || !r.ok) throw new Error('export refused');
+    say(`${int.format(r.rows)} orders exported, ${week}.`);
+  } catch (err) {
+    say('The export failed. No file was produced. Press Export to try again.', true);
+  } finally {
+    busy(btn, false, 'Export');
+  }
@@ -79,0 +160,20 @@
+
+function fieldError(id, msg) {
+  const input = $(id);
+  $(id + '-err').textContent = msg;
+  if (msg) input.setAttribute('aria-invalid', 'true'); else input.removeAttribute('aria-invalid');
+  return !msg;
+}
+// Errors clear as soon as the field is corrected; they never appear while typing for the first time.
+['customer', 'qty'].forEach((id) => $(id).addEventListener('input', () => {
+  if ($(id).getAttribute('aria-invalid') === 'true') validate(id);
+}));
+function validate(only) {
+  const customer = $('customer').value.trim();
+  const raw = $('qty').value.trim();
+  let ok = true;
+  if (!only || only === 'customer') ok = fieldError('customer', customer ? '' : 'Enter the customer name.') && ok;
+  if (!only || only === 'qty') ok = fieldError('qty', /^\d+$/.test(raw) && Number(raw) >= 1 ? '' : 'Enter a whole number of loaves, 1 or more.') && ok;
+  return ok;
+}
+
@@ -82,5 +182,25 @@
-  const o = { customer: $('customer').value.trim(), qty: Number($('qty').value) };
-  $('status').textContent = 'Adding…';
-  const r = await api.add(o);
-  if (!r.ok) { $('add').reset(); $('status').textContent = 'Error.'; return; }
-  $('status').textContent = 'Order ' + r.id + ' added.'; $('add').reset();
+  const btn = $('submit');
+  if (btn.dataset.busy) return;
+  if (!validate()) {
+    say('The order was not added. Correct the highlighted field.', true);
+    $(($('customer').getAttribute('aria-invalid') === 'true') ? 'customer' : 'qty').focus();
+    return;
+  }
+  const o = { customer: $('customer').value.trim(), qty: Number($('qty').value.trim()) };
+  busy(btn, true, 'Adding…'); say(`Adding the order for ${o.customer}…`);
+  try {
+    const r = await api.add(o);
+    if (!r.ok) {
+      // Server refusal: values kept, repair named next to the field.
+      fieldError('qty', `Not accepted: ${r.reason}. Lower the quantity and add again.`);
+      say(`The order was not added: ${r.reason}. Your entry is kept.`, true);
+      $('qty').focus();
+      return;
+    }
+    say(`Order ${r.id} added: ${o.customer}, ${int.format(o.qty)} loaves.`);
+    $('add').reset(); fieldError('customer', ''); fieldError('qty', '');
+  } catch (err) {
+    say('The order could not be sent. Your entry is kept. Press Add order to try again.', true);
+  } finally {
+    busy(btn, false, 'Add order');
+  }
``````
