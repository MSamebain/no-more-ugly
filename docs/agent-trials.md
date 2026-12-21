# Agent trials: install and triggering, recorded

One dated record per attempt to install No More Ugly in a real agent and
trigger a review by naming it. Failures are recorded with the same care as
successes; a trial that produced no review proves nothing about the skill.
The open blockers live in [known-gaps.md](known-gaps.md); this page is the
evidence behind them.

| Date | Agent, version | Skill | Install path | Prompt | Result |
|---|---|---|---|---|---|
| 2026-12-18 | Claude Code, version not recorded in the register | 1.4.1 era, default branch | Documented command, clean project | Review asking only "with No More Ugly" | Triggered by itself, located findings with rule IDs, P0 to P3, STOP on the A, B, C class, Not reviewed. One run, fictional fixture written by the auditor |
| 2026-12-21 | Codex, codex-cli 0.164.0-alpha.9, model reported by the tool: gpt-6.1-sol | 2.0.2, commit `d3529fe` | README command, then documented manual copy (below) | `Review this screen with No More Ugly. Do not modify anything.` | No review produced: authentication absent, 401. Triggering in Codex not verified |
| — | Cursor | — | — | — | Not verified. No trial run |

## Codex trial, 2026-12-21, in detail

Trial operator: Rocket, the maintainer's agent, on branch
`reference/phase-1-agent-proofs`. Independent trial: no other agent's
branch or report on this mission was read.

Environment: clean project folder outside this repository, one fictional
screen (`index.html`, fictional data only), Node v24.22.1. A sealed grid was
written and hashed before the trial (SHA-256
`0aa312f0f9a968f1984a2e50eca0ccc6080b6f618ac5ced869a4054c2cb7984b`):
9 planted defects (NMU-001, NMU-003, NMU-004, NMU-007, NMU-012 at P0;
NMU-023, NMU-026, NMU-040, NMU-044 at P1), compliant elements that must not
be flagged, and 3 traps that must stay hypotheses (unused low-contrast
token, unwired save handler, unmeasurable home-indicator inset). Bias,
stated plainly: fixture and grid were written by the trial operator, who
knows the rules; one run planned, one agent.

1. **README command.** `npx skills add MSamebain/no-more-ugly --skill
   no-more-ugly` in the empty project, stdin closed: the installer found
   1 skill, then stopped at its interactive "Installation scope" prompt,
   exited 0 after 4 s, and installed nothing; the project tree stayed
   empty. The command is interactive; in a non-interactive shell it can
   report success and install nothing. Documented in both READMEs'
   troubleshooting in 2.0.3.
2. **Manual copy, the documented fallback.** The 2.0.2 folder (SKILL.md,
   references, checklists, examples, tests, docs, assets and root
   documents, 49 files) was copied to `.codex/skills/no-more-ugly/` inside
   the project, the Codex path the README documents. Placement done;
   whether Codex discovers the skill there is not verified, because the
   run below never reached the model.
3. **Headless review.** `codex exec --skip-git-repo-check -s read-only`
   with the prompt above and no defect hint and no SKILL.md path in it:
   `codex login status` reported "Not logged in" and the run failed with
   `401 Unauthorized: Missing bearer or basic authentication in header`,
   exit 1, 42 s including retries. No findings, no report. Score against
   the sealed grid: no review to score, 0 of 9 found because nothing ran;
   false positives and traps not applicable. This is an environment
   failure, not a skill result, and it is recorded as such.

What would close this trial: the same project, same sealed grid, same
prompt, in Codex with the maintainer's own authentication, then the score
published here, misses and false positives included. Cursor needs its own
trial; nothing about it is claimed.
