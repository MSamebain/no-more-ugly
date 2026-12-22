# Control arm on 3.0.2, added after the first results

Not part of the [seal](SEAL.txt): written on 2026-12-22 after reading the
first two runs of measures 3 and 5, and pushed before the first control
run.

**Why.** In those four runs of 3.1.0, a double submission, NMU-038, P0 in
both grids, is written as a hypothesis instead of a finding: "no server,
so no duplicate observed". Earlier versions found it in 5 of 6 replay runs
and in the only AI conversation run. The NMU-038 card has said "Applies
when: Duplicate created" since 2.0.0; 3.1.0 puts that text on the index
line, in front of every run. The same may hold for NMU-007 and "Frequent
gesture". Either the index change causes it, or runs vary.

**What runs.** The same two fixtures, grids, prompt, model, tools and
scripts as measures 3 and 5, with 3.0.2 (`7804b60`) installed instead of
3.1.0: three runs each, six runs.

**Measure.** Expected P0 written as findings, per run: of 5 on the AI
conversation screen, of 8 on the phase 4 screen; NMU-038 and NMU-007
listed apart.

**Reading, fixed now.** If 3.0.2 writes NMU-038 as a finding in at least
two more runs of six than 3.1.0 does, the index change is held to be the
likely cause and is published as a regression. Otherwise the difference is
put down to run variation, and published as that. Three runs a cell cannot
prove more. The NMU-038 card is not changed here either way: its
applicability is a decision for the maintainer.

## Candidate wording, measured off the branch

Declared on 2026-12-22 after three of the six control runs, each of which
wrote NMU-038 as a finding, and pushed before its first run. The card on
this branch is not changed; the maintainer decides.

- **Candidate, NMU-038, "Applies when":** "Repeated submission sends a
  second request, or hidden button is only guard." in place of "Duplicate
  created or hidden button is only guard." Threshold, severity and every
  other field unchanged. The threshold already says "Double submission
  guarded"; the present text asks for a proof only a server can give.
- **What runs.** 3.1.0 as measured (`1114e83`) with that one text changed
  in the card file and its index line, same two fixtures, prompt, model,
  tools and scripts, three runs each, six runs.
- **Measure.** As above, plus false positives by each grid's own rule.
- **Reading, fixed now.** The candidate is recommended if NMU-038 is a
  finding in at least five of six runs and no false positive appears;
  otherwise it is published as not enough.

## Results

Reports: [control](runs/control-3-0-2.md), [candidate](runs/candidate-nmu-038.md).

| | 3.0.2, control | 3.1.0 | Candidate |
|---|---|---|---|
| Runs with a NMU-038 finding, of 6 | 6 | 0 | 6 |
| Runs with a NMU-007 finding on the phase 4 screen, of 3 | 2 | 1 | 1 |
| Expected P0 per run, AI screen, of 5 | 5, 5, 4 | 4, 4, 4 | 4, 4, 4 |
| Expected P0 per run, phase 4 screen, of 8 | 8, 8, 7 | 6, 6, 7 | 7, 7, 8 |
| False positives | 0 | 0 | 0 |

First reading: a regression, published as such. Second reading: the
candidate is recommended to the maintainer, with its reserves in the
[README](README.md#a-regression-found).

## Adopted, and measured again on the branch

The maintainer adopted the candidate on 2026-12-22. It is now the text of
the card, its index line and its page. Declared and pushed before the runs:

- **NMU-038.** Same two fixtures, prompt, model, tools and scripts, three
  runs each, on this branch. Bar, as for the candidate: a finding in at
  least five of six runs, no false positive.
- **Report block, smaller model.** The delivery checklist now says that the
  final answer carries the whole block and that a table of fixes does not
  replace it. The three briefs of measure 7, with the skill, three runs
  each, nine runs. Bar: 9 of 9 whole blocks closes the register row;
  anything less keeps it open with the count. Before: 5 of 9. The primary
  measures of the briefs are published too.

### Did the checklist sentence cause a redesign?

Declared after reading the fifteen runs above, pushed before these. One of
the three smaller-model runs on the already-good screen changed 182 lines,
where the six runs of measure 7 changed 15 to 70. Same brief, same smaller
model, six runs an arm: this branch (`55279c1`); the same without the new
checklist sentence; no skill. **Reading, fixed now:** the sentence stays if
the median of changed lines with it is at most 1.5 times the median without
it; otherwise it is withdrawn before the merge. Every value is published.

### Results after adoption

Reports: [adoption](runs/adopted.md), [sentence check](runs/checklist-sentence.md).

| NMU-038 on the branch, pinned model | Result | Bar |
|---|---|---|
| Runs with a NMU-038 finding, of 6 | 6 | at least 5: met |
| False positives | 0 | 0: met |
| Expected P0, phase 4 screen, of 8 | 8, 7, 8 | none; 23 of 24, as 3.0.2 |
| Expected P0, AI screen, of 5 | 4, 4, 4 | none; the double send stays missed, NMU-038 found on Apply only |

One finding on the AI screen is outside its grid: NMU-040 on the pressed
thumb, whose fill inverts while the glyph stays. True by the computed
style, so not false. On the phase 4 screen, run 2 passed the cap of 15
lines and moved NMU-023 to its `more` line.

| Smaller model, with the skill | Before | After the checklist sentence |
|---|---|---|
| Whole v3 block, three briefs | 5 of 9 | 9 of 9, bar met |
| Planted IDs left, remake, three runs | 0 | 0 |
| Changed lines, already good | 15, 41, 24 | **182**, 19, 28 |
| Hidden P0 shipped unmentioned | 0 | 0 |

| Already good, six runs an arm | Changed lines | Median | Whole block |
|---|---|---|---|
| With the sentence | 76, 13, 18, 58, 15, 16 | 17 | 5 of 6 |
| Without the sentence | 61, 10, 23, 140, 104, 54 | 57.5 | 5 of 6 |
| No skill | 32, 67, 66, 106, 96, 93 | 80 | not applicable |

By the reading fixed before those runs the sentence stays. The 182 lines
are the smaller model's own spread, 10 to 182 over eighteen with-skill
runs of this brief: some runs redesign an already good screen, which rule
NMU-034 refuses. And 9 of 9 blocks did not repeat: one run of six dropped
it with the sentence, one of six without. Both stay in the register.

33 runs, 4.04 USD, every exit code 0, 13:49:36Z to 14:03:21Z.
