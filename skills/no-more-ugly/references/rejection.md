# Rejection criteria

Threshold values live in this index only; other files cite the ID. The rule pages for human readers are not loaded; where a page differs from its card, the card holds.

## Card index

Both applicability texts are the card's, word for word: check them against the element before writing a finding. Read the card file before citing the ID; a card file holds no threshold.

- NMU-001 — Touch target — P0 — At least 44 px hit area on touch. Applies when: Rendered touch control under threshold. Does not apply when: Pointer-only surface; use NMU-042. Link inside a sentence; control at the size the browser gives it, unstyled; same action on the same screen with a target at threshold; size or place essential to the information, as on a map or a plan to scale. [Card](cards/NMU-001.md)
- NMU-002 — Home-indicator zone — P0 — No navigation target inside home-indicator gesture zone. Applies when: Rendered label/hit area intersects inset. Does not apply when: No bottom navigation; inset clear. [Card](cards/NMU-002.md)
- NMU-003 — Text contrast — P0 — At least 4.5:1, light and dark, including large text. Applies when: Visible text, placeholder included, under threshold either theme. Does not apply when: Unused token/unreachable state: debt. Text of an inactive control; pure decoration, whose words could be swapped without loss; logotype. [Card](cards/NMU-003.md)
- NMU-004 — Touch input font — P0 — At least 16 px computed font on touch iOS inputs. Applies when: Rendered editable input under threshold. Does not apply when: Read-only/pointer-only. [Card](cards/NMU-004.md)
- NMU-005 — Mobile side menu — P0 — No side menu without one-handed alternative. Applies when: Daily navigation only via menu; main screens and creation are daily, no usage data needed. Does not apply when: Class C explicit summary. [Card](cards/NMU-005.md)
- NMU-006 — Keyboard animation — P0 — No animation on keyboard action. Applies when: Keyboard-triggered change animates. Does not apply when: Pointer-only decorative change; reduced-motion state with animation removed. [Card](cards/NMU-006.md)
- NMU-007 — Daily-gesture duration — P0 — At most 300 ms without waiver. Applies when: Frequent gesture exceeds threshold; a gesture of the screen's main task is frequent, no usage data needed. Does not apply when: Rare satisfaction moment with bounded waiver. [Card](cards/NMU-007.md)
- NMU-008 — Gesture feedback — P0 — At gesture; immediate success only reversible+undo, else pending→confirmed. Applies when: Late feedback or premature success. Does not apply when: Background sync, honest status. [Card](cards/NMU-008.md)
- NMU-009 — Toast focus — P0 — Toast never steals focus. Applies when: Focus moves to toast or next action interrupted. Does not apply when: Modal decision intentionally requested by user. [Card](cards/NMU-009.md)
- NMU-010 — Loading indicator — P0 — Visible indicator with non-zero minimum segment. Applies when: Loading shown with invisible or zero-length indicator. Does not apply when: Instant operation with no loading state claimed. [Card](cards/NMU-010.md)
- NMU-011 — Loading completion — P0 — No fake 100%; no frozen indicator. Applies when: 100% before end, frozen state, or failure without error. Does not apply when: Real completion, then the indicator leaves, with or without a final 100% beat. [Card](cards/NMU-011.md)
- NMU-012 — Empty state — P0 — Clear action offered. Applies when: Empty screen, no next action. Does not apply when: Filtered empty with reset. [Card](cards/NMU-012.md)
- NMU-013 — Error state — P0 — Repair path, kept data, next step. Applies when: Visible error, no repair. Does not apply when: No error surface: Not reviewed. Naming the repair would weaken security or defeat the purpose, as a sign-in that will not say which field was wrong; the message still gives a next step. [Card](cards/NMU-013.md)
- NMU-014 — Lost gesture — P0 — Unsaved modification is announced with retry. Applies when: Gesture silently lost or shown saved. Does not apply when: No mutation in scope. [Card](cards/NMU-014.md)
- NMU-015 — Delivery report — P0 — Measured report required before delivery claim. Applies when: Delivery claimed without numbers or limits. Does not apply when: Audit-only answer with findings and Not reviewed. [Card](cards/NMU-015.md)
- NMU-016 — Counted taps — P1 — Mobile navigation work reports taps before and after. Applies when: Mobile navigation changed without tap counts. Does not apply when: No navigation change. [Card](cards/NMU-016.md)
- NMU-017 — Title back active state — P1 — Title, visible back and active state present. Applies when: Title absent, browser-only back, hidden active state. Does not apply when: Root screen, for back only: title and active state stay due. Screen without navigation, for active state only. [Card](cards/NMU-017.md)
- NMU-018 — Accent surfaces — P1 — Accent in small touches; semantic colours preserved. Applies when: Accent floods surfaces or overwrites alert meaning. Does not apply when: Brand surface under written design context. [Card](cards/NMU-018.md)
- NMU-019 — Popover origin motion — P1 — Popover born from trigger; close fast; transition interruptible. Applies when: No origin, slow close, non-interruptible motion. Does not apply when: Keyboard opening, instant by NMU-006. [Card](cards/NMU-019.md)
- NMU-020 — Blocking secondary loading — P1 — Useful screen first; comments on demand. Applies when: Secondary data blocks/reloads. Does not apply when: Required first decision data. [Card](cards/NMU-020.md)
- NMU-021 — Bottom-bar legibility — P1 — Labels at least 11 px; counters legible; no compressed desktop density. Applies when: Label or counter under threshold or illegible. Does not apply when: No bottom bar. [Card](cards/NMU-021.md)
- NMU-022 — Touch hover/drag — P1 — No hover-only/HTML5 drag touch. Applies when: Action unreachable/drag steals tap. Does not apply when: Pointer surface; use NMU-025. [Card](cards/NMU-022.md)
- NMU-023 — Safe areas — P1 — Fixed bars respect safe-area insets; content not hidden; a focused control never entirely hidden. Applies when: Fixed bar overlaps content or ignores inset; fixed or sticky element entirely hides a keyboard-focused control. Does not apply when: No fixed bar and no sticky element. [Card](cards/NMU-023.md)
- NMU-024 — Illustration standard — P1 — Human refusal or written asset standard decides. Applies when: Refused figure shipped or written standard missed. Does not apply when: No standard and no refusal: hypothesis only. [Card](cards/NMU-024.md)
- NMU-025 — Desktop journey — P1 — Keyboard journey, focus return, drag alternative, counted selection. Applies when: Hover-only, impossible keyboard path, lost focus, uncounted selection. Does not apply when: Touch-only class A screen. [Card](cards/NMU-025.md)
- NMU-026 — Forms — P1 — Visible labels; repairable errors; values kept; ambiguity shown. Applies when: Placeholder label, colour-only error, lost value, silent ambiguity. Does not apply when: No form in scope. [Card](cards/NMU-026.md)
- NMU-027 — Tables and dashboards — P1 — Totals stated; numbers aligned; period and source shown. Applies when: Silent truncation, or a figure without period or source, generated answers included. Does not apply when: No table or figure; figure marked as generated. [Card](cards/NMU-027.md)
- NMU-028 — Landing and brand claims — P1 — No superlative, figure or claim without proof. Applies when: Unproven claim, invisible primary action, dark pattern. Does not apply when: Internal product screen without public claim. [Card](cards/NMU-028.md)
- NMU-029 — Installed web app — P1 — Manifest, maskable icon, token theme, stated update path. Applies when: Installed claim with missing manifest/icon/update path. Does not apply when: Browser-only product, stated plainly. [Card](cards/NMU-029.md)
- NMU-030 — Same-state proof — P1 — Before and after share data, filters, selection, viewport, theme. Applies when: Proof changes more than correction variable. Does not apply when: No before-and-after claim. [Card](cards/NMU-030.md)
- NMU-031 — Triple proof — P1 — Verdict needs rule, applicability evidence, one correction. Applies when: Verdict missing applicability or correction. Does not apply when: Labelled hypothesis with settling evidence. [Card](cards/NMU-031.md)
- NMU-032 — Waiver expiry — P1 — Waiver has reason, scope, cap, test, owner, expiry. Applies when: Expired, useless or incomplete waiver. Does not apply when: No waiver claimed. [Card](cards/NMU-032.md)
- NMU-033 — Intent gate — P1 — Open direction gets intent gate and validation stop. Applies when: Open direction built without gate or stop. Does not apply when: Validated direction already recorded. Order to redo or create: directions compared, the one built and its reason in the report. [Card](cards/NMU-033.md)
- NMU-034 — Already-good screen — P1 — Passing screen is not redesigned; at most three refinements. Applies when: Passing screen redesigned to justify run. Does not apply when: Blocker or major proven. [Card](cards/NMU-034.md)
- NMU-035 — Not reviewed — P1 — Unreviewed domain is written, never implied. Applies when: Domain silently omitted. Does not apply when: Domain reviewed with evidence. [Card](cards/NMU-035.md)
- NMU-036 — Token role — P1 — Token has role; context deviation registered. Applies when: Roleless token or unregistered deviation. Does not apply when: One-off value counted as debt with fix. [Card](cards/NMU-036.md)
- NMU-037 — Focus indicator — P0 — At least 3:1 against surroundings and visible. Applies when: Rendered focus indicator invisible or under threshold. Does not apply when: No keyboard-focusable control in scope. Inactive control; focus indicator drawn by the browser, left unstyled and visible. [Card](cards/NMU-037.md)
- NMU-038 — Submission and role guard — P0 — Double submission guarded; role enforced beyond hiding UI. Applies when: Repeated submission sends a second request, or hidden button is only guard. Does not apply when: Read-only action with no mutation. [Card](cards/NMU-038.md)
- NMU-039 — Reduced motion — P1 — Reduced motion crushes durations and stops autonomous motion. Applies when: Rotation, ramp, parallax or duration remains. Does not apply when: No motion in scope. Motion essential to the function or the information, which no still form gives. [Card](cards/NMU-039.md)
- NMU-040 — Colour alone — P1 — State, priority, error, progress not colour alone. Applies when: Meaning disappears without colour. Does not apply when: Colour repeats text or icon meaning. [Card](cards/NMU-040.md)
- NMU-041 — Preview budgets — P1 — Lighthouse performance ≥80, accessibility ≥90, CLS <0.1, LCP ≤2.5s. Applies when: Preview misses budget. Does not apply when: No preview: not verified. [Card](cards/NMU-041.md)
- NMU-042 — Pointer target — P1 — Primary ≥32px; dense secondary ≥24px. Applies when: Pointer control under class threshold. Does not apply when: Touch surface; use NMU-001. Link inside a sentence; control at the size the browser gives it, unstyled; same action on the same screen with a target at its class threshold; size or place essential to the information, as on a map or a plan to scale; dense secondary target with room: a circle of threshold diameter centred on it meets no other target, nor such a circle around another undersized target. [Card](cards/NMU-042.md)
- NMU-043 — Fictional data — P1 — No real names in examples/tests. Applies when: Real name in example data. Does not apply when: Production data, not example. [Card](cards/NMU-043.md)
- NMU-044 — Icon-only name — P1 — Icon-only control has accessible name. Applies when: Rendered icon-only control whose name has no letter or digit. Does not apply when: Visible text names the control. [Card](cards/NMU-044.md)
- NMU-045 — Autonomous motion — P1 — Moving content over 5 s has pause, stop or hide. Applies when: Auto-moving content exceeds limit without control. Does not apply when: Motion stops within limit or user started it. Motion essential to the activity, a loading indicator while nothing else can be used included; content shown alone, with nothing beside it to read or use. [Card](cards/NMU-045.md)

## Operating rules

- **Severities.** P0 blocker: the screen is remade, not embellished, not shipped. P1 major: fixed in the same lot as the work that touched it. P2 minor: fixed when the surface is touched, otherwise registered with its chosen fix. P3 polish: only after blockers and majors are clean; rebounds, halos, micro-strokes play once, never loop on a work screen, and reduced motion removes them.
- **Triple proof.** Missing a leg, write a hypothesis with what would settle it. Hypotheses never block delivery; verdicts do. A finding takes the severity of the rule it proves; a rule only suspected on the same element is a separate hypothesis line.
- **Applicability is what the user meets.** A value that fails its threshold but is not rendered on the reviewed surface, a token no visible text uses, a style for a state that cannot be reached, is a hypothesis or registered debt, never a verdict.
- **Methods.** A number measured another way than the card's method is reported with its method. Lab numbers are labelled lab; field numbers name their percentile.
- **Verdict words.** PASS, REVISE or ESCALATE, as SKILL.md defines them. A REVISE carrying a P0 is a refusal: the screen does not ship.
- **IDs are stable.** A retired rule keeps its ID and is marked retired.

## Living gap register

One register in the product documentation: location, trigger, severity, chosen fix, state. Fix gaps in one block, except a critical gap harming users now. Exceptions are waivers, below. Fixed gaps move to history with the commit. Baseline honesty: gaps before, gaps after, new gaps named as failures of the lot. Worked example: [examples/gap-register.md](../examples/gap-register.md).

## Same-state proof

Before and after share data, filters, selection, account state, viewport and theme. Change one variable, the correction. Count useful density: complete items visible, taps to main action, fields above the fold, readable rows. A capture with different data is refused as evidence (NMU-030).

## Waivers

A waiver is a documented temporary decision not to apply a rule. It has a reason, exact scope, cap, test, owner and expiry, never silently extended. Expired or useless, it is a failure. Waivers are counted in every report and a delivery that adds one says so in its headline. A waived P0 stays P0, its expiry next to it. Renewal needs a new reason. The cap lives in the test, so a drift fails loudly. Example: a validation toast past the NMU-007 cap, in [animation](animation.md). See NMU-032.
