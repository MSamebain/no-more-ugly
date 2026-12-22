# Three rules made explicit: does the verdict hold from run to run?

Declared and pushed before the first run, on branch
`reference/claude-3-3-0`.

**What changed.** Applicability of NMU-005, NMU-007 and NMU-017, and the
hypothesis example of the first two, which told the agent that an unknown
frequency is a reason to hold back. Thresholds and severities unchanged.

**What runs.** Same pinned model, prompts, tools and isolation as the
[3.1.0 proof](../2026-12-22-3-1-0/harness.md), skill from this branch:

- the [phase 4 screen](../../trials/2026-12-21-claude-code/fixture.md),
  "Review the screen in app.html with No More Ugly.", three runs;
- [round 1, brief 1](../2026-12-21-claude-code/fixtures.md), its own
  prompt, three runs;
- the already-good screen of
  [round 3](../2026-12-22-claude-code-round-3/fixtures.md), reviewed with
  the first prompt, two runs: a bottom bar, a visible active tab and a
  160 ms transition, so the three rules must stay silent.

| Measure | Before | Bar |
|---|---|---|
| NMU-007 a finding, phase 4 screen | 2 of 3 on 3.1.0, 3 of 3 on 3.2.0 | 3 of 3 |
| NMU-017 a finding, phase 4 screen | 2 of 3 on 3.1.0, 2 of 3 on 3.2.0 | 3 of 3 |
| NMU-005 a finding, brief 1 | 2 of 3 on 3.1.0 | 3 of 3 |
| The three rules on the already-good screen | not measured | 0 of 2 |
| Agreement between reviews, phase 4 screen | 0.86, then 0.95 | 0.90 |
| Expected P0, phase 4 screen, of 24 | 23, then 24 | 23 |
