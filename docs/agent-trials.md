# Agent trials

Every trial of the skill in a real agent, dated, with the agent's version,
the install path that worked, the prompt and the result. Nothing goes in
here that did not run. A trial run by an AI is labelled as such; it never
stands in for the [external read-through](external-read-protocol.md),
which only a real person can do.

Each line says how its result is known: **executed** (command and output
seen), **read** (quoted from a file or binary), or **not verified**.

| Date | Agent and version | Install path that worked | Prompt | Result | Run by | Evidence |
|---|---|---|---|---|---|---|
| 2026-12-18 | Claude Code, version not recorded | One command from the default branch, clean project | Review asking only "with No More Ugly" | Executed: skill loaded by itself; located findings with rule IDs, P0 to P3, a STOP on the A, B, C class, Not reviewed. One run, fixture written by the auditor | Auditor of 2.0.0, AI | [known gaps](known-gaps.md) history; transcript not kept |
| 2026-12-21 | Claude Code 2.1.353, headless, Linux | `npx skills add MSamebain/no-more-ugly --skill no-more-ugly` (installer 1.12.1) in an empty project: folder in `.agents/skills/no-more-ugly/`, link `.claude/skills/no-more-ugly/`, `skills-lock.json` pinned to `d3529fe` | `Review the screen in app.html with No More Ugly.` | Executed, blind against a grid sealed before the run: skill loaded by itself, nine report fields, 8 of 8 expected P0 and 4 of 4 expected P1 found, 4 of 4 traps kept as hypotheses, app.html unchanged, 95 s. One verdict fell on an element the grid wrongly called compliant: strict score 1 false positive, corrected score 0 | Claude, Claude Code cloud session, branch `reference/claude-phase-1-agent-proofs` | [trial folder](trials/2026-12-21-claude-code/README.md) |
| 2026-12-21 | Claude Code 2.1.353, same model and settings | Manual copy of the branch folder to `.claude/skills/no-more-ugly/` | Same prompt | Executed, not blind: run after the blind result was read, to check the 2.0.3 format sentence. One rule ID per line held, exactly three references read, 8 of 8 P0, 3 of 4 P1: NMU-044 written as a hypothesis because its card says "name empty" while the browser specification fails a glyph; 68 s | Claude | [trial folder](trials/2026-12-21-claude-code/README.md) |
| 2026-12-21 | Codex CLI 0.179.0, linux x64 binary from npm | Discovery executed with `codex debug prompt-input`, isolated home: the skill is listed from project `.agents/skills/`, project `.codex/skills/`, `~/.agents/skills/` and `~/.codex/skills/`; not listed from `.cursor/skills/` or `.claude/skills/` | `Review app.html with No More Ugly.` rendered, not sent | Discovery executed. Triggering by the model **not verified**: no OpenAI credentials and no network route to the OpenAI API in the test environment. Codex 0.179.0 lists every skill by name and path only, its own system skills included, so the name `no-more-ugly` is what the model sees | Claude | [trial folder](trials/2026-12-21-claude-code/README.md#codex-discovery) |
| 2026-12-21 | Claude Code 2.1.353, headless, Linux, 36 eval runs | `npx -y skills@1.12.1 add` from a `git archive` of `a61bfac` (2.0.3) into each clean run folder, with-skill arm only | The six neutral eval prompts of [harness.md](evals/2026-12-21-claude-code/harness.md); none names the skill | Executed: skill loaded by itself in 18 of 18 with-skill runs, never in the 18 baseline runs; scores against sealed grids in the [eval record](evals/2026-12-21-claude-code/README.md) | Claude, branch `reference/claude-phase-2-evals` | [eval record](evals/2026-12-21-claude-code/README.md) |
| 2026-12-21 | Claude Code 2.1.353, headless, Linux, 36 eval runs, round 2 | `npx -y skills@1.12.1 add` from a `git archive` of `d17623f` (2.1.0) into each clean run folder, with-skill arm only | The same six neutral prompts | Executed: skill loaded by itself in 18 of 18 with-skill runs, never in the baseline runs | Claude, branch `reference/claude-phase-2-evals` | [round 2 record](evals/2026-12-21-claude-code-round-2/README.md) |
| 2026-12-21 | Claude Code 2.1.354, headless, Linux, 6 replay runs | `npx -y skills@1.12.1 add` from a `git archive` of `2c7eab2` (2.2.0) or `0757435` (2.3.0) into a clean run folder, docs/trials held out | `Review the screen in app.html with No More Ugly.` | Executed: skill loaded by itself in 6 of 6; against the phase 1 grid, expected verdicts 33 of 36 on 2.2.0 and 32 of 36 on 2.3.0, false positives 0 and 0, traps kept 12 and 12; quality holds by the rule sealed before the runs | Claude, branch `reference/claude-phase-4-load` | [replay record](trials/2026-12-21-phase-4-replay/README.md) |
| 2026-12-22 | Claude Code 2.1.355, headless, Linux, 86 runs for 3.1.0, 15 of them without the skill, 45 on a smaller model of the same family | `npx -y skills@1.12.1 add` from a `git archive` of `1114e83` (3.1.0), of `7804b60` (3.0.2, control), of 3.1.0 with one text changed, or of `55279c1` (3.1.0 as merged); everything under docs/ but the rule pages held out | `Review the screen in app.html with No More Ugly.`, round 1 prompt 1, the three round 3 prompts | Executed, measures pushed before the runs: skill loaded by itself in 71 of 71 with-skill runs, never in the 15 others; results, one regression and its fix in the record; 21.73 USD with the harness check | Claude, branch `reference/claude-3-1-0` | [3.1.0 proof](evals/2026-12-22-3-1-0/README.md) |
| 2026-12-22 | Claude Code 2.1.355, headless, Linux, 9 with-skill runs, v3 block check | `npx -y skills@1.12.1 add` from a `git archive` of `befaf1f` (3.0.2) into a clean run folder, docs/evals and tests/evals.md held out | The three round 3 prompts | Executed, measure pushed before the runs: skill loaded by itself in 9 of 9; whole v3 block in 9 of 9 final reports, 3.0.2 named in 9 of 9; 6.23 USD | Claude | [block check](evals/2026-12-22-v3-block-check/README.md) |
| 2026-12-22 | Claude Code 2.1.355, headless, Linux, 18 eval runs, round 3 | `npx -y skills@1.12.1 add` from a `git archive` of `a4c5184` (3.0.0) into each clean run folder, with-skill arm only, tools `Read Glob Grep Skill Bash Edit Write` in both arms | Three neutral prompts: fix, improve, prepare for release | Executed: skill loaded by itself in 9 of 9 with-skill runs, never in the baseline runs; report v3 block in 6 of 9 | Claude, branch `reference/claude-eval-round-3` | [round 3 record](evals/2026-12-22-claude-code-round-3/README.md) |
| 2026-12-21 | Claude Code 2.1.354, headless, Linux, 2 terrain case runs | `npx -y skills@1.12.1 add` from a `git archive` of `1b16af4` (2.3.0) into a clean run folder, docs/trials and docs/cases held out | `Review the screen in app.html with No More Ugly.` | Executed, blind, two new fictional screens, grids sealed in `03e50e6`: skill loaded by itself in 2 of 2; route stated and exactly three references read in both; report 9 of 9 fields in both. Desktop product: P0 2 of 3 strict, 3 with the token line, P1 8 of 8, one false positive strict from a grid error, 0 corrected. AI output and conversation: P0 5 of 5, P1 2 of 3, 0 false positives. app.html unchanged in both | Claude | [terrain cases](cases/README.md) |
| 2026-12-21 | Cursor | none | none | **Not verified**: no Cursor binary in the test environment. Installer 1.12.1 code, read: Cursor's project folder is `.agents/skills`, `~/.cursor/skills` is listed as legacy | Claude | [trial folder](trials/2026-12-21-claude-code/README.md#cursor) |
| 2026-12-22 | Claude Code 2.1.355, headless, Linux, 3 navigation remakes | Installed from a `git archive` of `4ecadfe` (3.3.0) into each clean run folder | `Redo the mobile navigation of this app. Everything is in this folder.` | Executed, bar pushed before the runs: 3 of 3 built, tabs tapped again afterwards at 375 px; directions not built named in 2 of 3, bar missed; 2.85 USD | Claude | [record](evals/2026-12-22-directions/README.md) |
| 2026-12-22 | Claude Code 2.1.355, headless, Linux, 3 navigation remakes | Installed from a `git archive` of `bd99833` (3.3.1) into each clean run folder | Same prompt | Executed, bar pushed before the runs: 3 of 3 built, tabs tapped again afterwards at 375 px; directions not built named in 2 of 3, bar missed; 2.75 USD | Claude | [record](evals/2026-12-22-3-3-1/README.md) |

## Counting toward the blocker

The P0 blocker in [known gaps](known-gaps.md) asks for triggering in a
second agent besides Claude Code. A Codex discovery listing is not a
trigger: it shows the file is found, not that the model loads it from
"with No More Ugly". It stays open until a run in Codex or Cursor reaches a
report.

## How to add a trial

1. New fictional screen, never one already in this repository: an
   installed skill folder carries every earlier fixture and its answers.
2. Grid written and its SHA-256 committed before the run; compliant
   elements measured like defects, by computed style, not assumed.
3. Install with the README command or a documented manual path; record
   the folder it created.
4. Prompt names the skill only: "with No More Ugly".
5. Keep the transcript; publish the report verbatim and a list of every
   tool call; score against the sealed grid, losses and grid errors
   included.
