# Rejection criteria

Below the threshold, the screen is remade, not decorated. Every criterion has a measure, a threshold and a reason. An exception without a written reason is a failure.

## Severities

- **Blocker** — the screen is remade. Do not embellish, do not ship.
- **Major** — fixed in the same lot as the work that touched it.
- **Polish** — only after blockers and majors are clean. One play, never a loop on a work screen.

## Blockers

| Criterion | Threshold | Why |
|---|---|---|
| Touch target | under 44 px | Fingers are not cursors. Missed taps read as broken product. |
| Navigation target in home-indicator zone | any | The system gesture steals the tap. The button exists and does nothing. |
| Text contrast | under 4.5:1 light or dark, measured | Estimated contrast is how pale text ships. Measure both themes separately. |
| Touch input font | under 16 px on iOS | The browser zooms, layout jumps, user loses place. |
| Mobile side menu imposed | no one-handed alternative | Top-left hamburger is the least reachable zone one-handed. |
| Animation on keyboard action | any | Keyboard users act faster than animation. Instant, always. |
| Daily-gesture duration | over 300 ms, undocumented | Frequency decides. A gesture done fifty times a day must feel immediate. |
| Toast timing | emitted after network calls | Feedback after the gaze left is feedback lost. Start at the gesture, replace on failure. |
| Toast focus | steals focus | Confirmation must never interrupt the next action. |
| Loading indicator | invisible, zero-length arc, no minimum segment | An indicator that shows nothing is worse than none. It lies by omission. |
| Loading completion | fake 100%, or frozen forever | Honest progress or visible error. Nothing between. |
| Empty state | no clear action | An empty screen is a decision point, not a dead end. |
| Error state | no repair path | Say what failed, what was kept, what to do next. |
| Lost gesture | silent | A modification that was not saved must say so, and offer retry. |
| Delivery report | missing or without numbers | Unproven delivery is the enemy this skill exists to refuse. |

## Majors

- Taps per screen not counted for mobile navigation work.
- Screen title absent, back left to the browser, active state invisible without opening a drawer.
- Accent colour on whole surfaces without reason, semantic alert colours overwritten.
- Popover or menu with no origin, slow animated close, non-interruptible transition.
- Loading that blocks the useful screen for secondary data, comments loaded at startup and on every refresh.
- Bottom-bar labels under 11 px, illegible counters, desktop density compressed onto mobile.
- Hover-only action, HTML5 drag and drop active on touch.
- Fixed bar without safe-area insets, content hidden behind a bottom bar.
- Illustration below the finish level of the product. A mediocre figure is worse than none.
- Desktop: hover-only action, keyboard journey impossible, focus lost after a dialog, drag and drop with no alternative, selection uncounted before a destructive bulk action.
- Forms: placeholder as label, error by colour alone or toast only, value lost on error, validation punishing typing, natural input acting before confirmation, ambiguity silently chosen.
- Tables and dashboards: silent truncation, total unstated, numbers unaligned, figure without period or source, empty-by-filter shown as empty.
- Landing and brand: superlative or figure without proof, primary action invisible or unlabelled, motion agitating or looping over the action, dark pattern, claim the current version cannot honour.
- Installed web app: manifest or maskable icon missing, theme colour outside the token source, stale shell with no stated update path.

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

State the measure, the threshold, the consequence for the user, and the fix. Not taste, proof.

> Refused: bottom-bar target 38 px high, threshold 44 px, labels 6 px from the screen edge inside the home-indicator zone. Users will miss taps and read the product as broken. Fix: real safe-area inset, 46 px targets, labels fully above the indicator.
