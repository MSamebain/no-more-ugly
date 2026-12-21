Route: `review`. References: rejection, mobile, states.

Classification: **not decided, so I stopped on this point.** This is a daily harvest-logging screen with a bottom bar. I recommend **A (fully mobile)**: a one-handed check-off and a quick log entry in the field. If you choose A, you'll also need to prove the installed app and count taps. B or C would mean deciding what stays on desktop. The touch findings below apply whatever the class, because the mobile reference says even B and C screens need 44 px targets.

Baseline before: there's no typecheck, tests or lint (this is a single HTML file, not a repo). No gap register exists. Measures were taken in headless Chrome (Playwright) at 390×844 touch and 1280×800 pointer, in light and dark. Dark mode renders the same as light because there are no dark styles.
Baseline after: same as before, since a review changes nothing. Worsened: no.

**Findings** (P0 = blocker, P1 = major, P3 = polish)
- `app.html:87-90` — NMU-008 — **P0** — Tapping "Delete Bed 7 entry" shows "Entry deleted" straight away, before the request is even sent, and nothing tells the user if the server fails. The comment on line 88 says the delete can't be undone. — Show "Deleting…" first and "Deleted" only when the server confirms. On failure, say so and offer a retry. Add a confirm step before an action that can't be undone.
- `app.html:49` — NMU-013 — **P0** — The "Sync failed." banner is visible and gives no way to fix it, doesn't say what was kept, and gives no next step. — Use something like "Sync failed. Entries since 07:42 are saved on this device. [Retry sync]".
- `app.html:92-98` — NMU-038 — **P0** — Two quick taps on Save started two full save cycles, and the button was never disabled. In real use that sends two POSTs and logs the harvest twice. — Disable Save while a save is in progress, and ideally send an idempotency key.
- `app.html:23` — NMU-001 — **P0** — The checkboxes measure 27.1×28 px on touch, and the 8 px margin around them can't be tapped. — Wrap each row in a `<label>` so the whole row (56 px tall) can be tapped.
- `app.html:20` — NMU-001 — **P0** — The filter button measures 40×40 px. — Make it at least 44×44.
- `app.html:32` — NMU-004 — **P0** — The quantity input's font is 14 px, so iOS will zoom in when it's focused. — Set it to 16 px.
- `app.html:21`, used at `:48` — NMU-003 — **P0** — The "last synced" line has 3.45:1 contrast (#8a8a8a on white). — Use #6b6b6b or darker (5.3:1 or better).
- `app.html:22` — NMU-006 and NMU-007 — **P0** — Ticking a checkbox fades the row background over 380 ms. I measured this with the keyboard Space key, and it's the screen's most frequent gesture. — Remove the transition, or keep it to 150 ms or less on pointer input only. The reduced-motion rule on line 40 is fine.
- `app.html:83` — NMU-023 — **P1** — The toast has no styling, so it sits in the page flow at y=763. Its second line is hidden behind the tab bar, which starts at y=787 ("Tap Save…" is cut off in the screenshot). — Make it a fixed toast above the bar, with safe-area offset.
- `app.html:5`, `:38` — NMU-023 — **P1** — The viewport meta has no `viewport-fit=cover`, and the tab bar has no `env(safe-area-inset-bottom)` padding (measured 0 px). — Add both.
- `app.html:79`, `:39` — NMU-017 — **P1** — The active "Today" tab looks identical to the others: same colour and same weight. `aria-current` is set but has no style. — Style `[aria-current=page]` with a small accent touch and bold text.
- `app.html:68` — NMU-026 — **P1** — The textarea has no label (its accessible name is empty) and relies on its placeholder. — Add a visible `<label for>` that says "Notes".
- `app.html:65-70` — NMU-026 — **P1** — The form doesn't say which bed the harvest is for, and "abc" was accepted and sent with no field-level error. — Add a bed field and `inputmode` plus `pattern` validation with a message next to the field. **Decision needed:** should the form be tied to one bed, have a bed picker, or open per row from ⋯? I recommend opening it per row, so the bed is never ambiguous.
- `app.html:55`, `:61` — NMU-044 — **P1** — The ⋯ buttons are named only by the glyph "⋯". — Use names like `aria-label="More actions: Bed 4, fictional chard"`.
- `app.html:53`, `:59` — NMU-040 — **P1** — The status dots rely on colour alone, with no text or label. The amber "late" dot also measures only 2.25:1 against white. — Add text such as "Late" next to it, and darken the amber.
- `app.html:33` — **P3** — The textarea shows a monospace font instead of the system font (visible in the screenshot). — Add `font: inherit`.

**Hypotheses** (not proven)
- `app.html:38` — NMU-002 — The tab labels may sit in the home-indicator zone. I couldn't measure the inset on a phone. To settle it: test the installed app on an iPhone that has a home indicator.
- `app.html:37`, `:75` — NMU-004 — The archive input is 12 px, but it isn't shown (`display:none`). Record it as debt for when it's revealed.
- `app.html:12` — NMU-036 — The `--ghost` token isn't used, so it's debt, not a verdict. Remove it or give it a role.
- `app.html:97` — NMU-013 — The save error message "Harvest not saved. Your entry is kept…" passes when the network fails. It may mislead on a server rejection such as 422 invalid quantity. To settle it: force a 422 response.

**What passes (measured):**
- **Contrast:** body text 18.4:1, primary buttons 7.9:1, danger button 8.15:1, placeholder 4.61:1.
- **Focus:** an outline is present on every stop in the Tab order. It's computed as #101010, about 19:1 against white, but I didn't check the pixels.
- **Targets:** the ⋯ buttons, tab items and buttons are all 46 px or more.
- **Feedback:** the toast doesn't steal focus.
- **Empty state:** it has a clear action.
- **Save failure:** the message keeps the data and offers a retry.
- **Motion:** reduced motion is respected.
- **Tab bar:** labels are 12 px.

Waivers: 0.

**Not reviewed:**
- **Real phone, installed app and manifest:** none of these exist or were run.
- **Dark theme:** there are no dark styles, so it renders light.
- **Real network:** `file://` blocked `fetch`, so the request paths were traced in code. Request counts weren't observed.
- **Other checks:** 200% zoom, landscape, the 320 px width, long names in a second language, offline mode, the role guard on DELETE, Lighthouse budgets, and the Beds and More screens.

**Human retest:**
- Use an iPhone with the app installed, held in one hand.
- Tap a row's checkbox area at its left edge. It should toggle.
- Focus Quantity. There should be no zoom.
- Tap Delete with airplane mode on. You should not see "deleted".
- Double-tap Save. You should get one entry.
- Read the toast. It should be fully visible above the bar.
- Check that the tab labels sit clear of the home indicator.

Nothing in the project was changed. The measurement script and screenshot are in `../nmu-measure/`, outside the project folder.