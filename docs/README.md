# Documentation

Everything here is for people. The skill loads none of it: agents read
[SKILL.md](../skills/no-more-ugly/SKILL.md), the [rule index](../skills/no-more-ugly/references/rejection.md) and
the references it routes to.

## Using the skill

- [Why was my screen refused?](faq.md): the refusals people meet first,
  each linked to its rule page.
- [Rule pages](rules/README.md): one page per rule, NMU-001 to NMU-045,
  source checked, reason, fictional cases that pass, fail and do not
  apply, exceptions, test, history.
- [Report specification](report-spec.md): the v3 report field by field,
  so a person or a tool can write and check one, with the migration from
  v2; the [v2 specification](report-spec-v2.md) is kept for older reports.
- [Positioning](positioning.md): what the skill does, what it does not,
  and when another tool fits better.

## Proof

- [Agent trials](agent-trials.md): every agent run, dated.
- [Evals](evals/2026-12-21-claude-code/README.md), [round 2](evals/2026-12-21-claude-code-round-2/README.md)
  and [round 3](evals/2026-12-22-claude-code-round-3/README.md), from its
  [proposal](evals/round-3-proposal.md): with and without the skill,
  defeats published, round 3 re-graded blind; then a
  [check of the v3 block](evals/2026-12-22-v3-block-check/README.md) on
  3.0.2, nine runs.
- [Proof of 3.1.0](evals/2026-12-22-3-1-0/README.md): seven measures
  sealed before the runs, a smaller model, a regression found and fixed.
- [Checks of 3.3.0](evals/2026-12-22-3-3-0/README.md), three rules made
  explicit, and of the [directions named](evals/2026-12-22-directions/README.md)
  at a remake, a bar missed.
- [Terrain cases](cases/README.md): a sealed fictional review for each of
  the five terrains.
- [Load budget](load-budget.md): words loaded per verb and route.
- [External read-through protocol](external-read-protocol.md): one page
  the maintainer runs with an outside reader.
- [Trials](trials/) and [cases](cases/): fixtures, grids, seals and
  reports, verbatim.

Since 3.2.0 the skill lives in skills/no-more-ugly. Published records are not
edited, so fifteen links in evals, trials and cases still point to its old
place at the root: read SKILL.md, references, checklists, examples and
tests under that folder.

## Governance

- [Governance](governance.md): rule lifecycle, proposals, false refusals,
  decision log, with the two [issue templates](../.github/ISSUE_TEMPLATE/).
- [Security](../SECURITY.md) and [code of conduct](../CODE_OF_CONDUCT.md):
  what to report, where, and what to expect.
- [CITATION.cff](../CITATION.cff): how to cite a version.
- [Roadmap](roadmap.md): what comes next and what would prove it.
- [Roadmap to 3.1.0](roadmap-3.1.md): what was decided, where it stands,
  questions left.
- [Known gaps](known-gaps.md): the register, open gaps, waivers, history.
- [Release notes](releases/), one file per version from 1.2.0, plus
  1.0.0.
- [Repository showcase](repository-showcase.md): the settings only the
  maintainer can change, with exact values.
