# Tests you can copy

No More Ugly executes nothing. These are specifications with copyable examples, not a motor to install. Copy the logic into your host project, adapt selectors and tokens, run with your existing runner, Node native test runner or Vitest if you already have it. No dependency is added by this skill.

Each specification is complete and executable once copied into a host project: every helper is defined, only paths, selectors and token names are yours to adapt. Static checks prove what they read and nothing more: each specification ends with what it cannot prove, and the report says it. Each states what it refuses and how to document an exception. A failing test means delivery refused until fixed or exception written with reason and cap.

- [motion.md](motion.md) — duration tokens under caps, no hard-coded duration over the 300 ms cap (NMU-007) outside documented toast exception, keyboard instant, popover origins, press feedback, reduced motion.
- [contrast.md](contrast.md) — ratio function, text contrast at least 4.5:1 (NMU-003) light and dark, focus contrast at least 3:1 (NMU-037), derived user accent.
- [targets.md](targets.md) — touch targets at least 44 px (NMU-001) in navigation styles, safe-area insets on fixed bars, touch input font (NMU-004), `viewport-fit=cover` present.
- [browser.md](browser.md) — Playwright specification measuring the rendered page at touch and pointer viewports, light and dark: targets, text contrast, input font, durations, icon-only names, keyboard focus on the pointer viewport only, `viewport-fit=cover`. Every check soft, so one run lists every failure. Fixtures: [fixtures/README.md](fixtures/README.md).
- [evals.md](evals.md) — baseline without the skill against with the skill, six briefs, routing prompts, honest scoring. No script, scores filled only by real runs.

Run them where your project already runs tests. Report the result in the delivery report, with numbers.
