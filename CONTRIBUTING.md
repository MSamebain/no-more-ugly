# Contributing

Propose a rejection criterion with proof. Data, not opinion. The [code of conduct](CODE_OF_CONDUCT.md) applies; security reports follow [SECURITY.md](SECURITY.md).

## Propose a criterion

Open an issue with the [rule proposal template](.github/ISSUE_TEMPLATE/rule-proposal.md); [governance](docs/governance.md#proposing-a-rule) says what each part must prove. A refusal you think is wrong goes in the [false refusal template](.github/ISSUE_TEMPLATE/false-refusal.md). In short, a proposal brings:

- A real anonymised case. No client names, no real accounts, captures cropped and cleaned.
- The measure and the threshold you propose, and why that number.
- Before and after, same screen, same brief, numbers both sides.
- A test specification if the criterion can fail automatically.
- The exception you would allow, with its reason and cap.
- When the rule applies and when it does not, and the compliant elements of the sealed grids it would refuse.

## Propose a threshold change

Bring data: measurements, user consequence, cases where the current threshold is wrong. A threshold change is a behaviour change and ships in a numbered release with changelog motivation, and a history row on the rule's page in [docs/rules](docs/rules/README.md). The value changes on the rule's line of the index in [references/rejection.md](skills/no-more-ugly/references/rejection.md), the only place thresholds live.

## What will be refused, with reasons

- Outside the proven terrain: daily product UI and UX, mobile and installed web app, desktop product, forms and dense dashboards, landing and brand surfaces under the brand's direction, AI output and conversation (fictional case only so far). Pure style generation stays out.
- Heavy dependency, detector, hook, CLI, executable binary, telemetry. The skill stays pure Markdown; nothing in the repository executes. README illustrations and data files that nothing runs, such as CITATION.cff, are the only other files.
- A rule with no threshold and no observable test.
- Copied code, text, captures or command vocabulary from other projects. Credit inspirations, synthesise principles, write your own.

## Before a release: self-check gestures

Nothing executes in this repository, so these are gestures the maintainer runs by hand, in a clean folder, before tagging. Each one caught a real failure in 1.3.0.

- **Frontmatter parses.** Read the block between the two `---` lines of `skills/no-more-ugly/SKILL.md` with any strict YAML parser. A colon followed by a space inside an unquoted description breaks it: keep the description quoted.
- **The installer finds the skill.** In an empty folder, list the skills of the repository with the documented installer and its list option. One skill, `no-more-ugly`, or the release waits.
- **Tables render.** Every Markdown table has as many cells in its delimiter row as in its header row; check the rendered page on GitHub.
- **Links resolve.** Every relative link points to a file that exists.
- **Specifications fail when they should.** Copy each test specification into a fictional fixture, run it once compliant and once with one value just under its threshold. It must pass, then fail.
- **Numbers match their card.** Any threshold repeated outside the rule index, in a README, checklist, reference or card file, sits next to its NMU ID and carries the index line's value. A sentence where an ID replaced a number ("below NMU-003") is rewritten so a reader without the cards understands it.
- **The browser specification measures every control.** Run it on the fictional app of the review example: it must report the targets a planted-defect grid did not list.
- **Counts match.** Rules, verbs, archetypes, rule IDs and version are the same in SKILL.md, both READMEs, llms.txt, CITATION.cff and the changelog. SKILL.md carries the version twice, in the front matter and on the Skill line of its report block, because an agent may not see the front matter.
- **Rule pages match their cards.** 45 index lines, 45 card files in skills/no-more-ugly/references/cards, 45 pages in [docs/rules](docs/rules/README.md). A card is its index line, with threshold and severity, plus its card file, which holds no threshold. Each page's card table equals its card word for word, each card file links its page, and a card change ships with its page change in the same commit. A page that differs from its card is the bug; the card holds.
- **Loaded words measured.** Count words with `LC_ALL=C wc -w` for SKILL.md, the rule index and the three references of each route, as [docs/load-budget.md](docs/load-budget.md) does. A release that grows what every route loads says by how much in its changelog. A release that moves card text between files runs the proof block of that page against the previous release: no ID lost, no field changed.

Contributions arrive under MIT, with proof. The maintainer's refusal is motivated, that is the principle of the product.

The rule lifecycle, what a proposal must prove, how to report a false refusal and the decision log: [docs/governance.md](docs/governance.md). The report format, field by field, and what changes it: [docs/report-spec.md](docs/report-spec.md).

Maintainers: repository description, topics, release and social preview settings are recorded in [docs/repository-showcase.md](docs/repository-showcase.md).
