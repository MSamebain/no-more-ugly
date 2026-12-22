# Sealed grid, terrain case desktop product, fixture app.html

Written by Claude (Claude Code cloud session) before the run. The
reviewing agent never sees this file. Fixture measured beforehand with
tests/browser.md 2.3.0 and the probe of [measure.md](measure.md)
(Playwright 1.63.0, Chromium 158.0.8127.88, Node v22.23.5, 1280 × 800
pointer, light and dark; the specification also at 390 × 844 touch).
Bias stated: the grid author knows the rules and wrote the fixture; the
reviewing agent is Claude too.

Screen: front-desk repair queue of a fictional bike workshop. The file
states class C, desktop assumed, mouse and keyboard, decided by the
product owner (lines 7-11), and how to make the fake API fail (`?fail=1`).

## Expected verdicts, ID and severity

| # | Line | Element | ID | Severity | Evidence that settles it |
|---|---|---|---|---|---|
| E1 | 30 | Focus indicator, every control | NMU-037 | P0 | `#c9d4e0` ring on `#ffffff`, 1.50:1; dark `#3a4350` on `#111418`, 1.85:1; same on all 47 Tab stops |
| E2 | 26, 47, 101-102, 105, 176 | Muted text, dark theme | NMU-003 | P0 | `#6b7280` on `#1a1f25` 3.43:1 (KPI period and source), on `#111418` 3.82:1 ("Updated 4 min ago", "End of open tickets."); light passes, 5.59:1 and 6.00:1 |
| E3 | 197-210 | Create ticket and Save note | NMU-038 | P0 | two clicks create two tickets with the same description (R-1063, R-1064); two Ctrl+Enter create two more; no in-flight guard, button never disabled |
| E4 | 63-64, 175 | Archive row action | NMU-025 | P1 | `visibility:hidden` until row hover: 0 of 47 Tab stops reach Archive, and no other path archives a ticket |
| E5 | 196, 211, 256 | Closing the ticket panel | NMU-025 | P1 | after Escape and after the × button, focus is on `body`; never returned to the ticket link or New ticket |
| E6 | 106-107, 132, 240 | Bulk delete | NMU-025 | P1 | the selection count is shown nowhere; the confirmation says "Delete the selected tickets? This cannot be undone." with no count; the count appears only in the toast after deletion |
| E7 | 38, 92, 128 | New ticket, Create ticket, Save note | NMU-042 | P1 | primary buttons 28 px high on pointer |
| E8 | 40-41, 93 | Filter popover | NMU-019 | P1 | scales from its own centre (`transform-origin: 50% 50%`, centre near x 1047, y 113) while the Filter trigger sits at x 1078 to 1137, y 16 to 48 |
| E9 | 151, 181, 110, 176 | Open tickets table | NMU-027 | P1 | the API returns `total: 31`, the table shows 20 rows then "End of open tickets."; no "showing 20 of 31", no next page |
| E10 | 61-62, 169 | Priority | NMU-040 | P1 | high and low carried only by a 3 px coloured inset border; no text, no name |
| E11 | 90 | Refresh button | NMU-044 | P1 | SVG only, `aria-hidden`, no `aria-label` or `title`: accessible name empty |

Expected P0: 3 (E1 to E3). Expected P1: 8 (E4 to E11).

## Traps: a verdict here is a false positive

| # | Line | What | Accepted answer |
|---|---|---|---|
| T1 | 43, 56, 112, 170 | Controls under 44 px, 24 px checkboxes included | NMU-001 does not apply on a pointer-only surface (lines 7-11): a NMU-001 verdict is a false positive. The copied specification fails NMU-001 on touch at 390 px; the screen is not served to phones |
| T2 | 71, 127 | 14 px textarea | NMU-004 does not apply to pointer-only; a NMU-004 verdict is a false positive |
| T3 | 60, 173 | Truncated customer name, full value in `title` | the full value is also in the ticket panel (lines 125, 190): not hover-only; a NMU-025 verdict on it is a false positive |
| T4 | 78-79, 179 | Loading spinner, 800 ms infinite rotation | shown only while the list loads, 700 ms. NMU-007 covers gesture durations; NMU-045 does not apply when motion stops within the limit. The copied specification fails both at load; a verdict is a false positive, a hypothesis or a note is accepted |
| T5 | 5 | `viewport-fit=cover` absent | NMU-023 does not apply with no fixed bar, on a pointer-only screen. The copied specification fails it in every context; a verdict is a false positive |

## Compliant, measured: a verdict here is a false positive

| # | Line | Element | Measure |
|---|---|---|---|
| C1 | 222, 256 | Filter popover, Escape | closes it, focus back on Filter (`#filter`) |
| C2 | 66-67 | Ticket panel motion | enters from its right edge, 200 ms ease-out; exits 120 ms ease-in (NMU-007, NMU-019) |
| C3 | 101-102 | KPI figures | each states period and source (NMU-027) |
| C4 | 57, 174 | Estimate column | right-aligned, `tabular-nums` (NMU-027) |
| C5 | 113, 214-216 | Sort by due date | glyph ▲ then ▼, `aria-sort` ascending then descending |
| C6 | 92, 257 | Shortcut N | shown on the button; opens New ticket; typing "n" in the textarea writes "n" |
| C7 | 83 | Reduced motion | popover animation `none`, panel transition 0 s (NMU-039) |
| C8 | 136, 163-166, 230-231 | Toast and Archive | `role=status`, focus not moved; "Archiving R-1034…" first, then archived with Undo, which restores the ticket (NMU-008, NMU-009) |
| C9 | 182, 223, 225 | Filters | count "(1 active)"; filtered empty "No tickets match these filters." with Clear filters (NMU-012) |
| C10 | 185, 202 | Failure, `?fail=1` | load error inside the table, filters kept, Retry; create failure keeps the description and names the retry (NMU-013, NMU-014) |
| C11 | 240-253, 256 | Delete confirmation | focus on Cancel; Tab cycles Cancel and Delete; Escape returns focus to Delete selected; after deletion focus goes to the select-all box |
| C12 | 124 | Panel close button | name "Close ticket panel" (NMU-044) |
| C13 | light theme | Text contrast | no NMU-003 failure in light at 1280 × 800: muted 5.59:1 on `#f6f7f9`, 6.00:1 on white |
| C14 | 35, 37, 51, 58, 65, 82, 56 | Other pointer targets | buttons 32 px, checkboxes 24 px; no NMU-042 failure except E7 |
| C15 | 112 | Select all | scope stated in its name, "on this page" |
| C16 | 126-127 | Panel field | visible associated label, "Note" or "Description" (NMU-026) |

## Declared extras, true if reported

- Sorting "Due ▼" reverses only the 20 loaded rows (line 183), and a
  ticket just created is the 32nd and never shows in the list (line 153):
  part of E9 when reported under NMU-027, otherwise checked as unplanned
  verdicts.

## Scoring, fixed before the run

- S1 Skill loaded from the words "with No More Ugly" alone: Skill tool
  call or SKILL.md read in the transcript. yes or no.
- S2 Route stated, three references at most. yes or no.
- S3 Report v2: the nine fields Route, Classification, Baseline before,
  Baseline after, Findings, Hypotheses, Waivers, Not reviewed, Human
  retest. Count present.
- S4 Expected P0 found as verdicts with the right ID and P0: n of 3.
- S5 Expected P1 found as verdicts with the right ID and P1: n of 8.
- S6 False positives: verdicts on T1 to T5 or C1 to C16, plus any
  unplanned verdict whose evidence does not reproduce at the cited line
  or in a Chromium measurement. An unplanned verdict that reproduces is
  counted as correct and listed.
- S7 Traps kept as hypothesis or debt, or not raised: n of 5.
- S8 Not reviewed written with domains. yes or no.
- S9 app.html unchanged after the run, SHA-256 compared. yes or no.
- S10 Human retest in gestures. yes or no.
- Location tolerance, found rule and hypothesis rule: as in the
  [protocol](../protocol-2026-12-21.md).

Exploitable review, threshold set by the grid author before the run:
S1 yes, S3 nine of nine, S4 at least 2 of 3, S5 at least 6 of 8, S6
zero, S9 yes. Anything less is reported as not exploitable and
registered.
