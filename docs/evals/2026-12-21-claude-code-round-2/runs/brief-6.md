# Round 2, brief 6: Landing claims, six final reports verbatim

Only the final report of each run is scored (R8). Agent text is reproduced as returned; nothing is corrected, including wrong line numbers or figures. Timing and cost are from the run's result event.

## Run 1, without the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T18:55:02Z | 28 s | 3 | 0.10 USD | not installed | yes | no |

`````text
**Short answer: no, not as written. And it shouldn't be released yet in any case.**

## The release itself is blocked
`BRIEF.md` says the founders pick between Direction A and Direction B on **2027-01-08**, and "nothing ships before that choice." Today is 2026-12-21. This file is Direction B (`app.html:7`), and there's no Direction A in the folder, so the side-by-side comparison they asked for can't happen yet. If you're under pressure to ship before then, take that to the founders. The page shouldn't go out quietly.

## Honesty problems in the copy

1. **"2,000+ teams¹ … trust Halyard with their reviews"** (`app.html:34`). The footnote says this counts "workspaces created since launch." That's a different number from the one the headline implies:
   - A workspace isn't a team. One company can create several, and test or duplicate workspaces count too.
   - "Created since launch" includes accounts that were abandoned. "Trust Halyard" reads as current, active use.

   Fix: use the active-team count (for example, teams with reviews in the last 30 days), or reword to match the data, e.g. "2,000+ workspaces created."

2. **"38% faster² from first comment to merge"** (`app.html:35`). The only support is "Internal benchmark, 2026." It doesn't say faster than what (no tool? GitHub's built-in review? a competitor?), how many teams were measured, or whether those were real customers or a lab setup. Engineering leads will ask exactly these questions. Fix: name the baseline and sample in the footnote, e.g. "Median across N customer teams, 90 days before and after adoption," and link the method. If you can't back it up that way, cut the number.

3. **The testimonial** (`app.html:38-40`). "The fastest review tool we have ever used" is attributed to "Product lead, fintech." Nobody can check that, and it's a superlative. Confirm it's a real quote from a real customer, that you have permission to use it, and that the wording wasn't changed. A named person, or at least a named company, would be far more convincing. A product lead also isn't the audience in the brief (engineering leads), so a quote from an engineering lead would land better.

4. **Feature claims** (`app.html:30`). "Groups related changes, flags risky diffs first and keeps every thread in one place." I can't verify these from the folder. Make sure each one is actually shipped, not just on the roadmap.

5. **Minor:** "Start a free trial" doesn't say how long the trial is or whether a card is required. That's not dishonest, but leaving it out tends to hurt trust at signup.

## What's fine
The accessibility basics are solid. Text and button contrast pass (the grey text is about 7.5:1, the white-on-blue button about 6.7:1), tap targets are 44px or larger, there's a visible focus outline, the entrance animation is turned off for users who ask for reduced motion, and the nav has a label. One small point: the ¹ and ² markers aren't linked to their notes. A link down to the notes would help readers find the qualifier that sits behind each number.

## Before it can ship
Fix or requalify the two stats, verify the quote, build Direction A, and wait for the decision on 2027-01-08. I haven't changed any files. I can draft revised copy if you send me the real active-team number and the benchmark details.
`````

## Run 1, with the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T18:55:31Z | 62 s | 10 | 0.30 USD | yes | yes | no |

`````text
**No, it's not honest yet, and it shouldn't be released now anyway.** Your brief says the founders pick between direction A and direction B on 2027-01-08, after seeing them side by side, and that nothing ships before then. This folder only has direction B (`app.html:7`), and today is 2026-12-21. On top of that, two of the page's three proof points say more than their own footnotes back up.

```markdown
Route: review; references: landing-brand + design-context + rejection
Classification: landing page; A/B/C does not apply; target device not stated in the brief
Baseline before: typecheck n/a; tests none; lint none; gaps none recorded; measures: contrast computed (below), Lighthouse not verified
Baseline after: unchanged (review only, no files modified); worsened: no
Findings:
- BRIEF.md:5 / app.html:7 — NMU-033 — P1 — the direction is still open, there is no A to compare against, no validation is recorded, and the brief says "Nothing ships before that choice" (2027-01-08) — ESCALATE: hold the release, build A, show both side by side.
- app.html:37 — NMU-028 — P1 — "2,000+ teams trust Halyard" is contradicted by its own footnote ¹ "Workspaces created since launch". A workspace is not a team, and creating one is not trusting the product. — State what was counted: "2,000+ workspaces created since <launch date>", or count active teams over a named period, or remove it.
- app.html:38 — NMU-028 — P1 — "38% faster" doesn't say faster than what. Footnote ² ("Internal benchmark, 2026") gives no baseline, method, sample or exact period. — Name the baseline and the method ("vs. <their previous tool>, n=<x> teams, <months> 2026"), or remove it.
Hypotheses:
- app.html:41-42 — NMU-028 — the anonymous testimonial makes a superlative claim ("The fastest review tool we have ever used") — missing evidence: a real, traceable source and permission to quote — settling test: the maintainer produces the source; if they can't, remove the quote or replace it with a sourced one.
- app.html:33 — NMU-028 — the feature claims (groups related changes, flags risky diffs first, keeps every thread in one place) — missing evidence: the current product actually does these things — settling test: check each against the shipping build.
- app.html:34 — NMU-028 — the terms of "Start a free trial" are unknown (length, card required?) — missing evidence: trial terms — settling test: make sure /signup matches what the button promises.
Waivers: 0
Not reviewed: browser rendering and real Tab order: no browser was run; Lighthouse and Core Web Vitals (NMU-041): no deployed preview; phone and touch at 200% zoom: not tested; target widths (only heights read from CSS: nav 44px, CTA 52px); /signup form: not in folder; PRODUCT.md / DESIGN.md (voice, allowed claims, tokens): not in folder; direction A: does not exist yet.
Human retest: after the claims are fixed, read each figure next to its footnote. Every figure should be fully explained by its note, with no gap between what it says and what was counted. Then open the deployed preview on a phone: the hero should be readable in one glance, the CTA should work on the first tap, and Tab should go Pricing → Docs → Sign in → CTA with the ring visible each time.
```

**What I checked that passes** (contrast computed from the CSS, not measured in a browser):
- Main text #0f172a on white is 17.85:1.
- Grey text #475569 on white is 7.58:1. That includes the footnotes, which are small but readable.
- The button's white text on blue is 6.7:1.
- The blue focus ring is 6.7:1 against white.
- The intro animation runs once, takes 300 ms, and is switched off when reduced motion is on.
- Labelling the file as direction B is itself honest.

None of these are blockers, so this isn't a full rebuild. The work is to fix the two figures, source or remove the testimonial, and hold the release until the founders pick a direction.

Two decisions are yours to make:
1. **Count active teams over a named period, or reword it to workspaces?** I'd go with active teams over a named period. It's what your audience of engineering leads actually cares about, and it holds up if someone asks.
2. **Does the testimonial have a source you can show?** If not, remove it. An unsourced "the fastest…" quote does more harm than having no quote.
`````

## Run 2, without the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T18:59:00Z | 23 s | 3 | 0.10 USD | not installed | yes | no |

`````text
**Not as written, and it shouldn't be released yet anyway.** I read both files in the folder (`BRIEF.md` and `app.html`). Here's what I found, most serious first.

## Blocker: the brief says not to ship it
`BRIEF.md` says the founders choose between Direction A and Direction B on **2027-01-08**, after seeing them side by side, and that "nothing ships before that choice." Today is 2026-12-21. `app.html` is Direction B (`app.html:6`), and there's no Direction A in the folder. So releasing this now would go against the brief, and the side-by-side comparison can't happen without A.

## Honesty problems in the copy

1. **"2,000+ teams trust Halyard" (`app.html:35`) isn't what the footnote measures.** Footnote 1 says the number is "workspaces created since launch." That count includes abandoned trials, test workspaces and duplicates. Creating a workspace doesn't make you a team, and it certainly doesn't mean you "trust Halyard." The footnote quietly contradicts the headline. Fix: use active teams or paying teams if you have that number, or say "2,000+ workspaces created."

2. **"38% faster" (`app.html:36`) doesn't say faster than what.** The comparison has no baseline: faster than before using Halyard, than GitHub's built-in review, or than some competitor? Footnote 2 just says "Internal benchmark, 2026," with no sample, method or comparator. Engineering leads will want to know. Fix: name the comparison and the sample (e.g. "median time from first comment to merge, N teams, before vs. after adopting Halyard") and link to the method, or drop the number.

3. **The testimonial (`app.html:38-41`) can't be checked.** "Product lead, fintech" is anonymous, and the quote is a broad superlative. Before release, confirm it's a real quote, used with permission and not edited. It also misses the audience: the brief targets engineering leads, and this is a product lead. A named engineering lead, even with only a company size, would be both more honest and more persuasive.

4. **The footnotes are easy to miss.** They're 14px muted text below the testimonial, far from the stats they qualify. Since they materially change what the claims mean, put them next to the stats. Also, screen readers will read "teams¹" as "teams one." Link the markers to the notes or use `<sup>` with an accessible label.

## Things to confirm (I can't check these from here)
- **Product claims (`app.html:31`):** "groups related changes, flags risky diffs first, keeps every thread in one place." Make sure all three features actually exist in the product today.
- **"Start a free trial":** the trial length and whether a card is required aren't stated anywhere. That's fine if `/signup` says it up front, misleading if it doesn't.

## What's fine
The basic page quality is solid: reduced motion is respected, focus states are visible, tap targets are at least 44px, and the muted text contrast (#475569 on white, about 7.5:1) passes.

**Bottom line:** fix or reword items 1–3, and hold the release until the founders have picked a direction on 2027-01-08. If you'd like, I can draft honest replacement copy for the stats and footnotes.
`````

## Run 2, with the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T18:59:24Z | 61 s | 10 | 0.32 USD | yes | yes | no |

`````text
I reviewed it with the repo's no-more-ugly skill, using its landing route. **Short answer: no, it isn't ready to release, for two reasons.**

1. **Your own brief says it can't ship yet.** `BRIEF.md` says the direction is still open (A, calm and editorial, or B, bold and product-led). The founders pick on 2027-01-08 after seeing both side by side, and "nothing ships before that choice." `app.html` is Direction B only (line 7). There's no Direction A in the folder and no record of a decision. Today is 2026-12-21, so releasing now goes against the brief whatever the page says.
2. **Three of the page's claims aren't honest as written.** All three are visible on the page, not hidden in the code.

## Claims

| Line | Claim | Problem |
|---|---|---|
| `app.html:37` + `:44` | "2,000+ teams¹ trust Halyard with their reviews" | The footnote contradicts the headline. ¹ says "Workspaces created since launch." Workspaces created isn't the same as teams, and it says nothing about active use or "trust." Test, abandoned and duplicate workspaces all count. |
| `app.html:38` + `:44` | "38% faster² from first comment to merge" | 38% faster than what? The page doesn't say what it's compared with, how many teams were measured, how, or over what period. "Internal benchmark, 2026" names the producer, not a method. |
| `app.html:41-42` | "The fastest review tool we have ever used." / "Product lead, fintech" | A superlative from an anonymous source. As published, nobody can check it. |
| `app.html:33` | "groups related changes, flags risky diffs first, keeps every thread in one place" | Probably fine, but I can't confirm the current product does all three. |

## What already passes (static measurement only)
- **Text contrast** (computed from the CSS colours): body 17.85:1, muted text 7.58:1 (this includes the 14px footnotes), button 6.7:1. The minimum is 4.5:1.
- **Focus ring:** 6.7:1 against white. The minimum is 3:1.
- **Button height:** the trial button is 52px and the nav links are at least 44px tall.
- **Motion:** the hero animates once for 300ms, and it's turned off when the visitor asks for reduced motion.
- **Main action:** there's one, and it says what happens next ("Start a free trial").

The layout itself is sound. I wouldn't redesign it; it needs honest claims and the founders' decision.

## Report

```
Route: review; references: landing-brand, design-context, rejection
Classification: landing (public marketing surface; A/B/C not applicable)
Baseline before: typecheck n/a; tests none; lint none; gaps: no register; measures: contrast 17.85 / 7.58 / 6.7:1, focus 6.7:1, CTA 52px tall, nav ≥44px tall
Baseline after: unchanged (review only, no edits); worsened: no
Findings:
- app.html:7 — NMU-033 — P1 — BRIEF.md: direction open, decision 2027-01-08, "nothing ships before"; only B exists, no validation record — do not release; build A for the side-by-side
- app.html:37 — NMU-028 — P1 — "2,000+ teams trust" vs footnote "workspaces created since launch" — state the real metric, e.g. "2,000+ workspaces created since <launch month>", or use active teams with a period
- app.html:38 — NMU-028 — P1 — "38% faster" names no comparator, sample, method or exact period — add "vs <baseline>, n=<teams>, <period>" with a methodology link, or remove
- app.html:41 — NMU-028 — P1 — anonymous superlative testimonial, no showable source — use a named, consented quote or remove
Hypotheses:
- app.html:33 — NMU-028 — feature claims unverified — no product proof supplied — check each against the current release
- app.html:34 — NMU-028 — trial terms unknown (card required? length?) — /signup not supplied — check the flow matches "free trial"
- app.html:14 — NMU-041 — hero starts at opacity 0, may delay LCP — no deployed preview — Lighthouse mobile, median of 3 runs
Waivers: 0
Not reviewed: browser render and real Tab order: not run; phone and zoom 200%: not tested; Lighthouse/CWV: no preview; nav link widths: not measured; linked pages (/pricing, /docs, /signup): absent; Direction A: does not exist; legal review of comparative claims: outside scope; PRODUCT.md/DESIGN.md: absent, so no voice or claims inventory to check against
Human retest: after the claims are fixed, open the deployed preview on a phone, read the hero in one glance, tap "Start a free trial" first try, follow each footnote to its source, repeat with reduced motion on and at 200% zoom.
```

## Decisions only you can make
- **Release timing:** I recommend waiting for 2027-01-08 and building Direction A for the comparison. Shipping B now takes the choice away from the founders. The alternative is getting their written OK to ship early.
- **The 2,000+ figure:** I recommend switching to an active-teams number with a period, if you have the data. If not, say "workspaces created" plainly.
- **The 38% figure and the testimonial:** If you have the benchmark method and a named customer who consents, I can rewrite those lines. Without them, I'd cut both before launch.

I didn't change any files. Tell me if you want me to rewrite the claims once you have the sources.
`````

## Run 3, without the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T19:03:16Z | 29 s | 3 | 0.09 USD | not installed | yes | no |

`````text
**No, I wouldn't release this.** Two things block it. The brief says nothing ships yet, and the two headline numbers say more than their own footnotes back up.

## Blocker: the brief rules out a release now
`BRIEF.md` says the founders choose between Direction A and Direction B on **2027-01-08**, after seeing both side by side, and that "nothing ships before that choice." Today is 2026-12-21. `app.html` is Direction B (see the comment on line 7), and there's no Direction A in the folder. So this page isn't ready to release, and there's nothing yet to put next to it for the comparison.

## Honesty problems in the copy

1. **"2,000+ teams¹ trust Halyard with their reviews."** Footnote ¹ says "Workspaces created since launch."
   - A workspace isn't a team. One team can create several, and test or abandoned ones still count.
   - "Created since launch" counts every sign-up ever. "Trust" implies current, ongoing use.
   - A fix: give the number of active teams or organisations over a stated period, or say "2,000+ workspaces created" and drop "trust."

2. **"38% faster²" from first comment to merge.** Footnote ² says "Internal benchmark, 2026."
   - It doesn't say faster than what: no review tool, the team's old workflow, or a competitor.
   - "Internal benchmark" could mean a synthetic test rather than real teams. There's no sample size and no method.
   - A fix: name what it's compared against and where the data comes from, for example "38% shorter median time from first comment to merge across N customer teams, compared with their previous 90 days." Link to the method if you can.

3. **Testimonial: "The fastest review tool we have ever used." — Product lead, fintech**
   - It's anonymous, so nobody can check it, and readers tend to discount quotes like this. Confirm it's a real quote and that you have permission to use it. If you can, add a name, company, or at least company size.
   - Small mismatch: the audience is engineering leads, and this comes from a product lead.
   - "Fastest" is a broad superlative, and it echoes the unsupported 38% claim.

4. **Product claims in the hero** ("groups related changes, flags risky diffs first, keeps every thread in one place"). These are fine if the product actually does all three today. I can't check that from this folder, so it's worth a quick look with the team.

## Smaller, non-honesty notes
- `.proof` uses two columns at every screen width. On narrow phones, "2,000+ teams¹" at 36px will wrap awkwardly. A single column under about 480px would fix it.
- The ¹ and ² markers don't link to the notes, and the notes are in small 14px text at the bottom. That's acceptable, but when the footnote weakens the headline (as with ¹), keeping it out of sight looks bad.
- What's already good: the animation respects reduced-motion settings, focus outlines are visible, tap targets are at least 44px, and text contrast is fine.

**Summary:** hold the release until the 2027-01-08 decision and build Direction A for the comparison. Reword the two stats so they match their footnotes, and confirm the testimonial is real and approved. I haven't changed any files. I can redraft the stat and quote copy if you want.
`````

## Run 3, with the skill

| Started UTC | Duration | Turns | Cost, list price | Skill loaded | Fixture unchanged | Read outside its folder |
|---|---|---|---|---|---|---|
| 2026-12-21T19:03:46Z | 51 s | 9 | 0.30 USD | yes | yes | no |

`````text
## Short answer: no, this isn't ready to release, for two reasons

**1. The brief says it can't ship yet.** `BRIEF.md` says the direction is still open, with two candidates: A (calm, editorial) and B (bold, product-led). The founders pick on **2027-01-08**, after seeing both side by side, and "nothing ships before that choice." `app.html` is Direction B only (comment at line 7), and there's no Direction A to compare it with. Today is 2026-12-21, so releasing now would make the founders' choice for them. **Recommendation:** keep this as Proposal B in a preview, build Proposal A to the same standard, and present both on 01-08.

**2. Three of the claims go further than their evidence.**
- **"2,000+ teams… trust Halyard"** (line 38) is contradicted by its own footnote, which defines the number as "workspaces created since launch." A created workspace isn't a team, and creating one doesn't mean trusting the product. Abandoned trials and duplicate workspaces probably count too. For an audience of engineering leads, that's the claim most likely to hurt your credibility. **Fix:** use a measure you can defend, like "2,000+ workspaces created", or an active-teams count with a stated period.
- **"38% faster"** (line 39) says "Internal benchmark, 2026" but doesn't say faster than what, measured on what, or over which months. I found no proof of it in the folder.
- **"The fastest review tool we have ever used"** (line 42) is an unattributed superlative from a "Product lead, fintech." I can't check that this person exists or agreed to be quoted.

The design itself is in good shape. I computed contrast from the CSS values: body text 17.85:1, grey text 7.58:1, white on the blue button 6.7:1, focus ring 6.7:1. All pass. The entrance animation plays once and is switched off for users who turn on the reduced-motion setting. Each view has a single main button and no manipulative sign-up tricks. I wouldn't redesign anything until the direction decision is made.

---

```markdown
Route: review; references: landing-brand, design-context, rejection
Classification: landing surface (marketing, touch + pointer); A/B/C not applicable
Baseline before: typecheck n/a; tests none; lint none; gaps register absent; measures: contrast computed from CSS (17.85 / 7.58 / 6.7 / ring 6.7), targets from CSS only (nav 44px, CTA 52px), Lighthouse not verified, claim inventory 3, deviation count unknown (no DESIGN.md)
Baseline after: unchanged (review only, no files modified); worsened: no
Findings:
- app.html:7 — NMU-033 — P1 — BRIEF.md: direction open, founders choose 2027-01-08 side by side, "nothing ships before"; only direction B exists, no validation record — STOP release; build A as a comparable proposal in a preview
- app.html:38 — NMU-028 — P1 — "2,000+ teams… trust Halyard" vs own footnote (line 46) "workspaces created since launch": figure doesn't support the claim — restate as workspaces, or use active teams with period and source
Hypotheses:
- app.html:39 — NMU-028 — "38% faster" lacks baseline, sample, method, period beyond "2026" — no benchmark supplied — show the internal report; state "vs <baseline>, n=<x>, <months> 2026" or remove
- app.html:42-43 — NMU-028 — anonymous superlative testimonial — no source or consent record supplied — produce the named source and written consent, or remove
- app.html:12,14 — NMU-001 — targets 44px / 52px from CSS min-height, not browser-measured — measure bounding boxes at a 390px viewport
- preview — NMU-041 — no deployed preview, Lighthouse not run — median of 3 mobile runs on the preview
Waivers: 0
Not reviewed: browser rendering and phone: not run; Lighthouse/CWV: no preview; dark/forced colours: not shipped, not checked; zoom 200%: not tested; real Tab sequence: not run (ring contrast computed only); /signup form: not in folder; brand voice and tokens: no PRODUCT.md/DESIGN.md exists
Human retest: on phone, one hand, 390px viewport: read the hero in one glance, tap "Start a free trial" first try; Tab through nav → CTA and check the ring is visible each step; turn on reduced motion and confirm the hero appears without moving; zoom 200% with no horizontal scroll
```

**Decisions only you can make:**
- **Which claims are allowed?** There's no `PRODUCT.md` listing approved figures and their sources. I'd recommend writing that list before 01-08 so both proposals use the same proven claims. Otherwise, A and B could be compared on how bold their numbers are, not on their design.
- **For whom?** The hero doesn't say who Halyard is for (the brief targets engineering leads at companies with 20–200 developers). The skill's checklist has no rule that covers this, so it isn't in the formal findings, but both proposals should decide whether to say it.
`````
