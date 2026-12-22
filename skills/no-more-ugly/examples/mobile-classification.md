# Example: classifying modules A, B, C before coding

Anonymised worked example. A small team product: tasks, calendar, client sheets, invoicing, settings. The mistake this prevents: every module compressed onto the phone, none of them good, the human redoing the work behind the agent.

## The classification, written before code

| Module | Class | Why | Mobile promise |
|---|---|---|---|
| Tasks | A, fully mobile | Checked and validated many times a day, often one-handed | Bottom bar, creation in one tap, validate at the gesture, toast above the bar |
| Calendar | A, fully mobile | Consulted and adjusted on the move | Day view first, tap a day to see and add, counted taps |
| Client sheets | B, degraded consultation | Read before a meeting, edited at a desk | Clean read-only summary, call and directions actions, heavy editing clearly desktop |
| Invoicing | C, desktop assumed | Dense, rare, error-prone on a phone | Explicit screen: invoicing stays on desktop, with totals read-only |
| Settings | B, degraded consultation | Account and appearance on the phone, team admin at a desk | Personal settings complete, team section read-only with reason stated |

## Gestures allowed and forbidden, per level

- **A:** create, edit, validate, search, all one-handed, targets at least 44 px, real safe areas, installed web app proven. Forbidden: a desktop-only step hidden mid-flow.
- **B:** read, search, filter, light validation. Forbidden: a dense table shrunk to fit, a half-broken editor, silent disappearance of desktop features.
- **C:** explicit refusal screen, read-only summary where one exists, visible way back. Forbidden: broken desktop layout, blank screen, endless loading.

## What the delivery report states

> Classification: tasks A, calendar A, client sheets B, invoicing C, settings B. Taps to creation 2 to 1, to search 3 to 1. Desktop unchanged, fenced by the 900 px breakpoint, verified by tests and build. Lighthouse mobile on the deployed preview: performance 86, accessibility 94 (fictional figures, worked example). Not verified: real phone, human retest below.

## Prompt to try

> Classify every module of this product A, B or C with No More Ugly before writing interface code. For each module: daily gestures, one hand or two, what must work on the phone, what stays desktop and why. Where usage is unclear, STOP and ask me with a recommendation. Do not code yet.
