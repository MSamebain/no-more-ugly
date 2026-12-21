# Contributing

Propose a rejection criterion with proof. Data, not opinion.

## Propose a criterion

Open an issue with:

- A real anonymised case. No client names, no real accounts, captures cropped and cleaned.
- The measure and the threshold you propose, and why that number.
- Before and after, same screen, same brief, numbers both sides.
- A test specification if the criterion can fail automatically.
- The exception you would allow, with its reason and cap.

## Propose a threshold change

Bring data: measurements, user consequence, cases where the current threshold is wrong. A threshold change is a behaviour change and ships in a numbered release with changelog motivation, and a history row on the rule's page in [docs/rules](docs/rules/README.md).

## What will be refused, with reasons

- Outside the proven terrain: daily product UI and UX, mobile and installed web app, desktop product, forms and dense dashboards, landing and brand surfaces under the brand's direction. Pure style generation stays out.
- Heavy dependency, detector, hook, CLI, executable binary, telemetry. The skill stays pure Markdown; README illustrations only.
- A rule with no threshold and no observable test.
- Copied code, text, captures or command vocabulary from other projects. Credit inspirations, synthesise principles, write your own.

## Before a release: self-check gestures

Nothing executes in this repository, so these are gestures the maintainer runs by hand, in a clean folder, before tagging. Each one caught a real failure in 1.3.0.

- **Frontmatter parses.** Read the block between the two `---` lines of `SKILL.md` with any strict YAML parser. A colon followed by a space inside an unquoted description breaks it: keep the description quoted.
- **The installer finds the skill.** In an empty folder, list the skills of the repository with the documented installer and its list option. One skill, `no-more-ugly`, or the release waits.
- **Tables render.** Every Markdown table has as many cells in its delimiter row as in its header row; check the rendered page on GitHub.
- **Links resolve.** Every relative link points to a file that exists.
- **Specifications fail when they should.** Copy each test specification into a fictional fixture, run it once compliant and once with one value just under its threshold. It must pass, then fail.
- **Numbers match their card.** Any threshold repeated outside the rule cards, in a README, checklist or reference, sits next to its NMU ID and carries the card's value. A sentence where an ID replaced a number ("below NMU-003") is rewritten so a reader without the cards understands it.
- **The browser specification measures every control.** Run it on the fictional app of the review example: it must report the targets a planted-defect grid did not list.
- **Counts match.** Rules, verbs, archetypes, rule IDs and version are the same in SKILL.md, both READMEs, llms.txt and the changelog.
- **Rule pages match their cards.** 45 cards, 45 pages in [docs/rules](docs/rules/README.md), 45 index rows. Each page's card table equals its card word for word, each card links its page, and a card change ships with its page change in the same commit. A page that differs from its card is the bug; the card holds.

Contributions arrive under MIT, with proof. The maintainer's refusal is motivated, that is the principle of the product.

Maintainers: repository description, topics, release and social preview settings are recorded in [docs/repository-showcase.md](docs/repository-showcase.md).
