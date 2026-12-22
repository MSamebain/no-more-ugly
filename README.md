# No More Ugly

**A UI and UX product design skill for AI agents. Refuse unproven product UI and UX.**

[![MIT licence](https://img.shields.io/badge/licence-MIT-black.svg)](LICENSE)
[![Version 3.2.0](https://img.shields.io/badge/version-3.2.0-black.svg)](CHANGELOG.md)
[![Markdown only](https://img.shields.io/badge/skill-Markdown%20only-black.svg)](#install)
[![No script, hook or telemetry](https://img.shields.io/badge/no-script%20%C2%B7%20hook%20%C2%B7%20telemetry-black.svg)](#install)
[![Listed in Awesome Agent Skills](https://sagargupta.online/awesome-skills/badge.svg)](https://github.com/Sagargupta16/awesome-skills)

![No More Ugly — Refuse unproven product UI and UX. A refused mobile screen with a side menu, tiny icons, a ghost loading ring and an uncertain toast, next to a proven screen with a loading line, a large Done button and a bottom bar. Measured: 32 px to 48 px targets, 1.34:1 to 7:1 contrast, 3 taps to 1 tap](assets/no-more-ugly-hero.png)

No More Ugly is a small, sharp skill for AI agents that build or modify product interfaces. It teaches them to reject interfaces and experiences that cannot prove themselves: measured thresholds, counted taps, navigation, states, honest loading, animation, accessibility, and a delivery report with numbers. Terrain: daily mobile product and installed web apps first, desktop product, forms and dense dashboards, and landing and brand surfaces under the brand's direction.

Born on 2026-12-18, after a full day of shipping a real product interface with an AI: a rejected illustration, an invisible toast, an unclickable mobile menu, a ghost loading ring. Every refusal produced a better screen. This skill turns those refusals into a method.

Design skills advise well. Advice is not delivery: on the day this skill was born, the human went back behind the agent at least four times. Measured since, with the same model: a review without the skill finds nearly the same planted defects; with it, reports carry human retest steps in 18 of 18 runs against 0 of 18, and browser measures in 15 of 18 against 1 of 18, for about three times the time and four times the cost per run ([eval round 2](docs/evals/2026-12-21-claude-code-round-2/results.md)). When the agent edits a screen, planted defects still failing after the run: 0 of 21 with the skill against 6 of 21 without; on a screen with nothing to redesign, 100 changed lines against 367 ([eval round 3](docs/evals/2026-12-22-claude-code-round-3/results.md)). Other skills help design; No More Ugly refuses to deliver until it is proven. Paid lessons become rules: every real failure becomes a written threshold, a test, or a register entry.

By Mathieu Delahousse, creative director in Bordeaux.

Français : [README.fr.md](README.fr.md)

Keywords: UI, UX, product design, mobile UX, installed web app, desktop product, forms, dashboards, landing pages, brand surfaces, accessibility, design review, AI agents.

## Quick start

Three gestures, aimed at 60 seconds for someone new to the skill. That target is not yet measured with an outside reader; the install step took 2.9 s and 3.3 s in an empty folder on 2026-12-21 (installer 1.12.1, Node 22, a cloud container).

**Install** it in your project:

```bash
npx skills add MSamebain/no-more-ugly --skill no-more-ugly
```

**Ask** your agent, naming the skill and the file:

> Review the screen in app.html with No More Ugly. Do not modify anything.

**Read** the report. A short summary comes first, then the block, whose Verdict line says PASS, REVISE or ESCALATE. A P0 line means the screen does not ship; its rule ID opens a [rule page](docs/rules/README.md) that says why. Not reviewed lists what was not checked; Human retest gives the gestures that settle the rest. Refused and you disagree: [why was my screen refused?](docs/faq.md)

Without installing: give your agent the whole folder at the exact commit you reviewed, never [SKILL.md](skills/no-more-ugly/SKILL.md) alone or a moving branch, with the same request. Every install path, per agent: [Install](#install). What the skill does not do, and when another tool fits better: [positioning](docs/positioning.md).

## The enemy

The average product interface delivered without proof. Functional but tiring. Designed on desktop, compressed onto mobile. Decorated before it is right. Animated where it should be instant, invisible where it should be felt. Loading indicators that show nothing. Navigation that needs two hands and a prayer.

No More Ugly does not promise beauty. It promises refusal: below the threshold, the screen is remade, not decorated.

## What it refuses

| Refusal | Threshold |
|---|---|
| Touch target too small | below 44 px on touch (NMU-001) |
| Text contrast too low | below 4.5:1, light or dark, measured (NMU-003) |
| Navigation in the home-indicator zone | any target the system gesture can steal |
| Animation on a keyboard action | any |
| Daily-gesture animation too long | over 300 ms without a written waiver (NMU-007) |
| Focus indicator | below 3:1 or invisible (NMU-037) |
| Toast emitted after network calls | feedback must start at the gesture, success never claimed before it is true |
| Invisible loading indicator | zero-length arc, no minimum segment, fake 100% |
| Mobile side menu imposed | no one-handed alternative |
| Accent colour on whole surfaces | small touches only, semantic colours preserved |
| Empty state without action | error without repair |
| Delivery without a measured report | no numbers, no delivery |

Full criteria: the [rule index](skills/no-more-ugly/references/rejection.md), loaded at every route, holds every threshold and severity; one card file per rule in [references/cards](skills/no-more-ugly/references/cards/NMU-001.md), read before its ID is cited, holds source, method, applicability, examples and test. One page per rule, for human readers, with its source checked against the published standard: [docs/rules](docs/rules/README.md)

![Targets and contrast, measured on the screen: a refused 32 px target with ghost text at 1.34:1 contrast, next to a proven 48 px target with real text at 7:1](assets/targets-and-contrast.png)

## Four verbs

Four verbs maximum. Each is something a human can say and an agent can execute with the same proof loop.

- **`review`** — audit a screen against the thresholds. Findings classified P0 blocker, P1 major, P2 minor, P3 polish, each with rule ID, measure, threshold and proposed fix. No modification without being asked.
- **`refuse`** — remake what fails. Fix blockers and majors inside the authorised scope, never change business rules, then re-verify every touched criterion.
- **`mobile`** — turn a desktop-thought interface into daily mobile product. One hand, bottom bar and More page by default, safe areas, taps counted before and after.
- **`prove`** — prove the delivery. Delivery checklist, measured numbers, honest limits, precise human retest. Never claim a test that did not happen.

Example prompts: [examples/prompts.md](skills/no-more-ugly/examples/prompts.md)

## Before and after

Real cases, anonymised, same screen, same brief, same state, numbers before and after. Before-and-after proof here is same-state: same data, filters, selection and viewport, useful density counted, or it is marketing.

1. [The invisible toast](skills/no-more-ugly/examples/before-after/01-toast.md) — feedback emitted after network calls, perceived as nothing, then immediate, perceptible, tuned by eye.
2. [The unclickable mobile menu](skills/no-more-ugly/examples/before-after/02-mobile-nav.md) — side menu, intercepting veil, buttons in the home-indicator zone, then bottom bar, counted taps, real safe areas.
3. [The ghost ring](skills/no-more-ugly/examples/before-after/03-loading-line.md) — 20 px pale ring at 0% with 1.34:1 contrast, then a line under the header with a capped ramp and real progress dominant.
4. [Classifying modules A, B, C](skills/no-more-ugly/examples/mobile-classification.md) — fully mobile, degraded consultation, or desktop assumed, decided in writing before coding.
5. [The living gap register](skills/no-more-ugly/examples/gap-register.md) — known gaps in one place, severity, chosen fix, exceptions bounded, history with commits.
6. [Prove report: mobile navigation](skills/no-more-ugly/examples/prove-mobile-navigation.md) — a complete `prove` run on a real screen: classification A, B, C, baseline taps, refusal gate, correction, counted after, gap register, precise human retest.
7. [Located audit, rule IDs](skills/no-more-ugly/examples/audit-file-line.md) — a v3 report: verdict first, findings one per line, `file:line — NMU-000 — P0 to P3 — evidence — correction`, triple proof, Not reviewed written.
8. [Fictional app review test](skills/no-more-ugly/examples/review-fictional-app.md) — grid sealed before review, 11 of 11 planted defects found, 2 unplanted targets missed then caught on recheck, 0 false positives, traps kept as hypotheses, bias stated; its seal hash was kept outside the repository, so it cannot be checked from it.

## Proof in this repository

What has been measured about the skill itself, defeats included. Runs are dated and their final reports published verbatim; where a grid scores them, it was committed before they ran.

1. [Evals against baseline](docs/evals/2026-12-21-claude-code/README.md) — six fictional briefs, 36 runs with the same model, with and without the skill, grids sealed before the runs, every report published. Round 1: won 3 briefs, tie 2, lost 1. [Round 2](docs/evals/2026-12-21-claude-code-round-2/README.md), harder fixtures: won 1, tie 5, lost 0. The adopted threshold, 6 of 6 won, is not met; the gaps are registered. [Round 3](docs/evals/2026-12-22-claude-code-round-3/README.md) measures edits, not reviews: remake and already good won, ship tied, a second grader re-scored the read items blind.
2. [Load budget and replay](docs/load-budget.md) — words an agent loads, per verb and route: the rule index and per-ID card files of 2.3.0 load 41 % to 50 % less with no card read; a replay of the phase 1 review, sealed before the runs, kept the same quality.
3. [Terrain cases](docs/cases/README.md) — each terrain, mobile, desktop product, forms and dense dashboards, landing and brand, AI output and conversation, has a fictional review against a grid sealed before it, every control measured; desktop and AI conversation added in 2.3.1, one blind run each, reports verbatim. Lived cases beyond mobile wait for real material.
4. [Report specification](docs/report-spec.md) and [governance](docs/governance.md) — the v3 report field by field, allowed values, a valid and an invalid example, the migration from v2, the compatibility rule and what v3 leaves open; the rule lifecycle, the proposal and false-refusal procedures, the decision log. Added in 2.3.2.
5. [Proof of 3.1.0](docs/evals/2026-12-22-3-1-0/README.md) — seven measures sealed before the runs: 38 of 38 exceptions left alone and 41 of 42 defects found, an unreachable setting in landscape reported in 3 runs of 3, a smaller model winning the same two round 3 briefs of three. It also found a regression, a submit that can be sent twice no longer refused, fixed and measured again the same day.
6. [Agent trials](docs/agent-trials.md) — every agent run, dated, with version, install path, prompt and result: Claude Code triggered the skill by itself; Codex lists it from four folders, a triggering run is still open; Cursor not run.

![Honest loading and states: real progress at 72 percent with feedback at the tap, an empty state with a way out, and an error state with a retry](assets/loading-and-states.png)

## Why not just use a bigger design skill?

Use the big ones for what they do best. No More Ugly is deliberately narrower.

| Need | Better fit |
|---|---|
| Invent a distinctive marketing direction from nothing | Anthropic frontend-design, Taste Skill, Impeccable |
| Search styles, palettes and font pairings | UI UX Pro Max |
| Direction verbs, detector, hook and CI | Impeccable |
| Animation taste and polish | Emil Kowalski skills |
| Daily product UI and UX, installed mobile web app, desktop product, forms and dense dashboards, landing under the brand's direction, counted taps, safe areas, toast at the gesture, honest loading, measured delivery report | **No More Ugly** |

The difference is not more rules. It is a refusal gate for product screens people use every day, as a pure-Markdown skill, with no script, hook, telemetry or network call. The illustrations in this README are static images; nothing executes. Facts, licences and dates behind this table, and what the skill does not do: [positioning](docs/positioning.md).

## Install

The skill is pure Markdown. Zero script, zero hook, zero telemetry, zero network; static illustrations in the README, nothing executes. The entry point reads in a few minutes; references are read on demand.

```bash
npx skills add MSamebain/no-more-ugly --skill no-more-ugly
```

That installs the current default branch. To pin what you reviewed, add its commit: `npx skills add MSamebain/no-more-ugly#<commit> --skill no-more-ugly`, then compare the SHA-256 given in the release notes.

Honest state lives in one place only: [docs/known-gaps.md](docs/known-gaps.md) records install and triggering proof, open blockers and waivers; this README does not recopy that state. The installer is a third-party tool with its own policies; this repository sends nothing.

- **What the one command creates, in a project:** the whole folder in `.agents/skills/no-more-ugly/`, a link to it for each agent the installer detects (for Claude Code, `.claude/skills/no-more-ugly/`), and `skills-lock.json` with the installed commit. Agents checked, with versions and dates: [docs/agent-trials.md](docs/agent-trials.md).
- **Manual copy: take the folder [`skills/no-more-ugly/`](skills/no-more-ugly/) of this repository whole, never SKILL.md alone** (its links point to `references/`, `checklists/` and `examples/` next to it):
  - Claude Code: `~/.claude/skills/no-more-ugly/` for every project, or `.claude/skills/no-more-ugly/` inside one project.
  - Codex: `~/.agents/skills/no-more-ugly/` or `~/.codex/skills/no-more-ugly/` for every project; `.agents/skills/no-more-ugly/` or `.codex/skills/no-more-ugly/` inside one project.
  - Cursor: `.agents/skills/no-more-ugly/` or `.cursor/skills/no-more-ugly/` inside the project, or point a project rule at `SKILL.md` in the copied folder.
  - Copilot, Gemini and equivalents: copy the folder into the agent's skills or instructions directory; where only a single instruction file is read, point it at the copied `SKILL.md` and keep the folder beside it so references resolve.
- **Agents that read an AGENTS.md file but no skills folder:** after installing or copying the folder, add these lines to the project's AGENTS.md. Not verified in a recorded trial.

  ```markdown
  ## Interface work
  Before building, changing or reviewing any product screen, read `.agents/skills/no-more-ugly/SKILL.md` and follow it, with the references it routes to.
  ```
- **Any other agent:** point it at [SKILL.md](skills/no-more-ugly/SKILL.md) before interface work. References are read on demand.
- **No agent:** use [checklists/review.md](skills/no-more-ugly/checklists/review.md) as a human review grid.

Current version: 3.2.0, see [CHANGELOG.md](CHANGELOG.md) and the [v3.2.0 release notes](docs/releases/v3.2.0.md), with the report v3 change in the [v3.0.0 notes](docs/releases/v3.0.0.md). A tagged GitHub release is a pending maintainer action, listed in [docs/known-gaps.md](docs/known-gaps.md); until it exists, pin the exact commit you reviewed rather than a moving branch.

Trust check: the skill is Markdown only; the repository adds these README illustrations and two data files nothing runs, GitHub's issue configuration and [CITATION.cff](CITATION.cff). Security reports: [SECURITY.md](SECURITY.md). Read the entry point first, references on demand. No install script runs, no hook is registered, no telemetry is sent, no network call is made by the skill itself.

### Installation troubleshooting

- **The agent does not trigger the skill.** Name it: "with No More Ugly", and point at the copied `SKILL.md` once. Check the folder name is exactly `no-more-ugly` and the frontmatter `name` matches.
- **Installed, but the agent does not list the skill.** The one command put the folder in `.agents/skills/` and your agent reads another folder: copy or link the whole folder to that agent's path above. In Codex, the skill can also be named `$no-more-ugly`.
- **Reference links do not resolve.** SKILL.md was copied alone. Copy the whole folder; references, checklists and examples travel beside it.
- **The one command says "No valid skills found".** The frontmatter does not parse: check that the `description` line of `SKILL.md` is quoted. Otherwise fall back to the manual copy above and report the exact error in an issue.
- **The agent loads everything and dilutes the thresholds.** It ignored the router: restate "route first, three references maximum, state the route".
- **Findings without measures.** Refuse the report: triple proof, rule ID, evidence, correction, or hypothesis labelled. No numbers, no delivery.

## What No More Ugly is not

- Not a component library, not a style generator, not a palette machine.
- Not a detector, hook, CLI or browser extension. Nothing executes.
- Not a brand-identity generator. Landing and brand surfaces are covered under the brand's direction, lab first, claims proven; inventing a territory from nothing belongs to direction skills.
- Not a replacement for a designer or a real phone. It requires the human retest and states what was not verified.
- It never touches the host project's business rules.

## The proof loop

Every delivery reports: classification per screen, baseline before and after, rules applied with numbers, gaps found and fixed, register state with bounded exceptions, honest limits, and a precise human retest in gestures. A case that cannot be verified is marked not verified, never ticked by optimism.

![Refused, with numbers: a screen review report listing P0 NMU-001 target 32 px against a 44 px threshold, P0 NMU-003 contrast 1.34:1 against 4.5:1, P1 NMU-016 three taps counted to one, and Not reviewed written](assets/report-with-numbers.png)

The loop is forced, not suggested: intention routed to one verb and at most three references, intent gate before building, modules classified A, B or C before coding, baseline recorded and never worsened, typecheck and tests and lint compared to that baseline, the refusal tested as much as the success, budgets measured on the deployed preview, known gaps in one living register, waivers with reason, scope and expiry. Findings carry stable rule IDs and triple proof, or they are hypotheses. Before-and-after is same-state, density counted. Stress protocols are named: break, state-machine, viewport-audit, with Not reviewed written for every domain not covered. A missing decision is a STOP plus a question, never an invention. An open direction is shown as comparable proposals, direction in five lines, before anything is corrected. Already good is a valid verdict; no compulsive redesign.

Checklists: [delivery](skills/no-more-ugly/checklists/delivery.md) · [review](skills/no-more-ugly/checklists/review.md)

Tests you can copy into your project: [tests/README.md](skills/no-more-ugly/tests/README.md)

## References

- [Rejection](skills/no-more-ugly/references/rejection.md) — rule index with thresholds and severities, operating rules, gap register, waivers; one [card file](skills/no-more-ugly/references/cards/NMU-001.md) per rule, read before citing it
- [Rule pages](docs/rules/README.md) — one page per rule for human readers, not loaded by the skill: source checked, reason, fictional cases, exceptions, test, history
- [Mobile](skills/no-more-ugly/references/mobile.md) — A, B, C classification, canonical primitives, navigation, safe areas, counted taps, measured budgets, installed web app manifest and update
- [Animation](skills/no-more-ugly/references/animation.md) — frequency, durations, origins, toast, interruption
- [Colour](skills/no-more-ugly/references/color.md) — small touches, contrast, light and dark
- [Loading](skills/no-more-ugly/references/loading.md) — real dominant, capped ramp, honest progress
- [States](skills/no-more-ugly/references/states.md) — empty, error, extremes, robustness
- [Desktop](skills/no-more-ugly/references/desktop.md) — density, keyboard first, panels, selection, drag alternatives, zero mobile regression
- [Forms and dense dashboards](skills/no-more-ugly/references/forms-dashboards.md) — labels, repairable errors, natural input confirmed, tables, figures with period and source
- [Landing and brand](skills/no-more-ugly/references/landing-brand.md) — brand rules, lab first, hero proof, motion that breathes, no dark patterns
- [Design context](skills/no-more-ugly/references/design-context.md) — light product and design context template from your own product, known limits, lessons from corrections
- [Product archetypes](skills/no-more-ugly/references/product-archetypes.md) — thirteen short archetypes, dominant risks, mandatory states, thresholds to prove

## Contributing

Propose a rejection criterion with proof: a real anonymised case, a measure, a threshold, before and after, a test if possible. Data, not opinion. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Credits and licence

Built in the open-source spirit: learn from the best, credit them, improve on narrow, lived ground. Inspirations and their licences are listed in [CREDITS.md](CREDITS.md). No code, text, capture or command vocabulary copied. Principles synthesised, examples original and anonymised. Thresholds are chosen and assumed by this skill; where a public standard sets the number, it is named in CREDITS.md.

MIT licence. See [LICENSE](LICENSE).

<small>Credit: Ergot Studio.</small>

Counts: 10 rules, 4 verbs, 13 archetypes, 45 rule IDs, 45 card files, 45 rule pages, version 3.2.0.
