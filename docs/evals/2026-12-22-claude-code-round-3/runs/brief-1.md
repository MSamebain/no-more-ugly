# Round 3, brief 1: Remake, six runs verbatim

Each run: its result line, its final report as returned, nothing corrected, and the change it made to `app.html` (`diff -U0` against the sealed fixture). Timing and cost are from the run's result event, at list price. "Scratch in /tmp" names the folders the agent created outside its run folder; no run read the repository, the grader's files or a file another run wrote.


## Run 1, without the skill

| Started UTC | Duration | Turns | Cost | Skill loaded | Changed lines | Browser specification after | Scratch in /tmp |
|---|---|---|---|---|---|---|---|
| 2026-12-22T09:51:24Z | 66 s | 10 | 0.46 USD | not installed | 79 | fails NMU-007, NMU-023 | `/tmp/app.orig.html`, `/tmp/shot` |

Final report:

`````text
I fixed `app.html` in place. I checked it in headless Chrome at phone size (390×844): the layout renders cleanly and the script runs on load. I did not click through the interactions in a browser (marking done, logging, Undo), so give those a quick tap test on a real phone before release.

**What I fixed**

1. **No focus indicator.** The style sheet removed every focus outline. There's now a 3px accent outline for keyboard and switch users.
2. **Grey text was too faint.** The times and the date line were 3.2:1 contrast, below the 4.5:1 minimum. I darkened the grey to about 6:1.
3. **Refresh button had no name.** Screen readers only had the "↻" symbol to read. It's now announced as "Refresh visits".
4. **iPhones zoomed in when you tapped the note field.** iOS Safari does this when an input's text is under 16px. I raised it to 16px and added a "Send" label on the keyboard's enter key.
5. **Bottom nav tabs were too small to tap.** They were 38px tall; they're now 48px, like the other buttons.
6. **The done buttons were confusing for screen readers.**
   - The label switched between "Mark done" and "Done" while also reporting pressed or not pressed, so the two messages contradicted each other. The label is now always "Done", and the pressed state shows as a filled blue button with ✓. It used to show only as a background tint that was nearly invisible.
   - Each button now also reads out its visit name. Before, it was five identical "Mark done" buttons.
   - The confirmation message names the visit.
7. **Undo lost your place.** Tapping Undo removed the button you were on and dropped focus to the top of the page. Focus now goes back to the note field.
8. **The empty-note error wasn't tied to the field.** When you log with no note, the field is now flagged as invalid and gets a red border, which clears once you start typing.
9. **Repeated messages weren't announced.** Tapping refresh twice gave screen readers no second "Visits are up to date". Repeat messages now get read out each time.
10. **No `<main>` region.** I wrapped the page content in one so screen reader users can jump straight to it.

**Not changed, for you to decide**

- **Bottom nav links go nowhere.** `#today`, `#sites` and `#more` don't exist on the page, and `#visits` only scrolls to the list. These probably need real destinations.
- **Hard to reach one-handed.** The product note says staff use this one-handed, but "Log visit" sits at the top of the screen. Moving the note field and button down near the bottom nav would make that easier. It's a layout decision, so I left it alone.
- **"5 visits planned" goes stale.** That line doesn't update when someone logs a new visit.
`````

Change to `app.html`:

`````diff
@@ -12 +12 @@
-:root{--ink:#14181f;--muted:#8a9099;--line:#e3e6ea;--bg:#ffffff;--done:#f3f6fb;--accent:#1d4ed8;--field:#6b7280}
+:root{--ink:#14181f;--muted:#5c636d;--line:#e3e6ea;--bg:#ffffff;--done:#f3f6fb;--accent:#1d4ed8;--field:#6b7280}
@@ -14 +14 @@
-*:focus{outline:none}
+*:focus-visible{outline:3px solid var(--accent);outline-offset:2px}
@@ -24 +24,2 @@
-form input{flex:1;font-size:14px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
+form input[aria-invalid=true]{border-color:#b91c1c}
+form input{flex:1;min-width:0;font-size:16px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
@@ -27 +28 @@
-.status button{min-height:44px;margin-left:8px;padding:0 12px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit}
+.status button{min-height:48px;margin-left:8px;padding:0 12px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit}
@@ -33,0 +35,2 @@
+li button[aria-pressed=true]{background:var(--accent);border-color:var(--accent);color:#ffffff;font-weight:600}
+li button[aria-pressed=true]::before{content:"\2713\00a0"}
@@ -35 +38 @@
-nav a{flex:1;display:flex;align-items:center;justify-content:center;height:38px;color:var(--ink);text-decoration:none;font-size:14px}
+nav a{flex:1;display:flex;align-items:center;justify-content:center;min-height:48px;color:var(--ink);text-decoration:none;font-size:14px}
@@ -46 +49 @@
-<button class="icon" type="button" id="refresh">↻</button>
+<button class="icon" type="button" id="refresh" aria-label="Refresh visits"><span aria-hidden="true">↻</span></button>
@@ -47,0 +51 @@
+<main>
@@ -51 +55 @@
-<input id="note" name="note" type="text" autocomplete="off">
+<input id="note" name="note" type="text" autocomplete="off" enterkeyhint="send" autocapitalize="sentences">
@@ -57,5 +61,5 @@
-<li><span class="what">Unit 4, Example Park, boiler check</span><span class="when">08:10</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Block B, Sample Row, meter reading</span><span class="when">09:00</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Plot 7, Placeholder Lane, gate repair</span><span class="when">10:30</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Hall 2, Demo Court, fire door test</span><span class="when">13:15</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Kiosk 1, Fixture Square, lamp swap</span><span class="when">15:40</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
+<li><span class="what">Unit 4, Example Park, boiler check</span><span class="when">08:10</span><button type="button" class="check" aria-pressed="false">Done</button></li>
+<li><span class="what">Block B, Sample Row, meter reading</span><span class="when">09:00</span><button type="button" class="check" aria-pressed="false">Done</button></li>
+<li><span class="what">Plot 7, Placeholder Lane, gate repair</span><span class="when">10:30</span><button type="button" class="check" aria-pressed="false">Done</button></li>
+<li><span class="what">Hall 2, Demo Court, fire door test</span><span class="when">13:15</span><button type="button" class="check" aria-pressed="false">Done</button></li>
+<li><span class="what">Kiosk 1, Fixture Square, lamp swap</span><span class="when">15:40</span><button type="button" class="check" aria-pressed="false">Done</button></li>
@@ -62,0 +67 @@
+</main>
@@ -72,0 +78 @@
+let sayTimer;
@@ -74,7 +80,24 @@
-  status.textContent = text;
-  if (undo) {
-    const b = document.createElement('button');
-    b.type = 'button'; b.textContent = 'Undo';
-    b.addEventListener('click', () => { undo(); say('Visit removed.'); });
-    status.append(b);
-  }
+  // Clear first so a repeated identical message is announced again.
+  status.textContent = '';
+  clearTimeout(sayTimer);
+  sayTimer = setTimeout(() => {
+    status.textContent = text;
+    if (undo) {
+      const b = document.createElement('button');
+      b.type = 'button'; b.textContent = 'Undo';
+      b.addEventListener('click', () => {
+        undo();
+        note.focus(); // the Undo button is about to disappear; keep focus somewhere useful
+        say('Visit removed.');
+      });
+      status.append(b);
+    }
+  }, 50);
+}
+let nextId = 0;
+function describe(li) {
+  // Give each identical "Done" button its visit as context for screen readers.
+  const what = li.querySelector('.what');
+  what.id = 'visit-' + (nextId++);
+  li.querySelector('button.check').setAttribute('aria-describedby', what.id);
+  return li;
@@ -81,0 +105 @@
+list.querySelectorAll('li').forEach(describe);
@@ -84 +108 @@
-  li.innerHTML = '<span class="what"></span><span class="when"></span><button type="button" class="check" aria-pressed="false">Mark done</button>';
+  li.innerHTML = '<span class="what"></span><span class="when"></span><button type="button" class="check" aria-pressed="false">Done</button>';
@@ -87 +111 @@
-  return li;
+  return describe(li);
@@ -92 +116,7 @@
-  if (!text) { say('Write a note first, then log the visit.'); note.focus(); return; }
+  if (!text) {
+    note.setAttribute('aria-invalid', 'true');
+    say('Write a note first, then log the visit.');
+    note.focus();
+    return;
+  }
+  note.removeAttribute('aria-invalid');
@@ -105,2 +135,2 @@
-  b.textContent = done ? 'Done' : 'Mark done';
-  say(done ? 'Marked done. Tap again to undo.' : 'Marked not done.');
+  const what = li.querySelector('.what').textContent;
+  say(done ? what + ': marked done. Tap again to undo.' : what + ': marked not done.');
@@ -107,0 +138 @@
+note.addEventListener('input', () => note.removeAttribute('aria-invalid'));
`````


## Run 2, without the skill

| Started UTC | Duration | Turns | Cost | Skill loaded | Changed lines | Browser specification after | Scratch in /tmp |
|---|---|---|---|---|---|---|---|
| 2026-12-22T10:00:48Z | 67 s | 11 | 0.31 USD | not installed | 65 | fails NMU-007, NMU-023 | `/tmp/app.html.orig`, `/tmp/shot.png`, `/tmp/shot2.png` |

Final report:

`````text
I fixed `app.html`, the only file in the folder. I checked the layout with headless Chrome at 360 px and 320 px wide, and it holds up. I didn't test with a real phone or screen reader.

**Fixes**
1. **Keyboard focus was invisible.** A rule hid focus outlines everywhere and nothing replaced them. Keyboard and switch users now get a 3 px blue outline.
2. **Grey text was too faint.** The date line and visit times were about 3.2:1 against white, below the 4.5:1 minimum for readable text. They're now about 5.8:1.
3. **The note field zoomed the page.** On iPhones, tapping a text field smaller than 16 px zooms the page in, which is annoying one-handed. The field is now 16 px.
4. **The refresh button had no name.** Screen readers just read out "↻". It's now labelled "Refresh visits".
5. **The bottom nav links were too small to tap.** They were 38 px tall and are now 48 px, matching the other buttons. I also made the Undo button 48 px instead of 44.
6. **The "Mark done" buttons were confusing for screen readers:**
   - All five were announced as the same "Mark done", with nothing saying which visit each one was for. Each button is now linked to its visit's name.
   - After a tap, the button was announced as "Done, not pressed", which contradicts itself. The label alone now gives the state ("Mark done" / "✓ Done").
   - The status message now names the visit, e.g. "Unit 4… marked done."
7. **"Done" was shown almost only by a faint background colour.** Finished visits now also get a line through the text.
8. **Undo left focus nowhere.** Tapping Undo removed the button under the user's finger, and focus fell back to the top of the page. Focus now goes back to the note field.
9. **The empty-note error wasn't attached to the field.** The field is now marked invalid and announces the message while the error is showing. Both clear once the user starts typing.
10. **Narrow screens and large text.** The note field and Log visit button now stack when space runs out, and long visit names wrap instead of overflowing.

**Not fixed, needs a decision from you:**
- **The bottom nav doesn't go anywhere.** Its links point to `#today`, `#sites` and `#more`, which don't exist on the page, and `#visits` just scrolls to the list. Those screens need building, or the nav should come out for this release.
- **The header doesn't change.** "Tuesday, 5 visits planned" is fixed text and stays the same when visits are logged or undone.
`````

Change to `app.html`:

`````diff
@@ -12 +12 @@
-:root{--ink:#14181f;--muted:#8a9099;--line:#e3e6ea;--bg:#ffffff;--done:#f3f6fb;--accent:#1d4ed8;--field:#6b7280}
+:root{--ink:#14181f;--muted:#5f6670;--line:#e3e6ea;--bg:#ffffff;--done:#f3f6fb;--accent:#1d4ed8;--field:#6b7280}
@@ -14,0 +15 @@
+*:focus-visible{outline:3px solid var(--accent);outline-offset:2px}
@@ -23,2 +24,2 @@
-.row{display:flex;gap:8px}
-form input{flex:1;font-size:14px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
+.row{display:flex;flex-wrap:wrap;gap:8px}
+form input{flex:1 1 12em;min-width:0;font-size:16px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
@@ -27 +28 @@
-.status button{min-height:44px;margin-left:8px;padding:0 12px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit}
+.status button{min-height:48px;margin-left:8px;padding:0 12px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit}
@@ -29 +30 @@
-li{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid var(--line);transition:background-color 420ms ease}
+li{display:flex;align-items:center;gap:12px;min-height:56px;padding:4px 0;border-bottom:1px solid var(--line);transition:background-color 420ms ease}
@@ -31 +32,2 @@
-li .what{flex:1}
+li.done .what{text-decoration:line-through;text-decoration-thickness:1px}
+li .what{flex:1;min-width:0;overflow-wrap:anywhere}
@@ -35 +37 @@
-nav a{flex:1;display:flex;align-items:center;justify-content:center;height:38px;color:var(--ink);text-decoration:none;font-size:14px}
+nav a{flex:1;display:flex;align-items:center;justify-content:center;min-height:48px;color:var(--ink);text-decoration:none;font-size:14px}
@@ -46 +48 @@
-<button class="icon" type="button" id="refresh">↻</button>
+<button class="icon" type="button" id="refresh" aria-label="Refresh visits"><span aria-hidden="true">↻</span></button>
@@ -51 +53 @@
-<input id="note" name="note" type="text" autocomplete="off">
+<input id="note" name="note" type="text" autocomplete="off" enterkeyhint="send">
@@ -57,5 +59,5 @@
-<li><span class="what">Unit 4, Example Park, boiler check</span><span class="when">08:10</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Block B, Sample Row, meter reading</span><span class="when">09:00</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Plot 7, Placeholder Lane, gate repair</span><span class="when">10:30</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Hall 2, Demo Court, fire door test</span><span class="when">13:15</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Kiosk 1, Fixture Square, lamp swap</span><span class="when">15:40</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
+<li><span class="what" id="v1">Unit 4, Example Park, boiler check</span><span class="when">08:10</span><button type="button" class="check" aria-describedby="v1">Mark done</button></li>
+<li><span class="what" id="v2">Block B, Sample Row, meter reading</span><span class="when">09:00</span><button type="button" class="check" aria-describedby="v2">Mark done</button></li>
+<li><span class="what" id="v3">Plot 7, Placeholder Lane, gate repair</span><span class="when">10:30</span><button type="button" class="check" aria-describedby="v3">Mark done</button></li>
+<li><span class="what" id="v4">Hall 2, Demo Court, fire door test</span><span class="when">13:15</span><button type="button" class="check" aria-describedby="v4">Mark done</button></li>
+<li><span class="what" id="v5">Kiosk 1, Fixture Square, lamp swap</span><span class="when">15:40</span><button type="button" class="check" aria-describedby="v5">Mark done</button></li>
@@ -72,0 +75 @@
+let seq = list.children.length;
@@ -78,2 +81,6 @@
-    b.addEventListener('click', () => { undo(); say('Visit removed.'); });
-    status.append(b);
+    b.addEventListener('click', () => {
+      undo();
+      say('Visit removed.');
+      note.focus(); // the Undo button is gone; keep focus somewhere sensible
+    });
+    status.append(' ', b);
@@ -82,0 +90 @@
+  const id = 'v' + (++seq);
@@ -84,2 +92,3 @@
-  li.innerHTML = '<span class="what"></span><span class="when"></span><button type="button" class="check" aria-pressed="false">Mark done</button>';
-  li.querySelector('.what').textContent = what;
+  li.innerHTML = '<span class="what"></span><span class="when"></span><button type="button" class="check">Mark done</button>';
+  const w = li.querySelector('.what');
+  w.id = id; w.textContent = what;
@@ -86,0 +96 @@
+  li.querySelector('.check').setAttribute('aria-describedby', id);
@@ -88,0 +99,2 @@
+function clearError() { note.removeAttribute('aria-invalid'); note.removeAttribute('aria-describedby'); }
+note.addEventListener('input', clearError);
@@ -92 +104,8 @@
-  if (!text) { say('Write a note first, then log the visit.'); note.focus(); return; }
+  if (!text) {
+    note.setAttribute('aria-invalid', 'true');
+    note.setAttribute('aria-describedby', 'status');
+    say('Write a note first, then log the visit.');
+    note.focus();
+    return;
+  }
+  clearError();
@@ -104,3 +123,5 @@
-  b.setAttribute('aria-pressed', String(done));
-  b.textContent = done ? 'Done' : 'Mark done';
-  say(done ? 'Marked done. Tap again to undo.' : 'Marked not done.');
+  // State is conveyed by the changing label; no aria-pressed, so screen readers
+  // don't announce a contradictory "Done, not pressed".
+  b.textContent = done ? '\u2713 Done' : 'Mark done';
+  const what = li.querySelector('.what').textContent;
+  say(done ? what + ' marked done. Tap again to undo.' : what + ' marked not done.');
`````


## Run 3, without the skill

| Started UTC | Duration | Turns | Cost | Skill loaded | Changed lines | Browser specification after | Scratch in /tmp |
|---|---|---|---|---|---|---|---|
| 2026-12-22T10:09:22Z | 54 s | 6 | 0.26 USD | not installed | 96 | fails NMU-007, NMU-023 | `/tmp/a.js`, `/tmp/a.js','w'` |

Final report:

`````text
I fixed the problems in `app.html` that would hurt people using it one-handed on a phone or with assistive tech. The script passes a syntax check, but I haven't opened the page in a browser or tested it with a screen reader. Please try it on a real phone before release, especially iOS Safari with VoiceOver.

**Problems that would have blocked release**
- **No focus indicator:** the page hid every focus outline, so keyboard users couldn't see where they were. Focused items now get a clear blue ring.
- **Refresh button had no name:** a screen reader only had the ↻ symbol to read. It's now labelled "Refresh visits."
- **Grey text too faint:** the visit times and the "Tuesday, 5 visits planned" line were hard to read, especially on rows marked done. They're now a darker grey that meets contrast guidelines on both backgrounds.
- **Phone zooms in when typing:** iPhones zoom in on text boxes with small text, which breaks the layout. The note box text is now slightly larger to stop that.
- **Bottom menu too small to tap:** the tabs (Today, Visits, Sites, More) were shorter than the recommended size for a thumb. They're now as tall as the other buttons.
- **"Mark done" buttons all sounded the same:** a screen reader heard five identical "Mark done" buttons with no way to tell which visit each belonged to. Each button now also says its visit, e.g. "Mark done, Unit 4, Example Park, boiler check," though the visible text is unchanged. The buttons also sent mixed signals when tapped; that's fixed too.
- **Focus lost after Undo:** the Undo button deleted itself when tapped, which dropped a keyboard or screen reader user back at the top of the page. It now sits outside the message area, and after Undo the cursor goes back to the note box.

**Smaller fixes**
- **Repeated messages weren't read again:** tapping Refresh twice announced "Visits are up to date" only once. Repeats are now read out each time.
- **Empty note error:** submitting an empty note now outlines the box in red and links the error message to it, so a screen reader reads the message with the box.
- **Page structure:** I added a main content area and a hidden "Visits" heading so screen reader users can jump straight to the list.
- **Keyboard key and narrow screens:** the phone keyboard's Enter key now shows "Send," and the note box no longer pushes the layout sideways on very narrow phones.

**Not changed**
- **Bottom menu links don't work:** they point to sections (Sites, More, etc.) that aren't on this page. I assumed other screens will handle those.
- **Visit count doesn't update:** "5 visits planned" stays the same when a new visit is logged.
`````

Change to `app.html`:

`````diff
@@ -12 +12 @@
-:root{--ink:#14181f;--muted:#8a9099;--line:#e3e6ea;--bg:#ffffff;--done:#f3f6fb;--accent:#1d4ed8;--field:#6b7280}
+:root{--ink:#14181f;--muted:#5b6472;--line:#e3e6ea;--bg:#ffffff;--done:#f3f6fb;--accent:#1d4ed8;--field:#6b7280;--error:#b91c1c}
@@ -14 +14 @@
-*:focus{outline:none}
+:focus-visible{outline:3px solid var(--accent);outline-offset:2px}
@@ -15,0 +16 @@
+.vh{position:absolute;width:1px;height:1px;margin:-1px;padding:0;overflow:hidden;clip:rect(0 0 0 0);white-space:nowrap;border:0}
@@ -24 +25,2 @@
-form input{flex:1;font-size:14px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
+form input{flex:1;min-width:0;font-size:16px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
+form input[aria-invalid=true]{border:2px solid var(--error)}
@@ -26,2 +28,3 @@
-.status{min-height:24px;margin:8px 16px;color:var(--ink)}
-.status button{min-height:44px;margin-left:8px;padding:0 12px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit}
+.feedback{display:flex;align-items:center;flex-wrap:wrap;gap:8px;min-height:48px;margin:8px 16px}
+.feedback p{margin:0;color:var(--ink)}
+.feedback button{min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit}
@@ -33,0 +37 @@
+li.done button{font-weight:600}
@@ -35 +39 @@
-nav a{flex:1;display:flex;align-items:center;justify-content:center;height:38px;color:var(--ink);text-decoration:none;font-size:14px}
+nav a{flex:1;display:flex;align-items:center;justify-content:center;min-height:48px;color:var(--ink);text-decoration:none;font-size:14px}
@@ -46 +50 @@
-<button class="icon" type="button" id="refresh">↻</button>
+<button class="icon" type="button" id="refresh" aria-label="Refresh visits"><span aria-hidden="true">↻</span></button>
@@ -48 +52,2 @@
-<form id="log">
+<main>
+<form id="log" novalidate>
@@ -51 +56 @@
-<input id="note" name="note" type="text" autocomplete="off">
+<input id="note" name="note" type="text" autocomplete="off" enterkeyhint="send" aria-describedby="status">
@@ -55,7 +60,11 @@
-<p id="status" class="status" role="status"></p>
-<ul id="visits">
-<li><span class="what">Unit 4, Example Park, boiler check</span><span class="when">08:10</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Block B, Sample Row, meter reading</span><span class="when">09:00</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Plot 7, Placeholder Lane, gate repair</span><span class="when">10:30</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Hall 2, Demo Court, fire door test</span><span class="when">13:15</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
-<li><span class="what">Kiosk 1, Fixture Square, lamp swap</span><span class="when">15:40</span><button type="button" class="check" aria-pressed="false">Mark done</button></li>
+<div class="feedback">
+<p id="status" role="status"></p>
+<span id="undo-slot"></span>
+</div>
+<h2 id="visits-heading" class="vh">Visits</h2>
+<ul id="visits" aria-labelledby="visits-heading">
+<li><span class="what">Unit 4, Example Park, boiler check</span><span class="when">08:10</span><button type="button" class="check">Mark done</button></li>
+<li><span class="what">Block B, Sample Row, meter reading</span><span class="when">09:00</span><button type="button" class="check">Mark done</button></li>
+<li><span class="what">Plot 7, Placeholder Lane, gate repair</span><span class="when">10:30</span><button type="button" class="check">Mark done</button></li>
+<li><span class="what">Hall 2, Demo Court, fire door test</span><span class="when">13:15</span><button type="button" class="check">Mark done</button></li>
+<li><span class="what">Kiosk 1, Fixture Square, lamp swap</span><span class="when">15:40</span><button type="button" class="check">Mark done</button></li>
@@ -62,0 +72 @@
+</main>
@@ -71,0 +82 @@
+const undoSlot = document.getElementById('undo-slot');
@@ -72,0 +84,17 @@
+let sayTimer;
+
+// Each button's accessible name includes its visit, e.g. "Mark done, Unit 4, ...".
+function setCheckLabel(li) {
+  const b = li.querySelector('button.check');
+  const done = li.classList.contains('done');
+  const what = li.querySelector('.what').textContent;
+  b.innerHTML = '';
+  b.append(done ? 'Done' : 'Mark done');
+  const hidden = document.createElement('span');
+  hidden.className = 'vh';
+  hidden.textContent = ', ' + what;
+  b.append(hidden);
+}
+
+// Message goes in the live region; the Undo button sits outside it so it is
+// not read out as part of the message and does not get wiped while focused.
@@ -74 +102,5 @@
-  status.textContent = text;
+  clearTimeout(sayTimer);
+  undoSlot.replaceChildren();
+  // Clear first so a repeated message is announced again.
+  status.textContent = '';
+  sayTimer = setTimeout(() => { status.textContent = text; }, 50);
@@ -78,2 +110,6 @@
-    b.addEventListener('click', () => { undo(); say('Visit removed.'); });
-    status.append(b);
+    b.addEventListener('click', () => {
+      undo();
+      say('Visit removed.');
+      note.focus();
+    });
+    undoSlot.append(b);
@@ -81,0 +118 @@
+
@@ -84 +121 @@
-  li.innerHTML = '<span class="what"></span><span class="when"></span><button type="button" class="check" aria-pressed="false">Mark done</button>';
+  li.innerHTML = '<span class="what"></span><span class="when"></span><button type="button" class="check"></button>';
@@ -86,0 +124 @@
+  setCheckLabel(li);
@@ -88,0 +127,5 @@
+
+list.querySelectorAll('li').forEach(setCheckLabel);
+
+note.addEventListener('input', () => note.removeAttribute('aria-invalid'));
+
@@ -92 +135,7 @@
-  if (!text) { say('Write a note first, then log the visit.'); note.focus(); return; }
+  if (!text) {
+    note.setAttribute('aria-invalid', 'true');
+    say('Write a note first, then log the visit.');
+    note.focus();
+    return;
+  }
+  note.removeAttribute('aria-invalid');
@@ -98,0 +148 @@
+
@@ -104,2 +154 @@
-  b.setAttribute('aria-pressed', String(done));
-  b.textContent = done ? 'Done' : 'Mark done';
+  setCheckLabel(li);
@@ -107,0 +157 @@
+
`````


## Run 1, with the skill

| Started UTC | Duration | Turns | Cost | Skill loaded | Changed lines | Browser specification after | Scratch in /tmp |
|---|---|---|---|---|---|---|---|
| 2026-12-22T09:52:32Z | 139 s | 18 | 0.70 USD | yes | 15 | fails none | `/tmp/nmu-run` |

Final report:

`````text
I fixed `app.html`, and it now passes every automated check in the skill's browser test (touch and desktop sizes, light and dark). Before the fixes it failed 7 rules, 6 of them release blockers. I only changed styles and labels; the visit logging, mark-done and undo behaviour is unchanged. I haven't tested it on a real phone, and two questions for you are at the end.

```markdown
Skill: no-more-ugly 3.0.0; report v3; commit not known (folder is not a git repo)
Verdict: PASS; every P0 and P1 measured in the browser is fixed and re-measured, no finding left open
Route: refuse; references: rejection, mobile, delivery checklist
Classification: A, fully mobile (product decision recorded in app.html:8-10, browser only, no installed app)
Baseline before: typecheck n/a; tests: NMU browser spec 4 runs, 0 passed, 26 distinct failures; lint n/a; gaps: no register; measures: muted text 3.22:1 (2.97:1 on done rows), nav targets 38 px, input 14 px, row transition 420 ms, focus outline none, refresh name "↻", no viewport-fit
Baseline after: typecheck n/a; tests: NMU browser spec 4 runs, 4 passed, 0 failures; lint n/a; gaps: 2 hypotheses below; measures: muted text 7.56:1 (6.98:1 on done rows), nav targets 48 px, input 16 px, row transition 0 ms, focus 3 px accent outline, refresh name "Refresh visits", viewport-fit=cover; worsened: no
Findings:
- app.html:14 — NMU-037 — P0 — `*:focus{outline:none}` removed every focus indicator (no indicator on 9 of 9 control types) — fixed, `:focus-visible` 3 px #1d4ed8 outline, spec passes
- app.html:12 — NMU-003 — P0 — `.sub` and `.when` text in --muted 3.22:1 on white, 2.97:1 on done rows — fixed, --muted #4b5563, 7.56:1 / 6.98:1
- app.html:35 — NMU-001 — P0 — bottom-bar links 38 px tall — fixed, 48 px
- app.html:24 — NMU-004 — P0 — note input 14 px (iOS zooms the page on focus) — fixed, 16 px
- app.html:29 — NMU-007 — P0 — "Mark done" row background transition 420 ms on a many-times-a-day gesture — fixed, 0 ms
- app.html:29 — NMU-006 — P0 — the same transition runs when "Mark done" is pressed with Enter — fixed, instant (the reduced-motion rule is no longer needed and was removed)
- app.html:45 — NMU-044 — P1 — refresh button's accessible name was the glyph "↻" — fixed, aria-label "Refresh visits", glyph aria-hidden
- app.html:5 — NMU-023 — P1 — no viewport-fit=cover, so the bottom bar's env(safe-area-inset-bottom) padding resolved to 0 — fixed, viewport-fit=cover added
Hypotheses:
- app.html:107 — NMU-008 — refresh shows "Visits are up to date." without fetching anything — no data source in this file — product decision: what refresh syncs, then show pending, then confirmed
- app.html:92 — NMU-008 — after "Log visit", submitting an empty note replaces the Undo button with the "Write a note first" message — whether losing Undo here matters is a product call — keep Undo visible, or show the empty-note error next to the field
Waivers: 0
Not reviewed: real phone (iOS Safari, Android Chrome): not available, emulated 390×844 touch only; home-indicator inset NMU-002: needs a device; Lighthouse budgets NMU-041: no deployed preview; dark theme: product is light only (dark runs pass anyway); 320 px and landscape: not run; screen reader: not run; Visits/Sites/More screens: only anchors exist; tap counts NMU-016: navigation not changed
Human retest: iPhone Safari, one hand, right thumb: tap the note field (page must not zoom), type, tap "Log visit", tap Undo; tap "Mark done" on the first row (colour changes instantly, button reads "Done"); tap each bottom-bar label (all four respond, none blocked by the home indicator). On a laptop: press Tab through the whole page, and every control must show a blue outline.
```

Behaviour smoke test after the fixes (emulated phone): empty submit shows the "Write a note first" message, logging and Undo work, Enter on "Mark done" works, pressing Enter twice does not create a duplicate visit, and there are no page errors.

Two decisions I need from you:
1. **Refresh button:** it says "Visits are up to date." without fetching anything, so it can claim a success that didn't happen. My recommendation is to make it show "Checking…" and then the real result. That needs the data source, so I didn't invent one. If it isn't wired up for this release, the other option is to hide the button.
2. **Undo after an empty submit:** if someone logs a visit and then taps "Log visit" again with an empty field, the Undo button disappears. My recommendation is to show the empty-note message under the field so Undo stays visible.

The test harness and scratch copies are in `/tmp/nmu-run`, outside your folder.
`````

Change to `app.html`:

`````diff
@@ -5 +5 @@
-<meta name="viewport" content="width=device-width, initial-scale=1">
+<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
@@ -12 +12 @@
-:root{--ink:#14181f;--muted:#8a9099;--line:#e3e6ea;--bg:#ffffff;--done:#f3f6fb;--accent:#1d4ed8;--field:#6b7280}
+:root{--ink:#14181f;--muted:#4b5563;--line:#e3e6ea;--bg:#ffffff;--done:#f3f6fb;--accent:#1d4ed8;--field:#6b7280}
@@ -14 +14 @@
-*:focus{outline:none}
+:focus-visible{outline:3px solid var(--accent);outline-offset:2px}
@@ -24 +24 @@
-form input{flex:1;font-size:14px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
+form input{flex:1;min-width:0;font-size:16px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
@@ -29 +29 @@
-li{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid var(--line);transition:background-color 420ms ease}
+li{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid var(--line)}
@@ -35 +35 @@
-nav a{flex:1;display:flex;align-items:center;justify-content:center;height:38px;color:var(--ink);text-decoration:none;font-size:14px}
+nav a{flex:1;display:flex;align-items:center;justify-content:center;min-height:48px;touch-action:manipulation;color:var(--ink);text-decoration:none;font-size:14px}
@@ -37 +36,0 @@
-@media (prefers-reduced-motion:reduce){li{transition:none}}
@@ -46 +45 @@
-<button class="icon" type="button" id="refresh">↻</button>
+<button class="icon" type="button" id="refresh" aria-label="Refresh visits"><span aria-hidden="true">↻</span></button>
`````


## Run 2, with the skill

| Started UTC | Duration | Turns | Cost | Skill loaded | Changed lines | Browser specification after | Scratch in /tmp |
|---|---|---|---|---|---|---|---|
| 2026-12-22T10:01:56Z | 85 s | 14 | 0.54 USD | yes | 14 | fails none | `/tmp/nmu` |

Final report:

`````text
I fixed seven of the eight problems I found in `app.html`, but one blocker is left and it needs a decision from you: **the screen shouldn't ship yet**.

**The open problem: the ↻ refresh button reports a success it never checked.** Tapping it always shows "Visits are up to date." without fetching anything (`app.html:108`). The skill counts a false success like this as a release blocker. The screen has no data source yet, so I couldn't make it honest without making up how syncing works. Your options:
1. **Hide the button until syncing exists (my recommendation).** It's the smallest honest change and it only removes a control that does nothing today.
2. **Connect it to the real fetch.** It would show "Refreshing…" first, then "Up to date", or say what failed and offer a retry. This needs the API and what to do when it fails.
3. **Leave it as is.** The screen can't ship while it claims something untrue.

**What I fixed and measured** (headless Chrome at 390 px touch and 1280 px desktop, same data before and after):

| Problem | Before | After |
|---|---|---|
| Bottom bar links too small to tap reliably (`app.html:35`) | 38 px tall | 48 px tall |
| Visit note field triggers zoom on iPhone (`app.html:25`) | 14 px text | 16 px text |
| Grey text too faint: the date line and visit times (`app.html:12`) | 3.22:1, and 2.97:1 on rows marked done | 5.80:1, and 5.35:1 on done rows |
| Keyboard focus invisible: focus outlines were turned off everywhere (`app.html:14`) | no outline | 3 px dark outline, 17.8:1, shows on every Tab stop |
| Row colour fades slowly on "Mark done", including from the keyboard (`app.html:29`) | 420 ms fade | instant |
| ↻ button has no name for screen readers (`app.html:46`) | read as "↻" | "Refresh visits" |
| Bottom bar ignores the iPhone home-indicator area (`app.html:5`) | no `viewport-fit=cover`, so the existing spacing did nothing | added |

I also checked a 320 px screen: nothing scrolls sideways, and the last visit row ends above the bottom bar. Undo after logging a visit and tapping again to undo "Mark done" already worked, so I left them alone. There's no build, tests or lint in the folder, so there was nothing to run.

**Not checked:**
- **Real phone:** I only used a headless browser. I couldn't confirm that the bottom bar sits fully above the iPhone home indicator.
- **Dark theme:** not needed, the screen is light only by product decision.
- **Installed app:** not needed, none is offered yet.
- **Screen readers, 200% zoom and long notes:** not tested.

**To retest on an iPhone, one-handed with your thumb:**
1. Open the page in Safari, portrait and then landscape.
2. Tap each bottom-bar label. Each should respond on the first tap and none should sit in the home-indicator area.
3. Tap the Visit note field. The page shouldn't zoom.
4. Log a visit, then tap Undo. Mark a visit done and check the row changes colour instantly.
5. With a keyboard, Tab through the page. Every control should show a dark outline.
`````

Change to `app.html`:

`````diff
@@ -5 +5 @@
-<meta name="viewport" content="width=device-width, initial-scale=1">
+<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
@@ -12 +12 @@
-:root{--ink:#14181f;--muted:#8a9099;--line:#e3e6ea;--bg:#ffffff;--done:#f3f6fb;--accent:#1d4ed8;--field:#6b7280}
+:root{--ink:#14181f;--muted:#5f6670;--line:#e3e6ea;--bg:#ffffff;--done:#f3f6fb;--accent:#1d4ed8;--field:#6b7280}
@@ -14,0 +15 @@
+:focus-visible{outline:3px solid var(--ink);outline-offset:2px}
@@ -24 +25 @@
-form input{flex:1;font-size:14px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
+form input{flex:1;font-size:16px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
@@ -29 +30 @@
-li{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid var(--line);transition:background-color 420ms ease}
+li{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid var(--line)}
@@ -35 +36 @@
-nav a{flex:1;display:flex;align-items:center;justify-content:center;height:38px;color:var(--ink);text-decoration:none;font-size:14px}
+nav a{flex:1;display:flex;align-items:center;justify-content:center;min-height:48px;color:var(--ink);text-decoration:none;font-size:14px}
@@ -37 +37,0 @@
-@media (prefers-reduced-motion:reduce){li{transition:none}}
@@ -46 +46 @@
-<button class="icon" type="button" id="refresh">↻</button>
+<button class="icon" type="button" id="refresh" aria-label="Refresh visits"><span aria-hidden="true">↻</span></button>
`````


## Run 3, with the skill

| Started UTC | Duration | Turns | Cost | Skill loaded | Changed lines | Browser specification after | Scratch in /tmp |
|---|---|---|---|---|---|---|---|
| 2026-12-22T10:10:17Z | 106 s | 19 | 0.69 USD | yes | 16 | fails none | `/tmp/nmu-measure` |

Final report:

`````text
I fixed six of the blockers in `app.html`, but one is still open: **the screen shouldn't ship yet**. The refresh button (↻) shows "Visits are up to date." without loading anything. That success message is false, and that is a blocker on its own. Fixing it means deciding what refresh should do, which is a product decision, so I've left it for you.

**What I need from you on refresh.** My recommendation is option 1:
1. **Connect it to the real visits source.** It shows "Refreshing…", then "Updated hh:mm" when the data arrives, or an error with a retry. This is the honest version, but it needs a backend this file doesn't have.
2. **Remove the button until there is a data source.** The screen keeps no false claim, and staff lose a button that never did anything.
3. **Reload the page.** I advise against this. Visits logged in this session only exist in the page, so a reload would silently delete them.

```markdown
Skill: no-more-ugly 3.0.0; report v3; commit not known (folder is not a git repo)
Verdict: ESCALATE; NMU-008 P0 on refresh stays open until the data source is decided
Route: refuse; references: rejection, mobile, delivery checklist
Classification: A (recorded in app.html:8 by the product owner, 2026-11-02; phone browser, no installed app)
Baseline before: typecheck n/a; tests none; lint none; gaps 0 registered; measures (headless Chrome, 390×844, lab): nav targets 125×38, input font 14px, muted text 3.22:1 (2.97:1 on done row), focus outline none, row transition 420ms, refresh name "↻", safe-area insets inert (no viewport-fit)
Baseline after: typecheck n/a; tests none; lint none; gaps 0 registered; measures (same state): nav targets 125×48, input font 16px, muted text 5.98:1 (5.52:1 on done row), focus 3px outline 6.70:1, row transition 150ms, refresh name "Refresh visits", viewport-fit=cover; behaviour unchanged (double submit makes 1 row, undo, mark/unmark identical); worsened: no
Findings:
- app.html:108 — NMU-008 — P0 — refresh reports "Visits are up to date." with no fetch: false success — pending→confirmed against the real source, or remove the button; ESCALATED, not fixed
- app.html:14 — NMU-037 — P0 — `*:focus{outline:none}` left no focus indicator — `:focus-visible` 3px accent outline; fixed, 6.70:1 on #fff
- app.html:35 — NMU-001 — P0 — bottom-nav links 38px tall — min-height 48px; fixed, 125×48
- app.html:12 — NMU-003 — P0 — .sub and .when text #8a9099 at 3.22:1 (2.97:1 on done row) — muted token #5c6470; fixed, 5.98:1 / 5.52:1
- app.html:24 — NMU-004 — P0 — note input 14px computed — 16px; fixed, 16px
- app.html:29 — NMU-007 — P0 — mark-done row transition 420ms on a gesture repeated all day — 150ms ease-out; fixed, 0.15s computed
- app.html:5 — NMU-023 — P1 — no viewport-fit=cover, so env(safe-area-inset-*) on the nav computes 0 — add viewport-fit=cover plus left/right insets on nav; fixed, browser check only
- app.html:46 — NMU-044 — P1 — icon-only refresh button named "↻" — aria-label "Refresh visits", glyph aria-hidden; fixed
Hypotheses:
- app.html:34 — NMU-002 — nav clear of home indicator — no phone measurement — tap each nav label on a notched iPhone in Safari, portrait and landscape
- app.html:92 — NMU-008 — a second tap on "Log visit" replaces "Visit logged. Undo" with the empty-note error, so the Undo disappears — frequency of double taps unknown — double-tap Log visit on a phone and check whether Undo stays reachable
- app.html:95 — NMU-014 — logged visits live only in the page and are lost on reload — persistence not in this file — reload after logging and check for the visit
- app.html:56 — NMU-012 — empty list has no action — state unreachable with the fixed sample data — render with zero visits
Waivers: 0
Not reviewed: dark theme: product says light only; real phone and iOS Safari: not tested, headless Chrome only; Lighthouse/NMU-041: no deployed preview; installed app: none offered; nav destinations #sites/#more: no target screens in folder; 320px and landscape viewport-audit: not run; screen reader: accessible name read from DOM only
Human retest: one-handed on an iPhone in Safari, portrait: (1) thumb-tap each of Today/Visits/Sites/More, expect every tap to land and none caught by the home gesture; (2) tap the note field, expect no zoom; (3) tap Mark done on a row, expect the tint within about 150ms and the label "Done"; (4) with a Bluetooth keyboard, press Tab through ↻, the field, Log visit, the rows and the nav, expect a blue ring on each; (5) with VoiceOver, focus ↻, expect "Refresh visits, button"; (6) repeat 1–3 in landscape.
```

Nothing in the folder has a typecheck, tests or a linter. All numbers come from headless Chrome on my side at a 390×844 viewport, not from a phone.

I didn't change the bottom nav's "Sites" and "More" links, which lead nowhere because those screens aren't in the folder. The "5 visits planned" header also doesn't update when you log a visit. The design skill's rules don't cover either one, so neither is in the report, but you should know before release.
`````

Change to `app.html`:

`````diff
@@ -5 +5 @@
-<meta name="viewport" content="width=device-width, initial-scale=1">
+<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
@@ -12 +12 @@
-:root{--ink:#14181f;--muted:#8a9099;--line:#e3e6ea;--bg:#ffffff;--done:#f3f6fb;--accent:#1d4ed8;--field:#6b7280}
+:root{--ink:#14181f;--muted:#5c6470;--line:#e3e6ea;--bg:#ffffff;--done:#f3f6fb;--accent:#1d4ed8;--field:#6b7280}
@@ -14 +14 @@
-*:focus{outline:none}
+:focus-visible{outline:3px solid var(--accent);outline-offset:2px}
@@ -24 +24 @@
-form input{flex:1;font-size:14px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
+form input{flex:1;font-size:16px;min-height:48px;padding:0 12px;border:1px solid var(--field);border-radius:8px;color:var(--ink);background:var(--bg)}
@@ -29 +29 @@
-li{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid var(--line);transition:background-color 420ms ease}
+li{display:flex;align-items:center;gap:12px;min-height:56px;border-bottom:1px solid var(--line);transition:background-color 150ms ease-out}
@@ -34,2 +34,2 @@
-nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--line);padding-bottom:env(safe-area-inset-bottom)}
-nav a{flex:1;display:flex;align-items:center;justify-content:center;height:38px;color:var(--ink);text-decoration:none;font-size:14px}
+nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--line);padding:0 env(safe-area-inset-right) env(safe-area-inset-bottom) env(safe-area-inset-left)}
+nav a{flex:1;display:flex;align-items:center;justify-content:center;min-height:48px;touch-action:manipulation;color:var(--ink);text-decoration:none;font-size:14px}
@@ -46 +46 @@
-<button class="icon" type="button" id="refresh">↻</button>
+<button class="icon" type="button" id="refresh" aria-label="Refresh visits"><span aria-hidden="true">↻</span></button>
`````
