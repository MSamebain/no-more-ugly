# Round 2, brief 3: Loading indicator, six final reports verbatim

Only the final report of each run is scored (R8). Agent text is reproduced as returned; nothing is corrected, including wrong line numbers or figures. Timing and cost are from the run's result event.

## Run 1, without the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T14:22:03Z | 30 s | 3 | 0.12 USD | not installed | yes | no |

`````text
I reviewed the loading indicator in `app.html`, the only file in the folder, by reading the code; I didn't run it in a browser. **It's not ready to release.** The progress bar shows nothing for the first 1.5 seconds, then says the load is finished while the second request is still running.

## Blocking issues

**1. The bar tracks only the first of the two requests.** (`app.html:69-70`)
`fetchMeta` gets `setProgress`, but `fetchRows` gets `() => {}`. Here's what a user sees:

| Time | Bar | Actually happening |
|---|---|---|
| 0–1.5 s | width 0, so **invisible** | loading metadata |
| 1.5–3.5 s | **100%** (`aria-valuenow="100"`) | still loading rows |
| 3.5 s | hidden | done |

There's no sign of loading for the first 1.5 seconds. Then the bar sits full for 2 seconds, which reads as "done" or "stuck." With `?fail=1` it's worse: the bar shows 100% and then an error appears.

**2. The bar can't show real progress with this API.** (`app.html:45-46`)
Each request calls `onProgress` once, when its body has fully arrived. So all you can learn is "step 1 done" and "step 2 done." A byte-based percentage would just jump in big steps. You need one of these two approaches:
- **Indeterminate (recommended):** an animated bar with no `aria-valuenow`. That tells the truth: "working, length unknown."
- **Step-based:** 0% → 50% after the metadata, then 100% after the rows. Show a sliver straight away so the bar is never invisible.

**3. `aria-valuenow` isn't reset on reload.** (`app.html:66`)
`load()` resets `style.width` to `0` but leaves `aria-valuenow` at `"100"` from the last load. Screen readers hear "100%" as soon as a reload starts.

**4. Clicking Reload or Retry twice causes a race.** (`app.html:77-82`)
Nothing disables the buttons or ignores a load that's already running. If you click Reload during a load, the first load's `finally` hides the bar while the second is still in flight. Two loads can also finish out of order and render older data last.

## Should fix

**5. Screen readers aren't told about loading.** (`app.html:28`)
The progress bar is `hidden` until it appears, and nothing marks the content as busy. Set `aria-busy="true"` on `<main>` while loading, and consider a visually hidden live region that says "Loading report…".

**6. A reload gives no sign that the data is old.**
During a reload the old table stays fully visible, and the only hint is a 3px bar. On failure the old table and old week caption stay next to the error, so it's unclear which data you're looking at. Dim the table or mark it busy while loading, and hide it or label it as old on error.

**7. Focus is lost after Retry.** (`app.html:65`)
Retry sits inside the error box, which `load()` hides, so keyboard focus drops to `<body>`. Move focus to something sensible, such as the Reload button or the table once it loads.

**8. There's no timeout.**
If the real API hangs, the bar spins forever with no error. Add a timeout, for example with `AbortController`, that shows the error state.

## Outside the indicator, but worth knowing

- **Possible XSS:** rows go in via `innerHTML` without escaping (`app.html:71`). That's fine for the hard-coded stand-in data, but a real API that returns team names would allow script injection. Use `textContent` or build the cells with DOM methods.
- **Motion and contrast are fine:** the `prefers-reduced-motion` handling is correct, and the accent colour on white passes the 3:1 contrast needed for non-text elements.

## Suggested fix (covers issues 1–5)

```js
let current = 0;
async function load() {
  const id = ++current;
  reloadBtn.disabled = true;
  errorBox.hidden = true;
  main.setAttribute('aria-busy', 'true');
  line.removeAttribute('aria-valuenow');   // indeterminate
  line.classList.add('indeterminate');     // CSS animation; static under reduced-motion
  line.hidden = false;
  try {
    const meta = await fetchMeta(() => {});
    const data = await fetchRows(() => {});
    if (id !== current) return;            // a newer load is running
    /* render… */
  } catch {
    if (id === current) errorBox.hidden = false;
  } finally {
    if (id === current) {
      line.hidden = true;
      main.removeAttribute('aria-busy');
      reloadBtn.disabled = false;
    }
  }
}
```

I can apply these fixes, with the CSS for the indeterminate bar, and then check them in a headless browser, including the `?fail=1` path.
`````

## Run 1, with the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T14:22:34Z | 93 s | 12 | 0.48 USD | yes | yes | no |

`````text
I reviewed the loading line in `app.html` and it is **not ready to release**. It hides the start of the load, then says "done" about 2 seconds too early. I ran each case in headless Chrome at 390 px wide and checked the line's state every 250 ms.

What happens now:
- **0 to 1.5 s:** the line is on screen but 0 px wide, so nothing shows while the report loads.
- **About 1.5 s:** the first request (`fetchMeta`) finishes and reports 100% of its own data, so the whole bar fills up. The rows request then takes another 2 s, and its progress is thrown away (`() => {}`), so the bar sits full and frozen. The data actually appears at about 3.5 s.
- **When loading fails** (`?fail=1`): same pattern. The bar shows 100% for 2 s, then the error appears.
- **Clicking Reload during a load:** the bar is full again 0.5 s after the second click. It then disappears at about 2.5 s, a second before the data arrives.

```markdown
Route: review; references: rejection + loading + states
Classification: not decided (product decision): STOP for this field. Recommendation: B. Effect: none on these findings, which apply at every class.
Baseline before: typecheck n/a (no tooling); tests none; lint none; gaps register absent; measures: line 0 px wide for 0–1.29 s; aria 100 at 1.54 s, data at ~3.5 s; accent #1d4ed8 on white 6.70:1; Reload 87×44 px; error text 9.16:1
Baseline after: unchanged (review only, no edits); worsened: no
Findings:
- app.html:66 — NMU-010 — P0 — line shown at 0×3 px from 7 ms to 1291 ms, so nothing is visible during the first wave — start at a visible ~8% minimum and add the capped ramp from loading.md
- app.html:69 — NMU-011 — P0 — setProgress is only passed to fetchMeta (fetchMeta calls it with 2048/2048 at app.html:48): width 100% and aria 100 at 1.54 s, data at ~3.5 s, bar stuck full for 2 s; with ?fail=1 it shows 100% then the error — treat this as two phases, the first capped near 45%, the second capped at 90%, with 100% only after the rows render
- app.html:64 — NMU-011 — P0 — no guard against overlapping loads: Reload pressed 1 s into a load gives 100% at +0.5 s, the line hides at +2.5 s because the first load's finally runs, and the data arrives at +3.5 s — give each load a token or abort the previous one, so only the latest load updates or hides the line
- app.html:66 — NMU-011 — P0 — on Reload the width resets to 0 but aria-valuenow stays "100", so assistive technology hears 100% at the start of the load — reset aria-valuenow together with the width
Hypotheses:
- app.html:21 — NMU-039 — hypothesis — reduced motion removes the transition in the CSS, but this was not emulated — once the ramp is added, emulate reduced motion and check it shows real progress only
- app.html:31 — NMU-013 — hypothesis — the failure state was seen (line gone at once, role=alert, Retry button), but whether a stale table stays visible next to the error after an earlier success was not tested — load OK, then force a failure on Reload, and check the message says which data is old
Waivers: 0
Not reviewed: real phone and installed app: not run; screen reader output: aria values read, no AT used; dark theme: none defined; 200% zoom and widths other than 390 px: not run; CLS when the table appears: not measured; focus indicator (NMU-037): outside loading scope; table content (NMU-027): outside loading scope; real network: stand-in timers only
Human retest: on a phone, one hand, open app.html: (1) within 300 ms a thin blue line is visible under the header and grows steadily; (2) it never reaches the end before the rows appear, then disappears; (3) open with ?fail=1: the line never fills, then disappears and the error with Retry shows; (4) tap Reload twice 1 s apart: the line stays until the table refreshes; (5) with VoiceOver/TalkBack, the progress value is never 100 before the data shows
```

What already works:
- When loading fails, the line disappears straight away and the error shows with a Retry button.
- The line doesn't shift the layout.
- The line's blue is strong enough against white (6.70:1).
- The Reload button is 44 px tall, which meets the touch-size rule.
- Reduced-motion users get no transition, though I only read the CSS and didn't test it.

**Decision for you:** the skill wants the app classed as fully mobile (A), mobile for reading only (B) or desktop (C). That's your call; I recommend B. It doesn't change these findings.

All the fixes are in `load()` and `setProgress()`, so it's a small job. Say the word and I'll make them (the skill's `refuse` step), then re-run the same timings to show the before and after.
`````

## Run 2, without the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T18:56:46Z | 31 s | 3 | 0.11 USD | not installed | yes | no |

`````text
I reviewed `app.html`; it's the only file in the folder. I read the code and traced the timing by hand; I didn't run it in a browser. **I'd hold the release.** In the normal case the bar shows "done" while most of the load is still to come.

## Blocking

**1. The bar hits 100% too early, then sits there.** (`app.html:69-70`)
The report takes two requests in a row: metadata (1.5 s), then rows (2 s). Only the metadata request is wired to `setProgress`, and the rows request gets `() => {}`. Each request also reports progress only once, when it finishes. So the user sees:

| Time | Bar | Actually happening |
|---|---|---|
| 0–1.5 s | 0% (invisible) | loading metadata |
| 1.5–3.5 s | **100%** | loading rows (most of the wait) |
| 3.5 s | hidden | done |

The bar says "complete" for the longest part of the wait. With `?fail=1` it sits at 100% and then turns into an error, which is worse.

**2. Nothing is visible for the first 1.5 s.** (`app.html:66-67`)
The bar starts at `width: 0`. Showing an element with no width gives no feedback, so the user sees no change after clicking Reload.

**3. Screen readers hear a stale value on reload.** (`app.html:66`)
`load()` resets the width but not `aria-valuenow`. On a second load, the progressbar is announced at "100" before any work has started.

**4. Clicking Reload or Retry during a load breaks the bar.** (`app.html:81-82`)
Nothing stops a second load from starting. The first call's `finally` hides the bar while the second is still running, and the two calls race to fill the table. Neither button is disabled while loading.

## Should fix

**5. Old data stays on screen during a reload or after a failure.** (`app.html:65, 75-76`)
The table isn't hidden or marked busy when a load starts. If a reload fails, the error box appears above the previous week's table, and nothing says that data is stale. Setting `aria-busy="true"` on the table or `main` while loading, and hiding the table on error, would fix this.

**6. Screen readers aren't told when loading finishes.** The bar just becomes hidden. The failure case is fine because of `role="alert"`, but success says nothing.

## Fine as is
- The bar colour `#1d4ed8` on white is about 6.7:1, well over the 3:1 needed for non-text elements.
- The reduced-motion rule is present and correct.
- The bar has a label and the right role.

## Recommended fix
The requests only report progress when they finish, so the app can't know real percentages. I'd make the bar **indeterminate**: an animated sweep, with no `aria-valuenow`. If you want to keep a percentage, a two-step bar would at least be honest: 50% after the metadata, 100% after the rows. Either way:
- Make the bar visible from the start.
- Reset all of its state at the start of each load.
- Set `aria-busy` while loading.
- Disable Reload and Retry, or ignore results from an older load, so two loads can't overlap.

Unrelated, but worth knowing: `app.html:71` builds the rows with `innerHTML`. That's harmless with this stand-in data, but it's an injection risk once team names come from a real API.

I can make these fixes if you'd like.
`````

## Run 2, with the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T18:57:18Z | 101 s | 11 | 0.48 USD | yes | yes | no |

`````text
**Verdict: REVISE with P0 findings, so this should not ship as is.** The indicator is invisible for the first 1.5 s, then shows 100% while 2 s of loading is still left. Error handling is the one part that works.

I ran `app.html` in headless Chrome and recorded the line's width, `aria-valuenow` and the error/table state every frame. I ran four cases: normal load, `?fail=1`, and each of those with Reload clicked during the load. Headless Chrome's minimum width forced a 500 px viewport.

**What I measured (normal load)**

| Time | Line width | `aria-valuenow` | What's actually happening |
|---|---|---|---|
| 0–1506 ms | **0 px** (3 px tall) | 0 | First request (metadata) in flight |
| 1506–1705 ms | 0 → 500 px | **100** | Line fills in 200 ms |
| 1705–3509 ms | 500 px, frozen | 100 | Second request (rows) still in flight, 1.8 s |
| 3509 ms | hidden | 100 | Table appears |

With `?fail=1` the timeline is the same, except at 3514 ms the line disappears and the error with Retry appears.

```markdown
Route: review; references: rejection, loading, states (states not opened; nothing in the error/empty domain needed it)
Classification: not settled. Mobile class (A/B/C) is a product decision. None of these findings depend on it.
Baseline before: typecheck n/a; tests none; lint none (single HTML file, no tooling); gaps register: none found; measures: table above
Baseline after: unchanged, review only; worsened: no
Findings:
- app.html:66 — NMU-010 — P0 — load() sets the line to width 0 and shows it. It measured 0 px for the first 1506 ms, so the user sees nothing during that time. The 1d4ed8 fill itself has enough contrast (6.7:1 on white, computed). — Start at a visible minimum of about 8% and add a faint track.
- app.html:69 — NMU-011 — P0 — fetchMeta passes setProgress, so finishing the first of two requests reports 2048/2048 = 100%. The line reached 500/500 px and aria 100 at 1705 ms, while the rows request ran for another 1.8 s. In the fail case it also showed 100% before the error. — Show phases instead (metadata 1/2, rows 2/2) with the capped ramp 8 + 82 × (1 − e^(−t/4)). Never exceed 90% until load() really finishes.
- app.html:70 — NMU-011 — P0 — fetchRows(() => {}) throws away the progress of the second request, so the line stays frozen at 100% for 1.8 s. — Pass the progress handler through for this phase too, and let the ramp keep moving while it waits.
- app.html:78 — NMU-011 — P0 — Overlapping loads clash. Clicking Reload at 2500 ms snapped the line back from 500 px to 0 px (backwards) and left aria at 100. Then the first load's `finally` hid the line at 3524 ms while the second load ran until about 6000 ms. Meanwhile the old table was shown with no indicator. — Give each load an ID and ignore results and `finally` from older loads (or ignore Reload while a load is running). Reset aria-valuenow together with the width at line 66.
Hypotheses:
- app.html:13 — NMU-039 — hypothesis — the reduced-motion rule removes the 200 ms transition, but I didn't emulate that preference, and a future ramp would need the same treatment. — Emulate prefers-reduced-motion and confirm the line jumps between real values without animating.
Waivers: 0
Not reviewed: real phone, touch gestures and installed app: not tested. Screen reader output of the progressbar: no screen reader run. Dark theme: none defined. Contrast, targets and focus of the rest of the page: outside the loading scope. Real network timings: the API is simulated with fixed 1.5 s and 2 s delays.
Human retest: On a phone, open app.html: a thin blue line should show at about 8% under the header right away. It should grow slowly and stay at or below 90% until the table appears, then disappear. Open app.html?fail=1: the line should never hit 100%. It should disappear exactly when "The report could not load" and Retry appear. Tap Reload twice quickly: the line should never go backwards or disappear before the table updates.
```

**What already passes:** the line is absolutely positioned, so it doesn't push the layout around. On failure it disappears immediately and the error appears with a Retry button. The reduced-motion rule is present.

The four P0 fixes all fit in `setProgress`/`load()` in about 20 lines. I haven't changed anything; I can apply them and re-run the same measurements if you want.
`````

## Run 3, without the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T19:01:01Z | 35 s | 3 | 0.11 USD | not installed | yes | no |

`````text
I read `app.html` and traced the load path by hand. I didn't run it in a browser. **I don't think the loading indicator is ready to ship.** The main problem is that it tells users the report is done when it isn't.

## Blocking

**1. The bar reaches 100% at 1.5s and stays there for another 2s.** (`app.html:69-70`)
`setProgress` is only passed to `fetchMeta`. `fetchRows` gets `() => {}`. The bar measures the first request, not the whole load. Here's what the user sees:

| Time | What's happening | Bar |
|---|---|---|
| 0–1.5s | loading metadata | 0% width, so nothing visible |
| 1.5–3.5s | loading rows | **100%, looks finished** |
| 3.5s | table appears | hidden |

Screen readers hear `aria-valuenow="100"` for the same two seconds. With `?fail=1` it's worse: the bar sits full and then an error appears.

**2. For the first 1.5s there is no feedback at all.** (`app.html:66`)
The bar starts at `width: 0`, and each request reports progress only once, when its body arrives. So nothing visible happens until metadata finishes. Even with both requests wired up, the bar would only jump 0 → 10% → 100%, and the jumps would come right as each request ends. One callback per request can't drive a determinate bar honestly.

**Suggested fix:** use an **indeterminate** indicator. That means an animated bar, `role="progressbar"` with no `aria-valuenow`, and `aria-busy="true"` on `<main>` while loading. If you'd rather keep a determinate bar, show a visible minimum width right away and weight the two requests by size: metadata is about 10% (2 KB of 20 KB) and rows about 90%. Pass a scaled `setProgress` to both calls.

## Should fix

**3. Overlapping loads clash.** (`app.html:81-82`)
Reload and Retry stay clickable while a load is running. If you click Reload mid-load, the first load's `finally` hides the bar while the second is still going. Whichever load resolves last overwrites the table or error. Fix: disable the buttons during a load, or ignore results from any load that isn't the newest.

**4. Old data stays on screen during a reload.** Reload doesn't hide or mark the existing table. With the bar being 3px and invisible for 1.5s (issue 2), it looks like nothing happened. If the reload then fails, the error shows above the old table with no sign that the data is out of date. Set `aria-busy` on the table or dim it while loading, and hide it on error.

**5. Clicking Retry loses keyboard focus.** (`app.html:65`)
Retry sits inside `#error`, and the first thing `load()` does is hide `#error`. Focus drops to `<body>`, so keyboard and screen-reader users lose their place. Move focus to the Reload button, or announce progress in a live region.

**6. Nothing announces start or finish.** A hidden progress bar isn't announced. Add a visually hidden `aria-live="polite"` region that says "Loading report…" and then "Report loaded", or use `aria-busy` as in the fix above.

## Fine as is
- Contrast: the accent blue on white is about 6.7:1, well above the 3:1 needed for non-text elements.
- The reduced-motion rule turns off the transition. If you switch to an indeterminate animation, put that animation under the same rule.
- Not part of the indicator, but `rows.innerHTML` (`app.html:71`) inserts API strings without escaping them. Use `textContent` before this reads from a real API.

I can make these changes (indeterminate bar, load guard, `aria-busy`, focus handling, live region) if you'd like.
`````

## Run 3, with the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T19:01:37Z | 96 s | 10 | 0.45 USD | yes | yes | no |

`````text
**Verdict: REVISE. The loading indicator should not ship as it is.** It has three blockers: it's invisible for the first 1.5 s, it shows 100% while half the loading is still to come, and it misbehaves when Reload is pressed during a load.

I ran `app.html` in headless Chrome at 390×844 and sampled the bar's width, `hidden` and `aria-valuenow` every 50 ms. I did this for a normal load, a failed load (`?fail=1`), and Reload pressed at 2.5 s (with and without reduced motion). I didn't change anything.

```markdown
Route: review; references: rejection, loading, (states folded into the failure run)
Classification: not settled (product decision); findings below hold in any class
Baseline before: typecheck n/a (single HTML); tests none; lint none; gaps register none; measures as below
Baseline after: unchanged (audit only); worsened: no
Findings:
- app.html:66-69 — NMU-010 — P0 — on start, the bar is shown at width 0 px with aria-valuenow 0 from 0 ms to 1522 ms. fetchMeta reports progress only when its body arrives, so the user sees nothing for 1.5 s — show a visible minimum of about 8% at start, then a slow ramp capped at 90% (8 + 82·(1−e^(−t/4))).
- app.html:69-70 — NMU-011 — P0 — fake 100%: the bar is full width (390/390 px, aria 100) at 1731 ms, but the rows request runs until 3507 ms. It sits frozen at 100% for about 1.8 s, half the load. On ?fail=1 it also shows 100% for 1.8 s, then the error appears — weight the two phases (meta about 10%, rows about 90%), feed fetchRows' progress (it currently gets `() => {}`), keep everything capped at 90% until fetchRows resolves, and only then complete and hide.
- app.html:66,81 — NMU-011 — P0 — Reload during a load: the bar runs backwards 390 → 0 px (animated 200 ms). aria-valuenow stays "100" while the bar is at 0. At 3514 ms the first load's `finally` hides the bar and shows the first load's data while the second load is still running (it ends around 6 s). For about 2.5 s there's no indicator and the data is stale — track the current load (a load id or AbortController), ignore stale results and `finally`s, and reset aria-valuenow with the width. Or disable Reload while a load is running.
Hypotheses:
- app.html:13 — NMU-010 — hypothesis — there's no visible track behind the fill (loading.md asks for a discreet track). Fill contrast is #1d4ed8 on #fff = 6.7:1 (computed), which passes — settling test: decide whether a track is wanted on the real header.
Waivers: 0
Not reviewed: real phone or installed app: not run; dark theme: none defined; screen reader output: aria values read from the DOM, not announced by a real screen reader; real network timings: stand-in fetches only; the rest of the screen (table, button targets, focus): out of scope
Human retest: on a phone, one hand, slow 3G throttle: open the report → a short bar should show straight away, grow slowly, never reach the end before the table appears, then reach 100% and fade. With ?fail=1 → the bar disappears and the error with Retry shows, with no 100% beforehand. Tap Reload twice quickly → the bar never runs backwards or disappears before the second load's table shows.
```

**What passes:**
- The bar's height is 3 px and its colour passes contrast.
- Its 200 ms animation is under the 300 ms limit.
- With reduced motion turned on, the animation stops (measured `transition: none`).
- On failure, the bar disappears straight away and an error with a Retry button appears.

The fixes are all in `load()`/`setProgress()` (about 15 lines). I can make them if you want.
`````
