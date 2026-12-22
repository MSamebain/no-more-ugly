# Positioning

What No More Ugly does, what it does not do, and when another tool fits
better. Facts only, each with where it comes from. Facts about other
projects were read on the date given and may have changed since; their
licences and the ideas credited from them are in [CREDITS.md](../CREDITS.md).

## What it does

- **Refuses product UI and UX that cannot prove itself.** 45 rules,
  NMU-001 to NMU-045, each with a threshold and a severity in the
  [rule index](../skills/no-more-ugly/references/rejection.md#card-index) and a source in its
  card file; 17 of them are
  blockers. A finding needs the rule, proof that it applies on this
  surface, and one correction; otherwise it is a hypothesis.
- **Four verbs**: review, refuse, mobile, prove, routed to at most three
  references. Read: [SKILL.md](../skills/no-more-ugly/SKILL.md).
- **One report format**, v3, eleven fields, verdict first, specified for
  people and tools:
  [report specification](report-spec.md).
- **Covers five terrains** with a fictional case each, and one lived
  case for mobile: [terrain cases](cases/README.md).
- **Pure Markdown.** No script, hook, telemetry or network call in the
  skill; nothing in the repository executes, its two data files included,
  GitHub's issue configuration and CITATION.cff. Browser test
  specifications are blocks you copy into your own project and run there:
  [tests](../skills/no-more-ugly/tests/README.md).

## What it does not do

- **It does not generate a visual direction, styles, palettes or
  components.** It judges and remakes product screens; it has no
  catalogue.
- **It does not scan by itself.** There is no detector, linter, CLI or CI
  step. The agent measures, with the tools of the host project, and says
  what it did not measure.
- **It is not a WCAG conformance audit.** Its cards cite WCAG 2.2 criteria on
  their source line, the main ones listed in
  [CREDITS.md](../CREDITS.md#public-standards-behind-some-thresholds), and are
  sometimes stricter; a conformance claim needs every criterion
  at the chosen level, checked on every page.
- **It does not replace a person.** Every report ends with a human retest
  in gestures; usability with real users stays a separate study.
- **It does not measure field performance.** NMU-041 budgets are lab
  numbers on a deployed preview; real-user data needs field monitoring.

## What is measured about it, and what is not

- With the same model, a run without the skill catches nearly every
  planted defect: of 12 brief comparisons over two eval rounds, the skill
  won 4, tied 7 and lost 1; the adopted threshold, 6 briefs won out of 6
  in a round, is not met. The
  measured difference lies in delivery: severity, hypotheses, Not
  reviewed, retest, measures. When the agent edits a screen, round 3
  measured a difference in the result: planted defects left 0 of 21
  against 6 of 21, 100 changed lines against 367 on an already-good
  screen, a tie on a hidden P0 before release. Read: [evals, round 1](evals/2026-12-21-claude-code/README.md),
  [round 2](evals/2026-12-21-claude-code-round-2/README.md), [round 3](evals/2026-12-22-claude-code-round-3/README.md), [register](known-gaps.md).
- Agent triggering is recorded in Claude Code; Codex lists the skill; a
  triggering run in a second agent and an outside reader are still open
  blockers: [agent trials](agent-trials.md), [register](known-gaps.md).

## When another tool fits better

| You need | A better fit | Why, as a fact | Licence, as read |
|---|---|---|---|
| Automated accessibility rules run on every build | An accessibility engine such as axe-core, run in your test suite | A rule engine that tests rendered pages; No More Ugly runs no code | axe-core 4.14.1: MPL-2.0, npm registry, 2026-12-21 |
| Lab scores for performance, accessibility and best practices | Lighthouse | Audits a page and scores it; NMU-041 uses its scores as budgets | lighthouse 13.9.1: Apache-2.0, npm registry, 2026-12-21 |
| A distinctive direction for a new page, from nothing | Anthropic frontend-design, Taste Skill | A distinctive direction, a page-generation kit, per CREDITS.md; No More Ugly leaves direction to the brand and to a lab of proposals | Apache 2.0, MIT, per CREDITS.md, 2026-12-18 |
| A broad design command set with hooks | Impeccable | Twenty-four commands, hooks and a downloaded binary, per CREDITS.md | Apache 2.0, per CREDITS.md, 2026-12-18 |
| Styles, palettes and font pairings to search | UI UX Pro Max | Ships a searchable style and palette catalogue with scripts | MIT, per CREDITS.md, 2026-12-18 |
| Animation craft and taste | Emil Kowalski skills | Focused animation and interaction skills | MIT, per CREDITS.md, 2026-12-18 |
| A broad rule list for web interface code | Vercel web-design-guidelines | Reviews UI code against the Web Interface Guidelines, bundled as a snapshot pinned to an upstream commit with its SHA-256; findings by file and line | MIT declared in its README, no licence file at the repository root, read 2026-12-21 |
| Proof that people can use it | A usability test with real users | Observes people, which no review skill does | Not applicable |

Several of these work together with No More Ugly: an accessibility
engine and Lighthouse give the measures its rules ask for, and a
direction skill proposes what its intent gate then compares.
