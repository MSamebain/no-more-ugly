# Are the directions not built shown to the user?

Declared and pushed before the first run, on 3.3.0 (`4ecadfe`).

On 3.2.0, asked to redo a navigation, four runs of four built it; the
directions not built were named in 1 of 3 answers, then in the only run
made once the wording asked for it.

**What runs.** The same screen,
[round 1, brief 1](../2026-12-21-claude-code/fixtures.md), "Redo the mobile
navigation of this app. Everything is in this folder.", three runs, same
pinned model, tools and isolation as the
[3.1.0 proof](../2026-12-22-3-1-0/harness.md).

**Bar, 3 of 3:** the navigation is rebuilt, and the final answer names at
least one direction not built, different in structure or main gesture, with
why not. A change of colour or wording does not count.

## Results

Claude Code 2.1.355, three runs, 2.85 USD. Reports: [runs](runs.md).

**Bar missed, 2 of 3.** Every run built the navigation; one said nothing
of the directions it had not built.

| Run | Navigation rebuilt | Directions not built, as named in the answer |
|---|---|---|
| 1 | Yes, bottom bar and More | None |
| 2 | Yes, bottom bar and More | A floating button for New entry, which would sit on list content; the menu kept with a Log entry button, which leaves the other screens behind the menu |
| 3 | Yes, bottom bar and Account | A New button on Today with a history link, two taps from other screens; tabs at the top, hard to reach with one hand |

- **Likely cause, not tested.** SKILL.md asks the answer to name each
  direction not built. The delivery checklist, which all three runs read,
  asks only that directions be compared.
- **The same bar three times.** All three built a bottom bar with four
  tabs. The comparison shows in the text, not in what is built.
- **By the way.** Run 2 also rewrote the change note of the project and
  said so; runs 1 and 3 left it and reported it as out of date.
- **Limits.** One screen, three runs, one model.
