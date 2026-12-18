# Example: located audit, rule IDs, triple proof

Anonymised worked example, fictional paths and figures marked as such.
A review that a human can check line by line, instead of a taste list
they must redo behind the agent.

Route: review; references: rejection, mobile, states
Classification: A, fully mobile
Baseline before: tests and lint counts recorded before review (fictional example)
Baseline after: unchanged; review only

## Findings

Findings, ranked and capped:

```text
src/nav/BottomBar.vue:42 — NMU-002 — P0 — labels 6 px from the screen
  edge, inside the home-indicator zone, taps stolen — real safe-area
  inset, labels fully above the indicator.
src/nav/BottomBar.vue:44 — NMU-001 — P0 — target 38 px high — 46 px
  targets, full column width.
src/tasks/validate.js:88 — NMU-008 — P0 — toast emitted after three
  awaited calls, perceived as nothing — emit at the gesture, replace on
  failure, replay every time.
src/tasks/TaskList.vue:120 — NMU-012 — P0 — empty state, illustration
  only, no action — create-first action, sober figure or none.
src/settings/AccentPicker.vue:54 — NMU-003 — P0 — accent text measured
  3.1:1 in light theme (fictional figure, example) — darkened derived
  variant at least 4.5:1, adjustment announced.
src/nav/BottomBar.vue:17 — NMU-023 — P1 — fixed bar without
  safe-area-inset-bottom, viewport-fit absent from index.html:6 —
  viewport-fit=cover, insets on every fixed bar, landscape included.
```

Each finding carries triple proof: the rule and its ID, the measure
taken on this surface, one smallest useful correction. Anything weaker
is listed separately as a hypothesis:

```text
Hypothesis — loading may block the useful screen on slow networks.
Settles it: request count before first useful paint on the preview.
Hypothesis — NMU-002 — fixed bar may sit in the home-indicator zone;
  NMU-023 stays P1, the suspicion does not raise it to P0.
Settles it: finger retest on the installed app, labels above the
  indicator or not.
Hypothesis — NMU-003 — token --ink-muted measures 2.8:1 on white
  (fictional figure, example), no visible text uses it yet.
Settles it: the first screen that renders it; registered as debt
  until then.
```

Same-state evidence:

Before and after captures, when the fix lot ships, keep the same data,
filters, selection, viewport and theme. Useful density counted: complete
task rows visible without scrolling, before and after, same state.
A capture with different data is refused as evidence (NMU-030).

Not reviewed:

- Desktop layout: Not reviewed, mobile brief only.
- Dark theme contrast beyond the accent finding: Not reviewed.
- Installed web app shell and update path: Not reviewed, human retest
  on the installed app would settle it.

Waivers: 1


```text
Waiver — NMU-007 — validation toast 600 ms total, satisfaction moment,
scope: task validation only, errors stay sober, reduced motion
respected, cap in test, expires at next animation review or 2027-01-31,
whichever comes first. Counted in every report until then.
```

## Prompt to try

> Review this screen with No More Ugly. Route first, three references
> maximum, state the route. Findings one per line: file:line, rule ID,
> P0 to P3, evidence, correction. Triple proof or hypothesis. Write
> Not reviewed for every domain you did not cover. Do not modify
> anything.

Human retest: installed app, one hand, tap every bottom-bar entry; labels above indicator or finding stands.
