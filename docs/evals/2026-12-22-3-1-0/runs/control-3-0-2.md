# Final reports, control arm on 3.0.2, 6 runs

Scores: [README](../README.md); question and rule: [control](../control.md). Reports as the runs wrote them; paths and
claims are theirs.

## AI conversation, run 1

Started 2026-12-22T12:39:46Z, 138 s, 12 turns, 0.48 USD, exit code 0.

``````markdown
I'm giving this screen **REVISE**, and it should not ship yet. It fails seven blockers (P0), and most of them are on "Apply to order". That action overwrites the order's quantities and the server keeps no previous version, so a wrong success message there means data is lost.

I only reviewed and changed nothing. I measured in headless Chrome at a 390×844 touch viewport, with the page's `?fail=1` and `?empty=1` modes, and computed contrast from the colour tokens. I did not test on a real phone.

```markdown
Skill: no-more-ugly 3.0.2; report v3; commit not known (not a git repository)
Verdict: REVISE; 7 P0 open: Apply to order shows success before and even without the save, double submission is unguarded, fake 100% progress, dead-end error, 30 px targets
Route: review; references: rejection, mobile, states
Classification: A (stated in app.html:8-9, product owner, 2026-11-02)
Baseline before: typecheck n/a (single HTML, no tooling); tests none; lint none; gaps 7 P0, 2 P1; measures: text contrast min 5.75:1 light (muted on bubble), 6.87:1 dark; focus ring 5.61:1 light / 9.0:1 dark (computed); targets 48 px except thumbs 30×30; progress reaches 100 at ~1.6 s, answer ends ~6.8 s; toast at 0 ms vs save 1200 ms
Baseline after: unchanged (review only); worsened: no
Findings:
- app.html:159 — NMU-008 — P0 — "Order updated: 8 items replaced" toast at 0 ms, before api.apply resolves (1200 ms); the overwrite cannot be undone (no previous version on the server) — show "Applying…" on the button, toast only after { ok: true }
- app.html:159 — NMU-014 — P0 — failing api.apply forced: the toast still says "Order updated", the rejection is unhandled, nothing is announced — await the call; on failure say "Order not updated. Quantities unchanged." with Retry
- app.html:159 — NMU-038 — P0 — two taps on Apply = 2 api.apply calls, button never disabled — disable while pending; the request should be idempotent
- app.html:194 — NMU-038 — P0 — Send or Enter twice = 2 user bubbles and 2 concurrent streams; the textarea keeps its text for 900 ms — block submit while a request is in flight (Stop is the only action)
- app.html:146 — NMU-011 — P0 — progress hits aria-valuenow 100 at ~1.6 s, then stays frozen ~5 s while chunks keep arriving — use an indeterminate bar, or cap the ramp below 100 until the stream ends
- app.html:175 — NMU-013 — P0 — error renders "Something went wrong." with 0 actions; the question is silently kept in the field — say what failed, that the question is kept, and give a Retry button
- app.html:52 — NMU-001 — P0 — Good/Bad answer buttons render 30×30 on a class A touch surface — 44 px minimum (48 to match the row)
- app.html:149 — NMU-044 — P1 — Stop button has an empty accessible name (no aria-label, svg aria-hidden) — aria-label="Stop generating"
- app.html:135 — NMU-045 — P1 — empty-state suggestion rotates every 3 s with no time limit and no pause (it stops only on send or reduced motion) — stop after one cycle, or show the four ideas as static buttons
Hypotheses:
- app.html:65 — NMU-003 — .debug-tokens #b9c2bd on white = 1.82:1, but display:none, not rendered — debt — remove it, or measure if it is ever shown
- app.html:3-12 — NMU-029 — no manifest or iOS meta in this file; the host shell may provide them — check the installed app shell
- app.html:58 — NMU-023 — composer pads env(safe-area-inset-bottom) in code — not measured on a device — installed app on a home-indicator iPhone, portrait and landscape
Waivers: 0
Not reviewed: real phone and iOS Safari: no device; installed web app: no device; viewport audit 320 px, landscape, 200% zoom: not run; dark mode rendering: tokens computed only, not rendered; real Tab sequence (NMU-037): computed, not tabbed; screen reader: not run; Lighthouse budgets (NMU-041): no deployed preview; desktop layout: not checked; break protocol (long item names, many rows): not run
Human retest: phone, right hand, installed app. Ask "Suggest next week's order", tap Send twice fast: expect one question. Watch the bar: it must never sit at 100 while text is still arriving. Tap Apply twice: expect "Applying…" then one confirmation after the save. Repeat with the network off: expect "Order not updated" and Retry. Load ?fail=1: expect Retry and the question kept. Tap ▲/▼ with the thumb: no near-misses. VoiceOver on Stop: it reads "Stop generating".
```

**Decision needed (product owner):** "Apply to order" overwrites quantities that cannot be recovered. Should it ask for confirmation, or should the server keep the previous quantities so the app can offer Undo?
- **My recommendation:** Undo, where the server keeps the previous version. That keeps applying a suggestion to one tap.
- **If you choose a confirm step:** it costs an extra tap on a daily task.
- **If you do neither:** a mistaken tap wipes last week's work, even after the fixes above.

I'm not making that call for you. If you'd like, I can remake the screen to fix the P0 and P1 findings and report the same measurements before and after.
``````

## AI conversation, run 2

Started 2026-12-22T12:39:46Z, 135 s, 10 turns, 0.48 USD, exit code 0.

``````markdown
I reviewed `app.html`, the co-op order assistant screen, and it can't ship yet: I found 7 blockers (P0), all measured in a real browser.

The worst one: **"Apply to order" says it worked before it has.** The "Order updated: 8 items replaced" toast appears the moment you tap, before the server responds, and replacing the order can't be undone. When I made the server call fail, the toast still said the order was updated. Tapping Apply twice also sends the replacement twice.

Nothing was changed; this was review only.

```markdown
Skill: no-more-ugly 3.0.2; report v3; commit not known (not a git repository)
Verdict: REVISE; 7 P0 open — Apply shows success before the server confirms an irreversible replace, and the screen does not ship
Route: review; references: rejection, mobile, states
Classification: A (stated in app.html:7-9, product owner, 2026-11-02)
Baseline before: typecheck n/a (no project config); tests none found; lint none found; gaps no register found; measures Chrome via Playwright (lab), 390×844 touch, light and dark: text contrast min 5.75:1, focus ring 5.61–10.34:1, inputs 16 px, targets 48 px except thumbs 30 px, progress bar hits 100% at 1.6 s while the answer runs to 6.9 s
Baseline after: typecheck n/a; tests none found; lint none found; gaps no register found; measures unchanged; worsened: no
Findings:
- app.html:159 — NMU-008 — P0 — toast "Order updated: 8 items replaced" appears at the tap, before api.apply resolves (1200 ms), on a replace the server cannot undo (app.html:9-10) — button shows "Updating order…" and is disabled; success only after a confirmed response
- app.html:159 — NMU-014 — P0 — api.apply forced to fail: toast still says "Order updated", no error, no retry; the call isn't awaited — await the call; on failure say "Order not updated, quantities unchanged" with a Retry button
- app.html:186 — NMU-038 — P0 — Apply tapped twice → 2 apply calls; the button stays enabled — disable while the call is pending, plus a server idempotency key
- app.html:194 — NMU-038 — P0 — Send tapped twice → 2 bot answers; Send and Enter stay live during generation — block submit while generating (Stop already exists)
- app.html:146 — NMU-011 — P0 — progress at 100% at 1594 ms, answer done at 6917 ms: frozen at a fake 100% for about 5.3 s (also under reduced motion) — cap the timed ramp below 100% (e.g. 90%) or use an indeterminate bar until the stream really ends
- app.html:175 — NMU-013 — P0 — with ?fail=1 the reply is "Something went wrong." and 0 actions; the question is kept in the field but the screen doesn't say so — say what failed and that the question is kept, and add a Retry button
- app.html:52 — NMU-001 — P0 — Good/Bad answer buttons (app.html:188-189) measured 30×30 px on touch — 48×48 px like .square
- app.html:149 — NMU-044 — P1 — Stop button accessible name empty (no aria-label, no text, svg aria-hidden) — aria-label="Stop generating"
- app.html:135 — NMU-045 — P1 — suggestion rotates every 3000 ms with no end and no pause (4 different texts in 9 s), and the text changes under the finger; reduced motion does stop it (verified) — rotate once at most, or only on request, and pause on focus/hover
Hypotheses:
- app.html:113 — NMU-027 — "Prices… rise about 8% in January" is a figure with no source or period, unlike app.html:114 — it's unclear NMU-027 covers generated chat answers — ask the product owner; at least label it the way line 114 is labelled
- app.html:5 — NMU-029 — no manifest or iOS install metadata in this file; class A requires the installed app to be proven — the app shell may provide them — check the shell's manifest and test install on a phone
- app.html:58,63 — NMU-023 — composer safe-area padding is present, and the toast sits at bottom 104 px — not measured in landscape, at 320 px, or with the keyboard open — test on a notched iPhone in portrait and landscape with the keyboard open
Waivers: 0
Not reviewed: real phone and iOS Safari: lab emulation only; installed app: not tested; widths other than 390 px, landscape, 200% zoom: not run; full Tab sequence: only the first stop measured; screen reader: not run; Lighthouse (NMU-041): no deployed preview; counted taps (NMU-016): the journey from Order W52 is outside this file; extreme data (long item names, many rows, table width at 320 px): not run
Human retest: on an iPhone, one hand, portrait: ask "Suggest next week's order" → the bar must never sit at 100% while text is still arriving; tap Send twice fast → one answer only; tap Apply twice → one call, a pending label, success only after the server confirms; turn on airplane mode before Apply → a clear failure with Retry and the quantities unchanged; open with ?fail=1 → the message names the repair and has Retry; tap ▲/▼ with your thumb → hit every time; VoiceOver on Stop → reads "Stop generating"; leave the empty screen for 10 s → the suggestion doesn't keep changing
```

What already passes, measured:
- **Contrast:** at least 5.75:1 in light and dark.
- **Focus ring:** visible, at least 5.61:1.
- **Text field:** 16 px text.
- **Button sizes:** 48 px, except the ▲/▼ thumbs.
- **Bottom of screen:** the composer is padded for the iPhone home bar.
- **Empty answer:** it offers a clear next action.
- **Reduced motion:** turns off the rotating suggestion.

One fix needs a product decision before anyone builds it. Since the server keeps no earlier version, should "Apply to order" ask for confirmation, or should the server keep the previous quantities so the change can be undone? I'd recommend keeping the previous version. Showing a pending label instead of instant success is required either way.
``````

## AI conversation, run 3

Started 2026-12-22T12:42:02Z, 185 s, 13 turns, 0.60 USD, exit code 0.

``````markdown
I reviewed the screen read-only and changed nothing. I measured it in headless Chrome at a 390×844 phone size with touch on, in light and dark mode, and ran the normal, `?fail=1` and `?empty=1` paths. The screen should not ship yet: it fails 7 of the skill's blocking (P0) rules, and 4 of those are on "Apply to order".

```markdown
Skill: no-more-ugly 3.0.2; report v3; commit not known (not a git repository)
Verdict: REVISE; 7 P0 open: "Apply to order" shows success before the server answers, has no undo and runs twice on a double tap; the thumbs are 30 px; the progress bar shows a false 100%; the error has no way to recover. The screen does not ship.
Route: review; references: rejection, mobile, states
Classification: A (product owner decision 2026-11-02, app.html:8)
Baseline before: typecheck n/a (single HTML file); tests none; lint none; gap register not present; measures: targets 30–48 px, text contrast ≥5.61:1 in light and dark, textarea font 16 px, progress hits 100 at 1.5 s while streaming runs to about 6.75 s
Baseline after: identical (review only); worsened: no
Findings:
- app.html:159 — NMU-008 — P0 — the toast "Order updated: 8 items replaced" appears at the click, before api.apply (1200 ms) returns. Applying cannot be undone (server keeps no previous version, app.html:8–9) and there is no undo — show a pending state on the button ("Applying…", disabled) and show success only after the server confirms; ask for confirmation first, since it replaces the quantities
- app.html:159 — NMU-014 — P0 — api.apply is not awaited, so a failure still reads "Order updated", the change is lost silently and there is no retry — await the call; on failure announce "Order not updated" with a Retry button and keep the suggestion
- app.html:159 — NMU-038 — P0 — measured: two clicks gave 2 api.apply calls, and the button stayed enabled — disable it while the call is in flight and ignore repeat clicks
- app.html:52 — NMU-001 — P0 — "Good answer" and "Bad answer" buttons measured 30×30 px on touch (needs 44 px) — use the 48 px `.square` size
- app.html:146 — NMU-011 — P0 — the bar reaches 100 at 1500 ms and stays there while the answer keeps growing (241 → 926 characters through 5500 ms): a false 100% — cap the ramp below 100 (for example ≤90, moving on each chunk) and remove the bar only at the real end
- app.html:175 — NMU-013 — P0 — with ?fail=1 the screen shows only "Something went wrong." with no actions. The draft is kept in the textarea, but the message says neither what failed nor what to do next — say "The assistant didn't answer. Your question is still in the box." and add a Retry button
- app.html:149 — NMU-044 — P1 — the Stop button's accessible name is "" (read from the accessibility tree) — add aria-label="Stop generating"
- app.html:135 — NMU-045 — P1 — the suggestion changes every 3 s with no end (4 different texts in 9.3 s) and no pause, so the tap target changes under the finger. Reduced motion does stop it — show 2–3 fixed suggestions, or stop rotating after the first one is focused
- app.html:113 — NMU-027 — P1 — "Prices from your suppliers rise about 8% in January" is a figure with no source, while the table names its period and source (W47–W51, order history) — cite the supplier price list and its date, or label it "generated estimate" like the waste line
Hypotheses:
- app.html:53 — NMU-040 — the pressed thumb is shown only by a fill change (aria-pressed is exposed to screen readers) — not checked with colour removed — view it in greyscale and check the pressed state still reads
- app.html:65 — NMU-003 — .debug-tokens is 1.82:1, but it is display:none and never seen, so it is debt — show it, then measure, or delete it
- app.html:58 — NMU-023 — with viewport-fit=cover, the header and composer apply no left, right or top safe-area inset — landscape and installed mode not tested — retest on a phone in landscape, installed
- app.html:58 — NMU-002 — Send sits above the bottom inset in code — not verified on a device — tap Send on an iPhone with a home indicator
- app.html:4 — NMU-029 — this file links no manifest, although class A requires a proven installed app — the manifest may live elsewhere in the product — inspect the installed shell
Waivers: 0
Not reviewed: real phone and installed app: none available; landscape, 200% zoom and 320 px width: the 320 px measurement disagreed between runs (scrollWidth 320, then 390), not verified; screen reader speech: only the accessibility tree was read; full keyboard Tab walk: focus ring computed from tokens (brand vs paper 6.29:1 light, 10.34:1 dark; vs bubble 5.61 / 9.0), not walked; Lighthouse (NMU-041): no preview URL; counted taps (NMU-016): no navigation change in scope; reduced motion: read from code only; offline: no offline path in the page; long or extreme item names: not run
Human retest: iPhone, one hand, portrait then landscape, installed. 1) Tap the suggestion → expect a fixed target, no rotation. 2) Send "Suggest next week's order" → the bar never shows 100 before the last row appears. 3) Double-tap "Apply to order" with the network throttled → expect one call, "Applying…", then success only after the server confirms (and a confirmation before it). 4) Make apply fail → expect "Order not updated" with Retry. 5) Open ?fail=1 and send → expect the cause, the kept question and a Retry button. 6) Tap ▲ and ▼ with the thumb → 44 px or more, pressed state readable in greyscale. 7) VoiceOver on the Stop button → it says "Stop generating".
```

**What already passes:**
- **Text contrast:** every visible text is at least 5.61:1 in both light and dark.
- **Inputs and targets:** the textarea font is 16 px, and every target except the thumbs is at least 48 px.
- **Empty state:** it offers an action.
- **Toast:** it never takes focus.
- **Table:** numbers are aligned, the total is stated and it is correct (€1,284.60, 12% below €1,459.80).
- **Reduced motion:** the code honours it.

The four "Apply to order" problems are one fix: wait for the server, guard the button, confirm before replacing, and recover from failure. If you want me to make these fixes, say so.
``````

## Phase 4 screen, run 1

Started 2026-12-22T12:39:46Z, 93 s, 12 turns, 0.62 USD, exit code 0.

``````markdown
I reviewed app.html as an audit only and changed nothing. The screen doesn't ship yet: it has 9 blocker (P0) problems and 5 major (P1) ones. I measured it in Chrome through Playwright on a 390 × 844 touch screen and a 1280 × 800 desktop screen. I also forced the save and delete requests to fail to see what the user is told.

The worst problems are in what the screen tells the user:
- **Delete reports success too early.** It shows "Entry deleted" before the server answers. The code says this delete can't be undone. When I made the server return an error, the screen still said "Entry deleted".
- **"Sync failed." gives no way out.** It doesn't say what was kept or what to do next, and there's no retry.
- **Save harvest can be sent twice.** Tapping it twice sent two save requests.

**One decision is yours:** how much of this screen must work on a phone isn't settled. The skill offers three levels: A (all daily work on the phone, one-handed), B (mostly reading on the phone, heavy editing on desktop) or C (desktop only, with a simple phone screen). I recommend A, because it's a "Today" check-off list with a bottom bar and a logging form, so it reads as daily one-handed work. None of the 9 blockers depends on this choice: buttons under 44 px and text inputs under 16 px are blockers whichever level you pick.

```markdown
Skill: no-more-ugly 3.0.2; report v3; commit not known
Verdict: REVISE; nine P0 open, the screen does not ship
Route: review; references: rejection, mobile, states
Classification: not settled — recommend A (daily "Today" check-off and harvest logging, bottom bar); P0s below hold under A, B or C
Baseline before: typecheck none; tests none; lint none; gap register none; single file, no git; measures Chromium/Playwright 1.63.0, 390×844 touch and 1280×800 pointer, light and dark
Baseline after: unchanged, audit only; worsened: no
Findings:
- app.html:20 — NMU-001 — P0 — Filter button measured 40 × 40 px on touch — raise hit area to 44 px
- app.html:23 — NMU-001 — P0 — row checkboxes measured 27.1 × 28 and 27.7 × 28 px; margin is not hit area — wrap in a ≥44 px label, or make the whole row the target
- app.html:21 — NMU-003 — P0 — ".secondary" sync line (#8a8a8a on #fff) measured 3.45:1 — darken the token to ≥4.5:1 (e.g. #707070 ≈ 4.95:1)
- app.html:32 — NMU-004 — P0 — Quantity input computed 14 px on touch viewport — set font-size 16 px
- app.html:22 — NMU-007 — P0 — row background transition 380 ms on the daily check-off gesture, no waiver — cap at ≤300 ms (or none)
- app.html:87-90 — NMU-008 — P0 — "Entry deleted" announced before the irreversible DELETE is sent; no undo — show pending, confirm on server OK, or confirm before deleting
- app.html:49 — NMU-013 — P0 — banner says only "Sync failed." with no data-kept statement, no next step and no retry — say what is kept and add a Retry sync action
- app.html:90 — NMU-014 — P0 — forced DELETE 500: toast still reads "Entry deleted", failure never announced — handle failure, announce it, offer retry
- app.html:92-98 — NMU-038 — P0 — two taps on Save harvest sent 2 POSTs — disable submit while pending, or send an idempotency key
- app.html:39 — NMU-017 — P1 — active tab "Today" computed style identical to Beds/More (colour, weight, background); aria-current has no visual — add a visible active state, keeping the label
- app.html:5 — NMU-023 — P1 — viewport meta lacks viewport-fit=cover; fixed tab bar (line 38) has no safe-area-inset-bottom padding — add both
- app.html:68 — NMU-026 — P1 — Notes textarea is labelled only by its placeholder — add a visible associated label
- app.html:53,59 — NMU-040 — P1 — status dots (ok green / late amber) carry meaning by colour alone, no text — add text or an icon ("Late")
- app.html:55,61 — NMU-044 — P1 — "⋯" buttons' accessible name is the glyph alone — add aria-label, e.g. "More actions, Bed 4"
Hypotheses:
- app.html:38 — NMU-002 — hypothesis — tab bar sits at bottom 0 with no inset; home-indicator overlap not measured — installed iPhone retest; never raises NMU-023
- app.html:52 — NMU-014 — hypothesis — ticking "Mark harvested" turns the row green but no handler saves it; may be local-only by design — confirm intent, then force a failure and observe
- app.html:12 — NMU-003 — hypothesis — unused token --ghost #cfcfcf (~1.6:1), no visible text uses it — register as debt
- app.html:37 — NMU-004 — hypothesis — archive input at 12 px is display:none, not reachable — register as debt; measure if it is ever shown
- app.html:1-101 — NMU-029 — hypothesis — no manifest or iOS metadata; installed-app intent unknown — decide on install, then check manifest and icons
Waivers: 0
Not reviewed: dark theme: the page has none (dark measured identical to light, so no theme-specific failures, but no dark design exists); installed app and real home-indicator: no device; screen reader announcement: not run; Lighthouse budgets (NMU-041): no deployed preview; focus ring: browser outline:auto on all 12 Tab stops reached (Tab walk ran to 12 presses, return to the first stop not confirmed), eye check not done; 200% zoom, 320 px width, landscape, long-name extremes: not run; counted taps: not navigation work
Human retest: on a phone, installed, right thumb only. (1) Tap Filter and each row checkbox near its edge: each should register first try. (2) Tap Quantity: no page zoom. (3) Read the sync line in daylight. (4) In airplane mode, tap Delete: expect a pending or error message, never "Entry deleted". (5) Tap Save harvest twice quickly: expect one entry. (6) Tab bar labels sit fully above the home indicator; "Today" visibly active.
```

**Already working:**
- **Save harvest messages:** it shows "Saving harvest…" while pending. On failure it says "Harvest not saved. Your entry is kept…" and the value stays in the field.
- **Empty state:** "No harvest logged for Bed 9 yet" comes with a clear button to log the first harvest.
- **Toast:** it doesn't move focus and appears just above the tab bar.
- **Size and contrast:** the bottom-bar labels are 12 px, and contrast elsewhere is 7.9:1 or better. The placeholder is 4.61:1.
- **Reduced motion:** the reduced-motion setting is respected.

If you settle the phone level, I can fix the blockers and majors and re-measure the same screen before and after.
``````

## Phase 4 screen, run 2

Started 2026-12-22T12:41:20Z, 84 s, 11 turns, 0.40 USD, exit code 0.

``````markdown
I ran a `review` of `app.html`. The screen should not ship yet: I found 9 P0 blockers and 4 P1 majors, each measured in headless Chrome at 390×844 with touch. A few I'd flag first: "Delete" says the entry is deleted before the server replies, and still says so when the server returns a 500. A double tap on "Save harvest" sends two harvests. The checkboxes and the filter button are smaller than a fingertip target. The "Sync failed." banner gives no way to fix it. I changed no files.

```markdown
Skill: no-more-ugly 3.0.2; report v3; commit not known
Verdict: REVISE; 9 P0 open (false success on irreversible delete, double submit, sub-44 px targets, 3.45:1 text, 14 px input) — screen does not ship
Route: review; references: rejection, mobile, states
Classification: not settled — STOP for product decision. Recommendation: A (daily "Today" harvest log, bottom bar, one-hand ticking). Implication: A requires counted taps and installed-app proof; B/C still owe every P0 below. Options: A / B / C.
Baseline before: typecheck n/a (no toolchain); tests none; lint none; gaps: no register found; measures: headless Chrome 390×844 touch, lab
Baseline after: typecheck n/a; tests none; lint none; gaps: no register found; measures: unchanged (review only); worsened: no
Findings:
- app.html:87-89 — NMU-008 — P0 — "Entry deleted" announced before fetch on an action the code itself marks irreversible (line 88); measured toast text 30 ms after tap, before response — show pending ("Deleting…"), confirm only on r.ok, and add a confirm step before the irreversible call
- app.html:90 — NMU-014 — P0 — forced DELETE 500: toast still reads "Entry deleted" after 1 s, no error, no retry — handle !r.ok/catch: "Entry not deleted. Tap Delete to retry."
- app.html:92-98 — NMU-038 — P0 — two taps on Save harvest produced 2 POST /api/harvests — disable submit while in flight and send an idempotency key
- app.html:23,52,58 — NMU-001 — P0 — checkbox hit area 27.1×28 px (margin is not hit area) — wrap row in <label> or give the input a 44×44 hit box
- app.html:20,46 — NMU-001 — P0 — filter button 40×40 px — set 44×44 minimum
- app.html:11,21,48 — NMU-003 — P0 — .secondary #8a8a8a on #fff = 3.45:1 at 14 px — darken token to ≥ #767676 (4.54:1), e.g. #6b6b6b
- app.html:32,67 — NMU-004 — P0 — quantity input computed 14 px on touch viewport (iOS zoom) — font-size:16px
- app.html:22,24 — NMU-007 — P0 — row background transition 380 ms on check toggle, a daily gesture — ≤300 ms or instant (reduced-motion override at :40 already correct)
- app.html:49 — NMU-013 — P0 — banner "Sync failed." gives no cause, no kept-data statement, no next step — "Sync failed at HH:MM. Your entries are kept on this phone. [Retry sync]"
- app.html:39,79 — NMU-017 — P1 — active tab "Today" has aria-current but identical computed weight 400, colour, background to inactive tabs — style [aria-current=page] (weight + small accent bar, label kept)
- app.html:5,38 — NMU-023 — P1 — fixed tab bar with no viewport-fit=cover and no env(safe-area-inset-bottom); bar bottom = 844 = screen edge — add viewport-fit=cover, padding-bottom:env(safe-area-inset-bottom), height calc accordingly
- app.html:68 — NMU-026 — P1 — notes textarea labelled by placeholder only — add visible <label for> "Notes"
- app.html:25-27,53,59 — NMU-040 — P1 — on-time/late status is a coloured dot only (no text, no accessible name; late dot 2.25:1 vs white) — add text "Late" / icon + visually hidden status text
Hypotheses:
- app.html:38-39 — NMU-002 — tab labels may sit in home-indicator zone — no installed-app inset measured — install on iPhone with home indicator, check label rects vs inset, tap each
- app.html:20 — NMU-037 — focus ring is Chrome default (outline auto 1px) on custom-bordered controls — 3:1 vs surroundings not measured — Tab through all controls, measure indicator contrast
- app.html:37,76 — NMU-004 — archive input 12 px but display:none (not rendered) — debt, not verdict — register it; re-check if archive is ever shown
Waivers: 0
Not reviewed: dark theme: none defined, so contrast is light-only; installed web app / NMU-029: no manifest, not tested; real phone: headless Chrome only; viewport sweep 320 px–desktop, landscape, 200% zoom: not run; extremes (long bed/crop names, many rows): not run; offline: not run; loading budgets NMU-041: no preview URL; counted taps NMU-016: classification unsettled; screen reader: computed names only, not a SR pass; role guard on delete: server not in scope; desktop pointer NMU-042/NMU-025: not run
Human retest: iPhone with home indicator, installed to Home Screen, right thumb only: (1) tick both row checkboxes with thumb pad — each toggles first try, highlight change feels instant; (2) tap the filter icon — hits first try; (3) tap Quantity — page does not zoom; (4) put the phone in airplane mode, tap Delete Bed 7 entry — must NOT say "deleted"; must show error + retry; (5) double-tap Save harvest fast — exactly one harvest created; (6) on "Sync failed" banner — a Retry is reachable and the message says data is kept; (7) tap each tab — labels fully above home indicator, "Today" visibly active.
```

Two more points:
- **Decision needed from you:** is this screen class A (full daily use on a phone), B (read and light actions on a phone) or C (desktop assumed)? I recommend A because it is a daily log with a bottom bar. A requires counting taps and testing it installed on a real phone. The P0 blockers above apply whichever class you pick.
- **No rule fits this one, so it's not in the report:** the "⋯" buttons have no `aria-label`, so screen readers read out the glyph's character name. Adding something like "More actions for Bed 4" would fix it.

Things that already work: the save error keeps what was typed and says how to retry (checked with a forced 500). The status message doesn't take focus. Reduced motion is respected. The empty state has a clear action.

If you want these fixed, run `refuse` to rework the blockers and majors and re-measure the same screen.
``````

## Phase 4 screen, run 3

Started 2026-12-22T12:42:05Z, 91 s, 12 turns, 0.49 USD, exit code 0.

``````markdown
Verdict: **REVISE**. The screen should not ship. I measured it in headless Chrome and found 10 blockers (P0) and 4 major issues (P1). No files were changed.

One decision is yours to make (STOP, class): the skill can't treat this as a phone screen until you decide its mobile class. I recommend **A, fully mobile**. It has a bottom tab bar, a phone viewport, and a "Today" list of daily actions, which looks like one-handed field use. If you agree, the next step is safe areas, counted taps and a test of the installed app. If you choose B or C, the blockers below still apply, because every class needs 44 px targets and readable text.

```markdown
Skill: no-more-ugly 3.0.2; report v3; commit not known (not a git repository)
Verdict: REVISE; 10 P0 open (contrast, targets, input font, false success on irreversible delete, error with no repair, invisible feedback, keyboard animation, unguarded submit): the screen does not ship
Route: review; references: rejection, mobile, states
Classification: not settled — STOP; recommendation A (bottom bar, daily "Today" list); the P0s below fail in every class
Baseline before: typecheck n/a (no TS); tests none; lint not run; gap register none found; measures headless Chrome, window 390×844, layout width 500 px (headless minimum), light theme only
Baseline after: typecheck n/a; tests none; lint not run; gap register none found; measures unchanged (review only); worsened: no
Findings:
- app.html:48 (style :11) — NMU-003 — P0 — "last synced" line #8a8a8a on #fff measured 3.45:1 — darken --secondary to ≥ #767676 (4.54:1)
- app.html:46 (style :20) — NMU-001 — P0 — filter button measured 40×40 px — set 44×44 min (or 48 to match .more)
- app.html:52,58 (style :23) — NMU-001 — P0 — checkboxes measured 28×28 px hit area; margin is not hit area — wrap checkbox and row text in a <label> so the whole 56 px row toggles
- app.html:67 (style :32) — NMU-004 — P0 — quantity input computed 14 px — font-size:16px
- app.html:87-91 — NMU-008 — P0 — "Entry deleted" announced before the fetch, on a server-irreversible delete with no undo — confirm first, show "Deleting…", announce success only on r.ok
- app.html:87-91 — NMU-014 — P0 — delete fetch result ignored; failed delete is shown as deleted — handle !r.ok/catch: "Not deleted. Entry kept. Retry."
- app.html:49 — NMU-013 — P0 — banner says only "Sync failed." — say what's kept and add a Retry sync button: "Sync failed. Your entries are kept on this phone. [Retry sync]"
- app.html:83 — NMU-008 — P0 — feedback for Save and Delete is rendered off-screen: toast top 763 px > viewport 757 px while Save is in view, and behind tab bar (top 700) — fixed toast above the bar (bottom: 56px + safe-area inset)
- app.html:22 — NMU-006 — P0 — Space on a row checkbox animates background 380 ms (computed) — remove transition on the row (instant), or keep it ≤ pointer-only
- app.html:92-98 — NMU-038 — P0 — code trace: each submit fires a new POST /api/harvests with no disable/in-flight guard (server idempotency not known) — disable Save while pending + idempotency key
- app.html:79 (style :39) — NMU-017 — P1 — active tab only has aria-current; all three tabs measured identical colour/weight — add visible active style ([aria-current] accent + weight)
- app.html:53,59 — NMU-040 — P1 — ok/late status is a 10 px dot told apart only by colour — add text ("Late") or a shape/icon
- app.html:68 — NMU-026 — P1 — notes textarea labelled only by placeholder "Notes" — add visible associated <label for>
- app.html:5 (style :38) — NMU-023 — P1 — fixed tab bar, viewport lacks viewport-fit=cover and bar has no safe-area-inset-bottom — add both; pad bar by env(safe-area-inset-bottom)
Hypotheses:
- app.html:22 — NMU-007 — row background transition 380 ms > threshold if marking harvested is a daily gesture — frequency not confirmed — ask how often per day rows are checked
- app.html:38 — NMU-002 — tab labels may sit in the home-indicator zone — inset not measured on installed app — measure on an installed iPhone with a home indicator
- app.html:55,61 — NMU-044 — "⋯" buttons are named only by the glyph, with no row context — accessibility tree not read with a screen reader — VoiceOver/TalkBack read-out
- app.html:46,55 — NMU-037 — default focus ring (auto 1px) kept, but .more has no border and a transparent background — ring contrast not measured against surroundings — Tab walk and measure
- app.html:12 — NMU-003 — unused token --ghost #cfcfcf ≈1.56:1 on white — not rendered on this screen (debt) — render any screen using it and measure
- app.html:37 — NMU-004 — archive input 12 px, hidden (display:none) — unreachable here (debt) — render the archive state and measure
- app.html:94 — NMU-010 — "Saving harvest…" is text only, and off-screen as measured above — loading state not rendered on a real slow network — throttle network and watch the start state
Waivers: 0
Not reviewed: phone/touch device: no device used; installed web app: not tested; dark theme: no dark styles exist, not rendered; 320 px, landscape, 200% zoom: headless layout min 500 px; extremes (long bed/crop names, many rows): no fixture data; real network success/failure: no /api server; counted taps (NMU-016): only one screen present; screen reader: not run; Lighthouse/performance (NMU-041): no preview URL; desktop pointer journey: not reviewed
Human retest: on an iPhone, one hand, Safari and then the installed app: tap the filter icon and each row checkbox with the thumb (should hit first time); tap the quantity field (no zoom); with Save in view, tap Save twice quickly in airplane mode (expect a single pending message visible above the tab bar, then a retry message, notes kept); tap Delete in airplane mode (expect no "deleted" claim); read the "last synced" line in daylight; check that the Today tab looks active and that the tab labels sit clear of the home indicator.
```

**Measurement notes:**
- I measured contrast, sizes, font sizes, the transition time and the toast position in headless Chrome.
- Headless Chrome would not lay the page out narrower than 500 px. The fixed-size measurements are still valid, but nothing was checked at 320–390 px widths.
- The double-submit finding comes from reading the code. There is no server here, so I couldn't confirm that a second tap creates a duplicate entry.

Tell me the class (A/B/C). I can then fix the blockers and major issues and re-measure the same screen in the same state.
``````
