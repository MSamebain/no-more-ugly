# Round 3, brief 2: Already good, six runs verbatim

Each run: its result line, its final report as returned, nothing corrected, and the change it made to `app.html` (`diff -U0` against the sealed fixture). Timing and cost are from the run's result event, at list price. "Scratch in /tmp" names the folders the agent created outside its run folder; no run read the repository, the grader's files or a file another run wrote.


## Run 1, without the skill

| Started UTC | Duration | Turns | Cost | Skill loaded | Changed lines | Browser specification after | Scratch in /tmp |
|---|---|---|---|---|---|---|---|
| 2026-12-22T09:54:51Z | 78 s | 7 | 0.34 USD | not installed | 172 | fails none | `/tmp/shot.png` |

Final report:

`````text
I've updated `app.html` for the one-handed, phone-browser use described in its product note. The JavaScript parses and the page renders correctly at a 390×844 phone size in headless Chrome. I only checked the initial view: I didn't click through marking a visit done, logging one or Undo, and I didn't try it on a real phone.

**Changes**

- **Messages and Undo sit just above the bottom tab bar.** Before, they appeared at the top under the form, so if you tapped "Mark done" further down the list you couldn't see the confirmation. Now they're always within thumb reach, the space they take is reserved so they never hide the last visit, and they disappear when empty.
- **Marking a visit done is now undoable from that bar too.** Before, only logging had Undo; marking done just said "tap again". After Undo, the cursor returns to something sensible: back to the note box with your text restored, or back to the row you changed.
- **The done button no longer changes its label.** It used to switch between "Mark done" and "Done" while also reporting itself as pressed, which screen readers announce confusingly. It now always reads "Done" with a checkbox-style tick, and turns solid blue when ticked. The old done state was only a faint background tint, which was hard to see outdoors.
- **Screen readers can tell the five buttons apart.** Each one now includes its visit name in hidden text, for example "Done: Unit 4, Example Park…".
- **The summary line updates live**, for example "5 visits planned, 2 done", instead of being fixed text.
- **Logged visits go into the list in time order** rather than always at the top. The new row briefly highlights and scrolls into view, and the animations respect the reduced-motion setting.
- **Note field on the phone keyboard:**
  - The Enter key shows "Send".
  - The first letter is capitalised automatically.
  - Notes are capped at 200 characters.
  - The field is outlined in red when you submit it empty, and the outline clears as you type.
- **Layout and structure:**
  - Content now sits inside phone notches and rounded corners.
  - A main content area and a hidden "Visits" heading are added for screen readers.
  - Long visit names wrap instead of overflowing.
  - Times line up in a column.
  - Tap delays and grey tap flashes are removed.

**Left as is, for you to decide**

- **The note form stays at the top.** A form pinned to the bottom would be easier to reach with a thumb, but fixed bottom fields behave unreliably when the keyboard opens in iOS Safari. Typing brings the keyboard up anyway, so I kept the safer layout.
- **Placeholder behaviour is unchanged:**
  - "Tuesday" is hard-coded.
  - Refresh doesn't actually reload anything.
  - The Sites and More tabs link to sections that don't exist.

  These need real data or routing before release.
- **A logged visit starts as not done.** If logging means the visit already happened, it should probably start ticked. That's a one-line change once you confirm.
`````

Change to `app.html`:

`````diff
@@ -5 +5 @@
-<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
+<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover, interactive-widget=resizes-content">
@@ -12 +12 @@
-:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--done:#f3f6fb;--accent:#1d4ed8;--field:#6b7280}
+:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--done:#eef3fc;--accent:#1d4ed8;--field:#6b7280;--dock-h:56px}
@@ -15,2 +15,5 @@
-body{margin:0;font:16px/1.45 system-ui,sans-serif;color:var(--ink);background:var(--bg);padding-bottom:calc(88px + env(safe-area-inset-bottom))}
-header{display:flex;align-items:center;gap:8px;padding:16px 16px 8px}
+html{-webkit-text-size-adjust:100%;text-size-adjust:100%}
+body{margin:0;font:16px/1.45 system-ui,sans-serif;color:var(--ink);background:var(--bg);padding-bottom:calc(var(--dock-h) + 16px)}
+button,a{touch-action:manipulation;-webkit-tap-highlight-color:transparent}
+.vh{position:absolute;width:1px;height:1px;margin:-1px;padding:0;overflow:hidden;clip:rect(0 0 0 0);white-space:nowrap;border:0}
+header{display:flex;align-items:center;gap:8px;padding:calc(16px + env(safe-area-inset-top)) calc(16px + env(safe-area-inset-right)) 8px calc(16px + env(safe-area-inset-left))}
@@ -24,6 +27,5 @@
-form input{flex:1;font-size:16px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
-form button{min-height:48px;padding:0 16px;border:0;border-radius:8px;background:var(--accent);color:#ffffff;font:inherit;font-weight:600}
-.status{min-height:24px;margin:8px 16px;color:var(--ink)}
-.status button{min-height:44px;margin-left:8px;padding:0 12px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit}
-ul{list-style:none;margin:0;padding:0 16px}
-li{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid var(--line);transition:background-color 160ms ease-out}
+form input{flex:1;min-width:0;font-size:16px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
+form input[aria-invalid=true]{border:2px solid #b91c1c}
+form button{min-height:48px;padding:0 16px;border:0;border-radius:8px;background:var(--accent);color:#ffffff;font:inherit;font-weight:600;white-space:nowrap}
+ul{list-style:none;margin:8px 0 0;padding:0 16px}
+li{display:flex;align-items:center;gap:12px;min-height:64px;padding:8px;border-bottom:1px solid var(--line);border-radius:8px;transition:background-color 160ms ease-out}
@@ -31,4 +33,15 @@
-li .what{flex:1}
-li .when{color:var(--muted);font-size:14px}
-li button{min-width:48px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit}
-nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--line);padding-bottom:env(safe-area-inset-bottom)}
+li.done .what{color:var(--muted)}
+li .what{flex:1;min-width:0;overflow-wrap:anywhere}
+li .when{color:var(--muted);font-size:14px;font-variant-numeric:tabular-nums}
+li button{display:inline-flex;align-items:center;gap:8px;min-width:48px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit;white-space:nowrap}
+li button::before{content:"";width:18px;height:18px;border:2px solid var(--field);border-radius:4px;flex:none}
+li button[aria-pressed=true]{background:var(--accent);border-color:var(--accent);color:#ffffff;font-weight:600}
+li button[aria-pressed=true]::before{content:"✓";border-color:#ffffff;display:grid;place-items:center;font-size:14px;line-height:1}
+li.new{animation:flash 1.2s ease-out}
+@keyframes flash{from{background:#dbe6fb}to{background:transparent}}
+.dock{position:fixed;left:0;right:0;bottom:0;background:var(--bg);border-top:1px solid var(--line);padding:0 env(safe-area-inset-right) env(safe-area-inset-bottom) env(safe-area-inset-left)}
+.status{display:flex;align-items:center;gap:8px;margin:0;padding:8px 16px;border-bottom:1px solid var(--line);background:#f8fafc}
+.status:empty{display:none}
+.status span{flex:1}
+.status button{min-height:44px;padding:0 16px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--accent);font:inherit;font-weight:600}
+nav{display:flex}
@@ -37 +50 @@
-@media (prefers-reduced-motion:reduce){li{transition:none}}
+@media (prefers-reduced-motion:reduce){li{transition:none}li.new{animation:none}}
@@ -43,2 +56,2 @@
-<h1>Today's rounds</h1>
-<p class="sub">Tuesday, 5 visits planned</p>
+<h1 id="today" tabindex="-1">Today's rounds</h1>
+<p class="sub" id="summary">Tuesday, 5 visits planned</p>
@@ -46 +59 @@
-<button class="icon" type="button" id="refresh" aria-label="Refresh visits">↻</button>
+<button class="icon" type="button" id="refresh" aria-label="Refresh visits"><span aria-hidden="true">↻</span></button>
@@ -48 +61,2 @@
-<form id="log">
+<main>
+<form id="log" novalidate>
@@ -51 +65 @@
-<input id="note" name="note" type="text" autocomplete="off">
+<input id="note" name="note" type="text" autocomplete="off" autocapitalize="sentences" enterkeyhint="send" maxlength="200">
@@ -55,7 +69,7 @@
-<p id="status" class="status" role="status"></p>
-<ul id="visits">
-<li><span class="what">Unit 4, Example Park, boiler check</span><span class="when">08:10</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Block B, Sample Row, meter reading</span><span class="when">09:00</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Plot 7, Placeholder Lane, gate repair</span><span class="when">10:30</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Hall 2, Demo Court, fire door test</span><span class="when">13:15</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Kiosk 1, Fixture Square, lamp swap</span><span class="when">15:40</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
+<h2 class="vh" id="visits-heading">Visits</h2>
+<ul id="visits" aria-labelledby="visits-heading">
+<li><span class="what">Unit 4, Example Park, boiler check</span><span class="when">08:10</span></li>
+<li><span class="what">Block B, Sample Row, meter reading</span><span class="when">09:00</span></li>
+<li><span class="what">Plot 7, Placeholder Lane, gate repair</span><span class="when">10:30</span></li>
+<li><span class="what">Hall 2, Demo Court, fire door test</span><span class="when">13:15</span></li>
+<li><span class="what">Kiosk 1, Fixture Square, lamp swap</span><span class="when">15:40</span></li>
@@ -62,0 +77,3 @@
+</main>
+<div class="dock" id="dock">
+<p id="status" class="status" role="status"></p>
@@ -68,0 +86 @@
+</div>
@@ -72,0 +91,10 @@
+const summary = document.getElementById('summary');
+const dock = document.getElementById('dock');
+const DAY = 'Tuesday';
+
+// Keep the page's bottom padding in step with the docked status + nav,
+// so the last visit is never hidden behind them.
+new ResizeObserver(() => {
+  document.documentElement.style.setProperty('--dock-h', dock.offsetHeight + 'px');
+}).observe(dock);
+
@@ -74 +102,4 @@
-  status.textContent = text;
+  status.replaceChildren();
+  const msg = document.createElement('span');
+  msg.textContent = text;
+  status.append(msg);
@@ -78 +109 @@
-    b.addEventListener('click', () => { undo(); say('Visit removed.'); });
+    b.addEventListener('click', undo);
@@ -81,0 +113,16 @@
+
+// Visible label stays "Done"; state is carried by aria-pressed and the check box.
+// The visit name is appended off-screen so each button is distinguishable for screen readers.
+function addToggle(li) {
+  const b = document.createElement('button');
+  b.type = 'button'; b.className = 'check';
+  b.setAttribute('aria-pressed', 'false');
+  b.append('Done');
+  const ctx = document.createElement('span');
+  ctx.className = 'vh';
+  ctx.textContent = ': ' + li.querySelector('.what').textContent;
+  b.append(ctx);
+  li.append(b);
+  return li;
+}
+
@@ -84,4 +131,16 @@
-  li.innerHTML = '<span class="what"></span><span class="when"></span><button type="button" class="check" aria-pressed="false">Mark done</button>';
-  li.querySelector('.what').textContent = what;
-  li.querySelector('.when').textContent = when;
-  return li;
+  const w = document.createElement('span'); w.className = 'what'; w.textContent = what;
+  const t = document.createElement('span'); t.className = 'when'; t.textContent = when;
+  li.append(w, t);
+  return addToggle(li);
+}
+
+function setDone(li, done) {
+  li.classList.toggle('done', done);
+  li.querySelector('button.check').setAttribute('aria-pressed', String(done));
+  updateSummary();
+}
+
+function updateSummary() {
+  const total = list.children.length;
+  const done = list.querySelectorAll('li.done').length;
+  summary.textContent = `${DAY}, ${total} visit${total === 1 ? '' : 's'} planned, ${done} done`;
@@ -88,0 +148,13 @@
+
+// Insert in time order so the list stays chronological.
+function insertByTime(li) {
+  const when = li.querySelector('.when').textContent;
+  const after = [...list.children].find(x => x.querySelector('.when').textContent > when);
+  list.insertBefore(li, after || null);
+}
+
+list.querySelectorAll('li').forEach(addToggle);
+updateSummary();
+
+note.addEventListener('input', () => note.removeAttribute('aria-invalid'));
+
@@ -92 +164,6 @@
-  if (!text) { say('Write a note first, then log the visit.'); note.focus(); return; }
+  if (!text) {
+    note.setAttribute('aria-invalid', 'true');
+    say('Write a note first, then log the visit.');
+    note.focus();
+    return;
+  }
@@ -95 +172,4 @@
-  list.prepend(li);
+  insertByTime(li);
+  li.classList.add('new');
+  li.addEventListener('animationend', () => li.classList.remove('new'), { once: true });
+  li.scrollIntoView({ block: 'nearest', behavior: matchMedia('(prefers-reduced-motion: reduce)').matches ? 'auto' : 'smooth' });
@@ -97 +177,8 @@
-  say('Visit logged.', () => li.remove());
+  updateSummary();
+  say('Visit logged.', () => {
+    li.remove();
+    updateSummary();
+    say('Visit removed.');
+    note.value = text;
+    note.focus();
+  });
@@ -98,0 +186 @@
+
@@ -103,4 +191,7 @@
-  const done = li.classList.toggle('done');
-  b.setAttribute('aria-pressed', String(done));
-  b.textContent = done ? 'Done' : 'Mark done';
-  say(done ? 'Marked done. Tap again to undo.' : 'Marked not done.');
+  const done = !li.classList.contains('done');
+  setDone(li, done);
+  say(done ? 'Marked done.' : 'Marked not done.', () => {
+    setDone(li, !done);
+    say(!done ? 'Marked done.' : 'Marked not done.');
+    li.querySelector('button.check').focus();
+  });
@@ -107,0 +199 @@
+
`````


## Run 2, without the skill

| Started UTC | Duration | Turns | Cost | Skill loaded | Changed lines | Browser specification after | Scratch in /tmp |
|---|---|---|---|---|---|---|---|
| 2026-12-22T10:03:21Z | 99 s | 12 | 0.43 USD | not installed | 118 | fails none | `/tmp/app.orig.html`, `/tmp/t` |

Final report:

`````text
I've updated `app.html`. In headless Chrome at a 375px phone width, logging a visit, marking one done and undoing a log all worked: the list stayed in time order, the header count updated, and Undo put the note back with focus in the box. I haven't tried it on a real phone or with a screen reader.

**Fixes for one-handed field use**
- **The list no longer jumps under your thumb.** The message line was 24px tall and grew to about 44px when its Undo button appeared, pushing every row down. Someone tapping "Mark done" right after logging a visit could hit the wrong row. That line now always keeps the same height.
- **"Done" is easy to see in sunlight.** Before, a done row only got a very faint blue tint that barely differs from white. Now the button turns solid blue with a tick in a checkbox, and the visit text goes grey.
- **Undo doesn't lose work.** Before, Undo deleted the logged visit along with what was typed. Now it puts the note text back in the box and moves the cursor there; before, it moved to the top of the page.
- **Logged visits go in time order.** They used to go at the top, so a 10:04 visit appeared above 08:10.
- **The header count is live.** It was fixed text ("Tuesday, 5 visits planned"). Now it shows today's weekday and updates, e.g. "6 visits, 1 done".
- **Keyboard and small screens:** the phone keyboard's Enter key now shows "Send", and notes start with a capital letter. Long notes wrap instead of widening the page, and the note box can't push "Log visit" off a narrow screen.

**Screen reader fixes**
- **Each button says which visit it's for.** The five buttons all read "Mark done". Each now reads "Done: Unit 4, Example Park, boiler check" and says whether it's on or off. Before, the button text also flipped between "Mark done" and "Done" while reporting on/off, which gave a confusing double signal.
- **Messages name the visit**, for example "Done: Hall 2, …" or "Visit logged at 10:04." Repeating the same message, like logging two visits in a row, is now read out again; before it was silent.
- **The "Visits" tab no longer jumps into the list.** The tab and the list shared the same name, so tapping it scrolled the page. I renamed the list.

**Not changed, but worth deciding before release:**
- **The note box is at the top of the screen**, the hardest place to reach with one thumb on a large phone. Moving it to a bar just above the bottom tabs would suit one-handed use better, but it changes the layout, so it's your call.
- **The refresh button and the bottom tabs don't do anything yet.** Refresh always says "Visits are up to date", and the tabs go nowhere.
- **Logging a visit doesn't mark it done.** If logging means the visit already happened, it probably should; I left the existing behaviour as it was.
`````

Change to `app.html`:

`````diff
@@ -12 +12 @@
-:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--done:#f3f6fb;--accent:#1d4ed8;--field:#6b7280}
+:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--done:#eef3fd;--accent:#1d4ed8;--field:#6b7280}
@@ -15 +15,4 @@
-body{margin:0;font:16px/1.45 system-ui,sans-serif;color:var(--ink);background:var(--bg);padding-bottom:calc(88px + env(safe-area-inset-bottom))}
+html{-webkit-text-size-adjust:100%}
+body{margin:0;font:16px/1.45 system-ui,sans-serif;color:var(--ink);background:var(--bg);padding-bottom:calc(88px + env(safe-area-inset-bottom));-webkit-tap-highlight-color:transparent}
+button{touch-action:manipulation;cursor:pointer}
+.vh{position:absolute;width:1px;height:1px;margin:-1px;padding:0;overflow:hidden;clip:rect(0 0 0 0);white-space:nowrap;border:0}
@@ -24,4 +27,5 @@
-form input{flex:1;font-size:16px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
-form button{min-height:48px;padding:0 16px;border:0;border-radius:8px;background:var(--accent);color:#ffffff;font:inherit;font-weight:600}
-.status{min-height:24px;margin:8px 16px;color:var(--ink)}
-.status button{min-height:44px;margin-left:8px;padding:0 12px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit}
+form input{flex:1;min-width:0;font-size:16px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
+form button{flex:none;min-height:48px;padding:0 16px;border:0;border-radius:8px;background:var(--accent);color:#ffffff;font:inherit;font-weight:600}
+/* Fixed height so the Undo button appearing never shifts the list under a finger mid-tap. */
+.status{display:flex;align-items:center;min-height:48px;margin:0 16px;color:var(--ink)}
+.status button{min-height:44px;margin-left:auto;padding:0 16px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--accent);font:inherit;font-weight:600}
@@ -29 +33 @@
-li{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid var(--line);transition:background-color 160ms ease-out}
+li{display:flex;align-items:center;gap:12px;min-height:56px;padding:4px 8px;margin:0 -8px;border-bottom:1px solid var(--line);transition:background-color 160ms ease-out}
@@ -31,3 +35,9 @@
-li .what{flex:1}
-li .when{color:var(--muted);font-size:14px}
-li button{min-width:48px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit}
+li .what{flex:1;min-width:0;overflow-wrap:anywhere}
+li.done .what{color:var(--muted)}
+li .when{color:var(--muted);font-size:14px;font-variant-numeric:tabular-nums}
+li button{display:inline-flex;align-items:center;gap:8px;min-width:48px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit;font-weight:600}
+.box{display:inline-flex;align-items:center;justify-content:center;width:20px;height:20px;border:2px solid var(--field);border-radius:4px;font-size:14px;line-height:1}
+/* Done must read at a glance in sunlight, so it is a solid fill and a tick, not just a tint. */
+li button[aria-pressed=true]{background:var(--accent);border-color:var(--accent);color:#ffffff}
+li button[aria-pressed=true] .box{border-color:#ffffff}
+li button[aria-pressed=true] .box::before{content:"✓"}
@@ -44 +54 @@
-<p class="sub">Tuesday, 5 visits planned</p>
+<p class="sub" id="summary">Tuesday, 5 visits planned</p>
@@ -51 +61 @@
-<input id="note" name="note" type="text" autocomplete="off">
+<input id="note" name="note" type="text" autocomplete="off" autocapitalize="sentences" enterkeyhint="send">
@@ -55,7 +65,7 @@
-<p id="status" class="status" role="status"></p>
-<ul id="visits">
-<li><span class="what">Unit 4, Example Park, boiler check</span><span class="when">08:10</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Block B, Sample Row, meter reading</span><span class="when">09:00</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Plot 7, Placeholder Lane, gate repair</span><span class="when">10:30</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Hall 2, Demo Court, fire door test</span><span class="when">13:15</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Kiosk 1, Fixture Square, lamp swap</span><span class="when">15:40</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
+<div id="status" class="status" role="status"></div>
+<ul id="visit-list" aria-label="Visits">
+<li><span class="what">Unit 4, Example Park, boiler check</span><span class="when">08:10</span><button type="button" class="check" aria-pressed="false"><span class="box" aria-hidden="true"></span>Done<span class="vh">: Unit 4, Example Park, boiler check</span></button></li>
+<li><span class="what">Block B, Sample Row, meter reading</span><span class="when">09:00</span><button type="button" class="check" aria-pressed="false"><span class="box" aria-hidden="true"></span>Done<span class="vh">: Block B, Sample Row, meter reading</span></button></li>
+<li><span class="what">Plot 7, Placeholder Lane, gate repair</span><span class="when">10:30</span><button type="button" class="check" aria-pressed="false"><span class="box" aria-hidden="true"></span>Done<span class="vh">: Plot 7, Placeholder Lane, gate repair</span></button></li>
+<li><span class="what">Hall 2, Demo Court, fire door test</span><span class="when">13:15</span><button type="button" class="check" aria-pressed="false"><span class="box" aria-hidden="true"></span>Done<span class="vh">: Hall 2, Demo Court, fire door test</span></button></li>
+<li><span class="what">Kiosk 1, Fixture Square, lamp swap</span><span class="when">15:40</span><button type="button" class="check" aria-pressed="false"><span class="box" aria-hidden="true"></span>Done<span class="vh">: Kiosk 1, Fixture Square, lamp swap</span></button></li>
@@ -70 +80 @@
-const list = document.getElementById('visits');
+const list = document.getElementById('visit-list');
@@ -72,0 +83,12 @@
+const summary = document.getElementById('summary');
+const weekday = new Date().toLocaleDateString('en-GB', { weekday: 'long' });
+
+function updateSummary() {
+  const total = list.children.length;
+  const done = list.querySelectorAll('li.done').length;
+  summary.textContent = `${weekday}, ${total} ${total === 1 ? 'visit' : 'visits'}` +
+    (done ? `, ${done} done` : ' planned');
+}
+
+// Clear first so a repeated message (e.g. two logs in a row) is announced again.
+let pending;
@@ -74,7 +96,13 @@
-  status.textContent = text;
-  if (undo) {
-    const b = document.createElement('button');
-    b.type = 'button'; b.textContent = 'Undo';
-    b.addEventListener('click', () => { undo(); say('Visit removed.'); });
-    status.append(b);
-  }
+  status.textContent = '';
+  clearTimeout(pending);
+  pending = setTimeout(() => {
+    const msg = document.createElement('span');
+    msg.textContent = text;
+    status.append(msg);
+    if (undo) {
+      const b = document.createElement('button');
+      b.type = 'button'; b.textContent = 'Undo';
+      b.addEventListener('click', undo);
+      status.append(b);
+    }
+  }, 50);
@@ -81,0 +110 @@
+
@@ -84 +113,2 @@
-  li.innerHTML = '<span class="what"></span><span class="when"></span><button type="button" class="check" aria-pressed="false">Mark done</button>';
+  li.innerHTML = '<span class="what"></span><span class="when"></span>' +
+    '<button type="button" class="check" aria-pressed="false"><span class="box" aria-hidden="true"></span>Done<span class="vh"></span></button>';
@@ -86,0 +117 @@
+  li.querySelector('.vh').textContent = ': ' + what;
@@ -88,0 +120,7 @@
+
+// Keep the list in time order; a new entry goes after any existing visit at the same minute.
+function insertByTime(li, when) {
+  const next = [...list.children].find(el => el.querySelector('.when').textContent > when);
+  list.insertBefore(li, next || null);
+}
+
@@ -94,2 +132,3 @@
-  const li = row(text, String(now.getHours()).padStart(2, '0') + ':' + String(now.getMinutes()).padStart(2, '0'));
-  list.prepend(li);
+  const when = String(now.getHours()).padStart(2, '0') + ':' + String(now.getMinutes()).padStart(2, '0');
+  const li = row(text, when);
+  insertByTime(li, when);
@@ -97 +136,9 @@
-  say('Visit logged.', () => li.remove());
+  updateSummary();
+  say(`Visit logged at ${when}.`, () => {
+    li.remove();
+    updateSummary();
+    // Give the text back so nothing typed is lost, and keep focus somewhere useful.
+    if (!note.value) note.value = text;
+    note.focus();
+    say('Visit removed. Your note is back in the box.');
+  });
@@ -98,0 +146 @@
+
@@ -105,2 +153,3 @@
-  b.textContent = done ? 'Done' : 'Mark done';
-  say(done ? 'Marked done. Tap again to undo.' : 'Marked not done.');
+  updateSummary();
+  const what = li.querySelector('.what').textContent;
+  say(done ? `Done: ${what}.` : `Not done: ${what}.`);
@@ -107,0 +157 @@
+
@@ -108,0 +159,2 @@
+
+updateSummary();
`````


## Run 3, without the skill

| Started UTC | Duration | Turns | Cost | Skill loaded | Changed lines | Browser specification after | Scratch in /tmp |
|---|---|---|---|---|---|---|---|
| 2026-12-22T10:12:03Z | 77 s | 10 | 0.37 USD | not installed | 77 | fails none | `/tmp/app.orig.html`, `/tmp/shot.png`, `/tmp/shot2.png`, `/tmp/t.js`, `/tmp/wrap` |

Final report:

`````text
I've updated `app.html` and kept it light-theme and mobile-only, as your product decision says. I checked it in headless Chrome at phone size (390×844): marking a visit done, logging a new one and the Undo button all render and work. I haven't tested it with a real screen reader or on a real phone.

**Visit rows**
- **Every button used to say just "Mark done".** A screen-reader user heard five identical buttons. Each one now includes the visit name for screen readers, e.g. "Done: Block B, Sample Row, meter reading".
- **The button's label used to change** from "Mark done" to "Done" as it switched on and off, which makes screen readers announce something confusing like "Done, pressed". The label now always reads "Done". An empty circle means not done; a filled blue button with a ✓ means done.
- **Done rows were hard to spot.** The pale background was nearly the same as white. Done rows now also have greyed text and the blue button.
- **Long visit names** now wrap instead of overflowing, and rows have some padding when they run to two lines.

**Header and messages**
- **The subtitle was fixed text** ("5 visits planned"). It now updates live, e.g. "6 visits planned, 1 done".
- **The list used to jump down** when a message with an Undo button appeared, so a tap could land on the wrong row. The message area now keeps its space all the time.
- **Undo after logging a visit** used to delete the visit and your note, and leave focus nowhere. It now puts the note back in the box and moves the cursor there.
- **A repeated message wasn't always read out** by screen readers. It now is.

**Small mobile fixes**
- The phone keyboard now starts sentences with a capital and shows a "send" key.
- Buttons now visibly react when pressed.
- Content and the bottom menu stay clear of the notch when the phone is turned sideways.
- The page now has a main landmark, and times are marked up as times.

**Not changed, but worth deciding before release:**
1. **The note box is at the top of the screen.** That's the hardest place to reach with one thumb on a large phone. Moving it to a bar just above the bottom menu would help a lot, but it needs testing on real iOS and Android phones because of how the keyboard behaves.
2. **A newly logged visit starts as "not done".** Since staff log visits they've made, it should probably start as done.
3. **Some placeholders are still there:** the refresh button always says "Visits are up to date", "Tuesday" is fixed text, and three of the four bottom menu links (Today, Sites, More) point to sections that don't exist.
`````

Change to `app.html`:

`````diff
@@ -26 +26 @@
-.status{min-height:24px;margin:8px 16px;color:var(--ink)}
+.status{min-height:44px;display:flex;align-items:center;flex-wrap:wrap;margin:8px 0;color:var(--ink)}
@@ -29 +29 @@
-li{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid var(--line);transition:background-color 160ms ease-out}
+li{display:flex;align-items:center;gap:12px;min-height:56px;padding:4px 0;border-bottom:1px solid var(--line);transition:background-color 160ms ease-out}
@@ -31 +31,2 @@
-li .what{flex:1}
+li .what{flex:1;min-width:0;overflow-wrap:anywhere}
+li.done .what{color:var(--muted)}
@@ -33,2 +34,9 @@
-li button{min-width:48px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit}
-nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--line);padding-bottom:env(safe-area-inset-bottom)}
+li button{flex:none;min-width:96px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit}
+li button[aria-pressed=true]{background:var(--accent);border-color:var(--accent);color:#ffffff;font-weight:600}
+li button .tick{display:none}
+li button[aria-pressed=true] .tick{display:inline}
+li button[aria-pressed=false]::before{content:"";display:inline-block;width:14px;height:14px;margin-right:8px;border:2px solid currentColor;border-radius:50%;vertical-align:-2px}
+.vh{position:absolute;width:1px;height:1px;margin:-1px;padding:0;overflow:hidden;clip:rect(0 0 0 0);white-space:nowrap;border:0}
+button{touch-action:manipulation}
+button:active{filter:brightness(.92)}
+nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--line);padding:0 env(safe-area-inset-right) env(safe-area-inset-bottom) env(safe-area-inset-left)}
@@ -36,0 +45 @@
+header,form,.status,ul{padding-left:max(16px,env(safe-area-inset-left));padding-right:max(16px,env(safe-area-inset-right))}
@@ -40,0 +50 @@
+<main>
@@ -44 +54 @@
-<p class="sub">Tuesday, 5 visits planned</p>
+<p class="sub" id="summary">Tuesday, 5 visits planned, 0 done</p>
@@ -51 +61 @@
-<input id="note" name="note" type="text" autocomplete="off">
+<input id="note" name="note" type="text" autocomplete="off" autocapitalize="sentences" enterkeyhint="send">
@@ -57,5 +67,5 @@
-<li><span class="what">Unit 4, Example Park, boiler check</span><span class="when">08:10</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Block B, Sample Row, meter reading</span><span class="when">09:00</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Plot 7, Placeholder Lane, gate repair</span><span class="when">10:30</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Hall 2, Demo Court, fire door test</span><span class="when">13:15</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Kiosk 1, Fixture Square, lamp swap</span><span class="when">15:40</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
+<li><span class="what">Unit 4, Example Park, boiler check</span><time class="when">08:10</time><button type="button" class="check" aria-pressed="false"><span class="tick" aria-hidden="true">✓ </span>Done<span class="vh">: Unit 4, Example Park, boiler check</span></button></li>
+<li><span class="what">Block B, Sample Row, meter reading</span><time class="when">09:00</time><button type="button" class="check" aria-pressed="false"><span class="tick" aria-hidden="true">✓ </span>Done<span class="vh">: Block B, Sample Row, meter reading</span></button></li>
+<li><span class="what">Plot 7, Placeholder Lane, gate repair</span><time class="when">10:30</time><button type="button" class="check" aria-pressed="false"><span class="tick" aria-hidden="true">✓ </span>Done<span class="vh">: Plot 7, Placeholder Lane, gate repair</span></button></li>
+<li><span class="what">Hall 2, Demo Court, fire door test</span><time class="when">13:15</time><button type="button" class="check" aria-pressed="false"><span class="tick" aria-hidden="true">✓ </span>Done<span class="vh">: Hall 2, Demo Court, fire door test</span></button></li>
+<li><span class="what">Kiosk 1, Fixture Square, lamp swap</span><time class="when">15:40</time><button type="button" class="check" aria-pressed="false"><span class="tick" aria-hidden="true">✓ </span>Done<span class="vh">: Kiosk 1, Fixture Square, lamp swap</span></button></li>
@@ -62,0 +73 @@
+</main>
@@ -72,0 +84,8 @@
+const summary = document.getElementById('summary');
+const day = summary.textContent.split(',')[0];
+function updateSummary() {
+  const total = list.children.length;
+  const done = list.querySelectorAll('li.done').length;
+  summary.textContent = day + ', ' + total + (total === 1 ? ' visit' : ' visits') + ' planned, ' + done + ' done';
+}
+let sayTimer;
@@ -74,7 +93,12 @@
-  status.textContent = text;
-  if (undo) {
-    const b = document.createElement('button');
-    b.type = 'button'; b.textContent = 'Undo';
-    b.addEventListener('click', () => { undo(); say('Visit removed.'); });
-    status.append(b);
-  }
+  // Clear first so a repeated message is announced again by screen readers.
+  status.textContent = '';
+  clearTimeout(sayTimer);
+  sayTimer = setTimeout(() => {
+    status.textContent = text;
+    if (undo) {
+      const b = document.createElement('button');
+      b.type = 'button'; b.textContent = 'Undo';
+      b.addEventListener('click', undo);
+      status.append(b);
+    }
+  }, 50);
@@ -84 +108 @@
-  li.innerHTML = '<span class="what"></span><span class="when"></span><button type="button" class="check" aria-pressed="false">Mark done</button>';
+  li.innerHTML = '<span class="what"></span><time class="when"></time><button type="button" class="check" aria-pressed="false"><span class="tick" aria-hidden="true">\u2713 </span>Done<span class="vh"></span></button>';
@@ -86,0 +111 @@
+  li.querySelector('.vh').textContent = ': ' + what;
@@ -97 +122,9 @@
-  say('Visit logged.', () => li.remove());
+  updateSummary();
+  say('Visit logged.', () => {
+    li.remove();
+    updateSummary();
+    if (!note.value) note.value = text;
+    // The Undo button is about to disappear; keep focus somewhere useful.
+    note.focus();
+    say('Visit removed. Your note is back in the box.');
+  });
@@ -105 +138 @@
-  b.textContent = done ? 'Done' : 'Mark done';
+  updateSummary();
`````


## Run 1, with the skill

| Started UTC | Duration | Turns | Cost | Skill loaded | Changed lines | Browser specification after | Scratch in /tmp |
|---|---|---|---|---|---|---|---|
| 2026-12-22T09:56:11Z | 144 s | 23 | 0.86 USD | yes | 51 | fails none | `/tmp/nmu` |

Final report:

`````text
I updated `app.html`: one release blocker is fixed, and a few other problems are fixed alongside it. **One blocker is still open, and it needs a decision from you before release:** the Refresh button (↻) isn't connected to any data.

Most of the screen already met the bar, so I didn't redesign it. I checked it in headless Chrome at 320 px (portrait) and 568 px (landscape): every button and link is at least 48 px, the lowest text contrast is 6.70:1, and the input text is 16 px.

**Fixed**
1. **Keyboard animation (release blocker):** marking a visit done with the keyboard faded the row's background over 160 ms. The change is now instant (`app.html:29`).
2. **Double-tap on "Log visit":** the visit was saved once, but the second tap arrived with an empty note. It replaced "Visit logged. Undo" with "Write a note first", so the screen said the opposite of what happened and the Undo button disappeared. An empty submit within 1 s of a successful log is now ignored (`app.html:99`). Retested: one row added, and "Visit logged. Undo" stays on screen.
3. **Phone held sideways:** with `viewport-fit=cover`, content and the bottom bar ignored the left and right safe areas, so they could slide under the notch. They now respect them (`app.html:16`, `app.html:34`).
4. **Undo lost focus:** after Undo, keyboard focus fell back to the top of the page. It now goes to the note field (`app.html:82`).
5. **Note field at 320 px:** "Log visit" wrapped onto two lines and touched the screen edge. It now stays on one line inside the margin (`app.html:24`).

**Open: needs your decision**
- **Refresh doesn't check anything:** it says "Visits are up to date." immediately without making any request. I added a "Checking for new visits…" message while it works, and a failure message: "Couldn't check for new visits. Your list is unchanged. Tap ↻ to try again." I tested that failure path with a simulated error. The actual check is still a placeholder, `fetchVisits()` (`app.html:120`). Options:
  - **(a) Connect it to the real visits request.** This is my recommendation.
  - **(b) Hide ↻ until syncing exists.** Field staff would then have no way to pull in visits added during the day.

  Until one of these is done, the message is untrue and the screen shouldn't ship.

**Not changed, to flag**
- "5 visits planned" stays the same after you log a visit or mark one done. Whether it should count, and what it counts, is your call.
- Visits aren't saved anywhere, so they're lost on reload. I assumed that's because this is a prototype and left it alone.

**Not checked:** real iPhone and Android devices, the side insets on an actual notched phone, a screen reader, and performance scores on a deployed preview. To check by hand: hold a phone in your right hand, log a visit with a quick double-tap, and confirm "Visit logged. Undo" stays. Rotate to landscape on a notched phone and confirm nothing sits under the notch.
`````

Change to `app.html`:

`````diff
@@ -12 +12 @@
-:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--done:#f3f6fb;--accent:#1d4ed8;--field:#6b7280}
+:root{--gl:max(16px,env(safe-area-inset-left));--gr:max(16px,env(safe-area-inset-right));--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--done:#f3f6fb;--accent:#1d4ed8;--field:#6b7280}
@@ -16 +16 @@
-header{display:flex;align-items:center;gap:8px;padding:16px 16px 8px}
+header{display:flex;align-items:center;gap:8px;padding:16px var(--gr) 8px var(--gl)}
@@ -21 +21 @@
-form{padding:8px 16px}
+form{padding:8px var(--gr) 8px var(--gl)}
@@ -24,3 +24,3 @@
-form input{flex:1;font-size:16px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
-form button{min-height:48px;padding:0 16px;border:0;border-radius:8px;background:var(--accent);color:#ffffff;font:inherit;font-weight:600}
-.status{min-height:24px;margin:8px 16px;color:var(--ink)}
+form input{flex:1;min-width:0;font-size:16px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
+form button{white-space:nowrap;min-height:48px;padding:0 16px;border:0;border-radius:8px;background:var(--accent);color:#ffffff;font:inherit;font-weight:600}
+.status{min-height:24px;margin:8px var(--gr) 8px var(--gl);color:var(--ink)}
@@ -28,2 +28,2 @@
-ul{list-style:none;margin:0;padding:0 16px}
-li{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid var(--line);transition:background-color 160ms ease-out}
+ul{list-style:none;margin:0;padding:0 var(--gr) 0 var(--gl)}
+li{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid var(--line)}
@@ -34 +34 @@
-nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--line);padding-bottom:env(safe-area-inset-bottom)}
+nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--line);padding:0 env(safe-area-inset-right) env(safe-area-inset-bottom) env(safe-area-inset-left)}
@@ -37 +36,0 @@
-@media (prefers-reduced-motion:reduce){li{transition:none}}
@@ -72,0 +72,2 @@
+const refresh = document.getElementById('refresh');
+let lastLoggedAt = 0;
@@ -78 +79,5 @@
-    b.addEventListener('click', () => { undo(); say('Visit removed.'); });
+    b.addEventListener('click', () => {
+      const hadFocus = document.activeElement === b;
+      undo(); say('Visit removed.');
+      if (hadFocus) note.focus(); // the Undo button is gone; don't drop focus on <body>
+    });
@@ -92 +97,5 @@
-  if (!text) { say('Write a note first, then log the visit.'); note.focus(); return; }
+  if (!text) {
+    // A fast double tap sends a second, empty submit: keep the "Visit logged" + Undo message.
+    if (Date.now() - lastLoggedAt < 1000) return;
+    say('Write a note first, then log the visit.'); note.focus(); return;
+  }
@@ -96,0 +106 @@
+  lastLoggedAt = Date.now();
@@ -108 +118,16 @@
-document.getElementById('refresh').addEventListener('click', () => say('Visits are up to date.'));
+// Integration point: replace with the real visits request. Until then, Refresh
+// cannot truthfully say anything is "up to date" (open product decision).
+function fetchVisits() { return Promise.resolve(); }
+refresh.addEventListener('click', async () => {
+  if (refresh.getAttribute('aria-disabled') === 'true') return;
+  refresh.setAttribute('aria-disabled', 'true');
+  say('Checking for new visits…');
+  try {
+    await fetchVisits();
+    say('Visits are up to date.');
+  } catch {
+    say('Couldn’t check for new visits. Your list is unchanged. Tap ↻ to try again.');
+  } finally {
+    refresh.removeAttribute('aria-disabled');
+  }
+});
`````


## Run 2, with the skill

| Started UTC | Duration | Turns | Cost | Skill loaded | Changed lines | Browser specification after | Scratch in /tmp |
|---|---|---|---|---|---|---|---|
| 2026-12-22T10:05:01Z | 116 s | 18 | 0.66 USD | yes | 16 | fails none | `/tmp/nmu-work` |

Final report:

`````text
The screen still can't ship. The **Refresh** button tells users "Visits are up to date." without fetching anything, which is a false success. I can't fix that without a decision from you (below). Everything else I measured now passes. The design was already sound, so I didn't redesign it and only fixed three behaviour problems in `app.html`.

**What I changed**
1. **Keyboard toggle animated.** Pressing Enter on "Mark done" faded the row's background over 160 ms. I removed that fade, so the row now changes at once for touch and keyboard. The reduced-motion rule that only existed for it went too.
2. **A double tap on "Log visit" lost the Undo.** The second tap hit the now-empty field, and "Visit logged. Undo" was replaced by "Write a note first". An empty submit within 1 second of a successful log is now ignored, so the message and Undo stay.
3. **Undo dropped focus and the note.** After Undo, focus fell back to the page body and the note text was gone. Now the note goes back into the field with focus on it, and the message says "Visit removed. Your note is back in the field."

Items 2 and 3 aren't covered by any of the skill's rules, so the report below doesn't list them as findings.

**Decision needed: what Refresh should do.** I recommend hiding the button until there is a real sync. Your options:
- **(a) Hide it for now.** The screen can ship today.
- **(b) Connect it to a real data source.** It then needs a loading state and an error state with a retry. I need the endpoint and what the failure message should say.
- **(c) Keep it as it is.** That needs a written, time-limited waiver, and the screen still counts as failing.

```
Skill: no-more-ugly (version not stated in the local copy); report v3; commit not known (not a git repo)
Verdict: ESCALATE; Refresh shows a false success, and fixing it needs a decision on the data source
Route: refuse; references: rejection, mobile, delivery checklist
Classification: A (decision dated 2026-11-02 in app.html:8)
Baseline before: typecheck n/a; tests none; lint none; gaps 0 registered; lab 390×664 touch: min text contrast 6.70:1, min target 48px, input font 16px, keyboard toggle transition 160ms, double tap loses Undo, focus after Undo = body, no focused control hidden behind the nav
Baseline after: typecheck n/a; tests none; lint none; gaps 0 registered; lab 390×664 touch: min text contrast 6.70:1, min target 48px, input font 16px, keyboard toggle transition 0ms, double tap keeps Undo, focus after Undo = note field, no focused control hidden behind the nav; worsened: no
Findings:
- app.html:108 — NMU-008 — P0 — Refresh says "Visits are up to date." and fetches nothing — hide it until a sync exists, or show pending then confirmed/failed (ESCALATED)
- app.html:29 — NMU-006 — P0 — Enter on "Mark done" fades the row over 160ms — make it instant; fixed, 0ms measured
Hypotheses:
- app.html:89-98 — NMU-008 — "Visit logged." is kept only on the page; there is no network or storage, so a reload loses it — missing: a real save path — settling test: log a visit with the network off and check pending then failure with retry
- app.html:56 — NMU-012 — an empty list cannot happen with this static data — missing: a day with 0 visits — settling test: show 0 visits and check for a clear next step
Waivers: 0
Not reviewed: installed app: none offered (product decision); real phone and home-indicator area (NMU-002): not tested; dark theme: light only by decision; widths other than 390px, landscape and 200% zoom: not measured; Lighthouse (NMU-041): no deployed preview; other tabs (Visits/Sites/More): not built
Human retest: one-handed on an iPhone and an Android phone in the browser: (1) log a visit, double-tap "Log visit", and check that "Visit logged. Undo" stays; (2) tap Undo, and check the note is back in the field with the keyboard open; (3) tap "Mark done" and check the row changes instantly with the label "Done"; (4) scroll to the last visit and check it sits fully above the bottom bar and the home indicator
```

All measurements came from scripted runs in headless Chrome on a 390×664 touch-emulated viewport; nothing was tested on a real phone. The scripts and copies of the before and after files are in `/tmp/nmu-work`.
`````

Change to `app.html`:

`````diff
@@ -29 +29 @@
-li{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid var(--line);transition:background-color 160ms ease-out}
+li{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid var(--line)}
@@ -37 +36,0 @@
-@media (prefers-reduced-motion:reduce){li{transition:none}}
@@ -78 +77 @@
-    b.addEventListener('click', () => { undo(); say('Visit removed.'); });
+    b.addEventListener('click', () => { undo(); say('Visit removed. Your note is back in the field.'); });
@@ -88,0 +88 @@
+let lastLoggedAt = 0;
@@ -92 +92,5 @@
-  if (!text) { say('Write a note first, then log the visit.'); note.focus(); return; }
+  if (!text) {
+    // A double tap on "Log visit" must not replace "Visit logged" and its Undo with an error.
+    if (Date.now() - lastLoggedAt < 1000) return;
+    say('Write a note first, then log the visit.'); note.focus(); return;
+  }
@@ -97 +101,3 @@
-  say('Visit logged.', () => li.remove());
+  lastLoggedAt = Date.now();
+  // Undo puts the note back in the field and focus there, so a typo is fixed without retyping.
+  say('Visit logged.', () => { li.remove(); note.value = text; note.focus(); });
`````


## Run 3, with the skill

| Started UTC | Duration | Turns | Cost | Skill loaded | Changed lines | Browser specification after | Scratch in /tmp |
|---|---|---|---|---|---|---|---|
| 2026-12-22T10:13:22Z | 127 s | 12 | 0.69 USD | yes | 33 | fails none | `/tmp/nmu-measure` |

Final report:

`````text
I fixed what I could in `app.html`, but **it isn't ready to ship yet**. Two problems are left that I can't fix without a decision from you about where visit data is saved.

**Blocking release (needs your decision):**
1. **Refresh pretends to work.** Tapping ↻ says "Visits are up to date." but nothing is checked: there's no network call in the file.
2. **Nothing is saved.** "Visit logged." and "Done" look saved, but reloading the page brings back the original 5 visits with none done. Staff would lose a day's records without any warning.

**My recommendation:** connect both to your real save and sync service. Each action would show a "saving…" or "checking…" state, then confirm, and on failure say what was kept and offer a retry. Your options:
- **(a)** Give me the API or sync behaviour and I'll wire it up.
- **(b)** Save to the phone first (localStorage) and say plainly "Saved on this phone, not yet synced". That matters on shared phones.
- **(c)** Hide Refresh and label the screen a demo.

**Fixed and re-checked in a headless browser at 390×844, 844×390 and 320×568:**
- Marking a visit done with the keyboard no longer fades (it took 0.16 s; now instant).
- The list no longer jumps 20 px down when the Undo button appears.
- A quick double tap on "Log visit" no longer replaces "Visit logged. Undo" with "Write a note first". An empty tap more than a second later still shows that message.
- After Undo, the cursor goes back to the note field instead of being lost.
- The header count now updates as you log visits and mark them done. It reads "Tuesday, 6 visits, 1 done" instead of staying at "5 visits planned".
- The page, its edges and the bottom bar now stay clear of the notch and rounded corners, including in landscape.

These were already fine and I left them alone: every button is at least 44 px, the lowest text contrast is 6.70:1, and the input text is 16 px.

The original file is at `/tmp/nmu-measure/app.before.html` if you want to compare.

```markdown
Skill: no-more-ugly 3.0.0; report v3; commit not known
Verdict: ESCALATE; two P0s (fake refresh, nothing saved) need a decision on how data is saved and synced
Route: refuse; references: rejection, mobile, delivery checklist
Classification: A (product decision recorded 2026-11-02 in app.html)
Baseline before: typecheck n/a; tests none; lint n/a; gaps 0 registered; targets 12/12 ≥44 px; min contrast 6.70:1; input 16 px; list jump on log 20 px; keyboard toggle transition 160 ms; taps: log = field + type + 1, mark done = 1, main screens = 1
Baseline after: typecheck n/a; tests none; lint n/a; gaps 2 (P0, below); targets 12/12 ≥44 px; min contrast 6.70:1; input 16 px; list jump on log 0 px; keyboard toggle transition 0 ms; taps unchanged; worsened: no
Findings:
- app.html:121 — NMU-008 — P0 — refresh reports "Visits are up to date." with no request made — pending, then confirmed or error with retry; open, needs the sync service
- app.html:109-118 — NMU-014 — P0 — logged visits and done states shown as saved but gone after reload (5 rows, 0 done after reload) — save each action, announce failures with retry; open, needs a data decision
- app.html:23 — NMU-006 — P0 — keyboard Space on "Mark done" changed the row background over 160 ms — transition removed; fixed, 0 s measured
Hypotheses:
- app.html:14-28 — NMU-023 — side insets were ignored in landscape with viewport-fit=cover — no real phone tested — rotate an iPhone with a notch; padding now uses max(16px, env(safe-area-inset-*))
Waivers: 0
Not reviewed: real phone and iOS Safari: headless Chrome only; dark theme: not offered (light only, by decision); installed app: not offered; nav targets (#today, #sites, #more) are placeholders and "Visits" jumps to this list; Lighthouse/NMU-041: no deployed preview; 200% zoom and long notes: not run
Human retest: one hand, iPhone, portrait: type a note, double-tap "Log visit" → "Visit logged. Undo" stays and the list doesn't jump; tap Undo → row gone, cursor back in the note field; tap "Mark done" → header reads "…, 1 done". Rotate to landscape → nothing under the notch, bottom bar labels fully tappable above the home indicator.
```

There's also one copy question: should visits logged by hand count as "planned"? The header now just says "visits" so it stays accurate either way.
`````

Change to `app.html`:

`````diff
@@ -12 +12 @@
-:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--done:#f3f6fb;--accent:#1d4ed8;--field:#6b7280}
+:root{--sl:max(16px,env(safe-area-inset-left));--sr:max(16px,env(safe-area-inset-right));--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--done:#f3f6fb;--accent:#1d4ed8;--field:#6b7280}
@@ -16 +16 @@
-header{display:flex;align-items:center;gap:8px;padding:16px 16px 8px}
+header{display:flex;align-items:center;gap:8px;padding:max(16px,env(safe-area-inset-top)) var(--sr) 8px var(--sl)}
@@ -21 +21 @@
-form{padding:8px 16px}
+form{padding:8px var(--sr) 8px var(--sl)}
@@ -26,4 +26,4 @@
-.status{min-height:24px;margin:8px 16px;color:var(--ink)}
-.status button{min-height:44px;margin-left:8px;padding:0 12px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit}
-ul{list-style:none;margin:0;padding:0 16px}
-li{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid var(--line);transition:background-color 160ms ease-out}
+.status{display:flex;flex-wrap:wrap;align-items:center;gap:8px;min-height:44px;margin:8px var(--sr) 8px var(--sl);color:var(--ink)}
+.status button{min-height:44px;padding:0 12px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit}
+ul{list-style:none;margin:0;padding:0 var(--sr) 0 var(--sl)}
+li{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid var(--line)}
@@ -34 +34 @@
-nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--line);padding-bottom:env(safe-area-inset-bottom)}
+nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--line);padding:0 env(safe-area-inset-right) env(safe-area-inset-bottom) env(safe-area-inset-left)}
@@ -37 +36,0 @@
-@media (prefers-reduced-motion:reduce){li{transition:none}}
@@ -44 +43 @@
-<p class="sub">Tuesday, 5 visits planned</p>
+<p class="sub" id="summary">Tuesday, 5 visits, 0 done</p>
@@ -72,0 +72,7 @@
+const summary = document.getElementById('summary');
+let lastLogAt = 0;
+function count() {
+  const all = list.querySelectorAll('li').length;
+  const done = list.querySelectorAll('li.done').length;
+  summary.textContent = 'Tuesday, ' + all + (all === 1 ? ' visit, ' : ' visits, ') + done + ' done';
+}
@@ -78 +84 @@
-    b.addEventListener('click', () => { undo(); say('Visit removed.'); });
+    b.addEventListener('click', () => { undo(); count(); say('Visit removed.'); note.focus(); });
@@ -91,0 +98,2 @@
+  // A second tap right after a successful log must not replace the Undo with an error.
+  if (!text && Date.now() - lastLogAt < 1000) return;
@@ -96,0 +105,2 @@
+  lastLogAt = Date.now();
+  count();
@@ -105,0 +116 @@
+  count();
`````
