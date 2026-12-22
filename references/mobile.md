# Mobile and installed web app

When usage is mobile, mobile is the product. Not the compressed desktop.

## Classify first: A, B or C, before coding

Every module gets a written class before interface code. The class decides which gestures must work on the phone, which are forbidden there, and what the screen owes the user.

| Level | Promise | Allowed on mobile | Forbidden on mobile |
|---|---|---|---|
| **A, fully mobile** | Daily work, one hand | Create, edit, validate, search, bulk quick actions, all in counted taps | Desktop-only step hidden in the flow, hover-only action, side menu as sole navigation |
| **B, degraded consultation** | Read well, act lightly | Read, search, filter, light validation, clear path to desktop for heavy editing | Half-broken compressed editor, dense table shrunk to fit, silent loss of desktop features |
| **C, desktop assumed** | Honest refusal | Explicit screen saying desktop is required and why, read-only summary when one exists | Broken desktop layout on the phone, blank or endless loading, pretending it works |

Rules:

- The class is stated in the delivery report, per module touched. Unsettled class: STOP and ask, with a recommendation; ordered to redo or create, take the strictest plausible one, written `assumed`.
- A B or C screen still owes safe areas, legible type, 44 px targets (NMU-001) and a visible way back. Degraded never means careless.
- Promoting B to A is a product decision with its own proof loop, not a responsive accident.

Worked example: [examples/mobile-classification.md](../examples/mobile-classification.md)

## Canonical primitives, one source per responsibility

One place per responsibility, or the copies start lying to each other:

- One top bar, one bottom bar, one More page pattern, one sheet, one touch list row, one empty state, one toast. Named primitives, consumed everywhere, never recreated locally per screen.
- One source for navigation items and badges, one for safe-area padding, one for target sizes. A screen that hard-codes its own bar height or badge logic is refused until it consumes the primitive.
- When a primitive is missing, create it once, name it, use it. When two lists say the same thing, delete one in the same lot.

## Zero regression on the other viewport

Mobile adaptation is fenced by its breakpoint: desktop stays identical, pixel for pixel in behaviour, unless the human asked otherwise. And the reverse: a desktop improvement must not break the mobile class promise. Every delivery states which viewport was touched and how the other was checked, tests, build, or honest not-verified.

## Measured budgets, on the deployed preview

Local numbers flatter. Budgets are measured on the deployed preview, real network, real shell:

- Lighthouse mobile performance at least 80, accessibility at least 90, on the preview URL, not localhost: median of three runs, default mobile profile (NMU-041). Layout shift under 0.1, largest contentful paint at most 2.5 s (NMU-041).
- Installed web app shell loads usefully before secondary data; request count before the useful screen reported.
- A budget missed on preview is a major, recorded in the gap register with its chosen fix, never rounded up in the report.

## Navigation

- **No side menu by default on mobile.** Bottom bar for main screens, a More page for secondary screens, clients, projects, settings, account.
- Count taps per screen before and after. Report both. Main screens in one tap, creation in one tap, search in one tap.
- Creation in the thumb zone, central or bottom, meeting 44 px (NMU-001), with a visible label or, when icon-only, an accessible name (NMU-044).
- Visible back on secondary screens. Permanent screen title, truncated cleanly, never hidden to save space.
- Active state readable without opening anything. Small accent touch, label kept.
- Badges for waiting work, review queue, open tasks, legible at a glance, meeting 11 px text (NMU-021).
- Desktop may keep its sidebar. Say clearly what is mobile-only and never degrade desktop to fix mobile.

## Safe areas, the silent killer

- `viewport-fit=cover` is mandatory, otherwise safe-area insets report zero and every padding you wrote does nothing.
- Fixed bars respect `safe-area-inset-top`, `bottom`, `left`, `right`. Landscape included.
- Bottom-bar buttons sit fully above the home indicator, centred in a compact bar, labels entirely visible and tappable. Too low reads as unclickable, because the system gesture intercepts.
- Content is padded so nothing hides behind the bottom bar. Toast sits above the bar.
- Test in installed web app mode, not only the browser. Closing and reopening the installed app is part of the retest, a cached shell keeps the old viewport.

## Landscape, required with a fixed bar or a drawer

When the reviewed surface has a fixed bar or a drawer, landscape is reviewed in the same pass, whatever the brief asked first. At 667 × 320, or the host's smallest landscape:

- Open the drawer and every sub-menu in it. Reach each destination, the last one included; a panel taller than the screen must scroll.
- Nothing fixed is drawn over a control or a menu item, in either stacking order.

A destination cut off or covered is an NMU-023 finding, with the size it was seen at. Without a browser to render it, a hypothesis with the row heights added up. With neither bar nor drawer, landscape may stay under Not reviewed.

## Touch

- Targets meeting 44 px (NMU-001), full column width where possible, 46 to 52 px for primary navigation rows as guidance, not a threshold. Native apps: 44 pt on iOS, 48 dp on Android, as their platform guidance asks.
- Inputs meeting 16 px (NMU-004) on touch iOS, anti-zoom.
- No hover-only action. No sticky hover states on touch.
- No HTML5 drag and drop on touch. It captures the finger and kills the tap. Fine pointers only.
- Veils and overlays must physically avoid covering menu items. A full-screen close veil under a panel will intercept taps when stacking shifts.
- Press feedback without layout shift. `touch-action: manipulation` on navigation items.

## Density

Mobile density is its own scale. Titles, cards and rows sized for a phone held in one hand, not desktop values shrunk. Compact bar, refined icons and labels, discreet badges, targets preserved. If it looks big in a screenshot, it is big.

## Layout

- `100dvh` wherever screen height matters, shell, login, loading.
- Nothing glued to the edges. Landscape side insets respected.
- Long names truncate cleanly, never overlap neighbours. Fixed columns inside narrow containers are a classic overlap trap, use a compact two-level row.
- Horizontal scroll only where it is the gesture, never as an accident of fixed widths.

## Installed web app: manifest, icons, shell, update

The centre is the installed web app, so the install itself is gated:

- Manifest present and valid: name and short name in the product language,
  `display: standalone` or the stated equivalent, theme and background
  colours from the token source, start URL opening the useful screen.
- Icons: maskable icon with safe padding, sizes the platforms ask for,
  finish at product level. A stretched favicon is refused.
- iOS metadata present: web-app capable, status-bar style chosen on purpose,
  touch icon, `viewport-fit=cover` as above. Theme colour follows light
  and dark where the platform allows it.
- Shell: the installed app opens usefully before secondary data, offline
  state says what works and what does not, never a blank shell.
- Permissions: notifications, location or camera are asked at the gesture
  that needs them, with the reason in words, never at first launch. A
  refusal leaves the rest of the app usable and says how to change it.
- Update: a new version reaches the installed app by a stated path, prompt
  or silent refresh on next launch, never a stale shell serving old
  viewports forever. Closing and reopening the installed app is part of
  every retest, and the report states whether the update path was verified
  or not verified.

## Retest, one hand

Give the human precise gestures: bottom bar everywhere, main screens in one tap, central creation, badges, More page search and projects, back visible, toast above the bar, nothing hidden at the bottom of lists, portrait and landscape, installed app closed and reopened.

## Viewport-audit before delivery

Mobile claims are proven by the viewport-audit protocol in [states.md](states.md): 320 px to desktop, portrait and landscape, installed web app included, captures annotated with width, target sizes and safe-area insets. Widths not checked are written Not reviewed in the report, with the human retest that would settle them; landscape is not one of them when a bar is fixed or a drawer opens.
