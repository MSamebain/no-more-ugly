# Repository showcase settings

Maintainer checklist for the GitHub repository page. These settings live in GitHub, not in the repository files.

## Description

About, the gear icon, Description:

```text
No More Ugly — a UI and UX product design skill for AI agents. Refuse unproven product UI and UX.
```

## Topics

About, the gear icon, Topics. Twenty, the most GitHub allows; the last
four are added to the list of 2.0.2. Read on 2026-12-22: the first sixteen
are present, the last four are missing:

```text
ui
ux
product-design
mobile-ux
web-app
desktop
forms
dashboard
landing-page
accessibility
design-review
ai-agents
agent-skills
claude-code
codex
cursor
wcag
ux-review
claude-skills
design-guidelines
```

## Release

GitHub, Releases, "Draft a new release". The review
branches were merged into `main` on 2026-12-22. Tag the merge commit of the
version SKILL.md carries there, 3.3.1 once its branch is merged:

- Tag: `v3.3.1`, created on publish, target `main`
- Title: `No More Ugly v3.3.1 — Refuse unproven product UI and UX`
- Notes: copy [releases/v3.3.1.md](releases/v3.3.1.md) whole, then
  [releases/v3.3.0.md](releases/v3.3.0.md),
  [releases/v3.2.0.md](releases/v3.2.0.md),
  [releases/v3.1.0.md](releases/v3.1.0.md),
  [releases/v3.0.2.md](releases/v3.0.2.md),
  [releases/v3.0.1.md](releases/v3.0.1.md) and
  [releases/v3.0.0.md](releases/v3.0.0.md) under it: it would be
  the first tagged release to carry report v3
- Set as the latest release: yes
- Set as a pre-release: no
- If more versions are merged first, use the version that SKILL.md
  carries on the merged commit, with its own notes file

No release has been tagged yet: until one exists, the READMEs tell
readers to pin the exact commit they reviewed.

## Social preview

Settings, General, Social preview, "Edit", "Upload an image". Use the
blue editorial hero, anonymised, no client name, no real screen: its
1280 × 640 social export on the ink background `#0B101C` (blue `#1D4ED8`,
accent `#7FB0FF`). GitHub takes a PNG, JPG or GIF under 1 MB. The social
PNG is not committed; the README illustrations are static PNGs under
`assets/`. Keep the promise readable at small size: **Refuse unproven
product UI and UX.** The maintainer reported it replaced on 2026-12-21;
check it once by pasting the repository link into a chat that shows link
cards.

## Discussions

Settings, General, Features, Discussions: on. Then four categories, with
these exact names, formats and descriptions:

| Name | Format | Description |
|---|---|---|
| Announcements | Announcement | Releases and threshold changes, with their motivation. |
| Q and A | Question and answer | A refusal you do not understand: paste the report line and the rule ID. |
| Show and tell | Open-ended discussion | A review or a prove report from real use, anonymised, no client names. |
| Ideas | Open-ended discussion | A rule idea before it has proof; proposals with proof go to issues. |

Remove the default categories not in this table. Rule proposals and
false refusals stay in issues, as [governance](governance.md) says,
because each needs a decision recorded in the log.

## Labels

Done on 2026-12-22, created and read back through the GitHub API. The issue
templates of 2.5.0 apply them:

| Name | Description |
|---|---|
| `rule-proposal` | A new rule or a threshold change, with proof |
| `false-refusal` | The skill refused something its rule does not cover |

The label `criterion` of the retired YAML form can stay for old issues.

## Private vulnerability reporting

Settings, then in the sidebar section "Security and quality", Advanced
Security; to the right of "Private vulnerability reporting", "Enable".
[SECURITY.md](../SECURITY.md) sends reporters there; until it is on, they
fall back to an issue asking for a private channel. Path read on
2026-12-22 in GitHub's documentation, "Configuring private vulnerability
reporting for a repository".

## Trust signals already in the repository

- MIT licence detected by GitHub.
- README visual before and after at the top.
- Quick start at the top of both READMEs, then install paths per agent.
- A FAQ for refused screens and a factual positioning page.
- Report specification and governance, with a decision log.
- Pure Markdown skill, zero script, zero hook, zero telemetry, zero network; nothing in the repository executes.
- CITATION.cff, which turns on GitHub's "Cite this repository"; SECURITY.md and a code of conduct, both short.
- Issue templates for rule proposals and false refusals.
- Credits and inspirations with licences.
- Contribution by proven rejection criterion, not opinion.
