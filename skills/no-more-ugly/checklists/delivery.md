# Delivery checklist

Before delivering interface work. Every box is observable or measurable. A box that cannot be verified is marked **not verified** with the reason, never ticked by optimism.

## Before the screen: classification, baseline, STOP

- [ ] Module classified A, B or C in writing before coding. Unsettled: STOP plus question; ordered to redo or create, strictest plausible class written `assumed`.
- [ ] Baseline recorded before touching: typecheck, test suite, lint count, known gaps. Delivery proves it did not worsen it.
- [ ] Open direction or remake: two or three directions compared, different in structure, one recommended. The final answer names each one not built, in one line, with why not.
- [ ] Missing decision, data, naming, permission or brand call: STOP plus question with recommendation and options. Ordered to redo or create: stop only for a missing brand, price, legal, permission or business fact. Nothing invented.

## Blockers

- [ ] Every touch target at least 44 px (NMU-001), none inside the home-indicator gesture zone.
- [ ] Text contrast measured at least 4.5:1 in light and dark separately (NMU-003). Focus indicator at least 3:1 and visible (NMU-037).
- [ ] Touch inputs at least 16 px computed font on iOS (NMU-004).
- [ ] No animation on keyboard actions or shortcuts. Search typing instant.
- [ ] Daily-gesture durations at most 300 ms (NMU-007), or a waiver with cap and test.
- [ ] Feedback starts at the gesture: success at once only when reversible with undo, otherwise pending then confirmed. Toast perceptible, replays every time, never steals focus. Errors sober.
- [ ] Loading indicator visible from the start, real progress dominant, ramp capped at 90%, no fake 100%, no frozen indicator.
- [ ] Empty states have a clear action. Errors say what failed, what was kept, what to do.
- [ ] No silent loss of a user gesture. Transient failure replayed where idempotent, never for creation.

## Majors in the same lot

- [ ] Icon-only controls have an accessible name (NMU-044, P1). Nothing moves by itself for over 5 s without pause, stop or hide (NMU-045, P1).

## Mobile and installed web app

- [ ] `viewport-fit=cover` present. Safe areas top, bottom, sides on every fixed bar. No focused control entirely under a fixed or sticky bar.
- [ ] Bottom bar compact, buttons fully above the home indicator, labels at least 11 px (NMU-021), badges legible.
- [ ] Main screens and creation in one tap. Taps counted before and after, reported.
- [ ] Visible back, permanent screen title, readable active state.
- [ ] No hover-only action, no HTML5 drag and drop on touch, no veil covering menu items.
- [ ] Nothing hidden behind the bottom bar. Toast above the bar. `100dvh` where height matters.
- [ ] Installed-app retest described: close fully, reopen, reload.

## Animation

- [ ] Shared duration tokens, frank ease-out entrances, exits faster or instant.
- [ ] Menus and popovers born from their trigger, panel from its edge, picker from its field.
- [ ] Press feedback about scale 0.97, no layout shift, keyboard exempt.
- [ ] Interruptible transitions. Interruption tested, or stated as covered by construction.
- [ ] Reduced motion: no rotation, no ramp, information in text and counters.
- [ ] Nothing loops on a work screen. Animation removed before animation added.

## Colour

- [ ] Semantic tokens, no hard-coded backgrounds, dark measured separately.
- [ ] Accent in small touches only. Semantic alert, overdue, error, in-progress preserved.
- [ ] User accent, palette and free hex, derived variants pass contrast, adjustment announced.
- [ ] Colour never carries state alone.

## Loading and states

- [ ] Useful screen before secondary data. Comments and details on demand.
- [ ] Request count before and after reported. Background indicator honest.
- [ ] Empty, loading, error, success, offline, extremes checked: long names, huge counters, 200% zoom.
- [ ] Drafts preserved, double submissions guarded, role guards on direct URL (NMU-038). Test data fictional, no real names (NMU-043).

## Desktop, forms, dashboards, landing

- [ ] Desktop: keyboard-only daily journey completed, focus visible and returned, shortcuts documented and never animated, hover never the only path, panels from their edge, selection counted, drag and drop with a non-drag alternative, mobile class promise re-checked or marked not verified.
- [ ] Forms: visible associated labels, placeholder never the label, errors next to fields and repairable, values kept, validation on submit then per field, natural input confirmed editable before it acts, ambiguity shown, double submission guarded.
- [ ] Tables and dashboards: sort direction visible, filters counted and clearable, total stated, numbers aligned with tabular figures, every figure with period, source and freshness, empty-by-filter distinguished from empty, loading frame reserved.
- [ ] Landing and brand: directions compared, one chosen by the human or built on order, hero and primary action readable in one glance, no superlative or figure without proof, brand motion breathes and reduced motion carries the message, budgets measured on the deployed preview, no dark pattern, voice and token deviations registered.
- [ ] Installed web app: manifest valid, maskable icons, theme colours from tokens, iOS metadata, shell useful offline, update path stated and verified or marked not verified.

## Verification, not vibes

- [ ] Typecheck clean, or baseline count stated and not worsened.
- [ ] Full relevant test suite run, result with numbers. A failing test is reported, never hidden behind a build that passes.
- [ ] Lint compared to the pre-existing baseline count. New lint debt from this lot: zero, or registered with its fix.
- [ ] The refusal is tested as much as the success, locally and on fictional data: invalid input refused, past date refused, unauthorised action refused, ambiguous match shown ambiguous. Tests that only certify the happy path have certified failures before.
- [ ] Deployed verification when local proves nothing and a preview exists; ask before deploying one: preview URL checked, Lighthouse mobile performance at least 80 and accessibility at least 90 measured on the deployed preview, installed shell and safe areas stated as verified or not verified.
- [ ] Gap register updated: gaps before, gaps after, exceptions justified on the spot and bounded, fixed gaps moved to history with their commit.
- [ ] Waivers carry rule ID, reason, scope, cap, test, owner and expiry; expired or no-longer-masking waivers removed or reported as failures; waiver count stated in the report headline.
- [ ] Intent gate written before building: job, archetype risks cited, directions compared, validated where open and no order to build, what will be proven and what stays not verified. Already good stated plainly, no compulsive redesign.
- [ ] Stress protocols run or Not reviewed written: break, state-machine, viewport-audit, each domain covered or named.

## Report

- [ ] Classification stated per screen, A, B or C, or desktop, form, dashboard, landing surface named.
- [ ] Baseline before and after with numbers: typecheck, tests, lint, known gaps, taps or measures. Nothing worsened, or the new gap named as a failure of the lot.
- [ ] Rules applied with numbers. Findings one per line, `location — NMU-000 — P0/P1/P2/P3 — evidence — correction`, triple proof or hypothesis labelled. Before-and-after same-state, density counted.
- [ ] Register updated: gaps remaining, severity, chosen fix; exceptions assumed with written reasons, caps and tests, bounded.
- [ ] Limits stated plainly, Not reviewed per domain. No browser, phone, install or user test claimed that did not happen.
- [ ] Human retest in precise gestures, one hand where relevant.

## Report v3

The final answer carries this whole block after a summary of three to five lines; a table of fixes does not replace it. Use the fixed fields from SKILL.md, in order: Skill, Verdict, Route, Classification, Baseline before, Baseline after, Findings, Hypotheses, Waivers, Not reviewed, Human retest. Empty lists say `none`. Baseline fields identical before and after.
