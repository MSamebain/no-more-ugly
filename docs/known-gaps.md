# Known gaps before sharing

The living register for this repository itself, kept by its own rules:
severity, chosen fix, state. Nothing here is claimed done. Sharing without
reserve waits for the blockers to close; the maintainer decides, eyes open.

## Blockers, open

| Where | Gap, measured | Severity | Chosen fix | State |
|---|---|---|---|---|
| Skill triggering in two agents | Claude Code verified 2026-12-18: documented command run from the default branch in a clean project, then a headless review asking only "with No More Ugly" loaded the skill by itself and returned located findings with rule IDs, P0 to P3, a STOP on the A, B, C class and Not reviewed. One run, fictional fixture written by the auditor. Codex attempted 2026-12-21 (codex-cli 0.164.0-alpha.9, skill 2.0.2 at `d3529fe`, sealed grid, prompt naming only the skill): no review produced, authentication absent, 401; triggering not verified. Cursor not verified. Full record: [agent-trials.md](agent-trials.md) | P0 blocker | Trigger one review in a second agent, Codex with the maintainer's authentication or Cursor; record agent, version, prompt and result in agent-trials.md | Open: one agent verified, second attempted and not verified |
| External read-through | No outside reader has installed and run a review unaided. Protocol ready for the maintainer to hand to a real person: [external-read-protocol.md](external-read-protocol.md) | P0 blocker | One external reader installs, runs the review prompt on a screen, reports where they stalled; gaps enter this register | Open: protocol written, reader still needed |

## Majors and minors, registered and bounded

| Where | Gap, measured | Severity | Chosen fix | State |
|---|---|---|---|---|
| Proof breadth | Before-and-after cases and the prove report come from one product and one day; desktop, forms, dashboards and landing references ship without a worked prove case yet | P1 major, waived | State it in the announcement; second-domain prove case, form or dashboard, anonymised | Waiver W2, see below |
| Hero visual | Lowest text contrast 7.05:1, measured from its colours. Rendered headless at 400 × 210: title and promise legible, panel labels not, as expected at that size. GitHub social preview needs a PNG, JPG or GIF, not this SVG | P1 major | Export a 1280 × 640 PNG for the social preview, see [repository-showcase.md](repository-showcase.md); check it once in a real link card | Bounded, partly verified |
| GitHub repository settings | Description in place with UI and UX, checked 2026-12-18. Topics empty, no social preview | P2 minor | Maintainer gestures with exact values in [repository-showcase.md](repository-showcase.md): topics, social preview PNG | Open, maintainer action |
| Evals | Six briefs written, no run scored against baseline | P2 minor | Run one brief without and with the skill, same model and state, publish both scores, losses included | Open |
| Report contract additions | Operating rules name verdict words PASS, REVISE, ESCALATE and lab/field method labels; the fixed v2 report has no verdict field, no lab/field marker and no named human retester. Adding any of them changes the report contract | P2 minor | Maintainer decision, then version the contract and document SemVer for report changes in CONTRIBUTING.md | Open, decision needed |
| NMU-001 exceptions | Card cites WCAG 2.5.5 without its equivalent, inline, user-agent and essential exceptions; the browser specification already refuses inline links under threshold and says fix or waive | P2 minor | Maintainer decision: keep stricter applicability, or write bounded exceptions into the card as a behaviour change | Open, decision needed |
| Applicability rule, over-downgrade risk | In the 1.4.1 rerun, code never called from the reviewed screen (a validation handler with NMU-008, NMU-014 and NMU-038 failures) was reported as debt, not blockers. Correct for that fictional fixture, where nothing calls it; risky on a partial code excerpt. One run | P2 minor | Watch in evals and the second-agent test; if a wired handler is downgraded, the rule requires searching callers before any downgrade | Open, watch |

## Waivers, with expiry

| ID | Rule masked | Reason | Scope | Cap | Test | Owner | Expiry |
|---|---|---|---|---|---|---|---|
| W2 | Proof breadth beyond mobile | One lived product, stated in README limits and llms.txt | Desktop, forms, dashboards, landing references | No worked prove claim for those surfaces; announcement states the limit | Second-domain prove case in v2 format, or expiry review renewing with a new reason | Maintainer | 2027-01-31, or a second-domain prove case, whichever comes first |

An expired waiver equals failure: at expiry it is renewed with a new reason or the gap returns to blocker.

## History, fixed in 2.0.3

| Gap | Fixed by | Proof |
|---|---|---|
| The one-command install is interactive and, in a non-interactive shell, exited 0 having installed nothing; neither README said so | 2.0.3 troubleshooting in both READMEs: answer the installer prompts, check the folder landed, manual copy is the headless path | Codex trial 2026-12-21, empty project, stdin closed: installer stopped at "Installation scope", exit 0 in 4 s, project tree empty; record in [agent-trials.md](agent-trials.md), trial operator Rocket |
| Agent trial evidence scattered in this register only | 2.0.3 [agent-trials.md](agent-trials.md) and [external-read-protocol.md](external-read-protocol.md) | Dated table: Claude Code verified 2026-12-18, Codex attempted 2026-12-21 and not verified (401, no authentication), Cursor not verified |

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
