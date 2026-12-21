# Governance

Criterion 6 of the reference mission: the rules are governed in public.
This page says how a rule is born, changes, is deprecated and retires,
what a proposal must prove, how a false refusal is reported, and which
decisions were taken. [CONTRIBUTING.md](../CONTRIBUTING.md) keeps the
release gestures; the [register](known-gaps.md) keeps open gaps and the
decisions still waiting.

## Who decides

The maintainer decides, and motivates every refusal: refusing with a
reason is the product's own principle. Anyone may propose, with proof.
An agent working on the repository proposes on a branch and decides
nothing that the register marks "decision needed"; it presents those as
questions with a recommendation, the implication and the options.

## Rule lifecycle

Four states. A rule ID is stable: a retired rule keeps its ID
([rule index](../references/rejection.md) line 62), and IDs are never
renumbered (1.4.0 changelog).

| State | Where it lives | Can a report cite it as a finding? |
|---|---|---|
| Proposed | An issue or a branch, never the index | No |
| Active | A line in the [rule index](../references/rejection.md#card-index) with its threshold, a card file in references/cards, a [rule page](rules/README.md) | Yes |
| Deprecated | The same three places, its index line and card saying "Deprecated in x.y.z", why, and what replaces it, if anything | Yes, until retired |
| Retired | The index line and card kept and marked "Retired in x.y.z", the page kept with its history | No; a line citing it does not conform for skill versions after retirement |

On 2026-12-21, in 2.4.0, all 45 rules, NMU-001 to NMU-045, are active.
None is deprecated or retired.

### Transitions and versions

| Change | Version | Precedent |
|---|---|---|
| Proposed to active, a new ID | Minor, announced, motivated | 1.4.0 added NMU-037 to NMU-045 |
| Threshold, severity or applicability changed | Minor, announced, motivated, a history row on the rule page | 2.1.0 changed NMU-011 applicability |
| Active to deprecated | Minor, announced, with the reason and the replacement | None yet |
| Deprecated to retired | Minor, at the earliest one released minor version after deprecation; this delay is proposed by this page, for the maintainer to confirm | None yet |
| Card or page reworded, same meaning | Patch; a minor when it restructures what the agent loads or the rule pages | 2.0.1, a patch: sentences where an ID had replaced a number reworded; 2.3.0 card split, a minor |
| Report format changed | Major, with a written migration, see the [report specification](report-spec.md#compatibility-rule) | 2.0.0 |

Every change of state ships in the same commit across the index line,
the card file, the rule page and its history row, the changelog and the
release notes, as CONTRIBUTING.md asks for card changes.

## Proposing a rule

A proposal holds the same parts as an active rule, and the evidence that
it refuses what it should and nothing else.

- **The rule written.** Title, threshold, severity P0 to P3, source (a
  standard with its criterion and level, or "NMU, assumed" with the
  method that justifies the number), method of measure.
- **Evidence.** A case where the rule catches a real harm: real and
  anonymised, as CONTRIBUTING.md asks, with no client name, no real
  account, no uncleaned capture. Before and after, same screen, same
  data, numbers on both sides.
- **Applicability.** When the rule applies and when it does not, written
  so a reviewer can tell from the surface alone. A rule that cannot say
  when it does not apply is refused.
- **One correction.** The smallest useful fix a finding will carry.
- **Test.** An observable check: a test specification block to copy into
  a host project, or a manual retest with its gesture. No rule without a
  test.
- **Impact on false refusals.** Run the proposed rule by hand against the
  compliant controls of the sealed grids already in the repository,
  [terrain cases](cases/README.md), [evals](evals/2026-12-21-claude-code-round-2/README.md)
  and [agent trials](agent-trials.md), and list every compliant element it
  would refuse. Zero is the bar; any other number comes with its reason or
  a narrower applicability.
- **Load.** The words its index line adds to every route, counted with
  `LC_ALL=C wc -w` as [the load budget](load-budget.md) does.
- **Exceptions.** Each with its reason and cap; otherwise it is a waiver
  request, not an exception.

The maintainer checks the source against the published standard, reads
the evidence and the false-refusal count, and records the decision below,
accepted or refused, with its reason.

## Reporting a false refusal

A false refusal is a finding the skill wrote where the rule does not
apply, or a severity it should not carry. It is the costliest failure of
a refusal tool, and the one this process exists to catch.

- **Send:** the report line as written, the rule ID, the card's "Applies
  when" and "Does not apply when", and why this surface sits on the wrong
  side of it; a fictional reproduction, the smallest screen that shows it;
  the skill version or commit.
- **Outcomes, each recorded:** the card's applicability is narrowed, a
  behaviour change in a minor version (as NMU-011 in 2.1.0); the test
  specification is corrected when the test, not the card, refuses (as
  NMU-004 in 2.0.3); the refusal stands, with the reason; or the card is
  ambiguous and a register row "decision needed" opens.
- **Never:** a silent waiver. An exception is a waiver with reason,
  scope, cap, test, owner and expiry (NMU-032).

## Deprecating and retiring a rule

A rule is deprecated when its standard changed, when another rule covers
it, when measured false refusals cannot be bounded, or when it cannot be
measured any more. Deprecation is announced with that reason in the
changelog and release notes, and the rule keeps working until it
retires. Retirement keeps the ID, the card and the page, marked retired,
so old reports and links still resolve.

## Decision log

Decisions read from the changelog and the register. Versions after 2.0.2
exist on review branches, `reference/claude-phase-*` and
`reference/claude-improvements`, and wait for the
maintainer's merge; until then they are proposals, recorded as such.

| Date | Version | Decision | Motivation | Where |
|---|---|---|---|---|
| 2026-12-18 | 1.3.0 | Stable rule IDs NMU-001 to NMU-036 and severity mapping P0 to P3; triple proof; waivers with expiry | Findings could not be cited or checked line by line | [Changelog](../CHANGELOG.md) |
| 2026-12-18 | 1.4.0 | NMU-008 narrowed to pending then confirmed for irreversible actions; NMU-037 to NMU-045 added; NMU-003 kept at 4.5:1 for large text, stricter than WCAG AA; LCP budget added beside layout shift, Lighthouse measured as the median of three runs | An audit of the skill by itself; the changelog says the maintainer took these decisions on the auditor's recommendations | [Release notes](releases/v1.4.0.md) |
| 2026-12-18 | 2.0.0 | Report format v2, nine fields, with a migration from 1.x; rule cards canonical | Reports not comparable line by line | [Release notes](releases/v2.0.0.md) |
| 2026-12-18 | 2.0.0 | Waiver W1 retired after the maintainer's finger retest; waiver W2, proof breadth, opened in 1.4.0, kept to 2027-01-31 | Retest done; second domain still without a lived case | [Register](known-gaps.md#waivers-with-expiry) |
| 2026-12-21 | 2.1.0, proposed | NMU-011 no longer applies to a real end without a final 100% beat | The only with-skill false positive of the first eval round | [Release notes](releases/v2.1.0.md) |
| 2026-12-21 | none | Eval success threshold adopted by the maintainer: 6 briefs of 6 won, no tie, no loss | Phase 2 proposal labelled "proposed"; reached 3 of 6, then not reached in round 2 | [Register](known-gaps.md), row Evals |
| 2026-12-21 | 2.2.0, proposed | Source lines of NMU-013 and NMU-039 end with "NMU, assumed"; model name removed from two trial files at the maintainer's request | The source said less than the card; mission rule on model identifiers | [Release notes](releases/v2.2.0.md) |
| 2026-12-21 | 2.3.0, proposed | Rule index plus one card file per ID, wording unchanged | 3,199 fewer words loaded on each route with no card read | [Load budget](load-budget.md) |

### Waiting for a decision

Each of these is a row of the [register](known-gaps.md) marked "decision
needed"; none is decided here: report contract additions and the open
points of the [report specification](report-spec.md#open-points); NMU-001
exceptions; exceptions of other sourced cards; NMU-010 indicator contrast;
NMU-044 card and test; landscape on the mobile route; form fallback; card
files skipped before citing; archetype risks on review; browser
specification sampling; README visual value; the eval rule for delivery
and the round 3 proposal; focus hidden by fixed bars, WCAG 2.4.11; INP in
NMU-041; files that are not Markdown; community files; the two choices of
this page, below the lifecycle table and in the register row "Governance,
choices to confirm".

## Draft issue templates, waiting for validation

The mission adds issue templates to `.github/ISSUE_TEMPLATE/` only once
the maintainer validates them. Until then they are drafts, here, so they
can be read and changed. Once validated, each block becomes its own file
under the name given, and the register row "Governance, choices to
confirm" closes.

`.github/ISSUE_TEMPLATE/rule-proposal.md`

````markdown
---
name: Rule proposal
about: Propose a new rule or a threshold change, with proof
title: "[Rule] "
labels: ["rule-proposal"]
---

Read [docs/governance.md](https://github.com/MSamebain/no-more-ugly/blob/main/docs/governance.md#proposing-a-rule) first.
Fictional or anonymised data only: no client name, no real account, no
uncleaned capture.

## The rule

- Title:
- Threshold:
- Severity, P0 to P3:
- Source, a standard with criterion and level, or "NMU, assumed" with its method:
- Method of measure:

## Evidence

Before and after, same screen, same data, numbers on both sides.

## Applies when / does not apply when

## One correction

## Test

A test specification block, or a manual retest with its gesture.

## Impact on false refusals

Compliant elements of the sealed grids in docs/cases, docs/evals and
docs/trials that this rule would refuse, listed. Zero, or the reason.

## Exceptions

Each with its reason and cap.
````

`.github/ISSUE_TEMPLATE/false-refusal.md`

````markdown
---
name: False refusal
about: The skill refused something the rule does not cover
title: "[False refusal] NMU-0"
labels: ["false-refusal"]
---

Read [docs/governance.md](https://github.com/MSamebain/no-more-ugly/blob/main/docs/governance.md#reporting-a-false-refusal) first.
Fictional or anonymised data only.

## The report line, as written

## Rule ID and its card

Quote "Applies when" and "Does not apply when" from references/cards/<ID>.md.

## Why this surface is on the wrong side

## Smallest fictional reproduction

## Skill version or commit reviewed
````
