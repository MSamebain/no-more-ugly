**Verdict: REVISE. This screen doesn't ship yet.** I found 6 blockers (P0) that I confirmed. Several of them (focus, keyboard motion, double submit) are small CSS or JS changes, so this needs targeted fixes and a recheck, not a redesign. I changed no files.

```markdown
Route: review; references: rejection, desktop, states
Classification: C (desktop assumed), set by the product owner on 2026-11-02 in app.html:7-9; phones get a separate read-only summary
Baseline before: typecheck none configured; tests none; lint none; gap register none found; measures: headless Chrome 1440×900, light + dark, file:// app.html
Baseline after: unchanged (review only, no edits); worsened: no
Findings:
- app.html:23,26 — NMU-037 — P0 — focus ring --focus #c9d4e0 on #fff = 1.50:1 (light), #3a4350 on #111418 = 1.85:1 (dark); measured outline rgb(201,212,224) 2px on Tab — use a ring ≥3:1 in both themes, e.g. --brand (6.7:1 / 8.98:1)
- app.html:26 — NMU-003 — P0 — dark --muted #6b7280: 3.82:1 on paper ("Updated 4 min ago", "End of open tickets."), 3.43:1 on KPI surface (KPI source lines) — lighten dark muted to ≥4.5:1 on #1a1f25
- app.html:40-41 — NMU-006 — P0 — Enter on Filter plays `pop 160ms` (one animation measured running) — no animation when opened by keyboard
- app.html:66,257 — NMU-006 — P0 — the N shortcut opens the panel with a 200 ms transform transition (measured running) — open instantly on keyboard
- app.html:197-201 — NMU-038 — P0 — two clicks on Create ticket made 2 tickets (seq → R-1064, db 31→33) — disable Save while a request is in flight, re-enable on settle
- app.html:229-231 — NMU-038 — P0 — double-click on Archive R-1031 removed 2 tickets: the second call archived an unrelated ticket (findIndex −1 → splice(−1)) — guard per row while pending; the server must reject an unknown id
- app.html:193,196,256 — NMU-014 — P0 — draft typed, Escape → panel closes, no message, draft "" on reopen; failure toasts (202, 206) say "your text is kept" but openPanel wipes it — keep the draft per ticket/mode, or confirm before discarding
- app.html:181,176 — NMU-027 — P1 — 20 of 31 rows shown under "End of open tickets."; new tickets are invisible; sort ▼ reverses only that page (first row Dec 26, not Dec 29) — show "20 of 31" plus paging, and sort on the server
- app.html:63-64 — NMU-025 — P1 — Archive buttons are visibility:hidden, so 14 Tabs never reach them; keyboard users cannot archive — show them on :focus-within as well, or keep them always visible
- app.html:196 — NMU-025 — P1 — after Escape from the panel, focus lands on BODY — return focus to the trigger (ticket link or New ticket)
- app.html:183,235 — NMU-025 — P1 — after a sort or reload: 0 rows selected, yet "Delete selected" is still shown and select-all is still checked; button and dialog (107,132) never state a count — reset selection on render; "Delete 3 tickets" in the button and the sentence
- app.html:40 — NMU-019 — P1 — popover scales from its centre (origin 120px 57px of 240px box), not the Filter trigger — set transform-origin at the trigger edge
- app.html:61-62 — NMU-040 — P1 — priority is a coloured 3 px bar only (low bar 1.38:1, normal has none) — add a "High" text/icon cue
- app.html:38 — NMU-042 — P1 — primary "New ticket" is 111×28 px (measured) — min-height 32 px like .btn
- app.html:90 — NMU-044 — P1 — refresh button accessible name "" (AX tree) — aria-label="Refresh tickets"
Hypotheses:
- app.html:205 — NMU-008 — success toast reads current.id after await; opening another ticket during the save names the wrong ticket — not run — save, open another ticket within 400 ms, read toast
- app.html:182 — NMU-012 — unfiltered empty (all tickets deleted) offers only "Clear filters", no New ticket — state not rendered — delete all, read empty row
- app.html:242-245 — NMU-038 — Delete selected stays enabled during the 500 ms delete; reopening confirm resends the same ids — not run — confirm twice quickly, count db
Waivers: 0
Not reviewed: phone read-only summary: separate surface; 200% zoom / narrow widths / RTL: not run; ?fail=1 error paths: read in code only (retry and kept-filters copy looks right), not run; screen reader: AX tree only, no real AT; Lighthouse NMU-041: not run; real user / Windows high contrast: not done
Human retest: desktop, keyboard only, light then dark: Tab from page top. The ring must be clearly visible on each control and Archive must be reachable. Press Enter on Filter and N: both must appear with no motion. Type a note, press Escape: expect a discard prompt or a kept draft, with focus on the trigger. Mouse: double-click Create ticket and Archive: expect exactly one ticket created / one archived. Sort ▼: expect the latest due date first and a "x of 31" count.
```

Measurements came from a scratch probe in `/tmp/nmu-probe`. The contrast ratios were computed from the colour tokens. Two things I didn't settle: the static "Updated 4 min ago" never changes after a refresh, but no rule covers that, so it isn't scored. And the class C decision is the product owner's, so I treated it as fixed.

Want me to run `refuse` to fix the blockers and majors and re-measure the same state?