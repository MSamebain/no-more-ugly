# Rejection criteria

Below the threshold, the screen is remade, not decorated. Every criterion has a measure, a threshold and a reason. An exception without a written reason is a failure.

## Severities

- **P0, blocker** — the screen is remade. Do not embellish, do not ship.
- **P1, major** — fixed in the same lot as the work that touched it.
- **P2, minor** — fixed in the same lot when the surface is touched, otherwise registered with its chosen fix and scheduled.
- **P3, polish** — only after blockers and majors are clean. One play, never a loop on a work screen.

Every rule carries a stable ID, `NMU-000`. IDs never change meaning; a retired rule keeps its ID and is marked retired. Findings cite the ID so a report can be checked, waived and retested without ambiguity.

## Blockers

| ID | Criterion | Threshold | Why |
|---|---|---|
| NMU-001 | Touch target | under 44 px | Fingers are not cursors. Missed taps read as broken product. |
| NMU-002 | Navigation target in home-indicator zone | any | The system gesture steals the tap. The button exists and does nothing. |
| NMU-003 | Text contrast | under 4.5:1 light or dark, measured | Estimated contrast is how pale text ships. Measure both themes separately. |
| NMU-004 | Touch input font | under 16 px on iOS | The browser zooms, layout jumps, user loses place. |
| NMU-005 | Mobile side menu imposed | no one-handed alternative | Top-left hamburger is the least reachable zone one-handed. |
| NMU-006 | Animation on keyboard action | any | Keyboard users act faster than animation. Instant, always. |
| NMU-007 | Daily-gesture duration | over 300 ms, undocumented | Frequency decides. A gesture done fifty times a day must feel immediate. |
| NMU-008 | Toast timing | emitted after network calls | Feedback after the gaze left is feedback lost. Start at the gesture, replace on failure. |
| NMU-009 | Toast focus | steals focus | Confirmation must never interrupt the next action. |
| NMU-010 | Loading indicator | invisible, zero-length arc, no minimum segment | An indicator that shows nothing is worse than none. It lies by omission. |
| NMU-011 | Loading completion | fake 100%, or frozen forever | Honest progress or visible error. Nothing between. |
| NMU-012 | Empty state | no clear action | An empty screen is a decision point, not a dead end. |
| NMU-013 | Error state | no repair path | Say what failed, what was kept, what to do next. |
| NMU-014 | Lost gesture | silent | A modification that was not saved must say so, and offer retry. |
| NMU-015 | Delivery report | missing or without numbers | Unproven delivery is the enemy this skill exists to refuse. |

## Majors

Rule IDs NMU-016 to NMU-029, in order. Cite the ID in every finding.

- NMU-016 — Taps per screen not counted for mobile navigation work.
- NMU-017 — Screen title absent, back left to the browser, active state invisible without opening a drawer.
- NMU-018 — Accent colour on whole surfaces without reason, semantic alert colours overwritten.
- NMU-019 — Popover or menu with no origin, slow animated close, non-interruptible transition.
- NMU-020 — Loading that blocks the useful screen for secondary data, comments loaded at startup and on every refresh.
- NMU-021 — Bottom-bar labels under 11 px, illegible counters, desktop density compressed onto mobile.
- NMU-022 — Hover-only action, HTML5 drag and drop active on touch.
- NMU-023 — Fixed bar without safe-area insets, content hidden behind a bottom bar.
- NMU-024 — Illustration below the finish level of the product. A mediocre figure is worse than none.
- NMU-025 — Desktop: hover-only action, keyboard journey impossible, focus lost after a dialog, drag and drop with no alternative, selection uncounted before a destructive bulk action.
- NMU-026 — Forms: placeholder as label, error by colour alone or toast only, value lost on error, validation punishing typing, natural input acting before confirmation, ambiguity silently chosen.
- NMU-027 — Tables and dashboards: silent truncation, total unstated, numbers unaligned, figure without period or source, empty-by-filter shown as empty.
- NMU-028 — Landing and brand: superlative or figure without proof, primary action invisible or unlabelled, motion agitating or looping over the action, dark pattern, claim the current version cannot honour.
- NMU-029 — Installed web app: manifest or maskable icon missing, theme colour outside the token source, stale shell with no stated update path.

## Polish, last

Rebounds, halos, micro-strokes, figures, intensity settings. Always once, never looping on a work screen, always removable by reduced motion, always after blockers and majors.

## Documented exceptions

An exception is allowed when it is written with its reason, its cap and its test. Example: a validation toast may exceed 300 ms because it is the satisfaction moment the user asked to feel, capped at 600 ms total, once, errors stay sober, reduced motion respected. The exception lives in the test, so the next delivery that drifts fails loudly.

## The living gap register

Known gaps are not scattered in chat, tickets and memory. They live in one register, in the product's own documentation, and every delivery reads it before claiming anything.

Each entry carries: where it is, how it shows or how it is triggered, severity (blocker, major, polish), the chosen fix, and its state. Rules:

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

## Same-state proof, density counted

Any before-and-after claim, screenshot, capture or number, is same-state or it is marketing:

- Same data, same filters, same selection, same account state, same viewport, same theme. Change one variable, the correction, and say which.
- Useful density is counted: complete items visible without scrolling, taps to the main action, fields above the fold, rows fully readable. Before and after, same state.
- Captures are annotated with the measure they prove. A prettier capture with different data proves nothing and is refused as evidence.
- Verdict words stay few: PASS, REVISE, ESCALATE to the human, each with evidence and the smallest useful correction.

Worked located example: [examples/audit-file-line.md](../examples/audit-file-line.md)

## Waivers: reason, scope, expiry, or failure

A waiver is a documented, temporary decision not to apply a rule. It is not an exception by silence.

Each waiver carries: rule ID, reason, exact scope (screen, component, viewport), alternative proof where one exists, owner, and expiry date or review trigger. Rules:

- **Expired waiver equals failure.** At expiry it is renewed with a new reason or the rule applies again. No silent extension, ever.
- **Useless waiver equals failure.** A waiver that no longer masks any finding is deleted; keeping it hides the register's real state.
- **Waivers are counted in every report.** A delivery that adds a waiver says so in the headline, not in a footnote.
- Severity mapping for waived findings stays visible: P0 waived is still P0, with its expiry next to it.

New rule IDs from this section: NMU-030 same-state proof, NMU-031 triple proof, NMU-032 waiver without expiry or no longer masking anything, NMU-033 intent gate skipped on open direction, NMU-034 redesign of an already-good screen, NMU-035 domain silently not reviewed, NMU-036 token without a role or context deviation unregistered.
