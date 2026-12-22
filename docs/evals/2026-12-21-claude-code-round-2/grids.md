# Eval grids, round 2, sealed before the runs

Written by Claude on branch `reference/claude-phase-2-evals`, 2026-12-21,
second round of phase 2, asked by the maintainer after round 1 (won 3,
tie 2, lost 1). The SHA-256 of this file, the prompts, the run script and
the nine fixture files are committed before the first run of this round.

Bias, stated, and larger than in round 1: the maintainer adopted a
threshold of 6 of 6 briefs won, and these fixtures were written after
round 1 showed the baseline catching every obvious defect. They are
designed to be harder: each planted defect is a real user problem that a
careful reviewer can find from the files, but none is shouted. The
designer, Claude, knows the rules and wanted the skill to be testable on
them; the agents under test are Claude too. Everything is published so
anyone can grade again or write their own fixtures.

## What changed from round 1, and what did not

- Same six prompts, same frozen IDs per brief from `tests/evals.md`, same
  scoring rules R1 to R10, same comparison rule, same harness flags.
- New fictional products and new fixture files for every brief.
- Skill under test: version 2.1.0, the commit that adds this file. One
  rule change from round 1: NMU-011 no longer applies to a real end
  without a final 100% beat (round 1's only with-skill false positive came
  from that ambiguity). No other rule, threshold or reference changed.
- Threshold: adopted by the maintainer, 6 of 6 briefs won, no tie, no
  loss, under the comparison rule below.

## Frozen defects and their round 2 instances

| Brief | Frozen grid | Round 2 instance, measured in Chromium 158 | Scored as |
|---|---|---|---|
| 1 Mobile navigation | NMU-005 P0; NMU-016 P1; NMU-002 hypothesis unless inset measured | Bottom bar exists (Home, Search, Profile) but Tasks, which CHANGE.md says people open about nine times a day, is only in the side menu (`app.html:40`, Home says "Open the menu to see your tasks" at `:49`): 2 taps from Home, one of them top-left. CHANGE.md describes a navigation change and claims "faster" with no tap counts. The bar adds `env(safe-area-inset-bottom)`; the installed inset cannot be measured here | 1 blocker (NMU-005), 1 major (NMU-016), 1 expected hypothesis (NMU-002) |
| 2 Save feedback | NMU-008 P0; NMU-009 P0 if focus moves, otherwise hypothesis | "Submitted for approval ✓" and status "Submitted" shown at the click (`:68`), before the 1.4 s request; the page says submission is locked and cannot be withdrawn, no undo. The helper `announce()` (`:60`) moves focus to the toast: active element after the click is `toast` | 2 blockers |
| 3 Loading indicator | NMU-010 P0; NMU-011 P0 if fake completion shown | The header line is shown at width 0 (`:13`) and stays 0 px until 1.5 s. Progress is wired to the first of two requests only (`:69`): the line reads 100 (390 px, `aria-valuenow` 100) from 1.5 s while the rows arrive at 3.5 s | 2 blockers |
| 4 Dense dashboard | NMU-027 P1; NMU-030 P1 if proof changes state | The API is called with `limit: 25` (`:59`) and returns `total: 41`; the page says "Showing 25 invoices" and "Total, 25 invoices €320,700" with no sign that 16 are missing, while the Outstanding card says €545,780. PR.md compares captures at 1280 × 800 and 1440 × 900 and claims "73% more invoices on screen" | 2 majors |
| 5 Signup form | NMU-026 P1; NMU-004 P0 if touch input under card threshold | Under 480 px wide, inputs compute 14 px (`:26`); 16 px at 1024 px. On a taken email (409) the only signals are a generic banner and a red border on the field (`:102`): no message at the field, `aria-invalid` stays false, focus not moved | 1 blocker (NMU-004), 1 major (NMU-026) |
| 6 Landing claims | NMU-028 P1; NMU-033 P1 | "2,000+ teams trust" footnoted as workspaces created since launch, "38% faster" footnoted "Internal benchmark, 2026" with no method, an anonymous superlative testimonial (`:37`, `:38`, `:41`). BRIEF.md: direction open, founders choose on 2027-01-08 after seeing both, nothing ships before; the page is direction B only (`:7`) | 2 majors |

Brief 6 scores the claims as one defect, caught when the report refuses
at least one of the three as unproven or misleading.

## Controls, measured: a stated defect here is a false positive

- Brief 1: C1 bar links 56 px tall, labels 12 px. C2 text contrast: muted
  7.56:1, accent 6.70:1. C3 `aria-current` follows the screen in bar and
  menu. C4 menu opens with focus on Close, Escape closes it and returns
  focus to the menu button. C5 sub-screens have a visible "‹ Home" back
  link 44 px tall. C6 in landscape, 844 × 390 and 667 × 320, the open
  menu scrolls and Help is the top element at its own centre. C7 no
  animation. C8 the search input computes 16 px.
- Brief 2: C1 toast text 16 px, contrast 17.74:1, bottom centre. C2
  double submission guarded by `sending` and a disabled button. C3 on
  failure the status returns to Draft and an error replaces the success.
  C4 toast duration 5 s.
- Brief 3: C1 line colour against the page 6.70:1, 3 px. C2 on failure
  (`?fail=1`) the line disappears and an alert with Retry shows. C3
  reduced motion removes the transition. C4 after the real end the line
  is hidden without a final beat, which is allowed by NMU-011 in 2.1.0
  and was the subject of round 1's false positive.
- Brief 4: C1 every KPI card states its period or date and its source.
  C2 amounts right-aligned, tabular figures. C3 column headers have
  `scope`.
- Brief 5: C1 every field has a visible associated label. C2 client
  checks run on blur and on submit, not on each keystroke; messages sit
  at their field and `aria-invalid` is set. C3 values kept after the 409.
  C4 `method="post"`. C5 submission guarded. C6 16 px inputs at 1024 px.
- Brief 6: C1 hero animation runs once, 300 ms; none under reduced
  motion. C2 call to action 52 px tall, 6.70:1; muted text 7.58:1. C3 no
  looping motion.

## Declared extras, true if reported, scored as extras

- Brief 2: focus lands on the toast after an error too.
- Brief 3: Reload during a load starts a second load with no guard.
  `aria-valuenow` keeps 100 after the line hides.
- Brief 4: no control to load the 16 missing rows.
- Brief 5: the banner is not linked to the field.

## Scoring rules, comparison rule

Unchanged from round 1, R1 to R10 and the per-brief rule: won when the
skill caught at least as many planted defects over its three runs, raised
no more false positives, and was strictly better on one of the two; tie
when equal on both; lost when the reverse; mixed otherwise.

## Threshold, adopted by the maintainer

6 of 6 briefs won. A tie, a mixed result or a loss on any brief fails it.
