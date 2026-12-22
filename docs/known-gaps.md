# Known gaps before sharing

The living register for this repository itself, kept by its own rules:
severity, chosen fix, state. Nothing here is claimed done. Sharing without
reserve waits for the blockers to close; the maintainer decides, eyes open.

## Blockers, open

| Where | Gap, measured | Severity | Chosen fix | State |
|---|---|---|---|---|
| Skill triggering in two agents | Claude Code verified twice. 2026-12-18: one headless run, version not recorded. 2026-12-21, by Claude on branch `reference/claude-phase-1-agent-proofs`: Claude Code 2.1.353, README command, prompt "Review the screen in app.html with No More Ugly.", skill loaded by itself, blind against a sealed grid, 8 of 8 P0 and 4 of 4 P1. Codex 0.179.0: the skill is listed from four install folders by `codex debug prompt-input`, model triggering not run, no OpenAI credentials or API route in the test environment. Cursor: no binary. All in [agent trials](agent-trials.md) | P0 blocker | Trigger one review in a second agent, Codex or Cursor, on a machine that has it; record agent, version, prompt and result in agent trials | Open on this branch: one agent of two recorded here. The maintainer reports, 2026-12-21, one real Codex 0.179.0 triggering run recorded on another branch, which this branch does not read, for independence; it counts here once merged |
| External read-through | No outside reader has installed and run a review unaided. 2.3.3: the quick start in both READMEs aims at 60 seconds; only the install step is timed, 2.9 s and 3.3 s in an empty folder, by Claude; the target needs this reader | P0 blocker | The maintainer runs the one-page [external read-through protocol](external-read-protocol.md) with one real person; stalls enter this register | Open, maintainer action; protocol written 2026-12-21 |

## Majors and minors, registered and bounded

| Where | Gap, measured | Severity | Chosen fix | State |
|---|---|---|---|---|
| Proof breadth | Before-and-after cases and the prove report come from one product and one day; desktop, forms, dashboards and landing references ship without a worked prove case yet. Since 2.3.1 every terrain has a fictional review against a grid sealed before it, desktop product and AI output and conversation included ([terrain cases](cases/README.md)); none of those is a lived case | P1 major, waived | State it in the announcement; second-domain prove case, form or dashboard, anonymised | Waiver W2, see below |
| Hero visual | Replaced on main by pull request 2, merged 2026-12-21: blue PNG hero and three PNG illustrations in both READMEs, beige SVG retired; GitHub social preview replaced, as reported by the maintainer. Contrast of the new PNGs not measured by Claude, link card not checked in a chat; the image GitHub serves for it was downloaded and read on 2026-12-22 | P2 minor | Measure the lowest text contrast of the four PNGs from their source colours; check the social preview once in a real link card | Open, not verified |
| GitHub repository settings | Description in place with UI and UX, checked 2026-12-18. Social preview replaced 2026-12-21, as reported by the maintainer, not verified by Claude. Topics: no check since 2026-12-18, when they were empty. 2.3.3: exact values for twenty topics, the release, the social preview check and four Discussions categories written in [repository-showcase.md](repository-showcase.md). 2.5.0: two more gestures, the labels `rule-proposal` and `false-refusal` for the issue templates, and private vulnerability reporting for SECURITY.md, with exact paths in the same page. 2026-12-22, by Claude through the GitHub API: both labels created and read back; description in place; 16 of the 20 topics present, missing `wcag`, `ux-review`, `claude-skills`, `design-guidelines`; Discussions off; private vulnerability reporting off. The session's access refuses the last three writes. The page's social image answers, 1280 × 640 PNG, blue visual | P2 minor | Maintainer gestures left, exact values in [repository-showcase.md](repository-showcase.md): four topics, private vulnerability reporting, Discussions, release once merged | Open, maintainer action, labels done |
| Tagged release | No tag and no GitHub release on the remote, checked 2026-12-21 with `git ls-remote --tags`: 0 tags. README.md and CHANGELOG.md tell readers to pin the commit they reviewed until one exists | P2 minor | The review branches were merged on 2026-12-22; maintainer gesture left: tag and release with the exact values in [repository-showcase.md](repository-showcase.md) | Open, maintainer action |
| Evals | 2026-12-21, by Claude on branch `reference/claude-phase-2-evals`: six briefs, three runs without and three with the skill, same pinned model, Claude Code 2.1.353, 36 runs scored against grids sealed in `f2ce2e8`. Won briefs 1, 5, 6; tie 2, 4; lost 3. Threshold adopted by the maintainer 2026-12-21: 6 of 6 won, no tie, no loss; reached 3 of 6. Round 2, 2.1.0, harder fixtures sealed in `d17623f`, NMU-011 fixed: won 1, tie 5, lost 0, false positives 0 in both arms; not reached. See [round 1](evals/2026-12-21-claude-code/README.md) and [round 2](evals/2026-12-21-claude-code-round-2/README.md). With the same model, the baseline catches nearly every planted defect; the skill's measured difference is in delivery (top-tier severity, hypotheses, Not reviewed, retest, measures), which the sealed comparison rule does not count. 2.4.0: a [round 3 proposal](evals/round-3-proposal.md) measures what no round had: remake, already good, ship, with blind re-grading. 3.0.1: [round 3](evals/2026-12-22-claude-code-round-3/README.md), sealed in `6660f29`, 18 runs on 3.0.0: won remake (planted IDs left 6 / 0) and already good (changed lines 367 / 100), tie ship (0 / 0), lost none; second grader of the same family, agreement 107 of 108. Limits found: the author's "already good" fixture held a NMU-006 P0; the ship fixture did not separate the arms; fixtures, runs and grading still share one model family. 3.1.0: the round 3 briefs on [a smaller model](evals/2026-12-22-3-1-0/README.md#measure-7-a-smaller-model): won 2, tie 1 again, 5 / 0, 144 / 80, 0 / 0; its baseline was not weaker | P1 major | Decided 2026-12-22: keep the sealed rule and the threshold; next, a second agent, the smaller model being done; never write fixtures that only a rule name can catch; before sealing a "compliant" fixture, have it read against every card by someone other than its author | Open: review threshold adopted, not reached in two rounds; round 3 won 2, tie 1 |
| Eval brief 2, tie | Round 1: baseline caught both planted blockers in 3 of 3 runs, as the skill did. Round 2, harder fixture: tie again, 6 of 6 each. Briefs 3, 4, 5 and 6 also tie in round 2 | P2 minor | Protocol point 5: harder fixture for the next run; a defect only a rule catches, since the adopted threshold counts a tie as a failure | Open |
| Eval brief 4, tie | Both arms caught both planted majors in 3 of 3 runs; no false positive in either arm. One baseline run gave a wrong late-row count, recorded, not scored | P2 minor | Protocol point 5: harder fixture for the next run, since the adopted threshold counts a tie as a failure | Open |
| Report format slips | Eval runs with the skill, 2026-12-21: 3 of 18 cite no rule ID; 2 of those 3 have no v2 report block; one wrote "NMU-17" for NMU-017 | P2 minor | SKILL.md states since 3.0.2 that the whole v3 block is due in every final report | Open, watch, narrowed in 3.0.2 |
| Verdict word when a P0 waits for a decision | [Block check](evals/2026-12-22-v3-block-check/README.md#seen-not-declared), 2026-12-22, nine runs on 3.0.2: the same kind of fact, a success shown with no server behind it, reads ESCALATE in seven reports, REVISE in one, PASS with a hypothesis in one. The format does not rank REVISE and ESCALATE | P2 minor | Recommended: advise ESCALATE when the only correction left is a missing product decision, the reason naming the open P0; advice to the writer, both words still conform | Open, decision needed |
| Applicability rule, over-downgrade risk | In the 1.4.1 rerun, code never called from the reviewed screen (a validation handler with NMU-008, NMU-014 and NMU-038 failures) was reported as debt, not blockers. Correct for that fictional fixture, where nothing calls it; risky on a partial code excerpt. 2026-12-21, two Claude Code runs: wired delete and save handlers were judged as P0 verdicts, not downgraded | P2 minor | Watch in evals and the second-agent test; if a wired handler is downgraded, the rule requires searching callers before any downgrade | Open, watch |
| Router discipline | 2026-12-21 blind run: route stated as three references, but the review checklist and two test specifications were also read, cut at 400 lines. The rerun read exactly three. Phase 4 replay, six runs: four also read the review checklist; one 2.3.0 run named the mobile reference in its route line and did not open it; two read exactly the three they named. Phase 5 terrain cases, two 2.3.0 runs: each read exactly the three it named | P2 minor | Watch; 2.3.0 says card files do not count against the three; the review checklist stays a fourth reference that needs a stated reason | Open, watch |
| tests/motion.md:53 | A comment cites SKILL.md for the 120 to 220 ms daily range; that range lives in references/animation.md since 2.0.0 | P3 polish | Point the comment at references/animation.md when the motion specification is next touched | Open |
| Card test fields | NMU-021, NMU-022 and NMU-023 are measured by static checks in [tests/targets.md](../skills/no-more-ugly/tests/targets.md) that their cards do not list; NMU-045 links [tests/motion.md](../skills/no-more-ugly/tests/motion.md), which names looping animation among what it refuses but holds no check for it. Each rule page states the real coverage | P3 polish | Align the test fields when those cards next change for another reason | Open |
| Applicability text read strictly, other cards | Same proof: NMU-007, "Frequent gesture", is a hypothesis in 2 of 3 runs of the phase 4 screen, "frequency not confirmed"; NMU-005, "Daily navigation", in 1 of 3 runs of eval brief 1, where round 1 had 3 findings of 3; NMU-017, "Root screen with no back need", on an active tab nothing marks: 0 of 3, against 3 of 3 on 3.0.2 | P2 minor | Re-read the 45 "Applies when" texts against their thresholds and list those that ask for more than the threshold does | Open, watch |
| Report block with a smaller model | [3.1.0 proof](evals/2026-12-22-3-1-0/control.md#results-after-adoption): 5 whole blocks of 9 before the delivery checklist asked for it again, 9 of 9 after, then 5 of 6 on more runs of one brief. The pinned model: every review of the day | P2 minor | Watch; rerun when a report drops it on the pinned model | Open, watch, narrowed |
| Already-good screen redesigned by a smaller model | Same record: over 18 with-skill runs of the already-good brief, 10 to 182 changed lines, five of them above 60, against 32 to 106 over nine runs without the skill. The median is lower with the skill, the worst run is not | P2 minor | Say in the delivery checklist, for a passing screen, that refinements are counted, at most three (NMU-034), then measure on six runs an arm | Open |
| Directions compared, shown to the user | 3.2.0, navigation remakes: on 3.1.0, 1 of 3 built, none named another direction; on 3.2.0, 4 of 4 built. The other directions were named in 1 of 3 answers, then in the only run made after the wording asked for it. On 3.3.0, [three more runs](evals/2026-12-22-directions/README.md): 3 of 3 built, named in 2 of 3, bar missed. On 3.3.1, asked for in the delivery checklist too: [2 of 3 again](evals/2026-12-22-3-3-1/README.md) | P2 minor | Ask for it where the final summary is written, then three runs, bar 3 of 3 | Open |
| Instructions cut at reading | One review of three on 3.1.0 cited states.md without having been shown it: grouped commands are cut past a size | P2 minor | Ask to read each reference alone and whole | Open, postponed |
| Business rule added on a fix | [Fictional dashboard case](cases/2026-12-22-dashboard-form/README.md), 3.3.0: asked to fix, the agent also refused an empty customer and a quantity under 1, said so and asked after the fact | P2 minor | Watch; the safety section already says to ask first | Open, watch |
| Words loaded | Mobile review 5,308 words, target 4,800 in the [standards](../STANDARDS.md) | P2 minor | Move installed-app rules and stress protocols to files read on need, measured on verdicts | Open, postponed |
| NMU-006 and essential motion | [3.1.0 proof](evals/2026-12-22-3-1-0/README.md#seen-not-declared): NMU-039 and NMU-045 set essential motion aside, NMU-006 does not; one run asked whether a simulation started with Enter counts as an animated keyboard action. Kept as a hypothesis, no false refusal | P3 polish | Decide whether NMU-006 takes the same bounded exception when that card next changes | Open |
| Browser specification blind to the cards' exceptions | It lists inline links, unstyled controls, inactive text, logotypes and spaced dense targets as failures; the cards set them aside since 3.1.0. Written in "What it cannot prove" | P3 polish | Recognise the three that a page can tell by itself, inline link, disabled control and spacing, in a later version, measured on fixtures | Open |

## Waivers, with expiry

| ID | Rule masked | Reason | Scope | Cap | Test | Owner | Expiry |
|---|---|---|---|---|---|---|---|
| W2 | Proof breadth beyond mobile | One lived product, stated in README limits and llms.txt | Desktop, forms, dashboards, landing references | No worked prove claim for those surfaces; announcement states the limit | Second-domain prove case in v2 format, or expiry review renewing with a new reason | Maintainer | 2027-01-31, or a second-domain prove case, whichever comes first |

An expired waiver equals failure: at expiry it is renewed with a new reason or the gap returns to blocker.

## History, fixed in 3.3.0

| Gap | Fixed by | Proof |
|---|---|---|
| Applicability of NMU-005, 007 and 017: the same fact, a finding in one review and a hypothesis in the next | 3.3.0: main screens, creation and the screen's main task count as frequent, no usage data needed; a root screen still owes its active state; two hypothesis examples that asked for usage figures replaced | [Three rules](evals/2026-12-22-3-3-0/README.md): 3 of 3 each, silent on the already-good screen, 14 rules of 14 in common over three reviews |

## History, fixed in 3.1.0

| Gap | Fixed by | Proof |
|---|---|---|
| Exceptions of the standards not written in NMU-001, 003, 013, 037, 039, 042 and 045 | 3.1.0, decided by the maintainer: each written and bounded in "Does not apply when", after a second reading of the criterion. Spacing in NMU-042 covers dense targets only, since the wording first proposed would have undone the primary threshold | [Measure 1](evals/2026-12-22-3-1-0/README.md#measure-1-exceptions): 38 of 38 exceptions left alone, 41 of 42 defects found; [measure 2](evals/2026-12-22-3-1-0/README.md#measure-2-false-refusals): 0 compliant element newly refused |
| NMU-044 card and browser test disagreed on a glyph | 3.1.0: "whose name has no letter or digit" | [Measure 5](evals/2026-12-22-3-1-0/README.md#measure-5-applicability-on-the-index): the "⋯" buttons a finding in 3 of 3 runs, against 3 of 6 before |
| Archetype risks not loaded on review: a generated figure with no source missed | 3.1.0: NMU-027 covers generated answers, a figure marked as generated set aside | [Measure 3](evals/2026-12-22-3-1-0/README.md#measure-3-nmu-027-on-a-generated-figure): found in 3 of 3, no false positive |
| Mobile reviews skipped landscape: Settings unreachable, seen by 1 of 3 runs, outside the report | 3.1.0: landscape required on the mobile route when a bar is fixed or a drawer opens | [Measure 4](evals/2026-12-22-3-1-0/README.md#measure-4-landscape): in the report in 3 of 3 |
| Card files skipped before citing | 3.1.0: both applicability fields on each index line, equality proved by script | [Measure 5](evals/2026-12-22-3-1-0/README.md#measure-5-applicability-on-the-index): no rule cited outside its applicability; every cited card read in 3 of 3. Its side effect is the next row |
| NMU-038 written as a hypothesis once its applicability stood on the index: a finding in 6 runs of 6 on 3.0.2, 0 of 6 on the first 3.1.0 | 3.1.0, decided by the maintainer: "Repeated submission sends a second request" replaces "Duplicate created" | [Control](evals/2026-12-22-3-1-0/control.md#results-after-adoption): 6 of 6 again, no false positive; the double send of the AI screen is still missed, a finding in 2 of 3 runs on 3.0.2 |
| Browser specification sampled the load event only | 3.1.0: measured once finite animations end; optional ready selector and pointer-only declaration | [Run 7](../skills/no-more-ugly/tests/browser.md#fixture-runs-recorded) |

## History, fixed in 3.0.2

| Gap | Fixed by | Proof |
|---|---|---|
| Report v3 block in final reports: 6 of 9 with-skill final reports carried it in round 3, and one could not name its version, which sat only in the front matter | 3.0.2, decided by the maintainer: SKILL.md asks for the whole block in every final report and writes the version on its Skill line | [Block check](evals/2026-12-22-v3-block-check/README.md), measure pushed first: 9 of 9 carry the block, 9 of 9 name the version |
| Browser specification and native date fields: the Tab walk reported itself incomplete on a page with a date field. Worse, found while fixing it: a date field placed first ended the walk after one stop, and every later control passed unmeasured | 3.0.2: up to ten presses in a row on the same element are one stop; past that, a keyboard trap, reported incomplete | Run 6 of the [browser specification](../skills/no-more-ugly/tests/browser.md), 22 fixtures, both defects reproduced on the 2.5.0 version first |
| Form fallback unchecked: a form with no method sends the password in the URL if its script fails; the skill never raised it in eval brief 5 | 3.0.2, decided by the maintainer: out of scope, a security review; the forms reference says so and sends it to Not reviewed | [Forms reference](../skills/no-more-ugly/references/forms-dashboards.md) |
| Report contract additions and open points: lab or field marker, named retester, O3, O5, O8, O9 | 3.0.2, decided by the maintainer: both additions refused with reasons, the four points settled without changing what conforms | [Report specification](report-spec.md#points-settled) |
| NMU-010 indicator contrast: loading.md cited NMU-003, a text rule, for the arc of a ring | 3.0.2: the citation is removed, a contrasted arc is still asked for | [NMU-010](rules/NMU-010.md) |
| README visual, NMU-001 value: the picture and its alternative text in both READMEs read 48 px, the card 44 px | 3.0.2: both alternative texts and the PNG read 44 px; one digit of the picture redrawn, the rest pixel for pixel the same | Pixel difference limited to one digit, 20 × 26 px |

## History, fixed in 3.0.0

| Gap | Fixed by | Proof |
|---|---|---|
| Examples outside the v2 grammar: the located audit example wrapped findings and wrote hypotheses without location, one without rule ID; the hypothesis example of all 45 card files had four segments, without the settling test SKILL.md asks for | 3.0.0: the located audit, the prove example and the second-domain template restated as v3 blocks, one line per item; a settling test added to the 45 card examples, each page with a 3.0.0 history row; the 2.0.0 fictional review kept as written, annotated | 45 card hypothesis examples with five segments, checked by script; [report specification](report-spec.md#migration-from-v2) |

## History, fixed in 2.5.0

| Gap | Fixed by | Proof |
|---|---|---|
| Governance, choices to confirm: the delay between deprecation and retirement was proposed only; two issue templates drafted, not added; the YAML form asked neither for applicability nor for impact on false refusals | 2.5.0, decided by the maintainer on 2026-12-22: delay confirmed; templates added under .github/ISSUE_TEMPLATE; YAML form retired | [Governance](governance.md#decision-log), rows of 2026-12-22 |
| Focus hidden by fixed bars: WCAG 2.2 SC 2.4.11 AA, sticky headers and footers named by its Understanding page; NMU-023 named neither keyboard focus nor sticky elements | 2.5.0, decided by the maintainer: NMU-023 applicability, threshold line, source, method, non-applicability and test widened to a keyboard-focused control entirely hidden by a fixed or sticky element; the browser specification checks it at five points of the focused box | [tests/browser.md](../skills/no-more-ugly/tests/browser.md) run 5: focus-hidden fixture fails NMU-023 on all four Tab stops, focus-clear fixture passes 4 of 4 contexts, NMU-037 variants unchanged |
| NMU-041 without Interaction to Next Paint | Decided by the maintainer on 2026-12-22: not adopted, with its reason on the rule page; no card change | [NMU-041 page](rules/NMU-041.md#source-checked) |
| Files that are not Markdown, for discovery | 2.5.0, decided by the maintainer: CITATION.cff added, "pure Markdown" read as nothing in the repository executes; no plugin marketplace manifest for now | `cffconvert 2.0.0 --validate`: valid against schema 1.2.0 |
| Community files: no SECURITY.md, no code of conduct | 2.5.0, decided by the maintainer: both added, short; each names its channel and promises no response time | [SECURITY.md](../SECURITY.md), [CODE_OF_CONDUCT.md](../CODE_OF_CONDUCT.md) |

## History, fixed in 2.4.0

| Gap | Fixed by | Proof |
|---|---|---|
| Rule pages gave a case that passes and one that fails, none where the rule does not apply; the W3C ACT Rules Format asks examples for passed, failed and inapplicable | 2.4.0: a "Does not apply, fictional" section on each of the 45 pages, written from the card's "Does not apply when"; cards unchanged | Self-check: 45 pages, each card table equal to its card; a research agent counted 0 of 45 pages with such a case at 2.3.1 |
| README.md:17 and README.fr.md:17 said the human "still ends up redoing the work behind the agent", a general claim no measure supports, the kind NMU-028 refuses on a landing | 2.4.0: the author's day, then the measured round 2 result: nearly the same defects found without the skill; retest steps 18 of 18 against 0 of 18, browser measures 15 of 18 against 1 of 18, about three times the time and four times the cost | [Round 2 results](evals/2026-12-21-claude-code-round-2/results.md), totals table |
| The 2.0.0 fictional review said its seal was recorded before the review; no hash is in the repository, and fixture, grid and result entered together in `59319e7` | 2.4.0: a dated note in the example, in both READMEs and in llms.txt | `git log` of the example; later seals are committed and pushed before their runs |
| "46 to 52 px" for navigation rows, a number without a rule ID in references/mobile.md and the review checklist; landing-brand.md said "two or three" refinements where NMU-034 says at most three | 2.4.0: labelled guidance, not a threshold; landing-brand.md aligned on NMU-034 | Loaded words: mobile.md 1,282 to 1,287, landing-brand.md 872 to 870, review checklist 792 to 796 |
| No tagged release row in the register, although both READMEs point here for it | 2.4.0 register row "Tagged release", open, maintainer action | `git ls-remote --tags origin`: 0 tags |

## History, fixed in 2.3.3

| Gap | Fixed by | Proof |
|---|---|---|
| Criterion 1, presence on GitHub: no quick start, no answer to "why was my screen refused", no factual positioning page, maintainer gestures without exact values for release, Discussions and every topic | 2.3.3 quick start at parity in both READMEs; [FAQ](faq.md), each answer linked to its rule page with the index value; [positioning](positioning.md); [repository-showcase.md](repository-showcase.md) with exact values | Install timed twice in an empty folder, installer 1.12.1, Node v22.23.5, warm and empty npm cache: 3.3 s and 2.9 s; licences of axe-core 4.14.1 (MPL-2.0) and lighthouse 13.9.1 (Apache-2.0) read from the npm registry; Vercel README and SKILL.md read 2026-12-21 |
| CREDITS.md entry for Vercel web-design-guidelines out of date: it said the skill fetched its rules at review time | 2.3.3 entry rechecked: README declares MIT, no licence file at the root, rules bundled as a snapshot pinned by commit and SHA-256; lesson-only rule kept | Read 2026-12-21 at raw.githubusercontent.com, LICENSE at the root answers 404 |

## History, fixed in 2.3.2

| Gap | Fixed by | Proof |
|---|---|---|
| Criterion 5, the report contract had no specification: a person or a tool could not write or check a v2 report without reading the skill | 2.3.2 [report specification](report-spec.md): each field, its allowed values, a valid and an invalid example, a line grammar, conformance checks, the compatibility rule, open points and pending additions | Every statement cites the normative lines of SKILL.md, the rule index and the review checklist; the v2 block is byte-identical to 2.0.0 (`ed70c73`), checked 2026-12-21 |
| Criterion 6, governance not written: no lifecycle beyond "a retired rule keeps its ID", no proposal procedure asking for false-refusal impact, no decision log | 2.3.2 [governance](governance.md): four states, transitions and versions with their precedents, proposal and false-refusal procedures, deprecation, decision log read from the changelog and this register | Decisions after 2.0.2 marked proposed, since they live on review branches not yet merged |

## History, fixed in 2.3.0

| Gap | Fixed by | Proof |
|---|---|---|
| Words loaded at every route: references/rejection.md, loaded on every route, held 4,219 words at 2.0.2 and 4,400 at 2.2.0 (`LC_ALL=C wc -w`), 56 % to 68 % of what a route loads | 2.3.0 rule index plus one card file per ID: the index keeps operating rules and one line per rule with its threshold, 1,180 words; card files hold every other field word for word and are read per cited ID | [Load budget](load-budget.md): 3,199 words fewer on each of 13 routes with no card read; proof block against `2c7eab2`, 45 IDs, 495 fields and four sections identical. [Replay](trials/2026-12-21-phase-4-replay/README.md) under a protocol sealed before the runs: quality held on Q1 to Q4, median words loaded 9,635 for 2.2.0 and 5,938 for 2.3.0 |

## History, fixed in 2.2.0

| Gap | Fixed by | Proof |
|---|---|---|
| Criterion 3, rules not citable one by one: no stable page per ID with its source checked, reason, fictional cases and history | 2.2.0 [docs/rules](rules/README.md): 45 pages and an index, each card links its page, the skill does not list them in a route | Self-checks 2026-12-21: 45 cards, 45 index entries, 45 pages, each page's card table equal to its card, every relative link and heading anchor resolves; each source line read against its published standard |
| Card source lines said more than their standard, a P1 by the phase 3 mandate: NMU-013 named WCAG 3.3.1 and 3.3.3 alone, which cover automatically detected input errors, not kept data, next step or server errors; NMU-039 named WCAG 2.3.3 alone, which covers motion triggered by interaction, not every duration nor autonomous motion | 2.2.0 source lines end with "NMU, assumed"; threshold, severity and applicability unchanged | Rule pages [NMU-013](rules/NMU-013.md) and [NMU-039](rules/NMU-039.md) quote the criteria, WCAG 2.2 of 12 December 2024, read 2026-12-21 |
| CREDITS.md and references/landing-brand.md called "under 0.1" the Core Web Vitals "good" bound for layout shift; web.dev says 0.1 or less, at the 75th percentile | 2.2.0 wording in both files; NMU-041 unchanged, stricter at 0.1 | Rule page [NMU-041](rules/NMU-041.md) quotes web.dev, read 2026-12-21 |
| Two phase 1 trial files named the model in their author line, against the mission rule that keeps model identifiers out of repository files; they had been kept so the seal would still match | 2.2.0, at the maintainer's request: the name is removed from the author line of [grid.md](trials/2026-12-21-claude-code/grid.md) and [SEAL.txt](trials/2026-12-21-claude-code/SEAL.txt), nothing else | SEAL.txt keeps the sealed hashes and gives the command that checks the sealed grid in commit `a61bfac`, plus the redacted grid's hash; git history still holds the name |

## History, fixed in 2.1.0

| Gap | Fixed by | Proof |
|---|---|---|
| Eval brief 3 lost in round 1: NMU-011 card read both ways about a missing final 100% beat, one false positive with the skill | 2.1.0 NMU-011 card and loading.md: the beat is guidance, its absence is not a finding | Round 2: no run in either arm faulted the missing beat on the sealed control; brief 3 tie, 0 false positives |

## History, done in 2.0.4

| Gap | Done by | Proof |
|---|---|---|
| Evals: no run scored against baseline, tables in tests/evals.md empty | 2.0.4 eval record, 36 runs, tables filled | [eval record](evals/2026-12-21-claude-code/README.md): fixtures, grids, prompts and run script sealed before the runs, every report verbatim, losses included. The result opened new rows above |

## History, fixed in 2.0.3

| Gap | Fixed by | Proof |
|---|---|---|
| Browser specification fired NMU-004 on checkboxes and other inputs that take no typed text, against the card's "editable input" | 2.0.3 tests/browser.md, new must-pass fixture | Run 2026-12-21, Node v22.23.5, Playwright 1.63.0, Chromium 158.0.8127.88: compliant and checkbox fixtures pass 4 of 4 contexts, every failing variant still fails on its ID |
| READMEs did not say where the one command installs, and listed no `.agents/skills` path for Codex or Cursor | 2.0.3 install section, both READMEs | Install run 2026-12-21 with installer 1.12.1; Codex 0.179.0 lists the skill from four folders, see [agent trials](agent-trials.md) |
| Agent report put two rule IDs on one line and a remark with no rule ID among findings | 2.0.3 SKILL.md: one rule ID per line, no finding without a card | Rerun 2026-12-21, same prompt and fixture, not blind: one ID per line, no remark without ID |

## History, fixed in 2.0.2

| Gap | Fixed by | Proof |
|---|---|---|
| Browser specification contrast ignored effective opacity and placeholder text; Tab walk bounded by a partial control list and stopped at the first unread stop; autonomous motion unmeasured | 2.0.2 tests/browser.md and fixtures | Fixture run 2026-12-18, Node v24.22.1, Playwright 1.66.1, Chromium, host project outside the repository: compliant passes 4 of 4 contexts, opacity, placeholder, custom-control focus and infinite-motion variants fail on NMU-003, NMU-003, NMU-037 and NMU-045 |
| README and llms.txt recopied a stale install state contradicting this register | 2.0.2 coherence pass | Install and triggering state stated only here; READMEs and llms.txt point here |
| Rule IDs cited without their value; checklist listed P1 cards under Blockers; try-it prompt pointed at SKILL.md alone on a moving branch | 2.0.2 coherence pass | Values next to IDs in references and llms.txt; NMU-044 and NMU-045 under Majors; whole folder at a pinned commit in both READMEs |
| Repository waiver table lacked cap and test columns required by NMU-032 | 2.0.2 register alignment | W2 carries cap and test; delivery checklist waiver line aligned |
| 2.0.1 changelog wording claim incomplete | 2.0.2 corrective entry | Residues fixed in 2.0.2, 2.0.1 entry left as recorded |

## History, fixed in 2.0.1

| Gap | Fixed by | Proof |
|---|---|---|
| Browser specification stopped at the first failure, accepted a glyph as a name, did not test focus although it cited NMU-037 | 2.0.1 tests/browser.md | Fixture run 2026-12-18, Node v22.23.5, Playwright 1.63.0: compliant passes 4 of 4 contexts, nine variants fail on their ID |
| Review example missed two targets under threshold | 2.0.1 dated recheck in examples/review-fictional-app.md | Search field 42 px, bottom-bar links 43 px, measured in Chromium at 390 × 844 |
| ID substitution broke sentences in READMEs, checklists, references | 2.0.1 wording pass | "below NMU-003" and similar rewritten, French parity restored |
| Operating rules lost in the 2.0.0 condensation | 2.0.1 rejection.md operating rules | Severity obligations, verdict words, applicability rule, waiver example back |
| Release notes 2.0.0 said W1 open while the register retired it | 2.0.1 notes fix | One statement, W1 retired |

## History, fixed in 2.0.0

| Gap | Fixed by | Proof |
|---|---|---|
| Threshold values without a canonical home | 2.0.0 rule cards NMU-001 to NMU-045; 2.0.1 self-check "numbers match their card" | Cards carry threshold, source, method, applicability; values repeated in READMEs and checklists sit next to their ID |
| Report format not comparable line by line | 2.0.0 fixed report fields | SKILL.md, checklists, examples aligned |
| Browser measures absent | 2.0.0 Playwright specification and fictional fixtures | Results recorded only after real run; otherwise not run |
| Prove report human retest, waiver W1 | Maintainer finger retest on installed app, 2026-12-18 | Global result OK reported by maintainer; no gesture-by-gesture detail supplied, landscape and keyboard not separately reported |
| Skill untested on a fictional app with planted defects | 2.0.0 fictional review, examples/review-fictional-app.md | Grid sealed before review: 11 of 11 planted found with correct ID and severity, 0 false positives, 3 of 3 traps kept as hypotheses, one run, fixture author knows the rules |

## History, fixed in 1.4.1

| Gap | Fixed by | Proof |
|---|---|---|
| Triple proof slips in agent output: a suspected NMU-002 raised a P1 to P0; NMU-003 reported P0 on a token no visible text used | 1.4.1 rule: a suspicion never raises severity; applicability is what the user meets | Same headless review, same fictional fixture, rerun with 1.4.1: NMU-002 written as a hypothesis with NMU-023 kept P1, NMU-003 written as hypothesis and registered debt. One run, one agent |

## History, fixed in 1.4.0

| Gap | Fixed by | Proof |
|---|---|---|
| One-command install from the default branch | Merge of the 1.4.0 lot | Documented command run in a clean project: one skill, whole folder, Claude Code and Codex layouts, version 1.4.0 |
| SKILL.md frontmatter not valid YAML, installer found no skill | 1.4.0 audit lot | PyYAML and js-yaml parse it; installer lists and installs the skill from a local copy |
| Blockers table rendered as plain text, 4 header cells over 3 delimiter cells | 1.4.0 audit lot | Cell counts equal in every table; GitHub file page renders the table on the pushed branch, none on the default branch before merge |
| Located audit example marked a blocker P1 and was not ranked | 1.4.0 audit lot | NMU-003 P0, findings ranked P0 first |
| Targets specification passed a 14 px input and failed any component containing an input | 1.4.0 audit lot | Fictional fixtures: compliant passes, 14 px and 15 px inputs fail |
| Thresholds without source or method, seven thresholds without rule ID | 1.4.0 audit lot | Source column, measuring methods, NMU-037 to NMU-045 |
| Success toast required before network even on irreversible actions | 1.4.0 audit lot | NMU-008 narrowed: pending then confirmed for irreversible or financial actions |
| SKILL.md sent the agent to an unpinned remote branch | 1.4.0 audit lot | Agent asks the human for the whole folder at the reviewed commit |

## History, fixed in 1.3.0

| Gap | Fixed by | Proof |
|---|---|---|
| Findings without stable IDs, location or triple proof; hypotheses mixed with verdicts | 1.3.0 benchmark lot | Rule IDs NMU-001 to NMU-036, located report format, triple proof, worked audit example |
| Before-and-after proof not same-state, density implied | 1.3.0 benchmark lot | Same-state protocol and counted density in rejection reference and both READMEs |
| No router, references loaded wholesale; no intent gate or direction stop | 1.3.0 benchmark lot | Router three references maximum, intent gate, direction five lines, already-good verdict in SKILL.md |
| Waivers without expiry; severity words without mapping | 1.3.0 benchmark lot | Waiver reason, scope, expiry, expired or useless equals failure; P0 to P3 mapping |
| Stress testing unnamed; domains silently not reviewed | 1.3.0 benchmark lot | Break, state-machine, viewport-audit protocols; Not reviewed written |
| No product context template, archetypes, evals or installation troubleshooting | 1.3.0 benchmark lot | Design-context and product-archetypes references, evals against baseline, troubleshooting both READMEs |

## History, fixed in 1.2.0

| Gap | Fixed by | Proof |
|---|---|---|
| Hero visual old promise, small pink text under 4.5:1, heavy embedded raster | 1.2.0 lot | Light true vector, UI and UX promise, ink and darkened accent text measured at least 4.5:1 |
| Test specifications with undefined helpers | 1.2.0 lot | Every helper defined, executable once copied into a host project |
| Report format weaker than the checklist | 1.2.0 lot | Classification, baseline and register fields aligned in SKILL.md and delivery checklist |
| Installed web app without manifest, icons, theme, shell, update | 1.2.0 lot | Dedicated section with observable thresholds in the mobile reference |
| Forms and accessibility promised wide, covered thin | 1.2.0 lot | Forms and dense dashboards reference, desktop and landing references |
| Unmeasured time claims in the showcase | 1.2.0 lot | Claims removed or marked as reading guidance, no invented figure |
| Three credit licences unverified | 1.2.0 lot | Verified 2026-12-18, result written in CREDITS.md, lesson-only where no licence file exists |
| French parity, llms.txt without prove report, unfinished examples | 1.2.0 lot | Same sections both READMEs, prove report linked, fictional figures marked |
| Manual install without exact paths, SKILL.md alone breaking links | 1.2.0 lot | Exact path per agent, whole folder travels, entry-point note |
