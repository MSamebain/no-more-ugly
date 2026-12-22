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
([rule index](../skills/no-more-ugly/references/rejection.md) line 62), and IDs are never
renumbered (1.4.0 changelog).

| State | Where it lives | Can a report cite it as a finding? |
|---|---|---|
| Proposed | An issue or a branch, never the index | No |
| Active | A line in the [rule index](../skills/no-more-ugly/references/rejection.md#card-index) with its threshold, a card file in references/cards, a [rule page](rules/README.md) | Yes |
| Deprecated | The same three places, its index line and card saying "Deprecated in x.y.z", why, and what replaces it, if anything | Yes, until retired |
| Retired | The index line and card kept and marked "Retired in x.y.z", the page kept with its history | No; a line citing it does not conform for skill versions after retirement |

On 2026-12-22, in 3.3.1, all 45 rules, NMU-001 to NMU-045, are active.
None is deprecated or retired.

### Transitions and versions

| Change | Version | Precedent |
|---|---|---|
| Proposed to active, a new ID | Minor, announced, motivated | 1.4.0 added NMU-037 to NMU-045 |
| Threshold, severity or applicability changed | Minor, announced, motivated, a history row on the rule page | 2.1.0 changed NMU-011 applicability; 3.1.0 changed ten cards |
| Active to deprecated | Minor, announced, with the reason and the replacement | None yet |
| Deprecated to retired | Minor, at the earliest one released minor version after deprecation; delay confirmed by the maintainer on 2026-12-22 | None yet |
| Card or page reworded, same meaning | Patch; a minor when it restructures what the agent loads or the rule pages | 2.0.1, a patch: sentences where an ID had replaced a number reworded; 2.3.0 card split, a minor |
| Report format changed | Major, with a written migration, see the [report specification](report-spec.md#compatibility-rule) | 2.0.0, v2; 3.0.0, v3 |

Every change of state ships in the same commit across the index line,
the card file, the rule page and its history row, the changelog and the
release notes, as CONTRIBUTING.md asks for card changes.

## Proposing a rule

Open an issue with the [rule proposal template](../.github/ISSUE_TEMPLATE/rule-proposal.md).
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

Open an issue with the [false refusal template](../.github/ISSUE_TEMPLATE/false-refusal.md).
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

Decisions read from the changelog and the register. Versions 2.0.3 to
3.3.0 were written on review branches named `reference/claude-*`, where
their rows say "proposed". The maintainer asked for the merge into `main`
on 2026-12-22: those proposals are in force since, and the word stays as
the record of how they arrived.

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
| 2026-12-22 | 2.5.0, proposed | At least one released minor version between a rule's deprecation and its retirement | Confirmed by the maintainer, as proposed in 2.3.2; no rule retires by surprise | [Transitions](#transitions-and-versions) |
| 2026-12-22 | 2.5.0, proposed | Issue templates for rule proposals and false refusals added; YAML form retired | The form asked neither for applicability nor for impact on false refusals | [Issue templates](#issue-templates) |
| 2026-12-22 | 2.5.0, proposed | NMU-023 also refuses a keyboard-focused control entirely hidden by a fixed or sticky element, citing WCAG 2.4.11 AA | The skill recommends fixed bars; 2.4.11 names sticky headers and footers | [NMU-023](rules/NMU-023.md) |
| 2026-12-22 | none | Interaction to Next Paint not adopted in NMU-041 | Measured on real interactions; an agent reviewing a folder has none to read | [NMU-041](rules/NMU-041.md) |
| 2026-12-22 | 2.5.0, proposed | CITATION.cff added; "pure Markdown" read as: the skill is Markdown and nothing in the repository executes; no plugin marketplace manifest for now | GitHub's citation button; a data file runs nothing | [CITATION.cff](../CITATION.cff) |
| 2026-12-22 | 3.0.0, proposed | Report format v3: Skill and Verdict lines, location without code, `none` for empty lists, at most 15 findings with P0 never cut, fixed findings marked; the 45 card hypothesis examples carry their settling test; migration written | Verdict words lived in prose outside the fields; reports could not name their version; five open points of v2 seen in runs and examples | [Report specification](report-spec.md#migration-from-v2) |
| 2026-12-22 | 2.5.0, proposed | SECURITY.md and CODE_OF_CONDUCT.md added, short, each naming its channel and promising no response time | GitHub's community profile; both commit the maintainer, so both stay minimal | [SECURITY.md](../SECURITY.md) |
| 2026-12-22 | 3.0.1, proposed | Eval round 3 run as proposed, with blind re-grading by a second grader of the same family; the review threshold of 2026-12-21 unchanged | Validated by the maintainer "as is"; no grader of another family available in the session | [Round 3](evals/2026-12-22-claude-code-round-3/README.md) |
| 2026-12-22 | 3.0.2, proposed | Every final report carries the whole v3 block, and SKILL.md carries its version in the body; the Tab walk counts the parts of a date field as one stop | 6 of 9 final reports carried the block in round 3; a date field placed first let later controls pass unmeasured | [Block check](evals/2026-12-22-v3-block-check/README.md), [browser specification](../skills/no-more-ugly/tests/browser.md) |
| 2026-12-22 | 3.0.2, proposed | loading.md stops citing NMU-003 for a graphic; no contrast number is given to NMU-010 | NMU-003 covers text only; no measured case asks for a number | [NMU-010](rules/NMU-010.md) |
| 2026-12-22 | 3.0.2, proposed | What a form sends when its script fails is out of scope, written under Not reviewed | A security question, outside the product promise | [Forms reference](../skills/no-more-ugly/references/forms-dashboards.md) |
| 2026-12-22 | 3.0.2, proposed | Report points O3, O5, O8 and O9 settled without changing what conforms; lab or field marker and named retester refused | Each has a place already, or adds personal data | [Report specification](report-spec.md#points-settled) |
| 2026-12-22 | none | The 2.0.3 patch, which added two producer rules to the block, keeps its number | Written before the compatibility rule of 2.3.2; renumbering would break the records that cite it. Since then such a change is a major | [Compatibility rule](report-spec.md#compatibility-rule) |
| 2026-12-22 | none | Desktop case: the strict reading is kept, threshold not met; a tolerance for token lines is written into the next grids before their seal | A tolerance chosen after a result is not a measure | [Desktop case](cases/2026-12-21-desktop-product/README.md) |
| 2026-12-22 | none | Git history is not rewritten to remove a model name from old commits; the pinned model stays out of repository files | The seals are proved by those commit hashes | [Agent trials](agent-trials.md) |
| 2026-12-22 | none | Evals: the sealed rule and the 6 of 6 threshold stay; next, a smaller model and a second agent | Changing the rule after two misses would weaken the measure | [Roadmap](roadmap-3.1.md) |
| 2026-12-22 | 3.1.0, proposed | Bounded exceptions in NMU-001, 003, 013, 037, 039, 042 and 045; NMU-044 on names without a letter or digit; NMU-027 on generated figures; landscape pass on the mobile route; applicability on each index line; browser specification measuring at rest, with a ready selector and a pointer-only option | One minor for every behaviour change, so a reader checks once | [Proof](evals/2026-12-22-3-1-0/README.md) |
| 2026-12-22 | 3.1.0, proposed | Two texts narrowed or completed by Claude while applying that decision, shown to the maintainer before the merge: spacing in NMU-042 for dense targets only; a figure marked as generated outside NMU-027 | As first worded, the one undid the primary threshold, the other refused a compliant figure of a sealed grid | [Wording, with reasons](evals/2026-12-22-3-1-0/grids.md#the-wording-under-test) |
| 2026-12-22 | 3.1.0 | NMU-038 applies when "Repeated submission sends a second request", no longer when "Duplicate created" | On the index, the old text turned a P0 into a hypothesis in 6 runs of 6; the new one restores it in 6 of 6 | [Control](evals/2026-12-22-3-1-0/control.md) |
| 2026-12-22 | 3.1.0 | Review branches merged into `main` with a merge commit, no squash | The hashes prove the seals | [Changelog](../CHANGELOG.md) |
| 2026-12-22 | 3.2.0, proposed | An order to redo or create is its own go-ahead once two or three directions are compared: NMU-033 narrowed, class assumed and written | Two of three runs asked to redo a navigation built nothing | [Standards](../STANDARDS.md), Q3 and Q4 |
| 2026-12-22 | 3.2.0, proposed | Safety section in SKILL.md; the skill moves to skills/no-more-ugly; project standards written | An agent that applies more needs bounds; an install carried 2.5 MB of proof | [Standards](../STANDARDS.md) |
| 2026-12-22 | 3.3.0, proposed | NMU-005, 007 and 017 say what counts as frequent and what a root screen owes | Asked for by the maintainer: verdicts changed from run to run on these three | [Three rules](evals/2026-12-22-3-3-0/README.md) |

### Waiting for a decision

Three questions, each with a recommendation in the
[roadmap](roadmap-3.1.md#questions-for-the-maintainer): a second grader
outside the model family, the rule that scores edits in future rounds, and
the verdict word when a P0 waits for a product decision.

## Issue templates

Two Markdown templates, added in 2.5.0 once the maintainer validated them
on 2026-12-22: [rule proposal](../.github/ISSUE_TEMPLATE/rule-proposal.md)
asks for every part listed in "Proposing a rule", impact on false refusals
included; [false refusal](../.github/ISSUE_TEMPLATE/false-refusal.md) asks
for what "Reporting a false refusal" lists. The YAML form
`rejection-criterion.yml`, which asked neither for applicability nor for
false refusals, is retired. Each template sets a label, `rule-proposal` or
`false-refusal`; both labels exist since 2026-12-22.
