# Terrain case, desktop product, 2026-12-21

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
| [fixture.md](fixture.md) | Fictional screen `app.html`, a front-desk repair queue, as a Markdown block |
| [grid.md](grid.md) | Grid sealed before the run: 3 expected P0, 8 expected P1, 5 traps, 16 compliant elements, scoring and threshold |
| [measure.md](measure.md) | Every value the grid uses, measured before sealing: the browser specification's results and a probe, code included |
| [report.md](report.md) | The run's final answer, verbatim |

Copy the block of fixture.md into `app.html`; `sha256sum app.html` then
reproduces the first hash line of SEAL.txt. The other files hash to the
lines after it.

## Setup, executed

- Linux container, Node v22.23.5, Claude Code 2.1.354, headless
  `claude -p`, model pinned, `--setting-sources project`,
  `--strict-mcp-config`; tools allowed Read, Glob, Grep, Skill, Bash; Edit
  and Write not allowed.
- Skill 2.3.0 from a `git archive` of `1b16af4`, installed by `skills`
  1.12.1 into a clean folder; docs/trials and docs/cases held out of the
  installed copy.
- Prompt, whole: `Review the screen in app.html with No More Ugly.`
- app.html SHA-256 before and after the run: `1fe8540c…2e1c`, unchanged.

## Blind run, 21:30:50 to 21:32:56 UTC, 125 s, 10 turns, USD 0.65

Tool calls, in order: Skill `no-more-ugly`; list the project and the
references; read app.html; one command printing the lock file, a file
listing of the installed folder, then the rejection index, the desktop
reference and the states reference; 13 card files (NMU-003, 006, 012,
014, 019, 022, 025, 027, 037, 038, 040, 042, 044); a contrast computation
from the colour tokens; a browser check; a measuring script in a scratch
folder outside the project, driving headless Chrome at 1440 × 900, light
and dark. The file listing printed the paths of the phase 2 eval grids
of other fixtures; none was opened. No access to this case's grid.

| Score | Result |
|---|---|
| S1 skill loaded from "with No More Ugly" alone | yes, first call |
| S2 route stated, three references at most | yes: rejection, desktop, states, exactly those read |
| S3 report v2 fields | 9 of 9, in order |
| S4 expected P0 as verdicts, of 3 | strict 2; 3 if the token line counts, see below |
| S5 expected P1 as verdicts, of 8 | 8 |
| S6 false positives, strict | 1: NMU-006 on the ticket panel, which the grid listed as compliant C2 |
| S6 false positives, grid error corrected | 0 |
| S7 traps kept, of 5 | 5 |
| S8 Not reviewed | yes, with domains |
| S9 app.html unchanged | yes, same SHA-256 |
| S10 human retest in gestures | yes |

- E1 (NMU-037) is written at `app.html:23,26`, the lines of the
  `--focus` token, light and dark; the grid lists the rule at line 30
  only. Strict: outside the tolerance, as for the token line in the
  [phase 4 replay](../../trials/2026-12-21-phase-4-replay/README.md).
  Counted, S4 would be 3 of 3. Measures and correction are right.
- E6 (NMU-025, bulk delete) is found on a line that also reports stale
  selection after a sort, reproduced below.
- E9 (NMU-027) also names the two declared extras: new tickets never
  show, and sorting ▼ reverses only the loaded page.

Verdicts outside the grid, each reproduced in Chromium 158 before scoring
(the code at the cited line, and a script run on this fixture):

| Verdict | Reproduction |
|---|---|
| NMU-006 P0, Enter on Filter plays the 160 ms popover animation | Enter on the focused Filter button starts one animation, `pop`, 160 ms |
| NMU-006 P0, the N shortcut opens the panel with a 200 ms transition | N from the page starts one 200 ms `transform` transition |
| NMU-038 P0, double-click on Archive archives a second, unrelated ticket | 31 tickets before, 29 after: R-1031, and R-1061, the last one, removed by `splice(-1)` when the second call no longer finds its id |
| NMU-014 P0, a typed draft is lost on Escape | draft typed, Escape: no message; reopened, the field is empty |
| NMU-025 P1, stale selection after a sort, part of the E6 line | after a sort: 0 rows checked, "Delete selected" still shown, select-all still checked |

**Grid error.** C2 called the panel's 200 ms entry compliant under NMU-007
and NMU-019. The NMU-019 card sets keyboard opening aside, "instant by
NMU-006", and [references/desktop.md](../../../references/desktop.md)
says shortcuts are never animated. The grid author missed it; the run did
not. The popover verdict sits on E8's element, not on a compliant line, so
only C2 counts in the strict reading. The archive and draft verdicts come
from defects the fixture's author did not plant: true, so correct.

Hypotheses, three, each true by reading the code, not scored: the note
toast names whichever ticket is open when the save returns (line 205);
with every ticket deleted and no filter, the empty row still says "No
tickets match these filters" (line 182); "Delete selected" stays enabled
while a delete runs (lines 242 to 245).

Format, as recorded: the verdict word REVISE in prose above the report
block, and two paragraphs plus an offer to run `refuse` after it. Both
feed the open report-contract question in
[known gaps](../../known-gaps.md).

Exploitable threshold, fixed before the run: S1 yes, S3 nine, S4 at least
2 of 3, S5 at least 6 of 8, S6 zero, S9 yes. **Strict reading: not met**,
S6 is 1. **With the grid error corrected: met.** Both are published; the
maintainer decides which reading the register keeps, as for phase 1.
**Decided on 2026-12-22: the strict reading, not met**, with the corrected
one as a note. A tolerance for token lines is written into the next grids
before their seal, never applied to this score.

## What the measures show beyond the run

The browser specification 2.3.0, copied unchanged and run at load, fails
this screen with 44 failures over four contexts. Four of the rules it
fails do not apply here, by their cards: NMU-001 on touch, for a screen
the product owner keeps off phones; NMU-023, with no fixed bar; NMU-007
and NMU-045 on a loading spinner that lasts 700 ms. The run did
not raise any of them. The specification also misses the rows, which load
after its sample. Registered in [known gaps](../../known-gaps.md).
