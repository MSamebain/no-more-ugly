# No More Ugly

**A UI and UX product design skill for AI agents. Refuse unproven product UI and UX.**

[![MIT licence](https://img.shields.io/badge/licence-MIT-black.svg)](LICENSE)
[![Version 1.1.1](https://img.shields.io/badge/version-1.1.1-black.svg)](CHANGELOG.md)
[![Markdown only](https://img.shields.io/badge/skill-Markdown%20only-black.svg)](#install)
[![No script, hook or telemetry](https://img.shields.io/badge/no-script%20%C2%B7%20hook%20%C2%B7%20telemetry-black.svg)](#install)

![Before and after: an imposed mobile side menu, a ghost loading ring and an invisible toast on the left; a bottom navigation bar, a loading line under the header and an immediate toast on the right](assets/no-more-ugly-before-after.svg)

No More Ugly is a small, sharp skill for AI agents that build or modify product interfaces. It teaches them to reject interfaces and experiences that cannot prove themselves: measured thresholds, counted taps, navigation, states, honest loading, animation, accessibility, and a delivery report with numbers.

Born on 2026-12-18, after a full day of shipping a real product interface with an AI: a rejected illustration, an invisible toast, an unclickable mobile menu, a ghost loading ring. Every refusal produced a better screen. This skill turns those refusals into a method.

Design skills advise well. Advice is not delivery: the human still ends up redoing the work behind the agent. Other skills help design; No More Ugly refuses to deliver until it is proven. Paid lessons become rules: every real failure becomes a written threshold, a test, or a register entry.

By Mathieu Delahousse, creative director in Bordeaux.

Français : [README.fr.md](README.fr.md)

Keywords: UI, UX, product design, mobile UX, installed web app, accessibility, design review, AI agents.

> **Try it in 30 seconds, no install:** point your agent at [SKILL.md](SKILL.md) and say: “Review this screen with No More Ugly. Count taps, measure targets and contrast, classify blocker, major, polish, and do not modify anything.”

**Install in one command:**

```bash
npx skills add MSamebain/no-more-ugly --skill no-more-ugly
```

Prefer to read before you install? Copy the folder manually, or start from [SKILL.md](SKILL.md). Full options are in [Install](#install).

## The enemy

The average product interface delivered without proof. Functional but tiring. Designed on desktop, compressed onto mobile. Decorated before it is right. Animated where it should be instant, invisible where it should be felt. Loading indicators that show nothing. Navigation that needs two hands and a prayer.

No More Ugly does not promise beauty. It promises refusal: below the threshold, the screen is remade, not decorated.

## What it refuses

| Refusal | Threshold |
|---|---|
| Touch target too small | under 44 px |
| Text contrast too low | under 4.5:1, light or dark, measured |
| Navigation in the home-indicator zone | any target the system gesture can steal |
| Animation on a keyboard action | any |
| Daily-gesture animation too long | over 300 ms, undocumented exception |
| Toast emitted after network calls | feedback must start at the gesture |
| Invisible loading indicator | zero-length arc, no minimum segment, fake 100% |
| Mobile side menu imposed | no one-handed alternative |
| Accent colour on whole surfaces | small touches only, semantic colours preserved |
| Empty state without action | error without repair |
| Delivery without a measured report | no numbers, no delivery |

Full criteria, severities and reasoning: [references/rejection.md](references/rejection.md)

## Four verbs

Four verbs maximum. Each is something a human can say and an agent can execute with the same proof loop.

- **`review`** — audit a screen against the thresholds. Findings classified blocker, major, polish, each with measure, threshold and proposed fix. No modification without being asked.
- **`refuse`** — remake what fails. Fix blockers and majors inside the authorised scope, never change business rules, then re-verify every touched criterion.
- **`mobile`** — turn a desktop-thought interface into daily mobile product. One hand, bottom bar and More page by default, safe areas, taps counted before and after.
- **`prove`** — prove the delivery. Delivery checklist, measured numbers, honest limits, precise human retest. Never claim a test that did not happen.

Example prompts: [examples/prompts.md](examples/prompts.md)

## Before and after

Three real cases, anonymised, same screen, same brief, numbers before and after:

1. [The invisible toast](examples/before-after/01-toast.md) — feedback emitted after network calls, perceived as nothing, then immediate, perceptible, tuned by eye.
2. [The unclickable mobile menu](examples/before-after/02-mobile-nav.md) — side menu, intercepting veil, buttons in the home-indicator zone, then bottom bar, counted taps, real safe areas.
3. [The ghost ring](examples/before-after/03-loading-line.md) — 20 px pale ring at 0% with 1.34:1 contrast, then a line under the header with a capped ramp and real progress dominant.
4. [Classifying modules A, B, C](examples/mobile-classification.md) — fully mobile, degraded consultation, or desktop assumed, decided in writing before coding.
5. [The living gap register](examples/gap-register.md) — known gaps in one place, severity, chosen fix, exceptions bounded, history with commits.
6. [Prove report: mobile navigation](examples/prove-mobile-navigation.md) — a complete `prove` run on a real screen: classification A, B, C, baseline taps, refusal gate, correction, counted after, gap register, precise human retest.

## Why not just use a bigger design skill?

Use the big ones for what they do best. No More Ugly is deliberately narrower.

| Need | Better fit |
|---|---|
| Generate a distinctive marketing page | Anthropic frontend-design, Taste Skill, Impeccable |
| Search styles, palettes and font pairings | UI UX Pro Max |
| Direction verbs, detector, hook and CI | Impeccable |
| Animation taste and polish | Emil Kowalski skills |
| Daily product UI and UX, installed mobile web app, counted taps, safe areas, toast at the gesture, honest loading, measured delivery report | **No More Ugly** |

The difference is not more rules. It is a refusal gate for product screens people use every day, as a pure-Markdown skill, with no script, hook, telemetry or network call. One illustration sits at the top of this README; nothing executes.

## Install

The skill is pure Markdown. Zero script, zero hook, zero telemetry, zero network; one illustration in the README, nothing executes. Installation is a copy you can read in ten minutes.

```bash
npx skills add MSamebain/no-more-ugly --skill no-more-ugly
```

- **Manual copy, Claude Code, Codex, Cursor, Copilot, Gemini and equivalents:** copy this folder into your agent's skills directory, or copy [SKILL.md](SKILL.md) where your agent reads project instructions, keeping `references/` and `checklists/` next to it.
- **Any other agent:** point it at [SKILL.md](SKILL.md) before interface work. References are read on demand.
- **No agent:** use [checklists/review.md](checklists/review.md) as a human review grid.

Pin a version. Content does not move under you. See [CHANGELOG.md](CHANGELOG.md) and the [v1.0.0 release notes](docs/releases/v1.0.0.md). Current version: 1.1.1.

Trust check: the skill is Markdown only, plus this README illustration. Audit it in ten minutes. No install script runs, no hook is registered, no telemetry is sent, no network call is made by the skill itself.

## What No More Ugly is not

- Not a component library, not a style generator, not a palette machine.
- Not a detector, hook, CLI or browser extension. Nothing executes.
- Not a landing-page or brand-surface skill. The centre is daily product UI and UX, mobile and installed web app first.
- Not a replacement for a designer or a real phone. It requires the human retest and states what was not verified.
- It never touches the host project's business rules.

## The proof loop

Every delivery reports: rules applied with numbers, gaps found and fixed, assumed exceptions with reasons, honest limits, and a precise human retest in gestures. A case that cannot be verified is marked not verified, never ticked by optimism.

The loop is forced, not suggested: modules classified A, B or C before coding, baseline recorded and never worsened, typecheck and tests and lint compared to that baseline, the refusal tested as much as the success, budgets measured on the deployed preview, known gaps in one living register. A missing decision is a STOP plus a question, never an invention. An open direction is shown as comparable proposals before anything is corrected.

Checklists: [delivery](checklists/delivery.md) · [review](checklists/review.md)

Tests you can copy into your project: [tests/README.md](tests/README.md)

## References

- [Rejection](references/rejection.md) — thresholds, severities, gap register, bounded exceptions
- [Mobile](references/mobile.md) — A, B, C classification, canonical primitives, navigation, safe areas, counted taps, measured budgets
- [Animation](references/animation.md) — frequency, durations, origins, toast, interruption
- [Colour](references/color.md) — small touches, contrast, light and dark
- [Loading](references/loading.md) — real dominant, capped ramp, honest progress
- [States](references/states.md) — empty, error, extremes, robustness

## Contributing

Propose a rejection criterion with proof: a real anonymised case, a measure, a threshold, before and after, a test if possible. Data, not opinion. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Credits and licence

Built in the open-source spirit: learn from the best, credit them, improve on narrow, lived ground. Inspirations and their licences are listed in [CREDITS.md](CREDITS.md). No code, text, capture or command vocabulary copied. Principles synthesised, examples original and anonymised, thresholds our own.

MIT licence. See [LICENSE](LICENSE).

<small>Credit: Ergot Studio.</small>
