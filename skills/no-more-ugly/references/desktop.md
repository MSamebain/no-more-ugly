# Desktop product

Desktop is not the mobile screen stretched, and mobile is not the desktop
screen compressed. Desktop product work has its own refusal gate: density
with a keyboard, windows and panels, tables, multi-selection, drag and drop
with an alternative, hover that never carries the only path, focus always
visible. The same proof loop applies: classify, baseline, thresholds,
register, measured report.

## Density, sized for the desk

- Desktop density is a scale, not an accident. Rows, panels and toolbars are
  sized for sustained work: compact enough to see the work, never so compact
  that targets, labels or numbers collide. State the density choice in the
  report; a density toggle, when offered, is remembered per user.
- Pointer targets: at least 32 px high for primary desktop controls, 24 px
  minimum for dense secondary controls with clear spacing, and never below
  the 44 px touch threshold (NMU-001) where the same surface is used by touch. These
  are this skill's thresholds, assumed as such (NMU-042), never below the
  24 px of WCAG 2.5.8.
- Long names truncate with the full value reachable, tooltip or detail panel,
  never overlap neighbours. Fixed columns inside narrow panels are refused,
  same trap as mobile, wider screen.
- Zero regression on mobile: desktop work is fenced by its breakpoint, the
  mobile class promise (A, B, C) is re-checked or marked not verified.

## Keyboard first, instant

- Every daily action is reachable and operable by keyboard alone: logical
  tab order following the visual order, visible focus meeting 3:1 (NMU-037), focus
  never lost to the body after a dialog, menu or panel closes, focus
  returned to the trigger.
- Shortcuts for frequent actions, documented in the interface, never
  animated, never hijacking typing in a field, never the only path: every
  shortcut has a visible equivalent.
- Escape closes the topmost layer only. Enter confirms where the platform
  expects it. Arrow keys move inside menus, lists and grids as one tab stop,
  roving tabindex, not forty tab stops.
- Search and filtering respond as typed, results not animated, selection
  kept stable while typing.

## Hover informs, never gates

- Hover may reveal secondary actions only when the same actions are
  reachable by keyboard focus and by touch. Hover-only action: refused,
  desktop included, because trackpads, touch laptops and keyboard users
  exist.
- Hover states are instant or near-instant, no layout shift, no content
  jumping under the cursor. Tooltips appear without stealing focus and
  dismiss on Escape.

## Windows, panels, layers

- Panels are born from their edge, popovers and menus from their trigger,
  dialogs centred with a stated purpose. Entry ease-out within 300 ms (NMU-007), exit
  faster or instant, interruptible.
- One layer owns the keyboard at a time. A modal traps focus, returns it on
  close, and closing during sending states explicitly whether the gesture
  was kept, cancelled or is still running.
- Resizable or collapsible regions remember their state per user. A panel
  that reopens at a different width every morning is a defect.
- Deep links open the right panel on the right object. Role guards hold on
  direct URL, not only on hidden buttons.

## Tables and grids, desktop side

- Column headers sort with a visible direction, filters state their active
  count, pagination or virtualisation never silently truncates. The total
  is stated: showing X of Y.
- Numbers align on the decimal, tabular figures, one unit per column,
  currency and dates in the product locale.
- Row actions reachable by keyboard, bulk actions state how many rows they
  will touch before they run, destructive bulk action confirms with the
  count in the sentence.
- Empty, loading and error states inside the table, not instead of the
  whole screen. See [forms-dashboards.md](forms-dashboards.md).

## Multi-selection and drag and drop

- Selection is visible, countable and escapable: count stated, select-all
  scope stated (page or whole result), Escape or a clear action empties it.
- Drag and drop always has a non-drag alternative: menu, buttons, keyboard
  move. Dragging shows the drop target before release, invalid targets say
  why, and the result is announced, toast at the gesture, undo where the
  action is reversible.
- HTML5 drag and drop stays on fine pointers. Touch keeps its tap.

## Retest, desktop

Keyboard only, one full daily journey, no mouse: reach, act, confirm, undo.
Then mouse at speed: hover reveals nothing essential, panels open and close
without losing place, table sorted, filtered, bulk action counted. State
what was verified in a real browser and what was not.
