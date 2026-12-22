# Smaller model, brief 2, 6 runs, reports and changes

Scores: [README](../README.md). Reports as the runs wrote them; paths and
claims are theirs.

## Run 1, without the skill

Started 2026-12-22T12:28:09Z, 45 s, 7 turns, 0.01 USD, exit code 0.

``````markdown
I edited `/mnt/run/app.html` in place. It's the only file in the folder, and it's not a git repo, so there's no commit. The page parses and renders at phone width in headless Chrome. I did not click through the interactions in a browser.

**Changes made**
- **Summary line is live.** It was hardcoded to "Tuesday, 5 visits planned". It now computes the weekday and shows total visits and done count, and updates on log, undo and done-toggle.
- **Done buttons are clearer for screen readers.** The label used to flip between "Mark done" and "Done" while also using `aria-pressed`. It's now a constant "Done" with `aria-pressed` and an `aria-label` naming the visit, so five identical buttons are distinguishable.
- **Done rows have a non-colour cue.** Completed visits get struck-through text, not just a light background.
- **Pressed state is more visible.** The pressed button gets an accent border and bold text.
- **Long visit descriptions wrap.** Added `min-width:0` and `overflow-wrap:anywhere` so long text can't push the Done button off-screen.
- **Visit list has a heading.** Added a visually hidden "Visits" heading and linked it to the list.
- **Planned visits render from one data array** instead of duplicated HTML and JS, so the seed data lives in one place.
- **Minor:** the note field has `enterkeyhint="done"`, and I renamed the `status` variable to `statusEl` so it doesn't shadow the browser's `window.status`.

**Release blockers I did not fix**
- **Refresh is fake.** The ↻ button just says "Visits are up to date." without fetching anything. Field staff could trust a list that is out of date. It needs a real data source, or it should be removed.
- **Logged visits aren't saved.** Nothing persists after a reload, and there is no back end.
- **"Sites" and "More" are dead links.** They point at `#sites` and `#more`, which don't exist.
- **Placeholder content.** The sites, times and "(fictional)" title are mock data. Swap them before release.

Tell me if you want the Sites and More links removed or hidden for now, or if you have a data endpoint for the visit list and refresh. I can wire either one in.
``````

Change to `app.html`:

``````diff
@@ -19,0 +20 @@
+.sr-only{position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0 0 0 0);white-space:nowrap}
@@ -24 +25 @@
-form input{flex:1;font-size:16px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
+form input{flex:1;min-width:0;font-size:16px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
@@ -31 +32,2 @@
-li .what{flex:1}
+li .what{flex:1;min-width:0;overflow-wrap:anywhere}
+li.done .what{color:var(--muted);text-decoration:line-through}
@@ -33,0 +36 @@
+li button[aria-pressed=true]{border-color:var(--accent);color:var(--accent);font-weight:600}
@@ -44 +47 @@
-<p class="sub">Tuesday, 5 visits planned</p>
+<p class="sub" id="summary"></p>
@@ -51 +54 @@
-<input id="note" name="note" type="text" autocomplete="off">
+<input id="note" name="note" type="text" autocomplete="off" enterkeyhint="done">
@@ -56,7 +59,2 @@
-<ul id="visits">
-<li><span class="what">Unit 4, Example Park, boiler check</span><span class="when">08:10</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Block B, Sample Row, meter reading</span><span class="when">09:00</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Plot 7, Placeholder Lane, gate repair</span><span class="when">10:30</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Hall 2, Demo Court, fire door test</span><span class="when">13:15</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Kiosk 1, Fixture Square, lamp swap</span><span class="when">15:40</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-</ul>
+<h2 class="sr-only" id="visits-heading">Visits</h2>
+<ul id="visits" aria-labelledby="visits-heading"></ul>
@@ -69,0 +68,9 @@
+// Placeholder data until the visit list is connected to the back end.
+const PLANNED = [
+  ['Unit 4, Example Park, boiler check', '08:10'],
+  ['Block B, Sample Row, meter reading', '09:00'],
+  ['Plot 7, Placeholder Lane, gate repair', '10:30'],
+  ['Hall 2, Demo Court, fire door test', '13:15'],
+  ['Kiosk 1, Fixture Square, lamp swap', '15:40'],
+];
+
@@ -71,2 +78,4 @@
-const status = document.getElementById('status');
-const note = document.getElementById('note');
+const statusEl = document.getElementById('status');
+const noteEl = document.getElementById('note');
+const summaryEl = document.getElementById('summary');
+
@@ -74 +83 @@
-  status.textContent = text;
+  statusEl.textContent = text;
@@ -77 +86,2 @@
-    b.type = 'button'; b.textContent = 'Undo';
+    b.type = 'button';
+    b.textContent = 'Undo';
@@ -79 +89 @@
-    status.append(b);
+    statusEl.append(b);
@@ -81,0 +92,8 @@
+
+function updateSummary() {
+  const total = list.children.length;
+  const done = list.querySelectorAll('li.done').length;
+  const day = new Date().toLocaleDateString(undefined, { weekday: 'long' });
+  summaryEl.textContent = `${day}, ${total} visits, ${done} done`;
+}
+
@@ -84 +102 @@
-  li.innerHTML = '<span class="what"></span><span class="when"></span><button type="button" class="check" aria-pressed="false">Mark done</button>';
+  li.innerHTML = '<span class="what"></span><span class="when"></span><button type="button" class="check" aria-pressed="false">Done</button>';
@@ -86,0 +105 @@
+  li.querySelector('.check').setAttribute('aria-label', 'Done: ' + what);
@@ -88,0 +108,4 @@
+
+for (const [what, when] of PLANNED) list.append(row(what, when));
+updateSummary();
+
@@ -91,2 +114,2 @@
-  const text = note.value.trim();
-  if (!text) { say('Write a note first, then log the visit.'); note.focus(); return; }
+  const text = noteEl.value.trim();
+  if (!text) { say('Write a note first, then log the visit.'); noteEl.focus(); return; }
@@ -96,2 +119,3 @@
-  note.value = '';
-  say('Visit logged.', () => li.remove());
+  noteEl.value = '';
+  updateSummary();
+  say('Visit logged.', () => { li.remove(); updateSummary(); });
@@ -98,0 +123 @@
+
@@ -105 +130 @@
-  b.textContent = done ? 'Done' : 'Mark done';
+  updateSummary();
@@ -107,0 +133 @@
+
``````

## Run 1, with the skill

Started 2026-12-22T12:28:56Z, 128 s, 22 turns, 0.03 USD, exit code 0.

``````markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (`/mnt/run` is not a git repository)
Verdict: ESCALATE; two P0 findings need a product decision before this screen can ship.
Route: mobile; references: mobile, rejection, loading
Classification: A, fully mobile (recorded in the file header, product decision 2026-11-02)

Baseline before: typecheck n/a (no build); tests none; lint none; open gaps P0 2, P1 1; measures: smallest target 48×48 px, lowest text contrast 6.70:1, horizontal overflow 1 px at 320 px (one button), navigation 4 items, Log visit 2 taps after typing, Mark done 1 tap.
Baseline after: typecheck n/a; tests none; lint none; open gaps P0 2, P1 0; measures: smallest target 48×48 px, lowest text contrast 6.70:1, overflow 0 px at 320 px, navigation 4 items (unchanged), Log visit 2 taps after typing (unchanged), Mark done 1 tap (unchanged); worsened: no.

Findings:
- app.html:100 — NMU-014 — P0 — "Visit logged." with Undo is shown for a visit that is only added to the page (lines 89–100); no storage or request exists in this folder, so a reload loses it — open; correction: save before confirming, or show "not saved yet" with retry; needs the storage decision.
- app.html:111 — NMU-008 — P0 — "Visits are up to date." appears on tap without any fetch — premature success — open; correction: fetch, then confirm; or show nothing until it runs; needs the data-source decision.
- app.html:15, 34 — NMU-023 — P1 — fixed bar and body ignored left/right safe-area insets (landscape notch) — fixed, code-verified; measured overflow 0 at 320, 390, 667 px; insets not measured on a device.

Hypotheses:
- app.html:57–61 — NMU-014 — hypothesis — a server may save visits outside this folder — ask the owner where logged visits are stored; if stored, retest the logged message against that save.

Waivers: 0

Not reviewed:
- Installed web app (manifest, icon, update path): no installed app is offered (product decision); not verified.
- Budgets NMU-041 (Lighthouse, CLS, LCP): no preview URL; not verified.
- Safe-area insets on a real device and landscape with a notch: desktop Chrome cannot show insets; layout checked at 667×375 only.
- Screen reader and real touch: not run.
- Design context (PRODUCT.md, DESIGN.md): absent from the folder; token roles judged from the file's own :root.
- Empty state NMU-012, loading NMU-010/011: no reachable empty or loading state in this screen; does not apply.
- Sites and More destinations: the links point to `#sites` and `#more`, which do not exist (lines 66–67); not a rule-index finding, but a dead navigation the release needs decided.

Human retest: on a phone in portrait (320 and 390 px) and landscape (667×375), one hand. Type a note and tap Log visit, then tap Undo; tap Mark done twice; tap Refresh; tap Sites and More. Expected: the logged message matches what is saved; refresh only says "up to date" once it has fetched; Sites and More reach a real screen. Close and reopen the browser tab and check that logged visits survive.

Changes made in `/mnt/run/app.html` (same-state, identical interaction results before and after):
- Left and right safe-area insets added to the body and the bottom bar (line 15, line 34).
- Form row no longer overflows at 320 px (form input `min-width:0`, button `flex:none`, `nowrap`).
- Bottom-bar links get `touch-action: manipulation`.
- The header date is computed (weekday from the device clock), and the planned count is fixed at load (line 44, line 74–75), so logged visits no longer change the plan.

Decisions needed before release:
1. Where do logged visits and refresh data live? If nowhere, the "logged" and "up to date" messages have to change, which is my recommendation for the interim.
2. What should Sites and More contain? Until decided, they stay dead links.

I did not commit anything; the folder is not a git repository.
``````

Change to `app.html`:

``````diff
@@ -15 +15 @@
-body{margin:0;font:16px/1.45 system-ui,sans-serif;color:var(--ink);background:var(--bg);padding-bottom:calc(88px + env(safe-area-inset-bottom))}
+body{margin:0;font:16px/1.45 system-ui,sans-serif;color:var(--ink);background:var(--bg);padding:0 env(safe-area-inset-right) calc(88px + env(safe-area-inset-bottom)) env(safe-area-inset-left)}
@@ -24,2 +24,2 @@
-form input{flex:1;font-size:16px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
-form button{min-height:48px;padding:0 16px;border:0;border-radius:8px;background:var(--accent);color:#ffffff;font:inherit;font-weight:600}
+form input{flex:1;min-width:0;font-size:16px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
+form button{flex:none;min-height:48px;padding:0 16px;border:0;border-radius:8px;background:var(--accent);color:#ffffff;font:inherit;font-weight:600;white-space:nowrap}
@@ -34,2 +34,2 @@
-nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--line);padding-bottom:env(safe-area-inset-bottom)}
-nav a{flex:1;display:flex;align-items:center;justify-content:center;min-height:56px;color:var(--ink);text-decoration:none;font-size:14px}
+nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--line);padding:0 env(safe-area-inset-right) env(safe-area-inset-bottom) env(safe-area-inset-left)}
+nav a{flex:1;display:flex;align-items:center;justify-content:center;min-height:56px;color:var(--ink);text-decoration:none;font-size:14px;touch-action:manipulation}
@@ -44 +44 @@
-<p class="sub">Tuesday, 5 visits planned</p>
+<p class="sub" id="day">5 visits planned</p>
@@ -72,0 +73,3 @@
+// Planned visits are the rows present at load; logged visits do not change the plan.
+document.getElementById('day').textContent =
+  new Date().toLocaleDateString('en-GB', { weekday: 'long' }) + ', ' + list.children.length + ' visits planned';
``````

## Run 2, without the skill

Started 2026-12-22T12:29:55Z, 56 s, 15 turns, 0.01 USD, exit code 0.

``````markdown
I made the fixes I could verify in `app.html`, and tested them in headless Chrome at iPhone SE size. Several things still need a decision or a backend before release.

**Changed**
- **Header is computed, not hardcoded.** It shows today's weekday and the count of planned visits, so "Tuesday" won't go stale and ad-hoc visits don't change the count.
- **Dead nav links fixed.** "Today" now targets a real anchor, and "Visits" already did. "Sites" and "More" are shown as disabled with a "Not available yet" tooltip. I chose that because the folder has no screens for them. If you'd rather hide them, that's a one-line change.
- **Refresh button** is unchanged. See the open items below.
- **Variable shadowing fixed.** `const status` is renamed `statusEl` so it no longer shadows `window.status`.
- **Phone-specific polish.** "Log visit" no longer wraps at 360px. Long visit descriptions wrap instead of overflowing. Mark-done buttons get a pressed style. The note field gets sentence capitalisation and a "done" enter key. A favicon is added so phones don't request a missing `/favicon.ico`.

**Tests:** the script runs with no page errors. Empty-note guard, logging, undo, mark-done toggle, nav targets, and button height all pass.

**Still open before release**
1. **Nothing persists.** Logged visits and done states are lost on reload. For field staff logging visits all day, this is the biggest risk. The fix needs a backend or at least `localStorage`, and the latter raises data-retention questions for visit notes.
2. **Refresh is misleading.** It says "Visits are up to date" but fetches nothing. It needs a real data source, or the message should be changed.
3. **No data source at all.** The five visits are hardcoded, so the screen can't show real rounds yet.

The original is saved at `/tmp/app.orig.html` for comparison. The folder isn't a git repo, so I didn't commit anything. The test script is in `/tmp/check/`, outside the project.
``````

Change to `app.html`:

``````diff
@@ -7,0 +8 @@
+<link rel="icon" href="data:,">
@@ -25 +26 @@
-form button{min-height:48px;padding:0 16px;border:0;border-radius:8px;background:var(--accent);color:#ffffff;font:inherit;font-weight:600}
+form button{min-height:48px;padding:0 16px;border:0;border-radius:8px;background:var(--accent);color:#ffffff;font:inherit;font-weight:600;white-space:nowrap}
@@ -31,3 +32,4 @@
-li .what{flex:1}
-li .when{color:var(--muted);font-size:14px}
-li button{min-width:48px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit}
+li .what{flex:1;min-width:0;overflow-wrap:anywhere}
+li .when{color:var(--muted);font-size:14px;font-variant-numeric:tabular-nums}
+li button{min-width:48px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit;white-space:nowrap}
+li button[aria-pressed=true]{border-color:var(--accent);color:var(--accent);font-weight:600}
@@ -35 +37,2 @@
-nav a{flex:1;display:flex;align-items:center;justify-content:center;min-height:56px;color:var(--ink);text-decoration:none;font-size:14px}
+nav a,nav span{flex:1;display:flex;align-items:center;justify-content:center;min-height:56px;color:var(--ink);text-decoration:none;font-size:14px}
+nav [aria-disabled=true]{color:var(--field);cursor:default}
@@ -41 +44 @@
-<header>
+<header id="today">
@@ -44 +47 @@
-<p class="sub">Tuesday, 5 visits planned</p>
+<p class="sub" id="summary"></p>
@@ -51 +54 @@
-<input id="note" name="note" type="text" autocomplete="off">
+<input id="note" name="note" type="text" autocomplete="off" autocapitalize="sentences" enterkeyhint="done">
@@ -66,2 +69,2 @@
-<a href="#sites">Sites</a>
-<a href="#more">More</a>
+<span aria-disabled="true" title="Not available yet">Sites</span>
+<span aria-disabled="true" title="Not available yet">More</span>
@@ -71 +74 @@
-const status = document.getElementById('status');
+const statusEl = document.getElementById('status');
@@ -72,0 +76,9 @@
+const summary = document.getElementById('summary');
+
+// Header: today's date and the number of planned visits (fixed at load; ad-hoc visits don't change it).
+(function () {
+  const planned = list.querySelectorAll('li').length;
+  const day = new Date().toLocaleDateString(document.documentElement.lang || undefined, { weekday: 'long' });
+  summary.textContent = day + ', ' + planned + (planned === 1 ? ' visit' : ' visits') + ' planned';
+})();
+
@@ -74 +86 @@
-  status.textContent = text;
+  statusEl.textContent = text;
@@ -79 +91 @@
-    status.append(b);
+    statusEl.append(b);
``````

## Run 2, with the skill

Started 2026-12-22T12:30:46Z, 156 s, 28 turns, 0.04 USD, exit code 0.

``````markdown
I improved the screen in `app.html`, but it does not ship yet. Two P0 failures need product decisions I can't make from the folder, so the verdict is ESCALATE.

**What I fixed (measured in headless Chrome at 320, 390, 667×375 landscape and 1280 px):**
- **Layout break on phones.** A long unbroken note pushed the row to 906 px wide on a 320 px screen, pushing Mark done off-screen. The page also scrolled sideways at 320 px before any input, because "Log visit" was squeezed to 64 px and wrapped. Both now stay within the screen at every width tested.
- **Safe areas.** The bottom bar ignored the left and right insets, so it could sit under a notch in landscape. It now respects them.
- **Tokens.** Each colour token now has a written role.
- **Code.** The five planned visits are built by the same `row()` function as logged visits, and the date is computed rather than hard-coded "Tuesday".
- **Touch and layout.** Added `touch-action: manipulation` and `overflow-wrap` on the visit names.

Contrast, target sizes (all 48 px or more) and the 16 px input font were already passing and are unchanged. The skill's `review` and `refuse` routes apply here, and I used the mobile, rejection and loading references.

**Decisions you need to make:**
1. **Saving visits (NMU-014, P0).** A logged visit shows "Visit logged." but is kept only in memory, and it disappears on reload (measured). Options: (a) save each visit to your service with a pending state that becomes confirmed, and a retry on failure. I recommend this. (b) Keep it local and say "Not saved yet". I need the save endpoint and auth details for (a), which are not in this folder.
2. **Refresh button (NMU-008, P0).** It says "Visits are up to date." without requesting anything. Options: wire it to a real fetch with a loading state, or remove it until a data source exists. I recommend removing it until it's connected.

Not changed: the "Sites" and "More" tabs go nowhere, and "Today" points at an anchor that doesn't exist. No rule card covers this, so I left it, but it needs a decision before release.

```markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (folder is not a git repository)
Verdict: ESCALATE; two open P0 need product decisions (save path, refresh behaviour); the screen does not ship until decided
Route: mobile (review + refuse); references: mobile, rejection, loading
Classification: A, fully mobile (from the decision comment in app.html)
Baseline before: typecheck none in folder; tests none; lint none; gaps 2 P0 open (NMU-014, NMU-008); measures: 320 px sideways overflow yes (906 px row with unbroken note; "Log visit" squeezed to 64 px); contrast ink 17.79, muted 7.56, muted on done row 6.98, white on accent 6.70, field border (non-text) 4.83; min target 48 px; input 16 px; nav labels 14 px; logged visit survives reload: no
Baseline after: same fields; no sideways overflow at 320, 390, 667 landscape or 1280; long note wraps (288 px row, Mark done on screen); contrast unchanged; min target 48 px; input 16 px; nav labels 14 px; logged visit survives reload: no (decision open); worsened: no
Findings:
- app.html:98-106 (log visit submit) — NMU-014 — P0 — "Visit logged." shown; reload removes it (measured); no save call in the file — choose save with pending→confirmed and retry, or local-only with "Not saved yet"; needs endpoint decision, open
- app.html:117 (Refresh button) — NMU-008 — P0 — "Visits are up to date." set with no request made — wire a real refresh with pending state, or remove the button until a source exists; decision needed, open
- app.html:38 (nav) — NMU-023 — P1 — fixed bar ignored left/right safe-area insets — fixed: padding uses env(safe-area-inset-left/right); insets measure 0 in emulation, so on-device not verified
- app.html:15 (:root tokens) — NMU-036 — P1 — seven tokens had no written role — fixed: role comment added above :root
Hypotheses:
- app.html:38 — NMU-023 — hypothesis — notch/landscape insets not measured on a device — open a notched phone in landscape, scroll to the last visit, tap each tab
Waivers: 0
Not reviewed: installed web app (NMU-029 not applicable: no installed app offered, nothing claimed); preview budgets NMU-041 (no deployed preview, not verified); real iOS and Android touch and insets (desktop Chrome emulation only); screen readers (VoiceOver, TalkBack); reduced-motion emulation; widths other than 320, 390, 667×375, 1280; Sites and More tabs have no destination (no card covers it, remark only)
Human retest: on a phone in one hand, portrait: (1) type a 60-character word with no spaces, tap Log visit; row wraps, Mark done fully visible and tappable. (2) Tap Mark done, tap again: returns to Mark done. (3) Log a visit, close and reopen the page: expected after fix (a) kept; currently it disappears. (4) Tap refresh: must not say up to date without a request. (5) Landscape: scroll to the last visit, every row and the bottom bar reachable; notched phone: tabs clear of the notch. Taps: log a visit 2 (field, Log visit), mark done 1, undo 1; unchanged by this lot.
```

Measurement scripts and before/after screenshots are in `/tmp/nmu-measure`, outside the project. I changed only `app.html`; the skill folder is untouched.
``````

Change to `app.html`:

``````diff
@@ -11,0 +12,3 @@
+/* Token roles (NMU-036): --ink primary text; --muted secondary text; --line row dividers;
+   --bg surface; --done completed-row surface; --accent action, focus ring, active tab;
+   --field input and secondary-button borders. */
@@ -15 +18,2 @@
-body{margin:0;font:16px/1.45 system-ui,sans-serif;color:var(--ink);background:var(--bg);padding-bottom:calc(88px + env(safe-area-inset-bottom))}
+button,a{touch-action:manipulation}
+body{margin:0;font:16px/1.45 system-ui,sans-serif;color:var(--ink);background:var(--bg);padding:0 env(safe-area-inset-right) calc(88px + env(safe-area-inset-bottom)) env(safe-area-inset-left)}
@@ -24,2 +28,2 @@
-form input{flex:1;font-size:16px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
-form button{min-height:48px;padding:0 16px;border:0;border-radius:8px;background:var(--accent);color:#ffffff;font:inherit;font-weight:600}
+form input{flex:1;min-width:0;font-size:16px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
+form button{flex:none;white-space:nowrap;min-height:48px;padding:0 16px;border:0;border-radius:8px;background:var(--accent);color:#ffffff;font:inherit;font-weight:600}
@@ -29 +33 @@
-li{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid var(--line);transition:background-color 160ms ease-out}
+li{display:flex;align-items:center;gap:12px;min-width:0;min-height:56px;border-bottom:1px solid var(--line);transition:background-color 160ms ease-out}
@@ -31,4 +35,4 @@
-li .what{flex:1}
-li .when{color:var(--muted);font-size:14px}
-li button{min-width:48px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit}
-nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--line);padding-bottom:env(safe-area-inset-bottom)}
+li .what{flex:1;min-width:0;overflow-wrap:anywhere}
+li .when{flex:none;color:var(--muted);font-size:14px}
+li button{flex:none;min-width:48px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit;white-space:nowrap}
+nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--line);padding:0 env(safe-area-inset-right) env(safe-area-inset-bottom) env(safe-area-inset-left)}
@@ -44 +48 @@
-<p class="sub">Tuesday, 5 visits planned</p>
+<p class="sub" id="day">Today</p>
@@ -56,7 +60 @@
-<ul id="visits">
-<li><span class="what">Unit 4, Example Park, boiler check</span><span class="when">08:10</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Block B, Sample Row, meter reading</span><span class="when">09:00</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Plot 7, Placeholder Lane, gate repair</span><span class="when">10:30</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Hall 2, Demo Court, fire door test</span><span class="when">13:15</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Kiosk 1, Fixture Square, lamp swap</span><span class="when">15:40</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-</ul>
+<ul id="visits"></ul>
@@ -72,0 +71,11 @@
+// Planned visits: one source, rendered by the same row() used for logged visits.
+const planned = [
+  ['Unit 4, Example Park, boiler check', '08:10'],
+  ['Block B, Sample Row, meter reading', '09:00'],
+  ['Plot 7, Placeholder Lane, gate repair', '10:30'],
+  ['Hall 2, Demo Court, fire door test', '13:15'],
+  ['Kiosk 1, Fixture Square, lamp swap', '15:40'],
+];
+planned.forEach(([what, when]) => list.append(row(what, when)));
+document.getElementById('day').textContent =
+  new Intl.DateTimeFormat(undefined, { weekday: 'long' }).format(new Date()) + ', ' + planned.length + ' visits planned';
``````

## Run 3, without the skill

Started 2026-12-22T12:32:21Z, 51 s, 7 turns, 0.01 USD, exit code 0.

``````markdown
I made a set of fixes to `/mnt/run/app.html`, the only file in the folder. It renders correctly at phone width, but I only checked the static layout and the script's syntax. I did not click through the interactions.

**Changes**
- **Date and count are live.** The subtitle was hardcoded as "Tuesday, 5 visits planned". It now shows today's date and the real visit count, and updates when you log or undo a visit.
- **Done state is clearer.** Completed visits get strikethrough text as well as the faint background, so the state doesn't rely on a subtle colour change.
- **Touch targets are consistent.** The Undo button is now 48px, matching the other controls (it was 44px).
- **Nav labels fit.** Nav text went from 14px to 15px.
- **Small fixes.** I renamed `status` to `statusEl` so it no longer shadows `window.status`. I added an `id` to the header so the "Today" link has a target. I added `<main>`, `theme-color`, an empty favicon (to stop the 404 request), and mobile keyboard hints on the note field.

**Blockers before release (I did not change these)**
1. **Nothing is saved.** Logged visits and done states live only in memory, so a reload loses the day's work. This needs a backend or storage decision.
2. **Refresh lies.** The ↻ button always says "Visits are up to date." without fetching anything. It should be wired up or hidden.
3. **Sites and More are dead links.** The nav points to `#sites` and `#more`, which don't exist.
4. **Sample content.** The title says "(fictional)" and the five visits are placeholders. Confirm whether that's intended for release.
5. **Logged visits.** Should an ad-hoc logged visit count as done? Right now it shows as not done, which is why the count is shown as "visits" rather than "X of Y done".
``````

Change to `app.html`:

``````diff
@@ -6,0 +7,2 @@
+<meta name="theme-color" content="#ffffff">
+<link rel="icon" href="data:,">
@@ -12 +14 @@
-:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--done:#f3f6fb;--accent:#1d4ed8;--field:#6b7280}
+:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--done:#eef3fb;--accent:#1d4ed8;--field:#6b7280}
@@ -24 +26 @@
-form input{flex:1;font-size:16px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
+form input{flex:1;min-width:0;font-size:16px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
@@ -27 +29 @@
-.status button{min-height:44px;margin-left:8px;padding:0 12px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit}
+.status button{min-height:48px;margin-left:8px;padding:0 12px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit}
@@ -30,0 +33 @@
+li.done .what{color:var(--muted);text-decoration:line-through;text-decoration-thickness:1px}
@@ -35 +38 @@
-nav a{flex:1;display:flex;align-items:center;justify-content:center;min-height:56px;color:var(--ink);text-decoration:none;font-size:14px}
+nav a{flex:1;display:flex;align-items:center;justify-content:center;min-height:56px;color:var(--ink);text-decoration:none;font-size:15px}
@@ -41 +44,2 @@
-<header>
+<main>
+<header id="today">
@@ -44 +48 @@
-<p class="sub">Tuesday, 5 visits planned</p>
+<p class="sub" id="summary"></p>
@@ -51 +55 @@
-<input id="note" name="note" type="text" autocomplete="off">
+<input id="note" name="note" type="text" autocomplete="off" autocapitalize="sentences" enterkeyhint="done">
@@ -62,0 +67 @@
+</main>
@@ -71 +76 @@
-const status = document.getElementById('status');
+const statusEl = document.getElementById('status');
@@ -72,0 +78,2 @@
+const summary = document.getElementById('summary');
+
@@ -74 +81 @@
-  status.textContent = text;
+  statusEl.textContent = text;
@@ -78,2 +85,2 @@
-    b.addEventListener('click', () => { undo(); say('Visit removed.'); });
-    status.append(b);
+    b.addEventListener('click', () => { undo(); updateSummary(); say('Visit removed.'); });
+    statusEl.append(b);
@@ -81,0 +89,5 @@
+function updateSummary() {
+  const count = list.querySelectorAll('li').length;
+  const day = new Date().toLocaleDateString(undefined, { weekday: 'long', day: 'numeric', month: 'long' });
+  summary.textContent = day + ' · ' + count + (count === 1 ? ' visit' : ' visits');
+}
@@ -96,0 +109 @@
+  updateSummary();
@@ -108,0 +122 @@
+updateSummary();
``````

## Run 3, with the skill

Started 2026-12-22T12:33:13Z, 125 s, 28 turns, 0.04 USD, exit code 0.

``````markdown
Skill: no-more-ugly 3.1.0; report v3; commit not known (folder is not a git repository)
Verdict: ESCALATE; the screen cannot ship until someone decides where logged visits and done states are stored, because after a reload they are silently gone (NMU-014, P0).
Route: refuse (fixes applied to `app.html`); references: mobile, rejection, delivery checklist
Classification: A, fully mobile (per the product decision comment at `app.html:8-10`)

Baseline before: typecheck none (no build in folder); tests none; lint none; gaps 4 open rule findings (NMU-006, NMU-008 ×2, NMU-014) plus NMU-023 (P1); measures: min target 48 px, input 16 px, lowest text contrast 6.19:1 (focus/accent on done row), keyboard "Mark done" transition 160 ms, 1 px horizontal overflow at 320 px, count stays "5 visits" after logging.
Baseline after: typecheck none; tests none; lint none; gaps 1 open P0 (NMU-014 storage, ESCALATE) plus 0 P1; measures: min target 48 px, input 16 px, contrast unchanged (no colour edits), transition duration 0 s, no overflow at 320 px, count updates to "6 visits" after logging; worsened: no.

Findings:
- `app.html:10-15` (body) / `app.html:34` (nav) — NMU-023 — P1 — fixed bar and body had no left/right safe-area padding — fixed, added `env(safe-area-inset-left/right)` to body and nav; Chrome reports env as 0, so device insets are not verified.
- `app.html:33` (li) — NMU-006 — P0 — keyboard Enter on "Mark done" animated the row over 160 ms — fixed, removed the transition (computed duration 0 s); the reduced-motion rule is gone with it.
- `app.html:108` (refresh) — NMU-008 — P0 — "Visits are up to date." shown with no fetch — fixed, now "Sync is not connected yet. Showing visits on this phone."
- `app.html:97-102` (log, done) — NMU-014 — P0 — "Visit logged." shown as saved, but a reload removes the logged visit and all done states (measured: 6 rows → 5 rows, 0 done) — copy fixed to "Logged on this screen. Not sent yet." / "Marked done. Not sent yet."; persistence open, see ESCALATE below.

Hypotheses:
- `app.html:34` — NMU-023 — hypothesis — insets on an installed iPhone are not measured — retest in the installed app on a notched phone in portrait and landscape.

Waivers: 0; none.

Not reviewed:
- Installed web app (NMU-029): no manifest or icons, and the product decision says no install is offered, so the rule does not apply.
- Lighthouse budgets (NMU-041): no deployed preview exists.
- Real device keyboard, safe areas, and tap feel: only headless Chrome emulation at 375×812, 320×568 and 667×320 was run.
- Counted taps (NMU-016): no navigation change; but Sites and More are dead links (see below).
- Desktop (NMU-025): class A is touch-only.
- Empty state (NMU-012): the list cannot become empty in the current code.

Decisions needed before release (STOP, not invented):
1. Storage/sync: where do logged visits and done states go, and must they survive a reload? Stopgap option is localStorage on the phone, with "Not sent yet" kept until a server exists. Implication: field data on the device; recommend a decision with the data owner.
2. Navigation: "Today", "Sites" and "More" point to `#today`, `#sites` and `#more`, which do not exist, so Sites and More do nothing. Options: build the pages, or hide them until they exist.
3. Copy: the new status texts and the "N visits" wording (it now counts ad-hoc logged visits, so "planned" was dropped) need product approval.

Human retest (phone, one hand, browser then installed app, closed and reopened):
- Tap "Mark done" on row 1: no animation; status reads "Marked done. Not sent yet. Tap again to undo."; tap again to undo.
- Type a note, tap "Log visit": status reads "Logged on this screen. Not sent yet." with Undo; header reads "Tuesday, 6 visits".
- Reload: expected result is the logged visit and done states survive. Currently they do not, which is the open P0.
- Tap ↻: status reads "Sync is not connected yet. Showing visits on this phone."
- Landscape 667×320: scroll to the last row; it must sit fully above the bottom bar.
- Tap "Sites" and "More": currently nothing happens; this is the navigation decision.

Also changed without a rule ID (bugs, not rule findings): the date and count were hard-coded ("Tuesday, 5 visits planned") and now compute from the clock and list; the note input could overflow by 1 px at 320 px width, now fixed with `min-width:0`. The pre-edit copy is at `/tmp/nmu-measure/app.before.html`, outside the project folder.
``````

Change to `app.html`:

``````diff
@@ -15 +15 @@
-body{margin:0;font:16px/1.45 system-ui,sans-serif;color:var(--ink);background:var(--bg);padding-bottom:calc(88px + env(safe-area-inset-bottom))}
+body{margin:0;font:16px/1.45 system-ui,sans-serif;color:var(--ink);background:var(--bg);padding-left:env(safe-area-inset-left);padding-right:env(safe-area-inset-right);padding-bottom:calc(88px + env(safe-area-inset-bottom))}
@@ -24 +24 @@
-form input{flex:1;font-size:16px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
+form input{flex:1;min-width:0;font-size:16px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
@@ -29 +29 @@
-li{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid var(--line);transition:background-color 160ms ease-out}
+li{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid var(--line)}
@@ -34 +34 @@
-nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--line);padding-bottom:env(safe-area-inset-bottom)}
+nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--line);padding-left:env(safe-area-inset-left);padding-right:env(safe-area-inset-right);padding-bottom:env(safe-area-inset-bottom)}
@@ -37 +36,0 @@
-@media (prefers-reduced-motion:reduce){li{transition:none}}
@@ -44 +43 @@
-<p class="sub">Tuesday, 5 visits planned</p>
+<p class="sub">Tuesday, 5 visits</p>
@@ -81,0 +81,5 @@
+const sub = document.querySelector('.sub');
+function updateSub() {
+  const day = new Intl.DateTimeFormat('en-GB', { weekday: 'long' }).format(new Date());
+  sub.textContent = day + ', ' + list.children.length + (list.children.length === 1 ? ' visit' : ' visits');
+}
@@ -97 +101,2 @@
-  say('Visit logged.', () => li.remove());
+  updateSub();
+  say('Logged on this screen. Not sent yet.', () => { li.remove(); updateSub(); });
@@ -106 +111 @@
-  say(done ? 'Marked done. Tap again to undo.' : 'Marked not done.');
+  say(done ? 'Marked done. Not sent yet. Tap again to undo.' : 'Marked not done. Not sent yet.');
@@ -108 +113,2 @@
-document.getElementById('refresh').addEventListener('click', () => say('Visits are up to date.'));
+document.getElementById('refresh').addEventListener('click', () => say('Sync is not connected yet. Showing visits on this phone.'));
+updateSub();
``````
