# Report format v2, specification, revision 1

**Superseded in 3.0.0 by [report format v3](report-spec.md).** Kept
unchanged below, so v2 reports, written from 2.0.0 to 2.5.0, can still be
checked; its line numbers point to SKILL.md and the rule index as of
2.5.0, read at the tag or commit that wrote the report.

Criterion 5 of the reference mission: the report contract is specified,
so that a human or another tool can write and read a No More Ugly report
without reading the skill.

| | |
|---|---|
| Contract | Report format v2, fixed in 2.0.0 (2026-12-18) |
| This specification | Revision 1, 2026-12-21, written for skill 2.3.2 |
| Normative text | [SKILL.md](../skills/no-more-ugly/SKILL.md) lines 86 to 102, the operating rules of the [rule index](../skills/no-more-ugly/references/rejection.md) lines 57 to 62 and its Waivers section, line 74, and the last line of the [review checklist](../skills/no-more-ugly/checklists/review.md) |
| Precedence | Where this page and the normative text differ, the normative text holds and this page is the bug, as rule pages are for their cards |
| Skill loads it | No. Agents read SKILL.md; this page is for people and tools |

This page describes the contract; it changes nothing in it. What v2 does
not settle is listed under [Open points](#open-points), and the additions
waiting for a maintainer decision under
[Pending additions](#pending-additions). Neither is decided here.

## Terms

- **Rule ID.** `NMU-` and three digits, NMU-001 to NMU-045 from 1.4.0 to 2.5.0. The
  [rule index](../skills/no-more-ugly/references/rejection.md#card-index) gives each one its
  title, severity and threshold; its card file gives source, method,
  applicability and examples; its [page](rules/README.md) explains it.
- **Severity.** P0 blocker: the screen is remade, not shipped. P1 major:
  fixed in the same lot as the work that touched it. P2 minor: fixed when
  the surface is touched, otherwise registered. P3 polish: after blockers
  and majors are clean. A finding takes the severity of the rule it
  proves (rejection.md line 58).
- **Finding, or verdict.** A line with triple proof: the written rule,
  applicability proven on this surface (file:line, a measure or a
  reproduction) and one correction.
- **Hypothesis.** A line missing one leg of the triple proof, with what is
  missing and the test that would settle it. A hypothesis never blocks
  delivery and never raises another line's severity.
- **Applicability.** What the user meets. A failing value that is not
  rendered on the reviewed surface is a hypothesis or registered debt,
  never a finding (rejection.md line 59).
- **Waiver.** A documented, temporary decision not to apply a rule, with
  reason, scope, cap, test, owner and expiry (NMU-032). A waived P0 stays
  P0, its expiry next to it.

## The block

Nine fields, always all nine, in this order, each starting its own line
with its label, a colon and a space. Findings and Hypotheses hold one
list item per line below their label.

```markdown
Route: <verb>; references: <up to three>
Classification: <A/B/C or surface per screen>
Baseline before: <typecheck; tests; lint; gaps; measures>
Baseline after: <same fields; worsened: yes/no>
Findings:
- file:line — NMU-000 — P0/P1/P2/P3 — evidence — correction
Hypotheses:
- file:line — NMU-000 — hypothesis — missing evidence — settling test
Waivers: <count>; <ID, reason, scope, cap, test, owner, expiry>
Not reviewed: <domain: reason; every omitted domain>
Human retest: <precise gestures, screens, hand, expected result>
```

The separator inside a Findings or Hypotheses line is a space, an em dash
(U+2014) and a space.

## Fields

### Route

- **Holds:** the verb, then the references read.
- **Allowed values:** verb `review`, `refuse`, `mobile` or `prove`, the four
  verbs and no other. References: the names used in the route table and the
  Surface rules list of SKILL.md, lines 39 to 46 and 77 to 82 (`rejection`, a surface such as `mobile`, `desktop`,
  `forms-dashboards`, `landing-brand`, then `states`, `loading`,
  `animation`, `design-context`, `product-archetypes`, `delivery
  checklist`, `review checklist`), at most three. A fourth needs a stated
  reason (SKILL.md line 48). Host product context and card files do not
  count.
- **Valid:** `Route: review; references: rejection, desktop, states`
- **Invalid:** `Route: audit; references: everything` (no such verb; the
  references are not named or counted).

### Classification

- **Holds:** the product class of the screen or module.
- **Allowed values:** `A` fully mobile, `B` degraded consultation, `C`
  desktop assumed, with a short gloss, or one class per screen or module
  when they differ. Class is a product decision: when it is unsettled, the
  agent stops and asks; it never invents one.
- **Valid:** `Classification: C, desktop assumed, pointer only`
- **Invalid:** `Classification: responsive` (not a class; settles nothing
  about which gestures must work on a phone).

### Baseline before

- **Holds:** five sub-fields in this order, separated by semicolons:
  typecheck, tests, lint, gaps, measures. Each is a count or a result, or
  `not run` with its reason.
- **Valid:** `Baseline before: typecheck not run, no project; tests not
  run; lint not run; gaps 0 registered; measures: focus ring 1.50:1,
  Chromium 1280 × 800`
- **Invalid:** `Baseline before: looks fine` (no sub-fields; nothing to
  compare after).

### Baseline after

- **Holds:** the same five sub-fields as Baseline before, then
  `worsened: yes` or `worsened: no`. On `review`, which changes nothing,
  it repeats Baseline before.
- **Valid:** `Baseline after: typecheck not run, no project; tests not
  run; lint not run; gaps 0 registered; measures: focus ring 1.50:1,
  Chromium 1280 × 800; worsened: no`
- **Invalid:** `Baseline after: improved` (sub-fields differ from before;
  no worsened statement).

### Findings

- **Holds:** one finding per line, five segments: location, rule ID,
  severity, evidence, correction.
- **Allowed values:** location `file:line` where code exists; a rule ID of
  the index, one per line (an element failing two rules takes two lines);
  severity `P0`, `P1`, `P2` or `P3`, equal to the severity the index gives
  that ID; evidence that proves applicability here, with the measure and
  its method when the method differs from the card's; one smallest useful
  correction.
- **Order:** P0 first, then P1, P2, P3. The list is capped.
- **Excluded:** a remark no card covers is not a finding; it is left out.
- **Valid:** `- app.html:30 — NMU-037 — P0 — focus ring #c9d4e0 measures
  1.50:1 against the row, Chromium — ring colour at least 3:1 on every
  surface`
- **Invalid:** `- app.html:112 — NMU-44, NMU-001 — P0 — icon button —
  fix it` (two-digit ID, two IDs on one line, P0 where the index gives
  NMU-044 P1, no measure, no single correction).

### Hypotheses

- **Holds:** one line per hypothesis, five segments: location, rule ID,
  the word `hypothesis`, the missing evidence, the settling test.
- **Allowed values:** as Findings for location and ID; the third segment
  is the word `hypothesis` and nothing else. A suspected blocker on the
  same element as a finding is its own hypothesis line; it never raises
  the finding.
- **Valid:** `- app.html:78 — NMU-045 — hypothesis — spinner loops; its
  stop time under a slow network not measured — time it on a throttled
  connection`
- **Invalid:** `- loading may block the screen on slow networks` (no
  location, no rule ID, no settling test).

### Waivers

- **Holds:** the count, then each waiver with rule ID, reason, scope, cap,
  test, owner and expiry.
- **Allowed values:** a whole number, equal to the number of waivers
  listed. An expired or useless waiver is reported as a failure, not
  counted as valid.
- **Valid:** `Waivers: 1; NMU-007, validation toast is the satisfaction
  moment, task validation only, 600 ms total once, cap in test,
  maintainer, 2027-01-31`
- **Invalid:** `Waivers: 2; NMU-007 toast` (count and list disagree; six
  fields missing).

### Not reviewed

- **Holds:** every domain the report did not cover, each with its reason,
  separated by semicolons. A domain silently omitted is a P1 finding
  against the report itself (NMU-035).
- **Valid:** `Not reviewed: touch: class C, pointer only; dark theme
  beyond the focus ring: not measured`
- **Invalid:** `Not reviewed: some things` (no domain, no reason).

### Human retest

- **Holds:** the gestures a person makes to settle what the agent could
  not: screens, hand, gestures, expected result. Never a test the agent
  claims to have done.
- **Valid:** `Human retest: keyboard only, Tab from Filter to the first
  row; the focus ring is visible at every stop`
- **Invalid:** `Human retest: tested on iPhone, all good` (a test claimed,
  not a gesture to make).

## Line grammar

Informative, for a reader who parses reports. `SEP` is space, U+2014,
space.

```text
route-line      = "Route: " verb "; references: " name *(", " name)
verb            = "review" / "refuse" / "mobile" / "prove"
finding-line    = "- " location SEP rule-id SEP severity SEP evidence SEP correction
hypothesis-line = "- " location SEP rule-id SEP "hypothesis" SEP missing SEP settling
rule-id         = "NMU-" 3DIGIT          ; present in the rule index
severity        = "P0" / "P1" / "P2" / "P3"
waivers-line    = "Waivers: " count *("; " waiver)
after-line      = "Baseline after: " five-sub-fields "; worsened: " ("yes" / "no")
```

## Conformance

A report conforms to v2 when every check below holds. Each one can be
done by hand.

- The nine labels are present once each, in order.
- The verb is one of the four.
- Every Findings and Hypotheses line has five segments and one rule ID
  that exists in the index.
- Every finding's severity equals the index severity of its ID.
- Findings run from P0 to P3, never back up.
- Every hypothesis line has `hypothesis` as its third segment.
- The Waivers count equals the number of waivers listed.
- Baseline after has the five sub-fields of Baseline before and a
  `worsened` value; on `review` it repeats Baseline before.
- Not reviewed names a domain and a reason for each omission.
- Human retest describes gestures, not a result.

## A full example

Fictional data, a desktop screen reviewed without change.

```markdown
Route: review; references: rejection, desktop, states
Classification: C, desktop assumed, pointer only
Baseline before: typecheck not run, no project; tests not run; lint not run; gaps 0 registered; measures: focus ring 1.50:1, Chromium 1280 × 800
Baseline after: typecheck not run, no project; tests not run; lint not run; gaps 0 registered; measures: focus ring 1.50:1, Chromium 1280 × 800; worsened: no
Findings:
- app.html:30 — NMU-037 — P0 — focus ring #c9d4e0 measures 1.50:1 against the row, Chromium — ring colour at least 3:1 on every surface
- app.html:112 — NMU-044 — P1 — refresh button is an icon whose accessible name is empty — name it "Refresh list"
Hypotheses:
- app.html:78 — NMU-045 — hypothesis — spinner loops; its stop time under a slow network not measured — time it on a throttled connection
Waivers: 0
Not reviewed: touch: class C, pointer only; dark theme beyond the focus ring: not measured
Human retest: keyboard only, Tab from Filter to the first row; the focus ring is visible at every stop
```

The same review, not conforming:

```markdown
REVISE: this screen needs work.
Route: review
Findings:
- app.html:112 — NMU-44 — P0 — refresh button unnamed — add a label
- app.html:30 — NMU-037, NMU-003 — P0 — focus and text too light — darken
What passes: the table layout.
Waivers: 1
```

What fails: a verdict word and a "What passes" block outside the fields;
Route without references; Classification, both Baselines, Hypotheses,
Not reviewed and Human retest missing; a two-digit ID; P0 for NMU-044,
which the index gives P1; two IDs on one line; no measure on either line;
Waivers counts one and lists none.

## Compatibility rule

- **What is the contract.** The nine labels and their order, the
  segments of each line and their order, the allowed values above and the
  conformance checks.
- **A change to the contract** is any change to what conforms: adding,
  removing, renaming or reordering a field or a segment, changing an
  allowed value, making a check stricter or looser. It ships as a major
  version of the skill and a new report format version, with a migration
  written in the changelog and the release notes, as 2.0.0 did for 1.x
  reports (rename Applied, Found, Register and Limits into Findings,
  Hypotheses, Waivers and Not reviewed; split Baseline into before and
  after; add Route). This follows the versioning rule of the reference
  mission.
- **Not a change to the contract:** rewording this page or SKILL.md
  without changing what conforms, adding examples (patch); adding,
  changing or retiring a rule, which follows the [rule lifecycle](governance.md#rule-lifecycle)
  and its own version rule. The grammar accepts any `NMU-` ID of the index
  of the skill version that wrote the report.
- **Reading an older report.** A v2 report carries no version marker
  (open point O7). A reader checks it against the index of the skill
  version named next to it, or the commit reviewed.

## Open points

What v2 does not settle, seen in the repository or in runs. None is
decided here; each waits for the maintainer and would be a contract
change if settled by a new rule rather than by an example.

| ID | What v2 does not say | Seen |
|---|---|---|
| O1 | How to write an empty Findings, Hypotheses or Not reviewed | A with-skill eval run wrote `Hypotheses: none` ([round 1, brief 5](evals/2026-12-21-claude-code/runs/brief-5.md)) |
| O2 | The location when no code exists, or for a range of lines | [Prove example](../skills/no-more-ugly/examples/prove-mobile-navigation.md) writes `mobile navigation`; the review checklist asks for file:line "where code exists" |
| O3 | Whether a line may wrap, and whether free text may contain the separator | [Located audit example](../skills/no-more-ugly/examples/audit-file-line.md) wraps lines |
| O4 | The cap on the number of findings | SKILL.md line 102 says "capped" with no number |
| O5 | Text outside the nine fields | REVISE in prose and "What passes" blocks in phase 1 and 5 runs and in eval runs, see the [register](known-gaps.md) |
| O6 | Hypothesis segments | Five in SKILL.md line 96; four, without the settling test, in the hypothesis example of all 45 card files |
| O7 | A version marker in the block | None; a reader cannot tell v2 from a later version by the block alone |
| O8 | Where the reason for a fourth reference is written | SKILL.md line 48 asks for a stated reason, the Route line has no place for it |
| O9 | Classification for surfaces outside A, B and C | Landing reviews in eval brief 6, both rounds, write "landing; A/B/C not applicable" in their own words ([round 2, brief 6](evals/2026-12-21-claude-code-round-2/runs/brief-6.md)); SKILL.md line 90 says "surface per screen" without a vocabulary |

## Pending additions

The [register](known-gaps.md) row "Report contract additions" lists three
additions that would change the contract. They wait for a maintainer
decision and are not part of v2:

- a verdict field, PASS, REVISE or ESCALATE, which the operating rules
  name (rejection.md line 61) and the block does not hold;
- a lab or field marker on measured numbers, which the operating rules ask
  for (rejection.md line 60) and the block does not hold;
- a named human retester in Human retest.

## History

| Skill version | Change |
|---|---|
| 2.0.0 | Report format v2 fixed: nine fields, migration from 1.x written in the changelog |
| 2.0.3 | Two producer rules added under the block, in a patch: one rule ID per line, a remark no card covers is left out |
| 2.3.2 | This specification, revision 1; the contract is unchanged |
