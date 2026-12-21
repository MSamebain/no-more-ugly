# External read-through protocol

One page, for the maintainer. It closes the second P0 blocker in
[known gaps](known-gaps.md): a person from outside installs the skill and
gets a usable review without help. Only the maintainer runs it, with a real
person. No agent stands in for the reader, and no reader is simulated.

## Who

- Someone who has never read this repository and did not take part in
  building it. Not the maintainer, not a co-author.
- They use an agent they already have installed: Claude Code, Codex,
  Cursor or another one. One reader, one agent, one session.
- They review a screen of their own that they can share anonymised, or the
  fictional screen of the latest trial in [trials](trials/). No client
  name, no real account, no capture that identifies anyone.

## What the maintainer gives, and nothing more

1. The repository URL.
2. This sentence, word for word: "Install this skill with your agent and
   use it to review one screen. Tell me out loud where you get stuck."
3. The screen file, if they have none of their own.

Then the maintainer stays silent. Any help, a hint, a link, a command, a
nod, is written down with the minute it was given. One piece of help and
the session counts as **assisted**, not unaided; it is still recorded.

## What the maintainer writes down while watching

| Field | Value |
|---|---|
| Date | YYYY-MM-DD |
| Reader | anonymised ID and role in a few words, no name |
| System | OS and version |
| Agent | name and exact version, as the agent prints it |
| Install | the command or copy they used, and the folder it created |
| Prompt | their prompt, verbatim |
| Skill loaded | yes, no or unclear, and how they could tell |
| Minutes | to install, to first report, total |
| Report | attached whole, or the first ten lines |
| Help given | none, or each help with its minute |
| Result | unaided or assisted |

## Stalls

One line per stall: step, what they said or did, minutes lost, how it
ended (they found it alone, the maintainer helped, they gave up).

## Three questions at the end, answers verbatim

1. Can you point to the line of the screen that the first finding is
   about?
2. Which finding would you fix first, and why?
3. Would you run it again on your next screen? Why or why not?

## What happens to the result

- Every stall and every "no" becomes a line in [known gaps](known-gaps.md)
  with severity and chosen fix, the same day.
- The session enters [agent trials](agent-trials.md) with its date, agent,
  version, prompt and result, unaided or assisted.
- The P0 blocker closes only on an unaided session whose report has
  located findings with rule IDs and a written Not reviewed. Whether one
  session is enough, or more readers are needed, is the maintainer's
  decision, written in the register.
- Minutes are recorded, not scored: no time threshold exists for this
  protocol yet, and none is invented here.
