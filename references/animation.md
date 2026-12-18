# Animation and micro-interactions

Frequency first. Look for animation to remove before adding any.

## Durations by frequency

| Gesture | Duration |
|---|---|
| Daily action, button, segment, menu item | 120 to 220 ms |
| Modal entry | about 220 ms, veil faster, about 140 ms |
| Panel from its edge | about 180 ms |
| Popover or menu from trigger | about 120 ms, scale about 0.97 |
| Close | instant, or faster than entry |
| Satisfaction moment, validation toast | perceptible, documented cap, 600 ms total maximum |
| Keyboard action, shortcut, search typing | instant, zero animation |

Shared tokens, for example `--motion-fast: 120ms`, `--motion-base: 160ms`, `--motion-slow: 220ms`, one frank ease-out for entrances, a dedicated exit curve. No scattered hard-coded durations with the browser default curve.

## Origins

- Menus and popovers are born from their trigger, transform origin at the real corner, including flip up and down, left and right.
- Task panel from its edge. Date picker from its field. Modal from centre with the veil faster than the panel.
- Nothing appears as a block with no origin on a daily screen.

## Press feedback

Buttons, icons, segments, menu items, tags: scale about 0.97 in about 120 ms, no layout shift. Completion checkbox may go to about 0.94. Keyboard activation exempt, no shrink when focus-visible triggers it.

## Interruptible, always

Transitions, not keyframes, for anything the user can interrupt. Open then close mid-entry must work. A new toast during the previous exit must not break. Test interruption explicitly, or state plainly that it is covered by construction and not replayed by finger.

## Toast, the satisfaction moment

- Emitted immediately at the gesture, synchronous with the click or tap. For a reversible action with undo, success shows at once and a network failure replaces it with a sober error toast. For an irreversible or financial action, a pending state shows at once and success only on confirmation (NMU-008).
- Perceptible: entry with short slide, fade and slight scale, a badge whose ring and check draw, one play, never a loop.
- Rhythm tuned by eye with the human. Too discreet reads as nothing special. Too slow taxes a daily gesture. Document the cap in a test.
- Every validation replays, even with an identical message.
- Never steals focus. Undo action preserved. Long text wraps inside the width.
- Errors stay sober: shorter entry, no badge celebration, readability first.

## Loading motion

Honest progress, see [loading.md](loading.md). No decorative shimmer on a tool seen dozens of times a day. No looping animation on a work screen. Figures react to pointer only, low intensity, empty and login screens only, never on kanban, calendar or review queue in daily use.

## Interface motion versus brand motion

Two different animals, two different rules:

- **Interface motion** serves the gesture: within 300 ms (NMU-007) for daily actions, instant for keyboard, exits faster than entries. Frequency decides, proof decides.
- **Brand motion** serves identity: a signature entrance, a breathing figure, a campaign moment. It may be slower, because it is not a daily gesture, and the brand decides its rhythm. Animation breathes, it does not agitate.
- Never shorten brand motion on the faith of a skill, and never stretch interface motion on the faith of taste. The brand rules, the skills advise: when a documented brand source exists, it wins over generic advice, and the exception is written with its cap.
- Brand motion never taxes a daily product screen: login, empty state, campaign surface, yes; kanban, calendar, review queue in daily use, no.

## Reduced motion

Priority over polish, always (NMU-039). Durations crushed, rotation stopped, toast and progress shown directly, information carried by text and counters. Accessibility and performance win every conflict with polish.
