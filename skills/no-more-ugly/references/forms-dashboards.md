# Forms and dense dashboards

Forms and dense dashboards are where daily product UI and UX is won or lost:
labels, repairable errors, validation at the right moment, natural input
with confirmation, tables that sort, filter and paginate honestly, numbers
aligned, empty and loading states, accessibility that survives a screen
reader. Same gate: below the threshold, remake, do not decorate.

## Labels and fields

- Every field has a visible label, programmatically associated. Placeholder
  is never the label. Help text states format before the error, not after.
- Touch inputs meeting 16 px (NMU-004) on iOS, anti-zoom, on every form, login
  included. Desktop fields keep a readable size and a target height of at
  least 32 px (NMU-042), NMU-001 where touch is expected.
- Correct input type, autocomplete attribute and keyboard per field: email,
  telephone, numeric, date. Autocomplete is a feature, disabling it needs a
  written reason.
- Required and optional are stated in words, not colour alone. One column
  by default; two columns only where the pairing is obvious and tab order
  still reads naturally.
- Long forms are grouped, progress stated when split in steps, draft
  preserved on navigation, abandonment confirmed, never silent.

## Errors that can be repaired

- Error next to the field, in words, associated for assistive technology,
  never colour alone, never a toast as the only trace.
- The message says what is wrong and how to fix it, keeps the typed value,
  and moves focus predictably on submit: first error focused or summarised
  with links to each field.
- Validation timing: on submit first, then per field as the user repairs.
  Never validate a field the user has not finished, never punish typing.
  Server errors map back to fields where the server names them; a global
  error states what was kept and what to do next.
- Invalid input is refused with a warning, never silently clamped, rounded
  or reinterpreted. Ambiguous input is shown ambiguous, exact match wins
  over close homonyms.

## Natural input, confirmed before it acts

- Free-text entry that parses dates, people, projects or amounts shows what
  it understood, cleaned title, matched entity, parsed date, before it
  creates anything. The confirmation is editable, line by line, in bulk
  entry too.
- Partial names and typos may match, visibly: the correction is shown, a
  close ambiguity is presented as a choice, never silently chosen.
- Past dates refused with explanation where the product forbids them;
  a date without a year that has passed rolls to the next year only when
  that rule is stated in the interface.
- Double submission guarded, retry idempotent where the action allows it,
  creation never replayed blindly after a transient failure.
- Out of scope: what a form sends when its script fails, method and URL
  included, belongs to a security review; write it under Not reviewed.

## Tables, dense and honest

- Sort with visible direction, filter with active count and one clear
  action, pagination or virtualisation with the total stated: showing X
  of Y. Silent truncation is refused.
- Numbers right-aligned, tabular figures, decimal alignment, one unit per
  column, totals separated from rows, negative values readable without
  colour alone.
- Density is chosen and remembered; rows stay legible at 200% zoom and in
  dark mode measured separately. Sticky header and first column where the
  table scrolls, scroll affordance visible.
- Row and bulk actions: count stated before destructive action, keyboard
  reachable, hover never the only path. See [desktop.md](desktop.md).
- Empty table: clear action, and a different message when filters caused
  the emptiness, with the clear-filters action. Loading keeps the table
  frame, reserved space, no layout jump. Error keeps the last good data
  visible where possible and says so.

## Dashboards

- The first screen answers the daily question before secondary data loads;
  details and comments on demand, request count reported.
- Every figure states its period, source and freshness. A number without a
  period is decoration. No superlative, no invented figure, estimation
  marked as estimation.
- Charts: axis labelled, values reachable without hover, colour never the
  only series distinction, table alternative for screen readers, empty and
  partial data stated, not smoothed over.
- Thresholds and alerts use semantic colours, preserved from the accent.
  Overload, overdue and error read at a glance and in words.

## Accessibility, forms and tables

- Tab order follows reading order; one tab stop per composite widget, arrow
  keys inside. Focus visible meeting 3:1 (NMU-037), returned to the trigger on
  close.
- Table headers associated with cells, caption or accessible name stating
  what the table shows, sort state announced.
- Errors, success and loading announced politely, toast never steals focus.
  Reduced motion respected, zoom 200% without horizontal scroll for forms.
- Test data fictional and worst realistic: long names, accents, empty
  fields, huge counters, dates at boundaries. Never real names.

## Retest, forms and dashboards

Submit empty, submit wrong, repair field by field, keyboard only, screen
reader pass where available or marked not verified, bulk entry with one
ambiguous line, table filtered to empty, sorted, paginated, bulk action
counted before it runs. Report measures, not impressions.

## Named failures, refused on sight

- **Buried action:** the daily action hidden in a menu, a hover, or below a decorative header. Count taps or clicks to it; density is useful items visible without scrolling, before and after, same state.
- **Unscannable table:** no sort direction, silent truncation, totals unstated, numbers unaligned. A table that cannot be scanned is a picture of data.
- **False metric:** figure without period, source or freshness, or a total that changes meaning between screens. Refuse the figure, not just its styling.
- **Hero in an internal tool:** marketing composition on a daily work screen. Density sized for the work, decoration after proof.
