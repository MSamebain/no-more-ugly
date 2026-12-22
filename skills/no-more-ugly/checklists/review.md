# Review checklist

Reviewing an existing screen. No modification without being asked. Route first: intention, verb, at most three references, stated in the report. Output: motivated refusals classified P0 blocker, P1 major, P2 minor, P3 polish, each with rule ID, measure, threshold and proposed fix, located `file:line` where code exists. Triple proof per finding, rule, applicability, correction; otherwise hypothesis, labelled. Report capped and ranked; every domain not covered is written Not reviewed.

## 1. Usage and taps

- [ ] Module class A, B or C stated, or proposed with reasoning. Unsettled usage: STOP plus question, never invented.
- [ ] Baseline known: typecheck, tests, lint count, gap register. Review states gaps before, so delivery can prove it did not worsen them.

- [ ] What is this screen for, how often, one hand or two, phone or desktop?
- [ ] Taps to each main screen, to creation, to search. Counted, not guessed.
- [ ] Active state readable without opening anything. Back visible. Title permanent.

## 2. Navigation and safe areas

- [ ] Mobile side menu imposed? Refuse, propose bottom bar and More page.
- [ ] `viewport-fit=cover` present? Safe-area insets on fixed bars, landscape included? Focused control never entirely under a fixed or sticky bar?
- [ ] Fixed bar or drawer: landscape opened at 667 × 320, every destination reached, nothing drawn over a control (NMU-023)?
- [ ] Any target inside the home-indicator zone, or labels glued to the edge?
- [ ] Veils or overlays able to intercept taps on menu items? Drag and drop active on touch?

## 3. Targets and density

- [ ] Every target measured: at least 44 px on touch (NMU-001), 32 px primary and 24 px dense secondary on pointer (NMU-042). Navigation rows 46 to 52 px, guidance, not a threshold.
- [ ] Inputs at least 16 px on touch (NMU-004). Bottom-bar labels at least 11 px (NMU-021). Badges legible.
- [ ] Density sized for the device, not desktop compressed. Long names truncate without overlap.

## 4. Contrast and colour

- [ ] Text contrast measured light and dark, at least 4.5:1 (NMU-003). Focus at least 3:1, visible (NMU-037). Icon-only controls named (NMU-044).
- [ ] Accent in small touches. Semantic colours preserved. Colour never alone.

## 5. Animation

- [ ] Durations by frequency, daily at most 300 ms (NMU-007), keyboard instant.
- [ ] Origins: menus from trigger, panel from edge, picker from field.
- [ ] Press feedback without shift. Interruptible transitions. Reduced motion respected.
- [ ] Feedback at the gesture, no early success on an irreversible action, perceptible, no focus theft. Errors sober.
- [ ] What animation should be removed first?

## 6. Loading

- [ ] Useful screen before secondary data? Comments on demand?
- [ ] Indicator visible from the start, real progress, capped ramp, no fake 100%, no frozen state?
- [ ] Request count and waves known? Transient failure replayed where idempotent?

## 7. States

- [ ] Empty with action, error with repair, success felt, offline handled.
- [ ] Extremes: long names, empty lists, huge counters, 200% zoom, dark separately.
- [ ] Drafts, double submissions, direct-URL role guards.

## 8. Desktop, forms, dashboards, landing

- [ ] Desktop: keyboard-only journey possible, focus visible and returned, hover never gates, selection counted, drag has an alternative, density sized for the desk?
- [ ] Forms: labels visible and associated, errors repairable next to fields, validation timing sane, natural input confirmed before it acts, ambiguity shown?
- [ ] Tables and dashboards: sort, filter count, total stated, numbers aligned, figures with period and source, empty-by-filter distinguished?
- [ ] Landing and brand: hero and primary action in one glance, claims proven, motion breathes, budgets measured on preview, no dark pattern, voice and tokens coherent?
- [ ] Installed web app: manifest, maskable icons, theme, iOS metadata, shell, update path, verified or not verified stated?

## Report

Three to five lines first: verdict, worst defects, what the fix changes, decision needed. Then the block. An open P0 or P1 ends on one question: "Apply these corrections?"

## Stress protocols

- [ ] Break: worst realistic data, longest names, empty fields, huge counters, second language. Finding written with the exact data that broke it.
- [ ] State-machine: empty, one, full, loading, error, offline, success, disabled, wrong role on one throwaway route. Unreachable states listed.
- [ ] Viewport-audit: 320 px to desktop, portrait and landscape, 200% zoom, dark separately, captures annotated with width and measure.
- [ ] Same-state evidence: before and after same data, filters, selection, viewport, theme; useful density counted.
- [ ] Waivers read before judging: expired or useless waiver reported as failure, P0 waived still shown P0 with its expiry.

## Report v3

Use the fixed fields from SKILL.md, in order: Skill, Verdict, Route, Classification, Baseline before, Baseline after, Findings, Hypotheses, Waivers, Not reviewed, Human retest. Empty lists say `none`. Review changes nothing, so Baseline after repeats Baseline before.
