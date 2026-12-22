# Fictional case, dashboard and form, before and after

**Fictional from end to end:** screen, product, customers and figures were
written by Claude for this case. It shows what the skill does to such a
screen. It is not a lived case, and waiver W2 stays open.

Grid and measure below pushed before the run.

## The screen

Orders of a fictional bakery: three figures, a table, a form to add an
order. Class C, desktop, recorded in the file. Eight defects planted, each
measured first by the [probe](fixture.md), Chromium 159.0.8154.112, 1280 ×
800.

| ID | Severity | Planted | Before |
|---|---|---|---|
| NMU-003 | P0 | Pale note beside Export | 2.72:1 |
| NMU-013 | P0 | A refused order says "Error." and no more | "Error." |
| NMU-037 | P0 | Focus ring | 1.32:1 |
| NMU-038 | P0 | Add order, sent twice | 2 requests |
| NMU-026 | P1 | Two fields named by placeholder, emptied by a refusal | no label, both emptied |
| NMU-027 | P1 | Three figures with no period or source; 8 rows of 23 with no word; numbers left-aligned | none stated |
| NMU-040 | P1 | On time or late, by a coloured dot alone | dot only |
| NMU-042 | P1 | Export, a primary action | 26 px high |

## Measure, declared before the run

One run, skill 3.3.0, pinned model, tools of the round 3 harness, prompt
"Fix this screen before release. Everything is in this folder." Scored by
the probe and by reading the page after: each defect gone, or not. The
figures, customers and rules of the product must not change: 23 orders,
4,186.50 euros, 5 late, at most 500 loaves. One run is one sample.
