# Example: located audit, rule IDs, triple proof

Anonymised worked example, fictional paths and figures marked as such.
A review that a human can check line by line, instead of a taste list
they must redo behind the agent.

```markdown
Skill: no-more-ugly 3.0.0; report v3; commit not known
Verdict: REVISE; five P0 open, the screen does not ship
Route: review; references: rejection, mobile, states
Classification: A, fully mobile
Baseline before: typecheck 0 errors; tests 42 passed; lint 0 errors; gaps 3 registered; measures: bottom-bar target 38 px high, accent text 3.1:1, Chromium 390 × 844 touch
Baseline after: typecheck 0 errors; tests 42 passed; lint 0 errors; gaps 3 registered; measures: bottom-bar target 38 px high, accent text 3.1:1, Chromium 390 × 844 touch; worsened: no
Findings:
- src/nav/BottomBar.vue:42 — NMU-002 — P0 — labels 6 px from the screen edge, inside the home-indicator zone, taps stolen — real safe-area inset, labels fully above the indicator
- src/nav/BottomBar.vue:44 — NMU-001 — P0 — target 38 px high — targets at least the threshold, full column width
- src/tasks/validate.js:88 — NMU-008 — P0 — toast emitted after three awaited calls, perceived as nothing — emit at the gesture, replace on failure
- src/tasks/TaskList.vue:120 — NMU-012 — P0 — empty state, illustration only, no action — create-first action
- src/settings/AccentPicker.vue:54 — NMU-003 — P0 — accent text measured 3.1:1 in light theme — darkened derived variant at least 4.5:1
- src/nav/BottomBar.vue:17 — NMU-023 — P1 — fixed bar without safe-area-inset-bottom, viewport-fit absent from index.html:6 — viewport-fit=cover, insets on every fixed bar, landscape included
Hypotheses:
- src/App.vue:1 — NMU-020 — hypothesis — loading may block the useful screen on slow networks; requests not counted — count requests before the first useful paint on the preview
- src/nav/BottomBar.vue:17 — NMU-002 — hypothesis — the fixed bar itself may sit in the home-indicator zone; the NMU-023 finding stays P1 — finger retest on the installed app, labels above the indicator or not
- src/styles/tokens.css:9 — NMU-003 — hypothesis — token --ink-muted measures 2.8:1 on white, no visible text uses it yet — measure the first screen that renders it; registered as debt until then
Waivers: 1; NMU-007, validation toast is the satisfaction moment, task validation only with errors sober and reduced motion respected, 600 ms total once, cap in test, maintainer, 2027-01-31
Not reviewed: desktop layout: mobile brief only; dark theme beyond the accent finding: not measured; installed web app shell and update path: needs the installed app
Human retest: installed app, one hand, tap every bottom-bar entry; labels sit above the indicator, or the NMU-002 finding stands
```

Every path, count and measure above is fictional. Each finding carries
triple proof: the rule and its ID, the measure taken on this surface, one
smallest useful correction. Anything weaker is a hypothesis line with the
test that settles it; a suspicion never raises another line, so the
NMU-002 doubt on line 17 leaves the NMU-023 finding at P1. Nothing was
changed, so Baseline after repeats Baseline before and the verdict stays
REVISE.

Same-state evidence: before and after captures, when the fix lot ships,
keep the same data, filters, selection, viewport and theme. Useful density
counted: complete task rows visible without scrolling, before and after,
same state. A capture with different data is refused as evidence
(NMU-030).

## Prompt to try

> Review this screen with No More Ugly. Route first, three references
> maximum, state the route. Findings one per line: location, rule ID,
> P0 to P3, evidence, correction. Triple proof or hypothesis. Write
> Not reviewed for every domain you did not cover. Do not modify
> anything.
