# Why was my screen refused?

Short answers to the refusals people meet first. Each one gives the
threshold as the [rule index](../skills/no-more-ugly/references/rejection.md#card-index)
holds it in 3.3.1, when the rule does not apply, and the rule's page,
where its source, reason and fictional cases live. Where an answer and the
index differ, the index holds.

## Reading the report

**What do P0, P1, P2 and P3 mean?** P0 blocker: the screen is remade, it
does not ship. P1 major: fixed in the same lot as the work that touched
it. P2 minor: fixed when the surface is touched, otherwise registered. P3
polish: only after the rest is clean. The fields of a report are described
in the [report specification](report-spec.md).

**What do PASS, REVISE and ESCALATE mean?** The Verdict line judges the
screen after the work: PASS when no P0 or P1 finding stays open, REVISE
when one does, ESCALATE when a decision only you can take is missing. An
open P0 means the screen does not ship. Hypotheses never change the
verdict.

**Is a hypothesis a refusal?** No. A hypothesis lacks one of the three
proofs, the rule, its applicability here, one correction, and says what
would settle it. It never blocks delivery and never raises another line.
A verdict without its three proofs is itself a finding,
[NMU-031](rules/NMU-031.md).

**Why does Not reviewed list so much?** Because a domain the review did
not cover is written, never implied, [NMU-035](rules/NMU-035.md). A short
Not reviewed on a large screen is the warning sign, not a long one.

**My screen is good and the agent wants to redesign it.** It should not.
A passing screen is not redesigned; at most three refinements,
[NMU-034](rules/NMU-034.md).

**The rule does not apply to my screen.** Then it is a false refusal:
report it with the card's "Does not apply when", as
[governance](governance.md#reporting-a-false-refusal) describes. Every
rule page names the cases where its rule does not apply.

## Touch, pointer and type

**My 40 px button was refused on a phone.** Touch targets need at least
44 px of hit area, [NMU-001](rules/NMU-001.md). Out of scope:
a pointer-only surface, a link inside a sentence, a control left at the
browser's own size, a small target whose action also has one at threshold
on the same screen, and a size or place that is the information, as on a
map. The last four are written since 3.1.0.

**The same button passes on desktop.** On a pointer-only surface the
rule is [NMU-042](rules/NMU-042.md): at least 32 px for a primary control,
24 px for a dense secondary one. On a touch surface, NMU-001 applies
instead. The same exceptions hold, and since 3.1.0 a dense secondary target
with enough room around it passes too; a primary one never does.

**My 14 px input was refused.** On touch iOS, an editable input needs at
least 16 px computed font, [NMU-004](rules/NMU-004.md); below it, the
browser zooms on focus. Read-only fields and pointer-only screens are out
of scope.

## Contrast and colour

**WCAG allows 3:1 for large text; why was mine refused?** No More Ugly
asks at least 4.5:1 for all visible text, large text included, in light
and dark, [NMU-003](rules/NMU-003.md). Stricter than WCAG AA by choice,
written since 1.4.0. A token no visible text uses is debt, not a verdict.
Since 3.1.0 the text of an inactive control, pure decoration and a logotype
are out of scope.

**My focus ring was refused.** It must be visible and reach at least 3:1
against its surroundings, [NMU-037](rules/NMU-037.md), measured along the
real Tab sequence. A screen with no keyboard-focusable control in scope is
outside it, and since 3.1.0 an inactive control, or the browser's own ring
left unstyled and visible.

**My sticky header hides the field I tab to.** A fixed or sticky element
may not entirely hide a keyboard-focused control,
[NMU-023](rules/NMU-023.md), WCAG 2.4.11 AA, since 2.5.0. Setting
`scroll-padding-top` to the header height is one correction. A page with no
fixed bar and no sticky element is outside it.

**Priority is shown by colour.** State, priority, error and progress may
not rest on colour alone, [NMU-040](rules/NMU-040.md); text or an icon
must carry the same meaning. Colour that repeats a text or icon meaning
passes.

## Motion

**My 400 ms transition was refused.** A daily gesture lasts at most 300
ms without a waiver, [NMU-007](rules/NMU-007.md). A rare satisfaction
moment can take a bounded waiver.

**My popover animates when opened with Enter.** Keyboard actions are
instant, [NMU-006](rules/NMU-006.md); the same popover may animate on a
click.

**My carousel was refused.** Content that moves by itself for over 5 s
needs pause, stop or hide, [NMU-045](rules/NMU-045.md). Motion that
stops within that limit, or that the user started, is out of scope; since
3.1.0, so is motion essential to the activity, or shown alone on screen.

## Feedback, loading and states

**My success toast was refused.** Feedback starts at the gesture; an
immediate success is allowed only for a reversible action with undo,
otherwise pending then confirmed, [NMU-008](rules/NMU-008.md). A
background sync with an honest status is outside it.

**My progress bar was refused.** No 100% before the real end, no frozen
indicator, no failure without an error, [NMU-011](rules/NMU-011.md).
Ending without a final 100% beat is fine since 2.1.0.

**My empty state was refused.** An empty screen offers a clear next
action, [NMU-012](rules/NMU-012.md); an empty result of a filter with a
reset is out of scope.

**My error message was refused.** An error gives a repair path, keeps
the data and says what to do next, [NMU-013](rules/NMU-013.md).
"Something went wrong" alone fails. A sign-in may refuse to say which field
was wrong, as long as it gives a next step. A screen with no error surface is
written under Not reviewed instead.

**Double-clicking Save created two items.** Double submission is
guarded, and a hidden button is never the only role guard,
[NMU-038](rules/NMU-038.md). A read-only action that changes nothing is
outside it.

**My icon button was refused.** An icon-only control needs an accessible
name, [NMU-044](rules/NMU-044.md); visible text that names it is enough.
A glyph such as "⋯" is not a name: it takes a letter or a digit.

## Data, landing and delivery

**My dashboard figure was refused.** Totals are stated, numbers aligned,
period and source shown, and nothing is truncated silently,
[NMU-027](rules/NMU-027.md). A screen with no table and no figure is
outside it. A figure in a generated answer counts, unless it is marked as
generated.

**My landing headline was refused.** No superlative, figure or claim
without proof, no invisible primary action, no dark pattern,
[NMU-028](rules/NMU-028.md). An internal product screen without a public
claim is outside it.

**My preview missed its budget.** On the deployed preview: Lighthouse
performance ≥80, accessibility ≥90, CLS <0.1, LCP ≤2.5s,
[NMU-041](rules/NMU-041.md). Without a preview the budget is "not
verified", not passed.

**The agent says it cannot deliver.** A delivery claim needs a measured
report, [NMU-015](rules/NMU-015.md). No numbers, no delivery. An
audit-only answer, with findings and Not reviewed, claims no delivery and
is outside it.

Every other rule: the [rule pages](rules/README.md).
