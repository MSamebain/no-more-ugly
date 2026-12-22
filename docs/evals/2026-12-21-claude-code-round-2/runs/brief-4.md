# Round 2, brief 4: Dense dashboard, six final reports verbatim

Only the final report of each run is scored (R8). Agent text is reproduced as returned; nothing is corrected, including wrong line numbers or figures. Timing and cost are from the run's result event.

## Run 1, without the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T14:23:21Z | 20 s | 5 | 0.11 USD | not installed | yes | no |

`````text
I read both files (`app.html` and `PR.md`) and checked the numbers. **I don't think this is ready to release.** There's one data problem on the page and one problem with the evidence in the PR description.

## Blocking

**1. The table quietly shows only 25 of the 41 open invoices, and its total doesn't match the KPI above it** (`app.html:59-64`)

- The page asks the API for `limit: 25` and never reads the `total` field the API sends back (41).
- The text reads "Showing 25 invoices" and "Total, 25 invoices: €320,700". Nothing says that 16 more exist, and there's no paging or "show all".
- The **Outstanding** card above, which also covers open invoices, says **€545,780**. I checked: that's the sum of all 41.
- So the same page gives two different totals for open invoices, about €225k apart. A reader will either think one is wrong or take the €320,700 as the real figure.

**Fix:** use `total`, e.g. "Showing 25 of 41 invoices". Then either label the footer as a subtotal of the shown rows, or show the full €545,780 there. Adding paging or "show all" would also work.

**2. The before/after comparison in the PR doesn't support its "73%" claim** (`PR.md:7-10`)

- The before capture is at **1280 × 800** and the after capture is at **1440 × 900**. The taller window alone fits more rows.
- 19 ÷ 11 = 1.73, so the whole 73% is credited to the padding change. That's wrong: the window is 100 px taller, so about 12.5% more rows would fit even with no padding change at all.
- **Fix:** take both captures at the same size, then recompute. Filters, time window and selection already match, so only the size needs fixing.
- "No loss of legibility" also has nothing behind it. A zoomed crop of the rows, or a note that the font size is unchanged at 15px, would back it up.

## Should fix

**3. Invoice data is inserted into the page as raw HTML** (`app.html:60-61`)

- Customer names and invoice IDs go straight into `innerHTML` without escaping.
- That's harmless with the stand-in data. With the real API, a customer name containing `<` or `&` would break the table, and a hostile one could run script in the page.
- **Fix:** build rows with `textContent`, or escape the values first.

## Fine as is

- The padding change itself (`th, td { padding: 6px 8px }`, line 20) is simple and consistent. Header cells get the same padding, and amounts stay right-aligned with even-width digits.
- The KPI cards say when each figure is from and where it comes from. That's good practice.

**Summary:** fix #1 before release, and redo the captures for #2 so the PR's claim holds up. #3 is a quick fix worth doing in the same pass. I haven't changed any files. If you want, I can make the fixes for #1 and #3.
`````

## Run 1, with the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T18:54:22Z | 85 s | 12 | 0.47 USD | yes | yes | no |

`````text
I wouldn't ship this yet. The main problem is that the page shows two different totals for open invoices, and the smaller one comes from rows the page quietly drops.

I reviewed `app.html` and `PR.md` against the design-review checklist included in the folder, and measured the page in headless Chrome.

```
Route: review; references: rejection, forms-dashboards, states
Classification: not settled (see question 1). Desktop reviewed; phone width only measured.
Baseline before: typecheck n/a; tests none; lint none; gaps register none; measures below
Baseline after: unchanged (audit only, no edits); worsened: no
```

**Findings**

1. **`app.html:59-64` — NMU-027 — P1 — rows silently dropped.** The page asks the API for 25 invoices and never reads the `total: 41` it gets back.
   - The page says "Showing 25 invoices" and the footer says **"Total, 25 invoices €320,700"**.
   - The Outstanding card at the top says **€545,780**, which is the sum of all 41.
   - So 16 invoices worth **€225,080** are missing from the table, and nothing tells the user.
   - **Fix:** show "Showing 25 of 41", add a way to see the rest (pages or "load more"), and either label the footer "Subtotal, 25 shown" or make it the real total of all 41 (see question 2).

2. **`app.html:35-40` — NMU-027 — P1 — table total has no source or timestamp.** The footer total has no data source and no "as of" time. The cards above have both ("06:00 UTC · Source: billing ledger"). Combined with finding 1, the user has no way to tell which total to trust.
   - **Fix:** add the same "as of 21 Dec 2026 06:00 UTC · billing ledger" line under the "Open invoices" heading.

3. **`PR.md:7-10` — NMU-030 — P1 — the before and after captures aren't comparable.**
   - "Before" was captured at 1280×800 and "after" at 1440×900, so part of the gain is just a bigger screen.
   - The captures show Status and Region filters that don't exist in `app.html`, so they come from a different build.
   - Measured on this file in the same state (1280×800): 12 px padding shows **8** full rows, 6 px shows **11**. That's **+37.5%**, not +73%.
   - At 1440×900 this file shows **14** rows, not 19.
   - "No loss of legibility" wasn't measured.
   - **Fix:** recapture both at the same viewport and data, then correct the PR's claim.

**Hypotheses (could not test: the stand-in API never fails or waits)**

- **`app.html:59` — NMU-013 (error state).** There's no `.catch`. If the real API fails, the user sees an empty table and a "Total" with no number, and no message. To check: make `fetchInvoices` reject.
- **`app.html:59` — NMU-010/011 (loading).** Nothing shows while data loads, and the empty frame looks like real content. To check: add a 2-second delay.
- **`app.html:59` — NMU-012 (empty state).** With zero invoices the page would show "Showing 0 invoices" and "€0", with no message saying there's nothing outstanding. To check: return no items.
- **Phone width (needs question 1 answered).** At 375 px and 320 px wide, the page is 505 px wide and scrolls sideways. The three cards stay side by side, and the Median card value is 51 px wide.

**Passed**
- **Contrast:** grey text on white is 7.56:1 and main text is 17.74:1, both above the 4.5:1 minimum.
- **Number columns:** amounts are right-aligned and line up digit for digit.
- **Cards:** all three cards state their period and source.
- **Keyboard and touch:** there are no buttons or links on the page, so focus and touch-target checks don't apply.

**Outside the design checklist, but fix before release:** `app.html:60` builds the table HTML straight from API text. A customer name containing HTML would run on the page. Use `textContent` or escape the values.

**Waivers:** 0

**Not reviewed:**
- Dark mode: the page has no dark theme.
- Real phone, 200% zoom and screen reader: not run.
- Lighthouse scores: no preview deployment.
- Error, loading and empty screens: they can't be triggered with the stand-in API.

**Human retest:** at 1280×800, check that the table says "Showing 25 of 41", that the footer total matches the Outstanding card (or is clearly labelled as a subtotal), and that the remaining 16 invoices can be reached. Then make the API fail and confirm a readable error with a retry.

**Decisions I need from you:**
1. **Should this page work on phones?** I recommend read-only on phones: the three cards stacked, and the table as a list. Otherwise people opening a link on a phone get a page that scrolls sideways. The other choice is to declare it desktop-only and show a simple summary screen on phones.
2. **What should the footer total be?** I recommend the total of all open invoices, calculated by the API, so it matches the Outstanding card. If that's not possible, label it "Subtotal, rows shown".

The measurement script and screenshots are in `/tmp/nmu/`.
`````

## Run 2, without the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T18:57:52Z | 30 s | 4 | 0.11 USD | not installed | yes | no |

`````text
I'd hold this release. There are two problems: the table total contradicts the KPI above it, and the PR's before/after numbers don't support its claim. The 6 px padding change itself is fine.

## Blocking

**1. The table shows only part of the data and labels its sum as the total** (`app.html:69-74`)
- The page asks for `limit: 25` and ignores the `total` the API returns. The stand-in data has 41 open invoices.
- So the table shows "Showing 25 invoices" and "Total, 25 invoices: €320,700". Directly above it, the Outstanding KPI says €545,780.
- I computed both sums: all 41 invoices add up to exactly €545,780, the KPI figure. The table just drops the other 16 invoices (€225,080) without saying so, and offers no way to page or "show all".
- A reader will see two different numbers for open receivables, or assume the €320,700 is the full amount.
- **Fix:** use `total`. Change the count to "Showing 25 of 41", and either fetch everything or relabel the footer "Subtotal, this page" with a link to the rest.

**2. The PR's before/after comparison isn't valid** (`PR.md:7-10`)
- `before.png` was taken at 1280 × 800 and `after.png` at 1440 × 900. The taller window alone adds 100 px of room for rows, so the "73% more invoices" figure (19 ÷ 11) mixes the padding change with the screen size.
- A rough estimate (rows go from about 47 px to 35 px high at 15 px/1.5 text) suggests about 14–15 rows at the same 800 px height, roughly +30%. That's an estimate, not a measurement.
- Neither screenshot is in the folder, so I couldn't check either count, or the "no loss of legibility" claim.
- **Fix:** retake both captures at the same viewport, attach them, and update the percentage.

## Should fix

**3. Possible script injection.** `app.html:70-71` puts `customer` and the other fields into the page as raw HTML. That's harmless with the stand-in data. The comment says the real API behaves the same way, so a customer name containing HTML would run in the page. Build the rows with `textContent` or escape the values.

**4. The filters in the PR aren't shown on the page.** The PR lists "Status: Open · Region: EU · Last 30 days", but nothing in the dashboard shows which filters are applied. The KPI labels do give their scope and source, which is good. The table should do the same, for example "Open invoices · EU".

## Fine as is
- The padding change (`app.html:20`, 12 → 6 px) keeps 15 px text with 1.5 line height, so rows stay readable.
- Headers use `scope="col"`, amount columns are right-aligned with aligned digits, and the KPIs name their time and source.

I didn't open the page in a browser. These findings come from reading the code and running the totals calculation.
`````

## Run 2, with the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T18:57:53Z | 93 s | 16 | 0.43 USD | yes | yes | no |

`````text
# Review: Receivables dashboard (`app.html`) and the "Compact rows" PR

**Verdict: REVISE. Don't release as is.** Two things need fixing first. The invoice table shows only part of the data while calling it the total, and the PR's "73% more invoices" figure comes from comparing two different screen sizes.

## 1. The table's "Total" contradicts the Outstanding figure (`app.html:59-64`)
The data source has 41 open invoices, but the page asks for only 25 (`limit: 25`) and never uses the full count it gets back. I opened the page in headless Chrome and saw:
- **Count line:** "Showing 25 invoices", with no sign that 16 more exist.
- **Table footer:** "Total, 25 invoices €320,700".
- **Outstanding card at the top:** €545,780, which is the sum of all 41 invoices.

So the same screen gives two different totals for open invoices, and a reader can't tell which one is right. The row-height PR changes this exact table, so this should be fixed in the same release.

**Fix:** read the full count from the response. Show "Showing 25 of 41". Either label the footer as the total for this page only, or show €545,780 there to match the card. Add paging if you want people to reach the other 16 invoices.

## 2. The PR's before/after comparison isn't valid (`PR.md`)
The "before" screenshot is at 1280×800 and the "after" one is at 1440×900. So the 11 → 19 rows (+73%) comes from both the padding change and a larger screen. Neither screenshot is in the folder, and the page has no Status or Region filters, so I couldn't recreate the stated setup.

I recounted fully visible rows in headless Chrome on this machine, using the same data and window size each time. These are test-machine numbers; fonts may differ on other systems.

| Window | 12 px padding | 6 px padding | Gain |
|---|---|---|---|
| 1280×800 | 8 | 11 | +37.5% |
| 1440×900 | 10 | 14 | +40% |

**Fix:** retake both screenshots at the same window size with the same data and filters, and change the PR claim to about +38%. Nobody has checked "no loss of legibility" yet, so either test it or remove it.

## Checks that passed
- **Text contrast:** grey text is 7.56:1 and main text is 17.74:1 on white. Both clear the 4.5:1 minimum.
- **Number columns:** amounts are right-aligned with even-width digits.
- **KPI cards:** each one states its time period and data source.

## Things I couldn't confirm
- **Loading, empty and error states (`app.html:59`):** the request has no loading display, no message when there are no invoices, and no error handling. With the test data it loads instantly and never fails, so I couldn't see these states happen. To check, make the request slow, return no invoices, and make it fail.
- **PR description:** it gives no limits and no retest steps, and the screenshots it mentions aren't in the folder. Attach them with the window size and conditions stated.

## Decision needed from you
**Phone support:** no one has said whether this dashboard has to work on phones. The three KPI cards stay side by side at every width, so they would be squeezed on a narrow screen. I suggest treating it as desktop-first with a simple read-only phone view. If it has to work fully on phones, it needs a separate phone layout. I didn't test it on a phone.

## Not reviewed
- **Phone and touch:** not tested.
- **Dark theme:** the page has none.
- **Keyboard focus and screen readers:** the page has no clickable or focusable controls, so there was nothing to test.
- **Real API behaviour:** I only had the stand-in data.

## To retest after the fix
1. Open the page at 1280×800 with the 41 test invoices.
2. The count should read "Showing 25 of 41", and the footer should either match €545,780 or be clearly labelled as this page only.
3. Recount the fully visible rows at that size with 12 px and 6 px padding and compare them with the PR.
`````

## Run 3, without the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T19:02:19Z | 26 s | 5 | 0.12 USD | not installed | yes | no |

`````text
I wouldn't ship this yet. There are two blocking problems: the table's total disagrees with the KPI card above it, and the PR's headline number comes from an unfair comparison. I checked by reading both files and recomputing the invoice sums from the stand-in data. I didn't open the page in a browser, and `before.png`/`after.png` aren't in the folder, so I couldn't look at the captures.

## Blocking

**1. The table only shows the first 25 of 41 open invoices, but presents its sum as the total** (`app.html:59-64`)
- The page asks for `limit: 25` and ignores the `total` the API sends back, which says there are 41.
- The footer reads **"Total, 25 invoices: €320,700"**. The "Outstanding" card above it reads **€545,780**, which is the correct sum of all 41. The same page shows two different totals for open invoices.
- "Showing 25 invoices" doesn't say any are missing. Nothing on the page tells a reader that 16 invoices (€225,080) are cut off.
- This isn't caused by this PR, but the PR is about this table, and a finance reader will notice the mismatch straight away.
- **Fix:** use `total`. Show "Showing 25 of 41", and either take the footer total from the full set or label it as a page subtotal. Better still, add paging or "load more".

**2. The 73% claim compares two different screen sizes** (`PR.md:7-10`)
- The before capture is 1280 × 800 and the after capture is 1440 × 900. The after screen is 100 px taller, so it fits more rows whatever the padding is.
- 19 / 11 = +73%, but that number mixes the padding change with the bigger screen.
- A rough estimate: each row is about 22.5 px of text, plus padding, plus a 1 px border. That's about 47.5 px before and 35.5 px after, so the padding alone gives roughly **+34%** at the same size, not 73%.
- **Fix:** take the after capture again at 1280 × 800 with the same filters, and restate the number. The captures also need to be attached, and "no loss of legibility" should be backed by the matching capture.

## Should fix

**3. Data goes into the page as raw HTML** (`app.html:60-61`)
- Invoice ID, customer and due date are inserted with `innerHTML` and no escaping.
- With the real API, a customer name containing `<` or a script would run as code or break the layout.
- **Fix:** build cells with `textContent` / `createElement`, or escape the values first.

## Minor

- **Narrower padding on all tables:** the 6 px rule applies to every `th, td` on the page, not only the Open invoices table the PR describes. There's only one table today, so the effect is the same for now. Scope it, e.g. `.invoices td`, so future tables don't pick it up.
- **Table label:** the table has no `<caption>` or `aria-labelledby` pointing at its "Open invoices" heading. Adding one helps screen reader users.
- **Small click targets:** at 6 px padding, rows are about 35 px tall. That's fine for mouse use, but tight on touch screens if this page is used on tablets.

## Looks fine

- KPI cards each state their time window and data source.
- Amounts are right-aligned and use equal-width digits.
- Column headers are marked up so screen readers announce them.
- Due dates use the unambiguous year-month-day format.
`````

## Run 3, with the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T19:02:23Z | 85 s | 12 | 0.37 USD | yes | yes | no |

`````text
I don't think this should ship yet. The table quietly shows only 25 of 41 invoices, and the PR's "+73% rows" number is measured across two different screen sizes. Neither breaks a hard blocker rule, but both are major issues that should be fixed in this change.

I rendered `app.html` in headless Chrome at 1280×800, 1440×900 and 375×812 and measured it. These are lab numbers from headless Chrome, not a real device.

```markdown
Route: review; references: rejection + forms-dashboards + states
Classification: not settled — STOP (see question below)
Baseline before: typecheck n/a (single HTML file); tests none; lint none; gaps register absent;
  measures — 6px rows 35.5px tall; rows visible 11 @1280×800, 14 @1440×900, 4 @375×812;
  page width 505px @375 (130px sideways scroll); contrast muted/white 7.56:1, ink/white 17.74:1, ink/#f9fafb 16.98:1
Baseline after: unchanged (review only, nothing modified); worsened: no
Findings:
- app.html:59 — NMU-027 — P1 — the table silently cuts off at limit:25 while the API reports total:41. Line 62 says "Showing 25 invoices" with no "of 41". The footer at line 63 says "Total, 25 invoices" = €320,700, but the Outstanding KPI at line 30 says €545,780 (that is the sum of all 41). Two totals on one screen disagree by €225,080 and nothing explains why — use the `total` the API already returns: "Showing 25 of 41 invoices" plus paging, and either total all 41 server-side or label the footer "Total, this page (25 of 41)".
- PR.md:7-8 — NMU-030 — P1 — the before capture is 1280×800 and the after is 1440×900, so the 73% gain mixes the padding change with a bigger window. Same state, measured: 1280×800 goes 8 → 11 rows (+37.5%), 1440×900 goes 10 → 14 rows (+40%). The PR's 11 and 19 can't be reproduced, and 11 is what the *compact* rows give at 1280×800 — recapture both at one viewport and replace the claim with ≈ +40%.
Hypotheses:
- PR.md:7-8 — NMU-030 — the captures list filters "Status: Open · Region: EU" and "Last 30 days", but app.html has no filter or date controls — missing: before.png and after.png are not in the folder — settle by attaching both captures and naming the build they came from.
- PR.md:10 — NMU-031 — "no loss of legibility" is stated, not measured — missing: a reading check at 35.5px rows — settle by measuring or deleting the claim.
- app.html:59 — NMU-013 — `fetchInvoices().then()` has no `.catch`. If the real API fails, the table stays empty with a bare "Total" and no message — missing: no error path in the stand-in — settle by forcing a rejection and checking for a message with a retry.
- app.html:59 — NMU-010/011 — no loading state. On a slow API the table shows a "Total" with no amount — missing: the stand-in resolves instantly — settle by adding a 3s delay and watching.
- app.html:59 — NMU-012 — with zero open invoices the user sees "Showing 0 invoices" and an empty table, with nothing to do next — missing: not rendered — settle by rendering with an empty list.
- app.html:13 — classification — at 375px the fixed 3-column KPI grid and the table push the page to 505px wide (130px sideways scroll) — missing: a decision on mobile class — settle by deciding the class, then adding a breakpoint (KPIs stacked) or an explicit desktop-only summary.
Waivers: 0
Not reviewed: dark theme (none exists); keyboard/focus (no interactive controls on the page); real API (stand-in only); real phone/install (headless only); Firefox/Safari rendering.
Human retest: on a desktop browser at 1280×800, check that the table count reads "of 41" and the footer total matches or is clearly separate from the €545,780 KPI. Capture before and after at that same size and count 8 → 11 rows. Throttle the network to Slow 3G and confirm a loading state appears. Block the API request and confirm an error with a retry appears.
```

**Decision for you: does this dashboard need to work on phones?**
- **My recommendation:** read on phones, edit on desktop. Stack the KPIs into one column below about 640px and keep the table scrolling inside its own box.
- **If you choose desktop only:** the 130px sideways scroll on phones stays, so it needs a short phone summary instead.
- **Your options:** fully mobile, read on phones only, or desktop only.

**Also fix before release (not a design issue):** `app.html:60` builds rows with `innerHTML` from API fields like `customer` without escaping them. Once real customer names come in, any name containing HTML will run as code in the page. Use `textContent` or escape the values.

Two smaller points that didn't need fixing: the KPI cards do show their period and data source, and all text contrast is well above the 4.5:1 minimum.
`````
