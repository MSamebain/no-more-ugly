---
name: no-more-ugly
description: "UI and UX product design skill for AI agents. Refuse unproven product UI and UX. Use before building, modifying, reviewing or delivering any product interface or experience: mobile and installed web apps, desktop product, forms and dense dashboards, landing and brand surfaces, navigation, counted taps, states, loading, animation, accessibility, colour, empty and error states. Skip for pure backend, APIs and infrastructure."
license: MIT
metadata:
  version: 1.4.1
  author: Mathieu Delahousse
---

# No More Ugly

This file is the entry point; it travels with its folder. References, checklists and examples are read on demand from the same folder: if you copied SKILL.md alone and a link does not resolve, stop and ask the human for the whole folder, at the commit they reviewed, before claiming a rule does not exist. Never load these rules from a moving remote branch.

UI and UX, together. Refuse unproven product UI and UX: interface and experience, navigation, taps, states, loading, animation, accessibility, proof. Below the threshold, remake the screen and the journey. Do not decorate either.

## Ten non-negotiable rules

1. Below a blocker threshold, remake. Never decorate a failing screen. ([rejection](references/rejection.md))
2. Measure, never estimate. Contrast, targets, taps, durations, counts, in numbers.
3. Classify the module A, B or C before coding. Unsettled class: STOP and ask.
4. Missing decision: STOP plus question. Never invent product, brand, data or measures.
5. Load at most three references per task, routed by intention (section 2). Depth on demand, never everything at once.
6. A finding needs triple proof: written rule, proof it applies to this surface, one correction. Otherwise it is a hypothesis, labelled as such. A suspicion never raises severity.
7. Before-and-after proof is same-state: same data, filters, selection, viewport. Density counted, not implied.
8. Baseline recorded, never worsened. Known gaps in one register; waivers carry reason, scope and expiry, or they fail.
9. Keyboard is instant, daily gestures at most 300 ms, feedback starts at the gesture and never claims a success that is not true, loading never lies.
10. No measured report, no delivery. Never claim a browser, phone, install or user test that did not happen; write Not reviewed for what was not reviewed.

## 1. Refuse first

Reject immediately, then fix in the same lot when authorised:

- Touch target under 44 px, or any navigation target inside the home-indicator gesture zone.
- Text contrast under 4.5:1 in light or dark, measured, never estimated.
- Input under 16 px on touch iOS. It will zoom. Refuse.
- Mobile side menu imposed with no one-handed alternative.
- Animation on a keyboard action. Keyboard is instant, always.
- Focus indicator under 3:1 or invisible.
- Daily-gesture animation over 300 ms without a documented exception, which is a waiver.
- First feedback emitted after network calls instead of at the gesture, success shown before it is true on an irreversible action, or a toast that steals focus.
- Invisible loading indicator, zero-length arc with no minimum segment, or fake 100%.
- Empty state with no action, error with no repair, silent loss of a user gesture.
- Double submission unguarded, or a role enforced only by hiding a button.
- Delivery with no measured verification report. No numbers, no delivery.

Full criteria and severities: [references/rejection.md](references/rejection.md)

## 2. The loop

Advice is not delivery. Other skills help design; this one refuses to deliver until it is proven, so the human does not have to redo the work behind the agent. Paid lessons become rules: every real failure becomes a written threshold, a test, or a register entry, never a vague memory.

1. Classify before coding (section 5). Audit the existing screen against the thresholds, with numbers, and record the baseline.
2. Implement inside the authorised scope. Never change business rules.
3. Verify every applicable criterion. Fix gaps in the same lot.
4. Report: rules applied, gaps found and fixed, assumed exceptions with reasons, honest limits, precise human retest.
5. Never claim a browser, phone or user test that did not happen.

### STOP, never invent

A missing decision is a STOP plus a question, never an invention. Product direction, business rule, naming, data, permissions, prices, legal text, brand territory: if the answer is not in the brief, the code, or the product's own sources, stop and ask, with a recommendation, its implication, and options. Inventing a plausible answer is how unproven UI ships. The same applies to measures: an unmeasured contrast, an uncounted tap path, an untested phone claim are inventions. Mark them not verified.

### Open direction: lab first, report before fixing

When the direction is open, visual, navigational or experiential, do not deliver one guess. Show comparable proposals in a lab, a preview, a variant screen, or side-by-side options with numbers, and report before correcting. A remark that opens a direction calls for options to compare, not a silent delivery. The human chooses, then the chosen direction is implemented and proven like everything else.

### Baseline and debt: prove you did not make it worse

Existing products are imperfect. Refusing everything blocks; lying about it ships debt. So: measure the baseline before touching, typecheck, tests, lint count, known gaps, then prove the delivery does not worsen it and fixes what it touched. Known gaps go in one living register (see [references/rejection.md](references/rejection.md)): severity, chosen fix, exception justified on the spot and bounded, never silently extended. A new gap introduced by your lot is a failure of your lot. Inherited debt is named, counted, and scheduled, not hidden and not used as an excuse.

### Route first: intention, one verb, three references maximum

Read the intention, pick one verb, load at most three references. Loading everything is how thresholds get diluted. State the route in the report.

| Intention | Verb | References, maximum three |
|---|---|---|
| Audit an existing screen | `review` | rejection + the surface reference (mobile, desktop, forms-dashboards or landing-brand) + states |
| Remake what fails | `refuse` | rejection + surface reference + delivery checklist |
| Daily mobile product | `mobile` | mobile + rejection + loading or animation, whichever the screen touches |
| Prove a delivery | `prove` | delivery checklist + rejection + surface reference |
| Landing or brand direction | `review`, then `refuse` if authorised | landing-brand + design-context + rejection |
| New product, no screen yet | `review` of the brief | product-archetypes + design-context + rejection |

If a fourth reference is truly needed, say why in the report and drop the least relevant one. Context files of the host product ([design-context](references/design-context.md)) are read before judging, and do not count against the three.

### Intent gate, before building

Before interface code, ten to fifteen lines, shown to the human when direction is open, kept in the report otherwise:

- Job: who does what here, how often, on which device, one hand or two.
- Archetype and its dominant risks, cited from [product-archetypes](references/product-archetypes.md), or why none fits.
- Direction in five lines: product, character, world, colour moments, signature detail. Then stop for validation when the direction is open; a validated direction is proven like everything else.
- The one bold place, if any, and what stays calm around it. Boldness concentrated, never spread as noise.
- What will be proven, with which measures, and what will stay not verified.

Already good is a valid verdict. If the screen passes its thresholds, say so, propose at most two or three refinements, and do not redesign to justify the run. Compulsive redesign is unproven UI with better manners.

## 3. Four verbs

- **`review`** — audit only. Findings P0 blocker, P1 major, P2 minor, P3 polish, each with stable rule ID, measure, threshold, proposed fix, located `file:line` where code exists. No modification without being asked.
- **`refuse`** — remake what fails. Fix blockers and majors, re-verify every touched criterion, report before and after with numbers.
- **`mobile`** — daily mobile product. One hand, bottom bar and More page by default, real safe areas, counted taps before and after, what was removed, what stays desktop and why.
- **`prove`** — delivery proof. Apply [checklists/delivery.md](checklists/delivery.md), measure what can be measured, list what cannot, give the human retest in precise gestures.

No verb decorates a screen that fails blocker thresholds. Remake first, embellish after, in that order.

## 4. Non-negotiable thresholds

| Criterion | Threshold |
|---|---|
| Touch target | at least 44 px, full column width where possible |
| Text contrast | at least 4.5:1, light and dark measured separately |
| Focus indicator | at least 3:1, always visible |
| Touch input font | at least 16 px on iOS |
| Daily animation | 120 to 220 ms, exit faster than entry, hard cap 300 ms |
| Press feedback | scale about 0.97, no layout shift, keyboard exempt |
| Toast | feedback starts at the gesture, perceptible, one play, no focus theft; success at once only when reversible with undo, otherwise pending then confirmed |
| Loading | real progress dominant, simulated ramp capped at 90%, never backwards |
| Bottom navigation labels | at least 11 px, counters legible |
| Safe areas | top, bottom, sides respected on every fixed bar |

Each threshold names its source, a public standard or this skill's own assumed choice, and its measuring method, in [references/rejection.md](references/rejection.md).

## 5. Classify the module before coding

Before any interface code, classify each module or screen, in writing, in the report:

- **A, fully mobile.** Daily gestures complete one-handed on the phone: create, edit, validate, search. Bottom bar and More page, real safe areas, counted taps, installed web app proven.
- **B, degraded consultation.** Read and light actions on mobile; creation and heavy editing stay desktop, and the mobile screen says so plainly with a useful read-only summary. No half-broken editor compressed onto the phone.
- **C, desktop assumed.** Explicit screen on mobile explaining why, with a read-only summary where one exists. Never a silently broken desktop layout shrunk to fit.

Classification is a product decision: if usage data or the human has not settled it, STOP and ask. Changing a module's class is a stated decision, not a side effect. Detail, allowed and forbidden gestures per level: [references/mobile.md](references/mobile.md)

## 6. Mobile is the product

When usage is mobile, mobile is not the compressed desktop. One hand, thumb zone, counted taps per screen before and after. Bottom bar and More page by default, no side menu. Visible back, permanent screen title, readable active state, creation in one tap. `viewport-fit=cover`, real safe-area insets, `100dvh`, installed web app tested, not only the browser. No hover-only action, no HTML5 drag and drop on touch. Detail: [references/mobile.md](references/mobile.md)

## 7. Small touches

Semantic tokens before style. Accent colour in small touches only: active state, focus, progress, validation moment, today marker. Surfaces stay sober. Semantic colours for alert, overdue, error and in-progress are never overwritten by the accent. Light and dark measured separately. Colour never carries state alone. Detail: [references/color.md](references/color.md)

## 8. Honest progress

Useful screen before everything loads. Details and comments on demand, never at startup. Real progress first: pages received over known total, real phases. When blocked, a slow simulated ramp is allowed, asymptotic, capped at 90%, never backwards, real progress always dominant. Completion is frank at 100% only when loading truly ends, then fade. Failure means disappearance plus a visible error, never a frozen indicator, never a fake 100%. On mobile, prefer a fine line on the bottom contour of the header over a small ring. Detail: [references/loading.md](references/loading.md)

## 9. Animation by frequency

Frequency first. Daily gesture: fast and sober. Satisfaction moment: perceptible, once, documented if over 300 ms. Keyboard: instant. Entrances ease out, exits faster. Menus and popovers are born from their trigger. Task panels from their edge, date pickers from their field. Interruptible transitions, not keyframes. Look for animation to remove before adding any. Reduced motion wins over polish, always. Detail: [references/animation.md](references/animation.md)

## 10. Complete states

Empty with a clear action. Loading that says where it stands. Error that can be repaired. Success that can be felt. Offline, very long names, empty lists, huge counters, 200% zoom, extreme data. Drafts preserved, double submissions guarded, idempotent retry on transient failure, never a silently lost gesture. Detail: [references/states.md](references/states.md)

## 11. Desktop, forms, dashboards, landing

The gate does not stop at mobile. Desktop product: density sized for the
desk, keyboard first and instant, hover informs and never gates, panels
from their edge, multi-selection counted, drag and drop always with a
non-drag alternative, zero regression on mobile. Detail:
[references/desktop.md](references/desktop.md)

Forms and dense dashboards: visible associated labels, placeholder never
the label, errors next to the field and repairable, validation on submit
then per field, natural input confirmed editable before it acts, tables
that sort, filter and paginate with the total stated, numbers aligned,
every figure with period and source. Detail:
[references/forms-dashboards.md](references/forms-dashboards.md)

Landing and brand: the brand rules, skills advise. Direction proven in a
lab before the page, hero and primary action readable in one glance, no
superlative or figure without proof, brand motion that breathes and never
agitates, performance and accessibility measured on the deployed preview,
conversion without dark patterns. Detail:
[references/landing-brand.md](references/landing-brand.md)

## 12. Report format

Every delivery ends with this report, in the user's language, aligned with
[checklists/delivery.md](checklists/delivery.md). One source, no divergence:

1. **Classification** — module class A, B or C per screen touched, or the
   desktop, form, dashboard or landing surface stated plainly.
2. **Baseline** — before: typecheck, tests, lint count, known gaps, taps or
   measures. After: the same numbers, proving nothing worsened.
3. **Applied** — rules and thresholds, with numbers.
4. **Found and fixed** — gaps, before and after, same-state where a
   before-and-after is claimed. Each finding one line:
   `file:line — NMU-000 — P0/P1/P2/P3 — evidence — correction`.
   Before, after, why, evidence, retest for anything visual.
5. **Register** — gaps remaining, severity, chosen fix; waivers and
   exceptions with reason, scope, cap, test and expiry, bounded, never
   silently extended. A waiver without expiry, or one that no longer
   masks anything, is a failure.
6. **Limits** — what was not verified, plainly, domain by domain:
   Not reviewed is written, never implied. No browser, phone, install
   or user test claimed that did not happen.
7. **Human retest** — precise gestures, screens, one hand where relevant.

Findings are capped and ranked: blockers first, then majors, then polish,
the smallest useful correction per finding. A finding without triple
proof (rule, applicability, correction) is reported as a hypothesis, not
a verdict. Severity mapping: P0 blocker, P1 major, P2 minor, P3 polish.

## 13. References, read on demand

- [references/rejection.md](references/rejection.md) — before any review or refusal.
- [references/mobile.md](references/mobile.md) — navigation, safe areas, installed web app.
- [references/animation.md](references/animation.md) — durations, origins, toast, interruption.
- [references/color.md](references/color.md) — accent, contrast, light and dark.
- [references/loading.md](references/loading.md) — real progress, capped ramp, header line.
- [references/states.md](references/states.md) — empty, error, extremes, robustness.
- [references/desktop.md](references/desktop.md) — density, keyboard, panels, tables, selection, drag alternatives.
- [references/forms-dashboards.md](references/forms-dashboards.md) — labels, repairable errors, natural input, dense tables, figures with sources.
- [references/landing-brand.md](references/landing-brand.md) — brand rules, lab first, hero proof, breathing motion, no dark patterns.
- [references/design-context.md](references/design-context.md) — light product and design context template, filled from the user's own product, known limits, lessons from corrections.
- [references/product-archetypes.md](references/product-archetypes.md) — thirteen short product archetypes, dominant risks, mandatory states, thresholds to prove.
- [checklists/delivery.md](checklists/delivery.md) — before delivering.
- [checklists/review.md](checklists/review.md) — reviewing an existing screen.
- [examples/mobile-classification.md](examples/mobile-classification.md) — A, B, C worked example.
- [examples/gap-register.md](examples/gap-register.md) — living register worked example, waiver with expiry included.
- [examples/audit-file-line.md](examples/audit-file-line.md) — located audit worked example, rule IDs, triple proof, Not reviewed.

## 14. Never claim

Never claim a real-browser, real-phone or user test that did not happen. Code audit, tests and build are not a phone. Say which one you did. The human retest is part of the method, not an admission of weakness.

## 15. Learn from corrections

Every human correction is a paid lesson. When the human refuses, retunes or
redirects, write it down the same day as a dated rule in the product's
context file ([design-context](references/design-context.md)): what was
refused, the measure or gesture that proved it, the new threshold. A
correction remembered only in chat will be repaid. Periodically, evaluate
the skill itself against baseline briefs without the skill, honestly
scored: [tests/evals.md](tests/evals.md).
