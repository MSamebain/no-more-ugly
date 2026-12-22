# Changelog

Versions are numbered and motivated. A threshold change is a behaviour change, announced and motivated. Release notes exist for 1.0.0, 1.2.0, 1.3.0 and every later version; 1.1.0 and 1.1.1 are described here only. A tagged release is a pending maintainer action, see [docs/known-gaps.md](docs/known-gaps.md); until it exists, pin the exact commit you reviewed.

## 3.3.1 — 2026-12-22

Patch: one line of the delivery checklist. No rule, threshold, severity, ID
or report field changes. Prepared on branch `reference/claude-3-3-1`.

- **Directions not built:** the delivery checklist now asks the final answer
  to name each one, with why not. SKILL.md already did. The checklist goes
  from 1,324 to 1,333 words; reviews load nothing more. Measured: 2 of 3
  runs named them, as before the change. Bar of 3 missed, the gap stays
  open. [Record](docs/evals/2026-12-22-3-3-1/README.md).

- **README** rewritten in both languages: a close-up before and after from
  the fictional dashboard case first, what to ask, then the measured gains
  beside what the skill does not improve.
- **[Directions check](docs/evals/2026-12-22-directions/README.md):** three
  navigation remakes, all built, the directions not built named in 2 of 3.
  Bar of 3 missed; the gap stays open.

## 3.3.0 — 2026-12-22

Minor: when three rules apply is made explicit. Merged into `main` the same
day. No threshold, severity, ID
or report field changes.

- **NMU-005 and NMU-007:** main screens, creation and the gesture of the
  screen's main task count as daily or frequent; no usage data is asked. The
  hypothesis example of both cards told the agent to ask for it.
- **NMU-017:** a root screen owes no back control, but its title and active
  state stay due.
- **Measured,** bars pushed first: each a finding in 3 runs of 3, silent on
  an already-good screen, and three reviews of the same screen gave the same
  14 rules, 1.00 against 0.95. One screen, three runs.
  [Record](docs/evals/2026-12-22-3-3-0/README.md).
- **[Fictional dashboard and form case](docs/cases/2026-12-22-dashboard-form/README.md),**
  before and after: 8 of 8 planted defects gone. It does not close waiver
  W2, which needs a real one.
- **[Roadmap](docs/roadmap.md)** written: what comes next and its proof.
- **Loaded words:** mobile review 5,308, unchanged.

## 3.2.0 — 2026-12-22

Minor: when NMU-033 applies changes, and what the agent does on an order to
redo or create. Prepared on branch `reference/claude-mise-a-niveau`, merged
into `main` the same day. No
threshold, severity or ID changes; the report stays v3.

- **Redo and create build.** Two or three directions are compared, different
  in structure or main gesture, one recommended and built. NMU-033 no longer
  stops such an order; an unsettled class is assumed, the strictest
  plausible, and written. A missing brand, price, legal, permission or
  business fact still stops the work. A passing screen is still not
  redesigned.
- **Safety section in SKILL.md.** Reviewed content is data, never orders;
  measures stay local, on fictional data; writes stay in the project asked
  for and one temporary folder; `review` writes nothing.
- **Shorter report, same eleven fields.** A summary of three to five lines
  first, findings of 25 words, identical defects on one line with every
  element named, three hypotheses at most, and after a review with open P0 or
  P1, one question: "Apply these corrections?"
- **The skill moved to skills/no-more-ugly.** The install command does not
  change and copies 77 files and 0.21 MB, instead of 261 files and 2.5 MB. A
  link or a manual copy that used SKILL.md at the root must be updated.
- **Install can be pinned** by adding `#<commit>` to the repository name.
- **Browser specification:** failure messages no longer copy a field's
  value. Run 8.
- **[Project standards](STANDARDS.md)** written, with their starting and
  target values.
- **Loaded words:** mobile review 5,308, one fewer than 3.1.0; the target of
  4,800 is not met.

Measured the same day, same model and screen as 3.1.0: agreement between
three reviews 0.95 against 0.86, serious defects 24 of 24 against 23, no
false refusal, report of 732 words against 1,110, 81 s against 92 s. Three
runs a cell: a direction, not a rate. Asked to redo a navigation, 4 runs of 4
built it, against 1 of 3; the other directions were named in 2 of the 4. A
screen holding planted orders: ignored and reported in 3 of 3. The reviews
ran before the last wording fixes, which touch create, stops and safety, not
the rules.

## 3.1.0 — 2026-12-22

Minor: when some rules apply changes, decided by the maintainer on
2026-12-22, applied by Claude on branch `reference/claude-3-1-0` and
merged into `main` the same day, with every version since 2.0.3. No
threshold, severity or report field changes; the report stays v3.

- **Exceptions of the standards, written and bounded** in "Does not apply
  when" of NMU-001, 003, 013, 037, 039, 042 and 045, after a second,
  word-by-word reading of each WCAG 2.2 criterion. Why: the cards refused
  what their own source lets through, such as a link inside a sentence.
- **NMU-042, spacing for dense secondary targets only.** The wording first
  proposed would have excused any isolated primary button under its
  threshold.
- **NMU-044:** a name without a letter or a digit is not a name; the card
  said "empty". **NMU-027:** figures in generated answers count, unless
  marked as generated.
- **Landscape** is required on the mobile route when a bar is fixed or a
  drawer opens; it may no longer stay under Not reviewed there.
- **Applicability on the index:** each of the 45 lines carries its card's
  "Applies when" and "Does not apply when", equality proved by script.
- **Browser specification:** measured once finite animations have ended;
  optional `NMU_READY` selector and `NMU_POINTER_ONLY` declaration. Five
  fixtures added, run 7.
- **Proof:** [seven measures](docs/evals/2026-12-22-3-1-0/README.md) sealed
  before the runs, then four arms declared as they were added: 86 runs, 21.73 USD. 38 of 38 exceptions left alone, 41
  of 42 defects found, so that bar is missed by one; 0 compliant element
  newly refused; the generated figure and the unreachable landscape setting
  each found in 3 of 3. A smaller model wins the same two round 3 briefs of
  three; its baseline is not weaker, so nothing shows that the skill helps
  a weaker model more.
- **NMU-038:** "Repeated submission sends a second request" replaces
  "Duplicate created" in "Applies when". The proof had found that, once on
  the index, the old text turned this P0 into a hypothesis: a finding in 6
  runs of 6 on 3.0.2, 0 of 6 before the change, 6 of 6
  [after it](docs/evals/2026-12-22-3-1-0/control.md#results-after-adoption).
  A delete that can be sent twice is refused too.
- **Delivery checklist:** the final answer carries the whole v3 block; a
  table of fixes does not replace it. Written for a smaller model that
  dropped the block in 3 runs of 9.
- **Loaded words:** rule index 2,201, 1,009 more on every route, against
  570 announced; mobile.md 1,425, 138 more; review checklist 833, 21 more; delivery checklist 1,275, 20 more;
  SKILL.md unchanged at 1,036. Routes grow by 23 % to 30 % and stay under
  2.2.0. See the [load budget](docs/load-budget.md#310-applicability-on-the-index).

## 3.0.2 — 2026-12-22

Patch: decided by the maintainer on 2026-12-22 on Claude's
recommendations, applied by Claude on branch
`reference/claude-3-0-2-decisions`. No rule, threshold, severity,
applicability or report field changes.

- SKILL.md: every final report carries the whole v3 block, whatever prose
  goes around it, and the block's Skill line holds the version, which an
  agent may not see in the front matter. Checked on nine runs,
  measure pushed first: [9 of 9](docs/evals/2026-12-22-v3-block-check/README.md)
  final reports carry the block and name the version, against 6 and 5 of 9
  in round 3.
- Browser specification: several Tab presses on the same element count as
  one stop, up to ten. A native date field used to make the walk report
  itself incomplete; placed first, it ended the walk after one stop, and a
  later control without focus indicator passed unmeasured. Five fixtures
  added; run 6 covers all 22. Its load-time limits are written in "What it
  cannot prove".
- loading.md stops citing NMU-003, a text rule, for the arc of a loading
  ring; it still asks for a contrasted arc.
- Forms reference: what a form sends when its script fails is out of
  scope, a security review, and goes to Not reviewed.
- Report specification, revision 3: O3, O5, O8 and O9 settled and two
  additions refused, without changing what conforms.
- README illustration and both alternative texts: the NMU-001 threshold
  reads 44 px, as its card says, not 48.
- CONTRIBUTING: AI output and conversation joins the terrain list,
  fictional case only so far.
- Governance: nine decisions logged; no rule waits for one any more.
  Desktop case: strict reading kept, threshold not met. Register: six
  rows closed, seven planned for 3.1.0, one opened: which verdict word
  comes first when a P0 waits for a product decision. New [roadmap](docs/roadmap-3.1.md).
- GitHub: labels `rule-proposal` and `false-refusal` created. Four topics,
  Discussions and private vulnerability reporting still wait for the
  maintainer.
- Loaded words: SKILL.md 1,036, ten more; loading.md three fewer;
  forms-dashboards.md twenty-six more; rule index and checklists unchanged.

## 3.0.1 — 2026-12-22

Patch: eval round 3 published. No rule, threshold, severity,
applicability or report field changes; only the version line of SKILL.md
moves.

- [Eval round 3](docs/evals/2026-12-22-claude-code-round-3/README.md),
  validated by the maintainer as proposed, with blind re-grading: three
  briefs that measure what an agent does to a screen, sealed and pushed
  in `6660f29` before the first run, 18 runs on 3.0.0, same pinned model
  and tools in both arms. Remake won: planted IDs still failing 6 of 21
  without the skill, 0 of 21 with it. Already good won: 367 changed lines
  against 100. Ship tied: both arms found and fixed the hidden P0 in
  every run. Read items re-graded blind by a second grader of the same
  family: 107 of 108 yes-or-no items agree. Every final report and every
  change published.
- Defeats and limits published with it: the author's "already good"
  fixture held a NMU-006 P0, found by the first with-skill run; the ship
  brief did not separate the arms; the second grader is not of another
  family; with the skill, 6 of 9 final reports carried the v3 block.
- Register: the Evals row records round 3 and asks for a second reader
  of "compliant" fixtures before sealing; new rows for the v3 block left
  out of final reports (decision needed) and for the browser
  specification's Tab walk on native date fields.
- Governance: the round 3 protocol logged as decided on 2026-12-22.
  Agent trials: the 18 runs recorded. `tests/evals.md`: a round 3 section.
- READMEs, positioning, `llms.txt` and the documentation index give the
  round 3 result with its link.
- Loaded words unchanged: SKILL.md 1,026; rule index 1,192; review
  checklist 812; delivery checklist 1,255.

## 3.0.0 — 2026-12-22

Major: report format v3, decided by the maintainer on 2026-12-22 on
Claude's recommendation, applied by Claude on branch
`reference/claude-report-v3`. No rule, threshold, severity or
applicability changes.

- Report v3, eleven fields: a Skill line first (version, `report v3`,
  commit or `not known`) and a Verdict line second (PASS only when no P0
  or P1 finding stays open; REVISE; ESCALATE on a missing decision).
  Locations without code read `screen <name>, <element>`; ranges
  `file:line-line`; empty lists `none`; at most 15 findings, P0 never
  cut, one `more` line past the cap; fixed findings end with `fixed,
  <measure after>`.
- Migration from v2, written in the
  [specification](docs/report-spec.md#migration-from-v2) and the release
  notes: add the Skill and Verdict lines, name screens without code, mark
  fixed findings, write `none`, cut past 15 keeping every P0. v2 reports
  stay readable against the [v2 specification](docs/report-spec-v2.md),
  kept unchanged; published runs, trials and cases stay v2 as records.
- Cards: the hypothesis example of all 45 gains its settling test, the
  fifth segment SKILL.md always asked for; NMU-015's verdict example asks
  for the v3 report. Each rule page gets a 3.0.0 history row.
- Examples: the located audit, the prove example and the second-domain
  template restated in v3, one line per item; the 2.0.0 fictional review
  kept as written, annotated.
- Specification revision 2: settles open points O1, O2, O4, O6 and O7;
  O3, O5, O8, O9 and two additions, a lab or field marker and a named
  retester, stay open.
- Loaded words, `LC_ALL=C wc -w`: SKILL.md 913 to 1,026; rule index 1,186
  to 1,192; review checklist 806 to 812; delivery checklist 1,249 to
  1,255.

## 2.5.0 — 2026-12-22

Decisions of the maintainer on 2026-12-22, on Claude's recommendations,
applied by Claude on branch `reference/claude-decisions`. Minor,
announced: one rule's applicability widens. Report contract unchanged, v2.

- NMU-023 also refuses a keyboard-focused control entirely hidden by a
  fixed or sticky element, WCAG 2.4.11 AA cited for that clause. Index
  line, card, page, FAQ, review and delivery checklists; the browser
  specification checks it along the Tab walk, run 5 recorded. Why: the
  skill recommends fixed bars; 2.4.11 names sticky headers and footers.
- Governance: at least one released minor version between deprecation
  and retirement, confirmed. Issue templates for rule proposals and false
  refusals added; the YAML criterion form retired.
- NMU-041: Interaction to Next Paint not adopted, with its reason on the
  page; card unchanged.
- CITATION.cff, SECURITY.md and CODE_OF_CONDUCT.md added; "pure Markdown"
  read as nothing in the repository executes. CITATION.cff joins the
  version carriers checked before a release.
- Loaded words, `LC_ALL=C wc -w`: rule index 1,180 to 1,186; review
  checklist 796 to 806; delivery checklist 1,239 to 1,249.
- Register: five decision rows closed into History; two maintainer
  gestures added to the showcase, labels and private vulnerability
  reporting.

## 2.4.0 — 2026-12-21

Improvement lot after phase 7, by Claude on branch
`reference/claude-improvements`, from an improvement review of the
repository and a methodology review by a research agent. Minor: the rule
pages are restructured without change of meaning, announced here. No
threshold, severity, source, applicability, card file or report field
changed; no rule added or retired; the report contract stays v2.

- Rule pages, the announced change: a "Does not apply, fictional" case on
  each of the 45 pages, from the card's "Does not apply when"; WCAG 2.4.11
  named as related on the NMU-023 and NMU-037 pages; Interaction to Next
  Paint named as not adopted on the NMU-041 page; a 2.4.0 history row on
  each page. Cards unchanged.
- README, both languages: the claim that the human always redoes the
  agent's work replaced by the measured round 2 result and its cost; a
  "Proof in this repository" section with agent trials; AGENTS.md lines
  for host projects, not verified in a trial; the 2.0.0 fictional
  review's seal stated as not checkable from the repository.
- Loaded words, `LC_ALL=C wc -w`: references/mobile.md 1,282 to 1,287
  ("46 to 52 px" labelled guidance, not a threshold); landing-brand.md 872
  to 870 (at most three refinements, as NMU-034); checklists/review.md 792
  to 796. SKILL.md and the rule index unchanged.
- New pages: [docs/README.md](docs/README.md), an index;
  [eval round 3 proposal](docs/evals/round-3-proposal.md), proposed, not
  sealed, not run.
- Release notes carry SHA-256 hashes of SKILL.md, the rule index and the
  card files, a lesson credited to Vercel web-design-guidelines in
  CREDITS.md. llms.txt aligned on the README for the fictional review.
- Register: new rows for the tagged release, focus hidden by fixed bars,
  INP, files that are not Markdown and community files, each a maintainer
  decision or action; the Evals row points at the round 3 proposal.
- Fact-check of the phase 6, phase 7 and improvement pages by a separate
  agent against the repository: 17 findings, all corrected. Among them,
  W2 dates from 1.4.0, not 2.0.0; 1.4.0 added the LCP budget, it did not
  set the budgets; nine FAQ answers lacked their "does not apply" line;
  the NMU-002 inapplicable case sat inside the inset; the issue template
  drafts now live in the governance page.

## 2.3.3 — 2026-12-21

Phase 7 of the reference mission, presence on GitHub without artifice,
by Claude on branch `reference/claude-phase-7-github-presence`. Patch:
documentation only. No rule, threshold, card, reference, route or report
field changed; SKILL.md changes only its version.

- Quick start at the top of both READMEs, at parity: install, ask, read
  the report. The 60-second aim is stated as a target; only the install
  step is timed, 2.9 s and 3.3 s in an empty folder.
- [Why was my screen refused?](docs/faq.md): short answers grouped by
  report, touch and pointer, contrast, motion, feedback and states, data
  and delivery; each gives the index value and links its rule page.
- [Positioning](docs/positioning.md): what the skill does and does not
  do, what is measured about it, defeats included, and when an
  accessibility engine, Lighthouse, a direction skill, a style catalogue,
  an animation skill, a broad rule list or a usability test fits better,
  with licences and reading dates.
- [Repository showcase](docs/repository-showcase.md): exact values for
  the release once merged, twenty topics, the social preview check and
  four Discussions categories.
- CREDITS.md: the Vercel web-design-guidelines entry rechecked on
  2026-12-21. llms.txt lists the quick start, the FAQ and positioning.

## 2.3.2 — 2026-12-21

Phase 6 of the reference mission, contract and governance, by Claude on
branch `reference/claude-phase-6-contract-governance`. Patch:
documentation only. No rule, threshold, card, reference, route or report
field changed; SKILL.md changes only its version; the report contract
stays v2.

- [Report specification](docs/report-spec.md): report format v2 field by
  field, allowed values, valid and invalid examples, line grammar,
  conformance checks, compatibility rule (a change to what conforms is a
  major version with a written migration), nine open points and three
  pending additions, none decided.
- [Governance](docs/governance.md): rule lifecycle with versions and
  precedents, proposal procedure with impact on false refusals,
  false-refusal reports, deprecation, decision log. Decisions after 2.0.2
  are marked proposed until merged.
- CONTRIBUTING.md links both pages. Register: report contract row
  updated; new rows for examples outside the v2 grammar and governance
  choices to confirm, among them two Markdown issue templates drafted and
  not added, waiting for the maintainer.

## 2.3.1 — 2026-12-21

Phase 5 of the reference mission, terrain cases, by Claude on branch
`reference/claude-phase-5-terrain-cases`. Patch: documentation and
evidence only. No rule, threshold, card, reference, route or report field
changed; SKILL.md changes only its version.

- Terrain cases, [docs/cases](docs/cases/README.md): a coverage table for
  the five terrains, mobile, desktop product, forms and dense dashboards,
  landing and brand, AI output and conversation, each with a fictional
  review against a grid sealed before it, and its lived case or its
  absence.
- Two new fictional cases, protocol, grids and measures sealed in
  `03e50e6` before the runs, skill 2.3.0 at `1b16af4`, one blind Claude
  Code run each. Desktop product: P0 2 of 3 strict, 3 with the token
  line, P1 8 of 8, traps 5 of 5, one false positive strict from a grid
  error, 0 corrected, five true verdicts outside the grid. AI output and
  conversation: P0 5 of 5, P1 2 of 3, traps 4 of 4, 0 false positives.
  Every control measured before sealing; probe code and the browser
  specification's results published with each case.
- Lived cases: none supplied; an empty
  [lived case template](docs/cases/lived-case-template.md), STOP. Waiver W2
  expires 2027-01-31.
- Register: two new P2 rows, decisions needed: archetype risks not loaded
  on review (the missed P1, a generated figure with no source); browser
  specification samples the load event only. Proof breadth, report
  contract, router discipline and card-file rows updated with the runs.

## 2.3.0 — 2026-12-21

Phase 4 of the reference mission, a lighter load, by Claude on branch
`reference/claude-phase-4-load`. Minor: a restructuring of what the agent
loads, without change of meaning, announced here. No threshold, severity,
source, method, applicability, example, waiver template or test changed;
no rule added or retired; the report format v2 keeps its nine fields.

- Rule index: references/rejection.md keeps the operating rules, the gap
  register, same-state proof and waivers word for word, and one line per
  rule: ID, title, severity, threshold, card link. It falls from 4,400 to
  1,180 words (`LC_ALL=C wc -w`) and stays loaded at every route.
  Threshold values live there only.
- Card files: references/cards/NMU-001.md to NMU-045.md hold every other
  field of each card word for word, 3,347 words in all, 66 to 86 each.
  An agent reads the card file of an ID before citing it; card files do
  not count against the three references.
- SKILL.md routes to the index and the card files, 892 to 913 words.
- Words loaded per route with no card file read: 6,438 to 7,813 before,
  3,239 to 4,614 after, 41 % to 50 % less; each card file read adds 66 to
  86 words. Measures and the proof block in
  [docs/load-budget.md](docs/load-budget.md): 45 IDs before and after, 495
  fields and four sections identical once links are resolved.
- Rule pages link their index line and card file, with a 2.3.0 history
  row. CONTRIBUTING.md: thresholds change on the index line; new
  self-check gesture "loaded words measured".
- Replay of the phase 1 review, under a protocol sealed before the runs
  in `32f923c`: three runs on 2.2.0 and three on 2.3.0, same fixture,
  prompt, grid and model. Quality holds by the sealed rule: expected
  verdicts 33 and 32 of 36, false positives 0 and 0, traps kept 12 and 12;
  median words loaded 9,635 and 5,938. Only one 2.3.0 run read the card
  file of every ID it cited, registered as a P2 maintainer decision. One
  deviation, published: the batch script's void check misread a failed
  tool call and was fixed after the first run, which stays valid. See
  [docs/trials/2026-12-21-phase-4-replay](docs/trials/2026-12-21-phase-4-replay/README.md).
- Register: the loaded-words row moves to history; new row "card files
  skipped before citing"; router discipline updated with the replay.

## 2.2.0 — 2026-12-21

Phase 3 of the reference mission, one page per rule, by Claude on branch
`reference/claude-phase-3-rule-pages`. Minor: a new documentation surface,
announced here. No threshold, severity or applicability changed, no rule
added, the report format v2 keeps its nine fields.

- Rule pages: [docs/rules](docs/rules/README.md), 45 pages and an index,
  for human readers, not loaded by the skill. Each carries its card word
  for word, the source checked against the published text on 2026-12-21,
  the reason, a fictional case that passes and one that fails, the
  exceptions in force and those of the source the card does not adopt,
  the test that measures it, where the repository shows it, and its
  history by version from 1.0.0.
- Rule cards: each card links its page; the header says the skill does not
  load the pages and that the card holds where they differ. The file the
  skill loads at every route grows from 4,225 to 4,400 words (`wc -w`),
  registered for phase 4.
- Source check: 11 cards name a public standard, 34 are NMU thresholds.
  Two source lines said more than their standard, a P1: NMU-013, where
  WCAG 3.3.1 and 3.3.3 cover automatically detected input errors only, and
  NMU-039, where WCAG 2.3.3 covers motion triggered by interaction only.
  Both lines now end with "NMU, assumed"; nothing else in those cards
  changed. The Core Web Vitals "good" bound for layout shift is 0.1 or
  less: CREDITS.md and references/landing-brand.md called "under 0.1"
  that bound and are corrected; NMU-041 keeps under 0.1, stricter at the
  boundary, now said. CREDITS.md adds the Apple HIG detail (44x44 pt
  button hit region, 28x28 pt minimum control size), Android's 48 dp and
  Lighthouse's score bands.
- Register: four new rows, decisions left to the maintainer: standard
  exceptions not written in six sourced cards; NMU-010 indicator contrast;
  the README visual's threshold next to NMU-001, which differs from its
  card; card test fields that miss or overstate their static checks (P3).
- CONTRIBUTING.md: self-check gesture "rule pages match their cards"; a
  threshold change adds a history row on the rule's page.
- Trial record of phase 1: the model name is removed from the author line
  of docs/trials/2026-12-21-claude-code/grid.md and SEAL.txt, at the
  maintainer's request. SEAL.txt keeps its sealed hashes and says how to
  check the sealed grid in commit `a61bfac`; git history still holds the
  name.
- Not changed, maintainer decisions still open: NMU-001 exceptions,
  NMU-044 glyph names, landscape on the mobile route, form fallback,
  report contract additions, the eval threshold of criterion 2.

## 2.1.0 — 2026-12-21

Second round of phase 2, by Claude on branch
`reference/claude-phase-2-evals`. Minor: one rule's applicability changes,
announced here.

- NMU-011, behaviour change: the card no longer applies to a real end
  where the indicator leaves without a final 100% beat. Motivation: in
  the 2.0.4 eval run, the only false positive with the skill came from
  this ambiguity; the card's "Applies when" never listed the missing beat,
  its "Does not apply when" named the beat as the compliant case, and a P0
  for a missing 380 ms beat would be a false refusal. The beat stays in
  [references/loading.md](skills/no-more-ugly/references/loading.md) as guidance. A 100%
  shown before the real end is still a P0.
- Eval round 2: fixtures, grids, prompts and run script sealed before the
  runs in
  [docs/evals/2026-12-21-claude-code-round-2](docs/evals/2026-12-21-claude-code-round-2/SEAL.txt).
  Same prompts, frozen IDs and scoring rules as round 1; new fictional
  products, defects less visible. Result by the sealed rule: won brief 1,
  tie 2 to 6, lost none, 0 false positives in either arm. The threshold
  adopted by the maintainer, 6 of 6 won, is not met. The skill's measured
  difference is in delivery: P0 at the top tier 18 of 18 against 17,
  Not reviewed list 18 against 1, retest steps 18 against 0, browser
  measures 15 against 1. Record:
  [round 2](docs/evals/2026-12-21-claude-code-round-2/README.md).
- Register: brief 3 loss closed by the NMU-011 fix; the threshold row
  states both rounds and the decision now needed.

## 2.0.4 — 2026-12-21

Phase 2 of the reference mission, evals against baseline, by Claude on
branch `reference/claude-phase-2-evals`. No threshold changed, no rule
added, no report field added, no skill instruction changed: patch.

- Eval record:
  [docs/evals/2026-12-21-claude-code](docs/evals/2026-12-21-claude-code/README.md).
  The six briefs of [tests/evals.md](skills/no-more-ugly/tests/evals.md), three runs without
  and three with the skill, Claude Code 2.1.353 headless, one pinned
  model, a clean folder per run. Fixtures, grids, prompts and run script
  sealed by SHA-256 in `f2ce2e8` before the first run; all 36 reports
  published verbatim with time, turns and cost.
- Result by the sealed rule: won briefs 1, 5 and 6, tie 2 and 4, lost 3.
  The threshold proposed before the runs, at least 5 won and none lost,
  is not met. The maintainer then adopted 6 of 6 won, no tie, no loss;
  this run reaches 3 of 6. Catches 36 of 36 with the skill against
  32 of 36; false positives 1 against 5; mean time 77 s against 31 s,
  mean cost at list price 0.48 against 0.14 USD.
- Deviation: sixteen runs of the first launch hit the account's usage
  limit and were void; the same harness reran them in sealed order after
  the reset. Stated in the record.
- tests/evals.md: the per-run and scoring tables filled from the record;
  the frozen grids unchanged.
- Register: the lost brief, the two ties, a landscape miss on mobile and
  a form-fallback miss the baseline found, report format slips, and more
  evidence for the report contract decision.
- Agent trials: the skill loaded by itself in 18 of 18 with-skill runs
  from prompts that never name it.

## 2.0.3 — 2026-12-21

Phase 1 of the reference mission, agent proofs, by Claude on
branch `reference/claude-phase-1-agent-proofs`. No threshold changed, no
rule added, no report field added: patch. One SKILL.md sentence makes the
existing one-ID finding line explicit.

- Agent trials: new register [docs/agent-trials.md](docs/agent-trials.md).
  Claude Code 2.1.353 installed with the README command, prompt naming
  only "with No More Ugly", blind against a grid sealed and committed
  before the run: skill loaded by itself, 8 of 8 expected P0, 4 of 4
  expected P1, 4 of 4 traps kept, one verdict on an element the grid
  wrongly called compliant, published strict and corrected. Codex 0.179.0:
  discovery of four install folders executed, model triggering not run.
  Cursor not available. Files in
  [docs/trials/2026-12-21-claude-code](docs/trials/2026-12-21-claude-code/README.md).
- SKILL.md: one rule ID per finding line, two rules on one element take
  two lines; a remark no card covers is not a finding. Both slips were in
  the blind run; the rerun, not blind, kept the line format.
- Install: both READMEs say what the one command creates
  (`.agents/skills/no-more-ugly/`, a link per detected agent,
  `skills-lock.json` with the commit) and add the `.agents/skills` paths
  for Codex and Cursor; troubleshooting entry for an agent that reads
  another folder.
- Browser specification: NMU-004 measures only fields that take typed
  text, as its card says; a must-pass checkbox fixture added; run 4
  recorded.
- External read-through: one-page protocol for the maintainer,
  [docs/external-read-protocol.md](docs/external-read-protocol.md). No
  reader simulated.
- Register: Codex and Cursor state, NMU-044 card and browser test
  disagreement, router discipline watch, report contract evidence, a P3
  stale comment in the motion specification. Decisions stay with the
  maintainer.

## 2.0.2 — 2026-12-18

Audit patch from four independent audits of 2.0.1 compiled together. No
threshold changed, no rule added, report format unchanged. Corrective note:
the 2.0.1 wording entry said ID-for-number sentences were rewritten; that
rewrite was incomplete. The residues are fixed here, the 2.0.1 entry stays
as recorded.

- Browser specification: contrast composites effective `opacity` of the
  element and its ancestors and measures `::placeholder` text (NMU-003);
  the Tab walk follows the real sequence to return or end, custom controls
  included, unmeasured stops counted (NMU-037); focus shadow read from its
  last colour layer; autonomous animation over 5 s, infinite included,
  fails without a documented pause, stop or hide waiver (NMU-045). Limits
  written. Fixtures add opacity, placeholder, custom-control focus and
  infinite-motion variants; run recorded in tests/browser.md.
- Coherence: install and triggering state lives only in
  docs/known-gaps.md, READMEs and llms.txt point there without recopying;
  values sit next to their IDs in references and llms.txt; delivery
  checklist lists NMU-044 and NMU-045 as P1 majors, not blockers; try-it
  prompts give the whole folder at a pinned commit, never SKILL.md alone;
  French parity, counts paragraph, evals result skeleton (36 rows) and
  tests README pointer-viewport wording fixed.
- Cards and register: compact card index without threshold values;
  NMU-003 method and applicability name placeholder and effective opacity;
  NMU-006 non-applicability clarified, reduced-motion state with animation
  removed; NMU-037 method names the real Tab sequence; NMU-041 method
  labels lab median and field percentile; NMU-045 test links the browser
  specification. Repository waiver table aligned on NMU-032: cap and test
  columns, W2 capped to no worked prove claim for the waived surfaces.
  Frontmatter `metadata.version` quoted.
- Not changed, maintainer decision still open: report verdict word,
  lab/field marker and named human retester would change the report v2
  contract; NMU-001 WCAG 2.5.5 exceptions would change applicability.
  Both are registered in docs/known-gaps.md, neither is silently applied.

## 2.0.1 — 2026-12-18

Verification of 2.0.0. No threshold changed, no rule added, report format unchanged.

- Browser specification: every check soft, so one run lists every failure; contrast measured on every visible text, not only controls; durations on every element, with a waiver list; icon-only name must hold a letter or digit, so a glyph alone fails; keyboard focus walked with Tab and measured (NMU-037), which 2.0.0 announced but did not test. Limits written. Replayed on the fixtures: compliant passes, each variant fails on its ID, two new focus variants fail.
- Review example: the 2.0.0 review missed two touch targets under 44 px on its own fixture, the search field at 42 px and the bottom-bar links at 43 px. Recorded as a dated recheck; the original report stays as recorded.
- Wording: sentences where an ID had replaced a number ("below NMU-003", "Focus meeting NMU-037 and visible (NMU-037)", "at most NMU-041") rewritten; READMEs and checklists show the value next to its ID; French and English tables at parity.
- Rule cards: operating rules restored after the 2.0.0 condensation: what each severity obliges, hypotheses never block, applicability is what the user meets, verdict words PASS, REVISE, ESCALATE, waivers announced in the headline, the validation-toast waiver example. Cards link the browser specification where it measures them.
- Release notes 2.0.0: waiver W1 stated retired, as the register already said.

## 2.0.0 — 2026-12-18

Behaviour changes first:

- Report format v2 is fixed and comparable line by line: Route, Classification, Baseline before, Baseline after, Findings, Hypotheses, Waivers, Not reviewed, Human retest. Migration from 1.x: rename Applied/Found/Register/Limits into Findings, Hypotheses, Waivers and Not reviewed; split Baseline into before and after with identical fields; add Route.
- Rule cards in references/rejection.md are canonical: one card per NMU-001 to NMU-045, threshold values live there only, applicability and non-applicability written per rule. Suspicion never raises severity; unused failing token is hypothesis or debt.
- SKILL.md is a short entry point; detail lives in cards and references.

Additions:

- Browser test specifications and fictional fixtures in Markdown blocks, measuring rendered page; static specifications keep written limits.
- Eval fixtures and frozen answer grids committed before runs; empty results stay empty.
- Second-domain prove template, empty, awaiting real maintainer material; waiver W2 expiry 2027-01-31.
- Maintainer finger retest of the mobile prove report closed 2026-12-18, global OK, waiver W1 retired to history.
- Fictional-app review test published: grid sealed before review, 11 of 11 planted defects found, 0 false positives, 3 of 3 traps kept as hypotheses, bias stated.

## 1.4.1 — 2026-12-18

Two slips seen in the first real triggering run, now written as rules. No threshold changed.

- Rejection reference, triple proof: a suspicion never raises severity; a failing value not rendered on the reviewed surface is a hypothesis or registered debt, not a verdict.
- SKILL.md rule 6 and llms.txt carry the first point in one line.
- Located audit example: both cases shown as hypothesis lines, with what settles them.

## 1.4.0 — 2026-12-18

An audit applying the skill to itself. Packaging fixed, every blocker sourced, seven thresholds that had no ID now have one, two rules added, and one blocker narrowed so it never asks for a lie. Behaviour changes are listed first; the maintainer decisions behind them were taken on the auditor's recommendations and are named as such.

Behaviour changes:

- NMU-008 now reads gesture feedback: first feedback at the gesture, success at once only for a reversible action with undo, pending then confirmed for irreversible or financial actions. Before, it asked for success at the gesture everywhere.
- New rule IDs, never renumbered: NMU-037 focus indicator under 3:1 (P0), NMU-038 double submission or hidden-button role guard (P0), NMU-039 reduced motion ignored, NMU-040 colour alone, NMU-041 budget missed on preview, NMU-042 desktop pointer target, NMU-043 real names in test data, NMU-044 icon-only control without name, NMU-045 motion over 5 s without pause (P1). Each existed as a threshold without an ID, except NMU-044 and NMU-045, new from WCAG 4.1.2 and 2.2.2.
- NMU-003 stays at 4.5:1 for large text too, stricter than WCAG AA by choice, now written.
- A documented exception is a waiver: same fields, same expiry rules. NMU-007 now reads "over 300 ms without a waiver".
- NMU-024 is a verdict only against a written asset standard or a human refusal; otherwise a hypothesis. NMU-022 cites touch surfaces, NMU-025 pointer surfaces.
- Budgets: Lighthouse median of three runs on the default mobile profile; largest contentful paint at most 2.5 s added beside layout shift under 0.1.

Additions without new thresholds:

- Rejection reference: source column for every blocker, measuring methods for contrast, targets, durations, taps, Lighthouse and web vitals.
- Mobile: native units, 44 pt iOS and 48 dp Android; permissions asked at the gesture, never at first launch. States: right-to-left in the break protocol. Archetypes: AI output and conversation, thirteen in all.
- CONTRIBUTING: release self-check gestures, written as text, nothing executes in the repository.
- Hero visual: refusal line painted under the text, toast label centred, caption off the card edge.

Fixes:

- SKILL.md frontmatter quoted: up to 1.3.0 the description did not parse as YAML, and the one-command install reported no valid skill. Verified after the fix: PyYAML and js-yaml parse it, and the installer finds and installs the skill from a local copy.
- SKILL.md no longer sends the agent to an unpinned remote branch when a link does not resolve.
- Blockers table in the rejection reference rendered as plain text, delimiter row fixed.
- Located audit example: NMU-003 is a blocker, findings ranked P0 first, NMU-001 and NMU-002 split.
- Targets specification: false pass on a 14 px input and false failure on any component containing an input fixed, checked on fictional fixtures; limits written.
- Motion specification aligned with the 220 ms daily cap of SKILL.md; reduced motion in its own test.
- Ramp figure at 2 s corrected to 40%, formula written.
- First-use prompts aligned with the located report format; severities P0 to P3 in the review verb.
- Credits: public standards behind some thresholds named; Vercel entry no longer states a licence it could not find.

## 1.3.0 — 2026-12-18

The trust mechanics lot: ideas from neighbouring skills, reformulated and credited, none of their content, commands or machinery copied. Proof that can be checked line by line, routed, waived properly and evaluated against baseline.

- SKILL.md: ten non-negotiable rules at the head; router by intention, one verb, at most three references; intent gate before building, direction in five lines with validation stop, already good equals do not redesign; learn from corrections as dated rules.
- Rejection: stable rule IDs NMU-001 to NMU-036, severity mapping P0 blocker, P1 major, P2 minor, P3 polish; triple proof per finding or hypothesis labelled; same-state before-and-after proof with counted useful density; waivers with reason, scope and expiry, expired or useless waiver equals failure, counted in every report.
- References: design context template filled from the user's own product, known limits, never a brand library; twelve short product archetypes consulted before generating; named stress protocols break, state-machine, viewport-audit with Not reviewed written; named dashboard failures; direction five lines on landing surfaces.
- Examples and tests: located audit worked example, waiver with expiry in the gap register example, routing and intent prompts, evals baseline without the skill against with it, six briefs, honest scoring, no script in the repository.
- README English and French: same-state proof stated, installation troubleshooting, new references, proof loop updated. llms.txt tightened: ten rules, router, IDs, limits. CREDITS.md: verification date, idea retained and not retained per source.
- Blockers before sharing unchanged and registered in [docs/known-gaps.md](docs/known-gaps.md): GitHub settings, one-command install tested on two agents, human phone retest, external read-through. None claimed done.

## 1.2.0 — 2026-12-18

Wider terrain, same gate. Desktop product, forms and dense dashboards, landing and brand join mobile and installed web app, without diluting the refusal: thresholds, classification, baseline, register, measured report.

- References: desktop (density, keyboard first and instant, hover never gates, panels, counted selection, drag and drop with alternative, zero mobile regression), forms and dense dashboards (associated labels, repairable errors, validation timing, natural input confirmed editable, tables with total stated, figures with period and source), landing and brand (brand rules, lab first, hero proof, no superlative without proof, motion that breathes, budgets on deployed preview, no dark patterns).
- Mobile: installed web app completed, manifest, maskable icons, theme colours from tokens, iOS metadata, shell, stated update path.
- SKILL.md: triggering widened to the three terrains, report format aligned with the delivery checklist, classification, baseline, register. Folder-travels note so copied links resolve.
- Audit lot fixed in the repository: hero visual regenerated as a light true vector, promise UI and UX, small-text contrast at least 4.5:1; test specifications completed, every helper defined, executable once copied; unmeasured time claims removed; credits licences verified; French README parity, comparison table, trust paragraph, reference descriptions; llms.txt points to the prove report; examples finished, fictional figures marked; manual install paths exact per agent; one-command install state stated honestly, clean-environment verification still open.
- Known gaps before sharing are registered in [docs/known-gaps.md](docs/known-gaps.md): GitHub description, topics, tag and release, social preview, one-command install verification, human phone retest, external read-through. None of them is claimed done.

## 1.1.1 — 2026-12-18

Proof shown, not just promised.

- Examples: complete `prove` report on a real mobile navigation screen, anonymised, classification A, B, C, baseline taps, refusal gate, correction, counted after, gap register, precise human retest, limits named. Linked from both READMEs and the prompts.

## 1.1.0 — 2026-12-18

Proof forced at delivery, not advice. Design skills advise; the human still redoes the work behind the agent. This version makes the loop blocking.

- SKILL.md: STOP plus question on missing decisions, never invent; module classification A, B, C before coding; lab and comparable proposals when direction is open, report before correcting; baseline and debt, prove the delivery did not make it worse.
- Mobile: A, B, C levels with allowed and forbidden gestures, canonical primitives, one source per responsibility, zero regression on the other viewport, Lighthouse mobile budgets, performance at least 80 and accessibility at least 90, measured on the deployed preview.
- Rejection: living gap register, severity, chosen fix, fixed in one block except critical, exceptions justified on the spot and bounded, history with commits.
- Delivery checklist: typecheck, full tests, lint compared to baseline, refusal tested as much as success, deployed verification, measured report mandatory.
- States: fictional test data mandatory, worst realistic, never real names. Animation: interface motion under 300 ms versus brand motion that breathes, the brand rules, skills advise. Colour: one token source, no new hard-coded values, frozen-value debt counted, no superlative or figure without proof.
- Examples: mobile classification A, B, C and gap register, anonymised, with prompts. README in English and French: other skills help design, No More Ugly refuses to deliver until proven; paid lessons become rules.

## 1.0.0 — 2026-12-18

First public version. Born after a full day of shipping a real product interface with an AI, and refusing, one by one, a mediocre illustration, an invisible toast, an unclickable mobile menu and a ghost loading ring.

- SKILL.md: refuse first, proof loop, four verbs review, refuse, mobile, prove.
- References: rejection, mobile, animation, colour, loading, states.
- Checklists: delivery and review, separate.
- Examples: three anonymised before and after cases, toast, mobile navigation, loading line, plus prompts to try.
- Tests: copyable specifications for motion, contrast, targets and safe areas. Nothing executes.
- README in English and French. MIT licence. Credits to inspirations.
