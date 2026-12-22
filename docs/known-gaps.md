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
| Hero visual | Replaced on main by pull request 2, merged 2026-12-21: blue PNG hero and three PNG illustrations in both READMEs, beige SVG retired; GitHub social preview replaced, as reported by the maintainer. Contrast of the new PNGs not measured by Claude, link card not checked | P2 minor | Measure the lowest text contrast of the four PNGs from their source colours; check the social preview once in a real link card | Open, not verified |
| GitHub repository settings | Description in place with UI and UX, checked 2026-12-18. Social preview replaced 2026-12-21, as reported by the maintainer, not verified by Claude. Topics: no check since 2026-12-18, when they were empty. 2.3.3: exact values for twenty topics, the release, the social preview check and four Discussions categories written in [repository-showcase.md](repository-showcase.md). 2.5.0: two more gestures, the labels `rule-proposal` and `false-refusal` for the issue templates, and private vulnerability reporting for SECURITY.md, with exact paths in the same page | P2 minor | Maintainer gestures with exact values in [repository-showcase.md](repository-showcase.md): topics, release once merged, Discussions, social preview checked in a link card | Open, maintainer action |
| Tagged release | No tag and no GitHub release on the remote, checked 2026-12-21 with `git ls-remote --tags`: 0 tags. README.md and CHANGELOG.md tell readers to pin the commit they reviewed until one exists | P2 minor | Maintainer gesture once the review branches are merged: tag and release with the exact values in [repository-showcase.md](repository-showcase.md) | Open, maintainer action |
| Evals | 2026-12-21, by Claude on branch `reference/claude-phase-2-evals`: six briefs, three runs without and three with the skill, same pinned model, Claude Code 2.1.353, 36 runs scored against grids sealed in `f2ce2e8`. Won briefs 1, 5, 6; tie 2, 4; lost 3. Threshold adopted by the maintainer 2026-12-21: 6 of 6 won, no tie, no loss; reached 3 of 6. Round 2, 2.1.0, harder fixtures sealed in `d17623f`, NMU-011 fixed: won 1, tie 5, lost 0, false positives 0 in both arms; not reached. See [round 1](evals/2026-12-21-claude-code/README.md) and [round 2](evals/2026-12-21-claude-code-round-2/README.md). With the same model, the baseline catches nearly every planted defect; the skill's measured difference is in delivery (top-tier severity, hypotheses, Not reviewed, retest, measures), which the sealed comparison rule does not count. 2.4.0: a [round 3 proposal](evals/round-3-proposal.md) measures what no round had: remake, already good, ship, with blind re-grading. 3.0.1: [round 3](evals/2026-12-22-claude-code-round-3/README.md), sealed in `6660f29`, 18 runs on 3.0.0: won remake (planted IDs left 6 / 0) and already good (changed lines 367 / 100), tie ship (0 / 0), lost none; second grader of the same family, agreement 107 of 108. Limits found: the author's "already good" fixture held a NMU-006 P0; the ship fixture did not separate the arms; fixtures, runs and grading still share one model family | P1 major | Maintainer decision: keep the rule and the threshold and test other agents and smaller models, where the baseline may be weaker; or seal, before any new run, a second rule that scores delivery; never write fixtures that only a rule name can catch; round 3, adopted, ran on 2026-12-22; before sealing a "compliant" fixture, have it read against every card by someone other than its author | Open: review threshold adopted, not reached in two rounds; round 3 won 2, tie 1 |
| Eval brief 2, tie | Round 1: baseline caught both planted blockers in 3 of 3 runs, as the skill did. Round 2, harder fixture: tie again, 6 of 6 each. Briefs 3, 4, 5 and 6 also tie in round 2 | P2 minor | Protocol point 5: harder fixture for the next run; a defect only a rule catches, since the adopted threshold counts a tie as a failure | Open |
| Eval brief 4, tie | Both arms caught both planted majors in 3 of 3 runs; no false positive in either arm. One baseline run gave a wrong late-row count, recorded, not scored | P2 minor | Protocol point 5: harder fixture for the next run, since the adopted threshold counts a tie as a failure | Open |
| Mobile reviews skip landscape | Eval brief 1, outside the grid: Settings unreachable in landscape, footer drawn over a drawer that cannot scroll, reproduced at 740 × 360 and 667 × 320. Baseline found it 3 of 3, the skill 1 of 3 as a mention outside the report; all three skill runs put landscape under Not reviewed, which [references/mobile.md](../references/mobile.md) line 110 allows for any width not checked | P1 major | Maintainer decision: make a landscape reachability pass required on the mobile route when fixed bars or drawers exist, a rule change announced in a minor version, or keep it under Not reviewed | Open, decision needed |
| Form fallback unchecked | Eval brief 5, outside the grid: a form with no method sends the password in the URL if its script fails. Baseline 2 of 3, the skill 0 of 3 | P2 minor | Maintainer decision: a no-script fallback check in the forms reference, or leave it to security review, stated as out of scope | Open, decision needed |
| Report format slips | Eval runs with the skill, 2026-12-21: 3 of 18 cite no rule ID; 2 of those 3 have no v2 report block; one wrote "NMU-17" for NMU-017 | P2 minor | Watch in the next eval and second-agent runs; if it repeats, SKILL.md states the v2 block is required on every route | Open, watch |
| Report contract additions | Operating rules name verdict words PASS, REVISE, ESCALATE and lab/field method labels; the fixed v2 report has no verdict field, no lab/field marker and no named human retester. Adding any of them changes the report contract. Seen 2026-12-21 in both Claude Code runs: a "What passes" block added between fields, and REVISE written in prose outside the fields. Seen again in the eval runs of 2026-12-21: REVISE and ESCALATE in prose in several with-skill reports. Phase 5 [terrain cases](cases/README.md), two runs: REVISE outside the fields in both, a "Passed (measured)" block in one. 2.3.2: the [report specification](report-spec.md) describes v2 field by field without changing it, lists these three as pending additions and nine open points, O1 to O9, that v2 does not settle: empty sections, location without code, wrapping, the cap, text outside the fields, hypothesis segments, version marker, fourth reference, surface vocabulary. 3.0.0, decided by the maintainer on 2026-12-22: report format v3 adds the verdict field and a Skill line, and settles O1, O2, O4, O6 and O7, migration written in the [specification](report-spec.md#migration-from-v2). Still open: a lab or field marker, a named retester, and O3, O5, O8, O9 | P2 minor | Maintainer decision on the two remaining additions and four open points; any of them is a major version with a written migration | Open, decision needed, narrowed in 3.0.0 |
| Browser specification and native date fields | Round 3 fixture work, 2026-12-22: on a page with `<input type="date">`, the Tab walk of [tests/browser.md](../tests/browser.md) meets the same element twice, as focus moves between the field's inner segments, and reports "NMU-037 Tab sequence completed" false. Reported incomplete, never passed, as the specification says; the fixture used a select instead | P3 polish | Let the walk press Tab again while the same element keeps focus, up to its number of segments, before it concludes; rerun the fixture set | Open |
| Report v3 block in final reports | Round 3, 2026-12-22: 6 of 9 with-skill final reports carry the v3 block; 3 report in prose with measures and no block, although [SKILL.md](../SKILL.md) says "Report in fixed v3 format". One block wrote "version not stated in the local copy": the version sits only in the front matter, which an agent may not see once the skill is loaded | P2 minor | Proposed, not applied: say in SKILL.md that the block is written in every final report, prose or not, and state the version in the body as well as the front matter; measure the share again in the next round | Open, decision needed |
| NMU-001 exceptions | Card cites WCAG 2.5.5 without its equivalent, inline, user-agent and essential exceptions; the browser specification already refuses inline links under threshold and says fix or waive | P2 minor | Maintainer decision: keep stricter applicability, or write bounded exceptions into the card as a behaviour change | Open, decision needed |
| Applicability rule, over-downgrade risk | In the 1.4.1 rerun, code never called from the reviewed screen (a validation handler with NMU-008, NMU-014 and NMU-038 failures) was reported as debt, not blockers. Correct for that fictional fixture, where nothing calls it; risky on a partial code excerpt. 2026-12-21, two Claude Code runs: wired delete and save handlers were judged as P0 verdicts, not downgraded | P2 minor | Watch in evals and the second-agent test; if a wired handler is downgraded, the rule requires searching callers before any downgrade | Open, watch |
| NMU-044 card and browser test disagree | Card applies when the icon-only name is "empty"; [tests/browser.md](../tests/browser.md) fails any name without a letter or digit, so a glyph alone fails. 2026-12-21: the blind run wrote "⋯" buttons as a P1 verdict, the rerun as a hypothesis citing the card | P2 minor | Maintainer decision: write "no letter or digit" into the card applicability, a behaviour change announced in a minor version, or relax the test to the card | Open, decision needed |
| Router discipline | 2026-12-21 blind run: route stated as three references, but the review checklist and two test specifications were also read, cut at 400 lines. The rerun read exactly three. Phase 4 replay, six runs: four also read the review checklist; one 2.3.0 run named the mobile reference in its route line and did not open it; two read exactly the three they named. Phase 5 terrain cases, two 2.3.0 runs: each read exactly the three it named | P2 minor | Watch; 2.3.0 says card files do not count against the three; the review checklist stays a fourth reference that needs a stated reason | Open, watch |
| tests/motion.md:53 | A comment cites SKILL.md for the 120 to 220 ms daily range; that range lives in references/animation.md since 2.0.0 | P3 polish | Point the comment at references/animation.md when the motion specification is next touched | Open |
| Standard exceptions not written in sourced cards | Phase 3 source check, 2026-12-21, by Claude: NMU-003 omits the WCAG 1.4.3 Incidental and Logotypes exceptions; NMU-013 the 3.3.3 security or purpose exception; NMU-037 the 1.4.11 inactive and user-agent exceptions; NMU-039 the 2.3.3 essential exception; NMU-042 the 2.5.8 Spacing, Equivalent, Inline, User Agent Control and Essential exceptions; NMU-045 the 2.2.2 essential exception and its parallel-content condition. NMU-001 keeps its own row. Each [rule page](rules/README.md) lists them with the quoted text | P2 minor | Maintainer decision, card by card: write the exceptions, bounded, as a behaviour change announced in a minor version; or keep the stricter applicability and say so in the source line | Open, decision needed |
| NMU-010 indicator contrast | [references/loading.md](../references/loading.md) asks the desktop ring's arc to meet 4.5:1 and cites NMU-003, whose card applies to visible text; the NMU-010 card writes no contrast number; WCAG 1.4.11 asks 3:1 for graphics needed to understand content | P2 minor | Maintainer decision: give NMU-010 its own contrast threshold, a behaviour change, or have loading.md stop citing NMU-003 for a graphic | Open, decision needed |
| README visual, NMU-001 value | Merged from `main`, pull request 2: README.md:170 and README.fr.md:170 (147 before 2.3.0, 148 in 2.3.0, 149 in 2.3.1, 150 in 2.3.2, 158 in 2.3.3), alternative text of `assets/report-with-numbers.png`, and the PNG itself read "threshold 48 px" next to NMU-001; the card says 44 px. Found by the number-next-to-ID check | P2 minor | Maintainer decision: correct the alternative text in both READMEs and the PNG | Open, decision needed |
| Card test fields | NMU-021, NMU-022 and NMU-023 are measured by static checks in [tests/targets.md](../tests/targets.md) that their cards do not list; NMU-045 links [tests/motion.md](../tests/motion.md), which names looping animation among what it refuses but holds no check for it. Each rule page states the real coverage | P3 polish | Align the test fields when those cards next change for another reason | Open |
| Card files skipped before citing | Phase 4 replay, 2026-12-21, three 2.3.0 runs: SKILL.md says to read an ID's card file before citing it; b1 cited 11 IDs in Findings and read no card of them, b2 13 and none, b3 12 and all of them, plus 3 more. No verdict on that fixture depended on a field that now lives only in a card file; on another screen non-applicability (NMU-004 beyond text inputs, NMU-001 against NMU-042) could be missed. [Replay](trials/2026-12-21-phase-4-replay/README.md). Phase 5 terrain cases, two 2.3.0 runs: every ID cited in Findings had its card file read first, whole or from severity to examples; the desktop run kept NMU-001 and NMU-004 off a pointer-only screen | P2 minor | Maintainer decision: keep the 2.3.0 split and watch the next trials; or write "Applies when" and "Does not apply when" on each index line, about 570 words more at every route and still about 2,600 fewer than 2.2.0, a minor without change of meaning | Open, decision needed |
| Archetype risks not loaded on review | Phase 5 [AI conversation case](cases/2026-12-21-ai-conversation/README.md), 2026-12-21: the review route loads rejection, one surface reference and states; the archetype table that ties "figures sourced or marked generated" to NMU-027 is routed only for a new product. The run saw a generated figure with no source and wrote that no card covers it: the NMU-027 card is titled "Tables and dashboards". One expected P1 missed | P2 minor | Maintainer decision: write into the NMU-027 card that it applies to any figure shown, generated answers included, a behaviour change; or route product-archetypes on review when the screen matches an archetype; or leave it and state the limit | Open, decision needed |
| Browser specification samples the load event only | Phase 5 [terrain cases](cases/README.md): [tests/browser.md](../tests/browser.md) measures once, at load. Desktop case: it fails NMU-001 on touch for a screen kept off phones, NMU-023 with no fixed bar, NMU-007 and NMU-045 on a 700 ms loading spinner, where the cards do not apply, and it misses the table rows, loaded after its sample. AI case: it reads the first frame of a 300 ms entry animation as 1:1 contrast, and reaches none of the eight expected verdicts, which need a question, a tap, a failure or a timer. Both runs measured with their own scripts and raised none of these | P2 minor | Maintainer decision: have the specification wait for running animations and a host-given ready selector, and skip touch where the host declares a pointer-only screen; or write these limits into its known limits. A test change, no rule change | Open, decision needed |

## Waivers, with expiry

| ID | Rule masked | Reason | Scope | Cap | Test | Owner | Expiry |
|---|---|---|---|---|---|---|---|
| W2 | Proof breadth beyond mobile | One lived product, stated in README limits and llms.txt | Desktop, forms, dashboards, landing references | No worked prove claim for those surfaces; announcement states the limit | Second-domain prove case in v2 format, or expiry review renewing with a new reason | Maintainer | 2027-01-31, or a second-domain prove case, whichever comes first |

An expired waiver equals failure: at expiry it is renewed with a new reason or the gap returns to blocker.

## History, fixed in 3.0.0

| Gap | Fixed by | Proof |
|---|---|---|
| Examples outside the v2 grammar: the located audit example wrapped findings and wrote hypotheses without location, one without rule ID; the hypothesis example of all 45 card files had four segments, without the settling test SKILL.md asks for | 3.0.0: the located audit, the prove example and the second-domain template restated as v3 blocks, one line per item; a settling test added to the 45 card examples, each page with a 3.0.0 history row; the 2.0.0 fictional review kept as written, annotated | 45 card hypothesis examples with five segments, checked by script; [report specification](report-spec.md#migration-from-v2) |

## History, fixed in 2.5.0

| Gap | Fixed by | Proof |
|---|---|---|
| Governance, choices to confirm: the delay between deprecation and retirement was proposed only; two issue templates drafted, not added; the YAML form asked neither for applicability nor for impact on false refusals | 2.5.0, decided by the maintainer on 2026-12-22: delay confirmed; templates added under .github/ISSUE_TEMPLATE; YAML form retired | [Governance](governance.md#decision-log), rows of 2026-12-22 |
| Focus hidden by fixed bars: WCAG 2.2 SC 2.4.11 AA, sticky headers and footers named by its Understanding page; NMU-023 named neither keyboard focus nor sticky elements | 2.5.0, decided by the maintainer: NMU-023 applicability, threshold line, source, method, non-applicability and test widened to a keyboard-focused control entirely hidden by a fixed or sticky element; the browser specification checks it at five points of the focused box | [tests/browser.md](../tests/browser.md) run 5: focus-hidden fixture fails NMU-023 on all four Tab stops, focus-clear fixture passes 4 of 4 contexts, NMU-037 variants unchanged |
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
