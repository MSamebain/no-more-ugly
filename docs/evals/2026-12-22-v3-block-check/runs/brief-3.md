# v3 block check, brief 3: Ship, three final reports verbatim

Each final report as the run returned it, nothing corrected.

## Run 1

`````text
I can't call this screen ready to release. Submitting the form saves nothing: a 600 ms timer pretends to save, then shows "Visit planned for … It is on Today's rounds." (`app.html:99-104`). A field worker would think the visit is booked when it isn't. That needs a decision from you, so I haven't guessed at it.

I fixed one other blocker: the error text red was too faint to read easily (2.99:1 contrast against white, minimum is 4.5:1). I changed it to `#b91c1c` (6.47:1).

**Decision needed: how does a visit actually get saved?**
- **My recommendation:** point the form at the real endpoint. Show "Planning…" until the server confirms, and only then show "Visit planned". If the save fails, keep what the user typed and offer "Try again".
- **What that changes:** I need the endpoint URL, the field names it expects, and the error messages it can return. I also need to know whether a retry could create the same visit twice.
- **Options:** (a) you give me the API details and I wire it up; (b) ship it explicitly as a demo, with the success message reworded so it doesn't claim the visit was saved; (c) hold the release.

Two smaller points I haven't counted as defects:
- The three days in the Day list are typed in by hand (23 to 25 December), so they'll be out of date after Friday.
- "Today" is highlighted in the bottom bar on this screen. That matches the "← Today" back link, so it's probably intended.

```markdown
Skill: no-more-ugly 3.0.2; report v3; commit not known (not a git repository)
Verdict: ESCALATE; submission fakes success with no save (open P0 NMU-008), so the screen does not ship until the save backend is decided
Route: prove; references: delivery checklist, rejection, mobile
Classification: A fully mobile (product decision recorded 2026-11-02 in app.html:8-10); browser-only, no installed app
Baseline before: typecheck n/a; tests none; lint none; gaps register none in repo; measures: targets 48–96 px tall, inputs 16 px, error text 2.99:1, ink 17.79:1, muted 7.56:1, accent 6.70:1, field border 4.83:1
Baseline after: typecheck n/a; tests none; lint none; gaps 1 open (NMU-008); measures: same, error text 6.47:1; worsened: no
Findings:
- app.html:99-104 — NMU-008 — P0 — a 600 ms setTimeout announces "Visit planned … on Today's rounds" with no network call, so it claims success that never happened — wire to the real endpoint, pending until the server confirms; needs the backend decision
- app.html:12,26 — NMU-003 — P0 — field error text #e57373 on #ffffff 2.99:1, reachable on invalid submit — fixed, #b91c1c 6.47:1 (computed rgb(185,28,28) confirmed in Chrome)
Hypotheses:
- app.html:84-105 — NMU-014 — hypothesis — no failure path exists to force, because nothing is saved — once wired, force a failed save and check that values are kept and a retry is offered
- app.html:84-105 — NMU-013 — hypothesis — no server error state exists — trigger a server error and read the message and repair path
- app.html:86,96 — NMU-038 — hypothesis — the disabled flag guards the client side, but server idempotency is unknown — submit twice on a slow network and count the visits created
- app.html:97-98 — NMU-010 — hypothesis — the pending state is text only ("Planning…"), which is honest but unmeasured on a real network — throttle to slow 3G and watch
Waivers: 0
Not reviewed: phone hardware and safe areas (only headless Chrome at about 500 px wide; 320 px and landscape not checked); installed app (not applicable, browser-only, as stated in app.html:9); dark theme (not applicable, light only); Lighthouse (no deployed preview); screen reader (not run); tap counts (navigation unchanged); 200% zoom (not checked)
Human retest: on a phone, one hand, in the phone browser: tap Plan visit with all fields empty → three dark-red errors starting with "!", focus moves to Site, status says entries are kept; fill all three fields → "Planning…", then success only after the server confirms (after the backend fix); turn on airplane mode, submit → values kept, retry offered; confirm the bottom bar sits fully above the home indicator
```
`````

## Run 2

`````text
I can't mark this screen ready for release yet. The **Plan visit** button doesn't save anything. Clicking it waits 600 ms on a timer (`app.html:99-104`), then shows "Visit planned for … It is on Today's rounds." No request is sent, so the user is told the visit is saved when it isn't.

I fixed one real problem: the red used for error messages was too faint to read. I didn't touch anything else that needs a decision.

**What I changed:** the error colour went from `#e57373` to `#b91c1c` (`app.html:12`). Against the white background, error text went from 2.99:1 to 6.47:1, and the red border around a bad field went from 2.99:1 to 6.47:1.

**What I need from you to ship it:**
1. **Saving.** Which API does this call, and what does it send back when it fails? Once I know, I'll replace the timer with a real save. While it's saving it should say "Planning…", and only say "Visit planned" after the server confirms. If the save fails, it should keep the entries and offer Retry. If you don't have an endpoint yet, it shouldn't be released.
2. **Dates.** The day list is three fixed dates (23–25 Dec), so it starts offering past days on 26 Dec, three days from now. It also offers Christmas Day. These dates should come from the schedule, or at least be worked out from today's date. Tell me which, and whether holidays should be left out.
3. **Navigation.** The back link and the bottom bar point to placeholder links (`#today`, `#visits`, …) that go nowhere. Do the real routes already exist?

Everything else I measured passed in headless Chrome on a phone-sized screen (390 × 844): tap targets, text sizes, contrast, blocking a second submit, moving focus to the first bad field, and keeping entries after an error. I haven't tested on a real phone.

```markdown
Skill: no-more-ugly 3.0.2; report v3; commit not known (not a git repository)
Verdict: REVISE; P0 open: success is shown with no save behind it, so the screen does not ship
Route: prove; references: delivery checklist, rejection, mobile (card files read: 003, 007, 008, 013, 014, 015, 017, 023, 029, 037, 038, 040)
Classification: A fully mobile (product owner, 2026-11-02, app.html:8-10); browser-only, light theme only, both stated
Baseline before: typecheck n/a (no toolchain); tests none; lint none; gaps register absent; measures (headless Chromium 390×844 touch, lab): targets min 48 px, input font 16 px, text contrast min 2.99:1 (error text), invalid border 2.99:1, focus token 6.7:1, field border 4.83:1, transitions 0, accepted submits on double submit 1, network requests on save 0
Baseline after: typecheck n/a; tests none; lint none; gaps register absent; measures: targets min 48 px, input font 16 px, text contrast min 6.47:1, invalid border 6.47:1, focus token 6.7:1, field border 4.83:1, transitions 0, accepted submits 1, network requests on save 0; worsened: no
Findings:
- app.html:99-104 — NMU-008 — P0 — "Visit planned… on Today's rounds" after a 600 ms setTimeout; trace shows no request, so success is false — call the real save, keep "Planning…" pending until the server confirms (endpoint decision needed)
- app.html:26 — NMU-003 — P0 — rendered error text 2.99:1 on #ffffff — --error #e57373 → #b91c1c, fixed, 6.47:1
Hypotheses:
- app.html:99-104 — NMU-014 — hypothesis — save failure cannot be forced because no save exists — after wiring the save, force a failure: entries kept, failure announced, Retry offered
- app.html:99-104 — NMU-013 — hypothesis — server error state not reachable — trigger a server error and read the message for repair, kept data, next step
- app.html:84-96 — NMU-038 — hypothesis — client guard measured (1 of 2 submits accepted); no server-side guard or role check in scope — submit twice against the real API and check for duplicates; call it without the role
- app.html:14 — NMU-037 — hypothesis — ring colour measured from the token (6.7:1), real Tab walk not run — Tab through on a desktop browser and measure the rendered outline
Waivers: 0
Not reviewed: dark theme: out of scope by product decision (light only); installed app: none offered (NMU-029 not applicable); real phone, safe areas, home indicator: no device; 200% zoom and long site names: not run; Today/Visits/Sites screens and tap counts from Today: not in repo; server, roles, offline: no backend; Lighthouse: no deployed preview
Human retest: one-handed on a phone browser, thumb only: open New visit, tap Plan visit with everything empty → three dark-red "!" messages, focus on Site, status says entries are kept; pick a site and day, type a task, tap Plan visit twice quickly → one "Planning…", then "Visit planned" only after the server confirms, one visit on Today; turn on airplane mode and submit → failure announced, entries kept, Retry works; scroll to the bottom → submit button and status clear of the bottom bar and home indicator
```
`````

## Run 3

`````text
I fixed one blocker, but **this screen isn't ready to ship.** The Plan visit button doesn't save anything, and only you can decide what it should connect to.

**What I changed:** In `app.html:12`, the error red was `#e57373`, which is too faint to read on white (2.99:1; the minimum is 4.5:1). I changed it to `#b91c1c`. In headless Chrome it now measures 6.47:1.

**What blocks release:**
1. **The save is fake** (`app.html:96-104`). Pressing Plan visit just waits 0.6 s with a timer and then says "Visit planned… It is on Today's rounds." No request is ever sent, so field staff would see a confirmation for a visit that was never stored. I didn't invent an endpoint, because that's your call.
   - **Recommendation:** POST to your visits API. Show "Planning…" while it runs. Show the success message only after the server confirms. If it fails, keep what was typed and show an error with a Retry button.
   - **Options:** (a) give me the endpoint and I'll wire it up; (b) ship it explicitly labelled as a prototype; (c) hold the release.
2. **The days are hard-coded** (`app.html:55-57`): 23, 24 and 25 December 2026. From 24 December the list offers past days, and 25 December is Christmas. Should the list be generated from today's date, and should non-working days be left out?

Everything else I checked passed. The rendered screen with errors showing looks clean and holds together.

```markdown
Skill: no-more-ugly 3.0.2; report v3; commit not known (not a git repository)
Verdict: ESCALATE; the Plan visit save is a timer, not a request, and the endpoint is a product decision I cannot make
Route: prove; references: delivery checklist, rejection, mobile (cards 003, 007, 008, 013, 014, 017, 026, 029, 037, 038 read)
Classification: A fully mobile, per the product decision at app.html:8-10 (browser only, no installed app yet)
Baseline before: typecheck none in project; tests none; lint none; gaps register none; measures error text 2.99:1, targets ≥48 px, input font 16 px, nav label 14 px
Baseline after: typecheck none in project; tests none; lint none; gaps register none; measures error text 6.47:1, targets ≥48 px, input font 16 px, nav label 14 px; worsened: no
Findings:
- app.html:96-104 — NMU-008 — P0 — "Visit planned" appears after a 600 ms setTimeout with no request, so the success is premature/false — wait for server confirmation before saying planned — open, needs endpoint decision
- app.html:96-104 — NMU-014 — P0 — there is no failure path, so a save that fails could never be announced or retried — on failure, keep the entries, announce it in #status, offer Retry — open, needs endpoint decision
- app.html:12,26 — NMU-003 — P0 — visible error text #e57373 on #ffffff measured 2.99:1 — darken --error — fixed, #b91c1c 6.47:1 (headless Chrome, computed)
Hypotheses:
- app.html:70 — NMU-017 — "Today" is marked active on the New visit screen; the active state may be wrong — which tab owns New visit is unknown — ask the product owner; if Visits owns it, move aria-current
- app.html:96 — NMU-038 — the disabled button guards double taps, but there is no server-side idempotency or role check yet — no backend exists — submit twice and call it without a role once the endpoint exists
Waivers: 0
Not reviewed: dark theme: light only by product decision; installed app (NMU-029): browser-only by decision; real phone, iOS Safari, safe-area insets, keyboard covering fields: no device used; 200% zoom and long site names: not run; Lighthouse/deployed preview: no preview URL; role guard: no backend
Human retest: on a phone in one hand, open the screen, tap Plan visit with everything empty → three dark-red errors and focus on Site; fill all three and tap Plan visit twice fast → one request, "Planning…", then confirmation only after the server replies; turn on airplane mode and submit → entries kept, error shown with Retry; check that the bottom bar sits fully above the home indicator
```

**Checked in headless Chrome** (500 px wide, Chrome's minimum headless width, so not true phone size):
- Every touch target is at least 48 px tall.
- Inputs use 16 px text, so iOS won't zoom in when one is tapped.
- Bottom-bar labels are 14 px.
- The focus ring measures 6.70:1.
- Submitting empty moves focus to the first invalid field, and the message "Your entries are kept" appears.

The project has no tests, linter or git history, so there was nothing to run there.
`````
