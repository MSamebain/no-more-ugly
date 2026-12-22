# Before and after 02 — The unclickable mobile menu

Real case, anonymised. Same product, same phone, installed web app.

## Before

Everything behind a hamburger at top left, the least reachable zone one-handed. Side menu with a full-screen close veil that could intercept taps on menu items. Client and project rows in HTML5 drag and drop, capturing the finger and killing the tap on iOS. Then a first bottom bar, too big, buttons too low, labels about 6 px from the edge, the More button in the bottom-right corner impossible to tap. Root cause proven in code: no `viewport-fit=cover`, so safe-area insets reported zero and the planned bottom padding never applied. The home indicator intercepted low taps.

Human verdict: "On mobile I cannot click the menu items." Then, on the first bottom bar: "It is a bit big, and impossible to click More. The menu buttons are slightly too low."

**Refusal:** navigation target in the home-indicator zone. Blocker. Side menu imposed with no one-handed alternative. Blocker.

## After

Side menu removed on mobile, desktop sidebar unchanged. Bottom bar, five entries, home, overview, central creation, my tasks, More, badges for waiting review and open tasks, active state in accent small touch. More page: search, secondary screens, clients and projects grouped with counters, account. Visible back, permanent screen title. Real safe areas, about 34 px bottom inset on the test phone, buttons centred above the indicator, compact bar, central button 44 px, labels legible. Fake hamburger removed, bulk add kept inside More.

## Numbers

| Screen | Taps before | Taps after |
|---|---|---|
| Home, overview, my tasks | 2 | 1 |
| Create a task | 1, unlabelled top icon | 1, central thumb-zone button |
| Review queue | 3 | 2, with waiting badge |
| Search | 3 | 1 |
| Project | 2 to 4 | 2 |
| Settings | 3 | 2 |
| Back | browser | 1, visible button |

Targets 46 px high, full column width, labels 11 px, badges legible, nothing hidden behind the bar, toast above the bar.

## What the agent must retain

Safe areas are not decoration. Without `viewport-fit=cover` they silently do nothing. Test installed web app mode, count taps, put creation in the thumb zone, and when the human says buttons are too low, believe the finger over the screenshot.
