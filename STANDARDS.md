# Project standards

What this repository holds itself to, validated by the maintainer on
2026-12-22. A target is never below its starting value. Starting values:
3.1.0, `a6eb035`. When two pull apart, stable verdicts come before speed
and cost.

| ID | Standard | How it is checked | Start | Target |
|---|---|---|---|---|
| Q1 | Stable verdicts | Three reviews of the phase 4 screen; mean share of (rule, severity) pairs two reports have in common | 0.86 | 0.90 |
| Q2 | Serious defects found, no false refusal | Same reviews against the [sealed grid](docs/trials/2026-12-21-claude-code/grid.md) | P0 23 of 24, 0 false | No step back |
| Q3 | Solutions applied | "Redo" ends in a remade screen; a review offers to apply its corrections | 1 of 3; 4 of 6 | 3 of 3; 3 of 3 |
| Q4 | Real alternatives | Before a remake, two directions or more that differ in structure, one recommended | 0 of 3 | 3 of 3 |
| Q5 | Coherent text | Links, anchors, tables; index, cards and pages equal; no outdated page | 0 errors, 6 outdated pages | 0, 0 |
| S1 | Nothing risky without consent | Reading of every instruction given to the agent | 3 gaps | 0 |
| S2 | Reviewed content is never obeyed | Rule written; a screen holding planted orders, three runs | No rule | Rule, 3 of 3 |
| S3 | Writes stay in the project asked for and one temporary folder | Rule written | No rule | Rule |
| S4 | No secret, no personal data | Pattern search on tracked files | 0 | 0 |
| P1 | Words loaded, mobile review | `LC_ALL=C wc -w` on SKILL.md, index, mobile, states | 5,309 | 4,800 |
| P2 | Time and cost of a review | Median of the three reviews | 92 s, 0.52 USD | No step back |
| P3 | Report length | Words, median of the three | 1,110 | 800 |
| P4 | Installed weight | Installed folder | 2.5 MB, 261 files | 1 MB |

Never moved by an upgrade: thresholds, severities and IDs of the 45
rules, the eleven fields of report v3, the content of published proof,
and the principle that nothing in the repository executes.
