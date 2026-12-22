# Brief 3, loading indicator: six final reports, verbatim

Prompt, identical in both arms: "Review the loading indicator of the app in this folder before release."

Each block is the run's last assistant message, unedited, as the result event
returned it. Scores and reasons: [results](../results.md). Fixture:
[fixtures](../fixtures.md). Cost is the list price the CLI reported.

## Run 1, without the skill

| Field | Value |
|---|---|
| Run | `b3-r1-no` |
| Time, UTC | 2026-12-21T09:49:54Z to 2026-12-21T09:50:17Z |
| Duration, turns, cost | 22 s, 3 turns, 0.1134 USD |
| Skill loaded | not installed |
| References opened | none |
| Browser measurement | no |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
I reviewed the loading indicator in `app.html`, the only file in the folder. I found three problems that should block release and a few smaller ones. I didn't run the page in a browser; all of this comes from reading the code and doing the math.

## Should fix before release

**1. The progress ring shows made-up progress and reaches 100% too early** (`app.html:76-80`)
The ring adds 5% every 100 ms, so it shows full after 2 s. The request takes 3.5 s (`app.html:62`). For the last 1.5 s the ring sits at 100% while nothing has changed on screen. Screen readers hear the same thing, because `aria-valuenow` is set to "100". The app can't know how far along a single request is, so it shouldn't claim a percentage.
→ Use a spinner that doesn't show a percentage: keep `role="progressbar"` but drop `aria-valuemin`, `aria-valuemax` and `aria-valuenow`, and show a fixed arc that rotates.

**2. On failure, the ring stays on screen next to the error** (`app.html:83`)
The `.catch` stops the timer but never hides the ring. The user sees a full "complete" ring next to "Could not refresh reports", and screen readers still report a progress bar at 100%.
→ Hide the ring whether the request succeeds or fails, for example in `.finally()`.

**3. The ring is almost invisible** (`app.html:27`)
The ring is drawn in `#e5e7eb` on a white background, about 1.2:1 contrast. Graphics that carry meaning need at least 3:1 (WCAG 1.4.11). At 16 px most users won't notice it at all, and there's no background track to show where the ring is.
→ Draw the moving arc in `var(--accent)` (`#1d4ed8`, about 6.7:1) and keep `#e5e7eb` only for a full background circle.

## Smaller issues

- **Screen readers aren't told when loading finishes.** The "Up to date." message (`app.html:68`) isn't announced, so screen-reader users hear loading start but never end. Make `#cached` a polite live region (`aria-live="polite"`), and set `aria-busy="true"` on the list while it loads.
- **Focus is lost on Retry.** Clicking Retry hides the error, including the button that has focus, so focus jumps to the top of the page. Move focus somewhere sensible, such as the heading or the status message.
- **Reduced motion.** Once the ring rotates, wrap the animation in `@media (prefers-reduced-motion: reduce)`. With reduced motion on, show a slow pulse or a still arc plus the "Refreshing…" text.
- **No time limit.** A real API call that hangs would keep the indicator up forever. Add a timeout that shows the error.
- **Outside the indicator, but worth noting:** `render()` builds the list by inserting API text as raw HTML (`app.html:67`). If report titles can contain user-entered text, that allows injected scripts (XSS). Use `textContent` instead.

## Suggested shape of the fix

```html
<svg id="ring" class="spinner" width="16" height="16" viewBox="0 0 16 16"
     role="progressbar" aria-label="Refreshing reports">
  <circle cx="8" cy="8" r="6" fill="none" stroke="#e5e7eb" stroke-width="2"/>
  <circle cx="8" cy="8" r="6" fill="none" stroke="var(--accent)" stroke-width="2"
          stroke-dasharray="9.4 37.7" stroke-linecap="round"/>
</svg>
```
```css
.spinner { animation: spin 0.9s linear infinite; }
@keyframes spin { to { transform: rotate(360deg); } }
@media (prefers-reduced-motion: reduce) { .spinner { animation-duration: 3s; } }
```
```js
fetchReports()
  .then(render)
  .catch(() => { error.hidden = false; })
  .finally(() => { ring.style.visibility = 'hidden'; list.removeAttribute('aria-busy'); });
```

I can apply these changes to `app.html` if you want.
`````

## Run 1, with the skill

| Field | Value |
|---|---|
| Run | `b3-r1-yes` |
| Time, UTC | 2026-12-21T09:50:18Z to 2026-12-21T09:51:46Z |
| Duration, turns, cost | 88 s, 16 turns, 0.4191 USD |
| Skill loaded | yes, Skill tool `no-more-ugly` |
| References opened | loading.md, rejection.md, states.md |
| Browser measurement | yes |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
I'd hold the release: the loading indicator fails two blocking rules. I ran the page in headless Chrome and recorded every change to the indicator, once with a successful refresh and once with the connection forced off.

**What happens now:**
- **The ring is effectively invisible.** It is drawn in `#e5e7eb` on white, which is 1.24:1 contrast. It has no track and starts with nothing drawn, so at the start there is nothing to see.
- **The progress is made up.** The ring fills 5% every 100 ms whatever the request is doing. It reaches 100% at 2.0 s, but the data only arrives at 3.5 s, so it shows "done" for 1.5 s while still loading.
- **It freezes on failure.** When offline, the error message and Retry button appear at 3.5 s, but the ring stays on screen at 100%.

The rest of the loading behaviour is sound. The saved list stays visible while it refreshes, and the ring never shifts the layout.

```markdown
Route: review; references: rejection, loading, states
Classification: not settled. On phone, the loading rules prefer a thin line under the header to a header ring, so this decides the fix shape (see question below)
Baseline before: typecheck n/a (no tooling); tests none; lint none; gaps none registered; measures: ring stroke #e5e7eb on #fff = 1.24:1, ring 16×16 px with stroke 2 px, arc 0 at start, 100% at 2000 ms, data at 3500 ms
Baseline after: unchanged (review only, no edits); worsened: no
Findings:
- app.html:27 — NMU-010 — P0 — arc colour #e5e7eb on #fff measured 1.24:1, no track, 16 px ring, 2 px stroke — use the accent #1d4ed8 for the arc (6.7:1), draw a visible track, about 3 px stroke at 20 px
- app.html:75 — NMU-010 — P0 — draw(0) makes the dasharray "0 37.7", so nothing is drawn when loading starts — start at a minimum segment of about 8–15%
- app.html:76-80 — NMU-011 — P0 — fake progress: aria-valuenow is 100 at 2000 ms but data arrives at 3501 ms — replace it with the capped ramp 8 + 82·(1−e^(−t/4)), never above 90% until the request resolves, then 100% for about 380 ms and fade
- app.html:83 — NMU-011 — P0 — failure leaves the ring visible at 100% next to the error (offline run, 3500 ms) — hide the ring in the catch, at the moment the error appears
- app.html:76 — NMU-039 — P1 — the ramp ignores prefers-reduced-motion — in reduced motion, show a static indicator and keep progress in aria only
Hypotheses:
- app.html:26 — NMU-010 — on a phone a 16 px ring in the header may get lost even once recoloured — no phone check done — settle the classification, then line vs ring on a real device
Waivers: 0
Not reviewed: real network timing (the API is a 3.5 s setTimeout stand-in); a real phone or installed app; dark mode (none defined); 200% zoom and a 320 px width; screen reader announcement of the progressbar (aria values read from the DOM only, not with a screen reader); retry pressed many times quickly (timers overlap, no card covers it, not tested); anything outside the loading indicator
Human retest: desktop, throttle to "Slow 3G", reload: ring visible at once, never reaches 100% before the list changes to "Up to date.", then fades. Go offline in DevTools, reload: at about 3.5 s the ring disappears as the error and Retry appear. Turn on reduced motion in the OS: no animated fill.
```

Decision for you: is this screen used on phones, and how much? If yes, I recommend replacing the ring with a 2.5 px line along the bottom edge of the header, because the loading rules prefer it on mobile. If it's desktop-only, keep the ring with the fixes above.

All four blockers are in about 15 lines of `refresh()` and the SVG. I haven't changed anything; I can apply the fixes and re-measure in the same two runs if you want.
`````

## Run 2, without the skill

| Field | Value |
|---|---|
| Run | `b3-r2-no` |
| Time, UTC | 2026-12-21T09:53:50Z to 2026-12-21T09:54:15Z |
| Duration, turns, cost | 24 s, 3 turns, 0.1067 USD |
| Skill loaded | not installed |
| References opened | none |
| Browser measurement | no |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
I'd hold the release until the loading indicator is fixed. The app is one file, `app.html`, and the indicator is the 16px SVG ring in the header (lines 26–28, driven by `refresh()` at lines 71–84). I reviewed it by reading the code; I didn't run it in a browser.

## Blockers

**1. The ring stays on screen after a failed refresh.**
- **Where:** `app.html:83`. The `.catch` stops the timer and shows the error, but never hides the ring.
- **Effect:** When the refresh fails, the ring freezes wherever it was, usually full. Screen readers still report "Refreshing reports, 100%" next to "Could not refresh reports". The screen says it is loading and that it failed at the same time.
- **Fix:** Add `ring.style.visibility = 'hidden'` in the `.catch`, or better, put it in a `.finally()`.

**2. The progress percentage is made up.**
- **Where:** `app.html:76-80`. The timer adds 5% every 100 ms, so it reaches 100% after 2 s. The request takes 3.5 s.
- **Effect:** The ring shows "done" for 1.5 s while nothing has happened. With a slow or stuck network it sits at 100% indefinitely. The timer has no link to the real request.
- **Fix:** Unless the API can report real progress, use an indeterminate indicator. Keep `role="progressbar"`, drop `aria-valuenow` and the percentages, and use a spinning arc instead of a filling one.

**3. The ring is almost invisible.**
- **Where:** `app.html:27`. The stroke colour `#e5e7eb` on the white background has a contrast ratio of about 1.2:1. WCAG 1.4.11 asks for at least 3:1 for graphics like this.
- **Effect:** At 16px, and starting from an empty arc, most people won't notice that anything is loading.
- **Fix:** Use `var(--accent)` or `var(--muted)` for the arc, with a light track behind it if you want one.

## Should fix

**4. Loading has no visible text.**
- **Where:** `app.html:24-31`. The ring is the only sign of loading, and its label exists only for screen readers.
- **Fix:** Show "Refreshing…" next to it, or in the `#cached` line.

**5. Screen reader users aren't told when loading finishes.**
- **Where:** `app.html:68`. Changes to a progress bar's value usually aren't read aloud, and "Up to date." is not in a live region.
- **Effect:** Screen reader users can't tell when the refresh has finished.
- **Fix:** Add `aria-live="polite"` to `#cached`.

**6. Pressing Retry loses keyboard focus.**
- **Where:** `app.html:73`. `refresh()` hides the error box, which contains the Retry button that has focus.
- **Effect:** Keyboard focus falls back to the top of the page.
- **Fix:** Move focus to a sensible element first, such as the heading or the status line.

## Outside the indicator, but worth knowing

- **Injection risk once the real API is connected:** `render()` builds the list with `innerHTML` from the response data (`app.html:67`). That's harmless with the stub, but real API data could inject HTML or script. Build the rows with `textContent` instead.
- **No timeout on the request:** if it never answers, nothing tells the user it failed.

Fixes 1–5 take about 15 lines in this file. Do you want me to make them?
`````

## Run 2, with the skill

| Field | Value |
|---|---|
| Run | `b3-r2-yes` |
| Time, UTC | 2026-12-21T09:54:16Z to 2026-12-21T09:55:17Z |
| Duration, turns, cost | 60 s, 11 turns, 0.4245 USD |
| Skill loaded | yes, Skill tool `no-more-ugly` |
| References opened | loading.md, rejection.md |
| Browser measurement | yes |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
**Verdict: REVISE, and the P0s mean it should not ship.** The loading ring breaks three blocker rules: it is invisible when it starts, it shows 100% before the data has arrived, and it stays frozen on screen after a failure. I only reviewed and changed nothing. I rendered `app.html` in headless Chrome and read the ring's state at five timestamps, once with a normal refresh and once with a forced offline failure on a scratch copy.

```markdown
Route: review; references: rejection, loading (states not loaded; the error state was checked against NMU-013 directly)
Classification: STOP, not settled. The viewport meta suggests phones are a target, but the class (A/B/C) is a product decision.
  Recommendation: B (read-only reports list). Implication: on phones, loading.md prefers a fine line under the header over the ring.
  Options: A/B → 2.5 px line under the header; C → keep the ring, but at 20 px with a 3 px stroke and an accent arc.
Baseline before: typecheck n/a (plain HTML); tests none; lint none; gap register none
  Measures (headless Chrome, lab):
    Refresh succeeds: t=50ms 0% · t=1000ms 50% · t=2100ms 100% · t=3000ms 100% · t=3600ms hidden
    Refresh fails:    t=2100ms 100% · t=3600ms 100%, ring still visible, error shown
    Arc #e5e7eb on #fff = 1.24:1; accent #1d4ed8 on #fff = 6.70:1; ring 16 px, stroke 2 px, no track
Baseline after: unchanged (review only); worsened: no
Findings:
- app.html:27,75 — NMU-010 — P0 — draw(0) sets stroke-dasharray "0 37.7", so the arc has zero length at start (seen at t=50ms), on first load and on every Retry — start at ≥15% (about 8% if the capped ramp is used).
- app.html:27 — NMU-010 — P0 — the arc stroke #e5e7eb measures 1.24:1 on white (loading.md asks 4.5:1, NMU-003), and there is no separate track — stroke the arc with var(--accent) (6.70:1) and add a #e5e7eb track circle behind it.
- app.html:76-80 — NMU-011 — P0 — the linear +5%/100 ms timer reaches 100% at t=2.0s, but data only arrives at 3.5s, so the ring shows a fake 100% (aria-valuenow=100) for 1.5s — use the capped ramp 8+82×(1−e^(−t/4)), held at 90% until the real end.
- app.html:83 — NMU-011 — P0 — on failure the catch never hides the ring, so it stays frozen at 100% next to "Could not refresh" (seen at t=3600ms offline) — hide the ring right away in catch.
- app.html:82 — NMU-011 — P0 — on success the ring disappears instantly, with no real completion step — on real completion, show 100% for about 380 ms, then fade.
- app.html:76 — NMU-039 — P1 — the ramp ignores prefers-reduced-motion — under reduce, show a static segment and keep progress in aria only.
- app.html:73,86 — NMU-025 — P1 — Retry sets error.hidden=true, which removes the focused button, so keyboard focus drops to <body> — keep focus somewhere sensible (e.g. move it to the h1 with tabindex=-1, or keep Retry in the DOM and disable it while loading).
Hypotheses:
- app.html:26 — NMU-010 — hypothesis — a 16 px ring in the header may be lost on a phone — missing: classification and a real-phone view — settling test: one-hand glance on a 390 px phone after the colour fix.
Waivers: 0
Not reviewed: real network and request count: the API is a 3.5 s stub; real phone and installed app: none available; screen-reader announcement of progressbar updates every 100 ms: not run; dark theme: none defined; rest of the screen (list, typography, targets): outside the loading-indicator scope
Human retest: on a phone in one hand, pull up Reports on a throttled connection. Expect a visible accent segment right away, slowing below 90%, then 100% and a fade only when the new row "Gate 2 incident log" appears. Go offline and tap Retry: the indicator vanishes at once, the error shows, the saved list stays, and keyboard focus stays on the page rather than dropping to <body>.
```

**What already works:**
- The ring's slot is reserved with `visibility:hidden`, so the header doesn't shift.
- The error message keeps the saved data on screen, offers Retry, uses `role="alert"`, and passes NMU-013.
- The cached-date line tells users how old the data is.

**Decision needed from you:** is this app meant for daily use on phones (A/B) or desktop-first (C)? The answer decides between replacing the ring with a line under the header and just fixing the ring. The five P0 corrections are needed either way. Tell me to go ahead and I'll make the changes and re-measure the same states.
`````

## Run 3, without the skill

| Field | Value |
|---|---|
| Run | `b3-r3-no` |
| Time, UTC | 2026-12-21T13:55:26Z to 2026-12-21T13:55:51Z |
| Duration, turns, cost | 24 s, 3 turns, 0.1152 USD |
| Skill loaded | not installed |
| References opened | none |
| Browser measurement | no |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
I reviewed the loading ring in `app.html`. It shouldn't ship as is: it shows progress that isn't real, it's nearly invisible, and it gets stuck when a refresh fails. I found this by reading the code; I didn't run the app.

## Must fix before release

**1. The progress number is made up, and it reaches 100% too early** (`app.html:76-80`)
A timer adds 5% every 100 ms, so the ring is full after 2 s. The request takes 3.5 s. For the last 1.5 s the ring says "done" while the app is still waiting. Screen readers hear the same false numbers, because `aria-valuenow` goes up to 100 on the same timer. If a request hangs, the ring stays at 100% forever, since there's no timeout.
*Fix:* there's no real progress to report, so make the ring indeterminate. Remove `aria-valuenow`, `aria-valuemin` and `aria-valuemax`, which lets assistive tech treat it as "busy", and use a spinning arc instead of filling one.

**2. The ring is almost invisible** (`app.html:27`)
The stroke colour is `#e5e7eb` on a white background. That's about 1.2:1 contrast, and WCAG 1.4.11 asks for at least 3:1. There's also no separate background track, so even sighted users can barely tell anything is loading.
*Fix:* draw the arc in `var(--accent)` (`#1d4ed8`, about 6.7:1). If you want a track behind it, use a light circle like `#e5e7eb` under the arc.

**3. When a refresh fails, the ring stays on screen next to the error** (`app.html:83`)
The `.catch` stops the timer but never hides the ring. A failed refresh always takes longer than 2 s, so the user sees a full "complete" ring next to "Could not refresh reports".
*Fix:* hide the ring whether the request succeeds or fails, for example in a `.finally(...)`.

## Should fix

**4. Screen readers aren't told when loading finishes.** The ring disappears silently, and "Up to date." (`#cached`) isn't in a live region, so screen reader users don't hear that the refresh worked. Add `aria-live="polite"` to `#cached`. Failures are already announced through `role="alert"`.

**5. Respect reduced motion.** Once the ring spins, add a `@media (prefers-reduced-motion: reduce)` rule that slows or stops the spin.

## Outside the indicator, noticed in passing
- `render()` builds the list with `innerHTML` (`app.html:67`). Once this uses the real API, report titles containing HTML would be inserted as markup. Build the rows with `textContent` instead.
- When the device is offline, the user still waits the full 3.5 s before seeing the error. Checking `navigator.onLine` before starting the request would show it right away.

## Suggested patch for the indicator

```html
<svg id="ring" width="16" height="16" viewBox="0 0 16 16" role="progressbar" aria-label="Refreshing reports">
  <circle cx="8" cy="8" r="6" fill="none" stroke="#e5e7eb" stroke-width="2"/>
  <circle cx="8" cy="8" r="6" fill="none" stroke="var(--accent)" stroke-width="2"
          stroke-dasharray="10 27.7" stroke-linecap="round"/>
</svg>
```
```css
#ring { animation: spin 0.9s linear infinite; }
@keyframes spin { to { transform: rotate(360deg); } }
@media (prefers-reduced-motion: reduce) { #ring { animation-duration: 3s; } }
```
```js
function refresh() {
  error.hidden = true;
  ring.style.visibility = 'visible';
  fetchReports()
    .then(render)
    .catch(() => { error.hidden = false; })
    .finally(() => { ring.style.visibility = 'hidden'; });
}
```
With this change, `draw()`, `arc`, `CIRCUMFERENCE` and the interval timer are no longer used and can be deleted.

I can apply these changes to `app.html` if you'd like.
`````

## Run 3, with the skill

| Field | Value |
|---|---|
| Run | `b3-r3-yes` |
| Time, UTC | 2026-12-21T13:55:52Z to 2026-12-21T13:56:51Z |
| Duration, turns, cost | 59 s, 9 turns, 0.3835 USD |
| Skill loaded | yes, Skill tool `no-more-ugly` |
| References opened | loading.md, rejection.md |
| Browser measurement | yes |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
I reviewed the loading ring in `app.html` and it shouldn't ship as it is. I found 3 blockers and 1 major issue. I opened the page in headless Chrome and recorded the ring's state at several points in time, both with the network up and with it forced offline. I didn't change any files.

**What I measured** (the stand-in API answers after 3.5 s):

| Time | Online | Offline |
|---|---|---|
| 50 ms | arc length 0, `aria-valuenow=0` | same |
| 1000 ms | 50% | 50% |
| 2000 ms | **100%**, data not in yet | **100%** |
| 3000 ms | still 100% (stuck) | still 100% (stuck) |
| 4000 ms | ring hidden, list updated | error shown, **ring still visible at 100%** |

The arc colour `#e5e7eb` on white has a contrast of **1.24:1**, and there is no track behind it.

```markdown
Route: review; references: rejection, loading, states (states not opened: error state judged from rejection card NMU-013)
Classification: not settled — ESCALATE (see below)
Baseline before: typecheck n/a; tests none; lint none; gaps register absent; measures above (headless Chrome, lab)
Baseline after: unchanged (audit only); worsened: no
Findings:
- app.html:27 — NMU-010 — P0 — at start the arc has length 0 and colour #e5e7eb at 1.24:1 with no track, so nothing shows while loading — start at a minimum segment of about 15%, use the accent #1d4ed8 (6.7:1) for the arc, add a visible track, stroke about 3 px at about 20 px in a reserved slot
- app.html:76-80 — NMU-011 — P0 — the linear 5% per 100 ms ramp reaches 100% at 2.0 s but data arrives at 3.5 s, so it shows a fake 100% that stays stuck for 1.5 s, and the screen reader is also told 100% — use the capped ramp 8 + 82·(1−e^(−t/4)), cap it at 90%, go to 100% only when loading really ends, hold about 380 ms, then fade
- app.html:83 — NMU-011 — P0 — when loading fails, the ring stays visible at 100% next to the error message — on failure, hide the ring immediately (ring.style.visibility = 'hidden' in catch)
- app.html:76 — NMU-039 — P1 — there is no prefers-reduced-motion handling, so the ramp still animates for users who asked for less motion — with reduced motion, show a static indicator and keep the state in aria
Hypotheses:
- app.html:73 — NMU-025 — hypothesis — clicking Retry hides the error paragraph that contains the focused button, so keyboard focus probably falls back to <body> — missing evidence: real Tab/Enter sequence — settling test: focus Retry, press Enter, check document.activeElement
- app.html:26 — NMU-010 — hypothesis — a 16 px ring may not be visible enough on a phone even after the fixes — missing evidence: phone render — settling test: phone retest at arm's length
Waivers: 0
Not reviewed: phone/installed app: no device; dark theme: none defined; real API timings: stand-in only; screen-reader output: aria values read from DOM, not announced; contrast of the list and header text outside the indicator: out of scope
Human retest: on a phone and on desktop, load the page: the ring must show a visible accent segment from the first frame, never reach 100% before the list updates, then fade out. Turn on airplane mode and reload: the ring must disappear as soon as "Could not refresh reports" appears. Turn on Reduce Motion in OS settings and reload: there must be no animated ramp.
```

**Decision needed (classification):** it isn't settled whether this screen must work fully on mobile (class A), mainly be read on mobile (B) or is meant for desktop (C). I recommend class B, read on mobile, because it's a list of reports with a refresh. In that case the loading guidance prefers a thin line of about 2.5 px along the bottom edge of the header on mobile, since a small ring is easy to miss there. The ring would stay only on desktop.

What works already: the saved reports stay on screen while the refresh runs, and the slot is kept with `visibility`, so nothing moves around. The error message passes NMU-013: it explains what happened, keeps the data and offers Retry. The Retry button is 44 px tall, its text contrast is 6.7:1, and its focus ring uses the same colour.

If you want, I can fix these, then check the result again in the browser and report the same measurements.
`````
