# Terrain cases

Criterion 4 of the reference mission: the skill covers its terrains with
cases. For each terrain, at least one review on a fictional screen, with
a grid sealed before the review, every control measured and the bias
written; and a lived case when the maintainer supplies real material.
The skill does not load this folder.

## Coverage, 2026-12-21

| Terrain | Fictional review, grid sealed before it | Result against the grid | Lived case |
|---|---|---|---|
| Mobile and installed web app | [Agent trial](../trials/2026-12-21-claude-code/README.md), app.html; [review example](../../examples/review-fictional-app.md) | Trial, blind: 8 of 8 P0, 4 of 4 P1, traps 4 of 4; one false positive strict, a grid error, 0 corrected. Example: 11 of 11 planted, 0 false positives | [Prove report, mobile navigation](../../examples/prove-mobile-navigation.md), anonymised, maintainer finger retest 2026-12-18; [before and after](../../examples/before-after/02-mobile-nav.md) |
| Desktop product | [Repair queue, 2026-12-21](2026-12-21-desktop-product/README.md) | Threshold not met, the strict reading, kept by the maintainer's decision of 2026-12-22. Blind: P0 2 of 3 strict (3 with the token line), P1 8 of 8, traps 5 of 5; one false positive strict, a grid error, 0 corrected (threshold met); 5 true verdicts outside the grid | None. [Template](lived-case-template.md), STOP |
| Forms and dense dashboards | Eval briefs 4 and 5, [round 2](../evals/2026-12-21-claude-code-round-2/README.md), grids sealed in `d17623f` | With the skill, 3 runs each: brief 4, 2 of 2 majors each run; brief 5, 1 of 1 blocker and 1 of 1 major each run; 0 false positives. The baseline did as well: tie | None. [Prove template](../../examples/prove-second-domain-template.md), STOP |
| Dashboard and form, before and after | [Bakery orders, 2026-12-22](2026-12-22-dashboard-form/README.md), fictional | Asked to fix, one run on 3.3.0: 8 of 8 planted defects gone, figures unchanged | None: a fictional case does not close W2 |
| Landing and brand | Eval brief 6, round 2 | With the skill, 3 runs: 2 of 2 majors each run, 0 false positives. Tie with the baseline | None. [Template](lived-case-template.md), STOP |
| AI output and conversation | [Order assistant, 2026-12-21](2026-12-21-ai-conversation/README.md) | Blind: P0 5 of 5, P1 2 of 3, traps 4 of 4, 0 false positives; the missed P1 is a generated figure with no source | None. [Template](lived-case-template.md), STOP |

Each fictional case publishes its fixture as a Markdown block, its grid,
its measures, its SEAL.txt and the review verbatim. One run is one
sample: these cases show that the skill reaches each terrain, not how
often it does.

## Lived cases

A lived case needs real material that only the maintainer can supply:
a real screen, anonymised, its users' words, numbers before and after in
the same state, and a human retest. None is invented here. Waiver W2 in
[known gaps](../known-gaps.md), proof breadth beyond mobile, expires
2027-01-31: by then, a second-domain prove case or a renewal with a new
reason, or the gap returns to blocker.

## Protocol

[protocol-2026-12-21.md](protocol-2026-12-21.md): what ran, what was
held out, the scoring and the threshold, sealed before the runs.
