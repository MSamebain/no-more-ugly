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
