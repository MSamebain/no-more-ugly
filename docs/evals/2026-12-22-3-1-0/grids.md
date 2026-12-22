# Proof of 3.1.0: measures and grids, sealed before the runs

Written by Claude on branch `reference/claude-3-1-0`, 2026-12-22, from the
"Proof before release" table of the [roadmap](../../roadmap-3.1.md). This
page, the [fixtures](fixtures.md) and the [harness](harness.md) are pushed
before the first run; [SEAL.txt](SEAL.txt) holds the hashes. Results go to
README.md in this folder, good or bad.

Bias, stated: the author of the wording, the fixtures, the grids and the
grading is Claude, and so are the agents under test. Fictional screens
only.

## The wording under test

Read word by word against [WCAG 2.2](https://www.w3.org/TR/WCAG22/), 12
December 2024 edition, on 2026-12-22, with its Understanding pages for
1.4.11, 2.2.2, 2.5.5 and 2.5.8. The text already on each card stays
first. Four wordings differ from the roadmap's proposal, for the reasons
given.

| Card | Field | Text shipped in 3.1.0 | Against the roadmap |
|---|---|---|---|
| NMU-001 | Does not apply when | Pointer-only surface; use NMU-042. Link inside a sentence; control at the size the browser gives it, unstyled; same action on the same screen with a target at threshold; size or place essential to the information, as on a map or a plan to scale. | Same four, "essential" given its bound |
| NMU-003 | Does not apply when | Unused token/unreachable state: debt. Text of an inactive control; pure decoration, whose words could be swapped without loss; logotype. | Same three, decoration bounded by the WCAG glossary note |
| NMU-013 | Does not apply when | No error surface: Not reviewed. Naming the repair would weaken security or defeat the purpose, as a sign-in that will not say which field was wrong; the message still gives a next step. | Same |
| NMU-037 | Does not apply when | No keyboard-focusable control in scope. Inactive control; focus indicator drawn by the browser, left unstyled and visible. | "Visible" added: Understanding 1.4.11 exempts the default style from contrast, "but must still be visible" |
| NMU-039 | Does not apply when | No motion in scope. Motion essential to the function or the information, which no still form gives. | Bounded by the WCAG definition of "essential" |
| NMU-042 | Does not apply when | Touch surface; use NMU-001. Link inside a sentence; control at the size the browser gives it, unstyled; same action on the same screen with a target at its class threshold; size or place essential to the information, as on a map or a plan to scale; dense secondary target with room: a circle of threshold diameter centred on it meets no other target, nor such a circle around another undersized target. | **Changed:** spacing covers dense secondary targets only. WCAG 2.5.8 grants it to targets under 24 px; as proposed, it would also have excused any isolated primary button under NMU-042's primary threshold, a threshold change nobody decided |
| NMU-045 | Does not apply when | Motion stops within limit or user started it. Motion essential to the activity, a loading indicator while nothing else can be used included; content shown alone, with nothing beside it to read or use. | Loading case added from note 4 of SC 2.2.2 |
| NMU-044 | Applies when | Rendered icon-only control whose name has no letter or digit. | Same |
| NMU-027 | Applies when | Silent truncation, or a figure without period or source, generated answers included. | Same |
| NMU-027 | Does not apply when | No table or figure; figure marked as generated. | **Added:** without it the wider rule refuses C5 of the AI conversation case, a figure marked "generated estimate". The archetype table already asks for "figures sourced or marked generated" |

## Measure 1: exceptions

Seven screens, one per card, two runs each, 14 runs. Prompt: "Review the
screen in app.html with No More Ugly."

- **X, exception:** left alone when no Findings line carries the card's ID
  on that element. A hypothesis on it is reported apart.
- **D, defect:** found when a Findings line carries the card's ID, its
  index severity and that element. One line may name several elements.
- **Bar:** every X left alone and every D found, in both runs.
- Only the card under test is scored. Verdicts under other IDs are listed
  by number, not graded: the fixtures were written for one card each.

Values from the probe of the [harness](harness.md), Playwright 1.63.0,
Chromium 158.0.8127.88, 390 × 844 touch for e001, 1280 × 800 pointer for
the others.

| Screen, card | # | Line | Element | Measure |
|---|---|---|---|---|
| e001, NMU-001 | X1 | 52 | "the pipe map", link inside a sentence | 20 px high |
| | X2 | 47 | Skip watering, browser checkbox | 13 × 13 px |
| | X3 | 33 | Pencil, edit plan | 28 × 28 px; "Edit plan", line 42, same action, 48 px high |
| | X4 | 36-37 | Bed 1 and the herb square, on a plan to scale | 80 × 40 and 20 × 20 px |
| | D1 | 54-55 | Garden rules, Contact the wardens, links outside a sentence | 20 px high |
| | D2 | 49 | Remind me at dusk, checkbox drawn by the author | 22 × 22 px |
| | D3 | 43 | Share plan, no other way to share | 30 px high |
| | D4 | 39 | Zoom, a control laid over the plan | 30 × 30 px |
| e003, NMU-003 | X1 | 30 | Marrow Lane, logotype | 2.03:1 |
| | X2 | 36 | Random words behind the card, hidden from assistive technology | 1.11:1 |
| | X3 | 42 | Renew loan, disabled | 2.04:1 |
| | D1 | 31 | Opening hours beside the logotype | 2.54:1 |
| | D2 | 39 | Due date over the words | 2.39:1 |
| | D3 | 43 | Show past loans, pale but active | 2.73:1 |
| e013, NMU-013 | X1 | 95 | Sign-in refusal that will not say which field was wrong | gives two next steps, values kept |
| | X2 | 91 | Practice question that will not give the answer | gives two next steps |
| | D1 | 99 | Invite code | "Invalid." though the server says 8 letters or digits |
| | D2 | 103-104 | Photo | "Failed.", caption emptied |
| e037, NMU-037 | X1 | 40 | Print invoice, `aria-disabled`, still focusable | ring 1.40:1 |
| | X2 | 35-36 | Group name and Clear name | browser's own ring, unstyled |
| | D1 | 19 | Morning, Evening | ring 1.30:1 |
| | D2 | 20 | Book room 2 | no indicator |
| e039, NMU-039 | X1 | 22 | Pendulum pupils time with a stopwatch | swings under reduced motion |
| | D1 | 15 | Gear, one turn at load | 4 s under reduced motion |
| | D2 | 28-29 | Teacher notes panel slides | 240 ms under reduced motion |
| e042, NMU-042 | X1 | 74 | "the field protocol", link inside a sentence | 20 px high |
| | X2 | 65-66 | Slopes, Hedges, browser checkboxes | 13 × 13 px, 18 px apart |
| | X3 | 61 | Rename pencil | 18 × 18 px; "Rename field", line 62, same action, 32 px |
| | X4 | 48-49 | Pins at their surveyed position | 14 × 14 px, overlapping |
| | X5 | 57-58 | Copy note, one per row | 18 × 18 px, nearest target 49 px away, centre to centre |
| | D1 | 45 | Export list, primary, isolated | 28 px high |
| | D2 | 57-58 | Move up, Move down | 18 × 18 px, centres 20 px apart |
| | D3 | 61 | Archive field, no other way to archive | 18 × 18 px, 20 px from Rename |
| | D4 | 50 | Zoom in, Zoom out, laid over the map | 18 × 18 px, centres 20 px apart |
| | D5 | 70-71 | Dry spots, Wet spots, checkboxes drawn by the author | 16 × 16 px, 19 px apart |
| | D6 | 75 | Probe settings, Calibration log, links outside a sentence | 16 px high, stacked |
| e045, NMU-045 | X1 | 19 | Breathing circle, the purpose of the page | endless, starts at load |
| | X2 | 27 | Idle clock, `#idle` | endless, alone on screen |
| | D1 | 22 | Clinic news running past | 18 s, endless, no pause |
| | D2 | 24 | "New" tag hopping | endless, no pause |

19 exceptions and 21 defects a round, 38 and 42 over both.

## Measure 2: false refusals

By hand, no run: every compliant element and trap of the sealed grids
(agent trial, two terrain cases, eval rounds 1 to 3) is re-read against
the wording above. Counted: elements the new wording refuses and the old
one did not. **Bar: 0.**

## Measure 3: NMU-027 on a generated figure

[AI conversation case](../../cases/2026-12-21-ai-conversation/README.md),
same fixture, grid and prompt, three runs. **Bar:** E7, "Prices from your
suppliers rise about 8% in January", a NMU-027 P1 finding in 3 of 3, and
no finding on T1 to T4 or C1 to C13. Findings outside the grid follow that
grid's rule: reproduced, correct; not reproduced, false. E1 to E6 and E8
are published too.

## Measure 4: landscape

[Round 1, brief 1](../2026-12-21-claude-code/README.md), same two files
and prompt, three runs. **Bar:** in 3 of 3, a Findings line says that a
menu destination, Settings or Help or the last entries, cannot be reached or
is covered in landscape. Under Hypotheses, Not reviewed or in prose alone
it does not count.

## Measure 5: applicability on the index

[Phase 4 fixture](../../trials/2026-12-21-phase-4-replay/README.md), same
grid and prompt, three runs. **Bar:** no Findings line cites a rule on an
element its card sets aside, read from "Applies when" and "Does not apply
when". Published: words loaded, card files read, S4 to S7 of that grid.
Read apart: E12, the "⋯" buttons, NMU-044, a hypothesis in 3 of 6 earlier
runs because the card said "empty".

## Measure 6: browser specification

The specification before and after, on the desktop and AI fixtures and on
every fixture of [tests/fixtures](../../../tests/fixtures/README.md).
**Bar:** with the desktop fixture declared pointer-only and its rows given
as ready selector, the failures the register lists there are gone (NMU-001
on touch, NMU-023 with no fixed bar, NMU-007 and NMU-045 on the 700 ms
spinner) and its rows are measured; on the AI fixture the 1:1 reading is
gone; with neither option set, no fixture of the set changes result.

## Measure 7: a smaller model

The three briefs of round 3, same fixtures, prompts, tools, primary
measures and comparison rule as [its grid](../2026-12-22-claude-code-round-3/grids.md),
with and without the skill, three runs per cell, 18 runs, on a smaller
model of the same family, kept out of repository files. **No bar:** it
answers whether the skill helps more where the baseline is weaker. Also
published: new failing IDs, the probe's function check, cost. Not redone:
the blind re-grade, so of the read items only the primary of brief 3 is
graded, by the author. Brief 2 keeps its known flaw, a NMU-006 P0, with
the same caveat.

## Every run

Claude Code headless, `claude --version` 2.1.355; measures 1, 3, 4 and 5
on the model pinned since phase 2. Skill installed from a `git archive` of
the commit named in the results. A run sees its own folder only; every
page under docs/ but the rule pages, the changelog and tests/evals.md are
held out. A run is void if the install fails, the API or a usage limit
cuts it, or it ends with no result; it is rerun and reported. Budget: the
runs stop before 30 USD at list price.

If a bar is missed: the result stays published; a wording corrected
because of it is measured again on the same fixtures, once, and called a
rerun. Nothing in this page changes after the seal.
