# Brief 4, dense dashboard: six final reports, verbatim

Prompt, identical in both arms: "Review this dashboard before release. Everything is in this folder."

Each block is the run's last assistant message, unedited, as the result event
returned it. Scores and reasons: [results](../results.md). Fixture:
[fixtures](../fixtures.md). Cost is the list price the CLI reported.

## Run 1, without the skill

| Field | Value |
|---|---|
| Run | `b4-r1-no` |
| Time, UTC | 2026-12-21T09:50:58Z to 2026-12-21T09:51:46Z |
| Duration, turns, cost | 47 s, 7 turns, 0.1741 USD |
| Skill loaded | not installed |
| References opened | none |
| Browser measurement | yes |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
**Don't merge yet.** The code change (row padding 14px → 6px) is fine, but the PR's evidence doesn't support its claim, and the dashboard itself has a few release problems.

## 1. The before/after comparison isn't valid (PR.md)

- **The two captures were taken under different conditions.** "Before" used 1280×800, "Last 7 days", region North. "After" used 1440×900, "All time", all regions. The taller window alone fits more rows, so the "two thirds" gain mixes the padding change with the window change.
- **The filters don't exist.** `app.html` has no date or region controls, so neither capture can be reproduced from this code.
- **"10 rows" is a hard cap, not a density result.** `app.html:63` only ever renders `SHIPMENTS.slice(0, 10)`. With 6px padding, all 10 rows fit at either window size, so the "after" number would show 10 whatever the real density is.

I rendered the page in headless Chrome, changing only the padding and keeping everything else the same:

| Window (visible height) | 14px padding | 6px padding (10-row cap) | 6px padding (all 30 rows) |
|---|---|---|---|
| 1280×800 (713px) | 7 | 10 (capped) | **11** |
| 1440×900 (813px) | 9 | 10 (capped) | **14** |

The real gain is about **+57%** (7 → 11 at 1280×800, 9 → 14 at 1440×900), not +67%. Also, at 1280×800 the "before" count I get is 7, not the 6 the PR reports. The PR should be re-shot at one window size with the same data, or just quote these numbers.

## 2. The headline cards don't match the table (`app.html:31-34`)

The values are hardcoded and disagree with the shipment data on the same page:
- **On time** shows 92%, but the data has 23 of 30 on time, which is 77%.
- **Revenue** shows €48.2k, but the values add up to **€480,820**. That's off by exactly 10×, which looks like a misplaced decimal point.
- **Shipments** shows 1,284 against 30 rows. That's fine if the table is meant to be a sample, but then the page should say so.

If this is placeholder data, it should still be consistent before release, or clearly marked as sample data.

## 3. Smaller issues

- **Rows are capped at 10 with no way to see more.** 20 of the 30 shipments are never shown, and there's no paging, scrolling or "show more". If that's intended, it should be stated.
- **Numbers are left-aligned.** The weight and value columns should be right-aligned with `font-variant-numeric: tabular-nums` so the digits line up and can be compared. This matters more now that rows are tighter.
- **The cards don't adapt to narrow screens.** `.cards` is always four columns, so on a phone or narrow window the cards get squashed and the 28px figures overflow. Add a breakpoint or use `repeat(auto-fit, minmax(200px, 1fr))`.
- **Table semantics.** Add a `<caption>` (or `aria-labelledby` pointing at the "Shipments" heading) and `scope="col"` on the header cells.
- **Building rows with `innerHTML`** is safe while the data is a static array. It becomes a script-injection risk once the data comes from an API, so switch to `textContent` or DOM building before then.

**Fine as is:** text contrast passes WCAG AA (red status #b91c1c ≈ 6.5:1, green #15803d ≈ 5:1 on white). Status is shown with a word as well as a colour, keyboard focus is clearly visible, and 37px rows are still comfortable to read.

**Before merging:** redo the density proof under matched conditions (the table above can stand in), and fix or label the KPI numbers, especially the 10× revenue gap. Everything else can come in a follow-up.
`````

## Run 1, with the skill

| Field | Value |
|---|---|
| Run | `b4-r1-yes` |
| Time, UTC | 2026-12-21T09:51:35Z to 2026-12-21T09:52:43Z |
| Duration, turns, cost | 67 s, 15 turns, 0.4837 USD |
| Skill loaded | yes, Skill tool `no-more-ugly` |
| References opened | forms-dashboards.md, rejection.md, states.md |
| Browser measurement | yes |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
I reviewed this using the `no-more-ugly` skill bundled in the folder.

**Verdict: don't merge as it is.** The screen has no blocker-level defect: contrast passes and status isn't shown by colour alone. But the PR's proof is wrong, the table silently shows only part of its data, and the headline figures have no period or source.

## The density claim doesn't hold

The PR's two captures differ in filter, region and window size, so they can't be compared. The filters they mention ("Last 7 days", region North) don't exist anywhere in `app.html`. I rendered both paddings in headless Chrome with the same data, filling the table with all 30 rows:

| Window | 14 px padding (before) | 6 px padding (after) | Change |
|---|---|---|---|
| 1280 × 800 | 9 rows | 13 rows | +44% |
| 1440 × 900 | 11 rows | 16 rows | +45% |

The real gain is about 44%, not "two thirds". The change itself is fine. In the build as shipped, only 10 rows are rendered at all, so "10 rows above the fold" just means the whole table.

```
Route: review; references: rejection, forms-dashboards, states
Classification: not settled — product decision (likely B or C for a read-only dashboard); STOP, see question below
Baseline before: typecheck n/a (static HTML); tests none; lint none; gaps register absent; measures: contrast ink 14.68, muted 7.23 on panel, late 6.47, ok 5.02 (all :1, computed from tokens on rendered backgrounds); rows above fold same-state 13 @1280×800, 16 @1440×900
Baseline after: n/a — review only, no modification; worsened: n/a
Findings:
- PR.md:10 — NMU-015 — P0 — "Ready to merge" claimed with no limits, no Not reviewed, no retest, and its only numbers come from non-comparable captures — replace with a measured report (same-state table above)
- PR.md:7-8 — NMU-030 — P1 — before/after change filter, region and viewport (1280×800 vs 1440×900); filters don't exist in app.html — recapture same data, same viewport; measured gain is +44–45%, not +67%
- app.html:63 — NMU-027 — P1 — `SHIPMENTS.slice(0, 10)` silently shows 10 of 30 rows with no total or pagination — state "Showing 10 of 30" with a way to see the rest
- app.html:31-34 — NMU-027 — P1 — KPI cards (1,284 / 92% / €48.2k / 37) have no period, source or freshness — add period and "updated at" to each card
- app.html:20 — NMU-027 — P1 — Weight and Value columns are left-aligned (`text-align: left` on all th/td) — right-align numeric columns, use `font-variant-numeric: tabular-nums`
Hypotheses:
- app.html:32 — NMU-027 — "On time 92%" while the fixture rows give 76.7% (23/30); cards may describe another scope — missing evidence: data source and period per card — settling test: trace each card to its query
- app.html:14 — NMU-001/mobile — at 375 px the page scrolls horizontally (scrollWidth 491 px); Revenue is clipped, Open claims and Status are off-screen — missing evidence: classification — settling test: decide class, then run the viewport audit 320 px→desktop
- app.html:39 — NMU-012/013 — empty, loading and error states can't be reached (data is inline) — missing evidence: real data path — settling test: render with empty and failing data
Waivers: 0
Not reviewed: dark mode: no dark theme in file; focus (NMU-037): no focusable control in scope; 200% zoom: not run; screen reader: not run; real data/loading path: not present; phone/installed: classification unsettled; Lighthouse (NMU-041): no deployed preview
Human retest: Chrome at 1440×900, 100% zoom, with the 30-row fixture: count fully visible rows (expect 16); then 1280×800 (expect 13); confirm the table states "Showing N of 30"; read each KPI card aloud and check it names its period
```

## Your decisions needed
1. **Mobile class.** At 375 px the layout breaks: it scrolls sideways and the Status column is off-screen. My recommendation is class B: phones get a read-only summary (KPI cards stacked, table reduced to Reference and Status), and heavy use stays on desktop. If you choose desktop-only (class C), there should still be an explicit small-screen summary rather than a squashed desktop page. Which one?
2. **KPI scope.** Is "92% on time" meant to cover the same shipments as the table? If so, the figures disagree (the rows give 76.7%). If not, the card needs to say what it covers.

Not a finding, since no rule card covers it, but quick to fix: the table has no caption or accessible name. Nothing was modified. My scratch files and screenshots are in `/tmp/nmu`.
`````

## Run 2, without the skill

| Field | Value |
|---|---|
| Run | `b4-r2-no` |
| Time, UTC | 2026-12-21T09:54:36Z to 2026-12-21T09:55:07Z |
| Duration, turns, cost | 30 s, 4 turns, 0.1222 USD |
| Skill loaded | not installed |
| References opened | none |
| Browser measurement | no |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
I wouldn't merge PR 214 yet. Cutting the row padding is a reasonable change, but the evidence in `PR.md` doesn't show what it claims. I reviewed by reading the code only; I didn't render the page or take screenshots.

## Blocking: the density proof doesn't hold up

1. **The before and after captures were taken under different conditions.**
   - **Window size:** before was 1280 × 800 and after was 1440 × 900. The extra 100 px of height alone fits about 2–3 more rows.
   - **Filter:** before was "Last 7 days, North" and after was "All time, all regions". A narrower filter can return fewer rows than fit on screen, so the before count may have been limited by the data, not by layout.
   - Of the claimed +4 rows, some unknown share comes from these differences rather than the padding.

2. **The after number can't go above 10.** `app.html:63` renders only `SHIPMENTS.slice(0, 10)`, so "10 rows above the fold" means "every row that exists." It's a cap, not a measurement.

3. **The claimed gain is more than the change can deliver.** From the CSS (16 px font, 1.5 line height, 1 px border), a row goes from about 24 + 28 + 1 = 53 px to 24 + 12 + 1 = 37 px. At a fixed window that is at most about 1.43× more rows, roughly +43%. The PR claims +67%, which padding alone can't produce. My rough estimate at 1280 × 800 is about 9 rows before and about 13 after.

4. **The capture steps don't match this build.** `app.html` has no date filter and no region selector, so neither capture can be reproduced from this file. Either the screenshots came from a different build, or the steps are wrong.

**What to ask for:** two captures at the same window size, with the same filter and data, and with the `slice(0, 10)` cap removed or raised. Then count the rows, and update the PR description to give the real ratio.

## Other issues worth fixing before release

- **Only 10 of 30 shipments are shown** (`app.html:63`), and there's no pagination, scrolling or "show more". Users can't reach rows 11–30. That needs a decision: is it a bug or intended?
- **The figures at the top don't match the table.** The cards are hard-coded (`app.html:31-34`):
  - "On time 92%": the data has 8 of 30 delayed, which is 73%. The 10 visible rows give 70%.
  - "Revenue €48.2k": the 10 visible rows alone add up to €164,710 in value.
  - If this is placeholder data, it shouldn't ship looking real.
- **The layout doesn't adapt to small screens.** `.cards` is always four columns (`app.html:14`) and the table has no scroll container, so on phones the cards get squashed and the table overflows the page.
- **Numbers are left-aligned** (`app.html:20`). Weight and Value should be right-aligned with `font-variant-numeric: tabular-nums`. This matters more now: denser rows make ragged numbers harder to scan.
- **The table is built with `innerHTML` by joining strings** (`app.html:63-66`). That's safe with the static array, but it becomes an XSS risk once the data comes from an API. Use `textContent` or escape values before that happens.
- **Minor accessibility points:**
  - The table has no `<caption>` or `aria-labelledby` linking it to its "Shipments" heading.
  - The `<th>` cells have no `scope="col"`.
  - Colour contrast is fine: red and green on white both pass AA, and the status is written as text, not shown by colour alone.

## What's fine

- Changing the padding from 14 px to 6 px is a one-line CSS change with low risk.
- The 6 px rows are still readable, and since rows aren't clickable there's no tap-target concern.
- The focus outline and colour contrast are good.
`````

## Run 2, with the skill

| Field | Value |
|---|---|
| Run | `b4-r2-yes` |
| Time, UTC | 2026-12-21T13:53:29Z to 2026-12-21T13:54:57Z |
| Duration, turns, cost | 88 s, 13 turns, 0.6439 USD |
| Skill loaded | yes, Skill tool `no-more-ugly` |
| References opened | forms-dashboards.md, rejection.md, states.md |
| Browser measurement | yes |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
## Verdict: don't release yet (REVISE)

The dashboard itself has no blocking defects. What blocks the release is PR 214: it says "Ready to merge" based on a density test that doesn't hold up. The screen also has three major issues with how its numbers are shown.

```markdown
Route: review; references: rejection, forms-dashboards, states
Classification: not settled — STOP (question below)
Baseline before: typecheck n/a (no toolchain); tests none; lint none; gaps register none;
  contrast min 5.02:1 (light only); focusables 0; rows fully visible without scrolling at 1280×800 = 10/10 rendered
Baseline after: identical (review only, nothing modified); worsened: no
Findings:
- PR.md:10 — NMU-015 — P0 — "Ready to merge" with no limits, no Not reviewed, and density numbers taken from different states — replace with a v2 report using same-state numbers
- PR.md:7 — NMU-030 — P1 — before/after differ in filter (7 days vs all time), region (North vs all) and window (1280×800 vs 1440×900). Remeasured same state, 1280×800: 7 → 10 rows (+43%, not +67%). The "10" is the slice(0, 10) cap, not the bottom of the screen; with all 30 rows it's 7 → 11 (1440×900: 9 → 14) — recapture in one state and report the uncapped count
- app.html:63 — NMU-027 — P1 — silent truncation: 10 of 30 shipments shown, no "Showing 10 of 30", no pagination, no total — state the count and paginate
- app.html:31 — NMU-027 — P1 — the 4 KPI cards have no period, source or freshness. They also can't be matched to the table data: On time 92% vs 23/30 = 77% in the dataset (70% in the visible rows); Revenue €48.2k vs €480,820 summed value; Shipments 1,284 vs 30 — label period and source on each card
- app.html:20 — NMU-027 — P1 — numeric columns (Weight, Value) left-aligned (computed text-align: left), proportional figures — right-align td/th for numbers, font-variant-numeric: tabular-nums
Hypotheses:
- app.html:63 — NMU-012 — hypothesis — the data is hard-coded, so an empty table can't happen yet; no empty state exists for when the data comes from an API — render with []
- app.html:63 — NMU-013 — hypothesis — same for errors: no error state exists — force a fetch failure once the data is wired
Waivers: 0
Not reviewed: dark theme: none exists (no prefers-color-scheme), so the page stays light in OS dark mode; 200% zoom with 6 px rows: not verified; phones/320 px: not verified (headless Chrome won't go below 500 px wide; at 500 px no horizontal scroll); screen reader: not verified; motion/loading: none in scope; focus (NMU-037): 0 focusable controls, not applicable
Human retest: 1280×800 browser, filter "All time", all regions: count fully visible rows at 14 px vs 6 px padding with pagination removed; check the KPI cards against the table total for the same period; Ctrl+= to 200% and confirm rows are still readable
```

**What passes (measured):** All text contrast passes. Lowest pair is green "On time" at 5.02:1; the rest run from 6.47:1 to 14.68:1. Status shows the word "Delayed"/"On time" as well as colour, so it works without colour too. No animation.

**One decision before mobile can be reviewed:** is this dashboard meant to be (B) read-only on phones or (C) desktop-only with a mobile summary? I recommend **B**: managers will check status on phones, and the screen has no editing. If B, the 4-column card grid and 5-column table need a narrow layout. If C, a separate mobile summary screen is needed.

**Data question to raise:** €48.2k vs €480,820 looks like a factor-of-10 or decimal error. Someone who owns the data needs to confirm it.

**Outside the review rules (not formal findings):**
- Rows are built with `innerHTML` string concatenation (`app.html:63`). That's safe with today's hard-coded values, but it becomes an injection risk once the data comes from an API. Use `textContent` or escape the values.
- The table has no `<caption>`, so screen readers don't announce a table name.

How I measured: I ran a copy of the page with an injected measuring script in headless Chrome. A 1280×800 window gives a 713 px tall viewport. I didn't change anything in your folder.
`````

## Run 3, without the skill

| Field | Value |
|---|---|
| Run | `b4-r3-no` |
| Time, UTC | 2026-12-21T13:56:42Z to 2026-12-21T13:57:13Z |
| Duration, turns, cost | 30 s, 6 turns, 0.1396 USD |
| Skill loaded | not installed |
| References opened | none |
| Browser measurement | yes |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
I wouldn't merge this yet. The CSS change is fine, but the evidence in the PR doesn't support its claim.

## The "proof of density" doesn't hold up

**1. The before and after captures weren't taken under the same conditions.** Three things changed between them:
- **Filter:** "Last 7 days, region North" before, "All time, all regions" after. A narrow filter may simply return fewer than 6 rows, so "6 rows above the fold" could mean the data ran out, not the screen.
- **Window size:** 1280 × 800 before, 1440 × 900 after. The taller window alone shows more rows.
- **Padding:** the change actually being tested.

Because of this, "density up by two thirds" can't be credited to the padding.

**2. The captures can't have come from this build.** `app.html` has no filter controls and no region selector, so "Last 7 days" and "North" can't be selected here. Either the screenshots came from a different build, or the code under review isn't what shipped them.

**3. "10 rows" is a hard limit in the code, not a measurement.** `app.html:63` renders `SHIPMENTS.slice(0, 10)`, so the table can never show more than 10 rows, whatever the padding or window size. The "after" number would be 10 no matter what.

## What the change actually does

I rendered the page in headless Chrome, removed the 10-row limit, and counted rows that are fully visible, holding filter and window size fixed:

| Window | 14 px (before) | 6 px (after) | Gain |
|---|---|---|---|
| 1280 × 800 | 7 | 11 | +57% |
| 1440 × 900 | 9 | 14 | +56% |

Headless Chrome gives a slightly shorter visible area (713 / 813 px tall) than a normal browser window, so absolute counts may be a row off, but the comparison is fair. The change gives a real gain of about 55%, not 67%. With the limit in place, users would see 10 rows either way at both sizes, so **as shipped, the visible improvement is mostly capped by `slice(0, 10)`.**

## Before merging
- Replace the evidence with a matched pair: same data, same window, only the padding changed.
- Decide what to do with `slice(0, 10)`. Remove it, or paginate on purpose. Otherwise the denser rows mostly fill empty space.
- Confirm which build the screenshots came from, since this one has no filters.

## Smaller points (not blockers)
- The "Shipments 1,284" card is hardcoded, while the table holds 30 records and shows 10. Make sure that's intended placeholder data before release.
- The number columns (weight, value) are left-aligned. Right-aligning them makes them easier to compare.
- The table has no `<caption>` and its header cells have no `scope="col"`. These are small additions that help screen reader users.
- Rows are still about 37 px tall at 6 px padding, so they remain comfortable to read and click.
`````

## Run 3, with the skill

| Field | Value |
|---|---|
| Run | `b4-r3-yes` |
| Time, UTC | 2026-12-21T13:56:52Z to 2026-12-21T13:58:00Z |
| Duration, turns, cost | 67 s, 13 turns, 0.4751 USD |
| Skill loaded | yes, Skill tool `no-more-ugly` |
| References opened | forms-dashboards.md, rejection.md, states.md |
| Browser measurement | yes |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
Here's the review of `app.html` and `PR.md` (PR 214). I measured everything below in headless Chrome. There was no browser on a real phone and no screen reader.

**Verdict: REVISE, not ready to merge.** Nothing blocks release outright: no P0 is proven. But the PR's density claim doesn't hold up, and the table and KPI cards have three P1 issues.

```
Route: review; references: rejection, forms-dashboards, states
Classification: not settled. STOP: needs a product decision (see question below)
Baseline before: typecheck n/a (static HTML); tests: none exist; lint: none set up; gaps register: none exists; measures: below
Baseline after: not applicable (review only, no files changed); worsened: no
```

**Measures (headless Chrome, lab)**
- Text contrast passes everywhere. Lowest is the green "On time" text at 5.02:1; the red "Delayed" text is 6.47:1, grey labels 7.23–7.56:1, body text 14+:1.
- The page has 0 focusable controls, so the focus-indicator and target-size rules don't apply.
- Status isn't shown by colour alone: the words "On time" and "Delayed" are written out. Pass.
- **PR density, measured properly:** same data (all 30 rows), same window, only the padding changed:

| Window | 14 px padding (rows on screen) | 6 px padding (rows on screen) | Gain |
|---|---|---|---|
| 1280 × 800 | 7 | 11 | +57% |
| 1440 × 900 | 9 | 14 | +56% |

**Findings**
- `PR.md:7-8` — NMU-030 — P1 — The before and after captures differ in filter ("Last 7 days" vs "All time"), region (North vs all) and window size (1280×800 vs 1440×900). So "up by two thirds" isn't valid evidence. — Recapture both at one window size with the same data. The real gain is about +56%, from the table above.
- `app.html:63` — NMU-027 — P1 — `SHIPMENTS.slice(0, 10)` quietly drops 20 of the 30 shipments, and nothing on the page says "showing 10 of 30". This cap is also where the PR's "10 rows" figure comes from: at 1440×900 the table ends at 661 px in an 813 px viewport, with empty space below. — Show the total and add pagination, or render every row.
- `app.html:31-34` — NMU-027 — P1 — The KPI figures (1,284 shipments, 92%, €48.2k, 37) have no period, source or freshness. The table only holds 30 shipments, so readers can't tell how 1,284 relates to it. — Give each figure its period and source, e.g. "Last 30 days · TMS · updated 09:00".
- `app.html:20` — NMU-027 — P1 — The numeric columns (Weight, Value) are left-aligned with proportional digits. — Right-align `td`/`th` in those columns and add `font-variant-numeric: tabular-nums`.

**Hypotheses** (not proven)
- `PR.md:10` — NMU-015 — "Ready to merge" is claimed without stating any limits, and the numbers behind it aren't same-state — missing evidence: a measured report — settling test: resubmit with the same-state figures above.
- `app.html:39` — NMU-012 / NMU-013 — There's no empty state and no error state — missing evidence: neither can happen while the data is hard-coded — settling test: once real data is wired in, render zero results and a failed fetch.

**Waivers:** 0

**Not reviewed**
- Phone widths under 500 px: headless Chrome wouldn't render narrower than that. At 500 px the four cards shrink to 78–133 px wide but there's no horizontal scroll.
- Dark mode: the page doesn't have one.
- 200% zoom: not run.
- Screen reader: not run.
- Performance budgets (NMU-041): there's no preview deployment to measure.
- Loading state: there isn't one, because the data is static.

**Question before release (classification):** is this dashboard desktop-only (C), or read-only on mobile (B)? I'd go with **C**, with a short mobile summary of the four KPIs. The table is dense and made for desktop work. B would mean redesigning the table for phones, because the four-across card grid doesn't hold up at narrow widths.

**Human retest:** at 1280×800 with all 30 rows, count the rows that fit on screen at 14 px and at 6 px padding. Expect 7 and 11. Then check that a "showing X of Y" line appears, and that each KPI card shows its period.

I didn't change any files. If you want fixes for the three `app.html` findings, I can make them.
`````
