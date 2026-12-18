# Known gaps before sharing

The living register for this repository itself, kept by its own rules:
severity, chosen fix, state. Nothing here is claimed done. Sharing without
reserve waits for the blockers to close; the maintainer decides, eyes open.

## Blockers, open

| Where | Gap, measured | Severity | Chosen fix | State |
|---|---|---|---|---|
| One-command install | Up to 1.3.0 the SKILL.md frontmatter did not parse as YAML and the installer reported no valid skill. Frontmatter quoted in 1.4.0; installer run from a local copy of the corrected folder: one skill found, whole folder installed for Claude Code and Codex | P0 blocker | Merge to the default branch, run the documented command in a clean project, then trigger one review in two agents; record exact result and paths | Open. Verified 2026-12-18: a fresh clone of the pushed branch installs one skill, whole folder, for Claude Code and Codex. The documented command reads the default branch, which still fails until the merge. Agent triggering not verified |
| External read-through | No outside reader has installed and run a review unaided | P0 blocker | One external reader installs, runs the review prompt on a screen, reports where they stalled; gaps enter this register | Open |

## Majors and minors, registered and bounded

| Where | Gap, measured | Severity | Chosen fix | State |
|---|---|---|---|---|
| Prove report | Human phone retest, six precise gestures, still open; the report says so in its own text | P1 major, waived | Maintainer retest on the installed web app, result dated in the prove report, gaps named if any | Waiver W1, see below |
| Proof breadth | Before-and-after cases and the prove report come from one product and one day; desktop, forms, dashboards and landing references ship without a worked prove case yet | P1 major, waived | State it in the announcement; second-domain prove case, form or dashboard, anonymised | Waiver W2, see below |
| Hero visual | Lowest text contrast 7.05:1, measured from its colours. Rendered headless at 400 × 210: title and promise legible, panel labels not, as expected at that size. GitHub social preview needs a PNG, JPG or GIF, not this SVG | P1 major | Export a 1280 × 640 PNG for the social preview, see [repository-showcase.md](repository-showcase.md); check it once in a real link card | Bounded, partly verified |
| GitHub repository settings | Description still without UI and UX, topics not confirmed in place, no tag, no release, no social preview | P2 minor | Maintainer gestures with exact values in [repository-showcase.md](repository-showcase.md): description, topics, tag and release v1.4.0 with notes, social preview PNG | Open, maintainer action |
| Evals | Six briefs written, no run scored | P2 minor | Run one brief without and with the skill, same model and state, publish both scores, losses included | Open |

## Waivers, with expiry

| ID | Rule masked | Reason | Scope | Alternative proof | Owner | Expiry |
|---|---|---|---|---|---|---|
| W1 | Prove report human retest | The report states plainly that the finger proof is not done; nothing is claimed | examples/prove-mobile-navigation.md only | 72 of 72 app tests and build green, recorded in the report | Maintainer | 2027-01-31 |
| W2 | Proof breadth beyond mobile | One lived product, stated in README limits and llms.txt | Desktop, forms, dashboards, landing references | Rules, retests and checklists written per surface | Maintainer | 2027-01-31, or a second-domain prove case, whichever comes first |

An expired waiver equals failure: at expiry it is renewed with a new reason or the gap returns to blocker.

## History, fixed in 1.4.0

| Gap | Fixed by | Proof |
|---|---|---|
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
