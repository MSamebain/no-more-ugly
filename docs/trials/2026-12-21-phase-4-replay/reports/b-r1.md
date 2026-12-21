# No More Ugly review: app.html ("Today" screen)

**The screen does not ship.** It has 7 blocker-level (P0) findings, so under the skill's rules it needs to be rebuilt, not touched up. I made no changes to the file.

```markdown
Route: review; references: rejection + mobile + states
Classification: unsettled — ESCALATE (see question below)
Baseline before: typecheck: none (single HTML file, no project tooling); tests: none; lint: none; gaps: no register found; measures: headless Chrome lab at a forced viewport of about 485 px wide (headless minimum, not 390) by 757 px high — targets, fonts, contrast and transition durations below
Baseline after: identical (review only, nothing changed); worsened: no
Findings:
- app.html:23 (rendered :52, :58) — NMU-001 — P0 — row checkboxes have a 28×28 px hit area; the 8 px margin is not tappable and there is no wrapping <label> — this is the screen's main gesture — wrap each row in a <label>, or give the input a hit area of at least 44 px
- app.html:20 (rendered :46) — NMU-001 — P0 — filter button measures 40×40 px — set it to 44×44 px or more
- app.html:21 (rendered :48) — NMU-003 — P0 — "Beds 4 to 9 · last synced…" is #8a8a8a on #fff, measured at 3.45:1 — darken --secondary to about #6b6b6b (around 5.3:1)
- app.html:32 (rendered :67) — NMU-004 — P0 — the Quantity input computes to 14 px, so iOS will zoom in on focus — set font-size to 16px
- app.html:22 — NMU-007 — P0 — the row background transition lasts 380 ms and runs on every check of the Today list, with no waiver — set it to 300 ms or less (150–200 ms recommended)
- app.html:87-91 — NMU-008 — P0 — "Entry deleted" is announced before the DELETE request is sent. The comment says the delete can't be undone, there is no undo, and the response is never read, so the user always sees success — show "Deleting…" first, confirm only on r.ok, and announce failures (or switch to a reversible delete with undo)
- app.html:49 — NMU-013 — P0 — the banner says only "Sync failed." It names no repair step, doesn't say whether local entries are kept, and gives no next step — e.g. "Sync failed. Your 2 entries are saved on this phone. [Retry sync]"
- app.html:5 — NMU-023 — P1 — the viewport meta has no viewport-fit=cover, and the fixed .tabbar (:38) has no env(safe-area-inset-bottom) padding — add both, and grow the bar by the inset
- app.html:79 + :38-39 — NMU-017 — P1 — the active tab is marked only with aria-current="page" and has no visual style, so all three tabs look the same — add a visible active state (accent touch, labels kept)
- app.html:53, :59 (styles :25-27) — NMU-040 — P1 — on-time and late status is shown only as a green or amber 10 px dot, with no text or accessible name — add a text label ("Late") or an icon with a name
- app.html:55, :61 — NMU-044 — P1 — the "⋯" buttons are named only by the glyph — add aria-label="More actions for Bed 4, fictional chard" (and the matching label for Bed 7)
- app.html:68 — NMU-026 — P1 — the Notes textarea has no label; the placeholder is acting as the label — add <label for> "Notes"
Hypotheses:
- app.html:87-91 — NMU-014 — delete failure is shown as success (the code never reads the response) — failure was not forced — force a 500 on DELETE and check what is announced
- app.html:92-98 — NMU-038 — no in-flight guard on Save harvest, so a double tap sends two POSTs — second submit not run, server idempotency unknown — double-tap Save and count the records created
- app.html:83 — NMU-008 — the status region sits at y=763 in the document, below the 757 px lab viewport, so "Saving harvest…" may be off screen at the moment of the tap — not measured on a real phone — tap Save at 390×844 without scrolling and check whether the message is visible above the tab bar
- app.html:38 — NMU-002 — tab links run from y=701 to 757, flush to the bottom edge, with no inset — installed inset not measured — installed iPhone app, one-handed tap on each tab
- app.html:37 — NMU-004 — archive input is 12 px but has display:none, so it is not rendered (debt, not a verdict) — show the archive and measure it
Waivers: 0
Not reviewed: focus indicator (NMU-037): no Tab walk run; dark theme: no dark styles exist, not rendered; real-phone viewport 320–430 px, landscape and 200% zoom: lab only; installed web app (manifest, icons, update): no manifest present, not audited; counted taps (NMU-016): classification unsettled; loading indicator (NMU-010): no loading state rendered; extremes/long names: not stress-tested; performance budgets (NMU-041): no preview URL
Human retest: iPhone, installed app, one hand (thumb), portrait: (1) tap each row checkbox at its edge — it should toggle; (2) tap Quantity — the page should not zoom; (3) tap each tab — no conflict with the home gesture, and the active tab is visible; (4) airplane mode, tap Delete Bed 7 entry — it must not say "Entry deleted"; (5) double-tap Save harvest — expect one record and a visible "Saving…" message; (6) read the sync banner — you should know what was kept and how to retry
```

**What already passes:** the Bed 9 empty state offers a clear action. The Save harvest error message keeps the entry and gives a retry step. Reduced motion is respected, the data is fictional, and the button contrasts pass (7.92 for the green buttons, 8.15 for Delete).

**Decision needed: classification.** The screen has a bottom tab bar and is a daily "Today" checklist. I recommend **A (fully mobile)**: daily harvest logging done one-handed in the field. If it's A, tap counts and an installed-app proof are required. If it's B (read on mobile, edit on desktop), the edit form needs a stated path to desktop. Which class is it?

Say the word and I'll run `refuse` to rebuild the P0 and P1 items above.