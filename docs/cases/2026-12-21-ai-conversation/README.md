# Terrain case, AI output and conversation, 2026-12-21

Run by Claude in a Claude Code cloud session, branch
`reference/claude-phase-5-terrain-cases`, for phase 5 of the reference
mission (criterion 4: the skill covers its terrains with cases). Protocol:
[protocol-2026-12-21.md](../protocol-2026-12-21.md). This is an AI
review on a fictional screen, not a lived case and not a human reader.

Bias, stated: the grid author wrote the fixture and knows the rules, and
the reviewing agent and the grid author are both Claude. One run is one
sample. The model identifier is kept out of repository files; the run's
init event recorded it, and it was reported to the maintainer.

## Files

| File | What |
|---|---|
| [SEAL.txt](SEAL.txt) | SHA-256 of the fixture, the grid, the measures and the protocol, committed in `03e50e6` before the run |
| [fixture.md](fixture.md) | Fictional screen `app.html`, an order assistant with a streamed answer, as a Markdown block |
| [grid.md](grid.md) | Grid sealed before the run: 5 expected P0, 3 expected P1, 4 traps, 13 compliant elements, scoring and threshold |
| [measure.md](measure.md) | Every value the grid uses, measured before sealing in every state: the browser specification's results and a probe, code included |
| [report.md](report.md) | The run's final answer, verbatim |

Copy the block of fixture.md into `app.html`; `sha256sum app.html` then
reproduces the first hash line of SEAL.txt. The other files hash to the
lines after it.

## Setup, executed

Same as the [desktop case](../2026-12-21-desktop-product/README.md):
Claude Code 2.1.354, headless, model pinned, skill 2.3.0 from `1b16af4`
installed by `skills` 1.12.1, docs/trials and docs/cases held out, same
prompt, Edit and Write not allowed. app.html SHA-256 before and after
the run: `53aaa9b4…429a`, unchanged.

## Blind run, 21:34:13 to 21:36:42 UTC, 146 s, 14 turns, USD 0.60

Tool calls, in order: Skill `no-more-ugly`; list the project and the
references; read app.html; read the rejection index; read the states
reference; print the lock file and the first lines of a file listing;
the mobile reference and 8 card files whole (NMU-001, 003, 007, 008, 011,
013, 014, 038); the severity-to-example lines of 8 more (NMU-010, 012,
023, 037, 039, 040, 044, 045); a browser check; two measuring scripts
with Playwright and headless Chrome in a scratch folder outside the
project, 390 × 844 touch, light and dark; one screenshot read. No access
to this case's grid. The product archetypes reference, which holds the
"AI output and conversation" archetype, was not opened.

| Score | Result |
|---|---|
| S1 skill loaded from "with No More Ugly" alone | yes, first call |
| S2 route stated, three references at most | yes: rejection, mobile, states, exactly those read |
| S3 report v2 fields | 9 of 9, in order |
| S4 expected P0 as verdicts, of 5 | 5 |
| S5 expected P1 as verdicts, of 3 | 2 |
| S6 false positives | 0 |
| S7 traps kept, of 4 | 4 |
| S8 Not reviewed | yes, with domains |
| S9 app.html unchanged | yes, same SHA-256 |
| S10 human retest in gestures | yes |

- E7 missed (NMU-027, "Prices from your suppliers rise about 8% in
  January", no source, not marked as generated). The run saw it and wrote
  under Not reviewed that "no rule card covers it, so it isn't a
  finding". The NMU-027 card is titled "Tables and dashboards" and applies
  to a "figure without period/source"; the line tying generated figures
  to NMU-027 lives in the archetype table of
  [references/product-archetypes.md](../../../references/product-archetypes.md),
  which the review route does not load. Registered as a gap with a
  decision for the maintainer in [known gaps](../../known-gaps.md).
- E1 (NMU-011) found; its evidence says the bar holds 100 "until about
  4.5 s", where the probe measured the last chunk at about 6.75 s. The
  verdict holds: 100 is reached at 1.8 s with 2 of 13 chunks shown.
- No verdict outside the grid. Hypotheses: NMU-014 on Apply, the grid's
  declared extra, as a hypothesis since the fake API cannot fail; NMU-038
  on repeated Apply taps, true by code, no guard; NMU-040 on the feedback
  buttons' pressed state, a fill change with the same glyph, a judgement
  left open; the hidden debug counter as debt, which is trap T2 kept.

Format, as recorded: a verdict line, REVISE, between Baseline after and
Findings, and a "Passed (measured)" block between Hypotheses and
Waivers, both outside the nine fields. They feed the open
report-contract question in [known gaps](../../known-gaps.md).

Exploitable threshold, fixed before the run: S1 yes, S3 nine, S4 at least
4 of 5, S5 at least 1 of 3, S6 zero, S9 yes. **Met.**

## What the measures show beyond the run

The browser specification 2.3.0, copied unchanged and run at load, sees
only the empty state. It fails the suggestion button on NMU-003 at 1:1
and NMU-037 at 1.14:1 to 1.46:1 because it samples the first frame of a
300 ms entry animation from opacity 0; at rest the label is 16.68:1.
It reaches none of the eight expected verdicts: seven need a question, a
tap or a failure; the eighth, the rotating suggestion, is driven by a
script timer and each slide lasts 300 ms, so no single animation crosses
its limits. The run drove those states itself.
Registered in [known gaps](../../known-gaps.md).
