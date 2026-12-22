# Rejection criteria

Canonical rule index, loaded at every route. Each rule is one line below, with its threshold, and one card file in references/cards, read before its ID is cited: severity, source, method, applicability, non-applicability, examples, waiver template, test, and the link to its page for human readers in docs/rules. Threshold values live in this index only; other files cite the ID. The skill does not load the pages; where a page differs from its card, the card holds. Below a blocker threshold, remake, never decorate. A verdict needs rule, applicability evidence on this surface, and one correction; otherwise write a hypothesis. A suspicion never raises severity.

## Card index

One line per rule: ID, title, severity, threshold, card file. Read the card file before citing the ID; a card file holds no threshold.

- NMU-001 — Touch target — P0 — At least 44 px hit area on touch. [Card](cards/NMU-001.md)
- NMU-002 — Home-indicator zone — P0 — No navigation target inside home-indicator gesture zone. [Card](cards/NMU-002.md)
- NMU-003 — Text contrast — P0 — At least 4.5:1, light and dark, including large text. [Card](cards/NMU-003.md)
- NMU-004 — Touch input font — P0 — At least 16 px computed font on touch iOS inputs. [Card](cards/NMU-004.md)
- NMU-005 — Mobile side menu — P0 — No side menu without one-handed alternative. [Card](cards/NMU-005.md)
- NMU-006 — Keyboard animation — P0 — No animation on keyboard action. [Card](cards/NMU-006.md)
- NMU-007 — Daily-gesture duration — P0 — At most 300 ms without waiver. [Card](cards/NMU-007.md)
- NMU-008 — Gesture feedback — P0 — At gesture; immediate success only reversible+undo, else pending→confirmed. [Card](cards/NMU-008.md)
- NMU-009 — Toast focus — P0 — Toast never steals focus. [Card](cards/NMU-009.md)
- NMU-010 — Loading indicator — P0 — Visible indicator with non-zero minimum segment. [Card](cards/NMU-010.md)
- NMU-011 — Loading completion — P0 — No fake 100%; no frozen indicator. [Card](cards/NMU-011.md)
- NMU-012 — Empty state — P0 — Clear action offered. [Card](cards/NMU-012.md)
- NMU-013 — Error state — P0 — Repair path, kept data, next step. [Card](cards/NMU-013.md)
- NMU-014 — Lost gesture — P0 — Unsaved modification is announced with retry. [Card](cards/NMU-014.md)
- NMU-015 — Delivery report — P0 — Measured report required before delivery claim. [Card](cards/NMU-015.md)
- NMU-016 — Counted taps — P1 — Mobile navigation work reports taps before and after. [Card](cards/NMU-016.md)
- NMU-017 — Title back active state — P1 — Title, visible back and active state present. [Card](cards/NMU-017.md)
- NMU-018 — Accent surfaces — P1 — Accent in small touches; semantic colours preserved. [Card](cards/NMU-018.md)
- NMU-019 — Popover origin motion — P1 — Popover born from trigger; close fast; transition interruptible. [Card](cards/NMU-019.md)
- NMU-020 — Blocking secondary loading — P1 — Useful screen first; comments on demand. [Card](cards/NMU-020.md)
- NMU-021 — Bottom-bar legibility — P1 — Labels at least 11 px; counters legible; no compressed desktop density. [Card](cards/NMU-021.md)
- NMU-022 — Touch hover/drag — P1 — No hover-only/HTML5 drag touch. [Card](cards/NMU-022.md)
- NMU-023 — Safe areas — P1 — Fixed bars respect safe-area insets; content not hidden; a focused control never entirely hidden. [Card](cards/NMU-023.md)
- NMU-024 — Illustration standard — P1 — Human refusal or written asset standard decides. [Card](cards/NMU-024.md)
- NMU-025 — Desktop journey — P1 — Keyboard journey, focus return, drag alternative, counted selection. [Card](cards/NMU-025.md)
- NMU-026 — Forms — P1 — Visible labels; repairable errors; values kept; ambiguity shown. [Card](cards/NMU-026.md)
- NMU-027 — Tables and dashboards — P1 — Totals stated; numbers aligned; period and source shown. [Card](cards/NMU-027.md)
- NMU-028 — Landing and brand claims — P1 — No superlative, figure or claim without proof. [Card](cards/NMU-028.md)
- NMU-029 — Installed web app — P1 — Manifest, maskable icon, token theme, stated update path. [Card](cards/NMU-029.md)
- NMU-030 — Same-state proof — P1 — Before and after share data, filters, selection, viewport, theme. [Card](cards/NMU-030.md)
- NMU-031 — Triple proof — P1 — Verdict needs rule, applicability evidence, one correction. [Card](cards/NMU-031.md)
- NMU-032 — Waiver expiry — P1 — Waiver has reason, scope, cap, test, owner, expiry. [Card](cards/NMU-032.md)
- NMU-033 — Intent gate — P1 — Open direction gets intent gate and validation stop. [Card](cards/NMU-033.md)
- NMU-034 — Already-good screen — P1 — Passing screen is not redesigned; at most three refinements. [Card](cards/NMU-034.md)
- NMU-035 — Not reviewed — P1 — Unreviewed domain is written, never implied. [Card](cards/NMU-035.md)
- NMU-036 — Token role — P1 — Token has role; context deviation registered. [Card](cards/NMU-036.md)
- NMU-037 — Focus indicator — P0 — At least 3:1 against surroundings and visible. [Card](cards/NMU-037.md)
- NMU-038 — Submission and role guard — P0 — Double submission guarded; role enforced beyond hiding UI. [Card](cards/NMU-038.md)
- NMU-039 — Reduced motion — P1 — Reduced motion crushes durations and stops autonomous motion. [Card](cards/NMU-039.md)
- NMU-040 — Colour alone — P1 — State, priority, error, progress not colour alone. [Card](cards/NMU-040.md)
- NMU-041 — Preview budgets — P1 — Lighthouse performance ≥80, accessibility ≥90, CLS <0.1, LCP ≤2.5s. [Card](cards/NMU-041.md)
- NMU-042 — Pointer target — P1 — Primary ≥32px; dense secondary ≥24px. [Card](cards/NMU-042.md)
- NMU-043 — Fictional data — P1 — No real names in examples/tests. [Card](cards/NMU-043.md)
- NMU-044 — Icon-only name — P1 — Icon-only control has accessible name. [Card](cards/NMU-044.md)
- NMU-045 — Autonomous motion — P1 — Moving content over 5 s has pause, stop or hide. [Card](cards/NMU-045.md)

## Operating rules

- **Severities.** P0 blocker: the screen is remade, not embellished, not shipped. P1 major: fixed in the same lot as the work that touched it. P2 minor: fixed when the surface is touched, otherwise registered with its chosen fix. P3 polish: only after blockers and majors are clean; rebounds, halos, micro-strokes play once, never loop on a work screen, and reduced motion removes them.
- **Triple proof.** Missing a leg, write a hypothesis with what would settle it. Hypotheses never block delivery; verdicts do. A finding takes the severity of the rule it proves; a rule only suspected on the same element is a separate hypothesis line.
- **Applicability is what the user meets.** A value that fails its threshold but is not rendered on the reviewed surface, a token no visible text uses, a style for a state that cannot be reached, is a hypothesis or registered debt, never a verdict.
- **Methods.** A number measured another way than the card's method is reported with its method. Lab numbers are labelled lab; field numbers name their percentile.
- **Verdict words.** PASS, REVISE, ESCALATE to the human, each with evidence and the smallest useful correction; the report's Verdict line holds one. A REVISE carrying a P0 is a refusal: the screen does not ship.
- **IDs are stable.** A retired rule keeps its ID and is marked retired.

## Living gap register

Known gaps live in one register in the product documentation. Each entry states location, trigger, severity, chosen fix and state. Fix gaps in one block, except a critical gap harming users now. Exceptions are waivers: reason, exact scope, cap, test, owner, expiry or review trigger, never silently extended. Fixed gaps move to history with the commit. Baseline honesty: gaps before, gaps after, new gaps named as failures of the lot. Worked example: [examples/gap-register.md](../examples/gap-register.md).

## Same-state proof

Before and after share data, filters, selection, account state, viewport and theme. Change one variable, the correction. Count useful density: complete items visible, taps to main action, fields above the fold, readable rows. A capture with different data is refused as evidence (NMU-030).

## Waivers

A waiver is a documented temporary decision not to apply a rule. Expired waiver equals failure. Useless waiver equals failure. Waivers are counted in every report and a delivery that adds one says so in its headline. A waived P0 stays P0, its expiry next to it. Renewal needs a new reason. Example: a validation toast may exceed the NMU-007 cap because it is the satisfaction moment the user asked to feel, capped at 600 ms total, once, errors sober, reduced motion respected; the cap lives in the test, so a drift fails loudly. See NMU-032.
