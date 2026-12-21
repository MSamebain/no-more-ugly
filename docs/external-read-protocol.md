# External read protocol: one outside reader, unaided

For the maintainer to hand to one real person who is not the author. The
reader installs No More Ugly and runs one review without help; where they
stall is the result. Nobody simulates this reader.

## What the maintainer gives

- The repository link at one pinned commit, and this page. Nothing else:
  no walkthrough, no answer grid, no coaching during the trial.
- One fictional screen file, supplied separately from the repository, or
  the reader's own screen with real names removed before it is shared back.
- A clean project folder containing only that screen.

## What the reader does, timed

1. Install the skill from the README, by the one command or the manual
   copy, into the clean project. Note the exact path that worked, or the
   exact error. Answering the installer's prompts is part of the trial.
2. Open their agent in that project and say only: "Review this screen
   with No More Ugly. Do not modify anything." (French: « Relis cet écran
   avec No More Ugly. Ne modifie rien. ») No SKILL.md path, no defect
   hints.
3. Save the full output. Note the agent and its version, the model if the
   tool reports it, the prompt used, install time, review time, and every
   place they stalled, in their own words.

Cap the trial at 30 minutes; stopping at the cap is a result, not a
failure of the reader.

## Success and failure, decided before the trial

Success: installed unaided; the skill triggered from its name alone; the
report carries located findings with rule IDs and P0 to P3, hypotheses
labelled, and Not reviewed written; nothing was modified.
Failure: help was needed to install or to trigger; the report invents
measures, omits Not reviewed, or modifies the screen. Either way the
record is published.

## Return into the register

The maintainer adds one dated line to [agent-trials.md](agent-trials.md)
(reader role, not name, unless the reader agrees; agent and version;
install path; times; result; verbatim stalls) and updates the external
read-through blocker in [known-gaps.md](known-gaps.md): closed only if
the success criteria above were met, otherwise the stall becomes a
registered gap with its chosen fix.
