# Report format v3, specification

Criterion 5 of the reference mission: the report contract is specified,
so that a human or another tool can write and read a No More Ugly report
without reading the skill.

| | |
|---|---|
| Contract | Report format v3, fixed in 3.0.0 (2026-12-22). Format v2 ran from 2.0.0 to 2.5.0 |
| This specification | Revision 2, 2026-12-22, written for skill 3.0.0; revision 1 described v2 |
| Normative text | [SKILL.md](../SKILL.md) lines 86 to 104, the operating rules of the [rule index](../references/rejection.md) lines 57 to 62 and its Waivers section, line 74, and the last line of the [review checklist](../checklists/review.md) |
| Precedence | Where this page and the normative text differ, the normative text holds and this page is the bug, as rule pages are for their cards |
| Skill loads it | No. Agents read SKILL.md; this page is for people and tools |

This page describes the contract. What v3 does not settle is listed under
[Open points](#open-points), and the additions still waiting for a
maintainer decision under [Pending additions](#pending-additions);
neither is decided here. How to read or convert a v2 report:
[Migration from v2](#migration-from-v2).

## Terms

- **Rule ID.** `NMU-` and three digits, NMU-001 to NMU-045 from 1.4.0 to
  3.0.0. The [rule index](../references/rejection.md#card-index) gives
  each one its title, severity and threshold; its card file gives source,
  method, applicability and examples; its [page](rules/README.md)
  explains it.
- **Severity.** P0 blocker: the screen is remade, not shipped. P1 major:
  fixed in the same lot as the work that touched it. P2 minor: fixed when
  the surface is touched, otherwise registered. P3 polish: after blockers
  and majors are clean. A finding takes the severity of the rule it
  proves (rejection.md line 58).
- **Finding, or verdict line.** A line with triple proof: the written
  rule, applicability proven on this surface (a location, a measure or a
  reproduction) and one correction.
- **Open finding.** A finding whose correction does not end with
  `fixed, <measure after>`. On `review`, which changes nothing, every
  finding is open.
- **Verdict.** The report's judgement of the screen after this lot: PASS,
  REVISE or ESCALATE (rejection.md line 61).
- **Hypothesis.** A line missing one leg of the triple proof, with what is
  missing and the test that would settle it. A hypothesis never blocks
  delivery, never raises another line's severity and never changes the
  verdict.
- **Applicability.** What the user meets. A failing value that is not
  rendered on the reviewed surface is a hypothesis or registered debt,
  never a finding (rejection.md line 59).
- **Waiver.** A documented, temporary decision not to apply a rule, with
  reason, scope, cap, test, owner and expiry (NMU-032). A waived P0 stays
  P0, its expiry next to it.

## The block

Eleven fields, always all eleven, in this order, each starting its own
line with its label, a colon and a space. Findings and Hypotheses hold one
list item per line below their label, or `none` on the label line.

```markdown
Skill: no-more-ugly <version>; report v3; commit <hash or not known>
Verdict: <PASS/REVISE/ESCALATE>; <one reason>
Route: <verb>; references: <up to three>
Classification: <A/B/C or surface per screen>
Baseline before: <typecheck; tests; lint; gaps; measures>
Baseline after: <same fields; worsened: yes/no>
Findings:
- location — NMU-000 — P0/P1/P2/P3 — evidence — correction
Hypotheses:
- location — NMU-000 — hypothesis — missing evidence — settling test
Waivers: <count>; <ID, reason, scope, cap, test, owner, expiry>
Not reviewed: <domain: reason; every omitted domain>
Human retest: <precise gestures, screens, hand, expected result>
```

The separator inside a Findings or Hypotheses line is a space, an em dash
(U+2014) and a space.

## Fields

### Skill

- **Holds:** the skill and version that wrote the report, the report
  format version, the skill commit when known.
- **Allowed values:** `no-more-ugly`, a space and the version of the
  SKILL.md frontmatter; `report v3`; `commit` followed by a hash of 7 to
  40 hexadecimal characters, or `commit not known`. An installed copy
  usually holds no git history: `commit not known` is the honest value
  there.
- **Valid:** `Skill: no-more-ugly 3.0.0; report v3; commit not known`
- **Invalid:** `Skill: latest` (no version; a reader cannot tell which
  rule index to check the IDs against, nor which report format).

### Verdict

- **Holds:** one verdict word for the screen after this lot, then one
  reason.
- **Allowed values:** `PASS` only when no P0 or P1 finding stays open;
  `REVISE` when one does, and an open P0 means the screen does not ship;
  `ESCALATE` when a missing decision stops the verdict, the reason naming
  that decision. Open P2 and P3 findings and any number of hypotheses
  allow PASS.
- **Valid:** `Verdict: REVISE; one P0 open, the screen does not ship`
- **Invalid:** `Verdict: PASS; small issues only` above an open P0
  finding (PASS with a blocker open).

### Route

- **Holds:** the verb, then the references read.
- **Allowed values:** verb `review`, `refuse`, `mobile` or `prove`, the
  four verbs and no other. References: the names used in the route table
  and the Surface rules list of SKILL.md, lines 39 to 46 and 77 to 82
  (`rejection`, a surface such as `mobile`, `desktop`, `forms-dashboards`,
  `landing-brand`, then `states`, `loading`, `animation`,
  `design-context`, `product-archetypes`, `delivery checklist`, `review
  checklist`), at most three. A fourth needs a stated reason (SKILL.md
  line 48). Host product context and card files do not count.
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
  severity, evidence, correction; or `none` on the label line.
- **Location:** `file:line`, or `file:line-line` for a range, where code
  exists; otherwise `screen <name>, <element>`, for a design, a capture or
  a live page with no code cited.
- **Allowed values:** a rule ID of the index, one per line (an element
  failing two rules takes two lines); severity `P0`, `P1`, `P2` or `P3`,
  equal to the severity the index gives that ID; evidence that proves
  applicability here, with the measure and its method when the method
  differs from the card's; one smallest useful correction. A finding fixed
  in this lot ends its correction with `fixed, <measure after>`.
- **Order and cap:** P0 first, then P1, P2, P3; at most 15 lines. P0 lines
  are never cut. Past 15, one last line `- more: <n>, P1 <a>, P2 <b>, P3
  <c>` counts the lines cut, and those go to the gap register. The number
  was measured: the 32 blocks labelled `Findings:` in the eval runs,
  trials, cases and examples published in this repository on 2026-12-22
  hold at most 15 lines; the cap cuts none of them.
- **Excluded:** a remark no card covers is not a finding; it is left out.
- **Valid:** `- app.html:30 — NMU-037 — P0 — focus ring #c9d4e0 measures
  1.50:1 against the row, Chromium — ring colour at least 3:1 on every
  surface`
- **Valid, no code and fixed:** `- screen Settings, bottom bar labels —
  NMU-002 — P0 — labels 6 px from the edge, inset reported 0 — real
  safe-area inset; fixed, labels 11 px above the inset`
- **Invalid:** `- app.html:112 — NMU-44, NMU-001 — P0 — icon button —
  fix it` (two-digit ID, two IDs on one line, P0 where the index gives
  NMU-044 P1, no measure, no single correction).

### Hypotheses

- **Holds:** one line per hypothesis, five segments: location, rule ID,
  the word `hypothesis`, the missing evidence, the settling test; or
  `none` on the label line.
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
  listed; `0` when there is none. An expired or useless waiver is reported
  as a failure, not counted as valid.
- **Valid:** `Waivers: 1; NMU-007, validation toast is the satisfaction
  moment, task validation only, 600 ms total once, cap in test,
  maintainer, 2027-01-31`
- **Invalid:** `Waivers: 2; NMU-007 toast` (count and list disagree; six
  fields missing).

### Not reviewed

- **Holds:** every domain the report did not cover, each with its reason,
  separated by semicolons; `none` only when every domain of the route was
  covered. A domain silently omitted is a P1 finding against the report
  itself (NMU-035).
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
skill-line      = "Skill: no-more-ugly " version "; report v3; commit " (hash / "not known")
verdict-line    = "Verdict: " ("PASS" / "REVISE" / "ESCALATE") "; " reason
route-line      = "Route: " verb "; references: " name *(", " name)
verb            = "review" / "refuse" / "mobile" / "prove"
location        = file ":" line ["-" line] / "screen " name ", " element
finding-line    = "- " location SEP rule-id SEP severity SEP evidence SEP correction
more-line       = "- more: " count ", P1 " count ", P2 " count ", P3 " count
hypothesis-line = "- " location SEP rule-id SEP "hypothesis" SEP missing SEP settling
empty-list      = "none"                 ; Findings, Hypotheses, Not reviewed
rule-id         = "NMU-" 3DIGIT          ; present in the rule index
severity        = "P0" / "P1" / "P2" / "P3"
waivers-line    = "Waivers: " count *("; " waiver)
after-line      = "Baseline after: " five-sub-fields "; worsened: " ("yes" / "no")
```

## Conformance

A report conforms to v3 when every check below holds. Each one can be
done by hand.

- The eleven labels are present once each, in order, Skill first.
- The Skill line names a version and `report v3`.
- The verdict is one of the three words, with a reason; PASS stands only
  when no P0 or P1 finding is open.
- The verb is one of the four.
- Every Findings and Hypotheses line has five segments and one rule ID
  that exists in the index; an empty list reads `none`.
- Every location is `file:line`, `file:line-line` or `screen <name>,
  <element>`.
- Every finding's severity equals the index severity of its ID.
- Findings run from P0 to P3, never back up; at most 15 lines plus one
  `more` line, every P0 listed.
- Every hypothesis line has `hypothesis` as its third segment.
- The Waivers count equals the number of waivers listed.
- Baseline after has the five sub-fields of Baseline before and a
  `worsened` value; on `review` it repeats Baseline before.
- Not reviewed names a domain and a reason for each omission, or reads
  `none`.
- Human retest describes gestures, not a result.

## A full example

Fictional data, a desktop screen reviewed without change.

```markdown
Skill: no-more-ugly 3.0.0; report v3; commit not known
Verdict: REVISE; one P0 open, the screen does not ship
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

What fails: no Skill line; the verdict written in prose instead of a
Verdict line; a "What passes" block outside the fields; Route without
references; Classification, both Baselines, Hypotheses, Not reviewed and
Human retest missing; a two-digit ID; P0 for NMU-044, which the index
gives P1; two IDs on one line; no measure on either line; Waivers counts
one and lists none.

## Migration from v2

A v2 report has nine fields and no Skill line; a block whose first label
is Route is v2. v2 reports stay readable: they are checked against v2,
this page's [revision 1](report-spec-v2.md), kept unchanged,
and the rule index of the skill version that wrote them. The reports
published in this repository before 3.0.0, eval runs, trials and cases,
are records and stay as written. To convert a v2 report to v3:

- **Add the Skill line first:** the version that wrote the report, or of
  the commit reviewed, then `report v3`, then the commit or `commit not
  known`.
- **Add the Verdict line second:** REVISE if a P0 or P1 finding stays
  open, PASS if none does, ESCALATE if the report stopped on a missing
  decision. A REVISE or ESCALATE written in prose moves here.
- **Locations without code:** write `screen <name>, <element>` where the
  v2 line named a surface in free words.
- **Fixed findings:** on `refuse`, `mobile` and `prove`, end the
  correction of each finding fixed in the lot with `fixed, <measure
  after>`, the measure taken from Baseline after.
- **Empty lists:** `none` on the label line; `Hypotheses: none`, as a v2
  eval run already wrote, now conforms.
- **More than 15 findings:** keep every P0, keep the first lines up to 15,
  count the rest in one `more` line and move them to the gap register.

Nothing else changes: the nine v2 fields keep their labels, order,
segments and values.

## Compatibility rule

- **What is the contract.** The eleven labels and their order, the
  segments of each line and their order, the allowed values above and the
  conformance checks.
- **A change to the contract** is any change to what conforms: adding,
  removing, renaming or reordering a field or a segment, changing an
  allowed value, making a check stricter or looser. It ships as a major
  version of the skill and a new report format version, with a migration
  written in the changelog and the release notes, as 2.0.0 did for 1.x
  reports and 3.0.0 for v2 reports. This follows the versioning rule of
  the reference mission.
- **Not a change to the contract:** rewording this page or SKILL.md
  without changing what conforms, adding examples (patch); adding,
  changing or retiring a rule, which follows the [rule lifecycle](governance.md#rule-lifecycle)
  and its own version rule. The grammar accepts any `NMU-` ID of the index
  of the skill version named on the Skill line.
- **Reading an older report.** The Skill line names the version since v3.
  A block without one is v2 or older; a reader checks it against the index
  of the skill version named next to it, or the commit reviewed.

## Open points

What v3 does not settle, seen in the repository or in runs. None is
decided here; each waits for the maintainer and would be a contract
change if settled by a new rule rather than by an example. IDs are kept
from revision 1.

| ID | What v3 does not say | Seen |
|---|---|---|
| O3 | Whether a line may wrap, and whether free text may contain the separator | The located audit example wrapped lines until 3.0.0; every example in the repository now writes one line per item |
| O5 | Text outside the eleven fields | "What passes" blocks in phase 1 and 5 runs and in eval runs, see the [register](known-gaps.md); the verdict word now has its field |
| O8 | Where the reason for a fourth reference is written | SKILL.md line 48 asks for a stated reason, the Route line has no place for it |
| O9 | Classification for surfaces outside A, B and C | Landing reviews in eval brief 6, both rounds, write "landing; A/B/C not applicable" in their own words ([round 2, brief 6](evals/2026-12-21-claude-code-round-2/runs/brief-6.md)); SKILL.md line 90 says "surface per screen" without a vocabulary |

Settled in 3.0.0, by the maintainer's decision of 2026-12-22:

| ID | Settled as |
|---|---|
| O1 | Empty Findings, Hypotheses or Not reviewed read `none` |
| O2 | `file:line-line` for a range; `screen <name>, <element>` where no code is cited |
| O4 | At most 15 finding lines, P0 never cut, one `more` line past the cap |
| O6 | Five segments, as SKILL.md always asked; the 45 card examples now carry the settling test |
| O7 | The Skill line names the skill version and `report v3` |

## Pending additions

The [register](known-gaps.md) row "Report contract additions" listed three
additions. The verdict field entered v3. Two wait for a maintainer
decision and are not part of v3:

- a lab or field marker on measured numbers, which the operating rules ask
  for (rejection.md line 60) and the block does not hold;
- a named human retester in Human retest.

## History

| Skill version | Change |
|---|---|
| 2.0.0 | Report format v2 fixed: nine fields, migration from 1.x written in the changelog |
| 2.0.3 | Two producer rules added under the block, in a patch: one rule ID per line, a remark no card covers is left out |
| 2.3.2 | This specification, revision 1; the contract is unchanged |
| 3.0.0 | Report format v3: Skill and Verdict lines; location without code and line ranges; `none` for empty lists; cap of 15 findings; `fixed, <measure after>` on findings fixed in the lot. Revision 2 of this page, with the migration from v2 |
