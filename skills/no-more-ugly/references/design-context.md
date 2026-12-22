# Product and design context, light and persistent

One small context the agent reads before judging, filled from the user's
own product, never from a library of other brands. Two files in the host
product, kept short enough to be reread at every run. A context nobody
rereads is decoration.

## PRODUCT.md, template

```md
# Product context
- Product: what it is, for whom, the daily job in one sentence.
- Surfaces and classes: module, A, B or C, device, frequency.
- Users and roles: who acts, who only reads, who must never see what.
- Business rules the interface must never change: list, or none known.
- Voice: tone in three words, banned words, words the product owns.
- Claims allowed: figures with period and source. Everything else is
  estimation, marked as such, or refused.
- Known limits: what the current version cannot honour, written plainly.
- Lessons from corrections: dated rules, see below.
```

## DESIGN.md, template

```md
# Design context
- Tokens, one source: name, value, role. A token without a role is
  refused (NMU-036); a value without a token is counted debt.
- Colour territories: where each colour speaks, where it stays silent,
  semantic colours that accent never overwrites.
- Type roles: display, title, body, label, figure. Sizes and line
  heights per role, mobile and desktop.
- Layout: density scale, spacing steps, breakpoints, safe-area rules.
- Components and states: canonical primitives, one source each, states
  every component must show.
- Do and do not: five each maximum, each with its reason.
- Overrides per screen: screen, deviation, justification, expiry.
  An override without justification is a finding.
- Known limits: frozen values counted, deviations registered.
```

## Rules

- Read the context before judging a screen. A deviation from the context
  is a finding with a rule ID; a context that contradicts a blocker
  threshold is itself the finding, escalated to the human, never silently
  obeyed.
- Master and overrides: one master context, per-screen overrides only
  with written justification and expiry, like waivers.
- Never ship a third-party brand file, never generate "like" another
  brand. The template is empty on purpose; it is filled from the user's
  product, its code, its tokens and its human.
- Limits known are written in the context, not discovered by users.
  A claim the current version cannot honour waits for the product.

## Lessons from corrections

Every human correction becomes a dated line here, same day, with the
user's consent:

```md
- 2026-12-18 — Refused: loading ring at 0% arc, 1.34:1, read as a pale
  circle. Rule: minimum visible segment, contrasted arc, or header line
  on mobile. Proof: human screenshot, finger test pending.
```

What was refused, the measure or gesture that proved it, the new
threshold. Paid lessons become rules; rules that stop paying are retired
in writing, ID kept.
