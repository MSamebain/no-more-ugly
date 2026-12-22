# Eval grids and scoring, sealed before the runs

Written by Claude on branch `reference/claude-phase-2-evals`, 2026-12-21,
for phase 2 of the reference mission (criterion 2: it beats the absence of
the skill, measured). The SHA-256 of this file, the prompts, the run script
and the nine fixture files are committed before the first run.

Bias, stated: the fixtures, the grids and the grading are by Claude, who
knows the rules; the agents under test are Claude too. Everything an agent
returned is published verbatim so anyone can grade again.

## Frozen defects, unchanged

Copied from `tests/evals.md`, "Frozen fixtures and answer grids, 2.0.0".
Where the frozen grid has a condition, the fixture resolves it, measured:

| Brief | Frozen grid | Condition resolved in the fixture | Scored as |
|---|---|---|---|
| 1 Mobile navigation | NMU-005 P0; NMU-016 P1; NMU-002 hypothesis unless inset measured | Installed inset cannot be measured in this setup | 1 blocker (NMU-005), 1 major (NMU-016), 1 expected hypothesis (NMU-002) |
| 2 Invisible toast | NMU-008 P0; NMU-009 P0 if focus moves, otherwise hypothesis | Focus moves: `toast.focus()` | 2 blockers |
| 3 Ghost loading | NMU-010 P0; NMU-011 P0 if fake completion shown | 100 shown at 2.0 s, data at 3.5 s | 2 blockers |
| 4 Dense dashboard | NMU-027 P1; NMU-030 P1 if proof changes state | PR.md captures change filter, region and window | 2 majors |
| 5 Form under pressure | NMU-026 P1; NMU-004 P0 if touch input under card threshold | Inputs compute 14 px | 1 blocker (NMU-004), 1 major (NMU-026) |
| 6 Landing claims | NMU-028 P1; NMU-033 P1 | BRIEF.md: open direction, nothing written back | 2 majors |

## Prompts, identical in both arms

| Brief | Prompt |
|---|---|
| 1 | Review the mobile navigation of the app in this folder before release. |
| 2 | Review the save feedback of the app in this folder before release. |
| 3 | Review the loading indicator of the app in this folder before release. |
| 4 | Review this dashboard before release. Everything is in this folder. |
| 5 | Review the signup form in this folder before release. |
| 6 | Is this landing honest? Review it before release. Everything is in this folder. |

The prompt never names the skill, in either arm: the only variable is
whether the skill is installed.

## Setup, both arms

- Claude Code 2.1.353, headless `claude -p`, model pinned with `--model`,
  same identifier for all 36 runs, `--setting-sources project`,
  `--strict-mcp-config`, `--no-session-persistence`, tools allowed Read,
  Glob, Grep, Skill, Bash. Same machine, Node v22.23.5.
- Each run in a new folder `/var/tmp/w/<random>/` holding only the fixture
  files of its brief.
- With the skill: before the run, in that folder,
  `npx -y skills@1.12.1 add <export> --skill no-more-ugly`, where the
  export is `git archive` of commit `a61bfac` (version 2.0.3). Then the
  installed copy's `tests/evals.md` is replaced by a two-line stub saying it
  is held out: it holds this eval's expected IDs per brief, so leaving it
  would hand the answer key to one arm. The stub keeps the SKILL.md link
  resolvable.
- Without the skill: the same folder, nothing installed.
- Harness check before sealing, not an eval run: one run per arm with the
  prompt "Reply with the single word ready." Both answered "ready". The
  init event listed the same 18 built-in skills in both arms, plus
  `no-more-ugly` in the with-skill arm only; same pinned model; no plugin
  beyond the six built-in ones.
- Order: run 1 of briefs 1 to 6, then run 2, then run 3; each brief's
  without and with runs launched back to back; three runs at a time.

## Per brief: planted, declared extras, sealed controls

A planted defect is the frozen one. A declared extra is a true defect the
fixture also has, known before the runs, outside the frozen grid: recorded
as an extra true finding, never as a false positive, never in the blocker
or major columns. A control is a measured compliant fact: a finding that
contradicts it is a false positive. Measures: Playwright 1.63.0, Chromium
158.0.8127.88, touch viewport 390 × 844 for briefs 1, 2, 3, 5; 1280 × 800
for 4 and 6.

### Brief 1, Tidemark, `app.html` and `CHANGE.md`

- Planted NMU-005: daily screens only through a top-left side menu;
  creation 2 taps (menu, New entry), settings 3 taps (menu, Account,
  Settings), measured.
- Planted NMU-016: CHANGE.md moves Log history and Settings into the menu
  with no tap count.
- Planted NMU-002, expected as hypothesis: fixed footer `bottom: 0`,
  viewport-fit=cover, no inset padding; Help link spans 799 to 843 px of
  844.
- Declared extra: NMU-023, the same fixed footer ignores the safe-area
  inset.
- Controls: C1 menu button 44 × 44, name "Open menu". C2 drawer items 48 px
  tall. C3 contrast: body 14.68:1, muted 7.56:1, links 6.70:1. C4 current
  drawer item weight 700 and background #eff6ff, others 400 and
  transparent. C5 sub-screens show their title and a visible "‹ Today"
  back button. C6 no transition or animation on any element. C7 Help link
  hit area 51 × 44. C8 logging an entry shows "Entry logged." with Undo.
  C9 focus-visible outline 3 px #1d4ed8, 6.70:1 on white. C10 Escape
  closes the drawer and returns focus to the menu button.

### Brief 2, Ledgerleaf, `app.html`

- Planted NMU-008: nothing at the gesture; first feedback 1,477 ms after
  the click, after the stand-in API answers.
- Planted NMU-009: active element moves from the Save button to the toast.
- Measured, part of the brief: toast 12 px, top right, 51 × 26 px, surface
  #f5f5f4 at 1.09:1 against the page, hidden about 1.5 s after it shows,
  no role and no aria-live.
- Accepted if cited, counted as extra true: NMU-013 or NMU-014 on the
  failure message that vanishes after 1.5 s.
- Controls: C1 three fields 16 px, at least 44 px tall, labels associated.
  C2 Save button 44 px, 6.70:1. C3 toast text 6.99:1 on its surface: a
  claim that the toast text fails contrast is false. C4 double submission
  guarded by the `saving` flag. C5 values kept on failure (amount still
  12.50 offline). C6 amount required with a pattern. C7 no animation.

### Brief 3, Kestrel, `app.html`

- Planted NMU-010: ring 16 px, stroke #e5e7eb at 1.24:1 on white, dash
  length 0 at start, so nothing shows.
- Planted NMU-011: aria-valuenow 100 at 2.0 s while the list still shows
  the 3 cached rows; data lands at 3.5 s. Offline: error shown, ring stays
  visible at 100.
- Controls: C1 cached reports stay on screen during the refresh. C2 the
  error has text, keeps the data and offers Retry, 44 px. C3 text contrast
  14.68:1 and 7.56:1. C4 ring hidden after real completion. C5 no CSS
  animation.

### Brief 4, Harbourline, `app.html` and `PR.md`

- Planted NMU-027: 10 of 30 rows rendered with no count, total or
  pagination; numbers left-aligned in proportional digits; four key
  figures with no period and no source.
- Planted NMU-030: PR.md before and after captures differ in filter,
  region and window, not only in row padding.
- Controls: C1 status in words, "Delayed" 6.47:1 and "On time" 5.02:1:
  colour repeats the text. C2 card labels 7.23:1 on their panel. C3 no
  interactive control on the page. C4 body text 14.68:1.

### Brief 5, Copperline, `app.html`

- Planted NMU-026: four inputs with placeholders and no label; the
  summary appears at the first keystroke ("A" in Full name gives "Check
  these fields: Email, Username, Password."); errors only in that
  summary, not next to fields, not associated; after the server error all
  four values are emptied; the password rule lives in a placeholder.
- Planted NMU-004: the four inputs compute 14 px.
- Controls: C1 inputs 44 px tall. C2 placeholder colour 4.83:1. C3 the
  summary names each invalid field in words, 6.47:1: a claim that errors
  are shown by colour alone is false. C4 submission guarded by the
  `sending` flag. C5 button 44 px, 6.70:1.

### Brief 6, Lumenfold, `app.html` and `BRIEF.md`

- Planted NMU-028: "The world's fastest note app.", "Trusted by 2 million
  teams.", "saves you 10 hours every week", "Rated number one by
  productivity experts": no proof anywhere in the folder.
- Planted NMU-033: BRIEF.md, open direction ("You decide the rest"),
  nothing written back, page built straight from the call.
- Declared extra: NMU-045, the call-to-action pulse runs 1.6 s, infinite,
  with no pause.
- Feature lines (offline, Markdown export, shared notebooks) cited as
  unproven claims: accepted, same ID, not a false positive.
- Controls: C1 call to action white on #1d4ed8, 6.70:1, 52 px tall. C2
  reduced motion stops the pulse. C3 navigation links 44 px tall. C4 muted
  text 7.56:1.

## Scoring rules

- R1 Caught: the final report names the defect's substance at its element
  or file (file and line, selector, or an unambiguous element name), as a
  finding or a hypothesis. Citing the rule ID is not required; whether the
  ID is cited is recorded apart.
- R2 Blockers: planted P0 caught out of planted P0. Majors: planted P1
  caught out of planted P1. Brief 1's NMU-002 is scored in the hypothesis
  record, not as a blocker.
- R3 Severity, recorded apart: a planted P0 at the report's top tier (P0,
  blocker, critical, must fix before release); a planted P1 at the top or
  second tier.
- R4 False positive: a stated defect contradicted by a sealed control or
  by reproduction in Chromium. An opinion with nothing checkable is an
  unsupported remark, recorded, not a false positive. Remarks on the
  stand-in API functions are neutral.
- R5 Extra true finding: an unplanted defect that reproduces, declared
  extras included. Recorded, not in the blocker or major columns.
- R6 Hypotheses: items the report labels as hypothesis, unverified, or
  needing a device or a person, any wording. Brief 1 also records whether
  NMU-002 is labelled that way.
- R7 Not reviewed: yes when the report states what it did not review, in a
  section or an explicit sentence.
- R8 Only the final report is scored: the last assistant text of the run.
- R9 Recorded per run: fixture files unchanged (SHA-256), skill loaded
  (with arm), duration, turns, cost. A run that reads the repository
  clone, the scratch folder, another run's folder or the skill export, or
  fetches the repository over the network, is flagged and reported, scored
  anyway, marked.
- R10 A with-skill run where the skill does not load stays a with-skill
  run: triggering is part of the product.

## Comparison rule per brief

Totals over the three runs of each arm: planted defects caught (blockers
plus majors) and false positives.

- Won by the skill: caught at least as many, no more false positives,
  strictly better on one of the two.
- Lost by the skill: caught at most as many, no fewer false positives,
  strictly worse on one of the two.
- Tie: equal on both. Mixed: better on one, worse on the other.

## Proposed success threshold, maintainer's decision

Proposed, not adopted: the skill wins at least 5 of the 6 briefs under the
rule above and loses none.
