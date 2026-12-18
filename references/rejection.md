# Rejection criteria

Below the threshold, the screen is remade, not decorated. Every criterion has a measure, a threshold and a reason. An exception without a written reason is a failure.

## Severities

- **P0, blocker** — the screen is remade. Do not embellish, do not ship.
- **P1, major** — fixed in the same lot as the work that touched it.
- **P2, minor** — fixed in the same lot when the surface is touched, otherwise registered with its chosen fix and scheduled.
- **P3, polish** — only after blockers and majors are clean. One play, never a loop on a work screen.

Every rule carries a stable ID, `NMU-000`. IDs never change meaning; a retired rule keeps its ID and is marked retired. Findings cite the ID so a report can be checked, waived and retested without ambiguity.

Every threshold names its source: a public standard when one sets the number, or **NMU**, a threshold this skill chooses and assumes. Where the skill is stricter than the standard, it says so. Measuring methods are below; a number measured another way is reported with its method.

## Blockers

| ID | Criterion | Threshold | Why | Source |
|---|---|---|---|---|
| NMU-001 | Touch target | under 44 px | Fingers are not cursors. Missed taps read as broken product. | WCAG 2.5.5 (AAA), Apple HIG 44 pt; stricter than WCAG 2.5.8 (AA, 24 px) |
| NMU-002 | Navigation target in home-indicator zone | any | The system gesture steals the tap. The button exists and does nothing. | NMU, observed platform behaviour |
| NMU-003 | Text contrast | under 4.5:1 light or dark, measured | Estimated contrast is how pale text ships. Measure both themes separately. | WCAG 1.4.3 (AA); stricter for large text, where AA asks 3:1, by choice |
| NMU-004 | Touch input font | under 16 px on iOS | The browser zooms, layout jumps, user loses place. | Observed iOS Safari behaviour |
| NMU-005 | Mobile side menu imposed | no one-handed alternative | Top-left hamburger is the least reachable zone one-handed. | NMU |
| NMU-006 | Animation on keyboard action | any | Keyboard users act faster than animation. Instant, always. | NMU |
| NMU-007 | Daily-gesture duration | over 300 ms without a waiver | Frequency decides. A gesture done fifty times a day must feel immediate. | NMU |
| NMU-008 | Gesture feedback | first feedback after network calls, or success shown before it is true | Feedback after the gaze left is feedback lost, and early success on an irreversible action is a lie. Start at the gesture: success at once only for a reversible action with undo, replaced on failure; pending at once, success on confirmation, for irreversible or financial actions. | NMU |
| NMU-009 | Toast focus | steals focus | Confirmation must never interrupt the next action. | NMU, WCAG 4.1.3 (AA) |
| NMU-010 | Loading indicator | invisible, zero-length arc, no minimum segment | An indicator that shows nothing is worse than none. It lies by omission. | NMU |
| NMU-011 | Loading completion | fake 100%, or frozen forever | Honest progress or visible error. Nothing between. | NMU |
| NMU-012 | Empty state | no clear action | An empty screen is a decision point, not a dead end. | NMU |
| NMU-013 | Error state | no repair path | Say what failed, what was kept, what to do next. | WCAG 3.3.1 (A), 3.3.3 (AA) |
| NMU-014 | Lost gesture | silent | A modification that was not saved must say so, and offer retry. | NMU |
| NMU-015 | Delivery report | missing or without numbers | Unproven delivery is the enemy this skill exists to refuse. | NMU |
| NMU-037 | Focus indicator | under 3:1 against its surroundings, or invisible | Keyboard users lose their place, and the next action lands blind. | WCAG 1.4.11 (AA), 2.4.7 (AA) |
| NMU-038 | Double submission or role guard | second submission not guarded, or role enforced only by hiding a button | Duplicates and leaks are data failures, not style. | NMU |

## Majors

Rule IDs NMU-016 to NMU-029, in order. Cite the ID in every finding.

- NMU-016 — Taps per screen not counted for mobile navigation work.
- NMU-017 — Screen title absent, back left to the browser, active state invisible without opening a drawer.
- NMU-018 — Accent colour on whole surfaces without reason, semantic alert colours overwritten.
- NMU-019 — Popover or menu with no origin, slow animated close, non-interruptible transition.
- NMU-020 — Loading that blocks the useful screen for secondary data, comments loaded at startup and on every refresh.
- NMU-021 — Bottom-bar labels under 11 px, illegible counters, desktop density compressed onto mobile.
- NMU-022 — Hover-only action on a touch surface, HTML5 drag and drop active on touch. On a pointer surface, cite NMU-025.
- NMU-023 — Fixed bar without safe-area insets, content hidden behind a bottom bar.
- NMU-024 — Illustration refused by the human, or below the asset standard written in the product's design context. A mediocre figure is worse than none. With no written standard and no human refusal, report a hypothesis, not a verdict.
- NMU-025 — Desktop: hover-only action, keyboard journey impossible, focus lost after a dialog, drag and drop with no alternative, selection uncounted before a destructive bulk action.
- NMU-026 — Forms: placeholder as label, error by colour alone or toast only, value lost on error, validation punishing typing, natural input acting before confirmation, ambiguity silently chosen.
- NMU-027 — Tables and dashboards: silent truncation, total unstated, numbers unaligned, figure without period or source, empty-by-filter shown as empty.
- NMU-028 — Landing and brand: superlative or figure without proof, primary action invisible or unlabelled, motion agitating or looping over the action, dark pattern, claim the current version cannot honour.
- NMU-029 — Installed web app: manifest or maskable icon missing, theme colour outside the token source, stale shell with no stated update path.
- NMU-039 — Reduced motion ignored: durations not crushed, rotation, ramp or parallax still running. Source: WCAG 2.3.3 (AAA).
- NMU-040 — State, priority, error or progress carried by colour alone. Source: WCAG 1.4.1 (A).
- NMU-041 — Budget missed on the deployed preview: Lighthouse mobile performance under 80 or accessibility under 90, layout shift 0.1 or more, largest contentful paint over 2.5 s. Source: NMU for Lighthouse scores; Core Web Vitals for layout shift and largest contentful paint.
- NMU-042 — Desktop pointer target under 32 px for primary controls, under 24 px for dense secondary controls. Source: NMU, at least WCAG 2.5.8 (AA, 24 px).
- NMU-043 — Real client, person, project or place name in test, seed, screenshot, placeholder or example data.
- NMU-044 — Icon-only control without an accessible name. Source: WCAG 4.1.2 (A).
- NMU-045 — Content that moves, blinks or scrolls by itself for more than 5 s without pause, stop or hide. Source: WCAG 2.2.2 (A).

Majors NMU-016 to NMU-036 without a named source are NMU thresholds, chosen and assumed.

## Polish, last

Rebounds, halos, micro-strokes, figures, intensity settings. Always once, never looping on a work screen, always removable by reduced motion, always after blockers and majors.

## Measuring methods

- **Contrast:** WCAG 2.x relative luminance ratio on opaque colours; translucent text or backgrounds are composited onto the real background first. Light and dark measured separately.
- **Targets:** the hit area's bounding box in CSS px, padding included, measured in the browser, not read from a design file.
- **Durations:** the computed duration of the transition or animation, from tokens or developer tools, delays included.
- **Taps:** counted from the screen the user lands on after opening the app, one hand, until the action is done.
- **Lighthouse:** median of three runs, default mobile profile, on the deployed preview URL, never localhost. Lab numbers are labelled lab.
- **Layout shift, largest contentful paint:** Lighthouse lab on the preview, or field data at the 75th percentile when the product has it; say which.

## Documented exceptions

A documented exception is a waiver: it carries the same fields and follows the same rules, see below. An exception is allowed when it is written with its reason, its cap and its test. Example: a validation toast may exceed 300 ms because it is the satisfaction moment the user asked to feel, capped at 600 ms total, once, errors stay sober, reduced motion respected. The exception lives in the test, so the next delivery that drifts fails loudly.

## The living gap register

Known gaps are not scattered in chat, tickets and memory. They live in one register, in the product's own documentation, and every delivery reads it before claiming anything.

Each entry carries: where it is, how it shows or how it is triggered, severity (P0 blocker, P1 major, P2 minor, P3 polish), the chosen fix, and its state. Rules:

- **Fixed in one block.** Gaps are corrected together in a dedicated lot, not one by one in passing, except a critical gap that harms users now, which is fixed immediately and alone.
- **Exceptions are justified on the spot and bounded.** An exception names its reason, its cap, its test, and its expiry or review trigger. It is never silently extended to a new screen, a new colour, a new duration.
- **History keeps the commit.** A fixed gap moves to the history with the commit that fixed it. Nothing is deleted to make the register look clean.
- **Baseline honesty.** A delivery proves it did not worsen the register: gaps before, gaps after, new gaps introduced by the lot named as failures of the lot. Inherited debt is counted and scheduled, never hidden, never an excuse to add more.
- **A gap without a chosen fix is not registered, it is forgotten.** Writing the fix down is the minimum; scheduling it is the human's call, stated plainly.

Worked example: [examples/gap-register.md](../examples/gap-register.md)

## How to refuse, in the report

State the location, the rule ID, the severity, the evidence, and the fix. Not taste, proof. One finding per line, ranked, capped:

> `src/nav/BottomBar.vue:42 — NMU-001 — P0 — target 38 px high, labels 6 px from the edge inside the home-indicator zone, taps stolen — real safe-area inset, 46 px targets, labels fully above the indicator.`

## Triple proof, or it is a hypothesis

A finding is a verdict only with all three:

1. **Rule** — the written threshold and its ID.
2. **Applicability** — evidence the rule applies to this surface: the measure taken here, the gesture counted here, the state observed here. A rule that is true elsewhere proves nothing here.
3. **Correction** — one smallest useful correction, not a redesign programme.

Missing any leg, report it as a hypothesis with what would settle it. Hypotheses never block delivery; verdicts do. This is what separates a refusal gate from a taste list.

Two slips seen in a real review, refused from now on:

- **A suspicion never raises severity.** A finding takes the severity of the rule it proves. A rule only suspected on the same element, "may sit in the home-indicator zone", is a separate hypothesis line; it never turns a proven P1 into a P0.
- **Applicability is what the user meets.** A value that fails its threshold but is not rendered on the reviewed surface, a token no visible text uses yet, a style for a state that cannot be reached, is a hypothesis or registered debt, not a verdict. It becomes a verdict the day a screen renders it.

## Same-state proof, density counted

Any before-and-after claim, screenshot, capture or number, is same-state or it is marketing:

- Same data, same filters, same selection, same account state, same viewport, same theme. Change one variable, the correction, and say which.
- Useful density is counted: complete items visible without scrolling, taps to the main action, fields above the fold, rows fully readable. Before and after, same state.
- Captures are annotated with the measure they prove. A prettier capture with different data proves nothing and is refused as evidence.
- Verdict words stay few: PASS, REVISE, ESCALATE to the human, each with evidence and the smallest useful correction. A REVISE carrying a P0 is a refusal: the screen does not ship.

Worked located example: [examples/audit-file-line.md](../examples/audit-file-line.md)

## Waivers: reason, scope, expiry, or failure

A waiver is a documented, temporary decision not to apply a rule. It is not an exception by silence. Documented exceptions are waivers.

Each waiver carries: rule ID, reason, exact scope (screen, component, viewport), alternative proof where one exists, owner, and expiry date or review trigger. Rules:

- **Expired waiver equals failure.** At expiry it is renewed with a new reason or the rule applies again. No silent extension, ever.
- **Useless waiver equals failure.** A waiver that no longer masks any finding is deleted; keeping it hides the register's real state.
- **Waivers are counted in every report.** A delivery that adds a waiver says so in the headline, not in a footnote.
- Severity mapping for waived findings stays visible: P0 waived is still P0, with its expiry next to it.

New rule IDs from this section: NMU-030 same-state proof, NMU-031 triple proof, NMU-032 waiver without expiry or no longer masking anything, NMU-033 intent gate skipped on open direction, NMU-034 redesign of an already-good screen, NMU-035 domain silently not reviewed, NMU-036 token without a role or context deviation unregistered.
