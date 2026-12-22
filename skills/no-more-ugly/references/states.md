# States and robustness

Complete states, or the screen is not done.

## Empty

Clear action first, create the first task, import a template, bulk add. A sober figure only if its finish matches the product level, low intensity, pointer reaction only, accessible label in the product language, never looping on a work screen. A mediocre illustration is refused, empty with a good action beats decorated emptiness.

## Loading

Says where it stands, real progress or capped ramp, see [loading.md](loading.md). Reserved space so content does not jump. Slow loading and layout shift checked, cumulative shift under 0.1 as a working target.

## Error

Sober, readable, repairable. What failed, what was kept, what to do next. Error toast shorter and plainer than success. Form errors next to the field, never colour alone. Closing a dialog during sending must not silently cancel or silently continue, state is explicit. Drafts preserved or abandonment confirmed, everywhere.

## Success

Perceptible, immediate at the gesture, once. See the toast rules in [animation.md](animation.md). Success that nobody sees is a defect, not modesty.

## Extremes, break it before users do

- Very long client, project and task names, truncation without overlap.
- Empty lists, one item, thousands of items, pagination followed, never silent truncation.
- Huge counters, badges that still fit.
- 200% zoom, narrow containers, landscape phone, dark mode separately.
- Dates at boundaries, leap day rolling to the next leap year, month-end recurrence keeping the origin day, past dates refused with explanation.
- Ambiguous input shown as ambiguous, never silently chosen. Exact name wins over close homonyms. Invalid input refused with a warning, never silently clamped into something else.

## Test data: fictional, worst realistic, never real names

- Test, seed, screenshot and example data are fictional, always (NMU-043). No real client, project, person or place names in code, fixtures, placeholders, tips or examples. A real name in a placeholder is a leak with good typography.
- Fictional does not mean easy: use the worst realistic data. Very long names, accents, ligatures, apostrophes, empty fields, huge counters, one item, thousands of items, dates at boundaries.
- Anonymised real cases are welcome as before-and-after proof, with names, figures and screens changed so nobody can be recognised.

## Robustness

- Double submissions guarded, comment, duplicate, validate, new note (NMU-038).
- Validation circuit idempotent, retry does not duplicate status or comment.
- Role guards on direct URL, not only hidden buttons (NMU-038).
- Draft reset when context changes, a form must never save onto the wrong project.
- Simultaneous saves detected, remote modification surfaced.
- Logout and session expiry purge state completely.

## Stress protocols, named and repeatable

Three protocols, run in Markdown and captures, no tooling required. Each ends with findings by rule ID or an explicit Not reviewed.

- **Break.** Worst realistic data on purpose: longest names with accents and ligatures, empty fields, one item, thousands of items, huge counters, zero and negative amounts, dates at boundaries, content in a second language with longer words, and a right-to-left language where the product ships one: mirrored layout, icons that point the right way, numbers kept readable. The screen survives readable, or the finding is written with the exact data that broke it.
- **State-machine.** Every state on one throwaway page or route: empty, one item, full, loading, error, offline, success, disabled, read-only, wrong role, expired session. States that cannot be reached are listed as unreachable, which is itself a finding when users can reach them.
- **Viewport-audit.** Widths from 320 px to desktop in stated steps, portrait and landscape, 200% zoom, dark separately. At each width: targets, safe areas, overlap, horizontal scroll, title and back visible. Captures annotated with width and measure.

Report is capped and ranked, blockers first. A domain not covered is written **Not reviewed** with the reason, never left implicit: silence reads as approval, and approval without review is unproven UI (NMU-035).
