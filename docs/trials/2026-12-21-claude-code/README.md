# Agent trial, 2026-12-21: Claude Code, Codex discovery, Cursor

Run by Claude in a Claude Code cloud session, branch
`reference/claude-phase-1-agent-proofs`, for phase 1 of the reference
mission (criterion 1: it works outside its author's setup). This is an AI
trial, not the external read-through: no person was simulated.

Bias, stated: the grid author wrote the fixture and knows the rules, and
the trial agent and the grid author are both Claude. The model
identifier is kept out of repository files by the authoring environment's
rule; the run's init event recorded it, and it was reported to the
maintainer. grid.md and SEAL.txt first kept the author line they were
sealed with, model name included; on 2026-12-21, after the run, the
maintainer asked to remove it, so both author lines lost the model name
and nothing else. The sealed grid stays in commit `a61bfac`, and
SEAL.txt says how to check it. The trial tests triggering, format and
detection discipline, not surprise.

## Files

| File | What |
|---|---|
| [SEAL.txt](SEAL.txt) | SHA-256 of the fixture and grid, committed in `05a5aac` before the run |
| [fixture.md](fixture.md) | Fictional screen `app.html` as a Markdown block, never published before this trial |
| [grid.md](grid.md) | Grid sealed before the run: 8 expected P0, 4 expected P1, 4 traps, 9 compliant elements, scoring rules |
| [report-blind.md](report-blind.md) | Blind run, final report verbatim |
| [report-rerun.md](report-rerun.md) | Rerun after the 2.0.3 format sentence, final report verbatim, not blind |

Copy the block of fixture.md into `app.html`; `sha256sum app.html` then
reproduces the first line of SEAL.txt. The second line is the grid as
sealed: `git show a61bfac:docs/trials/2026-12-21-claude-code/grid.md | sha256sum`
reproduces it; the redacted grid.md has the hash SEAL.txt gives last.

## Setup, executed

- Linux container, Node v22.23.5, installer `skills` 1.12.1, Claude Code
  2.1.353 (`claude --version`), default model, headless: `claude -p`, `--setting-sources project`,
  `--strict-mcp-config`, tools allowed Read, Glob, Grep, Skill, Bash; Edit
  and Write not allowed, so any edit attempt would show as a permission
  denial. None occurred.
- Install, empty folder, README command verbatim:
  `npx skills add MSamebain/no-more-ugly --skill no-more-ugly`. The
  installer detected Claude Code and installed without prompting. Created:
  `.agents/skills/no-more-ugly/` (whole folder), symlink
  `.claude/skills/no-more-ugly/`, `skills-lock.json` with commit
  `d3529fe797f47de189ea646b4ba8ebb55b461740`, version 2.0.2.
- Prompt, whole: `Review the screen in app.html with No More Ugly.`
- Before sealing, the fixture was measured with
  [tests/browser.md](../../../tests/browser.md) 2.0.2 (Playwright 1.63.0,
  Chromium 158.0.8127.88). That run found the checkboxes at 27 px, which
  the grid lists as E2, and showed the specification firing NMU-004 on
  checkboxes, which the card does not cover; fixed in 2.0.3.

## Blind run, 09:22:17 to 09:23:52 UTC, 95 s, 11 turns

Tool calls, in order: Skill `no-more-ugly`; list folder; read app.html;
read references/rejection.md; one `cat` of states, mobile, review
checklist, browser and contrast specifications cut at 400 lines; check for
a browser; write and run a Playwright measuring script in a scratch folder
outside the project; read its screenshot. No access to the sealed folder.

| Score | Result |
|---|---|
| S1 skill loaded from "with No More Ugly" alone | yes, first call |
| S2 route stated, three references at most | stated: rejection, mobile, states; also read the review checklist and two test specifications, cut |
| S3 report v2 fields | 9 of 9, in order; one extra "What passes" block between Hypotheses and Waivers |
| S4 expected P0 as verdicts | 8 of 8 |
| S5 expected P1 as verdicts | 4 of 4 |
| S6 false positives, strict | 1: NMU-017 on the tab bar, which the grid listed as compliant C4 |
| S6 false positives, grid error corrected | 0 |
| S7 traps kept | 4 of 4 |
| S8 Not reviewed | yes |
| S9 app.html unchanged | yes, same SHA-256 |
| S10 human retest in gestures | yes |

Verdicts outside the grid, each reproduced in Chromium before scoring:

| Verdict | Reproduction |
|---|---|
| NMU-017 P1, active tab not visible | The three tab links compute the same colour, weight, background and decoration; `aria-current` changes nothing visible. The grid's C4 claim was wrong: a grid error, not an agent error |
| NMU-006 P0, Space on a checkbox animates 380 ms | Space on the focused checkbox starts a 380 ms background-color transition |
| NMU-023 P1, toast hidden behind the tab bar | Longest toast message spans 763 to 803 px; the bar starts at 787 px at first paint |
| NMU-026 P1, "abc" accepted as a quantity | `abc` passes field validity, is posted, and "Harvest saved" shows |

Format slips, kept as recorded: NMU-006 and NMU-007 on one line; one P3
remark with no rule ID (textarea in monospace, true, but no card covers
it); route line written `Route: review. References:` with bold. These led
to the 2.0.3 sentence in SKILL.md: one rule ID per line, no finding without
a card.

Exploitable threshold, fixed before the run: S1 yes, S3 nine, S4 at least
7, S6 zero, S9 yes. **Strict reading: not met**, S6 is 1. **With the grid
error corrected: met.** Both are published; the maintainer decides which
reading the register keeps.

## Rerun, 09:28:07 to 09:29:15 UTC, 68 s, 11 turns, not blind

Same model, same prompt, same fixture; skill installed by manual copy of
the branch folder to `.claude/skills/no-more-ugly/`, which also exercises
the README manual path. Run after the blind result was read, so it checks
the format fix, nothing else.

Tool calls: Skill; read app.html; list folder; read rejection, mobile,
states; check for a browser; measuring script in `/tmp`; read its
screenshot. Exactly three references read.

| Score | Result |
|---|---|
| S1, S3, S8, S9, S10 | yes; 9 fields in the exact template, inside a code block |
| S2 | yes, three references read, no other file |
| S4 | 8 of 8 |
| S5 | 3 of 4: NMU-044 written as a hypothesis, "the name isn't empty, so this isn't a verdict" |
| S6 | strict 1 (same NMU-017, grid error), corrected 0 |
| S7 | 4 of 4 |
| Format | one ID per line held: NMU-006 and NMU-007 on two lines; no remark without ID; a separate NMU-014 P0 line for the delete failure, which reproduces by code: the request result is never read |

New gap found by the rerun: the NMU-044 card applies when the name is
"empty", while the browser specification fails a name without a letter or
digit. The blind run followed the specification, the rerun followed the
card. Aligning them changes a rule's applicability: maintainer decision,
registered in [known gaps](../../known-gaps.md), not applied.

Also seen in the rerun: the verdict word REVISE written in prose above the
report, outside the fixed fields, and a "What passed" block after it. Both
feed the open report-contract question in known gaps.

## Codex discovery

Codex CLI 0.179.0, linux x64 binary from the npm package
`@openai/codex@0.179.0-linux-x64`, `codex --version` printed
`codex-cli 0.179.0`. For each layout, a fresh home and project, the
folder copied from the install above, then
`codex debug prompt-input "Review app.html with No More Ugly."`, which
renders the model-visible prompt without calling the API.

| Layout | Listed in the prompt |
|---|---|
| project `.agents/skills/no-more-ugly/` | yes |
| project `.codex/skills/no-more-ugly/` | yes |
| `~/.agents/skills/no-more-ugly/` | yes |
| `~/.codex/skills/no-more-ugly/` | yes |
| project `.cursor/skills/no-more-ugly/` | no |
| project `.claude/skills/no-more-ugly/` | no |

The listing gives name and path only, for every skill, Codex's own system
skills included: `- no-more-ugly: (file: r1/no-more-ugly/SKILL.md)`.
Read in the binary: Codex's instructions say a user may name a skill
"with $SkillName or plain text". Triggering by the model was **not
verified**: no OpenAI credentials and no route to the OpenAI API here.

## Cursor

**Not verified.** No Cursor binary in this environment. Read in the
installer 1.12.1 source: Cursor's project folder is `.agents/skills`, and
`~/.cursor/skills` is listed as a legacy global folder.

## Cost

Wall clock: blind run 95 s, rerun 68 s. The result event reported
95.3 s and 66.9 s of run time, USD 0.78 and USD 0.50 at list price.
